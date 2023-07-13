<!--
Copyright 2023 Rob Doyle
SPDX-License-Identifier: GPL-2.0
-->

# RH11 Massbus Controller

In-essence, the RH11 is a Unibus to Massbus bus bridge.

The KS10 FPGA includes one or two RH11 Massbus Controllers - depending on how
the KS10 FPGA is configured. In the KS10 system, one RH11 is attached to the
UBA1 Unibus Bridge and provides a Massbus interface to up 8 Disk Drives. A
optional second RH11 is attached to UBA3 and provides a Massbus interface to up
to 8 Tape Controllers (or Tape Formatters).

There were several variants of the RH11; most of them were intended for use in
PDP-11 systems. Of these variants, the RH11-C was created for use in the KS10
and uses the M9724-YA card which adds a Unibus "Bus Hog" mode (enabled by a
jumper) that greatly improves the performance of Disk Drives. In "Bus Hog" mode,
the RH11-C can do unarbitrated Unibus block transfers. Normally, the RH11-C that
interfaces with the Disk Drives is configured for "Bus Hog" mode while the
RH11-C that is controlling the Tape Drives is not configured for "Bus Hog" mode.
Note: when the RH11-C is configured in "Bus Hog" mode, the RH11-C can be the
only peripheral device attached to that Unibus since the DMA (or as DEC call it:
"NPR") operations are unarbitrated.

The KS10 FPGA always arbitrates IO Bus accesses; therefore this "Bus Hog"
mode is not implemented.

Lastly, the KS10 FPGA "Massbus" implementation looks nothing like the DEC
"Massbus". The KS10 FPGA implementation is a 36-bit wide synchronous bus
that is similar to the KS10 Backplane Bus and the KS10 FPGA IO Bus
implementation.

The following RH11 documentation is available:

<ul>
  <li><a href="https://bitsavers.org/pdf/dec/unibus/RH11-B_revA_Engineering_Drawings_Aug1982.pdf">RH11-B Engineering Drawings (Schematic), Rev A, 1977</a></li>
  <li><a href="https://bitsavers.org/pdf/dec/unibus/RH11-C_Engineering_Drawings.pdf">RH11-C Engineering Drawings (Schematic), Rev A, 1977</a></li>
  <li><a href="https://bitsavers.org/pdf/dec/unibus/RH11-AB_Rev_J_Engineering_Drawings.pdf">RH11-A, RH11-B Engineering Drawings (Schematic), Rev J, 1978</a></li>
  <li><a href="http://www.bitsavers.org/pdf/dec/unibus/RH11-AB_Engineering_Drawings_Apr78.pdf">RH11-A, RH11-B Engineering Drawings (Schematic), Rev K, 1978</a></li>
  <li><a href="http://www.bitsavers.org/pdf/dec/unibus/RH11-AB_OptionDescr.pdf">RH11-A, RH11-B Option Description, Rev B, 1979</a></li>
  <li><a href="http://www.bitsavers.org/pdf/dec/unibus/RH11_Peripheral_Controller_Course.pdf">RH11 Peripheral Controller Course Documents, 1979</a></li>
  <li><a href="https://manx-docs.org/collections/antonio/arc-db/EY-D3024-WB-001.pdf">RH11/RH70 Massbus Controllers - A Self-Paced Course, 1979</a></li>
</ul>

The RH11 FPGA implementation is fully parameterized and may be configured as
follows:

<div>
  <div align="center">
    <table border="1">
      <thead>
        <col width="100">
        <col width="100">
        <col width="100">
        <col width="100">
        <col width="100">
        <col width="250">
        <tr>
          <td colspan="6"><p align="center"><b>RH11 Configuration</b></p></td>
        </tr>
        <tr>
          <td><p align="center"><b>Device</b></p></td>
          <td><p align="center"><b>UBA</b></p></td>
          <td><p align="center"><b>Interrupt</b></p></td>
          <td><p align="center"><b>Interrupt<br>Vector</b></p></td>
          <td><p align="center"><b>Base<br>Address</b></p></td>
          <td><p align="center"><b>Use</b></p></td>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td><p align="center">RH11 #1</p></td>
          <td><p align="center">UBA1</p></td>
          <td><p align="center">6</p></td>
          <td><p align="center">000254</p></td>
          <td><p align="center">776700</p></td>
          <td><p align="left">Disk Controller</p></td>
        </tr>
        <tr>
          <td><p align="center">RH11 #3</p></td>
          <td><p align="center">UBA3</p></td>
          <td><p align="center">6</p></td>
          <td><p align="center">000224</p></td>
          <td><p align="center">772440</p></td>
          <td><p align="left">Tape Controller</p></td>
        </tr>
      </tbody>
    </table>
  </div>
</div>

The Massbus Interface between the RH11 and the disk and tape devices is
implemented as a SystemVerilog 'interface' which encapsulates the
Massbus signals. This interface does support both disk drives and tape
drives.

## Register Set

The RH11 Massbus Controller exposes two different types of registers to the
programmer:

<ul>
  <li>Controller Registers that are located in the RH11 Massbus Controller that
    apply to all disk/tape drives, and
  </li>
  <li>Device Registers that are located inside the individual disk/tape drives
    and apply only to that device.
  </li>
</ul>

In a real KS10, the Controller Registers were part of the RH11 Controller and
the Device Registers were located in the disk drives or tape drives on the
device side of the Massbus cabling. This hierarchy is maintained in the KS10
FPGA although the Massbus cabling is more a logical concept than a physical
implementation.

The RH11 Massbus Controller maintains state and reports status that is
applicable to the entire Massbus system. For example the Controller RPCS2
register has 3 bits which select which of the 8 disk/tape devices is addressed
to receive commands or report status. That controller state includes the
following registers:

<div>
  <div align="center">
    <table border="1">
      <thead>
        <col width="100">
        <col width="100">
        <col width="100">
        <col width="450">
        <tr>
          <td colspan="4"><p align="center"><b>RH11 Controller Register Summary</b></p></td>
        </tr>
        <tr>
          <td><p align="center"><b>Unibus<br>Address</b></p></td>
          <td><p align="center"><b>Register<br>Name</b></p></td>
          <td><p align="center"><b>R/W</b></p></td>
          <td><p align="center"><b>Register Description</b></p></td>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td><p align="center"><br>776700<br>772440</p></td>
          <td>
            <p align="center">
              <a href="https://github.com/KS10FPGA/KS10FPGA/wiki/RH11-Massbus-Controller#rh11-control-and-status-1-rhcs1-register">RHCS1</a><br>
              <a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Disk-Controller-(RP)#rpxx-control-and-status-1-register-rpcs1">RPCS1</a><br>
              <a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Tape-Controller-(MT)#mt-control-and-status-1-register-mtcs1">MTCS1</a>
            </p>
          </td>
          <td><p align="center">R/W</p></td>
          <td>
            <p>Control and Status Register #1</p>
            <p>Portions of this register are in the RH11. Portions of this
              register are in the Massbus device and vary by device.
            </p>
          </td>
        </tr>
        <tr>
          <td><p align="center">776702<br>772442</p></td>
          <td>
            <p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/RH11-Massbus-Controller#rh11-word-count-rhwc-register">RHWC</a></p></td>
          <td><p align="center">R/W</p></td>
          <td><p align="left">Word Count Register</p></td>
        </tr>
        <tr>
          <td><p align="center">776704<br>772444</p></td>
          <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/RH11-Massbus-Controller#rh11-word-count-rhba-register">RHBA</a></p></td>
          <td><p align="center">R/W</p></td>
          <td><p align="left">Bus Address Register</p></td>
        </tr>
        <tr>
          <td><p align="center">776710<br>772450</p></td>
          <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/RH11-Massbus-Controller#rh11-control-and-status-2-rhcs2-register">RHCS2</a></p></td>
          <td><p align="center">R/W</p></td>
          <td><p align="left">Control and Status Register #2</p></td>
        </tr>
        <tr>
          <td><p align="center">776722<br>772462</p></td>
          <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/RH11-Massbus-Controller#rh11-data-buffer-rhdb-register">RHDB</a></p></td>
          <td><p align="center">R/W</p></td>
          <td><p align="left">Data Buffer Register</p></td>
        </tr>
      </tbody>
    </table>
  </div>
</div>

## Massbus Register Set

The Massbus register are mapped at various locations in the RH11 address space.
In implementation, a ROM maps IO Bus addresses (Unibus) to Massbus addresses.

The exact details of Massbus registers depend on the types of devices that are
attached to the Massbus - the RH11 just passes the Massbus registers  through
the RH11 interface. Note: RPxx disk drives are different that RMxx disk
drives; and tape drives are different than disk drives.

The Massbus Register addresses are summarized below.

<div>
  <div align="center">
    <table border="1">
      <thead>
        <col width="100">
        <col width="100">
        <col width="100">
        <col width="100">
        <col width="300">
        <tr>
          <td colspan="5"><p align="center"><b>Massbus Register Address Cross Reference</b></p></td>
        </tr>
        <tr>
          <td><p align="center"><b>Reg # (octal)</b></p></td>
          <td><p align="center"><b>RP Register Name</b></p></td>
          <td><p align="center"><b>RM Register Name</b></p></td>
          <td><p align="center"><b>TU Register Name</b></p></td>
          <td><p align="center"><b>Comment</b></p></td>
        </tr>
      </thead>
      <tr>
        <td><p align="center">0</p></td>
        <td><p align="center">RPCS1</p></td>
        <td><p align="center">RMCS1</p></td>
        <td><p align="center">MTCS1</p></td>
        <td><p>Compatible between RP, RM, and TU.</p></td>
      </tr>
      <tr>
        <td><p align="center">1</p></td>
        <td><p align="center">RPDS</td>
        <td><p align="center">RMDS</td>
        <td><p align="center">MTDS</p></td>
        <td><p>Compatible between RP, RM, and TU.</p></td>
      </tr>
      <tr>
        <td><p align="center">2</p></td>
        <td><p align="center">RPER1</p></td>
        <td><p align="center">RMER1</p></td>
        <td><p align="center">MTER</p></td>
        <td><p>Compatible between RP, RM, and TU.</p></td>
      </tr>
      <tr>
        <td><p align="center">3</p></td>
        <td><p align="center">RPMR</p></td>
        <td><p align="center">RMMR1</p></td>
        <td><p align="center">MTMR</p></td>
        <td><p>Compatible between RP, RM, and TU.</p></td>
      </tr>
      <tr>
        <td><p align="center">4</p></td>
        <td><p align="center">RPAS</p></td>
        <td><p align="center">RMAS</p></td>
        <td><p align="center">-</p></td>
        <td><p></p></td>
      </tr>
      <tr>
        <td><p align="center">5</p></td>
        <td><p align="center">RPDA</p></td>
        <td><p align="center">RMDA</p></td>
        <td><p align="center">MTFC</p></td>
        <td><p></p></td>
      </tr>
      <tr>
        <td><p align="center">6</p></td>
        <td><p align="center">RPDT</p></td>
        <td><p align="center">RMDT</p></td>
        <td><p align="center">MTDT</p></td>
        <td><p>Compatible between RP, RM, and TU.</p></td>
      </tr>
      <tr>
        <td><p align="center">7</p></td>
        <td><p align="center">RPLA</p></td>
        <td><p align="center">RMLA</p></td>
        <td><p align="center">MTCC</p></td>
        <td><p></p></td>
      </tr>
      <tr>
        <td><p align="center">10</p></td>
        <td><p align="center">RPSN</p></td>
        <td><p align="center">RMSN</p></td>
        <td><p align="center">MTSN</p></td>
        <td><p>Compatible between RP, RM, and TU.</p></td>
      </tr>
      <tr>
        <td><p align="center">11</p></td>
        <td><p align="center">RPOF</p></td>
        <td><p align="center">RMOF</p></td>
        <td><p align="center">MTTC</p></td>
        <td><p></p></td>
      </tr>
      <tr>
        <td><p align="center">12</p></td>
        <td><p align="center">RPDC</p></td>
        <td><p align="center">RMDC</p></td>
        <td><p align="center">-</p></td>
        <td><p></p></td>
      </tr>
      <tr>
        <td><p align="center">13</p></td>
        <td><p align="center">RPCC</p></td>
        <td><p align="center">RMHR</p></td>
        <td><p align="center">-</p></td>
        <td><p>RMHR is read-write whereas RPCC is read-only.</p></td>
       </tr>
      <tr>
        <td><p align="center">14</p></td>
        <td><p align="center">RPER2</p></td>
        <td><p align="center">RMMR2</p></td>
        <td><p align="center">-</p></td>
        <td>
          <p>RPER2 and RMER2 are compatible since neither is implemented.</p>
        </td>
      </tr>
      <tr>
        <td><p align="center">15</p></td>
        <td><p align="center">RPER3</p></td>
        <td><p align="center">RMER2</p></td>
        <td><p align="center">-</p></td>
        <td>
          <p>RPER3 and RMER2 are compatible since neither is implemented.
            The RMER2 is read-only but maybe nobody will notice.
          </p>
        </td>
      </tr>
      <tr>
        <td><p align="center">16</p></td>
        <td><p align="center">RPEC1</p></td>
        <td><p align="center">RMEC1</p></td>
        <td><p align="center">-</p></td>
        <td><p></p></td>
       </tr>
      <tr>
        <td><p align="center">17</p></td>
        <td><p align="center">RPEC2</p></td>
        <td><p align="center">RMEC2</p></td>
        <td><p align="center">-</p></td>
        <td><p></p></td>
      </tr>
    </table>
  </div>



### RH11 Control and Status #1 (RHCS1) Register

This register provides high level control and status of the disk/tape system.

This register may be accessed as a byte or a word.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/rh11/cs1.png"></p>
<p align="center">Control and Status #1 Register (RHCS1)</p>

<div>
  <div align="center">
    <table border="1">
      <thead>
        <col width="100">
        <col width="100">
        <col width="100">
        <col width="450">
        <tr>
          <td colspan="4">
            <p align="center"><b>RH11 Control and Status Register #1 (RHCS1) – IO Address 776700</b></p></td>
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
          <td><p align="center">SC</p></td>
          <td><p align="center">R</p></td>
          <td>
            <p>Special Conditions</p>
            <p>SC is asserted under the following conditions:
              <ol>
                <li>A Transfer Error (RHCS1[TRE]) occurs, or</li>
                <li>A Massbus Control Parity Error (RHCS1[CPE]) occurs, or</li>
                <li>An Attention signal from the drive (RPDS[ATA]) occurs.</li>
              </ol>
            <p>SC is combinatorially derived from those registers –
              clearing that register will clear SC. This will cause an
              interrupt if Ready (RHCS1[RDY]) is also asserted.
            </p>
            </p>
          </td>
        </tr>
        <tr>
          <td><p align="center">14</p></td>
          <td><p align="center">TRE</p></td>
          <td><p align="center">R/W</p></td>
          <td>
            <p>Transfer Error</p>
            <p>TRE is asserted when any of the following bits transition to
              asserted:
              <ol>
                <li>Data Late Error (RHCS2[DLT]), or</li>
                <li>Write Check Error (RHCS2[WCE]), or</li>
                <li>Unibus Parity Error (RHCS2[UPE]), or</li>
                <li>Non-Existent Drive (RHCS2[NED]), or</li>
                <li>Non-Existent Memory (RHCS2[NEM]), or</li>
                <li>Program Error (RHCS2[PGE]), or</li>
                <li>Missed Transfer Error (RHCS2[MXF]), or</li>
                <li>Massbus Data Parity Error (RHCS2[DPE]), or</li>
                <li>The addressed Composite Error (RPDS[ERR]).</li>
              </ol>
            </p>
            <p>TRE is negated by:
              <ol>
                <li>Writing a '0' to TRE, or</li>
                <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'),
                  or
                </li>
                <li>Asserting <em>Controller Clear</em> (RHCS2[CLR] = '1'),
                  or
                </li>
                <li>Asserting <em>Error Clear</em>.</li>
              </ol>
              <p>Note: These transitions are not detected independently.
                The big “OR” comes before the edge detection – not after.
              </p>
            </p>
          </td>
        </tr>
        <tr>
          <td><p align="center">13</p></td>
          <td><p align="center">CPE</p></td>
          <td><p align="center">R</p></td>
          <td>
            <p>Controller Bus Parity Error</p>
            <p>A CPE is created by a Massbus device that is sending incorrect
              parity on the Massbus Control Bus to the RH11.
            </p>
            <p>The KS10 FPGA does not implement parity on Massbus, so the
              Massbus devices simply force parity errors.
            </p>
            <p>CPE is asserted by:
              <ol>
                <li>Reading a Massbus register on a RM-type Disk Drive when
                  with any of the Invert Parity Check bits asserted
                  (RMCS3[IPCK] != 0).
                </li>
                <li>Reading a Massbus register in the TM02/TM03 Tape Controller
                  when the Maintenance Register is configured for even parity
                  ((MTMR[MM] = '1') and (MTMR[MOP] = 2)). This is tested by
                  DSTUA TST10.
                </li>
              </ol>
            </p>
            <p>CPE is negated by:
              <ol>
                <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'),
                  or
                </li>
                <li>Asserting <em>Controller Clear</em> (RHCS2[CLR] = '1')</li>
              </ol>
            </p>
            <p>Writes ignored.</p>
            <p>
              Apparently an RP-type Disk Drives cannot generate intentionally
              incorrect parity to test the RH11.
            </p>
        </tr>
        <tr>
          <td><p align="center">12</p></td>
          <td><p align="center">-</p></td>
          <td><p align="center">R</p></td>
          <td>
            <p>Reserved</p>
            <p>Writes ignored.</p>
            <p>Always read as zero.</p>
          </td
        </tr>
        <tr>
          <td><p align="center">11</p></td>
          <td><p align="center">DVA</p></td>
          <td><p align="center">R</p></td>
          <td>
            <p>Drive Available.</p>
            <p>See device.</p>
          </td
        </tr>
        <tr>
          <td><p align="center">10</p></td>
          <td><p align="center">PSEL</p></td>
          <td><p align="center">R/W</p></td>
          <td>
            <p>Port Select</p>
            <p>Not implemented.</p>
            <p>PSEL is asserted by writing to '1' to PSEL when ready
              (RHCS1[RDY] = '1').
            </p>
            <p>PSEL is negated when:
              <ol>
                <li>Writing '0' to PSEL when the device is ready
                 (RHCS1[RDY] = '1'), or
                </li>
                <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'),
                  or
                </li>
                <li>Asserting <em>Controller Clear</em> (RHCS2[CLR] = '1').</li>
              </ol>
            </p>
          </td
        </tr>
        <tr>
          <td><p align="center">9-8</p></td>
          <td><p align="center">A[17:16]</p></td>
          <td><p align="center">R/W</p></td>
          <td>
             <p>Address Extension Bits. See RHBA Register.</p>
             <p>A[17:16] may be modified by writing when ready (RHCS1[RDY]
               asserted).
             </p>
             <p>A[17:16] is incremented as part of the RHBA register.</p>
             <p>A[17:16] is negated when:
               <ol>
                 <li>Writing to '00' to A[17:16] when the device is ready
                   (RHCS1[RDY] = '1'), or
                 </li>
                 <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'),
                   or
                 </li>
                 <li>Asserting <em>Controller Clear</em> (RHCS2[CLR] = '1').</li>
               </ol>
             </p>
          </td
        </tr>
        <tr>
          <td><p align="center">7</p></td>
          <td><p align="center">RDY<br>(DONE)</p></td>
          <td><p align="center">R</p></td>
          <td>
            <p>Ready</p>
            <p>RDY is negated when a command starts execution.</p>
            <p>RDY is asserted when:
              <ol>
                <li>When the command has completed, or </li>
                <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'),
                  or
                </li>
                <li>Asserting <em>Controller Clear</em> (RHCS2[CLR] = '1').</li>
              </ol>
            </p>
          </td
        </tr>
        <tr>
          <td><p align="center">6</p></td>
          <td><p align="center">IE</p></td>
          <td><p align="center">R/W</p></td>
          <td>
            <p>Interrupt Enable</p>
            <p>IE is asserted by writing a '1' to IE.</p>
            <p>IE is negated by:
              <ol>
                <li>Writing '0' to IE, or </li>
                <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'),
                  or
                </li>
                <li>Asserting <em>Controller Clear</em> (RHCS2[CLR] = '1'),
                  or
                </li>
                <li>An Interrupt Acknowledge bus cycle.</li>
              </ol>
              <p>Note: Asserting RHCS1[RDY] and IE simultaneously causes an
                immediate interrupt.
              </p>
            </p>
          </td
        </tr>
        <tr>
          <td><p align="center">5-1</p></td>
          <td><p align="center">FUN</p></td>
          <td><p align="center">R/W</p></td>
          <td>
            <p>Function</p>
            <p>See device.</p>
          </td
        </tr>
        <tr>
          <td><p align="center">0</p></td>
          <td><p align="center">GO</p></td>
          <td><p align="center">R/W</p></td>
          <td>
            <p>GO</p>
            <p>See device.</p>
          </td
        </tr>
      </tbody>
    </table>
  </div>
</div>


### RH11 Word Count (RHWC) Register

The program loads the RPWC Register with the two-complement number of the words
to be read from or written to the disk/tape drive.

Each time a 36-bit word is transferred, the word count is incremented by two.

Disks always read and write full sectors. On writes, partial sectors are filled
with zero.

Tapes always transfer an even number of words.

This register may be accessed as a byte or a word.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/rh11/wc.png"></p>
<p align="center">RH11 Word Count Register (RHWC)</p>

<div>
  <div align="center">
    <table border="1">
      <thead>
        <col width="100">
        <col width="100">
        <col width="100">
        <col width="450">
        <tr>
          <td colspan="4"><p align="center"><b>RH11 Word Count Register (RHWC) – IO Address 776702</b></p></td>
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
          <td><p align="center">15-0</p></td>
          <td><p align="center">WC</p></td>
          <td><p align="center">R/W</p></td>
          <td>
            <p>Word Count</p>
            <p>WC is altered by writing and increments by two each time a
              36-bit word is read from or written to the disk/tape drive.
            </p>
            <p>When the disk/tape drive has completed reading or writing data,
              the register contents should be zero. There is no reset
              mechanism.
            </p>
          </td>
        </tr>
      </tbody>
    </table>
  </div>
</div>

### RH11 Bus Address (RHBA) Register

The Bus Address register contains the virtual address of the source memory
for writes or the virtual address of the destination memory for reads.

For forward operations, the program loads the starting address. Each time
a 36-bit word is transferred, the address is incremented by two.

For reverse operations, the program loads the ending address. Each time
a 36-bit word is transferred, the address is decremented by two.

This register may be accessed as a byte or a word.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/rh11/ba.png"></p>
<p align="center">RH11 Bus Address Register (RPBA)</p>

<div>
  <div align="center">
    <table border="1">
      <thead>
        <col width="100">
        <col width="100">
        <col width="100">
        <col width="450">
        <tr>
          <td colspan="4"><p align="center"><b>RH11 Bus Address Register (RHBA) – IO Address 776704</b></p></td>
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
          <td><p align="center">15-1</p></td>
          <td><p align="center">BA[15:1]</p></td>
          <td><p align="center">R/W</p></td>
          <td>
            <p>Bus Address. See also RHCS1[A17:A16].</p>
            <p>BA is altered by writing</p>
            <p>If Bus Address Increment Inhibit (RHCS2[BAI]) is negated:
              <ol>
                <li>BA[17:1] is incremented by two each time a 36-bit word
                  is transferred to or from the disk or tape drive during
                  a forward operation, or </li>
                <li> BA[17:1] is decremented by two each time a 36-bit word
                  is transferred to or from the disk or tape drive during
                  a reverse operation</li>
              </ol>
              otherwise; if Bus Address Increment Inhibit (RHCS2[BAI]) is
              asserted, BA[17:1] is not modified when transferring to or
              from the disk or tape drive.
            </p>
            <p>BA[17:1] is cleared by:
              <ol>
                <li>Writing the zero to BA[15:0], or</li>
                <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'),
                  or
                </li>
                <li>Asserting <em>Controller Clear</em> (RHCS2[CLR] = '1').</li>
              </ol>
            </p>
            <p>The disk controller and tape controller is hardwired to only
              transfer 36-bit words to/from memory. The address increment
              described above is consistent with the 36-bit transfer.
            </p>
            <p>Note: Only tape drives perform reverse operations. Don't
              attempt a reverse operation on a disk drive.
            </p>
          </td>
        </tr>
        <tr>
          <td><p align="center">0</p></td>
          <td><p align="center">BA[0]</p></td>
          <td><p align="center">R</p></td>
          <td>
            <p>Bus Address (Bit 0)</p>
            <p>Writes ignored.</p>
            <p>Always read as zero.</p>
            </p>
          </td>
        </tr>
      </tbody>
    </table>
  </div>
</div>


### RH11 Control and Status #2 (RHCS2) Register

This register indicates the status of the controller.

This register may be written as a byte or a word.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/rh11/cs2.png"></p>
<p align="center">RH11 Control and Status Register #2 (RHCS2)</p>

<div>
  <div align="center">
    <table border="1">
      <thead>
        <col width="100">
        <col width="100">
        <col width="100">
        <col width="450">
        <tr>
          <td colspan="4"><p align="center"><b>RH11 Control and Status Register #2 (RHCS2) – IO Address 776710</b></p></td>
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
          <td><p align="center">DLT</p></td>
          <td><p align="center">R</p></td>
          <td>
            <p>Device Late</p>
            <p>DLT is asserted under the following conditions:
              <ol>
                <li>Issuing a Read Command or Write Check Command with a full
                  SILO. This can be simulated by storing 66 words into the FIFO
                  via writes to the RHDB register, or
                </li>
                <li>
                  Issuing a Write Command with an empty SILO or by reading RHDB
                  with an empty FIFO.
                </li>
              </ol>
            <p>Otherwise the DLT is not implemented as far as disk/tape
              operation is concerned. Disk/tape data bypasses the SILO.
            </p>
            <p>DLT is negated by:
              <ol>
                <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'),
                  or
                </li>
                <li>Asserting <em>Controller Clear</em> (RHCS2[CLR] = '1'),
                  or
                </li>
                <li>Asserting <em>Error Clear</em>.</li>
              </ol>
            </p>
          </td>
        </tr>
        <tr>
          <td><p align="center">14</p></td>
          <td><p align="center">WCE</p></td>
          <td><p align="center">R</p></td>
          <td>
            <p>Write Check Error</p>
            <p>WCE is asserted by the Write Check Command when the data read
              from disk/tape does not match the data read from memory.
            </p>
            <p>WCE is negated by:
              <ol>
                 <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'),
                   or
                 </li>
                <li>Asserting <em>Controller Clear</em> (RHCS2[CLR] = '1'),
                  or
                </li>
                <li>Asserting <em>Error Clear</em>.</li>
              </ol>
              Note: The manual states that “The RMBA will contain the address
              plus two of the failing ''word in memory and the RMDB will
              contain the failing word from the disk.”. The RMDB operation
              is not implemented.
            </p>
          </td>
        </tr>
        <tr>
          <td><p align="center">13</p></td>
          <td><p align="center">UPE</p></td>
          <td><p align="center">R/W</p></td>
          <td>
            <p>Unibus Parity Error</p>
            <p>UPE is asserted by writing a '1' to UPE.</p>
            <p>UPE is negated by:
              <ol>
                <li>Writing a '0' to UPE, or</li>
                <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'),
                  or
                </li>
                <li>Asserting <em>Controller Clear</em> (RHCS2[CLR] = '1'),
                  or
                </li>
                <li>Asserting <em>Error Clear</em>.</li>
              </ol>
            </p>
          </td>
        </tr>
        <tr>
          <td><p align="center">12</p></td>
          <td><p align="center">NED</p></td>
          <td><p align="center">R</p></td>
          <td>
            <p>Non-existent Drive</p>
            <p>NED is asserted by reading or writing to a drive that is
              not present.
            </p>
            <p>NED is negated by:
              <ol>
                <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'),
                  or
                </li>
                <li>Asserting <em>Controller Clear</em> (RHCS2[CLR] = '1'),
                  or
                </li>
                <li>Asserting <em>Error Clear</em>.</li>
              </ol>
            </p>
          </td>
        </tr>
        <tr>
          <td><p align="center">11</p></td>
          <td><p align="center">NEM</p></td>
          <td><p align="center">R</p></td>
          <td>
            <p>Non-existent Memory</p>
            <p>NEM is asserted by reading or writing to memory that is
              not present.
            </p>
            <p>NEM is negated by:
              <ol>
                <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'),
                  or
                </li>
                <li>Asserting <em>Controller Clear</em> (RHCS2[CLR] = '1'),
                  or
                </li>
                <li>Asserting <em>Error Clear</em>.</li>
              </ol>
            </p>
          </td>
        </tr>
        <tr>
          <td><p align="center">10</p></td>
          <td><p align="center">PGE</p></td>
          <td><p align="center">R</p></td>
          <td>
            <p>Program Error</p>
            <p>PGE is asserted by attempting to execute a command when when
              the drive is not ready. I.e., asserting RHCS1[GO] with
              RHCS1[RDY] negated.
            </p>
            <p>PGE is negated by:
              <ol>
                <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'),
                  or
                </li>
                <li>Asserting <em>Controller Clear</em> (RHCS2[CLR] = '1'),
                  or
                </li>
                <li>Asserting Asserting <em>Error Clear</em>.</li>
              </ol>
            </p>
          </td>
        </tr>
        <tr>
          <td><p align="center">9</p></td>
          <td><p align="center">MXF</p></td>
          <td><p align="center">R/W</p></td>
          <td>
            <p>Missed Transfer</p>
            <p>Does nothing.</p>
            <p>MXF asserting by writing a '1' to MXF.</p>
            <p>MXF is negated by:
              <ol>
                <li>Writing a '0' to MXF, or</li>
                <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'),
                  or
                </li>
                <li>Asserting <em>Controller Clear</em> (RHCS2[CLR] = '1'),
                  or
                </li>
                <li>Asserting <em>Error Clear</em>.</li>
              </ol>
            </p>
          </td>
        </tr>
        <tr>
          <td><p align="center">8</p></td>
          <td><p align="center">DPE</p></td>
          <td><p align="center">R/W</p></td>
          <td>
            <p>Data Bus Parity Error</p>
            <p>DPE is asserted by a Massbus device that is sending incorrect
              parity on the data bus to the RH11.
            </p>
            <p>The KS10 FPGA does not implement parity on Massbus; but the
              Massbus devices do have a means to perform parity tests. In the
              KS10 FPGA, instead of this testing parity, this test mode simply
              forces parity errors.
            </p>
            <p>For example, DPE is asserted when a TM02/TM03 Maintenance
              Register is configured for even parity ((MTMR[MM] = 1) and
              (MTMR[MOP] = 2)) and a tape read operation is performed.
            </p>
            <p>DPE is negated by:</p>
            <ol>
              <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or
              </li>
              <li>Asserting <em>Controller Clear</em> (RHCS2[CLR] = '1')</li>
            </ol>
            <p>Writes ignored.</p>
            <p>This is tested by DSTUA TST165.</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">7</p></td>
          <td><p align="center">OR</p></td>
          <td><p align="center">R</p></td>
          <td>
            <p>Output Ready</p>
            <p>Writes ignored.</p>
            <p>OR is asserted when the data SILO is not empty.</p>
            <p>OR is negated when:
              <ol>
                <li>The Data SILO is empty, or</li>
                <li><em>IO Bridge Clear</em> is asserted (UBACSR[INI] = '1'),
                  or
                </li>
                <li><em>Controller Clear</em> is asserted (RHCS2[CLR] = '1'),
                  or
                </li>
                <li><em>Error Clear</em> is asserted.</li>
              </ol>
            </p>
          </td>
        </tr>
        <tr>
          <td><p align="center">6</p></td>
          <td><p align="center">IR</p></td>
          <td><p align="center">R</p></td>
          <td>
            <p>Input Ready</p>
            <p>Writes ignored.</p>
            <p>IR is asserted when the data SILO is not full.</p>
            <p>IR is negated when:
              <ol>
                <li>The Data SILO is full, or</li>
                <li><em>IO Bridge Clear</em> is asserted (UBACSR[INI] = '1'),
                  or
                </li>
                <li><em>Controller Clear</em> is asserted (RHCS2[CLR] = '1'),
                  or
                </li>
                <li><em>Error Clear</em> is asserted.</li>
              </ol>
            </p>
          </td>
        </tr>
        <tr>
          <td><p align="center">5</p></td>
          <td><p align="center">CLR</p></td>
          <td><p align="center">W</p></td>
          <td>
            <p>Controller Clear</p>
            <p>Always read as zero.</p>
            <p>Asserting CLR resets many of the controller registers.</p>
            <p>When disk drives are attached to the RH11, asserting CLR
              resets the selected RP/RM disk drive.
            </p>
            <p>When tape drives are attached to the RH11, asserting CLR
              resets the selected TM02/TM03 and resets the selected slave tape
              drive. It does <b>NOT</b> reset any unselected slave
              tape drives.
            </p>
          </td>
        </tr>
        <tr>
          <td><p align="center">4</p></td>
          <td><p align="center">PAT</p></td>
          <td><p align="center">R/W</p></td>
          <td>
            <p>Parity Test</p>
            <p>PAT is asserted to a Massbus device to verify that the Massbus
              device can detect parity errors.
            </p>
            <p>The KS10 FPGA does not implement parity on Massbus; but
              asserting this signal wil force a parity error to be detected.
            </p>
            <p>For example, asserting PAT and performing a write to a Massbus
              register will cause MTER[CPAR] or RPER1[CPAR] depending on the
              Massbus device.
            </p>
            <p>PAT is asserted by writing a '1' to PAT.</p>
            <p>PAT is negated by:
              <ol>
                <li>Writing a '0' to PAT, or</li>
                <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'),
                  or
                </li>
                <li>Asserting <em>Controller Clear</em> (RHCS2[CLR] = '1'),
                  or
                </li>
                <li>Asserting <em>Error Clear</em>.</li>
              </ol>
              <p>Control bus parity testing on a TM02/TM03 is performed by
                DSTUA TST6.
              </p>
            </p>
          </td>
        </tr>
        <tr>
          <td><p align="center">3</p></td>
          <td><p align="center">BAI</p></td>
          <td><p align="center">R/W</p></td>
          <td>
            <p>Bus Address Increment Inhibit</p>
            <p>When BAI is asserted, the Bus Address is not incremented or
              decremented when words are transferred to/from the disk/tape.
            </p>
            <p>BAI is asserted by writing a '1' to BAI when the drive is ready
              (RHCS1[RDY] = '1').
            </p>
            <p>BAI is negated by:
              <ol>
                <li>Writing a '0' to BAI when the drive is ready
                  (RHCS1[RDY] = '1'), or
                </li>
                <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'),
                  or
                </li>
                <li>Asserting <em>Controller Clear</em> (RHCS2[CLR] = '1'),
                  or
                </li>
                <li>Asserting <em>Error Clear</em>.</li>
              </ol>
            </p>
          </td>
        </tr>
        <tr>
          <td><p align="center">2-0</p></td>
          <td><p align="center">UNIT</p></td>
          <td><p align="center">R/W</p></td>
          <td>
            <p>Unit Select</p>
            <p>UNIT selects the active disk drive or active tape controller.</p>
            <p>UNIT is altered by writing to UNIT.</p>
            <p>UNIT is negated when:
              <ol>
                <li>Writing a '0' to UNIT, or</li>
                <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'),
                  or
                </li>
                <li>Asserting <em>Controller Clear</em> (RHCS2[CLR] = '1'),
                  or</li>
                <li>Asserting <em>Error Clear</em>.</li>
              </ol>
            </p>
          </td>
        </tr>
      </tbody>
    </table>
  </div>
</div>

### RH11 Data Buffer (RHDB) Register

The RHDB register interfaces to the data SILO for read and write operations.
The disk/tape unit as implemented does not use the data SILO – disk/tape data
flows directly between memory and the SD Card; however, the data SILO operation
is tested as part of the DSRPA diagnostic program. Therefore the RHDB register
and data SILO is implemented as required by that diagnostic. Data can be
written to the SILO and read back from the SILO but has no other effect on the
disk/tape operation.

The Input Ready flag of the Control and Status #2 (RHCS2[IR]) is asserted when
the data SILO is not full. The 66th write to the data SILO after reset should
cause the SILO to indicate that the data SILO is full.

The Output Ready flag of the Control and Status #2 (RHCS2[OR]) is asserted when
the data SILO is not empty. RHDB is a SILO input/output so I don’t see how it
could be byte addressable.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/rh11/db.png"></p>
<p align="center">RH11 Data Buffer Register (RPDB)</p>

<div>
  <div align="center">
    <table border="1">
      <thead>
        <col width="100">
        <col width="100">
        <col width="100">
        <col width="450">
        <tr>
          <td colspan="4"><p align="center"><b>RH11 Data Buffer Register (RHDB) – IO Address 776722</b></p></td>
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
          <td><p align="center">15-0</p></td>
          <td><p align="center">DB[15:0]</p></td>
          <td><p align="center">R/W</p></td>
          <td>
            <p>Data Buffer</p>
            <p>The DB register is only implemented as required to pass certain
              diagnostic tests. Normally disk/tape data would pass through the
              DB SILO, but in this implementation, the DB SILO is only for
              diagnostics.
            </p>
            <p>DB is a read/write register that interfaces to the data SILO.</p>
            <p>Data written to the DB register is pushed into the SILO.</p>
            <p>Data read from the DB register is popped from the SILO.</p>
            <p>The SILO is cleared by:
              <ol>
                <li>Writing a '1' to the Transfer Error bit (RHCS1[TRE] = '1'),
                  or
                </li>
                <li>Issuing a GO command (RHCS1[GO] = '1') with a valid
                  Function selected, or
                </li>
                <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'),
                  or
                </li>
                <li>Asserting <em>Controller Clear</em> (RHCS2[CLR] = '1').</li>
              </ol>
            </p>
          </td>
        </tr>
      </tbody>
    </table>
  </div>
</div>

## RH11 Interrupts

The RH11 Interrupt is a strange combination of edge-triggered and
level-triggered conditions. For a detailed description of the RH11
interrupt logic, see the paper entitled
<a href="http://bitsavers.trailing-edge.com/pdf/simh/pdp11interrupts.pdf">"PDP-11 Interrupts: Variations On A Theme"</a>
by Bob Supnik.

The <em>Interrupt Flip-Flop</em> is set under the following conditions:

<ol>
  <li>When controller transitions to Ready (RHCSR1[RDY] = '1') with Interrupt
    Enable asserted (RHCSR[IE] = '1'), or
  </li>
  <li>When the Control Register #1 (RHCS1) is written with both Interrupt
    Enable asserted (RHCS1[IE] = '1') and Data Ready asserted
    (RHCS1[RDY] = '1').
  </li>
</ol>

The <em>Interrupt Flip-Flop</em> is cleared by:
<ol>
  <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'),</li>
  <li>Asserting <em>Controller Clear</em> (RHCS2[CLR] = '1'), or </li>
  <li>Receiving and Interrupt Acknowledge bus cycle that addresses the
    RH11.
  </li>
</ol>

An <em>Interrupt Request</em> is generated under the following conditions:

<ol>
  <li>The <em>Interrupt Flip-Flop</em> is set per above, or</li>
  <li>Special Conditions (RHCSR1[SC]) and Ready (RHCS1[RDY]) are both set.</li>
</ol>

The <em>Interrupt Request</em> is negated when the KS10 CPU acknowledges the
interrupt.

## Status

The RH11 Massbus Controller and RP06 Disk array appears to be working. I built
an RP06 Reliability Exerciser and Diagnostic Pack (RED Pack) from the
<a href="http://pdp-10.trailing-edge.com/tapes/red405a2.tap.bz2">tape image</a>
in SIMH and copied the disk image to the Secure Digital (SDHC) Card. To my
complete surprise, I can actually navigate around the Tops-20 RP06 Red Pack
disk and successfully execute many of the tests successfully. The RED Pack was
used to "demonstrate to the customer, the forty-eight hour Hardware Reliability
portion of System Acceptance" - so it is a very useful hardware debugging aid.
A transcript from the TTY has been captured in the document entitled
<a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Exploring-the-REDPACK">"Exploring the REDPACK"</a>.

The diagnostic status of the RH11 and RP06 is summarized below:

<pre>
                           DIAGNOSTIC                            Result
---------------------------------------------------------------- ------
DSRPAC0 DECSYSTEM 2020 KS10/RH11 - RP06 BASIC DEVICE DIAGNOSTIC  <a href="https://github.com/KS10FPGA/KS10FPGA/issues/8"><span style="color: #00b050">*Pass</span></a>
DSRMB   DECSYSTEM 2020 RH11 - RM03/RP06 - RELIABILITY DIAGNOSTIC <span style="color: #ff0000">????</span>
</pre>

\* This includes expected failures because the RP06 Diagnostic Mode is not
implemented. The RP06 Diagnostic Mode is only used by the diagnostic program
and is not required for any of the Monitor programs.
See <a href="https://github.com/KS10FPGA/KS10FPGA/issues/8">DSRPA DECSYSTEM 2020 RP06-RH11 Basic Drive Diagnostic Failure (Issue #8)</a>

