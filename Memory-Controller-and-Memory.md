# The DEC KS10 Implementation
The KS10 had a memory controller card plus a maximum of 8 memory cards slots where each DEC memory card provided maximum of 64 MW of memory – for a total of 512 KW of memory.  The memory cards used 16kx1 dynamic RAM chips.

The DEC part number for the Memory Controller was M8618 and is designated as MMC on the schematics.  The DEC part number for the MOS Memory Array was M8629 and is designated as MMA on the schematics.

# The KS10 FPGA Implementation
The evaluation board includes a single Cypress Semiconductor CY7C1460AV33 1 MW x 36 Synchronous Static RAM (SSRAM) memory device. SSRAM was chosen for the first implementation because it is a single chip, is very fast (166 MHz) which eliminate the need for the cache, and provides a simple interface to the FPGA. Cypress Semiconductor also provides a very accurate simulation model which has been incorporated into the testbench.

Why provide 1 MW of memory when the KS10 was limited to 512 KW of memory? It is common folklore that the KS10 was architecturally limited to 512 KW of memory. This is not true. This was either a memory technology limitation or a marketing limitation but was not an architectural limitation.  The KS10 internal memory address paths have always supported 20-bit addressing.

Because the SSRAM memory has a 2 stage pipeline, the memory controller and SSRAM operates at four times the CPU clock rate. This hides the memory pipeline from the CPU and creates the illusion that memory reads and memory writes complete in a single CPU clock cycle.

# Memory Controller

The KS10 FPGA Memory Controller attempts to be fully compatible with the DEC KS10 Memory Controller.  Whereas the DEC KS10 Memory Controller interfaces to multiple boards utilizing dynamic MOS memory, the KS10 FPGA Memory Controller interfaces to a single Pipelined SSRAM device.

## Memory Status Register

The Memory Status Register is a 36-bit IO register located at IO Address o100000.   The Memory Status Register in the DEC KS10 provides status information about KS10 memory status.

The KS10 FPGA does not require or support memory Error Detection and Correction (EDAC).  The Memory Status Register bits are implemented as required to be compatible with a real KS10 but none of the underlying functionality is implemented. 

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/mem/msr_read.png"/></p>
<p align="center">Memory Status Register (Read)</p>

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/mem/msr_write.png"/></p>
<p align="center">Memory Status Register (Write)</p>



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
          <p><strong>Memory Status Register Definitions</strong></p>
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
        <td><p align="center">0</p></td>
        <td><p align="center">EH</p></td>
        <td><p align="center">R/p></td>
        <td>
          <p>Error Hold</p>
          <p>Not implemented.</p>
          <p>Always read as zero.</p>
          <p>Writes are ignored.</p>
        </td>
      </tr>
      <tr>
        <td><p align="center">1</p></td>
        <td><p align="center">UE</p></td>
        <td><p align="center">R/p></td>
        <td>
          <p>Uncorrectable Read Error (aka BAD DATA)</p>
          <p>Not implemented.</p>
          <p>Always read as zero.</p>
          <p>Writes are ignored.</p>
        </td>
      </tr>
      <tr>
        <td><p align="center">2</p></td>
        <td><p align="center">RE</p></td>
        <td><p align="center">R/p></td>
        <td>
          <p>Refresh Error</p>
          <p>Not implemented.</p>
          <p>Always read as zero.</p>
          <p>Writes are ignored.</p>
        </td>
      </tr>
      <tr>
        <td><p align="center">3</p></td>
        <td><p align="center">PE</p></td>
        <td><p align="center">R/W</p></td>
        <td>
          <p>Parity Error</p>
          <p>Not implemented.</p>
          <p>Modified by program write.</p>
        </td>
      </tr>
      <tr>
        <td><p align="center">4</p></td>
        <td><p align="center">EE</p></td>
        <td><p align="center">R</p></td>
        <td>
          <p>ECC Enable</p>
          <p>Not implemented.</p>
          <p>Reads back inverse value set by write to bit ECC Disable bit. See ECC Disable bit (bit 35).</p>
          <p>Writes are ignored.</p>
        </td>
      </tr>
      <tr>
        <td><p align="center">5:11</p></td>
        <td><p align="center">ECC</p></td>
        <td><p align="center">R</p></td>
        <td>
          <p>ECC Syndrome</p>
          <p>Not implemented.</p>
          <p>Always read as zero.</p>
          <p>Writes are ignored.</p>
        </td>
      </tr>
      <tr>
        <td><p align="center">12</p></td>
        <td><p align="center">PF</p></td>
        <td><p align="center">R</p></td>
        <td>
          <p>Power Fail</p>
          <p>Not implemented.</p>
          <p>Initialized to 1 at power-up.</p>
          <p>Modified by program write.</p>
        </td>
      </tr>
      <tr>
        <td><p align="center">14:35</p></td>
        <td><p align="center">ERA</p></td>
        <td><p align="center">R</p></td>
        <td>
          <p>Error Read Address</p>
          <p>Provides the address of the last ECC error.</p>
          <p>Not implemented.</p>
          <p>Always read as zero.</p>
          <p>Writes are ignored.</p>
        </td>
      </tr>
      <tr>
        <td><p align="center">28:34</p></td>
        <td><p align="center">FCB</p></td>
        <td><p align="center">W</p></td>
        <td>
          <p>Force Check Bits</p>
          <p>Provides the address of the last ECC error.</p>
          <p>Not implemented.</p>
          <p>Read as part of Error Read Address.</p>
          <p>Writes are ignored.</p>
        </td>
      </tr>
      <tr>
        <td><p align="center">35</p></td>
        <td><p align="center">ED</p></td>
        <td><p align="center">W</p></td>
        <td>
          <p>ECC Disable</p>
          <p>Writing a zero sets the ECC Enable bit (bit 4).</p>
          <p>Writing a one clears the ECC Enable bit (bit 4).</p>
          <p>Read as part of Error Read Address.</p>
          <p>Writes are ignored.</p>
        </td>
      </tr>
    </tbody>
    </table>
  </div>
</div>

## SSRAM Memory Interface

For now, the KS10 Memory Interface is design to accommodate a Cypress CY7C1460AV33 - 1M x 36 NoBL Pipelined Synchronous Static RAM (SSRAM).  This memory has a 2 stage pipeline between the address signals and the memory array.   

The device is capable of operating at a 166 MHz clock rate.

Because the memory device has a 2 stage pipeline, portions of the memory controller operate at four times the CPU clock rate. This creates the illusion that memory reads and memory writes complete in a single CPU clock cycle.
For writes operations the write enable signal (ssramWE_N) is asserted at the beginning (rising edge) of T2.  The SSRAM device registers the address (ssramADDR[0:19]) and data (ssramDATA[0:35]) on the rising edge of the SSRAM Clock (ssramCLK).  The write operation actually completes two clock cycles later at the beginning (rising edge) of T4.  The address and data buses are generally unstable or contain the previous address and data during T1.   

The memWRITE signal controls the SSRAM data bus interface direction. If the memWRITE signal is asserted, the FPGA assertes the busDATAI[0:35] signals onto the SSRAM data bus. If the memWRITE signal is negated, the FPGA tristates SSRAM data bus and the SSRAM data may be read from the SSRAM device.

The design currently supports 36-bit wide memory but could accommodate an 18-bit wide memory with a two word burst.  Using 18-bit wide memory would save pins and not impact performance.

### SSRAM Read Cycle

For read operations the output enable signal (ssramOE_N) is always asserted.   In this mode, the SSRAM device will configure the direction of the SSRAM data bus based on the operation of the write enable signal (ssramWE_N).  The data bus will be an output from the SSRAM except for two clock cycles after the write enable signal is asserted.
For reads, the address is sampled continuously but the memory device is enabled only in T4.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/mem/ssram_read.png"/></p>
<p align="center">SSRAM Read Cycle</p>

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/mem/ssram_read_timing.png"/></p>
<p align="center">SSRAM Read Cycle Timing Parameters</p>

### SSRAM Write Cycle

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/mem/ssram_write.png"/></p>
<p align="center">SSRAM Write Cycle</p>

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/mem/ssram_write_timing.png"/></p>
<p align="center">SSRAM Write Cycle Timing Parameters</p>

## Status

The Memory Controller and Memory is stable with no known deficiencies.

The diagnostic status of the KS10 memory controller (and memory) is summarized below:

<pre>
                           DIAGNOSTIC                            SIM   TARGET
---------------------------------------------------------------- ----   ----
DSMMAB0 DECSYSTEM 2020 KS10 1024K MEM DIAG . . . . . . . . . . . <span style="color: #ff0000">Pass</span>   <span style="color: #00b050">Pass</span>
DSMMBA0 DECSYSTEM 2020 BLT/FLOATING 1-0 MEMORY EXERCISER TEST  . <span style="color: #ff0000">Pass</span>   <span style="color: #00b050">Pass</span>
DSMMCB0 DECSYSTEM 2020 FAST AC DIAGNOSTIC  . . . . . . . . . . . <span style="color: #ff0000">Pass</span>   <span style="color: #00b050">Pass</span>
DSMMDC0 DECSYSTEM 2020 MEM DIAG  . . . . . . . . . . . . . . . . <span style="color: #ff0000">Pass</span>   <span style="color: #00b050">Pass</span>
</pre>