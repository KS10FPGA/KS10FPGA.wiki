<h1>Console Hardware</h1>

<p>
  The KS10 Hardware is a system comprised of an off-the-shelf Terasic
  DE10-Nano Development Kit attached to a custom KS10 Daughter Board.
</p>

<h2>Target Hardware</h2>

<h3>DE10-NANO Development Kit</h3>

<p>
  The
  <a href="https://www.terasic.com.tw/cgi-bin/page/archive.pl?Language=English&No=1046">
    DE10-Nano Development Kit
  </a>
  provides the bulk of the functionality for the KS10 system.
  The DE10-Nano provides:
  <ol>
    <li>HPS (Hard Processor System)</li>
    <ol type="a">
      <li>800MHz Dual-core ARM Cortex-A9 processor (Linux CPU).</li>
      <li>1GB DDR3 32-bit SDRAM (Linux memory).</li>
      <li>1 Gigabit Ethernet PHY with RJ45 connector (Linux device).</li>
      <li>USB OTG Port, USB Micro-AB connector (Linux device).</li>
      <li>Micro SD card socket (Linux filesystem).</li>
      <li>UART to USB, USB Mini-B connector (Linux console).</li>
    </ol>
    <li>FPGA Device</li>
    <ol type="a">
      <li>50 MHz clock sources for the HPS and FPGA.</li>
      <li>Intel Cyclone® V SE 5CSEBA6U23 device (110K LEs).</li>
      <li>Serial Flash Memory for FPGA and Software Storage.</li>
      <li>USB-Blaster II for onboard JTAG programming.</li>
      <li>HDMI video output compatible with DVI 1.0 and HDCP v1.4 (Linux device
          implemented in FPGA).
      </li>
      <li>Two 40-pin expansion headers (used by KS10 FPGA daughter board).</li>
      <li>One Arduino expansion header (used by KS10 FPGA daughter board).</li>
      <li>Status LEDs, switches, buttons, ADCs, Accelerometer, and other toys
        (not used).
      </li>
    </ol>
  </ol>
</p>

<h3>Intel Cyclone 5 System on a Chip</h3>

<p>
  The Intel Quartus tooling uses a program called Plaform Designer
  (aka Qsys) to configure the Intel Cyclone 5 System on Chip (SoC).
</p>

<p>
  A block diagram of the KS10 design as implemented on the Intel Cyclone 5
  System on Chip (SoC) is illustrated below:
</p>

<p align="center">
  <img src="images/soc.png"><br>
  <b>KS10 FPGA design on Intel Cyclone 5 System on Chip (SoC)</b>
</p>

<p>
  The DE10-Nano was chosen for this application mostly because it has
  two 40-pin expansion headers plus Arduino-compatible expansion headers.
  This provides enough FPGA IO to add external memory to the FPGA.
</p>

<p>
  Whereas the DEC KS10 Console Processor was implemented in an
  Intel 8080 microprocessor, this device implements the KS10 Console
  Processing as a Linux application.
</p>

<h3>KS10 FPGA Daughter Board</h3>


<p>
  While the DE10-Nano provides a lot of useful IO for the Console
  Processor, it does not provide the functionality that is unique to
  the KS10.
</p>

<p>
  The KS10 FPGA Daughter Board contains KS10 memory and IO interfaces
  that are not present on the DE10-Nano board. These include:
  <ol>
    <li>
      1 MW of KS10 Memory using a very high speed
      <a href="https://www.cypress.com/file/157951/download">
        Cypress Semiconductor CY7C1463KV33 2M x 18-bit Pipelined
        Synchronous Static RAM
      </a>.
      The KS10 FPGA performs all memory accesses using a two 18-bit
      word burst.
      The two word burst saves a lot of pins and does not affect
      performance because of the speed.
    </li>
    <li>SDHC (Secure Digital) card slot (used by the RP06 Disks).</li>
    <li>8x RS-232 to 2x USB (used by the DZ11 and LP20). The RS-232
      to USB connectivity is provided by two
      <a href="https://www.ftdichip.com/Support/Documents/DataSheets/Modules/DS_FT4232H_Mini_Module.pdf">
        FTDI FT4232 Mini Modules</a> - each providing 4x RS-232 devices.
    </li>
    <li>Connector for external KS10 front panel switches and status
      LEDs.
    </li>
    <li>Connector for 8x external RP06 disk drives.</li>
  </ol>
</p>

<p>Some photographs of the KS10 FPGA Daughter Board are presented below:</p>

<p align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/KS10_bd_side.jpg"><br>
  <!-- <img src="images/KS10_bd_side.jpg"> -->
  <b>KS10 FPGA Hardware (Side View)</b>
</p>

<p align="center">
  <!-- <img src="images/KS10_bd_front.jpg"> -->
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/KS10_bd_front.jpg"><br>
  <b>KS10 FPGA Hardware (Front View)</b>
</p>

<p>
  Additionally, I've chosen to add a
  <a href="https://github.com/MiSTer-devel/Main_MiSTer/wiki/USB-Hub-daughter-board">
    MiSTer USB HUB Daughter Board
  </a>
  to the board stack underneath the DE10-Nano board (not shown).
  The KS10 has 5 USB connections and the USB Hub simplifies wiring greatly.
</p>

<h3>USB Hub</h3>

<p>
  I used a
  <a href="https://github.com/MiSTer-devel/Main_MiSTer/wiki/USB-Hub-daughter-board">
    MiSTer USB Hub
  </a>
  for all the USB connections. There are a lot of USB connections.
</p>

<h2>Schematic and PWB Layout Design Information</h2>

<p>
  The Schematic and PWB Layout was generated using the
  <a href="https://www.expresspcb.com/">
    ExpressPCB Classic
  </a>
  tool set.
</p>

<p>
  A document that provides schematics, PWB layout information,
  Bill of Material, and Assembly Information is available from:
  <a href="https://github.com/KS10FPGA/KS10FPGA/wiki/DE10-Nano-IO_RD04.pdf">
    https://github.com/KS10FPGA/KS10FPGA/wiki/DE10-Nano-IO_RD04.pdf
  </a>
</p>

<p>
  A zip file containing ExpressPCB Schematic and PWB Layout files
  is also available from:
  <a href="https://github.com/KS10FPGA/KS10FPGA/wiki/DE10-Nano-IO_RD04-order.zip">
    https://github.com/KS10FPGA/KS10FPGA/wiki/DE10-Nano-IO_RD04-order.zip
  </a>
</p>

<p>
  I have an <b>untested</b> version of the Schematic and PWB layout
  that was captured in KICAD.
  If you are interested in that, please contact me.
</p>

<h2>My Target Configuration</h2>

<p>
  My KS10 development target configuration may be a little unique
  but is illustrated below for your amusement.
</p>

<p align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/hardware.png"><br>
  <b>KS10 FPGA Hardware Configuration</b>
</p>

<h3>WiFi</h3>

<p>
  It is nice to give the DE10-Nano a connection to the internet.
  The DE10-Nano does not have a built-in real-time clock and the DE10-Nano
  is just plain stupid when it does not have access to a Network Time
  Server.
  Simple things like <i>'make'</i> don't work because the file modification
  times are random.
  It is also nice to grab KS10 software directly from
  <a href="https://github.com/KS10FPGA/KS10FPGA/tree/master/code">
    GitHub
  </a>
  on occasions.
</p>

<p>
  There <i>are</i> a few
  <a href="https://www.terasic.com.tw/cgi-bin/page/archive.pl?Language=English&No=1027">
    supported USB/WiFi devices
  </a>
  that can be connected to the DE10-Nano's
  <a href="https://en.wikipedia.org/wiki/USB_On-The-Go">USB-OTG
  </a>
  port. I bought one, I couldn't find a lot of documentation on how to
  configure the DE10-Nano to use it, and I couldn't make it work.
  Even if it did work, you give up the Ethernet over USB
  <a href="https://en.wikipedia.org/wiki/RNDIS">
    Remote Network Driver Interface Specification (RNDIS)
  </a>
  connection between the Host PC and and the KS10.
  In the end, I decided it was not the preferred solution.
<p>

<p>
  For a WIFI connection, I selected an
  <a href="https://www.iogear.com/product/GWU637/">
    IOGEAR Universal Wi-Fi N Transmitter - Ethernet
    to Wi-Fi N 300Mbps (MPN GWU637)
  </a>
  Ethernet to WiFi adapter.
  I selected this device because it had decent reviews but mostly because
  Amazon Prime could deliver it on the same day that I ordered it.
  The low-level technical documentation is a little thin (users are
  dummies), but the little device is smart enough to forward DHCP from
  the WiFi to the Ethernet and forward the DE10-Nano MAC address from the
  Ethernet to the WiFi.
</p>

<p>
  I had one little problem that took some time to sort. The device
  is configured via a on-board http server.
  The configuration process would malfunction when selecting the WiFi
  SSID and password.
  Apparently the firmware as delivered does not work with Chrome or
  Mozilla. It does work with Internet Explorer (who uses that anymore?).
  There is a
  <a href="https://www.iogear.com/support/dm/driver/GWU637">
    firmware update
  </a>
  that fixes the browser compatibility issues.
</p>

<h2>Other Issues that needed to be solved.</h2>

<p>
  By default, the DE10 Nano Ethernet interface is configured
  for DHCP. That is the correct setting.
  My Ethernet is configured as follows:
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
</p>

<p>
  I wanted my router to assign the same IP address (192.168.0.13)
  to the DE10-Nano always.
  My router provides an Address Reservation feature. When the router sees
  a DHCP request, it examines the MAC address, and if that MAC address is
  in the Address Reservation table, it assigns the device the IP address
  from the Address Reservation table.
  Address reservation allows devices to have a consistent IP addresses
  without having to configure the devices to do static IP.
</p>

<p>
  However, by default, U-Boot assigns random MAC addresses to the
  Ethernet MAC. This defeats the Address Reservation function of the
  router. For this to work, U-Boot must be reconfigured to provide the
  same MAC address always. You can program the Ethernet MAC address in
  U-Boot as follows:
</p>

<p>
  When you see the "Hit any key to stop autoboot:" message at bootup,
  hit the 'any' key.
  You should see the U-Boot prompt. Type the following commands.
  <pre>
    => setenv ethaddr 00:11:22:33:44:55 (for example)
    => saveenv
    => boot
  </pre>
</p>

<p>You can pick your favorite MAC address for your DE10-Nano.</p>

<h2>Hardware Status</h2>

<p>
  The KS10 Daughter Board is fully debugged: the 1MW x 36 Synchronous
  Static RAM works, the Secure Digital (SDHC) card slot works,
  and the two FTDI FT4232 Mini Modules work.
</p>
