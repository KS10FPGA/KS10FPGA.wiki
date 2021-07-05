The KMC11 is a communications co-processor that is used to off-load DUP11 data
movement tasks from the KS10 to the KMC11.

The KS10 only supports a single KMC11; however, a single KMC11 can manage
several DUP11 Synchronous Serial Interfaces.

The KMC11 Verilog implementation is fully parameterized: the base IO address
and the interrupt vector are controlled by module parameters.

It should be noted that there are two somewhat incompatible versions of the
KMC11: the KMC11A and the KMC11B.  There is a programming manual for the
KMC11A and a set of Engineering prints for the KMC11B. The KS10 diagnostics support the KMC11A.

Between the two sets of documents and the DSKMA diagnostics, you can reverse engineer many of the implementation detail.

These documents are available for download from:

[KMC11 Programmers Manual (AA-5244-TC)](http://bitsavers.org/pdf/dec/unibus/KMC11_ProgMan.pdf)<br>
[KMC11B Field Maintenance Print Set (KMC11-B-1)](http://bitsavers.org/pdf/dec/unibus/MP01118_KMC11B_EngrDrws.pdf)

The KMC11A and the KMC11B are incompatible as follows:

<ul>
  <li>The microcode loading procedure is completely different.  On the KMC11A
    you must load the address and the load the instruction for each instruction.
    On the KMC11B the address will auto-increment after you load an instruction.
    This significantly reduces the time to load microcode.</li>
  <li>The KMC11A supports 1K words of microcode while the KMC11B supports 4K
    words of microcode.</li>
  <li>The KMC11A supports 1K bytes of data memory while the KMC11B supports 4K
    bytes of data memory.</li>
  <li>The KMC11B has additional status registers that can be read at upper
    INBUS* addresses.</li>
</ul>

Note: Only the KMC11A is supported by the KS10 diagnostics and by TOPS-10 and
that is what is implemented.

The KMC11 configuration is illustrated below:

<div>
  <div align="center">
    <table border="1">
      <thead>
        <col width="150">
        <col width="150">
        <col width="150">
        <col width="150">
        <col width="150">
        <tr>
          <td colspan="5"><p align="center"><strong>KMC11 Configuration</strong></p></td>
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
        <td><p align="center">KMC11 #1</p></td>
        <td><p align="center">UBA 3</p></td>
        <td><p align="center">5</p></td>
        <td><p align="center">000540<br>000544</p></td>
        <td><p align="center">760540</p></td>
      </tr>
     </table>
  </div>
</div>

# KMC11 Interface Registers

These registers are visible to the KS10 processor

A summary of KMC11 interface registers is summarized below:

<div>
  <div align="center">
    <table border="1">
      <thead>
        <col width="100">
        <col width="100">
        <col width="100">
        <col width="450">
        <tr>
          <td colspan="5"><p align="center"><strong>KMC11 Register Summary</strong></p></td>
        </tr>
        <tr>
          <td><p align="center"><strong>IO Addr</strong></p></td>
          <td><p align="center"><strong>Register<br>Name</strong></p></td>
          <td><p align="center"><strong>Access</strong></p></td>
          <td><p align="center"><strong>Register Description</strong></p></td>
        </tr>
      </thead>
      <tr>
        <td><p align="center">760540</p></td>
        <td><p align="center">CSR0</p></td>
        <td><p align="center">Byte (R/W)</p></td>
        <td><p>Control and Status Register #0</p></td>
      </tr>
      <tr>
        <td><p align="center">760541</p></td>
        <td><p align="center">CSR1</p></td>
        <td><p align="center">Byte (R/W)</p></td>
        <td><p>Control and Status Register #1</p></td>
      </tr>
      <tr>
        <td><p align="center">760542</p></td>
        <td><p align="center">CSR2</td>
        <td><p align="center">Byte (R/W)</td>
        <td><p>Control and Status Register #2</p></td>
      </tr>
      <tr>
        <td><p align="center">760543</p></td>
        <td><p align="center">CSR3</td>
        <td><p align="center">Byte (R/W)</td>
        <td><p>Control and Status Register #3</p></td>
      </tr>
      <tr>
        <td><p align="center">760544</p></td>
        <td><p align="center">CSR4</td>
        <td><p align="center">Byte (R/W)</td>
        <td><p>Control and Status Register #4</p></td>
      </tr>
      <tr>
        <td><p align="center">760545</p></td>
        <td><p align="center">CSR5</td>
        <td><p align="center">Byte (R/W)</td>
        <td><p>Control and Status Register #5</p></td>
      </tr>
      <tr>
        <td><p align="center">760546</p></td>
        <td><p align="center">CSR6</td>
        <td><p align="center">Byte (R/W)</td>
        <td><p>Control and Status Register #6</p></td>
      </tr>
      <tr>
        <td><p align="center">760547</p></td>
        <td><p align="center">CSR7</td>
        <td><p align="center">Byte (R/W)</td>
        <td><p>Control and Status Register #7</p></td>
      </tr>
    </table>
  </div>
</div>

## KMC11 Control and Status Registers

The KMC11 Control and Status Registers are general purpose registers used for
communications between the KS10 and the KMC11.   These registers are
implemented using multi-port memory so that they can be accessed by the KS10
and by the KMC11.

These registers have no pre-defined purpose and can be used for anything.

These registers are shadowed by a set of Maintenance Registers: specifically
the Maintenance Register, the Maintenance Address Register, and the Maintenance
Instruction Register.   In general, these register are used for loading,
controlling, and executing KMC11 microcode.

These registers are read/write and are byte addressable.

These registers are illustrated below.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/kmc11/kmc_ubaregs.png"></p>
<p align="center">KMC11 Register Set</p>

## KMC11 Maintenance Register

The Maintenance Register is used for loading and controlling the operation of
the KMC11.

The Maintenance Register shadows the CSR1 register which exists in multi-port
memory.  Writes to that Unibus IO address go to both the Maintenance Register
and to the CSR1 register in multi-port memory.  Unibus IO reads return the value
of the Maintenance Register - not CSR1.

That implies that the KMC11 can observe the state of Maintenance Register.  The
KMC11 can modify the value of the value of CSR1 in the multi-port memory, 
but it cannot alter the state of the Maintenance Register.

<div>
  <div align="center">
    <table border="1">
    <thead>
      <col width="100">
      <col width="100">
      <col width="100">
      <col width="450">
      <tr>
        <td style="border: 1pt solid windowtext;" colspan="4" align="center">
          <p><strong>KMC11 Maintenance Register (MAINT) – IO Address 760541</strong></p>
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
        <td><p align="center">RUN</p></td>
        <td><p align="center">R/W</p></td>
        <td>
          <p>RUN</p>
          <p>When RUN is asserted, this causes the KMC11 to execute instructions.</p>
          <p>This bit is asserted by writing a 1.</p>
          <p>This bit is negated by:</p>
          <ol>
            <li>Writing a 0, or</li>
            <li>Asserting KMC11 Master Clear (CSR1[MCLR]), or</li>
            <li>Asserting IO Bridge Clear (UBACSR[INI]).</li>
          </ol>
        </td>
      </tr>
      <tr>
        <td><p align="center">14</p></td>
        <td><p align="center">MCLR</p></td>
        <td><p align="center">W</p></td>
        <td>
          <p>Master Clear</p>
          <p>Asserting Master Clear has the following effect:</p>
          <ol>
            <li>Effects the bits in the Maintenance Register as follows:
              <ol>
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
              <ol>
                <li>Resets VECTXXX4, and</li>
                <li>Resets LAT, and</li>
                <li>Sets PGMCLK, and</li>
                <li>Resets BAI[17:16], and</li>
                <li>Resets ACLO, and</li>
                <li>Resets NXM, and</li>
              </ol>
            <li>Effects the bits in the NPR register as follows:</li>
            <ol>
              <li>BYTEXFER</li>
              <li>NPRO</li>
              <li>BAEI[17:16]</li>
              <li>NLXFER</li>
              <li>NPRRQ</li>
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
          <p>Asserting Master Clear does not alter the following:</p>
          <ol>
            <li>The contents of the Multiport Memory, or</li>
            <li>The Control RAM (CRAM), or</li>
            <li>The Data Memory (MEM), or</li>
            <li>The scratchpad memory (SPR), or</li>
            <li>The state associated with NPR Requests, or</li>
            <li>The state associated with Interrupt Requests.</li>
          </ol>
          <p>MCLR is always read as zero.</p>
        </td>
      </tr>
      <tr>
        <td><p align="center">13</p></td>
        <td><p align="center">CRAMWR</p></td>
        <td><p align="center">W</p></td>
        <td>
          <p>CRAM Write</p>
          <p>This bit is used to write microcode into the Control RAM
            (CRAM).</p>
          <p>When CRAM Write CSR1[CRAMW] is asserted and CSR1[ROMOUT] is
            asserted, the contents of Maintenance Instruction Register is
            loaded into the CRAM at the address specified by Maintenance
            Address Register.</p>
           <p>CRAMWR is always read as zero.</p>
        </td>
      </tr>
      <tr>
        <td><p align="center">12</p></td>
        <td><p align="center">LUSTEP</p></td>
        <td><p align="center">R/W</p></td>
        <td>
          <p>Line Unit Step</p>
          <p>Asserted by writing a '1'.</p>
          <p>Negated by:</p>
          <ol>
            <li>Writing a 0, or</li>
            <li>Asserting KMC11 Master Clear (CSR1[MCLR]), or</li>
            <li>Asserting IO Bridge Clear (UBACSR[INI]).</li>
          </ol>
        </td>
        </td>
      </tr>
      <tr>
        <td><p align="center">11</p></td>
        <td><p align="center">LULOOP</p></td>
        <td><p align="center">R/W</p></td>
        <td>
          <p>Line Unit Loopback</p>
          <p>Negated by:</p>
          <ol>
            <li>Writing a 0, or</li>
            <li>Asserting KMC11 Master Clear (CSR1[MCLR]), or</li>
            <li>Asserting IO Bridge Clear (UBACSR[INI]).</li>
          </ol>
        </td>
      </tr>
      <tr>
        <td><p align="center">10</p></td>
        <td><p align="center">CRAMOUT</p></td>
        <td><p align="center">R/W</p></td>
        <td>
          <p>CRAM Output</p>
          <p>When CRAM Output is negated:</p>
          <ul>
            <li>Reads from SEL 4 return the contents of CSR4/5.</li>
            <li>Reads from SEL 6 return the contents of CSR6/7.</li>
            <li>The NPROD Register provides the data for an NPR output operation.</li>
          </ul>
          <p>When CRAM Output is asserted:</p>
          <ul>
            <li>Reads from SEL 4 return the contents of the Maintenance Address Register.</li>
            <li>Reads from SEL 6 return the contents of the Maintenance Instruction Register.</li>
            <li>The Maintenance Address Register provides the data for an NPR output operation.</li>
          </ul>
          <p>This bit is asserted by writing a 1.
          <p>This bit is negated by:</p>
          <ol>
            <li>Writing a 0, or</li>
            <li>Asserting KMC11 Master Clear (CSR1[MCLR]), or</li>
            <li>Asserting IO Bridge Clear (UBACSR[INI]).</li>
          </ol>
        </td>
      </tr>
      <tr>
        <td><p align="center">9</p></td>
        <td><p align="center">CRAMIN</p></td>
        <td><p align="center">R/W</p></td>
        <td>
          <p>CRAM Input</p>
          <p>When CRAM Input is negated, single-stepped instructions execute the contents of the CRAM at the address pointed-to by the MAR.</p>
          <p>When CRAM Input is asserted, single-stepped instructions execute the contents of the Maintenance Instruction Register.</p>
          <p>This bit is asserted by writing a 1.
          <p>This bit is negated by:</p>
          <ol>
            <li>Writing a 0, or</li>
            <li>Asserting KMC11 Master Clear (CSR1[MCLR]), or</li>
            <li>Asserting IO Bridge Clear (UBACSR[INI]).</li>
          </ol>
          <p>Once the Maintenance Instruction Register is loaded, it can
            either be stored into the CRAM by asserting CRAM Write or executed
            by asserting STEP.</p>
        </td>
      </tr>
      <tr>
        <td><p align="center">8</p></td>
        <td><p align="center">STEP</p></td>
        <td><p align="center">W</p></td>
        <td>
          <p>Single Step Microprocessor</p>
          <p>When asserted, this bit steps the microprocessor through one
            instruction cycle.</p>
          <p>Note: The RUN bit should be negated before executing this control
            function.</p>
          <p>This bit is always read as zero.</p>
        </td>
      </tr>
      </tr>
    </tbody>
    </table>
  </div>
</div>

The microcode is loaded into the KMC11 using the following procedure:
<ol>
  <li>Assert only the CRAMOUT bit in CSR0, then</li>
  <li>Write the CRAM address into Maintenance Address Register (SEL 4), then</li>
  <li>Write the microcode instruction into Maintenance Instruction Register (SEL 6), then</li>
  <li>Assert CRAMWR (leaving CRAMOUT asserted) in CSR0.</li>
  <li>Negate CRAMWR (leaving CRAMOUT asserted) in CSR0.</li>
  <li>Repeat for each word of microcode.</li>
</ol>

The microcode may be verified using the following procedure:
<ol>
  <li>Assert only the CRAMOUT bit in CSR0, then</li>
  <li>Write the CRAM address into Maintenance Address Register (SEL 4), then</li>
  <li>Read data from the Maintenance Instruction Register (SEL 6), then</li>
  <li>Clear CSR0.</li>
  <li>Repeat for each word of microcode.</li>
</ol>

A single microcode instruction may be executed by:
<ol>
  <li>Assert only the CRAMIN bit is CSR0, then</li>
  <li>Write the microcode instruction into Maintenance Instruction Register (SEL 6), then</li>
  <li>Assert STEP (as well as CRAMIN) in CSR0, then</li>
  <li>Negate CRAMIN, CRAMOUT (if asserted), and STEP bits</li>
</ol>

## KMC11 Maintenance Address Register

The Maintenance Address Register is used to load microcode into the KMC11.
Specifically, this register provides the address when microcode is written into the KMC11 Control RAM (CRAM).

From the IO Bus (Unibus) perspective, the Maintenance Address Register shadows CSR4 and CSR5.
Writes to SEL 4 are directed at both the CSRs and the Maintenance Address Register.

When CSR1[CRAMOUT] is negated, reads to SEL 4 return the contents of CSR4 and CSR5.
When CSR1[CRAMOUT] is asserted, reads to SEL 4 return the contents of the Maintenance Address Register.

<div>
  <div align="center">
    <table border="1">
    <thead>
      <col width="100">
      <col width="100">
      <col width="100">
      <col width="450">
      <tr>
        <td style="border: 1pt solid windowtext;" colspan="4" align="center">
          <p><strong>KMC11 Maintenance Address Register – IO Address 760544</strong></p>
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
        <td><p align="center">15-12</p></td>
        <td><p align="center">-</p></td>
        <td><p align="center">R</p></td>
        <td>
          <p>Reserved</p>
          <p>Writes ignored</p>
          <p>Always read as zero.</p>
        </td>
      </tr>
      <tr>
        <td><p align="center">11-0</p></td>
        <td><p align="center">ADDR</p></td>
        <td><p align="center">R/W</p></td>
        <td>
          <p>Control RAM Address</p>
          <p>These bits are set by writing ones.
          <p>This bits are cleared by:</p>
          <ol>
            <li>Writing zeros, or</li>
            <li>Asserting KMC11 Master Clear (CSR1[MCLR]), or</li>
            <li>Asserting IO Bridge Clear (UBACSR[INI]).</li>
          </ol>
        </td>
      </tr>
    </tbody>
    </table>
  </div>
</div>

## KMC11 Maintenance Instruction Register

The Maintenance Instruction Register is used to load microcode into the KMC11.
Also, the KMC11 can execute a single instruction placed into this register.

From the IO Bus (Unibus) perspective, the Maintenance Instruction Register shadows CSR6 and CSR7.
Writes to SEL6 are directed at both the CSRs and the Maintenance Address Register.

When CSR1[CRAMOUT] is negated, reads to SEL6 return the contents of CSR6 and CSR7.
When CSR1[CRAMOUT] is asserted, reads to SEL6 return the contents of the Maintenance Instruction Register.  

<div>
  <div align="center">
    <table border="1">
    <thead>
      <col width="100">
      <col width="100">
      <col width="100">
      <col width="450">
      <tr>
        <td style="border: 1pt solid windowtext;" colspan="4" align="center">
          <p><strong>KMC11 Maintenance Instruction Register – IO Address 760546</strong></p>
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
        <td><p align="center">15-0</p></td>
        <td><p align="center">INST</p></td>
        <td><p align="center">R/W</p></td>
        <td>
          <p>Instruction</p>
          <p>These bits is set by writing a ones.
          <p>This bit is cleared by:</p>
          <ol>
            <li>Writing zeros, or</li>
            <li>Asserting KMC11 Master Clear (CSR1[MCLR]), or</li>
            <li>Asserting IO Bridge Clear (UBACSR[INI]).</li>
          </ol>
        </td>
      </tr>
    </tbody>
    </table>
  </div>
</div>

# KMC11 Microprocessor Registers

The following registers are visible from the KMC11 and may or may not be visible to the KS10 depending on the register.

## KMC11 NPR Input Data (NPRID) Register

## KMC11 NPR Output Data (NPROD) Register

## KMC11 NPR Input Address (NPRIA) Register

## KMC11 NPR Output Address (NPROA) Register

## KMC11 CSR0 Register

## KMC11 CSR1 Register

## KMC11 CSR2 Register

## KMC11 CSR3 Register

## KMC11 CSR4 Register

## KMC11 CSR5 Register

## KMC11 CSR6 Register

## KMC11 CSR7 Register

## KMC11 NPR Control Register

The NPR Control Register is an 8-bit register in the KMC11 Microprocessor that performs some basic IO.  It is not addressable by the KS10 in any way.

The NPR Control Register is as follows:

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/kmc11/kmc_nprc.png"></p>
<p align="center">KMC11 NPR Control Register (NPRC)</p>

<div>
  <div align="center">
    <table border="1">
    <thead>
      <col width="100">
      <col width="100">
      <col width="100">
      <col width="450">
      <tr>
        <td colspan="4" align="center"><strong>KMC11 NPR Control Register (NPRC)</strong></td>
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
        <td><p align="center">7</p></td>
        <td><p align="center">BYTEXFER</p></td>
        <td><p align="center">R/W</p></td>
        <td>
          <p>Byte Transfer</p>
          <p>Asserting this bit causes the DMA to do byte transfers; otherwise
            the DMA will do word transfers.</p>
          <p>This bit is set by writing a 1.</p>
          <ol>
            <li>Writing a 0, or</li>
            <li>Asserting KMC11 Master Clear (CSR1[MCLR]), or</li>
            <li>Asserting IO Bridge Clear (UBACSR[INI]).</li>
          </ol>
        </td>
      </tr>
      <tr>
        <td><p align="center">6</p></td>
        <td><p align="center">MAR[10]</p></td>
        <td><p align="center">R</p></td>
        <td>
          <p>MAR[10]</p>
          <p>This provides access to the Memory Address Register bit 10.</p>
          <p>The KMC11 provides 1K of memory.  This bit is set when the memory
            address increments (overflows) from the top of memory to the
            bottom of memory.</p>
          <p>Writes ignored.</p>
          <p>Some documents 
        </td>
      </tr>
      <tr>
        <td><p align="center">5</p></td>
        <td><p align="center">MAR[8]</p></td>
        <td><p align="center">R</p></td>
        <td>
          <p>MAR[8]</p>
          <p>This provides access to the Memory Address Register bit 8.</p>
          <p>The memory address is segmented into 4x 256 byte pages.  This bit
            is located at the page boundary.  This is useful because the
            address increment can increment the page.</p>
          <p>Writes ignored.</p>
        </td>
      </tr>
      <tr>
        <td><p align="center">4</p></td>
        <td><p align="center">NPRO</p></td>
        <td><p align="center">R/W</p></td>
        <td>
          <p>DMA Out</p>
          <p>When NPRO is asserted and NPRQ is asserted, the KMC11 will perform
            a DMA write operation. When NPRO is negated and NPRQ is asserted,
            the KMC11 will perform a DMA read operation.</p>
          <p></p>
          <p></p>
          <p>This bit is set by writing a 1.</p>
          <p>This bit is cleared by:</p>
          <ol>
            <li>Writing a 0, or</li>
            <li>Asserting KMC11 Master Clear (CSR1[MCLR]), or</li>
            <li>Asserting IO Bridge Clear (UBACSR[INI]).</li>
          </ol>
        </td>
      </tr>
      <tr>
        <td><p align="center">3-2</p></td>
        <td><p align="center">BAEI[17:16]</p></td>
        <td><p align="center">R/W</p></td>
        <td>
          <p>Base Address Extension for DMA Reads (Bits 17:16)</p>
          <p>These bits provide the upper two bits of the DMA address during
            DMA read transactions.</p>
          <p>These bits are set by writing a ones.</p>
          <p>These bits are cleared by:</p>
          <ol>
            <li>Writing a zeros, or</li>
            <li>Asserting KMC11 Master Clear (CSR1[MCLR]), or</li>
            <li>Asserting IO Bridge Clear (UBACSR[INI]).</li>
        </td>
      </tr>
      <tr>
        <td><p align="center">1</p></td>
        <td><p align="center">NLXFER</p></td>
        <td><p align="center">R/W</p></td>
        <td>
          <p>Not Last Transfer</p>
          <p>This bit allows multiple DMA transactions to occur without
            renegotiating for access to the KS10 Backplane Bus.  This is not
            implemented.  Every DMA access is negotiated.</p>
          <p></p>
          <p></p>
          <p>This bit is set by writing a 1.</p>
          <p>This bit is cleared by:</p>
          <ol>
            <li>Writing a 0, or</li>
            <li>Asserting KMC11 Master Clear (CSR1[MCLR]), or</li>
            <li>Asserting IO Bridge Clear (UBACSR[INI]).</li>
          </ol>
        </td>
      </tr>
      <tr>
        <td><p align="center">0</p></td>
        <td><p align="center">NPRRQ</p></td>
        <td><p align="center">R/W</p></td>
        <td>
          <p>DMA Request</p>
          <p>Asserting this bit will start a DMA transaction.  When the DMA
            transaction is completed, this bit will automatically clear.</p>
        </td>
      </tr>
    </tbody>
    </table>
  </div>
</div>

## KMC11 MISC Register

The MISC Register is an 8-bit register in the KMC11 Microprocessor that performs some basic IO.  It is not addressable by the KS10 in any way.

The MISC Register is as follows:

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/kmc11/kmc_misc.png"></p>
<p align="center">KMC11 MISC Register (MISC)</p>
<div>
  <div align="center">
    <table border="1">
    <thead>
      <col width="100">
      <col width="100">
      <col width="100">
      <col width="450">
      <tr>
        <td colspan="4" align="center"><p><strong>KMC11 MISC Register (MISC)</strong></p></td>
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
        <td><p align="center">7</p></td>
        <td><p align="center">IRQO</p></td>
        <td><p align="center">R/W</p></td>
        <td>
          <p>Interrupt Request Out</p>
          <p>Asserting this bit creates an interrupt request to the KS10.</p>
          <p>This bit is set by writing a 1.</p>
          <p>This bit is cleared when the interrupt is acknowledged.</p>
        </td>
      </tr>
      <tr>
        <td><p align="center">6</p></td>
        <td><p align="center">VECTXXX4</p></td>
        <td><p align="center">R/W</p></td>
        <td>
          <p>This selects between the two interrupt vectors.  When this bit is
            asserted, the interrupt vector will be 000544 otherwise the
            interrupt vector will be 000540.</p>
          <p>This bit is set by writing a 1.</p>
          <p>This bit is cleared by:</p>
          <ol>
            <li>Writing a 0, or</li>
            <li>Asserting KMC11 Master Clear(CSR1[MCLR]), or</li>
            <li>Asserting IO Bridge Clear (UBASTAT[INI]).</li>
          </ol>
        </td>
      </tr>
      <tr>
        <td><p align="center">5</p></td>
        <td><p align="center">LAT</p></td>
        <td><p align="center">R/W</p></td>
        <td>
          <p>Latch</p>
          <p>This is just a bit that has no particular purpose</p>
          <p>This bit is set by writing a 1.</p>
          <p>This bit is cleared by:</p>
          <ol>
            <li>Writing a 0, or</li>
            <li>Asserting KMC11 Master Clear(CSR1[MCLR]), or</li>
            <li>Asserting IO Bridge Clear (UBASTAT[INI]).</li>
          </ol>
        </td>
      </tr>
      <tr>
        <td><p align="center">4</p></td>
        <td><p align="center">PGM</br>CLK</p></td>
        <td><p align="center">R/W</p></td>
        <td>
          <p>Retriggerable Timer</p>
          <p>This bit triggers a 50 microsecond re-triggerable timer.  When
            triggered, the PGMCLK pin negates and remains negated for 50
            microseconds.  If the PGMCLK pin is triggered while the timer is
            active, the timer is reset to 50 microseconds again.</p>
          <p>This bit is set when:</p>
          <ol>
            <li>The Timer expires, or</li>
            <li>Asserting KMC11 Master Clear(CSR1[MCLR]), or</li>
            <li>Asserting IO Bridge Clear (UBASTAT[INI]).</li>
          </ol>
          <p>This bit is cleared by asserting this bit when the timer is
            inactive.</p>
        </td>
      </tr>
      <tr>
        <td><p align="center">3-2</p></td>
        <td><p align="center">BA[17:16]</p></td>
        <td><p align="center">R/W</p></td>
        <td>
          <p>DMA Read Bus Address 17:16</p>
          <p>These bits provide the upper two bits of the DMA address during
            DMA read transactions.</p>
          <p>These bits are set by writing ones.</p>
          <p>These bits is cleared by:</p>
          <ol>
            <li>Writing zeros, or</li>
            <li>Asserting KMC11 Master Clear(CSR1[MCLR]), or</li>
            <li>Asserting IO Bridge Clear (UBASTAT[INI]).</li>
          </ol>
        </td>
      </tr>
      <tr>
        <td><p align="center">1</p></td>
        <td><p align="center">ACLO</p></td>
        <td><p align="center">R/W</p></td>
        <td>
          <p>When asserted this forces a Power Fail condition to the KS10 CPU.
            This is not implemented.</p>
          <p>This bit is set by writing a 1.</p>
          <p>This bit is cleared by:</p>
          <ol>
            <li>Writing a 0, or</li>
            <li>Asserting KMC11 Master Clear(CSR1[MCLR]), or</li>
            <li>Asserting IO Bridge Clear (UBASTAT[INI]).</li>
          </ol>
        </td>
      </tr>
      <tr>
        <td><p align="center">0</p></td>
        <td><p align="center">NXM</p></td>
        <td><p align="center">R</p></td>
        <td>
          <p>Non-existent Memory</p>
          <p>Although the KS10 FPGA implements all memory, NXM will be asserted
             when a DMA access causes an IO Bus Bridge Paging Failure.</p>
          <p>This bit is asserted when the DMA operation times out waiting for
             a memory acknowledge.<\p>
          <p>This bit is cleared by:</p>
          <ol>
            <li>Writing a 0, or</li>
            <li>Asserting KMC11 Master Clear(CSR1[MCLR]), or</li>
            <li>Asserting IO Bridge Clear (UBASTAT[INI]).</li>
        </td>
      </tr>
    </tbody>
    </table>
  </div>
</div>


# DSKMA Transcript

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

# KMC11 Status

The KMC11 is under development and is not stable.  There are issues with the
way that interrupts work.

The diagnostic status is summarized below:

<pre>
                           DIAGNOSTIC                              Result
------------------------------------------------------------------ ------
DSKMAA0 DECSYSTEM 2020 KMC11 DIAGNOSTICS                           Pass 

</pre>