The Console Microcontroller is implemented almost entirely by a Texas Instruments/Stellaris LM3S9B96 (ARM Cortex-M3) single-chip microcontroller. The microcontroller operates at 50 MHz and includes:

<ul>
  <li>256 KB Flash memory</li>
  <li>96 KB SRAM</li>
  <li>External Peripheral Interface (EPI). The KS10 FPGA interface is memory mapped using the EPI interface.</li>
  <li>3x Universal Asynchronous Receivers/Transmitters (UARTs). These are used for serial communication.</li>
  <li>Synchronous Serial Interface (SSI). The Secure Digital (SD) Card interface uses the SSI interface.</li>
  <li>Ethernet controller.</li>
  <li>Universal Serial Bus (USB) controller. The USB interface is currently unused.</li>
  <li>ROM Containing:</li>
  <ul>
    <li>Stellaris Boot Loader and vector table</li>
    <li>Stellaris Peripheral Driver Library (DriverLib) release for product-specific peripherals and interfaces</li>
    <li>SafeRTOS code</li>
    <li>Advanced Encryption Standard (AES) cryptography tables</li>
    <li>Cyclic Redundancy Check (CRC) error detection functionality</li>
  </ul>
</ul>