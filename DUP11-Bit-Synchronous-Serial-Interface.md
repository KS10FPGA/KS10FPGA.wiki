<!--
Copyright 2023 Rob Doyle
SPDX-License-Identifier: GPL-2.0
-->

<h1>DUP: DUP11 Synchronous Serial Interface</h1>

<p>
  The DUP11 Synchronous Serial Interface provides a relatively high
  speed for the time) interface to other computers.
</p>

<p>
  The DUP11 Verilog implementation is fully parameterized: the base
  IO address and the interrupt vector are controlled by module parameters.
  Two DUP11s could be instantiated and attached to the IO Bus Bridge
  (UBA) adapters - however only one DUP11 is currently instantiated
  in the code.
</p>

<table border="1" align="center">
  <thead>
    <col width="200">
    <col width="200">
    <col width="200">
    <col width="200">
    <col width="200">
    <tr>
      <td colspan="5" align="center"><b>DUP: DUP11 Configuration</b></td>
    </tr>
    <tr align="center">
      <th>Device</th>
      <th>UBA</th>
      <th>Interrupt</th>
      <th>Interrupt<br>Vector</th>
      <th>Base<br>Address</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>DUP11 #1</td>
      <td>UBA 3</td>
      <td>5</td>
      <td>000560<br>000564</td>
      <td>760300</td>
    </tr>
    <tr align="center">
      <td>DUP11 #2</td>
      <td>UBA 3</td>
      <td>5</td>
      <td>000600<br>000604</td>
      <td>760310</td>
    </tr>
  <tbody>
</table>

<p>A summary of DUP11 registers is shown below:</p>

<table border="1" align="center">
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="600">
    <tr>
      <td colspan="5" align="center"><b>DUP: DUP11 Register Summary</b></td>
    </tr>
     <tr align="center">
      <th>IO Addr<br>(Dev 1)</th>
      <th>IO Addr<br>(Dev 2)</th>
      <th>Register<br>Name</th>
      <th>Access</th>
      <th>Register Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>760300</td>
      <td>760310</td>
      <td><a href="DUP11-Bit-Synchronous-Serial-Interface#dup-receiver-controlstatus-register-rxcsr">RXCSR</a></td>
      <td>Byte (R/W)</td>
      <td align="left">Receiver Control/Status Register</td>
    </tr>
    <tr align="center">
      <td>760302</td>
      <td>760312</td>
      <td><a href="DUP11-Bit-Synchronous-Serial-Interface#dup-received-data-buffer-rxdbuf">RXDBUF</a></td>
      <td>Word (R/O)</td>
      <td align="left">Receiver Buffer Register</td>
    </tr>
    <tr align="center">
      <td>760302</td>
      <td>760312</td>
      <td><a href="DUP11-Bit-Synchronous-Serial-Interface#dup-parameter-controlstatus-register-parcsr">PARCSR</a></td>
      <td>Word (W/O)</td>
      <td align="left">Parameter Control/Status Register</td>
    </tr>
    <tr align="center">
      <td>760304</td>
      <td>760314</td>
      <td><a href="DUP11-Bit-Synchronous-Serial-Interface#dup-transmitter-controlstatus-register-txcsr">TXCSR</a></td>
      <td>Byte (R/W)</td>
      <td align="left">Transmitter Control/Status Register</td>
    </tr>
    <tr align="center">
      <td>760306</td>
      <td>760316</td>
      <td><a href="DUP11-Bit-Synchronous-Serial-Interface#dup-transmitter-data-buffer-txdbuf">TXDBUF</a></td>
      <td>Byte (R/W)</td>
      <td align="left">Transmitter Data Buffer</td>
    </tr>
  </tbody>
</table>

<h2>DUP: Synchronous Serial Protocols</h2>

<p>
  The DUP11 supports several synchronous serial protocols in hardware.
  This slightly lessens the CPU loading required to process these data
  streams.
</p>

<h3>DUP: SDLC/ADCCP Protocol</h3>

<p align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/dup11/sdlc_protocol.png"><br>
  <b>DUP: SDLC/ADCCP Protocol</b>
</p>

<h3>DUP: DDCMP/BISYNC Protocol</h3>

<p align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/dup11/ddcmp_protocol.png"><br>
  <b>DUP: DDCMP/BISYNC Protocol</b>
</p>

<h2>DUP: DUP11 Registers</h2>

<p>
  This section provides programming and implementation details of the
  DUP11 registers.
</p>

<h3>DUP: Receiver Control/Status Register (RXCSR)</h3>

<p>
  The RXCSR provides most of the control and status applicable to
  the serial receiver operation, including the modem control signals.
</p>

<p>The RXCSR is read/write and is word- and byte-addressable.</p>

<p align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/dup11/rxcsr.png"><br>
  <b>DUP: Receiver Control/Status Register (RXCSR)</b>
</p>

<table border="1" align="center">
  <thead>
    <col width="51">
    <col width="79">
    <col width="41">
    <col width="855">
    <tr>
      <td colspan="4" align="center"><b>DUP: RX Control/Status Register (RXCSR) – IO Address 760300</b></td>
    </tr>
    <tr align="center">
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>15</td>
      <td>DSCA</td>
      <td>R</td>
      <td align="left">
        <p>Data Set Change A</p>
        <p>DSCA is asserted when:
          <ol>
            <li>Any transition on the Ring Indication Line (RXCSR[RI]),
              or
            </li>
            <li>Any transition on the Clear to Send Line (RXCSR[CTS]),
              or
            </li>
            <li>Configuration W5 is installed and any transition on the Data
              Carrier Detect Line (RXCSR[DCD]), or
            </li>
            <li>Configuration W5 is installed and any transition on the Data
              Set Ready Line (RXCSR[DSR]), or
            </li>
            <li>Configuration W5 is installed and any transition on the
              Secondary Received Data Line (RXCSR[SECRX]).
            </li>
          </ol>
        </p>
        <p>DSCA is negated by:
          <ol>
            <li>Asserting <em>Controller Clear</em> (TXCSR[INIT] = '1'), or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'),
              or
            </li>
            <li>After this register, RXCSR, is read.</li>
          </ol>
        </p>
        <p>If the Data Set Change interrupt is enabled (RXCSR[DSCIE] = '1'),
          the assertion of this bit causes an interrupt to the receiver
          vector.
        </p>
        <p>Writes ignored.</p>
        <p>Note: Configuration W5 is normally not installed.</p>
        <p>The manual entitled DUP11Bit Synchronous Interface Maintenance
          Manual (EK-DUP11-MM-003) says that "A positive transition on the
          Ring line greater than 10 ms" will set DSCA. This statement is
          misleading if not incorrect. Refer to Figure 4-31 for the
          schematic  of the Ring Indication Line. This circuit detects both
          rising and falling edges. The DSDUA diagnostic Test 61 will fail
          if the circuit only detects rising edges.
        </p>
        <p>The 10 millisecond debounce is not implemented.</p>
      </td>
    </tr>
    <tr align="center">
      <td>14</td>
      <td>RI</td>
      <td>R</td>
      <td align="left">
        <p>Ring Indication</p>
        <p>RI reflects the state of the modem Ring Indication modem
          signal.
        </p>
        <p>Writes ignored.</p>
      </td>
    </tr>
    <tr align="center">
      <td>13</td>
      <td>CTS</td>
      <td>R</td>
      <td align="left">
        <p>Clear To Send</p>
        <p>CTS reflects the state of the Clear to Send modem signal.</p>
        <p>Writes ignored.</p>
      </td>
    </tr>
    <tr align="center">
      <td>12</td>
      <td>DCD</td>
      <td>R</td>
      <td align="left">
        <p>Data Carrier Detect</p>
        <p>DCD reflects the state of the Data Carrier Detect modem
          signal.
        </p>
        <p>Writes ignored.</p>
      </td>
    </tr>
    <tr align="center">
      <td>11</td>
      <td>RXACT</td>
      <td>R</td>
      <td align="left">
        <p>Receiver Active</p>
        <p>RXACT is asserted when:
          <ol>
            <li>In SDLC or ADCCP mode (PARCSR[DECMD] = '0') and the first
              character of a message is received, or
            </li>
            <li>In DDCMP or BISYNC mode (PARCSR[DECMD] = '1') and the first
              character after the two SYNC symbols is received.
            </li>
          </ol>
        </p>
        <p>RXACT is negated by:
          <ol>
            <li>The Receive Enable (RXCSR[RXEN]) transitions to disabled,
              or
            </li>
            <li>In SDLC or ADCCP Mode (PARCSR[DECMD] = '0') and an ABORT
              sequence is received, or
            </li>
            <li>Asserting <em>Controller Clear</em> (TXCSR[INIT] = '1'), or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1').</li>
          </ol>
        </p>
        <p>Writes ignored.</p>
      </td>
    </tr>
    <tr align="center">
      <td>10</td>
      <td>SECRX</td>
      <td>R</td>
      <td align="left">
        <p>Secondary Received Data</p>
        <p>SECRX would normally reflect the state of the Secondary
          Received Data modem signal. The secondary receive data function is
          not implemented. SECRX is looped-back to the SECTX bit,
          therefore this bit reflects the state of the RXCSR[SECTX] bit.
        </p>
        <p>Writes ignored.</p>
      </td>
    </tr>
    <tr align="center">
      <td>9</td>
      <td>DSR</td>
      <td>R</td>
      <td align="left">
        <p>Data Set Ready</p>
        <p>DSR reflects the state of the Data Set Ready modem signal.</p>
        <p>Writes ignored.</p>
      </td>
    </tr>
    <tr align="center">
      <td>8</td>
      <td>STRSYN</td>
      <td>R/W</td>
      <td align="left">
        <p>Strip Sync</p>
        <p>Once the receiver is synchronized, any received characters that
          match the Sync Character (PARCSR[SYNADR]) and are contiguous with
          the sync sequence are not presented to the program (i.e., the
          receiver done (RXCSR[RXDONE] will not be set). This strips extra
          sync characters that may be present in the sync sequence.
        </p>
        <p>STRSYN is asserted by writing a '1' to STRSYN.</p>
        <p>STRSYN is negated by:
          <ol>
            <li>Writing a '0' to STRSYN, or</li>
            <li>Asserting <em>Controller Clear</em> (TXCSR[INIT] = '1'), or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1').</li>
          </ol>
        </p>
        <p>Note: This bit is only used with the DDCMP and BISYNC protocols
          (PARCSR[DECMD] = '1'). Setting this bit in SDLC and ADCCP mode
          (PARCSR[DECMD] = '0')  will disable the receiver.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>7</td>
      <td>RXDONE</td>
      <td>R</td>
      <td align="left">
        <p>Receive Done.</p>
        <p>RXDONE indicates that data is available in the Receiver Buffer
          Register (RXDBUF[RXDBUF]).
        </p>
        <p>RXDONE is asserted when:
          <ol>
            <li>The receiver is active (RXCSR[RXACT] = '1') and a character is
              transferred from the Receiver Shift Register into the Receiver
              Buffer (RXDBUF[RXDBUF]), or
            </li>
            <li>In SDLC/ADCCP mode and an Abort Sequence is received, or</li>
            <li>In DDCMP/BISYNC mode, and the Strip Sync bit is not set
              (RXCSR[STRSYN] = '0'), and a SYN character is received
              immediately following the SYNC character.
            </li>
          </ol>
        </p>
        <p>RXDONE is negated by:
          <ol>
            <li>Reading the Receiver Buffer (RXDBUF[RXDBUF]), or</li>
            <li>Asserting <em>Controller Clear</em> (TXCSR[INIT] = '1'), or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1').</li>
          </ol>
        </p>
        <p>Receiver Done is NOT set when a the Address Character is received
          and the receiver is configured for Secondary Station Mode
          (PARCSR[SSM] = '1').
        </p>
        <p>Writes ignored.</p>
      </td>
    </tr>
    <tr align="center">
      <td>6</td>
      <td>RXIE</td>
      <td>R/W</td>
      <td align="left">
        <p>Receiver Interrupt Enable</p>
        <p>When this bit is asserted, an receiver interrupt is generated when
          the receiver has data (RXCSR[RXDONE] = '1').
        </p>
        <p>RXIE is asserted by writing a '1' to RXIE.</p>
        <p>RXIE is negated by:
          <ol>
            <li>Writing a '0' to RXIE, or</li>
            <li>Configuration W3 is installed and <em>Controller Clear</em>
              (TXCSR[INIT] = '1'), or
            </li>
            <li>Configuration W3 is installed and <em>IO Bridge Clear</em>
              (UBACSR[INI] = '1').
            </li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>5</td>
      <td>DSCIE</td>
      <td>R/W</td>
      <td align="left">
        <p>Data Set Change Interrupt Enable</p>
        <p>When DSCIE is asserted, a receiver interrupt request occurs
          when the Data Set Change A (RXCSR[DSCA]) bit is set.
        </p>
        <p>DSCIE is asserted by writing a '1' to DSCIE.</p>
        <p>DSCIE is negated by:
          <ol>
            <li>Writing a '0' to DSCIE, or</li>
            <li>Configuration W3 is installed and <em>Controller Clear</em>
              (TXCSR[INIT] = '1'), or
            </li>
            <li>Configuration W3 is installed and <em>IO Bridge Clear</em>
              (UBACSR[INI] = '1').
            </li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>4</td>
      <td>RXEN</td>
      <td>R/W</td>
      <td align="left">
        <p>Receiver Enable</p>
        <p>When RXEN is initially set, this causes the receiver to search
          for the synchronization sequence irrespective of mode.
          Once synchronization has been attained, clearing this bit
          will asynchronously (to the receiver clock) reset the
          receiver state.
        </p>
        <p>RXEN is asserted by writing a '1' to RXEN.</p>
        <p>RXEN is negated by:
          <ol>
            <li>Writing a '0' to RXEN, or</li>
            <li>Configuration W3 is installed and <em>Controller Clear</em>
              (TXCSR[INIT] = '1'), or
            </li>
            <li>Configuration W3 is installed and <em>IO Bridge Clear</em>
              (UBACSR[INI] = '1').
            </li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>3</td>
      <td>SECTX</td>
      <td>R/W</td>
      <td align="left">
        <p>Secondary Transmitted Data</p>
        <p>Secondary mode is selected by asserting PARCSR[SECMODE]. The
          secondary transmit data function is not implemented.
          It simply loops back to the Secondary Receiver Input.
        </p>
        <p>SECTX is asserted by writing a '1' to SECTX.</p>
        <p>SECTX is negated by:
          <ol>
            <li>Writing a '0' to SECTX, or</li>
            <li>Configuration W3 is installed and <em>Controller Clear</em>
              (TXCSR[INIT] = '1'), or
            </li>
            <li>Configuration W3 is installed and <em>IO Bridge Clear</em>
              (UBACSR[INI] = '1').
            </li>
          </ol>
        </p>
        <p>Note: Configuration W3 is normally installed.</p>
      </td>
    </tr>
    <tr align="center">
      <td>2</td>
      <td>RTS</td>
      <td>R/W</td>
      <td align="left">
        <p>Request to Send</p>
        <p>RTS asserts the Request to Send signal to the Modem.</p>
        <p>RTS is asserted by writing a '1' to RTS.</p>
        <p>RTS is negated by:
          <ol>
            <li>Writing a '0' to RTS, or</li>
            <li>Configuration W3 is installed and <em>Controller Clear</em>
              (TXCSR[INIT] = '1'), or
            </li>
            <li>Configuration W3 is installed and <em>IO Bridge Clear</em>
              (UBACSR[INI] = '1').
            </li>
          </ol>
        </p>
        <p>Note: Configuration W3 is normally installed.</p>
      </td>
    </tr>
    <tr align="center">
      <td>1</td>
      <td>DTR</td>
      <td>R/W</td>
      <td align="left">
        <p>Data Terminal Ready</p>
        <p>DTR asserts the Data Terminal Ready signal to the Modem.</p>
        <p>DTR is asserted by writing a '1' to DTR.</p>
        <p>DTR is negated by:
          <ol>
            <li>Writing a '0' to DTR, or</li>
            <li>Configuration W3 is installed and <em>Controller Clear</em>
              (TXCSR[INIT] = '1'), or
            </li>
            <li>Configuration W3 is installed and <em>IO Bridge Clear</em>
              (UBACSR[INI] = '1').
            </li>
          </ol>
        </p>
        <p>Note: Configuration W3 is normally installed.</p>
      </td>
    </tr>
    <tr align="center">
      <td>0</td>
      <td>DSCB</td>
      <td>R</td>
      <td align="left">
        <p>Data Set Change B</p>
        <p>DSCB is asserted when:
          <ol>
            <li>Configuration W6 is installed and a transition of the Data
              Carrier Detect (RXCSR[DCD) signal, or
            </li>
            <li>Configuration W6 is installed and a transition of the Data
              Set Ready (RXCSR[DSR]) signal, or
            </li>
            <li>Configuration W6 is installed and a transition of the
              Secondary Received Data (RXCSR[SECRX]) signal
            </li>
          </ol>
        </p>
        <p>DSCB is negated by:
          <ol>
            <li>RXCSR is read, or</li>
            <li>Asserting <em>Controller Clear</em> (TXCSR[INIT] = '1'), or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1')</li>
          </ol>
        </p>
        <p>Writes ignored.</p>
        <p>Note: Configuration W6 is normally installed.</p>
      </td>
    </tr>
  </tbody>
</table>

<h3>DUP: Received Data Buffer (RXDBUF)</h3>

<p>
  The upper byte of this register contains the remainder of the
  receiver status information, including the receiver error flags.
  The lower bytes provides access to the Receiver Buffer Register
  which contains the received data.
</p>

<p>The RXDBUF is read-only and word-addressable.</p>

<p align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/dup11/rxdbuf.png"><br>
  <b>DUP: Received Data Buffer (RXDBUF)</b>
</p>

<table border="1" align="center">
  <thead>
    <col width="51">
    <col width="79">
    <col width="41">
    <col width="855">
    <tr>
      <td colspan="4" align="center"><b>DUP: RX Data Buffer Register (RXDBUF) – IO Address 760302</b></td>
    </tr>
    <tr align="center">
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>15</td>
      <td>RXERR</td>
      <td>R</td>
      <td align="left">
        <p>Receiver Error</p>
        <p>RXERR is asserted when any of the following bits are set:
          <ol>
            <li>Receiver Overrun Error (RXDBUF[RXOVRE]), or</li>
            <li>In SDLC/ADCCP Mode (PARCSR[DECMD] = '0') and
              Receiver CRC Error (RXDBUF[RXCRCE]), or
            </li>
            <li>In SDLC/ADCCP Mode (PARCSR[DECMD] = '0') and
              Receiver Abort Error (RXDBUF[RXABRT])
            </li>
        </p>
        </ol>
        <p>Clearing the errors above will clear this error.</p>
      </td>
    </tr>
    <tr align="center">
      <td>14</td>
      <td>RXOVRE</td>
      <td>R</td>
      <td align="left">
        <p>Receiver Overrun Error</p>
        <p>An overrun occurs data is present (RXCSR[RXDONE] = '1') but
          the data is not read from the Receiver Data Buffer
          (RXDBUF[RXDAT]) before the next character is received and
          stored in the Receiver Data Buffer.
        </p>
        <p>This bit is asserted when a receiver overrun occurs and
          data is lost.
        </p>
        <p>This bit is negated by:
          <ol>
            <li>Clearing Receiver Enable (RXCSR[RXEN]), or</li>
            <li>Asserting <em>Controller Clear</em> (TXCSR[INIT] = '1'), or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1').</li>
          </ol>
        </p>
        <p>Note: When set, this bit is only set until the next transfer
          from the receiver shift register to the Receiver Data Register
          (RXDBUF[RXDAT]).
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>13</td>
      <td>-</td>
      <td>R</td>
      <td align="left">
        <p>Reserved</p>
        <p>Writes ignored.</p>
        <p>Always read as zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>12</td>
      <td>RXCRCE</td>
      <td>R</td>
      <td align="left">
        <p>Receiver CRC Error</p>
        <p>RXCRCE is asserted when:
          <ol>
            <li>In SDLC/ADCCP mode (PARCSR[DECMD] = '0') and the receiver
              detects a CRC error in the message, or
            </li>
            <li>In DDCMP/BISYNC mode (PARCSR[DECMD=1) and the internal
              Receiver CRC Register is zero, or
            </li>
          </ol>
        </p>
        <p>RXCRCE is negated by:
          <ol>
            <li>Clearing the Receiver Enable (RXCSR[RXEN])</li>
            <li>Asserting <em>Controller Clear</em> (TXCSR[INIT] = '1'), or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1').</li>
          </ol>
        </p>
        <p>Note: When set, this bit is only set until the next transfer from
          the receiver shift register to the Receiver Data Register
          (RXDBUF[RXDAT]).
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>11</td>
      <td>-</td>
      <td>R</td>
      <td align="left">
        <p>Reserved</p>
        <p>Writes ignored.</p>
        <p>Always read as zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>10</td>
      <td>RXABRT</td>
      <td>R</td>
      <td align="left">
        <p>Receiver Abort Error</p>
        <p>RXABRT is asserted in SDLC/ADCCP Mode (PARCSR[DECMD] = '1')
          when an SDLC Abort Sequence is received.
        </p>
        <p>RXABRT is negated by:
          <ol>
            <li>Reading this register (RXDBUF), or </li>
            <li>Clearing the Receiver Enable (RXCSR[RXEN])</li>
            <li>Asserting <em>Controller Clear</em> (TXCSR[INIT] = '1'), or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1').</li>
          </ol>
        </p>
        <p>This bit is only asserted in SDLC/ADCCP mode (PARCSR[DECMD] = '0')
          – it is never asserted in DDCMP/ BISYNC mode.
        </p>
        <p>Note: An SDLC Abort Sequence is defined as a sequence of eight
          contiguous ones. When an Abort Sequence is received, the receiver
          state is reset.
        </p>
        <p>When an abort is detected, RXDONE is asserted, and RXACT if
          negated.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>9</td>
      <td>RXEOM</td>
      <td>R</td>
      <td align="left">
        <p>Receiver End of Message</p>
        <p>This bit is asserted in SDLC/ADCCP mode (PARCSR[DECMD] = '1'), and
          receiver synchronization was previously attained, and an End Flag
          character is received.
        </p>
        <p>This bit is negated by:
          <ol>
            <li>Clearing Receiver Enable (RXCSR[RXEN]), or</li>
            <li>Asserting <em>Controller Clear</em> (TXCSR[INIT] = '1'), or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1').</li>
          </ol>
        </p>
        <p>This bit is only asserted in SDLC/ADCCP mode (PARCSR[DECMD] = '0')
          – it is never asserted in DDCMP/BISYNC mode.
        </p>
        <p>When the End Flag is received, the contents of the Receiver Data
          Register (RXDBUF[RXDAT]) are undefined.
        </p>
        <p>Note: When set, this bit is only set until the next transfer from
          the receiver shift register to the Receiver Data Register
          (RXDBUF[RXDAT]).
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>8</td>
      <td>RXSOM</td>
      <td>R</td>
      <td align="left">
        <p>Receiver Start of Message</p>
        <p>RXSOM is asserted when:
          <ol>
            <li>In SDLC/ADCCP Mode (PARCSR[DECMD] = '0') and Primary Station
              Mode (PARCSR[SSM] = '0') and the first bit of the Control
              Character is received, or
            </li>
            <li>In SDLC/ADCCP Mode (PARCSR[DECMD] = '0') and Secondary Station
              Mode (PARCSR[SSM] = '1') and the first bit of the Address
              Character is received.
            </li>
          </ol>
        </p>
        <p>RXSOM is negated by:
          <ol>
            <li>Clearing Receiver Enable (RXCSR[RXEN]), or</li>
            <li>Asserting <em>Controller Clear</em> (TXCSR[INIT] = '1'), or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1').</li>
          </ol>
        </p>
        <p>This bit is only asserted in SDLC/ADCCP mode (PARCSR[DECMD] = '0')
          – it is never asserted in DDCMP/ BISYNC mode.
        </p>
        <p>In Primary Station Mode, the Address Character is treated like
          part of the synchronization process – if the address is incorrect,
          the hardware keeps searching for a flag character followed by the
          correct station address. In Secondary Station Mode, the Address
          character is reported to the KS10.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>7-0</td>
      <td>RXDAT</td>
      <td>R</td>
      <td align="left">
        <p>Receiver Data</p>
        <p>RXDAT is altered when by data is transferred to this receiver
          from the receiver shift register.
        </p>
        <p>RXDAT is negated by:
          <ol>
            <li>Clearing Receiver Enable (RXCSR[RXEN]), or</li>
            <li>Asserting <em>Controller Clear</em> (TXCSR[INIT] = '1'), or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1').</li>
          </ol>
        </p>
      </td>
    </tr>
  </tbody>
</table>

<h3>DUP: Parameter Control/Status Register (PARCSR)</h3>

<p>
  The high byte of this register contains the bits that control the
  DEC Mode, secondary address mode, and enable or disable the CRC logic.
</p>

<p>
  The low byte (bits 0-7) contains the 8-bit secondary station address
  that isused only when the secondary mode is enabled in the SDLC protocol.
  In DEC Mode operation, this register contains the SYNC character.
</p>

<p>
  The Parameter Control/Status Register is word accessible only and
  is write-only.
</p>

<p align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/dup11/parcsr.png"><br>
  <b>DUP: Parameter Control/Status Register (PARCSR)</b>
</p>

<table border="1" align="center">
  <thead>
    <col width="51">
    <col width="79">
    <col width="41">
    <col width="855">
    <tr>
      <td colspan="4" align="center"><b>DUP: Param Control/Status Register (PARCSR) - IO Address 760302</b></td>
    </tr>
    <tr align="center">
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>15</td>
      <td>DECMD</td>
      <td>W</td>
      <td align="left">
        <p>DEC Mode</p>
        <p>This controls the operation of the receiver and transmitter
          protocol state machines.
        </p>
        <p>When negated, the device supports SDLC and ADCCP protocols. When
          asserted the device supports DDCMP and BISYNC protocols.
        </p>
        <p>DECMD is asserted by writing a '1' to DECMD.</p>
        <p>DECMD is negated by:
          <ol>
            <li>Writing a '0' to DECMD, or</li>
            <li>Asserting <em>Controller Clear</em> (TXCSR[INIT] = '1'), or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1').</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>14<br>-<br>13</td>
      <td>-</td>
      <td>W</td>
      <td align="left">
        <p>Reserved</p>
        <p>Writes ignored.</p>
        <p>Always read as zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>12</td>
      <td>SSM</td>
      <td>R/W</td>
      <td align="left">
        <p>Secondary Station Mode</p>
        <p>This bit is used in SLDC mode only. It is cleared in DDCMP and
          BISYNC modes. If set, only messages with the correct secondary
          address are presented to the program. If cleared, all characters
          after the last flag character are presented to the program.
        </p>
        <p>SSM is asserted by writing a '1' to SSM.</p>
        <p>SSM is negated by:
          <ol>
            <li>Writing a '0' to SSM, or</li>
            <li>Asserting <em>Controller Clear</em> (TXCSR[INIT] = '1'), or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1').</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>11<br>-<br>10</td>
      <td>-</td>
      <td>W</td>
      <td align="left">
        <p>Reserved</p>
        <p>Writes ignored.</p>
        <p>Always read as zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>9</td>
      <td>CRCI</td>
      <td>W</td>
      <td align="left">
        <p>CRC Inhibit</p>
        <p>This bit modifies the operation of the receiver and transmitter
          state machine to inhibit the transmission of the CRC and the
          testing of the received CRC.
        </p>
        <p>CRCI is asserted by writing a '1' to CRCI.</p>
        <p>CRCI is negated by:
          <ol>
            <li>Writing a '0' to CRCI, or</li>
            <li>Asserting <em>Controller Clear</em> (TXCSR[INIT] = '1'), or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1').</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>8</td>
      <td>-</td>
      <td>W</td>
      <td align="left">
        <p>Reserved</p>
        <p>Writes ignored.</p>
        <p>Always read as zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>7:0</td>
      <td>SYNADR</td>
      <td>R/W</td>
      <td align="left">
        <p>DDCMP Sync Character / Secondary Station Address</p>
        <p>When in DDCMP Mode (PARCSR[DECMD] = '1'), SYNADR is set to
          the SYN character and is used by the receiver to synchronize to the
          data stream.
        </p>
        <p>In SDLC/ADCCP mode and Secondary station mode, this parameter is
          loaded with the Secondary Station Address which immediately
          follows the Flag Character. If the character after Flag Character
          matches the contents of this field, then receiver synchronization
          occurs. If it mismatches, the receiver continues to search for a
          proper synchronization sequence and the message is dropped.
        </p>
        <p>SYNADR is negated by:
          <ol>
            <li>Writing a '0' to SYNADR, or</li>
            <li>Asserting <em>Controller Clear</em> (TXCSR[INIT] = '1'), or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1').</li>
          </ol>
        </p>
        <p>Note: This parameter is not used by the transmitter.</p>
      </td>
    </tr>
  </tbody>
</table>

<h3>DUP: Transmitter Control/Status Register (TXCSR)</h3>

<p>
  The TXCSR provides most of the control and status applicable to the
  transmitter operation; it also contains the bits to control the
  DUP11 operation in maintenance mode.
</p>

<p>The TXCSR is read/write and is byte addressable.</p>

<p align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/dup11/txcsr.png"><br>
  <b>DUP: Transmitter Control/Status Register (TXCSR)</b>
</p>

<table border="1" align="center">
  <thead>
    <col width="51">
    <col width="79">
    <col width="41">
    <col width="41">
    <col width="814">
    <tr>
      <td colspan="5" align="center"><b>DUP: TX Control/Status Register (TXCSR) - IO Address 760304</b></td>
    </tr>
    <tr align="center">
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <td colspan="2"><b>Description</b></td>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>15</td>
      <td>TXDLE</td>
      <td>R</td>
      <td colspan="2" align="left">
        <p>Data Late Error</p>
        <p>TXDLE indicates that the transmitter serial port has
          underrun and there is no data available for the next character.
        </p>
        <p>TXDLE is asserted when no data is available
          (TXCSR[TXDONE] = '1'). This status is sampled in the middle
          of the last bit of the character being sent.
        </p>
        <p>TXDLE is negated by:
          <ol>
            <li>Starting a new message (TXDBUF[TXSOM] transitions to
              asserted), or
            </li>
            <li>Asserting <em>Controller Clear</em> (TXCSR[INIT] = '1'),
              or
            </li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1').</li>
          </ol>
        </p>
        <p>When this occurs in SDLC mode, the transmitter sends an abort
          character and terminates the transmission.
        </p>
        <p>When this occurs in DDCMP mode, the transmitter goes to a “Mark
          Hold” state, where the transmitter sends a sequence of ones until
          a new message is started.
        </p>
        <p>Writes ignored.</p>
      </td>
    </tr>
    <tr align="center">
      <td>14</td>
      <td>MDO</td>
      <td>R</td>
      <td colspan="2" align="left">
        <p>Maintenance Data Out</p>
        <p>When configured for Internal Maintenance Mode (TXCSR[MSEL] = 2),
          this bit reflects the transmitter output. This is used by the
          diagnostic program to test the transmitter.
        </p>
        <p>Writes ignored.</p>
    </tr>
    <tr align="center">
      <td>13</td>
      <td>MCO</td>
      <td>R/W</td>
      <td colspan="2" align="left">
        <p>Maintenance Clock Out</p>
        <p>When configured for Internal Maintenance Mode (TXCSR[MSEL] = 2),
          this bit provides the transmitter and receiver clock and allows
          the diagnostic software to single-step the transmitter and
          receiver hardware.
        </p>
        <p>A 0-to-1 transition of this bit causes the transmitter to
          transfer one bit of information to the serial line.
        </p>
        <p>A 1-to-0 transition of this bit causes the receiver to shift
          the contents of the receiver shift register and sample the serial
          input line.
        </p>
        <p>MCO is asserted by writing a '1' to MCO.</p>
        <p>MCO is negated by:
          <ol>
            <li>Writing a '0' to MCO, or</li>
            <li>Asserting <em>Controller Clear</em> (TXCSR[INIT] = '1'),
              or
            </li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1').</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td rowspan="5"><p>12<br>-<br>11</p></td>
      <td rowspan="5"><p>MSEL</p></td>
      <td rowspan="5"><p>R/W</p></td>
      <td colspan="2" align="left">
        <p>Maintenance Mode Select.</p>
        <p>The MSEL bits are asserted by writing ones to MSEL.</p>
        <p>The MSEL bits is negated by:
          <ol>
            <li>Writing zeros to MSEL, or</li>
            <li>Asserting <em>Controller Clear</em> (TXCSR[INIT] = '1'),
              or
            </li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1').</li>
          </ol>
        </p>
        <p>The various modes are detailed below:<p>
      </td>
    </tr>
    <tr align="center">
      <td>0</td>
      <td align="left">
        <p>User Mode (USER)<p>
        <p>This is the normal operating mode. In this mode, there is no
          loopback, internal or external, and the modem provides the clock
          signal for the DUP11 serial interface.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>1</td>
      <td align="left">
        <p>System Test Mode (SYS)</p>
        <p>This mode performs an external loopback. A modem is not
          required. In this mode, the clock signal for the DUP11 serial
          interface which is normally provided by the modem is generated
          internally by the DUP11. The modem control signals and transmit/
          received data signals must be looped back by an external device.
          In a DEC KS10 system, the “H325 Turn Around Connector” provided
          this loopback mechanism.
        </p>
        <p>The description of this bit in Table 3-5 of the document
          entitled “DUP11 Bit Synchronous Interface User's Manual
          (EK-DUP11-0P-002)” is incorrect. Similarly, the description of
          this bit in the document entitled “DUP11 Bit Synchronous
          Interface Maintenance Manual (EK-DUP11-MM-003)” is incorrect.
          It is correctly detailed in Table 4-2 of the latter document.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>2</td>
      <td align="left">
        <p>Internal Maintenance Mode (INT)</p>
        <p>In this mode, the KS10 bit-bangs the serial clock which allows
          the KS10 to single-step data through both the serial transmitter
          and receiver interfaces. The modem control signals and transmit/
          received data signals must be looped back by an external device.
          In a DEC KS10 system, the “H325 Turn Around Connector” provided
          this loopback mechanism.
        </p>
        <p>The description of this bit in Table 3-5 of the document
          entitled “DUP11 Bit Synchronous Interface User's Manual
          (EK-DUP11-0P-002)” is incorrect. Similarly, the description of
          this bit in the document entitled “DUP11 Bit Synchronous
          Interface Maintenance Manual (EK-DUP11-MM-003)” is incorrect.
          It is correctly detailed in Table 4-2 of the latter document.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>3</td>
      <td align="left">
        <p>External Maintenance Mode (EXT)</p>
        <p>This mode performs an internal loopback. In this mode, all of
          the loopback, clock and data, is performed onboard the DUP11.
          It cannot check external interfaces.
        </p>
        <p>The description of this bit in Table 3-5 of the document
          entitled “DUP11 Bit Synchronous Interface User's Manual
          (EK-DUP11-0P-002)” is incorrect. Similarly, the description of
          this bit in the document entitled “DUP11 Bit Synchronous
          Interface Maintenance Manual (EK-DUP11-MM-003)” is incorrect.
          It is correctly detailed in Table 4-2 of the latter document.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>10</td>
      <td>MDI</td>
      <td>R/W</td>
      <td colspan="2" align="left">
        <p>Maintenance Data In</p>
        <p>When configured for Internal Maintenance Mode (TXCSR[MSEL] = 2),
          this bit can be used as the receiver serial input.
        </p>
        <p>When this bit is set and the Maintenance Clock Out (TXCSR[MCO])
          bit makes a 1-to-0 transition, a logical 1 is transferred into
          the receiver shift register.
        </p>
        <p>MDI is asserted by writing a '1' to MDI.</p>
        <p>MDI is negated by:
          <ol>
            <li>Writing a '0' to MDI, or</li>
            <li>Asserting <em>Controller Clear</em> (TXCSR[INIT] = '1'),
              or
            </li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1').</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>9</td>
      <td>TXACT</td>
      <td>R</td>
      <td colspan="2" align="left">
        <p>Transmitter Active</p>
        <p>TXACT is asserted when the transmitter begins sending
          data on the serial output.
        </p>
        <p>TXACT is negated when:
          <ol>
            <li>Send is negated, or</li>
            <li>Asserting <em>Controller Clear</em> (TXCSR[INIT] = '1'),
              or
            </li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1').</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>8</td>
      <td>INIT</td>
      <td>W</td>
      <td colspan="2" align="left">
        <p>Device Reset (or <em>Controller Clear</em>).</p>
        <p>Asserting INIT does the following:
          <ol>
            <li>Resets Data Set Change A  (RXCSR[DSCHGA]), and</li>
            <li>Resets Receiver Interrupt Enable (RXCSR[RXIE]), and</li>
            <li>Resets Secondary Transmitted Data (RXCSR[SECTX]), and</li>
            <li>Resets Request To Send (RXCSR[RTS]), and</li>
            <li>Resets Data Terminal Ready (RXCSR[DTR]), and</li>
            <li>Resets Data Set Change B (RXCSR[DSCHGB]), and</li>
            <li>Resets Maintenance Clock Out (TXCSR[MCO]), and</li>
            <li>Resets Maintenance Select (TXCSR[MSEL]), and</li>
            <li>Resets Maintenance Data In (TXCSR[MDI]), and</li>
            <li>Sets Transmitter Done (TXCSR[TXDONE]), and</li>
            <li>Resets Transmitter Interrupt Enable (TXCSR[TXIE]), and</li>
            <li>Resets Send (TXCSR[SEND]), and</li>
            <li>Resets Transmit Abort (TXDBUF[ABRT]), and</li>
            <li>Resets Transmit End of Message (TXDBUF[TXEOM]), and</li>
            <li>Resets Transmit Start of Message (TXDBUF[TXSOM]), and</li>
            <li>Resets  Transmitter Data Buffer (TXDBUF[TXDBUF]).</li>
          </ol>
        </p>
        <p>INIT is always read as zero</p>
      </td>
    </tr>
    <tr align="center">
      <td>7</td>
      <td>TXDONE</td>
      <td>R</td>
      <td colspan="2" align="left">
        <p>Transmitter Done</p>
        <p>TXDONE reports the state of the transmitter.</p>
        <p>TXDONE is asserted when:
          <ol>
            <li>A character is transferred from Transmitter Data Buffer
              (TXDBUF[TXDBUF]) to the transmit shift register, or
            </li>
            <li>In SDLC Mode and a FLAG character has completed sending with
              the SEND bit asserted, or
            </li>
            <li>SDLC Mode and an ABORT character has completed sending with
              the SEND bit asserted, or
            </li>
            <li>Asserting <em>Controller Clear</em> (TXCSR[INIT] = '1', or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI]).</li>
          </ol>
        </p>
        <p>TXDONE is negated by:
          <ol>
            <li>Writing to the Transmitter Data Buffer (TXDBUF[TXDBUF])
              or
            </li>
            <li>TXACT transitions to inactive. This occurs at the end
              of the data transmission.
            </li>
        </p>
        </ol>
        <p>Writes ignored.</p>
      </td>
    </tr>
    <tr align="center">
      <td>6</td>
      <td>TXIE</td>
      <td>R/W</td>
      <td colspan="2" align="left">
        <p>Transmitter Interrupt Enable</p>
        <p>TXIE enables the transmitter interrupts.</p>
        <p>TXIE is asserted by writing a '1' to TXIE.</p>
        <p>TXIE is negated by:
          <ol>
            <li>Writing a '0' to TXIE, or</li>
            <li>Asserting <em>Controller Clear</em> (TXCSR[INIT] = '1'),
              or
            </li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1').</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>5</td>
      <td>-</td>
      <td>R</td>
      <td colspan="2" align="left">
        <p>Reserved</p>
        <p>Writes ignored.</p>
        <p>Always read as zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>4</td>
      <td>SEND</td>
      <td>R/W</td>
      <td colspan="2" align="left">
        <p>Send</p>
        <p>This bit should remain set until the TXEOM bit is loaded into
          the TXDBUF. If this bit is cleared at any other time, the current
          character is finished and the transmitter output goes to a mark
          hold state.
        </p>
        <p>If SEND is cleared while TXEOM is still asserted, the current
          character being transmitted is completed. Following this
          character, and depending on the protocol being used, any
          necessary CRC and/ or control characters are transmitted.
        </p>
        <p>SEND is asserted by writing a '1' to SEND.</p>
        <p>SEND is negated by:
          <ol>
            <li>Writing a '0' to SEND, or</li>
            <li>Asserting <em>Controller Clear</em> (TXCSR[INIT] = '1'),
              or
            </li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1').</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>3</td>
      <td>HDX</td>
      <td>R/W</td>
      <td colspan="2" align="left">
        <p>Half-Duplex Mode</p>
        <p>Not implemented.</p>
        <p>HDX is asserted by writing a '1' to HDX.</p>
        <p>HDX is negated by:
          <ol>
            <li>Writing a '0' to HDX, or</li>
            <li>Asserting <em>Controller Clear</em> (TXCSR[INIT] = '1'),
              or
            </li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1').</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>2-0</td>
      <td>-</td>
      <td>R</td>
      <td colspan="2" align="left">
        <p>Reserved</p>
        <p>Writes ignored.</p>
        <p>Always read as zero.</p>
      </td>
    </tr>
  </tbody>
</table>

<h3>DUP: Transmitter Data Buffer (TXDBUF)</h3>

<p>
  The high byte of this register contains the transmitter control
  and status information, plus two status bits from the Receiver CRC
  Register and Transmitter CRC Register.
</p>

<p>
  The low byte provides the transmitter data buffer that contains
  the information to be transmitted.
</p>

<p>The TXDBUF is read/write and is byte addressable.</p>

<p align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/dup11/txdbuf.png"><br>
  <b>DUP: Transmitter Data Buffer (TXDBUF)</b>
</p>

<table border="1" align="center">
  <thead>
    <col width="51">
    <col width="79">
    <col width="41">
    <col width="855">
    <tr>
      <td colspan="4" align="center"><b>DUP: TX Data Buffer (TXDBUF) - IO Address 760306</b></td>
    </tr>
    <tr align="center">
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>15</td>
      <td>-</td>
      <td>R</td>
      <td align="left">
        <p>Reserved</p>
        <p>Writes ignored.</p>
        <p>Always read as zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>14</td>
      <td>RXCRC</td>
      <td>R</td>
      <td align="left">
        <p>Receiver CRC Register LSB.</p>
        <p>This bit contains the LSB of the Receiver CRC Register when
          configured Internal Maintenance Mode (TXCSR[MSEL] = 3). In all
          other modes, this register is zero.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>13</td>
      <td>-</td>
      <td>R</td>
      <td align="left">
        <p>Reserved</p>
        <p>Writes ignored.</p>
        <p>Always read as zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>12</td>
      <td>TXCRC</td>
      <td>R</td>
      <td align="left">
        <p>Transmitter CRC Register LSB.</p>
        <p>This bit contains the LSB of the Transmitter CRC Register when
          configured Internal Maintenance Mode (TXCSR[MSEL] = 3). In all
          other modes, this register is zero.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>11</td>
      <td>MNTT</td>
      <td>R</td>
      <td align="left">
        <p>Maintenance Timer</p>
        <p>This bit is used as a timing reference for the diagnostics.</p>
        <p>The diagnostic appears to use this signal as a delay reference
          for the modem control signals. For example, the Ring Indication
          Line has a 10 millisecond debounce period. The diagnostic changes
          the state of the line and waits, using this timer, before checking
          the input state.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>10</td>
      <td>TXABRT</td>
      <td>R/W</td>
      <td align="left">
        <p>Transmit Abort</p>
        <p>When this bit is asserted, an Abort Sequence is transmitted after
          the current character sent, if a character is in-process. The SEND
          bit should be asserted when the Abort Sequence is transmitted.
          TXDONE is set at the end of the Abort Sequence.
        </p>
        <p>TXABRT is asserted by writing a '1' to TXABRT.</p>
        <p>TXABRT is negated by:
          <ol>
            <li>Writing a '0' to TXABRT, or</li>
            <li>Asserting <em>Controller Clear</em> (TXCSR[INIT] = '1'),
              or
            </li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1').</li>
          </ol>
        </p>
        <p>Note: In the DUP11 implementation, an Abort Sequence is a sequence
          of more 8 contiguous ones.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>9</td>
      <td>TXEOM</td>
      <td>R/W</td>
      <td align="left">
        <p>Transmit End of Message</p>
        <p>Asserting this bit causes the contents of the CRC register to be
          transmitted after the current character.
        </p>
        <p>TXEOM is asserted by writing a '1' to TXEOM.</p>
        <p>TXEOM is negated by:
          <ol>
            <li>Writing a '0' to TXEOM, or</li>
            <li>Asserting <em>Controller Clear</em> (TXCSR[INIT] = '1'),
              or
            </li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1').</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>8</td>
      <td>TXSOM</td>
      <td>R/W</td>
      <td align="left">
        <p>Transmit Start of Message.</p>
        <p>In SDLC Mode, asserting TXSOM causes a Flag Character to be
          sent. If the TXDBUF[TXSOM] bit is still asserted at the end of the
          character, another Flag Character will be sent. At the end of each
          flag character, the CRC register is reset. The Flag Character is
          generated by the USRT transmitter – it does not come from the
          TXDBUF[TXDAT] register.
        </p>
        <p>In DDCMP Mode, asserting this bit causes the CRC register to be
          initialized at the end of each character that is transmitted.
          This is the only difference between data and SYN characters as
          they both come from the TXDBUF[TXDAT]
          register.
        </p>
        <p>TXSOM is asserted by writing a '1' to TXSOM.</p>
        <p>TXSOM is negated by:
          <ol>
            <li>Writing a '0' to TXSOM, or</li>
            <li>Asserting <em>Controller Clear</em> (TXCSR[INIT] = '1'),
              or
            </li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1').</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>7-0</td>
      <td>TXDAT</td>
      <td>R/W</td>
      <td align="left">
        <p>Transmit Data</p>
        <p>TXDAT is asserted by writing ones to TXDAT.</p>
        <p>TXDAT is negated by:
          <ol>
            <li>Writing a zeros to TXDAT, or</li>
            <li>Asserting <em>Controller Clear</em> (TXCSR[INIT] = '1'),
              or
            </li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1').</li>
          </ol>
        </p>
      </td>
    </tr>
  </tbody>
</table>

<h2>DUP: Interrupts</h2>

<h3>DUP: Receiver Interrupt</h3>

<h3>DUP: Transmitter Interrupt</h3>

<h2>DUP: DSDUA Transcript</h2>

<p>A transcript of the DUP11 Diagnostic Tests is included below:</p>

<pre>

SMMON CMD - DSDUA

DSDUA DECSYSTEM 2020 DUP-11 DIAGNOSTICS
VERSION 0.2, SV=0.3, CPU#=2020, MCV=130, MCO=470, HO=0, KASW=003740 000000

TTY SWITCH CONTROL ? - 0,S OR Y <CR> - 0
SWITCHES = 000000 000000


'COMMAND MODE' IS INDICATED WHEN THE PROGRAM TYPES
 AN "*" AT THE LEFT SIDE OF THE TERMINAL. TO RE-START
THE ONCE ONLY DIALOG FROM 'COMMAND MODE' TYPE "&".

IS THE DUP-11 UNIT #1 OR #2 ?1

DO YOU WANT A MAP OF THE DUP-11 STATUS ? Y OR N <CR> - Y

IS THE H325 TURN AROUND CONNECTER IN PLACE ? Y OR N <CR> - Y
* INITIAL DUP STATUS MAP *

UNIBUS ADAPTER IS #03
DUP11 IS          #01


********************
RXCSR :000000 041002
RXDBUF:000000 000000
TXCSR :000000 000200
TXDBUF:000000 000000
UASTAT:000000 002000


TYPE ? TO GET FORMAT ON (TERMINAL), OR % TO GET SUMMARY OF CONTROLLER
TESTS, (SEE TEXT FILE FOR CONTROL OF SUMMARY OUTPUT DEVICE SELECTION.)

*%


TEST.1-- *REGISTER ACCESS TEST*
TEST.2-- *TXCSR REGISTER R/W TEST*
TEST.3-- *TXCSR HI-BYTE TEST*
TEST.4-- *TXCSR LO-BYTE TEST*
TEST.5-- *TXCSR CLEAR TEST (MRESET)*
TEST.6-- *TXCSR CLEAR TEST (UBINIT)*
TEST.7-- *RXCSR REGISTER R/W TEST*
TEST.10-- *RXCSR HI-BYTE TEST*
TEST.11-- *RXCSR LO-BYTE TEST*
TEST.12-- *RXCSR CLEAR TEST (MRESET)*
TEST.13-- *RXCSR CLEAR TEST (UBINIT)*
TEST.14-- *TXDBUF REGISTER R/W TEST*
TEST.15-- *TXDBUF CLEAR TEST (MRESET)*
TEST.16-- *TXDBUF CLEAR TEST (UBINIT)*
TEST.17-- *PARCSR/RXDBUF CLEAR TEST (MRESET)*
TEST.20-- *PARCSR/RXDBUF CLEAR TEST (UBINIT)*
TEST.21-- *PARCSR REGISTER WRITE/RXDBUF READ TEST*
TEST.22-- *TXCSR REGISTER READ ONLY TEST*
TEST.23-- *RXCSR REGISTER READ ONLY TEST*
TEST.24-- *TXCSR 0'S DISTURB TEST*
TEST.25-- *TXDBUF 0'S DISTURB TEST*
TEST.26-- *RXCSR 0'S DISTURB TEST*
TEST.27-- *RXDBUF 0'S DISTURB TEST*
TEST.30-- *SYSTEM TEST MODE/FREE RUNNING CLOCK TEST*
TEST.31-- *INTERNAL MAINT MODE/STATIC XMITTER FCNS (SEND-TXDONE-TSOM)*
TEST.32-- *INTERNAL MAINT MODE/STATIC XMITTER FCNS (TXDBUF-TXACT-
           TSOM-TRANSMITTED DATA-TXDONE)*
TEST.33-- *INTERNAL MAINT MODE/IDLE FLAGS TEST*
TEST.34-- *INTERNAL MAINT MODE/BASIC XMITTER TEST*
TEST.35-- *INTERNAL MAINT MODE/ABORT SEQUENCE TEST*
TEST.36-- *MAINT MODE/DATA UNDER-RUN TEST*
TEST.37-- *INTERNAL MAINT MODE/'SEND//TEOM' INTERACTION TEST
           (WITHOUT BIT STUFF)*
TEST.40-- *INTERNAL MAINT MODE/'SEND/TEOM' INTERACTION TEST
           (WITH BIT STUFF)*
TEST.41-- *INTERNAL MAINT MODE/'DATA UNDER-RUN'TEST*
TEST.42-- *INTERNAL MAINT MODE/'TSOM//TEOM'TEST*
TEST.43--*INTERNAL MAINT MODE (TEST OF THE BCC OPERATION
          USING CRC.CCITT FOR THE POLYNOMIAL)TEST*
TEST.44-- *INTERNAL MAINT MODE/RCVR EN-RCVR ACTIVE-RSOM
           (PRIMARY MODE) TEST*
TEST.45-- *INTERNAL MAINT MODE/RCVR EN-RCVR ACTIVE-RSOM
           (SECONDARY MODE) TEST*
TEST.46-- *INTERNAL MAINT MODE/'REOMM//RXDONE' (PRIMARY MODE) TEST*
TEST.47-- *INTERNAL MAINT MODE/'REOM//RXDONE'
           (SHARED ZERO BIT IN FLAG-PRIMARY MODE)TEST*
TEST.50--*INTERNAL MAINT MODE/'REOM//RXDONE '(IN SECONDARY MODE) TEST *
TEST.51--*INTERNAL MAINT MODE /'ABORT//RXDONE' (PRIMARY MODE) TEST*
TEST.52--*INTERNAL MAINTNANCE MODE /'ABORT//RXDONE'
          (SECONDARY MODE) TEST*
TEST.53--*INTERNAL MAINTNANCE MODE /'RXDERR/OVRRUN' (PRIMARY MODE)TEST*
TEST.54--*INTERNAL MAINTNANCE MODE/'RXDERR//OVRRUN'(SECONDARY MODE)TEST*
TEST.55--*INTERNAL MAINT MODE/ 'TXDBUF//RXDBUF'
           (SPECIFIC DATA PATERNS THRU RECIEVER IN PRIMARY MODE) TEST*
TEST.56--*SYSTEM TEST MODE (VERIFY THAT THE DEVICE WILL WORK WITH ALL
          POSSIBLE SECONDARY STATION ADDRESSES)TEST*
TEST.57--*INTERNAL MAINTNANCE MODE(TEST OF THE BCC OPERATION USING
          CRC.CCITT FOR THE POLYNOMIAL)TEST*
TEST.60--*INTERNAL MAINT MODE (IDLE STATE) TEST*
TEST.61--*EXTERNAL MAINT MODE 'DTR//DSR!RING' TEST*
TEST.62--*EXTERNAL MAINT MODE 'RTS//CTS!CARDET' TEST*
TEST.63--*EXTERNAL MAINT MODE 'STD//SRD' TEST*
TEST.64--*EXTERNAL MAINT MODE (RXCSR) TEST*
TEST.65--*SYSTEM TEST MODE(TRANSMITTER INTERRUPT)TEST*
TEST.66--*SYSTEM TEST MODE(TRANSMITER INTERRUPT)TEST*
TEST.67--*EXTERNAL MAINT MODE(RECIEVER INTERRUPT)TEST*
TEST.70--*SYSTEM TEST MODE(RECIEVER INTERRUPT TEST)*
TEST.71--*SYSTEM TEST MODE(RECIEVER INTERRUPT) TEST*
TEST.72--*SYSTEM TEST MODE(INTERRUPTS)TEST*
TEST.73--*SYSTEM TEST MODE(INTERRUPT)TEST*
TEST.74--*SYSTEM TEST MODE 'RXDONE//INTERRUPT' TEST*
TEST.75--*SYSTEM TEST MODE 'TABORT//INTERRUPT' TEST*




*A
STARTING *BASIC REGISTER TESTING*
*ACCESSING REGISTER:000003760300
*ACCESSING REGISTER:000003760302
*ACCESSING REGISTER:000003760304
*ACCESSING REGISTER:000003760306
STARTING *REGISTER DISTURB TESTING*
STARTING *INTERNAL MAINTENANCE MODE (TRANSMITTER) TESTING*
STARTING *INTERNAL MAINTENANCE MODE (RECEIVER) TESTING*
STARTING *SYSTEM & EXTERNAL MAINTNANCE* TESTING
END PASS 1.

</pre>

<h2>DUP: FPGA Status</h2>

<p>
  The DSDUA diagnostics only tests the DUP11 in SDLC mode; it does
  not perform any testing in DDCMP mode.
  The documentation for DDCMP mode is somewhat limited.
</p>

<p>The diagnostic status is summarized below:</p>

<pre>
                           DIAGNOSTIC                              Result
------------------------------------------------------------------ ------
DSDUAB0 DECSYSTEM 2020 DUP-11 DIAGNOSTICS                          <span style="color: #00b050">Pass</span>

</pre>
