The KS10 Hardware is a system comprised of an off-the-shelf Terasic DE10-Nano Development Kit attached to a custom KS10 Daughter Board.

## DE10-NANO Development Kit 
The <a href="https://www.terasic.com.tw/cgi-bin/page/archive.pl?Language=English&No=1046">DE10-Nano Development Kit</a> provides the bulk of the functionality for the KS10 system.  The DE10-Nano provides:

<ol>
   <li>HPS (Hard Processor System)</li>
   <ol>
      <li>800MHz Dual-core ARM Cortex-A9 processor (Linux CPU).</li>
      <li>1GB DDR3 32-bit SDRAM (Linux memory).</li>
      <li>1 Gigabit Ethernet PHY with RJ45 connector (Linux device).</li>
      <li>USB OTG Port, USB Micro-AB connector (Linux device).</li>
      <li>Micro SD card socket (Linux filesystem).</li>
      <li>UART to USB, USB Mini-B connector (Linux console).
   </ol>
   <li>FPGA Device</li>
   <ol>
      <li>50 MHz clock sources for the HPS and FPGA.</li>
      <li>Intel Cyclone® V SE 5CSEBA6U23 device (110K LEs).</li>
      <li>Serial Flash Memory for FPGA and Software Storage.<.li>
      <li>USB-Blaster II for onboard JTAG programming.</li>
      <li>HDMI video output compatible with DVI 1.0 and HDCP v1.4 (Linux device implemented in FPGA).</li>
      <li>Two 40-pin expansion headers (used by KS10 FPGA daughter board).</li>
      <li>One Arduino expansion header (used by KS10 FPGA daughter board).</li>
      <li>Status LEDs, switches, buttons, ADCs, Accelerometer, and other toys (not used).</li>
   </ol>
</ol>

The DE10-Nano was chosen for this application mostly because it has two 40-pin expansion headers plus Arduino-compatible expansion headers.  This provides enough FPGA IO to add external memory to the FPGA.

Whereas the DEC KS10 Console Processor was implemented in an Intel 8080 microprocessor, this device implements the KS10 Console Processing as a Linux application.

## KS10 FPGA Daughter Board 
While the DE10-Nano provides a lot of useful IO for the Console Processor, it does not provide the functionality that is unique to the KS10.  

The KS10 FPGA Daughter Board contains KS10 memory and IO interfaces that are not present on the DE10-Nano board.  These include:

<ol>
  <li>1 MW of KS10 Memory using a <a href="https://www.cypress.com/file/157951/download">Cypress Semiconductor CY7C1463KV33 2M x 18-bit Pipelined Synchronous Static RAM</a>.  The KS10 FPGA performs all memory accesses using a two 18-bit word burst.  The two word burst saves a lot of pins and does not affect performance.</li>
  <li>SDHC (Secure Digital) card slot (used by the RP06 Disks).</li>
  <li>8x RS-232 to 2x USB (used by the DZ11 and LP20). The RS-232 to USB connectivity is provided by two
  <a href="https://www.ftdichip.com/Support/Documents/DataSheets/Modules/DS_FT4232H_Mini_Module.pdf">FTDI FT4232 Mini Modules</a> - 
  each providing 4x RS-232 devices. 
</li>
  <li>Connector for external KS10 front panel switches and status LEDs.</li>
  <li>Connector for 8x external RP06 disk drives.</li>
</ol>

Some photographs of the KS10 FPGA Daughter Board are presented below:

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/KS10_bd_side.jpg"></p>
<p align="center">KS10 FPGA Hardware (Side View)</p>

<br><br>
<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/KS10_bd_front.jpg"></p>
<p align="center">KS10 FPGA Hardware (Front View)</p>

Additionally, I've chosen to add a [MiSTer USB HUB Daughter Board](https://github.com/MiSTer-devel/Main_MiSTer/wiki/USB-Hub-daughter-board) to the board stack underneath the DE10-Nano board (not shown).  The KS10 has 5 USB connections and the USB Hub simplifies wiring greatly.

## Schematic and PWB Layout Design Information

The Schematic and PWB Layout was generated using the 
<a href="https://www.expresspcb.com/">ExpressPCB</a> Classic tool set.

A document that provides schematics, PWB layout information, Bill of Material, and Assembly Information is available from:
<a href="https://github.com/KS10FPGA/KS10FPGA/wiki/DE10-Nano-IO_RD04.pdf">https://github.com/KS10FPGA/KS10FPGA/wiki/DE10-Nano-IO_RD04.pdf</a>

A zip file containing ExpressPCB Schematic and PWB Layout files is also available from: 
<a href="https://github.com/KS10FPGA/KS10FPGA/wiki/DE10-Nano-IO_RD04-order.zip">https://github.com/KS10FPGA/KS10FPGA/wiki/DE10-Nano-IO_RD04-order.zip</a>
 
## Hardware Status

The KS10 Daughter Board is fully debugged: the 1MW x 36 Synchronous Static RAM works, the Secure Digital (SDHC) card slot works, and the two FTDI FT4232 Mini Modules work.