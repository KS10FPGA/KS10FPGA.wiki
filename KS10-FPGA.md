<!--
Copyright 2023 Rob Doyle
SPDX-License-Identifier: GPL-2.0
-->

<h1>KS10: The KS10 FPGA Block Diagram</h1>

<p>
  The KS10 FPGA consists of the KS10 CPU, Memory Subsystem,
  Console Subsystem, and some IO Bus Bridges.
</p>

<p>
  IO Bus Bridge #1 supports a single RH-11 Massbus Controller
  attached to 8x RP06 Disk Drives. This interface was generally
  limited to this single peripheral because of Unibus performance
  issues.
</p>

<p>
  IO Bus Bridge #2 was not originally implementable because
  of a KS10 backplane design limitation. This could be fixed
  in the KS10 FPGA, but no software would support it.
</p>

<p>
  IO Bus Bridge #3 supports the bulk of the peripherals including:
  <ul>
    <li>a RH11 Massbus Controller attached to 8x TM03/TU77 Tape Drives, and</li>
    <li>a DZ-11 8-Port Terminal Multiplexer, a LP20 Line Printer Controller, and</li>
    <li>a DUP11 Communications Controller,and</li>
    <li>a KMC11 General Purpose Microcontroller.</li>
  </ul>
</p>

<p>
  IO Bus Bridge #4 supports 4x Unibus Exercisers which are used
  to test the IO Bridge (UBA) implementation.
</p>

<p>Note: UBA1, UBA3, and UBA4 are testable by the DSUBA diagnostic.</p>

<p>The block diagram of the KS10 FPGA System is illustrated below:</p>

<p align="center">
  <img src="images/KS10blk.png"/><br>
  <b>KS10: FPGA Block Diagram</b>
</p>

<p>
  Each of the major blocks has an independent wiki page which
  describes its design and operation.
</p>
