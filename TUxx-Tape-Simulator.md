# TUxx Tape Simulator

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
          <td colspan="4"><p align="center"><strong>TUxx Device Registers</strong></p></td>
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
        <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/TUxx-Tape-Simulator#tuxx-control-and-status-1-register-mtcs1">MTCS1</a></p></td>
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
        <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/TUxx-Tape-Simulator#tuxx-frame-count-register-mtfc">MTFC</a></p></td>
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
        <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/TUxx-Tape-Simulator#tuxx-drive-status-register-rpds">MTDS</a></p></td>
        <td><p align="center">R</p></td>
        <td><p align="left">Drive Status Register</p></td>
      </tr>
      <tr>
        <td><p align="center">772454</p></td>
        <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/TUxx-Tape-Simulator#tuxx-error-register-mter">MTER</a></p></td>
        <td><p align="center">R/W</p></td>
        <td><p align="left">Error Register</p></td>
      </tr>
      <tr>
        <td><p align="center">772456</p></td>
        <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/TUxx-Tape-Simulator#tuxx-attention-summary-register-mtas">MTAS</a></p></td>
        <td><p align="center">R/W</p></td>
        <td><p align="left">Attention Summary Register</p></td>
      </tr>
      <tr>
        <td><p align="center">772460</p></td>
        <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/TUxx-Tape-Simulator#tuxx-check-character-register-mtck">MTCK</a></p></td>
        <td><p align="center">R</p></td>
        <td><p align="left">Check Character Register</p></td>
      </tr>
      <tr>
        <td><p align="center">772462</p></td>
        <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/RH11-Massbus-Controller#rh11-data-buffer-rhdb-register">MTDB</a></p></td>
        <td><p align="center">R</p></td>
        <td><p align="left">Check Character Register</p></td>
      </tr>
      <tr>
        <td><p align="center">772464</p></td>
        <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/TUxx-Tape-Simulator#tuxx-maintenance-register-mtmr">MTMR</a></p></td>
        <td><p align="center">R/W</p></td>
        <td><p align="left">Maintenance Register</p></td>
      </tr>
      <tr>
        <td><p align="center">772466</p></td>
        <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/TUxx-Tape-Simulator#tuxx-drive-type-register-mtdt">MTDT</a></p></td>
        <td><p align="center">R</p></td>
        <td><p align="left">Drive Type Register</p></td>
      </tr>
      <tr>
        <td><p align="center">772470</p></td>
        <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/TUxx-Tape-Simulator#tuxx-serial-number-register-mtsn">MTSN</a></p></td>
        <td><p align="center">R</p></td>
        <td><p align="left">Serial Number Register</p></td>
      </tr>
      <tr>
        <td><p align="center">772472</p></td>
        <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/TUxx-Tape-Simulator#tuxx-tape-control-register-mttc">MTTC</a></p></td>
        <td><p align="center">R/W</p></td>
        <td><p align="left">Tape Control Register</p></td>
      </tr>
      <tr>
        <td><p align="center">772474</p></td>
        <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/TUxx-Tape-Simulator#tuxx-bus-address-extension-register-mtbae">MTBAE</a></p></td>
        <td><p align="center">R/W</p></td>
        <td><p align="left">Bus Address Extension Register</p></td>
      </tr>
      <tr>
        <td><p align="center">772476</p></td>
        <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/TUxx-Tape-Simulator#tuxx-control-and-status-3-register-mtcs3">MTCS3</a></p></td>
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
        <td><p align="center">MTDA</p></td>
      </tr>
      <tr>
        <td><p align="center">6</p></td>
        <td><p align="center">6</p></td>
        <td><p align="center">MTDT</p></td>
      </tr>
      <tr>
        <td><p align="center">7</p></td>
        <td><p align="center">7</p></td>
        <td><p align="center">MTLA</p></td>
      </tr>
      <tr>
        <td><p align="center">8</p></td>
        <td><p align="center">10</p></td>
        <td><p align="center">MTSN</p></td>
      </tr>
      <tr>
        <td><p align="center">9</p></td>
        <td><p align="center">11</p></td>
        <td><p align="center">MTOF</p></td>
      </tr>
      <tr>
        <td><p align="center">10</p></td>
        <td><p align="center">12</p></td>
        <td><p align="center">MTDC</p></td>
      </tr>
      <tr>
        <td><p align="center">11</p></td>
        <td><p align="center">13</p></td>
        <td><p align="center">MTCC</p></td>
      </tr>
      <tr>
        <td><p align="center">12</p></td>
        <td><p align="center">14</p></td>
        <td><p align="center">MTER2</p></td>
      </tr>
      <tr>
        <td><p align="center">13</p></td>
        <td><p align="center">15</p></td>
        <td><p align="center">MTER3</p></td>
      </tr>
      <tr>
        <td><p align="center">14</p></td>
        <td><p align="center">16</p></td>
        <td><p align="center">MTEC1</p></td>
      </tr>
      <tr>
        <td><p align="center">15</p></td>
        <td><p align="center">17</p></td>
        <td><p align="center">MTEC2</p></td>
      </tr>
    </table>
  </div>
</div>

## Register Set

### TUxx Control and Status #1 Register (MTCS1)

Some of the bits in the RPCS1 Register are implemented in the RH11 Controller and some bits are implemented in the TUxx Device.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/tuxx/cs1.png"></p>
<p align="center">TUxx Control and Status Register #1 (MTCS1)</p>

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
          <td colspan="5"><p align="center"><strong>MT Control and Status Register #1 (RPCS1) – IO Address 772440</strong></p></td>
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
          <td rowspan="28"><p align="center">5-1</p></td>
          <td rowspan="28"><p align="center">FUN</p></td>
          <td rowspan="28"><p align="center">R/W</p></td>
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
          <td><p>No operation</p></td>
        </tr>
         <tr>
          <td><p align="center">02</p></td>
          <td><p>Illegal function</p></td>
        ​</tr>
        <tr>
          <td><p align="center">03</p></td>
          <td><p>Rewind off-line</p></td>
        ​</tr>
        <tr>
          <td><p align="center">04-06</p></td>
          <td><p>Illegal function(s)</p></td>
        ​</tr>
        <tr>
          <td><p align="center">07</p></td>
          <td><p>Rewind</p></td>
        ​</tr>
        <tr>
          <td><p align="center">10</p></td>
          <td><p>Illegal function</p></td>
        ​</tr>
        <tr>
          <td><p align="center">11</p></td>
          <td><p>Drive Clear</p></td>
        ​</tr>
        <tr>
          <td><p align="center">12-24</p></td>
          <td><p>Illegal function(2)</p></td>
        ​</tr>
        <tr>
          <td><p align="center">25</p></td>
          <td><p>Erase</p></td>
        ​</tr>
        <tr>
          <td><p align="center">26</p></td>
          <td><p>Illegal function</p></td>
        </tr>
        <tr>
          <td><p align="center">27</p></td>
          <td><p>Write tape mark</p></td>
        </tr>
        <tr>
          <td><p align="center">30</p></td>
          <td><p>Illegal function</p></td>
        </tr>
        <tr>
          <td><p align="center">31</p></td>
          <td><p>Space forward</p></td>
        </tr>
        <tr>
          <td><p align="center">32</p></td>
          <td><p>Illegal function</p></td>
        </tr>
        <tr>
          <td><p align="center">33</p></td>
          <td><p>Space Reverse</p></td>
        </tr>
        <tr>
          <td><p align="center">34-50</p></td>
          <td><p>Illegal function(s)</p></td>
        </tr>
        <tr>
          <td><p align="center">51</p></td>
          <td><p>Write check forward</p></td>
        </tr>
        <tr>
          <td><p align="center">52-56</p></td>
          <td><p>Illegal function(s)</p></td>
        </tr>
        <tr>
          <td><p align="center">57</p></td>
          <td><p>Write check reverse</p></td>
        </tr>
        <tr>
          <td><p align="center">60</p></td>
          <td><p>Illegal function</p></td>
        </tr>
        <tr>
          <td><p align="center">61</p></td>
          <td><p>Write forward</p></td>
        </tr>
        <tr>
          <td><p align="center">62-70</p></td>
          <td><p>Illegal function(s)</p></td>
        </tr>
        <tr>
          <td><p align="center">71</p></td>
          <td><p>Read forward</p></td>
        </tr>
        <tr>
          <td><p align="center">72-76</p></td>
          <td><p>Illegal function(s)</p></td>
        </tr>
        <tr>
          <td><p align="center">77</p></td>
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

### TUxx Frame Count Register (MTFC)

The Frame Count Register counts tape events.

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
              <li>During a data transfer operation (read/write), this register is incremented each time a tape character is transferred to or from the tape.</li>
              <li>During a space operation, this register is incremented each time a record is detected.</li>
            </ul>
            <p> The Frame Count register output may be read by the controller at any time; but the controller can only write into this register
                when the transport is not performing a space or data transfer (GO negated).</p>
            <p>Altered by writing.</p>
            <p>Cleared by TBD.</p>
            </p>
          </td>
        </tr>
      </tbody>
    </table>
  </div>
</div>

### TUxx Drive Status Register (RPDS)

This register reports the status of the tape drive

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/tuxx/ds.png"></p>
<p align="center">TUxx Drive Status Register (MTDS)</p>

<div>
  <div align="center">
    <table border="1">
      <thead>
        <col width="100">
        <col width="100">
        <col width="100">
        <col width="450">
        <tr>
          <td colspan="4"><p align="center"><strong>MT Drive Status Register (RPDS) – IO Address 772452</strong></p></td>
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
               <li>The tape transitions to “on-line” or “off-line” (i.e., RPDS[MOL]  changes state), or</li>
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
          </td>
        </tr>
      </tbody>
    </table>
  </div>
</div>

### TUxx Error #1 Register (RPER1)

This register contains the error status of the addressed drive.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/tuxx/er1.png"></p>
<p align="center">TUxx Error Register #1 (RPER1)</p>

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
            <p align="left">
              Drive Timing Error<br>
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

### TUxx Attention Summary Register (RPAS)

The Attention Summary Pseudo Register allows the program to examine or modify the status of all tape drives in a single operation.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/tuxx/as.png"></p>
<p align="center">TUxx Attention Summary Register (RPAS</p>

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
              Attention Active on Tape 7<br>
              ATA7 reflects value of Tape 7's RPDS[ATA].<br>
              ATA7 is negated by writing 1 to Tape 7's RPDS[ATA].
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
              ATA6 reflects value of Tape 6's RPDS[ATA].<br>
              ATA6 is negated by writing 1 to Tape 6's RPDS[ATA].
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
              ATA5 reflects value of Tape 5's RPDS[ATA].<br>
              ATA5 is negated by writing 1 to Tape 5's RPDS[ATA].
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
              ATA4 reflects value of Tape 4's RPDS[ATA].<br>
              ATA4 is negated by writing 1 to Tape 4's RPDS[ATA].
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
              ATA3 reflects value of Tape 3's RPDS[ATA].<br>
              ATA3 is negated by writing 1 to Tape 3's RPDS[ATA].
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
              ATA2 reflects value of Tape 2's RPDS[ATA].<br>
              ATA2 is negated by writing 1 to Tape 2's RPDS[ATA].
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
              ATA1 reflects value of Tape 1's RPDS[ATA].<br>
              ATA1 is negated by writing 1 to Tape 1's RPDS[ATA].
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
              ATA0 reflects value of Tape 0's RPDS[ATA].<br>
              ATA0 is negated by writing 1 to Tape 0's RPDS[ATA].
           </p>
         </td>
       </tr>
      </tbody>
    </table>
  </div>
</div>

### TUxx Look Ahead Register (RPLA)

This register would normally report the sector “under the head”.  Highly optimized software could look at the current sector and optimally access data based on the actual sector position.  This is not really necessary for Secure Digital (SDHC) media as it has no rotational latency.

HOWEVER –

Some DSRPA diagnostics expect that the bit fields in the RPLA register change in a sensible manner - i.e., the tape rotates at 3600 RPM and the sectors change accordingly.  Also some diagnostics expect that when a search command completes, the contents of the RPLA register are consistent with the sector specified in the RPDA register.

The TUXX has special Diagnostic Mode hardware that allows the sector addressing to be tested via the Maintenance Mode Register (RPMR) and the Look Ahead Register (RPLA).   This is enabled when the unit is in Diagnostic Mode (RPMR[DMD] asserted).

In 18-bit mode (RPMR[FMT22] negated), there are 20 sectors per track.  There are 672 bytes per sector and therefore 13440 bytes per track.  Of the 672 bytes of data per sector, 576 bytes are payload and 96 bytes are pre-header, header, header gap, ECC, data gap, and tolerance gap.

In 16-bit mode, (RPMR[FMT22] asserted), there are 22 sectors per track. There are 608 bytes per sector and therefore 13376 bytes per track. Of the 608 bytes of data per sector, 512 bytes are payload and 96 bytes are pre-header, header, header gap, ECC, data gap, and tolerance gap.

The sector byte counter can be reset by simulating an index pulse by setting then clearing the Diagnostic Index Pulse bit of the Maintenance Register (RPMR[DIND]).  Thereafter, the sector byte counter can be incremented by bit-banging the Diagnostic Sector Clock (RPMR[DSCK]) bit.  The result can be observed via the Look Ahead Register.

The Look Ahead Extension (RPLA[LAE]) field is incremented to 1 on the 127th clock pulse, incremented to 2 on the 255th clock pulse, and incremented to 3 on the 511th clock pulse.  In 18-bit mode (RPMR[FMT22] negated), the Look Ahead Extension field is incremented back to 0 and the Look Ahead Sector (RLPA[LAS]) field is incremented on the 672nd clock pulse. In 16-bit mode, (RPMR[FMT22] asserted), the Look Ahead Extension field is incremented back to 0 and the Look Ahead Sector field is incremented on the 609th clock pulse.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/tuxx/la.png"></p>
<p align="center">TUxx Look Ahead Register (RPLA)</p>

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
            <p align="left">Look Ahead Extention</p>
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


### TUxx Maintenance Register (RPMR)

The maintenance register is implemented as much as is required to pass diagnostic tests.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/tuxx/mr.png"></p>
<p align="center">TUxx Maintenance Register (RPMR)</p>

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
              DFE is implemented in Diagnostic Mode only and is asserted when the Data Field of the sector is under the tape head.
              This field of the tape stores 256 words of data. This corresponds to 4608 bits in 16-bit mode or 4096 bits in 16-bit mode.<br>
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
              ECE is asserted when the ECC Field or the sector is under the tape head.
              This field of the tape stores 2x 16-bit words of data or a 32 bits.<br>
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
              have been written to the tape can be read serially from this bit.   This includes the sector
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
              controller as if they had been read by the tape drive.  This includes the sector header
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
             In Diagnostic Mode (RPMR[DMD] asserted) which simulates the tape drives Data Clock.
             Each rising edge of the DCLK clocks one bit of data as if the data was read from the tape drive.<br>
             When RPMR[DMD] is negated,  this signal is held in reset. Read as zero. Writes ignored.
           </p>
         </td>
       </tr>
      </tbody>
    </table>
  </div>
</div>


### TUxx Drive Type Register (RPDT)

This register indicates the type of tape drive or tape drive that is connected to the controller.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/tuxx/dt.png"></p>
<p align="center">TUxx Drive Type Register (RPDT)</p>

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
          <td><p align="left">Always one. <br>Indicates a 'moving head' tape drive.</td>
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
          <td><p align="left">Always one. <br>This is not a 'dual port' tape drive.</td><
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
          <td><p align="center">MT04</td>
          <td><p align="left">020. RPDT reports 020020</td>
        </tr>
        <tr>
          <td><p align="center">MT05</td>
          <td><p align="left">021. RPDT reports 020021</td>
        </tr>
        <tr>
          <td><p align="center">MT06</td>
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
          <td><p align="center">MT07</td>
          <td><p align="left">042. RPDT reports 020042</td>
        </tr>
      </tbody>
    </table>
  </div>
</div>

### TUxx Serial Number Register (RPSN)

The RPSN register reports the Serial Number of the tape drive.  The Serial Number is hardwired to the tape drive number. The values implemented in the FPGA are the same values that SIMH uses.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/tuxx/sn.png"></p>
<p align="center">TUxx Serial Number Register (RPSN)</p>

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

### TUxx Offset Register (RPOF)

An TUxx drive has the ability to offset its heads off of the track centerline in either direction.  This would have been useful to read data of a tape drive where the head position was uncalibrated or where the tape had become damaged.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/tuxx/of.png"></p>
<p align="center">TUxx Offset Register (RPOF)</p>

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

### TUxx Desired Cylinder Register (RPDC)

A seek operation, implied or otherwise, seeks to the cylinder that is specified in this register.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/tuxx/dc.png"></p>
<p align="center">TUxx Desired Cylinder Register (RPDC)</p>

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

### TUxx Current Cylinder Register (RPCC)

This register contains the current head position.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/tuxx/cc.png"></p>
<p align="center">TUxx Current Cylinder Register (RPCC)</p>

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


### TUxx Error Status #2 Register (RPER2)

The RPER2 Register would normally report tape hardware status.   This register is read/write but is never modified by the tape controller.   This is tested by the DSRPA diagnostics.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/tuxx/er2.png"></p>
<p align="center">TUxx Error Status #2 (RPER2)</p>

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


### TUxx Error Status #3 Register (RPER3)

The RPER3 Register would normally report error status.   This register is read/write but is never modified by the tape controller.   This is tested by the DSRPA diagnostics.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/tuxx/er3.png"></p>
<p align="center">TUxx Error Status #3 (RPER3)</p>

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
                <li>Set in Maintenace Mode if you attempt to seek off the edge of the tape.<\li>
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

### TUxx Error Position Register (RPEC1)

The ECC in the RP06 tape is a “Fire Code” with the following generator polynomial:

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/tuxx/fire_poly.png"></p>

The RPEC1 Register reports the error position.  The ECC (Fire Code) in the RP06 is only useful with a record length of 4644 bits or less. This is a valid assumption because the maximum RP06 record length in 18-bit mode is 4608 bits – which is 128 36-bit words. The record length is smaller in 16-bit mode.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/tuxx/ec1.png"></p>
<p align="center">TUxx Error Position Register (RPEC1)</p>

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

### TUxx Error Pattern Register (RPEC2)

The RPEC2 Register reports error correction data. The ECC (Fire Code) in the RP06 can only correct burst errors with a length of 11 bits or less.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/tuxx/ec2.png"></p>
<p align="center">TUxx Error Pattern Register (RPEC2)</p>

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

<pre>

</pre>