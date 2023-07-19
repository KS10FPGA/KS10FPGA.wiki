<!--
Copyright 2023 Rob Doyle
SPDX-License-Identifier: GPL-2.0
-->

# Massbus Disk Controller (RP)

This Massbus Disk Controller provides an Massbus interface to 8 Disk Drives. A
block diagram of the RH11 Massbus Interface and the Massbus Disk Controller is
illustrated below:

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/rpxx/Massbus_disk_controller.png"></p>

Unlike a genuine DEC Massbus-based system whereas each disk drive has an
independent Massbus interface and has independent rotating storage media;
the implementation in the KS10 FPGA shares the Massbus interface and uses
a single modern inexpensive solid state Secure Digital High Capacity (SDHC)
as the storage media for all 8 disk drives.

Although the term "Massbus" is used above, the Massbus implementation in
the KS10 FPGA barely resembles a DEC Massbus implementation although it
serves exactly the same purpose. The Massbus interface differs in the
following areas:

<ul>
  <li>Data paths in the KS10 FPGA are not tristate or bi-directional and
      are 36-bits wide. There is a separate data path for data going to the
      Massbus device and for data coming from the Massbus device.
  </li>
  <li>The interface is fully synchronous and operates at the CPU clock speed.
      It is much faster than Massbus.
  </li>
  <li>Massbus register addressing is retained.</li>
  <li>Control bus and data bus parity is not implemented.</li>
</ul>

While the picture above shows RP06 drives, the disk controller is fully
parameterized to support the implementation of varying sized (and geometry)
disk drives and <em>can</em> control any type of supported disk drives.
Having said that, only the RP06 has received any testing at all.

The Massbus Disk Controller can be conditionally compiled to support the
following disk drive types:

<ul>
  <li>RP04</li>
  <li>RP05</li>
  <li>RP06</li>
  <li>RP07</li>
  <li>RM03</li>
  <li>RM05</li>
  <li>RM80</li>
</ul>

Note: the RMxx series disks will probably require some design changes to fully
support and I'm only aware of diagnostics for the RP06 and the RM03.

## Massbus Disk Controller Implementation

In the block diagram above, the Massbus Controller Interface provides the
interface to the Massbus. The interface selects one of the disk drives and it
multiplexes status responses and data from the selected disk drive back onto
the Massbus.

Each disk drive simulates rotational latency and seek timing. Each disk drive
maintains a notion of the current ‘head position’ and will simulate a delay
that would appropriate for a disk drive as the heads are moved to different
tracks or sectors based on the command inputs. This can be accomplished with
varying degrees of precision: it goes without saying that the Secure Digital
(SD) disk chip has zero seek delay and zero rotational latency. This is done
strictly for compatibility with the original disk systems. Some experimentation
will be required to determine if this simulation fidelity is required, or not.
When a command is issued, the disk drive determines if the command requires
access to the SD Card storage media. If access to the SD Card is required,
the disk drive calculates a 32-bit Linear Sector Address for the SD Card
based on the Cylinder, Head, and Sector. Lastly the disk issues a request
to access the SD Card after the seek and search timing delays have expired.

The Disk Completion Monitor arbitrates between the various requests to
access the SD Card.

The SD Card Interface State Machine configures the SD Card and performs
read, write, and write-check operations.

## Disk Parameters

These disk geometries are summarized as follows:

<table border="1" align="center">
  <thead>
    <col width="200">
    <col width="80">
    <col width="80">
    <col width="80">
    <col width="80">
    <col width="80">
    <col width="80">
    <tr>
      <td colspan="7"><p align="center"><b>Common PDP-10 Disk Parameters</b></p></td>
    </tr>
    <tr>
      <td><p align="center"><b>Parameter</b></p></td>
      <td><p align="center"><b>RM02/RM03</b></p></td>
      <td><p align="center"><b>RM05</b></p></td>
      <td><p align="center"><b>RM80</b></p></td>
      <td><p align="center"><b>RP04/RP05</b></p></td>
      <td><p align="center"><b>RP06</b></p></td>
      <td><p align="center"><b>RP07</b></p></td>
    </tr>
  </thead>
  <tr>
    <td><p align="center">36-bit Words per Sector</p></td>
    <td><p align="center">128</td>
    <td><p align="center">128</td>
    <td><p align="center">128</td>
    <td><p align="center">128</td>
    <td><p align="center">128</td>
    <td><p align="center">128</td>
  </tr>
  <tr>
    <td><p align="center">Sector per Track</p></td>
    <td><p align="center">30</p></td>
    <td><p align="center">30</p></td>
    <td><p align="center">30</p></td>
    <td><p align="center">20</p></td>
    <td><p align="center">20</p></td>
    <td><p align="center">43</p></td>
  </tr>
  <tr>
    <td><p align="center">Tracks per Cylinder</p></td>
    <td><p align="center">5</p></td>
    <td><p align="center">19</p></td>
    <td><p align="center">14</p></td>
    <td><p align="center">19</p></td>
    <td><p align="center">19</p></td>
    <td><p align="center">32</p></td>
  </tr>
  <tr>
    <td><p align="center">Cylinders per Pack<br>(Including FE cylinders)</p></td>
    <td><p align="center">823</p></td>
    <td><p align="center">823</p></td>
    <td><p align="center">559</p></td>
    <td><p align="center">411</p></td>
    <td><p align="center">815</p></td>
    <td><p align="center">630</p></td>
  </tr>
  <tr>
    <td><p align="center">PDP10 Disk Size (words)</p></td>
    <td><p align="center">15,801,600</p></td>
    <td><p align="center">60,046,080</p></td>
    <td><p align="center">30,051,840</p></td>
    <td><p align="center">19,991,040</p></td>
    <td><p align="center">39,641,600</p></td>
    <td><p align="center">110,960,640</p></td>
  </tr>
  <tr>
    <td><p align="center">SIMH Disk Size (bytes)</p></td>
    <td><p align="center">126,412,800</p></td>
    <td><p align="center">480,368,640</p></td>
    <td><p align="center">240,414,720</p></td>
    <td><p align="center">159,928,320</p></td>
    <td><p align="center">317,132,800</p></td>
    <td><p align="center">887,685,120</p></td>
  </tr>
</table>

See <a href="https://groups.google.com/forum/#!msg/alt.sys.pdp10/PmbYHKCUqmY/TRIFBkROulsJ">this discussion</a>
regarding TOPS-10 and Tops-20 support of the RP07.

The disk type is altered by modifying the 'condition compiles' in the Verilog
code. Right now, only the RP06 has received any testing at all.  The other disk
types will be tested at a later time.

## Compatibility between Massbus Disk Drives and the SD Card

The SD Card is actually a pretty good match to the Massbus disk drives of the
day. Compatibility issues between the disk drives and SD Card storage will be
discussed in the following sections.

### Sector Size

As background, the DEC PDP-10 Massbus disks all used 128 36-bit words per
sector.

The SD Card, by default, supports a 512-byte sector size. The mapping between
the two different types of storage media is important to understand.

As with SIMH, the KS10 FPGA stores the 36-bit data in an 64-bit (8-byte) data
word. It is a simple calculation to show that a sector of PDP-10 disk storage
requires exactly 1024 bytes of SD Card storage. Therefore each sector of the
Massbus disk requires exactly two sectors of SD storage.

Thus the mapping between PDP-10 disk sectors and SD Card sectors is straight
forward.

### Sector Addressing

Massbus disks used Cylinder, Track, and Sector addressing while the SD Card
uses a 32-bit Linear Sector Address.

The Massbus Disk controller in the FPGA simply calculates the Linear Sector
Address based on the Cylinder, Track, and Sector address using the following
equation:

<pre>
   Linear Sector Address = ((((C * N<sub>H</sub>) + T) * N<sub>S</sub>) + S) * 2

   Where:

     C = Requested Cylinder from the Desired Cylinder (RPDC) Register
     T = Track/Surface/Head from the Disk Address (RPDA) Register
     S = Sector from the Disk Address (RPDA) Register
     N<sub>H</sub> = Number of Heads (RP06=19)
     N<sub>S</sub> = Number of Sectors per Cylinder (RP06=20)
</pre>

<!--
Old image
<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/rpxx/linear_sector_address.png"></p>
-->

Note, in the case of the RP06, the constant N<sub>H</sub> is 19 and the
constant N<sub>S</sub> is 20. The multiplication by these two constants is
troublesome but not impossible. The KS10 FPGA implements this algorithm
using a state machine and repeated additions. Because the Massbus Disk
Controller simulates disk motion, there are a lot of clock cycles available
to perform repeated additions to implement this equation.

The linear sector addressing used by the KS10 FPGA exactly matches the mapping
used by SIMH, although SIMH uses byte offsets (<code>off_t</code>) applied to
the <code>lseek()</code> function.

### Data Transfer Rates

The RP06 disk drive spins at 3600 RPM (or 60 rotations per second).

In 18-bit mode, a track of data contains 20 sectors. Each sector contains 672
bytes of header plus data. Therefore the data transfer rate of the RP06 in
18-bit mode can be calculated to be 806,400 bytes per second.

In 16-bit mode, a track of data contains 22 sectors. Each sector contains 608
bytes of header plus data. Therefore the data transfer rate of the RP06 in
16-bit mode is calculated to be 802,560 bytes per second.

These calculations are consistent with the advertised data transfer rate
of 806,000 bytes per second that is documented in the
<a href="http://www.bitsavers.org/www.computer.museum.uq.edu.au/pdf/Memorex%20677-01%20DEC%20and%20677-51%20DEC%20Disc%20Storage%20Drives%20Technical%20Manual.pdf">
Memorex 677 Disc Storage Device Technical Manual</a> in Section 1.1.1.

The SD Card interface is clocked at a rate that is relatively consistent
with the transfer rate of the disk drive.

### Seek time and Search Time

The SD Card has no inherent seek time (head motion) or search time
(rotational latency). These delays are emulated (added) by the FPGA firmware.

The Massbus Disk Controller can be conditionally compiled in one of two modes:
"fast and loose" or "slow but accurate". The "slow but accurate" mode is
required to pass many of the DSRPA diagnostics. In this mode, the FPGA simulates
head motion (seek times), disk rotation (search times), and data transfer rates.
The "fast and loose" mode just uses the SD Card with very little external
delays. That seems to be good enough for everything but everything except the
diagnostics and is consistent with the SIMH implementation.

### Partial Reads and Writes

A Massbus disk drive always reads full sectors. On writes, a Massbus disk drive
may be presented a partial sector of data. In that case, the remainder of the
sector is filled with zero. The FPGA firmware fills the SD Card with zeros on
partial writes as appropriate.

### The RP06 Disk in Detail

As an example, the RP06 has 5 platters.  Each platter has 4 heads - which is a
bit unusual in that each surface of the platter has two heads.  One of the
heads is a dedicated servo track therefore there are only 19 tracks available
for data storage.

The RP06 has 20 sectors per track in an 18-bit mode and has 22 sectors per
track in a 16-bit mode.  Currently, the KS10 FPGA can only read/write data in
an 18-bit mode; the 16-bit mode is only partly implemented as required for the
DSRPA diagnostics.

The RP06 has 815 cylinders, 19 tracks per cylinder, and 20 sectors per track.
The last 5 cylinders are dedicated to maintenance and are not used by the
operating systems.

<p align="center">Massbus Disk Addressing</p>
<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/rpxx/disk_addresssing.png"></p>

## Device Registers Summary

Each of the individual disk drives maintains its own state.  In this context,
that device state includes everything that would normally be associated with
the physical disk drive.  That device state includes the following registers:

<table border="1" align="center">
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="300">
    <tr>
      <td colspan="6"><p align="center"><b>RPxx Device Registers</b></p></td>
    </tr>
    <tr>
      <td><p align="center"><b>Unibus Address</b></p></td>
      <td><p align="center"><b>Massbus Address<br>(Octal)</b></p></td>
      <td><p align="center"><b>RP Register Name</b></p></td>
      <td><p align="center"><b>RM Register Name</b></p></td>
      <td><p align="center"><b>R/W</b></p></td>
      <td><p align="center"><b>Register Description</b></p></td>
    </tr>
  </thead>
  <tr>
    <td><p align="center">776700</p></td>
    <td><p align="center">0</p></td>
    <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Disk-Controller-(RP)#rpxx-control-and-status-1-register-rpcs1">RPCS1</a></p></td>
    <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Disk-Controller-(RP)#rpxx-control-and-status-1-register-rpcs1">RMCS1</a></p></td>
    <td><p align="center">R/W</p></td>
    <td><p>Control and Status Register #1</p></td>
  </tr>
  <tr>
    <td><p align="center">776702</p></td>
    <td><p align="center">-</p></td>
    <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/RH11-Massbus-Controller#rh11-word-count-rhwc-register">RPWC</a></p></td>
    <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/RH11-Massbus-Controller#rh11-word-count-rhwc-register">RMWC</a></p></td>
    <td><p align="center">R/W</p></td>
    <td><p>Word Count Register</p></td>
  </tr>
  <tr>
    <td><p align="center">776704</p></td>
    <td><p align="center">-</p></td>
    <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/RH11-Massbus-Controller#rh11-bus-address-rhba-register">RPBA</a></p></td>
    <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/RH11-Massbus-Controller#rh11-bus-address-rhba-register">RMBA</a></p></td>
    <td><p align="center">R/W</p></td>
    <td><p>Bus Address Register</p></td>
  </tr>
  <tr>
    <td><p align="center">776706</p></td>
    <td><p align="center">5</p></td>
    <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Disk-Controller-(RP)#rpxx-disk-address-register-rpda">RPDA</a></p></td>
    <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Disk-Controller-(RP)#rpxx-disk-address-register-rpda">RMDA</a></p></td>
    <td><p align="center">R/W</td>
    <td><p align="left">Disk Address Register</p></td>
  </tr>
  <tr>
    <td><p align="center">776710</p></td>
    <td><p align="center">-</p></td>
    <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/RH11-Massbus-Controller#rh11-control-and-status-2-rhcs2-register">RHCS2</a></p></td>
    <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/RH11-Massbus-Controller#rh11-control-and-status-2-rhcs2-register">RMCS2</a></p></td>
    <td><p align="center">R/W</td>
    <td><p>Control and Status Register #2</p></td>
  </tr>
  <tr>
    <td><p align="center">776712</p></td>
    <td><p align="center">1</p></td>
    <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Disk-Controller-(RP)#rpxx-drive-status-register-rpds">RPDS</a></p></td>
    <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Disk-Controller-(RP)#rpxx-drive-status-register-rpds">RMDS</a></p></td>
    <td><p align="center">R</p></td>
    <td><p>Drive Status Register</p></td>
  </tr>
  <tr>
    <td><p align="center">776714</p></td>
    <td><p align="center">2</p></td>
    <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Disk-Controller-(RP)#rpxx-error-1-register-rper1">RPER1</a></p></td>
    <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Disk-Controller-(RP)#rpxx-error-1-register-rper1">RMER1</a></p></td>
    <td><p align="center">R/W</p></td>
    <td><p>Error Register #1 Register</p></td>
  </tr>
  <tr>
    <td><p align="center">776716</p></td>
    <td><p align="center">4</p></td>
    <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Disk-Controller-(RP)#rpxx-attention-summary-register-rpas">RPAS</a></p></td>
    <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Disk-Controller-(RP)#rpxx-attention-summary-register-rpas">RMAS</a></p></td>
    <td><p align="center">R/W</p></td>
    <td><p>Attention Summary Register</p></td>
  </tr>
  <tr>
    <td><p align="center">776720</p></td>
    <td><p align="center">7</p></td>
    <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Disk-Controller-(RP)#rpxx-look-ahead-register-rpla">RPLA</a></p></td>
    <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Disk-Controller-(RP)#rpxx-look-ahead-register-rpla">RMLA</a></p></td>
    <td><p align="center">R</p></td>
    <td><p>Look Ahead Register</p></td>
  </tr>
  <tr>
    <td><p align="center">776724</p></td>
    <td><p align="center">3</p></td>
    <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Disk-Controller-(RP)#rpxx-maintenance-register-rpmr">RPMR</a></p></td>
    <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Disk-Controller-(RP)#rpxx-maintenance-register-rpmr">RMMR1</a></p></td>
    <td><p align="center">R/W</p></td>
    <td><p>Maintenance Register</p></td>
  </tr>
  <tr>
    <td><p align="center">776726</p></td>
    <td><p align="center">6</p></td>
    <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Disk-Controller-(RP)#rpxx-drive-type-register-rpdt">RPDT</a></p></td>
    <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Disk-Controller-(RP)#rpxx-drive-type-register-rpdt">RMDT</a></p></td>
    <td><p align="center">R</p></td>
    <td><p>Drive Type Register</p></td>
  </tr>
  <tr>
    <td><p align="center">776730</p></td>
    <td><p align="center">10</p></td>
    <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Disk-Controller-(RP)#rpxx-serial-number-register-rpsn">RPSN</a></p></td>
    <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Disk-Controller-(RP)#rpxx-serial-number-register-rpsn">RMSN</a></p></td>
    <td><p align="center">R</p></td>
    <td><p>Serial Number Register</p></td>
  </tr>
  <tr>
    <td><p align="center">776732</p></td>
    <td><p align="center">11</p></td>
    <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Disk-Controller-(RP)#rpxx-offset-register-rpof">RPOF</a></p></td>
    <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Disk-Controller-(RP)#rpxx-offset-register-rpof">RMOF</a></p></td>
    <td><p align="center">R/W</p></td>
    <td><p>Offset Register</p></td>
  </tr>
  <tr>
    <td><p align="center">776734</p></td>
    <td><p align="center">12</p></td>
    <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Disk-Controller-(RP)#rpxx-desired-cylinder-register-rpdc">RPDC</a></p></td>
    <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Disk-Controller-(RP)#rpxx-desired-cylinder-register-rpdc">RMDC</a></p></td>
    <td><p align="center">R/W</p></td>
    <td><p>Desired Cylinder Register</p></td>
  </tr>
  <tr>
    <td rowspan="2"><p align="center">776736</p></td>
    <td rowspan="2"><p align="center">13</p></td>
    <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Disk-Controller-(RP)#rpxx-current-cylinder-register-rpcc">RPCC</a></p></td>
    <td><p align="center">-</p></td>
    <td><p align="center">R</p></td>
    <td><p>Current Cylinder</p></td>
  </tr>
  <tr>
    <td><p align="center">-</p></td>
    <td><p align="center">RMHR</p></td>
    <td><p align="center">R</p></td>
    <td><p>Holding Register</p></td>
  </tr>
  <tr>
    <td rowspan="2"><p align="center">776740</p></td>
    <td rowspan="2"><p align="center">14</p></td>
    <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Disk-Controller-(RP)#rpxx-error-status-2-register-rper2">RPER2</a></p></td>
    <td><p align="center">-</p></td>
    <td><p align="center">R/W</p></td>
    <td><p align="left">Error Register #2</p></td>
  </tr>
  <tr>
    <td><p align="center">-</p></td>
    <td><p align="center">RMMR2</p></td>
    <td><p align="center">R</p></td>
    <td><p>Maintenance Register #2</p></td>
  </tr>
  <tr>
    <td rowspan="2"><p align="center">776742</p></td>
    <td rowspan="2"><p align="center">15</p></td>
    <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Disk-Controller-(RP)#rpxx-error-status-3-register-rper3">RPER3</a></p></td>
    <td><p align="center">-</p></td>
    <td><p align="center">R/W</p></td>
    <td><p>Error Register #3</p></td>
  </tr>
  <tr>
    <td><p align="center">-</p></td>
    <td><p align="center">RMER2</p></td>
    <td><p align="center">R/W</p></td>
    <td><p>Error Register #2</p></td>
  </tr>
  <tr>
    <td><p align="center">776744</p></td>
    <td><p align="center">16</p></td>
    <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Disk-Controller-(RP)#rpxx-error-position-register-rpec1">RPEC1</a></p></td>
    <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Disk-Controller-(RP)#rpxx-error-position-register-rpec1">RMEC1</a></p></td>
    <td><p align="center">R</p></td>
    <td><p>ECC Position Register</p></td>
  </tr>
  <tr>
    <td><p align="center">776746</p></td>
    <td><p align="center">17</p></td>
    <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Disk-Controller-(RP)#rpxx-error-pattern-register-rpec2">RPEC2</a></p></td>
    <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Disk-Controller-(RP)#rpxx-error-pattern-register-rpec2">RMEC2</a></p></td>
    <td><p align="center">R</p></td>
    <td><p>ECC Pattern Register</p></td>
  </tr>
</table>

## Register Set

### RPxx Control and Status #1 Register (RPCS1)

Some of the bits in the RPCS1 Register are implemented in the RH11 Controller
and some bits are implemented in the RPxx Device.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/rpxx/cs1.png"></p>
<p align="center">RPxx Control and Status Register #1 (RPCS1)</p>

<table border="1" align="center">
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="50">
    <col width="400">
    <tr>
      <td colspan="5"><p align="center"><b>RP Control and Status Register #1 (RPCS1) – IO Address 776700</b></p></td>
    </tr>
    <tr>
      <td><p align="center"><b>Bit(s)</b></p></td>
      <td><p align="center"><b>Mnemonic</b></p></td>
      <td><p align="center"><b>R/W</b></p></td>
      <td colspan="2"><p align="center"><b>Description</b></p></td>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><p align="center">15</p></td>
      <td><p align="center">SC</p></td>
      <td><p align="center">R</p></td>
      <td colspan="2" align="left"><p>See RH controller</p></td>
    </tr>
    <tr>
      <td><p align="center">14</p></td>
      <td><p align="center">TRE</p></td>
      <td><p align="center">R/W</p></td>
      <td colspan="2" align="left"><p>See RH controller</p></td>
    </tr>
    <tr>
      <td><p align="center">13</p></td>
      <td><p align="center">CPE</p></td>
      <td><p align="center">R</p></td>
      <td colspan="2" align="left"><p>See RH controller</p></td>
    </tr>
    <tr>
      <td><p align="center">12</p></td>
      <td><p align="center">0</p></td>
      <td><p align="center">R</p></td>
      <td colspan="2" align="left"><p>See RH controller</p></td>
    </tr>
    <tr>
      <td><p align="center">11</p></td>
      <td><p align="center">DVA</p></td>
      <td><p align="center">R</p></td>
      <td colspan="2" align="left">
        <p>Drive available</p>
        <p>Always read as '1'.</p>
      </td>
    </tr>
    <tr>
      <td><p align="center">10</p></td>
      <td><p align="center">PSEL</p></td>
      <td><p align="center">R/W</p></td>
      <td colspan="2" align="left"><p>See RH controller</p></td>
    </tr>
    <tr>
      <td><p align="center">9</p></td>
      <td><p align="center">A17</p></td>
      <td><p align="center">R/W</p></td>
      <td colspan="2" align="left"><p>See RH controller</p></td>
    </tr>
    <tr>
      <td><p align="center">8</p></td>
      <td><p align="center">A16</p></td>
      <td><p align="center">R/W</p></td>
      <td colspan="2" align="left"><p>See RH controller</p></td>
    </tr>
    <tr>
      <td><p align="center">7</p></td>
      <td><p align="center">RDY</p></td>
      <td><p align="center">R</p></td>
      <td colspan="2" align="left"><p>See RH controller</p></td>
    </tr>
    <tr>
      <td><p align="center">6</p></td>
      <td><p align="center">IE</p></td>
      <td><p align="center">R/W</p></td>
      <td colspan="2" align="left"><p>See RH controller</p></td>
    </tr>
    <tr>
      <td rowspan="24"><p align="center">5-1</p></td>
      <td rowspan="24"><p align="center">FUN</p></td>
      <td rowspan="24"><p align="center">R/W</p></td>
      <td colspan="2">
        <p>Controller Function</p>
        <p>FUN is only modified by writing to this field.</p>
        <p>FUN is <b>NOT</b> reset by either:
          <ol>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI]) or</li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR]).</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr>
      <td><p align="center"><b>Code<br>(octal)</b></p></td>
      <td><p align="center"><b>Description</b></p></td>
    </tr>
    <tr>
      <td><p align="center">00</p></td>
      <td><p>No operation</p></td>
    </tr>
    <tr>
      <td><p align="center">01</p></td>
      <td><p>Unload</p></td>
    </tr>
    <tr>
      <td><p align="center">02</p></td>
      <td><p>Seek</p></td>
    </tr>
    <tr>
      <td><p align="center">03</p></td>
      <td><p>Recalibrate</p></td>
    </tr>
    <tr>
      <td><p align="center">04</p></td>
      <td><p>Drive Clear</p></td>
    </tr>
    <tr>
      <td><p align="center">05</p></td>
      <td><p>Release</p></td>
    </tr>
    <tr>
      <td><p align="center">06</p></td>
      <td><p>Offset</p></td>
    </tr>
    <tr>
      <td><p align="center">07</p></td>
      <td><p>Return to center</p></td>
    </tr>
    <tr>
      <td><p align="center">10</p></td>
      <td><p>Read-in preset</p></td>
    </tr>
    <tr>
      <td><p align="center">11</p></td>
      <td><p>Pack acknowledge</p></td>
    </tr>
    <tr>
      <td><p align="center">12-13</p></td>
      <td><p>Illegal function(s)</p></td>
    </tr>
    <tr>
      <td><p align="center">14</p></td>
      <td><p>Search</p></td>
    </tr>
    <tr>
      <td><p align="center">15-23</p></td>
      <td><p>Illegal function(s)</p></td>
    </tr>
    <tr>
      <td><p align="center">24</p></td>
      <td><p>Write check data</p></td>
    </tr>
    <tr>
      <td><p align="center">25</p></td>
      <td><p>Write check header and data</p></td>
    </tr>
    <tr>
      <td><p align="center">26-27</p></td>
      <td><p>Illegal function(s)</p></td>
    </tr>
    <tr>
      <td><p align="center">30</p></td>
      <td><p>Write data</p></td>
    </tr>
    <tr>
      <td><p align="center">31</p></td>
      <td><p>Write header and data</p></td>
    </tr>
    <tr>
      <td><p align="center">32-33</p></td>
      <td><p>Illegal function(s)</p></td>
    </tr>
    <tr>
      <td><p align="center">34</p></td>
      <td><p>Read data</p></td>
    </tr>
    <tr>
      <td><p align="center">35</p></td>
      <td><p>Read header and data</p></td>
    </tr>
    <tr>
      <td><p align="center">36-37</p></td>
      <td><p>Illegal function(s)</p></td>
    </tr>
    <tr>
      <td><p align="center">0</p></td>
      <td><p align="center">GO</p></td>
      <td><p align="center">R/W</p></td>
      <td colspan="2">
        <p>Execute function specified in FUN field.</p>
        <p>Set by writing a 1 with Parity Test (RHCS2[PAT]) negated.</p>
        <p>Cleared when the command completes.</p>
        <p>This register is <b>NOT</b> reset by either:
          <ol>
          <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI]) or</li>
          <li>Asserting <em>Controller Clear</em> (RHCS1[CLR]).</li>
          </ol>
        </p>
        <p>Note: The unit will not execute a command with incorrect parity.</p>
      </td>
    </tr>
  </tbody>
</table>

### RPxx Disk Address Register (RPDA)

This register addresses the sector and track of the selected unit.

The Sector Address is used by the "search command" - either implied or
otherwise.

The Track Address selects the disk head.

The disk address is incremented after the sector has been transferred to the
controller.

The address increment is accomplished as follows:

<pre>
if (sector == last_sector)
    begin
        sector &lt;= 0;
        if (track == last_track)
            begin
                track &lt;= 0
                cylinder &lt;= cylinder + 1
            end
        else
            track &lt;= track + 1
        end
    else
        sector &lt;= sector + 1
    end
</pre>

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/rpxx/da.png"></p>
<p align="center">RPxx Disk Address Register (RPDA)</p>

<table border="1" align="center">
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="450">
    <tr>
      <td colspan="4"><p align="center"><b>RP Disk Address Register (RPDA) – IO Address 776706</b></p></td>
    </tr>
    <tr>
      <td><p align="center"><b>Bit(s)</b></p></td>
      <td><p align="center"><b>Mnemonic</b></p></td>
      <td><p align="center"><b>R/W</b></p></td>
      <td><p align="center"><b>Description</b></p></td>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><p align="center">15-8</p></td>
      <td><p align="center">TA</p></td>
      <td><p align="center">R/W</p></td>
      <td>
        <p>Track address.</p>
        <p>Altered by writing.</p>
        <p>Cleared by Read-in Preset command.</p>
        <p>This register is <b>NOT</b> reset by either:
          <ol>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI]) or</li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR]).</li>
          </ol>
        </p>
        <p>Note: The track address must be valid for the type of disk. The
          number bits in this register field that are actually implemented
          will depend on the disk drive parameters.
        </p>
      </td>
    </tr>
    <tr>
      <td><p align="center">7-0</p></td>
      <td><p align="center">SA</p></td>
      <td><p align="center">R/W</p></td>
      <td>
        <p>Sector address.</p>
        <p> Altered by writing.</p>
        <p>Cleared by Read-in Preset command.</p>
        <p>This register is <b>NOT</b> reset by either:
          <ol>
            <li>Assertingc <em>IO Bridge Clear</em> (UBACSR[INI]) or</li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR]).</li>
          </ol>
        </p>
        <p>Note: The sector address must be valid for the type of disk. The
          number bits in this register field that are actually implemented
          will depend on the disk drive parameters.
        </p>
      </td>
    </tr>
  </tbody>
</table>

### RPxx Drive Status Register (RPDS)

This register reports the status of the disk drive

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/rpxx/ds.png"></p>
<p align="center">RPxx Drive Status Register (RPDS)</p>

<table border="1" align="center">
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="450">
    <tr>
      <td colspan="4"><p align="center"><b>RP Drive Status Register (RPDS) – IO Address 776712</b></p></td>
    </tr>
    <tr>
      <td><p align="center"><b>Bit(s)</b></p></td>
      <td><p align="center"><b>Mnemonic</b></p></td>
      <td><p align="center"><b>R/W</b></p></td>
      <td><p align="center"><b>Description</b></p></td>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><p align="center">15</p></td>
      <td><p align="center">ATA</p></td>
      <td><p align="center">R</p></td>
      <td>
        <p>Attention Active</p>
        <p>ATA is asserted under the following conditions:</p>
        <ol>
          <li>The disk transitions to “on-line” or “off-line” (i.e., RPDS[MOL]
            changes state), or
          </li>
          <li>Go with Composite Error (RPDS[ERR]) asserted, or</li>
          <li>One of the following “Positioning Commands” completes:</li>
          <ol>
            <li>Unload, or</li>
            <li>Recalibrate, or</li>
            <li>Search, or</li>
            <li>Seek, or</li>
            <li>Offset, or</li>
            <li>Return-to-centerline.</li>
          </ol>
        </ol>
        <p>ATA is negated under the following conditions:</p>
        <ol>
          <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI]), or</li>
          <li>Asserting <em>Controller Clear</em> (RHCS1[CLR]), or</li>
          <li>Issuing a <em>Drive Clear</em> (RPCS1[FUN] = 4) command, or</li>
          <li>Writing a ‘1’ to the bit associated with this drive in the
            Attention Summary (RPAS) pseudo register, or
          </li>
          <li>Writing to RPCS1 under the following conditions:</li>
          <ol>
            <li>Go-bit (RPCS1[GO]) asserted, and
            <li>No Parity Error (RPCS2[PAT] negated), and
            <li>No Composite Error (RPDS[ERR] negated)
          </ol>
        </ol>
      </td>
    </tr>
    <tr>
      <td><p align="center">14</p></td>
      <td><p align="center">ERR</p></td>
      <td><p align="center">R</p></td>
      <td>
        <p>Composite Error</p>
        <p>ERR is asserted if any bits in RPER1, RPER2, or RPER3 are set.
          This bit is combinationally derived from those registers – clearing
          that bit in that register will negate ERR.
        </p>
        <p>When ERR is asserted, the only command that is accepted is the
          <em>Drive Clear</em> (RPCS1[FUN] = 4) command.</p>
      </td>
    </tr>
    <tr>
      <td><p align="center">13</p></td>
      <td><p align="center">PIP</p></td>
      <td><p align="center">R</p></td>
      <td>
        <p>Positioning in progress</p>
        <p>PIP is asserted when of the following “Positioning Commands” is
          active:
          <ol>
            <li>Unload, or </li>
            <li>Recalibrate, or </li>
            <li>Seek, or </li>
            <li>Offset, or </li>
            <li>Return-to-Center operation.
          </ol>
        </p>
        <p>PIP is negated when the positioning command completes.</p>
        <p>PIP is not set during an implied seek or a mid-transfer seek.</p>
        <p>Note: The RP05/RP06 Control Logic Maintenance Manual
          (EK-RP056-MM-01) Table 2-1 says that PIP is asserted during a search
          operation. This is incorrect. The RP06 will fail the DSRPA
          diagnostics TEST-276 if PIP is set during a search operation.
        </p>
      </td>
    </tr>
    <tr>
      <td><p align="center">12</p></td>
      <td><p align="center">MOL</p></td>
      <td><p align="center">R</p></td>
      <td>
        <p>Media On-line</p>
        <p>MOL is asserted when an SD Card is inserted in the SD socket and
          has been initialized successfully.
        </p>
        <p>MOL is negated when the SD Card is removed from the SD Socket.</p>
      </td>
    </tr>
    <tr>
      <td><p align="center">11</p></td>
      <td><p align="center">WRL</p></td>
      <td><p align="center">R</p></td>
      <td>
        <p>Write Lock</p>
        <p>On a 'real' disk drive, this would be controlled by a switch on the
          disk drive. In the KS10 FPGA, this is controlled by the RH11 Console
          Control Register which allows the operator to write protect the disk
          drive.
        </p>
    </tr>
    <tr>
      <td><p align="center">10</p></td>
      <td><p align="center">LST</p></td>
      <td><p align="center">R</p></td>
      <td>
        <p>Last Sector Transferred</p>
        <p>LST is asserted when the last addressable sector has been read or
          written.
        </p>
        <p>LST is negated when RPDA is written.</p>
      </td>
    </tr>
    <tr>
      <td><p align="center">9</p></td>
      <td><p align="center">PGM</p></td>
      <td><p align="center">R</p></td>
      <td>
        <p>Programmable</p>
        <p>PGM is always read as zero.</p>
      </td>
    </tr>
    <tr>
      <td><p align="center">8</p></td>
      <td><p align="center">DPR</p></td>
      <td><p align="center">R</p></td>
      <td>
        <p>Drive Present</p>
        <p>On a 'real' disk drive, this would be controlled by the disk
          drive.</p>
        <p>In the KS10 FPGA, this is controlled by the RH11 Console Control
          Register which allows the operator to take disk drive offline.
        </p>
      </td>
    </tr>
    <tr>
      <td><p align="center">7</p></td>
      <td><p align="center">DRY</p></td>
      <td><p align="center">R</p></td>
      <td>
        <p>Drive Ready</p>
        <p>DRY is asserted at the completion of every command.</p>
        <p>DRY is negated at the start of every command.</p>
      </td>
    </tr>
    <tr>
      <td><p align="center">6</p></td>
      <td><p align="center">VV</p></td>
      <td><p align="center">R</p></td>
      <td>
        <p>Volume Valid</p>
        <p>VV is asserted under the following conditions:
          <ol>
            <li>A Pack Acknowledge command is issued with no Composite Error
              (RPDS[ERR] = '0'), or
            </li>
            <li>A Read-in Preset command is issued with no Composite Error
              (RPDS[ERR] = '0').
            </li>
          </ol>
        </p>
        <p>VV is negated when the device transitions from off-line
          (RPDS[MOL] = '0') to online (RPDS[MOL] = '1'). This normally occurs
          when the SD card is inserted  into the SD slot.
        </p>
        <p>VV is <b>NOT</b> cleared by Cleared by:
          <ol>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI]), or</li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR]), or</li>
            <li>Issuing a <em>Drive Clear</em> (RPCS1[FUN] = 4) command.</li>
          </ol>
        </p>
        <p>Notes:
          <ol>
            <li>Simply removing the SD Card from the SD Reader does not clear
              VV. Removing then reinstalling the SD Card clears VV. See DSRPA
              TEST-167.
            </li>
            <li>Executing a Pack Acknowledge command or a Read-in Preset
              Command with a Composite Error asserted (RPDS[ERR] = '1') does
              not set VV. See DSRPA TEST-170. Test 170 requires that the
              OPERATOR INTERVENTION tests are enabled.
            </li>
          </ol>
        </p>
      </td>
    </tr>
    <tr>
      <td><p align="center">5</p></td>
      <td><p align="center">DE1</p></td>
      <td><p align="center">R</p></td>
      <td>
        <p>Difference Equals 1</p>
        <p>Always read as zero.</p>
        <p>DE1 is a signal from RP04 disk which indicates head load sequence
          status.
        </p>
        <p>DE1 is not implemented by the RP05/RP06 disk and is ignored by the
          diagnostics.
        </p>
        <p>See Note 2 on M7789/MB1. On the schematic, this pin has pulldown
          resistor.
        </p>
      </td>
    </tr>
    <tr>
      <td><p align="center">4</p></td>
      <td><p align="center">DL64</p></td>
      <td><p align="center">R</p></td>
      <td>
        <p>Difference less than 64</p>
        <p>Always read as zero.</p>
        <p>DL64 is a signal from RP04 disk which indicates head load sequence
          status.
        </p>
        <p>DL64 is not implemented by the RP05/RP06 disk and is ignored by the
          diagnostics.
        </p>
        <p>See Note 2 on M7789/MB1. On the schematic, this pin has pulldown
          resistor.
        </p>
      </td>
    </tr>
    <tr>
      <td><p align="center">3</p></td>
      <td><p align="center">GRV</p></td>
      <td><p align="center">R</p></td>
      <td>
        <p>Go Reverse</p>
        <p>Always read as zero.</p>
        <p>GRV is a signal from RP04 disk which indicates head load sequence
          status.
        </p>
        <p>GRV is not implemented by the RP05/RP06 disk and is ignored by the
          diagnostics.
        </p>
        <p>See Note 2 on M7789/MB1. On the schematic, this pin has pulldown
          resistor.
        </p>
      </td>
    </tr>
    <tr>
      <td><p align="center">2</p></td>
      <td><p align="center">DIGB</p></td>
      <td><p align="center">R</p></td>
      <td>
        <p>Drive to Inner Guard Buffer</p>
        <p>Always read as zero.</p>
        <p>DIGB is a signal from RP04 disk which indicates head load sequence
          status.
        </p>
        <p>DIGB is not implemented by the RP05/RP06 disk and is ignored by the
          diagnostics.
        </p>
        <p>See Note 2 on M7789/MB1. On the schematic, this pin has pulldown
          resistor.
        </p>
      </td>
    </tr>
    <tr>
      <td><p align="center">1</p></td>
      <td><p align="center">DF20</p></td>
      <td><p align="center">R</p></td>
      <td>
        <p>Drive Forward 20 inches/sec</p>
        <p>Always read as zero.</p>
        <p>DF20 is a signal from RP04 disk which indicates head load sequence
          status.
        </p>
        <p>DF20 is not implemented by the RP05/RP06 disk and is ignored by the
          diagnostics.
        </p>
        <p>See Note 2 on M7789/MB1. On the schematic, this pin has pulldown
          resistor.
        </p>
      </td>
    </tr>
    <tr>
      <td><p align="center">0</p></td>
      <td><p align="center">DF5</p></td>
      <td><p align="center">R</p></td>
      <td>
        <p>Drive Forward 5 inches/sec</p>
        <p>Always read as zero.</p>
        <p>DF5 is a signal from RP04 disk which indicates head load sequence
          status.
        </p>
        <p>DF5 is not implemented by the RP05/RP06 disk and is ignored by the
          diagnostics.
        </p>
        <p>See Note 2 on M7789/MB1. On the schematic, this pin has pulldown
          resistor.
        </p>
      </td>
    </tr>
  </tbody>
</table>

### RPxx Error #1 Register (RPER1)

This register contains the error status of the addressed drive.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/rpxx/er1.png"></p>
<p align="center">RPxx Error Register #1 (RPER1)</p>

<table border="1" align="center">
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="450">
    <tr>
      <td colspan="4"><p align="center"><b>RP Error Register #1 (RPER1) – IO Address 776714</b></p></td>
    </tr>
    <tr>
      <td><p align="center"><b>Bit(s)</b></p></td>
      <td><p align="center"><b>Mnemonic</b></p></td>
      <td><p align="center"><b>R/W</b></p></td>
      <td><p align="center"><b>Description</b></p></td>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><p align="center">15</p></td>
      <td><p align="center">DCK</p></td>
      <td><p align="center">R/W</p></td>
      <td>
        <p>Data Check</p>
        <p>DCK is implemented only as necessary to pass certain diagnostic
          tests.
        </p>
        <p>DCK is asserted under the following conditions:
          <ol>
            <li>Writing a '1' to DCK, or </li>
            <li>DCK is asserted in Diagnostic Mode (RPMR[DMD] = '1') when
              the data ECC check fails.
            </li>
          </ol>
        </p>
        <p>DCK is negated under the following conditions:
          <ol>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI]), or </li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR]), or </li>
            <li>Issuing a <em>Drive Clear</em> (RPCS1[FUN] = 4) command.</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr>
      <td><p align="center">14</p></td>
      <td><p align="center">UNS</p></td>
      <td><p align="center">R/W</p></td>
      <td>
        <p>Unsafe</p>
        <p>Not implemented.</p>
        <p>UNS is asserted by writing a '1' to DCK.</p>
        <p>UNS is negated under the following conditions:
          <ol>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI]), or </li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR]), or </li>
            <li>Issuing a <em>Drive Clear</em> (RPCS1[FUN] = 4) command.</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr>
      <td><p align="center">13</p></td>
      <td><p align="center">OPI</p></td>
      <td><p align="center">R/W</p></td>
      <td>
        <p>Operation Incomplete</p>
        <p>OPI is implemented only as necessary to pass certain diagnostic
          tests.
        </p>
        <p>OPI is asserted under the following conditions:
          <ol>
            <li>Writing a '1' to OPI, or </li>
            <li>OPI is asserted in Diagnostic Mode (RPMR[DMD] = '1') when a
              search operation or an search associated with a read or write
              operation is performed and three Diagnostic Index Pulses have
              been created (RPMR[DIND] = '1'). On a disk drive this would
              indicate that the Sector Pulse was missing.
            </li>
          </ol>
        </p>
        <p>OPI is negated under the following conditions:
          <ol>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI]), or </li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR]), or </li>
            <li>Issuing a <em>Drive Clear</em> (RPCS1[FUN] = 4) command.</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr>
      <td><p align="center">12</p></td>
      <td><p align="center">DTE</p></td>
      <td><p align="center">R/W</p></td>
      <td>
        <p>Drive Timing Error</p>
        <p>DTE is implemented only as necessary to pass certain diagnostic
          tests.
        </p>
        <p>DTE is asserted under the following conditions:
          <ol>
            <li>Writing a '1' to DTE, or </li>
            <li>OPI is asserted in Diagnostic Mode (RPMR[DMD] = '1') when
              a sector pulse is created (RPMR[DIND] = '1') during a data
              transfer. This indicates that the data was not written in time.
            </li>
          </ol>
        </p>
        <p>DTE is negated under the following conditions:
          <ol>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI]), or </li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR]), or </li>
            <li>Issuing a <em>Drive Clear</em> (RPCS1[FUN] = 4) command.</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr>
      <td><p align="center">11</p></td>
      <td><p align="center">WLE</p></td>
      <td><p align="center">R/W</p></td>
      <td>
        <p>Write Lock Error</p>
        <p>WLE is asserted by executing a Write Command on a write protected
          drive.
        </p>
        <p>WLE is negated under the following conditions:
          <ol>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI]), or </li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR]), or </li>
            <li>Issuing a <em>Drive Clear</em> (RPCS1[FUN] = 4) command.</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr>
      <td><p align="center">10</p></td>
      <td><p align="center">IAE</p></td>
      <td><p align="center">R/W</p></td>
      <td>
        <p>Invalid Address Error</p>
        <p>IAE is asserted when an invalid cylinder, sector, or track is
          selected and any of the following commands is executed:
          <ol>
            <li>Read, or</li>
            <li>Read Header, or</li>
            <li>Write, or</li>
            <li>Write Header, </li>
            <li>Write Check, or</li>
            <li>Write Check Header, or</li>
            <li>Search, or</li>
            <li>Seek</li>
          </ol>
        </p>
        <p>OPI is negated under the following conditions:
          <ol>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI]), or </li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR]), or </li>
            <li>Issuing a <em>Drive Clear</em> (RPCS1[FUN] = 4) command.</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr>
      <td><p align="center">9</p></td>
      <td><p align="center">AOE</p></td>
      <td><p align="center">R/W</p></td>
      <td>
        <p>Address Overflow Error</p>
        <p>AOE is implemented only as necessary to pass certain diagnostic
          tests.
        </p>
        <p>AOE is asserted under the following conditions:
          <ol>
            <li>Writing a '1' to AOE, or </li>
            <li>AOE is asserted when the controller requests a data transfer
              beyond last sector of the last cylinder of the last track on
              the pack.
            </li>
          </ol>
        </p>
        <p>AOE is negated under the following conditions:
          <ol>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI]), or </li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR]), or </li>
            <li>Issuing a <em>Drive Clear</em> (RPCS1[FUN] = 4) command.</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr>
      <td><p align="center">8</p></td>
      <td><p align="center">HCRC</p></td>
      <td><p align="center">R/W</p></td>
      <td>
        <p>Header CRC Error</p>
        <p>HCRC is implemented only as necessary to pass certain diagnostic
          tests.
        </p>
        <p>HCRC is asserted under the following conditions:
          <ol>
            <li>Writing a '1' to HCRC, or </li>
            <li>HCRC is asserted a header CRC error is detected and Header
              Compare Inhibit is not enabled (rpOF[HCI] = '0').
            </li>
          </ol>
        </p>
        <p>AOE is negated under the following conditions:
          <ol>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI]), or </li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR]), or </li>
            <li>Issuing a <em>Drive Clear</em> (RPCS1[FUN] = 4) command.</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr>
      <td><p align="center">7</p></td>
      <td><p align="center">HCE</p></td>
      <td><p align="center">R/W</p></td>
      <td>
        <p>Header Compare Error</p>
        <p>HCE is not implemented.</p>
        <p>HCE is asserted by writing a '1' to HCE.</p>
        <p>HCE is negated under the following conditions:
          <ol>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI]), or </li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR]), or </li>
            <li>Issuing a <em>Drive Clear</em> (RPCS1[FUN] = 4) command.</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr>
      <td><p align="center">5</p></td>
      <td><p align="center">WCF</p></td>
      <td><p align="center">R/W</p></td>
      <td>
        <p>Write Clock Failure</p>
        <p>WCF is not implemented.</p>
        <p>WCF is asserted by writing a '1' to WCF.</p>
        <p>WCF is negated under the following conditions:
          <ol>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI]), or </li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR]), or </li>
            <li>Issuing a <em>Drive Clear</em> (RPCS1[FUN] = 4) command.</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr>
      <td><p align="center">4</p></td>
      <td><p align="center">FER</p></td>
      <td><p align="center">R/W</p></td>
      <td>
        <p>Format Error</p>
        <p>FER is not implemented.</p>
        <p>FER is asserted by writing a '1' to FER.</p>
        <p>FER is negated under the following conditions:
          <ol>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI]), or </li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR]), or </li>
            <li>Issuing a <em>Drive Clear</em> (RPCS1[FUN] = 4) command.</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr>
      <td><p align="center">3</p></td>
      <td><p align="center">PAR</p></td>
      <td><p align="center">R/W</p></td>
      <td>
        <p>Parity Error</p>
        <p>PAR is implemented only as necessary to pass certain diagnostic
          tests. Normal parity is not implemented.
        </p>
        <p>PAR is asserted under the following conditions:
          <ol>
            <li>Writing a '1' to PAR, or</li>
            <li>Writing to any to Massbus Device Register when Parity Test
              (RPCS2[PAT] = '1') is active.
            </li>
          </ol>
        </p>
        <p>PAR is negated under the following conditions:
          <ol>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI]), or</li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR]), or</li>
            <li>Issuing a <em>Drive Clear</em> (RPCS1[FUN] = 4) command.</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr>
      <td><p align="center">2</p></td>
      <td><p align="center">RMR</p></td>
      <td><p align="center">R/W</p></td>
      <td>
        <p>Register Modification Refused</p>
        <p>RMR is asserted under the following conditions:
          <ol>
            <li>Writing a '1' to RMR, or</li>
            <li>Writing to any Massbus Device Register except RPAS or RPMR
              when the unit is not ready (RPDS[DRY] = '0').
            </li>
          </ol>
        </p>
        <p>RMR is negated under the following conditions:
          <ol>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI]), or </li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR]), or </li>
            <li>Issuing a <em>Drive Clear</em> (RPCS1[FUN] = 4) command.</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr>
      <td><p align="center">1</p></td>
      <td><p align="center">ILR</p></td>
      <td><p align="center">R/W</p></td>
      <td>
        <p>Illegal Register</p>
        <p>ILR should probably be asserted if a Massbus address greater than 017
          (or an address past RPEC2) is accessed. ILR isn't implemented because
          it isn't tested. ILR <em>is</em> tested by the MT controller.</p>
        <p>ILR is asserted by writing a '1' to ILR.</p>
        <p>ILR is negated under the following conditions:
          <ol>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI]), or </li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR]), or </li>
            <li>Issuing a <em>Drive Clear</em> (RPCS1[FUN] = 4) command.</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr>
      <td><p align="center">0</p></td>
      <td><p align="center">ILF</p></td>
      <td><p align="center">R/W</p></td>
      <td>
        <p>Illegal Function</p>
        <p>ILF is asserted under the following conditions:
          <ol>
            <li>Writing a '1' to ILF, or</li>
            <li>Executing an illegal function, or</li>
            <li>Executing any command other than <em>Drive Clear</em>
              (RPCS1[FUN] = 4) with  a Composite Error (RPDS[ERR]) = '1')
              active.
            </li>
          </ol>
        </p>
        <p>ILF is negated under the following conditions:
          <ol>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI]), or </li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR]), or </li>
            <li>Issuing a <em>Drive Clear</em> (RPCS1[FUN] = 4) command.</li>
          </ol>
        </p>
      </td>
    </tr>
  </tbody>
</table>

### RPxx Attention Summary Register (RPAS)

The Attention Summary Pseudo Register allows the program to examine or modify
the status of all disk drives in a single operation.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/rpxx/as.png"></p>
<p align="center">RPxx Attention Summary Register (RPAS</p>

<table border="1" align="center">
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="450">
    <tr>
      <td colspan="4"><p align="center"><b>RP Attention Summary (RPAS) – IO Address 776716</b></p></td>
    </tr>
    <tr>
      <td><p align="center"><b>Bit(s)</b></p></td>
      <td><p align="center"><b>Mnemonic</b></p></td>
      <td><p align="center"><b>R/W</b></p></td>
      <td><p align="center"><b>Description</b></p></td>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><p align="center">15-8</p></td>
      <td><p align="center">-</p></td>
      <td><p align="center">R</p></td>
      <td>
        <p>Writes ignored. </p>
        <p>Always read as zero.</p>
      </td>
    </tr>
    <tr>
      <td><p align="center">7</p></td>
      <td><p align="center">ATA7</p></td>
      <td><p align="center">R/W</p></td>
      <td>
        <p>Attention Active on Disk 7</p>
        <p>ATA7 reflects value of Disk 7's RPDS[ATA].</p>
        <p>ATA7 is negated by writing 1 to Disk 7's RPDS[ATA].</p>
      </td>
    </tr>
    <tr>
      <td><p align="center">6</p></td>
      <td><p align="center">ATA6</p></td>
      <td><p align="center">R/W</p></td>
      <td>
        <p>Attention Active on Disk 6</p>
        <p>ATA6 reflects value of Disk 6's RPDS[ATA].</p>
        <p>ATA6 is negated by writing 1 to Disk 6's RPDS[ATA].</p>
      </td>
    </tr>
    <tr>
      <td><p align="center">5</p></td>
      <td><p align="center">ATA5</p></td>
      <td><p align="center">R/W</p></td>
      <td>
        <p>Attention Active on Disk 5</p>
        <p>ATA5 reflects value of Disk 5's RPDS[ATA].</p>
        <p>ATA5 is negated by writing 1 to Disk 5's RPDS[ATA].</p>
      </td>
    </tr>
    <tr>
      <td><p align="center">4</p></td>
      <td><p align="center">ATA4</p></td>
      <td><p align="center">R/W</p></td>
      <td>
        <p>Attention Active on Disk 4</p>
        <p>ATA4 reflects value of Disk 4's RPDS[ATA].</p>
        <p>ATA4 is negated by writing 1 to Disk 4's RPDS[ATA].</p>
      </td>
    </tr>
    <tr>
      <td><p align="center">3</p></td>
      <td><p align="center">ATA3</p></td>
      <td><p align="center">R/W</p></td>
      <td>
        <p>Attention Active on Disk 3</p>
        <p>ATA3 reflects value of Disk 3's RPDS[ATA].</p>
        <p>ATA3 is negated by writing 1 to Disk 3's RPDS[ATA].</p>
      </td>
    </tr>
    <tr>
      <td><p align="center">2</p></td>
      <td><p align="center">ATA2</p></td>
      <td><p align="center">R/W</p></td>
      <td>
        <p>Attention Active on Disk 2</p>
        <p>ATA2 reflects value of Disk 2's RPDS[ATA].</p>
        <p>ATA2 is negated by writing 1 to Disk 2's RPDS[ATA].</p>
      </td>
    </tr>
    <tr>
      <td><p align="center">1</p></td>
      <td><p align="center">ATA1</p></td>
      <td><p align="center">R/W</p></td>
      <td>
        <p>Attention Active on Disk 1</p>
        <p>ATA1 reflects value of Disk 1's RPDS[ATA].</p>
        <p>ATA1 is negated by writing 1 to Disk 1's RPDS[ATA].</p>
      </td>
    </tr>
    <tr>
      <td><p align="center">0</p></td>
      <td><p align="center">ATA0</p></td>
      <td><p align="center">R/W</p></td>
      <td>
        <p>Attention Active on Disk 0</p>
        <p>ATA0 reflects value of Disk 0's RPDS[ATA].</p>
        <p>ATA0 is negated by writing 1 to Disk 0's RPDS[ATA].</p>
      </td>
    </tr>
  </tbody>
</table>

### RPxx Look Ahead Register (RPLA)

This register would normally report the sector “under the head”.  Highly
optimized software could look at the current sector and optimally access data
based on the actual sector position.  This is not really necessary for Secure
Digital (SDHC) media as it has no rotational latency.

HOWEVER –

Some DSRPA diagnostics expect that the bit fields in the RPLA register change
in a sensible manner - i.e., the disk rotates at 3600 RPM and the sectors
change accordingly.  Also some diagnostics expect that when a search command
completes, the contents of the RPLA register are consistent with the sector
specified in the RPDA register.

The RPXX has special Diagnostic Mode hardware that allows the sector addressing
to be tested via the Maintenance Mode Register (RPMR) and the Look Ahead
Register (RPLA). This is enabled when the unit is in Diagnostic Mode (RPMR[DMD]
asserted).

In 18-bit mode (RPMR[FMT22] negated), there are 20 sectors per track. There are
672 bytes per sector and therefore 13440 bytes per track.  Of the 672 bytes of
data per sector, 576 bytes are payload and 96 bytes are pre-header, header,
header gap, ECC, data gap, and tolerance gap.

In 16-bit mode, (RPMR[FMT22] asserted), there are 22 sectors per track. There
are 608 bytes per sector and therefore 13376 bytes per track. Of the 608 bytes
of data per sector, 512 bytes are payload and 96 bytes are pre-header, header,
header gap, ECC, data gap, and tolerance gap.

The sector byte counter can be reset by simulating an index pulse by setting
then clearing the Diagnostic Index Pulse bit of the Maintenance Register
(RPMR[DIND]). Thereafter, the sector byte counter can be incremented by
bit-banging the Diagnostic Sector Clock (RPMR[DSCK]) bit.  The result can be
observed via the Look Ahead Register.

The Look Ahead Extension (RPLA[LAE]) field is incremented to 1 on the 127th
clock pulse, incremented to 2 on the 255th clock pulse, and incremented to 3
on the 511th clock pulse.  In 18-bit mode (RPMR[FMT22] negated), the Look Ahead
Extension field is incremented back to 0 and the Look Ahead Sector (RLPA[LAS])
field is incremented on the 672nd clock pulse. In 16-bit mode, (RPMR[FMT22]
asserted), the Look Ahead Extension field is incremented back to 0 and the Look
Ahead Sector field is incremented on the 609th clock pulse.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/rpxx/la.png"></p>
<p align="center">RPxx Look Ahead Register (RPLA)</p>

<table border="1 "align="center">
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="50">
    <col width="50">
    <col width="350">
    <tr>
      <td colspan="6"><p align="center"><b>RP Look Ahead (RPLA) – IO Address 776720</b></p></td>
    </tr>
    <tr>
      <td><p align="center"><b>Bit(s)</b></p></td>
      <td><p align="center"><b>Mnemonic</b></p></td>
      <td><p align="center"><b>R/W</b></p></td>
      <td colspan="3"><p align="center"><b>Description</b></p></td>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><p align="center">15-12</p></td>
      <td><p align="center">-</p></td>
      <td><p align="center">R</p></td>
      <td colspan="3"><p>Writes ignored.</p><p>Always read as zero.</p></td>
    </tr>
    <tr>
      <td><p align="center">11-6</p></td>
      <td><p align="center">LAS</p></td>
      <td><p align="center">R</p></td>
      <td colspan="3">
        <p>Look Ahead Sector</p>
        <p>LAS is implemented only as necessary to pass certain diagnostic
          tests.
        </p>
        <p>In Diagnostic Mode (RPMR[DMD] asserted), LAS indicates the Sector
          ‘under the head’ as follows:
          <ol>
            <li>In 16-bit mode (RPMR[FMT22] = '1'), LAS is incremented after
              608 sector clocks. This mode stores 608 bytes per sector.
            </li>
            <li>In 18-bit mode(RPMR[FMT22] = '0'), LAS is incremented after
              672 sector clocks. This mode stores 672 bytes per sector.
            </li>
          </ol>
        </p>
        <p>Writes ignored.</p>
      </td>
    </tr>
    <tr>
      <td rowspan="6"><p align="center">5-4</p></td>
      <td rowspan="6"><p align="center">LAE</p></td>
      <td rowspan="6"><p align="center">R</p></td>
      <td colspan="3">
        <p>Look Ahead Extension</p>
        <p>Look Ahead Extension is also only implemented as necessary to pass
          certain diagnostic tests.
        </p>
      </td>
    </tr>
    <tr>
      <td><p align="center"><b>BIT<br>5</b></p></td>
      <td><p align="center"><b>BIT<br>4</b></p></td>
      <td><p align="center"><b>Description</b></p></td>
    </tr>
    <tr>
      <td><p align="center">0</p></td>
      <td><p align="center">0</p></td>
      <td>
        <p>First quarter</p>
        <p>This is asserted during the sector clocks 0 thru 127.</p>
      </td>
    </tr>
    <tr>
      <td><p align="center">0</p></td>
      <td><p align="center">1</p></td>
      <td>
        <p>Second quarter</p>
        <p>This is asserted during the sector clocks 128 thru 255.</p>
      </td>
    </tr>
    <tr>
      <td><p align="center">1</p></td>
      <td><p align="center">0</p></td>
      <td>
        <p>Third quarter</p>
        <p>This is asserted during the sector clocks 256 thru 511.</p>
      </td>
    </tr>
    <tr>
      <td><p align="center">1</p></td>
      <td><p align="center">1</p></td>
      <td>
        <p>Fourth quarter</p>
        <p>This is asserted during the sector clocks above 512.</p>
      </td>
    </tr>
    <tr>
      <td><p align="center">3-0</p></td>
      <td><p align="center">-</p></td>
      <td><p align="center">R</p></td>
      <td colspan="3">
        <p>Writes ignored.</p>
        <p>Always read as zero.</p></td>
    </tr>
  </tbody>
</table>

### RPxx Maintenance Register (RPMR)

The maintenance register is implemented as much as is required to pass
diagnostic tests.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/rpxx/mr.png"></p>
<p align="center">RPxx Maintenance Register (RPMR)</p>

<table border="1" align="center">
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="450">
    <tr>
      <td colspan="4"><p align="center"><b>RP Maintenance Register (RPMR) – IO Address 776724</b></p></td>
    </tr>
    <tr>
      <td><p align="center"><b>Bit(s)</b></p></td>
      <td><p align="center"><b>Mnemonic</b></p></td>
      <td><p align="center"><b>R/W</b></p></td>
      <td><p align="center"><b>Description</b></p></td>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><p align="center">15-10</p></td>
      <td><p align="center">-</p></td>
      <td><p align="center">R</p></td>
      <td>
        <p>The M7774 schematic (Sheet RG2) implies that these bits were used by
          the RP04. I cannot confirm that. They are tied to GND on the RP06
          backplane.
        </p>
        <p>Writes ignored.</p>
        <p>Always read as zero.</p>
      </td>
    </tr>
    <tr>
      <td><p align="center">9</p></td>
      <td><p align="center">SBD</p></td>
      <td><p align="center">R</p></td>
      <td>
        <p>Sync Byte Detected</p>
        <p>SBD is implemented in Diagnostic Mode only and is asserted when Sync
          Bytes are detected in the Disk Header. This implementation is
          only required to pass certain diagnostics.
        </p>
        <p>Writes ignored.</p>
        <p>Sync Bytes separate various fields in the disk header.</p>
        <p>Note: On a real RPxx disk, after the sector pulse, the data is stored
          on the disk as follows:
          <ol>
            <li>Pre-header sync ending with a Sync Byte (20 words)</li>
            <li>Header Field (5 words)</li>
            <li>Header Gap ending with a Sync Byte (6 words)</li>
            <li>Data Field (256 18-bit words)</li>
            <li>ECC Field (2 words)</li>
            <li>Data Gap (1 word)</li>
            <li>Tolerance Gap which is unwritten space until the next sector
              pulse. This allows some variation in the disk rotation speed.
            </li>
          </ol>
        </p>
      </td>
    </tr>
    <tr>
      <td><p align="center">8</p></td>
      <td><p align="center">ZD</p></td>
      <td><p align="center">R</p></td>
      <td>
        <p>Zero detect</p>
        <p>ZD is implemented in Diagnostic Mode only and is asserted if the
          ECC is zero after reading the ECC field. This implementation is
          only required to pass certain diagnostics.</p>
        <p>Read only.</p>
        <p>Writes ignored.</p>
      </td>
    </tr>
    <tr>
      <td><p align="center">7</p></td>
      <td><p align="center">DFE</p></td>
      <td><p align="center">R</p></td>
      <td>
        <p>Data Field Envelope</p>
        <p>DFE is implemented in Diagnostic Mode only and is asserted when the
          Data Field of the sector is under the disk head. This field of the
          disk stores 256 words of data. This corresponds to 4608 bits in
          16-bit mode or 4096 bits in 16-bit mode.
        </p>
        <p>DFE is asserted on the bits (set by RPMR[DCLK]) of the sector as
          follows:
          <ol>
            <li>In 16-bit mode (RPMR[FMT22] = '1'), DFE is asserted when the
              number of bits is between 496 and 4591 (or one bit less than
              256 16-bit words).
            </li>
            <li>In 18-bit mode (RPMR[FMT22] = '0'), DFE is asserted when the
              number of bits is between 496 and 5103 (or one bit less than
              256 18-bit words).
            </li>
          </ol>
        </p>
        <p>Read only.</p>
        <p>Writes ignored.</p>
        <p>Note: The EK-RP056-MM-01 (Dec 1975) Maintenance Manual documents
          this bit in the wrong position of the RPMR. See MP-00086 Schematics
          (M7774/RG2) and DSRPA diagnostic.
        </p>
      </td>
    </tr>
    <tr>
      <td><p align="center">6</p></td>
      <td><p align="center">ECE</p></td>
      <td><p align="center">R</p></td>
      <td>
        <p>Error Correction Envelope</p>
        <p>ECE is asserted when the ECC Field or the sector is under the disk
          head. This field of the disk stores 2x 16-bit words of data or a 32
          bits.</p>
        <p>DFE is asserted on the bits (set by RPMR[DCLK]) of the sector as
          follows:
          <ol>
            <li>4592nd to 4623nd bits (16-bit mode)</li>
            <li>5104th to 5135th bits (18-bit mode)</li>
          </ol>
        </p>
        <p>Read only.</p>
        <p>Writes ignored.</p>
        <p>Note: The EK-RP056-MM-01 (Dec 1975) Maintenance Manual documents
          this bit in the wrong position of the RPMR. See MP-00086 Schematics
          (M7774/RG2) and DSRPA diagnostic.
        </p>
      </td>
    </tr>
    <tr>
      <td><p align="center">5</p></td>
      <td><p align="center">DWRD</p></td>
      <td><p align="center">R/W</p></td>
      <td>
        <p>Diagnostic Write Data</p>
        <p>In Diagnostic Mode (RPMR[DMD] asserted) and during a Write Data
          Command or Write Header Command the bits that would have been
          written to the disk can be read serially from this bit. This
          includes the sector header (if applicable), data fields, ECC
          fields, and data gap. These bits are clocked by the falling edge
          of the Diagnostic Data Clock (RPMR[DCLK]).
        </p>
        <p>Read only.</p>
        <p>Writes ignored.</p>
      </td>
    </tr>
    <tr>
      <td><p align="center">4</p></td>
      <td><p align="center">DRDD</p></td>
      <td><p align="center">R/W</p></td>
      <td>
        <p>Diagnostic Read Data</p>
        <p>In Diagnostic Mode (RPMR[DMD] asserted) and during a Read
          Command, Read Header Command, Write Check Command, or Write
          Check Header Command, the bits that are read by this port
          are handled by the controller as if they had been read by
          the disk drive.  This includes the sector header (if applicable),
          data fields, ECC fields, and data gap. These bits are clocked
          by the falling edge of the Diagnostic Data Clock (RPMR[DCLK]).
        </p>
        <p>Reading this bit returns the last value that was written.</p>
        <p>When RPMR[DMD] is negated, this signal is held in reset.</p>
        <p>Read only.</p>
        <p>Writes ignored.</p>
      </td>
    </tr>
    <tr>
      <td><p align="center">3</p></td>
      <td><p align="center">DSCK</p></td>
      <td><p align="center">R/W</p></td>
      <td>
        <p>Diagnostic Sector Clock</p>
        <p>In Normal Mode (RPMR[DMD] = '0'), writes are ignored and DSC is
          read as zero. In this mode on a real RP06, the sector clock is used to
          read bytes into the data shift register. The KS10 FPGA implementation
          using a SD Card does not require a sector clock so this is not
          implemented.
        </p>
        <p>In Diagnostic Mode (RPMR[DMD] = '1'), DSC becomes read/write. In
          this mode, writing a '1' to DSCK generates a sector clock. The
          Sector Counter (and Sector Extension Counter) is incremented once
          per byte of data and may be observed by reading the RPLA register
          contents. See the RPLA register description. This allows the
          drive electronics to be tested  without a functioning disk drive
          but is only implemented as required to pass certain diagnostic
          tests.
        </p>
      </td>
    </tr>
    <tr>
      <td><p align="center">2</p></td>
      <td><p align="center">DIND</p></td>
      <td><p align="center">R/W</p></td>
      <td>
        <p>Diagnostic Index Pulse</p>
        <p>In Normal Mode (RPMR[DMD] = '0'), writes are ignored and DIND is
          read as zero. In this mode on a real RP06,the Sector Pulse is read
          optically from the disk media and is asserted immediately before the
          first sector on the cylinder. The KS10 FPGA implementation using
          an SD Card does not require a Index Pulse so this is not implemented.
        </p>
        <p>In Diagnostic Mode (RPMR[DMD] = '1'), DIND becomes read/write. In
          this mode, the Sector Pulse can be simulated by writing to DIND.
          This resets the Sector Counter (see RPLA register). This allows the
          drive electronics to be tested without a functioning disk drive
          but is only implemented as required to pass certain diagnostic
          tests.
        </p>
        </p>
      </td>
    </tr>
    <tr>
      <td><p align="center">1</p></td>
      <td><p align="center">DCLK</p></td>
      <td><p align="center">R/W</p></td>
      <td>
        <p>Diagnostic Data Clock</p>
        <p>In Normal Mode (RPMR[DMD] = '0'), writes are ignored and DCLK is
          read as zero. In this mode on a real RP06, the Data Clock is encoded
          with the Data and is stored on the rotating media. The Data Clock is
          recovered by the drive electronics as the signal from the read head
          is read from the disk drive. The KS10 FPGA implementation using
          an SD Card does not require a Data Clock so this is not implemented.
        </p>
        <p>In Diagnostic Mode (RPMR[DMD] = '1'), DCLK becomes read/write. In
          this mode, the Data Clock can be simulated by writing to DCLK.
          Each rising edge of the DCLK clocks one bit of data as if the data
          was read from the disk drive. This allows the drive electronics to
          be tested without a functioning disk drive but is only implemented
          as required to pass certain diagnostic tests.
        </p>
      </td>
    </tr>
    <tr>
      <td><p align="center">0</p></td>
      <td><p align="center">DMD</p></td>
      <td><p align="center">R/W</p></td>
      <td>
        <p>Diagnostic Mode</p>
        <p>Asserting DMD configures the disk drive into Diagnostic Mode.</p>
      </td>
    </tr>
  </tbody>
</table>

### RPxx Drive Type Register (RPDT)

This register indicates the type of disk drive or tape drive that is connected
to the controller.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/rpxx/dt.png"></p>
<p align="center">RPxx Drive Type Register (RPDT)</p>

<table border="1" align="center">
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="350">
    <tr>
      <td colspan="5"><p align="center"><b>RP Drive Type Register (RPDT) – IO Address 776726</b></p></td>
    </tr>
    <tr>
      <td><p align="center"><b>Bit(s)</b></p></td>
      <td><p align="center"><b>Mnemonic</b></p></td>
      <td><p align="center"><b>R/W</b></p></td>
      <td><p align="center"><b>Drive</b></p></td>
      <td><p align="center"><b>Register Contents</b></p></td>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><p align="center">15-14</td>
      <td><p align="center">-</td>
      <td><p align="center">R</td>
      <td><p align="center">All</td>
      <td><p>Always zero.</td>
    </tr>
    <tr>
      <td><p align="center">13</td>
      <td><p align="center">MOH</td>
      <td><p align="center">R</td>
      <td><p align="center">All</td>
      <td>
        <p>Always one.</p>
        <p>Indicates a 'moving head' disk drive.</p>
      </td>
    </tr>
    <tr>
      <td><p align="center">12</td>
      <td><p align="center">-</td>
      <td><p align="center">R</td>
      <td><p align="center">All</td>
      <td><p>Always zero.</td>
    </tr>
    <tr>
      <td><p align="center">11</td>
      <td><p align="center">DRQ</td>
      <td><p align="center">R</td>
      <td><p align="center">All</td>
      <td>
        <p>Always one.</p>
        <p>This is not a 'dual port' disk drive.</p>
      </td>
    </tr>
    <tr>
      <td><p align="center">10-8</td>
      <td><p align="center">-</td>
      <td><p align="center">R</td>
      <td><p align="center">All</td>
      <td><p>Always zero.</td>
    </tr>
    <tr>
      <td rowspan="8"><p align="center">7-0</p></td>
      <td rowspan="8"><p align="center">DT</p></td>
      <td rowspan="8"><p align="center">R</p></td>
      <td><p align="center">RP04</td>
      <td><p>020. RPDT reports 020020</td>
    </tr>
    <tr>
      <td><p align="center">RP05</td>
      <td><p>021. RPDT reports 020021</td>
    </tr>
    <tr>
      <td><p align="center">RP06</td>
      <td><p>022. RPDT reports 020022</td>
    </tr>
    <tr>
      <td><p align="center">RM03</td>
      <td><p>024. RPDT reports 020024</td>
    </tr>
    <tr>
      <td><p align="center">RM80</td>
      <td><p>026. RPDT reports 020026</td>
    </tr>
    <tr>
      <td><p align="center">RM05</td>
      <td><p>027. RPDT reports 020027</td>
    </tr>
    <tr>
      <td><p align="center">RP07</td>
      <td><p>042. RPDT reports 020042</td>
    </tr>
  </tbody>
</table>

### RPxx Serial Number Register (RPSN)

The RPSN register reports the Serial Number of the disk drive.  The Serial
Number is hardwired to the disk drive number. The values implemented in the
FPGA are the same values that SIMH uses.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/rpxx/sn.png"></p>
<p align="center">RPxx Serial Number Register (RPSN)</p>

<table border="1" align="center">
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="350">
    <tr>
      <td colspan="5"><p align="center"><b>RP Serial Number Register (RPSN) – IO Address 776730</b></p></td>
    </tr>
    <tr>
      <td><p align="center"><b>Bit(s)</b></p></td>
      <td><p align="center"><b>Mnemonic</b></p></td>
      <td><p align="center"><b>R/W</b></p></td>
      <td><p align="center"><b>Drive</b></p></td>
      <td><p align="center"><b>Register Contents</b></p></td>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="8"><p align="center">15-0</p></td>
      <td rowspan="8"><p align="center">SN</p></td>
      <td rowspan="8"><p align="center">R</p></td>
      <td><p align="center">0</td>
      <td><p>000021</td>
    </tr>
    <tr>
      <td><p align="center">1</td>
      <td><p>000022</td>
    </tr>
    <tr>
      <td><p align="center">2</td>
      <td><p>000023</td>
    </tr>
    <tr>
      <td><p align="center">3</td>
      <td><p>000024</td>
    </tr>
    <tr>
      <td><p align="center">4</td>
      <td><p>000025</td>
    </tr>
    <tr>
      <td><p align="center">5</td>
      <td><p>000026</td>
    </tr>
    <tr>
      <td><p align="center">6</td>
      <td><p>000027</td>
    </tr>
    <tr>
      <td><p align="center">7</td>
      <td><p>000030</td>
    </tr>
  </tbody>
</table>

### RPxx Offset Register (RPOF)

An RPxx drive has the ability to offset its heads off of the track centerline in
either direction.  This would have been useful to read data of a disk drive
where the head position was uncalibrated or where the disk had become damaged.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/rpxx/of.png"></p>
<p align="center">RPxx Offset Register (RPOF)</p>

<table border="1" align="center">
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="450">
    <tr>
      <td colspan="4"><p align="center"><b>RP Offset Register (RPOF) – IO Address 776732</b></p></td>
    </tr>
    <tr>
      <td><p align="center"><b>Bit(s)</b></p></td>
      <td><p align="center"><b>Mnemonic</b></p></td>
      <td><p align="center"><b>R/W</b></p></td>
      <td><p align="center"><b>Description</b></p></td>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><p align="center">15</p></td>
      <td><p align="center">SCG</p></td>
      <td><p align="center">R</p></td>
      <td>
        <p>Sign Change</p>
        <p>Not implemented. A real disk would use this to verify head
          alignment.
        </p>
        <p>SCG is masked/ignored by diagnostics.</p>
        <p>Writes ignored.</p>
        <p>Always read as zero.</p>
        <p>Note: The document “RP04 Moving Head Disk Subsystem Maintenance
          Manual”(DEC-11-HRJPA-B-D) says that SCG is read/write while the
          schematic shows it as read-only.
        </p>
      </td>
    </tr>
    <tr>
      <td><p align="center">14-13</p></td>
      <td><p align="center">-</p></td>
      <td><p align="center">R</p></td>
      <td>
        <p>Writes ignored.</p>
        <p>Always read as zero.</p>
      </td>
    </tr>
    <tr>
      <td><p align="center">12</p></td>
      <td><p align="center">FMT22</p></td>
      <td><p align="center">R/W</p></td>
      <td>
        <p>Format</p>
        <p>FMT22 is implemented only as necessary to pass certain diagnostic
          tests.
        </p>
        <p>In Diagnostic Mode (RPMR[DMD] = '1'), FMT22 controls whether the
          disk is configured for 16-bit or 18-bit operation.
        </p>
        <p>When FMT22 is negated, the disk drive and controller is configured
          for 18-bit operation. When FMT22 is asserted, the disk drive and
          controller is configured for 16-bit operation.
        </p>
        <p>In this implementation and regardless of the settings when not in
          Diagnostic Mode, the disk drive always operates in 18-bit mode.
        </p>
        <p>FMT22 is asserted by writing a '1 to FMT22.</p>
        <p>FMT22 is negated by:
          <ol>
            <li>Writing a '0' to FMT22, or</li>
            <li>Executing a Read-in Preset command.</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr>
      <td><p align="center">11</p></td>
      <td><p align="center">ECI</p></td>
      <td><p align="center">R/W</p></td>
      <td>
        <p>Error Correction Inhibit</p>
        <p>ECI is implemented only as necessary to pass certain diagnostic
          tests.
        </p>
        <p>In Diagnostic Mode (RPMR[DMD] asserted), ECI inhibits the Error
          Correction when a ECC error is detected.
        </p>
        <p>ECI is asserted by writing a '1 to ECI.</p>
        <p>ECI is negated by:
          <ol>
            <li>Writing a '0' to ECI, or</li>
            <li>Executing a Read-in Preset command.</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr>
      <td><p align="center">10</p></td>
      <td><p align="center">HCI</p></td>
      <td><p align="center">R/W</p></td>
      <td>
        <p>Header Compare Inhibit</p>
        <p>HCI is implemented only as necessary to pass certain diagnostic
          tests.
        </p>
        <p>In Diagnostic Mode (RPMR[DMD] asserted), HCI prevents reporting the
          header CRC errors. See RPER1[HCRC].
        </p>
        <p>HCI is asserted by writing a '1 to HCI.</p>
        <p>HCI is negated by:
          <ol>
            <li>Writing a '0' to HCI, or</li>
            <li>Executing a Read-in Preset command.</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr>
      <td><p align="center">9-8</p></td>
      <td><p align="center">-</p></td>
      <td><p align="center">R</p></td>
      <td>
        <p>Writes ignored.</p>
        <p>Always read as zero.</p>
      </td>
    </tr>
    <tr>
      <td><p align="center">7</p></td>
      <td><p align="center">OFD</p></td>
      <td><p align="center">R/W</p></td>
      <td>
        <p>Head offset Direction</p>
        <p>OFD is implemented only as necessary to pass certain diagnostic
          tests.
        </p>
        <p>OFD does nothing. Normally this would control the direction that the
          head is offset from the center of the track.
        </p>
        <p>OFD is asserted by writing a '1 to OFD.</p>
        <p>OFD is negated by:
          <ol>
            <li>Writing a '0' to OFD , or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI]), or</li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR]), or</li>
            <li>Executing a "Return to Center" command, or</li>
            <li>Executing a Seek command, or</li>
            <li>Executing a command that has an associated implied
              "Return to Center" command such as:
              <ol>
                <li>Write Command</li>
                <li>Write Header Command</li>
              </ol>
            </li>
          </ol>
        </p>
      </td>
    </tr>
    <tr>
      <td><p align="center">6-0</p></td>
      <td><p align="center">OFS</p></td>
      <td><p align="center">R/W</p></td>
      <td>
        <p>Head offset in 25 micro-inch increments</p>
        <p>OFS is implemented only as necessary to pass certain diagnostic
          tests.
        </p>
        <p>OFS does nothing. Normally this would control the distance that the
          head is offset from the center of the track.
        </p>
        <p>OFS is asserted by writing a '1 to OFS.</p>
        <p>OFS is negated by:
          <ol>
            <li>Writing a '0' to OFS , or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI]), or</li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR]), or</li>
            <li>Executing a "Return to Center" command, or</li>
            <li>Executing a Seek command, or</li>
            <li>Executing a command that has an associated implied
              "Return to Center" command such as:
              <ol>
                <li>Write Command</li>
                <li>Write Header Command</li>
              </ol>
            </li>
          </ol>
        </p>
      </td>
    </tr>
  </tbody>
</table>

### RPxx Desired Cylinder Register (RPDC)

A seek operation, implied or otherwise, seeks to the cylinder that is
specified in this register.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/rpxx/dc.png"></p>
<p align="center">RPxx Desired Cylinder Register (RPDC)</p>

<table border="1" align="center">
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="450">
    <tr>
      <td colspan="4"><p align="center"><b>RP Desired Cylinder (RPDC) – IO Address 776734</b></p></td>
    </tr>
    <tr>
      <td><p align="center"><b>Bit(s)</b></p></td>
      <td><p align="center"><b>Mnemonic</b></p></td>
      <td><p align="center"><b>R/W</b></p></td>
      <td><p align="center"><b>Description</b></p></td>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><p align="center">15-10</p></td>
      <td><p align="center">-</p></td>
      <td><p align="center">R</p></td>
      <td>
        <p>Writes ignored.</p>
        <p>Always read as zero.</p>
      </td>
    </tr>
    <tr>
      <td><p align="center">9-0</p></td>
      <td><p align="center">DCA</p></td>
      <td><p align="center">R/W</p></td>
      <td>
        <p>Desired Cylinder </p>
        <p>DCA is modified by writing.</p>
        <p>DCA Incremented following a read/write of the last sector of
          the last track of the cylinder.
        </p>
        <p>Cleared by:
          <ol>
            <li>Read-in Preset command, or</li>
            <li>Recalibrate command.</li>
          </ol>
        </p>
        <p>DCA is <b>NOT</b> reset by either
          asserting <em>IO Bridge Clear</em> (UBACSR[INI]), or
          asserting <em>Controller Clear</em> (RHCS1[CLR]).</p>
      </td>
    </tr>
  </tbody>
</table>

### RPxx Current Cylinder Register (RPCC)

This register contains the current head position.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/rpxx/cc.png"></p>
<p align="center">RPxx Current Cylinder Register (RPCC)</p>

<table border="1" align="center">
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="450">
    <tr>
      <td colspan="4"><p align="center"><b>RP Desired Cylinder (RPCC) – IO Address 776736</b></p></td>
    </tr>
    <tr>
      <td><p align="center"><b>Bit(s)</b></p></td>
      <td><p align="center"><b>Mnemonic</b></p></td>
      <td><p align="center"><b>R/W</b></p></td>
      <td><p align="center"><b>Description</b></p></td>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><p align="center">15-10</p></td>
      <td><p align="center">-</p></td>
      <td><p align="center">R</p></td>
      <td>
        <p>Writes ignored.</p>
        <p>Always read as zero.</p>
      </td>
    </tr>
    <tr>
      <td><p align="center">9-0</p></td>
      <td><p align="center">CCA</p></td>
      <td><p align="center">R</p></td>
      <td>
        <p>Current Cylinder Address<p>
        <p>The Current Cylinder Address (CCA) is updated with the contents
          of the Desired Cylinder Address (DCA) under the following conditions:
          <ol>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI]), or</li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR]), or</li>
            <li>After the following commands that cause head motion:</li>
            <ol>
              <li>Unload Command</li>
              <li>Seek Command </li>
              <li>Implied seek, which includes the following commands:</li>
              <ol>
                <li>Read Command, or</li>
                <li>Write Command, or</li>
                <li>Write Check Command, or</li>
                <li>Search Command</li>
              </ol>
            </ol>
          </ol>
        <p>CCA is cleared by a Recalibrate Command. </p>
        <p>Note: In Diagnostic Mode (RPMR[DMD] = '1'), everything described
          above still occurs; however, the actual RP06 head does not move.
          This causes the controller and disk to become “unsynchronized”.
          This behavior is tested by DSRPA TEST-270. Exiting Diagnostic Mode
          and executing a Recalibrate function restores synchronization.
        </p>
        </p>
      </td>
    </tr>
  </tbody>
</table>

### RPxx Error Status #2 Register (RPER2)

The RPER2 Register would normally report disk hardware status. This register is
read/write but is never modified by the disk controller.   This is tested by the
DSRPA diagnostics.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/rpxx/er2.png"></p>
<p align="center">RPxx Error Status #2 (RPER2)</p>

<table border="1" align="center">
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="450">
    <tr>
      <td colspan="4"><p align="center"><b>RP Error Status Register #2 (RPER2) – IO Address 776740</b></p></td>
    </tr>
    <tr>
      <td><p align="center"><b>Bit(s)</b></p></td>
      <td><p align="center"><b>Mnemonic</b></p></td>
      <td><p align="center"><b>R/W</b></p></td>
      <td><p align="center"><b>Description</b></p></td>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><p align="center">15</p></td>
      <td><p align="center">-</p></td>
      <td><p align="center">R/W</p></td>
      <td>
        <p>Not used</p>
        <p>Asserted by writing a '1'.</p>
        <p>Negated by one of the following:
          <ol>
            <li>Writing a '0', or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI]), or</li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR]), or</li>
            <li>Issuing a <em>Drive Clear</em> (RPCS1[FUN] = 4) command.</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr>
      <td><p align="center">14</p></td>
      <td><p align="center">-</p></td>
      <td><p align="center">R/W</p></td>
      <td>
        <p>Not used</p>
        <p>Asserted by writing a '1'.</p>
        <p>Negated by one of the following:
          <ol>
            <li>Writing a '0', or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI]), or</li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR]), or</li>
            <li>Issuing a <em>Drive Clear</em> (RPCS1[FUN] = 4) command.</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr>
      <td><p align="center">13</p></td>
      <td><p align="center">PLO</br>(PLU)</p></td>
      <td><p align="center">R/W</p></td>
      <td>
        <p>PLO unsafe</p>
        <p>Not implemented.</p>
        <p>Asserted by writing a '1'.</p>
        <p>Cleared by one of the following:
          <ol>
            <li>Writing a '0', or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI]), or</li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR]), or</li>
            <li>Issuing a <em>Drive Clear</em> (RPCS1[FUN] = 4) command.</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr>
      <td><p align="center">12</p></td>
      <td><p align="center">IXE</p></td>
      <td><p align="center">R/W</p></td>
      <td>
        <p>
        <p>Index Error</p>
        <p>Not implemented.</p>
        <p>Asserted by writing a '1'.</p>
        <p>Negated by one of the following:
          <ol>
            <li>Writing a '0', or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI]), or</li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR]), or</li>
            <li>Issuing a <em>Drive Clear</em> (RPCS1[FUN] = 4) command.</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr>
      <td><p align="center">10</p></td>
      <td><p align="center">NHS</p></td>
      <td><p align="center">R/W</p></td>
      <td>
        <p>
        <p>No Head Select</p>
        <p>Not implemented.</p>
        <p>Asserted by writing a '1'.</p>
        <p>Negated by one of the following:
          <ol>
            <li>Writing a '0', or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI]), or</li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR]), or</li>
            <li>Issuing a <em>Drive Clear</em> (RPCS1[FUN] = 4) command.</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr>
      <td><p align="center">9</p></td>
      <td><p align="center">MHS</p></td>
      <td><p align="center">R/W</p></td>
      <td>
        <p>Multiple Head Select</p>
        <p>Not implemented.</p>
        <p>Asserted by writing a '1'.</p>
        <p>Negated by one of the following:
          <ol>
            <li>Writing a '0', or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI]), or</li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR]), or</li>
            <li>Issuing a <em>Drive Clear</em> (RPCS1[FUN] = 4) command.</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr>
      <td><p align="center">8</p></td>
      <td><p align="center">WRU</p></td>
      <td><p align="center">R/W</p></td>
      <td>
        <p>Write Ready Unsafe</p>
        <p>Not implemented.</p>
        <p>Asserted by writing a '1'.</p>
        <p>Negated by one of the following:
          <ol>
            <li>Writing a '0', or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI]), or</li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR]), or</li>
            <li>Issuing a <em>Drive Clear</em> (RPCS1[FUN] = 4) command.</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr>
      <td><p align="center">7</p></td>
      <td><p align="center">ABS</p></td>
      <td><p align="center">R/W</p></td>
      <td>
        <p>Abnormal Stop</p>
        <p>Not implemented.</p>
        <p>Asserted by writing a '1'.</p>
        <p>Negated by one of the following:
          <ol>
            <li>Writing a '0', or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI]), or</li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR]), or</li>
            <li>Issuing a <em>Drive Clear</em> (RPCS1[FUN] = 4) command.</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr>
      <td><p align="center">6</p></td>
      <td><p align="center">TUF</p></td>
      <td><p align="center">R/W</p></td>
      <td>
        <p>Transitions Unsafe</p>
        <p>Not implemented.</p>
        <p>Asserted by writing a '1'.</p>
        <p>Negated by one of the following:
          <ol>
            <li>Writing a '0', or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI]), or</li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR]), or</li>
            <li>Issuing a <em>Drive Clear</em> (RPCS1[FUN] = 4) command.</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr>
      <td><p align="center">5</p></td>
      <td><p align="center">TDF</p></td>
      <td><p align="center">R/W</p></td>
      <td>
        <p>Transitions Detected Failure</p>
        <p>Not implemented.</p>
        <p>Asserted by writing a '1'.</p>
        <p>Negated by one of the following:
          <ol>
            <li>Writing a '0', or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI]), or</li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR]), or</li>
            <li>Issuing a <em>Drive Clear</em> (RPCS1[FUN] = 4) command.</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr>
      <td><p align="center">4</p></td>
      <td><p align="center">RAW</p></td>
      <td><p align="center">R/W</p></td>
      <td>
        <p>
        <p>Read And Write</p>
        <p>Not implemented.</p>
        <p>Asserted by writing a '1'.</p>
        <p>Negated by one of the following:
          <ol>
            <li>Writing a '0', or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI]), or</li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR]), or</li>
            <li>Issuing a <em>Drive Clear</em> (RPCS1[FUN] = 4) command.</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr>
      <td><p align="center">3</p></td>
      <td><p align="center">CSU</p></td>
      <td><p align="center">R/W</p></td>
      <td>
        <p>Current Switch Unsafe</p>
        <p>Not implemented.</p>
        <p>Asserted by writing a '1'.</p>
        <p>Negated by one of the following:
          <ol>
            <li>Writing a '0', or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI]), or</li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR]), or</li>
            <li>Issuing a <em>Drive Clear</em> (RPCS1[FUN] = 4) command.</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr>
      <td><p align="center">2</p></td>
      <td><p align="center">WSU</p></td>
      <td><p align="center">R/W</p></td>
      <td>
        <p>Write Select Unsafe</p>
        <p>Not implemented.</p>
        <p>Asserted by writing a '1'.</p>
        <p>Negated by one of the following:
          <ol>
            <li>Writing a '0', or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI]), or</li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR]), or</li>
            <li>Issuing a <em>Drive Clear</em> (RPCS1[FUN] = 4) command.</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr>
      <td><p align="center">1</p></td>
      <td><p align="center">CSF</p></td>
      <td><p align="center">R/W</p></td>
      <td>
        <p>Current Sink Failure</p>
        <p>Not implemented.</p>
        <p>Asserted by writing a '1'.</p>
        <p>Negated by one of the following:
          <ol>
            <li>Writing a '0', or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI]), or</li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR]), or</li>
            <li>Issuing a <em>Drive Clear</em> (RPCS1[FUN] = 4) command.</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr>
      <td><p align="center">0</p></td>
      <td><p align="center">WCU</p></td>
      <td><p align="center">R/W</p></td>
      <td>
        <p>Write Current Unsafe</p>
        <p>Not implemented.</p>
        <p>Asserted by writing a '1'.</p>
        <p>Negated by one of the following:
          <ol>
            <li>Writing a '0', or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI]), or</li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR]), or</li>
            <li>Issuing a <em>Drive Clear</em> (RPCS1[FUN] = 4) command.</li>
          </ol>
        </p>
      </td>
    </tr>
  </tbody>
</table>

### RPxx Error Status #3 Register (RPER3)

The RPER3 Register would normally report error status. This register is
read/write but is never modified by the disk controller. This is tested by
the DSRPA diagnostics.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/rpxx/er3.png"></p>
<p align="center">RPxx Error Status #3 (RPER3)</p>

<table border="1" align="center">
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="450">
    <tr>
      <td colspan="4"><p align="center"><b>RP Error Status Register #3 (RPER3) – IO Address 776742</b></p></td>
    </tr>
    <tr>
      <td><p align="center"><b>Bit(s)</b></p></td>
      <td><p align="center"><b>Mnemonic</b></p></td>
      <td><p align="center"><b>R/W</b></p></td>
      <td><p align="center"><b>Description</b></p></td>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><p align="center">15</p></td>
      <td><p align="center">OCE<br>(OCYL)</p></td>
      <td><p align="center">R/W</p></td>
      <td>
        <p>Off Cylinder Error</p>
        <p>Not implemented.</p>
        <p>Set by writing a '1' to OCE.</p>
        <p>Cleared by:</p>
        <ol>
          <li>Writing a '0' to OCE, or</li>
          <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI]), or</li>
          <li>Asserting <em>Controller Clear</em> (RHCS1[CLR]), or</li>
          <li>Issuing a <em>Drive Clear</em> (RPCS1[FUN] = 4) command.</li>
        </ol>
      </td>
    </tr>
    <tr>
      <td><p align="center">14</p></td>
      <td><p align="center">SKI</p></td>
      <td><p align="center">R/W</p></td>
      <td>
        <p>Seek Incomplete</p>
        <p>Not implemented.</p>
        <p>Set by:</p>
        <ol>
          <li>Writing a '1' to SKI</li>
          <li>Set in Maintenance Mode if you attempt to seek off the edge of
            the disk.
          </li>
        </ol>
        <p>Cleared by:</p>
        <ol>
          <li>Writing a '0' to SKI, or</li>
          <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI]), or</li>
          <li>Asserting <em>Controller Clear</em> (RHCS1[CLR]), or</li>
          <li>Issuing a <em>Drive Clear</em> (RPCS1[FUN] = 4) command.</li>
        </ol>
      </td>
    </tr>
    <tr>
      <td><p align="center">13</p></td>
      <td><p align="center">OPE</p></td>
      <td><p align="center">R/W</p></td>
      <td>
        <p>Unused.</p>
        <p>Set by writing a '1' to OPE.</p>
        <p>Cleared by:</p>
        <ol>
          <li>Writing a '0' to OPE, or</li>
          <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI]), or</li>
          <li>Asserting <em>Controller Clear</em> (RHCS1[CLR]), or</li>
          <li>Issuing a <em>Drive Clear</em> (RPCS1[FUN] = 4) command.</li>
        </ol>
      </td>
    </tr>
    <tr>
      <td><p align="center">12-7</p></td>
      <td><p align="center">-</p></td>
      <td><p align="center">R/W</p></td>
      <td>
        <p>Unused.</p>
        <p>Set by writing a '1' to any bits in this range.</p>
        <p>Cleared by:</p>
        <ol>
          <li>Writing a '0' to any bits in this range, or</li>
          <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI]), or</li>
          <li>Asserting <em>Controller Clear</em> (RHCS1[CLR]), or</li>
          <li>Issuing a <em>Drive Clear</em> (RPCS1[FUN] = 4) command.</li>
        </ol>
      </td>
    </tr>
    <tr>
      <td><p align="center">6</p></td>
      <td><p align="center">ACL</p></td>
      <td><p align="center">R/W</p></td>
      <td>
        <p>AC Low</p>
        <p>Not implemented.</p>
        <p>Set by writing a '1' to ACL.</p>
        <p>Cleared by:</p>
        <ol>
          <li>Writing a '0' to ACL, or</li>
          <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI]), or</li>
          <li>Asserting <em>Controller Clear</em> (RHCS1[CLR]), or</li>
          <li>Issuing a <em>Drive Clear</em> (RPCS1[FUN] = 4) command</li>
        </ol>
      </td>
    </tr>
    <tr>
      <td><p align="center">5</p></td>
      <td><p align="center">DCL</p></td>
      <td><p align="center">R/W</p></td>
      <td>
        <p>DC Low.</p>
        <p>Not implemented.</p>
        <p>Set by writing a '1' to DCL.</p>
        <p>Cleared by:</p>
        <ol>
          <li>Writing a '0' to DCL, or</li>
          <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI]), or</li>
          <li>Asserting <em>Controller Clear</em> (RHCS1[CLR]), or</li>
          <li>Issuing a <em>Drive Clear</em> (RPCS1[FUN] = 4) command.</li>
        </ol>
      </td>
    </tr>
    <tr>
      <td><p align="center">4</p></td>
      <td><p align="center">F34</p></td>
      <td><p align="center">R/W</p></td>
      <td>
        <p>35V Regulator Failure</p>
        <p>Not implemented.</p>
        <p>Set by writing a '1' to F35.</p>
        <p>Cleared by:</p>
        <ol>
          <li>Writing a '0' to F35, or</li>
          <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI]), or</li>
          <li>Asserting <em>Controller Clear</em> (RHCS1[CLR]), or</li>
          <li>Issuing a <em>Drive Clear</em> (RPCS1[FUN] = 4) command.</li>
        </ol>
      </td>
    </tr>
    <tr>
      <td><p align="center">3-2</p></td>
      <td><p align="center">-</p></td>
      <td><p align="center">R/W</p></td>
      <td>
        <p>Unused.</p>
        <p>Set by writing a '1' to any bits in this range.</p>
        <p>Cleared by:</p>
        <ol>
          <li>Writing a '0' to any bits in this range, or</li>
          <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI]), or</li>
          <li>Asserting <em>Controller Clear</em> (RHCS1[CLR]), or</li>
          <li>Issuing a <em>Drive Clear</em> (RPCS1[FUN] = 4) command.</li>
        </ol>
      </td>
    </tr>
    <tr>
      <td><p align="center">1</p></td>
      <td><p align="center">VLU<br>(WA0)</p></td>
      <td><p align="center">R/W</p></td>
      <td>
        <p>Velocity Unsafe.</p>
        <p>Not implemented. </p>
        <p>Set by writing a '1' to VLU.</p>
        <p>Cleared by:</p>
        <ol>
          <li>Writing a '0' to VLU</li>
          <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI])</li>
          <li>Asserting <em>Controller Clear</em> (RHCS1[CLR])</li>
          <li>Issuing a <em>Drive Clear</em> (RPCS1[FUN] = 4) command.</li>
        </ol>
      </td>
    </tr>
    <tr>
      <td><p align="center">0</p></td>
      <td><p align="center">DCU</p></td>
      <td><p align="center">R/W</p></td>
      <td>
        <p>DC Unsafe</p>
        <p>Not implemented.</p>
        <p>Set by writing a '1' to DCU.</p>
        <p>Cleared by:</p>
        <ol>
          <li>Writing a '0' to DCU, or</li>
          <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI]), or</li>
          <li>Asserting <em>Controller Clear</em> (RHCS1[CLR]), or</li>
          <li>Issuing a <em>Drive Clear</em> (RPCS1[FUN] = 4) command.</li>
        </ol>
      </td>
    </tr>
  </tbody>
</table>

### RPxx Error Position Register (RPEC1)

The ECC in the RP06 disk is a “Fire Code” with the following generator
polynomial:

<p align="center">
  g(x) = x<sup>32</sup>
       + x<sup>23</sup>
       + x<sup>21</sup>
       + x<sup>11</sup>
       + x<sup>2</sup>
       + 1 =
       (x<sup>21</sup> + 1)
       (x<sup>11</sup> + x<sup>2</sup> + 1)
</p>

The RPEC1 Register reports the error position.  The ECC (Fire Code) in the RP06
is only useful with a record length of 4644 bits or less. This is a valid
assumption because the maximum RP06 record length in 18-bit mode is 4608 bits –
which is 128 36-bit words. The record length is smaller in 16-bit mode.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/rpxx/ec1.png"></p>
<p align="center">RPxx Error Position Register (RPEC1)</p>

<table border="1" align="center" align="center">
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="450">
    <tr>
      <td colspan="4"><p align="center"><b>RP Error Position Register (RPEC1) – IO Address 776744</b></p></td>
    </tr>
    <tr>
      <td><p align="center"><b>Bit(s)</b></p></td>
      <td><p align="center"><b>Mnemonic</b></p></td>
      <td><p align="center"><b>R/W</b></p></td>
      <td><p align="center"><b>Description</b></p></td>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><p align="center">15-13</p></td>
      <td><p align="center">-</p></td>
      <td><p align="center">R</p></td>
      <td>
        <p>Writes ignored.</p>
        <p>Always read as zero.</p>
      </td>
    </tr>
    <tr>
      <td><p align="center">12-0</p></td>
      <td><p align="center">EC1</p></td>
      <td><p align="center">R</p></td>
      <td>
        <p> Not implemented.</p>
        <p>Writes ignored.</p>
        <p>Always read as zero.</p>
      </td>
    </tr>
  </tbody>
</table>

### RPxx Error Pattern Register (RPEC2)

The RPEC2 Register reports error correction data. The ECC (Fire Code) in the
RP06 can only correct burst errors with a length of 11 bits or less.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/rpxx/ec2.png"></p>
<p align="center">RPxx Error Pattern Register (RPEC2)</p>

<table border="1" align="center">
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="450">
    <tr>
      <td colspan="4"><p align="center"><b>RP Error Pattern Register (RPEC2) – IO Address 776746</b></p></td>
    </tr>
    <tr>
      <td><p align="center"><b>Bit(s)</b></p></td>
      <td><p align="center"><b>Mnemonic</b></p></td>
      <td><p align="center"><b>R/W</b></p></td>
      <td><p align="center"><b>Description</b></p></td>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><p align="center">15-12</p></td>
      <td><p align="center">-</p></td>
      <td><p align="center">R</p></td>
      <td>
        <p>Writes ignored.</p>
        <p>Always read as zero.</p>
      </td>
    </tr>
    <tr>
      <td><p align="center">11-0</p></td>
      <td><p align="center">EC2</p></td>
      <td><p align="center">R</p></td>
      <td>
        <p>Not implemented.</p>
        <p>Writes ignored.</p>
        <p>Always read as zero.</p>
      </td>
    </tr>
  </tbody>
</table>

# Functions

The RH11/RPxx can execute the following commands:

<table border="1" align="center">
  <thead>
    <col width="100">
    <col width="100">
    <col width="550">
    <tr>
      <td colspan="3"><p align="center"><b>Command Function Codes</b></p></td>
    </tr>
    <tr>
      <td><p align="center"><b>Function Code<br>(Octal)</b></p></td>
      <td><p align="center"><b>Operation</b></p></td>
      <td><p align="center"><b>Description</b></p></td>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><p align="center">0</p></td>
      <td><p align="center">No Op</p></td>
      <td>
        <p>No op</p>
        <p>Executing a No Op sets Drive Ready (RPDS[DRY]) immediately and has no other effect.</p>
      </td>
    </tr>
    <tr>
      <td><p align="center">1</p></td>
      <td><p align="center">Unload</p></td>
      <td>
        <p>Unload</p>
        <p>
          On an real RPxx disk, the unload function would unload the heads,
          spin-down the disk, off-line the disk drive. After this operation,
          the operator could change the disk pack, set the disk drive back
          on-line, spin-up the disk, and reload the heads.
        </p>
        <p>
          Unload is not implemented on the KS10 FPGA. It should probably just
          set the drive offline.
        </p>
      </td>
    </tr>
    <tr>
      <td><p align="center">2</p></td>
      <td><p align="center">Seek</p></td>
      <td>
        <p>Seek</p>
        <p>
          A seek operation moves the heads to the appropriate cylinder.
          The seek operation is governed by three registers: the Desired
          Cylinder Register (RPDC), the Current Cylinder Register (RPCC),
          and a register that retains the simulated position of the disk head.
        </p>
        <p>
          The seek operation (or an implied seek operation) is initiated when
          a seek command, search command, or data transfer command (read, write,
          or write check) is issued and the desired cylinder register is
          different than the current cylinder register.
        </p>
        <p>
          The disk will not perform the seek operation if the desired cylinder
          is the same as the current cylinder. This is tested by DSPRA TEST-262.
          The disk will not preform the seek operation to an invalid address.
        </p>
        <!--
            Will the disk still seek if the track address or the sector
            address is invalid? Right now an invalid cylinder, track, or
            sector will prevent the disk from seeking.
            TODO: Check the schematic.
          -->
        <p>
          The RP06 advertises a track-to-track seek time of 6 milliseconds and
          a track 0 to track 814 seek time of 53 milliseconds. In the accurate
          mode, the seek timing that is implemented in the KS10 FPGA is
          tabularized below:
          <div>
            <div align="center">
              <table border="1">
                <thead>
                  <col width="150">
                  <col width="150">
                  <tr>
                    <td colspan="2"><p align="center"><b>RP06 Seek Timing</b></p></td>
                  </tr>
                  <tr>
                    <td><p align="center"><b>Seek Distance<br>(cylinders)</b></p></td>
                    <td><p align="center"><b>Seek Time<br>(milliseconds)</b></p></td>
                  </tr>
                </thead>
                <tbody>
                  <tr>
                    <td><p align="center">0</p></td>
                    <td><p align="center">N/A</p></td>
                  </tr>
                  <tr>
                    <td><p align="center">1</p></td>
                    <td><p align="center">5</p></td>
                  </tr>
                  <tr>
                    <td><p align="center">2-3</p></td>
                    <td><p align="center">10</p></td>
                  </tr>
                  <tr>
                    <td><p align="center">4-7</p></td>
                    <td><p align="center">15</p></td>
                  </tr>
                  <tr>
                    <td><p align="center">8-15</p></td>
                    <td><p align="center">20</p></td>
                  </tr>
                  <tr>
                    <td><p align="center">16-31</p></td>
                    <td><p align="center">25</p></td>
                  </tr>
                  <tr>
                    <td><p align="center">32-63</p></td>
                    <td><p align="center">30</p></td>
                  </tr>
                  <tr>
                    <td><p align="center">64-127</p></td>
                    <td><p align="center">35</p></td>
                  </tr>
                  <tr>
                    <td><p align="center">128-255</p></td>
                    <td><p align="center">40</p></td>
                  </tr>
                  <tr>
                    <td><p align="center">256-511</p></td>
                    <td><p align="center">45</p></td>
                  </tr>
                  <tr>
                    <td><p align="center">512-813<p></td>
                    <td><p align="center">50</p></td>
                  </tr>
                </tbody>
              </table>
            </div>
          </div>
        </p>
        <p>
          When the RPXX is in Diagnostic Mode (RPMR[DMD] = '1') the disk head
          does not move when a seek command is issued. If the seek command is
          aborted by asserting a Controller Clear Command (RHCS1[CLR]), the
          current cylinder register is updated with the contents of the desired
          cylinder register. Therefore the current cylinder and the position of
          the disk head can become unsynchronized. A recalibrate command will
          restore synchronization.
        </p>
        <p>
          An Seek Incomplete error (RPER3[SKI] = '1') may only be created in
          Diagnostic Mode and is asserted when the current cylinder and the
          disk head are unsynchronized as describe above and the disk is
          commanded to seek off of the edge of the disk – either toward the
          center of the disk or toward the edge of the disk.  A Seek Incomplete
          error also causes the controller to execute an auto-recalibrate
          operation.  The Seek Incomplete error and auto-recalibration
          operation is tested by DSRPA TEST-270.
        </p>
      </td>
    </tr>
    <tr>
      <td><p align="center">3</p></td>
      <td><p align="center">Recalibrate</p></td>
      <td>
        <p>Recalibrate</p>
        <p>
          The recalibrate function drives the disk to cylinder 0 and clears
          the Current Cylinder register (RPCC). The recalibrate timing is the
          same as a seek from the current cylinder to cylinder 0.
        </p>
      </td>
    </tr>
    <tr>
      <td><p align="center">4</p></td>
      <td><p align="center">Drive<br>Clear</p></td>
      <td>
        <p>Drive Clear</p>
        <p>
          Resets the selected disk device only. This does not affect disk
          devices. The Drive Clear function clears GO (CSR1[GO]) immediately.
        </p>
      </td>
    </tr>
    <tr>
      <td><p align="center">5</p></td>
      <td><p align="center">Release</p></td>
      <td>
        <p>Release</p>
        <p>
          The release command is used by dual port operations. This command
          performs Drive Clear function and releases the Drive for use by
          the other controller. Dual port operation is not implemented so this
          command just performs a Drive Clear function.
        </p>
      </td>
    </tr>
    <tr>
      <td><p align="center">6</p></td>
      <td><p align="center">Offset</p></td>
      <td>
        <p>Offset</p>
        <p>
          The offset command moves the disk head off of the centerline of the
          track by some fraction of the track spacing (“micro”-seek) and is
          used to extract data from a misaligned disk pack (among other things).
        </p>
        <p>
          The amount of offset is controlled by the RPOF[OFS] bits.
        </p>
      </td>
    </tr>
    <tr>
      <td><p align="center">7</p></td>
      <td><p align="center">Center</p></td>
      <td>
        <p>Return to Centerline</p>
        <p>
          This function returns the head position back to the centerline of
          the track.
        </p>
      </td>
    </tr>
    <tr>
      <td><p align="center">10</p></td>
      <td><p align="center">Preset</p></td>
      <td>
        <p>Read-in Preset</p>
        <p>
          The Preset command does the following:
          <ol>
            <li>Sets the Volume Valid (RPDS[VV]) bit, and</li>
            <li>Clears the Sector Address Register (RPDA[SA]), and</li>
            <li>Clears the Track Address Register (RPDA[TA]), and</li>
            <li>Clears the Desired Cylinder Address Register (RPDC[DCA]),
              and
            </li>
            <li>Clears the 16-bit format bit (RPOF[FMT22]), and</li>
            <li>Clears the Header Compare Inhibit bit (RPOF[HCI]), and</li>
            <li>Clears the Error Correction Inhibit bit (RPOF[ECI]).</li>
          </ol>
        </p>
        <p>
          The Preset command is often used to initialize the device prior to
          bootstrap.
        </p>
      </td>
    </tr>
    <tr>
      <td><p align="center">11</p></td>
      <td><p align="center">Pack Ack</p></td>
      <td>
        <p>Pack Acknowledge</p>
        <p>
          If Composite Error is negated (RPDS[ERR] = '0'), the functions
          asserts Volume Valid bit in the Drive Status Register
          (RPDS[VV] = '1').
        </p>
      </td>
    </tr>
    <tr>
      <td><p align="center">14</p></td>
      <td><p align="center">Search</p></td>
      <td>
        <p>Search</p>
        <p>
          A search operation occurs after the seek operation and after the
          head selection operation. The search operation reads the sector
          headers and finds a specific sector on the selected track.
        </p>
        <p>
          A search operation may include an implied seek operation.
        </p>
        <p>A search operation may be separate from all other operations or
          may be part of a data transfer operation. The search time is
          related to the rotation speed of the disk. The minimum search time
          is zero if the disk is exactly the correct position to start
          reading data. The maximum search time is one complete rotation
          of the disk.  In the case of the RP06, the disk rotates at 3600
          RPM; therefore the maximum search time is 16.67 milliseconds and
          the average search time is 8.33 milliseconds.
        </p>
        <p>
          The KS10 FPGA can simulate the disk rotation such that the sector
          under the head is constantly changing at a rate that is correct for
          the disk drive. The sector under the head is visible via the RPLA
          register.  This is a very accurate simulation of disk rotation but
          is very slow. This level of simulation fidelity is required to pass
          some of the DSRPA diagnostics. For example: the DSRPA TEST-302
          diagnostic watches the RPLA register and verifies that the sector
          under the head (RPLA register) is the same as the desired sector
          (RPDS register) when the seek operation completes.
        </p>
        <p>
          The KS10 FPGA can also simulate a seek operation as just a short
          time delay. This is essentially the tactic used by SIMH.  This is
          faster but less accurate and will fail some of the diagnostic tests.
        </p>
        <p>
          The selection between the fast search operation or the accurate
          search operation is controlled by a conditional compile in the
          Verilog code. The code must be re-synthesized to change the type
          of seek operation.
        </p>
        <p>
          The search function can also operate in Diagnostic Mode. In
          Diagnostic Mode, the search operation completes when a Diagnostic
          Index Pulse is created via bit-banging the Diagnostic Index bit
          (RPMR[DIND]) of the Maintenance Register.
        </p>
        <p>
          Regardless of Diagnostic Mode, the search command completes on
          a Class B Error.
        </p>
      </td>
    </tr>
    <tr>
      <td><p align="center">24</p></td>
      <td><p align="center">Write<br>Check</p></td>
      <td>
        <p>Write Check</p>
        <p>
          The Write Check operation does a word-by-word comparison between the
          contents of memory and the data read from disk drive. The status
          registers are update during the operation as follows:
          <ul>
            <li>The Word Counter (RPWC) is incremented by two for every word
              compared with memory.
            </li>
            <li>The Base Address (RPBA) is incremented by four for every word
              compared with memory.
            </li>
          </ul>
        </p>
        <p>
          The Write Check operation terminates when the Word Count Register
          (RPWC) increments to zero.
        </p>
        <p>
          When completed, the Write Check operation asserts Drive Ready
          (MTDS[DRY] = '1').
        </p>
        <p>
          If a mismatch is detected, a Write Check Error is asserted
          (RPCS2[WCE] = '1').
        </p>
        <p>
          Note: as far as the disk drive is concerned, a Write Check operation
          is identical to a Read operation. The comparison is handled in the
          RH11.
        </p>
      </td>
    </tr>
    <tr>
      <td><p align="center">25</p></td>
      <td><p align="center">Write<br>Check<br>Header</p></td>
      <td>
        <p>Write Check Header</p>
        <p>
          I don't actually know how this works or if this is used for anything.
          It does not seem necessary for the diagnostic programs.
        </p>
        <p>
          When completed, the Write Check Header operation asserts Drive
          Ready (MTDS[DRY] = '1').
        </p>
      </td>
    </tr>
    <tr>
      <td><p align="center">30</p></td>
      <td><p align="center">Write</p></td>
      <td>
        <p>Write</p>
        <p>
          The Write operation reads data from memory and transfers the data to
          the disk drive. The status registers are updated during the
          operation as follows:
          <ul>
            <li>The Word Counter (RPWC) is incremented by two for every word
              read from memory.
            </li>
            <li>The Base Address (RPBA) is incremented by four for every word
              read from memory.
            </li>
          </ul>
        </p>
        <p>
          The Write operation terminates when the Word Count Register (RPWC)
          increments to zero. If a partial sector is written, the remainder
          of the sector is written with zeros.
        </p>
        <p>
          When completed, the Write operation asserts Drive Ready
          (MTDS[DRY] = '1').
        </p>
      </td>
    </tr>
    <tr>
      <td><p align="center">31</p></td>
      <td><p align="center">Write<br>Header</p></td>
      <td>
        <p>Write Header</p>
        <p>
          On a real disk drive, the Write Header operation is used during the
          disk format process to write the sector header onto the disk pack.
        </p>
        <p>
          On the KS10, the parts of Write Header operation is implemented
          which saves the sector data to a RAM Buffer in order to pass some
          diagnostics.
        </p>
        <p>
          When completed, the Write Header operation asserts Drive Ready
          (MTDS[DRY] = '1').
        </p>
      </td>
    </tr>
    <tr>
      <td><p align="center">34</p></td>
      <td><p align="center">Read</p></td>
      <td>
        <p>Read</p>
        <p>
          The Read Forward operation reads data from the Disk Drive and
          transfers the data to memory. The status registers are updated
          during the operation as follows:
          <ul>
            <li>The Word Counter (RPWC) is incremented by two for every word
              written to memory.
            </li>
            <li>The Base Address (RPBA) is incremented by four for every word
              written to memory.
            </li>
          </ul>
        </p>
        <p>
          The Read operation terminates when the Word Count Register (RPWC)
          increments to zero.
        <p>
        <p>
          When completed, the Read command asserts Drive Ready
          (MTDS[DRY] = '1').
        </p>
        <p>
          Note: when a read of a partial sector is requested, only the
          requested data is written to memory. Whether or not the whole
          sector is read from the disk drive is unknown and is invisible
          to the system.
        </p>
      </td>
    </tr>
    <tr>
      <td><p align="center">35</p></td>
      <td><p align="center">Read<br>Header</p></td>
      <td>
        <p>Read Header</p>
        <p>
          On a real disk drive, the Read Header operation is used to readback
          the sector header off of the disk pack to verify that it is correct.
        </p>
        <p>
          On the KS10, the parts of Read Header operation is implemented which
          can readback the sector data from a RAM Buffer in order to pass some
          diagnostics.
        </p>
        <p>
          When completed, the Read Header operation asserts Drive Ready
          (MTDS[DRY] = '1').
        </p>
      </td>
    </tr>
  </tbody>
</table>

## Status

The RH11 Massbus Controller and RP06 Disk array appears to be working.

There may be minor issues with interrupts as this is probably not tested by the
DSRPA diagnostics.

The diagnostic status of the RH11 and RP06 is summarized below:

<pre>
DIAGNOSTIC                            Result
---------------------------------------------------------------- ------
DSRPAC0 DECSYSTEM 2020 KS10/RH11 - RP06 BASIC DEVICE DIAGNOSTIC  <a href="https://github.com/KS10FPGA/KS10FPGA/issues/8"><span style="color: #00b050"><u>Pass</u></span></a>
DSRMB0  DECSYSTEM 2020 RH11 - RM03/RP06 - RELIABILITY DIAGNOSTIC <span style="color: #ff0000">Fail</span>
</pre>

Click on the underlined <span style="color: #00b050"><u>Pass</u></span>/<span style="color: #ff0000"><u>Fail</u></span>
issues links in the table above for more information regarding status.

## Emulated Disk Benchmarks

<pre>
* SMMON [DSQDC] - DECSYSTEM 2020 DIAGNOSTIC MONITOR - VER 0.3 *

SMMON CMD - <b>DSRMB</b>

DSRMB - DECSYSTEM 2020 RH11 - RM03/RP06 - RELIABILITY DIAGNOSTIC
VERSION 0.2, SV=0.3, CPU#=4097, MCV=130, MCO=470, HO=0, KASW=003740 000000

TTY SWITCH CONTROL ? - 0,S OR Y &lt;CR&gt; - <b>Y</b>

LH SWITCHES <# OR ?> - <b>10</b>
RH SWITCHES <# OR ?> - <b>20000</b>
SWITCHES = 000010 020000

MEMORY MAP =
FROM     TO          SIZE/K
00000000 03777777       1024


RH11 - 1 - MASSBUS CONFIGURATION
DRIVE - STATUS OF UNIT FOUND

0 - RP06, DRIVE SER. NO.=0011., (OFFLINE)
1 - RP06, DRIVE SER. NO.=0012., (OFFLINE)
2 - RP06, DRIVE SER. NO.=0013., (ONLINE), WRT PROTECTED
*** 11 FORMATTED BY, DRIVE SER. NO.=0000.,
NAME    ID      TYPE

3 - RP06, DRIVE SER. NO.=0014., (OFFLINE)
4 - RP06, DRIVE SER. NO.=0015., (OFFLINE)
5 - RP06, DRIVE SER. NO.=0016., (OFFLINE)
6 - RP06, DRIVE SER. NO.=0017., (ONLINE), WRT ENABLED
*** 10 FORMATTED BY, DRIVE SER. NO.=0000.,
NAME    ID      TYPE

7 - RP06, DRIVE SER. NO.=0018., (ONLINE), WRT ENABLED
*** 10 FORMATTED BY, DRIVE SER. NO.=0000.,
NAME    ID      TYPE


WHAT DRIVE(S) TO BE TESTED (00 TO 77, ALL, H=HELP)? - <b>7</b>

TYPE "H" FOR TEST NAME HELP MESSAGE
WHAT TEST ? - <b>13</b>

PTIME

POSITION TIMING TESTS - ALL TIMES IN MILLISECONDS

DRIVE   HIGH    LOW     RANGE   AVERAGE
-----   ----    ---     -----   -------

        ROTATIONAL VELOCITY

07      2.3     1.8     0.5     1.9

        RECALIBRATE TEST - 100. ITERATIONS

07      0.0     0.0     0.0     0.0

        ALL SINGLE CYLINDER FORWARD SEEKS

07      5.0     5.0     0.0     5.0

        ALL SINGLE CYLINDER REVERSE SEEKS

07      5.0     5.0     0.0     5.0

        INCREMENTAL FORWARD SEEKS

07      50.1    5.0     45.0    43.8

        INCREMENTAL REVERSE SEEKS

07      50.1    5.0     45.0    43.8

        500. RANDOM SEEKS

07      50.1    5.0     45.0    40.4

        AVERAGE SEEK TIME - 100. ITERATIONS

07      40.0    40.0    0.0     40.0

        MAXIMUM SEEK TIME - 100. ITERATIONS

07      50.1    50.1    0.0     50.1

====================

WHAT TEST ? -
</pre>
