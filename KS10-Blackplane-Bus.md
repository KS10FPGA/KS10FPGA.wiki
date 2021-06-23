# KS10 Backplane Bus Cycles

The original DEC KS10 used a tri-state bus for the KS10 backplane.   The KS10 FPGA uses a variant of this bus
which is suitable for an FPGA implementation.  It turns out that the operation this bus is wired into the KS10
microcode and significant design changes to this bus would require changes to the KS10 microcode.

The DEC KS10 backplane bus was implemented using a multiplexed address and data protocol. The address and
control information was asserted onto the first of the bus cycles and the data was asserted onto the bus on
a later bus cycle. This has been replaced by design with an independent address bus and data bus. This design
change increases memory bandwidth with a slight increase in the amount of routing resources that the FPGA requires.

Because most FPGAs don’t support tri-state buses, the backplane is more of a logical notion. In actual implementation,
the backplane is more of a big multiplexer than a bus structure.

The KS10 FGPA backplane supports multiple initiators and multiple targets.
The bus is arbitrated on a cycle-by-cycle basis. This simplifies the bus implementation.

The Bus Arbiter Operations are summarized below:

<div>
  <div align="center">
    <table border="1">
      <thead>
        <col width="200">
        <col width="200">
        <col width="200">
        <col width="200">
        <tr>
          <td colspan="4"><p align="center"><strong>Bus Arbiter Operations</strong></p></td>
        </tr>
        <tr>
          <td><p align="center"><strong>Device</strong></p></td>
          <td><p align="center"><strong>Initiator</strong></p></td>
          <td><p align="center"><strong>Target</strong></p></td>
          <td><p align="center"><strong>Priority</strong></p></td>
        </tr>
      </thead>
      <tr>
        <td><p align="center">CPU</p></td>
        <td><p align="center">Yes</p></td>
        <td><p align="center">No</p></td>
        <td><p align="center">Lowest</p></td>
      </tr>
      <tr>
        <td><p align="center">Console</p></td>
        <td><p align="center">YES</p></td>
        <td><p align="center">Yes</p></td>
        <td><p align="center">Middle</p></td>
      </tr>
      <tr>
        <td><p align="center">Memory Controller</p></td>
        <td><p align="center">No</p></td>
        <td><p align="center">Memory Only</p></td>
        <td><p align="center">N/A</p></td>
      </tr>
      <tr>
        <td><p align="center">IO Bridge #1</p></td>
        <td><p align="center">Memory Only</p></td>
        <td><p align="center">Yes</p></td>
        <td><p align="center">Highest</p></td>
      </tr>
      <tr>
        <td><p align="center">IO Bridge #3</p></td>
        <td><p align="center">Memory Only</p></td>
        <td><p align="center">Yes</p></td>
        <td><p align="center">Highest</p></td>
      </tr>
    </table>
  </div>
</div>

A block diagram of the KS10 FPGA illustrating the KS10 Backplane Bus with peripherals installed is shown below:
 
<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/KS10blk.png"></p>
<p align="center">KS10 FPGA Block Diagram</p>

## KS10 Address Bus

The KS10 FPGA address bus contains control flags in the upper bits and address in the lower bits.
Although the control flags aren’t technically part of the address, they are often decoded with the
address and this paradigm nicely simplifies the bus design.

The DEC KS10 uses a slightly different format for the bus control signals than the DEC KS10.  The KS10 FPGA uses
the standard VMA layout for the bus control signals and relies on the Verilog optimizer to remove the unused signals.

The address and control ‘flags’ are defined as follows

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/addrbus.png"></p>
<p align="center">Address Bus Definition</p>

<div>
  <div align="center">
    <table border="1">
      <thead>
        <col width="100">
        <col width="150">
        <col width="150">
        <col width="400">
        <tr>
          <td colspan="4"><p align="center"><strong>Address Flag Definitions</strong></p></td>
        </tr>
        <tr>
          <td><p align="center"><strong>Bit</strong></p></td>
          <td><p align="center"><strong>Mnemonic</strong></p></td>
          <td colspan="2"><p align="center"><strong>Description</strong></p></td>
        </tr>
      </thead>
      <tr>
        <td><p align="center">0</p></td>
        <td><p align="center">USER</p></td>
        <td colspan="2"><p align="left">User Mode<br>This signal probably isn’t useful for anything outside of the CPU.</p></td>
      </tr>
      <tr>
        <td><p align="center">1</p></td>
        <td><p align="center">EXEC</p></td>
        <td colspan="2"><p align="left">Exec Mode<br>Not used. Always zero.</p></td>
      </tr>
      <tr>
        <td><p align="center">2</p></td>
        <td><p align="center">FETCH</p></td>
        <td colspan="2">
          <p align="left">
            Instruction Fetch<br>
            When FETCH is asserted, the CPU is fetching an instruction for potential execution.
          </p>
        </td>
      </tr>
      <tr>
        <td><p align="center">3</p></td>
        <td><p align="center">READ</p></td>
        <td colspan="2">
          <p align="left">
            Read Cycle<br>
            When READ is asserted, this indicates that a read cycle is in progress.
            This may be either a memory read or an IO read.
            See the IO bit below.
          </p>
        </td>
      </tr>
      <tr>
        <td><p align="center">4</p></td>
        <td><p align="center">WRTEST</p></td>
        <td colspan="2">
          <p align="left">
            When WRTEST is asserted, this will create a page fault on a virtual memory page that is not writeable.<br>
            This signal will never be asserted independently of WRITE.
            This signal probably isn’t useful for anything outside of the CPU.
          </p>
        </td>
      </tr>
      <tr>
        <td><p align="center">5</p></td>
        <td><p align="center">WRITE</p></td>
        <td colspan="2">
          <p align="left">
            Write Cycle<br>When asserted, this indicates that a write cycle is in progress.
            This may be either a memory write or an IO write.
            See the IO bit below.
          </p>
        </td>
      </tr>
      <tr>
        <td><p align="center">6</p></td>
        <td><p align="center">EXTENDED</p></td>
        <td colspan="2"><p align="left">Extended Address Cycle<br>This signal probably isn’t useful for anything outside of the CPU.</p></td>
      </tr>
      <tr>
        <td><p align="center">7</p></td>
        <td><p align="center">CACHEINH</p></td>
        <td colspan="2"><p align="left">Cache Inhibit<br>This signal probably isn’t useful for anything outside of the CPU or Cache Controller.</p></td>
      </tr>
      <tr>
        <td><p align="center">8</p></td>
        <td><p align="center">PHYSICAL</p></td>
        <td colspan="2">
          <p align="left">
            Physical Address<br>
            PHYSICAL distinguishes between physical and virtual addresses.<br>
            IO addresses are always PHYSICAL.
          </p>
        </td>
      </tr>
      <tr>
        <td><p align="center">9</p></td>
        <td><p align="center">PREVIOUS</p></td>
        <td colspan="2"><p align="left">VMA Previous Context<br>This signal probably isn’t useful for anything outside of the CPU.</p></td>
      </tr>
      <tr>
        <td><p align="center">10</p></td>
        <td><p align="center">IO</p></td>
        <td colspan="2">
          <p align="left">
            IO Cycle<br>
            When IO  asserted, this indicates an IO Cycle; otherwise it is a Memory Cycle.<br>
            IO Cycles can be wither WORD operations or BYTE operations. See the IOBYTE below.<br>
            The 2SB of the address is used to determine if the even word or odd word is to be accessed.<br>
            IO addressing is described <a href="https://github.com/KS10FPGA/KS10FPGA/wiki/IO-Bus-Bridge#io-addressing">elsewhere in this document.</a>
          </p>
        </td>
      </tr>
      <tr>
        <td rowspan="8"><p align="center">11</p></td>
        <td rowspan="8"><p align="center">WRU</p></td>
        <td colspan="2">
          <p align="left">
            Who Are You<br>
            When an interrupt is detected by the CPU, the CPU asserts the WRU bit and asserts the current interrupt
            priority onto the Address Bus bits 15-17. When this occurs, the UBA that is asserting the interrupt request
            should respond with its identifier listed below on the Data Bus:
          </p>
        </td>
      </tr>
      <tr>
        <td><p align="center"><strong>UBA</strong></p></td>
        <td><p align="center"><strong>IDENTIFIER</strong></p></td>
      </tr>
      <tr>
        <td><p align="center">UBA0</p></td>
        <td><p align="center">36'o000000_400000</p></td>
      </tr>
      <tr>
        <td><p align="center">UBA1</p></td>
        <td><p align="center">36'o000000_200000</p></td>
      </tr>
      <tr>
        <td><p align="center">UBA2</p></td>
        <td><p align="center">36'o000000_100000</p></td>
      </tr>
      <tr>
        <td><p align="center">UBA3</p></td>
        <td><p align="center">36'o000000_040000</p></td>
      </tr>
      <tr>
        <td><p align="center">UBA4</p></td>
        <td><p align="center">36'o000000_020000</p></td>
      </tr>
      <tr>
        <td colspan="2">
          <p align="left">
            If no device responds to this request, the microcode assumes that the CPU's APR has requested the interrupt.<br>
            Although the KS10 only supports 3 or 4 UBA devices (depending on how you count), there is nothing in the microcode
            to limit the IDENTIFIER responses. Therefore if you respond with a IDENTIFIER of 36'o000000_000001, presumably the CPU
            will attempt to get a interrupt vector from UBA15.<br>
            <strong>Note: The WRU Bus Cycle Interrupt Identifier shown on Figure 5-15 (top) of the KS10-Based DECSYSTEM-2020
            Technical Manual (EK-OKS10-TM-002) is incorrect.<strong>
          </p>
        </td>
      </tr>
      <tr>
        <td><p align="center">12</p></td>
        <td><p align="center">VECTOR</p></td>
        <td colspan="2">
          <p align="left">
            Read Interrupt Vector from UBA<br>
            When the CPU is ready to handle and interrupt, the CPU asserts VECTOR and asserts the a UBA device number onto Address Bus bits 14-17.
            The addressed UBA should respond with the 36-bit interrupt vector associated with the device that requested the interrupt on the Data Bus.
          </p>
        </td>
      </tr>
      <tr>
        <td><p align="center">13</p></td>
        <td><p align="center">IOBYTE</p></td>
        <td colspan="2">
          <p align="left">
            IO BYTE<br>
            When IOBYTE is asserted, this indicates that a byte (8-bit object) is being addressed.<br>
            The LSB of the address is used to determine if the high byte or low byte is to be written.  This bit has no effect on read operations.<br>
            IO addressing is described <a href="https://github.com/KS10FPGA/KS10FPGA/wiki/IO-Bus-Bridge#io-addressing">elsewhere in this document.</a>
          </p>
        </td>
       </tr>
     </table>
  </div>
</div>

## KS10 Data Bus

The KS10 FPGA data bus always provides 36-bit data between the source and destination.

## Memory Read and Write Cycles

<p>Memory read cycles are always 36-bit bus cycles with a 20-bit address.</p>

### Memory Read Bus Cycle

<p>Memory Read Cycles always assert READ (bit 3), negate WRITE (bit 5), and negate IO (bit 10).<br>
   If PHYSICAL (bit 8) is asserted, this address refers to a physical address (one of the ACs, for example) instead of a virtual (memory) address.<br>
   If FETCH (bit 2) is asserted, this is an instruction fetch.<br>

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/mem_read_cycle.png"></p>

### Memory Write Bus Cycle

<p>Memory Write Cycles always assert WRITE (bit 5), negate READ (bit 3), and negate IO (bit 10).<br>
   If PHYSICAL (bit 8) is asserted, this address refers to a physical address (one of the ACs, for example) instead of a virtual address (memory).<br>
   If WRTEST (bit 4) is also asserted, the PAGER will also test the address for a non-writable page access violation.</p>

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/mem_write_cycle.png"></p>

## IO Read and Write Bus Cycle

<p>The KS10 FPGA IO Bus is implemented quite a bit different than the DEC KS10 Unibus.
   Whereas the DEC Unibus was limited to 16-bit registers and in some cases 18-bit NPR data (the RH11 is 18-bit),
   the IO Bus in the KS10 FPGA is more like an extension of the KS10 Backplane bus where the 36-bit
   address and a 36-bit data is arbitrated and bridged by the UBA.  
   This greatly increases the bandwidth of the IO operations.<p>

<p>From a hardware point of view, IO Read operations are always 36-bit and can transfer 36-bit data, 16-bit data, or 8-bit data.<br>
   The Memory Status Register (address o100000) is an example of a 36-bit IO register.<br>
   When a 16-bit or 8-bit Unibus register read, the device right justifies the 16-bit data (reads are always 16-bit)
   and pads the upper 20 data bits with zero.
   For 8-bit reads, the CPU microcode masks and shifts the 16-bit data as required to select the proper 8-bit byte.<p>

<p>Similarly, IO Write operations are always 36-bit and can transfer 36-bit data, 16-bit data, or 8-bit data.<br>
   When a 16-bit or 8-bit Unibus register written, the device truncates the upper 20-bits of data and is left with 16-bit, right justified data.
   The IO BYTE bit and the LSB of the address can be used to select either or both byte-lanes for writing.</p>

### Word IO Read Bus Cycle (36-bit or 16-bit)

<p>Word IO Read Cycles always assert READ (bit 3), negate WRITE (bit 5), assert PHYSICAL (bit 8), assert IO (bit 10), and negate IO BYTE (bit 13).<br>
   The hardware register size (and padding) determines whether 36-bit or 16-bit data is read.</p>

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/word_io_read_cycle.png"></p>

### Byte IO Read Bus Cycle

<p>Word IO Read Cycles always assert READ (bit 3), negate WRITE (bit 5), assert PHYSICAL (bit 8), assert IO (bit 10), and assert IO BYTE (bit 13).<br>
   When B is negated (Address bit 35), the low byte is read.<br>
   When B is asserted (Address bit 35), the high byte is read.<p>

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/byte_io_read_cycle.png"></p>

## IO Write Bus Cycle

### Word IO Write Bus Cycle  (36-bit or 16-bit)

<p>Word IO Write Cycles always negate READ (bit 3), assert WRITE (bit 5), assert PHYSICAL (bit 8), assert IO (bit 10), and negate IO BYTE (bit 13).<br>
   The hardware register size determines whether 36-bit or 16-bit data is written.</p>

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/word_io_write_cycle.png"></p>

### Byte IO Write Bus Cycle

<p>Word IO Write Cycles always negate READ (bit 3), assert WRITE (bit 5), assert PHYSICAL (bit 8), assert IO (bit 10), and assert IO BYTE (bit 13).<br>
   When B is negated (Address bit 35), the low byte is written.<br>
   When B is asserted (Address bit 35), the high byte is written.</p>

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/byte_io_write_cycle.png"></p>

## Who Are You (WRU) Bus Cycle

<p>The WRU Cycle is an IO READ bus cycle that to determine which UBA, if any, is currently requesting an interrupt.<br>

<p>WRU Cycles always assert READ (bit 3), negate WRITE (bit 5), assert PHYSICAL (bit 8), assert IO (bit 10), and assert WRU (bit 11).<br>
   The address bits (ADDR[18:0]) are ignored and the requested PI Level is asserted onto PI bits (ADDR[15:17]).</p>

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/wru_cycle.png"></p>

## Interrupt Vector Bus Cycle

<p>Vector Cycles always assert READ (bit 3), negate WRITE (bit 5), assert PHYSICAL (bit 8), assert IO (bit 10), and assert VECT (bit 12).<br>
   The address bits (ADDR[18:0]) are ignored and the requested UBA number is asserted onto UBA # bits (ADDR[14:17]).</p>

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/vector_cycle.png"></p>

# Interrupt Sequence

The interrupt sequence is as follows:
<ol>
  <li>The IO Device asserts one of the Device Interrupt Request (devINTR[7:4]) signals.</li>
  <li>The IO Bus Bridge “ORs” the Device Interrupt Request signals (devINTR[7:4]) from each of the IO Devices together.
      Next the IO Bus Bridge maps the Device Interrupt Request signals to one of the 7 CPU interrupt request priorities
      using the High Priority and Low Priority register settings in the IO Bus Bridge Control and Status Register.
      The CPU Interrupt signals are asserted on the busINTR[1:7] pins of the Backplane Bus.<br>
      See the Priority Interrupt High (PIH) and the Priority Interrupt Low (PIL) bits of the 
      <a href="https://github.com/KS10FPGA/KS10FPGA/wiki/IO-Bus-Bridge#uba-status-register-ubasr"> UBA Status Register (UBACSR)</a>
      for more information on how this interrupt priority mapping occurs.</li>
  <li>The Backplane Bus Arbiter “ORs” together the External Priority Interrupt signals from each of the IO Bus Bridges
      and sends the result to the Priority Interrupt Controller inside CPU.</li>
  <li>The Priority Interrupt Controller inside the CPU selects the highest priority interrupt and interrupts the CPU by
      asserting the “pageFAIL” signal.  The CPU microcode eventually notices that the “pageFAIL” signal is asserted
      and dispatches to the interrupt processing microcode.  There, the CPU issues a Who Are You (WRU) bus cycle with
      the interrupt priority that is being handled.</li>
  <li>All the IO Bus Bridges receive the WRU bus cycle and each IO Bus Bridge compares the interrupt priority associated with
      the WRU with the interrupt priority it may be asserting.  If the priority of the WRU bus cycle matches the priority
      of the IO Bus Bridge, the IO Bus Bridge responds with its WRU identifier response.</li>
      <ol>
        <li>It is possible that more than one IO Bus Bridge is asserting the same interrupt.  If so, the KS10 Backplane
            Bus Arbiter selects the highest priority IO Bus Bridge’s WRU response.<br>
            Note: the lowest UBA number is the highest priority IO Bus Bridge.</li>
        <li>It is also possible that more than one device attached to the IO Bus Bridge is asserting that same interrupt request.
            For the purpose of WRU bus cycle, this is irrelevant. This will be resolved later during the Interrupt Vector Cycle.</li>
      </ol>
      When this occurs, the microcode in the CPU remembers the UBA number associated with the interrupt.
      Note: the WRU identifiers are enumerated in the WIKI section above describing 
      <a href="https://github.com/KS10FPGA/KS10FPGA/wiki/KS10-Blackplane-Bus#ks10-address-bus">Bus Cycles</a>.
  <li>The microcode in the CPU examines the identifier that is received, if any. If no identifier is received, the CPU
      handles the interrupt as an APR interrupt.  If an identifier is received, the CPU performs an Interrupt Vector bus
      cycle which is addressed to the IO Bus Bridge that was associated with the WRU identifier that was arbitrated and
      received by the CPU.</li>
  <li>The addressed IO Bus Bridge arbitrates the the Interrupt Vector bus cycle to the highest priority device that is asserting
      the highest priority interrupt; but note, the interrupt priority selection occurs before the device selection.
      The selected device responds with its associated Interrupt Vector and the IO Bridge forwards the Interrupt Vector back to the CPU.<br>
      The device uses the Interrupt Vector bus cycle as an Interrupt Acknowledge indication.<br>
      Note: as an implementation detail, the timing of the Interrupt Acknowledge with respect to the Interrupt Vector bus cycle is important:
     <ol>
       <li>If the interrupt clears during the Interrupt Vector bus cycle, the interrupt vector will be misread by the microcode.</li>
       <li>If the interrupt clears much after the Interrupt Vector bus cycle is complete, the interrupt will be recognized twice.</li>
     </ol>
     Therefore, it is recommend that IO devices acknowledge that the interrupt (clear the interrupt) immediately
     after the Interrupt Vector bus cycle.</li>
  <li>The CPU software handles the interrupt as described by the KS10 Architecture.</li>
</ol>

