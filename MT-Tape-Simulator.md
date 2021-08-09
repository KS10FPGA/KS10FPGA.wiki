# TM02/TU45 (MT) Tape Simulator

This page is very preliminary.  I have no idea how or if I will implement a TM02/TU45 Massbus Device.

I suspect I will want to use the Linux Filesystem to serve files to the device with some kind of interface between Linux and
the FPGA-based controller.  The goal is to read and write standard 'SIMH' tapes without modification.

This SIMH Tape Format is documented at <a href="http://simh.trailing-edge.com/docs/simh_magtape.pdf">http://simh.trailing-edge.com/docs/simh_magtape.pdf</a> although this doesn't describe how 36-bit data is managed by the tape drive.


The TM02/TU45 is a Massbus tape drive system, consisting of a TM02 Tape Controller/Formatter and one or more TU45 Tape Transports. This
system reads and writes data in the industry standard Phase Encoded (PE) or Non-Return-to-Zero Inverted (NRZI) mode.

## Device Registers Summary

Each of the individual tape drives maintains its own state.  In this context, that device state includes everything that would normally be associated with the physical tape drive.  That device state includes the following registers:

<div>
  <div align="center">
    <table border="1">
      <thead>
        <col width="100">
        <col width="100">
        <col width="100">
        <col width="400">
        <tr>
          <td colspan="4"><p align="center"><strong>MT Device Registers</strong></p></td>
        </tr>
        <tr>
          <td><p align="center"><strong>Unibus Address</strong></p></td>
          <td><p align="center"><strong>TU Register Name</strong></p></td>
          <td><p align="center"><strong>R/W</strong></p></td>
          <td><p align="center"><strong>Register Description</strong></p></td>
        </tr>
      </thead>
      <tr>
        <td><p align="center">772440</p></td>
        <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/MT-Tape-Simulator#mt-control-and-status-1-register-mtcs1">MTCS1</a></p></td>
        <td><p align="center">R/W</p></td>
        <td><p align="left">Control and Status Register #1</p></td>
      </tr>
      <tr>
        <td><p align="center">772442</p></td>
        <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/RH11-Massbus-Controller#rh11-word-count-rhwc-register">MTWC</a></p></td>
        <td><p align="center">R/W</p></td>
        <td><p align="left">Word Count Register</p></td>
      </tr>
      <tr>
        <td><p align="center">772444</p></td>
        <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/RH11-Massbus-Controller#rh11-bus-address-rhba-register">MTBA</a></p></td>
        <td><p align="center">R/W</p></td>
        <td><p align="left">Bus Address Register</p></td>
      </tr>
      <tr>
        <td><p align="center">772446</p></td>
        <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/MT-Tape-Simulator#mt-frame-count-register-mtfc">MTFC</a></p></td>
        <td><p align="center">R/W</td>
        <td><p align="left">Frame Count Register</p></td>
      </tr>
      <tr>
        <td><p align="center">772450</p></td>
        <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/RH11-Massbus-Controller#rh11-control-and-status-2-rhcs2-register">MTCS2</a></p></td>
        <td><p align="center">R</p></td>
        <td><p align="left">Control and Status Register #2</p></td>
      </tr>
      <tr>
        <td><p align="center">772452</p></td>
        <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/MT-Tape-Simulator#mt-drive-status-register-mtds">MTDS</a></p></td>
        <td><p align="center">R</p></td>
        <td><p align="left">Drive Status Register</p></td>
      </tr>
      <tr>
        <td><p align="center">772454</p></td>
        <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/MT-Tape-Simulator#mt-error-1-register-mter">MTER</a></p></td>
        <td><p align="center">R/W</p></td>
        <td><p align="left">Error Register</p></td>
      </tr>
      <tr>
        <td><p align="center">772456</p></td>
        <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/MT-Tape-Simulator#mt-attention-summary-register-mtas">MTAS</a></p></td>
        <td><p align="center">R/W</p></td>
        <td><p align="left">Attention Summary Register</p></td>
      </tr>
      <tr>
        <td><p align="center">772460</p></td>
        <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/MT-Tape-Simulator#mt-character-check-register-mtcc">MTCC</a></p></td>
        <td><p align="center">R</p></td>
        <td><p align="left">Check Character Register</p></td>
      </tr>
      <tr>
        <td><p align="center">772462</p></td>
        <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/RH11-Massbus-Controller#rh11-data-buffer-rhdb-register">MTDB</a></p></td>
        <td><p align="center">R</p></td>
        <td><p align="left">Data Buffer Register</p></td>
      </tr>
      <tr>
        <td><p align="center">772464</p></td>
        <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/MT-Tape-Simulator#mt-maintenance-register-mtmr">MTMR</a></p></td>
        <td><p align="center">R/W</p></td>
        <td><p align="left">Maintenance Register</p></td>
      </tr>
      <tr>
        <td><p align="center">772466</p></td>
        <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/MT-Tape-Simulator#mt-drive-type-register-mtdt">MTDT</a></p></td>
        <td><p align="center">R</p></td>
        <td><p align="left">Drive Type Register</p></td>
      </tr>
      <tr>
        <td><p align="center">772470</p></td>
        <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/MT-Tape-Simulator#mt-serial-number-register-mtsn">MTSN</a></p></td>
        <td><p align="center">R</p></td>
        <td><p align="left">Serial Number Register</p></td>
      </tr>
      <tr>
        <td><p align="center">772472</p></td>
        <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/MT-Tape-Simulator#mt-tape-control-register-mttc">MTTC</a></p></td>
        <td><p align="center">R/W</p></td>
        <td><p align="left">Tape Control Register</p></td>
      </tr>
      <tr>
        <td><p align="center">772476</p></td>
        <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/MT-Tape-Simulator#mt-control-and-status-3-register-mtcsr3">MTCS3</a></p></td>
        <td><p align="center">R</p></td>
        <td><p align="left">Control/Status Register #3</p></td>
      </tr>
    </table>
  </div>
<div>

The MASSBUS Register addresses are summarized below. This is provided for reference only. In this implementation, the MASSBUS registers are decoded directly from the IO Bus address.

<div>
  <div align="center">
    <table border="1">
      <thead>
        <col width="100">
        <col width="100">
        <col width="200">
        <tr>
          <td colspan="3"><p align="center"><strong>Massbus Register Address Cross Reference</strong></p></td>
        </tr>
        <tr>
          <td><p align="center"><strong>Reg # (decimal)</strong></p></td>
          <td><p align="center"><strong>Reg # (octal)</strong></p></td>
          <td><p align="center"><strong>TU Register Name</strong></p></td>
        </tr>
      </thead>
      <tr>
        <td><p align="center">0</p></td>
        <td><p align="center">0</p></td>
        <td><p align="center">MTCS1</p></td>
      </tr>
      <tr>
        <td><p align="center">1</p></td>
        <td><p align="center">1</p></td>
        <td><p align="center">MTDS</td>
      </tr>
      <tr>
        <td><p align="center">2</p></td>
        <td><p align="center">2</p></td>
        <td><p align="center">MTER1</p></td>
      </tr>
      <tr>
        <td><p align="center">3</p></td>
        <td><p align="center">3</p></td>
        <td><p align="center">MTMR</p></td>
      </tr>
      <tr>
        <td><p align="center">4</p></td>
        <td><p align="center">4</p></td>
        <td><p align="center">MTAS</p></td>
      </tr>
      <tr>
        <td><p align="center">5</p></td>
        <td><p align="center">5</p></td>
        <td><p align="center">MTFC</p></td>
      </tr>
      <tr>
        <td><p align="center">6</p></td>
        <td><p align="center">6</p></td>
        <td><p align="center">MTDT</p></td>
      </tr>
      <tr>
        <td><p align="center">7</p></td>
        <td><p align="center">7</p></td>
        <td><p align="center">MTCC</p></td>
      </tr>
      <tr>
        <td><p align="center">8</p></td>
        <td><p align="center">10</p></td>
        <td><p align="center">MTSN</p></td>
      </tr>
      <tr>
        <td><p align="center">9</p></td>
        <td><p align="center">11</p></td>
        <td><p align="center">MTTC</p></td>
      </tr>
      <tr>
        <td><p align="center">13</p></td>
        <td><p align="center">15</p></td>
        <td><p align="center">MTER3</p></td>
      </tr>
    </table>
  </div>
</div>

## Register Set

### MT Control and Status #1 Register (MTCS1)

Some of the bits in the MTCS1 Register are implemented in the RH11 Controller and some bits are implemented in the MT Device.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/tuxx/cs1.png"></p>
<p align="center">MT Control and Status Register #1 (MTCS1)</p>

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
          <td colspan="5"><p align="center"><strong>MT Control and Status Register #1 (MTCS1) – IO Address 772440</strong></p></td>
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
          <td rowspan="23"><p align="center">5-1</p></td>
          <td rowspan="23"><p align="center">FUN[4:0]</p></td>
          <td rowspan="23"><p align="center">R/W</p></td>
          <td colspan="2">
            <p>Controller Function</p>
              <p>See the section entitled
                <a href="https://github.com/KS10FPGA/KS10FPGA/wiki/MT-Tape-Simulator#functions">
                Simulator Functions</a> for a description of these functions.</p>
              <p>FUN is only modified by writing to this field.</p>
              <p><em>FUN is NOT reset by either the IO Bridge Clear or Controller Clear.</em></p>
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
          <td><p>Unload</p></td>
        ​</tr>
        <tr>
          <td><p align="center">02</p></td>
          <td><p>Illegal function</p></td>
        ​</tr>
        <tr>
          <td><p align="center">03</p></td>
          <td><p>Rewind</p></td>
        ​</tr>
        <tr>
          <td><p align="center">04</p></td>
          <td><p>Drive Clear</p></td>
        ​</tr>
        <tr>
          <td><p align="center">05-07</p></td>
          <td><p>Illegal function</p></td>
        ​</tr>
        <tr>
          <td><p align="center">10</p></td>
          <td><p>Read-in Preset</p></td>
        ​</tr>
        <tr>
          <td><p align="center">11</p></td>
          <td><p>Illegal function</p></td>
        ​</tr>
        <tr>
          <td><p align="center">12</p></td>
          <td><p>Erase</p></td>
        ​</tr>
        <tr>
          <td><p align="center">13</p></td>
          <td><p>Write tape mark</p></td>
        </tr>
        <tr>
          <td><p align="center">14</p></td>
          <td><p>Space forward</p></td>
        </tr>
        <tr>
          <td><p align="center">15</p></td>
          <td><p>Space Reverse</p></td>
        </tr>
        <tr>
          <td><p align="center">16-23</p></td>
          <td><p>Illegal function</p></td>
        </tr>
        <tr>
          <td><p align="center">24</p></td>
          <td><p>Write check forward</p></td>
        </tr>
        <tr>
          <td><p align="center">25-26</p></td>
          <td><p>Illegal function</p></td>
        </tr>
        <tr>
          <td><p align="center">27</p></td>
          <td><p>Write check reverse</p></td>
        </tr>
        <tr>
          <td><p align="center">30</p></td>
          <td><p>Write forward</p></td>
        </tr>
        <tr>
          <td><p align="center">31-33</p></td>
          <td><p>Illegal function</p></td>
        </tr>
        <tr>
          <td><p align="center">34</p></td>
          <td><p>Read forward</p></td>
        </tr>
        <tr>
          <td><p align="center">35-36</p></td>
          <td><p>Illegal function</p></td>
        </tr>
        <tr>
          <td><p align="center">37</p></td>
          <td><p>Read reverse</p></td>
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

### MT Frame Count Register (MTFC)

The Frame Count Register counts tape events.

The Frame Count register is loaded with the two's complement of the number of frames to be written.

When the Frame Count register overflows to zero, the transfer terminates on the Slave Bus.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/tuxx/fc.png"></p>
<p align="center">MT Frame Register (MTFC)</p>

<div>
  <div align="center">
    <table border="1">
      <thead>
        <col width="100">
        <col width="100">
        <col width="100">
        <col width="450">
        <tr>
          <td colspan="4"><p align="center"><strong>MT Frame Count Register (MTFC) – IO Address 772446</strong></p></td>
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
          <td><p align="center">15-0</p></td>
          <td><p align="center">FC</p></td>
          <td><p align="center">R/W</p></td>
          <td>
            <p align="left">Frame Count.</p>
            <p>The Frame Count Register operates as follows:</p>
            <ul>
              <li>During a data transfer operation (read/write), this register is incremented each
                  time a tape character is transferred to or from the tape.</li>
              <li>During a space operation, this register is incremented each time a record is detected.</li>
            </ul>
            <p> The Frame Count register output may be read by the controller at any time; but the
                controller can only write into this register when the transport is not performing a
                space or data transfer (GO negated).</p>
            <p>Altered by writing.</p>
            <p>Cleared by TBD.</p>
            </p>
          </td>
        </tr>
      </tbody>
    </table>
  </div>
</div>

### MT Drive Status Register (MTDS)

This register reports the status of the tape drive

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/tuxx/ds.png"></p>
<p align="center">MT Drive Status Register (MTDS)</p>

<div>
  <div align="center">
    <table border="1">
      <thead>
        <col width="100">
        <col width="100">
        <col width="100">
        <col width="450">
        <tr>
          <td colspan="4"><p align="center"><strong>MT Drive Status Register (MTDS) – IO Address 772452</strong></p></td>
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
               <li>The tape transitions to “on-line” or “off-line” (i.e., MTDS[MOL]  changes state), or</li>
               <li>Go with Composite Error (MTDS[ERR]) asserted, or</li>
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
               <li>Writing a ‘1’ to the bit associated with this drive in the Attention Summary (MTAS) pseudo register, or</li>
               <li>Writing to MTCS1 under the following conditions:</li>
               <ol>
                 <li>Go-bit (MTCS1[GO]) asserted, and
                 <li>No Parity Error (MTCS2[PAT] negated), and
                 <li>No Composite Error (MTDS[ERR] negated)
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
             ERR is asserted if any bits in MTER1, MTER2, or MTER3 are set.  This bit is combinationally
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
             On a 'real' tape drive, this would be controlled by a switch on the tape drive.
             In the KS10 FPGA, this is controlled by the RH11 Console Control Register which allows
             the operator to write protect the tape drive.
            </p>
        </tr>
        <tr>
          <td><p align="center">10</p></td>
          <td><p align="center">EOT</p></td>
          <td><p align="center">R</p></td>
          <td>
            <p align="left">
             End of Tape<br>
             FIXME: LST is asserted when the last addressable sector has been read or written.<br>
             FIXME: LST is negated when RPDA is written
            </p>
          </td>
        </tr>
        <tr>
          <td><p align="center">9</p></td>
          <td><p align="center">-</p></td>
          <td><p align="center">R</p></td>
          <td>
            <p align="left">
            <p>Writes ignored.</p>
            <p>Always read as zero.</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">8</p></td>
          <td><p align="center">DPR</p></td>
          <td><p align="center">R</p></td>
          <td>
            <p align="left">
             Drive Present<br>
             On a 'real' tape drive, this would be controlled by the tape drive.
             In the KS10 FPGA, this is controlled by the RH11 Console Control Register which allows
             the operator to take tape drive offline.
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
          <td><p align="center">SSC</p></td>
          <td><p align="center">R</p></td>
          <td>
            <p>Slave Status Change</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">5</p></td>
          <td><p align="center">PES</p></td>
          <td><p align="center">R</p></td>
          <td>
            <p>Phase Encoded Status<p>
          </td>
        </tr>
        <tr>
          <td><p align="center">4</p></td>
          <td><p align="center">SDWM</p></td>
          <td><p align="center">R</p></td>
          <td>
            <p>Slowing Down</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">3</p></td>
          <td><p align="center">IDB</p></td>
          <td><p align="center">R</p></td>
          <td>
            <p>Identification Burst</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">2</p></td>
          <td><p align="center">TM</p></td>
          <td><p align="center">R</p></td>
          <td>
            <p>Tape Mark</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">1</p></td>
          <td><p align="center">BOT</p></td>
          <td><p align="center">R</p></td>
          <td>
            <p>Beginning of Tape</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">0</p></td>
          <td><p align="center">SLA</p></td>
          <td><p align="center">R</p></td>
          <td>
            <p>Slave Attention</p>
            <p>Set by a selected slave which requires attention due to coming on-line.</p>
            <p>SLA is cleared by asserting <em>Drive Clear (RHCS1[CLR] / MTCS1[CLR])</em> or asserting <em>IO Bridge Clear (UBASR[INI])</em>.
          </td>
        </tr>
      </tbody>
    </table>
  </div>
</div>

### MT Error #1 Register (MTER)

This register contains the error status of the addressed drive.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/tuxx/er.png"></p>
<p align="center">MT Error Register (MTER)</p>

<div>
  <div align="center">
    <table border="1">
      <thead>
        <col width="100">
        <col width="100">
        <col width="100">
        <col width="450">
        <tr>
          <td colspan="4"><p align="center"><strong>MT Error Register (MTER) – IO Address 772454</strong></p></td>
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
          <td><p align="center">COR/<br>CRC</p></td>
          <td><p align="center">R</p></td>
          <td>
            <p>Correctable Data/CRC Error</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">14</p></td>
          <td><p align="center">UNS</p></td>
          <td><p align="center">R</p></td>
          <td>
            <p>Unsafe</p>
            <p>Not implemented.</p>
            <p>Writes ignored.</p>
            <p>Always read as zero.</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">13</p></td>
          <td><p align="center">OPI</p></td>
          <td><p align="center">R/W</p></td>
          <td>
            <p>Operation Incomplete</p>
              OPI is implemented only as necessary to pass certain diagnostic tests.<br>
              OPI is asserted under the following conditions:
              <ol>
                <li>Writing a '1' to OPI, or </li>
                <li>OPI is asserted in Diagnostic Mode (RPMR[DMD] asserted) when a search operation
                or an search associated with a read or write operation is performed and three Diagnostic
                Index Pulses have been created (RPMR[DIND] asserted).  On a tape drive this would indicate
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
            <p>Drive Timing Error</p>
            <p>
              DTE is implemented only as necessary to pass certain diagnostic tests.<br>
              DTE is asserted under the following conditions:
              <ol>
                <li>Writing a '1' to DTE, or </li>
                <li>OPI is asserted in Diagnostic Mode (RPMR[DMD] asserted) when a sector
                    pulse is created (RPMR[DIND] asserted) during a data transfer.
              </ol>
              DTEis negated under the following conditions:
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
              WLE is assserted by executing a Write Command on a write protected drive.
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
                 <li>Modifying any register (except MTAS or MTMR) when the unit is not ready; i.e., MTDS[DRY] is negated.</li>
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
                 <li>Executing any function other than “Drive Clear” with Composite Error (MTDS[ERR]) asserted.</li>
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

### MT Attention Summary Register (MTAS)

The Attention Summary Pseudo Register allows the program to examine or modify the status of all tape drives in a single operation.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/tuxx/as.png"></p>
<p align="center">MT Attention Summary Register (MTAS)</p>

<div>
  <div align="center">
    <table border="1">
      <thead>
        <col width="100">
        <col width="100">
        <col width="100">
        <col width="450">
        <tr>
          <td colspan="4"><p align="center"><strong>MT Attention Summary (MTAS) – IO Address 772456</strong></p></td>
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
          <td>
            <p>Writes ignored.</p>
            <p>Always read as zero.</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">7</p></td>
          <td><p align="center">ATA7</p></td>
          <td><p align="center">R/W</p></td>
          <td>
            <p align="left">
              Attention Active on Tape 7<br>
              ATA7 reflects value of Tape 7's MTDS[ATA].<br>
              ATA7 is negated by writing 1 to Tape 7's MTDS[ATA].
           </p>
         </td>
       </tr>
        <tr>
          <td><p align="center">6</p></td>
          <td><p align="center">ATA6</p></td>
          <td><p align="center">R/W</p></td>
          <td>
            <p align="left">
              Attention Active on Tape 6<br>
              ATA6 reflects value of Tape 6's MTDS[ATA].<br>
              ATA6 is negated by writing 1 to Tape 6's MTDS[ATA].
           </p>
         </td>
       </tr>
        <tr>
          <td><p align="center">5</p></td>
          <td><p align="center">ATA5</p></td>
          <td><p align="center">R/W</p></td>
          <td>
            <p align="left">
              Attention Active on Tape 5<br>
              ATA5 reflects value of Tape 5's MTDS[ATA].<br>
              ATA5 is negated by writing 1 to Tape 5's MTDS[ATA].
           </p>
         </td>
       </tr>
        <tr>
          <td><p align="center">4</p></td>
          <td><p align="center">ATA4</p></td>
          <td><p align="center">R/W</p></td>
          <td>
            <p align="left">
              Attention Active on Tape 4<br>
              ATA4 reflects value of Tape 4's MTDS[ATA].<br>
              ATA4 is negated by writing 1 to Tape 4's MTDS[ATA].
           </p>
         </td>
       </tr>
        <tr>
          <td><p align="center">3</p></td>
          <td><p align="center">ATA3</p></td>
          <td><p align="center">R/W</p></td>
          <td>
            <p align="left">
              Attention Active on Tape 3<br>
              ATA3 reflects value of Tape 3's MTDS[ATA].<br>
              ATA3 is negated by writing 1 to Tape 3's MTDS[ATA].
           </p>
         </td>
       </tr>
        <tr>
          <td><p align="center">2</p></td>
          <td><p align="center">ATA2</p></td>
          <td><p align="center">R/W</p></td>
          <td>
            <p align="left">
              Attention Active on Tape 2<br>
              ATA2 reflects value of Tape 2's MTDS[ATA].<br>
              ATA2 is negated by writing 1 to Tape 2's MTDS[ATA].
           </p>
         </td>
       </tr>
        <tr>
          <td><p align="center">1</p></td>
          <td><p align="center">ATA1</p></td>
          <td><p align="center">R/W</p></td>
          <td>
            <p align="left">
              Attention Active on Tape 1<br>
              ATA1 reflects value of Tape 1's MTDS[ATA].<br>
              ATA1 is negated by writing 1 to Tape 1's MTDS[ATA].
           </p>
         </td>
       </tr>
        <tr>
          <td><p align="center">0</p></td>
          <td><p align="center">ATA0</p></td>
          <td><p align="center">R/W</p></td>
          <td>
            <p align="left">
              Attention Active on Tape 0<br>
              ATA0 reflects value of Tape 0's MTDS[ATA].<br>
              ATA0 is negated by writing 1 to Tape 0's MTDS[ATA].
           </p>
         </td>
       </tr>
      </tbody>
    </table>
  </div>
</div>

### MT Character Check Register (MTCC)

The check character register is a nine-bit, read-only register that permits the programmer to check the validity of a data transfer.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/tuxx/cc.png"></p>
<p align="center">MT Character Check (MTCC)</p>

<div>
  <div align="center">
    <table border="1">
      <thead>
        <col width="100">
        <col width="100">
        <col width="100">
        <col width="450">
        <tr>
          <td colspan="4"><p align="center"><strong>MT Character Check (MTCC) – IO Address 772460</strong></p></td>
        </tr>
        <tr>
          <td><p align="center"><strong>Bit(s)</strong></p></td>
          <td><p align="center"><strong>Mnemonic</strong></p></td>
          <td><p align="center"><strong>R</strong></p></td>
          <td><p align="center"><strong>Description</strong></p></td>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td><p align="center">15-9</p></td>
          <td><p align="center">-</p></td>
          <td><p align="center">R</p></td>
          <td>
            <p>Reserved.</p>
            <p>Writes ignored.</p>
            <p>Always read as zero.</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">8</p></td>
          <td><p align="center">CRCP<br>DTP</p></td>
          <td><p align="center">R</p></td>
          <td>
            <p>CRC Parity<br>Dead Track Parity</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">7-0</p></td>
          <td><p align="center">CRC<br>DT</p></td>
          <td><p align="center">R</p></td>
          <td>
            <p>CRC Data<br>Dead Track Data</p>
          </td>
        </tr>
      </tbody>
    </table>
  </div>
</div>


### MT Maintenance Register (MTMR)

The maintenance register is implemented as much as is required to pass diagnostic tests.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/tuxx/mr.png"></p>
<p align="center">MT Maintenance Register (MTMR)</p>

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
          <td colspan="5"><p align="center"><strong>MT Maintenance Register (MTMR) – IO Address 772464</strong></p></td>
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
          <td><p align="center">15-7</p></td>
          <td><p align="center">MDF[8:0]</p></td>
          <td><p align="center">R/W</p></td>
          <td colspan="2"><p>Maintenance Data Field</p></td>
        </tr>
        <tr>
          <td><p align="center">6</p></td>
          <td><p align="center">BPICLK</p></td>
          <td><p align="center">R</p></td>
          <td colspan="2">
            <p>200 BPI Clock</p>
            <p>Writes ignored</p>
            <p>Note: The TU45 transport seems to write at 75<br>
               inches per second.  This implies that the clock is 15 KHz.</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">5</p></td>
          <td><p align="center">MC</p></td>
          <td><p align="center">R</p></td>
          <td colspan="2">
            <p>Maintenance Clock</p>
         </td>
        </tr>
        <tr>
          <td rowspan="15"><p align="center">4-1</p></td>
          <td rowspan="15"><p align="center">MOP[3:0]</p></td>
          <td rowspan="15"><p align="center">R/W</p></td>
          <td colspan="2"><p align="center"><strong>Maintenance Opcode</strong></p></td>
        </tr>
        <tr>
        <tr>
           <td><p align="center"><strong>Op Code<br>(Octal)</strong></p></td>
           <td><p align="center"><strong>Remarks</strong></p></td>
        </tr>
        <tr>
           <td><p align="center">00</p></td>
           <td><p>No OP</p></td>
        </tr>
        <tr>
           <td><p align="center">01</p></td>
           <td><p>Interchange Read</p></td>
        </tr>
        <tr>
           <td><p align="center">02</p></td>
           <td><p>Even Parity</p></td>
        </tr>
        <tr>
           <td><p align="center">03</p></td>
           <td><p>Data Wraparound, Global</p></td>
        </tr>
        <tr>
           <td><p align="center">04</p></td>
           <td><p>Data Wraparound, Partial</p></td>
        </tr>
        <tr>
           <td><p align="center">05</p></td>
           <td><p>Data Wraparound, Formatter Write</p></td>
        </tr>
        <tr>
           <td><p align="center">06</p></td>
           <td><p>Data Wraparound, Formatter Read</p></td>
        </tr>
        <tr>
           <td><p align="center">07</p></td>
           <td><p>Cripple Reception of OCC</p></td>
        </tr>
        <tr>
           <td><p align="center">10</p></td>
           <td><p>Suppress CRC check in NRZI mode.<br>Suppress detection of data in logical track 1 in PE mode.</p></td>
        </tr>
        <tr>
           <td><p align="center">11</p></td>
           <td><p>Set Bit-5 of tape date in NRZI mode.<br>Suppress detection of data in logical track 1 and 2 in PE mode.</p></td>
        </tr>
        <tr>
           <td><p align="center">12</p></td>
           <td><p>Maintenance Mode End of Record.</p></td>
        </tr>
        <tr>
           <td><p align="center">13</p></td>
           <td><p>Invert Bit-1 of preamble and postamble in PE mode.</p></td>
        </tr>
        <tr>
          <td><p align="center">0</p></td>
          <td><p align="center">MM</p></td>
          <td><p align="center">R/W</p></td>
          <td colspan="2">
            <p>Maintenance Mode</p>
          </td>
        </tr>
      </tbody>
    </table>
  </div>
</div>


### MT Drive Type Register (MTDT)

This register indicates the type of tape drive that is connected to the controller.

The information in the table below was extracted from the DSTUA diagnostic.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/tuxx/dt.png"></p>
<p align="center">MT Drive Type Register (MTDT)</p>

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
          <td><p align="center">15</td>
          <td><p align="center">NSA</td>
          <td><p align="center">R</td>
          <td><p align="center">All</td>
          <td>
             <p>Not Sector Addressed</p>
             <p>Writes Ignored.</p>
             <p>Always read as 1.</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">14</td>
          <td><p align="center">TAP</td>
          <td><p align="center">R</td>
          <td><p align="center">All</td>
          <td>
             <p>Tape Transport</p>
             <p>Writes Ignored.</p>
             <p>Always read as 1.</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">13</td>
          <td><p align="center">MOH</td>
          <td><p align="center">R</td>
          <td><p align="center">All</td>
          <td>
             <p>Moving Head</p>
             <p>Writes Ignored.</p>
             <p>Always read as 0.</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">12</td>
          <td><p align="center">7CH</td>
          <td><p align="center">R</td>
          <td><p align="center">All</td>
          <td>
             <p>7 Channel</p>
             <p>Writes Ignored.</p>
             <p>Always read as 0 for a TU45.</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">11</td>
          <td><p align="center">DRQ</td>
          <td><p align="center">R</td>
          <td><p align="center">All</td>
          <td>
             <p>Drive Request Required.</p>
             <p>Writes Ignored.</p>
             <p>Always negated to indicate a single port device.</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">10</td>
          <td><p align="center">SPR</td>
          <td><p align="center">R</td>
          <td><p align="center">All</td>
          <td>
             <p>Slave Present</p>
             <p>Writes Ignored.</p>
             <p>SPR is asserted after the transport is powered-up and the selection code has been written tot he MTCC register; otherwise negated.</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">9-6</td>
          <td><p align="center">-</td>
          <td><p align="center">R</td>
          <td><p align="center">All</td>
          <td>
             <p>Reserved</p>
             <p>Writes Ignored.</p>
             <p>Always read as 0.</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">5</td>
          <td><p align="center">FMT</td>
          <td><p align="center">R</td>
          <td><p align="center">All</td>
          <td>
             <p>Formatter Type</p>
             <p>Writes Ignored.</p>
             <p>This bit is asserted for a TM03 and negated for a TM02.</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">4</td>
          <td><p align="center">-</td>
          <td><p align="center">R</td>
          <td><p align="center">All</td>
          <td>
             <p>Reserved</p>
             <p>Writes Ignored.</p>
             <p>Always read as 0.</p>
          </td>
        </tr>
        <tr>
          <td rowspan="8"><p align="center">3-0</p></td>
          <td rowspan="8"><p align="center">DT</p></td>
          <td rowspan="8"><p align="center">R</p></td>
          <td><p align="center">10</td>
          <td><p align="left">Unknown.</td>
        </tr>
        <tr>
          <td><p align="center">11</td>
          <td><p align="left">TU16</td>
        </tr>
        <tr>
          <td><p align="center">12</td>
          <td><p align="left">TU45</td>
        </tr>
        <tr>
          <td><p align="center">13</td>
          <td><p align="left">Unknown</td>
        </tr>
        <tr>
          <td><p align="center">14</td>
          <td><p align="left">TU77</td>
        </tr>
        <tr>
          <td><p align="center">15</td>
          <td><p align="left">Unknown</td>
        </tr>
        <tr>
          <td><p align="center">16</td>
          <td><p align="left">Unknown</td>
        </tr>
        <tr>
          <td><p align="center">17</td>
          <td><p align="left">Unknown</td>
        </tr>
      </tbody>
    </table>
  </div>
</div>

### MT Serial Number Register (MTSN)

The MTSN register reports the Serial Number of the tape drive.  The Serial Number is hardwired to the tape drive number. The values implemented in the FPGA are the same values that SIMH uses.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/tuxx/sn.png"></p>
<p align="center">MT Serial Number Register (MTSN)</p>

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
          <td colspan="5"><p align="center"><strong>MT Serial Number Register (MTSN) – IO Address 772470</strong></p></td>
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
          <td><p align="left">000031</td>
        </tr>
        <tr>
          <td><p align="center">1</td>
          <td><p align="left">000032</td>
        </tr>
        <tr>
          <td><p align="center">2</td>
          <td><p align="left">000033</td>
        </tr>
        <tr>
          <td><p align="center">3</td>
          <td><p align="left">000034</td>
        </tr>
        <tr>
          <td><p align="center">4</td>
          <td><p align="left">000035</td>
        </tr>
        <tr>
          <td><p align="center">5</td>
          <td><p align="left">000036</td>
        </tr>
        <tr>
          <td><p align="center">6</td>
          <td><p align="left">000037</td>
        </tr>
        <tr>
          <td><p align="center">7</td>
          <td><p align="left">000040</td>
        </tr>
      </tbody>
    </table>
  </div>
</div>

### MT Tape Control Register (MTTC)

An MT drive has the ability to offset its heads off of the track centerline in either direction.  This would have been useful to read data of a tape drive where the head position was uncalibrated or where the tape had become damaged.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/tuxx/tc.png"></p>
<p align="center">MT Tape Control Register (MTTC)</p>
<div>
  <div align="center">
    <table border="1">
      <thead>
        <col width="100">
        <col width="100">
        <col width="100">
        <col width="450">
        <tr>
          <td colspan="4"><p align="center"><strong>MT Tape Control Register (MTTC) – IO Address 772472</strong></p></td>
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
              Not implemented. A real tape would use this to verify head alignment.<br>
              Writes ignored. Always read as zero.<br>
              SCG is masked/ignored by diagnostics.<br>
              Note: The document “RP04 Moving Head Tape Subsystem Maintenance Manual” (DEC-11-HRJPA-B-D) says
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
              In Diagnostic Mode (RPMR[DMD] asserted), FMT22 controls whether the tape is configured for 16-bit or 18-bit operation.<br>
              When FMT22 is negated, the tape drive and controller is configured for 18-bit operation.
              When FMT22 is asserted, the tape drive and controller is configured for 16-bit operation.<br>
              Regardless of the settings when not in Diagnostic Mode, the tape drive always operates in 18-bit mode.<br>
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

### MT Bus Address External Register (MTBAE)


<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/tuxx/bae.png"></p>
<p align="center">MT Bus Address External Register (MTBAE)</p>

<div>
  <div align="center">
    <table border="1">
      <thead>
        <col width="100">
        <col width="100">
        <col width="100">
        <col width="450">
        <tr>
          <td colspan="4"><p align="center"><strong>MT Bus Address External (MTBAE) – IO Address 772474</strong></p></td>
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

### MT Control and Status #3 Register (MTCSR3)

This register contains the current head position.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/tuxx/csr3.png"></p>
<p align="center">MT Control and Status #3 Register (MTCSR3)</p>

<div>
  <div align="center">
    <table border="1">
      <thead>
        <col width="100">
        <col width="100">
        <col width="100">
        <col width="450">
        <tr>
          <td colspan="4"><p align="center"><strong>MT Control and Status #3 Register (MTCSR3) – IO Address 772476</strong></p></td>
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
              however, the actual RP06 head does not move.  This causes the controller and tape to become
              “unsynchronized”. This behavior is tested by DSRPA TEST-270. Exiting Diagnostic Mode and
              executing a Recalibrate function restores synchronization.
            </p>
          </td>
        </tr>
      </tbody>
    </table>
  </div>
</div>

# Functions

The TWU45 can execute the following commands:

<div>
  <div align="center">
    <table border="1">
      <thead>
        <col width="100">
        <col width="100">
        <col width="550">
        <tr>
          <td colspan="3"><p align="center"><strong>Command Function Codes</strong></p></td>
        </tr>
        <tr>
          <td><p align="center"><strong>Function Code<br>(Octal)</strong></p></td>
          <td><p align="center"><strong>Operation</strong></p></td>
          <td><p align="center"><strong>Description</strong></p></td>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td><p align="center">0</p></td>
          <td><p align="center">No Op</p></td>
          <td>
            <p>No tape motion or status change occurs in the selected slave.</p>
            <p>Executing a No Op does the following:</p>
            <ul>
              <li>Sets Drive Ready (MTDS[DRY]) immediately.</li>
              <li>Clears GO (MTCSR1[GO]) immediately.</li>
            </ul>
          </td>
        </tr>
        <tr>
          <td><p align="center">01</p></td>
          <td><p align="center">Unload</p></td>
          <td>
            <p>Initiates a rewind on selected transport, places it off-line, and unloads tape.</p>
            <p>When initiated, the Unload function does the following:</p>
            <ul>
              <li>Sets Drive Ready (MTDS[DRY]), and</li>
              <li>Sets Slave Attention (MTDS[SLA], and</li>
              <li>Sets Slave Status Change (MDTS[SSC]), and</li>
              <li>Sets Attention Active (MTDS[ATA]).</li>
            </ul>
            <p>Rewind clears GO (CSR1[GO]) when completed.</p>
            <p>Note: Operator intervention is required to bring the slave back ONLINE.</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">02</p></td>
          <td><p align="center">Rewind</p></td>
          <td>
            <p>Rewinds to the Beginning-of-Tape (BOT) marker on selected transport.</p>
            <p>When the rewind function is initiated, the function:</p>
            <ul>
              <li>Sets Data Ready (MTDS[DRY]), and</li>
              <li>Sets Positioning in Progress (MTDS[PIP]), and</li>
              <li>Sets Attention Active (MTDS[ATA])</li>
            </ul>
            <p>When the BOT marker is found, the function:</p>
            <ul>
              <li>Sets Slave Status Change (MDTS[SSC]), and</li>
              <li>Clears Positioning in Progress (MTDS[PIP]).</li>
            </ul>
            <p>The Rewind function causes two interrupts:</p>
            <ul>
              <li>Rewind underway, and</li>
              <li>Slave Status Change when BOT is found.</li>
            </ul>
          </td>
        </tr>
        <tr>
          <td><p align="center">04</p></td>
          <td><p align="center">Drive Clear</p></td>
          <td>
            <p>Resets all TMO2 and the selected transport devices only.
               This does not affect unselected transport devices.</p>
            <p>The Drive Clear function clears GO (CSR1[GO]) immediately.</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">12</p></td>
          <td><p align="center">Erase</p></td>
          <td>
            <p>Erases approximately 3 inches of tape.</p>
            <p>When completed, Erase does the following:</p>
            <ul>
              <li>Sets Attention Active (MTDS[ATA]), and</li>
              <li>Clears GO (MTCSR1[GO]).</p>
            </ul>
          </td>
        </tr>
        <tr>
          <td><p align="center">13</p></td>
          <td><p align="center">Write Tape Mark</p></td>
          <td>
            <p>Writes a special tape mark on the selected transport.<p>
            <p>When completed, Write Tape Mark does the following:</p>
            <ul>
              <li>Sets Attention Active (MTDS[ATA]), and</li>
              <li>Clears GO (MTCSR1[GO]).</p>
            </ul>
          </td>
        </tr>
        <tr>
          <td><p align="center">14</p></td>
          <td><p align="center">Space Forward</p></td>
          <td>
            <p>Moves the tape forward (toward EOT) on the selected transport over the number of records
               specified by the Frame Count register. This function aborts if a Tape Mark or End-Of-Tape
                indication is detected prior to specified frame count.</p>
            <p>When completed, the Space Forward function:</p>
            <ul>
              <li>Sets Attention Active (MTDS[ATA]), and</li>
              <li>Clears GO (MTCSR1[GO]).</p>
            </ul>
          </td>
        </tr>
        <tr>
          <td><p align="center">14</p></td>
          <td><p align="center">Space Reverse</p></td>
          <td>
            <p>Moves the tape reverse(toward BOT) on the selected transport over the number
               of records specified by the Frame Count register. This function aborts if a
               Tape Mark or Beginning-Of-Tape indication is detected prior to specified frame count.</p>
            <p>When completed, the Space Reverse function:</p>
            <ul>
              <li>Sets Attention Active (MTDS[ATA]), and</li>
              <li>Clears GO (MTCSR1[GO]).</p>
            </ul>
          </td>
        </tr>
        <tr>
          <td><p align="center">24</p></td>
          <td><p align="center">Write Check Forward</p></td>
          <td>
            <p>Does a word-by-word comparison of specified memory locations with the tape record
               read from tape in the forward direction. The Record Length is set by Frame Count register.</p>
            <p>When completed, the Write Check Forward function clears MTCSR1[GO].</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">27</p></td>
          <td><p align="center">Write Check Reverse</p></td>
          <td>
            <p>Does a word-by-word comparison of specified memory locations with
               the tape record read from tape in the reverse direction. The Record
               Length is set by Frame Count register.</p>
            <p>When completed, the Write Check Reverse function clears MTCSR1[GO].</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">30</p></td>
          <td><p align="center">Write Forward</p></td>
          <td>
            <p>Writes one tape record on the selected transport in the forward
               direction. The Record Length is set by Frame Count register.</p>
            <p>When completed, the Write Forward function clears MTCSR1[GO].</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">34</p></td>
          <td><p align="center">Read Forward</p></td>
          <td>
            <p>Reads one tape record on the selected transport in the forward
              direction. The Record Length is set by Frame Count register.</p>
            <p>When completed, the Read Forward function clears MTCSR1[GO].</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">37</p></td>
          <td><p align="center">Read Reverse</p></td>
          <td>
            <p>Reads one tape record from the selected transport in the reverse
               direction. The Record Length is set by Frame Count register.</p>
            <p>When completed, the Read Forward function clears MTCSR1[GO].</p>
          </td>
        </tr>
      </tbody>
    </table>
  </div>
</div>

## Status

<pre>
Don't ask...
</pre>