<!--
Copyright 2023 Rob Doyle
SPDX-License-Identifier: GPL-2.0
-->

<h1>Console Processor</h1>

<p>
  Unlike modern computers, the KS10 processor can’t actually bootstrap
  itself from reset without support from the console processor.
  Early PDP10 computers required the operator to key in the bootstrap
  program from the front panel interface using switches and lights.
  The DEC KS10 simplified the boot processes when it employed an
  Intel 8080 microprocessor and a board full of support circuitry to
  perform this function.
</p>

<p>
The KS10 Console provides boot and debug functionality to the
  KS10 Processor.
  Because of the extensive changes that are required for the KS10 FPGA
  implementation, the KS10 FPGA Console is significantly different
  than the original DEC KS10 Console and uses a more modern implementation.
</p>

<p>
  Physically, the Console Processor is a
  <a href="https://www.intel.com/content/dam/www/programmable/us/en/pdfs/literature/hb/cyclone-v/cv_54001.pdf">
    Arm Cortex-A9 Hard Processor System (HPS)
  </a>.
  The HPS runs
  <a href="https://en.wikipedia.org/wiki/%C3%85ngstr%C3%B6m_distribution">
    Ångström Linux
  </a>
  and the HPS provides the following peripherals (not part of the FPGA):
  <ul>
    <li>10/100/1000 Ethernet Media Access Controller (EMAC)</li>
    <li>USB 2.0 On-The-GO (OTG) controller (USB)</li>
    <li>Secure Digital/Multimedia Card (SD/MMC/SDIO)</li>
    <li>Universal Asynchronous Receiver/Transmitter (UART)</li>
    <li>Lightweight HPS-to-FPGA bridge that supports an
      <a href="https://en.wikipedia.org/wiki/Advanced_eXtensible_Interface">
        AXI4-Lite memory-mapped interface
      </a>
      to the KS10 Console interface register set.
    </li>
  </ul>
</p>

<p>
  The KS10 Console Interface Registers are memory mapped on the FPGA
  side of the
  <a href="https://en.wikipedia.org/wiki/Advanced_eXtensible_Interface">
    AXI4-Lite
  </a>
  HPS-to-FPGA bridge and all interactions between the KS10 Processor
  and the Console Processor are transacted across that bus interface.
</p>

<p>
  The Console Interface Registers provide a means for the Console
  Processor to control the KS10 and to collect KS10 status.
  The Console Interface Registers also provide a means for the Console
  Processor to have full access to the KS10 Backplane Bus which allows
  the Console Processor to read and write to KS10 memory or read
  and write to any of the Unibus Input/Output (IO) devices.
</p>

<p>
  This interface allows the Console Processor to load bootstrap
  executables or diagnostic executables directly into the KS10 memory.
</p>

<h2>Status</h2>

<p>
  The console hardware is fully implemented, robust, and stable.
  The console software is still basic but is stable and useful.
</p>

<p>
  The diagnostic status of the KS10 Console is summarized below:
</p>

<pre>
                           DIAGNOSTIC                            Result
---------------------------------------------------------------- ------
DSLTA   DECSYSTEM 2020 TELETYPE TEST . . . . . . . . . . . . . . <span style="color: #00b050">Pass</span>
</pre>
