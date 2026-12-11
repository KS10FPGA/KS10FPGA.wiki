<!---
Copyright 2023 Rob Doyle
SPDX-License-Identifier: GPL-2.0
-->

<h1>CON: KS10 Console Interface</h1>

<p>
  At startup, the
  <a href="https://www.intel.com/content/dam/www/programmable/us/en/pdfs/literature/hb/cyclone-v/cv_54001.pdf">
    Intel Cyclone 5 Arm Cortex-A9 Hard Processor System (HPS)
  </a> boots
  <a href="https://en.wikipedia.org/wiki/%C3%85ngstr%C3%B6m_distribution">
    Ångström Linux
  </a>
  as would any small system.
  The HPS hardware provides a 32-bit wide memory-mapped
  <a href="https://en.wikipedia.org/wiki/Advanced_eXtensible_Interface">AXI4-Lite</a>
  interface to the FPGA.
  The KS10 FPGA implements a similarly configured AXI4-Lite slave device
  which can receive AXI4 communications from the HPS.
</p>

<p>
  Therefore, architecturally, the KS10 is a slave peripheral of the
  HPS system and all aspects of the KS10 are controlled by the HPS.
  This design echoes the design of the DEC KS10 where the Console Processor
  was a much less capable Intel 8080.
</p>

<p>
  Beyond the obvious register interface, the interface should provide
  two interrupts from the KS10 to the console processor in order to handle
  asynchronous events.
</p>

<p>
  In this system, The CTY either communicates with the console processor
  if the KS10 is halted or communicates with the KS10 if the KS10 is
  running.
  The best implementation of this has an interrupt that triggers any time
  that the KS10 run/halt status changes.
</p>

<p>
  Also the characters from the KS10 to the CTY occur asynchronously.
  A second interrupt that indicates that a character is available would
  be nice but not mandatory.
</p>

<p>
  For now, neither of these interrupts are present. The console
  processor creates a thread that polls the RUN/HALT state and polls
  for a character to be received.
  It is not the best implementation but it is acceptable.
</p>

<p>
  As noted previously, the KS10 implements a mix of 32-bit, 36-bit,
  and 64-bit AXI4-Lite slave memory-mapped registers that that the
  HPS can access. These are:
</p>

<table border="1" align="center">
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="450">
    <tr>
      <td colspan="5" align="center"><b>CON: KS10 Interface Register Inventory</b></td>
    </tr>
    <tr>
      <th>Address</th>
      <th>Width(Bits)</th>
      <th>Name</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>0x00</td>
      <td>36</td>
      <td><a href="Console-Interface#con-ks10-console-address-register-conar">CONAR</a></td>
      <td align="left">Console Address Register</td>
    </tr>
    <tr align="center">
      <td>0x08</td>
      <td>36</td>
      <td><a href="Console-Interface#con-ks10-console-data-register-condr">CONDR</a></td>
      <td align="left">Console Data Register</td>
    </tr>
    <tr align="center">
      <td>0x10</td>
      <td>36</td>
      <td><a href="Console-Interface#con-ks10-console-instruction-register-conir">CONIR</a></td>
      <td align="left">Console Instruction Register</td>
    </tr>
    <tr align="center">
      <td>0x18</td>
      <td>32</td>
      <td><a href="Console-Interface#con-ks10-console-controlstatus-register-concsr">CONCSR</a></td>
      <td align="left">Console Control/Status Register</td>
    </tr>
    <tr align="center">
      <td>0x1c</td>
      <td>32</td>
      <td><a href="Console-Interface#con-dz11-console-control-register-dzccr">DZCCR</a></td>
      <td align="left">DZ11 Console Control Register </td>
    </tr>
    <tr align="center">
      <td>0x20</td>
      <td>32</td>
      <td><a href="Console-Interface#con-lp20-console-control-register-lpccr">LPCCR</a></td>
      <td align="left">LP20 Console Control Register</td>
    </tr>
    <tr align="center">
      <td>0x24</td>
      <td>32</td>
      <td><a href="Console-Interface#con-rp-console-control-register-rpccr">RPCCR</a></td>
      <td align="left">RPxx Console Control Register </td>
    </tr>
    <tr align="center">
      <td>0x28</td>
      <td>32</td>
      <td><a href="Console-Interface#con-magtape-console-control-register-mtccr">MTCCR</a></td>
      <td align="left">MT Console Control Register </td>
    </tr>
    <tr align="center">
      <td>0x2c</td>
      <td>32</td>
      <td><a href="Console-Interface#con-dup11-console-control-register-dupccr">DUPCCR</a></td>
      <td align="left">DUP11 Console Control Register </td>
    </tr>
    <tr align="center">
      <td>0x30</td>
      <td>32</td>
      <td><a href="Console-Interface#con-kmc11-console-control-register-kmcccr">KMCCCR</a></td>
      <td align="left">KMC11 Console Control Register (not implemented)</td>
    </tr>
    <tr align="center">
      <td>0x34</td>
      <td>32</td>
      <td><a href="Console-Interface#con-dup11-line-bridge-register">DUPLBR</a></td>
      <td align="left">DUP11 Line Bridge Register</td>
    </tr>
    <tr align="center">
      <td>0x38</td>
      <td>32</td>
      <td><a href="Console-Interface#con-dup11-line-bridge-tx-data">DUPLBTXD</a></td>
      <td align="left">DUP11 Line Bridge TX Data</td>
    </tr>
    <tr align="center">
      <td>0x3c</td>
      <td>32</td>
      <td>-</td>
      <td align="left">Reserved</td>
    </tr>
    <tr align="center">
      <td>0x40</td>
      <td>32</td>
      <td>-</td>
      <td align="left">Reserved</td>
    </tr>
    <tr align="center">
      <td>0x44</td>
      <td>32</td>
      <td>-</td>
      <td align="left">Reserved</td>
    </tr>
    <tr align="center">
      <td>0x48</td>
      <td>32</td>
      <td>-</td>
      <td align="left">Reserved</td>
    </tr>
    <tr align="center">
      <td>0x4c</td>
      <td>32</td>
      <td>-</td>
      <td align="left">Reserved</td>
    </tr>
    <tr align="center">
      <td>0x50</td>
      <td>64</td>
      <td><a href="Console-Interface#con-ks10-instruction-trace-register-itr">ITR</a></td>
      <td align="left">Instruction Trace Register</td>
    </tr>
    <tr align="center">
      <td>0x58</td>
      <td>64</td>
      <td><a href="Console-Interface#con-pc-and-ir-pcir-registers">PCIR</a></td>
      <td align="left">PC and IR Registers</td>
    </tr>
    <tr align="center">
      <td>0x60</td>
      <td>64</td>
      <td><a href="Console-Interface#con-mt-data-interface-register">MTDIR</a></td>
      <td align="left">MT Data Interface Register</td>
    </tr>
    <tr align="center">
      <td>0x68</td>
      <td>64</td>
      <td><a href="Console-Interface#con-mt-debug-register">MTDEBUG</a></td>
      <td align="left">MT Debug Register</td>
    </tr>
    <tr align="center">
      <td>0x70</td>
      <td>64</td>
      <td><a href="Console-Interface#con-rp-debug-register">RPDEBUG</a></td>
      <td align="left">RP Debug Register</td>
    </tr>
    <tr align="center">
      <td>0x78</td>
      <td>32</td>
      <td>-</td>
      <td align="left">Reserved</td>
    </tr>
    <tr align="center">
      <td>0x7c</td>
      <td>32</td>
      <td>-</td>
      <td align="left">Reserved</td>
    </tr>
    <tr align="center">
      <td>0x80</td>
      <td>36</td>
      <td><a href="Console-Interface#con-breakpoint-address-registers-brar03">BRAR[0]</a></td>
      <td align="left">Breakpoint Address Register #0</td>
    </tr>
    <tr align="center">
      <td>0x88</td>
      <td>36</td>
      <td><a href="Console-Interface#con-breakpoint-mask-registers-brmr03">BRMR[0]</a></td>
      <td align="left">Breakpoint Mask Register #0</td>
    </tr>
    <tr align="center">
      <td>0x90</td>
      <td>36</td>
      <td><a href="Console-Interface#con-breakpoint-address-registers-brar03">BRAR[1]</a></td>
      <td align="left">Breakpoint Address Register #1</td>
    </tr>
    <tr align="center">
      <td>0x98</td>
      <td>36</td>
      <td><a href="Console-Interface#con-breakpoint-mask-registers-brmr03">BRMR[1]</a></td>
      <td align="left">Breakpoint Mask Register #1</td>
    </tr>
    <tr align="center">
      <td>0xa0</td>
      <td>36</td>
      <td><a href="Console-Interface#con-breakpoint-address-registers-brar03">BRAR[2]</a></td>
      <td align="left">Breakpoint Address Register #2</td>
    </tr>
    <tr align="center">
      <td>0xa8</td>
      <td>36</td>
      <td><a href="Console-Interface#con-breakpoint-mask-registers-brmr03">BRMR[2]</a></td>
      <td align="left">Breakpoint Mask Register #2</td>
    </tr>
    <tr align="center">
      <td>0xb0</td>
      <td>36</td>
      <td><a href="Console-Interface#con-breakpoint-address-registers-brar03">BRAR[3]</a></td>
      <td align="left">Breakpoint Address Register #3</td>
    </tr>
    <tr align="center">
      <td>0xb8</td>
      <td>36</td>
      <td><a href="Console-Interface#con-breakpoint-mask-registers-brmr03">BRMR[3]</a></td>
      <td align="left">Breakpoint Mask Register #3</td>
    </tr>
    <tr align="center">
      <td>0xbc</td>
      <td>32</td>
      <td>-</td>
      <td align="left">Reserved</td>
    </tr>
    <tr align="center">
      <td>0xc0</td>
      <td>32</td>
      <td>-</td>
      <td align="left">Reserved</td>
    </tr>
    <tr align="center">
      <td>0xc4</td>
      <td>32</td>
      <td>-</td>
      <td align="left">Reserved</td>
    </tr>
    <tr align="center">
      <td>0xc8</td>
      <td>32</td>
      <td>-</td>
      <td align="left">Reserved</td>
    </tr>
    <tr align="center">
      <td>0xcc</td>
      <td>32</td>
      <td>-</td>
      <td align="left">Reserved</td>
    </tr>
    <tr align="center">
      <td>0xd0</td>
      <td>32</td>
      <td>-</td>
      <td align="left">Reserved</td>
    </tr>
    <tr align="center">
      <td>0xd4</td>
      <td>32</td>
      <td>-</td>
      <td align="left">Reserved</td>
    </tr>
    <tr align="center">
      <td>0xd8</td>
      <td>32</td>
      <td>-</td>
      <td align="left">Reserved</td>
    </tr>
    <tr align="center">
      <td>0xdc</td>
      <td>32</td>
      <td>-</td>
      <td align="left">Reserved</td>
    </tr>
    <tr align="center">
      <td>0xe0</td>
      <td>32</td>
      <td>-</td>
      <td align="left">Reserved</td>
    </tr>
    <tr align="center">
      <td>0xe4</td>
      <td>32</td>
      <td>-</td>
      <td align="left">Reserved</td>
    </tr>
    <tr align="center">
      <td>0xe8</td>
      <td>32</td>
      <td>-</td>
      <td align="left">Reserved</td>
    </tr>
    <tr align="center">
      <td>0xec</td>
      <td>32</td>
      <td>-</td>
      <td align="left">Reserved</td>
    </tr>
    <tr align="center">
      <td>0xf0</td>
      <td>32</td>
      <td>-</td>
      <td align="left">Reserved</td>
    </tr>
    <tr align="center">
      <td>0xf4</td>
      <td>32</td>
      <td>-</td>
      <td align="left">Reserved</td>
    </tr>
    <tr align="center">
      <td>0xf8</td>
      <td>64</td>
      <td><a href="Console-Interface#con-ks10-firmware-version-register-fvr">FVR</a></td>
      <td align="left">Firmware Version Register</td>
    </tr>
  </tbody>
</table>

<p>
  A few of these registers are recognizable to someone familiar with
  the DEC KS10.  Most of them are modern additions that I've found
  useful enough to implement. These registers will be described in
  the following sections.
</p>

<p>
  Note: A 64-bit aligned address space is reserved for each of the
  36-bit register and each 36-bit register is right justified in that
  64-bit address space.
</p>

<h2>CON: KS10 Interface Register Set</h2>

<p>
  The following sections detail the Console Interface register set.
</p>

<h3>CON: KS10 Console Address Register (CONAR)</h3>

<p>
  The address that is used by the KS10 FPGA backplane bus is supplied by
  the Console Address Register.
</p>


<p align="center">
  <img src="images/csl/car.png"><br>
  <b>CON: KS10 Console Address Register (CONAR)</b>
</p>

<p>
  The address register definition is identical to the backplane bus
  definition that is described in Section 3.1, i.e., the bits of the
  Console Address Register are directly applied, 1:1, to the address
  bus of the backplane. This is illustrated below:
</p>

<p align="center">
  <img align="center" src="images/csl/car_def.png"><br>
  <b>CON: KS10 Console Address Register (CONAR) Bit Definitions</b>
</p>

<h3>CON: KS10 Console Data Register (CONDR)</h3>

<p>
  The console can read or write data into KS10 memory or IO devices.
</p>

<p>
  A write operation is performed by placing the data in the Console Data
  Register followed by a placing an address in the Console Address Register.
  The operation is initiated by asserting the GO bit in the Console
  Control/Status register.
  The operation is complete when the BUSY bit is negated. The NXD/NXM bit in the
  Console Control/Status register will be asserted if the memory of device does
  not exist.
</p>

<p>
  A read operation is performed by placing an address in the Console Address
  Register. The read operation is initiated when the GO bit is asserted in the
  Console Control/Status register. The operation is complete when the BUSY bit
  is negated. The data read from memory or the device will be available in the
  Console Data Register. The NXD/NXM bit in the Console Control/Status register
  will be asserted if the memory of device does not exist.
</p>

<p>
   The Console Data Register is a 36-bit register that provides the data during
   a console-initiated memory or IO write transaction. The Console Data
   Register also receives the data that that is read during a
   console-initiated memory or IO read transaction.
</p>

<p align="center">
  <img src="images/csl/cdr.png"><br>
  <b>CON: KS10 Console Data Register (CONDR)</b>
</p>

<h3>CON: KS10 Console Instruction Register (CONIR)</h3>

<p>
  The Console Instruction Register is a 36-bit IO register located at IO Address
  o200000. After the KS10 Microcode initializes the KS10 micro-machine it fetches
  the contents of the Console Instruction Register and executes that instruction.
</p>

<p>
  Normally this is a JRST instruction that jumps to the starting address of the
  boot loader or diagnostic code although the implementation places no constraints
  on the instruction that placed in this register. A JRST Instruction is opcode
  o254.
</p>

<p align="center">
  <img src="images/csl/cir.png"><br>
  <b>CON: KS10 Console Instruction Register (CONIR)</b>
</p>

<h3>CON: KS10 Console Control/Status Register (CONCSR)</h3>

<p>
  The Console Control/Status Register is used to control the KS10 FPGA
  and to obtain status from the KS10 FPGA.
</p>

<p align="center">
  <img src="images/csl/ccsr.png"><br>
  <b>CON: KS10 Console Control/Status Register (CONCSR)</b>
</p>

<table border="1" align="center">
  <thead>
    <col width="75">
    <col width="100">
    <col width="75">
    <col width="75">
    <col width="425">
    <tr>
      <td colspan="5" align="center">
        <b>
          CON: KS10 Console Control/Status Register Definitions
        </b>
      </td>
    </tr>
    <tr align="center">
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <th>Init</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>0-14</td>
      <td>Reserved</td>
      <td>R</td>
      <td>-</td>
      <td align="left">
        <p>Reserved</p>
        <p>Writes ignored.</p>
        <p>Always read as zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>15</td>
      <td>GO/BUSY</td>
      <td>R/W</td>
      <td>0</td>
      <td align="left">
        <p>GO/Busy</p>
        <p>
          When GO is asserted, this bit starts a state-machine that performs
          a memory or IO transaction.
        </p>
        <p>
          BUSY (read) remains asserted until the memory or IO transaction is
          completed.
        </p>
        <p>
          When the bus transaction has completed, this bit will be negated
          automatically.
        </p>
        <p>
          Note: The Console Address Register and Console Data Register should
          not be modified when this bit is asserted.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>16-21</td>
      <td>Reserved</td>
      <td>R</td>
      <td>-</td>
      <td align="left">
        <p>Reserved</p>
        <p>Writes ignored.</p>
        <p>Always read as zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>22</td>
      <td>NXM/NXD</td>
      <td>R/W</td>
      <td>0</td>
      <td align="left">
        <p>Non-existent Memory or Non-existent Device</p>
        <p>NXM/NXD is asserted if the last console-initiated bus transaction is not acknowledged by a memory or IO device.</p>
        <p>This bit is reset by writing a zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>23</td>
      <td>HALT</td>
      <td>R</td>
      <td>-</td>
      <td align="left">
        <p>KS10 HALT Status</p>
        <p>Writes ignored.</p>
        <p>Halt is not RUN.</p>
      </td>
    </tr>
    <tr align="center">
      <td>24</td>
      <td>RUN</td>
      <td>R/W</td>
      <td>0</td>
      <td align="left">
        <p>KS10 Run Status</p>
        <p>When RUN is asserted, the KS10 will begin execution.</p>
        <p>When the RUN bit is negated, the KS10 will stop execution.</p>
        <p>The RUN bit is negated automatically by the KS10 microcode when a HALT condition occurs.</p>
        <p>
	  See the section entitled
          <a href="Console-Interface#controlling-the-ks10">"Controlling the KS10"</a>
          for additional information about the RUN bit.
	</p>
      </td>
    </tr>
    <tr align="center">
      <td>25</td>
      <td>CONT</td>
      <td>W</td>
      <td>0</td>
      <td align="left">
        <p>KS10 KS10 Continue</p>
        <p>When CONT is asserted, the KS10 will exit the HALT state execute at least one instruction.</p>
        <p>The CONT bit is automatically cleared by the KS10 microcode once it is sampled and is always read as zero.</p>
        <p>
	  See the section entitled
          <a href="Console-Interface#controlling-the-ks10">"Controlling the KS10"</a>
          for additional information about the CONT bit.
	</p>
      </td>
    </tr>
    <tr align="center">
      <td>26</td>
      <td>EXEC</td>
      <td>W</td>
      <td>0</td>
      <td align="left">
        <p>KS10 Execute</p>
        <p>
	  When EXEC is asserted, the KS10 will exit the HALT State and execute
           the instruction in the Console Instruction Register (CONIR).
	</p>
        <p>
          The EXEC bit is automatically cleared by the KS10 microcode once it
          is sampled and is always read as zero.
        </p>
        <p>
	  See the section entitled
          <a href="Console-Interface#controlling-the-ks10">"Controlling the KS10"</a>
          for additional information about the EXEC bit.
	</p>
      </td>
    </tr>
    <tr align="center">
      <td>27</td>
      <td>TIMER EN</td>
      <td>R/W</td>
      <td>0</td>
      <td align="left">
        <p>Timer Enable</p>
        <p>This bit enables the KS10 one millisecond interval timer.</p>
    </tr>
    <tr align="center">
      <td>28</td>
      <td>TRAP EN</td>
      <td>R/W</td>
      <td>0</td>
      <td align="left">
        <p>Trap Enable</p>
        <p>This bit enables KS10 traps.</p>
      </td>
    </tr>
    <tr align="center">
      <td>29</td>
      <td>CACHE EN</td>
      <td>R/W</td>
      <td>0</td>
      <td align="left">
        <p>Cache Enable</p>
        <p>This bit enables the KS10 cache.</p>
      </td>
    </tr>
    <tr align="center">
      <td>30</td>
      <td>KS10_INTR</td>
      <td>W</td>
      <td>0</td>
      <td align="left">
        <p>This bit generates an interrupt from the Console to the KS10.</p>
        <p>
          Writing a ‘1’ will generate the interrupt; writing a '0' does nothing.
        </p>
        <p>This bit is always read as zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>31</td>
      <td>KS10_RESET</td>
      <td>R/W</td>
      <td>1</td>
      <td align="left">
        <p>When KS10_RESET is asserted, the KS10 is held in reset.</p>
        <p>
	  KS10_RESET asserted (and the KS10 is held in reset) at power-up,
	  otherwise KS10_RESET reflects the last value written.
	</p>
        <p>
	  Note: The console microcontroller should initialize the most of
	  the interface registers before negating the KS10_RESET signal.
	</p>
        <p>Note also: This does not reset any of the peripherals.</p>
      </td>
    </tr>
  </tbody>
</table>

<h3>CON: DZ11 Console Control Register (DZCCR)</h3>

<p>
  The DZ11 Modem Control lines are not available external to the KS10
  FPGA Board. The DZ11 Console Control Register is used to configure the
  DZ11 Modem Status register. It also controls the DZ11 loopback.
</p>

<p>
  This register is unique to the KS10 FPGA.
</p>

<p align="center">
  <img src="images/csl/dz11ccr.png"><br>
  <b>CON: DZ11 Console Control Register (DZCCR)</b>
</p>

<table border="1" align="center">
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="450">
    <tr>
      <td colspan="4" align="center"><b>CON: DZ11 Console Control Register (DZCCR) Definition</b></td>
    </tr>
    <tr align="center">
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>0-15</td>
      <td>Reserved</td>
      <td>R/W</td>
      <td align="left">
        <p>Reserved
        <p>Unused bits are read/write.</p>
      </td>
    </tr>
    <tr align="center">
      <td>16-23</td>
      <td>CO[7:0]</td>
      <td>R/W</td>
      <td align="left">
        <p>Carrier Sense</p>
        <p>These bits are reflected in the DZ11 Modem Status Register bits 15 through 8.</p>
      </td>
    </tr>
    <tr align="center">
      <td>24-31</td>
      <td>RI[7:0]</td>
      <td>R/W</td>
      <td align="left">
        <p>Ring Indication</p>
        <p>These bits are reflected in the DZ11 Modem Status Register bits 7 through 0.</p>
      </td>
    </tr>
  </tbody>
</table>

<h3>CON: LP20 Console Control Register (LPCCR)</h3>

<p>
  The LP20 Console Control Register controls the interface between the
  KS10 and the serial printer.
  It also provides feedback on the number of line per inch and whether the
  printer is on-line.
  Lastly the operator can control whether the simulated printer has a
  optical vertical format unit or a digital (programmable) vertical
  format unit. It can also set the serial bus parameters to the printer.
</p>

<p>
  This register is unique to the KS10 FPGA.
</p>

<p align="center">
  <img src="images/csl/lpccr.png"><br>
  <b>CON: LP Console Control Register (LPCCR)</b>
</p>

<table border="1" align="center">
  <thead>
    <col width="75">
    <col width="75">
    <col width="75">
    <col width="75">
    <col width="450">
    <tr>
      <td colspan="5" align="center"><b>CON: LP20 Console Control Register (LPCCR) Definitions</b></td>
    </tr>
    <tr align="center">
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <th colspan="2">Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>0-5</td>
      <td>-</td>
      <td>R/W</td>
      <td colspan="2" align="left">Unused.</td>
    </tr>
    <tr align="center">
      <td rowspan=24>6-10</td>
      <td rowspan=24>SPEED</td>
      <td rowspan=24>R/W</td>
      <td colspan="2" align="left">Baud Rate</td>
    </tr>
    <tr align="center">
      <td>0</td>
      <td align="left">50 Baud</td>
    </tr>
    <tr align="center">
      <td>1</td>
      <td align="left">75 Baud</td>
    </tr>
    <tr align="center">
      <td>2</td>
      <td align="left">110 Baud</td>
    </tr>
    <tr align="center">
      <td>3</td>
      <td align="left">134.5 Baud</td>
    </tr>
    <tr align="center">
      <td>4</td>
      <td align="left">150 Baud</td>
    </tr>
    <tr align="center">
      <td>5</td>
      <td align="left">300 Baud</td>
    </tr>
    <tr align="center">
      <td>6</td>
      <td align="left">600 Baud</td>
    </tr>
    <tr align="center">
      <td>7</td>
      <td align="left">1200 Baud</td>
    </tr>
    <tr align="center">
      <td>8</td>
      <td align="left">1800 Baud</td>
    </tr>
    <tr align="center">
      <td>9</td>
      <td align="left">2000 Baud</td>
    </tr>
    <tr align="center">
      <td>10</td>
      <td align="left">2400 Baud</td>
    </tr>
    <tr align="center">
      <td>11</td>
      <td align="left">3600 Baud</td>
    </tr>
    <tr align="center">
      <td>12</td>
      <td align="left">4800 Baud</td>
    </tr>
    <tr align="center">
      <td>13</td>
      <td align="left">7200 Baud</td>
    </tr>
    <tr align="center">
      <td>14</td>
      <td align="left">9600 Baud</td>
    </tr>
    <tr align="center">
      <td>15</td>
      <td align="left">19200 Baud</td>
    </tr>
    <tr align="center">
      <td>16</td>
      <td align="left">38400 Baud</td>
    </tr>
    <tr align="center">
      <td>17</td>
      <td align="left">57600 Baud</td>
    </tr>
    <tr align="center">
      <td>18</td>
      <td align="left">115200 Baud</td>
    </tr>
    <tr align="center">
      <td>19</td>
      <td align="left">230400 Baud</td>
    </tr>
    <tr align="center">
      <td>20</td>
      <td align="left">460800 Baud</td>
    </tr>
    <tr align="center">
      <td>21</td>
      <td align="left">921600 Baud</td>
    </tr>
    <tr align="center">
      <td>22-31</td>
      <td align="left">Reserved</td>
    </tr>
    <tr align="center">
      <td rowspan="5">11-12</td>
      <td rowspan="5">LENGTH</td>
      <td rowspan="5">R/W</td>
      <td colspan="2" align="left">Number of Bits</td>
    </tr>
    <tr align="center">
      <td>0</td>
      <td align="left">5 Bits</td>
    </tr>
    <tr align="center">
      <td>1</td>
      <td align="left">6 Bits</td>
    </tr>
    <tr align="center">
      <td>2</td>
      <td align="left">7 Bits</td>
    </tr>
    <tr align="center">
      <td>3</td>
      <td align="left">8 Bits</td>
    </tr>
    <tr align="center">
      <td rowspan="5">13-14</td>
      <td rowspan="5">PARITY</td>
      <td rowspan="5">R/W</td>
      <td colspan="5" align="left">Parity Type</td>
    </tr>
    <tr align="center">
      <td>0</td>
      <td align="left">No Parity</td>
    </tr>
    <tr align="center">
      <td>1</td>
      <td align="left">Odd Parity</td>
    </tr>
    <tr align="center">
      <td>2</td>
      <td align="left">Even Parity</td>
    </tr>
    <tr align="center">
      <td>3</td>
      <td align="left">Mark Parity</td>
    </tr>
    <tr align="center">
      <td rowspan=3>15</td>
      <td rowspan=3>STOPS</td>
      <td rowspan=3>R/W</td>
      <td colspan="2" align="left">Number of Stop Bits</td>
    </tr>
    <tr align="center">
      <td>0</td>
      <td align="left">1 Stop Bit</td>
    </tr>
    <tr align="center">
      <td>1</td>
      <td align="left">2 Stop Bits</td>
    </tr>
    <tr align="center">
      <td>16-28</td>
      <td>-</td>
      <td>R</td>
      <td colspan="2" align="left">Reserved</td>
    </tr>
    <tr align="center">
      <td rowspan=3>29</td>
      <td rowspan=3>SIXLPI</td>
      <td rowspan=3>R</td>
      <td colspan="2" align="left">LPI</td>
    </tr>
    <tr align="center">
      <td>0</td>
      <td align="left">8 LPI</td>
    </tr>
    <tr align="center">
      <td>1</td>
      <td align="left">6 LPI</td>
    </tr>
    <tr align="center">
      <td rowspan=3>30</td>
      <td rowspan=3>OVFU</td>
      <td rowspan=3>R/W</td>
      <td colspan="2" align="left">Vertical Formatting Unit</td>
    </tr>
    <tr align="center">
      <td>0</td>
      <td align="left">Digital Vertical Format Unit</td>
    </tr>
    <tr align="center">
      <td>1</td>
      <td align="left">Optical Vertical Format Unit/p></td>
    </tr>
    <tr align="center">
      <td rowspan=3>31</td>
      <td rowspan=3>ONLINE</td>
      <td rowspan=3>R/W</td>
      <td colspan="2" align="left">Printer State</td>
    </tr>
    <tr align="center">
      <td>0</td>
      <td align="left">Printer Of-line</td>
    </tr>
    <tr align="center">
      <td>1</td>
      <td align="left">Printer On-line</td>
    </tr>
  </tbody>
</table>

<h3>CON: Magtape Console Control Register (MTCCR)</h3>

<p>
  The Magtape Console Control Register controls the status of the
  various TU-45 tape drives.
  Normally, these controls would be present on the tape drive but
  need to be emulated in this application.
</p>

<p>
  Note: The format of this register is very similar to the RPCCR; but
  there are a few differences.
  The KS10 FPGA supports only a single TM03 Tape Control Unit (TCU), or
  formatter, which is Unit 0.
  The single TCU can support 8 slave drives.
</p>

<p>
  This register is unique to the KS10 FPGA.
</p>

<p align="center">
  <img src="images/csl/mtccr.png"><br>
  <b>CON: MT Console Control Register (MTCCR)</b>
</p>

<table border="1" align="center">
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="450">
    <tr>
      <td colspan="4" align="center"><b>CON: MT Console Control Register (MTCCR)</b></td>
    </tr>
    <tr align="center">
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>0-7</td>
      <td>-</td>
      <td>R/W</td>
      <td align="left">
        <p>Reserved</p>
        <p>Unused.</p>
      </td>
    </tr>
    <tr align="center">
      <td>8</td>
      <td>DPR[7]</td>
      <td>R/W</td>
      <td align="left">Drive 7 Present</td>
    </tr>
    <tr align="center">
      <td>9</td>
      <td>DPR[6]</td>
      <td>R/W</td>
      <td align="left">Drive 6 Present</td>
    </tr>
    <tr align="center">
      <td>10</td>
      <td>DPR[5]</td>
      <td>R/W</td>
      <td align="left">Drive 5 Present</td>
    </tr>
    <tr align="center">
      <td>11</td>
      <td>DPR[4]</td>
      <td>R/W</td>
      <td align="left">Drive 4 Present</td>
    </tr>
    <tr align="center">
      <td>12</td>
      <td>DPR[3]</td>
      <td>R/W</td>
      <td align="left">Drive 3 Present</td>
    </tr>
    <tr align="center">
      <td>13</td>
      <td>DPR[2]</td>
      <td>R/W</td>
      <td align="left">Drive 2 Present</td>
    </tr>
    <tr align="center">
      <td>14</td>
      <td>DPR[1]</td>
      <td>R/W</td>
      <td align="left">Drive 1 Present</td>
    </tr>
    <tr align="center">
      <td>15</td>
      <td>DPR[0]</td>
      <td>R/W</td>
      <td align="left">Drive 0 Present</td>
    </tr>
    <tr align="center">
      <td>16</td>
      <td>MOL[7]</td>
      <td>R/W</td>
      <td align="left">Drive 7 Media On-line</td>
    </tr>
    <tr align="center">
      <td>17</td>
      <td>MOL[6]</td>
      <td>R/W</td>
      <td align="left">Drive 6 Media On-line</td>
    </tr>
    <tr align="center">
      <td>18</td>
      <td>MOL[5]</td>
      <td>R/W</td>
      <td align="left">Drive 5 Media On-line</td>
    </tr>
    <tr align="center">
      <td>19</td>
      <td>MOL[4]</td>
      <td>R/W</td>
      <td align="left">Drive 4 Media On-line</td>
    </tr>
    <tr align="center">
      <td>20</td>
      <td>MOL[3]</td>
      <td>R/W</td>
      <td align="left">Drive 3 Media On-line</td>
    </tr>
    <tr align="center">
      <td>21</td>
      <td>MOL[2]</td>
      <td>R/W</td>
      <td align="left">Drive 2 Media On-line</td>
    </tr>
    <tr align="center">
      <td>22</td>
      <td>MOL[1]</td>
      <td>R/W</td>
      <td align="left">Drive 1 Media On-line</td>
    </tr>
    <tr align="center">
      <td>23</td>
      <td>MOL[0]</td>
      <td>R/W</td>
      <td align="left">Drive 0 Media On-line</td>
    </tr>
    <tr align="center">
      <td>24</td>
      <td>WRL[7]</td>
      <td>R/W</td>
      <td align="left">Drive 7 Write Locked</td>
    </tr>
    <tr align="center">
      <td>25</td>
      <td>WRL[6]</td>
      <td>R/W</td>
      <td align="left">Drive 6 Write Locked</td>
    </tr>
    <tr align="center">
      <td>26</td>
      <td>WRL[5]</td>
      <td>R/W</td>
      <td align="left">Drive 5 Write Locked</td>
    </tr>
    <tr align="center">
      <td>27</td>
      <td>WRL[4]</td>
      <td>R/W</td>
      <td align="left">Drive 4 Write Locked</td>
    </tr>
    <tr align="center">
      <td>28</td>
      <td>WRL[3]</td>
      <td>R/W</td>
      <td align="left">Drive 3 Write Locked</td>
    </tr>
    <tr align="center">
      <td>29</td>
      <td>WRL[2]</td>
      <td>R/W</td>
      <td align="left">Drive 2 Write Locked</td>
    </tr>
    <tr align="center">
      <td>30</td>
      <td>WRL[1]</td>
      <td>R/W</td>
      <td align="left">Drive 1 Write Locked</td>
    </tr>
    <tr align="center">
      <td>31</td>
      <td>WRL[0]</td>
      <td>R/W</td>
      <td align="left">Drive 0 Write Locked</td>
    </tr>
  </tbody>
</table>

<h3>CON: RP Console Control Register (RPCCR)</h3>

<p>
  The RP Console Control Register controls the status of the various
  RP06 disk drives.
  Real RP06 disk drives provided controls are not emulated in the FPGA
  because of the SDHC media.
</p>

<p>
  This register is unique to the KS10 FPGA.
</p>

<p align="center">
  <img src="images/csl/rpccr.png"><br>
  <b>CON: RP Console Control Register (RPCCR)</b>
</p>

<table border="1" align="center">
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="450">
    <tr>
      <td colspan="4" align="center"><b>CON: RP Console Control Register (RPCCR)</b></td>
    </tr>
    <tr align="center">
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>0-7</td>
      <td>-</td>
      <td>R/W</td>
      <td align="left">
        <p>Reserved</p>
        <p>Unused.</p>
      </td>
    </tr>
    <tr align="center">
      <td>8</td>
      <td>DPR[7]</td>
      <td>R/W</td>
      <td align="left">Drive 7 Present</td>
    </tr>
    <tr align="center">
      <td>9</td>
      <td>DPR[6]</td>
      <td>R/W</td>
      <td align="left">Drive 6 Present</td>
    </tr>
    <tr align="center">
      <td>10</td>
      <td>DPR[5]</td>
      <td>R/W</td>
      <td align="left">Drive 5 Present</td>
    </tr>
    <tr align="center">
      <td>11</td>
      <td>DPR[4]</td>
      <td>R/W</td>
      <td align="left">Drive 4 Present</td>
    </tr>
    <tr align="center">
      <td>12</td>
      <td>DPR[3]</td>
      <td>R/W</td>
      <td align="left">Drive 3 Present</td>
    </tr>
    <tr align="center">
      <td>13</td>
      <td>DPR[2]</td>
      <td>R/W</td>
      <td align="left">Drive 2 Present</td>
    </tr>
    <tr align="center">
      <td>14</td>
      <td>DPR[1]</td>
      <td>R/W</td>
      <td align="left">Drive 1 Present</td>
    </tr>
    <tr align="center">
      <td>15</td>
      <td>DPR[0]</td>
      <td>R/W</td>
      <td align="left">Drive 0 Present</td>
    </tr>
    <tr align="center">
      <td>16</td>
      <td>MOL[7]</td>
      <td>R/W</td>
      <td align="left">Drive 7 Media On-line</td>
    </tr>
    <tr align="center">
      <td>17</td>
      <td>MOL[6]</td>
      <td>R/W</td>
      <td align="left">Drive 6 Media On-line</td>
    </tr>
    <tr align="center">
      <td>18</td>
      <td>MOL[5]</td>
      <td>R/W</td>
      <td align="left">Drive 5 Media On-line</td>
    </tr>
    <tr align="center">
      <td>19</td>
      <td>MOL[4]</td>
      <td>R/W</td>
      <td align="left">Drive 4 Media On-line</td>
    </tr>
    <tr align="center">
      <td>20</td>
      <td>MOL[3]</td>
      <td>R/W</td>
      <td align="left">Drive 3 Media On-line</td>
    </tr>
    <tr align="center">
      <td>21</td>
      <td>MOL[2]</td>
      <td>R/W</td>
      <td align="left">Drive 2 Media On-line</td>
    </tr>
    <tr align="center">
      <td>22</td>
      <td>MOL[1]</td>
      <td>R/W</td>
      <td align="left">Drive 1 Media On-line</td>
    </tr>
    <tr align="center">
      <td>23</td>
      <td>MOL[0]</td>
      <td>R/W</td>
      <td align="left">Drive 0 Media On-line</td>
    </tr>
    <tr align="center">
      <td>24</td>
      <td>WRL[7]</td>
      <td>R/W</td>
      <td align="left">Drive 7 Write Locked</td>
    </tr>
    <tr align="center">
      <td>25</td>
      <td>WRL[6]</td>
      <td>R/W</td>
      <td align="left">Drive 6 Write Locked</td>
    </tr>
    <tr align="center">
      <td>26</td>
      <td>WRL[5]</td>
      <td>R/W</td>
      <td align="left">Drive 5 Write Locked</td>
    </tr>
    <tr align="center">
      <td>27</td>
      <td>WRL[4]</td>
      <td>R/W</td>
      <td align="left">Drive 4 Write Locked</td>
    </tr>
    <tr align="center">
      <td>28</td>
      <td>WRL[3]</td>
      <td>R/W</td>
      <td align="left">Drive 3 Write Locked</td>
    </tr>
    <tr align="center">
      <td>29</td>
      <td>WRL[2]</td>
      <td>R/W</td>
      <td align="left">Drive 2 Write Locked</td>
    </tr>
    <tr align="center">
      <td>30</td>
      <td>WRL[1]</td>
      <td>R/W</td>
      <td align="left">Drive 1 Write Locked</td>
    </tr>
    <tr align="center">
      <td>31</td>
      <td>WRL[0]</td>
      <td>R/W</td>
      <td align="left">Drive 0 Write Locked</td>
    </tr>
  </tbody>
</table>

<h3>CON: DUP11 Console Control Register (DUPCCR)</h3>

<p>
  The DUPCCR configures the DUP11. In the KS10 FPGA, various hardware
  features are configured by register settings were hardware on a real
  DUP11.
</p>

<p>
  This register is unique to the KS10 FPGA.
</p>

<p align="center">
  <img src="images/csl/dupccr.png"><br>
  <b>CON: DUP11 Console Control Register (DUPCCR)</b>
</p>

<table border="1" align="center">
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="450">
    <tr>
      <td colspan="4" align="center"><b>CON: DUP11 Console Control Register (DUPCCR) Definition</b></td>
    </tr>
    <tr align="center">
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>0</td>
      <td>Reserved</td>
      <td>R/W</td>
      <td align="left">
        <p>Reserved</p>
        <p>Unused bits are read/write</p>
      </td>
    </tr>
    <tr align="center">
      <td>1</td>
      <td>TXE</td>
      <td>R</td>
      <td align="left">Transmitter FIFO empty</td>
    </tr>
    <tr align="center">
      <td>2-3</td>
      <td>-</td>
      <td>R/W</td>
      <td align="left">
        <p>Reserved</p>
        <p>Unused bits are read/write.</p>
      </td>
    </tr>
    <tr align="center">
      <td>4</td>
      <td>RI</td>
      <td>R/W</td>
      <td align="left">Ring indication</td>
    </tr>
    <tr align="center">
      <td>5</td>
      <td>CTS</td>
      <td>R/W</td>
      <td align="left">Clear to Send</td>
    </tr>
    <tr align="center">
      <td>6</td>
      <td>DSR</td>
      <td>R/W</td>
      <td align="left">Data Set Ready</td>
    </tr>
    <tr align="center">
      <td>7</td>
      <td>DCD</td>
      <td>R/W</td>
      <td align="left">Data Carrier Detect</td>
    </tr>
    <tr align="center">
      <td>8-15</td>
      <td>TXFIFO</td>
      <td>R</td>
      <td align="left">Transmitter FIFO</td>
    </tr>
    <tr align="center">
      <td>16</td>
      <td>RXF</td>
      <td>R</td>
      <td align="left">Receiver FIFO Full</td>
    </tr>
    <tr align="center">
      <td>17</td>
      <td>DTR</td>
      <td>R</td>
      <td align="left">Data terminal ready</td>
    </tr>
    <tr align="center">
      <td>18</td>
      <td>RTS</td>
      <td>R</td>
      <td align="left">Request to send</td>
    </tr>
    <tr align="center">
      <td>20</td>
      <td>H325</td>
      <td>R/W</td>
      <td align="left">Install H325 Loopback Plug</td>
    </tr>
    <tr align="center">
      <td>21</td>
      <td>W3</td>
      <td>R/W</td>
      <td align="left">Install W3 Jumper Plug</td>
    </tr>
    <tr align="center">
      <td>22</td>
      <td>W5</td>
      <td>R/W</td>
      <td align="left">Install W5 Jumper Plug</td>
    </tr>
    <tr align="center">
      <td>23</td>
      <td>W6</td>
      <td>R/W</td>
      <td align="left">Install W6 Jumper Plug</td>
    </tr>
    <tr align="center">
      <td>24-31</td>
      <td>RXFIFO</td>
      <td>R/W</td>
      <td align="left">RXFIFO Interface</td>
    </tr>
  </tbody>
</table>

<h3>CON: DUP11 Line Bridge Register</h3>

<p>
  This register is unique to the KS10 FPGA.
</p>

<table border="1" align="center">
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="450">
    <tr>
      <td colspan="4" align="center"><b>CON: DUP11 Line Bridge Register</b></td>
    </tr>
    <tr align="center">
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>0-7</td>
      <td>RX/TX Data</td>
      <td>R/W</td>
      <td align="left">
        <p>RX/TX Data</p>
      </td>
    </tr>
    <tr align="center">
      <td>8</td>
      <td>ABORT</td>
      <td>R/W</td>
      <td align="left"></td>
    </tr>
    <tr align="center">
      <td>9</td>
      <td>-</td>
      <td>R/W</td>
      <td align="left">
        <p>Reserved</p>
      </td>
    </tr>
    <tr align="center">
      <td>10</td>
      <td>TXOFL/CLRTX</td>
      <td>R/W</td>
      <td align="left">Clear TX Overflow</td>
    </tr>
    <tr align="center">
      <td>11</td>
      <td>TXMT</td>
      <td>R/W</td>
      <td align="left">TX Empty</td>
    </tr>
    <tr align="center">
      <td>12</td>
      <td>RXFULL</td>
      <td>R/W</td>
      <td align="left">RX Full</td>
    </tr>
    <tr align="center">
      <td>13</td>
      <td>RXEMPTY</td>
      <td>R/W</td>
      <td align="left">RX Empty</td>
    </tr>
    <tr align="center">
      <td>16</td>
      <td>BRGEN</td>
      <td>R</td>
      <td align="left">Bridge Enabled</td>
    </tr>
    <tr align="center">
      <td>20:23</td>
      <td>LINSPD</td>
      <td>R/W</td>
      <td align="left">Line Speed</td>
    </tr>
    <tr align="center">
      <td>24-31</td>
      <td>RXFIFO</td>
      <td>R/W</td>
      <td align="left">RXFIFO Interface</td>
    </tr>
  </tbody>
</table>

<h3>CON: DUP11 Line Bridge TX Data</h3>

<p>
  This register is unique to the KS10 FPGA.
</p>

<table border="1" align="center">
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="450">
    <tr>
      <td colspan="4" align="center"><b>CON: DUP11 Line Bridge TX Data</b></td>
    </tr>
    <tr align="center">
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>7:0</td>
      <td>DATA</td>
      <td>R</td>
      <td align="left">Received Data</td>
    </tr>
    <tr align="center">
      <td>8</td>
      <td>ABRT</td>
      <td>R</td>
      <td align="left">Abort</td>
    </tr>
    <tr align="center">
      <td>9</td>
      <td>VALID</td>
      <td>R</td>
      <td align="left">Valid</td>
    </tr>
    <tr align="center">
      <td>10-31</td>
      <td>-</td>
      <td>R</td>
      <td align="left">
        <p>Reserved.</p>
      </td>
    </tr>
  </tbody>
</table>

<h3>CON: KMC11 Control Register (KMCCCR)</h3>

<p>
  This address is reserved for the KMCCCR. The KMCCCR is not implemented
  at this time.
</p>

<h3>CON: KS10 Breakpoint Address Registers (BRAR[0:3])</h3>

<p>
  The Breakpoint Facility monitors the address on the KS10 Backplane
  Bus and halts the KS10 CPU when the “Address Match” conditions are
  met.
</p>

<p>
  The Breakpoint Address Register are a set of 36-bit registers that
  sets the breakpoint address. The Breakpoint Mask Register is another
  set of 36-bit registers that controls which bits of the Breakpoint
  Address are used in the breakpoint comparison and which bits are
  ignored.
</p>

<p>
  It should be noted that the Breakpoint Register examines the KS10
  Backplane and therefore operates on Physical Addresses and not on
  Virtual Addresses.
  Also, the breakpoint facility will only breakpoint on addresses
  generated by the CPU. It will not breakpoint on DMA operations.
</p>

<p>
  In actual implmentation, there are 4 sets of breakpoint registers,
  BRAR[0:3] and BRMR[0:3]. BRAR[0] and BRMR[0] are paired together.
  Likewise, BRAR[1] and BRMR[1] are paired together, etc.
</p>

<p>
  Because the KS10 backplane implementation has both a READ bit
  and a WRITE bit associated with the address, a naive breakpoint
  implementation could not break on either reads or writes - it
  could only breakpoint on reads <em>and</em> breakpoint on writes.
  The KS10 FPGA actually implements two address comparisons for
  each breakpoint register: one address comparison for reads and
  one address comparison for writes. Therefore for this
  implementation allows breakpoint on reads <em>or</em>
  breakpoint on writes.
</p>

<p>
  It goes without saying that there are a lot of bus-cycles
  that could be detected with the breakpoint system that are
  not really useful.
</p>

<p>
  This register is unique to the KS10 FPGA.
</p>

<p>The Breakpoint Address Register is illustrated below:</p>

<p align="center">
  <img src="images/csl/dbar.png"><br>
  <b>CON: KS10 Breakpoint Address Register (BRAR[0:3])</b>
</p>

<p>
  The bit definitions of the Breakpoint Address Register
  Definition are illustrated below:
</p>

<table border="1" align="center">
  <thead>
    <col width="75">
    <col width="125">
    <col width="75">
    <col width="75">
    <col width="400">
    <tr>
      <td colspan="5" align="center"><b>CON: KS10 Breakpoint Address Register (BRAR[0:3]) Definitions</b></td>
    </tr>
    <tr align="center">
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <th colspan="2">Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td rowspan="15">0-13</td>
      <td rowspan="15">FLAGS</td>
      <td rowspan="15">R/W</td>
      <td colspan="2" align="left"><b>Flags</b></td>
    </tr>
    <tr align="center">
      <td>0</td>
      <td align="left">User Mode</td>
    </tr>
    <tr align="center">
      <td>1</td>
      <td align="left">Not used</td>
    </tr>
    <tr align="center">
      <td>2</td>
      <td align="left">Fetch Cycle</td>
    </tr>
    <tr align="center">
      <td>3</td>
      <td align="left">Read Cycle</td>
    </tr>
    <tr align="center">
      <td>4</td>
      <td align="left">Write Test Cycle</td>
    </tr>
    <tr align="center">
      <td>5</td>
      <td align="left">Write Cycle</td>
    </tr>
    <tr align="center">
      <td>6</td>
      <td align="left">Extended Cycle</td>
    </tr>
    <tr align="center">
      <td>7</td>
      <td align="left">Cache Enabled</td>
    </tr>
    <tr align="center">
      <td>8</td>
      <td align="left">Physical Address</td>
    </tr>
    <tr align="center">
      <td>9</td>
      <td align="left">PCXT</td>
    </tr>
    <tr align="center">
      <td>10</td>
      <td align="left">IO Cycle</td>
    </tr>
    <tr align="center">
      <td>11</td>
      <td align="left">IO Who Are You Cycle</td>
    </tr>
    <tr align="center">
      <td>12</td>
      <td align="left">IO Interrupt Cycle</td>
    </tr>
    <tr align="center">
      <td>13</td>
      <td align="left">IO Byte Cycle</td>
    </tr>
    <tr align="center">
      <td rowspan="16">14-35</td>
      <td rowspan="16">ADDRESS</td>
      <td rowspan="16">R/W</td>
      <td colspan="2" align="left">Address</td>
    </tr>
  </tbody>
</table>

<h3>CON: KS10 Breakpoint Mask Registers (BRMR[0:3])</h3>

<p>
  The Breakpoint Mask Register(s) (BRMR) provides a mechanism to
  include or ignore the various address and flag bits that are
  associated with the Backplane.
  When a bit is asserted in the BRMR, the associated bit in the
  Breakpoint Address Register (BRAR) will be included in the
  breakpoint comparison.
  When the bit is negated in the BRMR, the bit will be ignored
  in the breakpoint comparison.
</p>

<p>
  Note: If the READ bit in the BRMR is set, the breakpoint system
  will breakpoint only on reads.
  If the WRITE bit in the BRMR is set, the breakpoint system will
  breakpoint on only writes.  If both the READ and WRITE bits
  in the BRMR are both set, the breakpoint will trigger on
  either reads or writes.
</p>

<p>The Breakpoint Mask Register (BRMR[0:3])is illustrated below:</p>

<p align="center">
  <img src="images/csl/dbmr.png"><br>
  <b>CON: KS10 Breakpoint Mask Register (BRMR[0:3])</b>
</p>

<p>
  The bit definitions of the Breakpoint Mask Register (BRMR[0:3])
  Definition is illustrated below:
</p>

<table border="1" align="center">
  <thead>
    <col width="75">
    <col width="125">
    <col width="75">
    <col width="75">
    <col width="400">
    <tr>
      <td colspan="5" align="center"><b>CON: KL10 Breakpoint Mask Register (BRMR[0:3]) Definitions</b></td>
    </tr>
    <tr align="center">
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <th colspan="2">Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td rowspan="15">0-13</td>
      <td rowspan="15">FLAGS</td>
      <td rowspan="15">R/W</td>
      <td colspan="2" align="left"><b>Flags</b></td>
    </tr>
    <tr align="center">
      <td>0</td>
      <td align="left">User Mode</td>
    </tr>
    <tr align="center">
      <td>1</td>
      <td align="left">Not used</td>
    </tr>
    <tr align="center">
      <td>2</td>
      <td align="left">Fetch Cycle</td>
    </tr>
    <tr align="center">
      <td>3</td>
      <td align="left">Read Cycle</td>
    </tr>
    <tr align="center">
      <td>4</td>
      <td align="left">Write Test Cycle</td>
    </tr>
    <tr align="center">
      <td>5</td>
      <td align="left">Write Cycle</td>
    </tr>
    <tr align="center">
      <td>6</td>
      <td align="left">Extended Cycle</td>
    </tr>
    <tr align="center">
      <td>7</td>
      <td align="left">Cache Enabled</td>
    </tr>
    <tr align="center">
      <td>8</td>
      <td align="left">Physical Address</td>
    </tr>
    <tr align="center">
      <td>9</td>
      <td align="left">PCXT</td>
    </tr>
    <tr align="center">
      <td>10</td>
      <td align="left">IO Cycle</td>
    </tr>
    <tr align="center">
      <td>11</td>
      <td align="left">IO Who Are You Cycle</td>
    </tr>
    <tr align="center">
      <td>12</td>
      <td align="left">IO Interrupt Cycle</td>
    </tr>
    <tr align="center">
      <td>13</td>
      <td align="left">IO Byte Cycle</td>
    </tr>
    <tr align="center">
      <td rowspan="16">14-35</td>
      <td rowspan="16">ADDRESS</td>
      <td rowspan="16">R/W</td>
      <td colspan="2" align="left">Address</td>
    </tr>
  </tbody>
</table>

<h3>CON: KS10 Instruction Trace Register (ITR)</h3>

<p>
  The Instruction Trace Register allows certain CPU registers to be
  stored as program execution occurs.
  As the program executes, the Program Counter (PC) and the Instruction
  Register (IR) is stored in the Trace Buffer when an instruction is
  executed.
</p>

<p>
  The Trace Buffer is a simple stack. When the most significant word
  (bits 0-15) of the Instruction Trace Register is read, the buffer
  state is updated.
</p>

<p>The Instruction Trace Register is defined below:</p>

<p align="center">
  <img src="images/csl/itr.png"><br>
  <b>CON: KS10 Instruction Trace Register (ITR)</b>
</p>

<table border="1" align="center">
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="450">
    <tr>
      <td colspan="4" align="center"><b>CON: KS10 Instruction Trace Register (ITR) Definitions</b></td>
    </tr>
    <tr align="center">
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>0</td>
      <td>CLR</td>
      <td>W</td>
      <td align="left">
        <p>Clear
        <p>
	  Asserting CLR will reset the trace buffer. When this occurs,
          FULL is negated and EMPTY is asserted.
	</p>
        <p>Always read as zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>1</td>
      <td>FULL</td>
      <td>R</td>
      <td align="left">
        <p>Buffer Full</p>
        <p>Full is asserted when the buffer is full.</p>
        <p>Full is negated by asserting CLR.</p>
        <p>Writes ignored.</p>
      </td>
    </tr>
    <tr align="center">
      <td>2</td>
      <td>EMPTY</td>
      <td>R</td>
      <td align="left">
        <p>Buffer Empty</p>
        <p>Empty is asserted when the buffer is empty.</p>
        <p>Empty is asserted by asserting CLR.</p>
        <p>Writes ignored.</p>
      </td>
    </tr>
    <tr align="center">
      <td>3-7</td>
      <td>SIZE[4:0]</td>
      <td>R</td>
      <td align="left">
        <p>Buffer Size</p>
        <p>
	  The trace buffer size is parameterized. The buffer size is fixed
          when the FPGA is built. This field reports the actual
          log2(buffer_size) as implemented in the FPGA. In other words, if
          the trace buffer size is 4096 entries, this field reports 12.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>8-9</td>
      <td>-</td>
      <td>R</td>
      <td align="left">
        <p>Reserved</p>
        <p>Writes ignored.</p>
        <p>Always read as zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>10-27</td>
      <td>PC[18:35]</td>
      <td>R</td>
      <td align="left">
        <p>Program Counter</p>
        <p>Writes ignored.</p>
        <p>The PC register contains the captured value Program Counter.</p>
      </td>
    </tr>
    <tr align="center">
      <td>28-63</td>
      <td>IR[0:35]</td>
      <td>R</td>
      <td align="left">
        <p>Instruction Register</p>
        <p>Writes ignored.</p>
        <p>The IR register contains the captured value of the Instruction Register.</p>
      </td>
    </tr>
  </tbody>
</table>

<h3>CON: PC and IR (PCIR) Registers</h3>

<p>
  Sometimes it's nice just to know what is happening and what code
  is executing.
  Typing a ^T on the CTY when the KS10 is executing will capture the
  PCIR register and print the captured, disassembled instruction on
  the CTY.
</p>

<p>The Program Counter and Instruction Register is defined below:</p>

<p align="center">
  <img src="images/csl/pcir.png"><br>
  <b>CON: KS10 Program Counter and Instruction Register (PCIR)</b>
</p>

<table border="1" align="center">
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="450">
    <tr>
      <td colspan="4" align="center"><b>CON: KS10 Program Counter and Instruction Register (PCIR) Definitions</b></td>
    </tr>
    <tr align="center">
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>0-9</td>
      <td>-</td>
      <td>R/W</td>
      <td align="left">
        <p>Reserved</p>
        <p>Writes ignored.</p>
        <p>Always read as zero.
      </td>
    </tr>
    <tr align="center">
      <td>10-27</td>
      <td>PC[18:35]</td>
      <td>R</td>
      <td align="left">
        <p>Program Counter</p>
        <p>Writes ignored.</p>
        <p>The PC register is loaded with the last value
          of the Program Counter.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>28-63</td>
      <td>IR[0:35]</td>
      <td>R</td>
      <td align="left">
        <p>Instruction Register</p>
        <p>
	  The IR register is loaded with the last value of the
          Instruction Register.
        </p>
      </td>
    </tr>
  </tbody>
</table>

<h3>CON: MT Data Interface Register (MTDIR)</h3>

<p>This register is the interface between the Console Processor and
  the MT Tape Controller.
</p>

<table border="1" align="center">
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="350">
    <tr>
      <td colspan="5" align="center"><b>CON: MT Data Interface Register (MTDIR)</b></td>
    </tr>
    <tr align="center">
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <th colspan="2" align="left">Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>63</td>
      <td>READ</td>
      <td>R</td>
      <td colspan="2" align="left">
        <p>Tape Read Mode</p>
        <p>READ is deprecated and should be ignored.</p>
      </td>
    </tr>
    <tr align="center">
      <td>62</td>
      <td>STB</td>
      <td>R/W</td>
      <td colspan="2" align="left">
        <p>Strobe</p>
        <p>
	  During read functions, the console processor will provide
          tape data from a file to the Tape Controller by asserting
          data onto the DATA bits and then asserting STB.
          Alternately STB and DATA can be asserted simultaneously in a
          single atomic 64-bit write operation, if that can be guaranteed.
          In this case, the Tape Controller automatically negates the
          STB signal once the data has been read.
          In read mode, the console processor cannot negate the STB
          signal once asserted.
        </p>
        <p>
	  Note: Read functions include Read Forward, Read Reverse,
          Write Check Forward, and Write Check Reverse.
        </p>
        <p>
	  During write functions, the Tape Controller will provide
          data to the console processor to write to a file, by asserting
          STB and asserting data on the DATA bits. When the console
          processor has read the data it should negate the STB signal.
          DATA should be ignored if STB is negated.
          In write mode, The console processor cannot assert STB.
        </p>
        <p>Note: The only write function is Write Forward.</p>
      </td>
    </tr>
    <tr align="center">
      <td>61</td>
      <td>INIT</td>
      <td>R</td>
      <td colspan="2" align="left">
        <p>Initialize</p>
        <p>INIT is deprecated and should be ignored.</p>
      </td>
    </tr>
    <tr align="center">
      <td>60</td>
      <td>READY</td>
      <td>R/W</td>
      <td colspan="2" align="left">
        <p>Ready</p>
        <p>
	  The Tape Controller in the FPGA negates the READY bit to
          notify the console software to process a command.
          When the console software has completed the command,
          it asserts READY.
        </p>
        <p>
	  Note: the console processor can only assert the READY bit.
          It cannot negate the READY bit.
        </p>
        <p>The MTDS[DRY] bit reflects the state of this bit.</p>
        <p>The MTCS1[GO] bit reflects the negated state of this bit.</p>
      </td>
    </tr>
    <tr align="center">
      <td>59</td>
      <td>INCFC</td>
      <td>W</td>
      <td colspan="2" align="left">
        <p>Increment Frame Counter</p>
        <p>
	  The console processor should assert INCFC to notify the tape
          controller to increment the Frame Counter.
        </p>
        <p>
	  The tape controller automatically negates the INCFC bit
          when the Frame Counter has been incremented.
        </p>
        <p>Negating the INCFC bit has no effect.</p>
        <p>Always read as zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>58-56</td>
      <td>SS[2:0]</td>
      <td>R</td>
      <td colspan="2" align="left">
        <p>Slave select</p>
        <p>Writes ignored.</p>
        <p>SS reflects the contents of the MTTC[SS] register.</p>
      </td>
    </tr>
    <tr align="center">
      <td>55-53</td>
      <td>DEN[2:0]</td>
      <td>R</td>
      <td colspan="2" align="left">
        <p>Density</p>
        <p>Writes ignored.</p>
        <p>DEN reflects the contents of the MTTC[DEN] register.</p>
      </td>
    </tr>
    <tr align="center">
      <td>52-48</td>
      <td>FUN[4:0]</td>
      <td>R</td>
      <td colspan="2" align="left">
        <p>Function</p>
        <p>Writes ignored.</p>
        <p>FUN reflects the contents of the MTCS1[FUN] register.</p>
      </td>
    </tr>
    <tr align="center">
      <td>47-44</td>
      <td>FMT[3:0]</td>
      <td>R</td>
      <td colspan="2" align="left">
        <p>Format</p>
        <p>Writes ignored.</p>
        <p>FMT reflects the contents of the MTTC[FMT] register.</p>
      </td>
    </tr>
    <tr align="center">
      <td>43</td>
      <td>WCZ</td>
      <td>R</td>
      <td colspan="2" align="left">
        <p>Word Count is Zero</p>
        <p>Writes ignored.</p>
        <p>
	  WCZ is asserted when the contents of the Word Count Register
          is zero.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>42</td>
      <td>FCZ</td>
      <td>W</td>
      <td colspan="2" align="left">
        <p>Frame Count is Zero</p>
        <p>Writes ignored.</p>
        <p>FCZ is asserted when the contents of the Frame Count Register is zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>41</td>
      <td>SETBOT</td>
      <td>W</td>
      <td colspan="2" align="left">
        <p>Set Beginning-of-Tape</p>
        <p>When SETBOT is asserted, the Beginning-of-Tape indication (MTDS[BOT]) will be asserted.</p>
        <p>Negating the SETBOT bit has no effect.</p>
        <p>Always read as zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>40</td>
      <td>CLRBOT</td>
      <td>W</td>
      <td colspan="2" align="left">
        <p>Clear Beginning-of-Tape</p>
        <p>When CLRBOT is asserted, the Beginning-of-Tape indication (MTDS[BOT]) will be negated.</p>
        <p>Negating the CLRBOT bit has no effect.</p>
        <p>Always read as zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>39</td>
      <td>SETEOT</td>
      <td>W</td>
      <td colspan="2" align="left">
        <p>Set End-of-Tape</p>
        <p>When SETEOT is asserted, the End-of-Tape indication (MTDS[EOT]) will be asserted.</p>
        <p>Negating the SETEOT bit has no effect.</p>
        <p>Always read as zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>38</td>
      <td>CLREOT</td>
      <td>W</td>
      <td colspan="2" align="left">
        <p>Clear End-of-Tape</p>
        <p>When CLREOT is asserted, the End-of-Tape indication (MTDS[EOT]) will be negated.</p>
        <p>Negating the CLREOT bit has no effect.</p>
        <p>Always read as zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>37</td>
      <td>SETTM</td>
      <td>W</td>
      <td colspan="2" align="left">
        <p>Set Tape Mark</p>
        <p>When SETTM is asserted, the Tape Mark indication (MTDS[TM]) will be asserted.</p>
        <p>Negating the SETTM bit has no effect.</p>
        <p>Always read as zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>36</td>
      <td>CLRTM</td>
      <td>W</td>
      <td colspan="2" align="left">
        <p>Clear Tape Mark</p>
        <p>When CLRTM is asserted, the Tape Mark indication (MTDS[TM]) will be negated.</p>
        <p>Negating the CLRTM bit has no effect.</p>
        <p>Always read as zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>35-0</td>
      <td>DATA[0:35]</td>
      <td>R/W</td>
      <td colspan="2" align="left">
        <p>Tape Data</p>
        <p>See operation of the STB bit above for a description of how to read and write to the DATA bits.</p>
        <p>During read operations, DATA is write-only. During write operations, DATA is read-only.</p>
        <p>
	  The console processor performs all of the tape formatting
	  which involves translating bytes on the tape into 36-bit
	  PDP-10 words and vice-versa. The console processor supports
	  the same formats that the DEC TM03 supports.
	</p>
        <p>Note: There is an endian swap in this register.</p>
      </td>
    </tr>
  </tbody>
</table>

<h3>CON: MT Debug Register (MTDEBUG)</h3>

<p>
  The MT Debug Register is a register that is not present on a DEC KS10.
  It is present only to facilitate debugging the KS10 FPGA MT Tape Controller.
</p>

<p align="center">
  <img src="images/csl/mtdebug.png"><br>
  <b>CON: MT Debug Register (MTDEBUG)</b>
</p>

<p>The bit definitions of the MT Debug Register is defined below.</p>

<table border="1" align="center">
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="450">
    <tr>
      <td colspan="4" align="center"><b>CON: MT Debug Register Definitions</b></td>
    </tr>
    <tr align="center">
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>0-7</td>
      <td>STATE</td>
      <td>R</td>
      <td align="left">
        <p>Tape Controller State Machine State</p>
        <p>STATE contains the current state of the Tape Controller
          State Machine.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>8-15</td>
      <td>-</td>
      <td>R</td>
      <td align="left">Reserved</td>
    </tr>
    <tr align="center">
      <td>16-23</td>
      <td>-</td>
      <td>R</td>
      <td align="left">Reserved</td>
    </tr>
    <tr align="center">
      <td>24-31</td>
      <td>-</td>
      <td>R</td>
      <td align="left">Reserved</td>
    </tr>
    <tr align="center">
      <td>32-47</td>
      <td>WRCNT</td>
      <td>R</td>
      <td align="left">
        <p>Number of Tape Writes</p>
        <p>This is a 16-bit counter that is incremented on each write
          operation.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>48-63</td>
      <td>RDCNT</td>
      <td>R</td>
      <td align="left">
        <p>Number of Tape Reads</p>
        <p>This is a 16-bit counter that is incremented on each read
          operation.
        </p>
      </td>
    </tr>
  </tbody>
</table>

<h3>CON: RP Debug Register (RPDEBUG)</h3>

<p>
  The RP Debug Register is a register that is not present on a DEC KS10.
  It ispresent only to facilitate debugging the KS10 FPGA RP Disk Controller.
  The FPGA design makes it difficult to probe inside the RP06 controllers
  to get status.
  This register also provides Disk Drive blinking lights.
</p>

<p align="center">
  <img src="images/csl/rpdebug.png"><br>
  <b>CON: RP Debug Register (RPDEBUG)</b>
</p>

<p>The bit definitions of the RP Debug Register is defined below.</p>

<table border="1" align="center">
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="450">
    <tr>
      <td colspan="4"><p align="center"><b>CON: RP Debug Register Definitions</b></p></td>
    </tr>
    <tr align="center">
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>0-7</td>
      <td>STATE</td>
      <td>R</td>
      <td align="left">
        <p>SDHC Card State Machine State</p>
        <p>STATE contains the current state of the State Machine that
          manages the interface to the SD Card.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>8-15</td>
      <td>ERRNUM</td>
      <td>R</td>
      <td align="left">
        <p>Error Number</p>
        <p>When the State Machine detects an issue with the SD Card
          interface, the State Machine records ERRNUM which uniquely
          describes the circumstances of the failure.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>16-23</td>
      <td>ERRVAL</td>
      <td>R</td>
      <td align="left">
        <p>Error Value</p>
        <p>When the State Machine detects an unexpected or incorrect
          response from the SD Card, the State Machine records response
          of the SD Card in ERRVAL.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>24</td>
      <td>DISK0</td>
      <td>R</td>
      <td align="left">Disk 0 Activity LED</td>
    </tr>
    <tr align="center">
      <td>25</td>
      <td>DISK1</td>
      <td>R</td>
      <td align="left">Disk 1 Activity LED</td>
    </tr>
    <tr align="center">
      <td>26</td>
      <td>DISK2</td>
      <td>R</td>
      <td align="left">Disk 2 Activity LED</td>
    </tr>
    <tr align="center">
      <td>27</td>
      <td>DISK3</td>
      <td>R</td>
      <td align="left">Disk 3 Activity LED</td>
    </tr>
    <tr align="center">
      <td>28</td>
      <td>DISK4</td>
      <td>R</td>
      <td align="left">Disk 4 Activity LED</td>
    </tr>
    <tr align="center">
      <td>29</td>
      <td>DISK5</td>
      <td>R</td>
      <td align="left">Disk 5 Activity LED</td>
    </tr>
    <tr align="center">
      <td>30</td>
      <td>DISK6</td>
      <td>R</td>
      <td align="left">Disk 6 Activity LED</td>
    </tr>
    <tr align="center">
      <td>31</td>
      <td>DISK7</td>
      <td>R</td>
      <td align="left">Disk 7 Activity LED</td>
    </tr>
    <tr align="center">
      <td>32-47</td>
      <td>WRCNT</td>
      <td>R</td>
      <td align="left">
        <p>Number of Disk Writes</p>
        <p>This is a 16-bit counter that is incremented on each write
          operation.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>48-63</td>
      <td>RDCNT</td>
      <td>R</td>
      <td align="left">
        <p>Number of Disk Reads</p>
        <p>This is a 16-bit counter that is incremented on each read
          operation.
        </p>
      </td>
    </tr>
  </tbody>
</table>

<h3>CON: KS10 Firmware Version Register (FVR)</h3>

<p>
  The Firmware Version Register is used for basic diagnostics and
  to allow the console to print the firmware revision of the FPGA.
</p>

<p>
  One of the first tests that the console will perform is to attempt
  to read the contents of the Firmware Version Register from the FPGA.
  If the result is not consistent with the expected results, the
  console will print an error message and not attempt to boot the
  KS10 processor.
</p>

<p>
  This test verifies that the FPGA is programmed and that there is
  a working bus connection between the console microcontroller and
  the FPGA.
</p>

<p>The format of the Firmware Version Register is summarized below.</p>

<p align="center">
  <img src="images/csl/fvr.png"><br>
  <b>CON: KS10 Firmware Version Register (FVR)</b>
</p>

<p>The bit definitions of the Firmware Version Register is defined below.</p>

<table border="1" align="center">
  <thead>
    <col width="75">
    <col width="75">
    <col width="75">
    <col width="75">
    <col width="450">
    <tr>
      <td colspan="5" align="center"><b>CON: KS10 Firmware Version Register Definitions</b></td>
    </tr>
    <tr align="center">
      <th>Byte</th>
      <th>Value</th>
      <th>ASCII</th>
      <th>R/W</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>0</td>
      <td>0x52</td>
      <td>'R'</td>
      <td>R</td>
      <td align="left">Always 'R'</td>
    </tr>
    <tr align="center">
      <td>1</td>
      <td>0x45</td>
      <td>'E'</td>
      <td>R</td>
      <td align="left">Always 'E'</td>
    </tr>
    <tr align="center">
      <td>2</td>
      <td>0x56</td>
      <td>'V'</td>
      <td>R</td>
      <td align="left">Always 'V'</td>
    </tr>
    <tr align="center">
      <td>3</td>
      <td>*</td>
      <td>*</td>
      <td>R</td>
      <td align="left">Major Revision MS Byte</td>
    </tr>
    <tr align="center">
      <td>4</td>
      <td>*</td>
      <td>*</td>
      <td>R</td>
      <td align="left">Major Revision LS Byte</td>
    </tr>
    <tr align="center">
      <td>5</td>
      <td>0x2e</td>
      <td>'.'</td>
      <td>R</td>
      <td align="left">Always '.'</td>
    </tr>
    <tr align="center">
      <td>6</td>
      <td>*</td>
      <td>*</td>
      <td>R</td>
      <td align="left">Minor Revision MS Byte</td>
    </tr>
    <tr align="center">
      <td>7</td>
      <td>*</td>
      <td>*</td>
      <td>R</td>
      <td align="left">Minor Revision LS Byte</td>
    </tr>
    <tr align="center">
      <td colspan="5" align="left">
        <p>* Contents depend of firmware revision which is built into the
          firmware.
        </p>
        <p>When printed, the firmware version register looks something
          like "REV23.45"
        </p>
      </td>
    </tr>
  </tbody>
</table>

<h2>CON: KS10 Control Interface</h2>

<p>
  This section describes the signals that are generated by the Console
  Microcontroller that control the operation of the KS10.
</p>

<p>
  This interface operates identically to the DEC KS10.
</p>

<p>
  The <code>RUN</code> bit, the <code>CONT</code> bit, and the
  <code>EXEC</code> bit control the KS10 operation as illustrated below:
</p>

<p align="center">
  <img src="images/csl/ks10_ctrl.png"><br>
  <b>CON: KS10 Control State Diagram</b>
</p>

<p>
  When in the <code>HALT State</code>, the table below enumerates the
  types of operations that the KS10 will perform when the control bits
  are set in the various states.
</p>

<table border="1" align="center">
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="450">
    <tr>
      <td colspan="4" align="center"><b>CON: KS10 Control Interface</b></td>
    </tr>
    <tr align="center">
      <th>CONT</th>
      <th>EXEC</th>
      <th>RUN</th>
      <th>Operation</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>0</td>
      <td>X</td>
      <td>X</td>
      <td align="left">Remain in HALT State.</td>
    </tr>
    <tr align="center">
      <td>1</td>
      <td>0</td>
      <td>0</td>
      <td align="left">Execute the single instruction at current PC
        (i.e., single step).
      </td>
    </tr>
    <tr align="center">
      <td>1</td>
      <td>0</td>
      <td>1</td>
      <td align="left">Continue execution at current PC.</td>
    </tr>
    <tr align="center">
      <td>1</td>
      <td>1</td>
      <td>0</td>
      <td align="left">Execute the single instruction in the
        Console Instruction Register.
      </td>
    </tr>
    <tr align="center">
      <td>1</td>
      <td>1</td>
      <td>1</td>
      <td align="left">Begin execution with the instruction in the
        Console Instruction Register.
      </td>
    </tr>
  </tbody>
</table>

<p>The operation of these bits is also detailed in the following sections.</p>

<h3>CON: The RUN bit</h3>

<p>
  The <code>RUN</code> bit controls whether the KS10 is in the
  <code>RUN State</code> or <code>HALT State</code>.
</p>

<p>
  Setting the <code>RUN</code> bit will allow the KS10 to execute one or
  more instructions.
  The RUN bit is examined by the microcode at the end of each instruction.
</p>

<p>
  When the <code>RUN</code> bit is asserted, the KS10 will execute the
  next instruction.
</p>

<p>
  When the <code>RUN</code> bit is cleared, the KS10 will finish the
  current instruction and enter the <code>Halt State</code>.
</p>

<h3>CON: The CONT bit</h3>

<p>
  When the KS10 is in the <code>HALT State</code>, setting the
  <code>CONT</code> bit will cause the KS10 to exit the
  <code>HALT State</code> and execute at least one instruction.
  At the end of that instruction, the <code>RUN</code> bit is examined.
</p>

<p>
  If the <code>RUN</code> bit is asserted, the KS10 will continue
  to execute instructions.
</p>


<p>If the <code>RUN</code> bit is negated, the KS10 will re-enter the
  <code>HALT State</code> - essentially single-stepping the processor.
</p>

<h3>CON: The EXEC bit</h3>

<p>
  When the KS10 is in the <code>HALT State</code>, setting the
  <code>CONT</code> bit and <code>EXEC</code> bit will cause the
  KS10 to exit the <code>HALT State</code> and execute the
  instruction in the Console Instruction Register (CIR).
  At the end of that instruction, the <code>RUN</code> bit is
  examined.
</p>

<p>
  If the <code>RUN</code> bit is asserted, the KS10 will continue
  to execute instructions.
  This technique is used by the Console at startup to cause the KS10
  to begin executing the boot loader or diagnostic program at a specific
  address.
  In this case, a JRST instruction which performs a jump to the starting
  address of the boot loader is placed into the Console Instruction Register.
</p>

<p>
  If the <code>RUN</code> bit is negated, the KS10 will re-enter the
  <code>HALT State</code> - essentially executing the single instruction
  in the Console Instruction Register (CIR).
</p>

<h2>CON: KS10 Console Communications Area</h2>

<p>
  The Console Communications Area is a region of KS10 memory that is
  accessible by both the KS10 and the Console Processor.
  This memory is used to communicate between the two devices.
</p>

<p>
  Most of the information in this section is not very well documented.
  It has mostly been obtained by reading the monitor source code and
  reading the Intel 8080 "microcode".
</p>

<p>
  The formatting of these shared memory location should be identical to
  the DEC KS10.
</p>

<table border="1" align="center">
  <thead>
    <col width="100">
    <col width="200">
    <col width="450">
    <tr>
      <td colspan="3" align="center"><b>CON: KS10 Console Communications Area</b></td>
    </tr>
    <tr align="center">
      <th>Address</th>
      <th>Value</th>
      <th>Summary</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>000030</td>
      <td>000000_000000</td>
      <td align="left">
        <p><a href="Console-Interface#halt-switch">Halt Switch</a></p>
        <p>
	  The Halt Switch memory location is used by the console processor
          to shutdown or restart the monitor program.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>000031</td>
      <td>003740_000000</td>
      <td align="left">
        <p><a href="Console-Interface#keep-alive">Keep Alive</a></p>
        <p>
	  The Keep Alive memory location is used by the console processor
          to periodically check the status of the monitor program executing
          in the KS10 and take action (reboot) if necessary.
          The console processor can also interact with the monitor program
          at startup so that the reason for the reboot is captured in the
          log files.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>000032</td>
      <td></td>
      <td align="left">
        <p><a href="Console-Interface#cty-input-word">CTY Input Word</a></p>
        <p>
	  This memory location contains the CTY Input Word.
          This is used to send characters from the console processor to
          the KS10.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>000033</td>
      <td></td>
      <td align="left">
        <p><a href="Console-Interface#cty-output-word">CTY Output Word</a></p>
        <p>
	  This memory location contains the CTY Output Word.
          This is used by the KS10 to send characters to the console
          processor.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>000034</td>
      <td></td>
      <td align="left">
        <p><a href="Console-Interface#klinik-input-word">KLINIK Input Word</a>
        <p>KLINIK Input Word. KLINIK is not implemented.</p>
      </td>
    </tr>
    <tr align="center">
      <td>000035</td>
      <td></td>
      <td align="left">
        <p><a href="Console-Interface#klinik-output-word">KLINIK Output Word</a></p>
        <p>KLINIK Output Word. KLINIK is not implemented.</p></td>
    </tr>
    <tr align="center">
      <td>000036</td>
      <td align="left">
        <p>RP Disk: 1776700</p>
        <p>MT Tape: 3772440</p>
      </td>
      <td align="left">
        <p><a href="Console-Interface#rh11-address">RH11 Address</a></p>
        <p>
	  This memory location contains to address of the RH11 Massbus
          Controller for the boot device. The RH11 address includes
          the UBA number.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>000037</td>
      <td></td>
      <td align="left">
        <p><a href="Console-Interface#unit-number">Unit Number</a></p>
        <p>This memory location contains the unit number of the boot device.</p>
      </td>
    </tr>
    <tr align="center">
      <td>000040</td>
      <td>000000_002000</td>
      <td align="left">
        <p><a href="Console-Interface#magtape-parameters">Magtape Parameters</a></p>
        <p>
	  This memory location contains the magtape parameters of the
          boot device. The contents of this memory location is used to
          set the MT Tape Control Register (MTTC) if the boot device is
          a magtape.
          If the boot device is a disk drive, this parameter is ignored.
        </p>
      </td>
    </tr>
  </tbody>
</table>

<h3>CON: KS10 Halt Switch</h3>

<p>
  Writing a non-zero value to this address can either halt or restart the
  monitor.
</p>

<table border="1" align="center">
  <thead>
    <col width="100">
    <col width="150">
    <col width="500">
    <tr>
      <td colspan="3" align="center"><b>CON: KS10 Halt Switch (KS10 Memory Address 000030)</b></td>
    </tr>
    <tr align="center">
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>0-35</td>
      <td>HALT</td>
      <td align="left">
        <p>Halt Switch</p>
        <p>This register is initialized to zero at startup.<p>
	<p>
	  The console processor can request that the monitor shut itself
	  down by storing a non-zero value to this location.
	  If the value written is the base address of the RH11
	  controller (01776700, for example) the monitor will reboot
	  from the device.
        </p>
      </td>
    </tr>
  </tbody>
</table>

<h3>CON: KS10 Keep Alive Word</h3>

<p>
  The Keep Alive Word bits-fields are aligned on bytes because of the
  Intel 8080's 8-bit interface. In the KS10 FPGA, the microcontroller has a 32-bit
  interface to this 36-bit memory location. The bits are organized into bytes
  as follows:
  <ul>
    <li>Bits  0-3 are not accessed by the Intel 8080.</li>
    <li>Bits  4-11 (Byte 0) are configuration bits.</li>
    <li>Bits 12-19 (Byte 1) are also configuration bits.</li>
    <li>Bits 20-27 (Byte 2) is the keep alive byte.</li>
    <li>Bits 28-35 (Byte 3) are the "Why reload?" bits.</li>
  </ul>
</p>

<table border="1" align="center">
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="450">
    <tr>
      <td colspan="4" align="center"><b>CON: KS10 Keep Alive Word (KS10 Memory Address 000031)</b></td>
    </tr>
    <tr align="center">
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th>Byte</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>0-3</td>
      <td>-</td>
      <td>-</td>
      <td align="left">
        This part of the Keep Alive Word is not accessible by the Intel 8080
        and is not used.
      </td>
    </tr>
    <tr align="center">
      <td>4</td>
      <td>KSRLD</td>
      <td rowspan="8">
        <p>Byte 0</p>
        <p>Configuration</p>
      </td>
      <td align="left">
        <p>Reload Request</p>
        <p>
	  The KS10 asserts this bit to ask the console processor to
          reload the KS10.
        </p>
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
    <tr align="center">
      <td>5</td>
      <td>KPACT</td>
      <td align="left">
        <p>Keep Alive Active</p>
        <p>
	  The console processor will reload the KS10 if this is
          asserted and KPALIV does not change.
        </p>
        <p>
	  The KS10 increments the KPALIV field every second and the
          console processor periodically checks the KPALIV bits.
          If the console processor does not detect a change in the
          KPALIV field after 15 seconds, the console processor
          will reboot the KS10.
        </p>
        <p>When this occurs, the console processor will:
          <ul>
            <li>negate bits 28-35, and</li>
            <li>assert KEPFAL.</li>
          </ul>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>6</td>
      <td>KLACT</td>
      <td align="left">
        <p>KLINIK Active</p>
        <p>KLINIK is not implemented.</p>
      </td>
    </tr>
    <tr align="center">
      <td>7</td>
      <td>PAREN</td>
      <td align="left">
        <p>Memory Parity Error Detect Enabled</p>
        <p>
	  The console processor normally sets PAREN at startup.
          The KS10 FPGA doesn't implement parity so this has no effect.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>8</td>
      <td>CRMPAR</td>
      <td align="left">
        <p>CRAM Parity Error Detect Enabled</p>
        <p>
	  The console processor normally sets CRMPAR at startup.
          The KS10 FPGA doesn't implement parity so this has no effect.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>9</td>
      <td>DRMPAR</td>
      <td align="left">
        <p>DRAM Parity Error Detect Enabled</p>
        <p>
	  The console processor normally sets DRMPAR at startup.
          The KS10 FPGA doesn't implement parity so this has no effect.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>10</td>
      <td>CASHEN</td>
      <td align="left">
        <p>Cache Enabled</p>
        <p>The console processor normally sets CASHEN at startup.</p>
      </td>
    </tr>
    <tr align="center">
      <td>11</td>
      <td>MILSEN</td>
      <td align="left">
        <p>1 Millisecond Timer Enabled</p>
        <p>The console processor normally sets MILSEN at startup.</p>
      </td>
    </tr>
    <tr align="center">
      <td>12</td>
      <td>TRPENA</td>
      <td rowspan="3">
        <p>Byte 1</p>
        <p>Configuration</p>
      </td>
      <td align="left">
        <p>Traps Enabled</p>
        <p>The console processor normally sets TRPENA at startup.</p>
      </td>
    </tr>
    <tr align="center">
      <td>13</td>
      <td>MFGMOD</td>
      <td align="left">
        <p>Manufacturing Mode</p>
        <p>The console processor always sets this to zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>14-19</td>
      <td>-</td>
      <td align="left">
        <p>Reserved</p>
        <p>Reserved bits should be set to zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>20-27</td>
      <td>KPALIV</td>
      <td>
        <p>Byte 2</p>
        <p>Keep alive byte</p>
      </td>
      <td align="left">
        <p>Keep Alive</p>
        <p>
	  When operating properly, the KS10 increments KPALIV every second.
          See description of KPACT above for more information.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>28-32</td>
      <td>-</td>
      <td rowspan="5">
        <p>Byte 3</p>
        <p>Why reload?</p>
      </td>
      <td align="left">
        <p>Reserved</p>
        <p>Reserved bits should be set to zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>32</td>
      <td>AUTOBT</td>
      <td align="left">
        <p>Auto boot</p>
        <p>
	  AUTOBT is asserted by the console processor at startup or
          when the boot switch is activated.
          The monitor uses this bit to log why the startup is occurring.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>33</td>
      <td>PWRFAL</td>
      <td align="left">
        <p>Power Fail Restart</p>
        <p>PWRFAL is asserted by the console processor before a startup
          that was caused by a power failure.
          The monitor uses this bit to log why the startup is occurring.
        </p>
        <p>The KS10 FPGA doesn't implement power fail.</p>
        <p>It looks like the KS10 didn't support power fail either.
          The comments for the Version 5.2 Intel 8080 microcode states:
	</p>
	<p>
	  <b>
	    (5.2G) THIS CODE WAS FOR HANDLING POWER FAIL RESTART WITH BATTERY
            BACKUP. SINCE THERE IS NO BATTERY BACKUP ANY MORE, IT IS TAKEN OUT.
        </b>
	</p>
      </td>
    </tr>
    <tr align="center">
      <td>34</td>
      <td>FORREL</td>
      <td align="left">
        <p>Forced Reload</p>
        <p>
	  FORREL is asserted by the console processor before a startup
          that was caused by a reload request.
          The monitor uses this bit to log why the startup is occurring.
        </p>
        <p>The misnomer "Forced Reload" is inconsistently applied to this bit.</p>
      </td>
    </tr>
    <tr align="center">
      <td>35</td>
      <td>KEPFAL</td>
      <td align="left">
        <p>Keep alive failure</p>
        <p>
	  KEPFAL is asserted by the console processor before a startup
          that was caused by a keep-alive failure.
          The monitor uses this bit to log why the startup is occurring.
        </p>
      </td>
    </tr>
  </tbody>
</table>

<h3>CON: KS10 CTY Input Word</h3>

<p>
  The CTY input protocol uses KS10 memory location 000032 to transfer
  the CTY character plus a 1-bit flag (Valid) from the Console Processor
  to the KS10.
</p>

<p>The procedure from transferring a character from the Console Processor
  to the KS10 is as follows:
  <ol>
    <li>
      The Console Processor verifies that there is no character already
      in the buffer to the KS10 by checking the VALID bit of location 000032.
      If the VALID bit it is still set, the Console Processor should wait
      until later.
    </li>
    <li>
      The Console Processor places a character with the VALID bit set
      in memory location 0000032.
    </li>
    <li>
      The Console Processor Interrupts the KS10 by setting the
      KS10_INTR bit in the Console Control/Status Register.
    </li>
  </ol>
</p>

<p>
  The CTY Input Word should be initialized to zero by the Console Processor
  before starting the KS10.
</p>

<p>This is illustrated below:</p>

<p align="center">
  <img src="images/csl/ctyin.png"><br>
  <b>CON: KS10 CTY Input Word (KS10 Memory Address 000032)</b>
</p>

<table border="1" align="center">
  <thead>
    <col width="100">
    <col width="150">
    <col width="500">
    <tr>
      <td colspan="3" align="center"><b>CON: KS10 CTY Input Word (KS10 Memory Address 000032)</b></td>
    </tr>
    <tr align="center">
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>0-26</td>
      <td>Reserved</td>
      <td align="left">Ignored for reads and writes.</td>
    </tr>
    <tr align="center">
      <td>27</td>
      <td>VALID</td>
      <td align="left">
        <p>Asserted by Console Processor when character is available for the KS10 to read.</p>
        <p>Cleared by the KS10 after the character has been read.</p>
      </td>
    </tr>
    <tr align="center">
      <td>28-35</td>
      <td>CTY Character</td>
      <td align="left">
        <p>ASCII Character (8-bit).</p>
        <p>
	  Asserted by Console Processor when character is available for the KS10 to read.
          Cleared by the KS10 after the character has been read.
        </p>
      </td>
    </tr>
  </tbody>
</table>

<h3>CON: KS10 CTY Output Word</h3>

<p>
  The CTY output protocol uses KS10 memory location 000033 to transfer
  the CTY character plus a 1-bit flag (Valid) from the KS10 to the
  Console Processor.
</p>

<p>
  The procedure for transferring a character from the KS10 to the
  Console is as follows:
  <ol>
    <li>The KS10 places a character with the VALID bit set in memory
      location 0000032.
    </li>
    <li>The KS10 interrupts the Console Processor.</li>
    <li>The Console Processor is interrupted.</li>
    <li>
      If the VALID bit is asserted, the Console Processor extracts the
      character from location 000032 bits 28-35 and outputs the character
      on the CTY serial output port.
      If the VALID bit is negated, the interrupt function should not
      process a character from the KS10.
      Note: the interrupt may indicate that another character should be
      transferred to the KS10.
    </li>
    <li>The Console Processor zeros location 000032. This zeros the
      VALID bit.
    </li>
    <li>
      The Console Processor Interrupts the KS10 by setting the
      KS10_INTR bit in the Console Control/Status Register.
    </li>
  </ol>
</p>

<p>
  The CTY Output Word should be initialized to zero by the Console
  Processor before starting the KS10.
</p>

<p>This is illustrated below:</p>

<p align="center">
  <img src="images/csl/ctyout.png"><br>
  <b>CON: KS10 CTY Output Word (KS10 Memory Address 000033)</b>
</p>

<table border="1" align="center">
  <thead>
    <col width="100">
    <col width="150">
    <col width="500">
    <tr>
      <td colspan="3" align="center"><b>CON: KS10 CTY Output Word (KS10 Memory Address 000033)</b></td>
    </tr>
    <tr align="center">
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>0-26</td>
      <td>Reserved</td>
      <td align="left">Ignored for reads and writes.</td>
    </tr>
    <tr align="center">
      <td>27</td>
      <td>VALID</td>
      <td align="left">
        <p>
	  Asserted by KS10 when character is available for the Console
          to read.
        </p>
        <p>Cleared by the Console after the character has been read.</p>
      </td>
    </tr>
    <tr align="center">
      <td>28-35</td>
      <td>CTY Character</td>
      <td align="left">
        <p>ASCII Character (8-bit).</p>
        <p>
	  Asserted by KS10 when character is available for the Console
          to read.
        </p>
        <p>Cleared by the Console after the character has been read.</p>
      </td>
    </tr>
  </tbody>
</table>

<h3>CON: KS10 KLINIK Input Word</h3>

<p>
  The KLINIK interface in the Console is not implemented.
</p>

<table border="1" align="center">
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="450">
    <tr>
      <td colspan="4" align="center"><b>CON: KS10 KLINIK Input Word (KS10 Memory Address 000034)</b></td>
    </tr>
    <tr align="center">
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th colspan="2">Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>0-25</td>
      <td>Reserved</td>
      <td colspan="2" align="left">Ignored for reads and writes.</td>
    </tr>
    <tr align="center">
      <td rowspan="6">26-27</td>
      <td rowspan="6">KLCHR</td>
      <td colspan="2" align="left">Meaning:
    </tr>
    <td><b>KLCHR[1:0]</b></td>
    <td><b>Description</b></td>
    <tr align="center">
      <td>0</td>
      <td align="left">Nothing</td>
    </tr>
    <tr align="center">
      <td>1</td>
      <td align="left">Character Available</td>
    </tr>
    <tr align="center">
      <td>2</td>
      <td align="left">KLINIK Initialized</td>
    </tr>
    <tr align="center">
      <td>3</td>
      <td align="left">Carrier Lost</td>
    </tr>
    <tr align="center">
      <td>28-35</td>
      <td>KLIICH</td>
      <td colspan="2" align="left">ASCII KLINIK character (8-bit).</td>
    </tr>
  </tbody>
</table>

<h3>CON: KS10 KLINIK Output Word</h3>

<p>
  The KLINIK interface in the Console is not implemented.
</p>

<table border="1" align="center">
  <thead>
    <col width="100">
    <col width="100">
    <col width="550">
    <tr>
      <td colspan="3" align="center"><b>CON: KS10 KLINIK Output Word (KS10 Memory Address 000035)</b></td>
    </tr>
    <tr align="center">
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>0-25</td>
      <td>Reserved</td>
      <td align="left">Ignored for reads and writes.</td>
    </tr>
    <tr align="center">
      <td>26</td>
      <td>KLHUP</td>
      <td align="left">KLINIK hang-up request.</td>
    </tr>
    <tr align="center">
      <td>27</td>
      <td>VALID</td>
      <td align="left">KLINIK character available.</td>
    </tr>
    <tr align="center">
      <td>28-35</td>
      <td>KLIICH</td>
      <td align="left">ASCII KLINIK character (8-bit).</td>
    </tr>
  </tbody>
</table>

<h3>CON: KS10 Boot RH11 Address</h3>

<p>
  This parameter allows the RH11 address of the boot device to be selected.
</p>

<table border="1" align="center">
  <thead>
    <col width="100">
    <col width="100">
    <col width="550">
    <tr>
      <td colspan="3" align="center"><b>CON: KS10 RH11 Address Word (KS10 Memory Address 000036)</b></td>
    </tr>
    <tr align="center">
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>0-13</td>
      <td>Reserved</td>
      <td align="left">Ignored for reads and writes.</td>
    </tr>
    <tr align="center">
      <td>14-35</td>
      <td>ADDR</td>
      <td align="left">RH11 Base Address (including UBA).</td>
    </tr>
  </tbody>
</table>

<h3>CON: KS10 Boot Unit Number</h3>

<p>
  This parameter allows the MT or RP unit to be selected for boot.
</p>

<table border="1" align="center">
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="450">
    <tr align="center">
    <tr>
      <td colspan="4" align="center"><b>CON: KS10 Boot Unit Number (KS10 Memory Address 000037)</b></td>
    </tr>
    <th>Bit(s)</th>
    <th>Mnemonic</th>
    <th colspan="2">Description</th>
  </thead>
  <tbody>
    <tr align="center">
      <td>0-32</td>
      <td>Reserved</td>
      <td colspan="2" align="left">Ignored for reads and writes.</td>
    </tr>
    <tr align="center">
      <td rowspan="10">33-35</td>
      <td rowspan="10">UNIT</td>
      <td colspan="2" align="left">Unit Select</td>
    </tr>
    <tr align="center">
      <td><b>UNIT[2:0]</b></td>
      <td><b>Description</b></td>
    </tr>
    <tr align="center">
      <td>0</td>
      <td align="left">Device 0.</td>
    </tr>
    <tr align="center">
      <td>1</td>
      <td align="left">Device 1.</td>
    </tr>
    <tr align="center">
      <td>2</td>
      <td align="left">Device 2.</td>
    </tr align="left">
    <tr align="center">
      <td>3</td>
      <td align="left">Device 3.</td>
    </tr>
    <tr align="center">
      <td>4</td>
      <td align="left">Device 4.</td>
    </tr>
    <tr align="center">
      <td>5</td>
      <td align="left">Device 5.</td>
    </tr>
    <tr align="center">
      <td>6</td>
      <td align="left">Device 6.</td>
    </tr>
    <tr align="center">
      <td>7</td>
      <td align="left">Device 7.</td>
    </tr>
  </tbody>
</table>

<h3>CON: Magtape Parameters</h3>

<p>
  This 36-bit parameter gets copied (right justified) to a 16-bit
  Magtape Tape Control (MTTC) Register.
  It allows the operator to set the Tape Format, Tape Density, and Tape
  Transport (Slave Unit) before booting from the Tape device.
</p>

<table border="1" align="center">
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="450">
    <tr>
      <td colspan="4" align="center"><b>CON: KS10 Boot Magtape Parameter Word (KS10 Memory Address 000040)</b></td>
    </tr>
    <tr>
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th colspan="2">Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>0-24</td>
      <td>-</td>
      <td colspan="2" align="left">
        <p>Reserved</p>
        <p>Ignored.</p>
      </td>
    </tr>
    <tr align="center">
      <td rowspan="10">25-27</td>
      <td rowspan="10">DEN[2:0]</td>
      <td colspan="2" align="left">Density Select</td>
    </tr>
    <tr align="center">
      <td><b>DEN[2:0]</b></td>
      <td align="left"><b>Description</b></td>
    </tr>
    <tr align="center">
      <td>0</td>
      <td align="left">Format Unknown.</td>
    </tr>
    <tr align="center">
      <td>1</td>
      <td align="left">800 BPI NRZ.</td>
    </tr>
    <tr align="center">
      <td>2</td>
      <td align="left">Format Unknown.</td>
    </tr>
    <tr align="center">
      <td>3</td>
      <td align="left">800 BPI NRZ.</td>
    </tr>
    <tr align="center">
      <td>4</td>
      <td align="left">1600 BPI PE.</td>
    </tr>
    <tr align="center">
      <td>5</td>
      <td align="left">Format Unknown.</td>
    </tr>
    <tr align="center">
      <td>6</td>
      <td align="left">Format Unknown.</td>
    </tr>
    <tr align="center">
      <td>7</td>
      <td align="left">Format Unknown.</td>
    </tr>
    <tr align="center">
      <td rowspan="8">28-31</td>
      <td rowspan="8">FMT[3:0]</td>
      <td colspan="2" align="left">Format Select</td>
    </tr>
    <tr align="center">
      <td><b>FMT[3:0]<br>(decimal)</b></td>
      <td><b>Description</b></td>
    </tr>
    <tr align="center">
      <td>0</td>
      <td align="left" align="left">
        <p>PDP-10 Core Dump</p>
        <p>4x 8-bit characters plus 1x 4-bit character.</p>
      </td>
    </tr>
    <tr align="center">
      <td>1</td>
      <td align="left">
        <p>PDP-15 Core Dump</p>
        <p>3x 6-bit characters.</p>
      </td>
    </tr>
    <tr align="center">
      <td>3</td>
      <td align="left">
        <p>PDP-10 Normal</p>
        <p>4x 8-bit characters.</p>
      </td>
    </tr>
    <tr align="center">
      <td>12</td>
      <td align="left">
        <p>PDP-11 Normal</p>
        <p>2x 8-bit characters.</p>
      </td>
    </tr>
    <tr align="center">
      <td>13</td>
      <td align="left">
        <p>PDP-11 Core Dump</p>
        <p>4x 4-bit characters.</p>
      </td>
    </tr>
    <tr align="center">
      <td>14</td>
      <td align="left">
        <p>PDP-15 Normal</p>
        <p>2x 8-bit characters.</p>
      </td>
    </tr>
    <tr align="center">
      <td>32</td>
      <td>-</td>
      <td colspan="2" align="left">
        <p>Reserved</p>
        <p>Ignored.</p>
      </td>
    </tr>
    <tr align="center">
      <td>33-35</td>
      <td>SS[2:0]</td>
      <td colspan="2" align="left">
        <p>Slave Select</p>
        <p>Specifies the unit number of the tape transport.</p>
      </td>
    </tr>
  </tbody>
</table>

<h2>CON: Console Status</h2>

<p>The Console Interface is stable with no known deficiencies.</p>

<p>The diagnostic status of the KS10 Console Interface is summarized below:</p>

<pre>
                           DIAGNOSTIC                            Result
---------------------------------------------------------------- ------
DSLTA   DECSYSTEM 2020 TELETYPE TEST . . . . . . . . . . . . . . <span style="color: #00b050">Pass</span>
</pre>

