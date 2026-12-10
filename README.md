# Custom Embedded System
I am in the process of designing this in order to learn how embedded systems & their code actually works. In particular, I want to learn to become competent at RF and signals tooling, as well as the reverse engineering and modification of such systems: This project will be RF-oriented to those ends, in the form of programming an SDR's firmware from the ground up on an Nucleo STM32H753ZI MCU board. 

Alongside this repository, I've stood up my Github Pages website (marshallpieken.github.io) so I can publish writeups denoting my progress: Those link back to here for examples of my accomplished work and learnings. 

Also of note, I am learning how to program on ARM processors, which I've scoped my sources and environments to.

## Setup
These are what I did to create the environment which I am making and testing embedded system implementations. More specifics will be worked out as I learn more from diving further into it.

Publishing progress
*Mostly for keeping myself accountable while enforcing my learning of relevant concepts.*
 - This repo
 - Github Pages website at marshallpieken.github.io

Embedded System Programming environment
 - ARM GNU
 - Clang for C compiling
 - Cmake
 - GDB for debugging
 - Ghidra for familiarizing myself with how my systems look in RE
 - QEMU for running code on software-virtualized Cortex-M4, -M55, & AArch 64 processors

Hardware
- STM32H7 Nucleo board

## Resources I am Learning From
*These are some of the more notably helpful resources I've been listening to, reading end-to-end, and picking through certain sections of in order to fill in my own knowledge gaps. Some of them are technical textbooks I intend to break into certain form of programming with, while others are citeable papers which I can use as references for my architectural reasonings fown the line. This will be added to over time as I learn from more sources and cite them in my own writeups.*

**Digital Signals Processing**
- Software Defined Radio for Engineers, Travis Collins et al.
- The Halting Problems of Network Stack Insecurity, Sassaman et al.
  - https://files.usenix.org/s3fs-public/cdn/105516-Sassaman.pdf
- Over the Air: Exploiting Broadcom's Network Stack, Beniamini at Google's Project Zero
  - https://projectzero.google/2017/04/over-air-exploiting-broadcoms-wi-fi_4.html
- Amnesia:33 : How TCP/IP Stacks Breed Critical Vulnerabilities in IoT, OT, and IT devices
  - https://www.forescout.com/resources/amnesia33-how-tcp-ip-stacks-breed-critical-vulnerabilities-in-iot-ot-and-it-devices/
- 

**Embedded programming and architecture**
- Making Embedded Systems (2nd ed.), Elicia White
    - Paramount for understanding the architecture of embedded systems, as well as the purposes of each of their components.
- Blue Fox ARM Assembly Internals and Reverse Engineering, Maria Markstedter
    - Slightly out of scope for C/C++, but extremely helpful in understanding the underlying processing for the system, assuming it's ARM-based. Also great if you don't want to read over 1k pages of ARM manuals to try to familiarize yourself.
- Rust Atomics and Locks, Mara Bos

**C**
- The C Programming Language, Kerninghan & Ritchie
    - https://www.cs.sfu.ca/~ashriram/Courses/CS295/assets/books/C_Book_2nd.pdf
- Embedded C Programming, IIT MAdras Youtube channel
    - https://www.youtube.com/watch?v=3cqu_xnuPnw&list=PLUQpHm_JtukII_8U9pucV61MX2YE2CSUt
    - This one's unorthodox but their free youtube courses go very in-depth into DSP and low-level programming.

**C++**
- Practical C++ Programming, Steve Oualline
    - I came across a free physical copy of this book from a friend, turns out it's over a decade outdated. It's still useful for familiarizing with the ovararching concepts.
- C++ Concurrency in Action, Anthony Williams
- Correct and Efficient Bounded FIFO Queues, Lê, Guatto, Cohen, Pop
