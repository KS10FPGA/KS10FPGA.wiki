The KS10 FPGA includes an a Disk Controller that is register compatible with the RH11 Massbus Disk Controller. This disk controller 'front-ends' a single Secure Digital High-Capacity (SDHC) disk card interface that emulates an array of 8 RP06 Disk Drives.

A block diagram of the RH11 Disk Controller and the RP06 Disk Drive emulator is illustrated below.

<p align="center">
<img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/RH11.png"/>
</p>

Unlike some of the other KS10 circuitry, the RH11 controller in the KS10 FPGA deviates significantly from the DEC RH11 design.  The design uses modern inexpensive solid state Secure Digital High Capacity (SDHC) media for the disk drives.  The design is fully parameterized to support the implementation of varying sized (and geometry) of disk drives.  It can be conditionally compiled to support the the following disk drive types:

<ul>
   <li>RP04</li>
   <li>RP05</li>
   <li>RP06</li>
   <li>RP07</li>
   <li>RM03</li>
   <li>RM05</li>
   <li>RM80</li>
</ul>

Having said that, only the RP06 has received any testing at all.  The RMxx series disks will probably require a little tweaking.  I don't have any good diagnostics for the other disk drives.

The RP06 Disk can be conditionally compiled in one of two modes: "fast and loose" and "slow but accurate". The "slow but accurate" mode is required to pass many of the DSRPA diagnostics. In this mode, the FPGA simulates head motion (seek times), disk rotation (search times), and data transfer rates. The "fast and loose" mode just uses the SD Card with very little external delays. That seems to be good enough for everything but everything except the diagnostics and is consistent with the SIMH implementation. 

## Status

The RH11 Massbus Controller and RP06 Disk array appears to be working.  I built an RP06 Reliability Exerciser and Diagnostic Pack (RED Pack) from the <a href="http://pdp-10.trailing-edge.com/tapes/red405a2.tap.bz2">tape image</a> in SIMH and copied the disk image to the Secure Digital (SDHC) Card.  To my complete surprise, I can actually navigate around the Tops-20 RP06 Red Pack disk and successfully execute many of the tests successfully.  The RED Pack was used to "demonstrate to the customer, the forty-eight hour Hardware Reliability portion of System Acceptance" - so it is a very useful hardware debugging aid.  A transcript from the TTY has been captured in the document entitled <a href="http://www.techtravels.org/KS10FPGA/Exploring the REDPACK rd00.pdf">Exploring the REDPACK.pdf</a>.

The diagnostic status of the RH11 and RP06 is summarized below:

<pre>
                           DIAGNOSTIC                            SIM   TARGET
---------------------------------------------------------------- ----   ----
DSRPAC0 DECSYSTEM 2020 KS10/RH11 - RP06 BASIC DEVICE DIAGNOSTIC  <span style="color: #00b050">Pass</span>   <span style="color: #00b050">Pass*</span>
DSRMB0  DECSYSTEM 2020 RH11 - RM03/RP06 - RELIABILITY DIAGNOSTIC <span style="color: #ff0000">????</span>   <span style="color: #ff0000">????*</span>
</span>
</pre>

\* Includes expected failures because the RP06 Diagnostic Mode is not fully implemented.  The RP06 Diagnostic Mode is only used by the diagnostic program and is not required for any of the Monitor programs.



