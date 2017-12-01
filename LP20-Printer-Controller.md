The LP20 Line Printer System is a Unibus-based hard-copy line printer system.  In this implementation, the LP20 interfaces the KS10 FPGA IO Bus to a simulated LP26 Line Printer.  This design is fully register compatible with the DEC LP20 and passes all relevant diagnostics.  The interface to an external printer is via a simple full-duplex RS232 connection.  Handshaking uses the XON/XOFF protocol.

A summary of LP20 registers is shown below.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/lp20/regsummary.png"></p>
<p align="center">LP20 Register Summary</p>

# LP20 Registers

This section provides programming and implementation details of the LP20 registers.

## Control/Status A Register (CSRA)

The Control/Status A Register provide general printer control and status and is both byte and word addressable.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/lp20/csra_reg_def.png"></p>
<p align="center">Control/Status A Register (CSRA)</p>

## Control/Status B Register (CSRB)

## Bus Address Register (BAR)

## Byte Count Register (BCTR)

## Page Count Register (PCTR)

## RAM Data Register (RAMD)

## Column Counter Register (CCTR) / Character Buffer Register (CBUF)

## Checksum Register (CKSM) / Printer Data Register (PDAT)