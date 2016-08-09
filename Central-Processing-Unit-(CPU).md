<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/CPU.png"></p>
<p align="center">CPU Block Diagram</p>

# CPU Module

## Arithmetic Logic Unit (ALU)

The DEC KS10 ALU implementation used ten cascaded AM2901 4-bit processor slices.  Some quick study showed that this did not work well with an FPGA implementation.  Most FPGAs have optimized (very fast) carry logic that is provided to support counters and adders.  This carry logic is much faster than the AM2902 parallel carry devices that supported the AM2901 slices in the KS10.

It turns out that the Verilog (and VHDL) synthesis tools could not infer that there was a single 40-bit carry chain from the Register Transfer Logic (RTL) description of the ten cascaded 4-bit slices.  The resulting ALU was very slow.

A complicating architectural features of the PDP-10 ALU is the requirement to operate as a single 36-bit ALU or to operate as two independent 18-bit ALUs with no carry between the lower 18-bits and upper 18-bits.  In order to accomplish this, the DEC engineers inserted an “AND Gate” in the middle of the carry chain to implement this feature.  Again, this limits the speed of the ALU.  A block diagram of the DEC KS10 ALU is illustrated below.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/cpu/alu_dec.png"></p>
<p align="center">DEC KS10 ALU Implementation</p>

In the FPGA implementation, maintaining the integrity of the carry chain is very important to the speed of the ALU. To that end, the KS10 FPGA ALU is implemented both ways: as a single 40-bit wide ALU and as two independent 20-bit ALUs.  Gates are cheap. The two different types of operations occur in parallel and the correct output is selected at the module output.  Instead of the microcode enabling the carry between the two halves of the ALU, the microcode selects between the 40-bit ALU with the carry between the two halves and the 40-bit ALU with no carry between the two halves.   This is illustrated below.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/cpu/alu_fpga.png"></p>
<p align="center">KS10 FPGA ALU Implementation</p>

This saves ‘cutting’ the 40-bit ALU carry chain in the middle and maintains the ALU speed.

This design change actually makes the description of the KS10 FPGA much simpler than the alternative.  The operation of the 40-bit Q-shifter and the 40-bit F-shifter is much more visible than in the original DEC KS10 design.

So why is the ALU 40-bits wide instead of 36-bits?

Notice that the ALU is sign extended by two bits on the left, and zero padded by two bits on the right.
The ALU is implemented with 4-bit wide slices.  This implementation gave the DEC hardware access to the CRY2 (Carry 2) signal which is available at the interface between the first and second ALU chip.   If this was implemented as a 36-bit wide ALU, this signal would be buried inside the am2901 chip and not accessible.   There may be other signals also.

The FPGA implemented the CRY2 output completely differently.

The ALU Code is located in the repository at: <a href="https://github.com/KS10FPGA/KS10FPGA/blob/master/fpga/ks10/cpu/alu.v">https://github.com/KS10FPGA/KS10FPGA/blob/master/fpga/ks10/cpu/alu.v</a>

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

<p align="center">RAMFILE Addressing</p>
<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/cpu/ramfile_addr.png"></p>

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

The RAMFILE Code is located in the repository at: <a href="https://github.com/KS10FPGA/KS10FPGA/blob/master/fpga/ks10/cpu/ramfile.v">https://github.com/KS10FPGA/KS10FPGA/blob/master/fpga/ks10/cpu/ramfile.v</a>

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
<p align="center">SCAD Block Diagram</p>

The SCAD Code is located in the repository at: <a href="https://github.com/KS10FPGA/KS10FPGA/blob/master/fpga/ks10/cpu/scad.v">https://github.com/KS10FPGA/KS10FPGA/blob/master/fpga/ks10/cpu/scad.v</a>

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