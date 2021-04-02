The KS10 FPGA implements four 36-bit registers and two 64-bit registers that are used to exchange information between the Console Microcontroller and the KS10 FPGA.

The Console Address register and the Console Data register are a pair of 36-bit registers that is used by the console to read and write to KS10 memory across the KS10 bus.   The KS10 bus transaction is controlled by a state machine.  When the transaction is completed, the state machine will update the Status Register with the results of the transaction.
The Console Instruction register is used by the console to execute a single instruction.

The FPGA Version register is a read-only register that contains a version identifier set by the FPGA firmware.
The RH11 Debug Register is a read-only register that contains status information from the RH11.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/CSL.png"/></p>

The Console Microcontroller and KS10 are interconnected by a simple non-multiplexed 16-bit bi-directional data bus.

The TI/Stellaris microcontroller address mapping is perhaps a little confusing: the External Peripheral Interface (EPI) <code>A0</code> pin is really the microcontroller <code>A1</code> signal. The <code>A0</code> signal from the microcontroller is not available for use. Instead, the microcontroller provides two “byte lane” signals: Bus Low Enable (<code>conBLE_N</code>) and Bus High Enable (<code>conBHE_N</code>). The <code>conBLE_N</code> signal is asserted (low) when data should be written to the FPGA from the low 8-bits of the 16-bit data bus and <code>conBHE_N</code> is asserted (low) when data should be written to the FPGA from the high 8-bits of the 16-bit data bus.  In this configuration, it can be assumed that the microcontroller <code>A0</code> signal is always zero and therefore it is not necessary for the microcontroller to supply the signal.   The byte lanes are not decoded for read access to the FPGA: the microcontroller simply ignores any bus signals that are not relevant to the access being performed.

The read (<code>conRD_N</code>) and write (<code>conWR_N</code>) signals control FPGA access.

Although the processor status can be obtained by polling the Console Status Register, the (<code>haltLED</code>) signal is provided to indicate when the processor is halted.  This is mostly useful in the simulation environment.
Lastly, an interrupt signal (<code>conINTR_N</code>) is required to implement the KS10 FPGA/Console CTY Interface protocol.

This interface is illustrated below:

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/cslregs.png"/></p>

## Console Interface Bus Design

The console microcontroller bus interface is asynchronous and must be synchronized to the KS10 clock where necessary.
The console read operation is kept asynchronous. The read hardware consists of an address decoder, a data bus multiplexer, and a bidirectional bus interface.

The console write operation is synchronized to the KS10 bus clock – this includes the <code>conWR_N</code>, the <code>conBLE_N</code>, and the <code>conBHE_N</code> signals.

A timing diagram of a console bus read/write operation is illustrated below:

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/csl/bus_timing.png"/></p>
<p align="center">Console Microcontroller Interface Read/Write Cycle Timing Diagram</p>

## Console Interface Memory Map

The Console Interface Registers are memory mapped from the point-of-view of the Console Microcontroller and are otherwise not visible to the KS10. These registers are little-endian.

A 64-bit aligned address space is reserved for each of the 36-bit register and each 36-bit register is right justified in that 64-bit address space.

The Console Interface Memory Map is summarized below:


<div>
  <div align="center">
    <table border="1">
      <thead>
        <col width="100">
        <col width="500">
        <tr>
          <td colspan="5"><p align="center"><strong>Console Interface Register Memory Map</strong></p></td>
        </tr>
        <tr>
          <td><p align="center"><strong>Address</strong></p></td>
          <td><p align="center"><strong>Description</strong></p></td>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td><p align="center">0x00</td>
          <td><p align="left">Console Address Register bits 28-35</td>
        </tr>
        <tr>
          <td><p align="center">0x01</td>
          <td><p align="left">Console Address Register bits 20-27</td>
        </tr>
        <tr>
          <td><p align="center">0x02</td>
          <td><p align="left">Console Address Register bits 12-19</td>
        </tr>
        <tr>
          <td><p align="center">0x03</td>
          <td><p align="left">Console Address Register bits 4-11</td>
        </tr>
        <tr>
          <td><p align="center">0x04</td>
          <td><p align="left">Console Address Register bits 0-3</td>
        </tr>
        <tr>
          <td><p align="center">0x05</td>
          <td><p align="left">Reserved</td>
        </tr>
        <tr>
          <td><p align="center">0x06</td>
          <td><p align="left">Reserved</td>
        </tr>
        <tr>
          <td><p align="center">0x07</td>
          <td><p align="left">Reserved</td>
        </tr>
        <tr>
          <td><p align="center">0x08</td>
          <td><p align="left">Console Data Register bits 28-35</td>
        </tr>
        <tr>
          <td><p align="center">0x09</td>
          <td><p align="left">Console Data Register bits 20-27</td>
        </tr>
        <tr>
          <td><p align="center">0x0a</td>
          <td><p align="left">Console Data Register bits 12-19</td>
        </tr>
        <tr>
          <td><p align="center">0x0b</td>
          <td><p align="left">Console Data Register bits 4-11</td>
        </tr>
        <tr>
          <td><p align="center">0x0c</td>
          <td><p align="left">Console Data Register bits 0-3</td>
        </tr>
        <tr>
          <td><p align="center">0x0d</td>
          <td><p align="left">Reserved</td>
        </tr>
        <tr>
          <td><p align="center">0x0e</td>
          <td><p align="left">Reserved</td>
        </tr>
        <tr>
          <td><p align="center">0x0f</td>
          <td><p align="left">Reserved</td>
        </tr>
        <tr>
          <td><p align="center">0x10</td>
          <td><p align="left">Console Instruction Register bits 28-35</td>
        </tr>
        <tr>
          <td><p align="center">0x11</td>
          <td><p align="left">Console Instruction Register bits 20-27</td>
        </tr>
        <tr>
          <td><p align="center">0x12</td>
          <td><p align="left">Console Instruction Register bits 12-19</td>
        </tr>
        <tr>
          <td><p align="center">0x13</td>
          <td><p align="left">Console Instruction Register bits 4-11</td>
        </tr>
        <tr>
          <td><p align="center">0x14</td>
          <td><p align="left">Console Instruction Register bits 0-3</td>
        </tr>
        <tr>
          <td><p align="center">0x15</td>
          <td><p align="left">Reserved</td>
        </tr>
        <tr>
          <td><p align="center">0x16</td>
          <td><p align="left">Reserved</td>
        </tr>
        <tr>
          <td><p align="center">0x17</td>
          <td><p align="left">Reserved</td>
        </tr>
        <tr>
          <td><p align="center">0x18</td>
          <td><p align="left">Console Control/Status Register bits 24-31</td>
        </tr>
        <tr>
          <td><p align="center">0x19</td>
          <td><p align="left">Console Control/Status Register bits 16-23</td>
        </tr>
        <tr>
          <td><p align="center">0x1a</td>
          <td><p align="left">Console Control/Status Register bits 8-15</td>
        </tr>
        <tr>
          <td><p align="center">0x1b</td>
          <td><p align="left">Console Control/Status Register bits 0-7</td>
        </tr>
        <tr>
          <td><p align="center">0x1c</td>
          <td><p align="left">DZ11 Control Register bits 24-31</td>
        </tr>
        <tr>
          <td><p align="center">0x1d</td>
          <td><p align="left">DZ11 Control Register bits 16-23</td>
        </tr>
        <tr>
          <td><p align="center">0x1e</td>
          <td><p align="left">DZ11 Control Register bits 8-15</td>
        </tr>
        <tr>
          <td><p align="center">0x1f</td>
          <td><p align="left">DZ11 Control Register bits 0-7</td>
        </tr>
        <tr>
          <td><p align="center">0x20</td>
          <td><p align="left">LP20 Control Register bits 24-31</td>
        </tr>
        <tr>
          <td><p align="center">0x21</td>
          <td><p align="left">LP20 Control Register bits 16-23</td>
        </tr>
        <tr>
          <td><p align="center">0x22</td>
          <td><p align="left">LP20 Control Register bits 8-15</td>
        </tr>
        <tr>
          <td><p align="center">0x23</td>
          <td><p align="left">LP20 Control Register bits 0-7</td>
        </tr>
        <tr>
          <td><p align="center">0x24</td>
          <td><p align="left">RPXX Control Register bits 24-31</td>
        </tr>
        <tr>
          <td><p align="center">0x25</td>
          <td><p align="left">RPXX Control Register bits 16-23</td>
        </tr>
        <tr>
          <td><p align="center">0x26</td>
          <td><p align="left">RPXX Control Register bits 8-15</td>
        </tr>
        <tr>
          <td><p align="center">0x27</td>
          <td><p align="left">RPXX Control Register bits 0-7</td>
        </tr>
        <tr>
          <td><p align="center">0x28</td>
          <td><p align="left">DUP11 Control Register bits 24-31</td>
        </tr>
        <tr>
          <td><p align="center">0x29</td>
          <td><p align="left">DUP11 Control Register bits 16-23</td>
        </tr>
        <tr>
          <td><p align="center">0x2a</td>
          <td><p align="left">DUP11 Control Register bits 8-15</td>
        </tr>
        <tr>
          <td><p align="center">0x2b</td>
          <td><p align="left">DUP11 Control Register bits 0-7</td>
        </tr>
        <tr>
          <td><p align="center">0x2c</td>
          <td><p align="left">Reserved</td>
        </tr>
        <tr>
          <td><p align="center">0x2d</td>
          <td><p align="left">Reserved</td>
        </tr>
        <tr>
          <td><p align="center">0x2e</td>
          <td><p align="left">Reserved</td>
        </tr>
        <tr>
          <td><p align="center">0x2f</td>
          <td><p align="left">Reserved</td>
        </tr>
        <tr>
          <td><p align="center">0x30</td>
          <td><p align="left">Reserved</td>
        </tr>
        <tr>
          <td><p align="center">0x31</td>
          <td><p align="left">Reserved</td>
        </tr>
        <tr>
          <td><p align="center">0x32</td>
          <td><p align="left">Reserved</td>
        </tr>
        <tr>
          <td><p align="center">0x33</td>
          <td><p align="left">Reserved</td>
        </tr>
        <tr>
          <td><p align="center">0x34</td>
          <td><p align="left">Reserved</td>
        </tr>
        <tr>
          <td><p align="center">0x35</td>
          <td><p align="left">Reserved</td>
        </tr>
        <tr>
          <td><p align="center">0x36</td>
          <td><p align="left">Reserved</td>
        </tr>
        <tr>
          <td><p align="center">0x37</td>
          <td><p align="left">Reserved</td>
        </tr>
        <tr>
          <td><p align="center">0x38</td>
          <td><p align="left">Reserved</td>
        </tr>
        <tr>
          <td><p align="center">0x39</td>
          <td><p align="left">Reserved</td>
        </tr>
        <tr>
          <td><p align="center">0x3a</td>
          <td><p align="left">Reserved</td>
        </tr>
        <tr>
          <td><p align="center">0x3b</td>
          <td><p align="left">Reserved</td>
        </tr>
        <tr>
          <td><p align="center">0x3c</td>
          <td><p align="left">Debug Control/Status Register bits 24-31</td>
        </tr>
        <tr>
          <td><p align="center">0x3d</td>
          <td><p align="left">Debug Control/Status Register bits 16-23</td>
        </tr>
        <tr>
          <td><p align="center">0x3e</td>
          <td><p align="left">Debug Control/Status Register bits 8-15</td>
        </tr>
        <tr>
          <td><p align="center">0x3f</td>
          <td><p align="left">Debug Control/Status Register bits 0-7</td>
        </tr>
        <tr>
          <td><p align="center">0x40</td>
          <td><p align="left">Debug Breakpoint Address Register bits 28-35</td>
        </tr>
        <tr>
          <td><p align="center">0x41</td>
          <td><p align="left">Debug Breakpoint Address Register bits 20-27</td>
        </tr>
        <tr>
          <td><p align="center">0x42</td>
          <td><p align="left">Debug Breakpoint Address Register bits 12-19</td>
        </tr>
        <tr>
          <td><p align="center">0x43</td>
          <td><p align="left">Debug Breakpoint Address Register bits 4-11</td>
        </tr>
        <tr>
          <td><p align="center">0x44</td>
          <td><p align="left">Debug Breakpoint Address Register bits 0-3</td>
        </tr>
        <tr>
          <td><p align="center">0x45</td>
          <td><p align="left">Reserved</td>
        </tr>
        <tr>
          <td><p align="center">0x46</td>
          <td><p align="left">Reserved</td>
        </tr>
        <tr>
          <td><p align="center">0x47</td>
          <td><p align="left">Reserved</td>
        </tr>
        <tr>
          <td><p align="center">0x48</td>
          <td><p align="left">Debug Breakpoint Mask Register bits 28-35</td>
        </tr>
        <tr>
          <td><p align="center">0x49</td>
          <td><p align="left">Debug Breakpoint  Mask Register bits 20-27</td>
        </tr>
        <tr>
          <td><p align="center">0x4a</td>
          <td><p align="left">Debug Breakpoint  Mask Register bits 12-19</td>
        </tr>
        <tr>
          <td><p align="center">0x4b</td>
          <td><p align="left">Debug Breakpoint  Mask Register bits 4-11</td>
        </tr>
        <tr>
          <td><p align="center">0x4c</td>
          <td><p align="left">Debug Breakpoint  Mask Register bits 0-3</td>
        </tr>
        <tr>
          <td><p align="center">0x4d</td>
          <td><p align="left">Reserved</td>
        </tr>
        <tr>
          <td><p align="center">0x4e</td>
          <td><p align="left">Reserved</td>
        </tr>
        <tr>
          <td><p align="center">0x4f</td>
          <td><p align="left">Reserved</td>
        </tr>
        <tr>
          <td><p align="center">0x50</td>
          <td><p align="left">Debug Instruction Trace Register bits 56-63</td>
        </tr>
        <tr>
          <td><p align="center">0x51</td>
          <td><p align="left">Debug Instruction Trace Register bits 48-55</td>
        </tr>
        <tr>
          <td><p align="center">0x52</td>
          <td><p align="left">Debug Instruction Trace Register bits 40-47</td>
        </tr>
        <tr>
          <td><p align="center">0x53</td>
          <td><p align="left">Debug Instruction Trace Register bits 32-39</td>
        </tr>
        <tr>
          <td><p align="center">0x54</td>
          <td><p align="left">Debug Instruction Trace Register bits 24-31</td>
        </tr>
        <tr>
          <td><p align="center">0x55</td>
          <td><p align="left">Debug Instruction Trace Register bits 16-23</td>
        </tr>
        <tr>
          <td><p align="center">0x56</td>
          <td><p align="left">Debug Instruction Trace Register bits 8-15</td>
        </tr>
        <tr>
          <td><p align="center">0x57</td>
          <td><p align="left">Debug Instruction Trace Register bits 0-7</td>
        </tr>
        <tr>
          <td><p align="center">0x58</td>
          <td><p align="left">Debug PC and IR bits 56-63</td>
        </tr>
        <tr>
          <td><p align="center">0x59</td>
          <td><p align="left">Debug PC and IR bits 48-55</td>
        </tr>
        <tr>
          <td><p align="center">0x5a</td>
          <td><p align="left">Debug PC and IR bits 40-47</td>
        </tr>
        <tr>
          <td><p align="center">0x5b</td>
          <td><p align="left">Debug PC and IR bits 32-39</td>
        </tr>
        <tr>
          <td><p align="center">0x5c</td>
          <td><p align="left">Debug PC and IR bits 24-31</td>
        </tr>
        <tr>
          <td><p align="center">0x5d</td>
          <td><p align="left">Debug PC and IR bits 16-23</td>
        </tr>
        <tr>
          <td><p align="center">0x5e</td>
          <td><p align="left">Debug PC and IR bits 8-15</td>
        </tr>
        <tr>
          <td><p align="center">0x5f</td>
          <td><p align="left">Debug PC and IR bits 0-7</td>
        </tr>
        <tr>
          <td><p align="center">0x60</td>
          <td><p align="left">Reserved</td>
        </tr>
        <tr>
          <td><p align="center">0x61</td>
          <td><p align="left">Reserved</td>
        </tr>
        <tr>
          <td><p align="center">0x62</td>
          <td><p align="left">Reserved</td>
        </tr>
        <tr>
          <td><p align="center">0x63</td>
          <td><p align="left">Reserved</td>
        </tr>
        <tr>
          <td><p align="center">0x64</td>
          <td><p align="left">Reserved</td>
        </tr>
        <tr>
          <td><p align="center">0x65</td>
          <td><p align="left">Reserved</td>
        </tr>
        <tr>
          <td><p align="center">0x66</td>
          <td><p align="left">Reserved</td>
        </tr>
        <tr>
          <td><p align="center">0x67</td>
          <td><p align="left">Reserved</td>
        </tr>
        <tr>
          <td><p align="center">0x68</td>
          <td><p align="left">Reserved</td>
        </tr>
        <tr>
          <td><p align="center">0x69</td>
          <td><p align="left">Reserved</td>
        </tr>
        <tr>
          <td><p align="center">0x6a</td>
          <td><p align="left">Reserved</td>
        </tr>
        <tr>
          <td><p align="center">0x6b</td>
          <td><p align="left">Reserved</td>
        </tr>
        <tr>
          <td><p align="center">0x6c</td>
          <td><p align="left">Reserved</td>
        </tr>
        <tr>
          <td><p align="center">0x6d</td>
          <td><p align="left">Reserved</td>
        </tr>
        <tr>
          <td><p align="center">0x6e</td>
          <td><p align="left">Reserved</td>
        </tr>
        <tr>
          <td><p align="center">0x6f</td>
          <td><p align="left">Reserved</td>
        </tr>
        <tr>
          <td><p align="center">0x70</td>
          <td><p align="left">RH11 Debug Register bits 56-63</td>
        </tr>
        <tr>
          <td><p align="center">0x71</td>
          <td><p align="left">RH11 Debug Register bits 48-55</td>
        </tr>
        <tr>
          <td><p align="center">0x72</td>
          <td><p align="left">RH11 Debug Register bits 40-47</td>
        </tr>
        <tr>
          <td><p align="center">0x73</td>
          <td><p align="left">RH11 Debug Register bits 32-39</td>
        </tr>
        <tr>
          <td><p align="center">0x74</td>
          <td><p align="left">RH11 Debug Register bits 24-31</td>
        </tr>
        <tr>
          <td><p align="center">0x75</td>
          <td><p align="left">RH11 Debug Register bits 16-23</td>
        </tr>
        <tr>
          <td><p align="center">0x76</td>
          <td><p align="left">RH11 Debug Register bits 8-15</td>
        </tr>
        <tr>
          <td><p align="center">0x77</td>
          <td><p align="left">RH11 Debug Register bits 0-7</td>
        </tr>
        <tr>
          <td><p align="center">0x78</td>
          <td><p align="left">Firmware Version Byte 0</td>
        </tr>
        <tr>
          <td><p align="center">0x79</td>
          <td><p align="left">Firmware Version Byte 1</td>
        </tr>
        <tr>
          <td><p align="center">0x7a</td>
          <td><p align="left">Firmware Version Byte 2</td>
        </tr>
        <tr>
          <td><p align="center">0x7b</td>
          <td><p align="left">Firmware Version Byte 3</td>
        </tr>
        <tr>
          <td><p align="center">0x7c</td>
          <td><p align="left">Firmware Version Byte 4</td>
        </tr>
        <tr>
          <td><p align="center">0x7d</td>
          <td><p align="left">Firmware Version Byte 5</td>
        </tr>
        <tr>
          <td><p align="center">0x7e</td>
          <td><p align="left">Firmware Version Byte 6</td>
        </tr>
        <tr>
          <td><p align="center">0x7f</td>
          <td><p align="left">Firmware Version Byte 7</td>
        </tr>
      </tbody>
    </table>
  </div>
</div>

## Console Interface Register Set

The following sections detail the Console Interface register set.

### Console Control/Status Register

The Console Control/Status Register is used to control the KS10 FPGA and to obtain status from the KS10 FPGA.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/csl/ccsr.png"/></p>
<p align="center">Console Control/Status Register</p>

<p align="center">Console Control/Status Register Definition</p>
<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/csl/ccsr_def.png"/></p>

### Console Data Register

The Console Data Register is a 36-bit register that provides the data during a console-initiated memory or IO write transaction. The Console Data Register also receives the data that that is read during a console-initiated memory or IO read transaction.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/csl/cdr.png"/></p>
<p align="center">Console Data Register</p>

### Console Address Register

The address that is used by the KS10 FPGA backplane bus is supplied by the Console Address Register.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/csl/car.png"/></p>
<p align="center">Console Address Register</p>

The address register definition is identical to the backplane bus definition that is described in Section 3.1, i.e., the bits of the Console Address Register are directly applied, 1:1, to the address bus of the backplane.

### Console Instruction Register

The Console Instruction Register is a 36-bit IO register located at IO Address o200000.  After the KS10 Microcode initializes the KS10 micro-machine it fetches the contents of the Console Instruction Register and executes that instruction.

Normally this is a JRST instruction that jumps to the starting address of the boot loader or diagnostic code although the implementation places no constraints on the instruction that placed in this register.  A JRST Instruction is opcode o254.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/csl/cir.png"/></p>
<p align="center">Console Instruction Register</p>

### DZ11 Console Control Register

The DZ11 Modem Control lines are not available external to the KS10 FPGA Board.  The DZ11 Console Control Register is used to configure the DZ11 Modem Status register.  It also controls the DZ11 loopback.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/csl/dz11ccr.png"/></p>
<p align="center">DZ11 Console Control Register</p>

<div>
  <div align="center">
    <table border="1">
      <thead>
        <col width="100">
        <col width="100">
        <col width="100">
        <col width="450">
        <tr>
          <td colspan="4"><p align="center"><strong>DZ11 Console Control Register (DZCCR) Definition</strong></p></td>
        </tr>
        <tr>
          <td><p align="center"><strong>Bit(s)</strong></p></td>
          <td><p align="center"><strong>Mnemonic</strong></p></td>
          <td><p align="center"><strong>R/W</strong></p></td>
          <td><p align="center"><strong>Description</strong></p></td>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td><p align="center">0-15</p></td>
          <td><p align="center">Reserved</p></td>
          <td><p align="center">R/W</p></td>
          <td>
            <p align="left">
              Reserved<br>
              Unused bits are read/write
            </p>
          </td>
        </tr>
      <tbody>
        <tr>
          <td><p align="center">16-23</p></td>
          <td><p align="center">CO[7:0]</p></td>
          <td><p align="center">R/W</p></td>
          <td>
            <p align="left">Carrier Sense<br>
              These bits are reflected in the DZ11 Modem Status Register bits 15 through 8.
            </p>
          </td>
        </tr>
        <tr>
          <td><p align="center">24-31</p></td>
          <td><p align="center">RI[7:0]</p></td>
          <td><p align="center">R/W</p></td>
          <td>
            <p align="left">Ring Indication<br>
              These bits are reflected in the DZ11 Modem Status Register bits 7 through 0.
            </p>
          </td>
        </tr>
      </tbody>
    </table>
  </div>
</div>

### RH11 Console Control Register

The RH11 Console Control Register controls the status of the various RP06 disk drives. Real RP06 disk drives provided controls are not emulated in the FPGA because of the SDHC media.  These are:

<ol>
  <li>Disk unit present or absent</li>
  <li>Disk unit online or offline</li>
  <li>Disk unit write protected or write enabled</li>
</ol>

The RH11 Console Control Register provides equivalent functionality.   Console commands have been added to control the disk operation.

### RH11 Debug Register

The RH11 Debug Register is a register that is not present on a DEC KS10.  It is present only to facilitate debugging the KS10 FPGA RH11 Disk Controller.  The FPGA design makes it difficult to probe inside the RH11 and RP06 controllers to get status.  This register also provides Disk Drive blinking lights.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/csl/rh11debug.png"/></p>
<p align="center">RH11 Debug Register</p>

The bit definitions of the RH11 Debug Register is defined below.

<div>
  <div align="center">
    <table border="1">
      <thead>
        <col width="100">
        <col width="100">
        <col width="100">
        <col width="450">
        <tr>
          <td colspan="4"><p align="center"><strong>RH11 Debug Register Definitions</strong></p></td>
        </tr>
        <tr>
          <td><p align="center"><strong>Bit(s)</strong></p></td>
          <td><p align="center"><strong>Mnemonic</strong></p></td>
          <td><p align="center"><strong>R/W</strong></p></td>
          <td><p align="center"><strong>Description</strong></p></td>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td><p align="center">0-7</p></td>
          <td><p align="center">STATE</p></td>
          <td><p align="center">R</p></td>
          <td>
            <p align="left">
              SDHC Card State Machine State<br>
              STATE contains the current state of the State Machine that manages the interface to the SD Card.
            </p>
          </td>
        </tr>
        <tr>
          <td><p align="center">8-15</p></td>
          <td><p align="center">ERRNUM</p></td>
          <td><p align="center">R</p></td>
          <td>
            <p align="left">
             Error Number<br>
             When the State Machine detects an issue with the SD Card interface, the State Machine records
             ERRNUM which uniquely describes the circumstances of the failure.
            </p>
          </td>
        </tr>
        <tr>
          <td><p align="center">16-23</p></td>
          <td><p align="center">ERRVAL</p></td>
          <td><p align="center">R</p></td>
          <td>
            <p align="left">
              Error Value<br>
              When the State Machine detects an unexpected or incorrect response from the
              SD Card, the State Machine records response of the SD Card in ERRVAL.
            </p>
          </td>
        </tr>
        <tr>
          <td><p align="center">24</p></td>
          <td><p align="center">DISK0</p></td>
          <td><p align="center">R</p></td>
          <td><p align="left">Disk 0 Activity LED</p></td>
        </tr>
        <tr>
          <td><p align="center">25</p></td>
          <td><p align="center">DISK1</p></td>
          <td><p align="center">R</p></td>
          <td><p align="left">Disk 1 Activity LED</p></td>
        </tr>
        <tr>
          <td><p align="center">26</p></td>
          <td><p align="center">DISK2</p></td>
          <td><p align="center">R</p></td>
          <td><p align="left">Disk 2 Activity LED</p></td>
        </tr>
        <tr>
          <td><p align="center">27</p></td>
          <td><p align="center">DISK3</p></td>
          <td><p align="center">R</p></td>
          <td><p align="left">Disk 3 Activity LED</p></td>
        </tr>
        <tr>
          <td><p align="center">28</p></td>
          <td><p align="center">DISK4</p></td>
          <td><p align="center">R</p></td>
          <td><p align="left">Disk 4 Activity LED</p></td>
        </tr>
        <tr>
          <td><p align="center">29</p></td>
          <td><p align="center">DISK5</p></td>
          <td><p align="center">R</p></td>
          <td><p align="left">Disk 5 Activity LED</p></td>
        </tr>
        <tr>
          <td><p align="center">30</p></td>
          <td><p align="center">DISK6</p></td>
          <td><p align="center">R</p></td>
          <td><p align="left">Disk 6 Activity LED</p></td>
        </tr>
        <tr>
          <td><p align="center">31</p></td>
          <td><p align="center">DISK7</p></td>
          <td><p align="center">R</p></td>
          <td><p align="left">Disk 7 Activity LED</p></td>
        </tr>
        <tr>
          <td><p align="center">32-47</p></td>
          <td><p align="center">WRCNT</p></td>
          <td><p align="center">R</p></td>
          <td>
            <p align="left">
              Number of Disk Writes<br>
              This is a 16-bit counter that is incremented on each write operation.
            </p>
          </td>
        </tr>
        <tr>
          <td><p align="center">48-63</p></td>
          <td><p align="center">RDCNT</p></td>
          <td><p align="center">R</p></td>
          <td>
            <p align="left">
              Number of Disk Reads<br>
              This is a 16-bit counter that is incremented on each read operation.
            </p>
          </td>
        </tr>
      </tbody>
    </table>
  </div>
</div>

### Firmware Version Register (FVR)

The Firmware Version Register is used for basic diagnostics and to allow the console to print the firmware revision of the FPGA.

One of the first tests that the console will perform is to attempt to read the contents of the Firmware Version Register from the FPGA.  If the result is not consistent with the expected results, the console will print an error message and not attempt to boot the KS10 processor.

This test verifies that the FPGA is programmed and that there is a working bus connection between the console microcontroller and the FPGA.

The format of the Firmware Version Register is summarized below.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/csl/fvr.png"/></p>
<p align="center">Firmware Version Register</p>

The bit definitions of the Firmware Version Register is defined below.

<div>
  <div align="center">
    <table border="1">
      <thead>
        <col width="75">
        <col width="75">
        <col width="75">
        <col width="75">
        <col width="450">
        <tr>
          <td colspan="5"><p align="center"><strong>Console Firmware Version Register Definitions</strong></p></td>
        </tr>
        <tr>
          <td><p align="center"><strong>Byte</strong></p></td>
          <td><p align="center"><strong>Value</strong></p></td>
          <td><p align="center"><strong>ASCII</strong></p></td>
          <td><p align="center"><strong>R/W</strong></p></td>
          <td><p align="center"><strong>Description</strong></p></td>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td><p align="center">0</p></td>
          <td><p align="center">0x52</p></td>
          <td><p align="center">'R'</p></td>
          <td><p align="center">R</p></td>
          <td><p align="left">Always 'R'</p></td>
        </tr>
        <tr>
          <td><p align="center"1</p></td>
          <td><p align="center">0x45</p></td>
          <td><p align="center">'E'</p></td>
          <td><p align="center">R</p></td>
          <td><p align="left">Always 'R'</p></td>
        </tr>
        <tr>
          <td><p align="center">2</p></td>
          <td><p align="center">0x56</p></td>
          <td><p align="center">'E'</p></td>
          <td><p align="center">R</p></td>
          <td><p align="left">Always 'E'</p></td>
        </tr>
        <tr>
          <td><p align="center">3</p></td>
          <td><p align="center">*</p></td>
          <td><p align="center">*</p></td>
          <td><p align="center">R</p></td>
          <td><p align="left">Major Revision MS Byte</p></td>
        </tr>
        <tr>
          <td><p align="center">4</p></td>
          <td><p align="center">*</p></td>
          <td><p align="center">*</p></td>
          <td><p align="center">R</p></td>
          <td><p align="left">Major Revision LS Byte</p></td>
        </tr>
        <tr>
          <td><p align="center">5</p></td>
          <td><p align="center">0x2e</p></td>
          <td><p align="center">'.'</p></td>
          <td><p align="center">R</p></td>
          <td><p align="left">Always '.'</p></td>
        </tr>
        <tr>
          <td><p align="center">6</p></td>
          <td><p align="center">*</p></td>
          <td><p align="center">*</p></td>
          <td><p align="center">R</p></td>
          <td><p align="left">Minor Revision MS Byte</p></td>
        </tr>
        <tr>
          <td><p align="center">7</p></td>
          <td><p align="center">*</p></td>
          <td><p align="center">*</p></td>
          <td><p align="center">R</p></td>
          <td><p align="left">Minor Revision LS Byte</p></td>
        </tr>
        <tr>
          <td colspan="5">
           <p align="left">
             * Contents depend of firmware revision which is built into the firmware.<br>
             When printed, the firmware version register looks something like "REV23.45"
           </p>
          </td>
        </tr>
      </tbody>
    </table>
  </div>
</div>

### KS10 Debug Registers

The KS10 FPGA has a number of new control registers that are not present on a DEC KS10. These exist to work around oddities in the modern peripheral devices and to add debug/trace capabilities to the KS10 CPU.

These registers are enumerated in the following sections.

#### KS10 Debug Control/Status Register (DCSR)

The Debug Control/Status Register controls the operation of the Debug Interface.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/csl/dcsr.png"/></p>
<p align="center">Debug Control/Status Register</p>

The bit definitions of the Debug Control/Status Register is defined below.

<div>
  <div align="center">
    <table border="1">
      <thead>
        <col width="75">
        <col width="100">
        <col width="75">
        <col width="75">
        <col width="75">
        <col width="350">
        <tr>
          <td colspan="6"><p align="center"><strong>Debug Control/Status Register (DCSR) Definitions</strong></p></td>
        </tr>
        <tr>
          <td><p align="center"><strong>Bit(s)</strong></p></td>
          <td><p align="center"><strong>Mnemonic</strong></p></td>
          <td><p align="center"><strong>R/W</strong></p></td>
          <td><p align="center"><strong>Init</strong></p></td>
          <td colspan="2"><p align="center"><strong>Description</strong></p></td>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td><p align="center">0-8</p></td>
          <td><p align="center">Reserved</p></td>
          <td><p align="center">R/W</p></td>
          <td><p align="center">-</p></td>
          <td colspan="2"><p align="left">Reserved<br> Unused bits are read/write</p></td>
        </tr>
        <tr>
          <td rowspan="6"><p align="center">9-11</p></td>
          <td rowspan="6"><p align="center">BRCMD</p></td>
          <td rowspan="6"><p align="center">R/W</p></td>
          <td rowspan="6"><p align="center">0</p></td>
          <td colspan="2">><p align="left">Breakpoint Command</p></td>
        </tr>
        <tr>
          <td><p align="center">0</p></td>
          <td><p align="left">Trigger Disable</p></td>
        </tr>
        <tr>
          <td><p align="center">1</p></td>
          <td><p align="left">Trigger on Address Match</p></td>
        </tr>
        <tr>
          <td><p align="center">2</p></td>
          <td><p align="left">Trigger on Trace Buffer Full</p></td>
        </tr>
        <tr>
          <td><p align="center">2</p></td>
          <td><p align="left">Trigger on Address Match  or Trace Buffer Full</p></td>
        </tr>
        <tr>
          <td><p align="center">4-7</p></td>
          <td><p align="left">Reserved</p></td>
        </tr>
        <tr>
          <td><p align="center">12</p></td>
          <td><p align="center">Reserved</p></td>
          <td><p align="center">R/W</p></td>
          <td><p align="center">-</p></td>
          <td colspan="2"><p align="left">Reserved<br> Unused bits are read/write</p></td>
        </tr>
        <tr>
          <td rowspan="4"><p align="center">13-15</p></td>
          <td rowspan="4"><p align="center">BRSTATE</p></td>
          <td rowspan="4"><p align="center">R</p></td>
          <td rowspan="4"><p align="center">0</p></td>
          <td colspan="2"><p align="left">Breakpoint State<br>Writes ignored.
        </tr>
       <tr>
          <td><p align="center">0</p></td>
          <td><p align="left">Breakpoint Idle</p></td>
        </tr>
       <tr>
          <td><p align="center">1</p></td>
          <td><p align="left">Breakpoint Waiting for Trigger</p></td>
        </tr>
        <tr>
          <td><p align="center">2-7</p></td>
          <td><p align="left">Reserved</p></td>
        </tr>
       <tr>
          <td><p align="center">16-23</p></td>
          <td><p align="center">Reserved</p></td>
          <td><p align="center">R/W</p></td>
          <td><p align="center">-</p></td>
          <td colspan="2"><p align="left">Reserved<br> Unused bits are read/write</p></td>
        </tr>
        <tr>
          <td rowspan="6"><p align="center">24-26</p></td>
          <td rowspan="6"><p align="center">TRCMD</p></td>
          <td rowspan="6"><p align="center">R/W</p></td>
          <td rowspan="6"><p align="center">0</p></td>
          <td colspan="2"><p align="left">Trace Command
        </tr>
        <tr>
          <td><p align="center">0</p></td>
          <td>
            <p align="left">
              Reset Command<br>
              This command will cause the Trace System to:
              <ol>
                <li>Immediately stop trace acquisition (if it is acquiring trace data), and</li>
                <li>Disarm the address match, and</li>
                <li>Flush the trace buffer.</li>
              </ol>
              (This sets the Trace State back to Idle)
            </p>
          </td>
        </tr>
        <tr>
          <td><p align="center">1</p></td>
          <td>
            <p align="left">Trigger Command<br>This command will cause the Trace System to trigger immediately and begin acquiring trace data.</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">2</p></td>
          <td><p align="left">Trigger on Address Match Command<br>This command arms the trace match logic.</p></td>
        </tr>
        <tr>
          <td><p align="center">3</p></td>
          <td><p align="left">Stop Command<br>This command will stop Trace acquisition.</p></td>
        </tr>
        <tr>
          <td><p align="center">4-7</p></td>
          <td><p align="left">Reserved</p></td>
        </tr>
        <tr>
          <td rowspan="6"><p align="center">27-29</p></td>
          <td rowspan="6"><p align="center">TRSTATE</p></td>
          <td rowspan="6"><p align="center">R</p></td>
          <td rowspan="6"><p align="center">0</p></td>
          <td colspan="2"><p align="left">Trace State<br>Writes Ignored.
        </tr>
        <tr>
          <td><p align="center">0</p></td>
          <td><p align="left">Trace Idle</p></td>
        </tr>
        <tr>
          <td><p align="center">1</p></td>
          <td><p align="left">Trace Armed<br>In this state, the Debug Unit is waiting for and Address Match</p></td>
        </tr>
        <tr>
          <td><p align="center">2</p></td>
          <td><p align="left">Trace Active<br>In this state, the Debug Unit is acquiring instruction trace data.</p></td>
        </tr>
        <tr>
          <td><p align="center">3</p></td>
          <td><p align="left">Trace Done<br>In this state, the Debug Unit  has acquired instruction trace data.</p></td>
        </tr>
        <tr>
          <td><p align="center">4-7</p></td>
          <td><p align="left">Reserved</p></td>
        </tr>
        <tr>
          <td><p align="center">30</p></td>
          <td><p align="center">TRFULL</p></td>
          <td><p align="center">R</p></td>
          <td><p align="center">-</p></td>
          <td colspan="2"><p align="left">Trace Buffer Full<br>Writes ignored.<br>This signal is asserted when the Trace Buffer is full.</p></td>
        </tr>
        <tr>
          <td><p align="center">31</p></td>
          <td><p align="center">TREMPTY</p></td>
          <td><p align="center">R</p></td>
          <td><p align="center">-</p></td>
          <td colspan="2"><p align="left">Trace Buffer Empty<br>Writes ignored.<br>This signal is asserted when the Trace Buffer is full.</p></td>
        </tr>
      </tbody>
    </table>
  </div>
</div>

### RH11 Console Control Register

The RH11 Console Control Register controls the status of the various RP06 disk drives. Real RP06 disk drives provided controls are not emulated in the FPGA because of the SDHC media.  These are:

<ol>
  <li>Disk unit present or absent</li>
  <li>Disk unit online or offline</li>
  <li>Disk unit write protected or write enabled</li>
</ol>


#### KS10 Debug Breakpoint Address Register (DBAR)

The Breakpoint Facility monitors the address on the KS10 Backplane Bus and halts the KS10 CPU when the “Address Match” conditions are met.
  
The Debug Breakpoint Address Register is a 36-bit register that sets the breakpoint address.  The Breakpoint Mask Register is another 36-bit register that controls which bits of the Breakpoint Address are used in the breakpoint comparison and which bits are ignored.

It should be noted that the Breakpoint Register examines the KS10 Backplane and therefore operates on Physical Addresses and not on Virtual Addresses.  Also, the breakpoint facility will only breakpoint on addresses generated by the CPU.  It will not breakpoint on DMA operations.

It goes without saying that there are a lot of bus-cycles that could be detected with the breakpoint system that are not really useful.

The Debug Breakpoint Address Register is illustrated below:

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/csl/dbar.png"/></p>
<p align="center">Debug Breakpoint Address Register</p>

The bit definitions of the Breakpoint Address Register Definition is illustrated below:

<p align="center">Debug Breakpoint Address Register Definition</p>
<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/csl/dbar_def.png"/></p>

#### KS10 Debug Breakpoint Mask Register (DBMR)

The Debug Breakpoint Mask Register (DBMR) provides a mechanism to include or ignore the various address and flag bits that are associated with the Backplane.   When a bit is asserted in the DBMR, the associated bit in the Debug Breakpoint Address Register (DBAR) will be included in the breakpoint comparison.  When the bit is negated in the DBMR, the bit will be ignored in the breakpoint comparison.

The Debug Breakpoint Mask Register is illustrated below:

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/csl/dbmr.png"/></p>
<p align="center">Debug Breakpoint Mask Register</p>

The bit definitions of the Breakpoint Mask Register Definition is illustrated below:

<p align="center">Debug Breakpoint Mask Register Definition</p>
<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/csl/dbmr_def.png"/></p>

#### KS10 Debug Instruction Trace Register (DITR)

The Instruction Trace Register allows certain CPU registers to be stored as program execution occurs.  When the trace facility is triggered, the Program Counter (PC) and the Instruction Register (IR) is stored in the Trace Buffer when an instruction is executed.

The Trace Buffer is a simple FIFO. When the most significant word (bits 0-15) of the Instruction Trace Register is read, the buffer state is updated.

The Debug Instruction Trace Register is defined below:

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/csl/ditr.png"/></p>
<p align="center">Debug Instruction Trace Register</p>

The bit definitions of the Debug Instruction Trace Register is defined below:

<p align="center">Debug Instruction Trace Register Definition</p>
<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/csl/ditr_def.png"/></p>

## Controlling the KS10

This section describes the signals that are generated by the Console Microcontroller that control the operation of the KS10.

The <code>RUN</code> bit, the <code>CONT</code> bit, and the <code>EXEC</code> bit control the KS10 operation as illustrated below:

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/csl/ks10_ctrl.png"/></p>
<p align="center">KS10 Control State Diagram</p>

When in the <code>HALT State</code>, the table below enumerates the types of operations that the KS10 will perform when the control bits are set in the various states.

<p align="center">Control Operation from Halt State</p>
<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/csl/ks10_ctrl_tab.png"/></p>

The operation of these bits is also detailed in the following sections.

### The RUN bit

The <code>RUN</code> bit controls whether the KS10 is in the <code>RUN State</code> or <code>HALT State</code>.

Setting the <code>RUN</code> bit will allow the KS10 to execute one or more instructions. The RUN bit is examined by the microcode at the end of each instruction.

When the <code>RUN</code> bit is asserted, the KS10 will execute the next instruction.

When the <code>RUN</code> bit is cleared, the KS10 will finish the current instruction and enter the <code>Halt State</code>.

### The CONT bit

When the KS10 is in the <code>HALT State</code>, setting the <code>CONT</code> bit will cause the KS10 to exit the <code>HALT State</code> and execute at least one instruction.  At the end of that instruction, the <code>RUN</code> bit is examined.

If the <code>RUN</code> bit is asserted, the KS10 will continue to execute instructions.
 
If the <code>RUN</code> bit is negated, the KS10 will re-enter the <code>HALT State</code> - essentially single-stepping the processor.

### The EXEC bit

When the KS10 is in the <code>HALT State</code>, setting the <code>CONT</code> bit and <code>EXEC</code> bit will cause the KS10 to exit the <code>HALT State</code> and execute the instruction in the Console Instruction Register (CIR).  At the end of that instruction, the <code>RUN</code> bit is examined.
 
If the <code>RUN</code> bit is asserted, the KS10 will continue to execute instructions.  This technique is used by the Console at startup to cause the KS10 to begin executing the boot loader or diagnostic program at a specific address.   In this case, a JRST instruction which performs a jump to the starting address of the boot loader is placed into the Console Instruction Register.

If the <code>RUN</code> bit is negated, the KS10 will re-enter the <code>HALT State</code> - essentially executing the single instruction in the Console Instruction Register (CIR).  

## Status

The Console Interface is stable with no known deficiencies.

The diagnostic status of the KS10 Console Interface is summarized below:

<pre>
                           DIAGNOSTIC                            SIM   TARGET
---------------------------------------------------------------- ----   ----
DSLTA   DECSYSTEM 2020 TELETYPE TEST . . . . . . . . . . . . . . <span style="color: #ff0000">????</span>   <span style="color: #00b050">Pass</span>
</pre>