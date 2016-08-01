The DZ11 is an asynchronous multiplexer that provides an interface between the KS10 processor and eight asynchronous serial ports. It provides a means to control baud rate, character length, number of stop bits, parity, and transmitter/receiver interrupts for each of the eight serial ports.  Lastly, the DZ11 provides some FIFO buffering (DEC called it a SILO) so that the KS10 processor did not need to service the DZ11 on every character that was received.

A block diagram of the DZ11 interface is illustrated below.
<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/DZ11.png"/></p>

The DZ11 module is fully parameterized for IO Base Address, Interrupt Number, Interrupt Vector, and supports the four device configuration.  The DZ11 configuration which is documented in the Appendix B.3 of the KS10 Technical Manual is summarized below.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/dz11/addr.png"/></p>
<p align="center">DZ11 Configuration</p>

The KS10 FPGA currently is only configured for the DZ11 at the 3760010 IO Base Address.

Although the DZ11 supports 8 serial interface, the KS10 FPGA evaluation board only provides two TTY interfaces.  The other six TTY interfaces are tied-off internally.

I have been thinking more and more about providing an alternate DZ11 design that routes the 8 TTY ports through an Ethernet interface. The DZ11 has a FIFO for the receive data which would make a clean interface between a telnet-like daemon in the console and the remainder of the DZ11 hardware. Something similar could be implemented for the transmit data.

The DZ11 Technical Manual is available from <a href="http://bitsavers.org/pdf/dec/unibus/EK-DZ110-TM-002_DZ11_Asynchronous_Multiplexer_Technical_Manual_Oct78.pdf">http://bitsavers.org/pdf/dec/unibus/EK-DZ110-TM-002_DZ11_Asynchronous_Multiplexer_Technical_Manual_Oct78.pdf</a>

# DZ11 Register Set

## DZ11 Control and Status Register (CSR)

## DZ11 Receiver Buffer Register (RBUF)

## DZ11 Line Parameter Register (LPR)

## DZ11 Transmit Control Register (TCR)

The upper 8-bits of this register control the DTR signals for each line.   The lower 8-bit enable the UART transmitters for each line.

The TCR is read/write and can be accessed as bytes or words


<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/dz11/tcr.png"/></p>
<p align="center">Transmit Control Register</p>

<p align="center">MTransmit Control Register Definition (IO Address 760014)</p>
<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/dz11/tcr_def.png"/></p>

## DZ11 Modem Status Register (MSR)

This register accepts CO and RI inputs for each of the receiver lines.  This register is read-only and the address is shared with the Transmit Data Register. The MSR can be accessed as either bytes or words.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/dz11/msr.png"/></p>
<p align="center">Modem Status Register</p>

<p align="center">Modem Status Register Definition (IO Address 760016)</p>
<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/dz11/msr_def.png"/></p>

## DZ11 Transmit Data Register (TDR)

Data written to this IO address is transmitted by selected transmitter UART.  This register is write-only and the address is shared with the Modem Status Register.  The TDR can be accessed as either bytes or words.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/dz11/tdr.png"/></p>
<p align="center">Transmit Data Register</p>

<p align="center">Transmit Data Register Definition (IO Address 760016)</p>
<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/dz11/tdr_def.png"/></p>

## Status

The DZ11 is fully implemented, stable, and passes all diagnostics.

Note: The DSDZA diagnostic needs patched to in order to work correctly with the KS10 FPGA.  The DSDZA diagnostic uses instruction-based timing loops for timeouts and these timeout need to be modified (increased significantly) to work with the faster FPGA implementation.  Fortunately the delay count is tabularized with one entry for each baud rate.  This table is called "DLYTBL:" and is at location 035650.

The diagnostic status is summarized below:

<pre>
                           DIAGNOSTIC                            SIM   TARGET
---------------------------------------------------------------- ----   ----
DSDZAB0 DECSYSTEM 2020 DZ11 ASYNC L MUX  . . . . . . . . . . . . <span style="color: #00b050">Pass</span>   <span style="color: #00b050">Pass</span>
</pre>
