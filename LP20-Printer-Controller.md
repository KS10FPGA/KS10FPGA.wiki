The LP20 Line Printer System is a Unibus-based hard-copy line printer system.
In this implementation, the LP20 interfaces the KS10 FPGA IO Bus to a simulated
LP26 Line Printer.  This design is fully register compatible with the DEC LP20
and passes all relevant diagnostics.  The interface to an external printer is
via a simple full-duplex RS232 connection.  Handshaking uses the XON/XOFF
protocol.

The LP20 Verilog implementation is fully parameterized: the base IO address and
the interrupt vector are controlled by module parameters.  Several LP20s could
be instantiated and attached to the IO Bus Bridge (UBA) adapters - however only
a single LP20 is currently instantiated in the code.

A summary of LP20 registers is shown below:

<div>
  <div align="center">
    <table border="1">
      <thead>
        <col width="80">
        <col width="80">
        <col width="80">
        <col width="80">
        <col width="800">
        <tr>
          <td colspan="5"><p align="center"><strong>LP20 Register Summary</strong></p></td>
        </tr>
        <tr>
          <td><p align="center"><strong>IO Addr<br>(Dev 1)</strong></p></td>
          <td><p align="center"><strong>IO Addr<br>(Dev 2)</strong></p></td>
          <td><p align="center"><strong>Register<br>Name</strong></p></td>
          <td><p align="center"><strong>Access</strong></p></td>
          <td><p align="center"><strong>Register Description</strong></p></td>
        </tr>
      </thead>
      <tr>
        <td><p align="center">775400</p></td>
        <td><p align="center">775420</p></td>
        <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/LP20-Printer-Controller#controlstatus-a-register-csra">CSRA</a></p></td>
        <td><p align="center">Byte</p></td>
        <td><p>Control/Status A Register</p></td>
      </tr>
      <tr>
        <td><p align="center">775402</p></td>
        <td><p align="center">775422</p></td>
        <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/LP20-Printer-Controller#controlstatus-b-register-csrb">CSRB</a></p></td>
        <td><p align="center">Byte</td>
        <td><p>Control/Status B Register</p></td>
      </tr>
      <tr>
        <td><p align="center">775404</p></td>
        <td><p align="center">775424</p></td>
        <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/LP20-Printer-Controller#bus-address-register-bar">BAR</a></p></td>
        <td><p align="center">Word</p></td>
        <td><p>Bus Address Register</p></td>
      </tr>
      <tr>
        <td><p align="center">775406</p></td>
        <td><p align="center">775426</p></td>
        <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/LP20-Printer-Controller#byte-count-register-bctr">BCTR</a></p></td>
        <td><p align="center">Word</p></td>
        <td><p>Byte Count Register</p></td>
      </tr>
      <tr>
        <td><p align="center">775410</p></td>
        <td><p align="center">775430</p></td>
        <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/LP20-Printer-Controller#page-count-register-pctr">PCTR</a></p></td>
        <td><p align="center">Word</p></td>
        <td><p>Page Count Register</p></td>
      </tr>
      <tr>
        <td><p align="center">775412</p></td>
        <td><p align="center">775422</p></td>
        <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/LP20-Printer-Controller#ram-data-register-ramd">RAMD</a></p></td>
        <td><p align="center">Word</p></td>
        <td><p>Translation RAM Data Register</p></td>
      </tr>
      <tr>
        <td><p align="center">775414</p></td>
        <td><p align="center">775434</p></td>
        <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/LP20-Printer-Controller#column-counter-register-cctr--character-buffer-register-cbuf">CBUF</a></p></td>
        <td><p align="center">Byte</p></td>
        <td><p>Character Buffer Register</p></td>
      </tr>
      <tr>
        <td><p align="center">775415</p></td>
        <td><p align="center">775435</p></td>
        <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/LP20-Printer-Controller#column-counter-register-cctr--character-buffer-register-cbuf">CCTR</a></p></td>
        <td><p align="center">Byte</p></td>
        <td><p>Column Counter Register</p></td>
      </tr>
      <tr>
        <td><p align="center">775416</p></td>
        <td><p align="center">775426</p></td>
        <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/LP20-Printer-Controller#checksum-register-cksm--printer-data-register-pdat">PDAT</a></p></td>
        <td><p align="center">Byte</p></td>
        <td><p>Printer Data Register</p></td>
      </tr>
      <tr>
        <td><p align="center">775417</p></td>
        <td><p align="center">775437</p></td>
        <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/LP20-Printer-Controller#checksum-register-cksm--printer-data-register-pdat">CKSM</a></p></td>
        <td><p align="center">Byte</p></td>
        <td><p>Checksum Register</p></td>
      </tr>
    </table>
  </div>
</div>

# LP20 Registers

This section provides programming and implementation details of the LP20 registers.

## Control/Status A Register (CSRA)

The Control/Status A Register provide general printer control and status and is both byte and word addressable.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/lp20/csra_reg_def.png"></p>
<p align="center">Control/Status Register A (CSRA)</p>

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
          <td colspan="5"><p align="center"><strong>Control/Status A Register (CSRA) - IO Address 775400</strong></p></td>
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
          <td><p align="center">ERR</p></td>
          <td><p align="center">R</p></td>
          <td colspan="2">
            <p>Composite Error</p>
            <p>This bit is set when any of the following transition to active:</p>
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
            <p>This bit is cleared by:</p>
            <ol>
              <li>Issuing and <em>Error Clear</em> (CSRA[ECLR] = 1), or</li>
              <li>Issuing a <em>Controller Clear </em>(CSRA[INIT] = 1), or</li>
              <li>Issuing an <em>IO </em>Bridge<em> Clear </em>(UBACSR[INI] = 1).</li>
            </ol>
            <p>Writes ignored.</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">14</p></td>
          <td><p align="center">PCZ</p></td>
          <td><p align="center">R</p></td>
          <td colspan="2">
            <p>Page Counter Zero.</p>
            <p>This bit is set when the Page Counter is decremented to zero.</p>
            <p>This bit is cleared by:</p>
            <ol>
              <li>Writing to the Page Count Register, or</li>
              <li>Issuing a <em>Controller Clear </em>(CSRA[INIT] = 1), or</li>
              <li>Issuing an <em>IO Bridge Clear</em> (UBACSR[INI] = 1).</li>
            </ol>
            <p>Writes ignored</p></td>
        </tr>
        <tr>
          <td><p align="center">13</p></td>
          <td><p align="center">UNDC</p></td>
          <td><p align="center">R</p></td>
          <td colspan="2">
            <p>Undefined Character</p>
            <p>This bit is set when:</p>
            <ol>
              <li>Mode is Load RAM Mode (CSRA[MODE] = 3), and</li>
              <li>DMA read occurs, and</li>
              <li>One or more of the following conditions exists:</li>
              <ol>
                <li>The output of the Translation RAM indicates Interrupt asserted (RAMD[INT] = 1)
                  and Translate negated (RAMD[TRANS]  = 0), or</li>
                <li>The output of the Translation RAM indicates Interrupt asserted (RAMD[INT] = 1)
                  and Delimiter Hold asserted (CSRA[DHLD] = 1) and Translate asserted (RAMD[TRANS] = 1).</li>
              </ol>
            </ol>
            <p>This bit is cleared by issuing a Go Command (CSRA[GO] = 1).</p>
            <p>Writes ignored.</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">12</p></td>
          <td><p align="center">VFURDY</p></td>
          <td><p align="center">R</p></td>
          <td colspan="2">
            <p>Direct Access Vertical Format Unit  (DAVFU) Ready</p>
            <p>This bit is asserted when the DAVFU is loaded properly and is ready to use.  The VFU is
              physically located in the printer.</p>
            <p>This bit is set when:</p>
            <ol>
              <li>The printer is configured to use an Optical Vertical Format Unit (CSRB[OVFU] = 1), or</li>
              <li>The printer is configured for a DAVFU and a START character, at least one data word
                (two bytes of DMA), and a STOP character is written to the DAVFU.</li>
            </ol>
            <p>This bit is cleared when:<p>
              <ol>
                <li>The LP20 is configured to load the DAVFU (CSRA[MODE] = 2) and a START character is
                  written to the DAVFU with no corresponding STOP character, or</li>
                <li>The LP20 is configured to load the DAVFU (CSRA[MODE] = 2) and a START character is
                  written to the DAVFU followed immediately by a STOP character (no data), or</li>
                <li>The LP20 is configured to load the DAVFU (CSRA[MODE] = 2) and a STOP character is
                  written to the DAVFU which is not preceded by a START character.</li>
                <li>The LP20 is configured to load the DAVFU (CSRA[MODE] = 2) and a START character is
                  written to the DAVFU and the DMA completes without transmitting a STOP character, or</li>
                <li>The printer's VFU overruns the end of the DAVFU or OVFU tape.</li>
                <li>The printer is re-configured from an Optical Vertical Format Unit to a DAVFU.</li>
              </ol>
            <p>The selection between an Optical Vertical Format Unit (OVFU) and Direct Access Vertical
              Format Unit (DAVFU) is controlled by the OVFU Field in the LP20 Console Control Register
              (LPCCR) (LPCCR{OVFU]).  Therefore the Console Processor can select between the two
              types of printers.  The DAVFU is physically located in the printer; therefore, resetting
              the LP20 does not reset the DAVFU.</p>
            <p>Writes ignored.</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">11</p></td>
          <td><p align="center">ONLINE</p></td>
          <td><p align="center">R</p></td>
          <td colspan="2">
            <p>Online</p>
            <p>This bit indicates the printer online/offline status.</p>
            <p>This bit is set when the Console Processor manually commands the printer to be
              online by writing a '1' to the LPCCR[ONLINE] bit in the LP20 Console Control Register.</p>
            <p>This bit is cleared when:</p>
            <ol>
              <li>The Console Processor manually commands the printer to be offline by writing a '0'
                to the LPCCR[ONLINE] bit in the LP20 Console Control Register, or</li>
              <li>Any error programming the DAVFU.  Specifically:</li>
              <ol>
                <li>Writing more than 144 words (288 bytes) to the DAVFU, or</li>
                <li>Writing an odd number of bytes to the DAVFU.</li>
                <li>The printer's VFU overruns the end of the OVFU tape or the end of the DAVFU.</li>
              </ol>
            </ol>
            <p>Writes ignored.</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">10</p></td>
          <td><p align="center">DHLD</p></td>
          <td><p align="center">R/W</p></td>
          <td colspan="2">
            <p>Delimiter Hold</p>
            <p>This bit is set when the last received character was a Delimiter.</p>
            <p>This bit is set under the following conditions:</p>
            <ol>
              <li>Writing a one to it, or</li>
              <li>Set during a DMA read cycle as follows:</li>
              <ol>
                <li>DMA read cycle, and</li>
                <li>The Mode is Print Mode (CSRA[MODE] = 0) or the Mode is Test Mode (CSRA[MODE] = 1), and</li>
                <li>A Composite Error condition is not present (CSRA[ERR] = 0) , and</li>
                <li>The Delimiter Bit in the Translation RAM is set (RAMD[DEL] = 1).</li>
              </ol>
            </ol>
            <p>This bit is cleared when:</p>
            <ol>
              <li>Writing a zero to it, or</li>
              <li>Issuing a <em>Controller Clear </em>(CSRA[INIT] = 1), or</li>
              <li>Issuing an <em>IO Bridge Clear </em>(UBACSR[INI] = 1).</li>
            </ol>
          </td>
        </tr>
        <tr>
          <td><p align="center">9</p></td>
          <td><p align="center">ECLR</p></td>
          <td><p align="center">W</p></td>
          <td colspan="2">
            <p>Error Clear</p>
            <p>Asserting this bit clears the following status bits:</p>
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
        <tr>
          <td><p align="center">8</p></td>
          <td><p align="center">INIT</p></td>
          <td><p align="center">W</p></td>
          <td colspan="2">
            <p>Controller Clear.</p>
            <p>Asserting this bit does the following:</p>
            <ol>
              <li>Resets the Base Address Register (BAR) to zero,</li>
              <li>Resets the Column Counter Register (CCTR) to zero,</li>
              <li>Resets the Byte Counter Register (BCTR) to zero,</li>
              <li>Reset the Page Counter Register (PCTR) to zero,</li>
              <li>Clears the <em>Delimiter Hold</em> (CSRA[DHLD]),</li>
              <li>Clears the <em>Interrupt Enable</em> (CSRA[IE])</li>
              <li>Clears the <em>Mode</em> (CSRA[MODE[3:2]])</li>
              <li>Clears the <em>Parity Test</em> (CSRA[PAR])</li>
              <li>Clears the <em>Go Bit</em> (CSRA[GO])</li>
              <li>Sets the <em>Done Status</em> (CSRB[DONE])</li>
              <li>Clears the <em>Test Mode </em>(CSRB[TEST[10:8]])</li>
            </ol>
            <p>Setting this bit does not alter the Checksum Register (LPCKSM), the Character Buffer
              Register (LPCBUF), the Translation RAM, or the Translation RAM Address.</p>
            <p>This bit is always read as zero.</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">7</p></td>
          <td><p align="center">DONE</p></td>
          <td><p align="center">R</p></td>
          <td colspan="2">
            <p>Done</p>
            <p>This bit indicates the status of the DMA controller.</p>
            <p>This bit is set when:</p>
            <ol>
              <li>Byte Counter is incremented to zero, or</li>
              <li>Issuing a <em>Controller Clear </em>(CSRA[INIT] = 1), or</li>
              <li>Issuing an <em>IO Bridge Clear </em>(UBACSR[INI] = 1).</li>
            </ol>
            <p>This bit is cleared when the Byte Counter is written.</p>
            <p>Writes are ignored.</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">6</p></td>
          <td><p align="center">IE</p></td>
          <td><p align="center">R/W</p></td>
          <td colspan="2">
            <p>Interrupt Enable</p>
            <p>These bits are set by writing to this register.</p>
            <p>These bits are cleared by:</p>
            <ol>
              <li>Writing to this register, or</li>
              <li>Issuing a <em>Controller Clear </em>(CSRA[INIT] = 1), or</li>
              <li>Issuing an <em>IO Bridge Clear </em>(UBACSR[INI] = 1).</li>
            </ol>
            <p>When this bit is asserted, the following conditions will cause an interrupt:</p>
            <ol>
              <li>Composite Error (CSRA[ERR] = 1), or</li>
              <li>Page Zero (CSRA[PCZ] = 1), or</li>
              <li>Undefined Characters (CSRA[UNDC] = 1), or</li>
              <li>The DMA completes (CSRA[DONE] = 1).</li>
              <li>DAVFU Ready (CSRA[DVON]) changes state, or</li>
              <li>On-line (CSRA[ONLINE]) changes state.</li>
            </ol>
          </td>
        </tr>
        <tr>
          <td><p align="center">5-4</p></td>
          <td><p align="center">ADDR</p></td>
          <td><p align="center">R/W</p></td>
          <td colspan="2">
            <p>Bus Address Extension [17:16]</p>
            <p>These bits are set by writing to this register.</p>
            <p>These bits are cleared by:</p>
            <ol>
              <li>Writing to this register, or</li>
              <li>Issuing a <em>Controller Clear </em>(CSRA[INIT] = 1), or</li>
              <li>Issuing an <em>IO Bridge Clear </em>(UBACSR[INI] = 1).</li>
            </ol>
          </td>
        </tr>
        <tr>
          <td rowspan="5"><p align="center">3-2</p></td>
          <td rowspan="5"><p align="center">MODE</p></td>
          <td rowspan="5"><p align="center">R/W</p></td>
          <td colspan="2">
            <p>Mode</p>
            <p>These bits are set by writing to this register.</p>
            <p>These bits are cleared by:</p>
            <ol>
              <li>Writing to this register, or</li>
              <li>Issuing a <em>Controller Clear</em> (CSRA[INIT] = 1), or</li>
              <li>Issuing an IO <em>Bridge Clear</em> (UBACSR[INI] = 1).</li>
            </ol>
            <p>The LP20 Modes are:<p>
          </td>
        </tr>
        <tr>
          <td><p align="center">0</p></td>
          <td>
            <p>Print Mode<p>
            <p>This mode allows data to be printed via DMA.</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">1</p></td>
          <td>
            <p>Test Mode</p>
            <p>This mode allows data to be printed via DMA.  Except it is never printed.</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">2</p></td>
          <td>
            <p>Load DAVFU Mode</p>
            <p>This mode allows the DAVFU to be loaded via DMA.</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">3</p></td>
          <td>
            <p>Load RAM Mode</p>
            <p>This mode allows the translation RAM to be loaded via DMA.</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">1</p></td>
          <td><p align="center">PAR</p></td>
          <td><p align="center">R/W</p></td>
          <td colspan="2">
            <p>Parity Test Enable</p>
            <p>When asserted, this bit enables the following parity errors to be reported as errors,
              otherwise they are ignored.</p>
            <ol>
              <li>Translation RAM Parity Errors, and</li>
              <li>Line Printer Parity Errors, and</li>
              <li>Memory Parity Errors.</li>
            </ol>
            <p>This bit is set by writing one to this register.</p>
            <p>This bit is cleared by:</p>
            <ol>
              <li>Writing zero to this register, or</li>
              <li>Issuing a <em>Controller Clear </em>(CSRA[INIT] = 1), or</li>
              <li>Issuing an <em>IO Bridge Clear </em>(UBACSR[INI] = 1).</li>
            </ol>
          </td>
        </tr>
        <tr>
          <td><p align="center">0</p></td>
          <td><p align="center">GO</p></td>
          <td><p align="center">R/W</p></td>
          <td colspan="2">
            <p>Go.</p>
            <p>This bit starts a DMA transfer from KS10 memory to the LP20.</p>
            <p>This bit is set and DMA will start when:</p>
            <ol>
              <li>Writing one to this register, and</li>
              <li>Composite Error (CSRA[ERR]) is not asserted.</li>
            </ol>
            <p>This bit is cleared and DMA will stop when:</p>
            <ol>
              <li>Writing zero to this register, or</li>
              <li>The Byte Counter increments to zero (CSRA[DONE] = 1), or</li>
              <li>The Page Counter decrements to zero (CSRA[PGZ] = 1),or </li>
              <li>An Undefined Character (CSRA[UNDC]).</li>
            </ol>
            <p>If an Composite Error (CSRA[ERR]) condition exists at the time this command is issued:</p>
            <ol>
              <li>the DMA operation will not start, and</li>
              <li>the GO Error indication (CSRB[GOE]) will be indicated.</li>
            </ol>
            <p>Note: CSRA[GO] must be asserted after all of the other bits in CSRA are set to the
              desired state.  Changing the register contents simultaneously with setting the GO bit
              can result in undefined behavior.</p>
          </td>
        </tr>
      </tbody>
    </table>
  </div>
</div>

## Control/Status B Register (CSRB)

The Control/Status B Register provide general printer control and status and is both byte and word addressable.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/lp20/csrb_reg_def.png"></p>
<p align="center">Control/Status Register B (CSRB)</p>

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
          <td colspan="5"><p align="center"><strong>Control/Status B Register (CSRB) - IO Address 775402</strong></p></td>
        </tr>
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
        <td><p align="center">VAL</p></td>
        <td><p align="center">R</p></td>
        <td colspan="2">
          <p>Valid Data</p>
          <p>This bit toggles with each character that is sent to the printer.</p>
          <p>This bit is held clear when DMA is not active (CSRA[GO] = 0).<\p>
          <p>This bit toggles when DMA is active and a character is sent to the printer.</p>
        </td>
      </tr>
      <tr>
        <td><p align="center">14</p></td>
        <td><p align="center">-</p></td>
        <td><p align="center">R</p></td>
        <td colspan="2">
          <p>Reserved</p>
          <p>Writes ignored.</p>
          <p>Always read as 0.<\p>
        </td>
      </tr>
      <tr>
        <td><p align="center">13</p></td>
        <td><p align="center">NRDY</p></td>
        <td><p align="center">R</p></td>
        <td colspan="2">
          <p>Printer Not Ready</p>
          <p>This bit is negated when:</p>
          <ol>
            <li>Power and DC voltage are up, and</li>
            <li>All interlocks are closed, and</li>
            <li>Paper has been loaded, and</li>
            <li>No printer faults are present, and</li>
            <li>The alarm indicator is off.</li>
          </ol>
          <p>This is not implemented.  The printer is always ready and this bit is always read as zero.<\p>
          <p>Writes are ignored.</p>
        </td>
      </tr>
      <tr>
        <td><p align="center">12</p></td>
        <td><p align="center">DPAR</p></td>
        <td><p align="center">R</p></td>
        <td colspan="2">
          <p>LPT Data Parity</p>
          <p>This bit reflects the printer data parity as sent to the printer.  The printer expects odd parity;
             therefore, if the data has an even number of bits set to ‘1’, the parity (reflected in the CSRB[DPAR] bit) will be ‘1’</p>
          <p>The parity is inverted in LPT Parity Test Mode (CSRB[TEST] == 5).  This is used to test the parity.<\p>
          <p>Writes ignored.</p>
        </td>
      </tr>
      <tr>
        <td><p align="center">11</p></td>
        <td><p align="center">OVFU</p></td>
        <td><p align="center">R</p></td>
        <td colspan="2">
          <p>Optical Vertical Format Unit</p>
          <p>This OVFU bit is asserted when an Optical Vertical Format Unit is installed.</p>
          <p>This bit reflects the LPCCR[OVFU] configuration parameter of the LP20 Console Control Register (LPCCR).<\p>
        </td>
      </tr>
      <tr>
        <td rowspan="9"><p align="center">10-8</p></td>
        <td rowspan="9"><p align="center">TEST</p></td>
        <td rowspan="9"><p align="center">R/W</p></td>
        <td colspan="2">
          <p align="left">Test Mode</p>
          <p align="left">When the LP20 is configured to be in Test Mode (CSRA[MODE] == 1), these bits control which test is to be performed.</p>
        </td>
      </tr>
      <tr>
        <td> <p align="center">0</p></td>
        <td> <p align="left">Normal operation</p></td>
      </tr>
      <tr>
        <td> <p align="center">1</p></td>
        <td> <p align="left">DEM Time Test</p></td>
      </tr>
      <tr>
        <td> <p align="center">2</p></td>
        <td> <p align="left">MSYN Time Test</p></td>
      </tr>
      <tr>
        <td> <p align="center">3</p></td>
        <td> <p align="left">RAM Parity Test</p></td>
      </tr>
      <tr>
        <td> <p align="center">4</p></td>
        <td> <p align="left">Memory Parity Test</p></td>
      </tr>
      <tr>
        <td> <p align="center">5</p></td>
        <td> <p align="left">LPT Parity Test</p></td>
      </tr>
      <tr>
        <td> <p align="center">6</p></td>
        <td> <p align="left">Page Counter Test</p></td>
      </tr>
      <tr>
        <td> <p align="center">7</p></td>
        <td>
           <p align="left">Not used</p>
           <p align="left">Does nothing</p>
        </td>
      </tr>
      <tr>
        <td><p align="center">7</p></td>
        <td><p align="center">OFFLINE</p></td>
        <td><p align="center">R</p></td>
        <td colspan="2">
          <p>Offline</p>
          <p>This bit reflects the negation of the Online status (CSRA[ONLINE]). Refer there for a description of this bit.</p>
        </td>
      </tr>
      <tr>
        <td><p align="center">6</p></td>
        <td><p align="center">VFUE</p></td>
        <td><p align="center">R</p></td>
        <td colspan="2">
          <p>DAVFU Error</p>
          <p>This is the negation of the Direct Access Vertical Format Unit (DAVFU) Ready (CSRA[VFURDY]).</p>
          <p>Refer there for a description of this bit.</p>
        </td>
      </tr>
      <tr>
        <td><p align="center">5</p></td>
        <td><p align="center">LPE</p></td>
        <td><p align="center">R</p></td>
        <td colspan="2">
          <p>Line Printer Parity Error</p>
          <p>This bit would normally indicate parity error when transferring data to the line printer.
             Line printer parity is not implemented in the KS10 FPGA however this is implemented as required to pass the diagnostic tests.</p>
          <p>This bit is set when:</p>
          <ol>
            <li>The controller is in LPT Parity Test Mode (CSRB[TEST] = 5), and</li>
            <li>DMA Data is written to the printer, and</li>
            <li>Parity Test is enabled (CSRA[PAR] = 1)</li>
          </ol>
          <p>This bit is cleared when:</p>
          <ol>
            <li>Parity Test is disabled (CSRA[PAR] = 0) or</li>
            <li>The controller is no longer in LPT Parity Test Mode (CSRB[TEST]  !=5 ) and DMA Data is written to the printer</li>
          </ol>
          <p>Writes are ignored.</p>
          <p>Issuing an <em>IO Bridge Clear</em> (UBACSR[INI] = 1), <em>Controller Clear</em> (CSRA[INIT] = 1),
             or <em>Error Clear</em> (CSRA[ECLR] = 1) does not clear LPE.</p>
        </td>
      </tr>
      <tr>
        <td><p align="center">4</p></td>
        <td><p align="center">MPE</p></td>
        <td><p align="center">R</p></td>
        <td colspan="2">
          <p>Memory Parity Error</p>
          <p>This bit would normally indicate a memory parity error during a DMA operation.
             Memory parity is not implemented in the KS10 FPGA but this is implemented as required to pass the diagnostic tests.</p>
          <p>This bit is set when:</p>
          <ol>
            <li>Parity Tests are enabled (CSRA[PAR] = 1), and</li>
            <li>The Mode is set to Load RAM Mode (CSRA[MODE] = 3), and</li>
            <li>The Selected Test is Memory Parity Test (CSRB[TEST] = 4), and</li>
            <li>A DMA cycle is issued (CSRA[GO] = 1) which accesses memory.</li>
          </ol>
          <p>This bit is cleared when:</p>
          <ol>
            <li>Issuing an <em>IO Bridge Clear</em> (UBACSR[INI] = 1), or</li>
            <li>Issuing a <em>Controller Clear</em> (CSRA[INIT] = 1), or</li>
            <li>Issuing an <em>Error Clear</em> (CSRA[ECLR] = 1).</li>
          </ol>
        </td>
      </tr>
      <tr>
        <td><p align="center">3</p></td>
        <td><p align="center">RPE</p></td>
        <td><p align="center">R</p></td>
        <td colspan="2">
          <p>RAM Parity Error</p>
          <p>This bit indicates a parity failure of the Translation RAM.</p>
          <p>The parity stored in the Translation RAM is inverted by setting the Test Mode to RAM Parity (CSRB[TEST] = 3).
            Similarly, the parity read from the Translation RAM is inverted by setting the Test Mode to RAM Parity (CSRB[TEST] = 3).
            Errors only occur when the data is written and read with a different state of the RAM Parity Test Mode.</p>
          <p>This bit is set by:</p>
          <ol>
            <li>Parity Test are enabled (CSRA[PAR] = 1) , and</li>
            <li>Not in Load DAVFU Mode (CSRA[MODE]  != 2), and</li>
            <li>Enabling Parity Test (CSRA[PAR] = 1) , and</li>
            <li>Reading RAM data which was stored with inverted parity. This occurs when
                the data is written with the RAM Test mode in one state and is read with
                the RAM Test mode in the other state.</li>
          </ol>
          <p>This bit is cleared by:</p>
          <ol>
            <li>Issuing an <em>IO Bridge Clear</em> (UBACSR[INI] = 1), or</li>
            <li>Issuing a <em>Controller Clear</em> (CSRA[INIT] = 1), or</li>
            <li>Issuing an <em>Error Clear</em> (CSRA[ECLR] = 1).</li>
          </ol>
          <p>Writes are ignored.</p>
        </td>
      </tr>
      <tr>
        <td><p align="center">2</p></td>
        <td><p align="center">MSYN</p></td>
        <td><p align="center">R</p></td>
        <td colspan="2">
          <p>IO Bus Time-out Error</p>
          <p>This bit is set if the LP20 issues a bus request that is not acknowledged.</p>
          <p>This bit is set by:</p>
          <ol>
            <li>Enabling Parity Test (CSRA[PAR] = 1) , and</li>
            <li>Enabling Test Mode (CSRA[MODE] = 2), and</li>
            <li>Setting the Test to MSYN Time Test (CSRB[TEST] = 2), and</li>
            <li>Issuing a DMA operation (CSRA[GO] = 1)</li>
          </ol>
          <p>This bit is cleared by:</p>
          <ol>
            <li>Issuing an <em>IO Bridge Clear</em> (UBACSR[INI] = 1), or</li>
            <li>Issuing a <em>Controller Clear</em> (CSRA[INIT] = 1), or</li>
            <li>Issuing an <em>Error Clear</em> (CSRA[ECLR] = 1).</li>
          </ol>
          <p>Writes are ignored.</p>
        </td>
      </tr>
      <tr>
        <td><p align="center">1</p></td>
        <td><p align="center">DTE</p></td>
        <td><p align="center">R</p></td>
        <td colspan="2">
          <p>Demand Timeout Error</p>
          <p>This bit would normally indicate a handshaking timeout issue between the LP20 and the printer.
             This interface is not implemented in the KS10 FPGA.</p>
          <p>This bit is set by:</p>
          <ol>
            <li>Enabling Test Mode (CSRA[MODE] = 2), and</li>
            <li>Setting the Test to Demand Time Test (CSRB[TEST] = 1)</li>
          </ol>
          <p>This bit is cleared by:</p>
          <ol>
            <li>Issuing an <em>IO Bridge Clear</em> (UBACSR[INI] = 1), or</li>
            <li>Issuing a <em>Controller Clear</em> (CSRA[INIT] = 1), or</li>
            <li>Issuing an <em>Error Clear</em> (CSRA[ECLR] = 1).</li>
          </ol>
          <p>Writes are ignored.</p>
        </td>
      </tr>
      <tr>
        <td rowspan="2"><p align="center">0</p></td>
        <td rowspan="2"><p align="center">GOE</p></td>
        <td><p align="center">R</p></td>
        <td colspan="2">
          <p>GO Error</p>
          <p>This bit is set when an Composite Error (CSRA[ERR]) is present and a GO Command (CSRA[GO]) is issued.</p>
          <p>This bit is cleared by:</p>
          <ol>
            <li>Issuing an <em>IO Bridge Clear</em> (UBACSR[INI] = 1), or</li>
            <li>Issuing a <em>Controller Clear</em> (CSRA[INIT] = 1), or</li>
            <li>Issuing an <em>Error Clear</em> (CSRA[ECLR] = 1).</li>
          </ol>
          <p>The Go Error Indication is read-only.</p>
        </td>
      </tr>
      <tr>
        <td><p align="center">W</p></td>
        <td colspan="2">
          <p>Page Decrement</p>
          <p>This is unrelated to the Go Error status described above: when the LP20 is in Page Counter
             Test Mode ((CSRA[MODE] = 1) and (CSRB[TEST] = 6)), asserting this bit will decrement the
             Page Counter in the Page Count Register.</p>
          <p>This magic test mode is write-only.</p>
        </td>
      </tr>
    </tbody>
    </table>
  </div>
</div>

## Bus Address Register (BAR)

The Bus Address Register provides the virtual address of the DMA data.  This virtual
address is translated to a physical address by the IO Bus Bridge (UBA).

The Bus Address Register is word addressable only.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/lp20/bar_reg_def.png"></p>
<p align="center">Bus Address Register (BAR)</p>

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
          <p><strong>Bus Address Register (BAR) &ndash; IO Address 775404</strong></p>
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
        <td><p align="center">15:0</p></td>
        <td><p align="center">ADDR</p></td>
        <td><p align="center">R/W</p></td>
        <td colspan="2">
          <p>Bus Address</p>
          <p>This register is modified by a program write.</p>
          <p>This register is incremented in DMA mode after DMA transaction.<\p>
          <p>This register is cleared by:</p>
          <ol>
            <li>Issuing a <em>Controller Clear </em>(CSRA[INIT] = 1), or</li>
            <li>Issuing an <em>IO </em>Bridge<em> Clear </em>(UBACSR[INI] = 1).</li>
          </ol>
        </td>
      </tr>
    </tbody>
    </table>
  </div>
</div>

## Byte Count Register (BCTR)

The Byte Count Register controls the length of a DMA operation.  The twos-complement of the
number of bytes to load is written into the BCTR.  Each DMA cycle increments the BCTR.  When
the BCTR increments to zero, the DMA operation is complete.

The Byte Count Register is word addressable only.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/lp20/bctr_reg_def.png"></p>
<p align="center">Byte Count Register (BCTR)</p>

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
          <p><strong>Byte Count Register (BCTR) &ndash; IO Address 775406</strong></p>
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
        <td><p align="center">15:12</p></td>
        <td><p align="center">-</p></td>
        <td><p align="center">R</p></td>
        <td><p>Reserved</p></td>
      </tr>
      <tr>
        <td><p align="center">11:0</p></td>
        <td><p align="center">COUNT</p></td>
        <td><p align="center">R/W</p></td>
        <td><p>Byte Counter</p></td>
      </tr>
    </tbody>
    </table>
  </div>
</div>

## Page Count Register (PCTR)

The Page Count is loaded with a prescribed number of pages – presumably the number of pages in a box of fan-fold paper.  As each page is printed, the PCTR is decremented.  When the PCTR is decremented to zero, the Page Count Zero (CSRA[PCZ]) bit is asserted and an interrupt is generated.  Again, presumably to wake up the operator and change the paper.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/lp20/pctr_reg_def.png"></p>
<p align="center">Page Count Register (PCTR)</p>

The Page Count Register is word addressable only.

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
          <p><strong>Page Count Register (PCTR) &ndash; IO Address 775410</strong></p>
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
        <td><p align="center">15:12</p></td>
        <td><p align="center">-</p></td>
        <td><p align="center">R</p></td>
        <td><p>Reserved</p></td>
      </tr>
      <tr>
        <td><p align="center">11:0</p></td>
        <td><p align="center">COUNT</p></td>
        <td><p align="center">R/W</p></td>
        <td><p>Page Counter</p></td>
      </tr>
    </tbody>
    </table>
  </div>
</div>

## RAM Data Register (RAMD)

Data characters for the Translation RAM are written to the RAM Data Register.

The RAM Data Register is word addressable only.

The RAM Address Register is modified under the following conditions:
<ol>
  <li>Cleared by issuing a Go Command (CSRA[GO] = 1) in Load RAM Mode (CSRA[MODE] = 3)</li>
  <li>Cleared by issuing a Controller Clear (CSRA[INIT] = 1), or</li>
  <li>Cleared by issuing an IO Bridge Clear (UBACSR[INI] = 1), or</li>
  <li>Modified by a write to the CBUF register, or</li>
  <li>Modified by a DMA write in Print Mode (CSRA[MODE] = 0), or</li>
  <li>Modified by a DMA write in Test Mode (CSRA[MODE] = 1), or</li>
  <li>Incremented in Load RAM Mode (CSRA[MODE] = 3) after each DMA transaction.</li>
</ol>

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/lp20/ramd_reg_def.png"></p>
<p align="center">RAM Data Register (RAMD)</p>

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
          <p><strong>RAM Data Register (RAMD) &ndash; IO Address 775412</strong></p>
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
        <td><p align="center">15:13</p></td>
        <td><p align="center">-</p></td>
        <td><p align="center">R</p></td>
        <td><p>Reserved</p></td>
      </tr>
      <tr>
        <td><p align="center">12</p></td>
        <td><p align="center">RAP</p></td>
        <td><p align="center">R/W</p></td>
        <td><p>RAM Parity</p></td>
      </tr>
      <tr>
        <td><p align="center">11</p></td>
        <td><p align="center">INT</p></td>
        <td><p align="center">R/W</p></td>
        <td>
           <p>Interrupt Bit</p>
           <p>When asserted, causes the controller to generate an interrupt to the
             processor instead of generating a data strobe to the line printer.</p>
        </td>
      </tr>
      <tr>
        <td><p align="center">10</p></td>
        <td><p align="center">DEL</p></td>
        <td><p align="center">R/W</p></td>
        <td>
          <p>Delimiter Bit</p>
          <p>When asserted causes the current and next printer data characters to be taken
            from the Translation RAM (RAMD) instead of the character buffer (CBUF).</p>
         </td>
      </tr>
      <tr>
        <td><p align="center">9</p></td>
        <td><p align="center">TRAN</p></td>
        <td><p align="center">R/W</p></td>
        <td>
          <p>Translate Bit</p>
          <p>When asserted causes the character in RAM be sent to the printer otherwise
            the character in the character buffer is sent to the printer. </p>
        </td>
      </tr>
      <tr>
        <td><p align="center">8</p></td>
        <td><p align="center">PI</p></td>
        <td><p align="center">R/W</p></td>
        <td>
          <p>Paper Instruction Bit</p>
          <p>When asserted causes the printer to interpret the character as a carriage
            control character rather than data to be printed.</p>
        </td>
      </tr>
      <tr>
        <td><p align="center">7:0</p></td>
        <td><p align="center">DATA</p></td>
        <td><p align="center">R/W</p></td>
        <td>
          <p>RAM Data</p>
          <p>The RAM Data Register is written under the following conditions:</p>
          <ol>
            <li>Program write to the RAMD register, or</li>
            <li>DMA read in Load RAM Mode (CSRA[MODE] = 3)</li>
          </ol>
        </td>
      </tr>
    </tbody>
    </table>
  </div>
</div>

## Column Counter Register (CCTR) / Character Buffer Register (CBUF)

The column counter is normally used by the DEC LP20 to implement tab characters.
When a tab character is found, the LP20 replaces the tab character with a sequence
of 1 to 8 spaces.  Similarly, the LP20 also causes the printer to wrap text to
the next line after column 132.

The Column Counter Register and Character Buffer Register are byte addressable.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/lp20/cctr_cbuf_reg_def.png"></p>
<p align="center">Column Counter Register (CCTR) / Character Buffer Register (CBUF)</p>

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
          <p><strong>CCTR and CBUF Register</strong></p>
          <p><strong>Column Counter Register (CCTR) – IO Address 775414</strong></p>
          <p><strong>Character Buffer Register (CBUF) – IO Address 775415</strong></p>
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
        <td><p align="center">CCTR</p></td>
        <td><p align="center">R/W</p></td>
        <td>
          <p>Column Counter</p>
          <p>This register is altered when loading Translation RAM via DMA.<p>
        </td>
      </tr>
      <tr>
        <td><p align="center">7:0</p></td>
        <td><p align="center">CBUF</p></td>
        <td><p align="center">R/W</p></td>
        <td>
          <p>Character Buffer</p>
          <p>This register is modified by a program write.</p>
          <p>This register is modified by DMA as follows:</p>
          <ol>
            <li>DMA write in Print Mode (CSRA[MODE] = 0), or</li>
            <li>DMA write in Test Mode (CSRA[MODE] = 1), or</li>
            <li>DMA write in Load DVFU Mode (CSRA[MODE] = 2).</li>
          </ol>
          <p>This register is cleared by:</p>
          <ol>
            <li>Issuing a <em>Controller Clear </em>(CSRA[INIT] = 1), or</li>
            <li>Issuing an <em>IO </em>Bridge<em> Clear </em>(UBACSR[INI] = 1).</li>
          </ol>
        </td>
      </tr>
    </tbody>
    </table>
  </div>
</div>

## Checksum Register (CKSM) / Printer Data Register (PDAT)

The Checksum Register is used to verify the integrity of DMA transfers.  The Checksum Register
is set to zero when the DMA operation starts and the register accumulates the data bytes
during the DMA operation. When the DMA operation has completed, the checksum is reported in this register.

The Checksum Register and Printer Data Register are byte addressable.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/lp20/cksm_pdat_reg_def.png"></p>
<p align="center">Printer Data Register (PDAT) / Checksum Register (CKSM)</p>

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
          <p><strong>PDAT and CKSM Register</strong></p>
          <p><strong>Printer Data Register (PDAT) – IO Address 775416</strong></p>
          <p><strong>Checksum Register (CKSM) – IO Address 775417</strong></p>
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
        <td><p align="center">CKSM</p></td>
        <td><p align="center">R</p></td>
        <td><p>Checksum</p></td>
      </tr>
      <tr>
        <td><p align="center">7:0</p></td>
        <td><p align="center">PDAT</p></td>
        <td><p align="center">R</p></td>
        <td><p>Printer Data</p></td>
      </tr>
    </tbody>
    </table>
  </div>
</div>

# LP20 Interrupts

# LP20 Modes

The LP20 has four major modes: Print Mode, Test Mode, Load DAVFU Mode, and Load RAM Mode.
These modes are described in the following sections.

## Print Mode

The Print Mode is the normal mode of operation.

## Test Mode

In Test Mode, the print characters are not printed and the printer handshake lines are
looped back to the LP20.  This mode behaves as-if the printer output was routed to the
bit-bucket – even if a printer is not present.  Optionally other hardware tests are
enabled for hardware testing.

These optional tests are described in the following sections.

### Normal Test Mode

In Normal Test Mode, no additional test modes are enabled.  As stated above, nothing
is output to the printer.

### Demand Timeout Test Mode

The Demand Timeout Test Mode disables the handshake acknowledge from the printer.
This causes the printer interface to timeout and assert a Demand Timeout Error (CSRB[DTE]).

In the KS10 FPGA, the Demand Timeout Error is asserted while the unit is in Demand Timeout Test Mode.

### SSYN Timeout Test Mode

The SSYN Timeout Test Mode disables the DMA acknowledge from the memory subsystem.
This will cause the DMA controller to timeout and assert a IO Bus Time-out Error (CSRB[MSYN]).

### RAM Parity Test Mode

In RAM Parity Test Mode, the parity written to the RAM and the parity read from RAM are inverted.

A RAM parity error will occur if the RAM is written with the RAM Parity Test Mode in one
state and the RAM is read with the RAM Parity Test Mode in other state.

### Memory Parity Test Mode

Memory parity is not implemented.  In Memory Parity Test Mode, every DMA access of memory
will generate a Memory Parity Error (CSRB[MPE]).

### Line Printer Parity Test Mode

Line printer parity is not implemented.   In Line Printer Parity Test Mode, every printed
character will generate a Line Printer Parity Error (CSRB[LPE]).

### Page Counter Test Mode

The Page Counter Test Mode allows the Page Counter hardware to be tested and is enabled
by setting the controller into Test Mode (set CSRA[MODE[2:0]] = 2) and selecting the
Page Counter Test Mode (CSRB[TEST[2:0]]) = 6).

In this mode, Page Counter is incremented every time a ‘1’ written to the Go Error bit in
the CSRB (CRSB[GOE] = 1).

## Load DAVFU Mode

The Load DAVFU Mode allows the DAVFU to be updated via DMA.

## Load Translation RAM Mode

The Load RAM Mode allows the Translation RAM to be updated via DMA.

# DSLPA Transcript

A transcript of the Line Printer Diagnostic Tests is included below:

<pre>
SMMON CMD - DSLPA

DECSYSTEM 2020 LINE PRINTER DIAGNOSTIC [DSLPA]
VERSION 0.7, SV=0.3, CPU#=4097, MCV=130, MCO=470, HO=0, KASW=003740 000000

TTY SWITCH CONTROL ? - 0,S OR Y <CR> - Y

LH SWITCHES <# OR ?> - 0
RH SWITCHES <# OR ?> - 40
SWITCHES = 000000 000040

IS THIS AN LP05, LP14 OR LP26 LINE PRINTER ? Y OR N <CR> - Y

DOES THIS LPT HAVE A DAVFU ? Y OR N <CR> - Y

TYPE ? TO GET FORMAT ON TERMINAL,
TYPE # TO GET FORMAT PRINTED ON THE LPT
COMMANDS: XX OR XX-YY OR A OR D

*A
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
LPT IS NOW ON LINE!
LPT WENT OFF LINE CORRECTLY - PLEASE RESET.
LPT IS NOW ON LINE!
CHANNEL NUMBER: (1-12, CR=ALL CHANNELS)
TESTING CHANNEL NUMBER 1
LPT WENT OFF LINE CORRECTLY - PLEASE RESET.
LPT IS NOW ON LINE!
TESTING CHANNEL NUMBER 2
LPT WENT OFF LINE CORRECTLY - PLEASE RESET.
LPT IS NOW ON LINE!
TESTING CHANNEL NUMBER 3
LPT WENT OFF LINE CORRECTLY - PLEASE RESET.
LPT IS NOW ON LINE!
TESTING CHANNEL NUMBER 4
LPT WENT OFF LINE CORRECTLY - PLEASE RESET.
LPT IS NOW ON LINE!
TESTING CHANNEL NUMBER 5
LPT WENT OFF LINE CORRECTLY - PLEASE RESET.
LPT IS NOW ON LINE!
TESTING CHANNEL NUMBER 6
LPT WENT OFF LINE CORRECTLY - PLEASE RESET.
LPT IS NOW ON LINE!
TESTING CHANNEL NUMBER 7
LPT WENT OFF LINE CORRECTLY - PLEASE RESET.
LPT IS NOW ON LINE!
TESTING CHANNEL NUMBER 8
LPT WENT OFF LINE CORRECTLY - PLEASE RESET.
LPT IS NOW ON LINE!
TESTING CHANNEL NUMBER 9
LPT WENT OFF LINE CORRECTLY - PLEASE RESET.
LPT IS NOW ON LINE!
TESTING CHANNEL NUMBER 10
LPT WENT OFF LINE CORRECTLY - PLEASE RESET.
LPT IS NOW ON LINE!
TESTING CHANNEL NUMBER 11
LPT WENT OFF LINE CORRECTLY - PLEASE RESET.
LPT IS NOW ON LINE!
TESTING CHANNEL NUMBER 12
LPT WENT OFF LINE CORRECTLY - PLEASE RESET.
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

*L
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

# FPGA Status

The LP20 Printer Controller and the LP26 printer emulation is stable with no known deficiencies.
While the KS10 system supported printers other than the LP26, only the LP26 printer emulation is
provided.  The DSLPA diagnostics has provisions for testing an LP07 printer which will fail as
expected because the LP07 and LP26 behave differently in some cases.

<pre>
                           DIAGNOSTIC                              Result
------------------------------------------------------------------ ------
DSLPA DECSYSTEM 2020 LINE PRINTER DIAGNOSTIC [DSLPA]               Pass 

</pre>
