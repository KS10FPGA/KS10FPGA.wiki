<!--
Copyright 2023 Rob Doyle
SPDX-License-Identifier: GPL-2.0
-->

<h1>RH: Massbus Controller</h1>

<p>In-essence, the RH11 is a Unibus to Massbus bus bridge.</p>

<p>
  The KS10 FPGA includes one or two RH11 Massbus Controllers - depending
  on how the KS10 FPGA is configured. In the KS10 system, one RH11 is
  attached to the UBA1 Unibus Bridge and provides a Massbus interface
  to up 8 Disk Drives.
  An optional second RH11 is attached to UBA3 and provides a Massbus
  interface to control up to 8 Tape Controllers (or Tape Formatters).
</p>

<p>
  There were several variants of the RH11; most of them were intended
  for use in PDP-11 systems.
  Of these variants, the RH11-C was created for use in the KS10 and uses
  the M9724-YA card which adds a Unibus "Bus Hog" mode (enabled by a jumper)
  that greatly improves the performance of Disk Drives.
  In "Bus Hog" mode, the RH11-C can do unarbitrated Unibus block transfers.
  Normally, the RH11-C that interfaces with the Disk Drives is configured
  for "Bus Hog" mode while the RH11-C that is controlling the Tape Drives
  is not configured for "Bus Hog" mode.
  Note: when the RH11-C is configured in "Bus Hog" mode, the RH11-C can
  be the only peripheral device attached to that Unibus since the DMA
  (or as DEC call it: "NPR") operations are unarbitrated.

<p>
  The KS10 FPGA always arbitrates IO Bus accesses; therefore this
  "Bus Hog" mode is not implemented.
</p>

<p>
  Lastly, the KS10 FPGA "Massbus" implementation looks nothing like
  the DEC "Massbus".
  The KS10 FPGA implementation is a 36-bit wide synchronous bus that
  is similar to the KS10 Backplane Bus and the KS10 FPGA IO Bus
  implementation.
</p>

<p>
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
</p>

<p>
  The RH11 FPGA implementation is fully parameterized and may be
  configured as follows:
</p>

<table border="1" align="center">
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="250">
    <tr>
      <td colspan="6" align="center"><b>RH: Configuration</b></td>
    </tr>
    <tr>
      <th>Device</th>
      <th>UBA</th>
      <th>Interrupt</th>
      <th>Interrupt Vector</th>
      <th>Base Address</th>
      <th>Use</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>RH11 #1</td>
      <td>UBA1</td>
      <td>6</td>
      <td>000254</td>
      <td>776700</td>
      <td align="left">Disk Controller</td>
    </tr>
    <tr align="center">
      <td>RH11 #3</td>
      <td>UBA3</td>
      <td>6</td>
      <td>000224</td>
      <td>772440</td>
      <td align="left">Tape Controller</td>
    </tr>
    <tr align="center">
      <td>RH11 #4</td>
      <td>UBA4</td>
      <td>6</td>
      <td>000510</td>
      <td>4770000</td>
      <td align="left">UBA Monitors</td>
    </tr>
  </tbody>
</table>

<p>
  The Massbus Interface between the RH11 and the disk and tape devices
  is implemented as a SystemVerilog 'interface' which encapsulates the
  Massbus signals.
  This interface does support both disk drives and tape drives.
</p>

<h2>RH: Register Set Summary</h2>

<p>
  The RH11 Massbus Controller exposes two different types of registers
  to the programmer:
  <ul>
    <li>Controller Registers that are located in the RH11 Massbus
      Controller that apply to all disk/tape drives, and
    </li>
    <li>Device Registers that are located inside the individual
      disk/tape drives and apply only to that device.
    </li>
  </ul>
</p>

<p>
  In a real KS10, the Controller Registers were part of the RH11
  Controller and the Device Registers were located in the disk drives
  or tape drives on the device side of the Massbus cabling.
  This hierarchy is maintained in the KS10 FPGA although the Massbus
  cabling is more a logical concept than a physical implementation.
</p>

<p>
  The RH11 Massbus Controller maintains state and reports status
  that is applicable to the entire Massbus system. For example the
  Controller RPCS2 register has 3 bits which select which of the 8
  disk/tape devices is addressed to receive commands or report status.
  That controller state includes the following registers:
</p>

<table border="1" align="center">
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="450">
    <tr>
      <td colspan="4" align="center"><b>RH: Device Registers</b></td>
    </tr>
    <tr>
      <th>Unibus<br>Address</th>
      <th>Register<br>Name</th>
      <th>R/W</th>
      <th>Register Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td><br>776700<br>772440</br></td>
      <td>
        <a href="RH11-Massbus-Controller#rh11-control-and-status-1-rhcs1-register">RHCS1</a><br>
        <a href="Massbus-Disk-Controller-(RP)#rpxx-control-and-status-1-register-rpcs1">RPCS1</a><br>
        <a href="Massbus-Tape-Controller-(MT)#mt-control-and-status-1-register-mtcs1">MTCS1</a>
      </td>
      <td>R/W</td>
      <td align="left">
        <p>Control and Status Register #1</p>
        <p>Portions of this register are in the RH11. Portions of this
          register are in the Massbus device and vary by device.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>776702<br>772442</td>
      <td>
        <a href="RH11-Massbus-Controller#rh11-word-count-rhwc-register">RHWC</a>
      </td>
      <td>R/W</td>
      <td><p align="left">Word Count Register</td>
    </tr>
    <tr align="center">
      <td>776704<br>772444</td>
      <td><a href="RH11-Massbus-Controller#rh11-word-count-rhba-register">RHBA</a></td>
      <td>R/W</td>
      <td align="left">Bus Address Register</td>
    </tr>
    <tr align="center">
      <td>776710<br>772450</td>
      <td><a href="RH11-Massbus-Controller#rh11-control-and-status-2-rhcs2-register">RHCS2</a></td>
      <td>R/W</td>
      <td align="left">Control and Status Register #2</td>
    </tr>
    <tr align="center">
      <td>776722<br>772462</td>
      <td><a href="RH11-Massbus-Controller#rh11-data-buffer-rhdb-register">RHDB</a></td>
      <td>R/W</td>
      <td align="left">Data Buffer Register</td>
    </tr>
  </tbody>
</table>

<h2>RH: Massbus Register Set</h2>

<p>
  The Massbus register are mapped at various locations in the RH11
  address space.
  In implementation, a ROM maps IO Bus addresses (Unibus) to Massbus
  addresses.
</p>

<p>
  The exact details of Massbus registers depend on the types of devices
  that are attached to the Massbus - the RH11 just passes the Massbus
  registers  through the RH11 interface.
  Note: RPxx disk drives are different that RMxx disk drives;
  and tape drives are different than disk drives.
</p>

<p>The Massbus Register addresses are summarized below:</p>

<table border="1" align="center">
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="300">
    <tr>
      <td colspan="5" align="center"><b>RH: Massbus Register Address Cross Reference</b></td>
    </tr>
    <tr>
      <th>Reg # (octal)</th>
      <th>RP Register Name</th>
      <th>RM Register Name</th>
      <th>TU Register Name</th>
      <th>Comment</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>0</td>
      <td>RPCS1</td>
      <td>RMCS1</td>
      <td>MTCS1</td>
      <td align="left">Compatible between RP, RM, and TU.</td>
    </tr>
    <tr align="center">
      <td>1</td>
      <td>RPDS</td>
      <td>RMDS</td>
      <td>MTDS</td>
      <td align="left">Compatible between RP, RM, and TU.</td>
    </tr>
    <tr align="center">
      <td>2</td>
      <td>RPER1</td>
      <td>RMER1</td>
      <td>MTER</td>
      <td align="left">Compatible between RP, RM, and TU.</td>
    </tr>
    <tr align="center">
      <td>3</td>
      <td>RPMR</td>
      <td>RMMR1</td>
      <td>MTMR</td>
      <td align="left">Compatible between RP, RM, and TU.</td>
    </tr>
    <tr align="center">
      <td>4</td>
      <td>RPAS</td>
      <td>RMAS</td>
      <td>-</td>
      <td align="left"></td>
    </tr>
    <tr align="center">
      <td>5</td>
      <td>RPDA</td>
      <td>RMDA</td>
      <td>MTFC</td>
      <td align="left"></td>
    </tr>
    <tr align="center">
      <td>6</td>
      <td>RPDT</td>
      <td>RMDT</td>
      <td>MTDT</td>
      <td align="left">Compatible between RP, RM, and TU.</td>
    </tr>
    <tr align="center">
      <td>7</td>
      <td>RPLA</td>
      <td>RMLA</td>
      <td>MTCC</td>
      <td align="left"></td>
    </tr>
    <tr align="center">
      <td>10</td>
      <td>RPSN</td>
      <td>RMSN</td>
      <td>MTSN</td>
      <td align="left">Compatible between RP, RM, and TU.</td>
    </tr>
    <tr align="center">
      <td>11</td>
      <td>RPOF</td>
      <td>RMOF</td>
      <td>MTTC</td>
      <td align="left"></td>
    </tr>
    <tr align="center">
      <td>12</td>
      <td>RPDC</td>
      <td>RMDC</td>
      <td>-</td>
      <td align="left"></td>
    </tr>
    <tr align="center">
      <td>13</td>
      <td>RPCC</td>
      <td>RMHR</td>
      <td>-</td>
      <td align="left">RMHR is read-write whereas RPCC is read-only.</td>
    </tr>
    <tr align="center">
      <td>14</td>
      <td>RPER2</td>
      <td>RMMR2</td>
      <td>-</td>
      <td align="left">RPER2 and RMER2 are compatible since neither is
        implemented.
      </td>
    </tr>
    <tr align="center">
      <td>15</td>
      <td>RPER3</td>
      <td>RMER2</td>
      <td>-</td>
      <td align="left">
        RPER3 and RMER2 are compatible since neither is implemented.
        The RMER2 is read-only but maybe nobody will notice.
      </td>
    </tr>
    <tr align="center">
      <td>16</td>
      <td>RPEC1</td>
      <td>RMEC1</td>
      <td>-</td>
      <td align="left"></td>
    </tr>
    <tr align="center">
      <td>17</td>
      <td>RPEC2</td>
      <td>RMEC2</td>
      <td>-</td>
      <td align="left"></td>
    </tr>
  </tbody>
</table>

<h3>RH: Control and Status #1 (RHCS1) Register</h3>

<p>
  This register provides high level control and status of the disk/tape
  system.
</p>

<p>This register may be accessed as a byte or a word.</p>

<p align="center">
  <img src="images/rh11/cs1.png"><br>
  <b>RH: Control and Status #1 Register (RHCS1)</b>
</p>

<table border="1" align="center">
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="450">
    <tr>
      <td colspan="4" align="center"><b>RH: Control and Status Register #1 (RHCS1) – IO Address 776700/772440</b></td>
    </tr>
    <tr>
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>15</td>
      <td>SC</td>
      <td>R</td>
      <td align="left">
        <p>Special Conditions</p>
        <p>SC is asserted under the following conditions:
          <ol>
            <li>A Transfer Error (RHCS1[TRE]) occurs, or</li>
            <li>A Massbus Control Parity Error (RHCS1[CPE]) occurs, or</li>
            <li>An Attention signal from the drive (RPDS[ATA]) occurs.</li>
          </ol>
        </p>
        <p>SC is combinatorially derived from those registers –
          clearing that register will clear SC. This will cause an
          interrupt if Ready (RHCS1[RDY]) is also asserted.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>14</td>
      <td>TRE</td>
      <td>R/W</td>
      <td align="left">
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
        </p>
        <p>Note: These transitions are not detected independently.
          The big “OR” comes before the edge detection – not after.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>13</td>
      <td>CPE</td>
      <td>R</td>
      <td align="left">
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
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or </li>
            <li>Asserting <em>Controller Clear</em> (RHCS2[CLR] = '1')</li>
          </ol>
        </p>
        <p>Writes ignored.</p>
        <p>
          Apparently an RP-type Disk Drives cannot generate intentionally
          incorrect parity to test the RH11.
        </p>
    </tr>
    <tr align="center">
      <td>12</td>
      <td>-</td>
      <td>R</td>
      <td align="left">
        <p>Reserved</p>
        <p>Writes ignored.</p>
        <p>Always read as zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>11</td>
      <td>DVA</td>
      <td>R</td>
      <td align="left">
        <p>Drive Available.</p>
        <p>See device.</p>
      </td>
    </tr>
    <tr align="center">
      <td>10</td>
      <td>PSEL</td>
      <td>R/W</td>
      <td align="left">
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
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or</li>
            <li>Asserting <em>Controller Clear</em> (RHCS2[CLR] = '1').</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>9-8</td>
      <td>A[17:16]</td>
      <td>R/W</td>
      <td align="left">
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
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or</li>
            <li>Asserting <em>Controller Clear</em> (RHCS2[CLR] = '1').</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>7</td>
      <td>RDY<br>(DONE)</td>
      <td>R</td>
      <td align="left">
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
      </td>
    </tr>
    <tr align="center">
      <td>6</td>
      <td>IE</td>
      <td>R/W</td>
      <td align="left">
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
      </td>
    </tr>
    <tr align="center">
      <td>5-1</td>
      <td>FUN</td>
      <td>R/W</td>
      <td align="left">
        <p>Function</p>
        <p>See device.</p>
      </td>
    </tr>
    <tr align="center">
      <td>0</td>
      <td>GO</td>
      <td>R/W</td>
      <td align="left">
        <p>GO</p>
        <p>See device.</p>
      </td>
    </tr>
  </tbody>
</table>

<h3>RH: Word Count (RHWC) Register</h3>

<p>
  The program loads the RPWC Register with the two-complement number
  of the words to be read from or written to the disk/tape drive.
</p>

<p>
  Each time a 36-bit word is transferred, the word count is incremented
  by two.
</p>

<p>
  Disks always read and write full sectors. On writes, partial sectors
  are filled with zero.
</p>

<p>Tapes always transfer an even number of words.</p>

<p>This register may be accessed as a byte or a word.</p>

<p align="center">
  <img src="images/rh11/wc.png"><br>
  <b>RH: Word Count Register (RHWC)</b>
</p>

<table border="1" align="center">
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="450">
    <tr>
      <td colspan="4" align="center"><b>RH: Word Count Register (RHWC) – IO Address 776702/772442</b></td>
    </tr>
    <tr>
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>15-0</td>
      <td>WC</td>
      <td>R/W</td>
      <td align="left">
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

<h3>RH: Bus Address (RHBA) Register</h3>

<p>
  The Bus Address register contains the virtual address of the source memory
  for writes or the virtual address of the destination memory for reads.
</p>

<p>
  For forward operations, the program loads the starting address. Each time
  a 36-bit word is transferred, the address is incremented by two.
</p>

<p>
  For reverse operations, the program loads the ending address. Each time
  a 36-bit word is transferred, the address is decremented by two.
</p>

<p>This register may be accessed as a byte or a word.</p>

<p align="center">
  <img src="images/rh11/ba.png"><br>
  <b>RH: Bus Address Register (RPBA)</b>
</p>

<table border="1" align="center">
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="450">
    <tr>
      <td colspan="4" align="center"><b>RH: Bus Address Register (RHBA) – IO Address 776704/772444</b></td>
    </tr>
    <tr>
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>15-1</td>
      <td>BA[15:1]</td>
      <td>R/W</td>
      <td align="left">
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
    <tr align="center">
      <td>0</td>
      <td>BA[0]</td>
      <td>R</td>
      <td align="left">
        <p>Bus Address (Bit 0)</p>
        <p>Writes ignored.</p>
        <p>Always read as zero.</p>
      </td>
    </tr>
  </tbody>
</table>

<h3>RH: Control and Status #2 (RHCS2) Register</h3>

<p>This register indicates the status of the controller.</p>

<p>This register may be written as a byte or a word.</p>

<p align="center">
  <img src="images/rh11/cs2.png"><br>
  <b>RH: Control and Status Register #2 (RHCS2)</b>
</p>

<table border="1" align="center">
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="450">
    <tr>
      <td colspan="4" align="center"><b>RH: Control and Status Register #2 (RHCS2) – IO Address 776710/772450</b></td>
    </tr>
    <tr>
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>15</td>
      <td>DLT</td>
      <td>R</td>
      <td align="left">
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
    <tr align="center">
      <td>14</td>
      <td>WCE</td>
      <td>R</td>
      <td align="left">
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
    <tr align="center">
      <td>13</td>
      <td>UPE</td>
      <td>R/W</td>
      <td align="left">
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
    <tr align="center">
      <td>12</td>
      <td>NED</td>
      <td>R</td>
      <td align="left">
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
    <tr align="center">
      <td>11</td>
      <td>NEM</td>
      <td>R</td>
      <td align="left">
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
    <tr align="center">
      <td>10</td>
      <td>PGE</td>
      <td>R</td>
      <td align="left">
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
    <tr align="center">
      <td>9</td>
      <td>MXF</td>
      <td>R/W</td>
      <td align="left">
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
    <tr align="center">
      <td>8</td>
      <td>DPE</td>
      <td>R/W</td>
      <td align="left">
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
    <tr align="center">
      <td>7</td>
      <td>OR</td>
      <td>R</td>
      <td align="left">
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
    <tr align="center">
      <td>6</td>
      <td>IR</td>
      <td>R</td>
      <td align="left">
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
    <tr align="center">
      <td>5</td>
      <td>CLR</td>
      <td>W</td>
      <td align="left">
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
    <tr align="center">
      <td>4</td>
      <td>PAT</td>
      <td>R/W</td>
      <td align="left">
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
    <tr align="center">
      <td>3</td>
      <td>BAI</td>
      <td>R/W</td>
      <td align="left">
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
    <tr align="center">
      <td>2-0</td>
      <td>UNIT</td>
      <td>R/W</td>
      <td align="left">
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

<h3>RH: Data Buffer (RHDB) Register</h3>

<p>
  The RHDB register interfaces to the data SILO for read and write
  operations.
  The disk/tape unit as implemented does not use the data SILO –
  disk/tape data flows directly between memory and the SD Card;
  however, the data SILO operation is tested as part of the DSRPA
  diagnostic program.
  Therefore the RHDB register and data SILO is implemented as required
  by that diagnostic.
  Data can be written to the SILO and read back from the SILO but has
  no other effect on the disk/tape operation.
</p>

<p>
  The Input Ready flag of the Control and Status #2 (RHCS2[IR]) is
  asserted when the data SILO is not full.
  The 66th write to the data SILO after reset should cause the SILO to
  indicate that the data SILO is full.
</p>

<p>
  The Output Ready flag of the Control and Status #2 (RHCS2[OR])
  is asserted when the data SILO is not empty.
  RHDB is a SILO input/output so I don’t see how it could be byte
  addressable.
</p>

<p align="center">
  <img src="images/rh11/db.png"><br>
  <b>RH: Data Buffer Register (RPDB)</b>
</p>

<table border="1" align="center">
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="450">
    <tr>
      <td colspan="4" align="center"><b>RH: Data Buffer Register (RHDB) – IO Address 776722/772462</b></td>
    </tr>
    <tr>
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>15-0</td>
      <td>DB[15:0]</td>
      <td>R/W</td>
      <td align="left">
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

<h2>RH: Interrupts</h2>

<p>
  The RH11 Interrupt is a strange combination of edge-triggered and
  level-triggered conditions. For a detailed description of the RH11
  interrupt logic, see the paper entitled
  <a href="http://bitsavers.trailing-edge.com/pdf/simh/pdp11interrupts.pdf">
    "PDP-11 Interrupts: Variations On A Theme"
  </a>
  by Bob Supnik.
</p>

<p>
  The <em>Interrupt Flip-Flop</em> is set under the following conditions:
  <ol>
    <li>When controller transitions to Ready (RHCSR1[RDY] = '1') with
      Interrupt Enable asserted (RHCSR[IE] = '1'), or
    </li>
    <li>When the Control Register #1 (RHCS1) is written with both Interrupt
      Enable asserted (RHCS1[IE] = '1') and Data Ready asserted
      (RHCS1[RDY] = '1').
    </li>
  </ol>
</p>

<p>
  The <em>Interrupt Flip-Flop</em> is cleared by:
  <ol>
    <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'),</li>
    <li>Asserting <em>Controller Clear</em> (RHCS2[CLR] = '1'), or </li>
    <li>Receiving and Interrupt Acknowledge bus cycle that addresses the
      RH11.
    </li>
  </ol>
</p>

<p>
  An <em>Interrupt Request</em> is generated under the following conditions:
  <ol>
    <li>The <em>Interrupt Flip-Flop</em> is set per above, or</li>
    <li>Special Conditions (RHCSR1[SC]) and Ready (RHCS1[RDY]) are both
      set.
    </li>
  </ol>
</p>

<p>
  The <em>Interrupt Request</em> is negated when the KS10 CPU acknowledges
  the interrupt.
</p>

<h2>RH: Status</h2>

<p>
  The RH11 Massbus Controller and RP06 Disk array appears to be working.
  I built an RP06 Reliability Exerciser and Diagnostic Pack (RED Pack)
  from the
  <a href="http://pdp-10.trailing-edge.com/tapes/red405a2.tap.bz2">
    tape image
  </a>
  in SIMH and copied the disk image to the Secure Digital (SDHC) Card.
  To my complete surprise, I can actually navigate around the Tops-20
  RP06 Red Pack disk and successfully execute many of the tests
  successfully.
  The RED Pack was used to "demonstrate to the customer, the forty-eight
  hour Hardware Reliability portion of System Acceptance" - so it is a
  very useful hardware debugging aid.
  A transcript from the TTY has been captured in the document entitled
  <a href="Exploring-the-REDPACK">"Exploring the REDPACK"</a>.
</p>

<p>The diagnostic status of the RH11 and RP06 is summarized below:</p>

<pre>
                           DIAGNOSTIC                            Result
---------------------------------------------------------------- ------
DSRPAC0 DECSYSTEM 2020 KS10/RH11 - RP06 BASIC DEVICE DIAGNOSTIC  <a href="https://github.com/KS10FPGA/KS10FPGA/issues/8"><span style="color: #00b050">*Pass</span></a>
DSRMB   DECSYSTEM 2020 RH11 - RM03/RP06 - RELIABILITY DIAGNOSTIC <span style="color: #ff0000">????</span>
</pre>

<p>
  * This includes expected failures because the RP06 Diagnostic Mode is not
  implemented. The RP06 Diagnostic Mode is only used by the diagnostic program
  and is not required for any of the Monitor programs.
  See <a href="https://github.com/KS10FPGA/KS10FPGA/issues/8">
    DSRPA DECSYSTEM 2020 RP06-RH11 Basic Drive Diagnostic Failure (Issue #8)
  </a>
</p>
