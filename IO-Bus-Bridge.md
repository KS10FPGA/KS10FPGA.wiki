<!--
Copyright 2023 Rob Doyle
SPDX-License-Identifier: GPL-2.0
-->

The KS10 FPGA IO Bus Bridge interfaces the peripherals on the IO bus to the
KS10 backplane bus. In the DEC KS10, the IO Bus was Unibus. Here the KS10
FPGA diverts significantly from the DEC design and implements a completely
different, but compatible IO Bus design. This includes register-compatibility
and compatible Virtual Address to Physical Address translation for the IO Bus.
For these reasons, I've chosen to call this a IO Bus Bridge instead of a 
Unibus Adapter - although many places use the term Unibus and UBA to maintain
consistency with the DEC KS10 documentation. This is discussed below.

The DEC KS10 system architecture supported up to three IO Bridges that
interfaced the KS10 backplane to standard Unibus Devices. These Unibus
Adapters are commonly referred to as UBA1, UBA3, and UBA4; although the
KS10 Technical Manual only documents the possibility of UBA1 and UBA3.

Apparently there is a limitation in the KS10 backplane wiring that prevents
the use of UBA2, but UBA4 works in "non-standard" systems. TOPS-10 looks for
devices on all four but never finds UBA2 installed. TOPS-20 only looks for
UBA1, UBA3, and UBA4.

Lastly, and most importantly, the DSUBA diagnostic will test UBA1, UBA3,
and UBA4 per below. The KS10 FPGA does implement the mostly undocumented
Maintenance Loopback Modes as required to pass the DSUBA diagnostics.

<pre>
DECSYSTEM 2020 UNIBUS ADAPTER EXERCISER  [ DSUBA ]
VERSION 0.4, SV=0.3, CPU#=2020, MCV=130, MCO=470, HO=0, KASW=003740 000000

TTY SWITCH CONTROL ? - 0,S OR Y <CR> - 0
SWITCHES = 000000 000000

MEMORY MAP =
FROM     TO          SIZE/K
00000000 03777777       1024


WHICH UNIBUS ADAPTER? (1,3,4):
</pre>

The IO Bus Bridge is fully parameterized so all of these configurations are
supported by the UBA Verilog module. UBA1, UBA3, and UBA4 are implemented in
the FPGA. Each UBA adapter can currently support up to 5 devices.

In KS10 systems, UBA1 supports the RH11 Massbus Disk Controller exclusively.
This is done to meet the disk performance requirements. UBA3 supports the RH11
Massbus Tape Controller and everything else in the KS10 system. For now, UBA4
has four Unibus Exercisers (UBE) devices attached which are used to test the
UBA.

The KS10 FPGA IO Bus implementation provides a synchronous 36-bit
non-multiplexed control/address bus and a 36-bit data bus whereas Unibus
provides an asynchronous 16-bit address bus and an 18-bit data bus. The KS10
FPGA IO Bus also uses significantly fewer clock cycles to implement the IO
bus protocol.

# UBA Register Set

<div>
  <div align="center">
    <table border="1">
      <thead>
        <col width="100">
        <col width="100">
        <col width="100">
        <col width="800">
        <tr>
          <td colspan="4"><p align="center"><b>IO Bridge Register Summary</b></p></td>
        </tr>
        <tr>
          <td><p align="center"><b>Register<br>Offset</b></p></td>
          <td><p align="center"><b>Register<br>Name</b></p></td>
          <td><p align="center"><b>Access</b></p></td>
          <td><p align="center"><b>Register Description</b></p></td>
        </tr>
      </thead>
     <tr>
        <td><p align="center">763000<br>-<br>763077</p></td>
        <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/IO-Bus-Bridge#uba-paging-memory">UBAPAG</a></p></td>
        <td><p align="center">36-bit word<br>(R/W)</p></td>
        <td><p>IO Bridge Paging RAM</p></td>
      </tr>
      <tr>
        <td><p align="center">763100</p></td>
        <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/IO-Bus-Bridge#uba-status-register-ubasr">UBASR</a>           </p></td>
        <td><p align="center">36-bit word<br>(R/W)</p></td>
        <td><p>IO Bridge Status Register</p></td>
      </tr>
      <tr>
        <td><p align="center">763101</p></td>
        <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/IO-Bus-Bridge#uba-maintenance-register-ubamr">UBAMR</a></p></td>
        <td><p align="center">36-bit word<br>(W)</p></td>
        <td><p>IO Bridge Maintenance Register</p></td>
      </tr>
    </table>
  </div>
</div>

## UBA Status Register (UBASR)

The IO Bridge Status Register (UBASR) is a 36-bit IO register located at IO
Address o763100 and is compatible with the Unibus Status Register of the
DEC KS10.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/uba/csr.png"/></p>
<p align="center">UBA Status Register</p>

<div>
  <div align="center">
    <table border="1">
      <thead>
        <col width="80">
        <col width="80">
        <col width="80">
        <col width="800">
        <tr>
          <td colspan="4"><p align="center"><b>IO Bridge Status Register (UBASR) Definitions - IO Address 763100</b></p></td>
        </tr>
        <tr>
          <td><p align="center"><b>Bit(s)</b></p></td>
          <td><p align="center"><b>Mnemonic</b></p></td>
          <td><p align="center"><b>R/W</b></p></td>
          <td><p align="center"><b>Description</b></p></td>
        </tr>
      </thead>
      <tr>
        <td><p align="center">18</p></td>
        <td><p align="center">TMO</p></td>
        <td><p align="center">R/W</p></td>
        <td>
          <p>Adapter Timeout</p>
          <p>The TMO bit is set under the following conditions:</p>
          <ol>
            <li>Adapter accesses memory that does not exist, or</li>
            <li>Device creates an NPR access with A17 asserted, or</li>
            <li>Device creates an NPR access with A1 asserted, or</li>
            <li>Device creates an NPR access with A0 asserted, or</li>
            <li>Device creates an NPR access with the Page Valid Flag negated, or</li>
          </ol>
          <p>The TMO bit is negated by:</p>
          <ol>
            <li>Writing a one to TMO, or</li>
            <li>Issuing a <em>IO Bridge Clear</em> (UBACSR[INI] = 1)</li>
          </ol>
        </td>
      </tr>
      <tr>
        <td><p align="center">19</p></td>
        <td><p align="center">BMD</p></td>
        <td><p align="center">R</td>
        <td>
          <p>Bad Memory Data</p>
          <p>Not implemented.</p>
          <p>Always read as zero.</p>
          <p>Writes are ignored.</p>
        </td>
      </tr>
      <tr>
        <td><p align="center">20</p></td>
        <td><p align="center">BPE</p></td>
        <td><p align="center">R</td>
        <td>
          <p>Bus Parity Error</p>
          <p>Not implemented.</p>
          <p>Always read as zero.</p>
          <p>Writes are ignored.</p>
        </td>
      </tr>
      <tr>
        <td><p align="center">21</p></td>
        <td><p align="center">NXD</p></td>
        <td><p align="center">R/W</td>
        <td>
          <p>Non Existent Device</p>
          <p>The NXD bit is asserted when accessing an IO device attached to
            this IO Bridge that does not exist; i.e., no IO device
            acknowledges a request at the IO address that was provided.
          </p>
          <p>The NXD bit is negated by:</p>
          <ol>
            <li>Writing a one to NXD, or</li>
            <li>Issuing a <em>IO Bridge Clear</em> (UBACSR[INI] = 1)</li>
          </ol>
        </td>
      </tr>
      <tr>
        <td><p align="center">22</p></td>
        <td><p align="center">-</p></td>
        <td><p align="center">-</p></td>
        <td>
          <p>Reserved</p>
          <p>Always read as zero.</p>
          <p>Writes are ignored.</p>
        </td>
      </tr>
      <tr>
        <td><p align="center">23</p></td>
        <td><p align="center">-</p></td>
        <td><p align="center">-</p></td>
        <td>
          <p>Reserved</p>
          <p>Always read as zero.</p>
          <p>Writes are ignored.</p>
        </td>
      </tr>
      <tr>
        <td><p align="center">24</p></td>
        <td><p align="center">HI</p></td>
        <td><p align="center">R</p></td>
        <td>
          <p>HI Interrupt</p>
          <p>HI is asserted when there is an active IRQ on BR7 or BR6.</p>
          <p>Writes are ignored.</p>
        </td>
      </tr>
      <tr>
        <td><p align="center">25</p></td>
        <td><p align="center">LO</p></td>
        <td><p align="center">R</p></td>
        <td>
          <p>LO Interrupt</p>
          <p>LO is asserted when there is an active IRQ on BR5 or BR4.</p>
          <p>Writes are ignored.</p>
        </td>
      </tr>
      <tr>
        <td><p align="center">26</p></td>
        <td><p align="center">PWR</p></td>
        <td><p align="center">R</p></td>
        <td>
          <p>Power Fail</p>
          <p>The PWR bit is asserted when any of the IO devices asserts the
            ACLO signal; otherwise PWR is negated.
          </p>
          <p>None of the proper IO devices generate the ACLO signal, however
            the PWR bit is tested by the Unibus Exerciser (UBE) in DSUBA
            TEST45.
          </p>
          <p>The KS10 FPGA version of the IO Bus does not implement the
            Unibus DCLO signal since it is not used by anything and is not
            tested.
          <p>
          <p>Writes are ignored.</p>
        </td>
      </tr>
      <tr>
        <td><p align="center">28</p></td>
        <td><p align="center">DXF</p></td>
        <td><p align="center">R/W</p></td>
        <td>
          <p>Disable Transfer</p>
          <p>Not implemented.</p>
          <p>DXF is asserted by writing a '1' to DXF.</p>
          <p>DXF is negated by:
            <ol>
              <li>Writing a '0' to DXF, or</li>
              <li>Issuing a <em>IO Bridge Clear</em> (UBACSR[INI] = '1')</li>
            </ol>
          </p>
        </td>
      </tr>
      <tr>
        <td><p align="center">29</p></td>
        <td><p align="center">INI</p></td>
        <td><p align="center">R/W</p></td>
        <td>
          <p>Initialize. AKA <em>IO Bridge Clear</em></p>
          <p>Writing '1' to INI resets all devices on this IO Bridge.</p>
          <p>The KS10 has a one-shot that asserts this signal for 1 μS.
            This bit remains asserted only for that period.
          </p>
        </td>
      </tr>
      <tr>
        <td><p align="center">30:32</p></td>
        <td><p align="center">PIH</p></td>
        <td><p align="center">R/W</p></td>
        <td>
          <p>Priority Interrupt High</p>
          <p>PIH maps the priority of the high priority device interrupts,
            devINTR[7] and devINTR[6], to the CPU interrupt priority defined
            by the PIH register.
          </p>
          <p>PIH is set by writing to this register.</p>
          <p>PIH is cleared by:</p>
          <ol>
            <li>Writing a zero to PIH, or</li>
            <li>Issuing an <em>IO Bridge Clear</em> (UBACSR[INI] = 1).</li>
          </ol>
          <p>Note: There are seven CPU interrupt priorities - Priority 1
            through Priority 7.
            </p>
          <p>Setting PIH to 0 disables all high priority interrupts from
            this IO Bridge.
          </p>
        </td>
      </tr>
      <tr>
        <td><p align="center">33:35</p></td>
        <td><p align="center">PIL</p></td>
        <td><p align="center">R/W</p></td>
        <td>
          <p>Priority Interrupt Low</p>
          <p>PIL maps the priority of the low priority device interrupts,
            devINTR[5] and devINTR[4], to the CPU interrupt priority defined
            by the PIL register.
          </p>
          <p>PIL is set by writing to this register.</p>
          <p>PIL is cleared by:</p>
          <ol>
            <li>Writing a zero to PIL, or</li>
            <li>Issuing an <em>IO Bridge Clear</em> (UBACSR[INI] = 1).</li>
          </ol>
          <p>Note: There are seven CPU interrupt priorities - Priority 1
            through Priority 7.
          </p>
          <p>Setting PIL to 0 disables all low priority interrupts from
            this IO Bridge.
          </p>
        </td>
      </tr>
    </table>
  </div>
</div>

## UBA Maintenance Register (UBAMR)

The IO Bridge Maintenance Register (UBAMR) is a 36-bit IO register located
at IO Address o763101 and controls the maintenance loopback feature of the
IO Bus Bridge. The UBAMR is compatible with the Unibus Maintenance Register
of the DEC KS10. Only some of the Maintenance Loopback features of the IO
Bridge is implemented as required to pass the DSUBA diagnostics.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/uba/mr.png"/></p>
<p align="center">UBA Maintenance Register</p>

<div>
  <div align="center">
    <table border="1">
    <thead>
      <col width="51">
      <col width="79">
      <col width="41">
      <col width="855">
      <tr>
        <td colspan="4" align="center">
          <p><b>IO Bridge Maintenance Register (UBAMR) Definitions - IO Address 763101</b></p>
        </td>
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
        <td><p align="center">0:34</p></td>
        <td><p align="center">-</p></td>
        <td><p align="center">-</p></td>
        <td>
          <p>Reserved.</p>
          <p>Always read as zero.</p>
          <p>Writes are ignored.</p>
        </td>
      </tr>
      <tr>
        <td><p align="center">35</p></td>
        <td><p align="center">MAINT</p></td>
        <td><p align="center">W</p></td>
        <td>
          <p>Maintenance Mode</p>
          <p>MAINT is asserted by writing a '1' to MAINT.</p>
          <p>MAINT is negated by:
            <ol>
              <li>Writing a '0' to MAINT, or</li>
              <li>Issuing a <em>IO Bridge Clear</em> (UBACSR[INI] = '1')</li>
            </ol>
          </p>
          <p>Always read as zero.</p>
        </td>
      </tr>
    </tbody>
    </table>
  </div>
</div>

# IO Address Translation (Paging)

The KS10 supports a 20-bit physical address while the IO devices only support
a limited 16-bit address. The IO Bus Bridge provides a Paging mechanism that
allows IO devices to access the entire physical memory of the KS10. This
address translation is illustrated below.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/uba/paging.png"/></p>
<p align="center">IO Bus Address Translation (Paging)</p>

Please be aware that KS10 address and data is big-endian (Bit 0, on the left,
is the Most Significant Bit (MSB)) while the IO Bus address and data
(like Unibus) is little-endian (Bit 0, on the right, is the Least Significant
Bit (LSB)).

## UBA Paging Memory (UBAPAG)

The Address Translation is managed by a Translation (Paging) Memory that is
located on the IO Bus Bridge.

The IO Bus Page Translation Memory is a sequence of memory locations at
IO Address o76300 – o763077 and is register-compatible with the Unibus
Paging Memory of the DEC KS10.

The paging memory is a lookup table that is used to translate the
IO Virtual Address to the KS10 Physical Address. For each of the 64
Virtual Pages there are a possible 2048 Physical Pages.

The format of the IO Bridge Paging Memory when written is summarized below.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/uba/paging_write.png"/></p>
<p align="center">IO Bridge Paging RAM (Write)</p>

The format of the IO Bridge Paging Memory when read is summarized below.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/uba/paging_read.png"/></p>
<p align="center">IO Bridge Paging RAM (Read)</p>

The bit definitions of the Paging RAM are defined below. The "Read Reverse",
"Enable 16-bit IO Transfers", and "Fast Transfer Mode" bits in the paging
RAM control the type of KS10 Bus to IO Bus (Unibus) translation that occurs
in the IO Bridge.

<div>
  <div align="center">
    <table border="1">
      <thead>
        <col width="80">
        <col width="80">
        <col width="80">
        <col width="800">
        <tr>
          <td colspan="4"><p align="center"><b>UBA Paging RAM Definitions - IO Addresses 763000-763077</b></p></td>
        </tr>
        <tr>
          <td><p align="center"><b>Bit(s)</b></p></td>
          <td><p align="center"><b>Mnemonic</b></p></td>
          <td><p align="center"><b>R/W</b></p></td>
          <td><p align="center"><b>Description</b></p></td>
        </tr>
      </thead>
      <tr>
        <td><p align="center">5/18</p></td>
        <td><p align="center">RRV</p></td>
        <td><p align="center">R/W</p></td>
        <td>
          <p>Read Reverse</p>
          <p>In normal mode (not "Read Reverse" mode), when a 16-bit or
            18-bit NPR operation occurs, the access  to the Even Word occurs
            first and writes the entire 36-bit word. The access to the
            Odd Word is a Read-Pause-Write (or Read/Modify/Write) access.
            In Read Reverse mode, when a 16-bit or 18-bit Word is being
            accessed, the access to the Odd Word occurs first and is a
            Read-Pause-Write (or Read/Modify/Write) access. The access to
            the Even Word is also a Read-Pause-Write (or Read/Modify/Write)
            access.
          </p>
        </td>
      </tr>
      <tr>
        <td><p align="center">6/19</p></td>
        <td><p align="center">E16</p></td>
        <td><p align="center">R/W</td>
        <td>
          <p>Enable 16-bit</p>
          <p>Enable 16-bit NPR operations and disable 18-bit NPR operations.</p>
        </td>
      </tr>
      <tr>
        <td><p align="center">7/20</p></td>
        <td><p align="center">FTM</p></td>
        <td><p align="center">R/W</p></td>
        <td>
          <p>Fast Transfer Mode.</p>
          <p>In this mode, reads from even words on Unibus are stored in the
            UBA and not immediately transferred to memory. When the odd word
            is accessed, the even word and odd word is transferred in a
            single 36-bit KS10 operation.
            This is used by the RH11 to efficiently transfer data been
            memory and disk drives. This is implemented as required for the
            maintenance loopback diagnostics.
          </p>
          <p>This bit is ignored for IO Bus transactions which are always
            36-bit.
          </p>
        </td>
      </tr>
      <tr>
        <td><p align="center">8/21</p></td>
        <td><p align="center">VLD</p></td>
        <td><p align="center">R/W</p></td>
        <td>
          <p>Page valid.</p>
          <p>This bit is set when the page data is loaded.</p>
        </td>
      </tr>
      <tr>
        <td><p align="center">16:26<br>25:36</p></td>
        <td><p align="center">PPM</p></td>
        <td><p align="center">R/W</p></td>
        <td><p>Physical Page Number.</p></td>
      </tr>
    </table>
  </div>
</div>

## Page Failure

A IO Bridge Page Failure occurs when:
<ol>
  <li>IO Address Bit 17 is asserted. This bit must be zero for a memory
    operation.
  </li>
  <li>The paging data for this page is requests Fast Transfer Mode (FTM)
    and IO Address Bit 0 is asserted.
  </li>
  <li>The paging data for this page is requests Fast Transfer Mode (FTM)
    and IO Address Bit 1 is asserted.
  </li>
  <li>The paging data for this page is not valid (see VLD bit).</li>
</ol>

Paging only occurs on memory operations and never occurs on IO operations.

In Fast Transfer Mode (FTM), the device transfers 36-bit data and the two LSBs
must be zero. The more modern term for this would be an "alignment error".

# IO Data Translation

The KS10 supports 36-bit IO addressing to internal devices, 16/18-bit IO
addressing to UBA devices, and 8-bit addressing to UBA devices.

The DEC UBA data translation between the KS10 Backplane Bus and IO Bus is
governed by a few rules:
<ol>
   <li>In normal mode (not "Read Reverse" mode), when a 16-bit or 18-bit
     NPR operation occurs, the access to the Even Word normally occurs
     first and is a normal access. The access to the Odd Word is a
     Read-Pause-Write (or Read/Modify/Write) access.
   </li>
   <li>In Read Reverse mode, when a 16-bit or 18-bit NPR operation occurs,
     the access to the Odd Word occurs first and is a Read-Pause-Write
     (Read/Modify/Write) access. The access to the Even Word is also a
       Read-Pause-Write (Read/Modify/Write) access.
   </li>
   <li>In normal mode (not "Read Reverse" mode), when a Byte is being
     accessed, the access to the Even Word Low Byte occurs first and is a
     normal access. The accesses to the Even Word High Byte,
     Odd Word Low Byte, Odd Word High Byte follow in order and are
     Read-Pause-Write(Read/Modify/Write) accesses.
   </li>
   <li>In Fast Transfer Mode, accesses to Even Words are stored by the
     IO Bridge. When the Odd Word is accessed, the 36-bit result of these
     two operations are combined into a single 36-bit access.
   </li>
</ol>

Note: I don't really know if Read Reverse mode works with Byte Transfers or
works in Fast Transfer Mode.

Byte and Word translation is based on the two LSBs of the IO address and is
illustrated below.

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
          <td colspan="4"><p align="center"><b>UBA Byte and Word Address Translation</b></p></td>
        </tr>
        <tr>
          <td><p align="center"><b>BYTE<br>OP</b></p></td>
          <td><p align="center"><b>UBA<br>A1</b></p></td>
          <td><p align="center"><b>UBA<br>A0</b></p></td>
          <td><p align="center"><b>UBA Transaction Description</b></p></td>
        </tr>
      </thead>
      <tr>
        <td><p align="center">0</p></td>
        <td><p align="center">0</p></td>
        <td><p align="center">0</p></td>
        <td><p>Even word</p></td>
      </tr>
      <tr>
        <td><p align="center">0</p></td>
        <td><p align="center">1</p></td>
        <td><p align="center">0</p></td>
        <td><p>Odd word</p></td>
      </tr>
      <tr>
        <td><p align="center">1</p></td>
        <td><p align="center">0</p></td>
        <td><p align="center">0</p></td>
        <td><p>Even word, low byte</p></td>
      </tr>
      <tr>
        <td><p align="center">1</td>
        <td><p align="center">0</p></td>
        <td><p align="center">1</p></td>
        <td><p>Even word, high byte</td>
      </tr>
      <tr>
        <td><p align="center">1</p></td>
        <td><p align="center">1</p></td>
        <td><p align="center">0</p></td>
        <td><p>Odd word, low byte</p></td>
      </tr>
      <tr>
        <td><p align="center">1</p></td>
        <td><p align="center">1</p></td>
        <td><p align="center">1</p></td>
        <td><p>Odd word, high byte</p></td>
      </tr>
    </table>
  </div>
</div>

Having acknowledged the DEC UBA design, the KS10 FPGA is not implemented
the same way. As noted previously, the KS10 FPGA IO Bus is 36-bit wide and
does not require the IO Bus Bridge to perform any of these data translation
operations. The interface and IO translation between the IO device and the
KS10 backplane is performed by the device. For example, the RH11 always
operates in Fast Transfer Mode.

<div>
  <div align="center">
    <table border="1">
      <thead>
        <col width="80">
        <col width="80">
        <col width="80">
        <col width="80">
        <col width="720">
        <tr>
          <td colspan="5"><p align="center"><b>Supported Device NPR Operations</b></p></td>
        </tr>
        <tr>
          <td><p align="center"><b>Device</b></p></td>
          <td><p align="center"><b>NPR<br>Mode</b></p></td>
          <td><p align="center"><b>NPR<br>In</b></p></td>
          <td><p align="center"><b>NPR<br>Out</b></p></td>
          <td><p align="center"><b>Comments</b></p></td>
        </tr>
      </thead>
      <tr>
        <td><p align="center">DUP11</p></td>
        <td><p align="center">N/A</p></td>
        <td><p align="center">No</p></td>
        <td><p align="center">No</p></td>
        <td><p>Does not support NPR operations.</p></td>
      </tr>
      <tr>
        <td><p align="center">DZ11</p></td>
        <td><p align="center">N/A</p></td>
        <td><p align="center">No</p></td>
        <td><p align="center">No</p></td>
        <td><p>Does not support NPR operations.</p></td>
      </tr>
      <tr>
        <td><p align="center">KMC11</p></td>
        <td><p align="center">RPW</p></td>
        <td><p align="center">Yes</p></td>
        <td><p align="center">Yes</p></td>
        <td><p>Supports both memory and IO NPR operations.</p></td>
      </tr>
      <tr>
        <td><p align="center">LP20</p></td>
        <td><p align="center">RPW</p></td>
        <td><p align="center">Yes</p></td>
        <td><p align="center">No</p></td>
        <td>
          <p>Supports NPR operations to load translation RAM and to
            transfer printer data from memory to the character buffer.
          </p>
        </td>
      </tr>
      <tr>
        <td><p align="center">RH11</p></td>
        <td><p align="center">FTM</p></td>
        <td><p align="center">Yes</p></td>
        <td><p align="center">Yes</p></td>
        <td><p>Always Fast Transfer Mode (FTM)</p></td>
      </tr>
      <tr>
        <td><p align="center">UBE</p></td>
        <td><p align="center">FTM<br>RPW<br>RRV</p></td>
        <td><p align="center">Yes</p></td>
        <td><p align="center">Yes</p></td>
        <td><p>Testing only.</p></td>
      </tr>
    </table>
  </div>
</div>

# DSUBA Transcript With No UBEs Attached

<pre>
SMMON CMD - DSUBA

DECSYSTEM 2020 UNIBUS ADAPTER EXERCISER  [ DSUBA ]
VERSION 0.4, SV=0.3, CPU#=2020, MCV=130, MCO=470, HO=0, KASW=003740 000000

TTY SWITCH CONTROL ? - 0,S OR Y <CR> - 0
SWITCHES = 000000 000000

MEMORY MAP =
FROM     TO          SIZE/K
00000000 03777777       1024


WHICH UNIBUS ADAPTER? (1,3,4):1


***** NO EXERCISERS ON UNIBUS *****

 - TESTING UNIBUS ADAPTER 1


***** WARNING: NO EXERCISERS ON BUS,-UBE MEDIATED TESTS ABORTED *****
END PASS 1.
</pre>

# DSUBA Transcript With UBEs Attached

Although there seems to be address definitions and interrupt definitions
12 Unibus Exercisers (UBEs), the DSUBA diagnostic probes for them in order
and only uses the first four that are found - even if more are provided.

<pre>
SMMON CMD - DSUBA

DECSYSTEM 2020 UNIBUS ADAPTER EXERCISER  [ DSUBA ]
VERSION 0.4, SV=0.3, CPU#=2020, MCV=130, MCO=470, HO=0, KASW=003740 000000

TTY SWITCH CONTROL ? - 0,S OR Y <CR> - 0
SWITCHES = 000000 000000

MEMORY MAP =
FROM     TO          SIZE/K
00000000 03777777       1024


WHICH UNIBUS ADAPTER? (1,3,4):4

UBE     BASE ADDRESS    VECTOR
______________________________
01      4770000         0510
02      4770020         0520
03      4770040         0530
04      4770060         0540

END PASS 1.
</pre>

# UBA Status

The diagnostic status of the KS10 IO Bus Bridge is summarized below:
<pre>
                           DIAGNOSTIC                            Result
---------------------------------------------------------------- ------
DSUBAC0 DECSYSTEM 2020 UNIBUS ADAPTER EXERCISER  . . . . . . . . <span style="color: #00b050">Pass</span>
</pre>
