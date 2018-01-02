<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/ks10.png" width="317" height="593"/></p>
<p align="center">The DEC KS10 - A classic look</p>

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/mini_itx.png" width="375" height="106"/></p>
<p align="center">KS10 FPGA in Mini-ITX chassis</p>

# Project Goals

The goal of this project is to re-implement the DEC KS10 using modern components
and technology. It is intended that this will closely, but not exactly,
replicate the KS10 design in FPGA hardware.  I have no desire to exactly
replicate the KS10 timing: there are too many places where the logic is
difficult to replicate.  The DEC KS10 used a lot of asynchronous parts
(asynchronous memory, asynchronous logic, FIFOs/SILOs, one-shots, delay lines,
RC delays, etc) that don't map very well to modern components - especially
FPGAs. I've elected to redesign circuitry as necessary to use the FPGA
resources. This project _will_ retain microcode compatibility with the DEC KS10

# The DEC KS10

The DEC KS10 was implemented in 1978 using AMD am29xx TTL bit-slice device and
74LSxx SSI and MSI devices.   The DEC KS10 had a 6.66 MHz clock cycle.

The DEC KS10 consisted of the following circuit boards:
* 4 board CPU set
* Console based on Intel 8080 microprocessor
* Memory Controller
* 8 Memory boards (64K x 36 with ECC)
* 2 Unibus Adapters
* Unibus-based Disk IO (RH11)
* Unibus-based TTY IO (DZ11)
* Power Supply

The CPU, Console, Memory Controller, and Unibus Adapters boards are all
interconnected by the KS10 backplane bus.

# The KS10 FPGA

The entire KS10 Central Processing Unit (CPU) is implemented in a single Field
Programmable Gate Array (FPGA) instead using of boards of discrete logic. The
FPGA is firmware is written in Verilog and currently consists of about 38,000
lines of code plus comments. Similarly, the Console Processor is implemented in
a single-chip ARM Cortex M3 microcontroller whereas the DEC KS10 used an Intel
8080 microprocessor and a board full of logic. All of the software is hosted on
top of the SafeRTOS real time operating system (RTOS) which is embedded in the
microcontroller ROM by the manufacturer. The console software is written in a
mixture of C and C++ and is about 23,000 lines of code plus comments (excluding
the lwIP TCP/IP stack and SafeRTOS).

The KS10 FPGA peripherals are significantly different than the legacy DEC KS10
peripherals. Modern peripherals like Secure Digital High-Capacity (SDHC)
solid-state disk drives replace the Moving Head RP06 disk drives and TU45
9-track magtape drives. Even though the physical devices are different, the
original hardware interfaces have been retained. The disk drives use the same
bits-on-disk formatting as the SIMH simulator so that files and disk images may
be moved between SIMH and the target hardware without modification. Universal
Serial Bus (USB) and Ethernet devices are provided in addition to standard
legacy RS-232 devices.

The latest revision of the KS10 FPGA Processor Manual is available from: [KS10 FPGA Processor Manual (Rev 42)](https://github.com/KS10FPGA/KS10FPGA/wiki/ks10_manual_rd42.pdf)</a>

# DEC KS10 Documentation

The KS10 Hardware Documents (schematics) are available from:
[http://www.bitsavers.org/pdf/dec/pdp10/KS10/](http://www.bitsavers.org/pdf/dec/pdp10/KS10/)

KS10 Software is available from:
[http://pdp-10.trailing-edge.com/](http://pdp-10.trailing-edge.com/)
