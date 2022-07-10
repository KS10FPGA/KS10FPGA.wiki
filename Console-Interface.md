<!--
Copyright 2022 Rob Doyle
SPDX-License-Identifier: GPL-2.0
-->

At startup, the
<a href="https://www.intel.com/content/dam/www/programmable/us/en/pdfs/literature/hb/cyclone-v/cv_54001.pdf">Intel Cyclone 5 Arm Cortex-A9 Hard Processor System (HPS)</a> boots
<a href="https://en.wikipedia.org/wiki/%C3%85ngstr%C3%B6m_distribution">Ångström Linux</a>
as would any small system. The HPS hardware provides a 32-bit wide memory-mapped
<a href="https://en.wikipedia.org/wiki/Advanced_eXtensible_Interface">AXI4-Lite</a>
interface to the FPGA. The KS10 FPGA implements a similarly configured AXI4-Lite
slave device which can receive AXI4 communications from the HPS.

Therefore, architecturally, the KS10 is a slave peripheral of the HPS system and
all aspects of the KS10 are controlled by the HPS. This design echoes the design
of the DEC KS10 where the Console Processor was a much less capable Intel 8080.

Beyond the obvious register interface, the interface should provide two
interrupts from the KS10 to the console processor in order to handle
asynchronous events.

In this system, The CTY either communicates with the console processor if the
KS10 is halted or communicates with the KS10 if the KS10 is running. The best
implementation of this has an interrupt that triggers any time that the KS10
run/halt status changes.

Also the characters from the KS10 to the CTY occur asynchronously. A second
interrupt that indicates that a character is available would be nice but not
mandatory.

For now, neither of these interrupts are present. The console processor
creates a thread that polls the RUN/HALT state and polls for a character
to be received. It is not the best implementation but it is acceptable.

As noted previously, the KS10 implements a mix of 32-bit, 36-bit, and 64-bit
AXI4-Lite slave memory-mapped registers that that the HPS can access. These
are:

<div>
  <div align="center">
    <table border="1">
      <thead>
        <col width="100">
        <col width="100">
        <col width="100">
        <col width="450">
        <tr>
          <td colspan="5"><p align="center"><strong>Console Interface Register Inventory</strong></p></td>
        </tr>
        <tr>
          <td><p align="center"><strong>Address</strong></p></td>
          <td><p align="center"><strong>Width<br>(Bits)</strong></p></td>
          <td><p align="center"><strong>Name</strong></p></td>
          <td><p align="center"><strong>Description</strong></p></td>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td><p align="center">0x00</p></td>
          <td><p align="center">36</p></td>
          <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Console-Interface#console-address-register-conar">CONAR</a></p></td>
          <td><p>Console Address Register</p></td>
        </tr>
        <tr>
          <td><p align="center">0x08</p></td>
          <td><p align="center">36</p></td>
          <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Console-Interface#console-data-register-condr">CONDR</a></p></td>
          <td><p>Console Data Register</p></td>
        </tr>
        <tr>
          <td><p align="center">0x10</p></td>
          <td><p align="center">36</p></td>
          <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Console-Interface#console-instruction-register-conir">CONIR</a></p></td>
          <td><p>Console Instruction Register</p></td>
        </tr>
        <tr>
          <td><p align="center">0x18</p></td>
          <td><p align="center">32</p></td>
          <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Console-Interface#console-controlstatus-register-concsr">CONCSR</a></p></td>
          <td><p>Console Control/Status Register</p></td>
        </tr>
        <tr>
          <td><p align="center">0x1c</p></td>
          <td><p align="center">32</p></td>
          <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Console-Interface#dz11-console-control-register-dzccr">DZCCR</a></p></td>
          <td><p>DZ11 Console Control Register </p></td>
        </tr>
        <tr>
          <td><p align="center">0x20</p></td>
          <td><p align="center">32</p></td>
          <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Console-Interface#lp20-console-control-register-lpccr">LPCCR</a></p></td>
          <td><p>LP20 Console Control Register</p></td>
        </tr>
        <tr>
          <td><p align="center">0x24</p></td>
          <td><p align="center">32</p></td>
          <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Console-Interface#rp-console-control-register-rpccr">RPCCR</a></p></td>
          <td><p>RPxx Console Control Register </p></td>
        </tr>
        <tr>
          <td><p align="center">0x28</p></td>
          <td><p align="center">32</p></td>
          <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Console-Interface#magtape-console-control-register-mtccr">MTCCR</a></p></td>
          <td><p>MT Console Control Register </p></td>
        </tr>
        <tr>
          <td><p align="center">0x2c</p></td>
          <td><p align="center">32</p></td>
          <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Console-Interface#dup11-console-control-register-dupccr">DUPCCR</a></p></td>
          <td><p>DUP11 Console Control Register </p></td>
        </tr>
        <tr>
          <td><p align="center">0x30</p></td>
          <td><p align="center">32</p></td>
          <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Console-Interface#kmc11-console-control-register-kmcccr">KMCCCR</a></p></td>
          <td><p>KMC11 Console Control Register (not implemented)</p></td>
        </tr>
        <tr>
          <td><p align="center">0x34</p></td>
          <td><p align="center">32</p></td>
          <td><p align="center">-</td>
          <td><p>Reserved</p></td>
        </tr>
        <tr>
          <td><p align="center">0x38</p></td>
          <td><p align="center">32</p></td>
          <td><p align="center">-</td>
          <td><p>Reserved</p></td>
        </tr>
        <tr>
          <td><p align="center">0x3c</p></td>
          <td><p align="center">32</p></td>
          <td><p align="center">-</td>
          <td><p>Reserved</p></td>
        </tr>
        <tr>
          <td><p align="center">0x40</p></td>
          <td><p align="center">32</p></td>
          <td><p align="center">-</p></td>
          <td><p>Reserved</p></td>
        </tr>
        <tr>
          <td><p align="center">0x44</p></td>
          <td><p align="center">32</p></td>
          <td><p align="center">-</p></td>
          <td><p>Reserved</p></td>
        </tr>
        <tr>
          <td><p align="center">0x48</p></td>
          <td><p align="center">32</p></td>
          <td><p align="center">-</p></td>
          <td><p>Reserved</p></td>
        </tr>
        <tr>
          <td><p align="center">0x4c</p></td>
          <td><p align="center">32</p></td>
          <td><p align="center">-</p></td>
          <td><p>Reserved</p></td>
        </tr>
        <tr>
          <td><p align="center">0x50</p></td>
          <td><p align="center">64</p></td>
          <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Console-Interface#instruction-trace-register-itr">ITR</a></p></td>
          <td><p>Instruction Trace Register</p></td>
        </tr>
        <tr>
          <td><p align="center">0x58</p></td>
          <td><p align="center">64</p></td>
          <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Console-Interface#pc-and-ir-pcir-registers">PCIR</a></p></td>
          <td><p>PC and IR Registers</p></td>
        </tr>
        <tr>
          <td><p align="center">0x60</p></td>
          <td><p align="center">64</p></td>
          <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Console-Interface#mt-data-interface-register">MTDIR</a></p></td>
          <td><p>MT Data Interface Register</p></td>
        </tr>
        <tr>
          <td><p align="center">0x68</p></td>
          <td><p align="center">64</p></td>
          <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Console-Interface#mt-debug-register">MTDEBUG</a></p></td>
          <td><p>MT Debug Register</p></td>
        </tr>
        <tr>
          <td><p align="center">0x70</p></td>
          <td><p align="center">64</p></td>
          <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Console-Interface#rp-debug-register">RPDEBUG</a></p></td>
          <td><p>RP Debug Register</p></td>
        </tr>
        <tr>
          <td><p align="center">0x78</p></td>
          <td><p align="center">32</p></td>
          <td><p align="center">-</p></td>
          <td><p>Reserved</p></td>
        </tr>
        <tr>
          <td><p align="center">0x7c</p></td>
          <td><p align="center">32</p></td>
          <td><p align="center">-</p></td>
          <td><p>Reserved</p></td>
        </tr>
        <tr>
          <td><p align="center">0x80</p></td>
          <td><p align="center">36</p></td>
          <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Console-Interface#breakpoint-address-registers-brar03">BRAR[0]</a></p></td>
          <td><p>Breakpoint Address Register #0</p></td>
        </tr>
        <tr>
          <td><p align="center">0x88</p></td>
          <td><p align="center">36</p></td>
          <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Console-Interface#breakpoint-mask-registers-brmr03">BRMR[0]</a></p></td>
          <td><p>Breakpoint Mask Register #0</p></td>
        </tr>
        <tr>
          <td><p align="center">0x90</p></td>
          <td><p align="center">36</p></td>
          <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Console-Interface#breakpoint-address-registers-brar03">BRAR[1]</a></p></td>
          <td><p>Breakpoint Address Register #1</p></td>
        </tr>
        <tr>
          <td><p align="center">0x98</p></td>
          <td><p align="center">36</p></td>
          <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Console-Interface#breakpoint-mask-registers-brmr03">BRMR[1]</a></p></td>
          <td><p>Breakpoint Mask Register #1</p></td>
        </tr>
        <tr>
          <td><p align="center">0xa0</p></td>
          <td><p align="center">36</p></td>
          <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Console-Interface#breakpoint-address-registers-brar03">BRAR[2]</a></p></td>
          <td><p>Breakpoint Address Register #2</p></td>
        </tr>
        <tr>
          <td><p align="center">0xa8</p></td>
          <td><p align="center">36</p></td>
          <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Console-Interface#breakpoint-mask-registers-brmr03">BRMR[2]</a></p></td>
          <td><p>Breakpoint Mask Register #2</p></td>
        </tr>
        <tr>
          <td><p align="center">0xb0</p></td>
          <td><p align="center">36</p></td>
          <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Console-Interface#breakpoint-address-registers-brar03">BRAR[3]</a></p></td>
          <td><p>Breakpoint Address Register #3</p></td>
        </tr>
        <tr>
          <td><p align="center">0xb8</p></td>
          <td><p align="center">36</p></td>
          <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Console-Interface#breakpoint-mask-registers-brmr03">BRMR[3]</a></p></td>
          <td><p>Breakpoint Mask Register #3</p></td>
        </tr>
        <tr>
          <td><p align="center">0xbc</p></td>
          <td><p align="center">32</p></td>
          <td><p align="center">-</td>
          <td><p>Reserved</p></td>
        </tr>
        <tr>
          <td><p align="center">0xc0</p></td>
          <td><p align="center">32</p></td>
          <td><p align="center">-</td>
          <td><p>Reserved</p></td>
        </tr>
        <tr>
          <td><p align="center">0xc4</p></td>
          <td><p align="center">32</p></td>
          <td><p align="center">-</td>
          <td><p>Reserved</p></td>
        </tr>
        <tr>
          <td><p align="center">0xc8</p></td>
          <td><p align="center">32</p></td>
          <td><p align="center">-</td>
          <td><p>Reserved</p></td>
        </tr>
        <tr>
          <td><p align="center">0xcc</p></td>
          <td><p align="center">32</p></td>
          <td><p align="center">-</td>
          <td><p>Reserved</p></td>
        </tr>
        <tr>
          <td><p align="center">0xd0</p></td>
          <td><p align="center">32</p></td>
          <td><p align="center">-</td>
          <td><p>Reserved</p></td>
        </tr>
        <tr>
          <td><p align="center">0xd4</p></td>
          <td><p align="center">32</p></td>
          <td><p align="center">-</td>
          <td><p>Reserved</p></td>
        </tr>
        <tr>
          <td><p align="center">0xd8</p></td>
          <td><p align="center">32</p></td>
          <td><p align="center">-</td>
          <td><p>Reserved</p></td>
        </tr>
        <tr>
          <td><p align="center">0xdc</p></td>
          <td><p align="center">32</p></td>
          <td><p align="center">-</td>
          <td><p>Reserved</p></td>
        </tr>
        <tr>
          <td><p align="center">0xe0</p></td>
          <td><p align="center">32</p></td>
          <td><p align="center">-</td>
          <td><p>Reserved</p></td>
        </tr>
        <tr>
          <td><p align="center">0xe4</p></td>
          <td><p align="center">32</p></td>
          <td><p align="center">-</td>
          <td><p>Reserved</p></td>
        </tr>
        <tr>
          <td><p align="center">0xe8</p></td>
          <td><p align="center">32</p></td>
          <td><p align="center">-</td>
          <td><p>Reserved</p></td>
        </tr>
        <tr>
          <td><p align="center">0xec</p></td>
          <td><p align="center">32</p></td>
          <td><p align="center">-</td>
          <td><p>Reserved</p></td>
        </tr>
        <tr>
          <td><p align="center">0xf0</p></td>
          <td><p align="center">32</p></td>
          <td><p align="center">-</td>
          <td><p>Reserved</p></td>
        </tr>
        <tr>
          <td><p align="center">0xf4</p></td>
          <td><p align="center">32</p></td>
          <td><p align="center">-</td>
          <td><p>Reserved</p></td>
        </tr>
        <tr>
          <td><p align="center">0xf8</p></td>
          <td><p align="center">64</p></td>
          <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Console-Interface#firmware-version-register-fvr">FVER</a></p></td>
          <td><p>Firmware Version Register</p></td>
        </tr>
      </tbody>
    </table>
  </div>
</div>

A few of these registers are recognizable to someone familiar with the DEC KS10.
Most of them are modern additions that I've found useful enough to implement.
These registers will be described in the following sections.

Note: A 64-bit aligned address space is reserved for each of the 36-bit
register and each 36-bit register is right justified in that 64-bit address
space.

# Console Interface Register Set

The following sections detail the Console Interface register set.

## Console Address Register (CONAR)

The address that is used by the KS10 FPGA backplane bus is supplied by the
Console Address Register.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/csl/car.png"/></p>
<p align="center">Console Address Register (CONAR)</p>

The address register definition is identical to the backplane bus definition
that is described in Section 3.1, i.e., the bits of the Console Address Register
are directly applied, 1:1, to the address bus of the backplane. This is
illustrated below.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/csl/car_def.png"/></p>
<p align="center">Console Address Register (CONAR) Bit Definitions</p>

## Console Data Register (CONDR)

The Console Data Register is a 36-bit register that provides the data during a
console-initiated memory or IO write transaction. The Console Data Register also
receives the data that that is read during a console-initiated memory or IO read
transaction.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/csl/cdr.png"/></p>
<p align="center">Console Data Register (CONDR)</p>

## Console Instruction Register (CONIR)

The Console Instruction Register is a 36-bit IO register located at IO Address
o200000. After the KS10 Microcode initializes the KS10 micro-machine it fetches
the contents of the Console Instruction Register and executes that instruction.

Normally this is a JRST instruction that jumps to the starting address of the
boot loader or diagnostic code although the implementation places no constraints
on the instruction that placed in this register. A JRST Instruction is opcode
o254.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/csl/cir.png"/></p>
<p align="center">Console Instruction Register (CONIR)</p>

## Console Control/Status Register (CONCSR)

The Console Control/Status Register is used to control the KS10 FPGA and to
obtain status from the KS10 FPGA.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/csl/ccsr.png"/></p>
<p align="center">Console Control/Status Register (CONCSR)</p>

<div>
  <div align="center">
    <table border="1">
      <thead>
        <col width="75">
        <col width="100">
        <col width="75">
        <col width="75">
        <col width="425">
        <tr>
          <td colspan="5"><p align="center"><strong>Console Control/Status Register Definitions</strong></p></td>
        </tr>
        <tr>
          <td><p align="center"><strong>Bit(s)</strong></p></td>
          <td><p align="center"><strong>Mnemonic</strong></p></td>
          <td><p align="center"><strong>R/W</strong></p></td>
          <td><p align="center"><strong>Init</strong></p></td>
          <td><p align="center"><strong>Description</strong></p></td>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td><p align="center">0-14</p></td>
          <td><p align="center">Reserved</p></td>
          <td><p align="center">R</p></td>
          <td><p align="center">-</p></td>
          <td>
            <p>Reserved</p>
            <p>Writes ignored.</p>
            <p>Always read as zero.</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">15</p></td>
          <td><p align="center">GO/BUSY</p></td>
          <td><p align="center">R/W</p></td>
          <td><p align="center">0</p></td>
          <td>
            <p>GO/Busy</p>
            <p>When GO is asserted, this bit starts a state-machine that performs a memory or IO transaction.</p>
            <p>BUSY (read) remains asserted until the memory or IO transaction is completed.</p>
            <p>When the bus transaction has completed, this bit will be negated automatically.</p>
            <p>Note: The Console Address Register and Console Data Register should not be modified when this bit is asserted.</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">16-21</p></td>
          <td><p align="center">Reserved</p></td>
          <td><p align="center">R</p></td>
          <td><p align="center">-</p></td>
          <td>
            <p>Reserved</p>
            <p>Writes ignored.</p>
            <p>Always read as zero.</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">22</p></td>
          <td><p align="center">NXM/NXD</p></td>
          <td><p align="center">R/W</p></td>
          <td><p align="center">0</p></td>
          <td>
            <p>Non-existent Memory or Non-existent Device</p>
            <p>NXM/NXD is asserted if the last console-initiated bus transaction is not acknowledged by a memory or IO device.</p>
            <p>This bit is reset by writing a zero.</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">23</p></td>
          <td><p align="center">HALT</p></td>
          <td><p align="center">R</p></td>
          <td><p align="center">-</p></td>
          <td>
            <p>KS10 HALT Status</p>
            <p>Writes ignored.</p>
            <p>Halt is not RUN.</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">24</p></td>
          <td><p align="center">RUN</p></td>
          <td><p align="center">R/W</p></td>
          <td><p align="center">0</p></td>
          <td>
            <p>KS10 Run Status</p>
            <p>When RUN is asserted, the KS10 will begin execution.</p>
            <p>When the RUN bit is negated, the KS10 will stop execution.</p>
            <p>The RUN bit is negated automatically by the KS10 microcode when a HALT condition occurs.</p>
            <p>See the section entitled
              <a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Console-Interface#controlling-the-ks10">"Controlling the KS10"</a>
              for additional information about the RUN bit.</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">25</p></td>
          <td><p align="center">CONT</p></td>
          <td><p align="center">W</p></td>
          <td><p align="center">0</p></td>
          <td>
            <p>KS10 KS10 Continue</p>
            <p>When CONT is asserted, the KS10 will exit the HALT state execute at least one instruction.</p>
            <p>The CONT bit is automatically cleared by the KS10 microcode once it is sampled and is always read as zero.</p>
            <p>See the section entitled
              <a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Console-Interface#controlling-the-ks10">"Controlling the KS10"</a>
              for additional information about the CONT bit.</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">26</p></td>
          <td><p align="center">EXEC</p></td>
          <td><p align="center">W</p></td>
          <td><p align="center">0</p></td>
          <td>
            <p>KS10 Execute</p>
            <p>When EXEC is asserted, the KS10 will exit the HALT State and execute the instruction in the Console Instruction Register (CONIR).</p>
            <p>The EXEC bit is automatically cleared by the KS10 microcode once it is sampled and is always read as zero.</p>
            <p>See the section entitled
              <a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Console-Interface#controlling-the-ks10">"Controlling the KS10"</a>
              for additional information about the EXEC bit.</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">27</p></td>
          <td><p align="center">TIMER EN</p></td>
          <td><p align="center">R/W</p></td>
          <td><p align="center">0</p></td>
          <td>
            <p>Timer Enable</p>
            <p>This bit enables the KS10 one millisecond interval timer.</p>
        </tr>
        <tr>
          <td><p align="center">28</p></td>
          <td><p align="center">TRAP EN</p></td>
          <td><p align="center">R/W</p></td>
          <td><p align="center">0</p></td>
          <td>
            <p>Trap Enable</p>
            <p>This bit enables KS10 traps.</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">29</p></td>
          <td><p align="center">CACHE EN</p></td>
          <td><p align="center">R/W</p></td>
          <td><p align="center">0</p></td>
          <td>
            <p>Cache Enable</p>
            <p>This bit enables the KS10 cache.</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">30</p></td>
          <td><p align="center">KS10_INTR</p></td>
          <td><p align="center">W</p></td>
          <td><p align="center">0</p></td>
          <td>
            <p>This bit generates an interrupt from the Console to the KS10.</p>
            <p>Writing a ‘1’ will generate the interrupt; writing a '0' does nothing.</p>
            <p>This bit is always read as zero.</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">31</p></td>
          <td><p align="center">KS10_RESET</p></td>
          <td><p align="center">R/W</p></td>
          <td><p align="center">1</p></td>
          <td>
            <p>When KS10_RESET is asserted, the KS10 is held in reset.</p>
            <p>KS10_RESET asserted (and the KS10 is held in reset) at power-up, otherwise KS10_RESET reflects the last value written.</p>
            <p>Note: The console microcontroller should initialize the most of the interface registers before negating the KS10_RESET signal.</p>
            <p>Note also: This does not reset any of the peripherals.</p>
          </td>
        </tr>
      </tbody>
    </table>
  </div>
</div>


## DZ11 Console Control Register (DZCCR)

The DZ11 Modem Control lines are not available external to the KS10 FPGA Board.
The DZ11 Console Control Register is used to configure the DZ11 Modem Status
register. It also controls the DZ11 loopback.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/csl/dz11ccr.png"/></p>
<p align="center">DZ11 Console Control Register (DZCCR)</p>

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
            <p>Reserved</p>
            <p>Unused bits are read/write</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">16-23</p></td>
          <td><p align="center">CO[7:0]</p></td>
          <td><p align="center">R/W</p></td>
          <td>
            <p>Carrier Sense</p>
            <p>These bits are reflected in the DZ11 Modem Status Register bits 15 through 8.</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">24-31</p></td>
          <td><p align="center">RI[7:0]</p></td>
          <td><p align="center">R/W</p></td>
          <td>
            <p>Ring Indication</p>
            <p>These bits are reflected in the DZ11 Modem Status Register bits 7 through 0.</p>
          </td>
        </tr>
      </tbody>
    </table>
  </div>
</div>

## LP20 Console Control Register (LPCCR)

The LP20 Console Control Register controls the interface between the KS10 and
the serial printer. It also provides feedback on the number of line per inch and
whether the printer is on-line. Lastly the operator can control whether the
simulated printer has a optical vertical format unit or a digital (programmable)
vertical format unit.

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
          <td colspan="5"><p align="center"><strong>LP20 Console Control Register (LPCCR) Definitions</strong></p></td>
        </tr>
        <tr>
          <td><p align="center"><strong>Bit(s)</strong></p></td>
          <td><p align="center"><strong>Mnemonic</strong></p></td>
          <td><p align="center"><strong>R/W</strong></p></td>
          <td colspan=2><p align="center"><strong>Description</strong></p></td>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td><p align="center">0-5</p></td>
          <td><p align="center">-</p></td>
          <td><p align="center">R/W</p></td>
          <td colspan=2><p>Unused.</p></td>
        </tr>
        <tr>
          <td rowspan=24><p align="center">6-10</p></td>
          <td rowspan=24><p align="center">SPEED</p></td>
          <td rowspan=24><p align="center">R/W</p></td>
          <td colspan=2><p>Baud Rate</p></td>
        </tr>
        <tr>
          <td><p align="center">0</p></td>
          <td><p>50 Baud</p></td>
        </tr>
        <tr>
          <td><p align="center">1</p></td>
          <td><p>75 Baud</p></td>
        </tr>
        <tr>
          <td><p align="center">2</p></td>
          <td><p>110 Baud</p></td>
        </tr>
        <tr>
          <td><p align="center">3</p></td>
          <td><p>134.5 Baud</p></td>
        </tr>
        <tr>
          <td><p align="center">4</p></td>
          <td><p>150 Baud</p></td>
        </tr>
        <tr>
          <td><p align="center">5</p></td>
          <td><p>300 Baud</p></td>
        </tr>
        <tr>
          <td><p align="center">6</p></td>
          <td><p>600 Baud</p></td>
        ​</tr>
        <tr>
          <td><p align="center">7</p></td>
          <td><p>1200 Baud</p></td>
        ​</tr>
        <tr>
          <td><p align="center">8</p></td>
          <td><p>1800 Baud</p></td>
        ​</tr>
        <tr>
          <td><p align="center">9</p></td>
          <td><p>2000 Baud</p></td>
        ​</tr>
        <tr>
          <td><p align="center">10</p></td>
          <td><p>2400 Baud</p></td>
        ​</tr>
        <tr>
          <td><p align="center">11</p></td>
          <td><p>3600 Baud</p></td>
        ​</tr>
        <tr>
          <td><p align="center">12</p></td>
          <td><p>4800 Baud</p></td>
        ​</tr>
        <tr>
          <td><p align="center">13</p></td>
          <td><p>7200 Baud</p></td>
        ​</tr>
        <tr>
          <td><p align="center">14</p></td>
          <td><p>9600 Baud</p></td>
        ​</tr>
        <tr>
          <td><p align="center">15</p></td>
          <td><p>19200 Baud</p></td>
        ​</tr>
        <tr>
          <td><p align="center">16</p></td>
          <td><p>38400 Baud</p></td>
        ​</tr>
        <tr>
          <td><p align="center">17</p></td>
          <td><p>57600 Baud</p></td>
        ​</tr>
        <tr>
          <td><p align="center">18</p></td>
          <td><p>115200 Baud</p></td>
        ​</tr>
        <tr>
          <td><p align="center">19</p></td>
          <td><p>230400 Baud</p></td>
        ​</tr>
        <tr>
          <td><p align="center">20</p></td>
          <td><p>460800 Baud</p></td>
        ​</tr>
        <tr>
          <td><p align="center">21</p></td>
          <td><p>921600 Baud</p></td>
        ​</tr>
        <tr>
          <td><p align="center">22-31</p></td>
          <td><p>Reserved</p></td>
        ​</tr>
        <tr>
          <td rowspan=5><p align="center">11-12</p></td>
          <td rowspan=5><p align="center">BITS</p></td>
          <td rowspan=5><p align="center">R/W</p></td>
          <td colspan=2><p>Number of Bits</p></td>
        </tr>
        <tr>
          <td><p align="center">0</p></td>
          <td><p>5 Bits</p></td>
        </tr>
        <tr>
          <td><p align="center">1</p></td>
          <td><p>6 Bits</p></td>
        </tr>
        <tr>
          <td><p align="center">2</p></td>
          <td><p>7 Bits</p></td>
        </tr>
        <tr>
          <td><p align="center">3</p></td>
          <td><p>8 Bits</p></td>
        </tr>
        <tr>
          <td rowspan=5><p align="center">13-14</p></td>
          <td rowspan=5><p align="center">PARITY</p></td>
          <td rowspan=5><p align="center">R/W</p></td>
          <td colspan=5><p>Parity Type</p></td>
        </tr>
        <tr>
          <td><p align="center">0</p></td>
          <td><p>No Parity</p></td>
        </tr>
        <tr>
          <td><p align="center">1</p></td>
          <td><p>Odd Parity</p></td>
        </tr>
        <tr>
          <td><p align="center">2</p></td>
          <td><p>Even Parity</p></td>
        </tr>
        <tr>
          <td><p align="center">3</p></td>
          <td><p>Mark Parity</p></td>
        </tr>
        <tr>
          <td rowspan=3><p align="center">15</p></td>
          <td rowspan=3><p align="center">STOP</p></td>
          <td rowspan=3><p align="center">R/W</p></td>
          <td colspan=2><p>Stop Bits</p></td>
        </tr>
        <tr>
          <td><p align="center">0</p></td>
          <td><p>1 Stop Bit</p></td>
        </tr>
        <tr>
          <td><p align="center">1</p></td>
          <td><p>2 Stop Bits</p></td>
        </tr>
        <tr>
          <td rowspan=3><p align="center">29</p></td>
          <td rowspan=3><p align="center">SIXLPI</p></td>
          <td rowspan=3><p align="center">R</p></td>
          <td colspan=2><p>LPI</p></td>
        </tr>
        <tr>
          <td><p align="center">0</p></td>
          <td><p>8 LPI</p></td>
        </tr>
        <tr>
          <td><p align="center">1</p></td>
          <td><p>6 LPI</p></td>
        </tr>
        <tr>
          <td rowspan=3><p align="center">30</p></td>
          <td rowspan=3><p align="center">OVFU</p></td>
          <td rowspan=3><p align="center">R/W</p></td>
          <td colspan=2><p>Vertical Formatting Unit</p></td>
        </tr>
        <tr>
          <td><p align="center">0</p></td>
          <td><p>Digital Vertical Format Unit</p></td>
        </tr>
        <tr>
          <td><p align="center">1</p></td>
          <td><p>Optical Vertical Format Unit/p></td>
        </tr>
        <tr>
          <td rowspan=3><p align="center">31</p></td>
          <td rowspan=3><p align="center">ONLINE</p></td>
          <td rowspan=3><p align="center">R/W</p></td>
          <td colspan=2><p>Printer State</p></td>
        </tr>
       <tr>
          <td><p align="center">0</p></td>
          <td><p>Printer Of-line</p></td>
        </tr>
        <tr>
          <td><p align="center">1</p></td>
          <td><p>Printer On-line</p></td>
        </tr>
      </tbody>
    </table>
  </div>
</div>

## Magtape Console Control Register (MTCCR)

The Magtape Console Control Register controls the status of the various TU-45
tape drives. Normally, these controls would be present on the tape drive but
need to be emulated in this application.

Note: The format of this register is very similar to the RPCCR; but there are a
few differences.  The KS10 FPGA supports only a single TM03 Tape Control Unit
(TCU), or formatter, which is Unit 0. The single TCU can support 8 slave drives.

<div>
  <div align="center">
    <table border="1">
      <thead>
        <col width="100">
        <col width="100">
        <col width="100">
        <col width="450">
        <tr>
          <td colspan="4"><p align="center"><strong>MT Console Control Register (MTCCR)</strong></p></td>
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
          <td><p align="center">-</p></td>
          <td><p align="center">R/W</p></td>
          <td>
            <p>Reserved</p>
            <p>Unused.</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">8</p></td>
          <td><p align="center">DPR[7]</p></td>
          <td><p align="center">R/W</p></td>
          <td><p>Drive 7 Present</p></td>
        </tr>
        <tr>
          <td><p align="center">9</p></td>
          <td><p align="center">DPR[6]</p></td>
          <td><p align="center">R/W</p></td>
          <td><p>Drive 6 Present</p></td>
        </tr>
        <tr>
          <td><p align="center">10</p></td>
          <td><p align="center">DPR[5]</p></td>
          <td><p align="center">R/W</p></td>
          <td><p>Drive 5 Present</p></td>
        </tr>
        <tr>
          <td><p align="center">11</p></td>
          <td><p align="center">DPR[4]</p></td>
          <td><p align="center">R/W</p></td>
          <td><p>Drive 4 Present</p></td>
        </tr>
        <tr>
          <td><p align="center">12</p></td>
          <td><p align="center">DPR[3]</p></td>
          <td><p align="center">R/W</p></td>
          <td><p>Drive 3 Present</p></td>
        </tr>
        <tr>
          <td><p align="center">13</p></td>
          <td><p align="center">DPR[2]</p></td>
          <td><p align="center">R/W</p></td>
          <td><p>Drive 2 Present</p></td>
        </tr>
        <tr>
          <td><p align="center">14</p></td>
          <td><p align="center">DPR[1]</p></td>
          <td><p align="center">R/W</p></td>
          <td><p>Drive 1 Present</p></td>
        </tr>
        <tr>
          <td><p align="center">15</p></td>
          <td><p align="center">DPR[0]</p></td>
          <td><p align="center">R/W</p></td>
          <td><p>Drive 0 Present</p></td>
        </tr>
        <tr>
          <td><p align="center">16</p></td>
          <td><p align="center">MOL[7]</p></td>
          <td><p align="center">R/W</p></td>
          <td><p>Drive 7 Media On-line</p></td>
        </tr>
        <tr>
          <td><p align="center">17</p></td>
          <td><p align="center">MOL[6]</p></td>
          <td><p align="center">R/W</p></td>
          <td><p>Drive 6 Media On-line</p></td>
        </tr>
        <tr>
          <td><p align="center">18</p></td>
          <td><p align="center">MOL[5]</p></td>
          <td><p align="center">R/W</p></td>
          <td><p>Drive 5 Media On-line</p></td>
        </tr>
        <tr>
          <td><p align="center">19</p></td>
          <td><p align="center">MOL[4]</p></td>
          <td><p align="center">R/W</p></td>
          <td><p>Drive 4 Media On-line</p></td>
        </tr>
        <tr>
          <td><p align="center">20</p></td>
          <td><p align="center">MOL[3]</p></td>
          <td><p align="center">R/W</p></td>
          <td><p>Drive 3 Media On-line</p></td>
        </tr>
        <tr>
          <td><p align="center">21</p></td>
          <td><p align="center">MOL[2]</p></td>
          <td><p align="center">R/W</p></td>
          <td><p>Drive 2 Media On-line</p></td>
        </tr>
        <tr>
          <td><p align="center">22</p></td>
          <td><p align="center">MOL[1]</p></td>
          <td><p align="center">R/W</p></td>
          <td><p>Drive 1 Media On-line</p></td>
        </tr>
        <tr>
          <td><p align="center">23</p></td>
          <td><p align="center">MOL[0]</p></td>
          <td><p align="center">R/W</p></td>
          <td><p>Drive 0 Media On-line</p></td>
        </tr>
        <tr>
          <td><p align="center">24</p></td>
          <td><p align="center">WRL[7]</p></td>
          <td><p align="center">R/W</p></td>
          <td><p>Drive 7 Write Locked</p></td>
        </tr>
        <tr>
          <td><p align="center">25</p></td>
          <td><p align="center">WRL[6]</p></td>
          <td><p align="center">R/W</p></td>
          <td><p>Drive 6 Write Locked</p></td>
        </tr>
        <tr>
          <td><p align="center">26</p></td>
          <td><p align="center">WRL[5]</p></td>
          <td><p align="center">R/W</p></td>
          <td><p>Drive 5 Write Locked</p></td>
        </tr>
        <tr>
          <td><p align="center">27</p></td>
          <td><p align="center">WRL[4]</p></td>
          <td><p align="center">R/W</p></td>
          <td><p>Drive 4 Write Locked</p></td>
        </tr>
        <tr>
          <td><p align="center">28</p></td>
          <td><p align="center">WRL[3]</p></td>
          <td><p align="center">R/W</p></td>
          <td><p>Drive 3 Write Locked</p></td>
        </tr>
        <tr>
          <td><p align="center">29</p></td>
          <td><p align="center">WRL[2]</p></td>
          <td><p align="center">R/W</p></td>
          <td><p>Drive 2 Write Locked</p></td>
        </tr>
        <tr>
          <td><p align="center">30</p></td>
          <td><p align="center">WRL[1]</p></td>
          <td><p align="center">R/W</p></td>
          <td><p>Drive 1 Write Locked</p></td>
        </tr>
        <tr>
          <td><p align="center">31</p></td>
          <td><p align="center">WRL[0]</p></td>
          <td><p align="center">R/W</p></td>
          <td><p>Drive 0 Write Locked</p></td>
        </tr>
      </tbody>
    </table>
  </div>
</div>

## RP Console Control Register (RPCCR)

The RP Console Control Register controls the status of the various RP06 disk
drives. Real RP06 disk drives provided controls are not emulated in the FPGA
because of the SDHC media. These are:

<div>
  <div align="center">
    <table border="1">
      <thead>
        <col width="100">
        <col width="100">
        <col width="100">
        <col width="450">
        <tr>
          <td colspan="4"><p align="center"><strong>RP Console Control Register (RPCCR)</strong></p></td>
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
          <td><p align="center">-</p></td>
          <td><p align="center">R/W</p></td>
          <td>
            <p>Reserved</p>
            <p>Unused.</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">8</p></td>
          <td><p align="center">DPR[7]</p></td>
          <td><p align="center">R/W</p></td>
          <td><p>Drive 7 Present</p></td>
        </tr>
        <tr>
          <td><p align="center">9</p></td>
          <td><p align="center">DPR[6]</p></td>
          <td><p align="center">R/W</p></td>
          <td><p>Drive 6 Present</p></td>
        </tr>
        <tr>
          <td><p align="center">10</p></td>
          <td><p align="center">DPR[5]</p></td>
          <td><p align="center">R/W</p></td>
          <td><p>Drive 5 Present</p></td>
        </tr>
        <tr>
          <td><p align="center">11</p></td>
          <td><p align="center">DPR[4]</p></td>
          <td><p align="center">R/W</p></td>
          <td><p>Drive 4 Present</p></td>
        </tr>
        <tr>
          <td><p align="center">12</p></td>
          <td><p align="center">DPR[3]</p></td>
          <td><p align="center">R/W</p></td>
          <td><p>Drive 3 Present</p></td>
        </tr>
        <tr>
          <td><p align="center">13</p></td>
          <td><p align="center">DPR[2]</p></td>
          <td><p align="center">R/W</p></td>
          <td><p>Drive 2 Present</p></td>
        </tr>
        <tr>
          <td><p align="center">14</p></td>
          <td><p align="center">DPR[1]</p></td>
          <td><p align="center">R/W</p></td>
          <td><p>Drive 1 Present</p></td>
        </tr>
        <tr>
          <td><p align="center">15</p></td>
          <td><p align="center">DPR[0]</p></td>
          <td><p align="center">R/W</p></td>
          <td><p>Drive 0 Present</p></td>
        </tr>
        <tr>
          <td><p align="center">16</p></td>
          <td><p align="center">MOL[7]</p></td>
          <td><p align="center">R/W</p></td>
          <td><p>Drive 7 Media On-line</p></td>
        </tr>
        <tr>
          <td><p align="center">17</p></td>
          <td><p align="center">MOL[6]</p></td>
          <td><p align="center">R/W</p></td>
          <td><p>Drive 6 Media On-line</p></td>
        </tr>
        <tr>
          <td><p align="center">18</p></td>
          <td><p align="center">MOL[5]</p></td>
          <td><p align="center">R/W</p></td>
          <td><p>Drive 5 Media On-line</p></td>
        </tr>
        <tr>
          <td><p align="center">19</p></td>
          <td><p align="center">MOL[4]</p></td>
          <td><p align="center">R/W</p></td>
          <td><p>Drive 4 Media On-line</p></td>
        </tr>
        <tr>
          <td><p align="center">20</p></td>
          <td><p align="center">MOL[3]</p></td>
          <td><p align="center">R/W</p></td>
          <td><p>Drive 3 Media On-line</p></td>
        </tr>
        <tr>
          <td><p align="center">21</p></td>
          <td><p align="center">MOL[2]</p></td>
          <td><p align="center">R/W</p></td>
          <td><p>Drive 2 Media On-line</p></td>
        </tr>
        <tr>
          <td><p align="center">22</p></td>
          <td><p align="center">MOL[1]</p></td>
          <td><p align="center">R/W</p></td>
          <td><p>Drive 1 Media On-line</p></td>
        </tr>
        <tr>
          <td><p align="center">23</p></td>
          <td><p align="center">MOL[0]</p></td>
          <td><p align="center">R/W</p></td>
          <td><p>Drive 0 Media On-line</p></td>
        </tr>
        <tr>
          <td><p align="center">24</p></td>
          <td><p align="center">WRL[7]</p></td>
          <td><p align="center">R/W</p></td>
          <td><p>Drive 7 Write Locked</p></td>
        </tr>
        <tr>
          <td><p align="center">25</p></td>
          <td><p align="center">WRL[6]</p></td>
          <td><p align="center">R/W</p></td>
          <td><p>Drive 6 Write Locked</p></td>
        </tr>
        <tr>
          <td><p align="center">26</p></td>
          <td><p align="center">WRL[5]</p></td>
          <td><p align="center">R/W</p></td>
          <td><p>Drive 5 Write Locked</p></td>
        </tr>
        <tr>
          <td><p align="center">27</p></td>
          <td><p align="center">WRL[4]</p></td>
          <td><p align="center">R/W</p></td>
          <td><p>Drive 4 Write Locked</p></td>
        </tr>
        <tr>
          <td><p align="center">28</p></td>
          <td><p align="center">WRL[3]</p></td>
          <td><p align="center">R/W</p></td>
          <td><p>Drive 3 Write Locked</p></td>
        </tr>
        <tr>
          <td><p align="center">29</p></td>
          <td><p align="center">WRL[2]</p></td>
          <td><p align="center">R/W</p></td>
          <td><p>Drive 2 Write Locked</p></td>
        </tr>
        <tr>
          <td><p align="center">30</p></td>
          <td><p align="center">WRL[1]</p></td>
          <td><p align="center">R/W</p></td>
          <td><p>Drive 1 Write Locked</p></td>
        </tr>
        <tr>
          <td><p align="center">31</p></td>
          <td><p align="center">WRL[0]</p></td>
          <td><p align="center">R/W</p></td>
          <td><p>Drive 0 Write Locked</p></td>
        </tr>
      </tbody>
    </table>
  </div>
</div>

## DUP11 Console Control Register (DUPCCR)

The DUP11 device is still in-work even though it passes many of its diagnostic
tests.

The idea here is that the DUP11 will expose a Transmitter FIFO and a Receiver
FIFO to the HPS that will forward data packets via Ethernet.

<div>
  <div align="center">
    <table border="1">
      <thead>
        <col width="100">
        <col width="100">
        <col width="100">
        <col width="450">
        <tr>
          <td colspan="4"><p align="center"><strong>DUP11 Console Control Register (DUPCCR) Definition</strong></p></td>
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
          <td><p align="center">0</p></td>
          <td><p align="center">Reserved</p></td>
          <td><p align="center">R/W</p></td>
          <td>
            <p>Reserved</p>
            <p>Unused bits are read/write</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">1</p></td>
          <td><p align="center">TXE</p></td>
          <td><p align="center">R</p></td>
          <td><p>Transmitter FIFO empty</p></td>
        </tr>
        <tr>
          <td><p align="center">2-3</p></td>
          <td><p align="center">-</p></td>
          <td><p align="center">R/W</p></td>
          <td>
            <p>Reserved</p>
            <p>Unused bits are read/write.</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">4</p></td>
          <td><p align="center">RI</p></td>
          <td><p align="center">R/W</p></td>
          <td><p>Ring indication</p></td>
        </tr>
        <tr>
          <td><p align="center">5</p></td>
          <td><p align="center">CTS</p></td>
          <td><p align="center">R/W</p></td>
          <td><p>Clear to Send</p></td>
        </tr>
        <tr>
          <td><p align="center">6</p></td>
          <td><p align="center">DSR</p></td>
          <td><p align="center">R/W</p></td>
          <td><p>Data Set Ready</p></td>
        </tr>
        <tr>
          <td><p align="center">7</p></td>
          <td><p align="center">DCD</p></td>
          <td><p align="center">R/W</p></td>
          <td><p>Data Carrier Detect</p></td>
        </tr>
        <tr>
          <td><p align="center">8-15</p></td>
          <td><p align="center">TXFIFO</p></td>
          <td><p align="center">R</p></td>
          <td><p>Transmitter FIFO</p></td>
        </tr>
        <tr>
          <td><p align="center">16</p></td>
          <td><p align="center">RXF</p></td>
          <td><p align="center">R</p></td>
          <td><p>Receiver FIFO Full</p></td>
        </tr>
        <tr>
          <td><p align="center">17</p></td>
          <td><p align="center">DTR</p></td>
          <td><p align="center">R</p></td>
          <td><p>Data terminal ready</p></td>
        </tr>
        <tr>
          <td><p align="center">18</p></td>
          <td><p align="center">RTS</p></td>
          <td><p align="center">R</p></td>
          <td><p>Request to send</p></td>
        </tr>
        <tr>
          <td><p align="center">20</p></td>
          <td><p align="center">H325</p></td>
          <td><p align="center">R/W</p></td>
          <td><p>Install H325 Loopback Plug</p></td>
        </tr>
        <tr>
          <td><p align="center">21</p></td>
          <td><p align="center">W3</p></td>
          <td><p align="center">R/W</p></td>
          <td><p>Install W3 Jumper Plug</p></td>
        </tr>
        <tr>
          <td><p align="center">22</p></td>
          <td><p align="center">W5</p></td>
          <td><p align="center">R/W</p></td>
          <td><p>Install W5 Jumper Plug</p></td>
        </tr>
        <tr>
          <td><p align="center">23</p></td>
          <td><p align="center">W6</p></td>
          <td><p align="center">R/W</p></td>
          <td><p>Install W6 Jumper Plug</p></td>
        </tr>
        <tr>
          <td><p align="center">24-31</p></td>
          <td><p align="center">RXFIFO</p></td>
          <td><p align="center">R/W</p></td>
          <td><p>RXFIFO Interface</p></td>
        </tr>
      </tbody>
    </table>
  </div>
</div>


## KMC11 Console Control Register (KMCCCR)

## Breakpoint Address Registers (BRAR[0:3])

The Breakpoint Facility monitors the address on the KS10 Backplane Bus and halts
the KS10 CPU when the “Address Match” conditions are met.

The Breakpoint Address Register are a set of 36-bit registers that sets the
breakpoint address. The Breakpoint Mask Register is another set of 36-bit
registers that controls which bits of the Breakpoint Address are used in the
breakpoint comparison and which bits are ignored.

It should be noted that the Breakpoint Register examines the KS10 Backplane
and therefore operates on Physical Addresses and not on Virtual Addresses.
Also, the breakpoint facility will only breakpoint on addresses generated
by the CPU. It will not breakpoint on DMA operations.

In actual implmentation, there are 4 sets of breakpoint registers, BRAR[0:3]
and BRMR[0:3]. BRAR[0] and BRMR[0] are paired together. Likewise, BRAR[1] and
BRMR[1] are paired together, etc.

Because the KS10 backplane implementation has both a READ bit and a WRITE bit
associated with the address, a naive breakpoint implementation could not break
on either reads or writes - it could only breakpoint on reads <em>and</em>
breakpoint on writes. The KS10 FPGA actually implements two address comparisons
for each breakpoint register: one address comparison for reads and one address
comparison for writes.  Therefore for this implementation allows breakpoint on
reads <em>or</em> breakpoint on writes.

It goes without saying that there are a lot of bus-cycles that could be
detected with the breakpoint system that are not really useful.

The Breakpoint Address Register is illustrated below:

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/csl/dbar.png"/></p>
<p align="center">Breakpoint Address Register (BRAR[0:3])</p>

The bit definitions of the Breakpoint Address Register Definition is illustrated
below:

<div>
  <div align="center">
    <table border="1">
      <thead>
        <col width="75">
        <col width="125">
        <col width="75">
        <col width="75">
        <col width="400">
        <tr>
          <td colspan="5"><p align="center"><strong>Breakpoint Address Register (BRAR[0:3]) Definitions</strong></p></td>
        </tr>
        <tr>
          <td><p align="center"><strong>Bit(s)</strong></p></td>
          <td><p align="center"><strong>Mnemonic</strong></p></td>
          <td><p align="center"><strong>R/W</strong></p></td>
          <td colspan="2"><p align="center"><strong>Description</strong></p></td>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td rowspan="15"><p align="center">0-13</p></td>
          <td rowspan="15"><p align="center">FLAGS</p></td>
          <td rowspan="15"><p align="center">R/W</p></td>
          <td colspan="2"><p align="center"><strong>FLAGS</strong></p></td>
        </tr>
        <tr>
          <td><p align="center">0</p></td>
          <td><p>User Mode</p></td>
        </tr>
        <tr>
          <td><p align="center">1</p></td>
          <td><p>Not used</p></td>
        </tr>
        <tr>
          <td><p align="center">2</p></td>
          <td><p>Fetch Cycle</p></td>
        </tr>
        <tr>
          <td><p align="center">3</p></td>
          <td><p>Read Cycle</p></td>
        </tr>
        <tr>
          <td><p align="center">4</p></td>
          <td><p>Write Test Cycle</p></td>
        </tr>
        <tr>
          <td><p align="center">5</p></td>
          <td><p>Write Cycle</p></td>
        </tr>
        <tr>
          <td><p align="center">6</p></td>
          <td><p>Extended Cycle</p></td>
        </tr>
        <tr>
          <td><p align="center">7</p></td>
          <td><p>Cache Enabled</p></td>
        </tr>
        <tr>
          <td><p align="center">8</p></td>
          <td><p>Physical Address</p></td>
        </tr>
        <tr>
          <td><p align="center">9</p></td>
          <td><p>PCXT</p></td>
        </tr>
        <tr>
          <td><p align="center">10</p></td>
          <td><p>IO Cycle</p></td>
        </tr>
        <tr>
          <td><p align="center">11</p></td>
          <td><p>IO Who Are You Cycle</p></td>
        </tr>
        <tr>
          <td><p align="center">12</p></td>
          <td><p>IO Interrupt Cycle</p></td>
        </tr>
        <tr>
          <td><p align="center">13</p></td>
          <td><p>IO Byte Cycle</p></td>
        </tr>
        <tr>
          <td rowspan="16"><p align="center">14-35</p></td>
          <td rowspan="16"><p align="center">ADDRESS</p></td>
          <td rowspan="16"><p align="center">R/W</p></td>
          <td colspan="2"><p>ADDRESS</p></td>
        </tr>
      </tbody>
    </table>
  </div>
</div>

## Breakpoint Mask Registers (BRMR[0:3])

The Breakpoint Mask Register(s) (BRMR) provides a mechanism to include or ignore
the various address and flag bits that are associated with the Backplane.
When a bit is asserted in the BRMR, the associated bit in the Breakpoint
Address Register (BRAR) will be included in the breakpoint comparison. When
the bit is negated in the BRMR, the bit will be ignored in the breakpoint
comparison.

Note: If the READ bit in the BRMR is set, the breakpoint system will
breakpoint only on reads. If the WRITE bit in the BRMR is set, the
breakpoint system will breakpoint on only writes.  If both the READ and
WRITE bits in the BRMR are both set, the breakpoint will trigger on
either reads or writes.

The Breakpoint Mask Register (BRMR[0:3])is illustrated below:

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/csl/dbmr.png"/></p>
<p align="center">Breakpoint Mask Register</p>

The bit definitions of the Breakpoint Mask Register (BRMR[0:3]) Definition is
illustrated below:

<div>
  <div align="center">
    <table border="1">
      <thead>
        <col width="75">
        <col width="125">
        <col width="75">
        <col width="75">
        <col width="400">
        <tr>
          <td colspan="5"><p align="center"><strong>Breakpoint Mask Register (BRMR[0:3]) Definitions</strong></p></td>
        </tr>
        <tr>
          <td><p align="center"><strong>Bit(s)</strong></p></td>
          <td><p align="center"><strong>Mnemonic</strong></p></td>
          <td><p align="center"><strong>R/W</strong></p></td>
          <td colspan="2"><p align="center"><strong>Description</strong></p></td>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td rowspan="15"><p align="center">0-13</p></td>
          <td rowspan="15"><p align="center">FLAGS</p></td>
          <td rowspan="15"><p align="center">R/W</p></td>
          <td colspan="2"><p align="center"><strong>FLAGS</strong></p></td>
        </tr>
        <tr>
          <td><p align="center">0</p></td>
          <td><p>User Mode</p></td>
        </tr>
        <tr>
          <td><p align="center">1</p></td>
          <td><p>Not used</p></td>
        </tr>
        <tr>
          <td><p align="center">2</p></td>
          <td><p>Fetch Cycle</p></td>
        </tr>
        <tr>
          <td><p align="center">3</p></td>
          <td><p>Read Cycle</p></td>
        </tr>
        <tr>
          <td><p align="center">4</p></td>
          <td><p>Write Test Cycle</p></td>
        </tr>
        <tr>
          <td><p align="center">5</p></td>
          <td><p>Write Cycle</p></td>
        </tr>
        <tr>
          <td><p align="center">6</p></td>
          <td><p>Extended Cycle</p></td>
        </tr>
        <tr>
          <td><p align="center">7</p></td>
          <td><p>Cache Enabled</p></td>
        </tr>
        <tr>
          <td><p align="center">8</p></td>
          <td><p>Physical Address</p></td>
        </tr>
        <tr>
          <td><p align="center">9</p></td>
          <td><p>PCXT</p></td>
        </tr>
        <tr>
          <td><p align="center">10</p></td>
          <td><p>IO Cycle</p></td>
        </tr>
        <tr>
          <td><p align="center">11</p></td>
          <td><p>IO Who Are You Cycle</p></td>
        </tr>
        <tr>
          <td><p align="center">12</p></td>
          <td><p>IO Interrupt Cycle</p></td>
        </tr>
        <tr>
          <td><p align="center">13</p></td>
          <td><p>IO Byte Cycle</p></td>
        </tr>
        <tr>
          <td rowspan="16"><p align="center">14-35</p></td>
          <td rowspan="16"><p align="center">ADDRESS</p></td>
          <td rowspan="16"><p align="center">R/W</p></td>
          <td colspan="2"><p>ADDRESS</p></td>
        </tr>
      </tbody>
    </table>
  </div>
</div>

## Instruction Trace Register (ITR)

The Instruction Trace Register allows certain CPU registers to be stored as
program execution occurs. As the program executes, the Program Counter (PC)
and the Instruction Register (IR) is stored in the Trace Buffer when an
instruction is executed.

The Trace Buffer is a simple stack. When the most significant word (bits 0-15)
of the Instruction Trace Register is read, the buffer state is updated.

The Instruction Trace Register is defined below:

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/csl/itr.png"/></p>
<p align="center">Instruction Trace Register</p>

<div>
  <div align="center">
    <table border="1">
      <thead>
        <col width="100">
        <col width="100">
        <col width="100">
        <col width="450">
        <tr>
          <td colspan="4"><p align="center"><strong> Instruction Trace Register (ITR) Definitions</strong></p></td>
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
          <td><p align="center">0</p></td>
          <td><p align="center">CLR</p></td>
          <td><p align="center">W</p></td>
          <td>
            <p>Clear</p>
            <p>Asserting CLR will reset the trace buffer. When this occurs,
               FULL is negated and EMPTY is asserted.</p>
            <p>Always read as zero.</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">1</p></td>
          <td><p align="center">FULL</p></td>
          <td><p align="center">R</p></td>
          <td>
            <p>Buffer Full</p>
            <p>Full is asserted when the buffer is full.</p>
            <p>Full is negated by asserting CLR.</p>
            <p>Writes ignored.</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">2</p></td>
          <td><p align="center">EMPTY</p></td>
          <td><p align="center">R</p></td>
          <td>
            <p>Buffer Empty</p>
            <p>Empty is asserted when the buffer is empty.</p>
            <p>Empty is asserted by asserting CLR.</p>
            <p>Writes ignored.</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">3-7</p></td>
          <td><p align="center">SIZE[4:0]</p></td>
          <td><p align="center">R</p></td>
          <td>
            <p>Buffer Size</p>
            <p>The trace buffer size is parameterized. The buffer size is fixed
               when the FPGA is built. This field reports the actual
               log2(buffer_size) as implemented in the FPGA. In other words, if
               the trace buffer size is 4096 entries, this field reports 12.</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">8-9</p></td>
          <td><p align="center">-</p></td>
          <td><p align="center">R</p></td>
          <td>
            <p>Reserved</p>
            <p>Writes ignored.</p>
            <p>Always read as zero.</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">10-27</p></td>
          <td><p align="center">PC[18:35]</p></td>
          <td><p align="center">R</p></td>
          <td>
            <p>Program Counter</p>
            <p>Writes ignored.</p>
            <p>The PC register contains the captured value Program Counter.</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">28-63</p></td>
          <td><p align="center">IR[0:35]</p></td>
          <td><p align="center">R</p></td>
          <td>
            <p>Instruction Register</p>
            <p>Writes ignored.</p>
            <p>The IR register contains the captured value of the Instruction Register.</p>
          </td>
        </tr>
      </tbody>
    </table>
  </div>
</div>

## PC and IR (PCIR) Registers

Sometimes it's nice just to know what is happening and what code is executing.
Typing a ^T on the CTY when the KS10 is executing will capture the PCIR
register and print the captured, disassembled instruction on the CTY.

The Program Counter and Instruction Register is defined below:

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/csl/pcir.png"/></p>
<p align="center">Program Counter and Instruction Register</p>

<div>
  <div align="center">
    <table border="1">
      <thead>
        <col width="100">
        <col width="100">
        <col width="100">
        <col width="450">
        <tr>
          <td colspan="4"><p align="center"><strong>Program Counter and Instruction Register (PCIR) Definitions</strong></p></td>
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
          <td><p align="center">0-9</p></td>
          <td><p align="center">-</p></td>
          <td><p align="center">R/W</p></td>
          <td><p>Reserved</p>Writes ignored.</p>Always read as zero.</p></td>
        </tr>
        <tr>
          <td><p align="center">10-27</p></td>
          <td><p align="center">PC[18:35]</p></td>
          <td><p align="center">R</p></td>
          <td>
            <p>Program Counter</p>Writes ignored.</p>
            <p>The PC register is loaded with the last value of the Program Counter.</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">28-63</p></td>
          <td><p align="center">IR[0:35]</p></td>
          <td><p align="center">R</p></td>
          <td>
            <p>Instruction Register</p>
            <p>The IR register is loaded with the last value of the Instruction Register.</p>
            </p>
          </td>
        </tr>
      </tbody>
    </table>
  </div>
</div>

## MT Data Interface Register

This register is the interface between the Console Processor and the MT Tape Controller.

<div>
  <div align="center">
    <table border="1">
      <thead>
        <col width="100">
        <col width="100">
        <col width="100">
        <col width="100">
        <col width="350">
        <tr>
          <td colspan="5"><p align="center"><strong>MT Data Interface Register (MTDIR)</strong></p></td>
        </tr>
        <tr>
          <td><p align="center"><strong>Bit(s)</strong></p></td>
          <td><p align="center"><strong>Mnemonic</strong></p></td>
          <td><p align="center"><strong>R/W</strong></p></td>
          <td colspan="2"><p align="center"><strong>Description</strong></p></td>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td><p align="center">63</p></td>
          <td><p align="center">READ</p></td>
          <td><p align="center">R</p></td>
          <td colspan="2">
            <p>Tape Read Mode</p>
            <p>READ is deprecated and should be ignored.</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">62</p></td>
          <td><p align="center">STB</p></td>
          <td><p align="center">R/W</p></td>
          <td colspan="2">
            <p>Strobe</p>
            <p>During read functions, the console processor will provide tape data from a file to the Tape Controller by
               asserting data onto the DATA bits and then asserting STB. Alternately STB and DATA can be asserted simultaneously
               in a single atomic 64-bit write operation, if that can be guaranteed.
               In this case, the Tape Controller automatically negates the STB signal once the data has been read.
               In read mode, the console processor cannot negate the STB signal once asserted.</p>
            <p>Note: Read functions include Read Forward, Read Reverse, Write Check Forward, and Write Check Reverse.</p>
            <p>During write functions, the Tape Controller will provide data to the console processor to write to a file,
               by asserting STB and asserting data on the DATA bits. When the console processor has read the data it should
               negate the STB signal. DATA should be ignored if STB is negated.
               In write mode, The console processor cannot assert STB.</p>
             </p>Note: The only write function is Write Forward.</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">61</p></td>
          <td><p align="center">INIT</p></td>
          <td><p align="center">R</p></td>
          <td colspan="2">
            <p>Initialize</p>
            <p>INIT is deprecated and should be ignored.</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">60</p></td>
          <td><p align="center">READY</p></td>
          <td><p align="center">R/W</p></td>
          <td colspan="2">
            <p>Ready</p>
            <p>The Tape Controller in the FPGA negates the READY bit to notify the console software to process a command.
               When the console software has completed the command, it asserts READY.</p>
            <p>Note: the console processor can only assert the READY bit. It cannot negate the READY bit.</p>
            <p>The MTDS[DRY] bit reflects the state of this bit.</p>
            <p>The MTCS1[GO] bit reflects the negated state of this bit.</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">59</p></td>
          <td><p align="center">INCFC</p></td>
          <td><p align="center">W</p></td>
          <td colspan="2">
            <p>Increment Frame Counter</p>
            <p>The console processor should assert INCFC to notify the tape controller to increment the Frame Counter.</p>
            <p>The tape controller automatically negates the INCFC bit when the Frame Counter has been incremented.</p>
            <p>Negating the INCFC bit has no effect.</p>
            <p>Always read as zero.</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">58-56</p></td>
          <td><p align="center">SS[2:0]</p></td>
          <td><p align="center">R</p></td>
          <td colspan="2">
            <p>Slave select</p>
            <p>Writes ignored.</p>
            <p>SS reflects the contents of the MTTC[SS] register.</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">55-53</p></td>
          <td><p align="center">DEN[2:0]</p></td>
          <td><p align="center">R</p></td>
          <td colspan="2">
            <p>Density</p>
            <p>Writes ignored.</p>
            <p>DEN reflects the contents of the MTTC[DEN] register.</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">52-48</p></td>
          <td><p align="center">FUN[4:0]</p></td>
          <td><p align="center">R</p></td>
          <td colspan="2">
            <p>Function</p>
            <p>Writes ignored.</p>
            <p>FUN reflects the contents of the MTCS1[FUN] register.</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">47-44</p></td>
          <td><p align="center">FMT[3:0]</p></td>
          <td><p align="center">R</p></td>
          <td colspan="2">
            <p>Format</p>
            <p>Writes ignored.</p>
            <p>FMT reflects the contents of the MTTC[FMT] register.</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">43</p></td>
          <td><p align="center">WCZ</p></td>
          <td><p align="center">R</p></td>
          <td colspan="2">
            <p>Word Count is Zero</p>
            <p>Writes ignored.</p>
            <p>WCZ is asserted when the contents of the Word Count Register is zero.</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">42</p></td>
          <td><p align="center">FCZ</p></td>
          <td><p align="center">W</p></td>
          <td colspan="2">
            <p>Frame Count is Zero</p>
            <p>Writes ignored.</p>
            <p>FCZ is asserted when the contents of the Frame Count Register is zero.</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">41</p></td>
          <td><p align="center">SETBOT</p></td>
          <td><p align="center">W</p></td>
          <td colspan="2">
            <p>Set Beginning-of-Tape</p>
            <p>When SETBOT is asserted, the Beginning-of-Tape indication (MTDS[BOT]) will be asserted.</p>
            <p>Negating the SETBOT bit has no effect.</p>
            <p>Always read as zero.</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">40</p></td>
          <td><p align="center">CLRBOT</p></td>
          <td><p align="center">W</p></td>
          <td colspan="2">
            <p>Clear Beginning-of-Tape</p>
            <p>When CLRBOT is asserted, the Beginning-of-Tape indication (MTDS[BOT]) will be negated.</p>
            <p>Negating the CLRBOT bit has no effect.</p>
            <p>Always read as zero.</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">39</p></td>
          <td><p align="center">SETEOT</p></td>
          <td><p align="center">W</p></td>
          <td colspan="2">
            <p>Set End-of-Tape</p>
            <p>When SETEOT is asserted, the End-of-Tape indication (MTDS[EOT]) will be asserted.</p>
            <p>Negating the SETEOT bit has no effect.</p>
            <p>Always read as zero.</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">38</p></td>
          <td><p align="center">CLREOT</p></td>
          <td><p align="center">W</p></td>
          <td colspan="2">
            <p>Clear End-of-Tape</p>
            <p>When CLREOT is asserted, the End-of-Tape indication (MTDS[EOT]) will be negated.</p>
            <p>Negating the CLREOT bit has no effect.</p>
            <p>Always read as zero.</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">37</p></td>
          <td><p align="center">SETTM</p></td>
          <td><p align="center">W</p></td>
          <td colspan="2">
            <p>Set Tape Mark</p>
            <p>When SETTM is asserted, the Tape Mark indication (MTDS[TM]) will be asserted.</p>
            <p>Negating the SETTM bit has no effect.</p>
            <p>Always read as zero.</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">36</p></td>
          <td><p align="center">CLRTM</p></td>
          <td><p align="center">W</p></td>
          <td colspan="2">
            <p>Clear Tape Mark</p>
            <p>When CLRTM is asserted, the Tape Mark indication (MTDS[TM]) will be negated.</p>
            <p>Negating the CLRTM bit has no effect.</p>
            <p>Always read as zero.</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">35-0</p></td>
          <td><p align="center">DATA[0:35]</p></td>
          <td><p align="center">R/W</p></td>
          <td colspan="2">
            <p>Tape Data</p>
            <p>See operation of the STB bit above for a description of how to read and write to the DATA bits.</p>
            <p>During read operations, DATA is write-only. During write operations, DATA is read-only.</p>
            <p>The console processor performs all of the tape formatting which involves translating bytes on the tape into 36-bit PDP-10 words
               and vice-versa. The console processor supports the same formats that the DEC TM03 supports.</p>
            <p>Note: There is an endian swap in this register.</p>
          </td>
        </tr>
      </tbody>
    </table>
  </div>
</div>

## MT Debug Register

The MT Debug Register is a register that is not present on a DEC KS10. It is
present only to facilitate debugging the KS10 FPGA MT Tape Controller

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/csl/mtdebug.png"/></p>
<p align="center">MT Debug Register</p>

The bit definitions of the MT Debug Register is defined below.

<div>
  <div align="center">
    <table border="1">
      <thead>
        <col width="100">
        <col width="100">
        <col width="100">
        <col width="450">
        <tr>
          <td colspan="4"><p align="center"><strong>MT Debug Register Definitions</strong></p></td>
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
            <p>Tape Controller State Machine State</p>
            <p>STATE contains the current state of the Tape Controller State Machine.</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">8-15</p></td>
          <td><p align="center">-</p></td>
          <td><p align="center">R</p></td>
          <td><p>Reserved</p></td>
        </tr>
        <tr>
          <td><p align="center">16-23</p></td>
          <td><p align="center">-</p></td>
          <td><p align="center">R</p></td>
          <td><p>Reserved</p></td>
        </tr>
        <tr>
          <td><p align="center">24-31</p></td>
          <td><p align="center">-</p></td>
          <td><p align="center">R</p></td>
          <td><p>Reserved</p></td>
        </tr>
        <tr>
          <td><p align="center">32-47</p></td>
          <td><p align="center">WRCNT</p></td>
          <td><p align="center">R</p></td>
          <td>
            <p>Number of Disk Writes</p>
            <p>This is a 16-bit counter that is incremented on each write operation.</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">48-63</p></td>
          <td><p align="center">RDCNT</p></td>
          <td><p align="center">R</p></td>
          <td>
            <p>Number of Disk Reads</p>
            <p>This is a 16-bit counter that is incremented on each read operation.</p>
          </td>
        </tr>
      </tbody>
    </table>
  </div>
</div>

## RP Debug Register

The RP Debug Register is a register that is not present on a DEC KS10. It is
present only to facilitate debugging the KS10 FPGA RP Disk Controller. The FPGA
design makes it difficult to probe inside the RP06 controllers to get status.
This register also provides Disk Drive blinking lights.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/csl/rpdebug.png"/></p>
<p align="center">RP Debug Register</p>

The bit definitions of the RP Debug Register is defined below.

<div>
  <div align="center">
    <table border="1">
      <thead>
        <col width="100">
        <col width="100">
        <col width="100">
        <col width="450">
        <tr>
          <td colspan="4"><p align="center"><strong>RP Debug Register Definitions</strong></p></td>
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
            <p>SDHC Card State Machine State</p>
            <p>STATE contains the current state of the State Machine that manages the interface to the SD Card.</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">8-15</p></td>
          <td><p align="center">ERRNUM</p></td>
          <td><p align="center">R</p></td>
          <td>
            <p>Error Number</p>
            <p>When the State Machine detects an issue with the SD Card interface, the State Machine records
              ERRNUM which uniquely describes the circumstances of the failure.</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">16-23</p></td>
          <td><p align="center">ERRVAL</p></td>
          <td><p align="center">R</p></td>
          <td>
            <p>Error Value</p>
            <p>When the State Machine detects an unexpected or incorrect response from the
              SD Card, the State Machine records response of the SD Card in ERRVAL.</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">24</p></td>
          <td><p align="center">DISK0</p></td>
          <td><p align="center">R</p></td>
          <td><p>Disk 0 Activity LED</p></td>
        </tr>
        <tr>
          <td><p align="center">25</p></td>
          <td><p align="center">DISK1</p></td>
          <td><p align="center">R</p></td>
          <td><p>Disk 1 Activity LED</p></td>
        </tr>
        <tr>
          <td><p align="center">26</p></td>
          <td><p align="center">DISK2</p></td>
          <td><p align="center">R</p></td>
          <td><p>Disk 2 Activity LED</p></td>
        </tr>
        <tr>
          <td><p align="center">27</p></td>
          <td><p align="center">DISK3</p></td>
          <td><p align="center">R</p></td>
          <td><p>Disk 3 Activity LED</p></td>
        </tr>
        <tr>
          <td><p align="center">28</p></td>
          <td><p align="center">DISK4</p></td>
          <td><p align="center">R</p></td>
          <td><p>Disk 4 Activity LED</p></td>
        </tr>
        <tr>
          <td><p align="center">29</p></td>
          <td><p align="center">DISK5</p></td>
          <td><p align="center">R</p></td>
          <td><p>Disk 5 Activity LED</p></td>
        </tr>
        <tr>
          <td><p align="center">30</p></td>
          <td><p align="center">DISK6</p></td>
          <td><p align="center">R</p></td>
          <td><p>Disk 6 Activity LED</p></td>
        </tr>
        <tr>
          <td><p align="center">31</p></td>
          <td><p align="center">DISK7</p></td>
          <td><p align="center">R</p></td>
          <td><p>Disk 7 Activity LED</p></td>
        </tr>
        <tr>
          <td><p align="center">32-47</p></td>
          <td><p align="center">WRCNT</p></td>
          <td><p align="center">R</p></td>
          <td>
            <p>Number of Disk Writes</p>
            <p>This is a 16-bit counter that is incremented on each write operation.</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">48-63</p></td>
          <td><p align="center">RDCNT</p></td>
          <td><p align="center">R</p></td>
          <td>
            <p>Number of Disk Reads</p>
            <p>This is a 16-bit counter that is incremented on each read operation.</p>
          </td>
        </tr>
      </tbody>
    </table>
  </div>
</div>

## Firmware Version Register (FVR)

The Firmware Version Register is used for basic diagnostics and to allow
the console to print the firmware revision of the FPGA.

One of the first tests that the console will perform is to attempt to read the
contents of the Firmware Version Register from the FPGA. If the result is not
consistent with the expected results, the console will print an error message
and not attempt to boot the KS10 processor.

This test verifies that the FPGA is programmed and that there is a working bus
connection between the console microcontroller and the FPGA.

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
          <td><p>Always 'R'</p></td>
        </tr>
        <tr>
          <td><p align="center">1</p></td>
          <td><p align="center">0x45</p></td>
          <td><p align="center">'E'</p></td>
          <td><p align="center">R</p></td>
          <td><p>Always 'E'</p></td>
        </tr>
        <tr>
          <td><p align="center">2</p></td>
          <td><p align="center">0x56</p></td>
          <td><p align="center">'V'</p></td>
          <td><p align="center">R</p></td>
          <td><p>Always 'V'</p></td>
        </tr>
        <tr>
          <td><p align="center">3</p></td>
          <td><p align="center">*</p></td>
          <td><p align="center">*</p></td>
          <td><p align="center">R</p></td>
          <td><p>Major Revision MS Byte</p></td>
        </tr>
        <tr>
          <td><p align="center">4</p></td>
          <td><p align="center">*</p></td>
          <td><p align="center">*</p></td>
          <td><p align="center">R</p></td>
          <td><p>Major Revision LS Byte</p></td>
        </tr>
        <tr>
          <td><p align="center">5</p></td>
          <td><p align="center">0x2e</p></td>
          <td><p align="center">'.'</p></td>
          <td><p align="center">R</p></td>
          <td><p>Always '.'</p></td>
        </tr>
        <tr>
          <td><p align="center">6</p></td>
          <td><p align="center">*</p></td>
          <td><p align="center">*</p></td>
          <td><p align="center">R</p></td>
          <td><p>Minor Revision MS Byte</p></td>
        </tr>
        <tr>
          <td><p align="center">7</p></td>
          <td><p align="center">*</p></td>
          <td><p align="center">*</p></td>
          <td><p align="center">R</p></td>
          <td><p>Minor Revision LS Byte</p></td>
        </tr>
        <tr>
          <td colspan="5">
            <p>* Contents depend of firmware revision which is built into the firmware.</p>
           <p>When printed, the firmware version register looks something like "REV23.45"</p>
          </td>
        </tr>
      </tbody>
    </table>
  </div>
</div>

# Controlling the KS10

This section describes the signals that are generated by the Console
Microcontroller that control the operation of the KS10.

The <code>RUN</code> bit, the <code>CONT</code> bit, and the <code>EXEC</code>
bit control the KS10 operation as illustrated below:

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/csl/ks10_ctrl.png"/></p>
<p align="center">KS10 Control State Diagram</p>

When in the <code>HALT State</code>, the table below enumerates the types of
operations that the KS10 will perform when the control bits are set in the
various states.

<div>
  <div align="center">
    <table border="1">
      <thead>
        <col width="100">
        <col width="100">
        <col width="100">
        <col width="450">
        <tr>
          <td colspan="4"><p align="center"><strong>KS10 Control Operation</strong></p></td>
        </tr>
        <tr>
          <td><p align="center"><strong>CONT</strong></p></td>
          <td><p align="center"><strong>EXEC</strong></p></td>
          <td><p align="center"><strong>RUN</strong></p></td>
          <td><p align="center"><strong>Operation</strong></p></td>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td><p align="center">0</p></td>
          <td><p align="center">X</p></td>
          <td><p align="center">X</p></td>
          <td><p>Remain in HALT State</p></td>
        </tr>
        <tr>
          <td><p align="center">1</p></td>
          <td><p align="center">0</p></td>
          <td><p align="center">0</p></td>
          <td><p>Execute the single instruction at current PC (i.e., single step)</p></td>
        </tr>
        <tr>
          <td><p align="center">1</p></td>
          <td><p align="center">0</p></td>
          <td><p align="center">1</p></td>
          <td><p>Continue execution at current PC</p></td>
        </tr>
        <tr>
          <td><p align="center">1</p></td>
          <td><p align="center">1</p></td>
          <td><p align="center">0</p></td>
          <td><p>Execute the single instruction in the Console Instruction Register</p></td>
        </tr>
        <tr>
          <td><p align="center">1</p></td>
          <td><p align="center">1</p></td>
          <td><p align="center">1</p></td>
          <td><p>Begin execution with the instruction in the Console Instruction Register</p></td>
        </tr>
      </tbody>
    </table>
  </div>
</div>


The operation of these bits is also detailed in the following sections.

## The RUN bit

The <code>RUN</code> bit controls whether the KS10 is in the
<code>RUN State</code> or <code>HALT State</code>.

Setting the <code>RUN</code> bit will allow the KS10 to execute one or more
instructions. The RUN bit is examined by the microcode at the end of each
instruction.

When the <code>RUN</code> bit is asserted, the KS10 will execute the next
instruction.

When the <code>RUN</code> bit is cleared, the KS10 will finish the current
instruction and enter the <code>Halt State</code>.

## The CONT bit

When the KS10 is in the <code>HALT State</code>, setting the
<code>CONT</code> bit will cause the KS10 to exit the <code>HALT State</code>
and execute at least one instruction. At the end of that instruction, the
<code>RUN</code> bit is examined.

If the <code>RUN</code> bit is asserted, the KS10 will continue to execute
instructions.

If the <code>RUN</code> bit is negated, the KS10 will re-enter the
<code>HALT State</code> - essentially single-stepping the processor.

## The EXEC bit

When the KS10 is in the <code>HALT State</code>, setting the <code>CONT</code>
bit and <code>EXEC</code> bit will cause the KS10 to exit the
<code>HALT State</code> and execute the instruction in the Console Instruction
Register (CIR). At the end of that instruction, the <code>RUN</code> bit is
examined.

If the <code>RUN</code> bit is asserted, the KS10 will continue to execute
instructions. This technique is used by the Console at startup to cause the
KS10 to begin executing the boot loader or diagnostic program at a specific
address. In this case, a JRST instruction which performs a jump to the starting
address of the boot loader is placed into the Console Instruction Register.

If the <code>RUN</code> bit is negated, the KS10 will re-enter the
<code>HALT State</code> - essentially executing the single instruction in the
Console Instruction Register (CIR).

# Console Communications Area

The Console Communications Area is a region of KS10 memory that is accessible by
both the KS10 and the Console Processor. This memory is used to communicate
between the two devices.

Most of the information in this section is not very well documented. It has
mostly been obtained by reading the monitor source code and reading the I8080
"microcode".

<div>
  <div align="center">
    <table border="1">
      <thead>
        <col width="100">
        <col width="200">
        <col width="450">
        <tr>
          <td colspan="3"><p align="center"><strong>KS10/Console Communications Area</strong></p></td>
        </tr>
        <tr>
          <td><p align="center"><strong>Address</strong></p></td>
          <td><p align="center"><strong>Value</strong></p></td>
          <td><p align="center"><strong>Summary</strong></p></td>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td><p align="center">000030</p></td>
          <td><p>000000_000000</p></td>
          <td>
            <p><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Console-Interface#halt-switch">Halt Switch</a></p>
            <p>The Halt Switch memory location is used by the console processor to shutdown or restart the monitor program.</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">000031</p></td>
          <td><p>003740_000000</p></td>
          <td>
            <p><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Console-Interface#keep-alive">Keep Alive</a></p>
            <p>The Keep Alive memory location is used by the console processor to periodically check the status of the monitor program
              executing in the KS10 and take action (reboot) if necessary. The console processor can also interact with the
              monitor program at startup so that the reason for the reboot is captured in the log files.</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">000032</p></td>
          <td><p></p></td>
          <td>
            <p><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Console-Interface#cty-input-word">CTY Input Word</a></p>
            <p>This memory location contains the CTY Input Word. This is used to send characters from the console processor to the KS10.</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">000033</p></td>
          <td><p></p></td>
          <td>
            <p><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Console-Interface#cty-output-word">CTY Output Word</a></p>
            <p>This memory location contains the CTY Output Word. This is used by the KS10 to send characters to the console processor.</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">000034</p></td>
          <td></td>
          <td>
            <p><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Console-Interface#klinik-input-word">KLINIK Input Word</a></p>
            <p>KLINIK Input Word. KLINIK is not implemented.</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">000035</p></td>
          <td><p></p></td>
          <td>
            <p><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Console-Interface#klinik-output-word">KLINIK Output Word</a></p>
            <p>KLINIK Output Word. KLINIK is not implemented.</p></td>
        </tr>
        <tr>
          <td><p align="center">000036</p></td>
          <td>
            <p>RP Disk: 1776700</p>
            <p>MT Tape: 3772440</p>
          </td>
          <td>
            <p><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Console-Interface#rh11-address">RH11 Address</a></p>
            <p>This memory location contains to address of the RH11 Massbus Controller for the boot device. The RH11 address includes the UBA number.</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">000037</p></td>
          <td><p></p></td>
          <td>
            <p><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Console-Interface#unit-number">Unit Number</a></p>
            <p>This memory location contains the unit number of the boot device.</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">000040</p></td>
          <td><p>000000_002000</p></td>
          <td>
            <p><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Console-Interface#magtape-parameters">Magtape Parameters</a></p>
            <p>This memory location contains the magtape parameters of the boot device. The contents of this memory location is
                used to set the MT Tape Control Register (MTTC) if the boot device is a magtape. If the boot device is a disk drive,
                this parameter is ignored.</p>
          </td>
        </tr>
      </tbody>
    </table>
  </div>
</div>

## Halt Switch

<div>
  <div align="center">
    <table border="1">
      <thead>
        <col width="100">
        <col width="150">
        <col width="500">
        <tr>
          <td colspan="3"><p align="center"><strong>Halt Switch (KS10 Memory Address 000030)</strong></p></td>
        </tr>
        <tr>
          <td><p align="center"><strong>Bit(s)</strong></p></td>
          <td><p align="center"><strong>Mnemonic</strong></p></td>
          <td><p align="center"><strong>Description</strong></p></td>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td><p align="center">0-35</p></td>
          <td><p align="center">HALT</p></td>
          <td>
            <p>Halt Switch</p>
            <p>This register is initialized to zero at startup. The console processor can request that
               the monitor shut itself down by storing a non-zero value to this location. If the value
               written is the base address of the RH11 disk controller (01776700) the monitor will reboot.</p>
          </td>
        </tr>
        </tr>
      </tbody>
    </table>
  </div>
</div>

## Keep Alive Word

The Keep Alive Word bits-fields are aligned on bytes because of the i8080
interface. The i8080 has a 32-bit interface to this 36-bit memory location.

Bits 0-3 are not accessed by the i8080.

Bits 4-11 (Byte 0) are configuration bits.

Bits 12-19 (Byte 1) are also configuration bits.

Bits 20-27 (Byte 2) is the keep alive byte.

Bits 28-35 (Byte 3) are the "Why reload?" bits.

<div>
  <div align="center">
    <table border="1">
      <thead>
        <col width="100">
        <col width="150">
        <col width="500">
        <tr>
          <td colspan="3"><p align="center"><strong>Keep Alive Word (KS10 Memory Address 000031)</strong></p></td>
        </tr>
        <tr>
          <td><p align="center"><strong>Bit(s)</strong></p></td>
          <td><p align="center"><strong>Mnemonic</strong></p></td>
          <td><p align="center"><strong>Description</strong></p></td>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td><p align="center">0-3</p></td>
          <td><p align="center">-</p></td>
          <td>
            <p>Reserved</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">4</p></td>
          <td><p align="center">KSRLD</p></td>
          <td>
            <p>Reload Request</p>
            <p>The KS10 asserts this bit to ask the console processor to reload the KS10.</p>
            <p>When this occurs, the console processor will:
              <ul>
                <li>negate KSRLD, and</li>
                <li>negate KPACT, and</li>
                <li>negate KPALIV, and</li>
                <li>negate bits 28-35, and</li>
                <li>assert FORREL.</li>
              </ul>
            </p>
          </td>
        </tr>
        <tr>
          <td><p align="center">5</p></td>
          <td><p align="center">KPACT</p></td>
          <td>
             <p>Keep Alive Active</p>
             <p>The console processor will reload the KS10 if this is asserted and KPALIV does not change.</p>
             <p>The KS10 increments the KPALIV field every second and the console processor periodically checks the KPALIV bits.
                If the console processor does not detect a change in the KPALIV field after 15 seconds, the console processor
                will reboot the KS10.</p>
             <p>When this occurs, the console processor will:
               <ul>
                 <li>negate bits 28-35, and</li>
                 <li>assert KEPFAL.</li>
               </ul>
             </p>
          </td>
        </tr>
        <tr>
          <td><p align="center">6</p></td>
          <td><p align="center">KLACT</p></td>
          <td>
            <p>KLINIK Active</p>
            <p>KLINIK is not implemented.</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">7</p></td>
          <td><p align="center">PAREN</p></td>
          <td>
            <p>Memory Parity Error Detect Enabled</p>
            <p>The console processor normally sets PAREN at startup. The KS10 FPGA doesn't implement parity so this has no effect.</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">8</p></td>
          <td><p align="center">CRMPAR</p></td>
          <td>
            <p>CRAM Parity Error Detect Enabled</p>
            <p>The console processor normally sets CRMPAR at startup. The KS10 FPGA doesn't implement parity so this has no effect.</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">9</p></td>
          <td><p align="center">DRMPAR</p></td>
          <td>
            <p>DRAM Parity Error Detect Enabled</p>
            <p>The console processor normally sets DRMPAR at startup. The KS10 FPGA doesn't implement parity so this has no effect.</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">10</p></td>
          <td><p align="center">CASHEN</p></td>
          <td>
            <p>Cache Enabled</p>
            <p>The console processor normally sets CASHEN at startup.</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">11</p></td>
          <td><p align="center">MILSEN</p></td>
          <td>
            <p>1 Millisecond Timer Enabled</p>
            <p>The console processor normally sets MILSEN at startup.</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">12</p></td>
          <td><p align="center">TRPENA</p></td>
          <td>
            <p>Traps Enabled</p>
            <p>The console processor normally sets TRPENA at startup.</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">13</p></td>
          <td><p align="center">MFGMOD</p></td>
          <td>
            <p>Manufacturing Mode</p>
            <p>The console processor always sets this to zero.</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">14-19</p></td>
          <td><p align="center">-</p></td>
          <td>
            <p>Reserved</p>
            <p>Reserved bits should be set to zero.</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">20-27</p></td>
          <td><p align="center">KPALIV</p></td>
          <td>
            <p>Keep Alive</p>
            <p>When operating properly, the KS10 increments KPALIV every second. See description of KPACT above for more information.</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">28-32</p></td>
          <td><p align="center">-</p></td>
          <td>
            <p>Reserved</p>
            <p>Reserved bits should be set to zero.</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">32</p></td>
          <td><p align="center">AUTOBT</p></td>
          <td>
            <p>Auto boot</p>
            <p>AUTOBT is asserted by the console processor at startup or when the boot switch is activated.
               The monitor uses this bit to log why the startup is occurring.</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">33</p></td>
          <td><p align="center">PWRFAL</p></td>
          <td>
            <p>Power Fail Restart</p>
            <p>PWRFAL is asserted by the console processor before a startup that was caused by a power failure.
               The monitor uses this bit to log why the startup is occurring.</p>
            <p>The KS10 FPGA doesn't implement power fail.</p>
            <p>It looks like the KS10 didn't support power fail either. The comments for the Version 5.2 I8080 microcode states:</p>
               <code>(5.2G) THIS CODE WAS FOR HANDLING POWER FAIL RESTART WITH BATTERY BACKUP.
               SINCE THERE IS NO BATTERY BACKUP ANY MORE, IT IS TAKEN OUT.</code>
          </td>
        </tr>
        <tr>
          <td><p align="center">34</p></td>
          <td><p align="center">FORREL</p></td>
          <td>
            <p>Forced Reload</p>
            <p>FORREL is asserted by the console processor before a startup that was caused by a reload request.
               The monitor uses this bit to log why the startup is occurring.</p>
            <p>The misnomer "Forced Reload" is inconsistently applied to this bit</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">35</p></td>
          <td><p align="center">KEPFAL</p></td>
          <td>
            <p>Keep alive failure</p>
            <p>KEPFAL is asserted by the console processor before a startup that was caused by a keep-alive failure.
               The monitor uses this bit to log why the startup is occurring.</p>
          </td>
        </tr>
      </tbody>
    </table>
  </div>
</div>


## CTY Input Word

The CTY input protocol uses KS10 memory location 000032 to transfer the CTY character plus a 1-bit flag (Valid) from the Console Processor to the KS10.

This is illustrated below:

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/csl/ctyin.png"/></p>
<p align="center">KS10 CTY Input Word (KS10 Memory Address 000032)</p>

<div>
  <div align="center">
    <table border="1">
      <thead>
        <col width="100">
        <col width="150">
        <col width="500">
        <tr>
          <td colspan="3"><p align="center"><strong>KS10 CTY Output Word (KS10 Memory Address 000032)</strong></p></td>
        </tr>
        <tr>
          <td><p align="center"><strong>Bit(s)</strong></p></td>
          <td><p align="center"><strong>Mnemonic</strong></p></td>
          <td><p align="center"><strong>Description</strong></p></td>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td><p align="center">0-26</p></td>
          <td><p align="center">Reserved</p></td>
          <td><p>Ignored for reads and writes.</p></td>
        </tr>
        <tr>
          <td><p align="center">27</p></td>
          <td><p align="center">VALID</p></td>
          <td>
            <p>Asserted by Console Processor when character is available for the KS10 to read.
               Cleared by the KS10 after the character has been read.</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">28-35</p></td>
          <td><p align="center">CTY Character</p></td>
          <td>
            <p>ASCII Character.</p>
            <p>Asserted by Console Processor when character is available for the KS10 to read.
               Cleared by the KS10 after the character has been read.</p>
           </td>
        </tr>
      </tbody>
    </table>
  </div>
</div>

The procedure from transferring a character from the Console Processor to the KS10 is as follows:
<ol>
  <li>The Console Processor verifies that there is no character already in the buffer to the KS10 by checking the VALID bit of location 000032.
      If the VALID bit it is still set, the Console Processor should wait until later.</li>
  <li>The Console Processor places a character with the VALID bit set in memory location 0000032.</li>
  <li>The Console Processor Interrupts the KS10 by setting the KS10_INTR bit in the Console Control/Status Register.</li>
</ol>

The CTY Input Word should be initialized to zero by the Console Processor before starting the KS10.

## CTY Output Word

The CTY output protocol uses KS10 memory location 000033 to transfer the CTY character plus a 1-bit flag (Valid) from the KS10 to the Console Processor.

This is illustrated below:

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/csl/ctyout.png"/></p>
<p align="center">KS10 CTY Output Word (KS10 Memory Address 000033)</p>

<div>
  <div align="center">
    <table border="1">
      <thead>
        <col width="100">
        <col width="150">
        <col width="500">
        <tr>
          <td colspan="3"><p align="center"><strong>KS10 CTY Output Word (KS10 Memory Address 000032)</strong></p></td>
        </tr>
        <tr>
          <td><p align="center"><strong>Bit(s)</strong></p></td>
          <td><p align="center"><strong>Mnemonic</strong></p></td>
          <td><p align="center"><strong>Description</strong></p></td>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td><p align="center">0-26</p></td>
          <td><p align="center">Reserved</p></td>
          <td><p>Ignored for reads and writes.</p></td>
        </tr>
        <tr>
          <td><p align="center">27</p></td>
          <td><p align="center">VALID</p></td>
          <td>
            <p>Asserted by KS10 when character is available for the Console to read.
               Cleared by the Console after the character has been read.</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">28-35</p></td>
          <td><p align="center">CTY Character</p></td>
          <td>
            <p>ASCII Character.</p>
            <p>Asserted by KS10 when character is available for the Console to read.
               Cleared by the Console after the character has been read.</p>
           </td>
        </tr>
      </tbody>
    </table>
  </div>
</div>

The procedure for transferring a character from the KS10 to the Console is a follows:
<ol>
  <li>The KS10 places a character with the VALID bit set in memory location 0000032.</li>
  <li>The KS10 interrupts the Console Processor.</li>
  <li>The Console Processor is interrupted.</li>
  <li>If the VALID bit is asserted, the Console Processor extracts the character from location 000032 bits 28-35
      and outputs the character on the CTY serial output port.
      If the VALID bit is negated, the interrupt function should not process a character from the KS10.
      Note: the interrupt may indicate that another character should be transferred to the KS10.</li>
   <li>The Console Processor zeros location 000032. This zeros the VALID bit.</li>
   <li>The Console Processor Interrupts the KS10 by setting the KS10_INTR bit in the Console Control/Status Register.</li>
</ol>

The CTY Output Word should be initialized to zero by the Console Processor before starting the KS10.

## KLINIK Input Word

<div>
  <div align="center">
    <table border="1">
      <thead>
        <col width="100">
        <col width="100">
        <col width="100">
        <col width="450">
        <tr>
          <td colspan="4"><p align="center"><strong>KS10 KLINIK Input Word (KS10 Memory Address 000034)</strong></p></td>
        </tr>
        <tr>
          <td><p align="center"><strong>Bit(s)</strong></p></td>
          <td><p align="center"><strong>Mnemonic</strong></p></td>
          <td colspan="2"><p align="center"><strong>Description</strong></p></td>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td><p align="center">0-25</p></td>
          <td><p align="center">Reserved</p></td>
          <td colspan="2"><p>Ignored for reads and writes.</p></td>
        </tr>
        <tr>
          <td rowspan="6"><p align="center">26-27</p></td>
          <td rowspan="6"><p align="center">KLCHR</p></td>
          <td colspan="2"><p>Meaning:</p>
        </tr>
          <td><p align="center"><strong>KLCHR[1:0]</strong></p></td>
          <td><p align="center"><strong>Description</strong></p></td>
        <tr>
          <td><p align="center">0</p></td>
          <td><p>Nothing</p></td>
        </tr>
        <tr>
          <td><p align="center">1</p></td>
          <td><p>Character Available</p></td>
        </tr>
        <tr>
          <td><p align="center">2</p></td>
          <td><p>KLINIK Initialized</p></td>
        </tr>
        <tr>
          <td><p align="center">3</p></td>
          <td><p>Carrier Lost</p></td>
        </tr>
        <tr>
          <td><p align="center">28-35</p></td>
          <td><p align="center">KLIICH</p></td>
          <td colspan="2"><p>KLINIK character (ASCII).</p></td>
        </tr>
      </tbody>
    </table>
  </div>
</div>

## KLINIK Output Word

<div>
  <div align="center">
    <table border="1">
      <thead>
        <col width="100">
        <col width="100">
        <col width="550">
        <tr>
          <td colspan="3"><p align="center"><strong>KS10 KLINIK Output Word (KS10 Memory Address 000035)</strong></p></td>
        </tr>
        <tr>
          <td><p align="center"><strong>Bit(s)</strong></p></td>
          <td><p align="center"><strong>Mnemonic</strong></p></td>
          <td><p align="center"><strong>Description</strong></p></td>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td><p align="center">0-25</p></td>
          <td><p align="center">Reserved</p></td>
          <td><p>Ignored for reads and writes.</p></td>
        </tr>
        <tr>
          <td><p align="center">26</p></td>
          <td><p align="center">KLHUP</p></td>
          <td><p>KLINIK hang-up request</p></td>
        </tr>
        <tr>
          <td><p align="center">27</p></td>
          <td><p align="center">VALID</p></td>
          <td><p>KLINIK character available</p></td>
        </tr>
        <tr>
          <td><p align="center">28-35</p></td>
          <td><p align="center">KLIICH</p></td>
          <td><p>KLINIK character (ASCII).</p></td>
        </tr>
      </tbody>
    </table>
  </div>
</div>

## RH11 Address

<div>
  <div align="center">
    <table border="1">
      <thead>
        <col width="100">
        <col width="100">
        <col width="550">
        <tr>
          <td colspan="3"><p align="center"><strong>KS10 RH11 Address Word (KS10 Memory Address 000036)</strong></p></td>
        </tr>
        <tr>
          <td><p align="center"><strong>Bit(s)</strong></p></td>
          <td><p align="center"><strong>Mnemonic</strong></p></td>
          <td><p align="center"><strong>Description</strong></p></td>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td><p align="center">0-13</p></td>
          <td><p align="center">Reserved</p></td>
          <td><p>Ignored for reads and writes.</p></td>
        </tr>
        <tr>
          <td><p align="center">14-35</p></td>
          <td><p align="center">ADDR</p></td>
          <td><p>RH11 Base Address (including UBA).</p></td>
        </tr>
      </tbody>
    </table>
  </div>
</div>

## Unit Number

<div>
  <div align="center">
    <table border="1">
      <thead>
        <col width="100">
        <col width="100">
        <col width="100">
        <col width="450">
        <tr>
          <td colspan="4"><p align="center"><strong>KS10 KLINIK Input Word (KS10 Memory Address 000034)</strong></p></td>
        </tr>
        <tr>
          <td><p align="center"><strong>Bit(s)</strong></p></td>
          <td><p align="center"><strong>Mnemonic</strong></p></td>
          <td colspan="2"><p align="center"><strong>Description</strong></p></td>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td><p align="center">0-32</p></td>
          <td><p align="center">Reserved</p></td>
          <td colspan="2"><p>Ignored for reads and writes.</p></td>
        </tr>
        <tr>
          <td rowspan="10"><p align="center">33-35</p></td>
          <td rowspan="10"><p align="center">UNIT</p></td>
          <td colspan="2"><p>Unit Select</p></td>
        </tr>
        <tr>
          <td><p align="center"><strong>UNIT[2:0]</strong></p></td>
          <td><p align="center"><strong>Description</strong></p></td>
        </tr>
        <tr>
          <td><p align="center">0</p></td>
          <td><p>Device 0.</p></td>
        </tr>
        <tr>
          <td><p align="center">1</p></td>
          <td><p>Device 1.</p></td>
        </tr>
        <tr>
          <td><p align="center">2</p></td>
          <td><p>Device 2.</p></td>
        </tr>
        <tr>
          <td><p align="center">3</p></td>
          <td><p>Device 3.</p></td>
        </tr>
        <tr>
          <td><p align="center">4</p></td>
          <td><p>Device 4.</p></td>
        </tr>
        <tr>
          <td><p align="center">5</p></td>
          <td><p>Device 5.</p></td>
        </tr>
        <tr>
          <td><p align="center">6</p></td>
          <td><p>Device 6.</p></td>
        </tr>
        <tr>
          <td><p align="center">7</p></td>
          <td><p>Device 7.</p></td>
        </tr>
      </tbody>
    </table>
  </div>
</div>

## Magtape Parameters

This 36-bit parameter gets copied (right justified) to a 16-bit Magtape Tape
Control (MTTC) Register. It allows the operator to set the Tape Format, Tape
Density, and Tape Transport (Slave Unit).

<div>
  <div align="center">
    <table border="1">
      <thead>
        <col width="100">
        <col width="100">
        <col width="100">
        <col width="450">
        <tr>
          <td colspan="4"><p align="center"><strong>KS10 Boot Magtape Parameter Word (KS10 Memory Address 000040)</strong></p></td>
        </tr>
        <tr>
          <td><p align="center">0-24</p></td>
          <td><p align="center">-</p></td>
          <td colspan="2">
            <p>Reserved</p>
            <p>Ignored.</p>
          </td>
        </tr>
        <tr>
          <td rowspan="10"><p align="center">25-27</p></td>
          <td rowspan="10"><p align="center">DEN[2:0]</p></td>
          <td colspan="2"><p>Density Select</p></td>
        </tr>
        <tr>
          <td><p align="center"><strong>DEN[2:0]</strong></p></td>
          <td><p align="center"><strong>Description</strong></p></td>
        </tr>
        <tr>
          <td><p align="center">0</p></td>
          <td><p>Format Unknown.</p></td>
        </tr>
        <tr>
          <td><p align="center">1</p></td>
          <td><p>800 BPI NRZ.</p></td>
        </tr>
        <tr>
          <td><p align="center">2</p></td>
          <td><p>Format Unknown.</p></td>
        </tr>
        <tr>
          <td><p align="center">3</p></td>
          <td><p>800 BPI NRZ.</p></td>
        </tr>
        <tr>
          <td><p align="center">4</p></td>
          <td><p>1600 BPI PE.</p></td>
        </tr>
        <tr>
          <td><p align="center">5</p></td>
          <td><p>Format Unknown.</p></td>
        </tr>
        <tr>
          <td><p align="center">6</p></td>
          <td><p>Format Unknown.</p></td>
        </tr>
        <tr>
          <td><p align="center">7</p></td>
          <td><p>Format Unknown.</p></td>
        </tr>
        <tr>
          <td rowspan="8"><p align="center">28-31</p></td>
          <td rowspan="8"><p align="center">FMT[3:0]</p></td>
          <td colspan="2"><p>Format Select</p></td>
        </tr>
        <tr>
          <td><p align="center"><strong>FMT[3:0]<br>(decimal)</strong></p></td>
          <td><p align="center"><strong>Description</strong></p></td>
        </tr>
        <tr>
          <td><p align="center">0</p></td>
          <td>
            <p>PDP-10 Core Dump</p>
            <p>4x 8-bit characters plus 1x 4-bit character</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">1</p></td>
          <td>
            <p>PDP-15 Core Dump</p>
            <p>3x 6-bit characters.</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">3</p></td>
          <td>
            <p>PDP-10 Normal</p>
            <p>4x 8-bit characters.</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">12</p></td>
          <td>
            <p>PDP-11 Normal</p>
            <p>2x 8-bit characters.</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">13</p></td>
          <td>
            <p>PDP-11 Core Dump</p>
            <p>4x 4-bit characters.</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">14</p></td>
          <td>
            <p>PDP-15 Normal</p>
            <p>2x 8-bit characters.</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">32</p></td>
          <td><p align="center">-</p></td>
          <td colspan="2">
            <p>Reserved</p>
            <p>Ignored.</p>
          </td>
        </tr>
          <td><p align="center">33-35</p></td>
          <td><p align="center">SS[2:0]</p></td>
          <td colspan="2">
            <p>Slave Select</p>
            <p>Specifies the unit number of the tape transport.</p>
          </td>
        </tr>
       </tbody>
    </table>
  </div>
</div>

# Status

The Console Interface is stable with no known deficiencies.

The diagnostic status of the KS10 Console Interface is summarized below:

<pre>
                           DIAGNOSTIC                            Result
---------------------------------------------------------------- ------
DSLTA   DECSYSTEM 2020 TELETYPE TEST . . . . . . . . . . . . . . <span style="color: #00b050">Pass</span>
</pre>
