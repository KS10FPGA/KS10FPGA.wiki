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

I have an <b>untested</b> version of the Schematic and PWB layout that was captured in KICAD.  If you are interest in that, please contact me.
 
## My Target Configuration

My KS10 development target configuration may be a little unique but is illustrated below for your amusement.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/hardware.png"></p>
<p align="center">KS10 Hardware Configuration</p>

### WiFi

It is nice to give the DE10-Nano a connection to the internet.  The DE10-Nano does not have a
built-in real-time clock and the DE10-Nano is just plain stupid when it does not have access
to a Network Time Server. Simple things like <i>'make'</i> don't work because the file modification
times are random. It is also nice to grab KS10 software directly from
[GitHub](https://github.com/KS10FPGA/KS10FPGA/tree/master/code) on occasions.

There <i>are</i> a few [supported USB/WiFi devices](https://www.terasic.com.tw/cgi-bin/page/archive.pl?Language=English&No=1027)
that can be connected to the DE10-Nano's [USB-OTG](https://en.wikipedia.org/wiki/USB_On-The-Go) port.
I have one. I couldn't find a lot of documentation on how to configure the DE10-Nano to use it.
I couldn't make it work.  Even if it did work, you give up the Ethernet over USB
[Remote Network Driver Interface Specification (RNDIS)](https://en.wikipedia.org/wiki/RNDIS)
connection between the Host PC and and the KS10. In the end, I decided it was not the preferred solution.

For a WIFI connection, I selected an [IOGEAR Universal Wi-Fi N Transmitter - Ethernet to Wi-Fi N 300Mbps (MPN GWU637)](https://www.iogear.com/product/GWU637/) Ethernet to WiFi adapter.  I selected this device because it had decent
reviews but mostly because Amazon Prime could deliver it on the same day that I ordered it. The low-level technical
documentation is a little thin (users are dummies), but the little device is smart enough to forward
DHCP from the WiFi to the Ethernet and forward the DE10-Nano MAC address from the Ethernet to the WiFi.

I had one little problem that took some time to sort. The device is configured via a on-board http server.
The configuration process would malfunction when selecting the WiFi SSID and password.  Apparently
the firmware as delivered does not work with Chrome or Mozilla. It does work with Internet Explorer.
Who uses that anymore? There is a [firmware update](https://www.iogear.com/support/dm/driver/GWU637)
that fixes the browser compatibility issues.

#### Other Issues that needed to be solved.

By default, the Ethernet interface is configured for DHCP.  That is the correct setting.
My Ethernet configuration is:

<pre>
$ <b>cat /var/lib/connman/ethernet_000000000000_cable/settings</b>
[ethernet_000000000000_cable]
Name=Wired
AutoConnect=true
Modified=2022-02-26T07:46:13.860356Z
IPv4.method=dhcp
IPv6.method=auto
IPv6.privacy=disabled
IPv4.DHCP.LastAddress=192.168.0.108
$
</pre>

I wanted my router to assign the same IP address (192.168.0.13) to the DE10-Nano always.  My
router provides an Address Reservation feature.  When the router sees a DHCP request, it
examines the MAC address, and if that MAC address is in the Address Reservation table,
it assigns the device the IP address from the Address Reservation table. Address reservation
allows devices to have a consistent IP addresses without having to configure the devices to
do static IP.

However, by default, U-Boot assigns random MAC addresses to the Ethernet MAC. This defeats
the Address Reservation function of the router. For this to work, U-Boot must be reconfigured
to provide the same MAC address always. You can program the Ethernet MAC address in
U-Boot as follows:

When you see the "Hit any key to stop autoboot:" message a bootup, hit the 'any' key.
You should see the U-Boot prompt. Type the following commands.

<pre>
    => setenv ethaddr 00:11:22:33:44:55 (for example)
    => saveenv
    => boot
</pre>

You can pick your favorite MAC address for your DE10-Nano.

### USB Hub

I used a [MiSTer USB Hub](https://github.com/MiSTer-devel/Main_MiSTer/wiki/USB-Hub-daughter-board)
for all the USB connections. There are a lot of USB connections.

## Host Software

My preferred software development platform of choice has been Cygwin on a windows computer - mostly
because that's what I use at work.  More recently, I've been slowly transitioning to the Windows
Subsystem for Linux (WSL) as a software development platform.

### Software Development Tools

While native compilers are available for the DE10-Nano, a much faster option is to cross compile
the target software on a Host PC and then '[scp](https://en.wikipedia.org/wiki/Secure_copy_protocol)'
the executable into the KS10 target.

The cross compiled executables are statically linked. I've given up trying to synchronize the
DE10-Nano-hosted shared libraries with the libraries that the cross compiled executables require.
The executables are larger but this is much simpler than the alternative.

#### Cross Compiler compatible with Cygwin

I'm currently using the [gcc-arm-10.3-2021.07-mingw-w64-i686-arm-none-linux-gnueabihf](
https://developer.arm.com/-/media/Files/downloads/gnu-a/10.3-2021.07/binrel/gcc-arm-10.3-2021.07-mingw-w64-i686-arm-none-linux-gnueabihf.tar.xz) cross compiler for Cygwin.  This tool chain is installed in the:<br>
<pre>
/usr/local/gcc-arm-10.3-2021.07-mingw-w64-i686-arm-none-linux-gnueabihf/
</pre>
directory. If you install the tool chain somewhere else, you will need to change your $PATH environment variable or edit the Makefile.

#### Cross Compiler for WSL

The DE10-Nano compatible cross compiler is installed using the normal Ubuntu [Advanced Packaging Tool (APT)](
http://ubuntu.com/server/docs/package-management) per below:

<pre>
$ sudo apt-get install gcc-arm-linux-gnueabihf
$ sudo apt-get install binutils-arm-linux-gnueabihf

$ arm-linux-gnueabihf-gcc --version
arm-linux-gnueabihf-gcc (Ubuntu 9.3.0-17ubuntu1~20.04) 9.3.0
Copyright (C) 2019 Free Software Foundation, Inc.
This is free software; see the source for copying conditions.  There is NO
warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.
</pre>

As this transition occurs, the older build systems (Cygwin) may become unsupported.

### Firmware Development Tools

Like the software build process, the FPGA synthesis process (using Quartus) is automated using makefiles.

Building the FPGA firmware and loading it into the target is as simple as typing:

<pre>
  $ make pgm
</pre>

For now, the FPGA firmware is volatile - it is not stored in the Target Flash Memory and must be programmed each
time the DE10-Nano is reset.  This keeps the development platform in a factory default configuration during
development.  I have a tool that is close to complete that will will allow the KS10 software to load its own
firmware into the FPGA at startup. Right now, it will load the FPGA firmware after the Quartus tool has loaded
the FPGA firmware once.  I suspect that there is a register that is uninitialized in my programming software.

Or we can program the Target Flash Memory when things are stable enough.

Although the older tools were supported on Windows, Intel has migrated the the modern Quartus toolset away from
Windows to WSL.

#### Quartus Tools for Windows

The final version of Quartus Prime Lite for Windows was version 18.1.0 from 2018.

That is what I am using today.

#### Quartus Tools for WSL

### JTAG Programmer Tools (OpenOCD)

Although the Quartus Tools comes with a JTAG programmer for the FPGA, it has some limitations.

One major irritation of the Quartus programming tool is that it cannot reset a reset a running
(or hung) processor. I have to physically touch the target unit to reset the device.

I'm hoping that OpenOCD can support the Cyclone 5 device and does not have that limitation.  Reset should
be in the JTAG string.

## Hardware Status

The KS10 Daughter Board is fully debugged: the 1MW x 36 Synchronous Static RAM works, the Secure
Digital (SDHC) card slot works, and the two FTDI FT4232 Mini Modules work.