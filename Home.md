# The KS10

## The DEC KS10 System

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

## The KS10 FPGA System

The KS10 FPGA consists of the KS10 CPU, Memory Subsystem, Console Subsystem, and a pair of IO Bus Bridges. An DZ-11 8-Port Terminal Multiplexer is implemented on one IO Bus and an RH-11 Massbus Controller with 8 RP06 Disk Drives is implemented on the other IO Bus.

The block diagram of the KS10 FPGA System is illustrated below:

