<!--
Copyright 2023 Rob Doyle
SPDX-License-Identifier: GPL-2.0
-->

The Unibus Adapter Exerciser (UBE) is a device that is used to test the KS10
Unibus Adapter. As such, the UBE has been implemented as required to test the
functionality of the UBA.

There is virtually no engineering information available for the UBE available.
The information provided here is reverse engineered from the DSUBA software
and documentation.

There are 12 known UBE devices. The UBE device is fully parameterized and can
be configured as any of the UBE devices. The current firmware implements the
first 4 UBE devices attached to UBA4. The DSUBA diagnostic searches for the
UBE devices from the lowest IO address to the highest IO address and calls
the first device to UBA1, calls the next device to UBA2. Therefore the IO
assignments in the table below do not necessarily match the names that UBE
inventory performs.

<table border="1" align="center">
  <thead>
    <col width="200">
    <col width="200">
    <col width="200">
    <col width="200">
    <tr>
      <td colspan="4"><p align="center"><strong>Unibus Adapter Exerciser Configuration</strong></p></td>
    </tr>
    <tr>
      <td><p align="center"><strong>Device</strong></p></td>
      <td><p align="center"><strong>Interrupt<br>(BR)</strong></p></td>
      <td><p align="center"><strong>Interrupt<br>Vector</strong></p></td>
      <td><p align="center"><strong>Base<br>Address</strong></p></td>
    </tr>
  </thead>
  <tr>
    <td><p align="center">UBE #1</p></td>
    <td><p align="center">Programmable</p></td>
    <td><p align="center">000510</p></td>
    <td><p align="center">770000</p></td>
  </tr>
  <tr>
    <td><p align="center">UBE #2</p></td>
    <td><p align="center">Programmable</p></td>
    <td><p align="center">000520</p></td>
    <td><p align="center">770020</p></td>
  </tr>
  <tr>
    <td><p align="center">UBE #3</p></td>
    <td><p align="center">Programmable</p></td>
    <td><p align="center">000530</p></td>
    <td><p align="center">770040</p></td>
  </tr>
  <tr>
    <td><p align="center">UBE #4</p></td>
    <td><p align="center">Programmable</p></td>
    <td><p align="center">000540</p></td>
    <td><p align="center">770060</p></td>
  </tr>
  <tr>
    <td><p align="center">UBE #5</p></td>
    <td><p align="center">Programmable</p></td>
    <td><p align="center">000550</p></td>
    <td><p align="center">770100</p></td>
  </tr>
  <tr>
    <td><p align="center">UBE #6</p></td>
    <td><p align="center">Programmable</p></td>
    <td><p align="center">000560</p></td>
    <td><p align="center">770120</p></td>
  </tr>
  <tr>
    <td><p align="center">UBE #7</p></td>
    <td><p align="center">Programmable</p></td>
    <td><p align="center">000570</p></td>
    <td><p align="center">770140</p></td>
  </tr>
  <tr>
    <td><p align="center">UBE #8</p></td>
    <td><p align="center">Programmable</p></td>
    <td><p align="center">000600</p></td>
    <td><p align="center">770160</p></td>
  </tr>
  <tr>
    <td><p align="center">UBE #9</p></td>
    <td><p align="center">Programmable</p></td>
    <td><p align="center">000610</p></td>
    <td><p align="center">770200</p></td>
  </tr>
  <tr>
    <td><p align="center">UBE #10</p></td>
    <td><p align="center">Programmable</p></td>
    <td><p align="center">000620</p></td>
    <td><p align="center">770220</p></td>
  </tr>
  <tr>
    <td><p align="center">UBE #11</p></td>
    <td><p align="center">Programmable</p></td>
    <td><p align="center">000630</p></td>
    <td><p align="center">770240</p></td>
  </tr>
  <tr>
    <td><p align="center">UBE #12</p></td>
    <td><p align="center">Programmable</p></td>
    <td><p align="center">000640</p></td>
    <td><p align="center">770260</p></td>
  </tr>
</table>

# UBE Interface Registers

These registers are visible to the KS10 processor

A summary of UBE interface registers is summarized below:

<table border="1" align="center">
  <thead>
    <col width="200">
    <col width="100">
    <col width="100">
    <col width="350">
    <tr>
      <td colspan="5"><p align="center"><strong>UBE Register Summary</strong></p></td>
    </tr>
    <tr>
      <td><p align="center"><strong>IO Addr</strong></p></td>
      <td><p align="center"><strong>Register<br>Name</strong></p></td>
      <td><p align="center"><strong>Access</strong></p></td>
      <td><p align="center"><strong>Register Description</strong></p></td>
    </tr>
  </thead>
  <tr>
    <td><p align="center">Base + 0</p></td>
    <td>
      <p align="center">
        <a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Unibus-Adapter-Exerciser#ube-data-buffer-register-ubedb">UBEDB</a><br>
        <a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Unibus-Adapter-Exerciser#ube-data-buffer-register-ubedb">UBEDB1</a>
      </p>
    </td>
    <td><p align="center">Byte (R/W)</p></td>
    <td><p>UBE Data Buffer Register</p></td>
  </tr>
  <tr>
    <td><p align="center">Base + 2</p></td>
    <td>
      <p align="center">
        <a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Unibus-Adapter-Exerciser#ube-cycle-count-register-ubecc">UBECC</a><br>
        <a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Unibus-Adapter-Exerciser#ube-cycle-count-register-ubecc">UBECC1</a>
      </p>
    </td>
    <td><p align="center">Byte (R/W)</p></td>
    <td><p>UBE Cycle Count Register</p></td>
  </tr>
  <tr>
    <td><p align="center">Base + 4</p></td>
    <td>
      <p align="center">
        <a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Unibus-Adapter-Exerciser#ube-buffer-address-register-ubeba">UBEBA</a><br>
        <a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Unibus-Adapter-Exerciser#ube-buffer-address-register-ubeba">UBEBA1</a>
      </p>
    </td>
    <td><p align="center">Byte (R/W)</p></td>
    <td><p>UBE Buffer Address Register</p></td>
  </tr>
  <tr>
    <td><p align="center">Base + 6</p></td>
    <td>
      <p align="center">
        <a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Unibus-Adapter-Exerciser#ube-controlstatus-register-1-ubecsr1">UBECSR1</a><br>
        <a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Unibus-Adapter-Exerciser#ube-controlstatus-register-1-ubecsr1">UBEC1A</a>
      </p>
    </td>
    <td><p align="center">Byte (R/W)</p></td>
    <td><p>UBE Control/Status Register #1</p></td>
  </tr>
  <tr>
    <td><p align="center">Base + o10</p></td>
    <td>
      <p align="center">
        <a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Unibus-Adapter-Exerciser#ube-clear-error-register-ubeclr">UBECLR</a>
      </p>
    </td>
    <td><p align="center">Byte (R/W)</p></td>
    <td><p>UBE Clear Error Register</p></td>
  </tr>
  <tr>
    <td><p align="center">Base + o16</p></td>
    <td>
      <p align="center">
        <a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Unibus-Adapter-Exerciser#ube-controlstatus-register-2-ubecsr2">UBECSR2</a>
        <a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Unibus-Adapter-Exerciser#ube-controlstatus-register-2-ubecsr2">UBEC1B</a>
      </p>
    </td>
    <td><p align="center">Byte (R/W)</td>
    <td><p>UBE Control/Status Register #2</p></td>
  </tr>
  <tr>
    <td><p align="center">770014</p></td>
    <td>
      <p align="center">
        <a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Unibus-Adapter-Exerciser#ube-simultaneous-go-register-simgo">SIMGO</a>
      </p>
    </td>
    <td><p align="center">Byte (R/W)</p></td>
    <td><p>Simultaneous GO Register</p></td>
  </tr>
</table>

## UBE Data Buffer Register (UBEDB)

The DB register is a data source or data sink for UBE NPR transfers.

This register may be accessed as a byte or a word.

<table border="1" align="center">
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="450">
    <tr>
      <td colspan="4"><p align="center"><strong>UBE Data Buffer Register (UBEDB) – IO Offset 0</strong></p></td>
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
      <td><p align="center">DB</p></td>
      <td><p align="center">R/W</p></td>
      <td>
        <p>Data Buffer</p>
        <p>This register is modified by writing to this register.</p>
        <p>The DB register is cleared by issuing an
          <em>IO Bridge Clear</em> (UBACSR[INI] = '1').
        </p>
      </td>
    </tr>
  </tbody>
</table>

## UBE Cycle Count Register (UBECC)

The Cycle Count register is loaded with the two's complement of the number of
NPR transfers to perform.

The Cycle Count register is incremented by one each time an 16-bit or 18-bit
word NPR occurs. The Cycle register is incremented by two every time a 36-bit
(Fast Transfer Mode) NPR operation occurs.

When the Cycle Count register is incremented to zero, the NPR operation is
complete.

This register may be accessed as a byte or a word.

<table border="1" align="center">
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="450">
    <tr>
      <td colspan="4"><p align="center"><strong>UBE Data Buffer Register (UBEDB) – IO Offset 2</strong></p></td>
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
      <td><p align="center">CC</p></td>
      <td><p align="center">R/W</p></td>
      <td>
        <p>Cycle Count</p>
        <p>The Cycle Count register is modified by writing to this register
          and is incremented by one each time an 16-bit or 18-bit word NPR
          occurs. The Cycle register is also incremented by two every time
          a 36-bit (Fast Transfer Mode) NPR operation occurs.
        </p>
        <p>The Cycle Count register is cleared by issuing an
          <em>IO Bridge Clear</em> (UBACSR[INI] = '1').
        </p>
      </td>
    </tr>
  </tbody>
</table>

## UBE Buffer Address Register (UBEBA)

The program loads the starting address (virtual address) of source memory
(for writes) or the destination memory (for reads).

Each time a 16-bit or 18-bit word is transferred, the address is incremented
by two. Each time a 36-bit word is transferred in Fast Transfer Mode (FTM),
the address is incremented by four. In Fast Transfer Mode, the 2 LSBs must
be zero, or the UBA will generate an IO Page Fault as described in the
section that details
<a href="https://github.com/KS10FPGA/KS10FPGA/wiki/IO-Bus-Bridge#page-failure">IO Bridge Page Failures</a>.

This register may be accessed as a byte or a word.

<table border="1" align="center">
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="450">
    <tr>
      <td colspan="4"><p align="center"><strong>UBE Buffer Address Register (UBEBA) – IO Offset 4</strong></p></td>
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
      <td><p align="center">BA</p></td>
      <td><p align="center">R/W</p></td>
      <td>
        <p>Buffer Address</p>
        <p>The Buffer Address register is modified by writing to this
          register and incremented by two each time a 16-bit or 18-bit
          word is transferred. The Buffer Address register is also
          incremented by four each time a 36-bit word is transferred
          in Fast Transfer Mode (FTM).
        </p>
        <p>The BA register is cleared by issuing an
          <em>IO Bridge Clear</em> (UBACSR[INI] = '1').
        </p>
      </td>
    </tr>
  </tbody>
</table>

## UBE Control/Status Register #1 (UBECSR1)

The UBE Control/Status Register #1 is the primary register that is used to
control the operation of the UBE.

This register may be accessed as a byte or a word.

<table border="1" align="center">
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="450">
    <tr>
      <td colspan="4"><p align="center"><strong>UBE Control/Status Register #1 (UBECSR1) – IO Offset 6</strong></p></td>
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
      <td><p align="center">ERR</p></td>
      <td><p align="center">R</p></td>
      <td>
        <p>Error</p>
        <p>The purpose of this bit is unknown.</p>
      </td>
    </tr>
    <tr>
      <td><p align="center">14</p></td>
      <td><p align="center">UNK5</p></td>
      <td><p align="center">R/W</p></td>
      <td>
        <p>Unknown</p>
        <p>The purpose of this bit is unknown.</p>
        <p>The UNK5 register is asserted by writing a '1' to UNK5.</p>
        <p>The UNK5 register is negated by:
          <ol>
            <li>Writing a '0' to UNK5, or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1').</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr>
      <td><p align="center">13</p></td>
      <td><p align="center">UNK4</p></td>
      <td><p align="center">R/W</p></td>
      <td>
        <p>Unknown</p>
        <p>The purpose of this bit is unknown.</p>
        <p>The UNK4 register is asserted by writing a '1' to UNK4.</p>
        <p>The UNK4 register is negated by:
          <ol>
            <li>Writing a '0' to UNK4, or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1').</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr>
      <td><p align="center">12</p></td>
      <td><p align="center">UNK3</p></td>
      <td><p align="center">R/W</p></td>
      <td>
        <p>Unknown</p>
        <p>The purpose of this bit is unknown.</p>
        <p>The UNK3 register is asserted by writing a '1' to UNK3.</p>
        <p>The UNK3 register is negated by:
          <ol>
            <li>Writing a '0' to UNK3, or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1').</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr>
      <td><p align="center">11</p></td>
      <td><p align="center">FTM</p></td>
      <td><p align="center">R/W</p></td>
      <td>
        <p>Fast Transfer Mode</p>
        <p>In Fast Transfer Mode (FTM), even word transfers on Unibus are
          stored in the UBA and not immediately transferred to memory.
          When the odd word is accessed, the even word and odd word is
          transferred in a single 36-bit KS10 operation.
        </p>
        <p>The FTM register is asserted by writing a '1' to FTM.</p>
        <p>The FTM register is negated by:
          <ol>
            <li>Writing a '0' to FTM, or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1').</li>
          </ol>
        </p>
      </td>
    <tr>
      <td><p align="center">10</p></td>
      <td><p align="center">XTCCO</p></td>
      <td><p align="center">R/W</p></td>
      <td>
        <p>Transfer Until Cycle Count Register Overflow</p>
        <p>When this bit is asserted, the UBE performs NPR operations until
          the UBECC register increments to zero or overflow.
        </p>
        <p><em>Note:</em> I could be completely wrong about the meaning of
          this bit. DSUBA mentions a "XFER TIL CCOVF" bit but doesn't
          describe it's location. This looks like where it belongs.
        </p>
        <p>XTCCO is cleared by issuing an
          <em>IO Bridge Clear</em> (UBACSR[INI] = '1').
        </p>
        <p>The XTCCO register is asserted by writing a '1' to XTCCO.</p>
        <p>The XTCCO register is negated by:
          <ol>
            <li>Writing a '0' to XTCCO, or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1').</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr>
      <td><p align="center">9</p></td>
      <td><p align="center">NPRO</p></td>
      <td><p align="center">R/W</p></td>
      <td>
        <p>NPR Out</p>
        <p>When asserted, NPR operations are output from the UBE to KS10 memory.
          Otherwise, NPR operations are from KS10 memory to the UBE.
        </p>
        <p>The NPRO register is asserted by writing a '1' to NPRO.</p>
        <p>The NPRO register is negated by:
          <ol>
            <li>Writing a '0' to NPRO, or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1').</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr>
      <td><p align="center">8</p></td>
      <td><p align="center">BYTE</p></td>
      <td><p align="center">R/W</p></td>
      <td>
        <p>Byte Operation</p>
        <p>When BYTE is asserted, NPR operations are byte operations.
          Otherwise, NPR operations are either 16-bit or 18-bit word
          operations.
        </p>
        <p>The BYTE register is asserted by writing a '1' to BYTE.</p>
        <p>The BYTE register is negated by:
          <ol>
            <li>Writing a '0' to BYTE, or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1').</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr>
      <td><p align="center">7</p></td>
      <td><p align="center">UNK2</p></td>
      <td><p align="center">R</p></td>
      <td>
        <p>Unknown</p>
        <p>The purpose of this bit is unknown.</p>
        <p>UNK2 is always read as zero.</p>
      </td>
    </tr>
    <tr>
      <td><p align="center">6</p></td>
      <td><p align="center">UNK1</p></td>
      <td><p align="center">R/W</p></td>
      <td>
        <p>Unknown</p>
        <p>The purpose of this bit is unknown.</p>
        <p>The UNK1 register is asserted by writing a '1' to UNK1.</p>
        <p>The UNK1 register is negated by:
          <ol>
            <li>Writing a '0' to UNK1, or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1').</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr>
      <td><p align="center">5</p></td>
      <td><p align="center">NPRS</p></td>
      <td><p align="center">R/W</p></td>
      <td>
        <p>Simulate NPR Cycles</p>
        <p>When NPRS is asserted and GO is asserted (UBECSR1[GO] = '1'),
          the UBE will start an NPR operation.
        <p>The NPRS register is asserted by writing a '1' to NPRS.</p>
        <p>The NPRS register is negated by:
          <ol>
            <li>Writing a '0' to NPRS, or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1').</li>
          </ol>
        </p>
        <p><em>Note:</em> I could be completely wrong about the meaning of
          this bit.
        </p>
      </td>
    </tr>
    <tr>
      <td><p align="center">4</p></td>
      <td><p align="center">BR7</p></td>
      <td><p align="center">R/W</p></td>
      <td>
        <p>Interrupt Request 7</p>
        <p>When BR7 is asserted and GO is asserted (UBECSR1[GO] = '1'),
          the UBE genterate a BR7 interrupt.
        </p>
        <p>The BR7 register is asserted by writing a '1' to BR7.</p>
        <p>The BR7 register is negated by:
          <ol>
            <li>Writing a '0' to BR7, or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1').</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr>
      <td><p align="center">3</p></td>
      <td><p align="center">BR6</p></td>
      <td><p align="center">R/W</p></td>
      <td>
        <p>Interrupt Request 6</p>
        <p>When BR6 is asserted and GO is asserted (UBECSR1[GO] = '1'),
          the UBE genterate a BR6 interrupt.
        </p>
        <p>The BR6 register is asserted by writing a '1' to BR6.</p>
        <p>The BR6 register is negated by:
          <ol>
            <li>Writing a '0' to BR6, or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1').</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr>
      <td><p align="center">2</p></td>
      <td><p align="center">BR5</p></td>
      <td><p align="center">R/W</p></td>
      <td>
        <p>Interrupt Request 5</p>
        <p>When BR5 is asserted and GO is asserted (UBECSR1[GO] = '1'),
          the UBE genterate a BR5 interrupt.
        </p>
        <p>The BR5 register is asserted by writing a '1' to BR5.</p>
        <p>The BR5 register is negated by:
          <ol>
            <li>Writing a '0' to BR5, or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1').</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr>
      <td><p align="center">1</p></td>
      <td><p align="center">BR4</p></td>
      <td><p align="center">R/W</p></td>
      <td>
        <p>Interrupt Request 4</p>
        <p>When BR4 is asserted and GO is asserted (UBECSR1[GO] = '1'),
          the UBE genterate a BR4 interrupt.
        </p>
        <p>The BR4 register is asserted by writing a '1' to BR4.</p>
        <p>The BR4 register is negated by:
          <ol>
            <li>Writing a '0' to BR4, or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1').</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr>
      <td><p align="center">0</p></td>
      <td><p align="center">GO</p></td>
      <td><p align="center">R/W</p></td>
      <td>
        <p>GO</p>
        <p>When GO is asserted and depending on the other bits in UBECSR1,
          the state machine will generate an interrupt or an NPR operation.
        </p>
        <p>GO is always read as zero.
      </td>
    </tr>
  </tbody>
</table>

## UBE Clear Error Register (UBECLR)

The UBECLR register is used to clear error status in UBECSR2 and to clear the
state machine that generates NPR operations and interrupts.

This register may be accessed as a byte or a word.

<table border="1" align="center">
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="450">
    <tr>
      <td colspan="4"><p align="center"><strong>UBE Clear Error Register (UBEBA) – IO Offset o10</strong></p></td>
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
      <td><p align="center">15-1</p></td>
      <td><p align="center">-</p></td>
      <td><p align="center">W</p></td>
      <td>
        <p>Reserved</p>
        <p>Writes ignored.<p>
        <p>Always read as zero.</p>
      </td>
    </tr>
    <tr>
      <td><p align="center">0</p></td>
      <td><p align="center">CLR</p></td>
      <td><p align="center">W</p></td>
      <td>
        <p>Clear Error</p>
        <p>Asserting CLR resets the state machine that generates Interrupts
          and NPR operations.
        </p>
        <p>Negating CLR has no effect.</p>
        <p>CLR is always read as zero.</p>
      </td>
    </tr>
  </tbody>
</table>

## UBE Control/Status Register #2 (UBECSR2)

The UBE Control/Status Register #2 is the primary register that is used to
check the error status of the UBE.

This register may be accessed as a byte or a word.

<table border="1" align="center">
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="450">
    <tr>
      <td colspan="4"><p align="center"><strong>UBE Control/Status Register #2 (UBECSR2) – IO Offset o16</strong></p></td>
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
      <td><p align="center">TIMEOUT</p></td>
      <td><p align="center">R</p></td>
      <td>
        <p>Timeout</p>
        <p>The purpose of this bit is unknown and is not implemented.</p>
        <p>Writes ignored.</p>
        <p>Always read as zero.</p>
      </td>
    </tr>
    <tr>
      <td><p align="center">14</p></td>
      <td><p align="center">BMD</p></td>
      <td><p align="center">R</p></td>
      <td>
        <p>Bad Memory Data</p>
        <p>The purpose of this bit is unknown and is not implemented.</p>
        <p>Writes ignored.</p>
        <p>Always read as zero.</p>
      </td>
    </tr>
    <tr>
      <td><p align="center">13</p></td>
      <td><p align="center">BPE</p></td>
      <td><p align="center">R</p></td>
      <td>
        <p>Bus Parity Error</p>
        <p>The purpose of this bit is unknown and is not implemented.</p>
        <p>Writes ignored.</p>
        <p>Always read as zero.</p>
      </td>
    </tr>
    <tr>
      <td><p align="center">12</p></td>
      <td><p align="center">NXD</p></td>
      <td><p align="center">R</p></td>
      <td>
        <p>Non Existent Device</p>
        <p>The purpose of this bit is unknown and is not implemented.</p>
        <p>Writes ignored.</p>
        <p>Always read as zero.</p>
      </td>
    </tr>
    <tr>
      <td><p align="center">11</p></td>
      <td><p align="center">USSE</p></td>
      <td><p align="center">R</p></td>
      <td>
        <p>Unibus No Interrupt Slave SSYNC Error</p>
        <p>The purpose of this bit is unknown and is not implemented.</p>
        <p>Writes ignored.</p>
        <p>Always read as zero.</p>
      </td>
    </tr>
    <tr>
      <td><p align="center">10</p></td>
      <td><p align="center">UNGG</p></td>
      <td><p align="center">R</p></td>
      <td>
        <p>Unibus Not Grant or Not One Grant</p>
        <p>The purpose of this bit is unknown and is not implemented.</p>
        <p>Writes ignored.</p>
        <p>Always read as zero.</p>
      </td>
    </tr>
    <tr>
      <td><p align="center">9</p></td>
      <td><p align="center">UWAL</p></td>
      <td><p align="center">R</p></td>
      <td>
        <p>Unibus Wrong A Lines</p>
        <p>The purpose of this bit is unknown and is not implemented.</p>
        <p>Writes ignored.</p>
        <p>Always read as zero.</p>
      </td>
    </tr>
    <tr>
      <td><p align="center">8</p></td>
      <td><p align="center">UNSE</p></td>
      <td><p align="center">R</p></td>
      <td>
        <p>Unibus No SSYN Error</p>
        <p>The purpose of this bit is unknown and is not implemented.</p>
        <p>Writes ignored.</p>
        <p>Always read as zero.</p>
      </td>
    </tr>
    <tr>
      <td><p align="center">7</p></td>
      <td><p align="center">UNST</p></td>
      <td><p align="center">R</p></td>
      <td>
        <p>Unibus No No SACK Timeout</p>
        <p>The purpose of this bit is unknown and is not implemented.</p>
        <p>Writes ignored.</p>
        <p>Always read as zero.</p>
      </td>
    </tr>
    <tr>
      <td><p align="center">6</p></td>
      <td><p align="center">UMLE</p></td>
      <td><p align="center">R</p></td>
      <td>
        <p>Unibus Max Late Error</p>
        <p>The purpose of this bit is unknown and is not implemented.</p>
        <p>Writes ignored.</p>
        <p>Always read as zero.</p>
      </td>
    </tr>
    <tr>
      <td><p align="center">5</p></td>
      <td><p align="center">UWGB</p></td>
      <td><p align="center">R</p></td>
      <td>
        <p>Unibus Wrong Grant Back</p>
        <p>The purpose of this bit is unknown and is not implemented.</p>
        <p>Writes ignored.</p>
        <p>Always read as zero.</p>
      </td>
    </tr>
    <tr>
      <td><p align="center">4</p></td>
      <td><p align="center">ACLO</p></td>
      <td><p align="center">R/W</p></td>
      <td>
        <p>AC Low</p>
        <p>This bit indicates to the UBA that the power is off for this
          device. This is used to test UBASR[PWR].
        </p>
        <p>The ACLO register is asserted by writing a '1' to ACLO.</p>
        <p>The ACLO register is negated by:
          <ol>
            <li>Writing a '0' to ACLO, or</li>
            <li>Asserting<em>IO Bridge Clear</em> (UBACSR[INI] = '1').</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr>
      <td><p align="center">3</p></td>
      <td><p align="center">USED3</p></td>
      <td><p align="center">R/W</p></td>
      <td>
        <p>USED3</p>
        <p>The purpose of this bit is unknown and is not implemented.</p>
        <p>The USED3 register is asserted by writing a '1' to USED3.</p>
        <p>The USED3 register is negated by:
          <ol>
            <li>Writing a '0' to USED3, or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1').</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr>
      <td><p align="center">2</p></td>
      <td><p align="center">USED2</p></td>
      <td><p align="center">R/W</p></td>
      <td>
        <p>USED2</p>
        <p>The purpose of this bit is unknown and is not implemented.</p>
        <p>The USED2 register is asserted by writing a '1' to USED2.</p>
        <p>The USED2 register is negated by:
          <ol>
            <li>Writing a '0' to USED2, or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1').</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr>
      <td><p align="center">1</p></td>
      <td><p align="center">USED1</p></td>
      <td><p align="center">R/W</p></td>
      <td>
        <p>USED1</p>
        <p>The purpose of this bit is unknown and is not implemented.</p>
        <p>The USED1 register is asserted by writing a '1' to USED1.</p>
        <p>The USED1 register is negated by:
          <ol>
            <li>Writing a '0' to USED1, or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1').</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr>
      <td><p align="center">0</p></td>
      <td><p align="center">USED0</p></td>
      <td><p align="center">R/W</p></td>
      <td>
        <p>USED0</p>
        <p>The purpose of this bit is unknown and is not implemented.</p>
        <p>The USED0 register is asserted by writing a '1' to USED0.</p>
        <p>The USED0 register is negated by:
          <ol>
            <li>Writing a '0' to USED0, or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1').</li>
          </ol>
        </p>
      </td>
    </tr>
  </tbody>
</table>

## UBE Simultaneous GO Register (SIMGO)

This register is very different than all of the other UBE registers as it is
affects every UBE. In other words, every UBE device decodes this address and
has an identical copy of this register.

Writes to this register has the same effect as if every UBECSR1[GO] on every
UBE was asserted simultaneously.

The software uses this feature for several tests:
<ul>
  <li>The DSUBA software configures several UBE devices with different
    interrupt priorities, then asserts SIMGO to simultaneously cause each
    of the UBEs to generate an interrupt. The software verifies that the
    interrupts were handled in the proper order according to priority.
  </li>
  <li>The DSUBA software configures a UBE to generate an NPR operation and
      configures another UBE to generate an interrupt operation. The software
      verifies that the NPR operation is handled before the interrupt
    operation.
  </li>
</ul>

This register may be accessed as a byte or a word.

<table border="1" align="center">
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="450">
    <tr>
      <td colspan="4"><p align="center"><strong>UBE SIMGO Register (SIMGO) – IO Address 770014</strong></p></td>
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
      <td><p align="center">15-1</p></td>
      <td><p align="center">-</p></td>
      <td><p align="center">W</p></td>
      <td>
        <p>Reserved</p>
        <p>Writes ignored.</p>
        <p>Always read as zero.</p>
      </td>
    </tr>
    <tr>
      <td><p align="center">0</p></td>
      <td><p align="center">SIMGO</p></td>
      <td><p align="center">W</p></td>
      <td>
        <p>Simultaneous GO</p>
        <p>Asserting SIMGO has the same effect as if every UBECSR1[GO]
          on every UBE was asserted simultaneously.
        <p>
        <p>Negating SIMGO has no effect.</p>
        <p>SIMGO is always read as zero.</p>
      </td>
    </tr>
  </tbody>
</table>

# DSUBA Transcript

<pre>
SMMON CMD - <b>DSUBA</b>

DECSYSTEM 2020 UNIBUS ADAPTER EXERCISER  [ DSUBA ]
VERSION 0.4, SV=0.3, CPU#=2020, MCV=130, MCO=470, HO=0, KASW=003740 000000

TTY SWITCH CONTROL ? - 0,S OR Y &lt;CR&gt; - <b>0&lt;CR&gt;</b>
SWITCHES = 000000 000000

MEMORY MAP =
FROM     TO          SIZE/K
00000000 03777777       1024


WHICH UNIBUS ADAPTER? (1,3,4):<b>4&lt;CR&gt;</b>

UBE     BASE ADDRESS    VECTOR
______________________________
01      4770000         0510
02      4770020         0520
03      4770040         0530
04      4770060         0540

END PASS 1.
</pre>

# UBE Status

The UBE is fully debugged and stable.

The diagnostic status is summarized below:

<pre>
                           DIAGNOSTIC                            Result
---------------------------------------------------------------- ------
DSUBAC0 DECSYSTEM 2020 UNIBUS ADAPTER EXERCISER  . . . . . . . . <span style="color: #00b050">Pass</span>
</pre>
