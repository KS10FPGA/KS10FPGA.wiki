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

The LP20 has four major modes: Print Mode, Test Mode, Load DAVFU Mode, and Load RAM Mode.  These modes are described in the following sections.

## Print Mode

The Print Mode is the normal mode of operation.

## Test Mode

In Test Mode, the print characters are not printed and the printer handshake lines are looped back to the LP20.  This mode behaves as-if the printer output was routed to the bit-bucket – even if a printer is not present.  Optionally other hardware tests are enabled for hardware testing.

These optional tests are described in the following sections.

### Normal Test Mode

In Normal Test Mode, no additional test modes are enabled.  As stated above, nothing is output to the printer.

### Demand Timeout Test Mode

The Demand Timeout Test Mode disables the handshake acknowledge from the printer.  This causes the printer interface to timeout and assert a Demand Timeout Error (CSRB[DTE]).

In the KS10 FPGA, the Demand Timeout Error is asserted while the unit is in Demand Timeout Test Mode.

### SSYN Timeout Test Mode

The SSYN Timeout Test Mode disables the DMA acknowledge from the memory subsystem.  This will cause the DMA controller to timeout and assert a IO Bus Time-out Error (CSRB[MSYN]).

### RAM Parity Test Mode

In RAM Parity Test Mode, the parity written to the RAM and the parity read from RAM are inverted.

A RAM parity error will occur if the RAM is written with the RAM Parity Test Mode in one state and the RAM is read with the RAM Parity Test Mode in other state.

### Memory Parity Test Mode

Memory parity is not implemented.  In Memory Parity Test Mode, every DMA access of memory will generate a Memory Parity Error (CSRB[MPE]).

### Line Printer Parity Test Mode

Line printer parity is not implemented.   In Line Printer Parity Test Mode, every printed character will generate a Line Printer Parity Error (CSRB[LPE]).

### Page Counter Test Mode

The Page Counter Test Mode allows the Page Counter hardware to be tested and is enabled by setting the controller into Test Mode (set CSRA[MODE[2:0]] = 2) and selecting the Page Counter Test Mode (CSRB[TEST[2:0]]) = 6).

In this mode, Page Counter is incremented every time a ‘1’ written to the Go Error bit in the CSRB (CRSB[GOE] = 1).

## Load DAVFU Mode

The Load DAVFU Mode allows the DAVFU to be updated via DMA.

## Load Translation RAM Mode

The Load RAM Mode allows the Translation RAM to be updated via DMA.
