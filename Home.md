Welcome to the tec-BOOT-JM wiki!

## Introduction
There is a way to load with "SERIAL ROUTINES FOR THE TEC" page 24 of https://github.com/SteveJustin1963/tec-BOOKS/blob/master/TE/Mag/tec_times_1990_03.pdf

This is another project cloned and acknowledged from the work of Jens.Madsen@post3.tele.dk . Thankyou. 

Goal to adapt Jens' simple Z80 bootloader, to transfer code from a PC over a centronics parallel port into the TEC-1.

## Observe and Question 

Find alternative to current loading methods; 
* Hand loaded, hex pad 
* ROM emulator by BG 
* Burn a ROM and boot 
* tec-DAT audio port, cassette or audio 3.5mm jack to Tape Converter Adapter 
* optional data to audio conversion app 
* tec-BANG; bit bang serial with transfer app 

A search turned up; http://www.z80.info/jmz8boot.htm
Binary transfer from PC parallel to Z80 target

Test and adapt in this project

## Theory - testable
Data transfer over PC centronics (https://en.wikipedia.org/wiki/Parallel_port) parallel ports D0, D1, D2, D3 and 2 control lines; ACK and BUSY 
![](https://github.com/SteveJustin1963/16.1-tecBOOT/blob/master/images/ppp.png) 


Their test rig contains z80, ram and driver cct. Simplify this to minimum. 
![](https://github.com/SteveJustin1963/16.1-tecBOOT/blob/master/images/jmz80cpu.jpg)



Their circuit; ACK to VCC seems right, active high
![](https://github.com/SteveJustin1963/16.1-tecBOOT/blob/master/images/jmz80cpu.gif)

ACK to GND is wrong

![](https://github.com/SteveJustin1963/16.1-tecBOOT/blob/master/images/jmz80osc.gif)

Simplified result;
Convert circuit; https://easyeda.com/editor#id=e186dba869934f3b9afc585dbc642513

![](https://github.com/SteveJustin1963/tec-BOOT/blob/master/images/simple2.png)


## Prediction

From Jen's notes (english alterted to make more readable) .....

" ... An NMI will push a value onto the stack. 
The value depends on the instruction address at the time when NMI is given. 

In the beginning the memory contents are unknown, 
and it is only possible to know the address immediately after NMI is given (0066H). 

Because the instruction is unknown, 
will it not be possible to know the address later.
The memory will need to be filled with a known value to control it.

To fill out memory with known values, 
a lot of NMI's are given until all memory is filled 
by pushing 0067H to the stack.

The value may not actually be 0067H because 
some instructions are more than one byte. 

Jump and restarts cause another address as well. 
But in nearly all cases, will the instruction pushed on the stack not be an instruction that change the address (jump or restart). 
And when modifying the instruction at 0066H it will cause 0067H to be stored on stack. 
Now 0067H is stored. 
Number of cycles to fill memory:
***
Any instruction at 0066H: 5+3+3+23 cycles.
The 4-cycle instruction after modifying 0066H:  5+3+3+4 cycles.
Total cycles of fill: ramsize * 49 cycles.
***

The fill is done by releasing (starting) the clock and running at 4MHz.
The value 0067H is a 4 cycle load and a 4 cycle nop instruction. 
Now that we known number of clocks cycles to the next instruction after 0066H is known. 
An NMI pushes the instruction address onto the stack, and sets the instruction pointer to 0066H. 
The clock is now controlled to the address that should be pushed next.
Now is it possible to load the code by pushing values on the stack by an NMI at the address with the value that should be pushed into memory. Everytime NMI is given, its instruction pointer is set to 0066H by the processor.
It is only possible to use instructions, with instruction code less than the address where the code is stored. 
If the stack is at the top of memory, then most instructions are accessible. 
If memory is small is less instructions accessible. 
To handle this, it will need to be loaded as a bootloader. 
This bootloader use instructions from 0067H to 0100H+$ only, 
where $ is the address of code to store, 
and the bootloader is run on a small system with only 256 bytes.

Before loading bootloader, stack is set to the destination address. 
The LD SP,n instruction may be placed at any address in memory. 
It needs two pushes, and it is important that first push not disturb the timing. 

The push, will need to store instructions that are four cycles, even if they are intended for loading the stack. 
The stack load operation has more cycles, but it will not disturb timing, since it is the last word to store. 
SP is now known after the memory has been executed. 
This is done by running the clock at 4MHz.

The LD SP,n is somewhere in memory, and the addresses used for pushing values by NMI, need to be known. 
A fill by making a lot of NMI's will push 0067H from SP and down. 
A typical SP is 402H. 
(0404H + 0231H stored, where 0404H is two 4 cycles INC B instructions.). 
NMI is given until SP is down at 0066H. 
The 67H 00H instructions is stored on stack, and will cause the number of clocks to be known. 
Now it is numbered between 0067H to 0400H and is able to be pushed onto the stack.

First a special bootloader is saved into memory. 
The bootloader only use instructions from 0067H to 0113H. 
It is possible to use on a small 256 byte system (8085 + 8155 only). 
The bootloader is stored at 0000H to 001BH and a 256 byte system use address 00H..1BH for instructions in range 0100H to 0100H+$. 
These instructions need to be stored before the address is used. 
Address is stored from top, and the instructions that use 0100H to 0113H is not in 0000H to 0013H address room.

The bootloader uses reset, and clock to store (or read) data. Operation depends on instruction at reset.

The bootloader is not critical to which value to store, and it is possible to change, modify, read etc. A15 is used to return with bit's from bootloader.

As far as I see may the method be used for a wide range of CPU's. I have only tested it on Z80A, but more processors may be able to bootload using the method.

The [Pascal] code, and the schematic is attached to [the original] document.



## Method 
1. Compile their pascal code.
2. Load code
3. transfer


## Test Journal

## Report, figures, tables


## Results

## Discuss objectively, scientific significance 

## Conclusion 

## Acknowledgements
Jens.Madsen@post3.tele.dk

## References
http://www.z80.info/jmz8boot.htm
http://www.z80.info/interrup.htm





## Iterate, new hypotheses or predictions
1/ * suspect as cct is so simple a hack can be made on the tec1 to eliminate adding these parts


2/ from FB...John Hardy; "In case any one gets the wrong idea. I was very big into Turbo/Borland Pascal. Ken has preserved a lot of the code that he and I wrote in the early 1990s."
* request John to code something into a JS web app to do what this pascal code does.


3/ exploit; "It takes a source address in HL, a target address in DE, and a 16-bit count in BC. When executed, LDIR will load a byte from the address pointed to by HL, and store it at the address pointed to by DE. It will then increment HL and DE, decrement BC and repeat the whole load/store/increment/decrement dance until BC is 0. An entire memory block could be copied in a single instruction! Copying one byte this way cost 21 cycles though so it wasn’t exactly fast, for a few dozen kilobytes LDIR would take multiple seconds to complete." (https://floooh.github.io/2016/06/15/the-amazing-z80.html) 
