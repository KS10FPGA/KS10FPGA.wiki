<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/CPU.png"/></p>

# CPU Module

## Arithmetic Logic Unit (ALU)

## Arithmetic Processor Flags (APR)

## Backplane Bus Interface (BUS)

## DBM Multiplexer (DBM)

## DBUS Multiplexer (DBUS)

## Byte Dispatch (DISP_BYTE)

## Next Instruction Dispatch (DISP_NI)

## Page Fail / Interrupt Dispatch (DISP_PF)

## Console Interface (INTF)

## Non-existent Device (NXD)

## Non-existent Memory (NXM)

## Pager (PAGER)

## PC Flags (PCFLAGS)

## Priority Interrupt (PI)

## Previous Context (PXCT)

## RAM File (RAMFILE)

The RAMFILE contains storage for microcode.  This is essentially everything that is not stored in the ALU register set.   The microcode does not use any of the KS10 memory.

The RAMFILE is a dedicated chunk of memory which is organized as 1Kx36.  The RAMFILE is address as follows:

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/cpu/ramfile_addr.png"/></p>

Access to the RAMFILE ACs are selected using the AC field of the instruction as follows:

<ol>
  <li>Access to an AC in the current context using the AC field of the instruction.</li>
  <li>Access to an AC in the current context using the XR field of the instruction.</li>
  <li>Access to an AC in the previous context using the XR field of the instruction.</li>
  <li>Access to an AC in the current context using a plain address.</li>
  <li>Access to an AC in the previous context using a plain address.</li>
  <li>Access to RAMFILE storage.</li>
  <li>Access to the cache (Cache is not implemented)</li>
</ol>

In the original DEC KS10 implementation, this module was controlled only indirectly by the microcode.  The relevant portions of the Control ROM microcode were multiplexed onto the DBM bus by the DBM multiplexer and the contents of the DBM bus were used to control the operation of the RAMFILE.  Presumably this was done in order to limit the interconnect between circuit cards.  The KS10 FPGA is implementation different in that it is controlled directly by the Control ROM microcode.  The RAMFILE control paths through the DBM multiplexer have been elided.  This is faster and simpler than the original design.

This RAMFILE addressing included a 74LS181 ALU in the DEC KS10 which was used for AC register-based indexing.  Only the adder was required and that is all that is implemented.  This adder is controlled by one of the overloaded usages of the CROM Number field.

## Instruction Register (IR)

This module implements the instruction register.  Various fields of the IR can be independently tested by the hardware.

## Step Count Adder (SCAD)

The Step Count Adder (SCAD) is a small 10-bit accumulator and register set that is used for loop counting and for floating-point exponentiation.

This block includes the Step Count Register (SC) and the Floating-point Exponent Register (FE).  The SCAD accumulator can be multiplexed to either register. 

The Step Count Register (SC) is controlled by the microcode and used for generic loop counting.  It is used, for example, in multi-bit shifts, multiplication, division, etc.

The Floating-point Exponent Register (FE) is used to keep track of the floating-point exponent during mathematical operations.   In floating-point operation it is common for the exponent to be incremented or decremented as the ALU is shifted right or left.

The SCAD ALU can perform a load, add, subtract, bit-wise OR, increment, and decrement operations. A block diagram of the 
SCAD is illustrated below.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/cpu/scad.png"/></p>

## Interval Timer (TIMER)

## Read/Write Timing (TIMING)

## Virtual Memory Address (VMA)

# Status

The CPU design is very stable with the exception of the Pager.

The diagnostic status of the KS10 CPU is summarized below:

<pre>
DSKAAA0 DECSYSTEM 2020 BASIC INSTRUCTION DIAGNOSTIC ( 1) . . . . <span style="color: #00b050">Pass</span>   <span style="color: #00b050">Pass</span>
DSKABA0 DECSYSTEM 2020 BASIC INSTRUCTION DIAGNOSTIC ( 2) . . . . <span style="color: #00b050">Pass</span>   <span style="color: #00b050">Pass</span>
DSKACA0 DECSYSTEM 2020 BASIC INSTRUCTION DIAGNOSTIC ( 3) . . . . <span style="color: #00b050">Pass</span>   <span style="color: #00b050">Pass</span>
DSKADA0 DECSYSTEM 2020 BASIC INSTRUCTION DIAGNOSTIC ( 4) . . . . <span style="color: #00b050">Pass</span>   <span style="color: #00b050">Pass</span>
DSKAEA0 DECSYSTEM 2020 BASIC INSTRUCTION DIAGNOSTIC ( 5) . . . . <span style="color: #00b050">Pass</span>   <span style="color: #00b050">Pass</span>
DSKAFA0 DECSYSTEM 2020 BASIC INSTRUCTION DIAGNOSTIC ( 6) . . . . <span style="color: #00b050">Pass</span>   <span style="color: #00b050">Pass</span>
DSKAGA0 DECSYSTEM 2020 BASIC INSTRUCTION DIAGNOSTIC ( 7) . . . . <span style="color: #00b050">Pass</span>   <span style="color: #00b050">Pass</span>
DSKAHA0 DECSYSTEM 2020 BASIC INSTRUCTION DIAGNOSTIC ( 8) . . . . <span style="color: #00b050">Pass</span>   <span style="color: #00b050">Pass</span>
DSKAIA0 DECSYSTEM 2020 BASIC INSTRUCTION DIAGNOSTIC ( 9) . . . . <span style="color: #00b050">Pass</span>   <span style="color: #00b050">Pass</span>
DSKAJA0 DECSYSTEM 2020 BASIC INSTRUCTION DIAGNOSTIC (10) . . . . <span style="color: #00b050">Pass</span>   <span style="color: #00b050">Pass</span>
DSKAKA0 DECSYSTEM 2020 BASIC INSTRUCTION DIAGNOSTIC (11) . . . . <span style="color: #00b050">Pass</span>   <span style="color: #00b050">Pass</span>
DSKALA0 DECSYSTEM 2020 BASIC INSTRUCTION DIAGNOSTIC (12) . . . . <span style="color: #00b050">Pass</span>   <span style="color: #00b050">Pass</span>
DSKAMA0 DECSYSTEM 2020 BASIC INSTRUCTION DIAGNOSTIC (13) . . . . <span style="color: #00b050">Pass</span>   <span style="color: #00b050">Pass</span>
DSKBAA0 DECSYSTEM 2020 BASIC INSTRUCTION RELIABILITY DIAGNOSTIC  <span style="color: #ff0000">Fail</span>   <span style="color: #00b050">Pass</span>
DSKCAA0 DECSYSTEM 2020 ADVANCED INSTRUCTION DIAGNOSTIC (1) . . . <span style="color: #00b050">Pass</span>   <span style="color: #00b050">Pass</span>
DSKCBA0 DECSYSTEM 2020 ADVANCED INSTRUCTION DIAGNOSTIC (2) . . . <span style="color: #00b050">Pass</span>   <span style="color: #00b050">Pass</span>
DSKCCA0 DECSYSTEM 2020 ADVANCED INSTRUCTION DIAGNOSTIC (3) . . . <span style="color: #00b050">Pass</span>   <span style="color: #00b050">Pass</span>
DSKCDA0 DECSYSTEM 2020 ADVANCED INSTRUCTION DIAGNOSTIC (4) . . . <span style="color: #00b050">Pass</span>   <span style="color: #00b050">Pass</span>
DSKCEA0 DECSYSTEM 2020 ADVANCED INSTRUCTION DIAGNOSTIC (5) . . . <span style="color: #00b050">Pass</span>   <span style="color: #00b050">Pass</span>
DSKCFC0 DECSYSTEM 2020 ADVANCED INSTRUCTION DIAGNOSTIC (6) . . . <span style="color: #00b050">Pass</span>   <span style="color: #00b050">Pass</span>
DSKCGB0 DECSYSTEM 2020 ADVANCED INSTRUCTION DIAGNOSTIC (7) . . . <span style="color: #ff0000">Fail</span>   <span style="color: #ff0000">Fail</span>
DSKDAB0 DECSYSTEM 2020 CPU AND MEMORY RELIABILITY DIAGNOSTIC . . <span style="color: #ff0000">Fail</span>   <span style="color: #ff0000">Fail</span>
DSKEAA0 DECSYSTEM 2020 PAGING HARDWARE DIAGNOSTIC  . . . . . . . <span style="color: #00b050">Pass</span>   <span style="color: #ff0000">Fail</span>
DSKEBA0 KS10 - CACHE DIAGNOSTIC  . . . . . . . . . . . . . . . . <span style="color: #ff0000">Fail</span>   <span style="color: #ff0000">Fail</span>
DSKECB0 KS10 - KL-PAGING DIAGNOSTIC  . . . . . . . . . . . . . . <span style="color: #ff0000">Fail</span>   <span style="color: #ff0000">Fail</span>
DSKFAA0 DECSYSTEM 2020 INSTRUCTION TIMING DIAGNOSTIC . . . . . . <span style="color: #ff0000">Fail</span>   <span style="color: #00b050">Pass</span>
</pre>

\* Passes relevant tests with paging disabled.