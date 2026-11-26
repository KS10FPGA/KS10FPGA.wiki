<!--
Copyright 2023 Rob Doyle
SPDX-License-Identifier: GPL-2.0
-->

<h1>LP: LP20 Printer Controller</h1>

<p>
  The LP20 Line Printer System is a Unibus-based hard-copy line printer
  system. In this implementation, the LP20 interfaces the KS10 FPGA
  IO Bus to a simulated LP26 Line Printer.
  This design is fully register compatible with the DEC LP20 and passes
  all relevant diagnostics. The interface to an external printer is
  via a simple full-duplex RS232 connection. Handshaking uses the XON/XOFF
  protocol.
</p>

<p>
  The LP20 Verilog implementation is fully parameterized: the base
  IO address and the interrupt vector are controlled by module parameters.
  Several LP20s could be instantiated and attached to the IO Bus Bridge
  (UBA) adapters - however only a single LP20 is currently instantiated
  in the code.
</p>

<p>A summary of LP20 registers is shown below:</p>

<table border="1" align="center">
  <thead>
    <col width="80">
    <col width="80">
    <col width="80">
    <col width="80">
    <col width="800">
    <tr>
      <td colspan="5"><p align="center"><b>LP: LP20 Register Summary</b></p></td>
    </tr>
    <tr>
      <th>IO Addr<br>(Dev 1)</th>
      <th>IO Addr<br>(Dev 2)</th>
      <th>Register<br>Name</th>
      <th>Access</th>
      <th>Register Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>775400</td>
      <td>775420</td>
      <td><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/LP20-Printer-Controller#controlstatus-a-register-csra">CSRA</a></td>
      <td>Byte</td>
      <td align="left">Control/Status A Register</td>
    </tr>
    <tr align="center">
      <td>775402</td>
      <td>775422</td>
      <td><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/LP20-Printer-Controller#controlstatus-b-register-csrb">CSRB</a></td>
      <td>Byte</td>
      <td align="left">Control/Status B Register</td>
    </tr>
    <tr align="center">
      <td>775404</td>
      <td>775424</td>
      <td><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/LP20-Printer-Controller#bus-address-register-bar">BAR</a></td>
      <td>Word</td>
      <td align="left">Bus Address Register</td>
    </tr>
    <tr align="center">
      <td>775406</td>
      <td>775426</td>
      <td><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/LP20-Printer-Controller#byte-count-register-bctr">BCTR</a></td>
      <td>Word</td>
      <td align="left">Byte Count Register</td>
    </tr>
    <tr align="center">
      <td>775410</td>
      <td>775430</td>
      <td><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/LP20-Printer-Controller#page-count-register-pctr">PCTR</a></td>
      <td>Word</td>
      <td align="left">Page Count Register</td>
    </tr>
    <tr align="center">
      <td>775412</td>
      <td>775422</td>
      <td><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/LP20-Printer-Controller#ram-data-register-ramd">RAMD</a></td>
      <td>Word</td>
      <td align="left">Translation RAM Data Register</td>
    </tr>
    <tr align="center">
      <td>775414</td>
      <td>775434</td>
      <td><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/LP20-Printer-Controller#column-counter-register-cctr--character-buffer-register-cbuf">CBUF</a></td>
      <td>Byte</td>
      <td align="left">Character Buffer Register</td>
    </tr>
    <tr align="center">
      <td>775415</td>
      <td>775435</td>
      <td><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/LP20-Printer-Controller#column-counter-register-cctr--character-buffer-register-cbuf">CCTR</a></td>
      <td>Byte</td>
      <td align="left">Column Counter Register</td>
    </tr>
    <tr align="center">
      <td>775416</td>
      <td>775426</td>
      <td><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/LP20-Printer-Controller#checksum-register-cksm--printer-data-register-pdat">PDAT</a></td>
      <td>Byte</td>
      <td align="left">Printer Data Register</td>
    </tr>
    <tr align="center">
      <td>775417</td>
      <td>775437</td>
      <td><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/LP20-Printer-Controller#checksum-register-cksm--printer-data-register-pdat">CKSM</a></td>
      <td>Byte</td>
      <td align="left">Checksum Register</td>
    </tr>
  </tbody>
</table>

<h2>LP: LP20 Registers</h2>

<p>
  This section provides programming and implementation details of the
  LP20 registers.
</p>

<h3>LP: Control/Status A Register (LPCSRA)</h3>

<p>
  The Control/Status A Register provide general printer control
  and status and is both byte and word addressable.
</p>

<p align="center">
  <img src="images/lp20/csra_reg_def.png"><br>
  <b>LP: Control/Status Register A (LPCSRA)</b>
</p>

<table border="1" align="center">
  <thead>
    <col width="51">
    <col width="79">
    <col width="41">
    <col width="41">
    <col width="814">
    <tr>
      <td colspan="5"><p align="center"><b>LP: Control/Status A Register (LPCSRA) - IO Address 775400</b></p></td>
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
      <td>ERR</td>
      <td>R</td>
      <td colspan="2" align="left">
        <p>Composite Error</p>
        <p>ERR is set when any of the following transition to
          active:</p>
        <ol>
          <li>Memory Parity Error (CSRB[MPE]), or</li>
          <li>RAM Parity Error (CSRB[RPE]), or</li>
          <li>Line Printer Parity Error (CSRB[LPE]), or</li>
          <li>Unibus Time-out Error (CSRB[MTE]), or</li>
          <li>Demand time-out Error (CSRB[DTE]), or</li>
          <li>Printer Offline (CSRB[OFFL]), or</li>
          <li>DAVFU Not Ready (CSRB[DVOF]), or</li>
          <li>Go Error (CSRB[GOE]).</li>
        </ol>
        <p>ERR is cleared by:</p>
        <ol>
          <li>Asserting <em>Error Clear</em> (CSRA[ECLR] = '1'), or</li>
          <li>Asserting <em>Controller Clear</em> (CSRA[INIT] = '1'), or</li>
          <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1').</li>
        </ol>
        <p>Writes ignored.</p>
      </td>
    </tr>
    <tr align="center">
      <td>14</td>
      <td>PCZ</td>
      <td>R</td>
      <td colspan="2" align="left">
        <p>Page Counter Zero.</p>
        <p>PCZ is set when the Page Counter is decremented to zero.</p>
        <p>PCZ is cleared by:</p>
        <ol>
          <li>Writing to the Page Count Register, or</li>
          <li>Asserting <em>Controller Clear</em> (CSRA[INIT] = '1'), or</li>
          <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1').</li>
        </ol>
        <p>Writes ignored</p></td>
    </tr>
    <tr align="center">
      <td>13</td>
      <td>UNDC</td>
      <td>R</td>
      <td colspan="2" align="left">
        <p>Undefined Character</p>
        <p>UNDC set when:</p>
        <ol>
          <li>Mode is Load RAM Mode (CSRA[MODE] = 3), and</li>
          <li>DMA read occurs, and</li>
          <li>One or more of the following conditions exists:</li>
          <ol type="a">
            <li>The output of the Translation RAM indicates Interrupt
              asserted (RAMD[INT] = '1') and Translate negated
              (RAMD[TRANS]  = '0'), or
            </li>
            <li>The output of the Translation RAM indicates Interrupt
              asserted (RAMD[INT] = '1') and Delimiter Hold asserted
              (CSRA[DHLD] = '1') and Translate asserted
              (RAMD[TRANS] = '1').
            </li>
          </ol>
        </ol>
        <p>UNDC cleared by issuing a Go Command (CSRA[GO] = '1').</p>
        <p>Writes ignored.</p>
      </td>
    </tr>
    <tr align="center">
      <td>12</td>
      <td>VFURDY</td>
      <td>R</td>
      <td colspan="2" align="left">
        <p>Direct Access Vertical Format Unit  (DAVFU) Ready</p>
        <p>VFURDY is asserted when the DAVFU is loaded properly and
          is ready to use. The VFU is physically located in the
          printer.
        </p>
        <p>VFURDY is set when:</p>
        <ol>
          <li>The printer is configured to use an Optical Vertical
            Format Unit (CSRB[OVFU] = '1'), or
          </li>
          <li>The printer is configured for a DAVFU and a START
            character, at least one data word (two bytes of DMA), and
            a STOP character is written to the DAVFU.
          </li>
        </ol>
        <p>VFURDY is cleared when:</p>
        <ol>
          <li>The LP20 is configured to load the DAVFU
            (CSRA[MODE] = 2) and a START character is written to the
            DAVFU with no corresponding STOP character, or
          </li>
          <li>The LP20 is configured to load the DAVFU
            (CSRA[MODE] = 2) and a START character is written to the
            DAVFU followed immediately by a STOP character (no data),
            or
          </li>
          <li>The LP20 is configured to load the DAVFU
            (CSRA[MODE] = 2) and a STOP character is written to the
            DAVFU which is not preceded by a START character.
          </li>
          <li>The LP20 is configured to load the DAVFU
            (CSRA[MODE] = 2) and a START character is written to the
            DAVFU and the DMA completes without transmitting a STOP
            character, or
          </li>
          <li>The printer's VFU overruns the end of the DAVFU or OVFU
            tape.
          </li>
          <li>The printer is re-configured from an Optical Vertical
            Format Unit to a DAVFU.
          </li>
        </ol>
        <p>The selection between an Optical Vertical Format Unit (OVFU)
          and Direct Access Vertical Format Unit (DAVFU) is controlled
          by the OVFU Field in the LP20 Console Control Register (LPCCR)
          (LPCCR{OVFU]). Therefore the Console Processor can select
          between the two types of printers. The DAVFU is physically
          located in the printer; therefore, resetting the LP20 does
          not reset the DAVFU.
        </p>
        <p>Writes ignored.</p>
      </td>
    </tr>
    <tr align="center">
      <td>11</td>
      <td>ONLINE</td>
      <td>R</td>
      <td colspan="2" align="left">
        <p>Online</p>
        <p>This bit indicates the printer online/offline status.</p>
        <p>ONLINE is set when the Console Processor manually commands
          the printer to be online by writing a '1' to the LPCCR[ONLINE]
          bit in the LP20 Console Control Register.
        </p>
        <p>ONLINE is cleared when:</p>
        <ol>
          <li>The Console Processor manually commands the printer to
            be offline by writing a '0' to the LPCCR[ONLINE] bit in
            the LP20 Console Control Register, or
          </li>
          <li>Any error programming the DAVFU. Specifically:</li>
          <ol type="a">
            <li>Writing more than 144 words (288 bytes) to the DAVFU,
              or
            </li>
            <li>Writing an odd number of bytes to the DAVFU.</li>
            <li>The printer's VFU overruns the end of the OVFU tape
              or the end of the DAVFU.
            </li>
          </ol>
        </ol>
        <p>Writes ignored.</p>
      </td>
    </tr>
    <tr align="center">
      <td>10</td>
      <td>DHLD</td>
      <td>R/W</td>
      <td colspan="2" align="left">
        <p>Delimiter Hold</p>
        <p>DHLD is set when the last received character was a
          Delimiter.
        </p>
        <p>DHLD is set under the following conditions:</p>
        <ol>
          <li>Writing a one to DHLD, or</li>
          <li>Set during a DMA read cycle as follows:</li>
          <ol type="a">
            <li>DMA read cycle, and</li>
            <li>The Mode is Print Mode (CSRA[MODE] = '0') or
              the Mode is Test Mode (CSRA[MODE] = '1'), and
            </li>
            <li>A Composite Error condition is not present
              (CSRA[ERR] = '0'), and
            </li>
            <li>The Delimiter Bit in the Translation RAM is set
              (RAMD[DEL] = '1').
            </li>
          </ol>
        </ol>
        <p>DHLD is cleared when:</p>
        <ol>
          <li>Writing a zero to it, or</li>
          <li>Asserting <em>Controller Clear</em> (CSRA[INIT] = '1'), or</li>
          <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1').</li>
        </ol>
      </td>
    </tr>
    <tr align="center">
      <td>9</td>
      <td>ECLR</td>
      <td>W</td>
      <td colspan="2" align="left">
        <p>Error Clear</p>
        <p>Asserting ECLR clears the following status bits:</p>
        <ol>
          <li>Composite Error (CSRA[ECLR]), and</li>
          <li>Go Bit (CSRA[GO])</li>
          <li>Memory Parity Error (CSRB[MPE])</li>
          <li>RAM Parity Error (CSRB[RPE])</li>
          <li> IO Bus Timeout Error (CSRB[MSYN])</li>
          <li>Go Error (CSRB[GOE])</li>
        </ol>
        <p>This bit is always read as zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>8</td>
      <td>INIT</td>
      <td>W</td>
      <td colspan="2" align="left">
        <p>Controller Clear.</p>
        <p>Asserting this bit does the following:</p>
        <ol>
          <li>Resets the Base Address Register (BAR) to zero,</li>
          <li>Resets the Column Counter Register (CCTR) to zero,</li>
          <li>Resets the Byte Counter Register (BCTR) to zero,</li>
          <li>Reset the Page Counter Register (PCTR) to zero,</li>
          <li>Clears the <em>Delimiter Hold</em> (CSRA[DHLD]),</li>
          <li>Clears the <em>Interrupt Enable</em> (CSRA[IE])</li>
          <li>Clears the <em>Mode</em> (CSRA[MODE[3:2])</li>
          <li>Clears the <em>Parity Test</em> (CSRA[PAR])</li>
          <li>Clears the <em>Go Bit</em> (CSRA[GO])</li>
          <li>Sets the <em>Done Status</em> (CSRB[DONE])</li>
          <li>Clears the <em>Test Mode</em> (CSRB[TEST[10:8])</li>
        </ol>
        <p>Setting this bit does not alter the Checksum Register
          (LPCKSM), the Character Buffer Register (LPCBUF), the
          Translation RAM, or the Translation RAM Address.
        </p>
        <p>This bit is always read as zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>7</td>
      <td>DONE</td>
      <td>R</td>
      <td colspan="2" align="left">
        <p>Done</p>
        <p>This bit indicates the status of the DMA controller.</p>
        <p>This bit is set when:</p>
        <ol>
          <li>Byte Counter is incremented to zero, or</li>
          <li>Asserting <em>Controller Clear</em> (CSRA[INIT] = '1'), or</li>
          <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1').</li>
        </ol>
        <p>This bit is cleared when the Byte Counter is written.</p>
        <p>Writes are ignored.</p>
      </td>
    </tr>
    <tr align="center">
      <td>6</td>
      <td>IE</td>
      <td>R/W</td>
      <td colspan="2" align="left">
        <p>Interrupt Enable</p>
        <p>These bits are set by writing to this register.</p>
        <p>These bits are cleared by:</p>
        <ol>
          <li>Writing to this register, or</li>
          <li>Asserting <em>Controller Clear</em> (CSRA[INIT] = '1'), or</li>
          <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1').</li>
        </ol>
        <p>When this bit is asserted, the following conditions will
          cause an interrupt:
        </p>
        <ol>
          <li>Composite Error (CSRA[ERR] = '1'), or</li>
          <li>Page Zero (CSRA[PCZ] = '1'), or</li>
          <li>Undefined Characters (CSRA[UNDC] = '1'), or</li>
          <li>The DMA completes (CSRA[DONE] = '1').</li>
          <li>DAVFU Ready (CSRA[DVON]) changes state, or</li>
          <li>On-line (CSRA[ONLINE]) changes state.</li>
        </ol>
      </td>
    </tr>
    <tr align="center">
      <td>5-4</td>
      <td>ADDR</td>
      <td>R/W</td>
      <td colspan="2" align="left">
        <p>Bus Address Extension [17:16]</p>
        <p>These bits are set by writing to this register.</p>
        <p>These bits are cleared by:</p>
        <ol>
          <li>Writing to this register, or</li>
          <li>Asserting <em>Controller Clear</em> (CSRA[INIT] = '1'), or</li>
          <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1').</li>
        </ol>
      </td>
    </tr>
    <tr align="center">
      <td rowspan="5">3-2</td>
      <td rowspan="5">MODE</td>
      <td rowspan="5">R/W</td>
      <td colspan="2" align="left">
        <p>Mode</p>
        <p>These bits are set by writing to this register.</p>
        <p>These bits are cleared by:</p>
        <ol>
          <li>Writing to this register, or</li>
          <li>Asserting <em>Controller Clear</em> (CSRA[INIT] = '1'), or</li>
          <li>Asserting IO <em>Bridge Clear</em> (UBACSR[INI] = '1').</li>
        </ol>
        <p>The LP20 Modes are:</p>
      </td>
    </tr>
    <tr align="center">
      <td>0</td>
      <td align="left">
        <p>Print Mode<p>
        <p>This mode allows data to be printed via DMA.</p>
      </td>
    </tr>
    <tr align="center">
      <td>1</td>
      <td align="left">
        <p>Test Mode</p>
        <p>This mode allows data to be printed via DMA. Except it is
          never printed.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>2</td>
      <td align="left">
        <p>Load DAVFU Mode</p>
        <p>This mode allows the DAVFU to be loaded via DMA.</p>
      </td>
    </tr>
    <tr align="center">
      <td>3</td>
      <td align="left">
        <p>Load RAM Mode</p>
        <p>This mode allows the translation RAM to be loaded via DMA.</p>
      </td>
    </tr>
    <tr align="center">
      <td>1</td>
      <td>PAR</td>
      <td>R/W</td>
      <td colspan="2" align="left">
        <p>Parity Test Enable</p>
        <p>When asserted, this bit enables the following parity errors
          to be reported as errors, otherwise they are ignored.
        </p>
        <ol>
          <li>Translation RAM Parity Errors, and</li>
          <li>Line Printer Parity Errors, and</li>
          <li>Memory Parity Errors.</li>
        </ol>
        <p>This bit is set by writing one to this register.</p>
        <p>This bit is cleared by:</p>
        <ol>
          <li>Writing zero to this register, or</li>
          <li>Asserting <em>Controller Clear</em> (CSRA[INIT] = '1'), or</li>
          <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1').</li>
        </ol>
      </td>
    </tr>
    <tr align="center">
      <td>0</td>
      <td>GO</td>
      <td>R/W</td>
      <td colspan="2" align="left">
        <p>GO</p>
        <p>This bit starts a DMA transfer from KS10 memory to the LP20.</p>
        <p>This bit is set and DMA will start when:</p>
        <ol>
          <li>Writing one to this register, and</li>
          <li>Composite Error (CSRA[ERR]) is not asserted.</li>
        </ol>
        <p>This bit is cleared and DMA will stop when:</p>
        <ol>
          <li>Writing zero to this register, or</li>
          <li>The Byte Counter increments to zero (CSRA[DONE] = '1'),
            or
          </li>
          <li>The Page Counter decrements to zero (CSRA[PGZ] = '1'),
            or
          </li>
          <li>An Undefined Character (CSRA[UNDC]).</li>
        </ol>
        <p>If an Composite Error (CSRA[ERR]) condition exists at the
          time this command is issued:</p>
        <ol>
          <li>the DMA operation will not start, and</li>
          <li>the GO Error indication (CSRB[GOE]) will be indicated.</li>
        </ol>
        <p>Note: CSRA[GO] must be asserted after all of the other bits
          in CSRA are set to the desired state. Changing the register
          contents simultaneously with setting the GO bit can result
          in undefined behavior.
        </p>
      </td>
    </tr>
  </tbody>
</table>

<h3>LP: Control/Status B Register (LPCSRB)</h3>

<p>
  The Control/Status B Register provide general printer control and
  status and is both byte and word addressable.
</p>

<p align="center">
  <img src="images/lp20/csrb_reg_def.png"><br>
  <b>LP: Control/Status Register B (LPCSRB)</b>
</p>

<table border="1" align="center">
  <thead>
    <col width="51">
    <col width="79">
    <col width="41">
    <col width="41">
    <col width="814">
    <tr>
      <td colspan="5"><p align="center"><b>LP: Control/Status B Register (LPCSRB) - IO Address 775402</b></p></td>
    </tr>
    <tr align="center">
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <th colspan="2">Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>15</td>
      <td>VAL</td>
      <td>R</td>
      <td colspan="2" align="left">
        <p>Valid Data</p>
        <p>This bit toggles with each character that is sent to the
          printer.
        </p>
        <p>This bit is held clear when DMA is not active (CSRA[GO] = '0').</p>
        <p>This bit toggles when DMA is active and a character is sent to
          the printer.
        </p>
        <p>Always read as zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>14</td>
      <td>-</td>
      <td>R</td>
      <td colspan="2" align="left">
        <p>Reserved</p>
        <p>Writes ignored.</p>
        <p>Always read as zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>13</td>
      <td>NRDY</td>
      <td>R</td>
      <td colspan="2" align="left">
        <p>Printer Not Ready</p>
        <p>This bit is negated when:</p>
        <ol>
          <li>Power and DC voltage are up, and</li>
          <li>All interlocks are closed, and</li>
          <li>Paper has been loaded, and</li>
          <li>No printer faults are present, and</li>
          <li>The alarm indicator is off.</li>
        </ol>
        <p>This is not implemented. The printer is always ready and this
          bit is always read as zero.
        </p>
        <p>Writes are ignored.</p>
      </td>
    </tr>
    <tr align="center">
      <td>12</td>
      <td>DPAR</td>
      <td>R</td>
      <td colspan="2" align="left">
        <p>LPT Data Parity</p>
        <p>This bit reflects the printer data parity as sent to the printer.
          The printer expects odd parity; therefore, if the data has an even
          number of bits set to '1', the parity (reflected in the CSRB[DPAR]
          bit) will be '1'
        </p>
        <p>The parity is inverted in LPT Parity Test Mode (CSRB[TEST] == 5).
          This is used to test the parity.
        </p>
        <p>Writes ignored.</p>
      </td>
    </tr>
    <tr align="center">
      <td>11</td>
      <td>OVFU</td>
      <td>R</td>
      <td colspan="2" align="left">
        <p>Optical Vertical Format Unit</p>
        <p>This OVFU bit is asserted when an Optical Vertical Format Unit
          is installed.
        </p>
        <p>This bit reflects the LPCCR[OVFU] configuration parameter of
          the LP20 Console Control Register (LPCCR).
        </p>
        <p>Writes are ignored.</p>
      </td>
    </tr>
    <tr align="center">
      <td rowspan="9"><p>10-8</td>
      <td rowspan="9"><p>TEST</td>
      <td rowspan="9">R/W</td>
      <td colspan="2" align="left">
        <p>Test Mode</p>
        <p>When the LP20 is configured to be in Test Mode
          (CSRA[MODE] == '1'), these bits control which test is to be
          performed.
        </p>
        <p>In any of the tests modes, characters are not sent to the
          printer.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>0</td>
      <td align="left">
        <b>Normal operation</b>
        <p>No test modes are enabled.</p>
      </td>
    </tr>
    <tr align="center">
      <td>1</td>
      <td align="left">
        <b>DEM Time Test</b>
        <p>The Demand Timeout Test Mode tests handshaking between
          the LP20 and the printer.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>2</td>
      <td align="left">
        <b>SSYN Time Test</b>
        <p>The SSYN Timeout Test Mode tests the Unibus DMA.</p>
      </td>
    </tr>
    <tr align="center">
      <td>3</td>
      <td align="left">
        <b>RAM Parity Test</b>
        <p>
          The RAM Parity Mode tests the parity hardware of the
          printer RAM.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>4</td>
      <td align="left">
        <b>Memory Parity Test</b>
        <p>The Memory Parity Mode tests the parity of data passing
          between the IO Bus Bridge and the LP20.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>5</td>
      <td align="left">
        <b>LPT Parity Test</b>
        <p>The LPT Parity Mode tests the parity of data passing
          between the LP20 and the LPT.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>6</td>
      <td align="left">
        <b>Page Counter Test</b>
        <p>The Page Counter Test Mode allows the Page Counter
          hardware to be tested.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>7</td>
      <td align="left">
        <b>Not used</b>
        <p>Does nothing.</p>
      </td>
    </tr>
    <tr align="center">
      <td>7</td>
      <td>OFFLINE</td>
      <td>R</td>
      <td colspan="2" align="left">
        <p>Offline</p>
        <p>This bit reflects the negation of the Online status
          (CSRA[ONLINE]). Refer there for a description of this bit.
        </p>
        <p>Writes are ignored.</p>
      </td>
    </tr>
    <tr align="center">
      <td>6</td>
      <td>VFUE</td>
      <td>R</td>
      <td colspan="2" align="left">
        <p>DAVFU Error</p>
        <p>This is the negation of the Direct Access Vertical Format Unit
          (DAVFU) Ready (CSRA[VFURDY]).
        </p>
        <p>Refer there for a description of this bit.</p>
        <p>Writes are ignored.</p>
      </td>
    </tr>
    <tr align="center">
      <td>5</td>
      <td>LPE</td>
      <td>R</td>
      <td colspan="2" align="left">
        <p>Line Printer Parity Error</p>
        <p>This bit would normally indicate parity error when transferring
          data to the line printer. Line printer parity is not implemented
          in the KS10 FPGA however this is implemented as required to pass
          the diagnostic tests.
        </p>
        <p>LPE is set when:</p>
        <ol>
          <li>The controller is in LPT Parity Test Mode (CSRB[TEST] = 5),
            and
          </li>
          <li>DMA Data is written to the printer, and</li>
          <li>Parity Test is enabled (CSRA[PAR] = '1')</li>
        </ol>
        <p>LPE is cleared when:</p>
        <ol>
          <li>Parity Test is disabled (CSRA[PAR] = '0') or</li>
          <li>The controller is no longer in LPT Parity Test Mode
            (CSRB[TEST] !=5) and DMA Data is written to the printer.
          </li>
        </ol>
        <p>LPE is <b>NOT</b> cleared by:</p>
        <ol>
          <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or</li>
          <li>Asserting <em>Controller Clear</em> (CSRA[INIT] = '1'), or</li>
          <li>Asserting <em>Error Clear</em> (CSRA[ECLR] = '1').
        </ol>
        <p>Writes are ignored.</p>
      </td>
    </tr>
    <tr align="center">
      <td>4</td>
      <td>MPE</td>
      <td>R</td>
      <td colspan="2" align="left">
        <p>Memory Parity Error</p>
        <p>This bit would normally indicate a memory parity error during
          a DMA operation. Memory parity is not implemented in the KS10
          FPGA but this is implemented as required to pass the diagnostic
          tests.
        </p>
        <p>MPE is set when:</p>
        <ol>
          <li>Parity Tests are enabled (CSRA[PAR] = '1'), and</li>
          <li>The Mode is set to Load RAM Mode (CSRA[MODE] = 3), and</li>
          <li>The Selected Test is Memory Parity Test (CSRB[TEST] = 4),
            and
          </li>
          <li>A DMA cycle is issued (CSRA[GO] = '1') which accesses
            memory.
          </li>
        </ol>
        <p>MPE is cleared by:</p>
        <ol>
          <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or</li>
          <li>Asserting <em>Controller Clear</em> (CSRA[INIT] = '1'), or</li>
          <li>Asserting <em>Error Clear</em> (CSRA[ECLR] = '1').</li>
        </ol>
        <p>Writes are ignored.</p>
      </td>
    </tr>
    <tr align="center">
      <td>3</td>
      <td>RPE</td>
      <td>R</td>
      <td colspan="2" align="left">
        <p>RAM Parity Error</p>
        <p>This bit indicates a parity failure of the Translation RAM.</p>
        <p>The parity stored in the Translation RAM is inverted by setting
          the Test Mode to RAM Parity (CSRB[TEST] = 3). Similarly, the
          parity read from the Translation RAM is inverted by setting the
          Test Mode to RAM Parity (CSRB[TEST] = 3). Errors only occur when
          the data is written and read with a different state of the RAM
          Parity Test Mode.
        </p>
        <p>RPE is set when:</p>
        <ol>
          <li>Parity Test are enabled (CSRA[PAR] = '1') , and</li>
          <li>Not in Load DAVFU Mode (CSRA[MODE] != 2), and</li>
          <li>Enabling Parity Test (CSRA[PAR] = '1') , and</li>
          <li>Reading RAM data which was stored with inverted parity.
            This occurs when the data is written with the RAM Test mode
            in one state and is read with the RAM Test mode in the
            other state.
          </li>
        </ol>
        <p>RPE is cleared by:</p>
        <ol>
          <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or</li>
          <li>Asserting <em>Controller Clear</em> (CSRA[INIT] = '1'), or</li>
          <li>Asserting <em>Error Clear</em> (CSRA[ECLR] = '1').</li>
        </ol>
        <p>Writes are ignored.</p>
      </td>
    </tr>
    <tr align="center">
      <td>2</td>
      <td>MSYN</td>
      <td>R</td>
      <td colspan="2" align="left">
        <p>IO Bus Time-out Error</p>
        <p>This bit is set if the LP20 issues a bus request that is not
          acknowledged.
        </p>
        <p>MSYN is set by:</p>
        <ol>
          <li>Enabling Parity Test (CSRA[PAR] = '1') , and</li>
          <li>Enabling Test Mode (CSRA[MODE] = 2), and</li>
          <li>Setting the Test to MSYN Time Test (CSRB[TEST] = 2), and</li>
          <li>Asserting DMA operation (CSRA[GO] = '1')</li>
        </ol>
        <p>MSYN is cleared by:</p>
        <ol>
          <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or</li>
          <li>Asserting <em>Controller Clear</em> (CSRA[INIT] = '1'), or</li>
          <li>Asserting <em>Error Clear</em> (CSRA[ECLR] = '1').</li>
        </ol>
        <p>Writes are ignored.</p>
      </td>
    </tr>
    <tr align="center">
      <td>1</td>
      <td>DTE</td>
      <td>R</td>
      <td colspan="2" align="left">
        <p>Demand Timeout Error</p>
        <p>This bit would normally indicate a handshaking timeout issue
          between the LP20 and the printer. This interface is not
          implemented in the KS10 FPGA.
        </p>
        <p>DTE set by:</p>
        <ol>
          <li>Enabling Test Mode (CSRA[MODE] = 2), and</li>
          <li>Setting the Test to Demand Time Test (CSRB[TEST] = '1')</li>
        </ol>
        <p>DTE is cleared by:</p>
        <ol>
          <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or</li>
          <li>Asserting <em>Controller Clear</em> (CSRA[INIT] = '1'), or</li>
          <li>Asserting <em>Error Clear</em> (CSRA[ECLR] = '1').</li>
        </ol>
        <p>Writes are ignored.</p>
      </td>
    </tr>
    <tr align="center">
      <td rowspan="2"><p>0</td>
      <td rowspan="2"><p>GOE</td>
      <td>R</td>
      <td colspan="2" align="left">
        <p>GO Error</p>
        <p>GOE is set when an Composite Error (CSRA[ERR]) is present
          and a GO Command (CSRA[GO]) is issued.
        </p>
        <p>GOE is cleared by:</p>
        <ol>
          <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or</li>
          <li>Asserting <em>Controller Clear</em> (CSRA[INIT] = '1'), or</li>
          <li>Asserting <em>Error Clear</em> (CSRA[ECLR] = '1').</li>
        </ol>
        <p>The Go Error Indication is read-only.</p>
      </td>
    </tr>
    <tr align="center">
      <td>W</td>
      <td colspan="2" align="left">
        <p>Page Decrement</p>
        <p>This is unrelated to the Go Error status described above: when
          the LP20 is in Page Counter Test Mode ((CSRA[MODE] = '1') and
          (CSRB[TEST] = 6)), asserting this bit will decrement the Page
          Counter in the Page Count Register.
        </p>
        <p>This magic test mode is write-only.</p>
      </td>
    </tr>
  </tbody>
</table>

<h3>LP: Bus Address Register (LPBAR)</h3>

<p>
  The Bus Address Register provides the virtual address of the DMA data.
  This virtual address is translated to a physical address by the
  IO Bus Bridge (UBA).
</p>

<p>The Bus Address Register is word addressable only.</p>

<p align="center">
  <img src="images/lp20/bar_reg_def.png"><br>
  <b>LP: Bus Address Register (LPBAR)</b>
</p>

<table border="1" align="center">
  <thead>
    <col width="51">
    <col width="79">
    <col width="41">
    <col width="855">
    <tr>
      <td colspan="4"><p align="center"><b>LP: Bus Address Register (LPBAR) - IO Address 775404</b></p></td>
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
      <td>15:0</td>
      <td>ADDR</td>
      <td>R/W</td>
      <td colspan="2" align="left">
        <p>Bus Address</p>
        <p>This register is modified by a program write.</p>
        <p>This register is incremented in DMA mode after DMA transaction.</p>
        <p>This register is cleared by:</p>
        <ol>
          <li>Asserting <em>Controller Clear</em> (CSRA[INIT] = '1'), or</li>
          <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1').</li>
        </ol>
      </td>
    </tr>
  </tbody>
</table>

<h3>LP: Byte Count Register (LPBCTR)</h3>

<p>
  The Byte Count Register controls the length of a DMA operation.
  The twos-complement of the number of bytes to load is written
  into the BCTR.
  Each DMA cycle increments the BCTR. When the BCTR increments to
  zero, the DMA operation is complete.
</p>

<p>The Byte Count Register is word addressable only.</p>

<p align="center">
  <img src="images/lp20/bctr_reg_def.png"><br>
  <b>LP: Byte Count Register (LPBCTR)</b>
</p>

<table border="1" align="center">
  <thead>
    <col width="51">
    <col width="79">
    <col width="41">
    <col width="855">
    <tr>
      <td colspan="4"><p align="center"><b>LP: Byte Count Register (LPBCTR) - IO Address 775406</b></p></td>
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
      <td>15:12</td>
      <td>-</td>
      <td>R</td>
      <td align="left">Reserved</td>
    </tr>
    <tr align="center">
      <td>11:0</td>
      <td>COUNT</td>
      <td>R/W</td>
      <td align="left">Byte Counter</td>
    </tr>
  </tbody>
</table>

<h3>LP: Page Count Register (LPPCTR)</h3>

<p>
  The Page Count is loaded with a prescribed number of pages –
  presumably the number of pages in a box of fan-fold paper.
  As each page is printed, the PCTR is decremented.
  When the PCTR is decremented to zero, the Page Count Zero (CSRA[PCZ])
  bit is asserted and an interrupt is generated.
  Again, presumably to wake up the operator and change the paper.
</p>

<p align="center">
  <img src="images/lp20/pctr_reg_def.png"><br>
  <b>LP: Page Count Register (LPPCTR)</b>
</p>

<p>The Page Count Register is word addressable only.</p>

<table border="1" align="center">
  <thead>
    <col width="51">
    <col width="79">
    <col width="41">
    <col width="855">
    <tr>
      <td colspan="4"><p align="center"><b>LP: Page Count Register (LPPCTR) - IO Address 775410</b></p></td>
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
      <td>15:12</td>
      <td>-</td>
      <td>R</td>
      <td align="left">Reserved</td>
    </tr>
    <tr align="center">
      <td>11:0</td>
      <td>COUNT</td>
      <td>R/W</td>
      <td align="left">Page Counter</td>
    </tr>
  </tbody>
</table>

<h3>LP: RAM Data Register (LPRAMD)</h3>

<p>
  Data characters for the Translation RAM are written to the
  RAM Data Register.
</p>

<p>The RAM Data Register is word addressable only.</p>

<p>The RAM Address Register is modified under the following conditions:
  <ol>
    <li>Cleared by issuing a Go Command (CSRA[GO] = '1') in Load RAM Mode
      (CSRA[MODE] = 3), or
    </li>
    <li>Cleared by issuing a Controller Clear (CSRA[INIT] = '1'), or</li>
    <li>Cleared by issuing an IO Bridge Clear (UBACSR[INI] = '1'), or</li>
    <li>Modified by a write to the CBUF register, or</li>
    <li>Modified by a DMA write in Print Mode (CSRA[MODE] = '0'), or</li>
    <li>Modified by a DMA write in Test Mode (CSRA[MODE] = '1'), or</li>
    <li>Incremented in Load RAM Mode (CSRA[MODE] = 3) after each DMA
      transaction.
    </li>
  </ol>
</p>

<p align="center">
  <img src="images/lp20/ramd_reg_def.png"><br>
  <b>LP: RAM Data Register (LPRAMD)</b>
</p>

<table border="1" align="center">
  <thead>
    <col width="51">
    <col width="79">
    <col width="41">
    <col width="855">
    <tr>
      <td colspan="4"><p align="center"><b>LP: RAM Data Register (LPRAMD) - IO Address 775412</b></p></td>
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
      <td>15:13</td>
      <td>-</td>
      <td>R</td>
      <td align="left">Reserved</td>
    </tr>
    <tr align="center">
      <td>12</td>
      <td>RAP</td>
      <td>R/W</td>
      <td align="left">RAM Parity</td>
    </tr>
    <tr align="center">
      <td>11</td>
      <td>INT</td>
      <td>R/W</td>
      <td align="left">
        <p>Interrupt Bit</p>
        <p>When asserted, causes the controller to generate an interrupt
          to the processor instead of generating a data strobe to the
          line printer.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>10</td>
      <td>DEL</td>
      <td>R/W</td>
      <td align="left">
        <p>Delimiter Bit</p>
        <p>When asserted causes the current and next printer data
          characters to be taken from the Translation RAM (RAMD) instead
          of the character buffer (CBUF).
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>9</td>
      <td>TRAN</td>
      <td>R/W</td>
      <td align="left">
        <p>Translate Bit</p>
        <p>When asserted causes the character in RAM be sent to the
          printer otherwise the character in the character buffer is
          sent to the printer.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>8</td>
      <td>PI</td>
      <td>R/W</td>
      <td align="left">
        <p>Paper Instruction Bit</p>
        <p>When asserted causes the printer to interpret the character
          as a carriage control character rather than data to be printed.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>7:0</td>
      <td>DATA</td>
      <td>R/W</td>
      <td align="left">
        <p>RAM Data</p>
        <p>The RAM Data Register is written under the following
          conditions:</p>
        <ol>
          <li>Program write to the RAMD register, or</li>
          <li>DMA read in Load RAM Mode (CSRA[MODE] = 3)</li>
        </ol>
      </td>
    </tr>
  </tbody>
</table>

<h3>LP: Column Counter Register (LPCCTR) / Character Buffer Register (LPCBUF)</h3>

<p>
  The column counter is normally used by the DEC LP20 to implement tab
  characters.
  When a tab character is found, the LP20 replaces the tab
  character with a sequence of 1 to 8 spaces.
  Similarly, the LP20 also causes the printer to wrap text to the next
  line after column 132.
</p>

<p>
  The Column Counter Register and Character Buffer Register are
  byte addressable.
</p>

<p align="center">
  <img src="images/lp20/cctr_cbuf_reg_def.png"><br>
  <b>LP: Column Counter Register (LPCCTR) / Character Buffer Register (LPCBUF)</b>
</p>

<table border="1" align="center">
  <thead>
    <col width="51">
    <col width="79">
    <col width="41">
    <col width="855">
    <tr>
      <td colspan="4"><p align="center"><b>LP: CCTR and CBUF Register<br>
	    Column Counter Register (LPCCTR) – IO Address 775414<br>
	    Character Buffer Register (LPCBUF) – IO Address 775415</b></p>
      </td>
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
      <td>CCTR</td>
      <td>R/W</td>
      <td align="left">
        <p>Column Counter</p>
        <p>This register is altered when loading Translation RAM via DMA.</p>
      </td>
    </tr>
    <tr align="center">
      <td>7:0</td>
      <td>CBUF</td>
      <td>R/W</td>
      <td align="left">
        <p>Character Buffer</p>
        <p>This register is modified by a program write.</p>
        <p>This register is modified by DMA as follows:</p>
        <ol>
          <li>DMA write in Print Mode (CSRA[MODE] = '0'), or</li>
          <li>DMA write in Test Mode (CSRA[MODE] = '1'), or</li>
          <li>DMA write in Load DVFU Mode (CSRA[MODE] = 2).</li>
        </ol>
        <p>This register is cleared by:</p>
        <ol>
          <li>Asserting <em>Controller Clear</em> (CSRA[INIT] = '1'), or</li>
          <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1').</li>
        </ol>
      </td>
    </tr>
  </tbody>
</table>

<h3>LP: Checksum Register (LPCKSM) / Printer Data Register (LPPDAT)</h3>

<p>
  The Checksum Register is used to verify the integrity of DMA
  transfers.
  The Checksum Register is set to zero when the DMA operation
  starts and the register accumulates the data bytes during the
  DMA operation.
  When the DMA operation has completed, the checksum is reported
  in this register.
</p>

<p>
  The Checksum Register and Printer Data Register are byte
  addressable.
</p>

<p align="center">
  <img src="images/lp20/cksm_pdat_reg_def.png"><br>
  <b>LP: Printer Data Register (LPPDAT) / Checksum Register (LPCKSM)</b>
</p>

<table border="1" align="center">
  <thead>
    <col width="51">
    <col width="79">
    <col width="41">
    <col width="855">
    <tr>
      <td colspan="4"><p align="center"><b>LP20 LPPDAT and LPCKSM Register<br>
	    Printer Data Register (LPPDAT) – IO Address 775416<br>
	    Checksum Register (LPCKSM) – IO Address 775417</b></p>
      </td>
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
      <td>CKSM</td>
      <td>R</td>
      <td align="left">Checksum</td>
    </tr>
    <tr align="center">
      <td>7:0</td>
      <td>PDAT</td>
      <td>R</td>
      <td align="left">Printer Data</td>
    </tr>
  </tbody>
</table>

<h2>LP: Interrupts</h2>

<h2>LP: Modes</h2>

<p>
  The LP20 has four major modes: Print Mode, Test Mode,
  Load DAVFU Mode,and Load RAM Mode. These modes are
  described in the following sections:
</p>

<h3>LP: Print Mode</h3>

<p>The Print Mode is the normal mode of operation.</p>

<h3>LP: Test Mode</h3>

<p>
  In Test Mode, the print characters are not printed and
  the printer handshake lines are looped back to the LP20.
  This mode behaves as-if the printer output was routed to
  the bit-bucket – even if a printer is not present.
  Optionally other hardware tests are enabled for hardware
  testing.
</p>

<p>These optional tests are described in the following sections:</p>

<h3>LP: Normal Test Mode</h3>

<p>
  In Normal Test Mode, no additional test modes are enabled.
  As stated above, nothing is output to the printer.
</p>

<h3>LP: Demand Timeout Test Mode</h3>

<p>
  The Demand Timeout Test Mode disables the handshake acknowledge
  from the printer. This causes the printer interface to timeout
  and assert a Demand Timeout Error (CSRB[DTE]).
</p>

<p>
  In the KS10 FPGA, the Demand Timeout Error is asserted while
  the unit is in Demand Timeout Test Mode.
</p>

<h3>LP: SSYN Timeout Test Mode</h3>

<p>
  The SSYN Timeout Test Mode disables the DMA acknowledge from
  the UNIBUS interface. This will cause the DMA controller to
  timeout and assert a IO Bus Time-out Error (CSRB[MSYN]).
</p>

<h3>LP: RAM Parity Test Mode</h3>

<p>
  In RAM Parity Test Mode, the parity written to the RAM and
  the parity read from RAM are inverted.
</p>

<p>
  A RAM parity error will occur if the RAM is written with the
  RAM Parity Test Mode in one state and the RAM is read with the
  RAM Parity Test Mode in other state.
  This is sufficient to pass the diagnostics.
</p>

<h3>LP: Memory Parity Test Mode</h3>

<p>
  Memory parity is not implemented. In Memory Parity Test Mode,
  every DMA access of memory will generate a Memory Parity Error
  (CSRB[MPE]).
  This is sufficient to pass the diagnostics.
</p>

<h3>LP: Line Printer Parity Test Mode</h3>

<p>
  Line printer parity is not implemented.  In Line Printer Parity
  Test Mode, every printed character will generate a Line Printer
  Parity Error (CSRB[LPE]).
  This is sufficient to pass the diagnostics.
</p>

<h3>LP: Page Counter Test Mode</h3>

<p>
  The Page Counter Test Mode allows the Page Counter hardware to
  be tested and is enabled by setting the controller into Test Mode1
  (CSRA[MODE[2:0] = 2) and selecting the Page Counter Test Mode
  (CSRB[TEST[2:0] = 6).
</p>

<p>
  In this mode, Page Counter is incremented every time a '1'
  written to the Go Error bit in the CSRB (CRSB[GOE] = '1').
</p>

<h3>LP: Load DAVFU Mode</h3>

<p>The Load DAVFU Mode allows the DAVFU to be updated via DMA.</p>

<h3>LP: Load Translation RAM Mode</h3>

<p>The Load RAM Mode allows the Translation RAM to be updated via DMA.</p>

<h2>LP: DSLPA Transcript</h2>

<p>A transcript of the Line Printer Diagnostic Tests is included below:</p>

<pre>
SMMON CMD - <b><u>DSLPA&lt;CR&gt;</u></b>

DECSYSTEM 2020 LINE PRINTER DIAGNOSTIC [DSLPA]
VERSION 0.7, SV=0.3, CPU#=4097, MCV=130, MCO=470, HO=0, KASW=003740 000000

TTY SWITCH CONTROL ? - 0,S OR Y <CR> - <b><u>Y&lt;CR&gt;</u></b>

LH SWITCHES <# OR ?> - <b><u>0&lt;CR&gt;</u></b>
RH SWITCHES <# OR ?> - <b><u>40&lt;CR&gt;</u></b>
SWITCHES = 000000 000040

IS THIS AN LP05, LP14 OR LP26 LINE PRINTER ? Y OR N &lt;CR&gt; - <b><u>Y&lt;CR&gt;</u></b>

DOES THIS LPT HAVE A DAVFU ? Y OR N &lt;CR&gt; - <b><u>Y&lt;CR&gt;</u></b>

TYPE ? TO GET FORMAT ON TERMINAL,
TYPE # TO GET FORMAT PRINTED ON THE LPT
COMMANDS: XX OR XX-YY OR A OR D

*<b><u>A</u></b>
STARTING *BASIC REGISTER TESTING*
STARTING *REGISTER DISTURB TESTING*
STARTING *RAM ADDRESS AND DATA TESTING*
STARTING *SPECIAL PURPOSE REGISTER TESTING*
STARTING *(RAM)NPR TESTING*
STARTING *TEST MODE LOGIC TESTING*
STARTING *BASIC INTERRUPT TESTING*
STARTING *MISC LOGIC TESTING*
STARTING *ADVANCED DAVFU TESTING*
CHANNEL-PASS NUMBER: (1-16, CR=ALL CHANNELS)
LPT WENT OFF LINE CORRECTLY - PLEASE RESET.
<b><u>^L</u></b>
LPT IS NOW ON LINE!
LPT WENT OFF LINE CORRECTLY - PLEASE RESET.
<b><u>^L</u></b>
LPT IS NOW ON LINE!
CHANNEL NUMBER: (1-12, CR=ALL CHANNELS)
TESTING CHANNEL NUMBER 1
LPT WENT OFF LINE CORRECTLY - PLEASE RESET.
<b><u>^L</u></b>
LPT IS NOW ON LINE!
TESTING CHANNEL NUMBER 2
LPT WENT OFF LINE CORRECTLY - PLEASE RESET.
<b><u>^L</u></b>
LPT IS NOW ON LINE!
TESTING CHANNEL NUMBER 3
LPT WENT OFF LINE CORRECTLY - PLEASE RESET.
<b><u>^L</u></b>
LPT IS NOW ON LINE!
TESTING CHANNEL NUMBER 4
LPT WENT OFF LINE CORRECTLY - PLEASE RESET.
<b><u>^L</u></b>
LPT IS NOW ON LINE!
TESTING CHANNEL NUMBER 5
LPT WENT OFF LINE CORRECTLY - PLEASE RESET.
<b><u>^L</u></b>
LPT IS NOW ON LINE!
TESTING CHANNEL NUMBER 6
LPT WENT OFF LINE CORRECTLY - PLEASE RESET.
<b><u>^L</u></b>
LPT IS NOW ON LINE!
TESTING CHANNEL NUMBER 7
LPT WENT OFF LINE CORRECTLY - PLEASE RESET.
<b><u>^L</u></b>
LPT IS NOW ON LINE!
TESTING CHANNEL NUMBER 8
LPT WENT OFF LINE CORRECTLY - PLEASE RESET.
<b><u>^L</u></b>
LPT IS NOW ON LINE!
TESTING CHANNEL NUMBER 9
LPT WENT OFF LINE CORRECTLY - PLEASE RESET.
<b><u>^L</u></b>
LPT IS NOW ON LINE!
TESTING CHANNEL NUMBER 10
LPT WENT OFF LINE CORRECTLY - PLEASE RESET.
<b><u>^L</u></b>
LPT IS NOW ON LINE!
TESTING CHANNEL NUMBER 11
LPT WENT OFF LINE CORRECTLY - PLEASE RESET.
<b><u>^L</u></b>
LPT IS NOW ON LINE!
TESTING CHANNEL NUMBER 12
LPT WENT OFF LINE CORRECTLY - PLEASE RESET.
<b><u>^L</u></b>
LPT IS NOW ON LINE!
STARTING *LP20 PATTERN PRINTING TESTS*
TEST 122: EVERY COLUMN PRINTS THE SAME CHARACTER
TEST 123: MODIFIED RIPPLE PATTERN
TEST 124: VERTICAL ALIGNMENT PATTERN
TEST 125: HORIZONTAL ALIGNMENT PATTERN
TEST 126: CHECK HORIZONTAL TABS
TEST 127: CHECK THE OVERFLOW CORRECTION LOGIC
TEST 130: COMPLEMENT PATTERN (" " AND "_")
TEST 131: COMPLEMENT PATTERN ("*" AND "U")
TEST 132: COMPLEMENT PATTERN ("RUBOUT" AND "NULL")
TEST 133: CARRIAGE RETURN WITHOUT LINEFEED
TEST 134: EXERCISE COLUMN COUNTER
TEST 135: ILLEGAL CHARACTERS (EXEC MODE ONLY)
TEST 136: EXERCISE COLUMN COUNTER
TEST 137: CHARACTER SPACING TEST
TEST 140: OVERPRINT TEST
TEST 141: DC0-4 TEST
TEST 142: DC3 TEST
TEST 143: DC1 TEST
TEST 144: DC2 TEST
TEST 145: DC4 TEST
TEST 146: DC0 TEST
TEST 147: VT TEST
TEST 150: PRINT SPEED TEST (EXEC MODE ONLY)
CHARACTER PRINT RATE = 2984 LINES PER MINUTE.
TEST 151: CARRIAGE RETURN WITHOUT LINEFEED (SHUTTLE TEST #2)
TEST 152: EXERCISES COLUMN COUNTER (PATTERN #2)
TEST 153: SWIRL TEST PATTERN

*<b><u>L</u></b>
TEST#           FUNCTION                TEST#           FUNCTION
-----           --------                -----           --------
 1      LP20 REGISTER ACCESS TEST        2      CSRA REGISTER R/W TEST
 3      CSRA HI-BYTE TEST                4      CSRA LO-BYTE TEST
 5      CSRA CLR TEST (LOINIT)           6      CSRA CLR TEST (UBINIT)
 7      CSRB REGISTER R/W TEST           10     CSRB HI-BYTE TEST
 11     CSRB LO-BYTE TEST                12     CSRB CLR TEST (LOINIT)
 13     CSRB CLR TEST (UBINIT)           14     BUSADR REGISTER R/W TEST
 15     BUSADR CLR TEST (LOINIT)         16     BUSADR CLR TEST (UBINIT)
 17     BYTCNT REGISTER R/W TEST         20     BYTCNT CLR TEST (LOINIT)
 21     BYTCNT CLR TEST (UBINIT)         22     PGCNTR REGISTER R/W TEST
 23     PGCNTR CLR TEST (LOINIT)         24     PGCNTR CLR TEST (UBINIT)
 25     RAMDAT REGISTER R/W TEST         26     CHARBF REGISTER R/W TEST
 27     CHARBF CLR TEST (LOINIT)         30     CHARBF CLR TEST (UBINIT)
 31     CHARBF LO-BYTE TEST              32     CHARBF HI-BYTE TEST
 33     PNTDAT HI-BYTE ADR TEST          34     PNTDAT LO-BYTE ADR TEST
 35     CSRA 0'S DISTURB TEST            36     CSRB 0'S DISTURB TEST
 37     BUSADR 0'S DISTURB TEST          40     BYTCNT 0'S DISTURB TEST
 41     PGCNTR 0'S DISTURB TEST          42     RAMDAT 0'S DISTURB TEST
 43     COLCNT 0'S DISTURB TEST          44     PNTDAT 0'S DISTURB TEST
 45     (RAM) BASIC ADR TEST             46     (RAM)BASIC PAR NET TEST (PR=1)
 47     (RAM)BASIC PAR NET TEST (PR=0)   50     (RAM) BASIC COMPLIMENT ADR TEST
 51     (RAM)FLOATING 1'S & 0'1 ADR TEST 52     (RAM)0'S & 1'S DISTURB TEST
 53     (RAM) PAR GEN NET TEST           54     (RAM) PAR GEN NET TEST (RAMTST)
 55     (RAM) DISABLE LOAD TEST          56     (RAM) DISABLE READ TEST
 57     PGCNTR DECREMENT TEST            60     PGCNTR DECREMENT CARRY TEST
 61     PGCNTR (GOERR)DECREMENT TEST     62     PGCNTR (PAGTST)DECREMENT TEST
 63     (RAM) 1 WORD NPR XFER TEST       64     (RAM) BASIC NPR DATA XFER TEST
 65     (RAM) SSYN TIMEOUT(SYNTIM)TEST   66     (RAM) SSYN TIMEOUT(ERROR)TEST
 67     DEMAND TEST (DEMTIM)             70     DEMAND TEST (LOINIT)
 71     DEMAND TEST (ERROR)              72     MEMTST TEST (MEMPAR)
 73     MEMTST TEST CLEAR (LOINIT)       74     MEMTST TEST (ERROR)
 75     GO ERROR TEST SET (GOERR)        76     GO ERROR CLEAR (GOERR)
 77     BASIC INTERRUPT TEST             100    DAVFU BASIC INTERRUPT TEST
 101    LPC9 SEL BYTE CNTR (CLR DONE)    102    LPR2 BYTE CNTR ZERO (SET DONE)
 103    LPD4 PAGE CNTR EMPTY (SET PAGZRO)104    LP8C CLR 1 L (CLEAR PAGE ZERO)
 105    LPC9 SEL PAGE CNTR L (CLR PAGZRO)106    CHECKSUM LOGIC TEST
 107    LINE-PRINTER PARITY TEST         110    DAVFU FORMAT MEMORY BIT
 111    DAVFU FORMAT MEMORY ADDRESS TEST 112    DAVFU OVERFLOW TEST
 113    DAVFU ODD NUMBER TEST            114    DAVFU NO STOPS TEST
 115    DAVFU OVERPRINT TIME-OUT TEST    116    DAVFU 8 LPI FORCE TEST
 117    DAVFU 6 LPI FORCE TEST           120    DELIMITER HOLD TEST

***************** PATTERN PRINTING TESTS *******************

 122    EVERY COLUMN                     123    MODIFIED RIPPLE PATTERN
 124    VERTICAL ALIGNMENT               125    HORIZONTAL ALIGNMENT
 126    HORIZONTAL TABS                  127    OVERFLOW CORRECTION
 130    COMPLEMENT " " AND "-"           131    COMPLEMENT "*" AND "U"
 132    COMPLEMENT "RUBOUT" AND "NULL"   133    SHUTTLE TEST #1
 134    COLUMN COUNTER (INCREASING)      135    ILLEGAL CHARACTERS (EXEC MODE)
 136    COLUMN COUNTER (DECREASING)      137    CHARACTER SPACING
 140    OVERPRINT TEST                   141    DC0 - DC4
 142    DC3 TEST                         143    DC1 TEST
 144    DC2 TEST                         145    DC4 TEST
 146    DC0 TEST                         147    VT TEST
 150    SPEED TEST (EXEC MODE ONLY)      151    SHUTTLE TEST #2
 152    COLUMN COUNTER (SPECIAL)         153    SWIRL PATTERN

*
</pre>

<p>
  Note in the transcript above, the <b><u>^L</u></b> keystroke
  is a console hack to quickly set the line printer back on-line.
</p>

<h2>LP: FPGA Status</h2>

<p>
  The LP20 Printer Controller and the LP26 printer emulation is stable
  with no known deficiencies. While the KS10 system supported printers
  other than the LP26, only the LP26 printer emulation is provided.
  The DSLPA diagnostics has provisions for testing an LP07 printer which
  will fail as expected because the LP07 and LP26 behave differently in
  some cases.
</p>

<pre>
                           DIAGNOSTIC                              Result
------------------------------------------------------------------ ------
  DSLPA DECSYSTEM 2020 LINE PRINTER DIAGNOSTIC [DSLPA]             <span style="color: #00b050">Pass</span>

</pre>
