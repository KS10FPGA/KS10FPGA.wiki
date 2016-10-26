The KS10 FPGA implements four 36-bit registers and two 64-bit registers that are used to exchange information between the Console Microcontroller and the KS10 FPGA.

The Console Address register and the Console Data register are a pair of 36-bit registers that is used by the console to read and write to KS10 memory across the KS10 bus.   The KS10 bus transaction is controlled by a state machine.  When the transaction is completed, the state machine will update the Status Register with the results of the transaction.
The Console Instruction register is used by the console to execute a single instruction.

The FPGA Version register is a read-only register that contains a version identifier set by the FPGA firmware.
The RH11 Debug Register is a read-only register that contains status information from the RH11.

<p align="center">
<img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/CSL.png"/>
</p>

The Console Microcontroller and KS10 are interconnected by a simple non-multiplexed 16-bit bi-directional data bus.

The TI/Stellaris microcontroller address mapping is perhaps a little confusing: the External Peripheral Interface (EPI) **A0** pin is really the microcontroller **A1** signal.   The **A0** signal from the microcontroller is not available for use.  Instead, the microcontroller provides two “byte lane” signals: Bus Low Enable (**conBLE_N**) and Bus High Enable (**conBHE_N**).   The **conBLE_N** signal is asserted (low) when data should be written to the FPGA from the low 8-bits of the 16-bit data bus and **conBHE_N** is asserted (low) when data should be written to the FPGA from the high 8-bits of the 16-bit data bus.  In this configuration, it can be assumed that the microcontroller **A0** signal is always zero and therefore it is not necessary for the microcontroller to supply the signal.   The byte lanes are not decoded for read access to the FPGA: the microcontroller simply ignores any bus signals that are not relevant to the access being performed.

The read (**conRD_N**) and write (**conWR_N**) signals control FPGA access.

Although the processor status can be obtained by polling the Console Status Register, the (**haltLED**) signal is provided to indicate when the processor is halted.  This is mostly useful in the simulation environment.
Lastly, an interrupt signal (**conINTR_N**) is required to implement the KS10 FPGA/Console CTY Interface protocol.

This interface is illustrated below:

<p align="center">
<img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/cslregs.png"/>
</p>

## Status

The Console Interface is stable with no known deficiencies.

The diagnostic status of the KS10 Console Interface is summarized below:

<pre>
                           DIAGNOSTIC                            SIM   TARGET
---------------------------------------------------------------- ----   ----
DSLTA   DECSYSTEM 2020 TELETYPE TEST . . . . . . . . . . . . . . <span style="color: #ff0000">????</span>   <span style="color: #00b050">Pass</span>
</pre>