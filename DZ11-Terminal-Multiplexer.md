<!--
Copyright 2023 Rob Doyle
SPDX-License-Identifier: GPL-2.0
-->

<h1>DZ: Terminal Multiplexer</h1>

<p>
  The DZ11 is an asynchronous multiplexer that provides an interface
  between the KS10 processor and eight asynchronous serial ports.
  It provides a means to control baud rate, character length,
  number of stop bits, parity, and transmitter/receiver interrupts
  for each of the eight serial ports.
  Lastly, the DZ11 provides some FIFO buffering (DEC called it a SILO)
  so that the KS10 processor did not need to service the DZ11 on every
  character that was received.
</p>

<p>
  While this implementation of the DZ11 was designed using the
  Programming Manual, Technical Manual, and Users Guide; the schematics
  have subsequently become available.
  The following documenation is available:
  <ul>
    <li><a href="https://vt100.net/mirror/hcps/dz11mm.pdf">DZ11 Maintenance Manual (EK-DZ11-MM-PRE)</a></li>
    <li><a href="http://bitsavers.org/pdf/dec/unibus/EK-DZ110-TM-002_DZ11_Asynchronous_Multiplexer_Technical_Manual_Oct78.pdf">DZ11 Asynchronous Multiplexer Technical Manual (EK-DZ110-TM-002)</a></li>
    <li><a href="http://bitsavers.org/pdf/dec/unibus/EK-DZ110-UG-002_DZ11_Users_Guide_Feb79.pdf">DZ11 Users Guide (EK-OZ110-UG-002)</a></li>
    <li><a href="http://bitsavers.org/pdf/dec/unibus/MP00132-DZ11-A-B-E_Rev_A_1977.pdf">DZ11-A, DZ11-B, DZ11-E Schematic, RS232, Rev A, 1977</a></li>
    <li><a href="http://bitsavers.org/pdf/dec/unibus/MP00253_DZ11-C-D-F_20ma_EngrDrws_197708.pdf">DZ11-C, DZ11-D, DZ11-F Schematic, 20mA, Rev A, 1977</a></li>
    <li><a href="http://bitsavers.org/pdf/dec/unibus/MP00132_DZ11_RevB_Engineering_Drawings_May78.pdf">DZ11-A, DZ11-B, DZ11-E Schematic, RS232, Rev B, 1978</a></li>
  </ul>
</p>

<p align="center">
  <img src="images/dz11.png"><br>
  <b>DZ: DZ11 Block Diagram</b>
</p>

<p>
  The DZ11 module is fully parameterized for IO Base Address,
  Interrupt Number, Interrupt Vector, and supports the four device
  configuration.
  The DZ11 configuration which is documented in the Appendix B.3
  of the KS10 Technical Manual and is summarized below.
</p>

<table border="1" align="center">
  <thead>
    <col width="200">
    <col width="200">
    <col width="200">
    <col width="200">
    <col width="200">
    <tr>
      <td colspan="5" align="center"><b>DZ: DZ11 Configuration</b></td>
    </tr> 
    <tr>
      <th>Device</th>
      <th>UBA</th>
      <th>Interrupt</th>
      <th>Interrupt<br>Vector</th>
      <th>Base<br>Address</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>DZ11 #1</td>
      <td>UBA 3</td>
      <td>5</td>
      <td>000340 (RX)<br>000344 (TX)</td>
      <td>760010</td>
    </tr>
    <tr align="center">
      <td>DZ11 #2</td>
      <td>UBA 3</td>
      <td>5</td>
      <td>000350 (RX)<br>000354 (TX)</td>
      <td>760020</td>
    </tr>
    <tr align="center">
      <td>DZ11 #3</td>
      <td>UBA 3</td>
      <td>5</td>
      <td>000360 (RX)<br>000364 (TX)</td>
      <td>760030</td>
    </tr>
    <tr align="center">
      <td>DZ11 #4</td>
      <td>UBA 3</td>
      <td>5</td>
      <td>000370 (RX)<br>000374 (TX)</td>
      <td>760040</td>
    </tr>
  </tbody>
</table>

<p>
  The KS10 FPGA currently is only configured for the DZ11 at the 3760010
  IO Base Address.
</p>

<p>
  Note: Although the manual mentions the IO Addresses, Interrupt, and
  Interrupt Vector shown in the table above; at least the DSDZA
  diagnostic searches for adapters at IO Addresses between 3760010
  and 3762770 - which is consistent with the floating address space.
</p>

<p>
  Although the DZ11 supports 8 serial interface, the KS10 FPGA IO
  board only provides seven TTY interfaces.
  The other TTY interface is tied-off internally.
  The 8th serial interface is used by the LP20 interface.
</p>

<p>
  I have been thinking more and more about providing an alternate
  DZ11 design that routes the 8 TTY ports through an Ethernet
  interface.
  The DZ11 has a FIFO for the receive data which would make a clean
  interface between a telnet-like daemon in the console and the
  remainder of the DZ11 hardware.
  Something similar could be implemented for the transmit data.
</p>

<h2>DZ: DZ11 Register Set</h2>

<p>
  The KS10 FPGA implementation of the DZ11 attempts to be register
  compatible with the DEC DZ11.
  The register interface is summarized in the following sections.
</p>

<p>A summary of DZ11 registers is shown below:</p>

<table border="1" align="center">
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="800">
    <tr>
      <td colspan="4" align="center"><b>DZ: DZ11 Register Summary</b></td>
    </tr> 
    <tr>
      <th>Register<br>Offset)</th>
      <th>Register<br>Name</th>
      <th>Access</th>
      <th>Register Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>760010</td>
      <td><a href="DZ11-Terminal-Multiplexer#dz11-control-and-status-register-csr">CSR</a></td>
      <td>Byte<br>(R/W)</td>
      <td align="left">Control/Status Register</td>
    </tr>
    <tr align="center">
      <td>760012</td>
      <td><a href="DZ11-Terminal-Multiplexer#dz11-receiver-buffer-register-rbuf">RBUF</a></td>
      <td>Word<br>(RO)</td>
      <td align="left">Receiver Buffer Register</td>
    </tr>
    <tr align="center">
      <td>760012</td>
      <td><a href="DZ11-Terminal-Multiplexer#dz11-line-parameter-register-lpr">LPR</a></td>
      <td>Word<br>(WO)</td>
      <td align="left">Line Parameter Register</td>
    </tr>
    <tr align="center">
      <td>760014</td>
      <td><a href="DZ11-Terminal-Multiplexer#dz11-transmit-control-register-tcr">TCR</a></td>
      <td>Byte<br>(R/W)</td>
      <td align="left">Transmit Control Register</td>
    </tr>
    <tr align="center">
      <td>760016</td>
      <td><a href="DZ11-Terminal-Multiplexer#dz11-modem-status-register-msr">MSR</a></td>
      <td>Byte<br>(RO)</td>
      <td align="left">Modem Status Register</td>
    </tr>
    <tr align="center">
      <td>760016</td>
      <td><a href="DZ11-Terminal-Multiplexer#dz11-transmit-data-register-tdr">TDR</a></td>
      <td>Byte<br>(WO)</td>
      <td align="left">Transmitter Data Register</td>
    </tr>
  </tbody>
</table>

<h3>DZ: Control and Status Register (DZCSR)</h3>

<p>
  The CSR controls the operation of the DZ11 and provides status
  information such as flags, interrupts, and maintenance.
</p>

<p>The CSR is read/write and can be accessed as bytes or words.</p>

<p align="center">
  <img src="images/dz11/csr.png"><br>
  <b>DZ: Control and Status Register (DZCSR) </b>
</p>

<table border="1" align="center">
  <thead>
    <col width="51">
    <col width="79">
    <col width="41">
    <col width="855">
    <tr>
      <td colspan="4" align="center"><b>DZ: Control/Status Register (DZCSR) - IO Address 760010</b></td>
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
      <td>TRDY</td>
      <td>R</td>
      <td align="left">
        <p>Transmitter Ready</p>
        <p>This bit is set when a line with the LINE ENB bit asserted
          has an empty transmit buffer</p>
        <p>This bit is cleared by:
          <ol>
            <li>Loading Data into the Transmitter Buffer (TDR), or</li>
            <li>Negating the line (TCR[LIN]) associated with CSR[TLINE], or</li>
            <li>Asserting Controller Clear (CSR[CLR]), or</li>
            <li>Asserting IO Bridge Clear (UBACSR[INI]).</li>
          </ol>
        </p>
        <p>When this bit is asserted and transmitter interrupts are
          enabled (CSR[TIE] = 1), a transmitter interrupt is generated.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>14</td>
      <td>TIE</td>
      <td>R/W</td>
      <td align="left">
        <p>Transmitter Interrupt Enable</p>
        <p>Asserting this bit enables transmitter interrupts.</p>
        <p>This bit is set by writing a one.</p>
        <p>This bit is cleared by:
          <ol>
            <li>Writing a zero, or</li>
            <li>Asserting Controller Clear (CSR[CLR]), or</li>
            <li>Asserting IO Bridge Clear (UBACSR[INI]).</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>13</td>
      <td>SA</td>
      <td>R</td>
      <td align="left">
        <p>Silo Alarm</p>
        <p>This bit indicates the Receiver SILO status</p>
        <p>This bit is asserted when the 16th character has been
          written into the receive FIFO.
        </p>
        <p>This bit is cleared by:
          <ol>
            <li>Reading the Receiver Buffer Register (RBUF) or</li>
            <li>Negating the Silo Alarm Enable bit (CSR[SAE]), or</li>
            <li>Asserting Controller Clear (CSR[CLR]), or</li>
            <li>Asserting IO Bridge Clear (UBACSR[INI]).</li>
          </ol>
        </p>
        <p>When this bit is asserted and the Silo Alarm is enabled
          (CSR[SAE] = 1) and receiver interrupts are enabled (CSR[RIE] = 1),
          a receiver interrupt is generated.
        </p>
        <p>Note: The Silo Alarm (SA) is unrelated to the FIFO depth.
          The SA just independently counts characters.
          When the SA flag is asserted, the FIFO must be emptied
          because the SA flag will not be asserted again until
          another 16 characters are written to the FIFO.
          IOW, if you don’t empty the FIFO, the SA will be incorrect.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>12</td>
      <td>SAE</td>
      <td>R/W</td>
      <td align="left">
        <p>SILO Alarm Enable</p>
        <p>This bit enables the SILO Alarm (SA) interrupt.</p>
        <p>This bit is set by writing a one.</p>
        <p>This bit is cleared by:
          <ol>
            <li>Writing a zero, or</li>
            <li>Asserting Controller Clear (CSR[CLR]), or</li>
            <li>Asserting IO Bridge Clear (UBACSR[INI]).</li>
          </ol>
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
        <p>Read as zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>10-8</td>
      <td>TLINE[2:0]</td>
      <td>R</td>
      <td align="left">
        <p>Transmit Line</p>
        <p>When a transmitter is ready (CSR[TRDY] = 1), these bits
          indicate which of the transmitters can accept a character
          to transmit.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>7</td>
      <td>RDONE</td>
      <td>R</td>
      <td align="left">
        <p>Receiver Done</p>
        <p>This bit is asserted when the Receiver FIFO is not empty.</p>
        <p>When this bit is asserted and the SILO Alarm Interrupt is
          disabled (CSR[SAE] = 0) and receiver interrupts are enabled
          (CSR[RIE] = 1), a receiver interrupt is generated.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>6</td>
      <td>RIE</td>
      <td>R/W</td>
      <td align="left">
        <p>Receiver Interrupt Enable</p>
        <p>This bit enables receiverer interrupts.</p>
        <p>This bit is set by writing a one.</p>
        <p>This bit is cleared by:
          <ol>
            <li>Writing a zero, or</li>
            <li>Asserting Controller Clear (CSR[CLR]), or</li>
            <li>Asserting IO Bridge Clear (UBACSR[INI]).</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>5</td>
      <td>TIE</td>
      <td>R/W</td>
      <td align="left">
        <p>Master Scan Enable</p>
        <p>This bit enables the receiver, transmitter, and FIFO</p>
        <p>This bit is set by writing a one.</p>
        <p>This bit is cleared by:
          <ol>
            <li>Writing a zero, or</li>
            <li>Asserting Controller Clear (CSR[CLR]), or</li>
            <li>Asserting IO Bridge Clear (UBACSR[INI]).</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>4</td>
      <td>CLR</td>
      <td>R/W</td>
      <td align="left">
        <p>Controller Clear</p>
        <p>When asserted, this bit clears the Receiver FIFO,
          all UARTS, and the CSR.
          This triggers a 15µS one-shot in the KS10.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>3</td>
      <td>MAINT</td>
      <td>R/W</td>
      <td align="left">
        <p>When this bit is asserted, the transmitted serial data is
          looped back to the receiver.
        </p>
        <p>This bit is set by writing a one.</p>
        <p>This bit is cleared by:
          <ol>
            <li>Writing a zero, or</li>
            <li>Asserting Controller Clear (CSR[CLR]), or</li>
            <li>Asserting IO Bridge Clear (UBACSR[INI]).</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>2-0</td>
      <td>-</td>
      <td>R</td>
      <td align="left">
        <p>Reserved</p>
        <p>Writes ignored.</p>
        <p>Read as zero.</p>
      </td>
    </tr>
  </tbody>
</table>

<h3>DZ: Receiver Buffer Register (DZRBUF)</h3>

<p>
  The RBUF contains the received character and receive character
  status bits.
</p>

<p>
  The RBUF is read/only and should only be accessed as a word.
  The RBUF register is essentially the interface to the receiver
  data FIFO. All of the bits in this register (except DVAL) are
  popped from the receiver data FIFO.
</p>

<p align="center">
  <img src="images/dz11/rbuf.png"><br>
  <b>DZ: Receiver Buffer Register (DZRBUF)</b>
</p>

<table border="1" align="center">
  <thead>
    <col width="51">
    <col width="79">
    <col width="41">
    <col width="855">
    <tr>
      <td colspan="4" align="center"><b>DZ: Receiver Buffer Register (DZRBUF) - IO Address 760012</b></td>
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
      <td>DVAL</td>
      <td>R</td>
      <td align="left">
        <p>Data Valid.</p>
        <p>This bit is asserted when there is valid data at the FIFO output.
          I.e., the FIFO is not empty.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>14</td>
      <td>OVRE</td>
      <td>R</td>
      <td align="left">
        <p>Overrun Error.</p>
        <p>This bit is asserted when a received character has been
          replaced by this received character because the FIFO was full.
        </p>
        <p>The FIFO overwrites the last character when the FIFO is full
          and a character is written.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>13</td>
      <td>FRME</td>
      <td>R</td>
      <td align="left">
        <p>Framing Error.</p>
        <p>Asserted when any stop bits are missing.</p>
      </td>
    </tr>
    <tr align="center">
      <td>12</td>
      <td>PARE</td>
      <td>R</td>
      <td align="left">
        <p>Parity Error.</p>
        <p>Asserted when parity is enabled and the received parity
          is incorrect.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>11</td>
      <td>-</td>
      <td>R</td>
      <td align="left">
        <p>Reserved.</p>
        <p>Always read as zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>10-8</td>
      <td>RXLINE[2:0]</td>
      <td>R</td>
      <td align="left">
        <p>Received line.</p>
        <p>This field indicates the line number of the received
          character.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>7-0</td>
      <td>RXCHAR[7:0]</td>
      <td>R</td>
      <td align="left">Received character.</td>
    </tr>
  </tbody>
</table>

<h3>DZ: Line Parameter Register (DZLPR)</h3>

<p>The LPR controls the UART parameters for the selected UART.</p>

<p>
  The LPR is write-only and should only be accessed as a word.
  This IO address is shared with the Receiver Buffer Register.
  A lot of the design is constrained by the COM5016 baud rate
  generator and the AY-5-1012 UART chip that was selected for
  the original DZ11.
</p>

<p align="center">
  <img src="images/dz11/lpr.png"><br>
  <b>DZ: Line Parameter Register (DZLPR)</b>
</p>

<table border="1" align="center">
  <thead>
    <col width="51">
    <col width="79">
    <col width="41">
    <col width="41">
    <col width="814">
    <tr>
      <td colspan="5" align="center"><b>DZ: Line Parameter Register (DZLPR) - IO Address 760012</b></td>
    </tr> 
    <tr>
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <td colspan="2"><b>Description</b></td>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>15<br>-<br>13</td>
      <td>-</td>
      <td>W</td>
      <td colspan="2" align="left">
        <p>Reserved</p>
        <p>Writes ignored.</p>
      </td>
    </tr>
    <tr align="center">
      <td>12</td>
      <td>RXEN</td>
      <td>W</td>
      <td colspan="2" align="left">
        <p>Receiver clock enable.</p>
        <p>This enables the UART receiver clock selected by LPR[LINE].</p>
        <p>This bit is set by writing a one.</p>
        <p>This bit is cleared by:
          <ol>
            <li>Writing a zero, or</li>
            <li>Asserting Controller Clear (CSR[CLR]), or</li>
            <li>Asserting IO Bridge Clear (UBACSR[INI]).</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td rowspan="18">11-8</td>
      <td rowspan="18">BAUD[3:0]</td>
      <td rowspan="18">W</td>
      <td colspan="2" align="left">Baud rate selection.</td>
    </tr>
    <tr align="center">
      <td><b>BAUD[3:0]</b></td>
      <td><b>Baud Rate</b></td>
    </tr>
    <tr align="center">
      <td>0000</td>
      <td align="left">50</td>
    </tr>
    <tr align="center">
      <td>0001</td>
      <td align="left">75</td>
    </tr>
    <tr align="center">
      <td>0010</td>
      <td align="left">110</td>
    </tr>
    <tr align="center">
      <td>0011</td>
      <td align="left">134.5</td>
    </tr>
    <tr align="center">
      <td>0100</td>
      <td align="left">150</td>
    </tr>
    <tr align="center">
      <td>0101</td>
      <td align="left">300</td>
    </tr>
    <tr align="center">
      <td>0110</td>
      <td align="left">600</td>
    </tr>
    <tr align="center">
      <td>0111</td>
      <td align="left">1200</td>
    </tr>
    <tr align="center">
      <td>1000</td>
      <td align="left">1800</td>
    </tr>
    <tr align="center">
      <td>1001</td>
      <td align="left">2000</td>
    </tr>
    <tr align="center">
      <td>1010</td>
      <td align="left">2400</td>
    </tr>
    <tr align="center">
      <td>1011</td>
      <td align="left">3600</td>
    </tr>
    <tr align="center">
      <td>1100</td>
      <td align="left">4800</td>
    </tr>
    <tr align="center">
      <td>1101</td>
      <td align="left">7200</td>
    </tr>
    <tr align="center">
      <td>1110</td>
      <td align="left">9600</td>
    </tr>
    <tr align="center">
      <td>1111</td>
      <td align="left">19200</td>
    </tr>
    <tr align="center">
      <td rowspan="6">7-6</td>
      <td rowspan="6">PAR[1:0]</td>
      <td rowspan="6">W</td>
      <td colspan="2" align="left">Parity selection.</td>
    </tr>
    <tr align="center">
      <td><b>PAR[1:0]</b></td>
      <td><b>Parity</b></td>
    </tr>
    <tr align="center">
      <td>00</td>
      <td align="left">No parity</td>
    </tr>
    <tr align="center">
      <td>01</td>
      <td align="left">Odd parity</td>
    </tr>
    <tr align="center">
      <td>10</td>
      <td align="left">No parity</td>
    </tr>
    <tr align="center">
      <td>11</td>
      <td align="left">Even parity</td>
    </tr>
    <tr align="center">
      <td rowspan="4">5</td>
      <td rowspan="4">STOP</td>
      <td rowspan="4">W</td>
      <td colspan="2" align="left">Number of Stop Bits.</td>
    </tr>
    <tr align="center">
      <td><b>Stop</b></td>
      <td><b>Number of Stop Bits.</b></td>
    </tr>
    <tr align="center">
      <td>0</td>
      <td align="left">1 Stop Bit</td>
    </tr>
    <tr align="center">
      <td>1</td>
      <td align="left">2 Stop Bits</td>
    </tr>
    <tr align="center">
      <td rowspan="6">4-3</td>
      <td rowspan="6">LEN[1:0]</td>
      <td rowspan="6">W</td>
      <td colspan="2" align="left">Character Length.</td>
    </tr>
    <tr align="center">
      <td><b>LEN[1:0]</b></td>
      <td><b>Character Length.</b></td>
    </tr>
    <tr align="center">
      <td>00</td>
      <td align="left">5 bits (Baudot)</td>
    </tr>
    <tr align="center">
      <td>01</td>
      <td align="left">6 bits</td>
    </tr>
    <tr align="center">
      <td>10</td>
      <td align="left">7 bits</td>
    </tr>
    <tr align="center">
      <td>11</td>
      <td align="left">8 bits</td>
    </tr>
    <tr align="center">
      <td>2-0</td>
      <td>LINE[2:0]</td>
      <td>R</td>
      <td colspan="2" align="left">Line Number</td>
    </tr>
  </tbody>
</table>

<h3>DZ: Transmit Control Register (DZTCR)</h3>

<p>
  The upper 8-bits of the TCR control the DTR signals for each line.
  The lower 8-bits of the TCR enable the UART transmitters for each line.
</p>

<p>The TCR is read/write and can be accessed as bytes or words.</p>

<p align="center">
  <img src="images/dz11/tcr.png"><br>
  <b>DZ: Transmit Control Register (DZTCR)</b>
</p>

<table border="1" align="center">
  <thead>
    <col width="51">
    <col width="79">
    <col width="41">
    <col width="855">
    <tr>
      <td colspan="4" align="center"><b>DZ: Transmit Control Register (DZTCR) - IO Address 760014</b></td>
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
      <td>15:8</td>
      <td>DTR[7:0]</td>
      <td>R/W</td>
      <td align="left">
        <p>Data Terminal Ready</p>
        <p>These 8 registers control the state of the Data Terminal
          Ready (DTR) output signal for each of the 8 UARTs.
        </p>
        <p>The DTR bits are asserted by writing ones.</p>
        <p>The DTR bits are negated by:
          <ol>
            <li>Writing zeros, or</li>
            <li>Asserting IO Bridge Clear (UBACSR[INI]).</li>
          </ol>
        </p>
        <p>Note: the DTR signals are implemented but are terminated
          (open) at the FPGA top level. The FPGA interface does not
          include these pins.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>7:0</td>
      <td>LIN[7:0]</td>
      <td>R/W</td>
      <td align="left">
        <p>Line Enable</p>
        <p>These 8 registers control whether or not the associated
          UART transmitter is enabled.
          When enabled, an empty transmitter buffer will trigger a
          transmitter interrupt and/or set the CSR[TRDY] bit.
        </p>
        <p>The LIN bits are asserted by writing ones.</p>
        <p>The LIN bits are negated by:
          <ol>
            <li>Writing zeros, or</li>
            <li>Asserting Controller Clear (CSR[CLR]), or</li>
            <li>Asserting IO Bridge Clear (UBACSR[INI]).</li>
          </ol>
        </p>
      </td>
    </tr>
  </tbody>
</table>

<h3>DZ: Modem Status Register (DZMSR)</h3>

<p>
  This MSR accepts CO and RI inputs for each of the receiver lines.  This
  register is read-only and the address is shared with the Transmit Data
  Register. The MSR can be accessed as either bytes or words.
</p>

<p align="center">
  <img src="images/dz11/msr.png"><br>
  <b>DZ: Modem Status Register (DZMSR)</b>
</p>

<table border="1" align="center">
  <thead>
    <col width="51">
    <col width="79">
    <col width="41">
    <col width="855">
    <tr>
      <td colspan="4" align="center"><b>DZ: Modem Status Register (DZMSR) - IO Address 760016</b></td>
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
      <td>15:8</td>
      <td>CO[7:0]</td>
      <td>R</td>
      <td align="left">
        <p>Carrier Detect</p>
        <p>These bits reflect the state of the 8 Carrier Detect (CO)
          signals.
        </p>
        <p>Note: these signals are controlled by the DZ11 Console
          Control Register but are otherwise unused.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>7:0</td>
      <td>RI[7:0]</td>
      <td>W</td>
      <td align="left">
        <p>Ring Indication.</p>
        <p>These bits reflect the state of the 8 Ring Indication (RI)
          signals.
        </p>
        <p>Note: these signals are controlled by the DZ11 Console Control
          Register but are otherwise unused.
        </p>
      </td>
    </tr>
  </tbody>
</table>

<h3>DZ: Transmit Data Register (DZTDR)</h3>

<p>
  Data written to the TDR is transmitted by selected transmitter UART.
  This register is write-only and the address is shared with the
  Modem Status Register.
  The TDR can be accessed as either bytes or words.
</p>

<p align="center">
  <img src="images/dz11/tdr.png"><br>
  <b>DZ: Transmit Data Register (DZTDR)</b>
</p>

<table border="1" align="center">
  <thead>
    <col width="51">
    <col width="79">
    <col width="41">
    <col width="855">
    <tr>
      <td colspan="4" align="center"><b>DZ: Transmitter Data Register (DZTDR) - IO Address 760016</b></td>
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
      <td>15:8</td>
      <td>BRK[7:0]</td>
      <td>W</td>
      <td align="left">
        <p>Break</p>
        <p>The BRK bits are asserted by writing ones.</p>
        <p>The BRK bits are negated by:
          <ol>
            <li>Writing zeros, or</li>
            <li>Asserting Controller Clear (DZCSR[CLR]), or</li>
            <li>Asserting IO Bridge Clear (UBACSR[INI]).</li>
          </ol>
        </p>
        <p>While a BRK bit is set, the associated line transmits
          zeros continuously.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>7:0</td>
      <td>TBUF[7:0]</td>
      <td>W</td>
      <td align="left">
        <p>Transmitter Buffer</p>
        <p>Data written to this register is written to the UART
          transmitter buffer that is selected by CSR[TLINE] register
          bits.
        </p>
      </td>
    </tr>
  </tbody>
</table>

<h2>DZ: Interrupts</h2>

<p>This section describes the DZ11 Interrupts.</p>

<h3>DZ: Transmitter Interrupt</h3>

<p>
  A transmitter interrupt occurs when the transmitter interrupt is
  enabled (CSR[TIE] = 1) and the transmitter ready signal (CSR[TRDY])
  transitions to asserted.
</p>

<h3>DZ: Receiver Interrupt</h3>

<p>
  A receiver interrupt occurs under one of two mutually exclusive
  conditions:
  <ol>
    <li>The SILO Alarm Interrupt is disabled (CSR[SAE] = 0) and the
      receiver done signal (CSR[RDONE]) is asserted, or
    </li>
    <li>The SILO Alarm Interrupt is enabled (CSR[SAE] = 1) and the
      SILO alarm signal (CSR[SA]) is asserted.
    </li>
  </ol>
</p>

<p>
  If the program then dismisses the receiver interrupt, the DZ11
  will interrupt when another character is available (which may be
  immediately if additional characters were placed in the silo
  while the interrupt was being serviced).
  Alternatively, the interrupt service routine may respond to the
  interrupt by emptying the silo before dismissing the interrupt.
</p>

<h2>DZ: Status</h2>

<p>The DZ11 is fully implemented, stable, and passes all diagnostics.</p>

<p>
  Note: The DSDZA diagnostic needs patched to in order to work correctly
  with the KS10 FPGA.
  The DSDZA diagnostic uses instruction-based timing loops for
  timeouts and these timeout need to be modified (increased significantly)
  to work with the faster FPGA implementation.
  Fortunately the delay count is tabularized with one entry for each
  baud rate.
  This table is called "DLYTBL:" and is at location 035650.
</p>

<p>The diagnostic status is summarized below:</p>

<pre>
                           DIAGNOSTIC                            Result
---------------------------------------------------------------- ------
DSDZAB0 DECSYSTEM 2020 DZ11 ASYNC L MUX  . . . . . . . . . . . . <span style="color: #00b050">Pass</span>
</pre>
