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

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/lp20/csrb_reg_def.png"></p>
<p align="center">Control/Status B Register (CSRB)</p>

## Bus Address Register (BAR)

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/lp20/bar_reg_def.png"></p>
<p align="center">Bus Address Register (BAR)</p>

## Byte Count Register (BCTR)

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/lp20/bctr_reg_def.png"></p>
<p align="center">Byte Count Register (BCTR)</p>

## Page Count Register (PCTR)

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/lp20/pctr_reg_def.png"></p>
<p align="center">Page Count Register (PCTR)</p>

## RAM Data Register (RAMD)

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/lp20/ramd_reg_def.png"></p>
<p align="center">RAM Data Register (RAMD)</p>

## Column Counter Register (CCTR) / Character Buffer Register (CBUF)

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/lp20/cctr_cbuf_reg_def.png"></p>
<p align="center">Column Counter Register (CCTR) / Character Buffer Register (CBUF)</p>

## Checksum Register (CKSM) / Printer Data Register (PDAT)

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/lp20/cksm_pdat_reg_def.png"></p>
<p align="center">Printer Data Register (PDAT) / Checksum Register (CKSM)</p>

# LP20 Interrupts

# LP20 Modes

## Print Mode

## Test Mode

### Normal Test Mode

### Demand Timeout Test Mode

### SSYN Timeout Test Mode

### RAM Parity Test Mode

### Memory Parity Test Mode

### Line Printer Parity Test Mode

### Page Counter Test Mode

## Load DAVFU Mode

## Load Translation RAM Mode


