## KS10 FPGA Daughter Board 
The KS10 FPGA Daughter Board contains memory and IO interfaces that are not present on the DE10-Nano board.  These include:

<ol>
  <li>1 MW of KS10 Memory using a <a href="https://www.cypress.com/file/157951/download">Cypress Semiconductor CY7C1463KV33 2M x 18-bit Pipelined Synchronous Static RAM</a>.  The FPGA performs all memory accesses using a two 18-bit word burst. </li>
  <li>SDHC (Secure Digital) card slot for the RP06 Controller.</li>
  <li>Slots for two FTDI FT4232 Mini-Modules which provide a total of 8x RS-232 interfaces over USB.</li>
  <li>Connections for the KS10 front panel switches and status LEDs.</li>
</ol>

Some photographs of the KS10 FPGA Daughter Board are presented below:

<a href="https://github.com/KS10FPGA/KS10FPGA/wiki/images/hw/board_top.jpg">KS10 FPGA Daughter Board (bare) top view</a>

<a href="https://github.com/KS10FPGA/KS10FPGA/wiki/images/hw/board_bot.jpg">KS10 FPGA Daughter Board (bare) bottom view</a>

Additionally, I've chosen to add a [MiSTer USB HUB Daughter Board](https://github.com/MiSTer-devel/Main_MiSTer/wiki/USB-Hub-daughter-board) to the board stack.

## Hardware Status

A prototype circuit board for the IO board has been ordered.  

I'll post pictures after the Daughter Boards have been built.