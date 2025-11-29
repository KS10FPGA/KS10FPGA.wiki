<h1>BUS: KS10 Backplane Bus Cycles</h1>

<p>
  The original DEC KS10 used a tri-state bus for the KS10 backplane.
  The KS10 FPGA uses a variant of this bus which is suitable for an
  FPGA implementation.
  It turns out that the operation this bus is wired into the KS10
  microcode and significant design changes to this bus would require
  changes to the KS10 microcode.
</p>

<p>
  The DEC KS10 backplane bus was implemented using a multiplexed
  address and data protocol.
  The address and control information was asserted onto the first of the
  bus cycles and the data was asserted onto the bus on a later bus cycle.
  This has been replaced by design with an independent address bus and
  data bus.
  This design change increases memory bandwidth with a slight increase
  in the amount of routing resources that the FPGA requires.
</p>

<p>
  Because most FPGAs don’t support tri-state buses, the backplane is
  more of a logical notion.
  In actual implementation,the backplane is more of a big multiplexer
  than a bus structure.
</p>

<p>
  The KS10 FGPA backplane supports multiple initiators and multiple
  targets.
  The bus is arbitrated on a cycle-by-cycle basis.
  This simplifies the bus implementation.
</p>

<p>BUS: The Bus Arbiter Operations are summarized below:</p>

<table border="1">
  <thead>
    <col width="200">
    <col width="200">
    <col width="200">
    <col width="200">
    <tr>
      <td colspan="4"><p align="center"><b>BUS: KS10 Bus Arbiter Operations</b></p></td>
    </tr>
    <tr>
      <th>Device</th>
      <th>Initiator</th>
      <th>Target</th>
      <th>Priority</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>CPU</td>
      <td>Yes</td>
      <td>No</td>
      <td>Lowest</td>
    </tr>
    <tr align="center">
      <td>Console</td>
      <td>Yes</td>
      <td>Yes</td>
      <td>Middle</td>
    </tr>
    <tr align="center">
      <td>Memory Controller</td>
      <td>No</td>
      <td>Memory Only</td>
      <td>N/A</td>
    </tr>
    <tr align="center">
      <td>IO Bridge #1</td>
      <td>Yes</td>
      <td>Yes</td>
      <td>Highest</td>
    </tr>
    <tr align="center">
      <td>IO Bridge #3</td>
      <td>Yes</td>
      <td>Yes</td>
      <td>Highest</td>
    </tr>
    <tr align="center">
      <td>IO Bridge #4</td>
      <td>Yes</td>
      <td>Yes</td>
      <td>Highest</td>
    </tr>
  </tbody>
</table>

<p>
  A block diagram of the KS10 FPGA illustrating the KS10 Backplane Bus
  with peripherals installed is shown below:
<p>

<p align="center">
  <img src="images/ks10blk.png"><br>
  <b>BUS: KS10 FPGA Block Diagram</b>
</p>

<h2>BUS: KS10 Address Bus</h2>

<p>
  The KS10 FPGA address bus contains control flags in the upper bits
  and address in the lower bits.
  Although the control flags aren’t technically part of the address,
  they are often decoded with the address and this paradigm nicely
  simplifies the bus design.
</p>

<p>
  The DEC KS10 uses a slightly different format for the bus control
  signals than the DEC KS10.
  The KS10 FPGA uses the standard VMA layout for the bus control
  signals and relies on the Verilog optimizer to remove the unused signals.
</p>

<p>
  The address and control ‘flags’ are defined as follows:</p>

<p align="center">
  <img src="images/addrbus.png"><br>
  <b>BUS: KS10 Address Bus Definition</b>
</p>

<table border="1">
  <thead>
    <col width="100">
    <col width="150">
    <col width="150">
    <col width="400">
    <tr>
      <td colspan="4"><p align="center"><b>BUS: KS10 Address Flag Definitions</b></p></td>
    </tr>
    <tr>
      <th>Bit</th>
      <th>Mnemonic</th>
      <th colspan="2">Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>0</td>
      <td>USER</td>
      <td colspan="2" align="left">
        <p>User Mode</p>
        <p>This signal probably isn’t useful for anything outside
          of the CPU.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>1</td>
      <td>EXEC</td>
      <td colspan="2" align="left">
        <p>Exec Mode</p>
        <p>Not used. Always zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>2</td>
      <td>FETCH</td>
      <td colspan="2" align="left">
        <p>Instruction Fetch</p>
        <p>When FETCH is asserted, the CPU is fetching an instruction
          for potential execution. Note: Some instructions are
          pre-fetched and not executed.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>3</td>
      <td>READ</td>
      <td colspan="2" align="left">
        <p>Read Cycle</p>
        <p>When READ is asserted, this indicates that a read cycle
          is in progress.
        <p>This may be either a memory read or an IO read.</p>
        <p>See the IO bit below.</p>
      </td>
    </tr>
    <tr align="center">
      <td>4</td>
      <td>WRTEST</td>
      <td colspan="2" align="left">
        <p>Write Test</p>
        <p>When WRTEST is asserted, this will create a page fault
          on a virtual memory page that is not writeable.
        </p>
        <p>This signal will never be asserted independently of WRITE.</p>
        <p>This signal probably isn’t useful for anything outside
          of the CPU.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>5</td>
      <td>WRITE</td>
      <td colspan="2" align="left">
        <p>Write Cycle</p>
        <p>When asserted, this indicates that a write cycle is in progress.
        <p>This may be either a memory write or an IO write.</p>
        <p>See the IO bit below.</p>
      </td>
    </tr>
    <tr align="center">
      <td>6</td>
      <td>EXTENDED</td>
      <td colspan="2" align="left">
        <p>Extended Address Cycle</p>
        <p>This signal probably isn’t useful for anything outside of
          the CPU.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>7</td>
      <td>CACHEINH</td>
      <td colspan="2" align="left">
        <p>Cache Inhibit</p>
        <p>This signal probably isn’t useful for anything outside of
          the CPU or Cache Controller.
      </p>
      </td>
    </tr>
    <tr align="center">
      <td>8</td>
      <td>PHYSICAL</td>
      <td colspan="2" align="left">
        <p>Physical Address</p>
        <p>PHYSICAL distinguishes between physical and virtual addresses.</p>
        <p>IO addresses are always PHYSICAL.</p>
      </td>
    </tr>
    <tr align="center">
      <td>9</td>
      <td>PREVIOUS</td>
      <td colspan="2" align="left">
        <p>VMA Previous Context</p>
        <p>This signal probably isn’t useful for anything outside
          of the CPU.
      </p>
      </td>
    </tr>
    <tr align="center">
      <td>10</td>
      <td>IO</td>
      <td colspan="2" align="left">
        <p>IO Cycle</p>
        <p>When IO is asserted, this indicates an IO Cycle;
          otherwise it is a Memory Cycle.
        </p>
        <p>IO Cycles can be wither WORD operations or BYTE operations.</p>
        <p>See the IOBYTE below.</p>
      </td>
    </tr>
    <tr align="center">
      <td rowspan="8">11</td>
      <td rowspan="8">WRU</td>
      <td colspan="2" align="left">
        <p>Who Are You</p>
        <p>When an interrupt is detected by the CPU, the CPU asserts the
          WRU bit and asserts the current interrupt priority onto the
          Address Bus bits 15-17.
          When this occurs, the UBA that is asserting the interrupt request
          should respond with its identifier listed below on the Data Bus:
        </p>
      </td>
    </tr>
    <tr align="center">
      <td><b>UBA</b></td>
      <td><b>IDENTIFIER</b></td>
    </tr>
    <tr align="center">
      <td>UBA0</td>
      <td align="left">36'o000000_400000</td>
    </tr>
    <tr align="center">
      <td>UBA1</td>
      <td align="left">36'o000000_200000</td>
    </tr>
    <tr align="center">
      <td>UBA2</td>
      <td align="left">36'o000000_100000</td>
    </tr>
    <tr align="center">
      <td>UBA3</td>
      <td align="left">36'o000000_040000</td>
    </tr>
    <tr align="center">
      <td>UBA4</td>
      <td align="left">36'o000000_020000</td>
    </tr>
    <tr align="center">
      <td colspan="2" align="left">
        <p>If no device responds to this request, the microcode assumes
          that the CPU's APR has requested the interrupt.</p>
        <p>Although the KS10 only supports 3 or 4 UBA devices (depending
          on how you count), there is nothing in the microcode to
          limit the IDENTIFIER responses.
          Therefore if you respond with a IDENTIFIER of 36'o000000_000001,
          presumably the CPU will attempt to get a interrupt vector
          from UBA15.</p>
        <b>Note: The WRU Bus Cycle Interrupt Identifier shown on
          Figure 5-15 (top) of the KS10-Based DECSYSTEM-2020
          Technical Manual (EK-OKS10-TM-002) is incorrect.
        </b>
      </td>
    </tr>
    <tr align="center">
      <td>12</td>
      <td>VECTOR</td>
      <td colspan="2" align="left">
        <p>Read Interrupt Vector from UBA</p>
        <p>When the CPU is ready to handle and interrupt, the CPU
          asserts VECTOR and asserts the a UBA device number onto
          Address Bus bits 14-17.
          The addressed UBA should respond with the 36-bit interrupt
          vector associated with the device that requested the interrupt
          on the Data Bus.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>13</td>
      <td>IOBYTE</td>
      <td colspan="2" align="left">
        <p>IO BYTE</p>
        <p>When IOBYTE is asserted, this indicates that a byte
          (8-bit object) is being addressed.</p>
        <p>The LSB of the address is used to determine if the
          high byte or low byte is to be accessed.
        </p>
      </td>
    </tr>
</table>

<h2>BUS: KS10 Data Bus</h2>

<p>The KS10 FPGA data bus always provides 36-bit data between the
  source and destination.
</p>

<h3>BUS: KS10 Bus Cycles</h2>

<p>The various types of bus cycles are described in detail below.</p>

<h3>BUS: KS10 Memory Read and Write Cycles</h3>

<p>Memory read cycles are always 36-bit bus cycles with a 20-bit address.</p>

<h4>BUS: KS10 Memory Read Cycle</h4>

<p>
  Memory Read Cycles always assert READ (bit 3), negate WRITE (bit 5),
  and negate IO (bit 10).
</p>

<p>
  If PHYSICAL (bit 8) is asserted, this address refers to a physical
  address (one of the ACs, for example) instead of a virtual (memory)
  address.
</p>

<p>If FETCH (bit 2) is asserted, this is an instruction fetch.</p>

<p align="center">
  <img src="images/mem_read_cycle.png"><br>
  <b>BUS: KS10 Memory Read Cycle</b>
</p>

<h4>BUS: KS10 Memory Write Cycle</h4>

<p>
  Memory Write Cycles always assert WRITE (bit 5), negate READ (bit 3),
  and negate IO (bit 10).
</p>

<p>
  If PHYSICAL (bit 8) is asserted, this address refers to a physical
  address (one of the ACs, for example) instead of a virtual address
  (memory).</p>

<p>
  If WRTEST (bit 4) is also asserted, the PAGER will also test the
  address for a non-writable page access violation.
</p>

<p align="center">
<img src="images/mem_write_cycle.png"><br>
  <b>BUS: KS10 Memory Write Cycle</b>
</p>

<h3>BUS: KS10 IO Read and Write Cycle</h3>

<p>
  The KS10 FPGA IO Bus is implemented quite a bit different than the
  DEC KS10 Unibus.
  Whereas the DEC Unibus was limited to 16-bit registers and in some
  cases 18-bit NPR data (the RH11 is 18-bit), the IO Bus in the KS10
  FPGA is more like an extension of the KS10 Backplane bus where the 36-bit
  address and a 36-bit data is arbitrated and bridged by the UBA.
  This greatly increases the bandwidth of the IO operations.
</p>

<p>
  From a hardware point of view, IO Read operations are always
  36-bit and can transfer 36-bit data, 16-bit data, or 8-bit data.
</p>

<p>
  The Memory Status Register (address o100000) is an example of a
  36-bit IO register.
</p>

<p>
  When a 16-bit or 8-bit Unibus register read, the device right
  justifies the 16-bit data (reads are always 16-bit) and pads the
  upper 20 data bits with zero.
  For 8-bit reads, the CPU microcode masks and shifts the 16-bit
  data as required to select the proper 8-bit byte.
</p>

<p>
  Similarly, IO Write operations are always 36-bit and can transfer
  36-bit data, 16-bit data, or 8-bit data.
</p>

<p>
  When a 16-bit or 8-bit Unibus register written, the device truncates
  the upper 20-bits of data and is left with 16-bit, right justified data.
  The IO BYTE bit and the LSB of the address can be used to select
  either or both byte-lanes for writing.
</p>

<h4>BUS: KS10 Word IO Read Cycle (36-bit or 16-bit)</h4>

<p>
  Word IO Read Cycles always assert READ (bit 3), negate WRITE (bit 5),
  assert PHYSICAL (bit 8), assert IO (bit 10), and negate IO BYTE (bit 13).
  The hardware register size (and padding) determines whether 36-bit
  or 16-bit data is read.
</p>

<p align="center">
  <img src="images/word_io_read_cycle.png"><br>
  <b>BUS: KS10 Word IO Read Cycle</b>
</p>

<h4>BUS: KS10 Byte IO Read Cycle</h4>

<p>
  Word IO Read Cycles always assert READ (bit 3), negate WRITE
  (bit 5), assert PHYSICAL (bit 8), assert IO (bit 10), and assert
  IO BYTE (bit 13).
</p>

<p>When B is negated (Address bit 35), the low byte is read.</p>
<p>When B is asserted (Address bit 35), the high byte is read.</p>

<p align="center">
  <img src="images/byte_io_read_cycle.png"><br>
  <b>BUS: KS10 Byte IO Read Cycle</b>
</p>

<h4>BUS: KS10 Word IO Write Cycle (36-bit or 16-bit)</h4>

<p>
  Word IO Write Cycles always negate READ (bit 3), assert WRITE
  (bit 5), assert PHYSICAL (bit 8), assert IO (bit 10), and negate
  IO BYTE (bit 13).
</p>

<p>
  The hardware register size determines whether 36-bit or 16-bit
  data is written.
</p>

<p align="center">
  <img src="images/word_io_write_cycle.png"><br>
  <b>BUS: KS10 Word IO Write Cycle</b>
</p>

<h4>BUS: KS10 Byte IO Write Cycle</h4>

<p>
  Word IO Write Cycles always negate READ (bit 3), assert WRITE
  (bit 5), assert PHYSICAL (bit 8), assert IO (bit 10), and assert
  IO BYTE (bit 13).
</p>

<p>When B is negated (Address bit 35), the low byte is written.</p>

<p>When B is asserted (Address bit 35), the high byte is written.</p>

<p align="center">
  <img src="images/byte_io_write_cycle.png"><br>
  <b>BUS: KS10 Byte IO Write Cycle</b>
</p>

<h3>BUS: KS10 Who Are You (WRU) Cycle</h3>

<p>
  The WRU Cycle is an IO READ bus cycle that to determine which UBA,
  if any, is currently requesting an interrupt.
</p>

<p>
  WRU Cycles always assert READ (bit 3), negate WRITE (bit 5),
  assert PHYSICAL (bit 8), assert IO (bit 10), and assert WRU (bit 11).
</p>

<p>
  The address bits (ADDR[18:0]) are ignored and the requested PI Level
  is asserted onto PI bits (ADDR[15:17]).
</p>

<p align="center">
  <img src="images/wru_cycle.png"><br>
  <b>BUS: KS10 WRU Cycle</b>
</p>

<h3>BUS: KS10 Interrupt Vector Cycle</h3>

<p>
  Vector Cycles always assert READ (bit 3), negate WRITE (bit 5),
  assert PHYSICAL (bit 8), assert IO (bit 10), and assert VECT (bit 12).
</p>

<p>
  The address bits (ADDR[18:0]) are ignored and the requested UBA
  number is asserted onto UBA # bits (ADDR[14:17]).
</p>

<p align="center">
  <img src="images/vector_cycle.png"><br>
  <b>BUS: KS10 Interrupt Vector Cycle</b>
</p>

<h2>BUS: KS10 Interrupt Sequence</h2>

<p>
  The interrupt sequence is as follows:
  <ol>
    <li>The IO Device asserts one of the Device Interrupt Request
      (devINTR[7:4]) signals.
    </li>
    <li>
      <p>The IO Bus Bridge “ORs” the Device Interrupt Request signals
        (devINTR[7:4]) from each of the IO Devices together.
      </p>
      <p>Next the IO Bus Bridge maps the Device Interrupt Request signals
        to one of the 7 CPU interrupt request priorities using the
        High Priority and Low Priority register settings in the
        IO Bus Bridge Control and Status Register.
      </p>
      <p>Next, the IO Bus Bridge asserts the CPU Interrupt signals onto
        the busINTR[1:7] pins of the Backplane Bus.
      </p>
      <p>See the Priority Interrupt High (PIH) and the Priority Interrupt
        Low (PIL) bits of the
        <a href="https://github.com/KS10FPGA/KS10FPGA/wiki/IO-Bus-Bridge#uba-status-register-ubasr">
          UBA Status Register (UBACSR)
        </a>
        for more information on how this interrupt priority mapping occurs.
      </p>
    </li>
    <li>The Backplane Bus Arbiter “ORs” together the External Priority
      Interrupt signals from each of the IO Bus Bridges and sends the
      result to the Priority Interrupt Controller inside CPU.
    </li>
    <li>
      <p>The Priority Interrupt Controller inside the CPU selects the
        highest priority interrupt and interrupts the CPU by asserting
        the “pageFAIL” signal.
      </p>
      <p>The CPU microcode eventually notices that the “pageFAIL” signal
        is asserted and dispatches to the interrupt processing microcode.
      </p>
      <p>There, the CPU issues a Who Are You (WRU) bus cycle with the
        interrupt priority that is being handled.
      </p>
    </li>
    <li>
      <p>All the IO Bus Bridges receive the WRU bus cycle and each
        IO Bus Bridge compares the interrupt priority associated with
        the WRU with the interrupt priority it may be asserting.
      </p>
      <p>If the priority of the WRU bus cycle matches the priority
        of the IO Bus Bridge, the IO Bus Bridge responds with its
        WRU identifier response.
        <ol type="a">
          <li>It is possible that more than one IO Bus Bridge is
            asserting the same interrupt. If so, the KS10 Backplane
            Bus Arbiter selects the highest priority IO Bus Bridge’s
            WRU response.<br>
            Note: the lowest UBA number is the highest priority IO Bus Bridge.
          </li>
          <li>It is also possible that more than one device attached to
            the IO Bus Bridge is asserting that same interrupt request.
            For the purpose of WRU bus cycle, this is irrelevant.
            This will be resolved later during the Interrupt Vector Cycle.
          </li>
        </ol>
      </p>
      <p>When this occurs, the microcode in the CPU remembers the UBA
        number associated with the interrupt.
      </p>
      <p>Note: the WRU identifiers are enumerated in the WIKI section
        above describing
        <a href="https://github.com/KS10FPGA/KS10FPGA/wiki/KS10-Blackplane-Bus#ks10-address-bus">
          Bus Cycles
        </a>.
      </p>
    </li>
    <li>
      <p>The microcode in the CPU examines the identifier that is
        received, if any.
      </p>
      <p>If no identifier is received, the CPU handles the interrupt
        as an APR interrupt.
      </p>
      <p>If an identifier is received, the CPU performs an Interrupt
        Vector bus cycle which is addressed to the IO Bus Bridge that
        was associated with the WRU identifier that was arbitrated
        and received by the CPU.
      </p>
    </li>
    <li>
      <p>The addressed IO Bus Bridge arbitrates the the Interrupt Vector
        bus cycle to the highest priority device that is asserting the
        highest priority interrupt; but note, the interrupt priority
        selection occurs before the device selection.
      </p>
      <p>The selected device responds with its associated Interrupt Vector
        and the IO Bridge forwards the Interrupt Vector back to the CPU.
      </p>
      <p>The device uses the Interrupt Vector bus cycle as an Interrupt
        Acknowledge indication.
      </p>
      <p>Note: as an implementation detail, the timing of the Interrupt
        Acknowledge with respect to the Interrupt Vector bus cycle is
        important:
        <ol type="a">
          <li>If the interrupt clears during the Interrupt Vector bus cycle,
            the interrupt vector will be misread by the microcode.
          </li>
          <li>If the interrupt clears much after the Interrupt Vector
            bus cycle is complete, the interrupt will be recognized twice.
          </li>
        </ol>
      </p>
      <p>Therefore, it is recommend that IO devices acknowledge that the
        interrupt (clear the interrupt) immediately after the
        Interrupt Vector bus cycle.
      </p>
    </li>
    <li>The CPU software handles the interrupt as described by the
      KS10 Architecture.
    </li>
</ol>
