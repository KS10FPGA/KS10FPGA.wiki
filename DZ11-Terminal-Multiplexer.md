<!--
Copyright 2023 Rob Doyle
SPDX-License-Identifier: GPL-2.0
-->

The DZ11 is an asynchronous multiplexer that provides an interface between the
KS10 processor and eight asynchronous serial ports. It provides a means to
control baud rate, character length, number of stop bits, parity, and
transmitter/receiver interrupts for each of the eight serial ports.  Lastly,
the DZ11 provides some FIFO buffering (DEC called it a SILO) so that the KS10
processor did not need to service the DZ11 on every character that was received.

While this implementation of the DZ11 was designed using the Programming Manual,
Technical Manual, and Users Guide; the schematics have subsequently become
available. The following documenation is available:

<ul>
  <li><a href="https://vt100.net/mirror/hcps/dz11mm.pdf">DZ11 Maintenance Manual (EK-DZ11-MM-PRE)</a></li>
  <li><a href="http://bitsavers.org/pdf/dec/unibus/EK-DZ110-TM-002_DZ11_Asynchronous_Multiplexer_Technical_Manual_Oct78.pdf">DZ11 Asynchronous Multiplexer Technical Manual (EK-DZ110-TM-002)</a></li>
  <li><a href="http://bitsavers.org/pdf/dec/unibus/EK-DZ110-UG-002_DZ11_Users_Guide_Feb79.pdf">DZ11 Users Guide (EK-OZ110-UG-002)</a></li>
  <li><a href="http://bitsavers.org/pdf/dec/unibus/MP00132-DZ11-A-B-E_Rev_A_1977.pdf">DZ11-A, DZ11-B, DZ11-E Schematic, RS232, Rev A, 1977</a></li>
  <li><a href="http://bitsavers.org/pdf/dec/unibus/MP00253_DZ11-C-D-F_20ma_EngrDrws_197708.pdf">DZ11-C, DZ11-D, DZ11-F Schematic, 20mA, Rev A, 1977</a></li>
  <li><a href="http://bitsavers.org/pdf/dec/unibus/MP00132_DZ11_RevB_Engineering_Drawings_May78.pdf">DZ11-A, DZ11-B, DZ11-E Schematic, RS232, Rev B, 1978</a></li>
</ul>

A block diagram of the DZ11 interface is illustrated below.
<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/DZ11.png"/></p>

The DZ11 module is fully parameterized for IO Base Address, Interrupt Number,
Interrupt Vector, and supports the four device configuration.  The DZ11
configuration which is documented in the Appendix B.3 of the KS10 Technical
Manual and is summarized below.

<div>
  <div align="center">
    <table border="1">
      <thead>
        <col width="200">
        <col width="200">
        <col width="200">
        <col width="200">
        <col width="200">
        <tr>
          <td colspan="5"><p align="center"><strong>DZ11 Configuration</strong></p></td>
        </tr>
        <tr>
          <td><p align="center"><strong>Device</strong></p></td>
          <td><p align="center"><strong>UBA</strong></p></td>
          <td><p align="center"><strong>Interrupt</strong></p></td>
          <td><p align="center"><strong>Interrupt<br>Vector</strong></p></td>
          <td><p align="center"><strong>Base<br>Address</strong></p></td>
        </tr>
      </thead>
      <tr>
        <td><p align="center">DZ11 #1</p></td>
        <td><p align="center">UBA 3</p></td>
        <td><p align="center">5</p></td>
        <td><p align="center">000340 (RX)<br>000344 (TX)</p></td>
        <td><p align="center">760010</p></td>
      </tr>
      <tr>
        <td><p align="center">DZ11 #2</p></td>
        <td><p align="center">UBA 3</p></td>
        <td><p align="center">5</p></td>
        <td><p align="center">000350 (RX)<br>000354 (TX)</p></td>
        <td><p align="center">760020</p></td>
      </tr>
      <tr>
        <td><p align="center">DZ11 #3</p></td>
        <td><p align="center">UBA 3</p></td>
        <td><p align="center">5</p></td>
        <td><p align="center">000360 (RX)<br>000364 (TX)</p></td>
        <td><p align="center">760030</p></td>
      </tr>
      <tr>
        <td><p align="center">DZ11 #4</p></td>
        <td><p align="center">UBA 3</p></td>
        <td><p align="center">5</p></td>
        <td><p align="center">000370 (RX)<br>000374 (TX)</p></td>
        <td><p align="center">760040</p></td>
      </tr>
<!--
      <tr>
        <td><p align="center">DZ11 #5</p></td>
        <td><p align="center">UBA 3</p></td>
        <td><p align="center">5</p></td>
        <td><p align="center">000??? (RX)<br>000??? (TX)</p></td>
        <td><p align="center">760050</p></td>
      </tr>
      <tr>
        <td><p align="center">DZ11 #6</p></td>
        <td><p align="center">UBA 3</p></td>
        <td><p align="center">5</p></td>
        <td><p align="center">000??? (RX)<br>000??? (TX)</p></td>
        <td><p align="center">760060</p></td>
      </tr>
      <tr>
        <td><p align="center">DZ11 #7</p></td>
        <td><p align="center">UBA 3</p></td>
        <td><p align="center">5</p></td>
        <td><p align="center">000??? (RX)<br>000??? (TX)</p></td>
        <td><p align="center">760070</p></td>
      </tr>
      <tr>
        <td><p align="center">...</p></td>
        <td><p align="center">...</p></td>
        <td><p align="center">...</p></td>
        <td><p align="center">...</p></td>
        <td><p align="center">...</p></td>
      </tr>
      <tr>
        <td><p align="center">DZ11 #191</p></td>
        <td><p align="center">UBA 3</p></td>
        <td><p align="center">5</p></td>
        <td><p align="center">000??? (RX)<br>000??? (TX)</p></td>
        <td><p align="center">762770</p></td>
      </tr>
-->
     </table>
  </div>
</div>


The KS10 FPGA currently is only configured for the DZ11 at the 3760010 IO Base
Address.

Note: Although the manual mentions the IO Addresses, Interrupt, and Interrupt
Vector shown in the table above; at least the DSDZA diagnostic searches for
adapters at IO Addresses between 3760010 and 3762770 - which is consistent with
the floating address space.

Although the DZ11 supports 8 serial interface, the KS10 FPGA IO board only
provides seven TTY interfaces.  The other TTY interface is tied-off internally.
The 8th serial interface is used by the LP20 interface.

I have been thinking more and more about providing an alternate DZ11 design
that routes the 8 TTY ports through an Ethernet interface. The DZ11 has a FIFO
for the receive data which would make a clean interface between a telnet-like
daemon in the console and the remainder of the DZ11 hardware. Something
similar could be implemented for the transmit data.

# DZ11 Register Set

The KS10 FPGA implementation of the DZ11 attempts to be register compatible
with the DEC DZ11.  The register interface is summarized in the following
sections.

A summary of DZ11 registers is shown below:

<div>
  <div align="center">
    <table border="1">
      <thead>
        <col width="100">
        <col width="100">
        <col width="100">
        <col width="800">
        <tr>
          <td colspan="4"><p align="center"><strong>DZ11 Register Summary</strong></p></td>
        </tr>
        <tr>
          <td><p align="center"><strong>Register<br>Offset)</strong></p></td>
          <td><p align="center"><strong>Register<br>Name</strong></p></td>
          <td><p align="center"><strong>Access</strong></p></td>
          <td><p align="center"><strong>Register Description</strong></p></td>
        </tr>
      </thead>
      <tr>
        <td><p align="center">760010</p></td>
        <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/DZ11-Terminal-Multiplexer#dz11-control-and-status-register-csr">CSR</a></p></td>
        <td><p align="center">Byte<br>(R/W)</p></td>
        <td><p>Control/Status Register</p></td>
      </tr>
      <tr>
        <td><p align="center">760012</p></td>
        <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/DZ11-Terminal-Multiplexer#dz11-receiver-buffer-register-rbuf">RBUF</a></p></td>
        <td><p align="center">Word<br>(RO)</td>
        <td><p>Receiver Buffer Register</p></td>
      </tr>
      <tr>
        <td><p align="center">760012</p></td>
        <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/DZ11-Terminal-Multiplexer#dz11-line-parameter-register-lpr">LPR</a></p></td>
        <td><p align="center">Word<br>(WO)</p></td>
        <td><p>Line Parameter Register</p></td>
      </tr>
      <tr>
        <td><p align="center">760014</p></td>
        <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/DZ11-Terminal-Multiplexer#dz11-transmit-control-register-tcr">TCR</a></p></td>
        <td><p align="center">Byte<br>(R/W)</p></td>
        <td><p>Transmit Control Register</p></td>
      </tr>
      <tr>
        <td><p align="center">760016</p></td>
        <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/DZ11-Terminal-Multiplexer#dz11-modem-status-register-msr">MSR</a></p></td>
        <td><p align="center">Byte<br>(RO)</p></td>
        <td><p>Modem Status Register</p></td>
      </tr>
      <tr>
        <td><p align="center">760016</p></td>
        <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/DZ11-Terminal-Multiplexer#dz11-transmit-data-register-tdr">TDR</a></p></td>
        <td><p align="center">Byte<br>(WO)</p></td>
        <td><p>Transmitter Data Register</p></td>
      </tr>
    </table>
  </div>
</div>

## DZ11 Control and Status Register (CSR)

The CSR controls the operation of the DZ11 and provides status information such
as flags, interrupts, and maintenance.

The CSR is read/write and can be accessed as bytes or words.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/dz11/csr.png"/></p>
<p align="center">Control and Status Register</p>

<div>
  <div align="center">
    <table border="1">
    <thead>
      <col width="51">
      <col width="79">
      <col width="41">
      <col width="855">
      <tr>
        <td style="border: 1pt solid windowtext;" colspan="4" align="center">
          <p><strong>DZ11 Control/Status Register - IO Address 760010</strong></p>
        </td>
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
        <td><p align="center">TRDY</p></td>
        <td><p align="center">R</p></td>
        <td>
          <p>Transmitter Ready</p>
          <p>This bit is set when a line with the LINE ENB bit asserted has an
            empty transmit buffer</p>
          <p>This bit is cleared by:</p>
          <ol>
            <li>Loading Data into the Transmitter Buffer (TDR), or</li>
            <li>Negating the line (TCR[LIN]) associated with CSR[TLINE], or</li>
            <li>Asserting Controller Clear (CSR[CLR]), or</li>
            <li>Asserting IO Bridge Clear (UBACSR[INI]).</li>
          </ol>
          <p>When this bit is asserted and transmitter interrupts are enabled
            (CSR[TIE] = 1), a transmitter interrupt is generated.</p>
        </td>
      </tr>
      <tr>
        <td><p align="center">14</p></td>
        <td><p align="center">TIE</p></td>
        <td><p align="center">R/W</p></td>
        <td>
          <p>Transmitter Interrupt Enable</p>
          <p>Asserting this bit enables transmitter interrupts.</p>
          <p>This bit is set by writing a one.</p>
          <p>This bit is cleared by:</p>
          <ol>
            <li>Writing a zero, or</li>
            <li>Asserting Controller Clear (CSR[CLR]), or</li>
            <li>Asserting IO Bridge Clear (UBACSR[INI]).</li>
          </ol>
        </td>
      </tr>
      <tr>
        <td><p align="center">13</p></td>
        <td><p align="center">SA</p></td>
        <td><p align="center">R</p></td>
        <td>
          <p>Silo Alarm</p>
          <p>This bit indicates the Receiver SILO status</p>
          <p>This bit is asserted when the 16th character has been written into
            the receive FIFO.</p>
          <p>This bit is cleared by:</p>
          <ol>
            <li>Reading the Receiver Buffer Register (RBUF) or</li>
            <li>Negating the Silo Alarm Enable bit (CSR[SAE]), or</li>
            <li>Asserting Controller Clear (CSR[CLR]), or</li>
            <li>Asserting IO Bridge Clear (UBACSR[INI]).</li>
          </ol>
          <p>When this bit is asserted and the Silo Alarm is enabled
            (CSR[SAE] = 1) and receiver interrupts are enabled (CSR[RIE] = 1),
            a receiver interrupt is generated.</p>
          <p>Note: The Silo Alarm (SA) is unrelated to the FIFO depth.  The SA
            just independently counts characters. When the SA flag is
            asserted, the FIFO must be emptied because the SA flag will not be
            asserted again until another 16 characters are written to the FIFO.
            IOW, if you don’t empty the FIFO, the SA will be incorrect.</p>
        </td>
      </tr>
      <tr>
        <td><p align="center">12</p></td>
        <td><p align="center">SAE</p></td>
        <td><p align="center">R/W</p></td>
        <td>
          <p>SILO Alarm Enable</p>
          <p>This bit enables the SILO Alarm (SA) interrupt.</p>
          <p>This bit is set by writing a one.</p>
          <p>This bit is cleared by:</p>
          <ol>
            <li>Writing a zero, or</li>
            <li>Asserting Controller Clear (CSR[CLR]), or</li>
            <li>Asserting IO Bridge Clear (UBACSR[INI]).</li>
          </ol>
        </td>
      </tr>
      <tr>
        <td><p align="center">11</p></td>
        <td><p align="center">-</p></td>
        <td><p align="center">R</p></td>
        <td>
           <p>Reserved</p>
           <p>Writes ignored.</p>
           <p>Read as zero.</p>
        </td>
      </tr>
      <tr>
        <td><p align="center">10-8</p></td>
        <td><p align="center">TLINE[2:0]</p></td>
        <td><p align="center">R</p></td>
        <td>
          <p>Transmit Line</p>
          <p>When a transmitter is ready (CSR[TRDY] = 1), these bits indicate
            which of the transmitters can accept a character to transmit.</p>
        </td>
      </tr>
      <tr>
        <td><p align="center">7</p></td>
        <td><p align="center">RDONE</p></td>
        <td><p align="center">R</p></td>
        <td>
          <p>Receiver Done</p>
          <p>This bit is asserted when the Receiver FIFO is not empty.</p>
          <p>When this bit is asserted and the SILO Alarm Interrupt is disabled
            (CSR[SAE] = 0) and receiver interrupts are enabled (CSR[RIE] = 1),
            a receiver interrupt is generated.</p>
          <p></p>
        </td>
      </tr>
      <tr>
        <td><p align="center">6</p></td>
        <td><p align="center">RIE</p></td>
        <td><p align="center">R/W</p></td>
        <td>
          <p>Receiver Interrupt Enable</p>
          <p>This bit enables receiverer interrupts.</p>
          <p>This bit is set by writing a one.</p>
          <p>This bit is cleared by:</p>
          <ol>
            <li>Writing a zero, or</li>
            <li>Asserting Controller Clear (CSR[CLR]), or</li>
            <li>Asserting IO Bridge Clear (UBACSR[INI]).</li>
          </ol>
        </td>
      </tr>
      <tr>
        <td><p align="center">5</p></td>
        <td><p align="center">TIE</p></td>
        <td><p align="center">R/W</p></td>
        <td>
          <p>Master Scan Enable</p>
          <p>This bit enables the receiver, transmitter, and FIFO</p>
          <p>This bit is set by writing a one.</p>
          <p>This bit is cleared by:</p>
          <ol>
            <li>Writing a zero, or</li>
            <li>Asserting Controller Clear (CSR[CLR]), or</li>
            <li>Asserting IO Bridge Clear (UBACSR[INI]).</li>
          </ol>
        </td>
      </tr>
      <tr>
        <td><p align="center">4</p></td>
        <td><p align="center">CLR</p></td>
        <td><p align="center">R/W</p></td>
        <td>
          <p>Controller Clear</p>
          <p>When asserted, this bit clears the Receiver FIFO, all UARTS, and
            the CSR. This triggers a 15µS one-shot in the KS10.</p>
        </td>
      </tr>
     <tr>
        <td><p align="center">3</p></td>
        <td><p align="center">MAINT</p></td>
        <td><p align="center">R/W</p></td>
        <td>
          <p>When this bit is asserted, the transmitted serial data is looped
            back to the receiver.</p>
          <p>This bit is set by writing a one.</p>
          <p>This bit is cleared by:</p>
          <ol>
            <li>Writing a zero, or</li>
            <li>Asserting Controller Clear (CSR[CLR]), or</li>
            <li>Asserting IO Bridge Clear (UBACSR[INI]).</li>
          </ol>
          <p></p>
        </td>
      </tr>
      <tr>
        <td><p align="center">2-0</p></td>
        <td><p align="center">-</p></td>
        <td><p align="center">R</p></td>
        <td>
          <p>Reserved</p>
          <p>Writes ignored.</p>
          <p>Read as zero.</p>
        </td>
      </tr>
    </tbody>
    </table>
  </div>
</div>

## DZ11 Receiver Buffer Register (RBUF)

The RBUF contains the received character and receive character status bits.

The RBUF is read/only and should only be accessed as a word.  The RBUF register
is essentially the interface to the receiver data FIFO.  All of the bits in
this register (except DVAL) are popped from the receiver data FIFO.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/dz11/rbuf.png"/></p>
<p align="center">Receiver Buffer Register</p>

<div>
  <div align="center">
    <table border="1">
    <thead>
      <col width="51">
      <col width="79">
      <col width="41">
      <col width="855">
      <tr>
        <td style="border: 1pt solid windowtext;" colspan="4" align="center">
          <p><strong>DZ11 Receiver Buffer Register - IO Address 760012</strong></p>
        </td>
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
        <td><p align="center">DVAL</p></td>
        <td><p align="center">R</p></td>
        <td>
          <p>Data Valid.</p>
          <p>This bit is asserted when there is valid data at the FIFO output.
            I.e., the FIFO is not empty.</p>
        </td>
      </tr>
      <tr>
        <td><p align="center">14</p></td>
        <td><p align="center">OVRE</p></td>
        <td><p align="center">R</p></td>
        <td>
          <p>Overrun Error.</p>
          <p>This bit is asserted when a received character has been replaced
            by this received character because the FIFO was full.</p>
          <p>The FIFO overwrites the last character when the FIFO is full and a
            character is written.</p>
        </td>
      </tr>
      <tr>
        <td><p align="center">13</p></td>
        <td><p align="center">FRME</p></td>
        <td><p align="center">R</p></td>
        <td>
          <p>Framing Error.</p>
          <p>Asserted when any stop bits are missing.</p>
        </td>
      </tr>
      <tr>
        <td><p align="center">12</p></td>
        <td><p align="center">PARE</p></td>
        <td><p align="center">R</p></td>
        <td>
          <p>Parity Error.</p>
          <p>Asserted when parity is enabled and the received parity is
            incorrect.</p>
          <p></p>
        </td>
      </tr>
      <tr>
        <td><p align="center">11</p></td>
        <td><p align="center">-</p></td>
        <td><p align="center">R</p></td>
        <td>
          <p>Reserved.</p>
          <p>Always read as zero.</p>
        </td>
      </tr>
      <tr>
        <td><p align="center">10-8</p></td>
        <td><p align="center">RXLINE[2:0]</p></td>
        <td><p align="center">R</p></td>
        <td>
          <p>Received line.</p>
          <p>This field indicates the line number of the received character.</p>
        </td>
      </tr>
      <tr>
        <td><p align="center">7-0</p></td>
        <td><p align="center">RXCHAR[7:0]</p></td>
        <td><p align="center">R</p></td>
        <td><p>Received character.</p></td>
      </tr>
    </tbody>
    </table>
  </div>
</div>

## DZ11 Line Parameter Register (LPR)

The LPR controls the UART parameters for the selected UART.

The LPR is write-only and should only be accessed as a word.  This IO address is shared with the Receiver Buffer Register.  A lot of the design is constrained by the COM5016 baud rate generator and the AY-5-1012 UART chip that was selected for the original DZ11.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/dz11/lpr.png"/></p>
<p align="center">Line Parameter Register</p>

<div>
  <div align="center">
    <table border="1">
      <thead>
        <col width="51">
        <col width="79">
        <col width="41">
        <col width="41">
        <col width="814">
        <tr>
          <td colspan="5"><p align="center"><strong>
                DZ11 Line Parameter Register (LPR) - IO Address 760012
          </strong></p></td>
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
          <td><p align="center">15-13</p></td>
          <td><p align="center">-</p></td>
          <td><p align="center">W</p></td>
          <td colspan="2">
            <p>Reserved</p>
            <p>Writes ignored.</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">12</p></td>
          <td><p align="center">RXEN</p></td>
          <td><p align="center">W</p></td>
          <td colspan="2">
            <p>Receiver clock enable.</p>
            <p>This enables the UART receiver clock selected by LPR[LINE].</p>
            <p>This bit is set by writing a one.</p>
            <p>This bit is cleared by:</p>
            <ol>
              <li>Writing a zero, or</li>
              <li>Asserting Controller Clear (CSR[CLR]), or</li>
              <li>Asserting IO Bridge Clear (UBACSR[INI]).</li>
            </ol>
          </td>
        </tr>
        <tr>
          <td rowspan="18"><p align="center">11-8</p></td>
          <td rowspan="18"><p align="center">BAUD[3:0]</p></td>
          <td rowspan="18"><p align="center">W</p></td>
          <td colspan="2" ><p>Baud rate selection.</p></td>
        </tr>
        <tr>
          <td><p align="center"><strong>BAUD[3:0]</strong></p></td>
          <td><p align="center"><strong>Baud Rate</strong></p></td>
        </tr>
        <tr>
          <td><p align="center">0000</p></td>
          <td><p align="center">50</p></td>
        </tr>
        <tr>
          <td><p align="center">0001</p></td>
          <td><p align="center">75</p></td>
        </tr>
        <tr>
          <td><p align="center">0010</p></td>
          <td><p align="center">110</p></td>
        </tr>
        <tr>
          <td><p align="center">0011</p></td>
          <td><p align="center">134.5</p></td>
        </tr>
        <tr>
          <td><p align="center">0100</p></td>
          <td><p align="center">150</p></td>
        </tr>
        <tr>
          <td><p align="center">0101</p></td>
          <td><p align="center">300</p></td>
        </tr>
        <tr>
          <td><p align="center">0110</p></td>
          <td><p align="center">600</p></td>
        </tr>
        <tr>
          <td><p align="center">0111</p></td>
          <td><p align="center">1200</p></td>
        </tr>
        <tr>
          <td><p align="center">1000</p></td>
          <td><p align="center">1800</p></td>
        </tr>
        <tr>
          <td><p align="center">1001</p></td>
          <td><p align="center">2000</p></td>
        </tr>
        <tr>
          <td><p align="center">1010</p></td>
          <td><p align="center">2400</p></td>
        </tr>
        <tr>
          <td><p align="center">1011</p></td>
          <td><p align="center">3600</p></td>
        </tr>
        <tr>
          <td><p align="center">1100</p></td>
          <td><p align="center">4800</p></td>
        </tr>
        <tr>
          <td><p align="center">1101</p></td>
          <td><p align="center">7200</p></td>
        </tr>
        <tr>
          <td><p align="center">1110</p></td>
          <td><p align="center">9600</p></td>
        </tr>
        <tr>
          <td><p align="center">1111</p></td>
          <td><p align="center">19200</p></td>
        </tr>
        <tr>
          <td rowspan="6"><p align="center">7-6</p></td>
          <td rowspan="6"><p align="center">PAR[1:0]</p></td>
          <td rowspan="6"><p align="center">W</p></td>
          <td colspan="2"><p>Parity selection.</p></td>
        </tr>
        <tr>
          <td><p align="center"><strong>PAR[1:0]</strong></p></td>
          <td><p align="center"><strong>Parity</strong></p></td>
        </tr>
        <tr>
          <td><p align="center">00</p></td>
          <td><p align="center">No parity</p></td>
        </tr>
        <tr>
          <td><p align="center">01</p></td>
          <td><p align="center">Odd parity</p></td>
        </tr>
        <tr>
          <td><p align="center">10</p></td>
          <td><p align="center">No parity</p></td>
        </tr>
        <tr>
          <td><p align="center">11</p></td>
          <td><p align="center">Even parity</p></td>
        </tr>
        <tr>
          <td rowspan="4"><p align="center">5</p></td>
          <td rowspan="4"><p align="center">STOP</p></td>
          <td rowspan="4"><p align="center">W</p></td>
          <td colspan="2"><p>Number of Stop Bits.</p></td>
        </tr>
        <tr>
          <td><p align="center"><strong>Stop</strong></p></td>
          <td><p align="center"><strong>Number of Stop Bits.</strong></p></td>
        </tr>
        <tr>
          <td><p align="center">0</p></td>
          <td><p align="center">1 Stop Bit</p></td>
        </tr>
        <tr>
          <td><p align="center">1</p></td>
          <td><p align="center">2 Stop Bits</p></td>
        </tr>
        <tr>
          <td rowspan="6"><p align="center">4-3</p></td>
          <td rowspan="6"><p align="center">LEN[1:0]</p></td>
          <td rowspan="6"><p align="center">W</p></td>
          <td colspan="2"><p>Character Length.</p></td>
        </tr>
        <tr>
          <td><p align="center"><strong>LEN[1:0]</strong></p></td>
          <td><p align="center"><strong>Character Length.</strong></p></td>
        </tr>
        <tr>
          <td><p align="center">00</p></td>
          <td><p align="center">5 bits (Baudot)</p></td>
        </tr>
        <tr>
          <td><p align="center">01</p></td>
          <td><p align="center">6 bits</p></td>
        </tr>
        <tr>
          <td><p align="center">10</p></td>
          <td><p align="center">7 bits</p></td>
        </tr>
        <tr>
          <td><p align="center">11</p></td>
          <td><p align="center">8 bits</p></td>
        </tr>
        <tr>
          <td><p align="center">2-0</p></td>
          <td><p align="center">LINE[2:0]</p></td>
          <td><p align="center">R</p></td>
          <td colspan="2">
            <p>Line Number</p>
          </td>
        </tr>
      </tbody>
    </table>
  </div>
</div>


## DZ11 Transmit Control Register (TCR)

The upper 8-bits of the TCR control the DTR signals for each line.   The lower 8-bits of the TCR enable the UART transmitters for each line.

The TCR is read/write and can be accessed as bytes or words

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/dz11/tcr.png"/></p>
<p align="center">Transmit Control Register</p>

<div>
  <div align="center">
    <table border="1">
    <thead>
      <col width="51">
      <col width="79">
      <col width="41">
      <col width="855">
      <tr>
        <td style="border: 1pt solid windowtext;" colspan="4" align="center">
          <p><strong>DZ11 Transmit Control Register - IO Address 760014</strong></p>
        </td>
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
        <td><p align="center">15:8</p></td>
        <td><p align="center">DTR[7:0]</p></td>
        <td><p align="center">R/W</p></td>
        <td>
          <p>Data Terminal Ready</p>
          <p>These 8 registers control the state of the Data Terminal Ready (DTR) output signal for each of the 8 UARTs.</p>
          <p>The DTR bits are asserted by writing ones.</p>
          <p>The DTR bits are negated by:</p>
          <ol>
            <li>Writing zeros, or</li>
            <li>Asserting IO Bridge Clear (UBACSR[INI]).</li>
          </ol>
          <p>Note: the DTR signals are implemented but are terminated (open) at the FPGA top level. The FPGA interface does not include these pins.
        </td>
      </tr>
      <tr>
        <td><p align="center">7:0</p></td>
        <td><p align="center">LIN[7:0]</p></td>
        <td><p align="center">R/W</p></td>
        <td>
          <p>Line Enable</p>
          <p>These 8 registers control whether or not the associated UART transmitter is enabled.
             When enabled, an empty transmitter buffer will trigger a transmitter interrupt and/or set the CSR[TRDY] bit.</p>
          <p>The LIN bits are asserted by writing ones.</p>
          <p>The LIN bits are negated by:</p>
          <ol>
            <li>Writing zeros, or</li>
            <li>Asserting Controller Clear (CSR[CLR]), or</li>
            <li>Asserting IO Bridge Clear (UBACSR[INI]).</li>
          </ol>
        </td>
      </tr>
    </tbody>
    </table>
  </div>
</div>

## DZ11 Modem Status Register (MSR)

This MSR accepts CO and RI inputs for each of the receiver lines.  This
register is read-only and the address is shared with the Transmit Data
Register. The MSR can be accessed as either bytes or words.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/dz11/msr.png"/></p>
<p align="center">Modem Status Register</p>

<div>
  <div align="center">
    <table border="1">
    <thead>
      <col width="51">
      <col width="79">
      <col width="41">
      <col width="855">
      <tr>
        <td style="border: 1pt solid windowtext;" colspan="4" align="center">
          <p><strong>DZ11 Modem Status Register - IO Address 760016</strong></p>
        </td>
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
        <td><p align="center">15:8</p></td>
        <td><p align="center">CO[7:0]</p></td>
        <td><p align="center">R</p></td>
        <td>
          <p>Carrier Detect</p>
          <p>These bits reflect the state of the 8 Carrier Detect (CO)
            signals.</p>
          <p>Note: these signals are controlled by the DZ11 Console Control
            Register but are otherwise unused.</p>
        </td>
      </tr>
      <tr>
        <td><p align="center">7:0</p></td>
        <td><p align="center">RI[7:0]</p></td>
        <td><p align="center">W</p></td>
        <td>
          <p>Ring Indication.</p>
          <p>These bits reflect the state of the 8 Ring Indication (RI)
            signals.</p>
          <p>Note: these signals are controlled by the DZ11 Console Control
            Register but are otherwise unused.</p>
        </td>
      </tr>
    </tbody>
    </table>
  </div>
</div>

## DZ11 Transmit Data Register (TDR)

Data written to the TDR is transmitted by selected transmitter UART.  This
register is write-only and the address is shared with the Modem Status
Register.  The TDR can be accessed as either bytes or words.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/dz11/tdr.png"/></p>
<p align="center">Transmit Data Register</p>

<div>
  <div align="center">
    <table border="1">
    <thead>
      <col width="51">
      <col width="79">
      <col width="41">
      <col width="855">
      <tr>
        <td style="border: 1pt solid windowtext;" colspan="4" align="center">
          <p><strong>Transmitter Data Register - IO Address 760016</strong></p>
        </td>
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
        <td><p align="center">15:8</p></td>
        <td><p align="center">BRK[7:0]</p></td>
        <td><p align="center">W</p></td>
        <td>
          <p>Break</p>
          <p>The BRK bits are asserted by writing ones.</p>
          <p>The BRK bits are negated by:
          <ol>
            <li>Writing zeros, or</li>
            <li>Asserting Controller Clear (DZCSR[CLR]), or</li>
            <li>Asserting IO Bridge Clear (UBACSR[INI]).</li>
          </ol>
          <p>While a BRK bit is set, the associated line transmits zeros continuously.</p>
        </td>
      </tr>
      <tr>
        <td><p align="center">7:0</p></td>
        <td><p align="center">TBUF[7:0]</p></td>
        <td><p align="center">W</p></td>
        <td>
          <p>Transmitter Buffer</p>
          <p>Data written to this register is written to the UART transmitter buffer that is selected by CSR[TLINE] register bits.</p>
        </td>
      </tr>
    </tbody>
    </table>
  </div>
</div>

# DZ11 Interrupts

This section describes the DZ11 Interrupts.

## DZ11 Transmitter Interrupt

A transmitter interrupt occurs when the transmitter interrupt is enabled
(CSR[TIE] = 1) and the transmitter ready signal (CSR[TRDY]) transitions to
asserted.

## DZ11 Receiver Interrupt

A receiver interrupt occurs under one of two mutually exclusive conditions:

<ol>
  <li>The SILO Alarm Interrupt is disabled (CSR[SAE] = 0) and the receiver done signal
    (CSR[RDONE]) is asserted, or</li>
  <li>The SILO Alarm Interrupt is enabled (CSR[SAE] = 1) and the SILO alarm signal
    (CSR[SA]) is asserted.</li>
</ol>

If the program then dismisses the receiver interrupt, the DZ11 will interrupt
when another character is available (which may be immediately if additional
characters were placed in the silo while the interrupt was being serviced).
Alternatively, the interrupt service routine may respond to the interrupt by
emptying the silo before dismissing the interrupt.

# DZ11 Status

The DZ11 is fully implemented, stable, and passes all diagnostics.

Note: The DSDZA diagnostic needs patched to in order to work correctly with the
KS10 FPGA.  The DSDZA diagnostic uses instruction-based timing loops for
timeouts and these timeout need to be modified (increased significantly) to
work with the faster FPGA implementation.  Fortunately the delay count is
tabularized with one entry for each baud rate.  This table is called "DLYTBL:"
and is at location 035650.

The diagnostic status is summarized below:

<pre>
                           DIAGNOSTIC                            Result
---------------------------------------------------------------- ------
DSDZAB0 DECSYSTEM 2020 DZ11 ASYNC L MUX  . . . . . . . . . . . . Pass
</pre>
