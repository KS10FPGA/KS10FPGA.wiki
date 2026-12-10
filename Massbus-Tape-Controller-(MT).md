<!--
Copyright 2023 Rob Doyle
SPDX-License-Identifier: GPL-2.0
-->

<h1>MT: Massbus Tape Controller (MT)</h1>

<p>
  The Massbus Tape Controller is a tape system consisting of a TM03 Tape
  Controller/Formatter and one or more TU77 Tape Transports. A real
  TM03/TU77 system reads and writes tape data in the industry standard
  1600 BPI Phase Encoded (PE) or 800 BPI Non-Return-to-Zero Inverted
  (NRZI) mode. None of the tape controllers or transports supported by
  the KS10 supported 6250 BPI Group Code Recording (GCR) density.
</p>

<p>
  In this implementation, the tape system is similar to a client/server
  system where the FPGA-based tape controller (client) requests access
  to tape data (read and write) via a register interface.
  The Console Processor (server) reads and writes standard SIMH ".tap"
  files, translates the data between a stream of bytes on the tape and
  36-bit PDP-10 words (with some metadata on the side), and makes the
  data available to the FPGA-based tape controller.
  In this case, metadata refers to tape objects like beginning-of-tape (BOT),
  end-of-tape (EOT), Tape Marks (TMs).
</p>

<p>
  The SIMH ".tap" format doesn't really create a distinction between PE
  or NRZI tape formats. The tape controller implementation extends this
  abstraction in a way such that tapes are always appear to be read and
  written in the proper format.
</p>

<p>
  Once the files are stored using the Console Processor's Linux filesystem,
  the ".tap" files can be stored anywhere on my network.
</p>

<p>
  This SIMH Tape Format is documented at
  <a href="http://simh.trailing-edge.com/docs/simh_magtape.pdf">
    http://simh.trailing-edge.com/docs/simh_magtape.pdf
  </a>.
</p>

<p>
  The translation between bytes on the tape and 36-bit (or 32-bit) PDP-10
  data is documented in the
  <a href="http://bitsavers.org/pdf/dec/magtape/tm03/TM03_UsersGuide.pdf">
    TM03 Magnetic Tape Formatter Users Guide (EK-0TM03-UG-003)
  </a>.
</p>

<p>
  Although the DSTUA and DSTUB Magtape diagnostics support the TM02 Tape
  Controller/Formatter and other tape transports besides the TU77, only the
  TM03 and the TU77 are supported currently.
</p>

<p>
  I should probably mention that I have a pair of Kennedy 9400s that have
  the same "Pertec" interface as the TU77 - if I wanted the full experience
  watching of spinning tapes.
  Mercifully I don't have enough FPGA pins available on the DE-10 Nano to
  implement the Pertec interface without some kind of an IO expander
  because a Pertec interface requires a <em>LOT</em> of pins - a standard
  Pertec interface has two 50-pin connectors.
  It might be more interesting to think about designing a generic
  USB-to-Pertec adapter and just plugging <em>that</em> into KS10 FPGA
  system. It also could be used for other things.
</p>

<p>
  At 170 pounds each, this is not near the top of my list of things to
  think about.
</p>

<h2>Glossary</h2>

<p>
  This section describes some of the not-so-obvious features of magnetic tape
  storage.
</p>

<h3>Tape Mark</h3>

<p>
  A <em>Tape Mark</em> is a special pattern of magnetic flux changes on the 
  tape that is used to delimit <em>Tape Records</em>. This pattern is easily
  distinguishable from data and was designed to permit Tape Transport to
  detect the <em>Tape Marks</em> while traversing the tape in either direction
  at high speeds. This allows <em>Tape Records</em> to be located rapidly.
</p>

<p>
  As noted above, SIMH uses a special data pattern in the tape file to 
  indicate a tape mark.
</p>

<h3>Tape Record</h3>

<p>
  <em>Tape Records</em> are the fundamental units of data stored on tape.
  A file can be a record or a collection of records.
</p>

<h2>MT: Device Registers Summary</h2>

<p>
  Each of the individual tape drives maintains some of its own state.
  In this context, that device state includes everything that would
  normally be associated with the physical tape drive.
  That device state includes the following registers:
</p>

<table border="1" align="center">
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="300">
    <tr>
      <td colspan="5" align="center"><b>MT: Device Registers</b></td>
    </tr> 
    <tr>
      <th>Unibus Address</th>
      <th>Massbus Address<br>(octal)</th>
      <th>TU Register Name</th>
      <th>R/W</th>
      <th>Register Description</th>
    </tr>
  </thead>
  <tr align="center">
    <td>772440</td>
    <td>0</td>
    <td><a href="Massbus-Tape-Controller-(MT)#mt-control-and-status-1-register-mtcs1">MTCS1</a></td>
    <td>R/W</td>
    <td align="left">Control and Status Register #1</td>
  </tr>
  <tr align="center">
    <td>772442</td>
    <td>-</td>
    <td><a href="RH11-Massbus-Controller#rh11-word-count-rhwc-register">MTWC</a></td>
    <td>R/W</td>
    <td align="left">Word Count Register</td>
  </tr>
  <tr align="center">
    <td>772444</td>
    <td>-</td>
    <td><a href="RH11-Massbus-Controller#rh11-bus-address-rhba-register">MTBA</a></td>
    <td>R/W</td>
    <td align="left">Bus Address Register</td>
  </tr>
  <tr align="center">
    <td>772446</td>
    <td>5</td>
    <td><a href="Massbus-Tape-Controller-(MT)#mt-frame-count-register-mtfc">MTFC</a></td>
    <td>R/W</td>
    <td align="left">Frame Count Register</td>
  </tr>
  <tr align="center">
    <td>772450</td>
    <td>-</td>
    <td><a href="RH11-Massbus-Controller#rh11-control-and-status-2-rhcs2-register">MTCS2</a></td>
    <td>R</td>
    <td align="left">Control and Status Register #2</td>
  </tr>
  <tr align="center">
    <td>772452</td>
    <td>1</td>
    <td><a href="Massbus-Tape-Controller-(MT)#mt-drive-status-register-mtds">MTDS</a></td>
    <td>R</td>
    <td align="left">Drive Status Register</td>
  </tr>
  <tr align="center">
    <td>772454</td>
    <td>2</td>
    <td><a href="Massbus-Tape-Controller-(MT)#mt-error-register-mter">MTER</a></td>
    <td>R</td>
    <td align="left">Error Register</td>
  </tr>
  <tr align="center">
    <td>772456</td>
    <td>4</td>
    <td><a href="Massbus-Tape-Controller-(MT)#mt-attention-summary-register-mtas">MTAS</a></td>
    <td>R/W</td>
    <td align="left">Attention Summary Register</td>
  </tr>
  <tr align="center">
    <td>772460</td>
    <td>7</td>
    <td><a href="Massbus-Tape-Controller-(MT)#mt-character-check-register-mtcc">MTCC</a></td>
    <td>R</td>
    <td align="left">Check Character Register</td>
  </tr>
  <tr align="center">
    <td>772462</td>
    <td>-</td>
    <td><a href="RH11-Massbus-Controller#rh11-data-buffer-rhdb-register">MTDB</a></td>
    <td>R/W</td>
    <td align="left">Data Buffer Register</td>
  </tr>
  <tr align="center">
    <td>772464</td>
    <td>3</td>
    <td><a href="Massbus-Tape-Controller-(MT)#mt-maintenance-register-mtmr">MTMR</a></td>
    <td>R/W</td>
    <td align="left">Maintenance Register</td>
  </tr>
  <tr align="center">
    <td>772466</td>
    <td>6</td>
    <td><a href="Massbus-Tape-Controller-(MT)#mt-drive-type-register-mtdt">MTDT</a></td>
    <td>R</td>
    <td align="left">Drive Type Register</td>
  </tr>
  <tr align="center">
    <td>772470</td>
    <td>10</td>
    <td><a href="Massbus-Tape-Controller-(MT)#mt-serial-number-register-mtsn">MTSN</a></td>
    <td>R</td>
    <td align="left">Serial Number Register</td>
  </tr>
  <tr align="center">
    <td>772472</td>
    <td>11</td>
    <td><a href="Massbus-Tape-Controller-(MT)#mt-tape-control-register-mttc">MTTC</a></td>
    <td>R/W</td>
    <td align="left">Tape Control Register</td>
  </tr>
</table>

<h2>MT: Register Set</h2>

<h3>MT: Control and Status #1 Register (MTCS1)</h3>

<p>
  Some of the bits in the MTCS1 Register are implemented in the RH11
  Controller and some bits are implemented in the MT Device.
</p>

<p align="center">
  <img src="images/mt/cs1.png"><br>
  <b>MT: Control and Status Register #1 (MTCS1)</b>
</p>

<table border="1" align="center">
  <thead align="center">
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="300">
    <tr>
      <td colspan="5" align="center"><b>MT: Control and Status Register #1 (MTCS1) – IO Address 772440</b></td>
    </tr> 
    <tr>
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <th colspan="2">Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>15</td>
      <td>SC</td>
      <td>R</td>
      <td colspan="2" align="left">See RH11 controller.</td>
    </tr>
    <tr align="center">
      <td>14</td>
      <td>TRE</td>
      <td>R/W</td>
      <td colspan="2" align="left">See RH11 controller.</td>
    </tr>
    <tr align="center">
      <td>13</td>
      <td>CPE</td>
      <td>R</td>
      <td colspan="2" align="left">See RH11 controller.</td>
    </tr>
    <tr align="center">
      <td>12</td>
      <td>0</td>
      <td>R</td>
      <td colspan="2" align="left">See RH11 controller.</td>
    </tr>
    <tr align="center">
      <td>11</td>
      <td>DVA</td>
      <td>R</td>
      <td colspan="2" align="left">
        <p>Drive available</p>
        <p>Always read as '1'.<p>
      </td>
    </tr>
    <tr align="center">
      <td>10</td>
      <td>PSEL</td>
      <td>R/W</td>
      <td colspan="2" align="left">See RH11 controller.</td>
    </tr>
    <tr align="center">
      <td>9</td>
      <td>A17</td>
      <td>R/W</td>
      <td colspan="2" align="left">See RH11 controller.</td>
    </tr>
    <tr align="center">
      <td>8</td>
      <td>A16</td>
      <td>R/W</td>
      <td colspan="2" align="left">See RH11 controller.</td>
    </tr>
    <tr align="center">
      <td>7</td>
      <td>RDY</td>
      <td>R</td>
      <td colspan="2" align="left">See RH11 controller.</td>
    </tr>
    <tr align="center">
      <td>6</td>
      <td>IE</td>
      <td>R/W</td>
      <td colspan="2" align="left">See RH controller.</td>
    </tr>
    <tr align="center">
      <td rowspan="23">5-1</td>
      <td rowspan="23">FUN[4:0]</td>
      <td rowspan="23">R/W</td>
      <td colspan="2" align="left">
        <p>Controller Function</p>
        <p>See the section entitled
          <a href="Massbus-Tape-Controller-(MT)#functions">
            Simulator Functions
          </a> for a description of these functions.
        </p>
        <p>FUN is only modified by writing to this field.
        <p>FUN is <b>NOT</b> reset by:
          <ol>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1') or </li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1').</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td><b>Code<br>(octal)</b></td>
      <td><b>Description</b></td>
    </tr>
    <tr align="center">
      <td>00</td>
      <td align="left">No operation</td>
    </tr>
    <tr align="center">
      <td>01</td>
      <td align="left">Unload</td>
    </tr>
    <tr align="center">
      <td>02</td>
      <td align="left">Illegal function</td>
    </tr>
    <tr align="center">
      <td>03</td>
      <td align="left">Rewind</td>
    </tr>
    <tr align="center">
      <td>04</td>
      <td align="left">Drive Clear</td>
    </tr>
    <tr align="center">
      <td>05-07</td>
      <td align="left">Illegal function</td>
    </tr>
    <tr align="center">
      <td>010</td>
      <td align="left">Read-in Preset</td>
    </tr>
    <tr align="center">
      <td>011</td>
      <td align="left">Illegal function</td>
    </tr>
    <tr align="center">
      <td>012</td>
      <td align="left">Erase</td>
    </tr>
    <tr align="center">
      <td>013</td>
      <td align="left">Write Tape Mark</td>
    </tr>
    <tr align="center">
      <td>014</td>
      <td align="left">Space Forward</td>
    </tr>
    <tr align="center">
      <td>015</td>
      <td align="left">Space Reverse</td>
    </tr>
    <tr align="center">
      <td>016-023</td>
      <td align="left">Illegal function</td>
    </tr>
    <tr align="center">
      <td>024</td>
      <td align="left">Write check forward</td>
    </tr>
    <tr align="center">
      <td>025-026</td>
      <td align="left">Illegal function</td>
    </tr>
    <tr align="center">
      <td>027</td>
      <td align="left">Write check reverse</td>
    </tr>
    <tr align="center">
      <td>030</td>
      <td align="left">Write forward</td>
    </tr>
    <tr align="center">
      <td>031-033</td>
      <td align="left">Illegal function</td>
    </tr>
    <tr align="center">
      <td>034</td>
      <td align="left">Read forward</td>
    </tr>
    <tr align="center">
      <td>035-036</td>
      <td align="left">Illegal function</td>
    </tr>
    <tr align="center">
      <td>037</td>
      <td align="left">Read reverse</td>
    </tr>
    <tr align="center">
      <td>0</td>
      <td>GO</td>
      <td>R/W</td>
      <td colspan="2" align="left">
        <p>Execute function specified in FUN field.</p>
        <p>GO is asserted by writing a '1' with proper parity
          (Parity Test (MTCS2[PAT]) negated).
        </p>
        <p>GO is negated when the command completes. Technically on
          read-back, GO is Drive Ready (MTDS[DRY]) negated.
        </p>
        <p>GO is <b>NOT</b> reset by:
          <ol>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1') or </li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1').</li>
          </ol>
        </p>
        <p>As noted above, the unit will not execute a command with
          incorrect parity.
        </p>
      </td>
    </tr>
  </tbody>
</table>

<h3>MT: Frame Count Register (MTFC)</h3>

<p>The Frame Count Register counts tape events.</p>

<p>
  When writing to tapes, the Frame Count register is loaded with the
  two's complement of the number of frames to be written. When the Frame
  Count register overflows to zero, the write operation terminates.
</p>

<p>
  When reading or performing a write-check operation, the Frame Count
  need not be specified and is automatically reset to zero for those
  operation.
  When the read or write-check operation is complete, the Frame Count
  Register contains the number of frames read from tape.
</p>

<p>
  This register is located on the M8909 Board and is on Sheet MBI 8 of
  the schematic.
</p>

<p align="center">
  <img src="images/mt/fc.png"><br>
  <b>MT: Frame Register (MTFC)</b>
</p>

<table border="1" align="center">
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="450">
    <tr>
      <td colspan="4" align="center"><b>MT: Frame Count Register (MTFC) – IO Address 772446</b></td>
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
      <td>FC</td>
      <td>R/W</td>
      <td align="left">
        <p>Frame Count.</p>
        <p>The Frame Count Register operates as follows:
          <ol>
            <li>During a data transfer operation (read/write), this register
	      is incremented each time a tape character is transferred to or
	      from the tape.
            </li>
            <li>During a space operation, this register is incremented each
	      time a record is detected.
            </li>
          </ol>
        </p>
        <p>The contents of the Frame Count register may be read by the
          controller at any time; but the controller can only write into
          this register when the transport is not performing a space
          operation or data transfer operation (GO negated).
        </p>
        <p>Altered by writing.</p>
        <p>Cleared by TBD.</p>
      </td>
    </tr>
  </tbody>
</table>

<h3>MT: Drive Status Register (MTDS)</h3>

<p>This register reports the status of the tape drive.</p>

<p>
  This register is located on the M8933 Board and is on the schematic
  Sheet TCCM7.
</p>

<p align="center">
  <img src="images/mt/ds.png"><br>
  <b>MT: Drive Status Register (MTDS)</b>
</p>

<table border="1" align="center">
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="450">
    <tr>
      <td colspan="4" align="center"><b>MT: Drive Status Register (MTDS) – IO Address 772452</b></td>
    </tr> 
    <tr>
      <th>Bits(s)</th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>15</td>
      <td>ATA</td>
      <td>R</td>
      <td align="left">
        <p>Attention Active</p>
        <p>ATA is asserted by the Tape Control Unit (TCU) under the following
          conditions:
          <ol>
            <li>The selected transport is indicating that a Slave Status
	      Change has occurred (MTDS[SSC] = '1'), or
            </li>
            <li>The selected transport have become ready after a non-data
	      transfer operation, or
            </li>
            <li>At the completion of any command.</li>
          </ol>
        </p>
        <p>ATA is negated under the following conditions:
          <ol>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or</li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or</li>
            <li>Issuing a <em>Drive Clear</em> (MTCS2[FUN] = 4) command, or</li>
            <li>Writing a '1' to the bit associated with this drive in the
	      Attention Summary (MTAS) pseudo register, or
            </li>
            <li>Writing to MTCS1 under the following conditions:
	      <ol type="a">
                <li>Go-bit (MTCS1[GO]) asserted, and
                <li>No Parity Error (MTCS2[PAT] negated), and
                <li>No Composite Error (MTDS[ERR] negated)
	      </ol>
            </li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>14</td>
      <td>ERR</td>
      <td>R</td>
      <td align="left">
        <p>Composite Error</p>
        <p>ERR is asserted by the Tape Control Unit (TCU)if any bits in MTER
          are asserted. This bit is combinatorially derived from those
          registers – clearing that bit in that register will negate ERR.
        </p>
        <p>Because every bit in the Error Register (MTER) is reset by any of
          the following methods, the ERR bit is also negated by:
          <ol>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or </li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or </li>
            <li>Issuing a <em>Drive Clear</em> (MTCS2[FUN] = 4) command.</li>
          </ol>
        </p>
        <p>When ERR is asserted , the only command that is accepted is
          the <em>Drive Clear</em> (MTCS2[FUN] = 4) command.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>13</td>
      <td>PIP</td>
      <td>R</td>
      <td align="left">
        <p>Positioning in progress</p>
        <p>PIP is asserted by the Tape Control Unit (TCU) during a Space
          Operation and is asserted by the selected Tape Transport during
          a Rewind Operation.
        </p>
        <p>PIP is negated when the positioning command completes.</p>
      </td>
    </tr>
    <tr align="center">
      <td>12</td>
      <td>MOL</td>
      <td>R</td>
      <td align="left">
        <p>Media On-line</p>
        <p>MOL is asserted by the selected Tape Transport.</p>
        <p>MOL is asserted when the selected slave is loaded and is on-line;
          otherwise negated.
        </p>
        <p>MOL is <b>NOT</b> affected by:
          <ol>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'),</li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or</li>
            <li>Issuing a <em>Drive Clear</em> (MTCS2[FUN] = 4) command.</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>11</td>
      <td>WRL</td>
      <td>R</td>
      <td align="left">
        <p>Write Lock</p>
        <p>WRL is asserted by the selected Tape Transport.</p>
        <p>On a 'real' tape drive, this would be asserted when a reel of
          tape without a write enable ring is loaded on the selected slave.
          In the KS10 FPGA, this is controlled by the MT Console Control
          Register which allows the operator to write protect the tape
          drive.
        </p>
        <p>WRL is <b>NOT</b> affected by
          <ol>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'),</li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or</li>
            <li>Issuing a <em>Drive Clear</em> (MTCS2[FUN] = 4) command.</li>
          </ol>
        </p>
    </tr>
    <tr align="center">
      <td>10</td>
      <td>EOT</td>
      <td>R</td>
      <td align="left">
        <p>End of Tape</p>
        <p>EOT is asserted by the selected Tape Transport.</p>
        <p>EOT is asserted when the EOT marker is recognized during forward
          tape motion.
        </p>
        <p>EOT is negated when when any of the following occur:
          <ol>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'),</li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or</li>
            <li>Issuing a <em>Drive Clear</em> (MTCS2[FUN] = 4) command, or</li>
            <li>When a <em>Rewind</em> (MTCS2[FUN] = 3) command completes,
	      or
            </li>
            <li>The EOT marker is passed over during reverse tape motion.</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>9</td>
      <td>-</td>
      <td>R</td>
      <td align="left">
        <p>Reserved</p>
        <p>Writes ignored.</p>
        <p>Always read as '0'.</p>
      </td>
    </tr>
    <tr align="center">
      <td>8</td>
      <td>DPR</td>
      <td>R</td>
      <td align="left">
        <p>Drive Present</p>
        <p>DPR is asserted by the Tape Control Unit (TCU).</p>
        <p>On a 'real' tape drive, this would be controlled by physically
          attaching the tape drive to the Massbus.
        </p>
        <p>In the KS10 FPGA, this is controlled by the MT Console Control
          Register which allows the operator to remove the tape drive.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>7</td>
      <td>DRY</td>
      <td>R</td>
      <td align="left">
        <p>Drive Ready</p>
        <p>DRY is negated at the start of every valid command.</p>
        DRY is asserted when:
        <ol>
          <li>the selected Tape Control Unit (TCU) is altered, or</li>
          <li>the completion of every command.</li>
        </ol>
        <p>DRY is generally !GO or (MTCS1[GO]) negated.
      </td>
    </tr>
    <tr align="center">
      <td>6</td>
      <td>SSC</td>
      <td>R</td>
      <td align="left">
        <p>Slave Status Change</p>
        <p>SSC is asserted when any Tape Transport, selected or not,
          requires attention due to one of the following conditions:
          <ol>
            <li>the completion of a <em>Rewind</em> command, or</li>
            <li>a power failure (not implemented), or</li>
            <li>the transport transitions to on-line, or</li>
            <li>the transport transitions to off-line.</li>
          </ol>
        </p>
        <p>Since SSC is a composite status of all slave devices,
          SSC is negated by:
          <ol>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or </li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or </li>
            <li>Issuing a <em>Drive Clear</em> (MTCS2[FUN] = 4)
	      commands to every slave device.
            </li>
          </ol>
        </p>
        <p>Note: Issuing <em>Drive Clear</em> (MTCS2[FUN] = 4) command to
          the currently selected slave device will only negate SSC if
          the currently selected slave is the only slave that requires
          attention.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>5</td>
      <td>PES</td>
      <td>R</td>
      <td align="left">
        <p>Phase Encoded Status<p>
        <p>PES is asserted by the selected Tape Transport.</p>
        <p>PES emulates the PE/NRZI formatting state off the tape. Unlike a
          real tape, this state is only semi-persistent because it is not
          written on the tape. PES, however, is not affect  by the
          <em>Drive Clear</em> (MTCS2[FUN] = 4) command or the the
          Massbus Init signal which is good enough to pass the diagnostics.
        </p>
        <p>PES is negated when the tape transport is taken off-line (or
          unloaded), or the tape transport is written in NRZI mode
          (MTTC[DEN] != 4) at BOT.
        </p>
        <p>PES is asserted when the tape transport is written in PE mode
          (MTTC[DEN] == 4) at BOT.
        </p>
        <p>PES is <b>NOT</b> affected by
          <ol>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'),</li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or</li>
            <li>Issuing a <em>Drive Clear</em> (MTCS2[FUN] = 4) command.</li>
          </ol>
        </p>
        <p>Note: Writing to the tape file would create incompatabilities with
          SIMH which is undesirable.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>4</td>
      <td>SDWN</td>
      <td>R</td>
      <td align="left">
        <p>Settle Down</p>
        <p>SDWN is asserted for 14 milliseconds by the selected Tape
          Transport whenever a motion command (forward, reverse, or rewind)
          is negated.
        </p>
        <p>SDWN is used by the tape transport to delay commands that cause
          tape motion irection changes until after the tape stops. This
          delay is elided if the tape motion direction of the current
          command is in the same direction as the previous command.
        </p>
        <p>SDWN is <b>NOT</b> affected by:
          <ol>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'),</li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or</li>
            <li>Issuing a <em>Drive Clear</em> (MTCS2[FUN] = 4) command.</li>
          </ol>
        </p>
        <p>Note: The 14 millisecond period is defined (for the TU77) in the
          <a href="http://bitsavers.trailing-edge.com/pdf/dec/magtape/tu77/EK-2TU77-TM-002_TechJan84.pdf">
            TU77 Magnetic Tape Transport Technical Manual Volume 2
            (EK-2TUJ77-TM-002)</a> on the bottom of Page 5-11.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>3</td>
      <td>IDB</td>
      <td>R</td>
      <td align="left">
        <p>Identification Burst</p>
        <p>IDB is asserted by the selected Tape Transport.</p>
        <p>On a tape that is formatted for PE (see the PES bit), IDB
          is asserted during any Read Forward,
          Write Forward or Space Forward operation that begins at BOT.</p>
        <p>IDB is negated by:
          <ol>
            <li>Any another command is issued (not at BOT), or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or </li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or </li>
            <li>Issuing a <em>Drive Clear</em> (MTCS2[FUN] = 4)
	      commands to every slave device.
            </li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>2</td>
      <td>TM</td>
      <td>R</td>
      <td align="left">
        <p>Tape Mark</p>
        <p>TM is asserted by the Tape Control Unit (TCU).</p>
        <p>TM is asserted when a tape mark is detected and remains set
          until the next tape motion operation is initiated.
        </p>
        <p>TM is negated by:
          <ol>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or </li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or </li>
            <li>Issuing a <em>Drive Clear</em> (MTCS2[FUN] = 4) command to
	      every slave device.
            </li>
          </ol>
        </p>
        <p>Note: The SIMH tape format has a different mechanism for
          encoding Tape Marks.</p>
      </td>
    </tr>
    <tr align="center">
      <td>1</td>
      <td>BOT</td>
      <td>R</td>
      <td align="left">
        <p>Beginning of Tape</p>
        <p>BOT is asserted by the selected Tape Transport when passing BOT
          (Beginning of Tape) in the reverse direction.
        </p>
        <p>BOT is negated by the selected Tape Transport when passing BOT
          (Beginning of Tape) in the forward direction.
        </p>
        <p>MOL is <b>NOT</b> affected by:
          <ol>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'),</li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or</li>
            <li>Issuing a <em>Drive Clear</em> (MTCS2[FUN] = 4) command.</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>0</td>
      <td>SLA</td>
      <td>R</td>
      <td align="left">
        <p>Slave Attention</p>
        <p>SLA is asserted when the selected Tape Transport transitions
          from off-line to on-line.
        </p>
        <p>If interrupts are enabled, this raises an interrupt; since
          SLA asserts ATA, and ATA raises an interrupt.
        </p>
        <p>SLA is cleared by:
          <ol>
            <li>Asserting <em>IO Bridge Clear</em> (UBASR[INI] = '1'), or</li>
            <li>Issuing a <em>Drive Clear</em> (MTCS2[FUN] = 4).</li>
          </ol>
        </p>
      </td>
    </tr>
  </tbody>
</table>

<h3>MT: Error Register (MTER)</h3>

<p>This register contains the error status of the addressed drive.</p>

<p>
  This register is located on the M8909 Board and is on the schematic
  Sheet MBI 10 and Sheet MBI 11.
</p>

<p align="center">
  <img src="images/mt/er.png"><br>
  <b>MT: Error Register (MTER)</b>
</p>

<table border="1" align="center">
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="450">
    <tr>
      <td colspan="4" align="center"><b>MT: Error Register (MTER) – IO Address 772454</b></td>
    </tr> 
    <tr>
      <th>Bits(s)</th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>15</td>
      <td>COR/CRC</td>
      <td>R</td>
      <td align="left">
        <p>Correctable Data/CRC Error</p>
        <p>COR/CRC is set when:
          <ol>
            <li>a tape character is used to correct the data on-the-fly in
	      PE mode.
            </li>
            <li>when the CRC character generated from read back data does
	      not agree with the CRC read from tape in NRZI mode.
            </li>
          </ol>
        </p>
        <p>COR/CRC is negated under the following conditions:
          <ol>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or </li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or </li>
            <li>Issuing a <em>Drive Clear</em> (MTCS2[FUN] = 4).</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>14</td>
      <td>UNS</td>
      <td>R</td>
      <td align="left">
        <p>Unsafe</p>
        <p>UNS is asserted when:
          <ol>
            <li>MOL bit negated (MTDS[MOL] = '0'), and</li>
            <li>Any command code other than Drive Clear (MTCS2[FUN] = 4)
	      is issued, and</li>
            <li>the GO bit is asserted (MTCS1[GO] = '1').</li>
          </ol>
        </p>
        <p>UNS is negated under the following conditions:
          <ol>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or </li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or </li>
            <li>Issuing a <em>Drive Clear</em> (MTCS2[FUN] = 4).</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>13</td>
      <td>OPI</td>
      <td>R</td>
      <td align="left">
        <p>Operation Incomplete</p>
        <p>OPI is asserted when:
          <ol>
            <li>read or space operation indicates that a tape record has
	      not been detected within 4.3 sec from command initiation, or
            </li>
            <li>A write operation indicates that a read-after-write tape
	      record has not been detected within 0.43 sec from command
	      initiation.
            </li>
            <li>Can also indicate that NSG &gt; 0.8 inches.</li>
          </ol>
        </p>
        <p>OPI is negated under the following conditions:
          <ol>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or </li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or </li>
            <li>Issuing a <em>Drive Clear</em> (MTCS2[FUN] = 4).</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>12</td>
      <td>DTE</td>
      <td>R</td>
      <td align="left">
        <p>Drive Timing Error</p>
        <p>DTE is not implemented.</p>
        <p>Writes ignored.</p>
        <p>Always read as '0'.</p>
      </td>
    </tr>
    <tr align="center">
      <td>11</td>
      <td>NEF</td>
      <td>R</td>
      <td align="left">
        <p>Non-Executable Function</p>
        <p>NEF is asserted when:
          <ol>
            <li>A write operation is issued on a write-protect transport
	      (MTDS[WRL] = '1'), or
            </li>
            <li>A space reverse, read reverse, or write check reverse is
	      issued when the tape is at BOT, or
            </li>
            <li>A space or write operation is issued when Frame Count Status
	      is zero (MTTC[FCS] = '0'), or
            </li>
            <li>A read or write operation is attempted with an NRZI format
	      (MTTC[DEN] &lt; 4) and the initial value in the Frame Count
	      Register (MTFC) is less than 13 (two's complement).
            </li>
            <li>A write operation in NRZI format is issued on a PE
	      formatted tape (MTDS[PE] = '1') when not at the beginning of tape
	      (MTDS[BOT]).
            </li>
            <li>A write operation in PE format is issued on a NRZI formatted
	      tape (MTDS[PE] = '0') when not at the beginning of tape
	      (MTDS[BOT]).
            </li>
          </ol>
        </p>
        <p>NEF is negated under the following conditions:
          <ol>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or </li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or </li>
            <li>Issuing a <em>Drive Clear</em> (MTCS2[FUN] = 4).</li>
          </ol>
        </p>
        <p>Aqny conditions that create a Non-Executable Function Error causes
          cause the function to not execute.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>10</td>
      <td>CS/ITM</td>
      <td>R</td>
      <td align="left">
        <p>Correctable skew / Illegal Tape Mark</p>
        <p>CS/ITM is asserted when:
          <ol>
            <li>excessive but correctable skew is detected in data read back
	      from tape in PE mode, or
            </li>
            <li>a bit pattern is detected on tape which has the general
	      characteristics of an NRZI filemark.<br>
	      (specifically, two single characters separated by seven
	      blank character spaces) but which does not contain the
	      exact data expected in an NRZI filemark).
            </li>
          </ol>
        </p>
        <p>CS/ITM is negated under the following conditions:
          <ol>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or </li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or </li>
            <li>Issuing a <em>Drive Clear</em> (MTCS2[FUN] = 4).</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>9</td>
      <td>FCE</td>
      <td>R</td>
      <td align="left">
        <p>Frame Count Error</p>
        <p>FCE is asserted when a space operation has terminated and the
          frame counter is not cleared.
        </p>
        <p>FCE is negated under the following conditions:
          <ol>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or </li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or </li>
            <li>Issuing a <em>Drive Clear</em> (MTCS2[FUN] = 4).</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>8</td>
      <td>NSG</td>
      <td>R</td>
      <td align="left">
        <p>Non-Standard Gap</p>
        <p>NSG is asserted after a data transfer operation and when any
          tape characters are read while the read head is scanning the
          first half of the inter-record gap.
        </p>
        <p>NSG is negated under the following conditions:
          <ol>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or </li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or </li>
            <li>Issuing a <em>Drive Clear</em> (MTCS2[FUN] = 4).</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>7</td>
      <td>PEF/LRC</td>
      <td>R</td>
      <td align="left">
        <p>PE Format Error/LRC</p>
        <p>This bit is asserted under the following conditions:
          <ol>
            <li>When an invalid preamble or postamble is detected in PE mode,
	      or
            </li>
            <li>When the LRC character generated from readback data does not
	      match the LRC character read from tape in NRZI mode.
            </li>
          </ol>
        </p>
        <p>PEF/LRC is negated under the following conditions:
          <ol>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or </li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or </li>
            <li>Issuing a <em>Drive Clear</em> (MTCS2[FUN] = 4).</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>6</td>
      <td>INC/VPE</td>
      <td>R</td>
      <td align="left">
        <p>In-correctable Data / Vertical Parity Error</p>
        <p>INC/VPE is asserted during an PE read operation when an
          uncorrectable error has occurred. (Not implemented)
        </p>
        <p>INC/VPE is asserted during an NRZI read operation when:
          <ol>
            <li>a vertical parity error occurs, or </li>
            <li>a frame containing all zeros and with even parity is written
	      to the tape, or
            </li>
            <li>the data has occurs after the skew delay is over
	      (not implemented).
            </li>
          </ol>
        <p>Note: A frame containing all zeros and with even parity has no
          flux changes on any channel and is indistinguishable from a gap on
          the tape. The tape transport 'fixes' this condition by flipping
          a data bit and applying even parity (i.e., two bits are set).
        </p>
        <p>INC/VPE is negated under the following conditions:
          <ol>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or </li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or </li>
            <li>Issuing a <em>Drive Clear</em> (MTCS2[FUN] = 4).</li>
          </ol>
        </p>
        <p>The SIMH tape format does not include parity and writing parity to
          the tape file would create incompatabilities with the SIMH which
          is undesirable.
        </p>
        <p>This feature is tested by DSTUA TST163.</p>
      </td>
    </tr>
    <tr align="center">
      <td>5</td>
      <td>DPAR</td>
      <td>R</td>
      <td align="left">
        <p>Data Bus Parity Error</p>
        <p>DPAR is not implemented because it is not testable. DPAR is not
          tested by the DSTUA diagnostics when attached to an RH11.
          See note in DSTUA TST67.
        </p>
        <p>Writes ignored.</p>
        <p>Always read as '0'.</p>
      </td>
    </tr>
    <tr align="center">
      <td>4</td>
      <td>FMTE</td>
      <td>R</td>
      <td align="left">
        <p>Format Error</p>
        <p>FMTE is asserted when a data transfer function is issued with an
          unsupported format code (MTTC[FMT]). Any conditions that create a
          Format Error causes cause the transfer function to not execute.
        </p>
        <p>For a TM03, the only supported formats are (octal):
          <ol>
            <li>000 : PDP-10 Core Dump. Requires M8915 or M8915-YA
	      <em>Bit Fiddler</em> board.
            </li>
            <li>003 : PDP-10 Normal. Requires M8915 or M8915-YA
	      <em>Bit Fiddler</em> board.
            </li>
            <li>014 : PDP-11 Normal. Requires M8906 <em>Bit Fiddler</em>
	      board.
            </li>
            <li>016 : PDP-15 Normal. Requires M8906 <em>Bit Fiddler</em>
	      board.
            </li>
          </ol>
        </p>
        <p>All other formats except those described above are unsupported
          and generate a Format Error.
        </p>
        <p>FMTE is negated under the following conditions:
          <ol>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or </li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or </li>
            <li>Issuing a <em>Drive Clear</em> (MTCS2[FUN] = 4).</li>
          </ol>
        </p>
        <p>This is tested by DSTUA TST72.</p>
      </td>
    </tr>
    <tr align="center">
      <td>3</td>
      <td>CPAR</td>
      <td>R</td>
      <td align="left">
        <p>Control Bus Parity Error</p>
        <p>CPAR is asserted when Massbus device detects a parity error on the
          control bus.
        </p>
        <p>The KS10 FPGA does not implement parity on Massbus; but the
          Massbus devices do have a means to perform parity tests. In the
          KS10 FPGA, instead of this testing parity, this test mode simply
          forces parity errors.
        </p>
        <p>CPAR is asserted by asserting Parity Test on the RH11
          (MTCS2[PAT]) and writing to one of the following registers:
        </p>
        <ol>
          <li>Control/Status Register #1 (MTCS1)</li>
          <li>Frame Count Register (MTFC)</li>
          <li>Maintenance Register (MTMR)</li>
          <li>Tape Control Register (MTTC)</li>
        </ol>
        <p>CPAR is negated under the following conditions:
          <ol>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or </li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or </li>
            <li>Issuing a <em>Drive Clear</em> (MTCS2[FUN] = 4).</li>
          </ol>
        </p>
        <p>This is tested by DSTUA TST6.</p>
      </td>
    </tr>
    <tr align="center">
      <td>2</td>
      <td>RMR</td>
      <td>R</td>
      <td align="left">
        <p>Register Modification Refused</p>
        <p>RMR is asserted when the controller attempts to write into any
          implemented tape transport register except the Maintenance
          Register (MTMR) or the Attention Summary Register (MTAS) when the
          GO bit is asserted.</p>
        <p> RMR is negated under the following conditions:
          <ol>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or </li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or </li>
            <li>Issuing a <em>Drive Clear</em> (MTCS2[FUN] = 4).</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>1</td>
      <td>ILR</td>
      <td>R</td>
      <td align="left">
        <p>Illegal Register</p>
        <p>ILR is asserted when an attempt to read or write any register
          with an address higher than the MTTC register.
        </p>
        <p>ILR is negated under the following conditions:
          <ol>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or </li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or </li>
            <li>Issuing a <em>Drive Clear</em> (MTCS2[FUN] = 4).</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>0</td>
      <td>ILF</td>
      <td>R</td>
      <td align="left">
        <p>Illegal Function</p>
        <p>ILF is asserted when and illegal function (MTCS2[FUN]) is
          selected and GO is asserted (MTCS1[GO]).
        </p>
        <p>The illegal functions are (octal, without "GO" bit):
          02, 05, 06, 07, 011, 016, 017, 020, 021, 022, 023,
          025, 026, 031, 032, 033, 035, and 036.
        </p>
        <p>ILF is negated under the following conditions:
          <ol>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or </li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or </li>
            <li>Issuing a <em>Drive Clear</em> (MTCS2[FUN] = 4).</li>
          </ol>
        </p>
      </td>
    </tr>
  </tbody>
</table>

<h3>MT: Attention Summary Register (MTAS)</h3>

<p>
  The Attention Summary Pseudo Register allows the program to examine
  or modify the status of all tape drives in a single operation.
</p>

<p align="center">
  <img src="images/mt/as.png"><br>
  <b>MT: Attention Summary Register (MTAS)</b>
</p>

<table border="1" align="center">
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="450">
    <tr>
      <td colspan="4" align="center"><b>MT: Attention Summary (MTAS) – IO Address 772456</b></td>
    </tr> 
    <tr>
      <th>Bits(s)</th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>15-8</td>
      <td>-</td>
      <td>R</td>
      <td align="left">
        <p>Writes ignored.</p>
        <p>Always read as '0'.</p>
      </td>
    </tr>
    <tr align="center">
      <td>7</td>
      <td>ATA7</td>
      <td>R/W</td>
      <td align="left">
        <p>Attention Active on Tape 7</p>
        <p>ATA7 reflects value of Tape 7's MTDS[ATA].</p>
        <p>ATA7 is negated by writing 1 to Tape 7's MTDS[ATA].</p>
      </td>
    </tr>
    <tr align="center">
      <td>6</td>
      <td>ATA6</td>
      <td>R/W</td>
      <td align="left">
        <p>Attention Active on Tape 6</p>
        <p>ATA6 reflects value of Tape 6's MTDS[ATA].</p>
        <p>ATA6 is negated by writing 1 to Tape 6's MTDS[ATA].</p>
      </td>
    </tr>
    <tr align="center">
      <td>5</td>
      <td>ATA5</td>
      <td>R/W</td>
      <td align="left">
        <p>Attention Active on Tape 5</p>
        <p>ATA5 reflects value of Tape 5's MTDS[ATA].</p>
        <p>ATA5 is negated by writing 1 to Tape 5's MTDS[ATA].</p>
      </td>
    </tr>
    <tr align="center">
      <td>4</td>
      <td>ATA4</td>
      <td>R/W</td>
      <td align="left">
        <p>Attention Active on Tape 4</p>
        <p>ATA4 reflects value of Tape 4's MTDS[ATA].</p>
        <p>ATA4 is negated by writing 1 to Tape 4's MTDS[ATA].</p>
      </td>
    </tr>
    <tr align="center">
      <td>3</td>
      <td>ATA3</td>
      <td>R/W</td>
      <td align="left">
        <p>Attention Active on Tape 3</p>
        <p>ATA3 reflects value of Tape 3's MTDS[ATA].</p>
        <p>ATA3 is negated by writing 1 to Tape 3's MTDS[ATA].</p>
      </td>
    </tr>
    <tr align="center">
      <td>2</td>
      <td>ATA2</td>
      <td>R/W</td>
      <td align="left">
        <p>Attention Active on Tape 2</p>
        <p>ATA2 reflects value of Tape 2's MTDS[ATA].</p>
        <p>ATA2 is negated by writing 1 to Tape 2's MTDS[ATA].</p>
      </td>
    </tr>
    <tr align="center">
      <td>1</td>
      <td>ATA1</td>
      <td>R/W</td>
      <td align="left">
        <p>Attention Active on Tape 1</p>
        <p>ATA1 reflects value of Tape 1's MTDS[ATA].</p>
        <p>ATA1 is negated by writing 1 to Tape 1's MTDS[ATA].</p>
      </td>
    </tr>
    <tr align="center">
      <td>0</td>
      <td>ATA0</td>
      <td>R/W</td>
      <td align="left">
        <p>Attention Active on Tape 0</p>
        <p>ATA0 reflects value of Tape 0's MTDS[ATA].</p>
        <p>ATA0 is negated by writing 1 to Tape 0's MTDS[ATA].</p>
      </td>
    </tr>
  </tbody>
</table>

<h3>MT: Character Check Register (MTCC)</h3>

<p>
  The check character register is a nine-bit, read-only register that
  permits the programmer to check the validity of a data transfer.
</p>

<p>In NRZI mode, this register contains the CRCC for the operation.</p>

<p>
  In PE mode, at the end of a PE read operation, this register contains
  a "dead track" indication.
</p>

<p>
  This register is located on the M8905 Board and is on the schematic
  Sheet MR4.
</p>

<p align="center">
  <img src="images/mt/cc.png"><br>
  <b>MT: Character Check (MTCC)</b>
</p>

<table border="1" align="center">
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="450">
    <tr>
      <td colspan="4" align="center"><b>MT: Character Check (MTCC) – IO Address 772460</b></td>
    </tr> 
    <tr>
      <th>Bits(s)</th>
      <th>Mnemonic</th>
      <td><b>R</b></td>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>15-9</td>
      <td>-</td>
      <td>R</td>
      <td align="left">
        <p>Reserved.</p>
        <p>Writes ignored.</p>
        <p>Always read as '0'.</p>
      </td>
    </tr>
    <tr align="center">
      <td>8</td>
      <td>CRC<br>DTP</td>
      <td>R</td>
      <td align="left">
        <p>CRC Parity / Dead Track Parity</p>
        <p>Not implemented.</p>
        <p>Always read as '0'.</p>
      </td>
    </tr>
    <tr align="center">
      <td>7-0</td>
      <td>CRC<br>DTD</td>
      <td>R</td>
      <td align="left">
        <p>CRC Data / Dead Track Data</p>
        <p>Not implemented.</p>
        <p>Always read as '0'.</p>
      </td>
    </tr>
  </tbody>
</table>

<h3>MT: Maintenance Register (MTMR)</h3>

<p>
  The maintenance register is implemented as much as is required to pass
  diagnostic tests.
</p>

<p>
  This register is located on the M8905 Board and is on the schematic
  Sheet MR5.
</p>

<p align="center">
  <img src="images/mt/mr.png"><br>
  <b>MT: Maintenance Register (MTMR)</b>
</p>

<table border="1" align="center">
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="350">
    <tr>
      <td colspan="5" align="center"><b>MT: Maintenance Register (MTMR) – IO Address 772464</b></td>
    </tr> 
    <tr>
      <th>Bits(s)</th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <th colspan="2">Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>15-7</td>
      <td>MDF[8:0]</td>
      <td>R/W</td>
      <td colspan="2" align="left">
        <p>Maintenance Data Field
        <p>Contains the Longitudinal Redundancy Check Character (LRCC) of
          the last record after NRZI transfers.
        <p>
        <p>Buffers the data generated during wraparound operations.<p>
        <p>MDF is negated under the following conditions:
          <ol>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or </li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or </li>
            <li>Issuing a <em>Drive Clear</em> (MTCS2[FUN] = 4).</li>
          </ol>
        </p>
        <p>Note: The LRCC parity is reported in the low order bit of this
          register (MDF[0]).
        <p>
      </td>
    </tr>
    <tr align="center">
      <td>6</td>
      <td>SWC</td>
      <td>R</td>
      <td colspan="2" align="left">
        <p>Slave Write Clock</p>
        <p>Writes ignored</p>
        <p>The SWC clock is generated by the tape transport and depends on
          the tape speed. The clock rate of the SWC bit is:
          <ul>
            <li>
              9000 Hz for 45 inch per second transports (TE16)
              at 200 bytes per inch
            </li>
            <li>
              7500 Hz for 75 inch per second transports (TU45)
	      at 200 bytes per inch (clock divided by 2).
            </li>
            <li>
              6250 Hz for 125 inch per second transports (TU77)
	      at 200 bytes per inch (clock divided by 4).
            </li>
          </ul>
        </p>
        <p>
          The clock dividers listed above are illustrated in the
          <a href="http://bitsavers.org/pdf/dec/magtape/tm03/TM03_TechnicalManual_Jul79.pdf">TM03 Technical Manual</a>,
          in Figure 4-30.
        </p>
        <p>
          This is tested by DSTUA TST104. The clock frequencies listed
          above are consistent with the values in the
          <code>TIMSWC</code> table.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>5</td>
      <td>MC</td>
      <td>R/W</td>
      <td colspan="2" align="left">
        <p>Maintenance Clock</p>
        <p><b>IF</b> the GO bit is asserted and the Maintenance Opcode is one
          of the following:
          <ol>
            <li>WRP1 (MTMR[MOP] = 04), or</li>
            <li>WRP2 (MTMR[MOP] = 05), or</li>
            <li>WRP3 (MTMR[MOP] = 06); then
          </ol>
        </p>
        <p>
          the MC bit toggles each time a write to the Maintenance Register
          (MTMR) is performed.
        </p>
        <p><b>ELSE IF</b> the GO bit is asserted and the Maintenance Opcode
	  is WRP0 (MTMR[MOP] = 03), the MC bit changes state after each
	  read strobe occurs.
	</p>
	<p><b>ENDIF</b></p>
	<p>MC is negated under the following conditions:
	  <ol>
	    <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or </li>
	    <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or </li>
	    <li>Issuing a <em>Drive Clear</em> (MTCS2[FUN] = 4).</li>
	  </ol>
	</p>
      </td>
    </tr>
    <tr align="center">
      <td rowspan="15">4-1</td>
      <td rowspan="15">MOP[3:0]</td>
      <td rowspan="15">R/W</td>
      <td colspan="2" align="left">
	<p>Maintenance Opcode</p>
	<p>When the Tape Control Unit is in Maintenance Mode
	  (MTMR[MM] = '1'), this register controls the type of
	  maintenance action to be performed.
	</p>
	<p>MOP is negated under the following conditions:
	  <ol>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or </li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or </li>
            <li>Issuing a <em>Drive Clear</em> (MTCS2[FUN] = 4).</li>
	  </ol>
	</p>
      </td>
    </tr>
    <tr align="center">
    <tr align="center">
      <td><b>Opcode<br>(Octal)</b></td>
      <td><b>Remarks</b></td>
    </tr>
    <tr align="center">
      <td>00</td>
      <td align="left">
	<p>No OP</p>
	<p>Executing this opcode has no effect on the system.</p>
      </td>
    </tr>
    <tr align="center">
      <td>01</td>
      <td align="left">
	<p>IRD</p>
	<p>Interchange Read</p>
      </td>
    </tr>
    <tr align="center">
      <td>02</td>
      <td align="left">
	<p>MREP</p>
	<p>Even Parity</p>
	<p>When this bit is set and data is sent from the Tape Controller
	  to the RH11, the RH11 will indicate Massbus Data Bus Parity
	  Errors (MTCS2[DPE] = '1') on all data bus (NPR) transfers and/or
	  will indicate Massbus Control Bus Parity Errors (MTCS1[CPE] = '1')
	  on all control bus transfers (register reads).
	</p>
	<p> Note: The KS10 FPGA does not implement parity. Merely setting
	  this bit causes CPE and DPE failures under the conditions described
	  above. This is sufficient to pass the DSTUA parity tests.
	</p>
      </td>
    </tr>
    <tr align="center">
      <td>03</td>
      <td align="left">
	<p>WRP0</p>
	<p>Data Wraparound, Global.</p>
      </td>
    </tr>
    <tr align="center">
      <td>04</td>
      <td align="left">
	<p>WRP1</p>
	<p>Data Wraparound, Partial.</p>
      </td>
    </tr>
    <tr align="center">
      <td>05</td>
      <td align="left">
	<p>WRP2</p>
	<p>Data Wraparound, Formatter Write</p>
      </td>
    </tr>
    <tr align="center">
      <td>06</td>
      <td align="left">
	<p>WRP3</p>
	<p>Data Wraparound, Formatter Read</p>
      </td>
    </tr>
    <tr align="center">
      <td>07</td>
      <td align="left">
	<p>CROCC</p>
	<p>Cripple Reception of OCC</p>
      </td>
    </tr>
    <tr align="center">
      <td>010</td>
      <td align="left">
	<p>ILCC1</p>
	<p>In NRZI mode, suppress CRC check.</p>
	<p>In PE mode, suppress detection of data in logical track 1.</p>
      </td>
    </tr>
    <tr align="center">
      <td>011</td>
      <td align="left">
	<p>ITM12</p>
	<p>In NRZI mode, set Bit-5 of tape data.</p>
	<p>In PE mode, suppress detection of data in logical track 1 and 2.</p>
      </td>
    </tr>
    <tr align="center">
      <td>012</td>
      <td align="left">
	<p>MMEOR</p>
	<p>Maintenance Mode End of Record.</p>
      </td>
    </tr>
    <tr align="center">
      <td>013</td>
      <td align="left">
	<p>INCPRE</p>
	<p>Invert Bit-1 of preamble and postamble in PE mode.</p>
      </td>
    </tr>
    <tr align="center">
      <td>0</td>
      <td>MM</td>
      <td>R/W</td>
      <td colspan="2" align="left">
	<p>Maintenance Mode</p>
	<p>When MM is asserted, the Tape Control Unit enters a maintenance
	  mode.
	</p>
	<p>MM is negated under the following conditions:
	  <ol>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or </li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or </li>
            <li>Issuing a <em>Drive Clear</em> (MTCS2[FUN] = 4).</li>
	  </ol>
	</p>
      </td>
    </tr>
  </tbody>
</table>

<h3>MT: Drive Type Register (MTDT)</h3>

<p>
  This register indicates the type of tape drive that is connected to
  the controller.
</p>

<p>
  This register is located on the M8933 Board and is on the schematic
  Sheet TCCM7.
</p>

<p>
  The information in the table below was extracted from the DSTUA
  diagnostic.
</p>

<p align="center">
  <img src="images/mt/dt.png"><br>
  <b>MT: Drive Type Register (MTDT)</b>
</p>

<table border="1" align="center">
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="350">
    <tr>
      <td colspan="5" align="center"><b>MT: Drive Type Register (MTDT) – IO Address 776726</b></td>
    </tr> 
    <tr>
      <th>Bits(s)</th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <th>Drive</th>
      <th>Register Contents</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>15</td>
      <td>NSA</td>
      <td>R</td>
      <td>All</td>
      <td align="left">
        <p>Not Sector Addressed</p>
        <p>Writes Ignored.</p>
        <p>Always read as '1'.</p>
      </td>
    </tr>
    <tr align="center">
      <td>14</td>
      <td>TAP</td>
      <td>R</td>
      <td>All</td>
      <td align="left">
        <p>Tape Transport</p>
        <p>Writes Ignored.</p>
        <p>Always read as '1'.</p>
      </td>
    </tr>
    <tr align="center">
      <td>13</td>
      <td>MOH</td>
      <td>R</td>
      <td>All</td>
      <td align="left">
        <p>Moving Head</p>
        <p>Writes Ignored.</p>
        <p>Always read as '0'.</p>
      </td>
    </tr>
    <tr align="center">
      <td>12</td>
      <td>7CH</td>
      <td>R</td>
      <td>All</td>
      <td align="left">
        <p>7 Channel</p>
        <p>Generally tape controller like the TM02/TM03 supported both
          7-track and 9-track tape transports - the only significant
          difference between the two is the type of head. The tape
          transports indicates to the controller the type of drive by
          asserting (or negating) the "7CH" wire which is indicated by
          this status bit.
        </p>
        <p>This design only supports 9-track devices simply because the
          PDP-10 SIMH tape file format stores data in 8-bit bytes.
          Vertical Odd Parity (the 9th bit) is not supported by SIMH
          because the tape file is assumed to be loss-less.
        </p>
        <p>Writes Ignored.</p>
        <p>7CH is read as '0'.</p>
        <p>I don't know if mixing 7-track and 9-track devices on a single
          controller was supported or not. Probably not. You can mix TU16s
          and TE16s on the same salve bus; but, you cannot mix TU16s and
          TU45s on the same slave bus.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>11</td>
      <td>DRQ</td>
      <td>R</td>
      <td>All</td>
      <td align="left">
        <p>Drive Request Required.</p>
        <p>Writes Ignored.</p>
        <p>Always negated to indicate a single port device.</p>
      </td>
    </tr>
    <tr align="center">
      <td>10</td>
      <td>SPR</td>
      <td>R</td>
      <td>All</td>
      <td align="left">
        <p>Slave Present</p>
        <p>Writes Ignored.</p>
        <p>SPR is asserted after the transport is powered-up and the
          selection code has been written to the Tape Control Register
          (MTTC[SS]) register; otherwise negated.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>9-6</td>
      <td>-</td>
      <td>R</td>
      <td>All</td>
      <td align="left">
        <p>Reserved</p>
        <p>Writes Ignored.</p>
        <p>Always read as '0'.</p>
      </td>
    </tr>
    <tr align="center">
      <td>5</td>
      <td>FMT</td>
      <td>R</td>
      <td>All</td>
      <td align="left">
        <p>Formatter Type</p>
        <p>Writes Ignored.</p>
        <p>This bit is asserted for a TM03 and negated for a TM02.</p>
      </td>
    </tr>
    <tr align="center">
      <td>4</td>
      <td>-</td>
      <td>R</td>
      <td>All</td>
      <td align="left">
        <p>Reserved</p>
        <p>Writes Ignored.</p>
        <p>Always read as '0'.</p>
      </td>
    </tr>
    <tr align="center">
      <td rowspan="10">3-0</td>
      <td rowspan="10">DT</td>
      <td rowspan="10">R</td>
      <td colspan="2" align="center"><b>Drive Type</b></td>
    </tr>
    <tr align="center">
      <td><b>DT<br>(octal)</b></td>
      <td><b>Tape Unit Type</b></td>
    </tr>
    <tr align="center">
      <td>010</td>
      <td align="left">Unselected slave</td>
    </tr>
    <tr align="center">
      <td>011</td>
      <td align="left">TU16</td>
    </tr>
    <tr align="center">
      <td>012</td>
      <td align="left">TU45</td>
    </tr>
    <tr align="center">
      <td>013</td>
      <td align="left">TU16/TE16</td>
    </tr>
    <tr align="center">
      <td>014</td>
      <td align="left">TU77</td>
    </tr>
    <tr align="center">
      <td>015</td>
      <td align="left">Unknown</td>
    </tr>
    <tr align="center">
      <td>016</td>
      <td align="left">Unknown</td>
    </tr>
    <tr align="center">
      <td>017</td>
      <td align="left">Unknown</td>
    </tr>
  </tbody>
</table>

<h3>MT: Serial Number Register (MTSN)</h3>

<p>
  The MTSN register reports the Serial Number of the tape drive.
  The Serial Number is hardwired to the tape drive number.
  The values implemented in the FPGA are the same values that SIMH uses.
</p>

<p>This register is located on the M8908 Board (single sheet).</p>

<p align="center">
  <img src="images/mt/sn.png"><br>
  <b>MT: Serial Number Register (MTSN)</b>
</p>

<table border="1" align="center">
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="350">
    <tr>
      <td colspan="5" align="center"><b>MT: Serial Number Register (MTSN) – IO Address 772470</b></td>
    </tr> 
    <tr>
      <th>Bits(s)</th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <th>Drive</th>
      <th>Register Contents</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td rowspan="8">15-0</td>
      <td rowspan="8">SN</td>
      <td rowspan="8">R</td>
      <td>0</td>
      <td align="left">000031</td>
    </tr>
    <tr align="center">
      <td>1</td>
      <td align="left">000032</td>
    </tr>
    <tr align="center">
      <td>2</td>
      <td align="left">000033</td>
    </tr>
    <tr align="center">
      <td>3</td>
      <td align="left">000034</td>
    </tr>
    <tr align="center">
      <td>4</td>
      <td align="left">000035</td>
    </tr>
    <tr align="center">
      <td>5</td>
      <td align="left">000036</td>
    </tr>
    <tr align="center">
      <td>6</td>
      <td align="left">000037</td>
    </tr>
    <tr align="center">
      <td>7</td>
      <td align="left">000040</td>
    </tr>
  </tbody>
</table>

<h3>MT: Tape Control Register (MTTC)</h3>

<p>
  This register is located on the M8905 Board and is on the schematic
  Sheet MR6.
</p>

<p align="center">
  <img src="images/mt/tc.png"><br>
  <b>MT: Tape Control Register (MTTC)</b>
</p>

<table border="1" align="center">
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="350">
    <tr>
      <td colspan="5" align="center"><b>MT: Tape Control Register (MTTC) – IO Address 772472</b></td>
    </tr> 
    <tr>
      <th>Bits(s)</th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <th colspan="2" align="left">Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>15</td>
      <td>ACCL</td>
      <td>R</td>
      <td colspan="2" align="left">
        <p>Acceleration</p>
        <p>Writes ignored.</p>
        <p>The ACCL bit is asserted when the tape transport is getting
          up to speed or not moving.
        </p>
        <p>ACCL is asserted under the following conditions:
          <ol>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or</li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or</li>
            <li>Issuing a <em>Drive Clear</em> (MTCS2[FUN] = 4) command, or</li>
            <li>At the completion or a read or write command.</li>
          </ol>
        </p>
        <p>The ACCL bit is negated approximately 0.28 seconds after a
          <em>Read</em> command or <em>Write</em> command is initiated.
        </p>
        <p>In the TM03, the ACCL is negated after 16384 clock cycles
          the 800 BPI clock (60 KHz).
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>14</td>
      <td>FCS</td>
      <td>R</td>
      <td colspan="2" align="left">
        <p>Frame Count Status</p>
        <p>FCS is asserted when data is written into the Frame Count<br>
          Register (MTFC).</p>
        <p>FCS is negated when any of the following occur:
          <ol>
            <li>FCS is negated when data the Frame Count Register<br>
	      (MTFC) overflows, indicating all of the frames have<br>
	      been transferred.
	    </li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or</li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or</li>
            <li>Issuing a <em>Drive Clear</em> (MTCS2[FUN] = 4) command.</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>13</td>
      <td>SAC</td>
      <td>R</td>
      <td colspan="2" align="left">
        <p>Slave Access Change</p>
        <p>SAC is asserted when the Slave Select (MTTC[SS]) is modified.</p>
        <p>SAC is negated "on the next drive set pulse" - <br>
          whatever that means...</p>
        <p>Writes ignored.</p>
      </td>
    <tr align="center">
      <td>12</td>
      <td>EAODTE</td>
      <td>R/W</td>
      <td colspan="2" align="left">
        <p>Enable Abort On Data Transfer Errors</p>
        <p>EAODTE is modified by writing.</p>
        <p>EAODTE is negate when ...</p>
        <p>When asserted, EAODTE aborts read and write operations<br>
          when any of the following errors occur:
          <ol>
            <li>COR/CRC (MTER[COR/CRC]), or</li>
            <li>PEF/LRC (MTER[PEF/LRC]), or</li>
            <li>INC/VPE (MTER[INC/VPE]), or</li>
            <li>DPAR    (MTER[DPAR]).</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>11</td>
      <td>-</td>
      <td>R/W</td>
      <td colspan="2" align="left">
        <p>Reserved</p>
        <p>Does nothing.</p>
        <p>Altered by writes.</p>
      </td>
    </tr>
    <tr align="center">
      <td rowspan="11">10-8</td>
      <td rowspan="11">DEN[2:0]</td>
      <td rowspan="11">R/W</td>
      <td colspan="2" align="left">
        <p>Density Select</p>
        <p>DEN is modified by writes.</p>
        <p>DEN is <b>NOT</b> cleared by:
          <ol>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'),</li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or</li>
            <li>Issuing a <em>Drive Clear</em> (MTCS2[FUN] = 4) command.</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td><b>DEN[2:0]</b></td>
      <td><b>Description</b></td>
    </tr>
    <tr align="center">
      <td>0</td>
      <td align="left">
        <p>200 BPI NRZI (TM02/TE16/TU16).</p>
        <p>800 BPI NRZI (TM03).</p>
      </td>
    </tr>
    <tr align="center">
      <td>1</td>
      <td align="left">
        <p>556 BPI NRZI (TM02/TE16/TU16).</p>
        <p>800 BPI NRZI (TM03).</p>
      </td>
    </tr>
    <tr align="center">
      <td>2</td>
      <td align="left">
        <p>800 BPI NRZI (TM02/TE16/TU16).</p>
        <p>800 BPI NRZI (TM03).</p>
      </td>
    </tr>
    <tr align="center">
      <td>3</td>
      <td align="left">800 BPI NRZI.</td>
    </tr>
    <tr align="center">
      <td>4</td>
      <td align="left">1600 BPI PE.</td>
    </tr>
    <tr align="center">
      <td>5</td>
      <td align="left">Unknown.</td>
    </tr>
    <tr align="center">
      <td>6</td>
      <td align="left">Unknown.</td>
    </tr>
    <tr align="center">
      <td>7</td>
      <td align="left">Unknown.</td>
    </tr>
    <tr align="center">
      <td colspan="2" align="left">
        <p>It looks to me that only DEN[2] selects between 800 BPI NRZI
          and 1600 BPI PE density with this configuration of boards -
          the two LSBs (DEN[1:0]) are ignored.
          See notes regarding the description of the density initialization
          associated with the Preset function.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td rowspan="18">7-4</td>
      <td rowspan="18">FMT[3:0]</td>
      <td rowspan="18">R/W</td>
      <td colspan="2" align="left">
        <p>Format Select</p>
        <p>FMT is modified by writes.</p>
        <p>FMT is <b>NOT</b> cleared by:
          <ol>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'),</li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or</li>
            <li>Issuing a <em>Drive Clear</em> (MTCS2[FUN] = 4) command.</li>
          </ol>
        </p>
        <p>Apparently the TM02/TM03 supported multiple "Bit Fiddler" boards
          depending on the processor and tape transport. This section
          describes the M8915-YA which was used with the PDP-10 and the
          TU-77 Tape Transport.
        </p>
        <p>For additional information on Tape Formats, see:</p>
        <p><a href="http://www.bitsavers.org/pdf/dec/magtape/tu16/EK-TU16-MM-002_TU16_TM02_Tape_Drive_System_Maintenance_Manual.pdf">
            TU16/TM02 Tape Drive System Maintenance Manual - EK-TU16-MM-002</a>
        </p>
        <p><a href="http://bitsavers.org/pdf/dec/magtape/tm03/TM03_UsersGuide.pdf">
            TM03 Magnetic Tape Formatter Technical Manual - EK-0TM03-TM-002</a> Revised July 1979.
        </p>
        <p><a href="http://www.bitsavers.org/pdf/dec/pdp10/TOPS10_softwareNotebooks/vol03/AA_L412A_Tape_Processing_Manual_Jul82.pdf">
            TOPS-10 Tape Processing Manual, AA-L412A-TB</a>, July 1982, Section 6.1 entitled "DEC-Compatible Core Dump Mode (7- or 9-Track)"
          for tape formatting information.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td><b>FMT[3:0]<br>(octal)</b></td>
      <td><b>Description</b></td>
    </tr>
    <tr align="center">
      <td>0</td>
      <td align="left">
        <p>PDP-10 Core Dump (TM02/TM03)</p>
        <p>On a 9-track tape, the PDP-10 Core Dump mode stores one 36-bit
          word of data in five 8-bit bytes. Note that the last frame is
          only half used (4-bits are always zero on reads and ignored
          on writes).
        </p>
        <p>In the TM02, this format requires the M-TBD
          <em>Bit Fiddler</em> board.
        </p>
        <p>In the TM03, this format requires the M8915 or
          M8915-YA <em>Bit Fiddler</em> board.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>1</td>
      <td align="left">
        <p>PDP-10 Seven Track (TM02 only)</p>
        <p>6x 6-bit characters.</p>
        <p>In the TM02, this format requires the M8914
          <em>Bit Fiddler</em> board.
        </p>
        <p>In the TM03, this format is not supported.</p>
        <p>Because the KS10 FPGA only supports the TM03, this format is not
          supported.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>2</td>
      <td align="left">
        <p>PDP-10 ASCII (TM02 only)</p>
        <p>In the TM02, this format requires the M8914
          <em>Bit Fiddler</em> board.
        </p>
        <p>In the TM03, this format is not supported.</p>
        <p>Because the KS10 FPGA only supports the TM03, this format is not
          supported.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>3</td>
      <td align="left">
        <p>PDP-10 Compatibility (TM02/TM03)</p>
        <p>On a 9-track tape, the PDP-10 ASCII (8-bit) mode stores
          32-bit data in four 8-bit bytes.
        </p>
        <p>On reads, the contents of the 4 LSBs of 36-bit word are undefined.
          The 4 LSBs either contain zeroes or copies of the parity bits
          depending on the tape drive and/or tape formatter.
        </p>
        <p>On writes, the contents of the 4 LSBs of 36-bit word are ignored
          and are not written to tape.
        </p>
        <p>In the TM02, this format requires the M8914
          <em>Bit Fiddler</em> board.
        </p>
        <p>In the TM03, this format requires the M8915 or M8915-YA
          <em>Bit Fiddler</em> board.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>4</td>
      <td align="left">
        Reserved
      </td>
    </tr>
    <tr align="center">
      <td>5</td>
      <td align="left">
        Reserved
      </td>
    </tr>
    <tr align="center">
      <td>6</td>
      <td align="left">
        Reserved
      </td>
    </tr>
    <tr align="center">
      <td>7</td>
      <td align="left">
        Reserved
      </td>
    </tr>
    <tr align="center">
      <td>010</td>
      <td align="left">
        Reserved
      </td>
    </tr>
    <tr align="center">
      <td>011</td>
      <td align="left">
        Reserved
      </td>
    </tr>
    <tr align="center">
      <td>012</td>
      <td align="left">
        Reserved
      </td>
    </tr>
    <tr align="center">
      <td>013</td>
      <td align="left">
        Reserved
      </td>
    </tr>
    <tr align="center">
      <td>014</td>
      <td align="left">
        <p>PDP-11 Normal</p>
        <p>2x 8-bit characters.</p>
        <p>In the TM02, this format is not supported.</p>
        <p>In the TM03, this format requires the M8906
          <em>Bit Fiddler</em> board.</p>
        <p>In PDP-10 applications, this mode is not supported although it
          does not raise a Format Error (MTER[FMTE]) when selected.
          The Format Error is tested by DSTUA TST72.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>015</td>
      <td align="left">
        <p>PDP-11 Core Dump</p>
        <p>4x 4-bit characters.</p>
        <p>Not supported.</p>
      </td>
    </tr>
    <tr align="center">
      <td>016</td>
      <td align="left">
        <p>PDP-15 Normal</p>
        <p>2x 8-bit characters.</p>
        <p>This format requires the M8906 <em>Bit Fiddler</em> board.</p>
        <p>In PDP-10 applications, this mode is not supported although it
          does not raise a Format Error (MTER[FMTE]) when selected. The
          Format Error is tested by DSTUA TST72.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>017</td>
      <td>Reserved</td>
    </tr>
    <tr align="center">
      <td>3</td>
      <td>EVPAR</td>
      <td>R/W</td>
      <td colspan="2" align="left">
        <p>Tape Parity</p>
        <p>When asserted in NRZI mode, even parity will be written<br>
          on tape and even parity is expected on read-back.
        </p>
        <p>When negated in NRZI mode, odd parity will be written<br>
          on tape and odd parity is expected on read-back.
        </p>
        <p>Odd parity is always used in PE mode.</p>
        <p>EVPAR is modified by writing.</p>
        <p>EVPAR is negated by TBD.</p>
      </td>
    </tr>
    <td>2-0</td>
    <td>SS[2:0]</td>
    <td>R/W</td>
    <td colspan="2" align="left">
      <p>Slave Select</p>
      <p>Specifies the unit number of the tape transport.</p>
      <p>Modified by writing.</p>
      <p>SS[2:0] is <b>NOT</b> cleared by:
        <ol>
          <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'),</li>
          <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or</li>
          <li>Issuing a <em>Drive Clear</em> (MTCS2[FUN] = 4) command.</li>
        </ol>
      </p>
    </td>
    </tr>
  </tbody>
</table>

<h2>MT: Functions</h2>

<p>The TM02/TM03/TU77 can execute the following commands:</p>

<table border="1" align="center">
  <thead>
    <col width="100">
    <col width="100">
    <col width="550">
    <tr>
      <td colspan="3"align="center"><b>MT: Command Function Codes</b></td>
    </tr> 
    <tr align="center">
      <th>Function Code<br>(Octal)</th>
      <th>Operation</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>0</td>
      <td>No Op</td>
      <td align="left">
        <p>Executing a No Op sets Drive Ready (MTDS[DRY]) immediately and
          has no other effect.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>01</td>
      <td>Unload</td>
      <td align="left">
        <p>The unload function initiates a rewind on the selected transport,
          places it off-line, and unloads tape.
        </p>
        <p>The rewind operation is detailed below and is not repeated here.</p>
        <p>Note: Operator intervention is required to bring the slave back
          ONLINE.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>03</td>
      <td>Rewind</td>
      <td align="left">
        <p>Rewinds to the Beginning-of-Tape (BOT) marker on selected
          transport.
        </p>
        <p>The rewind function operates as follows:
          <ol>
            <li>Before any motion begins, the TM03 checks the status of
	      the settle-down (MTDS[SDWN]) status:
	      <ol type="a">
                <li>If MTDS[SDWN] is negated, the transport begins rewinding
                  immediately.
                </li>
                <li>If MTDS[SDWN] is asserted and the previous tape motion
                  was in the reverse direction, the transport begins
                  rewinding immediately.
                </li>
                <li>If MTDS[SDWN] is asserted and the previous tape motion
                  was in the forward direction, the transport waits until
                  MTDS[SDWN] is asserted before beginning to rewind.
                  The settle-down period may be as long as 15 milliseconds.
                </li>
	      </ol>
	      <p>The MTDS[SDWN] logic described above allows the tape
                transport to transition between forward, stopped, and
                reverse tape motion with optimal timing.
	      </p>
	      <p>During this time, the status bits are set as follows:
                <ol type="a">
                  <li>Drive Ready negated (MTDS[DRY] = '0'), and</li>
                  <li>Attention Active negated (MTDS[ATA] = '0'), and</li>
                  <li>Slave Status Change negated (MTDS[SSC] = '0'), and</li>
                  <li>Slave Attention negated (MTDS[SLA] = '0'), and</li>
                  <li>Settle Down determined per above (MTDS[SDWN] = '0'),
                    and
                  </li>
                  <li>Positioning in Progress negated (MTDS[PIP] = '0').</li>
                </ol>
	      </p>
            </li>
            <li>When the tape transport recognizes the rewind command
	      and if the tape transports is already at BOT, the TM03
	      will respond as follows:
	      <ol type="a">
                <li>Drive Ready asserted (MTDS[DRY] = '1'), and</li>
                <li>Attention Active asserted (MTDS[ATA] = '1'), and</li>
                <li>Slave Status Change asserted (MTDS[SSC] = '1'), and</li>
                <li>Slave Attention negated (MTDS[SLA] = '0'), and</li>
                <li>Settle Down negated (MTDS[SDWN] = '0'), and</li>
                <li>Positioning in Progress negated (MTDS[PIP] = '0'), and</li>
                <li>Beginning of Tape is asserted (MTDS[BOT] = '1').</li>
	      </ol>
            </li>
            <li>When the tape transport recognizes the rewind command and
	      if the tape transports is not at BOT, the tape transports
	      will initiate the rewind operation and the TM03 will respond
	      as follows:
	      <ol type="a">
                <li>Drive Ready asserted (MTDS[DRY] = '1'), and</li>
                <li>Attention Active asserted (MTDS[ATA] = '1'), and</li>
                <li>Slave Status Change negated (MTDS[SSC] = '0'), and</li>
                <li>Slave Attention negated (MTDS[SLA] = '0'), and</li>
                <li>Settle Down negated (MTDS[SDWN] = '0'), and</li>
                <li>Positioning in Progress asserted (MTDS[PIP] = '1'), and</li>
                <li>Beginning of Tape is negated (MTDS[BOT] = '0').</li>
	      </ol>
	      <p>If interrupts are enabled, the TM03 asserting
                Attention Active (MTDS[ATA]) will raise an interrupt. At
                this point the PDP-10 can clear Attention Active, switch
                to a different slave transport, and do other things while
                the first tape drive rewinds.
	      <p>
	      <p>At the completion of the rewind, when the tape drive
                arrives at BOT, the TM03 will respond as follows:
	      </p>
	      <ol type="a">
                <li>Drive Ready asserted (MTDS[DRY] = '1'), and</li>
                <li>Attention Active asserted (MTDS[ATA] = '1'), and</li>
                <li>Slave Status Change asserted (MTDS[SSC] = '1'), and</li>
                <li>Slave Attention negated (MTDS[SLA] = '0'), and</li>
                <li>Settle Down negated (MTDS[SDWN] = '0'), and</li>
                <li>Positioning in Progress asserted (MTDS[PIP] = '1'), and</li>
                <li>Beginning of Tape is negated (MTDS[BOT] = '0').</li>
	      </ol>
	      <p>If interrupts are enabled, the TM03 asserting Slave
                Status Change (MTDS[SSC]) will raise an interrupt. At
                this point the PDP-10 is notified that the rewind is
                complete even if it has selected a different tape drive.
	      </p>
            </li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>04</td>
      <td>Drive<br>Clear</td>
      <td align="left">
        <p>Resets the TM03 and the selected transport devices only.
          This does not affect unselected transport devices.</p>
        <p>The Drive Clear function clears GO (CSR1[GO]) immediately.</p>
      </td>
    </tr>
    <tr align="center">
      <td>010</td>
      <td>Read-in<br>Preset</td>
      <td align="left">
        <p>The Read-In Preset function does the following:
          <ol>
            <li>Modifies the Tape Control register (MTTC) as follows:
	      <ol type="a">
                <li>Sets Slave Select to Unit 0 (MTTC[SS] = '0'), and</li>
                <li>Sets Odd Parity (MTTC[EVPAR] = '0'), and</li>
                <li>Sets the format select to PDP-10 core dump format
                  (MTTC[FMT] = '0'), and
                </li>
                <li>Sets the density to 800 BPI NRZI (MTTC[DEN] = 2);
                  and then
                </li>
	      </ol>
            </li>
            <li>Causes slave 0 to rewind.</li>
          </ol>
        </p>
        <p>The rewind operation is detailed above and is not repeated here.</p>
        <p>Note: The documentation that describes the density select
          initialization for this command is confusing and misleading.
          The TM03 Users Guide says that Read-in Preset command should
          set the density to "800 bit/inch NRZI". Table 2-7 in the TM03
          Users Guide shows that the correct register setting for
          "800 bit/inch NRZI" is 3 (not 2 as described above).
          Initializing this register to 3 will cause DSTUA TST106 to fail.
          Furthermore, the schematic M8905/MR6 clearly shows this register
          initialized to 2.
        </p>
        <p>It looks to me that only DEN[2] selects between 800 BPI NRZI
          and 1600 BPI PE density with this configuration of boards.
          The two LSBs (DEN[1:0]) are ignored.
          Therefore a register setting of either 2 and 3 would select
          800 BPI NRZI.
        </p>
        <p>Note also: Improper sequencing may cause spurious Unsafe
          indications (MTER[UNS]). This will occur when a Preset command
          is initiated which relies on the slave select change to
          slave 0 for the command to be valid. In this case, the slave
          change must occur before other errors are checked when the
          command is initiated.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>012</td>
      <td>Erase</td>
      <td align="left">
        <p>The Erase Function erases approximately 3 inches of tape.</p>
        <p>When 800 BPI density is selected, 2400 bytes of data is erased.
          When 1600 BPI density is selected, 4800 bytes of data is erased.
        </p>
        <p>Starting at the current position, erase the amount of tape
          indicated by the specified length and density as described above.
          If the gap that is written overwrites an existing record,
          the following record is shortened appropriately. The tape is
          positioned after the gap.
        </p>
        <p>When completed, Erase does the following:
          <ol>
            <li>Asserts Attention Active (MTDS[ATA] = '1'), and</li>
            <li>Asserts Drive Ready (MTDS[DRY] = '1').</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>013</td>
      <td>Write<br>Tape<br>Mark</td>
      <td align="left">
        <p>Writes a special tape mark meta-data character on the selected
          tape transport and positions the file just after the new tape
          mark.
        <p>
        <p>When completed, Write Tape Mark does the following:
          <ol>
            <li>Asserts Attention Active (MTDS[ATA] = '1'), and</li>
            <li>Asserts Drive Ready (MTDS[DRY] = '1').</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>014</td>
      <td>Space<br>Forward</td>
      <td align="left"> 
        <p>The Space Forward command is similar to the Read Forward command
          except that data is not actually read from the Tape Transport.
        </p>
	<p>The Space Forward command moves the tape forward (toward EOT) on
          the selected transport over the number of records specified by the
          Frame Count register. Each time a new record is detected, the Frame
          Counter is incremented. The Space Forward function terminates when
          any of the following conditions exist:
          <ol>
            <li>A Tape Mark (TM) is detected. In that case, assert Tape Mark
	      (MTDS[TM] = '1') and position the file just after the tape mark,
	      or
            </li>
            <li>An end-of-file is detected. In that case, assert End-of-Tape
	      (MTDS[EOT] = '1') and position the file at the end-of-file, or
            </li>
            <li>The contents of the Frame Counter register is incremented to
	      zero.
            </li>
          </ol>
        </p>
        <p>When a TM or EOT is detected, the contents of the Frame Count
          Register indicates the number of records that were spaced over.
        </p>
        <p>When completed, the Space Forward function:
          <ol>
            <li>Asserts Attention Active (MTDS[ATA] = '1'), and</li>
            <li>Asserts Drive Ready (MTDS[DRY] = '1').</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>015</td>
      <td>Space<br>Reverse</td>
      <td align="left">
        <p>The Space Reverse command is similar to the Read Reverse command
          except that data is not actually read from the Tape Transport.
        </p>
        <p>The Space Reverse command moves the tape reverse (toward BOT) on
          the selected transport over the number of records specified by the
          Frame Count register. Each time a new record is detected, the Frame
          Counter is incremented.  The Space Reverse function terminates when
          any of the following conditions exist:
          <ol>
            <li>A Tape Mark (TM) is detected. In that case, assert Tape Mark
	      (MTDS[TM] = '1') and the file is positioned just before the tape
	      mark, or
            </li>
            <li>An beginning-of-file is detected. In that case, assert
	      Beginning-of-Tape (MTDS[BOT] = '1') and the file is positioned at
	      the beginning-of-file, or
            </li>
            <li>The contents of the Frame Counter register is incremented to
	      zero.
            </li>
          </ol>
        </p>
        <p>When a TM or BOT is detected, the contents of the Frame Count
          Register indicates the number of records that were spaced over.
        </p>
        <p>When completed, the Space Reverse function:
          <ol>
            <li>Asserts Attention Active (MTDS[ATA] = '1'), and</li>
            <li>Asserts Drive Ready (MTDS[DRY] = '1').</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>024</td>
      <td>Write<br>Check<br>Forward</td>
      <td align="left">
        <p>At the start of the Write Check Forward operation, the contents
          of the Frame Count Register is set to zero.
        </p>
        <p>The Write Check Forward operation does a word-by-word comparison
          between the contents of memory and the data read from tape when
          the tape is moving in the forward direction (towards EOT). The
          status registers are updated during the operation as follows:
          <ul>
            <li>The Frame Counter is incremented for every byte read from
	      tape.
            </li>
            <li>The Word Counter is incremented by two for every word compared
	      with memory.
            </li>
            <li>The Base Address is incremented by two for every word compared
	      with memory.
            </li>
          </ul>
        </p>
        <p>Note: the number of bytes per word varies depending on the
          selected tape format and is usually either 4 bytes-per-word or
          5 bytes-per-word.
        </p>
        <p>The Write Check Forward operation terminates when any of the
          following conditions exist:
          <ol>
            <li>A Tape Mark is detected. In that case, assert Tape Mark
	      (MTDS[TM] = '1') and position the file just after the tape
	      mark, or
            </li>
            <li>An end-of-file is detected. In that case, assert End-of-Tape
	      (MTDS[EOT] = '1') and position the file at the end-of-file, or
            </li>
            <li>The Frame Count Register (MTFC) increments to zero, or</li>
            <li>The Word Count Register (MTWC) increments to zero.</li>
          </ol>
        </p>
        <p>When completed, the Write Check Forward function asserts
          Drive Ready (MTDS[DRY] = '1') and the Frame Count Register
          contains the number of bytes (frames) read from the tape.
        </p>
        <p>If a mismatch is detected, a Write Check Error is asserted
          (MTCS2[WCE] = '1').
        </p>
        <p>Note: as far as the tape transport is concerned, a Write Check
          Forward operation is identical to a Read Forward operation.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>027</td>
      <td>Write<br>Check<br> Reverse</td>
      <td align="left">
        <p>At the start of the Write Check Reverse operation, the contents
          of the Frame Count Register is set to zero.
        </p>
        <p>The Write Check Reverse operation does a word-by-word comparison
          between the contents of memory and the data read from tape when
          the tape is moving in the backward direction (towards BOT).
          The status registers are updated during the operation as follows:
          <ul>
            <li>The Frame Counter is incremented for every byte read from
	      tape.
            </li>
            <li>The Word Counter is incremented by two for every word
	      compared with memory.
            </li>
            <li>The Base Address is decremented by two for every word
	      compared with memory.
            </li>
          </ul>
        </p>
        <p>Note: the number of bytes per word varies depending on the
          selected tape format and is usually either 4 bytes-per-word
          or 5 bytes-per-word.
        </p>
        <p>The Write Check Reverse operation terminates when any of the
          following conditions exist:
          <ol>
            <li>A Tape Mark is detected. In that case, assert Tape Mark
	      (MTDS[TM] = '1') and position the file just before the
	      tape mark, or
            </li>
            <li>An beginning-of-file is detected. In that case, assert
	      Beginning-of-Tape(MTDS[BOT] = '1') and position the file at
	      the beginning-of-file, or
            </li>
            <li>The Frame Count Register (MTFC) increments to zero, or</li>
            <li>The Word Count Register (MTWC) increments to zero.</li>
          </ol>
        </p>
        <p>When completed, the Write Check Reverse function asserts
          Drive Ready (MTDS[DRY] = '1') and the Frame Count Register
          contains the number of bytes (frames) read from the tape.
        </p>
        <p>If a mismatch is detected, a Write Check Error is asserted
          (MTCS2[WCE] = '1').
        </p>
        <p>Note: as far as the tape transport is concerned, a Write Check
          Reverse operation is identical to a Read Reverse operation.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>030</td>
      <td>Write<br>Forward</td>
      <td align="left">
        <p>The Write Forward operation reads data from memory and
          transfers the data to the Tape File while moving the tape in
          the forward direction (towards EOT). The status registers are
          updated during the operation as follows:
          <ul>
            <li>The Frame Counter is incremented for every byte written
	      from tape.
            </li>
            <li>The Word Counter is incremented by two for every word
	      written to memory.
            </li>
            <li>The Base Address is incremented by two for every word written
	      to memory.
            </li>
          </ul>
        </p>
        <p>Note: the number of bytes per word varies depending on the
          selected tape format and is usually  either 4 bytes-per-word
          or 5 bytes-per-word.
        </p>
        <p>The Read Forward operation terminates when any of the
          following conditions exist:
          <ol>
            <li>A Tape Mark is detected. In that case, assert Tape Mark
	      (MTDS[TM] = '1') and position the file just after the tape
	      mark, or
            </li>
            <li>An end-of-file is detected. In that case, assert
	      End-of-Tape (MTDS[EOT] = '1') and position the file at the
	      end-of-file, or
            </li>
            <li>The Frame Count Register (MTFC) increments to zero, or</li>
            <li>The Word Count Register (MTWC) increments to zero.</li>
          </ol>
        </p>
        <p>When completed, the Write Forward function asserts Drive Ready
          (MTDS[DRY] = '1').
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>034</td>
      <td>Read<br>Forward</td>
      <td align="left">
        <p>At the start of the Read Forward operation, the contents of the
          Frame Count Register is set to zero.
        </p>
        <p>The Read Forward operation reads data from the Tape File
          and transfers the data to memory while moving the tape in the
          forward direction (towards EOT). The status registers are
          updated during the operation as follows:
          <ul>
            <li>The Frame Counter is incremented for every byte read
	      from tape.
            </li>
            <li>The Word Counter is incremented by two for every word
	      written to memory.
            </li>
            <li>The Base Address is incremented by two for every word
	      written to memory.
            </li>
          </ul>
        </p>
        <p>Note: the number of bytes per word varies depending on the
          selected tape format and is usually either 4 bytes-per-word
          or 5 bytes-per-word.
        </p>
        <p>The Read Forward operation terminates when any of the following
          conditions exist:
          <ol>
            <li>A Tape Mark is detected. In that case, assert Tape Mark
	      (MTDS[TM] = '1') and position the file just after the tape
	      mark, or
            </li>
            <li>An end-of-file is detected. In that case, assert
	      End-of-Tape (MTDS[EOT] = '1') and position the file at the
	      end-of-file, or
            </li>
            <li>The Word Count Register (MTWC) increments to zero.</li>
          </ol>
        </p>
        <p>When completed, the Read Forward function asserts Drive Ready
          (MTDS[DRY] = '1') and the Frame Count Register contains the
          number of bytes (frames) read from the tape.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>037</td>
      <td>Read<br>Reverse</td>
      <td align="left">
        <p>At the start of the Read Read operation, the contents of the
          Frame Count Register is set to zero.
        </p>
        <p>The Read Reverse operation reads data from the Tape File and
          transfers the data to memory while moving the tape in the reverse
          direction (toward BOT). The status registers are updated during
          the operation as follows:
          <ul>
            <li>The Frame Counter is incremented for every byte read
	      from tape.
            </li>
            <li>The Word Counter is incremented by two for every word
	      written to memory.
            </li>
            <li>The Base Address is decremented by two for every word
	      written to memory.
            </li>
          </ul>
        </p>
        <p>Note: the number of bytes per word varies depending on the
          selected tape format and is usually either 4 bytes-per-word
          or 5 bytes-per-word.
        </p>
        <p>The Read Reverse operation terminates when any of the
          following conditions exist:
          <ol>
            <li>A Tape Mark is detected. In that case, assert Tape Mark
	      (MTDS[TM] = '1') and position the file just before the
	      tape mark, or
            </li>
            <li>A beginning-of-file is detected. In that case, assert
	      Beginning-of-Tape (MTDS[BOT] = '1') and position the file
	      at the beginning-of-file, or
            </li>
            <li>The Word Count Register (MTWC) increments to zero.</li>
          </ol>
        </p>
        <p>When completed, the Read Reverse function asserts Drive Ready
          (MTDS[DRY] = '1') and the Frame Count Register contains the number
          of bytes (frames) read from the tape.
        </p>
      </td>
    </tr>
  </tbody>
</table>

<h2>MT: Data Interface Register (MTDIR)</h2>

<p>
  The MTDIR is a KS10 FPGA register that allows the MT hardware to
  interact with the console processor.
</p>

<p>
  In the KS10 FPGA, the MT implementation is almost a client/server
  arrangement where the console processor performs all of the tape
  formatting and performs all of the file IO.
  The tape controller is implemented in the FPGA and makes file
  read/write requests of the console processor.
  The tape controller is the master. The console processor is slave.
</p>

<p>
  Tape formatting includes all of the conversion between bytes-in-a-file
  and 36-bit words.
</p>

<p>
  A general design rule, the bits in the MTDIR are either read-only
  or write-only. Some bits are listed as read/write but are really still
  exclusively read-only or write-only depending on the function being
  performed (or mode).
  This design eliminates the need for read/modify/write cycles and all
  the coherency issues that creates.
</p>

<table border="1" align="center">
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="350">
    <tr>
      <td colspan="5" align="center"><b>MT: Data Interface Register (MTDIR)</b></td>
    </tr> 
    <tr align="center">
      <th>Bits(s)</th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <th colspan="2" align="left">Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>63</td>
      <td>READ</td>
      <td>R</td>
      <td colspan="2" align="left">
        <p>Tape Read Mode</p>
        <p>READ is deprecated and should be ignored.</p>
      </td>
    </tr>
    <tr align="center">
      <td>62</td>
      <td>STB</td>
      <td>R/W</td>
      <td colspan="2" align="left">
        <p>Strobe</p>
        <p>During read functions, the console processor will provide
          tape data from a file to the Tape Controller by asserting
          data onto the DATA bits and then asserting STB. Alternately
          STB and DATA can be asserted simultaneously in a single atomic
          64-bit write operation, if that can be guaranteed. In this
          case, the Tape Controller automatically negates the STB
          signal once the data has been read. In read mode, the
          console processor cannot negate the STB signal once asserted.
        </p>
        <p>Note: Read functions include Read Forward, Read Reverse,
          Write Check Forward, and Write Check Reverse.
        </p>
        <p>During write functions, the Tape Controller will provide
          data to the console processor to write to a file, by asserting
          STB and asserting data on the DATA bits. When the console
          processor has read the data it should negate the STB signal.
          DATA should be ignored when STB is negated. In write mode,
          The console processor cannot assert STB.
        </p>
        <p>Note: The only write function is Write Forward.</p>
      </td>
    </tr>
    <tr align="center">
      <td>61</td>
      <td>INIT</td>
      <td>R</td>
      <td colspan="2" align="left">
        <p>Initialize</p>
        <p>INIT is deprecated and should be ignored.</p>
      </td>
    </tr>
    <tr align="center">
      <td>60</td>
      <td>READY</td>
      <td>R/W</td>
      <td colspan="2" align="left">
        <p>Ready</p>
        <p>The Tape Controller in the FPGA negates the READY bit to
          notify the console software to process a command. When the
          console software has completed the command, it asserts READY.
        </p>
        <p>Note: the console processor can only assert the READY bit.
          It cannot negate the READY bit.
        </p>
        <p>The MTDS[DRY] bit reflects the state of this bit.</p>
        <p>The MTCS1[GO] bit reflects the negated state of this bit.</p>
      </td>
    </tr>
    <tr align="center">
      <td>59</td>
      <td>INCFC</td>
      <td>W</td>
      <td colspan="2" align="left">
        <p>Increment Frame Counter</p>
        <p>The console processor should assert INCFC to notify the
          tape controller to increment the Frame Counter.
        </p>
        <p>The tape controller automatically negates the INCFC bit
          when the Frame Counter has been incremented.
        </p>
        <p>Negating the INCFC bit has no effect.</p>
        <p>Always read as '0'.</p>
      </td>
    </tr>
    <tr align="center">
      <td>58-56</td>
      <td>SS[2:0]</td>
      <td>R</td>
      <td colspan="2" align="left">
        <p>Slave select</p>
        <p>Writes ignored.</p>
        <p>SS reflects the contents of the MTTC[SS] register.</p>
      </td>
    </tr>
    <tr align="center">
      <td>55-53</td>
      <td>DEN[2:0]</td>
      <td>R</td>
      <td colspan="2" align="left">
        <p>Density</p>
        <p>Writes ignored.</p>
        <p>DEN reflects the contents of the MTTC[DEN] register.</p>
      </td>
    </tr>
    <tr align="center">
      <td>52-48</td>
      <td>FUN[4:0]</td>
      <td>R</td>
      <td colspan="2" align="left">
        <p>Function</p>
        <p>Writes ignored.</p>
        <p>FUN reflects the contents of the MTCS1[FUN] register.</p>
      </td>
    </tr>
    <tr align="center">
      <td>47-44</td>
      <td>FMT[3:0]</td>
      <td>R</td>
      <td colspan="2" align="left">
        <p>Format</p>
        <p>Writes ignored.</p>
        <p>FMT reflects the contents of the MTTC[FMT] register.</p>
      </td>
    </tr>
    <tr align="center">
      <td>43</td>
      <td>WCZ</td>
      <td>R</td>
      <td colspan="2" align="left">
        <p>Word Count is Zero</p>
        <p>Writes ignored.</p>
        <p>WCZ is asserted when the contents of the Word Count Register
          is zero.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>42</td>
      <td>FCZ</td>
      <td>W</td>
      <td colspan="2" align="left">
        <p>Frame Count is Zero</p>
        <p>Writes ignored.</p>
        <p>FCZ is asserted when the contents of the Frame Count Register
          is zero.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>41</td>
      <td>SETBOT</td>
      <td>W</td>
      <td colspan="2" align="left">
        <p>Set Beginning-of-Tape</p>
        <p>When SETBOT is asserted, the Beginning-of-Tape indication
          (MTDS[BOT]) will be asserted.
        </p>
        <p>Negating the SETBOT bit has no effect.</p>
        <p>Always read as '0'.</p>
      </td>
    </tr>
    <tr align="center">
      <td>40</td>
      <td>CLRBOT</td>
      <td>W</td>
      <td colspan="2" align="left">
        <p>Clear Beginning-of-Tape</p>
        <p>When CLRBOT is asserted, the Beginning-of-Tape indication
          (MTDS[BOT]) will be negated.
        </p>
        <p>Negating the CLRBOT bit has no effect.</p>
        <p>Always read as '0'.</p>
      </td>
    </tr>
    <tr align="center">
      <td>39</td>
      <td>SETEOT</td>
      <td>W</td>
      <td colspan="2" align="left">
        <p>Set End-of-Tape</p>
        <p>When SETEOT is asserted, the End-of-Tape indication
          (MTDS[EOT]) will be asserted.
        </p>
        <p>Negating the SETEOT bit has no effect.</p>
        <p>Always read as '0'.</p>
      </td>
    </tr>
    <tr align="center">
      <td>38</td>
      <td>CLREOT</td>
      <td>W</td>
      <td colspan="2" align="left">
        <p>Clear End-of-Tape</p>
        <p>When CLREOT is asserted, the End-of-Tape indication
          (MTDS[EOT]) will be negated.
        </p>
        <p>Negating the CLREOT bit has no effect.</p>
        <p>Always read as '0'.</p>
      </td>
    </tr>
    <tr align="center">
      <td>37</td>
      <td>SETTM</td>
      <td>W</td>
      <td colspan="2" align="left">
        <p>Set Tape Mark</p>
        <p>When SETTM is asserted, the Tape Mark indication
          (MTDS[TM]) will be asserted.
        </p>
        <p>Negating the SETTM bit has no effect.</p>
        <p>Always read as '0'.</p>
      </td>
    </tr>
    <tr align="center">
      <td>36</td>
      <td>CLRTM</td>
      <td>W</td>
      <td colspan="2" align="left">
        <p>Clear Tape Mark</p>
        <p>When CLRTM is asserted, the Tape Mark indication
          (MTDS[TM]) will be negated.
        </p>
        <p>Negating the CLRTM bit has no effect.</p>
        <p>Always read as '0'.</p>
      </td>
    </tr>
    <tr align="center">
      <td>35-0</td>
      <td>DATA[0:35]</td>
      <td>R/W</td>
      <td colspan="2" align="left">
        <p>Tape Data</p>
        <p>See operation of the STB bit above for a description of how
          to read and write to the DATA bits.
        </p>
        <p>During read operations, DATA is write-only. During write
          operations, DATA is read-only.
        </p>
        <p>The console processor performs all of the tape formatting
          which involves translating bytes on the tape into 36-bit
          PDP-10 words and vice-versa. The console processor supports
          the same formats that the DEC TM03 supports.
        </p>
        <p>Note: There is an endian swap in this register.</p>
      </td>
    </tr>
  </tbody>
</table>


<h2>MT: Timing Parameters</h2>

<p>
  The following timing parameters are extracted from the DSTUA
  diagnostic and apply to the TM03 attached to a TU77 only.
  Where possible, the design behind the timing parameters is documented.
</p>

<table border="1" align="center">
  <thead>
    <col width="100">
    <col width="100">
    <col width="550">
    <tr>
      <td colspan="3" align="center"><b>MT: Timing Parameters</b></td>
    </tr> 
    <tr align="center">
      <th>Parameter></th>
      <th>Tested<br>By<br>DSTUA</th>
      <th colspan="2">Requirement></th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>TIMOPW</td>
      <td>TST74</td>
      <td align="left">
        <p>OPI on write</p>
        <p>... shall be greater than 7 seconds and less than 9 seconds
          (8 seconds nominal)
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>TIMOPR</td>
      <td>TST74</td>
      <td align="left">
        <p>OPI on write</p>
        <p>... shall be greater than 7 seconds and less than 9 seconds
          (8 seconds nominal)
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>TIMWAB</td>
      <td>TST123</td>
      <td align="left">
        <p>Write Forward Startup Delay at BOT</p>
        <p>At BOT and when a Write Forward command is issued, the time
          between GO asserting and ACCL negating shall be greater than
          49.3 ms and less than 55.6 ms (52.5 ms nominal).
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>TIMWU</td>
      <td>TST123</td>
      <td align="left">
        <p>Write Forward Shutdown Time at BOT</p>
        <p>At BOT and when a Write Forward command is issued, the time
          between the Frame Counter overflow and SDWN asserted shall be
          greater than 1.97 ms and less than 2.33 ms (2.15 ms nominal).
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>TIMWE</td>
      <td>TST123</td>
      <td align="left">
        <p>Write Forward Settledown Time at BOT</p>
        <p>At BOT and when a Write Forward command is issued, the time
          between the SDWN is asserted until  SDWN is negated shall be
          greater than 8.93 ms and less than 18.8 ms (13.9 ms nominal).
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>TIMWAN</td>
      <td>TST124</td>
      <td align="left">
        <p>Write Forward Startup Delay not at BOT</p>
        <p>When not at BOT and when a Write Forward command is issued, the
          time between GO asserted and ACCL negating shall be greater
          than 2.96 ms and less than 3.44 ms (3.2 ms nominal).
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>TIMRAB</td>
      <td>TST125</td>
      <td align="left">
        <p>Read Forward Startup Delay at BOT</p>
        <p>At BOT and when a Read Forward command is issued, the time
          between GO asserted and ACCL negating shall be greater than
          5.66 ms and less than 7.34 ms (6.5 ms nominal).
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>TIMRFU</td>
      <td>TST125</td>
      <td align="left">
        <p>Read Forward Shutdown Time at BOT</p>
        <p>At BOT and when a Read Forward command is issued, the time
          between GO asserted and ACCL negating shall be greater
          than 474 us and less than 800 us (636 us nominal).
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>TIMRFE</td>
      <td>TST125</td>
      <td align="left">
        <p>Read Forward Settledown Time at BOT</p>
        <p>At BOT and when a Read Forward command is issued, the time
          between the SDWN is asserted until SDWN is negated shall be
          greater than 8.10 ms and less than 18.9 ms (13.5 ms nominal).
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>TIMRAN</td>
      <td>TST126</td>
      <td align="left">
        <p>Read Forward Startup Delay not at BOT</p>
        <p>When not at BOT and when a Read Forward command is issued, the
          time between asserting GO and ACCL negating shall be greater
          than 475 us and less than 775 us (625 us nominal).
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>TIMRRA</td>
      <td>TST127</td>
      <td align="left">
        <p>Read Reverse Startup Delay not at BOT</p>
        <p>When not at BOT and when a Read Reverse command is issued, the
          time between asserting GO and ACCL negating shall be greater
          than 475 us and less than 775 us (625 us nominal).
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>TIMRRU</td>
      <td>TST127</td>
      <td align="left">
        <p>Read Reverse Shutdown Time not at BOT</p>
        <p>When not at BOT and when a Read Reverse command is issued, the
          time between when the final Frame Counter value is reached and
          when SDWN is asserted shall be greater than 427 us and less than
          703 us (565 us nominal).
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>TIMRRE</td>
      <td>TST127</td>
      <td align="left">
        <p>Read Forward Settledown Time not at BOT</p>
        <p>When not at BOT and when a Read Reverse command is issued, the
          time between the SDWN is asserted until  SDWN is negated shall
          be greater than 8.1 ms and less than 18.9 ms (13.5 ms nominal).
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>TSTDFR</td>
      <td>TST130</td>
      <td align="left">
        <p>Forward to Reverse Turn Around Time</p>
        <p>When a Read Reverse command follows a Write Forward command, the
          time between the Write Forward command asserting DRY and the Read
          Reverse command negating ACCL shall be greater than 9.47 ms and
          less than 19.4 ms (14.4 ms nominal).
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>TIMDRF</td>
      <td>TST131</td>
      <td align="left">
        <p>Reverse to forward Turn Around Time</p>
        <p>When a Read Forward command follows a Read Reverse command, the
          time between the Read Reverse command asserting DRY and the Read
          Forward command negating ACCL shall be greater than 9.57 ms and
          less than 19.4 ms (14.5 ms nominal).
        </p>
      </td>
    </tr>
  </tbody>
</table>

<h2>MT: Console Processor Software</h2>

<p>
  The console processor performs tape file IO operations for the
  FPGA-based Tape Controller in a manner that is compatible with the
  SIMH ".tap" file format.
</p>

<p>
  There are some fundamental differences between how a tape drive stores
  information and how a tape file stores information on disk drive.
  The SIMH "*.tap" file format attempts to minimize those differences
  but some still exist.
  Some of these differences are described in the following sections.
</p>

<h3>MT: Beginning of Tape (BOT)</h3>

<p>
  On a 'real' tape transport, the BOT marker is a small strip of reflective
  tape which is affixed to the mylar side of the tape. The BOT marker should
  be located approximately 16 feet from the beginning of tape.  An optical
  sensor in the tape transport detects the BOT marker.
</p>

<p>
  The tape is defined to be at BOT when the file pointer is at the beginning
  of file; or when the value returned by ftell() is zero.
</p>

<h3>MT: End of Tape (EOT)</h3>

<p>
  The Magtape has two notions of EOT: the logical EOT and the physical EOT.<p>
  
<p>
  The logical EOT is a sequence two tape marks and is purely a magtape
  storage convention. As such, the logical EOT is not relevant to this
  FPGA hardware design.
</p>

<p>
  Similar to the BOT marker, the EOT marker on a 'real' tape transport is
  a small strip of reflective tape which is affixed to the mylar side of the
  tape. The EOT marker should be between 25 and 30 feet from the end of tape.
  An optical sensor in the tape transport detects the EOT marker.
</p>

<p>
  In this system where the Magtape is simulated using a file, the physical
  EOT is indicated on read forward operations at the end-of-file (EOF).
  When writes are performed, the end-of-file (and therefore physical EOT)
  can change without indication except when the file size becomes greater
  than the number of bytes that the tape can store.
  When this file size is exceeded, the physical EOT is indicated on both
  read and writes.
</p>

<p>
  The number of bytes that the tape can store (bytes per tape) is a
  function of the length of the tape (in feet) and the recording density
  (in bytes per inch).
  Common tape lengths were 800 feet, 2400 feet, and 3600 feet.
  This system supports recording density of 800 bytes per inch and 1600
  bytes per inch.
  For example, a 2400 foot tape formatted at 1600 BPI can store 46,080,000
  bytes.
</p>

<p>
  Write operations include Erase, Write Tape Mark, and Write Forward.
  Read forward operations include Space Forward, Write Check Forward,
  and Read Forward.
</p>

<p>
  When the ".tap" file is opened, the file is validated for correctness.
  This ensures that there is a logical EOT before the physical EOT - and
  therefore EOT is known.
</p>

<h2>MT: Tape Formatting</h2>

<p>
  The console processor performs all of the formatting normally associated
  with the <em>Bit Fiddler</em> section of the TM03 formatter.
</p>

<p>For now, only the TM03 functionality is implemented in the KS10 FPGA.</p>

<p>The following PDP-10 tape formats are supported by the TM02 and TM03:</p>

<h3>MT: Tape Format: PDP-10 Core Dump Format</h3>

<p>
  On a 9-track tape transport, the PDP-10 core dump format stores one
  36-bit word of data in five 8-bit frames (8 bit of data plus one bit
  of parity).
</p>

<p>
  On writes, the 4 low-order bits of the last frame are set to zero.
  On reads, the 4 low-order bits of the last frame are ignored.
</p>

<p>
  This tape format was supported by both the TM02 and TM03 and is
  supported by the KS10 FPGA.
</p>

<p align="center">
  <img src="images/mt/coredump_format.png"><br>
  <b>MT: Tape Format: PDP-10 Core Dump Format</b>
</p>

<h3>MT: Tape Format: PDP-10 Seven Track Format</h3>

<p>
  On a 7-track tape transport, the PDP-10 core dump format stores one
  36-bit word of data in six frames where each frame stores a 6 bits of
  data (plus one bit of parity).
</p>

<p>
  This tape format was only supported by the TM02 tape control unit and
  was only supported when the tape TM02 was attached to a 7-track tape
  transport.
</p>

<p>
  Because the KS10 FPGA only implements the TM03 tape control and 9 track
  tape transports, this tape format is not supported.
</p>

<p align="center">
  <img src="images/mt/7trk_format.png"><br>
  <b>MT: Tape Format: PDP-10 Seven Track Format</b>
</p>

<h3>MT: Tape Format: PDP-10 ASCII Format</h3>

<p>
  This format was also called "interchange" depending on the reference
  and was used for ANSI compliant ASCII interchange between the PDP-10 and
  8-bit byte-oriented machines.
</p>

<p>This format stores one 7-bit ASCII "byte" in each frame of the tape.</p>

<p>
  Bit 35 must be zero to conform to ANSI standards. Bit 35 (in a non-standard
  compliant use) is written into the high-order bit of the last frame of
  each word.
  The other high-order bits are set to zero on write operations.
  When the tape is read, all five high-order bits are ORed, and the result
  is stored in bit 35.
</p>

<p>
  This format is only supported by the TM02 tape control unit. The KS10
  FPGA only implements the TM03 and therefore this format is not implemented.
</p>

<p align="center">
  <img src="images/mt/ascii_format.png"><br>
  <b>MT: Tape Format: PDP-10 ASCII Format</b>
</p>

<h3>MT: Tape Format: PDP-10 Compatible Format</h3>

<p>
  This format is also sometimes called "compatibility", "compat",
  "normal", or "eight-bit" format depending on the reference.
</p>

<p>
  This format is compatible with any machine that reads and writes
  8-bit bytes and I believe generally replaced the PDP-10 ASCII mode
  format described above. The format transfers 32-bit words.
</p>

<p>
  When a read operation is performed, four 8-bit frames are read into
  each 36-bit word (left justified) with the remaining four low-order
  bits of the word set to zero. When a write operation is performed,
  the 32 high-order bits of the 36-bit word are written into four 8-bit
  frames (plus parity). The four low-order bits are ignored.
</p>

<p>
  This tape format was supported by both the TM03 and is supported by
  the KS10 FPGA.
</p>

<p align="center">
  <img src="images/mt/compat_format.png"><br>
  <b>MT: Tape Format: PDP-10 Compatible Format</b>
</p>

<h3>MT: Tape Format: PDP-11 Normal Tape Format</h3>

<p>The TM03 formatter used by the PDP-10 also supported the PDP-11.</p>

<p>
  In PDP-10 applications, this mode is not supported although it
  <em>does</em> raise a Format Error (MTER[FMTE] asserted) when selected.
  The Format Error is tested by DSTUA TST72.
</p>

<p>See MTTC[FMT[3:0]] and MTER[FMTE] bit descriptions.
  
  <h3>MT: Tape Format: PDP-15 Normal Tape</h3>
  
<p>
  The TM03 formatter used by the PDP-10 also supported the PDP-15.</p>

<p>
  In PDP-10 applications, this mode is not supported although it
  <em>does</em> raise a Format Error (MTER[FMTE] asserted) when selected.
  The Format Error is tested by DSTUA TST72.
</p>

<p>
  See MTTC[FMT[3:0]] and MTER[FMTE] bit descriptions.</p>

<h2>MT: RH11/TM03/TU45 Status</h2>

<h3>MT: Diagnostic Transcripts</h3>

<p>
  This section summarizes the results of executing the relevant diagnostic
  programs.
</p>

<h4>MT: DSTUA Basic Device Diagnostic Results</h4>

<pre>
  DECSYSTEM 2020 RH11-TM02/03-TU45/TU77 BASIC DEVICE DIAGNOSTIC (DSTUA)
  VERSION 0.3, SV=0.3, CPU#=2020, MCV=130, MCO=470, HO=0, KASW=003740 000000
  
  TTY SWITCH CONTROL ? - 0,S OR Y &lt;CR&gt; - <b>Y</b>
  
  LH SWITCHES <# OR ?> - <b>0</b>
    RH SWITCHES <# OR ?> - <b>400000</b>
      SWITCHES = 000000 400000
      
      MEMORY MAP =
      FROM     TO          SIZE/K
      00000000 03777777       1024
      
      SPECIFY TM (3=TM03,2=TM02,CR WILL TEST ALL ON-LINE DRIVES)
      
      CONFIGURATION:
      RH11#  3772440
      TM03#0  TU77 #'S:  0
      
      NOTE: ANY TAPES MOUNTED WRITE-ENABLED MAY BE WRITTEN ON.
      
      WHAT TEST (H&lt;CR&gt; FOR HELP): <b>&lt;CR&gt;</b>
      
      BASIC TEST
      
      BASIC TEST PART 1
      TST1
      TST2
      
      NOW TESTING TM03#0 USING TU77 SLAVE #0 ***********
      TST3
      TST4
      TST5
      TST6
      TST7
      TST10
      TST11
      TST12
      TST13
      TST13A
      TST13B
      TST13C
      TST13D
      TST13E
</pre>

<h4>MT: DSTUB Reliability Diagnostic Results</h4>

<p>
  The DSTUB diagnostics will run until it finds an EOT.
  I often shorten this test by loading a shorter tape;
  i.e., a tape this is shorter than 2400 feet.
</p>

<pre>
  DECSYSTEM 2020 RH11-TM02/03-TU16/TU45/TU77 RELIABILITY DIAGNOSTIC(DSTUB)
  VERSION 0.5, SV=0.3, CPU#=2020, MCV=130, MCO=470, HO=0, KASW=003740 000000
  
  TTY SWITCH CONTROL ? - 0,S OR Y &lt;CR&gt; - <b>Y</b>
  
  LH SWITCHES <# OR ?> - <b>0</b>
    RH SWITCHES <# OR ?> - <b>400000</b>
      SWITCHES = 000000 400000
      
      MEMORY MAP =
      FROM     TO          SIZE/K
      00000000 03777777       1024
      
      SPECIFY TM (3=TM03,2=TM02,CR WILL TEST ALL ON-LINE DRIVES)
      
      CONFIGURATION:
      RH11#  3772440
      TM03#0  TU77 #'S:  0
      SN= 0018.
      
      
      NOTE: ANY TAPES MOUNTED WRITE-ENABLED MAY BE WRITTEN ON.
      
      WHAT TEST (H&lt;CR&gt; FOR HELP):
      TYPE NUMBER OF PROGRAM PASSES (DECIMAL) (CR=INFINITE): <b>1</b>
      TST2
      1600BPI RELIABILITY TEST
      TM03/TU77 0/0   SN= 0018.
      
      TST3
      800BPI RELIABILITY TEST
      
      CURRENT TEST= 3;  CURRENT BUNCH= 1.;  STATISTICS:
      
      TM03/TU77 0/0 IN 1600BPI MODE
      RECORDS*        SERS*   HERS*   BS/DERS NR OF WDS*
      WRITE:  5106.           0.      0.      0.      10238195.
      RD FWD: 5104.           0.      0.      0.      10238195.
      RD REV: 5104.           0.      0.      0.      10238195.
      NO DEAD TRKS
      
      TM03/TU77 0/0 IN NRZI MODE
      RECORDS*        SERS*   HERS*   BS/DERS NR OF WDS*
      WRITE:  2585.           0.      0.      0.      5121560.
      RD FWD: 2583.           0.      0.      0.      5121560.
      RD REV: 2583.           0.      0.      0.      5121560.
      
      SMMON CMD -
      
</pre>

<h3>MT: Status</h3>

<p>The diagnostic status is summarized below:</p>

<pre>
  DIAGNOSTIC                                  Result
  ------------------------------------------------------------------------------ ------
  DECSYSTEM 2020 RH11-TM02/03-TU45/TU77 BASIC DEVICE DIAGNOSTIC (DSTUA)            <span style="color: #ff0000">Fail</span>
  DECSYSTEM 2020 RH11-TM02/03-TU16/TU45/TU77 RELIABILITY DIAGNOSTIC (DSTUB)      <span style="color: #00b050">Pass</span>
  
</pre>

<p>
  Click on the underlined <span style="color: #00b050"><u>Pass</u></span>/<span style="color: #ff0000"><u>Fail</u></span>
  issues links in the table above for more information regarding status.
</p>
