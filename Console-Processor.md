Unlike modern computers, the KS10 processor can’t actually bootstrap itself from reset without support from the console processor.   Early PDP10 computers required the operator to key in the bootstrap program from the front panel interface using switches and lights.  The DEC KS10 simplified the boot processes when it employed an Intel 8080 microprocessor and a board full of support circuitry to perform this function.

The KS10 Console provides boot and debug functionality to the KS10 Processor.  Because of the extensive changes that are required for the KS10 FPGA implementation, the KS10 FPGA Console is significantly different than the original DEC KS10 Console and uses a more modern implementation.

Physically, the Console Processor is a Arm Cortex-A9 Hard Processor System (HPS).  The HPS runs
<a href="https://en.wikipedia.org/wiki/%C3%85ngstr%C3%B6m_distribution">Ångström Linux</a> and 
the HPS provides the following peripherals (not part of the FPGA):
<ul>
  <li>10/100/1000 Ethernet Media Access Controller (EMAC)</li>
  <li>USB 2.0 On-The-GO (OTG) controller (USB)</li>
  <li>Secure Digital/Multimedia Card (SD/MMC/SDIO)</li>
  <li>Universal Asynchronous Receiver/Transmitter (UART)</li>
  <li>Lightweight HPS-to-FPGA bridge that supports an AXI4-Lite memory-mapped interface to the KS10 Console interface register set.</li>
</ul>

Because the Console Processor has full access to the KS10 Backplane Bus, the processor can access KS10 memory and peripherals including the IO Bus (Unibus) peripherals.  This
allows the Console Processor to load a diagnostic executable directly into KS10 memory  or directly program the RH11 Massbus Disk Controller to load any of the bootstrap programs directly from any of the KS10 disk drives.

Once the KS10 FPGA is operating, the console provides the Console TTY (CTY) interface.

## Status

The console hardware is fully implemented, robust, and stable.  The console software is still basic but is stable and useful.

The diagnostic status of the KS10 Console is summarized below:

<pre>
                           DIAGNOSTIC                            SIM   TARGET
---------------------------------------------------------------- ----   ----
DSLTA   DECSYSTEM 2020 TELETYPE TEST . . . . . . . . . . . . . . Pass   Pass
</pre>