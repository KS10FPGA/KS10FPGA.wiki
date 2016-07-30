<p align="center">
<img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/ks10.png" width="317" height="593"/>
</p>

# Project Goals

The goal of this project is to re-implement the DEC KS10 using modern components and technology. It is intended that this will closely, but not exactly, replicate the KS10 design in FPGA hardware.  I have no desire to exactly replicate the KS10 timing: there are too many places where the logic is difficult to replicate.  The DEC KS10 used a lot of asynchronous parts (asynchronous memory, FIFOs/SILOs, one-shots, delay lines, RC delays, etc) that don't map very well to modern components - especially FPGAs. I've elected to redesign circuitry as necessary to use the FPGA resources. This project _will_ retain microcode compatibility with the DEC KS10 

# The DEC KS10

The DEC KS10 was implemented in 1978 using AMD am29xx TTL bit-slice device and 74LSxx SSI and MSI devices.   The DEC KS10 had a 6.66 MHz clock cycle.

The DEC KS10 consisted of the following circuit boards:
* 4 board CPU set
* Console based on Intel 8080 microprocessor 
* Memory Controller
* 8 Memory boards (64K x 36 with ECC)
* 2 Unibus Adapters
* Unibus-based Disk IO (RH11)
* Unibus-based TTY IO (DZ11)
* Power Supply

The CPU, Console, Memory Controller, and Unibus Adapters boards are all interconnected by the KS10 backplane bus.

## The KS10 FPGA Implementation

The KS10 FPGA consists of the KS10 CPU, Memory Subsystem, Console Subsystem, and a pair of IO Bus Bridges. An DZ-11 8-Port Terminal Multiplexer is implemented on one IO Bus and an RH-11 Massbus Controller with 8 RP06 Disk Drives is implemented on the other IO Bus.

The block diagram of the KS10 FPGA System is illustrated below:

<p align="center">
<img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/KS10blk.png"/>
</p>

Each of the major blocks has an independent wiki page which describes its operation.
