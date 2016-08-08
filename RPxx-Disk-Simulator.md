# RPxx Disk Simulator

The disk simulator can simulate most types of massbus disk drives.  This includes

<ul>
    <li>RM03</li>
    <li>RP04</li>
    <li>RP05</li>
    <li>RP06</li>
    <li>RM80</li>
    <li>RM05</li>
    <li>RP07</li>
</ul>

The disk type is configured by changing 'condition compiles' in the Verilog code.  Right now, only the RP06 has received any testing at all.  The other disk types will be tested at a later time.

Each of the individual disk drives maintains its own state.  In this context, that device state includes everything that would normally be associated with the physical disk drive.  That device state includes the following registers: 

<p align="center">RPxx Device Registers</p>
<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/rpxx/rpxx_regs.png"></p>

Each device maintains its own set of registers.

The disk simulator does not actually read or write data.  The disk simulator strictly simulates the physical operation (timing) of a disk drive.  The disk simulator can simulate rotational latency, and seek timing.  The simulator maintains a notion of the current ‘head position’ and will simulate a delay that would appropriate for a disk drive as the heads are moved to different tracks or sectors based on the command inputs.  This can be accomplished with varying degrees of precision: it goes without saying that the Secure Digital (SD) disk chip has zero seek delay and zero rotational latency. This is done strictly for compatibility with the original disk systems.  Some experimentation will be required to determine if this simulation fidelity is required, or not.

When the disk simulator receives a function command, the register parameters that define the disk address such as sectors, cylinders, head, are checked for validity.

Next, the disk simulator waits a period of time, as described above, before requesting exclusive access to the SD Card.
Lastly, the disk simulator calculates a 32-bit Secure Digital (SD) Linear Sector Address based on the drive address parameters (Cylinder, Head, and Sector) described above.  Each of the disk simulators is allocated a sector address range on the SD card for its exclusive use.

There are some minor differences between RMxx and RPxx style disks. If at some time in the future, both types of disks need to be implemented, this is a relatively minor issue.

The MASSBUS Register addresses are summarized below. This is provided for reference only. In this implementation, the MASSBUS registers are decoded directly from the IO Bus address.

<p align="center">Massbus Register Address Cross Reference</p>
<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/rpxx/massbus.png"></p>

## Register Set

### RPxx Control and Status #1 Register (RPCS1) 

Some of the bits in the RPCS1 Register are implemented in the RH11 Controller and some bits are implemented in the RPxx Device.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/rpxx/cs1.png"></p>
<p align="center">RPxx Control and Status Register #1 (RPCS1)</p>

<p align="center">RPxx Control and Status Register #1 (RPCS1) Definition</p>
<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/rpxx/cs1_def.png"></p>

### RPxx Disk Address Register (RPDA)

This register addresses the sector and track of the selected unit.  The disk address is incremented after the sector has been transferred to the controller.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/rpxx/da.png"></p>
<p align="center">RPxx Disk Address Register (RPDA)</p>

<p align="center">RPxx Disk Address Register (RPDA) Definition</p>
<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/rpxx/da_def.png"></p>

### RPxx Drive Status Register (RPDS) 

This register reports the status of the disk drive

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/rpxx/ds.png"></p>
<p align="center">RPxx Drive Status Register (RPDS)</p>

<p align="center">RPxx Drive Status Register (RPDS) Definition</p>
<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/rpxx/ds_def.png"></p>

### RPxx Error #1 Register (RPER1)

This register contains the error status of the addressed drive.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/rpxx/er1.png"></p>
<p align="center">RPxx Error Register #1 (RPER1)</p>

<p align="center">RPxx Error Register #1 (RPER1) Definition</p>
<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/rpxx/er1_def.png"></p>

### RPxx Attention Summary Register (RPAS)

The Attention Summary Pseudo Register allows the program to examine or modify the status of all disk drives in a single operation.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/rpxx/as.png"></p>
<p align="center">RPxx Attention Summary Register (RPAS</p>

<p align="center">RPxx Attention Summary Register (RPAS Definition</p>
<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/rpxx/as_def.png"></p>

### RPxx Look Ahead Register (RPLA)

### RPxx Maintenance Register (RPMR)

### RPxx Drive Type Register (RPDT)

### RPxx Serial Number Register (RPSN)

### RPxx Offset Register (RPOF)

### RPxx Desired Cylinder Register (RPDC)

### RPxx Current Cylinder Register (RPCC)

### RPxx Error Status #2 Register (RPER2)

### RPxx Error Status #3 Register (RPER3)

### RPxx Error Position Register (RPEC1)

The ECC in the RP06 disk is a “Fire Code” with the following generator polynomial:

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/rpxx/fire_poly.png"></p>

The RPEC1 Register reports the error position.  The ECC (Fire Code) in the RP06 is only useful with a record length of 4644 bits or less. This is a valid assumption because the maximum RP06 record length in 18-bit mode is 4608 bits – which is 128 36-bit words. The record length is smaller in 16-bit mode.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/rpxx/ec1.png"></p>
<p align="center">RPxx Error Position Register (RPEC1)</p>

<p align="center">RPxx Error Position Register (RPEC1) Definition</p>
<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/rpxx/ec1_def.png"></p>

### RPxx Error Pattern Register (RPEC2)

The RPEC2 Register reports error correction data. The ECC (Fire Code) in the RP06 can only correct burst errors with a length of 11 bits or less.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/rpxx/ec2.png"></p>
<p align="center">RPxx Error Pattern Register (RPEC2)</p>

<p align="center">RPxx Error Pattern Register (RPEC2) Definition</p>
<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/rpxx/ec2_def.png"></p>

## Status

The RH11 Massbus Controller and RP06 Disk array appears to be working. I built an RP06 Reliability Exerciser and Diagnostic Pack (RED Pack) from the tape image in SIMH and copied the disk image to the Secure Digital (SDHC) Card. To my complete surprise, I can actually navigate around the Tops-20 RP06 Red Pack disk and successfully execute many of the tests successfully. The RED Pack was used to “demonstrate to the customer, the forty-eight hour Hardware Reliability portion of System Acceptance” – so it is a very useful hardware debugging aid. A transcript from the TTY has been captured in the document entitled Exploring the REDPACK which is available at <a href="http://www.techtravels.org/KS10FPGA/Exploring%20the%20REDPACK%20rd00.pdf">http://www.techtravels.org/KS10FPGA/Exploring%20the%20REDPACK%20rd00.pdf</a>.

The diagnostic status of the RH11 and RP06 is summarized below:

<pre>
                           DIAGNOSTIC                            SIM   TARGET
---------------------------------------------------------------- ----   ----
DSRPAC0 DECSYSTEM 2020 KS10/RH11 - RP06 BASIC DEVICE DIAGNOSTIC  Pass   Pass*
DSRMB0  DECSYSTEM 2020 RH11 - RM03/RP06 - RELIABILITY DIAGNOSTIC ????   ????*
</pre>

\* Includes expected failures because the RP06 Diagnostic Mode is not implemented. The RP06 Diagnostic Mode is only used by the diagnostic program and is not required for any of the Monitor programs. See <a href="https://github.com/KS10FPGA/KS10FPGA/issues/8">DSRPA DECSYSTEM 2020 RP06-RH11 Basic Drive Diagnostic Failure (Issue #8)</a>
