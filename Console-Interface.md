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

## Console Interface Bus Design

## Console Interface Memory Map

## Console Interface Register Set

### Console Control/Status Register

### Console Data Register

### Console Address Register

### Console Instruction Register

### DZ11 Console Control Register

### RH11 Console Control Register

### RH11 Debug Register

The RH11 Debug Register is a register that is not present on a DEC KS10.  It is present only to facilitate debugging the KS10 FPGA RH11 Disk Controller.  The FPGA design makes it difficult to probe inside the RH11 and RP06 controllers to get status.  This register also provides Disk Drive blinking lights.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/csl/rh11debug.png"/></p>
<p align="center">RH11 Debug Register</p>

The bit definitions of the RH11 Debug Register is defined below.

<p align="center">RH11 Debug Register Definition</p>
<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/csl/rh11debug_def.png"/></p>

### Firmware Version Register (FVR)

The Firmware Version Register is used for basic diagnostics and to allow the console to print the firmware revision of the FPGA.

One of the first tests that the console will perform is to attempt to read the contents of the Firmware Version Register from the FPGA.  If the result is not consistent with the expected results, the console will print an error message and not attempt to boot the KS10 processor.

This test verifies that the FPGA is programmed and that there is a working bus connection between the console microcontroller and the FPGA.

The format of the Firmware Version Register is summarized below.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/csl/fvr.png"/></p>
<p align="center">Firmware Version Register</p>

The bit definitions of the Firmware Version Register is defined below.

<p align="center">Firmware Version Register Definition</p>
<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/csl/fvr_def.png"/></p>

### KS10 Debug Registers

The KS10 FPGA has a number of new control registers that are not present on a DEC KS10. These exist to work around oddities in the modern peripheral devices and to add debug/trace capabilities to the KS10 CPU.

These registers are enumerated in the following sections.

#### KS10 Debug Control/Status Register (DCSR)

The Debug Control/Status Register controls the operation of the Debug Interface.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/csl/dcsr.png"/></p>
<p align="center">Debug Control/Status Register</p>

The bit definitions of the Debug Control/Status Register is defined below.

<p align="center">Debug Control/Status Register Definition</p>
<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/csl/dcsr_def.png"/></p>

#### KS10 Debug Breakpoint Address Register (DBAR)

The Breakpoint Facility monitors the address on the KS10 Backplane Bus and halts the KS10 CPU when the “Address Match” conditions are met.
  
The Debug Breakpoint Address Register is a 36-bit register that sets the breakpoint address.  The Breakpoint Mask Register is another 36-bit register that controls which bits of the Breakpoint Address are used in the breakpoint comparison and which bits are ignored.

It should be noted that the Breakpoint Register examines the KS10 Backplane and therefore operates on Physical Addresses and not on Virtual Addresses.  Also, the breakpoint facility will only breakpoint on addresses generated by the CPU.  It will not breakpoint on DMA operations.

It goes without saying that there are a lot of bus-cycles that could be detected with the breakpoint system that are not really useful.

The Debug Breakpoint Address Register is illustrated below:

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/csl/dbar.png"/></p>
<p align="center">Debug Breakpoint Address Register</p>

The bit definitions of the Breakpoint Address Register Definition is illustrated below:

<p align="center">Debug Breakpoint Address Register Definition</p>
<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/csl/dbar_def.png"/></p>

#### KS10 Debug Breakpoint Mask Register (DBMR)

The Debug Breakpoint Mask Register (DBMR) provides a mechanism to include or ignore the various address and flag bits that are associated with the Backplane.   When a bit is asserted in the DBMR, the associated bit in the Debug Breakpoint Address Register (DBAR) will be included in the breakpoint comparison.  When the bit is negated in the DBMR, the bit will be ignored in the breakpoint comparison.

The Debug Breakpoint Mask Register is illustrated below:

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/csl/dbmr.png"/></p>
<p align="center">Debug Breakpoint Mask Register</p>

The bit definitions of the Breakpoint Mask Register Definition is illustrated below:

<p align="center">Debug Breakpoint Mask Register Definition</p>
<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/csl/dbmr_def.png"/></p>

#### KS10 Debug Instruction Trace Register (DITR)

The Instruction Trace Register allows certain CPU registers to be stored as program execution occurs.  When the trace facility is triggered, the Program Counter (PC) and the Instruction Register (IR) is stored in the Trace Buffer when an instruction is executed.

The Trace Buffer is a simple FIFO. When the most significant word (bits 0-15) of the Instruction Trace Register is read, the buffer state is updated.

The Debug Instruction Trace Register is defined below:

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/csl/ditr.png"/></p>
<p align="center">Debug Instruction Trace Register</p>

The bit definitions of the Debug Instruction Trace Register is defined below:

<p align="center">Debug Instruction Trace Register Definition</p>
<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/csl/ditr_def.png"/></p>

## Status

The Console Interface is stable with no known deficiencies.

The diagnostic status of the KS10 Console Interface is summarized below:

<pre>
                           DIAGNOSTIC                            SIM   TARGET
---------------------------------------------------------------- ----   ----
DSLTA   DECSYSTEM 2020 TELETYPE TEST . . . . . . . . . . . . . . <span style="color: #ff0000">????</span>   <span style="color: #00b050">Pass</span>
</pre>