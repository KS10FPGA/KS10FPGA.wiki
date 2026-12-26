<!--
Copyright 2023 Rob Doyle
SPDX-License-Identifier: GPL-2.0
-->

<h1>The KS10 FPGA Project</h1>

<p>The Digital Equipment Corporation (DEC) KS10 was a low cost implementation
  of the popular PDP-10 mainframe computer.
  I learned to how to program computers while typing on a VT52 on the
  Penn State KA10 - and I’ve always wanted to own a PDP-10.
  That'll never happen, but maybe I can build my own...
</p>

<p>Some photos of a KS10 are illustrated below:</p>

<table align="center">
  <td>
    <p align="center">
      <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/ks10.png" width="317" height="593"><br>
      <b>The DEC KS10</figcaption></b><br>
      <b>(Photo from LCM)</b>
    </p>
  </td>
  <td>
    <p align="center">
      <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/ks10-open.png" width="317" height="593"><br>
      <b>The DEC KS10 with Covers Removed</b><br>
      <b>(Photo from RICM)</b>
    </p>
  </td>
</table>

<!--
<p align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/mini_itx.png" width="375" height="106"><br>
  <b>KS10 FPGA in Mini-ITX chassis</b>
</p>
-->

<h2>Project Goals</h1>

<p>The goal of this project is to re-implement the DEC KS10 using
  modern components and technology.
  It is intended that this will closely, but not exactly, replicate the
  KS10 design in FPGA hardware.  I have no desire to exactly replicate
  the KS10 timing: there are too many places where the logic is
  difficult to replicate.
  The DEC KS10 used a lot of asynchronous parts (asynchronous memory,
  asynchronous logic, FIFOs/SILOs, one-shots, delay lines, RC delays,
  etc) that don't map very well to modern components - especially FPGAs.
  I've elected to redesign circuitry as necessary to use the FPGA
  resources.
  This project <em>will</em> retain microcode compatibility with the
  DEC KS10.
</p>

<h2>The DEC KS10</h1>

<p>The DEC KS10 was implemented in 1978 using AMD am29xx TTL bit-slice
  device and 74LSxx SSI and MSI devices.
  The DEC KS10 had a 6.66 MHz clock cycle.
</p>

<p>The DEC KS10 consisted of the following circuit boards:
  <ul>
    <li>4 board CPU set</li>
    <li>Console based on Intel 8080 microprocessor</li>
    <li>Memory Controller</li>
    <li>8 Memory boards (64K x 36 with ECC)</li>
    <li>2 (or more) Unibus Adapters containing:</li>
    <ul>
      <li>Disk IO (RH11/RP)</li>
      <li>Tape Unit (RH11/TM03/TU)</li>
      <li>TTY IO (DZ11)</li>
    </ul>
    <li>Power Supply</li>
  </ul>
</p>

<p>In addition to implementing these basic functions, the KS10
  FPGA implements the following Unibus peripherals:
  <ul>
    <li>Synchronous COM Unit (DUP11)</li>
    <li>General Purpose Processor (KMC11)</li>
    <li>Printer controller and printer (LP20/LP26)</li>
    <li>TCU-150 Timing Control Unit</li>
    <li>3rd Unibus Adapter (UBA4)</li>
    <li>Unibus Exercisers</li>
  </ul>
</p>

<p>
  The CPU, Console, Memory Controller, and Unibus Adapters boards
  are all interconnected by the KS10 backplane bus.
</p>

<p>
  The DUP11 and KMC11 have been grouped together such that the two
  units can operate as a simple DECNET router. This has been
  joined to a pyDecNet router which interfaces to other PDP-11 
  equipment. Files can be transferred back and forth.
</p>

<h2>The KS10 FPGA</h1>

<p>The Console Processor and the entire KS10 Central Processing Unit
  (CPU) is implemented in a single Intel Cyclone 5 System on a Chip (SoC)
  Field Programmable Gate Array (FPGA).
  In addition to the FPGA, this SoC includes a dual core ARM processor
  which provides the platform for the Console Processor and provides
  capabilities for modern networking.
  The FPGA is firmware is written in Verilog and currently consists of
  about 33,000 lines of code plus comments.
  The Console Software is multi-threaded Linux application that is
  written in C++.
</p>

<p>The KS10 FPGA peripherals are significantly different than the
  legacy DEC KS10 peripherals.
  Modern peripherals like Secure Digital High-Capacity (SDHC) solid-state
  disk drives replace the Moving Head RP06 disk drives and TU77
  9-track magtape drives.
  Even though the physical devices are different, the original hardware
  interfaces have been retained.
  The disk drives use the same bits-on-disk formatting as the SIMH
  simulator so that files and disk images may be moved between SIMH
  and the target hardware without modification.
  Universal Serial Bus (USB) and Ethernet devices are provided in
  addition to standard legacy RS-232 devices.
</p>

<p>A block diagram of the KS10 FPGA is presented below:</p>

<p align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/ks10blk.png"><br>
  <b>KS10 FPGA Block Diagram</b>
</p>

<h2>KS10 FPGA Operation</h2>

<h3>KS10 FPGA TOPS-10 Operation</h3>

<p>The KS10 FPGA TOPS-10 Operation is available by reading:
  <a href="https://github.com/KS10FPGA/KS10FPGA/wiki/TOPS-10 Operation.md">
    TOPS-10 Operation.
  </a>
</p>

<h3>KS10 FPGA TOPS-20 Operation</h3>

<p>The KS10 FPGA TOPS-20 Operation is available by reading:
  <a href="https://github.com/KS10FPGA/KS10FPGA/wiki/TOPS-20 Operation.md">
    TOPS-20 Operation.
  </a>
</p>

<h2>KS10 FPGA Status</h2>

<pre>
DSKAAA0 DECSYSTEM 2020 BASIC INSTRUCTION DIAGNOSTIC ( 1) . . . . . . . . . . . . <a href="https://github.com/KS10FPGA/KS10FPGA/wiki/DSKAA.md">Pass</a>
DSKABA0 DECSYSTEM 2020 BASIC INSTRUCTION DIAGNOSTIC ( 2) . . . . . . . . . . . . <a href="https://github.com/KS10FPGA/KS10FPGA/wiki/DSKAB.md">Pass</a>
DSKACA0 DECSYSTEM 2020 BASIC INSTRUCTION DIAGNOSTIC ( 3) . . . . . . . . . . . . <a href="https://github.com/KS10FPGA/KS10FPGA/wiki/DSKAC.md">Pass</a>
DSKADA0 DECSYSTEM 2020 BASIC INSTRUCTION DIAGNOSTIC ( 4) . . . . . . . . . . . . <a href="https://github.com/KS10FPGA/KS10FPGA/wiki/DSKAD.md">Pass</a>
DSKAEA0 DECSYSTEM 2020 BASIC INSTRUCTION DIAGNOSTIC ( 5) . . . . . . . . . . . . <a href="https://github.com/KS10FPGA/KS10FPGA/wiki/DSKAE.md">Pass</a>
DSKAFA0 DECSYSTEM 2020 BASIC INSTRUCTION DIAGNOSTIC ( 6) . . . . . . . . . . . . <a href="https://github.com/KS10FPGA/KS10FPGA/wiki/DSKAF.md">Pass</a>
DSKAGA0 DECSYSTEM 2020 BASIC INSTRUCTION DIAGNOSTIC ( 7) . . . . . . . . . . . . <a href="https://github.com/KS10FPGA/KS10FPGA/wiki/DSKAG.md">Pass</a>
DSKAHA0 DECSYSTEM 2020 BASIC INSTRUCTION DIAGNOSTIC ( 8) . . . . . . . . . . . . <a href="https://github.com/KS10FPGA/KS10FPGA/wiki/DSKAH.md">Pass</a>
DSKAIA0 DECSYSTEM 2020 BASIC INSTRUCTION DIAGNOSTIC ( 9) . . . . . . . . . . . . <a href="https://github.com/KS10FPGA/KS10FPGA/wiki/DSKAI.md">Pass</a>
DSKAJA0 DECSYSTEM 2020 BASIC INSTRUCTION DIAGNOSTIC (10) . . . . . . . . . . . . <a href="https://github.com/KS10FPGA/KS10FPGA/wiki/DSKAJ.md">Pass</a>
DSKAKA0 DECSYSTEM 2020 BASIC INSTRUCTION DIAGNOSTIC (11) . . . . . . . . . . . . <a href="https://github.com/KS10FPGA/KS10FPGA/wiki/DSKAK.md">Pass</a>
DSKALA0 DECSYSTEM 2020 BASIC INSTRUCTION DIAGNOSTIC (12) . . . . . . . . . . . . <a href="https://github.com/KS10FPGA/KS10FPGA/wiki/DSKAL.md">Pass</a>
DSKAMA0 DECSYSTEM 2020 BASIC INSTRUCTION DIAGNOSTIC (13) . . . . . . . . . . . . <a href="https://github.com/KS10FPGA/KS10FPGA/wiki/DSKAM.md">Pass</a>
DSKBAA0 DECSYSTEM 2020 BASIC INSTRUCTION RELIABILITY DIAGNOSTIC  . . . . . . . . <a href="https://github.com/KS10FPGA/KS10FPGA/wiki/DSKBA.md">Pass</a>
DSKCAA0 DECSYSTEM 2020 ADVANCED INSTRUCTION DIAGNOSTIC (1) . . . . . . . . . . . <a href="https://github.com/KS10FPGA/KS10FPGA/wiki/DSKCA.md">Pass</a>
DSKCBA0 DECSYSTEM 2020 ADVANCED INSTRUCTION DIAGNOSTIC (2) . . . . . . . . . . . <a href="https://github.com/KS10FPGA/KS10FPGA/wiki/DSKCB.md">Pass</a>
DSKCCA0 DECSYSTEM 2020 ADVANCED INSTRUCTION DIAGNOSTIC (3) . . . . . . . . . . . <a href="https://github.com/KS10FPGA/KS10FPGA/wiki/DSKCc.md">Pass</a>
DSKCDA0 DECSYSTEM 2020 ADVANCED INSTRUCTION DIAGNOSTIC (4) . . . . . . . . . . . <a href="https://github.com/KS10FPGA/KS10FPGA/wiki/DSKCD.md">Pass</a>
DSKCEA0 DECSYSTEM 2020 ADVANCED INSTRUCTION DIAGNOSTIC (5) . . . . . . . . . . . <a href="https://github.com/KS10FPGA/KS10FPGA/wiki/DSKCE.md">Pass</a>
DSKCFC0 DECSYSTEM 2020 ADVANCED INSTRUCTION DIAGNOSTIC (6) . . . . . . . . . . . <a href="https://github.com/KS10FPGA/KS10FPGA/wiki/DSKCF.md">Pass</a>
DSKCGB0 DECSYSTEM 2020 ADVANCED INSTRUCTION DIAGNOSTIC (7) . . . . . . . . . . . <a href="https://github.com/KS10FPGA/KS10FPGA/wiki/DSKCG.md">Pass</a>
DSKDAB0 DECSYSTEM 2020 CPU AND MEMORY RELIABILITY DIAGNOSTIC . . . . . . . . . . <a href="https://github.com/KS10FPGA/KS10FPGA/wiki/DSKDA.md">Pass</a>
DSKEAA0 DECSYSTEM 2020 PAGING HARDWARE DIAGNOSTIC  . . . . . . . . . . . . . . . <a href="https://github.com/KS10FPGA/KS10FPGA/wiki/DSKEA.md">Pass</a>
DSKEBA0 KS10 - CACHE DIAGNOSTIC  . . . . . . . . . . . . . . . . . . . . . . . .   <a href="https://github.com/KS10FPGA/KS10FPGA/issues/37">Pass *</a>
DSKECB0 KS10 - KL-PAGING DIAGNOSTIC  . . . . . . . . . . . . . . . . . . . . . . <a href="https://github.com/KS10FPGA/KS10FPGA/wiki/DSKEC.md">Pass</a>
DSKFAA0 DECSYSTEM 2020 INSTRUCTION TIMING DIAGNOSTIC . . . . . . . . . . . . . . <a href="https://github.com/KS10FPGA/KS10FPGA/wiki/DSKFA.md">Pass</a>
DSDUAB0 DSDUA DECSYSTEM 2020 DUP-11 DIAGNOSTICS  . . . . . . . . . . . . . . . . <a href="https://github.com/KS10FPGA/KS10FPGA/wiki/DSDUA.md">Pass</a>
DSDZAB0 DECSYSTEM 2020 DZ11 ASYNC. LINE MUX DIAGNOSTICS (DSDZA). . . . . . . . . <a href="https://github.com/KS10FPGA/KS10FPGA/wiki/DSDZA.md">Pass</a>
DSKMAA0 DECSYSTEM 2020 KMC11 DIAGNOSTICS . . . . . . . . . . . . . . . . . . . . <a href="https://github.com/KS10FPGA/KS10FPGA/wiki/DSKMA.md">Pass</a>
DSLPA   DECSYSTEM 2020 LINE PRINTER DIAGNOSTIC [DSLPA] . . . . . . . . . . . . . <a href="https://github.com/KS10FPGA/KS10FPGA/wiki/DSLPA.md">Pass</a>
DSLTA   DECSYSTEM 2020 TELETYPE TEST . . . . . . . . . . . . . . . . . . . . . . <a href="https://github.com/KS10FPGA/KS10FPGA/wiki/DSLTA.md">Pass</a>
DSMMAB0 DECSYSTEM 2020 KS10 1024K MEMORY DIAGNOSTIC (DSMMA)  . . . . . . . . . . <a href="https://github.com/KS10FPGA/KS10FPGA/wiki/DSMMA.md">Pass</a>
DSMMBA0 DECSYSTEM 2020 BLT/FLOATING 1-0 MEMORY EXERCISER TEST (DSMMB)  . . . . . <a href="https://github.com/KS10FPGA/KS10FPGA/wiki/DSMMB.md">Pass</a>
DSMMCB0 DECSYSTEM 2020 FAST AC DIAGNOSTIC (DSMMC)  . . . . . . . . . . . . . . . <a href="https://github.com/KS10FPGA/KS10FPGA/wiki/DSMMC.md">Pass</a>
DSMMDC0 DECSYSTEM 2020 MEMORY DIAGNOSTIC (DSMMD) . . . . . . . . . . . . . . . . <a href="https://github.com/KS10FPGA/KS10FPGA/wiki/DSMMD.md">Pass</a>
DSRMB   DECSYSTEM 2020 RH11 - RM03/RP06 - RELIABILITY DIAGNOSTIC . . . . . . . . <a href="https://github.com/KS10FPGA/KS10FPGA/wiki/DSRMB.md">Pass</a>
DSRPAC0 DECSYSTEM 2020 RP06-RH11 BASIC DRIVE DIAGNOSTIC [DSRPA]  . . . . . . . . <a href="https://github.com/KS10FPGA/KS10FPGA/wiki/DSRPA.md">Pass</a>
DSTUA   DECSYSTEM 2020 RH11-TM02/03-TU45/TU77 BASIC DEVICE DIAGNOSTIC (DSTUA)  . <a href="https://github.com/KS10FPGA/KS10FPGA/wiki/DSTUA.md">Pass</a>  
DSTUB   DECSYSTEM 2020 RH11-TM02/03-TU16/TU45/TU77 RELIABILITY DIAGNOSTIC(DSTUB) <a href="https://github.com/KS10FPGA/KS10FPGA/wiki/DSTUB.md">Pass</a>
DSUBAC0 DECSYSTEM 2020 UNIBUS ADAPTER EXERCISER  [ DSUBA ] . . . . . . . . . . . <a href="https://github.com/KS10FPGA/KS10FPGA/wiki/DSUBA.md">Pass</a>
</pre>

<p>Add DSRHA</p>
<p>DSCDA - paper tape reader</p>
<p>DSPCA/DSPCB - PCL20 Analyzer</p>
<p>DSRMA - RM03</p>

<p>
  * This includes expected failures because the cache is not implemented.
  The FPGA main memory uses very fast Synchronous SRAM that can perform
  reads and writes in a single CPU clock cycle - just like a cache.
</p>

<h2>DEC KS10 Documentation</h1>

<p>The KS10 Hardware Documents (schematics) are available from:
  <a href="http://www.bitsavers.org/pdf/dec/pdp10/KS10/">
    http://www.bitsavers.org/pdf/dec/pdp10/KS10/
  </a>
</p>

<p>The KS10 Software is available from:
  <a href="http://pdp-10.trailing-edge.com/">
    http://pdp-10.trailing-edge.com/
  </a>
</p>

<p>The latest revision of the KS10 FPGA Processor Manual is available from:
  <a href="https://github.com/KS10FPGA/KS10FPGA/wiki/ks10_manual_rd47.pdf">
    KS10 FPGA Processor Manual (Rev 47).
  </a>
  Please note that the Processor Manual is not actively maintained as most
  of the documentation has been shifted to this WIKI.
</p>