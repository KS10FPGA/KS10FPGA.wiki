# KS10 Backplane Bus Cycles

<strong>Under construction</strong>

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


