Welcome to the eRCaGuy_Peer2Peer wiki!

# Design notes to self (newest on BOTTOM):

---------- Forwarded message ---------  
From: Gabriel Staples  
Date: Wed, May 22, 2019 at 11:34 PM  
Subject:   
To: Gab riel  

If you want to send but your RX line is already high, it means the other party wants to send, so go into RX mode first, before you send.
If you read the line is LOW, set your own line high, then read theirs again. If it's gone high it means you stepped on each other,...?



***************************

May 23, 2019

general-purpose software mutex - Google Search - https://www.google.com/search?q=general-purpose+software+mutex&oq=general-purpose+software+mutex&aqs=chrome..69i57.11705j0j4&client=ms-android-google&sourceid=chrome-mobile&ie=UTF-8

***************************

From: Gabriel Staples  
Date: Sat, May 25, 2019 at 12:58 AM  
Subject:  
To: Gab riel  

**General notes:**

_NOTE: what I'm describing here sounds an awful lot like a CAN bus, no? Do some research on how CAN buses work and see what I can learn from them. Perhaps I will still need this Peer2Peer library afterall, however, as I want this to be able to work with ZERO interrupts, if desired, and I'm not sure if CAN could be done like that. In either case, do some research and learn how CAN buses work, because somehow they've had to solve all of these challenges as well, and they have only 2 lines (buses) connected too, and I *think* anyone can talk at any time, so it's worth looking into just to see an alternative approach if nothing else._

- Max devices: theoretically unlimited, but artificially software limited to 32
- 2 lines: 
    - 1 CLOCK line (bus)
        - time-sliced mutex clocking is run by the "coordinator"; no one can talk on the bus (except perhaps the coordinator, since it can take its mutex withOUT having to first clock out all the mutex bits, since it's, well, the coordinator) unless the they assert on the DATA line during their time-sliced mutex to indicate they are taking the bus
        - clocking during sending is done by the "sender"
        - since this means that multiple devices could conflict and try to clock at once, in the event of bad coding or errors, we need to protect all devices by NEVER ACTIVELY DRIVING LOW, just like we do on the DATA bus. Therefore, each and every device connected to the clock bus will turn on their internal pullup and only actively drive the clock bus LOW, NOT ever HIGH. Let it get pulled up to HIGH.
        - The CLOCK has no concept of `1` or `0`, rather, it only has a concept of "time duration". The time duration is literally what sets the signals for all things. Each sequence of various time durations means something different. 
    - 1 DATA line (bus), pulled HIGH through internal pullups on all connected devices, and driven LOW by whichever device is "talking", or sending data on the bus. NEVER EVER actively drive HIGH on the DATA bus or else you could have a direct short from HIGH on one device to LOW on another if ever 2 devices try to talk on the DATA bus at once.
        - The DATA line DOES have a concept of `1`s and `0`s. A `1` is "asserted", and is actively driven LOW. A `0` is "de-asserted", and is PASSIVELY pulled HIGH via internal pullup resistors in each device connected to the bus. 
        - Assuming 32 devices, each with a 20k internal pullup connected, and 1 device driving the DATA bus LOW (to a `1`) then what is the current into the device driving the bus LOW? Ans: 20k/32 = 625 Ohms. I = V/R = 5V/625 Ohms = 8mA. This is ok. Just keep in mind that 64 devices would make 16mA, however, and eventually too many devices on the line would damage the one driving LOW, so in the library I should limit the devices to only have the first 16~32 or so use their internal pullup resistors, and any others on the bus should just connect with NO pullup resistors connected. 

TODO:

Make a table here showing what all the different time values mean / timing sequences are for each bus.  
2ms on clock means ??  
3ms means ??  
4ms means ??  

A 4ms value is actually 3.5ms to 4.5ms??? etc etc.  


**Mutex time slice take the bus opportunity:**

2ms start bit + 1ms x 10 (assuming 10 devices-ie: 10 mutex time slices) for mutex time slices to take the bus if it's available  
+1ms extra for all devices to read the bus only, to see if someone took it, as they may need to listen to receive the response if it's intended for them if someone has the bus. The coordinator listens on the 11th bit too. If someone took the bus, the coordinator releases the clock to idle. If no one took the bus, everyone can go back to what they were doing.

Whoever took the bus (by asserting the DATA line LOW during their allotted mutex time slice), is now the "sender."

**Sender telephones all desired receivers:**

Sender who has the bus then needs someone to listen when they send the data.  
The *sender* clocks 3ms + 1ms x 20. That's 2 bits per potential-receiving device (again, assuming 10 total devices on the line). The sender fills (drives DATA line LOW to indicate a `1`) the first bit to indicate if they are sending to that device, then releases it after 0.9ms, and the device acks (drives DATA line LOW to indicate a `1`) on the 2nd bit, releasing after 0.9ms to indicate they are listening. The sender repeatedly clocks out 3ms + 1ms x 20 again and again (like ringing someone on the telephone) until either timeout (set by user via timeout passed to the `p2p.write()` API) OR all desired receivers are acking and ready to indicate they are ready to receive. (If timeout, send anyway so long as at least 1 listener is ready, noting and logging which device(s) didn't ack and returning that as an error).

Note that during this telephoning stage all devices NOT being called can leave their telephones and go do something else for a while. Ie: they don't need to sit there and listen to the bus anymore once they have heard a full "ring" cycle from the caller, denoted by 3ms + 1ms x 20 on the CLOCK, then starting back over again with 3ms.

If sender times out with zero receivers available, it simply quits clocking. The coordinator will sense this idle clock for 4ms+ and see that as the indicator to take back the bus. The bus is now free and the coordinator owns the clock, to pump out mutex time slices at their leisure.

If the sender is ready to send, it sends like this:  
Immediately after clocking the last 3ms + 1ms x 20 ringing session it just goes straight into sending, clocking out and sending bits until it's done. You might make every 9th bit a parity bit for error checking. Regardless, when done it just leaves the bus, and after 4ms of idle (HIGH) clock time the coordinator sees the bus is free and can pump out mutex time slice take bus opportunities again and again, beginning the cycle over again, letting the next device send as desired. 

**The tx_rx routine:**

Since all devices are masters and can send at-will, it's kind of like having a ton of uarts connecting everything together. You should print what has come in by checking `p2p.available()` or whatever. Store incoming messages as bytes in a circular ring buffer and a ring buffer of structs with pointers to bytes in that buffer, plus len values, plus a byte to store who sent the msg. Outgoing msgs will be stored the same way except the value of who to send the msgs TO will be a 32 bit array of bits simply stored in a uint32_t, since you can send to more than 1 device at once. 

Periodically call the tx_rx routine, at least twice as fast as the shortest timeout value among the 10 devices, and ideally as often as possible.When you enter the routine, first, if there is data in your outgoing buffer, go wait for a clock time slice take mutex opportunity to take the bus and send. After you send, wait for another clock time slice opportunity to see if anyone else needs to send to you. If not, exit. If so, continue doing this until BOTH your outgoing buffer is empty AND reading on the bus on the 11th bit shows no one is sending, OR someone is sending but they are NOT sending to you.

**Note:** if you enter the tx_rx routine with nothing to send, then all you need to know is if someone wants to send to you. This info can only be communicated when the bus is in ringing mode, so if it is not in ringing mode it is in use sending to other devices and you can return immediately. If it is ringing, however, you must participate.  

Yes it's in ringing mode: you see a 3ms pulse on the clock line.  
No it's not: you see a 21st 1ms pulse on the clock line (this just means you missed the ringing session yet someone started communicating anyway, as the ringing session consists of 3ms pulse + 1ms x 20.

Done

---------- Forwarded message ---------  
From: Gabriel Staples  
Date: Sun, Oct 27, 2019 at 12:24 PM  
Subject: Re: CODING PROJECTS/PRACTICE TO DO *ASAP*! (2 recursion problems to solve!)  
To: Gab riel  

Also, I'd still like to design a circuit board with a bare Arduino, and do my practice project idea where I implement and test my new and proposed 2-wire multi-master communication protocol!

***************************

---------- Forwarded message ---------  
From: Gabriel Staples  
Date: Sat, May 25, 2019 at 11:42 PM  
Subject:  
To: Gabriel Staples   


**Readme [for a new C/C++ library/GitHub Project I'd like to write to run on regular PCs]:**

Most people believe that to implement a mutex you need either an atomic function to simultaneously disable all interrupts on all CPUs, or access to an atomic `test_and_set()` function. That's just not true. There's a third way: time-slicing to ensure atomic access and mutual exclusion. This library proves that. It's a time-sliced mutex implementation designed to work on literally *any* operating system or bare metal processor, from Arduino (ATmega328 microcontroller) to 64 bit 8 core Windows, Mac, or Windows machines. The only hardware support required is that each thread/CPU core must have access to a common, shared timestamp generator/clock, which virtually all architectures do.

Note that whether or not this technique exists or is documented elsewhere, as of the time I first conceptualized and designed it, I knew not. As far as I was (and am) concerned I came up with it. It is all original work of my own design and testing. Realistically, however, I recognize this has almost certainly been done before, probably even by many people and a variety of manufactured hardwares, softwares, or products.


June 2, 2019:

https://github.com/angrave/SystemProgramming/wiki/Synchronization,-Part-1:-Mutex-Locks

C++ computer mutex problem:

When testing and setting a mutex lock, ensure you are in the time sliced mutex window both *before* *and* after completing the test and set. If you are in it before but NOT after it is an error. Handle it accordingly: maybe give up the mutex? Maybe log an error? Not sure exactly, but you need to know about it!


***************************
May 29, 2019: 

How are mutexes implemented? - Stack Overflow - https://stackoverflow.com/questions/1485924/how-are-mutexes-implemented

***************************
***************************
---------- Forwarded message ---------  
From: Gabriel Staples  
Date: Fri, May 31, 2019 at 12:11 AM  
Subject: Mutex project  
To: Gab riel  


Write a "tests" folder that runs tests.  
Add a timeout to all my mutexes so that if a thread times out it will give up trying to take the lock for that iteration and log a "1" or "2" as an err code to stdout rather rather than just infinitely locking up. Log all stdout output to a file vía C++. Write an analysis tool (probably in C++ as well, for practice, but could be in Python) to open up the text output file and obtain data from it:  
Number and percent of successful mutex takes  
Number and percent of failed locks  
Number and percent of lockups, etc.  

Let your library accept different kinds of locking implementations and test, log, and plot each one of them.

Use as standards:  
My fake test and set as a poor base case.  
A real mutex as the perfect base case.  
My time slice based mutex as a comparison.  

***************************
***************************
***************************
***************************
***************************
***************************
***************************