
The KS10 FPGA development platform was designed by Emanuel Stiebler and consists for the following components:

<ul>
  <li>Xilinx Spartan 6 XC6SLX45-2-FGG676 FPGA</li>
  <li>Texas Instruments/Stellaris LM3S9B96 (ARM Cortex-M3) single-chip microcontroller.  The details of the microcontoller is described in the section that follows.</li>
  <li>Hi-Speed Quad USB UART IC</li>
  <ul>
     <li>Port 1 is a JTAG interface that is used to program the Console Microcontroller's Flash Memory and for Software in-circuit emulation</li>
     <li>Port 2 is connected to the DZ11 Terminal Multiplexer</li>
     <li>Port 3 is connected to the DZ11 Terminal Multiplexer</li>
     <li>Port 4 is the KS10 console serial port.</li>
  </ul>
  <li>1 MW x 36 Synchronous Static RAM (SSRAM) (166 MHz)</li>
  <li>32MW x 16 SDRAM (133MHz) (not used)</li>
  <li>256 color Video Graphics Array (VGA) digital to analog converter and connector (not used)</li>
  <li>PS/2 connector for mouse and keyboard connection (not used)</li>
  <li>Micro Secure Digital (SD) connector</li>
  <li>64-Mbit 3.0 V SPI Flash Memory (S25FL064P) for bulk storage</li>
  <li>64-Mbit 3.0 V SPI Flash Memory (S25FL064P) for FPGA firmware storage.  Note the prototypes have a S25FL032P installed.</li>
</ul>

## Hardware Block Diagram

A block diagram of the hardware platform is illustrated below:

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/hw/block.png"/></p>
<p align="center">KS10 Hardware Block Diagram</p>

## Xilinx XC6SLX45 FPGA

The FPGA is a Xilinx Spartan 6 XC6SLX45-2-FGG676.  The XC6SLX45 FPGA provides the following features:

<ul>
  <li>43,661 logic cells.</li>
  <li>Configurable Logic Blocks (CLBs) which provide:</li>
  <ul>
    <li>6,822 slices. Each slice contains four 6-input Look-Up Tables (LUTs) and eight flip-flops.</li>
    <li>54,576 flip-flops.</li>
    <li>401 Kb of distributed RAM</li>
  </ul>
  <li>132 DSP slices.  The DSP slices contain multipliers among other things.</li>
  <li>2.088 Mb of block RAM</li>
  <li>358 IO pins</li>
</ul>

## Console Microcontroller

The Console Microcontroller is implemented almost entirely by a Texas Instruments/Stellaris LM3S9B96 (ARM Cortex-M3) single-chip microcontroller. The microcontroller operates at 50 MHz and includes:

<ul>
  <li>256 KB Flash memory</li>
  <li>96 KB SRAM</li>
  <li>External Peripheral Interface (EPI). The KS10 FPGA interface is memory mapped using the EPI interface.</li>
  <li>3x Universal Asynchronous Receivers/Transmitters (UARTs). These are used for serial communication.</li>
  <li>Synchronous Serial Interface (SSI). The Secure Digital (SD) Card interface uses the SSI interface.</li>
  <li>Ethernet controller.</li>
  <li>USB Controller with power distribution switch for OTG (not used)</li>
  <li>I2C Interface.  This is attached to the Real time clock (not used)</li>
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

## Hardware Status

The KS10 FPGA hardware platform is well designed and extremely stable.  The KS10 Diagnostic Software from the RED Pack executes for months at a time without crashing.