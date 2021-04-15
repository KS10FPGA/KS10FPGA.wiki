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
        <col width="100">
        <col width="200">
        <col width="250">
        <tr>
          <td colspan="5"><p align="center"><strong>Address Flag Definitions</strong></p></td>
        </tr>
        <tr>
          <td><p align="center"><strong>Bit</strong></p></td>
          <td><p align="center"><strong>Mnemonic</strong></p></td>
          <td colspan="3"><p align="center"><strong>Description</strong></p></td>
        </tr>
      </thead>
      <tr>
        <td><p align="center">0</p></td>
        <td><p align="center">USER</p></td>
        <td colspan="3"><p align="left">User Mode<br>This signal probably isn’t useful for anything outside of the CPU.</p></td>
      </tr>
      <tr>
        <td><p align="center">1</p></td>
        <td><p align="center">EXEC</p></td>
        <td colspan="3"><p align="left">Exec Mode<br>Not used. Always zero.</p></td>
      </tr>
      <tr>
        <td><p align="center">2</p></td>
        <td><p align="center">FETCH</p></td>
        <td colspan="3">
          <p align="left">
            Instruction Fetch<br>
            When FETCH is asserted, the CPU is fetching an instruction for potential execution.
          </p>
        </td>
      </tr>
      <tr>
        <td><p align="center">3</p></td>
        <td><p align="center">READ CYCLE</p></td>
        <td colspan="3">
          <p align="left">
            Read Cycle<br>
            When READ CYCLE is asserted, this indicates that a read cycle is in progress.
            This may be either a memory read or an IO read.
            See the IO CYCLE bit below.
          </p>
        </td>
      </tr>
      <tr>
        <td><p align="center">4</p></td>
        <td><p align="center">WRTEST</p></td>
        <td colspan="3">
          <p align="left">
            When WRTEST is asserted, this will create a page fault on a virtual memory page that is not writeable.<br>
            This signal will never be asserted independently of WRITE CYCLE.
            This signal probably isn’t useful for anything outside of the CPU.
          </p>
        </td>
      </tr>
      <tr>
        <td><p align="center">5</p></td>
        <td><p align="center">WRITE CYCLE</p></td>
        <td colspan="3">
          <p align="left">
            Write Cycle<br>When asserted, this indicates that a write cycle is in progress.
            This may be either a memory write or an IO write.
            See the IO CYCLE bit below.
          </p>
        </td>
      </tr>
      <tr>
        <td><p align="center">6</p></td>
        <td><p align="center">EXTENDED</p></td>
        <td colspan="3"><p align="left">Extended Address Cycle<br>This signal probably isn’t useful for anything outside of the CPU.</p></td>
      </tr>
      <tr>
        <td><p align="center">7</p></td>
        <td><p align="center">CACHEINH</p></td>
        <td colspan="3"><p align="left">Cache Inhibit<br>This signal probably isn’t useful for anything outside of the CPU or Cache Controller.</p></td>
      </tr>
      <tr>
        <td><p align="center">8</p></td>
        <td><p align="center">PHYSICAL</p></td>
        <td colspan="3">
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
        <td colspan="3"><p align="left">VMA Previous Context<br>This signal probably isn’t useful for anything outside of the CPU.</p></td>
      </tr>
      <tr>
        <td><p align="center">10</p></td>
        <td><p align="center">IO CYCLE</p></td>
        <td colspan="3">
          <p align="left">
            IO Cycle<br>
            When IO CYCLE asserted, this indicates an IO Cycle; otherwise it is a Memory Cycle.<br>
            IO Cycles can be wither WORD operations or BYTE operations. See the IOBYTE CYCLE below.<br>
            The 2SB of the address is used to determine if the even word or odd word is to be accessed.<br>
            IO addressing is described <a href="https://github.com/KS10FPGA/KS10FPGA/wiki/IO-Bus-Bridge#io-addressing">elsewhere in this document.</a>
          </p>
        </td>
      </tr>
      <tr>
        <td rowspan="8"><p align="center">11</p></td>
        <td rowspan="8"><p align="center">WRU CYCLE</p></td>
        <td colspan="3">
          <p align="left">
            Who Are You<br>
            When an interrupt is detected by the CPU, the CPU asserts the WRU CYCLE bit and asserts the current interrupt
            priority onto the Address Bus bits 15-17. When this occurs, the UBA that is asserting the interrupt request
            should respond with its identifier listed below on the Data Bus:
          </p>
        </td>
      </tr>
      <tr>
        <td><p align="center"><strong>UBA</strong></p></td>
        <td><p align="center"><strong>IDENTIFIER</strong></p></td>
        <td><p align="center"><strong>(bit setting)</strong></p></td>
      </tr>
      <tr>
        <td><p align="center">UBA0</p></td>
        <td><p align="center">36'o000000_400000</p></td>
        <td><p align="center">(bit 18, not usable)</p></td>
      </tr>
      <tr>
        <td><p align="center">UBA1</p></td>
        <td><p align="center">36'o000000_200000</p></td>
        <td><p align="center">(bit 19)</p></td>
      </tr>
      <tr>
        <td><p align="center">UBA2</p></td>
        <td><p align="center">36'o000000_100000</p></td>
        <td><p align="center">(bit 20, not usable)</p></td>
      </tr>
      <tr>
        <td><p align="center">UBA3</p></td>
        <td><p align="center">36'o000000_040000</p></td>
        <td><p align="center">(bit 21)</p></td>
      </tr>
      <tr>
        <td><p align="center">UBA4</p></td>
        <td><p align="center">36'o000000_020000</p></td>
        <td><p align="center">(bit 22)</p></td>
      </tr>
      <tr>
        <td colspan="3">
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
        <td><p align="center">VECTOR CYCLE</p></td>
        <td colspan="3">
          <p align="left">
            Read Interrupt Vector from UBA<br>
            When the CPU is ready to handle and interrupt, the CPU asserts VECTOR CYCLE and asserts the a UBA device number onto Address Bus bits 14-17.
            The addressed UBA should respond with the 36-bit interrupt vector associated with the device that requested the interrupt on the Data Bus.
          </p>
        </td>
      </tr>
      <tr>
        <td><p align="center">13</p></td>
        <td><p align="center">IOBYTE CYCLE</p></td>
        <td colspan="3">
          <p align="left">
            IO BYTE Cycle<br>
            When IOBYTE CYCLE is asserted, this indicates that the byte is being addressed from one of the UBA devices.<br>
            The LSB of the address is used to determine if the high byte or low byte is to be accessed.<br>
            IO addressing is described <a href="https://github.com/KS10FPGA/KS10FPGA/wiki/IO-Bus-Bridge#io-addressing">elsewhere in this document.</a>
          </p>
        </td>
       </tr>
     </table>
  </div>
</div>

## KS10 Data Bus

The KS10 FPGA data bus always provides 36-bit data between the source and destination.

## Memory Read Bus Cycle

Under Construction.

## Memory Write Bus Cycle

Under Construction.

## IO Read Bus Cycle

### IO Read Word Bus Cycle

### IO Read Byte Bus Cycle

## IO Write Bus Cycle

### IO Write Word Bus Cycle

### IO Write Byte Bus Cycle

## Who Are You (WRU) Bus Cycle

## Interrupt Acknowledge Bus Cycle

# Interrupt Sequence

The interrupt sequence is as follows:
<ol>
  <li>The IO Device asserts one of the Device Interrupt Request (devINTR[7:4]) signals.</li>
  <li>The IO Bus Bridge “ORs” the Device Interrupt Request signals (devINTR[7:4]) from each of the IO Devices together.
      Next the IO Bus Bridge maps the Interrupt Request signals to one of the 7 external interrupt request priorities
      using the High Priority and Low Priority register settings in the IO Bus Bridge Control and Status Register.
      The External Priority Interrupt signals are asserted on the busINTR[1:7] pins of the Backplane Bus.</li>
  <li>The Backplane Bus Arbiter “ORs” together the External Priority Interrupt signals from each of the IO Bus Bridges
      and sends the result to the Priority Interrupt Controller inside CPU.</li>
  <li>The Priority Interrupt Controller inside the CPU selects the highest priority interrupt and interrupts the CPU by
      asserting the “pageFAIL” signal.  The CPU microcode eventually notices that the “pageFAIL” signal is asserted
      and dispatches to the interrupt processing microcode.  There, the CPU issues a Who Are You (WRU) bus cycle with
      the interrupt priority that is being handled.</li>
  <li>All the IO Bus Bridges receive the WRU bus cycle and each bridge compares the interrupt priority associated with
      the WRU with the interrupt priority, if any, that it is asserting on its output.  If the two interrupt priorities
      match, the IO Bus Bridge responds with its identifier response.</li>
    <ol>
      <li>It is possible that more than one IO Bus Bridge is asserting the same interrupt.  If so, the KS10 Backplane
          Bus Arbiter selects the highest priority IO Bus Bridge’s WRU response.</li>
      <li>It is also possible that more than one device attached to the IO Bus Bridge is asserting that same interrupt request.
          At this point of the interrupt sequence, that fact is irrelevant.</li>
      <li>Lastly, it is also possible that the device attached to the IO Bus Bridge has two interrupt requests asserted.
          These interrupts have different interrupt vectors.  The IO Bus Bridge is not aware of this condition.</li>
    </ol>
  <li>The microcode in the CPU examines the identifier that is received, if any, and performs an Interrupt Vector bus
      cycle which is addressed to the IO Bus Bridge that is associated with the WRU identifier that was received.</li>
  <li>The IO Bus Bridge routes the Interrupt Vector bus cycle to each of its IO Devices. All the IO Devices that have
      interrupts pending respond to the Interrupt Vector bus cycle with their associated Interrupt Vector.  At that
      instant, the IO Bus Bridge selects the highest priority device, and forwards the interrupt vector back to the CPU.
      Simultaneously the IO Bus Bridge sends an Device Interrupt Acknowledge (devINTA[7:4]) back to the IO Device that
      was selected as the highest priority.</li>
  <li>The CPU software handles the interrupt as described by the KS10 Architecture.</li>
</ol>


The WRU cycle does not generate the interrupt acknowledge.  The earliest that the UBA knows that it is responsible for the interrupt is during the Interrupt Vector Cycle which is uniquely addressed to the responsible UBA.  Figure 5-15 hints at that fact.  What follows is an example from the KS10 Technical Manual that explains this.

Assume a KS10 system that includes two RH11s.  The disk controller is attached to UBA#1 and the tape controller is attached to UBA#3.  Both are programmed to assert BR6.  Table B-2 on page B8 shows this exact configuration.   Assume further that the two RH11s simultaneously assert BR6.   Both UBA devices will respond to WRU request however the Backplane Bus Arbiter will select the UBA#1 WRU response.

The problem is that UBA#3 does not know that it was ignored and it would be an error for UBA#3 to generate an interrupt acknowledge back to the Tape Controller - if this was to occur, the interrupt from the Tape Controller would be lost.

Note: The WRU Bus Cycle Interrupt Identifier shown on Figure 5-15 (top) of the KS10-Based DECSYSTEM-2020 Technical Manual (EK-OKS10-TM-002) is incorrect.  The correct identifier responses are:

<pre>
UBA0: 	36'o000000_400000	(not used)
UBA1:	36'o000000_200000	(bit 19)
UBA2:	36'o000000_100000	(bit 20)
UBA3:	36'o000000_040000	(bit 21)
UBA4:	36'o000000_020000	(bit 22)
</pre>

Although the KS10 only supports 4 UBA devices, the microcode seems to support 15 UBA devices…


