<h1>KMC: KMC11 Microprocessor</h1>

<p>
  The KMC11 is a communications co-processor that is used to off-load
  DUP11 data movement tasks from the KS10 to the KMC11.
</p>

<p>
  The KS10 only supports a single KMC11; however, a single KMC11 can
  manage several DUP11 Synchronous Serial Interfaces.
</p>

<p>
  The KMC11 Verilog implementation is fully parameterized: the base
  IO address and the interrupt vector are controlled by module
  parameters.
</p>

<p>
  It should be noted that there are two somewhat incompatible versions
  of the KMC11: the KMC11A and the KMC11B. There is a programming manual
  for the KMC11A and a set of Engineering prints for the KMC11B.
  The KS10 diagnostics support the KMC11A.
</p>

<p>
  Between the two sets of documents and the DSKMA diagnostics,
  you can reverse engineer many of the implementation details.
</p>

<p>These documents are available for download from:</p>

<p>
  <a href="http://bitsavers.org/pdf/dec/unibus/KMC11_ProgMan.pdf">
    KMC11 Programmer's Manual (AA-4244B-TC)
  </a>
  </br>
  <a href="http://bitsavers.org/pdf/dec/unibus/MP01118_KMC11B_EngrDrws.pdf">
    KMC11B Field Maintenance Print Set (KMC11-B-1)
  </a>
</p>

<p>
  The KMC11A and the KMC11B are incompatible as follows:
  <ul>
    <li>The microcode loading procedure is completely different.
      On the KMC11A you must load the address and the load the
      instruction for each instruction.
      On the KMC11B the address will auto-increment after you load
      an instruction.
      This significantly reduces the time to load microcode.
    </li>
    <li>The KMC11A supports 1K words of microcode while the KMC11B
      supports 4K words of microcode.
    </li>
    <li>The KMC11A supports 1K bytes of data memory while the KMC11B
      supports 4K bytes of data memory.
    </li>
    <li>The KMC11B has additional status registers that can be read
      at upper INBUS* addresses.
    </li>
  </ul>
</p>

<p>
  Note: Only the KMC11A is supported by the KS10 diagnostics and by
  TOPS-10 and that is what is implemented.
</p>

<p>The KMC11 configuration is illustrated below:</P>

<table border="1" align="center">
  <thead>
    <col width="150">
    <col width="150">
    <col width="150">
    <col width="150">
    <col width="150">
    <tr>
      <td colspan="5" align="center"><b>KMC: KMC11 Configuration</b></td>
    </tr> 
    <tr>
      <th>Device</th>
      <th>UBA</th>
      <th>Interrupt</th>
      <th>Interrupt<br>Vector</th>
      <th>Base<br>Address</th>
    </tr>
  </thead>
  <tr align="center">
    <td>KMC11 #1</td>
    <td>UBA 3</td>
    <td>5</td>
    <td>000540<br>000544</td>
    <td>760540</td>
  </tr>
</table>

<h2>KMC: KMC11 Register Summary</h2>

<p>These registers are visible to the KS10 processor.</p>

<p>A summary of KMC11 interface registers is summarized below:</p>

<table border="1" align="center">
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="450">
    <tr>
      <td colspan="4" align="center"><b>KMC: KMC11 Register Summary</b></td>
    </tr> 
    <tr align="center">
      <th>IO Addr</th>
      <th>Register<br>Name</th>
      <th>Access</th>
      <th>Register Description</th>
    </tr>
  </thead>
  <tr align="center">
    <td>760540</td>
    <td>CSR0</td>
    <td>Byte (R/W)</td>
    <td align="left">Control and Status Register #0</td>
  </tr>
  <tr align="center">
    <td>760541</td>
    <td>CSR1</td>
    <td>Byte (R/W)</td>
    <td align="left">Control and Status Register #1</td>
  </tr>
  <tr align="center">
    <td>760542</td>
    <td>CSR2</td>
    <td>Byte (R/W)</td>
    <td align="left">Control and Status Register #2</td>
  </tr>
  <tr align="center">
    <td>760543</td>
    <td>CSR3</td>
    <td>Byte (R/W)</td>
    <td align="left">Control and Status Register #3</td>
  </tr>
  <tr align="center">
    <td>760544</td>
    <td>CSR4</td>
    <td>Byte (R/W)</td>
    <td align="left">Control and Status Register #4</td>
  </tr>
  <tr align="center">
    <td>760545</td>
    <td>CSR5</td>
    <td>Byte (R/W)</td>
    <td align="left">Control and Status Register #5</td>
  </tr>
  <tr align="center">
    <td>760546</td>
    <td>CSR6</td>
    <td>Byte (R/W)</td>
    <td align="left">Control and Status Register #6</td>
  </tr>
  <tr align="center">
    <td>760547</td>
    <td>CSR7</td>
    <td>Byte (R/W)</td>
    <td align="left">Control and Status Register #7</td>
  </tr>
</table>

<h3>KMC: Control and Status Registers</h3>

<p>
  The KMC11 Control and Status Registers are general purpose registers
  used for communications between the KS10 and the KMC11. These registers
  are implemented using multi-port memory so that they can be accessed
  by the KS10 and by the KMC11.
</p>

<p>
  These registers have no pre-defined purpose and can be used for
  anything.
</p>

<p>
  These registers are shadowed by a set of Maintenance Registers:
  specifically the Maintenance Register, the Maintenance Address
  Register, and the Maintenance Instruction Register. In general,
  these register are used for loading, controlling, and executing
  KMC11 microcode.
</p>

<p>These registers are read/write and are byte addressable.</p>

<p>These registers are illustrated below.</p>

<p align="center">
  <img src="images/kmc11/kmc_ubaregs.png"><br>
  <b>KMC: Register Set</b>
</p>

<h3>KMC: Maintenance Register</h3>

<p>
  The Maintenance Register is used for loading and controlling the
  operation of the KMC11.
</p>

<p>
  The Maintenance Register shadows the CSR1 register which exists
  in multi-port memory. Writes to that Unibus IO address go to both
  the Maintenance Register and to the CSR1 register in multi-port
  memory.
  Unibus IO reads return the value of the Maintenance Register - not CSR1.
</p>

<p>
  That implies that the KMC11 can observe the state of Maintenance
  Register. The KMC11 can modify the value of the value of CSR1 in
  the multi-port memory, but it cannot alter the state of the
  Maintenance Register.
</p>

<table border="1" align="center">
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="450">
    <tr>
      <td colspan="4" align="center"><b>KMC: Maintenance Register (KMCMAINT) – IO Address 760541</b></td>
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
      <td>RUN</td>
      <td>R/W</td>
      <td align="left">
        <p>RUN</p>
        <p>When RUN is asserted, the KMC11 begins to execute
          instructions.
        </p>
        <p>RUN is asserted by writing a '1'.</p>
        <p>RUN is negated by:
          <ol>
            <li>Writing a '0' to RUN, or</li>
            <li>Asserting <em>KMC11 Master Clear</em> (CSR1[MCLR]), or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI]).</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>14</td>
      <td>MCLR</td>
      <td>W</td>
      <td align="left">
        <p>Master Clear</p>
        <p>Asserting Master Clear has the following effect:
          <ol>
            <li>Effects the bits in the Maintenance Register as follows:
              <ol type="a">
                <li>Resets RUN, and</li>
                <li>Resets MCLR, and</li>
                <li>Resets CRAMWR, and</li>
                <li>Resets LUSTEP, and</li>
                <li>Resets LULOOP, and</li>
                <li>Resets CRAMOUT, and</li>
                <li>Resets CRAMIN, and</li>
                <li>Resets STEP.</li>
              </ol>
            </li>
            <li>Effects the bits in the MISC register as follows:
              <ol type="a">
                <li>Resets VECTXXX4, and</li>
                <li>Resets LAT, and</li>
                <li>Sets PGMCLK, and</li>
                <li>Resets BAI[17:16], and</li>
                <li>Resets ACLO, and</li>
                <li>Resets NXM, and</li>
              </ol>
            </li>
            <li>Effects the bits in the NPR register as follows:</li>
            <ol type="a">
              <li>Resets BYTEXFER</li>
              <li>Resets NPRO</li>
              <li>Resets BAEI[17:16]</li>
              <li>Resets NLXFER</li>
              <li>Resets NPRRQ</li>
            </ol>
            <li>Resets the ALU Zero-bit (Z), and</li>
            <li>Resets the ALU Carry-bit (C), and</li>
            <li>Resets the Branch Register (BRG), and</li>
            <li>Resets the Memory Address Register (MAR), and</li>
            <li>Resets the Program Counter (PC), and</li>
            <li>Resets the Maintenance Address Register, and</li>
            <li>Resets the Maintenance Instruction Register, and</li>
            <li>Resets all timing signals.</li>
          </ol>
        </p>
        <p>Asserting Master Clear does not alter the following:
          <ol>
            <li>The contents of the Multiport Memory, or</li>
            <li>The Control RAM (CRAM), or</li>
            <li>The Data Memory (MEM), or</li>
            <li>The scratchpad memory (SPR), or</li>
            <li>The state associated with NPR Requests, or</li>
            <li>The state associated with Interrupt Requests.</li>
          </ol>
        </p>
        <p>MCLR is always read as zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>13</td>
      <td>CRAMWR</td>
      <td>W</td>
      <td align="left">
        <p>CRAM Write</p>
        <p>This bit is used to write microcode into the Control RAM
          (CRAM).
        </p>
        <p>When CRAM Write CSR1[CRAMW] is asserted and CSR1[ROMOUT] is
          asserted, the contents of Maintenance Instruction Register is
          loaded into the CRAM at the address specified by Maintenance
          Address Register.
        </p>
        <p>CRAMWR is always read as zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>12</td>
      <td>LUSTEP</td>
      <td>R/W</td>
      <td align="left">
        <p>Line Unit Step</p>
        <p>LUSTEP is asserted by writing a '1' to LUSTEP.</p>
        <p>LUSTEP is negated by:
          <ol>
            <li>Writing a '0' to LUSTEP, or</li>
            <li>Asserting <em>KMC11 Master Clear</em> (CSR1[MCLR]), or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI]).</li>
          </ol>
        </p>
        <p>Note: I don't know what this does.</p>
      </td>
    </tr>
    <tr align="center">
      <td>11</td>
      <td>LULOOP</td>
      <td>R/W</td>
      <td align="left">
        <p>Line Unit Loopback</p>
        <p>LULOOP is asserted by writing '1' to LULOOP.</p>
        <p>LULOOP is negated by:
          <ol>
            <li>Writing a '0' to LULOOP, or</li>
            <li>Asserting <em>KMC11 Master Clear</em> (CSR1[MCLR]), or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI]).</li>
          </ol>
        </p>
        <p>Note: I don't know what this does.</p>
      </td>
    </tr>
    <tr align="center">
      <td>10</td>
      <td>CRAMOUT</td>
      <td>R/W</td>
      <td align="left">
        <p>CRAM Output</p>
        <p>When CRAM Output is negated:
          <ul>
            <li>Reads from SEL 4 return the contents of CSR4/5.</li>
            <li>Reads from SEL 6 return the contents of CSR6/7.</li>
            <li>The NPROD Register provides the data for an NPR output
              operation.
            </li>
          </ul>
        </p>
        <p>When CRAM Output is asserted:</p>
        <ul>
          <li>Reads from SEL 4 return the contents of the Maintenance
            Address Register.
          </li>
          <li>Reads from SEL 6 return the contents of the Maintenance
            Instruction Register.
          </li>
          <li>The Maintenance Address Register provides the data for an
            NPR output operation.
          </li>
        </ul>
        <p>CRAMOUT asserted by writing a '1' to CRAMOUT.</p>
        <p>CRAMOUT is negated by:
          <ol>
            <li>Writing a '0' to CRAMOUT, or</li>
            <li>Asserting <em>KMC11 Master Clear</em> (CSR1[MCLR]), or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI]).</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>9</td>
      <td>CRAMIN</td>
      <td>R/W</td>
      <td align="left">
        <p>CRAM Input (Control RAM Input)</p>
        <p>When CRAM Input is negated, single-stepped instructions
          execute the contents of the CRAM at the address pointed-to
          by the MAR.
        </p>
        <p>When CRAM Input is asserted, single-stepped instructions
          execute the contents of the Maintenance Instruction Register.
        </p>
        <p>CRAMIN is asserted by writing a '1' to CRAMIN.</p>
        <p>CRAMIN is negated by:
          <ol>
            <li>Writing a '0' to CRAMIN, or</li>
            <li>Asserting <em>KMC11 Master Clear</em> (CSR1[MCLR]), or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI]).</li>
          </ol>
        </p>
        <p>Once the Maintenance Instruction Register is loaded, it can
          either be stored into the CRAM by asserting CRAM Write or executed
          by asserting STEP.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>8</td>
      <td>STEP</td>
      <td>W</td>
      <td align="left">
        <p>Single Step Microprocessor</p>
        <p>When STEP is asserted, this bit steps the microprocessor
          through one instruction cycle.
        </p>
        <p>STEP is always read as zero.</p>
        <p>Note: The RUN bit should be negated before attempting to step
          the microprocessor.
        </p>
      </td>
    </tr>
  </tbody>
</table>

<p>
  The microcode is loaded into the KMC11 using the following procedure:
  <ol>
    <li>Assert only the CRAMOUT bit in CSR0, then</li>
    <li>Write the CRAM address into Maintenance Address Register (SEL 4),
      then
    </li>
    <li>Write the microcode instruction into Maintenance Instruction Register
      (SEL 6), then
    </li>
    <li>Assert CRAMWR (leaving CRAMOUT asserted) in CSR0.</li>
    <li>Negate CRAMWR (leaving CRAMOUT asserted) in CSR0.</li>
    <li>Repeat for each word of microcode.</li>
  </ol>
</p>

<p>
  The microcode may be verified using the following procedure:
  <ol>
    <li>Assert only the CRAMOUT bit in CSR0, then</li>
    <li>Write the CRAM address into Maintenance Address Register (SEL 4),
      then
    </li>
    <li>Read data from the Maintenance Instruction Register (SEL 6), then</li>
    <li>Clear CSR0.</li>
    <li>Repeat for each word of microcode.</li>
  </ol>
</p>

<p>
  A single microcode instruction may be executed by:
  <ol>
    <li>Assert only the CRAMIN bit is CSR0, then</li>
    <li>Write the microcode instruction into Maintenance Instruction
      Register (SEL 6), then
    </li>
    <li>Assert STEP (as well as CRAMIN) in CSR0, then</li>
    <li>Negate CRAMIN, CRAMOUT (if asserted), and STEP bits</li>
  </ol>
</p>

<h3>KMC: Maintenance Address Register</h3>

<p>
  The Maintenance Address Register is used to load microcode into the
  KMC11. Specifically, this register provides the address when microcode
  is written into the KMC11 Control RAM (CRAM).
</p>

<p>
  From the IO Bus (Unibus) perspective, the Maintenance Address Register
  shadows CSR4 and CSR5. Writes to SEL 4 are directed at both the CSRs and
  the Maintenance Address Register.
</p>

<p>
  When CSR1[CRAMOUT] is negated, reads to SEL 4 return the contents of
  CSR4 and CSR5. When CSR1[CRAMOUT] is asserted, reads to SEL 4 return
  the contents of the Maintenance Address Register.
</p>

<table border="1" align="center">
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="450">
    <tr>
      <td colspan="4" align="center"><b>KMC: Maintenance Address Register (KMCMAR) – IO Address 760544</b></td>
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
      <td>15-12</td>
      <td>-</td>
      <td>R</td>
      <td align="left">
        <p>Reserved</p>
        <p>Writes ignored</p>
        <p>Always read as zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>11-0</td>
      <td>ADDR</td>
      <td>R/W</td>
      <td align="left">
        <p>Control RAM Address</p>
        <p>The ADDR bits are modified by writing to ADDR.</p>
        <p>The ADDR bits are set to zero by:
          <ol>
            <li>Writing zeros to ADDR, or</li>
            <li>Asserting <em>KMC11 Master Clear</em> (CSR1[MCLR]), or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI]).</li>
          </ol>
        </p>
      </td>
    </tr>
  </tbody>
</table>

<h3>KMC: Maintenance Instruction Register</h3>

<p>
  The Maintenance Instruction Register is used to load microcode into
  the KMC11.
  Also, the KMC11 can execute a single instruction placed into this
  register.
</p>

<p>
  From the IO Bus (Unibus) perspective, the Maintenance Instruction
  Register shadows CSR6 and CSR7. Writes to SEL6 are directed at both
  the CSRs and the Maintenance Address Register.
</p>

<p>
  When CSR1[CRAMOUT] is negated, reads to SEL6 return the contents
  of CSR6 and CSR7.
  When CSR1[CRAMOUT] is asserted, reads to SEL6 return the contents
  of the Maintenance Instruction Register.
</p>

<table border="1" align="center">
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="450">
    <tr>
      <td colspan="4" align="center"><b>KMC: Maintenance Instruction Register (KMCMIR) – IO Address 760546</b></td>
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
      <td>INST</td>
      <td>R/W</td>
      <td align="left">
        <p>Instruction</p>
        <p>These bits are modified by writing to INST.</p>
        <p>INST is reset to all zeros by:
          <ol>
            <li>Writing zeros to INST, or</li>
            <li>Asserting <em>KMC11 Master Clear</em> (CSR1[MCLR]), or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI]).</li>
          </ol>
        </p>
      </td>
    </tr>
  </tbody>
</table>

<h2>KMC: Microprocessor Registers</h2>

<p>
  The following registers are visible from the KMC11 and may or may
  not be visible to the KS10 depending on the register.
</p>

<h3>KMC: NPR Input Data (NPRID) Register</h3>

<p>The NPRID is destination for NPR Input operations.</p>

<p>NPRID is address 0/1 on the INBUS.

<h3>KMC: NPR Output Data (NPROD) Register</h3>

<p>The NPROD is source for NPR Output operations.

<p>NPROD is address 2/3 on the INBUS.

<h3>KMC: NPR Input Address (NPRIA) Register</h3>

<p>The NPRIA is source address for NPR Input operations.

<p>NPRIA is address 4/5 on the INBUS

<h3>KMC: NPR Output Address (NPROA) Register</h3>

<p>The NPROA is destination address for NPR Output operations.

<p>NPROA is address 6/7 on the INBUS.

<h3>KMC: CSR0 Register</h3>

<p>CSR0 is a general purpose register.

<p>CSR0 is address 0 on the INBUS*.

<h3>KMC: CSR1 Register</h3>

<p>CSR1 is a general purpose register.

<p>CSR1 is address 1 on the INBUS*.

<h3>KMC: CSR2 Register</h3>

<p>CSR2 is a general purpose register.

<p>CSR2 is address 2 on the INBUS*.

<h3>KMC: CSR3 Register</h3>

<p>CSR3 is a general purpose register.

<p>CSR3 is address 3 on the INBUS*.

<h3>KMC: CSR4 Register</h3>

<p>CSR4 is a general purpose register.

<p>CSR4 is address 4 on the INBUS*.

<h3>KMC: CSR5 Register</h3>

<p>CSR5 is a general purpose register.

<p>CSR5 is address 5 on the INBUS*.

<h3>KMC: CSR6 Register</h3>

<p>CSR6 is a general purpose register.

<p>CSR6 is address 6 on the INBUS*.

<h3>KMC: CSR7 Register</h3>

<p>CSR7 is a general purpose register.

<p>CSR7 is address 7 on the INBUS*.

<h3>KMC: NPR Control Register (KMCNPRC)</h3>

<p>
  The NPR Control Register is an 8-bit register in the KMC11
  Microprocessor that performs some basic IO. It is not addressable
  by the KS10 in any way.
</p>

<p>The NPR Control Register is as follows:</p>

<p align="center">
  <img src="images/kmc11/kmc_nprc.png"><br>
  <b>KMC: NPR Control Register (KMCNPRC)</b>
</p>

<table border="1" align="center">
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="450">
    <tr>
      <td colspan="4" align="center"><b>KMC: NPR Control Register (KMCNPRC)</b></td>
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
      <td>7</td>
      <td>BYTEXFER</td>
      <td>R/W</td>
      <td align="left">
        <p>Byte Transfer</p>
        <p>When BYTEXFER is asserted, NPR operations will be byte transfers;
          otherwise the NPR transfers will be 16-bit or 18-bit word
          transfers.
        </p>
        <p>BYTEXFER is asserted by writing a '1't o BYTEXFER.</p>
        <p>BYTEXFER is negated by:
          <ol>
            <li>Writing a '0' to BYTEXFER, or</li>
            <li>Asserting <em>KMC11 Master Clear</em> (CSR1[MCLR]), or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI]).</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>6</td>
      <td>MAR[10]</td>
      <td>R</td>
      <td align="left">
        <p>MAR[10]</p>
        <p>This provides access to the Memory Address Register bit 10.</p>
        <p>The KMC11 provides 1K of memory. This bit is set when the memory
          address increments (overflows) from the top of memory to the
          bottom of memory.
        </p>
        <p>Writes ignored.</p>
      </td>
    </tr>
    <tr align="center">
      <td>5</td>
      <td>MAR[8]</td>
      <td>R</td>
      <td align="left">
        <p>MAR[8]</p>
        <p>This provides access to the Memory Address Register bit 8.</p>
        <p>The memory address is segmented into 4x 256 byte pages. This bit
          is located at the page boundary. This is useful because the
          address increment can increment the page.
        </p>
        <p>Writes ignored.</p>
      </td>
    </tr>
    <tr align="center">
      <td>4</td>
      <td>NPRO</td>
      <td>R/W</td>
      <td align="left">
        <p>NPR Out</p>
        <p>When NPRO is asserted and NPRQ is asserted, the KMC11 will
          perform a NPR write operation. When NPRO is negated and NPRQ
          is asserted, the KMC11 will perform a NPR read operation.
        </p>
        <p>NPRO is asserted by writing a '1' to NPRO.</p>
        <p>This bit is negated by:
          <ol>
            <li>Writing a '0' to NPRO, or</li>
            <li>Asserting <em>KMC11 Master Clear</em> (CSR1[MCLR]), or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI]).</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>3-2</td>
      <td>BAEI[17:16]</td>
      <td>R/W</td>
      <td align="left">
        <p>Base Address Extension for NPR Reads (Bits 17:16)</p>
        <p>These bits provide the upper two bits of the NPR address
          during NPR read transactions.
        </p>
        <p>These bits are set by writing a ones.</p>
        <p>These bits are negated by:
          <ol>
            <li>Writing a zeros, or</li>
            <li>Asserting <em>KMC11 Master Clear</em> (CSR1[MCLR]), or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI]).</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>1</td>
      <td>NLXFER</td>
      <td>R/W</td>
      <td align="left">
        <p>Not Last Transfer</p>
        <p>When NLXFER is asserted, multiple NPR transactions can occur
          without renegotiating for access to the KS10 Backplane Bus.
          This is not implemented. Every NPR access is negotiated.
        </p>
        <p>NLXFER is assserted by writing a '1' to NLXFER.</p>
        <p>NLXFER is negated by:
          <ol>
            <li>Writing a '0' to NLXFER, or</li>
            <li>Asserting <em>KMC11 Master Clear</em> (CSR1[MCLR]), or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI]).</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>0</td>
      <td>NPRRQ</td>
      <td>R/W</td>
      <td align="left">
        <p>NPR Request</p>
        <p>Asserting this bit will start a single NPR transaction. When
          the NPR transaction is completed, this bit will automatically
          clear.
        </p>
      </td>
    </tr>
  </tbody>
</table>

<h3>KMC: MISC Register (KMCMISC)</h3>

<p>
  The MISC Register is an 8-bit register in the KMC11 Microprocessor
  that performs some basic IO. It is not addressable by the KS10 in
  any way.
</p>

<p>The MISC Register is as follows:</p>

<p align="center">
  <img src="images/kmc11/kmc_misc.png"><br>
  <b>KMC: MISC Register (KMCMISC)</b>
</p>

<table border="1" align="center">
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="450">
    <tr>
      <td colspan="4" align="center"><b>KMC: MISC Register (KMCMISC)</b></td>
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
      <td>7</td>
      <td>IRQO</td>
      <td>R/W</td>
      <td align="left">
        <p>Interrupt Request Out</p>
        <p>Asserting this bit creates an interrupt request to the KS10.</p>
        <p>IRQO is asserted by writing a '1' to IRQO.</p>
        <p>IRQO negated when the interrupt is acknowledged.</p>
      </td>
    </tr>
    <tr align="center">
      <td>6</td>
      <td>VECTXXX4</td>
      <td>R/W</td>
      <td align="left">
        <p>This selects between the two interrupt vectors. When this bit is
          asserted, the interrupt vector will be 000544 otherwise the
          interrupt vector will be 000540.</p>
        <p>VECTXXX4 is asserted by writing a '1' to VECTXXX4.</p>
        <p>VECTXXX4 is negated by:
          <ol>
            <li>Writing a '0' to VECTXXX4, or</li>
            <li>Asserting <em>KMC11 Master Clear</em> (CSR1[MCLR]), or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBASTAT[INI]).</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>5</td>
      <td>LAT</td>
      <td>R/W</td>
      <td align="left">
        <p>Latch</p>
        <p>This is just a bit that has no particular purpose</p>
        <p>LAT is asserted by writing a '1' to LAT.</p>
        <p>LAT is negated by:
          <ol>
            <li>Writing a '0' to LAT, or</li>
            <li>Asserting <em>KMC11 Master Clear</em> (CSR1[MCLR]), or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBASTAT[INI]).</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>4</td>
      <td>PGM</br>CLK</td>
      <td>R/W</td>
      <td align="left">
        <p>Retriggerable Timer</p>
        <p>This bit triggers a 50 microsecond re-triggerable timer. When
          triggered, the PGMCLK pin negates and remains negated for 50
          microseconds. If the PGMCLK pin is triggered while the timer is
          active, the timer is reset to 50 microseconds again.
        </p>
        <p>PGMCLK is asserted when:
          <ol>
            <li>The Timer expires, or</li>
            <li>Asserting <em>KMC11 Master Clear</em> (CSR1[MCLR]), or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBASTAT[INI]).</li>
          </ol>
        </p>
        <p>PGMCLK negated by writing a '1' when the timer is inactive.</p>
      </td>
    </tr>
    <tr align="center">
      <td>3-2</td>
      <td>BA[17:16]</td>
      <td>R/W</td>
      <td align="left">
        <p>DMA Read Bus Address 17:16</p>
        <p>These bits provide the upper two bits of the DMA address during
          DMA read transactions.</p>
        <p>These bits are asserted by writing ones.</p>
        <p>These bits is negated by:</p>
        <ol>
          <li>Writing zeros, or</li>
          <li>Asserting <em>KMC11 Master Clear</em> (CSR1[MCLR]), or</li>
          <li>Asserting <em>IO Bridge Clear</em> (UBASTAT[INI]).</li>
        </ol>
      </td>
    </tr>
    <tr align="center">
      <td>1</td>
      <td>ACLO</td>
      <td>R/W</td>
      <td align="left">
        <p>When ACLO is asserted, this indicates that the power is off for
          this device. When ACLO is asserted, the associated UBASR[PWR]
          bit is asserted.
        </p>
        <p>ACLO is asserted by writing a '1' to ACLO.</p>
        <p>ACLO is negated by:
          <ol>
            <li>Writing a '0' to ACLO, or</li>
            <li>Asserting <em>KMC11 Master Clear</em> (CSR1[MCLR]), or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBASTAT[INI]).</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>0</td>
      <td>NXM</td>
      <td>R</td>
      <td align="left">
        <p>Non-existent Memory</p>
        <p>Although the KS10 FPGA implements all memory, NXM will be asserted
          when a DMA access causes an IO Bus Bridge Paging Failure.
        </p>
        <p>NXM is asserted when the DMA operation times out waiting for
          a memory acknowledge.
        </p>
        <p>NXM is negated by:
          <ol>
            <li>Writing a '0' to NXM, or</li>
            <li>Asserting <em>KMC11 Master Clear</em> (CSR1[MCLR]), or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBASTAT[INI]).</li>
          </ol>
        </p>
      </td>
    </tr>
  </tbody>
</table>

<h2>KMC: DSKMA Transcript</h2>

<pre>
  SMMON CMD - DSKMA

  DSKMA DECSYSTEM 2020 KMC11 DIAGNOSTICS
  VERSION 0.1, SV=0.3, CPU#=2020, MCV=130, MCO=470, HO=0, KASW=003740 000000

  TTY SWITCH CONTROL ? - 0,S OR Y <CR> - 0
    SWITCHES = 000000 000000

    MEMORY MAP =
    FROM     TO          SIZE/K
    00000000 03777777       1024


    'COMMAND MODE' IS INDICATED WHEN THE PROGRAM
    TYPES AN "*" AT THE LEFT SIDE OF THE TERMINAL. TO RE-START
    FROM 'COMMAND MODE' TYPE "&".
    TYPE ? TO GET FORMAT ON (TERMINAL),
    OR % TO GET SUMMARY OF CONTROLLER TESTS.

    *%
    TEST.1--*REGISTER ACCESS TEST*
    TEST.2--*KMCSR CLEAR TEST*
    TEST.3--*REGISTER WRITE/DUAL READ TEST*
    TEST.4--*CONTROL STATUS REGISTER WRITE/READ (BIT0) TEST*
    TEST.5--*CONTROL STATUS REGISTER WRITE/READ (BIT1) TEST*
    TEST.6--*CONTROL STATUS REGISTER WRITE/READ (BIT2) TEST*
    TEST.7--*CONTROL STATUS REGISTER WRITE/READ (BIT5) TEST*
    TEST.10--*CONTROL STATUS REGISTER WRITE/READ (BIT6) TEST*
    TEST.11--*CONTROL STATUS REGISTER WRITE/READ (BIT7) TEST*
    TEST.12--*CONTROL STATUS REGISTER WRITE/READ (BIT9) TEST*
    TEST.13--*CONTROL STATUS REGISTER WRITE/READ (BIT11) TEST*
    TEST.14--*CONTROL STATUS REGISTER WRITE/READ (BIT12) TEST*
    TEST.15--*CONTROL OUT REGISTER WRITE/READ (BIT0) TEST*
    TEST.16--*CONTROL OUT REGISTER WRITE/READ (BIT1) TEST*
    TEST.17--*CONTROL OUT REGISTER WRITE/READ (BIT2) TEST*
    TEST.20--*CONTROL OUT REGISTER WRITE/READ (BIT6) TEST*
    TEST.21--*CONTROL OUT REGISTER WRITE/READ (BIT7) TEST*
    TEST.22--*CONTROL OUT REGISTER WRITE/READ (BIT12) TEST*
    TEST.23--*CONTROL OUT REGISTER WRITE/READ (BIT13) TEST*
    TEST.24--*PORT4 FLOATING BITS TEST*
    TEST.25--*PORT6 FLOATING BITS TEST*
    TEST.26--*CONTROL STATUS REGISTERS BYTE ADDRESSING WRITE/DUAL READ TEST*
    TEST.27--*MAINTENANCE INSTRUCTION REGISTER UBACLR TEST*
    TEST.30--*MAINTENANCE INSTRUCTION REGISTER MSTCLR TEST*
    TEST.31--*MICRO-PROCESSOR TEST*
    TEST.32--*MICRO PROCESSOR IBUS* REGISTER 0 WRITE/READ TEST*
    TEST.33--*MICRO PROCESSOR IBUS* REGISTER 2 WRITE/READ TEST*
    TEST.34--*MICRO PROCESSOR IBUS* REGISTER 4 WRITE/READ TEST*
    TEST.35--*MICRO PROCESSOR IBUS* REGISTER 5 WRITE/READ TEST*
    TEST.36--*MICRO PROCESSOR IBUS* REGISTER 10 WRITE/READ TEST*
    TEST.37--*MICRO PROCESSOR IBUS* REGISTER 11 WRITE/READ TEST*
    TEST.40--*MICRO PROCESSOR IBUS REGISTER 0 WRITE/READ TEST*
    TEST.41--*MICRO PROCESSOR IBUS REGISTER 1 WRITE/READ TEST*
    TEST.42--*MICRO PROCESSOR IBUS REGISTER 2 WRITE/READ TEST*
    TEST.43--*MICRO PROCESSOR IBUS REGISTER 3 WRITE/READ TEST*
    TEST.44--*MICRO PROCESSOR IBUS REGISTER 4 WRITE/READ TEST*
    TEST.45--*MICRO PROCESSOR IBUS REGISTER 5 WRITE/READ TEST*
    TEST.46--*MICRO PROCESSOR IBUS REGISTER 6 WRITE/READ TEST*
    TEST.47--*MICRO PROCESSOR IBUS REGISTER 7 WRITE/READ TEST*
    TEST.50--*MICRO PROCESSOR IBUS DUAL ADDRESS TEST*
    TEST.51--*MICRO PROCESSOR BR REGISTER WRITE/READ TEST*
    TEST.52--*SCRATCH PAD WRITE/READ TEST*
    TEST.53--*SCRATCH PAD DUAL ADDRESSING TEST*
    TEST.54--*VECTOR A INTERRUPT TEST*
    TEST.55--*VECTOR B INTERRUPT TEST*
    TEST.56--*HI PRIORITY INTERRUPT TEST*
    TEST.57--*LOW PRIORITY INTERRUPT TEST*
    TEST.60--*DATO NPR TEST*
    TEST.61--*DATI NPR TEST*
    TEST.62--*DATOB NPR TEST*
    TEST.63--*DATIB NPR TEST*
    TEST.64--*RANDOM MEM NPR TEST*
    TEST.65--*DATO TEST OF EA BITS 16 AND 17*
    TEST.66--*DATI TEST OF EA BITS 16 AND 17*
    TEST.67 --*DATI NPR NON-EXISTANT MEMORY TEST*
    TEST.70--*DATO NPR NON-EXISTANT MEMORY TEST*
    TEST.71--*FLOATING 1 MAIN MEMORY TEST*
    TEST.72--*FLOATING ZERO MAIN MEMORY TEST*
    TEST.73--*MAIN MEMORY DUAL ADDRESSING TEST*
    TEST.74--*MAR TEST*
    TEST.75--*ALU C BIT TEST*
    TEST.76--*(B) ALU TEST*
    TEST.77--*(A) ALU TEST*
    TEST.100--*(A+NOT B) ALU TEST*
    TEST.101--*(AB) ALU TEST*
    TEST.102--*(A+B) ALU TEST*
    TEST.103--*(A XOR B) ALU TEST*
    TEST.104--*(A PLUS B) ALU TEST*
    TEST.105--*(2A W/C) ALU TEST*
    TEST.106--*(A-B) ALU TEST*
    TEST.107--*(ADD W/C) ALU TEST*
    TEST.110--*(SUB W/C) ALU TEST*
    TEST.111--*(INC A) ALU TEST*
    TEST.112--*(2A) ALU TEST*
    TEST.113--*(A PLUSC) ALU TEST*
    TEST.114--*(2'S COMP SUB) ALU TEST*
    TEST.115--*(DEC A) ALU TEST*
    TEST.116--*(B) ALU TEST*
    TEST.117--*(A) ALU TEST*
    TEST.120--*(A + NOT B) ALU TEST*
    TEST.121--*(AB) ALU TEST*
    TEST.122--*(A+B) ALU TEST*
    TEST.123--*(A XOR B) ALU TEST*
    TEST.124--*(A PLUS B) ALU TEST*
    TEST.125--*(2A W/C) ALU TEST*
    TEST.126--*(A-B) ALU TEST*
    TEST.127--*(ADD W/C) ALU TEST*
    TEST.130--*(SUB W/C) ALU TEST*
    TEST.131--*(INC A) ALU TEST*
    TEST.132--*(2A) ALU TEST*
    TEST.133--*(A W/C) ALU TEST*
    TEST.134--*(2'S COMP W/C) ALU TEST*
    TEST.135--*(DEC A) ALU TEST*
    TEST.136.--*TEST OF PGM CLOCK BIT*
    TEST.137--*MICRO PROCESSOR NOISE TEST*
    TEST.140--*TEST OF BR RIGHT SHIFT*
    TEST.141--*CRAM TEST OF JUMP(I) ALWAYS*
    TEST.142--*CRAM TEST OF JUMP(I) ON C BIT SET*
    TEST.143--*CRAM TEST OF JUMP(I) ON Z BIT SET*
    TEST.144--*CRAM TEST OF JUMP(I) ON BR0 BIT SET*
    TEST.145--*CRAM TEST OF JUMP(I) ON BR1 BIT SET*
    TEST.146--*CRAM TEST OF JUMP(I) ON BR4 BIT SET*
    TEST.147--*CRAM TEST OF JUMP(I) ON BR7 BIT SET*
    TEST.150--*CRAM TEST OF JUMP(I) ON C BIT SET*
    TEST.151--*CRAM TEST OF JUMP(I) ON Z BIT SET*
    TEST.152--*CRAM TEST OF JUMP(I) ON BR0 BIT SET*
    TEST.153--*CRAM TEST OF JUMP(I) ON BR1 BIT SET*
    TEST.154--*CRAM TEST OF JUMP(I) ON BR4 BIT SET*
    TEST.155--*CRAM TEST OF JUMP(I) ON BR7 BIT SET*



    *A
    STARTTING REGISTER ACCESS & W-R TESTING
    STARTING MICRO PROCESSOR IBUS REG TESTS
    STARTING NPR TESTING
    STARTING MAIN MEMORY TESTING
    STARTING ALU TESTING
    STARTING JUMP(I) TESTING MICRO CODE WILL BE MODIFIED
    END PASS 1.

</pre>

<h2>KMC: Status</h2>

<p>The KMC11 is fully debugged and stable.</p>

<p>The diagnostic status is summarized below:</p>

<pre>
  DIAGNOSTIC                                                         Result
  ------------------------------------------------------------------ ------
  DSKMAA0 DECSYSTEM 2020 KMC11 DIAGNOSTICS                           <span style="color: #00b050">Pass</span>

</pre>
