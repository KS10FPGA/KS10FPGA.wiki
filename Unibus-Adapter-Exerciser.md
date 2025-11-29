<!--
Copyright 2023 Rob Doyle
SPDX-License-Identifier: GPL-2.0
-->

<h1>UBE: Unibus Adapter Exerciser</h1>

<p>
  The Unibus Adapter Exerciser (UBE) is a device that is used to test
  the KS10 Unibus Adapter.
  As such, the UBE has been implemented as required to test the
  functionality of the UBA.
</p>

<p>
  There is virtually no engineering information available for the
  UBE available.
  The information provided here is reverse engineered from the DSUBA
  software and documentation.
</p>

<p>
  There are 12 known UBE devices. The UBE device is fully parameterized
  and can be configured as any of the UBE devices.
  The current firmware implements the first 4 UBE devices attached to UBA4.
  The DSUBA diagnostic searches for the UBE devices from the lowest
  IO address to the highest IO address and calls the first device to UBA1,
  calls the next device to UBA2. Therefore the IO assignments in the table
  below do not necessarily match the names that UBE inventory performs.
</p>

<table border="1" align="center">
  <thead>
    <col width="187">
    <col width="187">
    <col width="187">
    <col width="187">
    <tr>
      <td colspan="4"><p align="center"><b>UBE: Unibus Adapter Exerciser Configuration</b></p></td>
    </tr>
    <tr>
      <th>Device</th>
      <th>Interrupt (BR)</th>
      <th>Interrupt Vector</th>
      <th>Base Address</th>
    </tr>
  </thead>
  <tr align="center">
    <td>UBE #1</td>
    <td>Programmable</td>
    <td>000510</td>
    <td>770000</td>
  </tr>
  <tr align="center">
    <td>UBE #2</td>
    <td>Programmable</td>
    <td>000520</td>
    <td>770020</td>
  </tr>
  <tr align="center">
    <td>UBE #3</td>
    <td>Programmable</td>
    <td>000530</td>
    <td>770040</td>
  </tr>
  <tr align="center">
    <td>UBE #4</td>
    <td>Programmable</td>
    <td>000540</td>
    <td>770060</td>
  </tr>
  <tr align="center">
    <td>UBE #5</td>
    <td>Programmable</td>
    <td>000550</td>
    <td>770100</td>
  </tr>
  <tr align="center">
    <td>UBE #6</td>
    <td>Programmable</td>
    <td>000560</td>
    <td>770120</td>
  </tr>
  <tr align="center">
    <td>UBE #7</td>
    <td>Programmable</td>
    <td>000570</td>
    <td>770140</td>
  </tr>
  <tr align="center">
    <td>UBE #8</td>
    <td>Programmable</td>
    <td>000600</td>
    <td>770160</td>
  </tr>
  <tr align="center">
    <td>UBE #9</td>
    <td>Programmable</td>
    <td>000610</td>
    <td>770200</td>
  </tr>
  <tr align="center">
    <td>UBE #10</td>
    <td>Programmable</td>
    <td>000620</td>
    <td>770220</td>
  </tr>
  <tr align="center">
    <td>UBE #11</td>
    <td>Programmable</td>
    <td>000630</td>
    <td>770240</td>
  </tr>
  <tr align="center">
    <td>UBE #12</td>
    <td>Programmable</td>
    <td>000640</td>
    <td>770260</td>
  </tr>
</table>

<h2>UBE: Interface Registers</h2>

<p>These registers are visible to the KS10 processor</p>

<p>A summary of UBE interface registers is summarized below:</p>

<table border="1" align="center">
  <thead>
    <col width="200">
    <col width="100">
    <col width="100">
    <col width="350">
    <tr>
      <td colspan="5"><p align="center"><b>UBE: Register Summary</b></p></td>
    </tr>
    <tr>
      <th>IO Addr</th>
      <th>Register Name</th>
      <th>Access</th>
      <th>Register Description</th>
    </tr>
  </thead>
  <tr align="center">
    <td>Base + 0</td>
    <td>
      <a href="Unibus-Adapter-Exerciser#ube-data-buffer-register-ubedb">UBEDB</a><br>
      <a href="Unibus-Adapter-Exerciser#ube-data-buffer-register-ubedb">UBEDB1</a>
    </td>
    <td>Byte (R/W)</td>
    <td align="left">UBE Data Buffer Register</td>
  </tr>
  <tr align="center">
    <td>Base + 2</td>
    <td>
        <a href="Unibus-Adapter-Exerciser#ube-cycle-count-register-ubecc">UBECC</a><br>
        <a href="Unibus-Adapter-Exerciser#ube-cycle-count-register-ubecc">UBECC1</a>
    </td>
    <td>Byte (R/W)</td>
    <td align="left">UBE Cycle Count Register</td>
  </tr>
  <tr align="center">
    <td>Base + 4</td>
    <td>
        <a href="Unibus-Adapter-Exerciser#ube-buffer-address-register-ubeba">UBEBA</a><br>
        <a href="Unibus-Adapter-Exerciser#ube-buffer-address-register-ubeba">UBEBA1</a>
    </td>
    <td>Byte (R/W)</td>
    <td align="left">UBE Buffer Address Register</td>
  </tr>
  <tr align="center">
    <td>Base + 6</td>
    <td>
        <a href="Unibus-Adapter-Exerciser#ube-controlstatus-register-1-ubecsr1">UBECSR1</a><br>
        <a href="Unibus-Adapter-Exerciser#ube-controlstatus-register-1-ubecsr1">UBEC1A</a>
    </td>
    <td>Byte (R/W)</td>
    <td align="left">UBE Control/Status Register #1</td>
  </tr>
  <tr align="center">
    <td>Base + o10</td>
    <td>
        <a href="Unibus-Adapter-Exerciser#ube-clear-error-register-ubeclr">UBECLR</a>
    </td>
    <td>Byte (R/W)</td>
    <td align="left">UBE Clear Error Register</td>
  </tr align="left">
  <tr align="center">
    <td>Base + o16</td>
    <td>
        <a href="Unibus-Adapter-Exerciser#ube-controlstatus-register-2-ubecsr2">UBECSR2</a>
        <a href="Unibus-Adapter-Exerciser#ube-controlstatus-register-2-ubecsr2">UBEC1B</a>
    </td>
    <td>Byte (R/W)</td>
    <td align="left">UBE Control/Status Register #2</td>
  </tr>
  <tr align="center">
    <td>770014</td>
    <td>
        <a href="Unibus-Adapter-Exerciser#ube-simultaneous-go-register-simgo">SIMGO</a>
    </td>
    <td>Byte (R/W)</td>
    <td align="left">Simultaneous GO Register</td>
  </tr>
</table>

<h3>UBE: Data Buffer Register (UBEDB)</h3>

<p>
  The UBE can test Unibus NPR (DMA) transfers between the UBE and KS10
  memory.
  When testing NPR transfers, the DB register is either a data source
  or data sink for the operation - depending on the direction of the transfer.
  The UBE can perform byte or word, input or output NPR operations.
</p>

<p>This register may be accessed as a byte or a word.</p>

<p align="center">
  <img src="images/ube/ubedb.png"><br>
  <b>UBE: Data Buffer Register (UBEDB)</b>
</p>

<table border="1" align="center">
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="450">
    <tr>
      <td colspan="4"><p align="center"><b>UBE: Data Buffer Register (UBEDB) – IO Offset 0</b></p></td>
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
      <td>DB</td>
      <td>R/W</td>
      <td align="left">
        <p>Data Buffer</p>
        <p>This register is modified by writing to this register.</p>
        <p>The DB register is cleared by issuing an
          <em>IO Bridge Clear</em> (UBACSR[INI] = '1').
        </p>
      </td>
    </tr>
  </tbody>
</table>

<h3>UBE: Cycle Count Register (UBECC)</h3>

<p>
  The Cycle Count register is loaded with the two's complement of the
  number of NPR transfers to perform.
</p>

<p>
  The Cycle Count register is incremented by one each time an 16-bit
  or 18-bit word NPR occurs. The Cycle Count register is incremented
  by two every time a 36-bit (Fast Transfer Mode) NPR operation occurs.
</p>

<p>
  When the Cycle Count register is incremented to zero, the NPR
  operation is complete.
</p>

<p>This register may be accessed as a byte or a word.</p>

<p align="center">
  <img src="images/ube/ubecc.png"><br>
  <b>UBE: Cycle Count Register (UBECC)</b>
</p>

<table border="1" align="center">
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="450">
    <tr>
      <td colspan="4"><p align="center"><b>UBE: Cycle Count Register (UBECC) – IO Offset 2</b></p></td>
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
      <td>CC</td>
      <td>R/W</td>
      <td align="left">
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

<h3>UBE: Buffer Address Register (UBEBA)</h3>

<p>
  The Buffer Address Register provides the starting virtual address of the
  KS10 memory for NPR reads and writes. The UBA Paging mechanisim converts
  this virtual address into the physical address for accessing the KS10 memory.
</p>

<p
   >After each 16-bit or 18-bit word is transferred, the address is
  incremented by two.
  After each 36-bit word is transferred in Fast Transfer Mode (FTM),
  the address is incremented by four.
  In Fast Transfer Mode, the 2 LSBs must be zero, or the UBA will
  generate an IO Page Fault as described in the section that details
  <a href="IO-Bus-Bridge#page-failure">
    IO Bridge Page Failures
  </a>.
</p>

<p>This register may be accessed as a byte or a word.</p>

<p align="center">
  <img src="images/ube/ubeba.png"><br>
  <b>UBE: Buffer Address Register (UBEBA</b>
</p>

<table border="1" align="center">
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="450">
    <tr>
      <td colspan="4"><p align="center"><b>UBE: Buffer Address Register (UBEBA) – IO Offset 4</b></p></td>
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
      <td>BA</td>
      <td>R/W</td>
      <td align="left">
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

<h3>UBE: Control/Status Register #1 (UBECSR1)</h3>

<p>
  The UBE Control/Status Register #1 is the primary register that is
  used to control the operation of the UBE.
</p>

<p>
  This register controls NPR operations and controls the testing of
  various types interrupt operations.
</p>

<p
   >Some bits in the UBECSR1 are unknown: they either have no function or
  they are not tested by the DZUBA diagnostic. This is the best that
  can be done at this time. In some cases, I've made up names for the
  register bits in the register definition.
</p>

<p>This register may be accessed as a byte or a word.</p>

<p align="center">
  <img src="images/ube/ubecsr1.png"><br>
  <b>UBE: Control/Status Register #1 (UBECSR1)</b>
</p>

<table border="1" align="center">
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="450">
    <tr>
      <td colspan="4"><p align="center"><b>UBE: Control/Status Register #1 (UBECSR1) – IO Offset 6</b></p></td>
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
      <td>ERR</td>
      <td>R</td>
      <td align="left">
        <p>Error</p>
        <p>The purpose of this bit is unknown.</p>
      </td>
    </tr>
    <tr align="center">
      <td>14</td>
      <td>UNK5</td>
      <td>R/W</td>
      <td align="left">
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
    <tr align="center">
      <td>13</td>
      <td>UNK4</td>
      <td>R/W</td>
      <td align="left">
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
    <tr align="center">
      <td>12</td>
      <td>UNK3</td>
      <td>R/W</td>
      <td align="left">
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
    <tr align="center">
      <td>11</td>
      <td>FTM</td>
      <td>R/W</td>
      <td align="left">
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
    <tr align="center">
      <td>10</td>
      <td>XTCCO</td>
      <td>R/W</td>
      <td align="left">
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
    <tr align="center">
      <td>9</td>
      <td>NPRO</td>
      <td>R/W</td>
      <td align="left">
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
    <tr align="center">
      <td>8</td>
      <td>BYTE</td>
      <td>R/W</td>
      <td align="left">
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
    <tr align="center">
      <td>7</td>
      <td>UNK2</td>
      <td>R</td>
      <td align="left">
        <p>Unknown</p>
        <p>The purpose of this bit is unknown.</p>
        <p>UNK2 is always read as zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>6</td>
      <td>UNK1</td>
      <td>R/W</td>
      <td align="left">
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
    <tr align="center">
      <td>5</td>
      <td>NPRS</td>
      <td>R/W</td>
      <td align="left">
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
    <tr align="center">
      <td>4</td>
      <td>BR7</td>
      <td>R/W</td>
      <td align="left">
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
    <tr align="center">
      <td>3</td>
      <td>BR6</td>
      <td>R/W</td>
      <td align="left">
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
    <tr align="center">
      <td>2</td>
      <td>BR5</td>
      <td>R/W</td>
      <td align="left">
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
    <tr align="center">
      <td>1</td>
      <td>BR4</td>
      <td>R/W</td>
      <td align="left">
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
    <tr align="center">
      <td>0</td>
      <td>GO</td>
      <td>R/W</td>
      <td align="left">
        <p>GO</p>
        <p>When GO is asserted and depending on the other bits in UBECSR1,
          the state machine will generate an interrupt or an NPR operation.
        </p>
        <p>GO is always read as zero.
      </td>
    </tr>
  </tbody>
</table>

<h3>UBE: Clear Error Register (UBECLR)</h3>

<p>
  The UBECLR register is used to clear error status in UBECSR2 and to
  clear the state machine that generates NPR operations and interrupts.
</p>

<p>This register may be accessed as a byte or a word.</p>

<p align="center">
  <img src="images/ube/ubeclr.png"><br>
  <b>UBE: Clear Error Register (UBECLR)</b>
</p>

<table border="1" align="center">
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="450">
    <tr>
      <td colspan="4"><p align="center"><b>UBE; Clear Error Register (UBEBA) – IO Offset o10</b></p></td>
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
      <td>-</td>
      <td>W</td>
      <td align="left">
        <p>Reserved</p>
        <p>Writes ignored.<p>
        <p>Always read as zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>0</td>
      <td>CLR</td>
      <td>W</td>
      <td align="left">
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

<h3>UBE: Control/Status Register #2 (UBECSR2)</h3>

<p>The UBE Control/Status Register #2 is used to report the error status
  of the UBE.
</p>

<p>Some bits in the UBECSR2 are unknown: they either have no function or
  they are not tested by the DZUBA diagnostic. This is the best that
  can be done at this time. In some cases, I've made up names for the
  register bits in the register definition.
</p>

<p>This register may be accessed as a byte or a word.</p>

<p align="center">
  <img src="images/ube/ubecsr2.png"><br>
  <b>UBE: Control/Status Register #2 (UBECSR2)</b>
</p>

<table border="1" align="center">
  <caption>UBE: Control/Status Register #2 (UBECSR2) – IO Offset o16</caption>
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="450">
    <tr>
      <td colspan="4"><p align="center"><b>UBE Control/Status Register #2 (UBECSR2) – IO Offset o16</b></p></td>
    </tr>
    <tr>
      <th>Bit(s)/th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>15</td>
      <td>TIMEOUT</td>
      <td>R</td>
      <td align="left">
        <p>Timeout</p>
        <p>The purpose of this bit is unknown and is not implemented.</p>
        <p>Writes ignored.</p>
        <p>Always read as zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>14</td>
      <td>BMD</td>
      <td>R</td>
      <td align="left">
        <p>Bad Memory Data</p>
        <p>The purpose of this bit is unknown and is not implemented.</p>
        <p>Writes ignored.</p>
        <p>Always read as zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>13</td>
      <td>BPE</td>
      <td>R</td>
      <td align="left">
        <p>Bus Parity Error</p>
        <p>The purpose of this bit is unknown and is not implemented.</p>
        <p>Writes ignored.</p>
        <p>Always read as zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>12</td>
      <td>NXD</td>
      <td>R</td>
      <td align="left">
        <p>Non Existent Device</p>
        <p>The purpose of this bit is unknown and is not implemented.</p>
        <p>Writes ignored.</p>
        <p>Always read as zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>11</td>
      <td>USSE</td>
      <td>R</td>
      <td align="left">
        <p>Unibus No Interrupt Slave SSYNC Error</p>
        <p>The purpose of this bit is unknown and is not implemented.</p>
        <p>Writes ignored.</p>
        <p>Always read as zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>10</td>
      <td>UNGG</td>
      <td>R</td>
      <td align="left">
        <p>Unibus Not Grant or Not One Grant</p>
        <p>The purpose of this bit is unknown and is not implemented.</p>
        <p>Writes ignored.</p>
        <p>Always read as zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>9</td>
      <td>UWAL</td>
      <td>R</td>
      <td align="left">
        <p>Unibus Wrong A Lines</p>
        <p>The purpose of this bit is unknown and is not implemented.</p>
        <p>Writes ignored.</p>
        <p>Always read as zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>8</td>
      <td>UNSE</td>
      <td>R</td>
      <td align="left">
        <p>Unibus No SSYN Error</p>
        <p>The purpose of this bit is unknown and is not implemented.</p>
        <p>Writes ignored.</p>
        <p>Always read as zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>7</td>
      <td>UNST</td>
      <td>R</td>
      <td align="left">
        <p>Unibus No No SACK Timeout</p>
        <p>The purpose of this bit is unknown and is not implemented.</p>
        <p>Writes ignored.</p>
        <p>Always read as zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>6</td>
      <td>UMLE</td>
      <td>R</td>
      <td align="left">
        <p>Unibus Max Late Error</p>
        <p>The purpose of this bit is unknown and is not implemented.</p>
        <p>Writes ignored.</p>
        <p>Always read as zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>5</td>
      <td>UWGB</td>
      <td>R</td>
      <td align="left">
        <p>Unibus Wrong Grant Back</p>
        <p>The purpose of this bit is unknown and is not implemented.</p>
        <p>Writes ignored.</p>
        <p>Always read as zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>4</td>
      <td>ACLO</td>
      <td>R/W</td>
      <td align="left">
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
    <tr align="center">
      <td>3</td>
      <td>UNK3</td>
      <td>R/W</td>
      <td align="left">
        <p>UNK3</p>
        <p>The purpose of this bit is unknown and is not implemented.</p>
        <p>The UNK3 register is asserted by writing a '1' to UNK3.</p>
        <p>The UNK3 register is negated by:
          <ol>
            <li>Writing a '0' to UNK3, or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1').</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>2</td>
      <td>UNK2</td>
      <td>R/W</td>
      <td align="left">
        <p>UNK2</p>
        <p>The purpose of this bit is unknown and is not implemented.</p>
        <p>The UNK2 register is asserted by writing a '1' to UNK2.</p>
        <p>The UNK2 register is negated by:
          <ol>
            <li>Writing a '0' to UNK2, or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1').</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>1</td>
      <td>UNK1</td>
      <td>R/W</td>
      <td align="left">
        <p>UNK1</p>
        <p>The purpose of this bit is unknown and is not implemented.</p>
        <p>The UNK1 register is asserted by writing a '1' to UNK1.</p>
        <p>The UNK1 register is negated by:
          <ol>
            <li>Writing a '0' to UNK1, or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1').</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>0</td>
      <td>UNK0</td>
      <td>R/W</td>
      <td align="left">
        <p>UNK0</p>
        <p>The purpose of this bit is unknown and is not implemented.</p>
        <p>The UNK0 register is asserted by writing a '1' to UNK0.</p>
        <p>The UNK0 register is negated by:
          <ol>
            <li>Writing a '0' to UNK0, or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1').</li>
          </ol>
        </p>
      </td>
    </tr>
  </tbody>
</table>

<h3>UBE: Simultaneous GO Register (SIMGO)</h3>

<p>
  This register is very different than all of the other UBE registers
  as it is affects every UBE simultaneously.
  In other words, every UBE device decodes this address and has an
  identical copy of this register.
</p>

<p>
  Writes to this register has the same effect as if ever UBECSR1[GO]
  on every UBE was asserted simultaneously.
</p>

<p>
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
</p>

<p>This register may be accessed as a byte or a word.</p>

<p align="center">
  <img src="images/ube/ubesimgo.png"><br>
  <b>UBE: Simultaneous GO Register (SIMGO)</b>
</p>

<table border="1" align="center">
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="450">
    <tr>
      <td colspan="4"><p align="center"><b>UBE: SIMGO Register (SIMGO) – IO Address 770014</b></p></td>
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
      <td>-</td>
      <td>W</td>
      <td align="left">
        <p>Reserved</p>
        <p>Writes ignored.</p>
        <p>Always read as zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>0</td>
      <td>SIMGO</td>
      <td>W</td>
      <td align="left">
        <p>Simultaneous GO</p>
        <p>Asserting SIMGO has the same effect as if UBECSR1[GO] on every
          UBE was asserted simultaneously.
        </p>
        <p>Negating SIMGO has no effect.</p>
        <p>SIMGO is always read as zero.</p>
      </td>
    </tr>
  </tbody>
</table>

<h2>UBE: DSUBA Transcript</h1>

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

<h2>UBE: Status</h1>

<p>The UBE is fully debugged and stable.</p>

<p>The diagnostic status is summarized below:</p>

<pre>
                           DIAGNOSTIC                            Result
---------------------------------------------------------------- ------
DSUBAC0 DECSYSTEM 2020 UNIBUS ADAPTER EXERCISER  . . . . . . . . <span style="color: #00b050">Pass</span>
</pre>
