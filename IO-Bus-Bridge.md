The IO Bus Bridge interfaces the peripherals on the IO bus to the KS10 backplane bus.
The KS10 FPGA implements register-compatible IO Bridges but does not attempt to implement
the DEC Unibus hardware or protocol inside the FPGA. The IO Bus Bridge provides paging
(Virtual Address/Physical Address translation) for the peripherals and a Status Register.
 The KS10 FPGA does not implement the (mostly undocumented) Maintenance Loopback Mode. 

The DEC KS10 system architecture supported up to three IO Bridges that interfaced the KS10
backplane to standard Unibus Devices.  These Unibus Adapters are commonly referred to as
UBA1, UBA3, and UBA4; although the KS10 Technical Manual only documents the possibility
of UBA1 and UBA3.

Apparently there is a limitation in the KS10 backplane wiring that prevents the use of UBA2,
but UBA4 works in "non-standard" systems.  TOPS-10 looks for devices on all four but never
finds UBA2 installed. TOPS-20 only looks for UBA1, UBA3, and UBA4.  The IO Bus Bridge is
fully parameterized so all of these configurations are supported by the UBA Verilog module.
For now, only UBA1 and UBA3 are implemented in the FPGA.

Normally UBA1 supports the RH11 Massbus Disk Controller and UBA3 supports the
DZ11 8-port Terminal Multiplexer.

The KS10 FPGA IO Bus implementation provides a 36-bit control/address bus and a 36-bit data
bus whereas Unibus provides a 16-bit address bus and an 18-bit data bus.  The KS10 FPGA IO
Bus also uses significantly fewer clock cycles to implement the IO bus protocol.

The DECSYSTEM 2020 UNIBUS ADAPTER EXERCISER (DSUBA) will test UBA1, UBA3, and UBA4. 

## Paging

The KS10 supports a 20-bit physical address while the IO devices only support a limited
16-bit address.  The IO Bus Bridge provides a Paging mechanism that allows IO devices
to access the entire physical memory of the KS10.  Additionally the IO devices require
8-bit and 16-bit IO while the KS10 only provides 36-bit operation.  This address translation
is illustrated below.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/uba/paging.png"/></p>
<p align="center">IO Bus Address Translation (Paging)</p>

Byte and Word translation is based on the two LSBs of the IO address and is illustrated below.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/uba/byteword.png"/></p>
<p align="center">IO Bus Byte and Word Translation into a 36-bit Word</p>

<div>
  <div align="center">
    <table border="1">
      <thead>
        <col width="80">
        <col width="80">
        <col width="80">
        <col width="800">
        <tr>
          <td colspan="4"><p align="center"><strong>UBA Byte and Word Address Translation</strong></p></td>
        </tr>
        <tr>
          <td><p align="center"><strong>UBA<br>A1</strong></p></td>
          <td><p align="center"><strong>UBA<br>A0</strong></p></td>
          <td><p align="center"><strong>OP</strong></p></td>
          <td><p align="center"><strong>UBA Transaction Description</strong></p></td>
        </tr>
      </thead>
      <tr>
        <td><p align="center">0</p></td>
        <td><p align="center">0/p></td>
        <td><p align="center">Byte</p></td>
        <td><p align="center">Even word, low byte</p></td>
      </tr>
      <tr>
        <td><p align="center">0</p></td>
        <td><p align="center">1</p></td>
        <td><p align="center">Byte</td>
        <td><p align="center">Even word, high byte</td>
      </tr>
      <tr>
        <td><p align="center">1</p></td>
        <td><p align="center">0</p></td>
        <td><p align="center">Byte</p></td>
        <td><p align="center">Odd word, low byte</p></td>
      </tr>
      <tr>
        <td><p align="center">1</p></td>
        <td><p align="center">1</p></td>
        <td><p align="center">Byte</p></td>
        <td><p align="center">Odd word, high byte</p></td>
      </tr>
      <tr>
        <td><p align="center">0</p></td>
        <td><p align="center">0</p></td>
        <td><p align="center">Word</p></td>
        <td><p align="center">Even word</p></td>
      </tr>
      <tr>
        <td><p align="center">1</p></td>
        <td><p align="center">0</p></td>
        <td><p align="center">Word</p></td>
        <td><p align="center">Odd word</p></td>
      </tr>
    </table>
  </div>
</div>


## UBA Register Set

### Paging Memory

The Address Translation is managed by a Translation (Paging) Memory that is located on the IO Bus Bridge.

The IO Bus Page Translation Memory is a sequence of memory locations at IO Address o76300 – o763077
and is register-compatible with the Unibus Paging Memory of the DEC KS10.

The paging memory is a lookup table that is used to translate the IO Virtual Address to the KS10
Physical Address.   For each of the 64 Virtual Pages there are a possible 2048 Physical Pages

The format of the IO Bridge Paging Memory when written is summarized below.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/uba/paging_write.png"/></p>
<p align="center">IO Bridge Paging RAM (Write)</p>

The format of the IO Bridge Paging Memory when read is summarized below.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/uba/paging_read.png"/></p>
<p align="center">IO Bridge Paging RAM (Read)</p>

The bit definitions of the Paging RAM are defined below.

<p align="center">IO Bridge Paging RAM Definition</p>
<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/uba/paging_def.png"/></p>

### Control Status Register (UBACSR)

The IO Bridge Control Status Register (UBACSR) is a 36-bit IO register located at IO Address
o763100 and is compatible with the Unibus Status Register of the DEC KS10.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/uba/csr.png"/></p>
<p align="center">UBA Control/Status Register</p>

<p align="center">UBA Control/Status Register Definitions</p>
<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/uba/csr_def.png"/></p>

### Maintenance Register

The IO Bridge Maintenance Register (UBAMR) is a 36-bit IO register located at IO Address
o763101 and controls the maintenance loopback feature of the IO Bus Bridge.  The UBAMR
is compatible with the Unibus Maintenance Register of the DEC KS10.  Only some of the
Maintenance Loopback features of the IO Bridge is implemented as required to pass some
of the DSUBA diagnostics.
  
<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/uba/mr.png"/></p>
<p align="center">UBA Maintenance Register</p>

<p align="center">UBA Maintenance Register Definitions</p>
<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/uba/mr_def.png"/></p>

## Status

The diagnostic status of the KS10 IO Bus Bridge (both devices) is summarized below:
<pre>
                           DIAGNOSTIC                            SIM   TARGET
---------------------------------------------------------------- ----   ----
DSUBAC0 DECSYSTEM 2020 UNIBUS ADAPTER EXERCISER  . . . . . . . . <span style="color: #00b050">Pass</span>   <span style="color: #00b050">Pass*</span>
</pre>

\* Includes expected failures because the Maintenance Loopback Mode is not implemented.
The Maintenance Loopback Mode is only used by the diagnostic program and is not required
for any of the Monitor programs.
