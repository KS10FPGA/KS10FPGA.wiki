<!--
Copyright 2022 Rob Doyle
SPDX-License-Identifier: GPL-2.0
-->

# Massbus Disk Controller (RP)

This Massbus Disk Controller provides an Massbus interface to 8 Disk Drives. A
block diagram of the RH11 Massbus Interface and the Massbus Disk Controller is
illustrated below:

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/rpxx/Massbus_disk_controller.png"></p>

Unlike a genuine DEC Massbus-based system whereas each disk drive has an
independant Massbus interface and has independant rotating storage media; the
implementation in the KS10 FPGA shares the Massbus interface and uses a single
modern inexpensive solid state Secure Digital High Capacity (SDHC) as the
storage media for all 8 disk drives.

Although the term "Massbus" is used above, the Massbus implemention in
the KS10 FPGA barely resembles a DEC Massbus implementation although it
serves exactly the same purpose. The Massbus interface differs in the
following areas:

<ul>
  <li>Data paths in the KS10 FPGA are not tristate or bi-directional and are
      36-bits wide. There is a seperate data path for data going to the
      Massbus device and for data coming from the Massbus device.</li>
  <li>The interface is fully synchronous and operates at the CPU clock speed.
      It is much faster than Massbus.</li>
  <li>Massbus register addressing is retained.</li>
  <li>Control bus and data bus parity is not implemented.</li>
</ul>

While the picture above shows RP06 drives, the disk controller is fully
parameterized to support the implementation of varying sized (and geometry) disk
drives and <em>can</em> control any type of supported disk drives. Having said
that, only the RP06 has received any testing at all.

Massbus Disk Controller can be conditionally compiled to support the following
disk drive types:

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
the massbus.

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

The SD Card Interface State Machine configures the SD Card and peforms
read, write, and write-check operations.

## Disk Parameters

These disk geometries are summarized as follows:

<div>
  <div align="center">
    <table border="1">
      <thead>
        <col width="200">
        <col width="80">
        <col width="80">
        <col width="80">
        <col width="80">
        <col width="80">
        <col width="80">
        <tr>
          <td colspan="7"><p align="center"><strong>Common PDP-10 Disk Parameters</strong></p></td>
        </tr>
        <tr>
          <td><p align="center"><strong>Parameter</strong></p></td>
          <td><p align="center"><strong>RM02/RM03</strong></p></td>
          <td><p align="center"><strong>RM05</strong></p></td>
          <td><p align="center"><strong>RM80</strong></p></td>
          <td><p align="center"><strong>RP04/RP05</strong></p></td>
          <td><p align="center"><strong>RP06</strong></p></td>
          <td><p align="center"><strong>RP07</strong></p></td>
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
  </div>
</div>

See <a href="https://groups.google.com/forum/#!msg/alt.sys.pdp10/PmbYHKCUqmY/TRIFBkROulsJ">this discussion</a> regarding TOPS-10 and Tops-20 support of the RP07.

The disk type is altered by modifying the 'condition compiles' in the Verilog
code. Right now, only the RP06 has received any testing at all.  The other disk
types will be tested at a later time.

## Compatibility between Massbus Disk Drives and the SD Card

The SD Card is actually a pretty good match to the Massbus disk drives of the
day. Compatibility issues between the disk drives and SD Card storage will be
discussed in the following sections.

### Sector Size

As background, the DEC PDP-10 Massbus disks all used 128 36-bit words per sector.
The SD Card, by default, supports a 512-byte sector size. The mapping between the
two different types of storage media is important to understand.

As with SIMH, the KS10 FPGA stores the 36-bit data in an 64-bit (8-byte) data
word. It is a simple calculation to show that a sector of PDP-10 disk storage
requires exactly 1024 bytes of SD Card storage. Therefore each sector of the
Massbus disk requires exactly two sectors of SD storage.

Thus the mapping between disk sectors and SD Card sectors is straight forward.

### Sector Addressing

Massbus disks used Cylinder, Track, and Sector addressing while the SD Card
uses a 32-bit Linear Sector Address.

The Massbus Disk controller in the FPGA simply calculates the Linear Sector
Address based on the Cylinder, Track, and Sector address using the following
equation:

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/rpxx/linear_sector_address.png"></p>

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

The SD Card has no inherent seek time or search time (rotational latency).
These delays are emulated (added) by the FPGA firmware.

The Massbus Disk Controller can be conditionally compiled in one of two modes:
"fast and loose" or "slow but accurate". The "slow but accurate" mode is
required to pass many of the DSRPA diagnostics. In this mode, the FPGA simulates
head motion (seek times), disk rotation (search times), and data transfer rates.
The "fast and loose" mode just uses the SD Card with very little external delays.
That seems to be good enough for everything but everything except the diagnostics
and is consistent with the SIMH implementation.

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

<div>
  <div align="center">
    <table border="1">
      <thead>
        <col width="100">
        <col width="100">
        <col width="100">
        <col width="100">
        <col width="100">
        <col width="300">
        <tr>
          <td colspan="6"><p align="center"><strong>RPxx Device Registers</strong></p></td>
        </tr>
        <tr>
          <td><p align="center"><strong>Unibus Address</strong></p></td>
          <td><p align="center"><strong>Massbus Address<br>(Octal)</strong></p></td>
          <td><p align="center"><strong>RP Register Name</strong></p></td>
          <td><p align="center"><strong>RM Register Name</strong></p></td>
          <td><p align="center"><strong>R/W</strong></p></td>
          <td><p align="center"><strong>Register Description</strong></p></td>
        </tr>
      </thead>
      <tr>
        <td><p align="center">776700</p></td>
        <td><p align="center">0</p></td>
        <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/RPxx-Disk-Simulator#rpxx-control-and-status-1-register-rpcs1">RPCS1</a></p></td>
        <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/RPxx-Disk-Simulator#rpxx-control-and-status-1-register-rpcs1">RMCS1</a></p></td>
        <td><p align="center">R/W</p></td>
        <td><p align="left">Control and Status Register #1</p></td>
      </tr>
      <tr>
        <td><p align="center">776702</p></td>
        <td><p align="center">-</p></td>
        <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/RH11-Massbus-Controller#rh11-word-count-rhwc-register">RPWC</a></p></td>
        <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/RH11-Massbus-Controller#rh11-word-count-rhwc-register">RMWC</a></p></td>
        <td><p align="center">R/W</p></td>
        <td><p align="left">Word Count Register</p></td>
      </tr>
      <tr>
        <td><p align="center">776704</p></td>
        <td><p align="center">-</p></td>
        <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/RH11-Massbus-Controller#rh11-bus-address-rhba-register">RPBA</a></p></td>
        <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/RH11-Massbus-Controller#rh11-bus-address-rhba-register">RMBA</a></p></td>
        <td><p align="center">R/W</p></td>
        <td><p align="left">Bus Address Register</p></td>
      </tr>
      <tr>
        <td><p align="center">776706</p></td>
        <td><p align="center">5</p></td>
        <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/RPxx-Disk-Simulator#rpxx-disk-address-register-rpda">RPDA</a></p></td>
        <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/RPxx-Disk-Simulator#rpxx-disk-address-register-rpda">RMDA</a></p></td>
        <td><p align="center">R/W</td>
        <td><p align="left">Disk Address Register</p></td>
      </tr>
      <tr>
        <td><p align="center">776710</p></td>
        <td><p align="center">-</p></td>
        <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/RH11-Massbus-Controller#rh11-control-and-status-2-rhcs2-register">RHCS2</a></p></td>
        <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/RH11-Massbus-Controller#rh11-control-and-status-2-rhcs2-register">RMCS2</a></p></td>
        <td><p align="center">R/W</td>
        <td><p align="left">Control and Status Register #2</p></td>
      </tr>
      <tr>
        <td><p align="center">776712</p></td>
        <td><p align="center">1</p></td>
        <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/RPxx-Disk-Simulator#rpxx-drive-status-register-rpds">RPDS</a></p></td>
        <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/RPxx-Disk-Simulator#rpxx-drive-status-register-rpds">RMDS</a></p></td>
        <td><p align="center">R</p></td>
        <td><p align="left">Drive Status Register</p></td>
      </tr>
      <tr>
        <td><p align="center">776714</p></td>
        <td><p align="center">2</p></td>
        <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/RPxx-Disk-Simulator#rpxx-error-1-register-rper1">RPER1</a></p></td>
        <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/RPxx-Disk-Simulator#rpxx-error-1-register-rper1">RMER1</a></p></td>
        <td><p align="center">R/W</p></td>
        <td><p align="left">Error Register #1 Register</p></td>
      </tr>
      <tr>
        <td><p align="center">776716</p></td>
        <td><p align="center">4</p></td>
        <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/RPxx-Disk-Simulator#rpxx-attention-summary-register-rpas">RPAS</a></p></td>
        <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/RPxx-Disk-Simulator#rpxx-attention-summary-register-rpas">RMAS</a></p></td>
        <td><p align="center">R/W</p></td>
        <td><p align="left">Attention Summary Register</p></td>
      </tr>
      <tr>
        <td><p align="center">776720</p></td>
        <td><p align="center">7</p></td>
        <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/RPxx-Disk-Simulator#rpxx-look-ahead-register-rpla">RPLA</a></p></td>
        <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/RPxx-Disk-Simulator#rpxx-look-ahead-register-rpla">RMLA</a></p></td>
        <td><p align="center">R</p></td>
        <td><p align="left">Look Ahead Register</p></td>
      </tr>
      <tr>
        <td><p align="center">776724</p></td>
        <td><p align="center">3</p></td>
        <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/RPxx-Disk-Simulator#rpxx-maintenance-register-rpmr">RPMR</a></p></td>
        <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/RPxx-Disk-Simulator#rpxx-maintenance-register-rpmr">RMMR1</a></p></td>
        <td><p align="center">R/W</p></td>
        <td><p align="left">Maintenance Register</p></td>
      </tr>
      <tr>
        <td><p align="center">776726</p></td>
        <td><p align="center">6</p></td>
        <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/RPxx-Disk-Simulator#rpxx-drive-type-register-rpdt">RPDT</a></p></td>
        <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/RPxx-Disk-Simulator#rpxx-drive-type-register-rpdt">RMDT</a></p></td>
        <td><p align="center">R</p></td>
        <td><p align="left">Drive Type Register</p></td>
      </tr>
      <tr>
        <td><p align="center">776730</p></td>
        <td><p align="center">10</p></td>
        <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/RPxx-Disk-Simulator#rpxx-serial-number-register-rpsn">RPSN</a></p></td>
        <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/RPxx-Disk-Simulator#rpxx-serial-number-register-rpsn">RMSN</a></p></td>
        <td><p align="center">R</p></td>
        <td><p align="left">Serial Number Register</p></td>
      </tr>
      <tr>
        <td><p align="center">776732</p></td>
        <td><p align="center">11</p></td>
        <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/RPxx-Disk-Simulator#rpxx-offset-register-rpof">RPOF</a></p></td>
        <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/RPxx-Disk-Simulator#rpxx-offset-register-rpof">RMOF</a></p></td>
        <td><p align="center">R/W</p></td>
        <td><p align="left">Offset Register</p></td>
      </tr>
      <tr>
        <td><p align="center">776734</p></td>
        <td><p align="center">12</p></td>
        <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/RPxx-Disk-Simulator#rpxx-desired-cylinder-register-rpdc">RPDC</a></p></td>
        <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/RPxx-Disk-Simulator#rpxx-desired-cylinder-register-rpdc">RMDC</a></p></td>
        <td><p align="center">R/W</p></td>
        <td><p align="left">Desired Cylinder Register</p></td>
      </tr>
      <tr>
        <td rowspan="2"><p align="center">776736</p></td>
        <td rowspan="2"><p align="center">13</p></td>
        <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/RPxx-Disk-Simulator#rpxx-current-cylinder-register-rpcc">RPCC</a></p></td>
        <td><p align="center">-</p></td>
        <td><p align="center">R</p></td>
        <td><p align="left">Current Cylinder</p></td>
      </tr>
      <tr>
        <td><p align="center">-</p></td>
        <td><p align="center">RMHR</p></td>
        <td><p align="center">R</p></td>
        <td><p align="left">Holding Register</p></td>
      </tr>
      <tr>
        <td rowspan="2"><p align="center">776740</p></td>
        <td rowspan="2"><p align="center">14</p></td>
        <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/RPxx-Disk-Simulator#rpxx-error-status-2-register-rper2">RPER2</a></p></td>
        <td><p align="center">-</p></td>
        <td><p align="center">R/W</p></td>
        <td><p align="left">Error Register #2</p></td>
      </tr>
      <tr>
        <td><p align="center">-</p></td>
        <td><p align="center">RMMR2</p></td>
        <td><p align="center">R</p></td>
        <td><p align="left">Maintenance Register #2</p></td>
      </tr>
      <tr>
        <td rowspan="2"><p align="center">776742</p></td>
        <td rowspan="2"><p align="center">15</p></td>
        <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/RPxx-Disk-Simulator#rpxx-error-status-3-register-rper3">RPER3</a></p></td>
        <td><p align="center">-</p></td>
        <td><p align="center">R/W</p></td>
        <td><p align="left">Error Register #3</p></td>
      </tr>
      <tr>
        <td><p align="center">-</p></td>
        <td><p align="center">RMER2</p></td>
        <td><p align="center">R/W</p></td>
        <td><p align="left">Error Register #2</p></td>
      </tr>
      <tr>
        <td><p align="center">776744</p></td>
        <td><p align="center">16</p></td>
        <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/RPxx-Disk-Simulator#rpxx-error-position-register-rpec1">RPEC1</a></p></td>
        <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/RPxx-Disk-Simulator#rpxx-error-position-register-rpec1">RMEC1</a></p></td>
        <td><p align="center">R</p></td>
        <td><p align="left">ECC Position Register</p></td>
      </tr>
      <tr>
        <td><p align="center">776746</p></td>
        <td><p align="center">17</p></td>
        <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/RPxx-Disk-Simulator#rpxx-error-pattern-register-rpec2">RPEC2</a></p></td>
        <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/RPxx-Disk-Simulator#rpxx-error-pattern-register-rpec2">RMEC2</a></p></td>
        <td><p align="center">R</p></td>
        <td><p align="left">ECC Pattern Register</p></td>
      </tr>
    </table>
  </div>
<div>

## Register Set

### RPxx Control and Status #1 Register (RPCS1)

Some of the bits in the RPCS1 Register are implemented in the RH11 Controller and some bits are implemented in the RPxx Device.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/rpxx/cs1.png"></p>
<p align="center">RPxx Control and Status Register #1 (RPCS1)</p>

<div>
  <div align="center">
    <table border="1">
      <thead>
        <col width="100">
        <col width="100">
        <col width="100">
        <col width="50">
        <col width="400">
        <tr>
          <td colspan="5"><p align="center"><strong>RP Control and Status Register #1 (RPCS1) – IO Address 776700</strong></p></td>
        </tr>
        <tr>
          <td><p align="center"><strong>Bit(s)</strong></p></td>
          <td><p align="center"><strong>Mnemonic</strong></p></td>
          <td><p align="center"><strong>R/W</strong></p></td>
          <td colspan="2"><p align="center"><strong>Description</strong></p></td>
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
            <p>Always read as 1</p>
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
            <p align="left"
              Controller Function<br>
              FUN is only modified by writing to this field.<br>
              <em>FUN is NOT reset by either the IO Bridge Clear or Controller Clear.</em>
            </p>
          </td>
        </tr>
        <tr>
          <td><p align="center"><strong>Code<br>(octal)</strong></p></td>
          <td><p align="center"><strong>Description</strong></b></p></td>
        </tr>
        <tr>
          <td><p align="center">00</p></td>
          <td><p>No operation</p></td>
        </tr>
        <tr>
          <td><p align="center">01</p></td>
          <td><p>Seek</p></td>
        </tr>
         <tr>
          <td><p align="center">02</p></td>
          <td><p>Seek</p></td>
        ​</tr>
        <tr>
          <td><p align="center">03</p></td>
          <td><p>Recalibrate</p></td>
        ​</tr>
        <tr>
          <td><p align="center">04</p></td>
          <td><p>Drive Clear</p></td>
        ​</tr>
        <tr>
          <td><p align="center">05</p></td>
          <td><p>Release</p></td>
        ​</tr>
        <tr>
          <td><p align="center">06</p></td>
          <td><p>Offset</p></td>
        ​</tr>
        <tr>
          <td><p align="center">07</p></td>
          <td><p>Return to center</p></td>
        ​</tr>
        <tr>
          <td><p align="center">10</p></td>
          <td><p>Read-in preset</p></td>
        ​</tr>
        <tr>
          <td><p align="center">11</p></td>
          <td><p>Pack acknowledge</p></td>
        ​</tr>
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
            <p align="left">
              Execute function specified in FUN field.<br>
              Set by writing a 1 with Parity Test (RHCS2[PAT]) negated.<br>
              Cleared when the command completes.<br>
              <em>This register is NOT reset by either the IO Bridge Clear or Controller Clear.</em><br>
              Note: The unit will not execute a command with incorrect parity.
            </p>
          </td>
        </tr>
      </tbody>
    </table>
  </div>
</div>

### RPxx Disk Address Register (RPDA)

This register addresses the sector and track of the selected unit.

The Sector Address is used by the "search command" - either implied or otherwise.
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

<div>
  <div align="center">
    <table border="1">
      <thead>
        <col width="100">
        <col width="100">
        <col width="100">
        <col width="450">
        <tr>
          <td colspan="4"><p align="center"><strong>RP Disk Address Register (RPDA) – IO Address 776706</strong></p></td>
        </tr>
        <tr>
          <td><p align="center"><strong>Bit(s)</strong></p></td>
          <td><p align="center"><strong>Mnemonic</strong></p></td>
          <td><p align="center"><strong>R/W</strong></p></td>
          <td><p align="center"><strong>Description</strong></p></td>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td><p align="center">15-8</p></td>
          <td><p align="center">TA</p></td>
          <td><p align="center">R/W</p></td>
          <td>
            <p align="left">Track address.<br>
              Altered by writing.<br>
              Cleared by Read-in Preset command.<br>
              <em>This register is NOT reset by either the IO Bridge Clear or Controller Clear.</em><br>
              Note: The track address must be valid for the type of disk.  The number bits in this register
              field that are actually implemented will depend on the disk drive parameters.
            </p>
          </td>
        </tr>
        <tr>
          <td><p align="center">7-0</p></td>
          <td><p align="center">SA</p></td>
          <td><p align="center">R/W</p></td>
          <td>
            <p align="left">Sector address.<br>
              Altered by writing.<br>
              Cleared by Read-in Preset command.<br>
              <em>This register is NOT reset by either the IO Bridge Clear or Controller Clear.</em><br>
              Note: The sector address must be valid for the type of disk.  The number bits in this register
              field that are actually implemented will depend on the disk drive parameters.
            </p>
          </td>
        </tr>
      </tbody>
    </table>
  </div>
</div>


### RPxx Drive Status Register (RPDS)

This register reports the status of the disk drive

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/rpxx/ds.png"></p>
<p align="center">RPxx Drive Status Register (RPDS)</p>

<div>
  <div align="center">
    <table border="1">
      <thead>
        <col width="100">
        <col width="100">
        <col width="100">
        <col width="450">
        <tr>
          <td colspan="4"><p align="center"><strong>RP Drive Status Register (RPDS) – IO Address 776712</strong></p></td>
        </tr>
        <tr>
          <td><p align="center"><strong>Bit(s)</strong></p></td>
          <td><p align="center"><strong>Mnemonic</strong></p></td>
          <td><p align="center"><strong>R/W</strong></p></td>
          <td><p align="center"><strong>Description</strong></p></td>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td><p align="center">15</p></td>
          <td><p align="center">ATA</p></td>
          <td><p align="center">R</p></td>
          <td>
            <p align="left">
             Attention Active<br>
             ATA is asserted under the following conditions:
             <ol>
               <li>The disk transitions to “on-line” or “off-line” (i.e., RPDS[MOL]  changes state), or</li>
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
             ATA is negated under the following conditions:
             <ol>
               <li>IO Bridge Clear, or</li>
               <li>Controller Clear, or</li>
               <li>Drive Clear command, or</li>
               <li>Writing a ‘1’ to the bit associated with this drive in the Attention Summary (RPAS) pseudo register, or</li>
               <li>Writing to RPCS1 under the following conditions:</li>
               <ol>
                 <li>Go-bit (RPCS1[GO]) asserted, and
                 <li>No Parity Error (RPCS2[PAT] negated), and
                 <li>No Composite Error (RPDS[ERR] negated)
               </ol>
             </ol>
            </p>
          </td>
        </tr>
        <tr>
          <td><p align="center">14</p></td>
          <td><p align="center">ERR</p></td>
          <td><p align="center">R</p></td>
          <td>
            <p align="left">
             Composite Error<br>
             ERR is asserted if any bits in RPER1, RPER2, or RPER3 are set.  This bit is combinationally
             derived from those registers – clearing that bit in that register will negate ERR.<br>
             When ERR is asserted , the only command that is accepted is the “Drive Clear” command.
            </p>
          </td>
        </tr>
        <tr>
          <td><p align="center">13</p></td>
          <td><p align="center">PIP</p></td>
          <td><p align="center">R</p></td>
          <td>
            <p align="left">
             Positioning in progress<br>
             PIP is asserted when of the following “Positioning Commands” is active:
             <ol>
                <li>Unload, or </li>
                <li>Recalibrate or </li>
                <li>Seek or </li>
                <li>Offset or </li>
                <li>Return-to-Center operation.
             </ol>
             PIP is negated when the positioning command completes.<br>
             PIP is not set during an implied seek or a mid-transfer seek.<br>
             Note: The RP05/RP06 Control Logic Maintenance Manual (EK-RP056-MM-01) Table 2-1 says that PIP
             is asserted during a search operation. This is incorrect. The RP06 will fail the DSRPA diagnostics
             TEST-276 if PIP is set during a search operation
            </p>
          </td>
        <tr>
          <td><p align="center">12</p></td>
          <td><p align="center">MOL</p></td>
          <td><p align="center">R</p></td>
          <td>
            <p align="left">
             Media On-line<br>
             MOL is asserted when an SD Card is inserted in the SD socket and has been initialized successfully.<br>
             MOL is negated when the SD Card is removed from the SD Socket.
            </p>
          </td>
        </tr>
        <tr>
          <td><p align="center">11</p></td>
          <td><p align="center">WRL</p></td>
          <td><p align="center">R</p></td>
          <td>
            <p align="left">
             Write Lock<br>
             On a 'real' disk drive, this would be controlled by a switch on the disk drive.
             In the KS10 FPGA, this is controlled by the RH11 Console Control Register which allows
             the operator to write protect the disk drive.
            </p>
        </tr>
        <tr>
          <td><p align="center">10</p></td>
          <td><p align="center">LST</p></td>
          <td><p align="center">R</p></td>
          <td>
            <p align="left">
             Last Sector Transferred<br>
             LST is asserted when the last addressable sector has been read or written.<br>
             LST is negated when RPDA is written
            </p>
          </td>
        </tr>
        <tr>
          <td><p align="center">9</p></td>
          <td><p align="center">PGM</p></td>
          <td><p align="center">R</p></td>
          <td>
            <p align="left">
             Programmable<br>
             PGM is always read as zero
            </p>
          </td>
        </tr>
        <tr>
          <td><p align="center">8</p></td>
          <td><p align="center">DPR</p></td>
          <td><p align="center">R</p></td>
          <td>
            <p align="left">
             Drive Present<br>
             On a 'real' disk drive, this would be controlled by the disk drive.
             In the KS10 FPGA, this is controlled by the RH11 Console Control Register which allows
             the operator to take disk drive offline.
            </p>
          </td>
        </tr>
        <tr>
          <td><p align="center">7</p></td>
          <td><p align="center">DRY</p></td>
          <td><p align="center">R</p></td>
          <td>
            <p align="left">
             Drive Ready<br>
             DRY is asserted at the completion of every command.<br>
             DRY is negated at the start of every command.
            </p>
          </td>
        </tr>
        <tr>
          <td><p align="center">6</p></td>
          <td><p align="center">VV</p></td>
          <td><p align="center">R</p></td>
          <td>
            <p align="left">
             Volume Valid<br>
             VV is asserted under the following conditions:
             <ol>
               <li>A Pack Acknowledge command is issued with no Composite Error (RPDS[ERR] = 0), or</li>
               <li>A Read-in Preset command is issued with no Composite Error (RPDS[ERR] = 0).</li>
             </ol>
             VV is negated when the device transitions from off-line (RPDS[MOL]=0) to online (RPDS[MOL]=1).
             This normally occurs when the SD card is inserted  into the SD slot.<br>
             <em>VV is NOT cleared by Cleared by IO Bridge Clear, Controller Clear, or Drive Clear command.</em><br>
             Notes:
             <ol>
               <li>Simply removing the SD Card from the SD Reader does not clear VV.
                   Removing then reinstalling the SD Card clears VV.   See DSRPA TEST-167.
               </li>
               <li>Executing a Pack Acknowledge command or a Read-in Preset Command with a Composite Error
                   (RPDS[ERR]) asserted does not set VV.  See DSRPA TEST-170.  Test 170 requires that the OPERATOR
                   INTERVENTION tests are enabled.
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
            <p align="left">
             Difference Equals 1<br>
             Always read as zero.<br>
             DE1 is a signal from RP04 disk which indicates head load sequence status.<br>
             DE1 is not implemented by the RP05/RP06 disk and is ignored by the diagnostics.<br>
             See Note 2 on M7789/MB1. On the schematic, this pin has pulldown resistor.
            </p>
          </td>
        </tr>
        <tr>
          <td><p align="center">4</p></td>
          <td><p align="center">DL64</p></td>
          <td><p align="center">R</p></td>
          <td>
            <p align="left">
             Difference less than 64<br>
             Always read as zero.<br>
             DL64 is a signal from RP04 disk which indicates head load sequence status.<br>
             DL64 is not implemented by the RP05/RP06 disk and is ignored by the diagnostics.<br>
             See Note 2 on M7789/MB1. On the schematic, this pin has pulldown resistor.
            </p>
          </td>
        </tr>
        <tr>
          <td><p align="center">3</p></td>
          <td><p align="center">GRV</p></td>
          <td><p align="center">R</p></td>
          <td>
            <p align="left">
             Go Reverse<br>
             Always read as zero.<br>
             GRV is a signal from RP04 disk which indicates head load sequence status.<br>
             GRV is not implemented by the RP05/RP06 disk and is ignored by the diagnostics.<br>
             See Note 2 on M7789/MB1. On the schematic, this pin has pulldown resistor.
            </p>
          </td>
        </tr>
        <tr>
          <td><p align="center">2</p></td>
          <td><p align="center">DIGB</p></td>
          <td><p align="center">R</p></td>
          <td>
            <p align="left">
             Drive to Inner Guard Buffer<br>
             Always read as zero.<br>
             DIGB is a signal from RP04 disk which indicates head load sequence status.<br>
             DIGB is not implemented by the RP05/RP06 disk and is ignored by the diagnostics.<br>
             See Note 2 on M7789/MB1. On the schematic, this pin has pulldown resistor.
            </p>
          </td>
        </tr>
        <tr>
          <td><p align="center">1</p></td>
          <td><p align="center">DF20</p></td>
          <td><p align="center">R</p></td>
          <td>
            <p align="left">
             Drive Forward 20 inches/sec<br>
             Always read as zero.<br>
             DF20 is a signal from RP04 disk which indicates head load sequence status.<br>
             DF20 is not implemented by the RP05/RP06 disk and is ignored by the diagnostics.<br>
             See Note 2 on M7789/MB1. On the schematic, this pin has pulldown resistor.
            </p>
          </td>
        </tr>
        <tr>
          <td><p align="center">0</p></td>
          <td><p align="center">DF5</p></td>
          <td><p align="center">R</p></td>
          <td>
            <p align="left">
             Drive Forward 5 inches/sec<br>
             Always read as zero.<br>
             DF5 is a signal from RP04 disk which indicates head load sequence status.<br>
             DF5 is not implemented by the RP05/RP06 disk and is ignored by the diagnostics.<br>
             See Note 2 on M7789/MB1. On the schematic, this pin has pulldown resistor.
            </p>
          </td>
        </tr>
      </tbody>
    </table>
  </div>
</div>



### RPxx Error #1 Register (RPER1)

This register contains the error status of the addressed drive.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/rpxx/er1.png"></p>
<p align="center">RPxx Error Register #1 (RPER1)</p>

<div>
  <div align="center">
    <table border="1">
      <thead>
        <col width="100">
        <col width="100">
        <col width="100">
        <col width="450">
        <tr>
          <td colspan="4"><p align="center"><strong>RP Error Register #1 (RPER1) – IO Address 776714</strong></p></td>
        </tr>
        <tr>
          <td><p align="center"><strong>Bit(s)</strong></p></td>
          <td><p align="center"><strong>Mnemonic</strong></p></td>
          <td><p align="center"><strong>R/W</strong></p></td>
          <td><p align="center"><strong>Description</strong></p></td>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td><p align="center">15</p></td>
          <td><p align="center">DCK</p></td>
          <td><p align="center">R/W</p></td>
          <td>
            <p align="left">
              Data Check<br>
              DCK is implemented only as necessary to pass certain diagnostic tests.<br>
              DCK is asserted under the following conditions:
              <ol>
                <li>Writing a '1' to DCK, or </li>
                <li>DCK is asserted in Diagnostic Mode (RPMR[DMD] asserted) when the data ECC check fails.<\li>
              </ol>
              DCK is negated under the following conditions:
              <ol>
                <li>Asserting IO Bridge Clear, or </li>
                <li>Asserting Controller Clear, or <\li>
                <li>Asserting Drive Clear.<\li>
              </ol>
            </p>
          </td>
        </tr>
        <tr>
          <td><p align="center">14</p></td>
          <td><p align="center">UNS</p></td>
          <td><p align="center">R/W</p></td>
          <td>
            <p align="left">
              Unsafe<br>
              Not implemented.<br>
              UNS is asserted by writing a '1' to DCK.<br>
              UNS is negated under the following conditions:
              <ol>
                <li>Asserting IO Bridge Clear, or </li>
                <li>Asserting Controller Clear, or <\li>
                <li>Asserting Drive Clear.<\li>
              </ol>
            </p>
          </td>
        </tr>
        <tr>
          <td><p align="center">13</p></td>
          <td><p align="center">OPI</p></td>
          <td><p align="center">R/W</p></td>
          <td>
            <p align="left">
              Operation Incomplete<br>
              OPI is implemented only as necessary to pass certain diagnostic tests.<br>
              OPI is asserted under the following conditions:
              <ol>
                <li>Writing a '1' to OPI, or </li>
                <li>OPI is asserted in Diagnostic Mode (RPMR[DMD] asserted) when a search operation
                or an search associated with a read or write operation is performed and three Diagnostic
                Index Pulses have been created (RPMR[DIND] asserted).  On a disk drive this would indicate
                that the Sector Pulse was missing.
              </ol>
              OPI is negated under the following conditions:
              <ol>
                <li>Asserting IO Bridge Clear, or </li>
                <li>Asserting Controller Clear, or <\li>
                <li>Asserting Drive Clear.<\li>
              </ol>
            </p>
          </td>
        </tr>
        <tr>
          <td><p align="center">12</p></td>
          <td><p align="center">DTE</p></td>
          <td><p align="center">R/W</p></td>
          <td>
            <p align="left">
              Drive Timing Error<br>
              DTE is implemented only as necessary to pass certain diagnostic tests.<br>
              DTE is asserted under the following conditions:
              <ol>
                <li>Writing a '1' to DTE, or </li>
                <li>OPI is asserted in Diagnostic Mode (RPMR[DMD] asserted) when a sector
                    pulse is created (RPMR[DIND] asserted) during a data transfer.
              </ol>
              DTE is negated under the following conditions:
              <ol>
                <li>Asserting IO Bridge Clear, or </li>
                <li>Asserting Controller Clear, or <\li>
                <li>Asserting Drive Clear.<\li>
              </ol>
            </p>
          </td>
        </tr>
        <tr>
          <td><p align="center">11</p></td>
          <td><p align="center">WLE</p></td>
          <td><p align="center">R/W</p></td>
          <td>
            <p align="left">
              Write Lock Error<br>
              WLE is asserted by executing a Write Command on a write protected drive.
              OPI is asserted under the following conditions:
              OPI is negated under the following conditions:
              <ol>
                <li>Asserting IO Bridge Clear, or </li>
                <li>Asserting Controller Clear, or <\li>
                <li>Asserting Drive Clear.<\li>
              </ol>
            </p>
          </td>
        </tr>
        <tr>
          <td><p align="center">10</p></td>
          <td><p align="center">IAE</p></td>
          <td><p align="center">R/W</p></td>
          <td>
            <p align="left">
              Invalid Address Error<br>
              IAE is asserted when an invalid cylinder, sector, or track is selected and any of the following commands is executed:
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
              OPI is negated under the following conditions:
              <ol>
                <li>Asserting IO Bridge Clear, or </li>
                <li>Asserting Controller Clear, or <\li>
                <li>Asserting Drive Clear.<\li>
              </ol>
            </p>
          </td>
        </tr>
        <tr>
          <td><p align="center">9</p></td>
          <td><p align="center">AOE</p></td>
          <td><p align="center">R/W</p></td>
          <td>
            <p align="left">
              Address Overflow Error<br>
              AOE is implemented only as necessary to pass certain diagnostic tests.<br>
              AOE is asserted under the following conditions:
              <ol>
                <li>Writing a '1' to AOE, or </li>
                <li>AOE is asserted when the controller requests a data transfer beyond last sector of
                    the last cylinder of the last track on the pack.</li>
              </ol>
              AOE is negated under the following conditions:
              <ol>
                <li>Asserting IO Bridge Clear, or </li>
                <li>Asserting Controller Clear, or <\li>
                <li>Asserting Drive Clear.<\li>
              </ol>
            </p>
          </td>
        </tr>
       <tr>
          <td><p align="center">8</p></td>
          <td><p align="center">HCRC</p></td>
          <td><p align="center">R/W</p></td>
          <td>
            <p align="left">
              Address Overflow Error<br>
              HCRC is implemented only as necessary to pass certain diagnostic tests.<br>
              HCRC is asserted under the following conditions:
              <ol>
                <li>Writing a '1' to AOE, or </li>
                <li>AOE is asserted a header CRC error is detected and Header Compare Inhibit is not enabled (rpOF[HCI] negated).</li>
              </ol>
              AOE is negated under the following conditions:
              <ol>
                <li>Asserting IO Bridge Clear, or </li>
                <li>Asserting Controller Clear, or <\li>
                <li>Asserting Drive Clear.<\li>
              </ol>
            </p>
          </td>
        </tr>
        <tr>
          <td><p align="center">7</p></td>
          <td><p align="center">HCE</p></td>
          <td><p align="center">R/W</p></td>
          <td>
            <p align="left">
              Operation Incomplete<br>
              HCE is not implemented.<br>
              HCE is asserted by writing a '1' to HCE.<br>
              HCE is negated under the following conditions:
              <ol>
                <li>Asserting IO Bridge Clear, or </li>
                <li>Asserting Controller Clear, or <\li>
                <li>Asserting Drive Clear.<\li>
              </ol>
            </p>
          </td>
        </tr>
        <tr>
          <td><p align="center">5</p></td>
          <td><p align="center">WCF</p></td>
          <td><p align="center">R/W</p></td>
          <td>
            <p align="left">
              Write Clock Failure<br>
              WCF is not implemented.<br>
              WCF is asserted by writing a '1' to WCF.<br>
              WCF is negated under the following conditions:
              <ol>
                <li>Asserting IO Bridge Clear, or </li>
                <li>Asserting Controller Clear, or <\li>
                <li>Asserting Drive Clear.<\li>
              </ol>
            </p>
          </td>
        </tr>
        <tr>
          <td><p align="center">4</p></td>
          <td><p align="center">FER</p></td>
          <td><p align="center">R/W</p></td>
          <td>
            <p align="left">
              Format Error<br>
              FER is not implemented.<br>
              FER is asserted by writing a '1' to FER.<br>
              FER is negated under the following conditions:
              <ol>
                <li>Asserting IO Bridge Clear, or </li>
                <li>Asserting Controller Clear, or <\li>
                <li>Asserting Drive Clear.<\li>
              </ol>
            </p>
          </td>
        </tr>
        <tr>
          <td><p align="center">3</p></td>
          <td><p align="center">PAR</p></td>
          <td><p align="center">R/W</p></td>
          <td>
            <p align="left">
              Parity Error<br>
              PAR is implemented only as necessary to pass certain diagnostic tests.<br>
              PAR is asserted under the following conditions:
              <ol>
                 <li>Writing a '1' to PAR, or.</li>
                 <li>Set if any write is received with Parity Test (RPCS2[PAT]) asserted.
                     No other conditions can create a parity error as parity is not implemented.</li>
              </ol>
              PAR is negated under the following conditions:
              <ol>
                <li>Asserting IO Bridge Clear, or </li>
                <li>Asserting Controller Clear, or <\li>
                <li>Asserting Drive Clear.<\li>
              </ol>
            </p>
          </td>
        </tr>
        <tr>
          <td><p align="center">2</p></td>
          <td><p align="center">RMR</p></td>
          <td><p align="center">R/W</p></td>
          <td>
            <p align="left">
              Register Modification Refused<br>
              RMR is asserted under the following conditions:
              <ol>
                 <li>Writing a '1' to RMR, or.</li>
                 <li>Modifying any register (except RPAS or RPMR) when the unit is not ready; i.e., RPDS[DRY] is negated.</li>
              </ol>
              RMR is negated under the following conditions:
              <ol>
                <li>Asserting IO Bridge Clear, or </li>
                <li>Asserting Controller Clear, or <\li>
                <li>Asserting Drive Clear.<\li>
              </ol>
            </p>
          </td>
        </tr>
        <tr>
          <td><p align="center">1</p></td>
          <td><p align="center">ILR</p></td>
          <td><p align="center">R/W</p></td>
          <td>
            <p align="left">
              Illegal Register<br>
              ILR is not implemented.<br>
              ILR is asserted by writing a '1' to ILR.<br>
              ILR is negated under the following conditions:
              <ol>
                <li>Asserting IO Bridge Clear, or </li>
                <li>Asserting Controller Clear, or <\li>
                <li>Asserting Drive Clear.<\li>
              </ol>
            </p>
          </td>
        </tr>
        <tr>
          <td><p align="center">0</p></td>
          <td><p align="center">ILF</p></td>
          <td><p align="center">R/W</p></td>
          <td>
            <p align="left">
              Illegal Function<br>
              ILF is asserted under the following conditions:
              <ol>
                 <li>Writing a '1' to ILF, or</li>
                 <li>Executing an illegal function, or</li>
                 <li>Executing any function other than “Drive Clear” with Composite Error (RPDS[ERR]) asserted.</li>
              </ol>
              ILF is negated under the following conditions:
              <ol>
                <li>Asserting IO Bridge Clear, or </li>
                <li>Asserting Controller Clear, or <\li>
                <li>Asserting Drive Clear.<\li>
              </ol>
            </p>
          </td>
        </tr>
      </tbody>
    </table>
  </div>
</div>

### RPxx Attention Summary Register (RPAS)

The Attention Summary Pseudo Register allows the program to examine or modify
the status of all disk drives in a single operation.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/rpxx/as.png"></p>
<p align="center">RPxx Attention Summary Register (RPAS</p>

<div>
  <div align="center">
    <table border="1">
      <thead>
        <col width="100">
        <col width="100">
        <col width="100">
        <col width="450">
        <tr>
          <td colspan="4"><p align="center"><strong>RP Attention Summary (RPAS) – IO Address 776716</strong></p></td>
        </tr>
        <tr>
          <td><p align="center"><strong>Bit(s)</strong></p></td>
          <td><p align="center"><strong>Mnemonic</strong></p></td>
          <td><p align="center"><strong>R/W</strong></p></td>
          <td><p align="center"><strong>Description</strong></p></td>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td><p align="center">15-8</p></td>
          <td><p align="center">-</p></td>
          <td><p align="center">R</p></td>
          <td><p align="left">Writes ignored. <br> Always read as zero.</p></td>
        </tr>
        <tr>
          <td><p align="center">7</p></td>
          <td><p align="center">ATA7</p></td>
          <td><p align="center">R/W</p></td>
          <td>
            <p align="left">
              Attention Active on Disk 7<br>
              ATA7 reflects value of Disk 7's RPDS[ATA].<br>
              ATA7 is negated by writing 1 to Disk 7's RPDS[ATA].
           </p>
         </td>
       </tr>
        <tr>
          <td><p align="center">6</p></td>
          <td><p align="center">ATA6</p></td>
          <td><p align="center">R/W</p></td>
          <td>
            <p align="left">
              Attention Active on Disk 6<br>
              ATA6 reflects value of Disk 6's RPDS[ATA].<br>
              ATA6 is negated by writing 1 to Disk 6's RPDS[ATA].
           </p>
         </td>
       </tr>
        <tr>
          <td><p align="center">5</p></td>
          <td><p align="center">ATA5</p></td>
          <td><p align="center">R/W</p></td>
          <td>
            <p align="left">
              Attention Active on Disk 5<br>
              ATA5 reflects value of Disk 5's RPDS[ATA].<br>
              ATA5 is negated by writing 1 to Disk 5's RPDS[ATA].
           </p>
         </td>
       </tr>
        <tr>
          <td><p align="center">4</p></td>
          <td><p align="center">ATA4</p></td>
          <td><p align="center">R/W</p></td>
          <td>
            <p align="left">
              Attention Active on Disk 4<br>
              ATA4 reflects value of Disk 4's RPDS[ATA].<br>
              ATA4 is negated by writing 1 to Disk 4's RPDS[ATA].
           </p>
         </td>
       </tr>
        <tr>
          <td><p align="center">3</p></td>
          <td><p align="center">ATA3</p></td>
          <td><p align="center">R/W</p></td>
          <td>
            <p align="left">
              Attention Active on Disk 3<br>
              ATA3 reflects value of Disk 3's RPDS[ATA].<br>
              ATA3 is negated by writing 1 to Disk 3's RPDS[ATA].
           </p>
         </td>
       </tr>
        <tr>
          <td><p align="center">2</p></td>
          <td><p align="center">ATA2</p></td>
          <td><p align="center">R/W</p></td>
          <td>
            <p align="left">
              Attention Active on Disk 2<br>
              ATA2 reflects value of Disk 2's RPDS[ATA].<br>
              ATA2 is negated by writing 1 to Disk 2's RPDS[ATA].
           </p>
         </td>
       </tr>
        <tr>
          <td><p align="center">1</p></td>
          <td><p align="center">ATA1</p></td>
          <td><p align="center">R/W</p></td>
          <td>
            <p align="left">
              Attention Active on Disk 1<br>
              ATA1 reflects value of Disk 1's RPDS[ATA].<br>
              ATA1 is negated by writing 1 to Disk 1's RPDS[ATA].
           </p>
         </td>
       </tr>
        <tr>
          <td><p align="center">0</p></td>
          <td><p align="center">ATA0</p></td>
          <td><p align="center">R/W</p></td>
          <td>
            <p align="left">
              Attention Active on Disk 0<br>
              ATA0 reflects value of Disk 0's RPDS[ATA].<br>
              ATA0 is negated by writing 1 to Disk 0's RPDS[ATA].
           </p>
         </td>
       </tr>
      </tbody>
    </table>
  </div>
</div>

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

<div>
  <div align="center">
    <table border="1">
      <thead>
        <col width="100">
        <col width="100">
        <col width="100">
        <col width="50">
        <col width="50">
        <col width="350">
        <tr>
          <td colspan="6"><p align="center"><strong>RP Look Ahead (RPLA) – IO Address 776720</strong></p></td>
        </tr>
        <tr>
          <td><p align="center"><strong>Bit(s)</strong></p></td>
          <td><p align="center"><strong>Mnemonic</strong></p></td>
          <td><p align="center"><strong>R/W</strong></p></td>
          <td><p align="center"><strong>Description</strong></p></td>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td><p align="center">15-12</p></td>
          <td><p align="center">-</p></td>
          <td><p align="center">R</p></td>
          <td colspan="3"><p align="left">Writes ignored. <br> Always read as zero.</p></td>
        </tr>
        <tr>
          <td><p align="center">11-6</p></td>
          <td><p align="center">LAS</p></td>
          <td><p align="center">R</p></td>
          <td colspan="3">
            <p align="left">
              Look Ahead Sector<br>
              LAS is implemented only as necessary to pass certain diagnostic tests.<br>
              In Diagnostic Mode (RPMR[DMD] asserted), LAS indicates the Sector ‘under the head’.<br>
              Writes ignored.
            </p>
          </td>
        </tr>
       <tr>
          <td rowspan="6"><p align="center">5-4</p></td>
          <td rowspan="6"><p align="center">LAE</p></td>
          <td rowspan="6"><p align="center">R</p></td>
          <td colspan="3">
            <p align="left">Look Ahead Extension</p>
          </td>
        </tr>
       <tr>
          <td><p align="center"><strong>BIT<br>5</strong></p></td>
          <td><p align="center"><strong>BIT<br>4</strong></p></td>
          <td><p align="center"><strong>Description</strong></p></td>
        </tr>
       <tr>
          <td><p align="center">0</p></td>
          <td><p align="center">0</p></td>
          <td><p align="left">First quarter</p></td>
        </tr>
       <tr>
          <td><p align="center">0</p></td>
          <td><p align="center">1</p></td>
          <td><p align="left">Second quarter</p></td>
        </tr>
       <tr>
          <td><p align="center">1</p></td>
          <td><p align="center">0</p></td>
          <td><p align="left">Third quarter</p></td>
        </tr>
       <tr>
          <td><p align="center">1</p></td>
          <td><p align="center">1</p></td>
          <td><p align="left">Fourth quarter</p></td>
        </tr>
        <tr>
          <td><p align="center">3-0</p></td>
          <td><p align="center">-</p></td>
          <td><p align="center">R</p></td>
          <td colspan="3"><p align="left">Writes ignored. <br> Always read as zero.</p></td>
        </tr>
      </tbody>
    </table>
  </div>
</div>


### RPxx Maintenance Register (RPMR)

The maintenance register is implemented as much as is required to pass diagnostic tests.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/rpxx/mr.png"></p>
<p align="center">RPxx Maintenance Register (RPMR)</p>

<div>
  <div align="center">
    <table border="1">
      <thead>
        <col width="100">
        <col width="100">
        <col width="100">
        <col width="450">
        <tr>
          <td colspan="4"><p align="center"><strong>RP Maintenance Register (RPMR) – IO Address 776724</strong></p></td>
        </tr>
        <tr>
          <td><p align="center"><strong>Bit(s)</strong></p></td>
          <td><p align="center"><strong>Mnemonic</strong></p></td>
          <td><p align="center"><strong>R/W</strong></p></td>
          <td><p align="center"><strong>Description</strong></p></td>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td><p align="center">15-11</p></td>
          <td><p align="center">-</p></td>
          <td><p align="center">R</p></td>
          <td><p align="left">Writes ignored. <br> Always read as zero.</p></td>
        </tr>
        <tr>
          <td><p align="center">10</p></td>
          <td><p align="center">NCD</p></td>
          <td><p align="center">R/W</p></td>
          <td><p align="left">Writes ignored. <br> Always read as zero.</p></td>
        </tr>
        <tr>
          <td><p align="center">8</p></td>
          <td><p align="center">ZD</p></td>
          <td><p align="center">R</p></td>
          <td>
            <p align="left">
              Zero detect<br>
              Read only. Writes ignored.<br>
              ZD is implemented in Diagnostic Mode only and is asserted if the ECC is zero after reading the ECC field..
              This implementation is only required to pass certain diagnostics.
           </p>
         </td>
        </tr>
        <tr>
          <td><p align="center">7</p></td>
          <td><p align="center">DFE</p></td>
          <td><p align="center">R</p></td>
          <td>
            <p align="left">
              Data Field Envelope<br>
              Read only. Writes ignored.<br>
              DFE is implemented in Diagnostic Mode only and is asserted when the Data Field of the sector is under the disk head.
              This field of the disk stores 256 words of data. This corresponds to 4608 bits in 16-bit mode or 4096 bits in 16-bit mode.<br>
              DFE is asserted on the bits (set by RPMR[DCLK]) of the sector as follows:
              <ol>
                <li>496th to 4591st bits (16-bit mode) </li>
                <li>496th to 5103rd bits (18-bit mode) </li>
              </ol>
              Note: The EK-RP056-MM-01 (Dec 1975) Maintenance Manual documents this bit in the wrong position of the RPMR.
              See MP-00086 Schematics (M7774/RG2) and DSRPA diagnostic
            </p>
          </td>
        </tr>
        <tr>
          <td><p align="center">6</p></td>
          <td><p align="center">ECE</p></td>
          <td><p align="center">R</p></td>
          <td>
            <p align="left">
              Error Correction Envelope<br>
              Read only. Writes ignored.<br>
              ECE is asserted when the ECC Field or the sector is under the disk head.
              This field of the disk stores 2x 16-bit words of data or a 32 bits.<br>
              DFE is asserted on the bits (set by RPMR[DCLK]) of the sector as follows:
              <ol>
                <li>4592nd to 4623nd bits (16-bit mode)</li>
                <li>5104th to 5135th bits (18-bit mode)</li>
              </ol>
              Note: The EK-RP056-MM-01 (Dec 1975) Maintenance Manual documents this bit in the wrong position of the RPMR.
              See MP-00086 Schematics (M7774/RG2) and DSRPA diagnostic
            </p>
          </td>
        </tr>
        <tr>
          <td><p align="center">5</p></td>
          <td><p align="center">DWRD</p></td>
          <td><p align="center">R/W</p></td>
          <td>
            <p align="left">
              Diagnostic Write Data<br>
              Read only. Writes ignored.<br>
              In Diagnostic Mode (RPMR[DMD] asserted) and during a Write Data Command or Write Header Command the bits that would
              have been written to the disk can be read serially from this bit.   This includes the sector
              header (if applicable), data fields, ECC fields, and data gap. These bits are clocked by the
              falling edge of the Diagnostic Data Clock (RPMR[DCLK]).
            </p>
          </td>
        </tr>
        <tr>
          <td><p align="center">4</p></td>
          <td><p align="center">DRDD</p></td>
          <td><p align="center">R/W</p></td>
          <td>
            <p align="left">
              Diagnostic Read Data<br>
              In Diagnostic Mode (RPMR[DMD] asserted) and during a Read Command, Read Header Command, Write Check Command,
              or Write Check Header Command, the bits that are read by this port are handled by the
              controller as if they had been read by the disk drive.  This includes the sector header
              (if applicable), data fields, ECC fields, and data gap. These bits are clocked by the falling
              edge of the Diagnostic Data Clock (RPMR[DCLK]). <br>
              Reading this bit returns the last value that was written.<br>
              When RPMR[DMD] is negated, this signal is held in reset. Read as zero. Writes ignored.
            </p>
          </td>
        </tr>
        <tr>
          <td><p align="center">3</p></td>
          <td><p align="center">DSCK</p></td>
          <td><p align="center">R/W</p></td>
          <td>
            <p align="left">
              Diagnostic Sector Clock<br>
              In Diagnostic Mode (RPMR[DMD] asserted), DSCK is used to 'bit-bang' a Diagnostic Sector
              Clock which simulates the Sector Clock. The Sector Counter (and Sector Extension Counter)
              is incremented once per byte of data and may be observed by reading the RPLA register contents.<br>
              See the RPLA register description.<br>
              When RPMR[DMD] is negated,  this signal is held in reset. Read as zero. Writes ignored.
            </p>
          </td>
        </tr>
        <tr>
          <td><p align="center">2</p></td>
          <td><p align="center">DIND</p></td>
          <td><p align="center">R/W</p></td>
          <td>
            <p align="left">
              Diagnostic Index Pulse<br>
              In Diagnostic Mode (RPMR[DMD] asserted), DIND generates a Diagnostic Index Pulse which simulates the Sector Pulse.
              This resets the Sector Counter – see RPLA register.<br>
              When RPMR[DMD] is negated,  this signal is held in reset. Read as zero. Writes ignored.
           </p>
         </td>
       </tr>
        <tr>
          <td><p align="center">0</p></td>
          <td><p align="center">DCLK</p></td>
          <td><p align="center">R/W</p></td>
          <td>
            <p align="left">
             Diagnostic Data Clock<br>
             In Diagnostic Mode (RPMR[DMD] asserted) which simulates the disk drives Data Clock.
             Each rising edge of the DCLK clocks one bit of data as if the data was read from the disk drive.<br>
             When RPMR[DMD] is negated,  this signal is held in reset. Read as zero. Writes ignored.
           </p>
         </td>
       </tr>
      </tbody>
    </table>
  </div>
</div>


### RPxx Drive Type Register (RPDT)

This register indicates the type of disk drive or tape drive that is connected to the controller.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/rpxx/dt.png"></p>
<p align="center">RPxx Drive Type Register (RPDT)</p>

<div>
  <div align="center">
    <table border="1">
      <thead>
        <col width="100">
        <col width="100">
        <col width="100">
        <col width="100">
        <col width="350">
        <tr>
          <td colspan="5"><p align="center"><strong>RP Drive Type Register (RPDT) – IO Address 776726</strong></p></td>
        </tr>
        <tr>
          <td><p align="center"><strong>Bit(s)</strong></p></td>
          <td><p align="center"><strong>Mnemonic</strong></p></td>
          <td><p align="center"><strong>R/W</strong></p></td>
          <td><p align="center"><strong>Drive</strong></p></td>
          <td><p align="center"><strong>Register Contents</strong></p></td>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td><p align="center">15-14</td>
          <td><p align="center">-</td>
          <td><p align="center">R</td>
          <td><p align="center">All</td>
          <td><p align="left">Always zero.</td>
        </tr>
        <tr>
          <td><p align="center">13</td>
          <td><p align="center">MOH</td>
          <td><p align="center">R</td>
          <td><p align="center">All</td>
          <td><p align="left">Always one. <br>Indicates a 'moving head' disk drive.</td>
        </tr>
        <tr>
          <td><p align="center">12</td>
          <td><p align="center">-</td>
          <td><p align="center">R</td>
          <td><p align="center">All</td>
          <td><p align="left">Always zero.</td>
        </tr>
        <tr>
          <td><p align="center">11</td>
          <td><p align="center">DRQ</td>
          <td><p align="center">R</td>
          <td><p align="center">All</td>
          <td><p align="left">Always one. <br>This is not a 'dual port' disk drive.</td><
        </tr>
        <tr>
          <td><p align="center">10-8</td>
          <td><p align="center">-</td>
          <td><p align="center">R</td>
          <td><p align="center">All</td>
          <td><p align="left">Always zero.</td>
        </tr>
        <tr>
          <td rowspan="8"><p align="center">7-0</p></td>
          <td rowspan="8"><p align="center">DT</p></td>
          <td rowspan="8"><p align="center">R</p></td>
          <td><p align="center">RP04</td>
          <td><p align="left">020. RPDT reports 020020</td>
        </tr>
        <tr>
          <td><p align="center">RP05</td>
          <td><p align="left">021. RPDT reports 020021</td>
        </tr>
        <tr>
          <td><p align="center">RP06</td>
          <td><p align="left">022. RPDT reports 020022</td>
        </tr>
        <tr>
          <td><p align="center">RM03</td>
          <td><p align="left">024. RPDT reports 020024</td>
        </tr>
        <tr>
          <td><p align="center">RM80</td>
          <td><p align="left">026. RPDT reports 020026</td>
        </tr>
        <tr>
          <td><p align="center">RM05</td>
          <td><p align="left">027. RPDT reports 020027</td>
        </tr>
        <tr>
          <td><p align="center">RP07</td>
          <td><p align="left">042. RPDT reports 020042</td>
        </tr>
      </tbody>
    </table>
  </div>
</div>

### RPxx Serial Number Register (RPSN)

The RPSN register reports the Serial Number of the disk drive.  The Serial
Number is hardwired to the disk drive number. The values implemented in the
FPGA are the same values that SIMH uses.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/rpxx/sn.png"></p>
<p align="center">RPxx Serial Number Register (RPSN)</p>

<div>
  <div align="center">
    <table border="1">
      <thead>
        <col width="100">
        <col width="100">
        <col width="100">
        <col width="100">
        <col width="350">
        <tr>
          <td colspan="5"><p align="center"><strong>RP Serial Number Register (RPSN) – IO Address 776730</strong></p></td>
        </tr>
        <tr>
          <td><p align="center"><strong>Bit(s)</strong></p></td>
          <td><p align="center"><strong>Mnemonic</strong></p></td>
          <td><p align="center"><strong>R/W</strong></p></td>
          <td><p align="center"><strong>Drive</strong></p></td>
          <td><p align="center"><strong>Register Contents</strong></p></td>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td rowspan="8"><p align="center">15-0</p></td>
          <td rowspan="8"><p align="center">SN</p></td>
          <td rowspan="8"><p align="center">R</p></td>
          <td><p align="center">0</td>
          <td><p align="left">000021</td>
        </tr>
        <tr>
          <td><p align="center">1</td>
          <td><p align="left">000022</td>
        </tr>
        <tr>
          <td><p align="center">2</td>
          <td><p align="left">000023</td>
        </tr>
        <tr>
          <td><p align="center">3</td>
          <td><p align="left">000024</td>
        </tr>
        <tr>
          <td><p align="center">4</td>
          <td><p align="left">000025</td>
        </tr>
        <tr>
          <td><p align="center">5</td>
          <td><p align="left">000026</td>
        </tr>
        <tr>
          <td><p align="center">6</td>
          <td><p align="left">000027</td>
        </tr>
        <tr>
          <td><p align="center">7</td>
          <td><p align="left">000030</td>
        </tr>
      </tbody>
    </table>
  </div>
</div>

### RPxx Offset Register (RPOF)

An RPxx drive has the ability to offset its heads off of the track centerline in
either direction.  This would have been useful to read data of a disk drive
where the head position was uncalibrated or where the disk had become damaged.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/rpxx/of.png"></p>
<p align="center">RPxx Offset Register (RPOF)</p>

<div>
  <div align="center">
    <table border="1">
      <thead>
        <col width="100">
        <col width="100">
        <col width="100">
        <col width="450">
        <tr>
          <td colspan="4"><p align="center"><strong>RP Offset Register (RPOF) – IO Address 776732</strong></p></td>
        </tr>
        <tr>
          <td><p align="center"><strong>Bit(s)</strong></p></td>
          <td><p align="center"><strong>Mnemonic</strong></p></td>
          <td><p align="center"><strong>R/W</strong></p></td>
          <td><p align="center"><strong>Description</strong></p></td>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td><p align="center">15</p></td>
          <td><p align="center">SCG</p></td>
          <td><p align="center">R</p></td>
          <td>
            <p align="left">
              Sign Change<br>
              Not implemented. A real disk would use this to verify head alignment.<br>
              Writes ignored. Always read as zero.<br>
              SCG is masked/ignored by diagnostics.<br>
              Note: The document “RP04 Moving Head Disk Subsystem Maintenance Manual” (DEC-11-HRJPA-B-D) says
              that SCG is read/write while the schematic shows it as read-only.
            </p>
          </td>
        </tr>
        <tr>
          <td><p align="center">14-13</p></td>
          <td><p align="center">-</p></td>
          <td><p align="center">R</p></td>
          <td><p align="left">Writes ignored. Always read as zero.<br></p></td>
        </tr>
        <tr>
          <td><p align="center">12</p></td>
          <td><p align="center">FMT22</p></td>
          <td><p align="center">R/W</p></td>
          <td>
            <p align="left">
              Format<br>
              FMT22 is implemented only as necessary to pass certain diagnostic tests.<br>
              In Diagnostic Mode (RPMR[DMD] asserted), FMT22 controls whether the disk is configured for 16-bit or 18-bit operation.<br>
              When FMT22 is negated, the disk drive and controller is configured for 18-bit operation.
              When FMT22 is asserted, the disk drive and controller is configured for 16-bit operation.<br>
              Regardless of the settings when not in Diagnostic Mode, the disk drive always operates in 18-bit mode.<br>
              FMT22 is asserted by writing a '1 to FMT22.<br>
              FMT22 is negated by:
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
            <p align="left">
              Error Correction Inhibit<br>
              ECI is implemented only as necessary to pass certain diagnostic tests.<br>
              In Diagnostic Mode (RPMR[DMD] asserted), ECI inhibits the Error Correction when a ECC error is detected.<br>
              ECI is asserted by writing a '1 to ECI.<br>
              ECI is negated by:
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
            <p align="left">
              Header Compare Inhibit<br>
              HCI is implemented only as necessary to pass certain diagnostic tests.<br>
              In Diagnostic Mode (RPMR[DMD] asserted), HCI prevents reporting the header CRC errors. See RPER1[HCRC].<br>
              HCI is asserted by writing a '1 to HCI.<br>
              HCI is negated by:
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
          <td><p align="left">Writes ignored. Always read as zero.<br></p></td>
        </tr>
        <tr>
          <td><p align="center">7</p></td>
          <td><p align="center">OFD</p></td>
          <td><p align="center">R/W</p></td>
          <td>
            <p align="left">
              Head offset Direction<br>
              HCI is implemented only as necessary to pass certain diagnostic tests.  HCI does nothing.
              Normally this would control the direction that the head is offset from the center of the track.<br>
              OFD is asserted by writing a '1 to OFD.<br>
              OFD is negated by:
              <ol>
                 <li>Writing a '0' to OFD , or</li>
                 <li>IO Bridge Clear, or</li>
                 <li>Controller Clear, or</li>
                 <li>Executing a Return to Center command, or</li>
                 <li>Executing a Seek command, or</li>
                 <li>Executing a command that has an associated implied Return to Center command such as:</li>
                 <ol>
                   <li>Write Command</li>
                   <li>Write Header Command</li>
                 </ol>
              </ol>
            </p>
          </td>
        </tr>
        <tr>
          <td><p align="center">6-0</p></td>
          <td><p align="center">OFS</p></td>
          <td><p align="center">R/W</p></td>
          <td>
            <p align="left">
              Head offset in 25 micro-inch increments<br>
              HCI is implemented only as necessary to pass certain diagnostic tests.  HCI does nothing.
              Normally this would control the distance that the head is offset from the center of the track.<br>
              OFD is asserted by writing a '1 to OFS.<br>
              OFD is negated by:
              <ol>
                 <li>Writing a '0' to OFS , or</li>
                 <li>IO Bridge Clear, or</li>
                 <li>Controller Clear, or</li>
                 <li>Executing a Return to Center command, or</li>
                 <li>Executing a Seek command, or</li>
                 <li>Executing a command that has an associated implied Return to Center command such as:</li>
                 <ol>
                   <li>Write Command</li>
                   <li>Write Header Command</li>
                 </ol>
              </ol>
            </p>
          </td>
        </tr>
      </tbody>
    </table>
  </div>
</div>

### RPxx Desired Cylinder Register (RPDC)

A seek operation, implied or otherwise, seeks to the cylinder that is specified in this register.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/rpxx/dc.png"></p>
<p align="center">RPxx Desired Cylinder Register (RPDC)</p>

<div>
  <div align="center">
    <table border="1">
      <thead>
        <col width="100">
        <col width="100">
        <col width="100">
        <col width="450">
        <tr>
          <td colspan="4"><p align="center"><strong>RP Desired Cylinder (RPDC) – IO Address 776734</strong></p></td>
        </tr>
        <tr>
          <td><p align="center"><strong>Bit(s)</strong></p></td>
          <td><p align="center"><strong>Mnemonic</strong></p></td>
          <td><p align="center"><strong>R/W</strong></p></td>
          <td><p align="center"><strong>Description</strong></p></td>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td><p align="center">15-10</p></td>
          <td><p align="center">-</p></td>
          <td><p align="center">R</p></td>
          <td><p align="left">Always read as zero.<br>
        </tr>
        <tr>
          <td><p align="center">9-0</p></td>
          <td><p align="center">DCA</p></td>
          <td><p align="center">R/W</p></td>
          <td><p align="left">Desired Cylinder <br>
            Set by writing a '1' <br>
            Incremented following a read/write of the last sector of the last track of the cylinder. <br>
            Cleared by:
            <ol>
              <li>Read-in Preset command</li>
              <li>Recalibrate command</li>
            </ol>
            This register is NOT reset by either the IO Bridge Clear, or Controller Clear.
           </p>
          </td>
        </tr>
      </tbody>
    </table>
  </div>
</div>

### RPxx Current Cylinder Register (RPCC)

This register contains the current head position.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/rpxx/cc.png"></p>
<p align="center">RPxx Current Cylinder Register (RPCC)</p>

<div>
  <div align="center">
    <table border="1">
      <thead>
        <col width="100">
        <col width="100">
        <col width="100">
        <col width="450">
        <tr>
          <td colspan="4"><p align="center"><strong>RP Desired Cylinder (RPDC) – IO Address 776734</strong></p></td>
        </tr>
        <tr>
          <td><p align="center"><strong>Bit(s)</strong></p></td>
          <td><p align="center"><strong>Mnemonic</strong></p></td>
          <td><p align="center"><strong>R/W</strong></p></td>
          <td><p align="center"><strong>Description</strong></p></td>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td><p align="center">15-10</p></td>
          <td><p align="center">-</p></td>
          <td><p align="center">R</p></td>
          <td><p align="left">Writes ignored.  Always read as zero.<br></p></td>
        </tr>
        <tr>
          <td><p align="center">9-0</p></td>
          <td><p align="center">CCA</p></td>
          <td><p align="center">R</p></td>
          <td>
            <p align="left">Current Cylinder Address<br>
              The Current Cylinder Address (CCA) is updated with the contents of the Desired Cylinder Address (DCA) under the following conditions:
              <ol>
                <li>IO Bridge Clear, or</li>
                <li>Controller Clear, or</li>
                <li>After the following commands that cause head motion:</li>
                <ol>
                  <li>Unload Command</li>
                  <li>Seek Command </li>
                  <li>Implied seek, which includes the following commands:<\li>
                  <ol>
                    <li>Read Command, or<\li>
                    <li>Write Command, or<\li>
                    <li>Write Check Command, or<\li>
                    <li>Search Command<\li>
                   </ol>
                 </ol>
              </ol>
              CCA is cleared by a Recalibrate Command. <br>
              Note: In Diagnostic Mode (RPMR[DMD]  asserted), everything described above still occurs;
              however, the actual RP06 head does not move.  This causes the controller and disk to become
              “unsynchronized”. This behavior is tested by DSRPA TEST-270. Exiting Diagnostic Mode and
              executing a Recalibrate function restores synchronization.
            </p>
          </td>
        </tr>
      </tbody>
    </table>
  </div>
</div>


### RPxx Error Status #2 Register (RPER2)

The RPER2 Register would normally report disk hardware status. This register is
read/write but is never modified by the disk controller.   This is tested by the
DSRPA diagnostics.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/rpxx/er2.png"></p>
<p align="center">RPxx Error Status #2 (RPER2)</p>

<div>
  <div align="center">
    <table border="1">
      <thead>
        <col width="100">
        <col width="100">
        <col width="100">
        <col width="450">
        <tr>
          <td colspan="4"><p align="center"><strong>RP Error Status Register #2 (RPER2) – IO Address 776740</strong></p></td>
        </tr>
        <tr>
          <td><p align="center"><strong>Bit(s)</strong></p></td>
          <td><p align="center"><strong>Mnemonic</strong></p></td>
          <td><p align="center"><strong>R/W</strong></p></td>
          <td><p align="center"><strong>Description</strong></p></td>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td><p align="center">15</p></td>
          <td><p align="center">-</p></td>
          <td><p align="center">R/W</p></td>
          <td>
            <p align="left">
              Not used<br>
              Asserted by writing a '1'.<br>
              Negated by one of the following:
              <ol>
                <li>Writing a '0', or<\li>
                <li>IO Bridge Clear, or<\li>
                <li>Controller Clear, or<\li>
                <li>Drive Clear.<\li>
              </ol>
            </p>
          <br>
        </tr>
        <tr>
          <td><p align="center">14</p></td>
          <td><p align="center">-</p></td>
          <td><p align="center">R/W</p></td>
          <td>
            <p align="left">
              Not used<br>
              Asserted by writing a '1'.<br>
              Negated by one of the following:
              <ol>
                <li>Writing a '0', or<\li>
                <li>IO Bridge Clear, or<\li>
                <li>Controller Clear, or<\li>
                <li>Drive Clear.<\li>
              </ol>
            </p>
          <br>
        </tr>
        <tr>
          <td><p align="center">13</p></td>
          <td><p align="center">PLO<br>(PLU)</p></td>
          <td><p align="center">R/W</p></td>
          <td>
            <p align="left">
              PLO unsafe<br>
              Not implemented.<br>
              Asserted by writing a '1'.<br>
              Cleared by one of the following:
              <ol>
                <li>Writing a '0', or<\li>
                <li>IO Bridge Clear, or<\li>
                <li>Controller Clear, or<\li>
                <li>Drive Clear.<\li>
              </ol>
            </p>
          <br>
        </tr>
        <tr>
          <td><p align="center">12</p></td>
          <td><p align="center">IXE</p></td>
          <td><p align="center">R/W</p></td>
          <td>
            <p align="left">
              Index Error<br>
              Not implemented.<br>
              Asserted by writing a '1'.<br>
              Negated by one of the following:
              <ol>
                <li>Writing a '0', or<\li>
                <li>IO Bridge Clear, or<\li>
                <li>Controller Clear, or<\li>
                <li>Drive Clear.<\li>
              </ol>
            </p>
          <br>
        </tr>
        <tr>
          <td><p align="center">10</p></td>
          <td><p align="center">NHS</p></td>
          <td><p align="center">R/W</p></td>
          <td>
            <p align="left">
              No Head Select<br>
              Not implemented.<br>
              Asserted by writing a '1'.<br>
              Negated by one of the following:
              <ol>
                <li>Writing a '0', or<\li>
                <li>IO Bridge Clear, or<\li>
                <li>Controller Clear, or<\li>
                <li>Drive Clear.<\li>
              </ol>
            </p>
          <br>
        </tr>
        <tr>
          <td><p align="center">9</p></td>
          <td><p align="center">MHS</p></td>
          <td><p align="center">R/W</p></td>
          <td>
            <p align="left">
              Multiple Head Select<br>
              Not implemented.<br>
              Asserted by writing a '1'.<br>
              Negated by one of the following:
              <ol>
                <li>Writing a '0', or<\li>
                <li>IO Bridge Clear, or<\li>
                <li>Controller Clear, or<\li>
                <li>Drive Clear.<\li>
              </ol>
            </p>
          <br>
        </tr>
        <tr>
          <td><p align="center">8</p></td>
          <td><p align="center">WRU</p></td>
          <td><p align="center">R/W</p></td>
          <td>
            <p align="left">
              Write Ready Unsafe<br>
              Not implemented.<br>
              Asserted by writing a '1'.<br>
              Negated by one of the following:
              <ol>
                <li>Writing a '0', or<\li>
                <li>IO Bridge Clear, or<\li>
                <li>Controller Clear, or<\li>
                <li>Drive Clear.<\li>
              </ol>
            </p>
          <br>
        </tr>
        <tr>
          <td><p align="center">7</p></td>
          <td><p align="center">ABS</p></td>
          <td><p align="center">R/W</p></td>
          <td>
            <p align="left">
              Abnormal Stop<br>
              Not implemented.<br>
              Asserted by writing a '1'.<br>
              Negated by one of the following:
              <ol>
                <li>Writing a '0', or<\li>
                <li>IO Bridge Clear, or<\li>
                <li>Controller Clear, or<\li>
                <li>Drive Clear.<\li>
              </ol>
            </p>
          <br>
        </tr>
        <tr>
          <td><p align="center">6</p></td>
          <td><p align="center">TUF</p></td>
          <td><p align="center">R/W</p></td>
          <td>
            <p align="left">
              Transitions Unsafe<br>
              Not implemented.<br>
              Asserted by writing a '1'.<br>
              Negated by one of the following:
              <ol>
                <li>Writing a '0', or<\li>
                <li>IO Bridge Clear, or<\li>
                <li>Controller Clear, or<\li>
                <li>Drive Clear.<\li>
              </ol>
            </p>
          <br>
        </tr>
        <tr>
          <td><p align="center">5</p></td>
          <td><p align="center">TDF</p></td>
          <td><p align="center">R/W</p></td>
          <td>
            <p align="left">
              Transitions Detected Failure<br>
              Not implemented.<br>
              Asserted by writing a '1'.<br>
              Negated by one of the following:
              <ol>
                <li>Writing a '0', or<\li>
                <li>IO Bridge Clear, or<\li>
                <li>Controller Clear, or<\li>
                <li>Drive Clear.<\li>
              </ol>
            </p>
          <br>
        </tr>
        <tr>
          <td><p align="center">4</p></td>
          <td><p align="center">RAW</p></td>
          <td><p align="center">R/W</p></td>
          <td>
            <p align="left">
              Read And Write<br>
              Not implemented.<br>
              Asserted by writing a '1'.<br>
              Negated by one of the following:
              <ol>
                <li>Writing a '0', or<\li>
                <li>IO Bridge Clear, or<\li>
                <li>Controller Clear, or<\li>
                <li>Drive Clear.<\li>
              </ol>
            </p>
          <br>
        </tr>
        <tr>
          <td><p align="center">3</p></td>
          <td><p align="center">CSU</p></td>
          <td><p align="center">R/W</p></td>
          <td>
            <p align="left">
              Current Switch Unsafe<br>
              Not implemented.<br>
              Asserted by writing a '1'.<br>
              Negated by one of the following:
              <ol>
                <li>Writing a '0', or<\li>
                <li>IO Bridge Clear, or<\li>
                <li>Controller Clear, or<\li>
                <li>Drive Clear.<\li>
              </ol>
            </p>
          <br>
        </tr>
        <tr>
          <td><p align="center">2</p></td>
          <td><p align="center">WSU</p></td>
          <td><p align="center">R/W</p></td>
          <td>
            <p align="left">
              Write Select Unsafe<br>
              Not implemented.<br>
              Asserted by writing a '1'.<br>
              Negated by one of the following:
              <ol>
                <li>Writing a '0', or<\li>
                <li>IO Bridge Clear, or<\li>
                <li>Controller Clear, or<\li>
                <li>Drive Clear.<\li>
              </ol>
            </p>
          <br>
        </tr>
        <tr>
          <td><p align="center">1</p></td>
          <td><p align="center">CSF</p></td>
          <td><p align="center">R/W</p></td>
          <td>
            <p align="left">
              Current Sink Failure<br>
              Not implemented.<br>
              Asserted by writing a '1'.<br>
              Negated by one of the following:
              <ol>
                <li>Writing a '0', or<\li>
                <li>IO Bridge Clear, or<\li>
                <li>Controller Clear, or<\li>
                <li>Drive Clear.<\li>
              </ol>
            </p>
          <br>
        </tr>
        <tr>
          <td><p align="center">0</p></td>
          <td><p align="center">WCU</p></td>
          <td><p align="center">R/W</p></td>
          <td>
            <p align="left">
              Write Current Unsafe<br>
              Not implemented.<br>
              Asserted by writing a '1'.<br>
              Negated by one of the following:
              <ol>
                <li>Writing a '0', or<\li>
                <li>IO Bridge Clear, or<\li>
                <li>Controller Clear, or<\li>
                <li>Drive Clear.<\li>
              </ol>
            </p>
          <br>
        </tr>
      </tbody>
    </table>
  </div>
</div>


### RPxx Error Status #3 Register (RPER3)

The RPER3 Register would normally report error status. This register is
read/write but is never modified by the disk controller. This is tested by the DSRPA diagnostics.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/rpxx/er3.png"></p>
<p align="center">RPxx Error Status #3 (RPER3)</p>

<div>
  <div align="center">
    <table border="1">
      <thead>
        <col width="100">
        <col width="100">
        <col width="100">
        <col width="450">
        <tr>
          <td colspan="4"><p align="center"><strong>RP Error Status Register #3 (RPER3) – IO Address 776742</strong></p></td>
        </tr>
        <tr>
          <td><p align="center"><strong>Bit(s)</strong></p></td>
          <td><p align="center"><strong>Mnemonic</strong></p></td>
          <td><p align="center"><strong>R/W</strong></p></td>
          <td><p align="center"><strong>Description</strong></p></td>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td><p align="center">15</p></td>
          <td><p align="center">OCE<br>(OCYL)</p></td>
          <td><p align="center">R/W</p></td>
          <td>
            <p align="left">Off Cylinder Error<br>
              Not implemented. <br>
              Set by writing a '1'<br>
              Cleared by:
              <ol>
                <li>Writing a '0'</li>
                <li>IO Bridge Clear</li>
                <li>Controller Clear</li>
                <li>Drive Clear</li>
              </ol>
            </p>
          </td>
        </tr>
        <tr>
          <td><p align="center">14</p></td>
          <td><p align="center">SKI</p></td>
          <td><p align="center">R/W</p></td>
          <td>
            <p align="left">
              Seek Incomplete<br>
              Not implemented.<br>
              Set by:
              <ol>
                <li>Writing a '1' <\li>
                <li>Set in Maintenance Mode if you attempt to seek off the edge of the disk.<\li>
              </ol>
              Cleared by:
              <ol>
                <li>Writing a '0'</li>
                <li>IO Bridge Clear</li>
                <li>Controller Clear</li>
                <li>Drive Clear</li>
              </ol>
            </p>
          </td>
        </tr>
        <tr>
          <td><p align="center">13</p></td>
          <td><p align="center">OPE</p></td>
          <td><p align="center">R/W</p></td>
          <td>
            <p align="left">
              Unused.<br>
              Set by writing a '1'.<br>
              Cleared by:
              <ol>
                <li>Writing a '0'</li>
                <li>IO Bridge Clear</li>
                <li>Controller Clear</li>
                <li>Drive Clear</li>
              </ol>
            </p>
          </td>
        </tr>
        <tr>
          <td><p align="center">12-7</p></td>
          <td><p align="center">-</p></td>
          <td><p align="center">R/W</p></td>
          <td>
            <p align="left">
              Unused.<br>
              Set by writing a '1'.<br>
              Cleared by:
              <ol>
                <li>Writing a '0'</li>
                <li>IO Bridge Clear</li>
                <li>Controller Clear</li>
                <li>Drive Clear</li>
              </ol>
            </p>
          </td>
        </tr>
        <tr>
          <td><p align="center">6</p></td>
          <td><p align="center">ACL</p></td>
          <td><p align="center">R/W</p></td>
          <td>
            <p align="left">
              AC Low<br>
              Not implemented.<br>
              Set by writing a '1'.<br>
              Cleared by:
              <ol>
                <li>Writing a '0'</li>
                <li>IO Bridge Clear</li>
                <li>Controller Clear</li>
                <li>Drive Clear</li>
              </ol>
            </p>
          </td>
        </tr>
       <tr>
          <td><p align="center">5</p></td>
          <td><p align="center">DCL</p></td>
          <td><p align="center">R/W</p></td>
          <td>
            <p align="left">
              DC Low.<br>
              Not implemented.<br>
              Set by writing a '1'.<br>
              Cleared by:
              <ol>
                <li>Writing a '0'</li>
                <li>IO Bridge Clear</li>
                <li>Controller Clear</li>
                <li>Drive Clear</li>
              </ol>
            </p>
          </td>
        </tr>
        <tr>
          <td><p align="center">4</p></td>
          <td><p align="center">F35</p></td>
          <td><p align="center">R/W</p></td>
          <td>
            <p align="left">
              35V Regulator Failure<br>
              Not implemented.<br>
              Set by writing a '1'.<br>
              Cleared by:
              <ol>
                <li>Writing a '0'</li>
                <li>IO Bridge Clear</li>
                <li>Controller Clear</li>
                <li>Drive Clear</li>
              </ol>
            </p>
          </td>
        </tr>
        <tr>
          <td><p align="center">3-2</p></td>
          <td><p align="center">F35</p></td>
          <td><p align="center">R/W</p></td>
          <td>
            <p align="left">
              Unused.<br>
              Set by writing a '1'.<br>
              Cleared by:
              <ol>
                <li>Writing a '0'</li>
                <li>IO Bridge Clear</li>
                <li>Controller Clear</li>
                <li>Drive Clear</li>
              </ol>
            </p>
          </td>
        </tr>
        <tr>
          <td><p align="center">1</p></td>
          <td><p align="center">VLU<br>(WA0)</p></td>
          <td><p align="center">R/W</p></td>
          <td>
            <p align="left">
              Velocity Unsafe.<br>
              Not implemented. <br>
              Set by writing a '1'.<br>
              Cleared by:
              <ol>
                <li>Writing a '0'</li>
                <li>IO Bridge Clear</li>
                <li>Controller Clear</li>
                <li>Drive Clear</li>
              </ol>
            </p>
          </td>
        </tr>
        <tr>
          <td><p align="center">0</p></td>
          <td><p align="center">DCU</p></td>
          <td><p align="center">R/W</p></td>
          <td>
            <p align="left">
              DC Unsafe<br>
              Not implemented. <br>
              Set by writing a '1'.<br>
              Cleared by:
              <ol>
                <li>Writing a '0'</li>
                <li>IO Bridge Clear</li>
                <li>Controller Clear</li>
                <li>Drive Clear</li>
              </ol>
            </p>
          </td>
        </tr>
      </tbody>
    </table>
  </div>
</div>

### RPxx Error Position Register (RPEC1)

The ECC in the RP06 disk is a “Fire Code” with the following generator polynomial:

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/rpxx/fire_poly.png"></p>

The RPEC1 Register reports the error position.  The ECC (Fire Code) in the RP06
is only useful with a record length of 4644 bits or less. This is a valid
assumption because the maximum RP06 record length in 18-bit mode is 4608 bits –
which is 128 36-bit words. The record length is smaller in 16-bit mode.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/rpxx/ec1.png"></p>
<p align="center">RPxx Error Position Register (RPEC1)</p>

<div>
  <div align="center">
    <table border="1">
      <thead>
        <col width="100">
        <col width="100">
        <col width="100">
        <col width="450">
        <tr>
          <td colspan="4"><p align="center"><strong>RP Error Position Register (RPEC1) – IO Address 776744</strong></p></td>
        </tr>
        <tr>
          <td><p align="center"><strong>Bit(s)</strong></p></td>
          <td><p align="center"><strong>Mnemonic</strong></p></td>
          <td><p align="center"><strong>R/W</strong></p></td>
          <td><p align="center"><strong>Description</strong></p></td>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td><p align="center">15-13</p></td>
          <td><p align="center">-</p></td>
          <td><p align="center">R</p></td>
          <td>
            <p align="left">
              Writes ignored. <br>
              Always read as zero.
            </p>
          </td>
        </tr>
        <tr>
          <td><p align="center">12-0</p></td>
          <td><p align="center">EC1</p></td>
          <td><p align="center">R</p></td>
          <td>
            <p align="left">
              Not implemented. <br>
              Writes ignored. <br>
              Always read as zero.
            </p>
          </td>
        </tr>
      </tbody>
    </table>
  </div>
</div>

### RPxx Error Pattern Register (RPEC2)

The RPEC2 Register reports error correction data. The ECC (Fire Code) in the
RP06 can only correct burst errors with a length of 11 bits or less.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/rpxx/ec2.png"></p>
<p align="center">RPxx Error Pattern Register (RPEC2)</p>

<div>
  <div align="center">
    <table border="1">
      <thead>
        <col width="100">
        <col width="100">
        <col width="100">
        <col width="450">
        <tr>
          <td colspan="4"><p align="center"><strong>RP Error Pattern Register (RPEC2) – IO Address 776746</strong></p></td>
        </tr>
        <tr>
          <td><p align="center"><strong>Bit(s)</strong></p></td>
          <td><p align="center"><strong>Mnemonic</strong></p></td>
          <td><p align="center"><strong>R/W</strong></p></td>
          <td><p align="center"><strong>Description</strong></p></td>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td><p align="center">15-12</p></td>
          <td><p align="center">-</p></td>
          <td><p align="center">R</p></td>
          <td>
            <p align="left">
              Writes ignored. <br>
              Always read as zero.
            </p>
          </td>
        </tr>
        <tr>
          <td><p align="center">11-0</p></td>
          <td><p align="center">EC2</p></td>
          <td><p align="center">R</p></td>
          <td>
            <p align="left">
              Not implemented. <br>
              Writes ignored. <br>
              Always read as zero.
            </p>
          </td>
        </tr>
      </tbody>
    </table>
  </div>

## Status

The RH11 Massbus Controller and RP06 Disk array appears to be working.

There may be minor issues with interrupts as this is probably not tested by the
DSRPA diagnostics.

The diagnostic status of the RH11 and RP06 is summarized below:

<pre>
                           DIAGNOSTIC                            Result
---------------------------------------------------------------- ------
DSRPAC0 DECSYSTEM 2020 KS10/RH11 - RP06 BASIC DEVICE DIAGNOSTIC  <span style="color: #00b050">*Pass</span>
DSRMB0  DECSYSTEM 2020 RH11 - RM03/RP06 - RELIABILITY DIAGNOSTIC <span style="color: #00b050">*Pass</span>
</pre>

\* This includes expected failures because the RP06 Diagnostic Mode is not
implemented. The RP06 Diagnostic Mode is only used by the diagnostic program
and is not required for any of the Monitor programs.
See <a href="https://github.com/KS10FPGA/KS10FPGA/issues/8">DSRPA DECSYSTEM 2020 RP06-RH11 Basic Drive Diagnostic Failure (Issue #8)</a>

## Emulated Disk Benchmarks

<pre>
* SMMON [DSQDC] - DECSYSTEM 2020 DIAGNOSTIC MONITOR - VER 0.3 *

SMMON CMD - <b>DSRMB</b>

DSRMB - DECSYSTEM 2020 RH11 - RM03/RP06 - RELIABILITY DIAGNOSTIC
VERSION 0.2, SV=0.3, CPU#=4097, MCV=130, MCO=470, HO=0, KASW=003740 000000

TTY SWITCH CONTROL ? - 0,S OR Y <CR> - <b>Y</b>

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
