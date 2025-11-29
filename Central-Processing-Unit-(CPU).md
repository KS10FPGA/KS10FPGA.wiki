<!--
Copyright 2023 Rob Doyle
SPDX-License-Identifier: GPL-2.0
-->

<h1>CPU: The KS10 CPU</h1>

<p>
  The CPU module is a big module that glues all of the CPU subsections
  together.
  The subsections are illustrated below in the block diagram.
</p>

<p align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/cpu.png"><br>
  <b>CPU: Block Diagram</b>
</p>

<p>
  The CPU Code is located in the repository at:
  <a href="https://github.com/KS10FPGA/KS10FPGA/blob/master/fpga/ks10/cpu/cpu.v">
    https://github.com/KS10FPGA/KS10FPGA/blob/master/fpga/ks10/cpu/cpu.v
  </a>
</p>

<h2>CPU: Functional Blocks</h2>

<h3>CPU: Arithmetic Logic Unit (ALU)</h3>

<p>
  The DEC KS10 ALU implementation used ten cascaded AM2901 4-bit
  processor slices.
  Some quick study showed that this did not work well with an FPGA
  implementation.
  Most FPGAs have optimized (very fast) carry logic that is provided
  to support counters and adders.
  This carry logic is much faster than the AM2902 parallel carry
  devices that supported the AM2901 slices in the KS10.
</p>

<p>
  It turns out that the Verilog (and VHDL) synthesis tools could
  not infer that there was a single 40-bit carry chain from the
  Register Transfer Logic (RTL) description of the ten cascaded
  4-bit slices. The resulting ALU was very slow.
</p>

<p>
  A complicating architectural features of the PDP-10 ALU is the
  requirement to operate as a single 36-bit ALU or to operate as
  two independent 18-bit ALUs with no carry between the lower
  18-bits and upper 18-bits.
  In order to accomplish this, the DEC engineers inserted an
  "AND Gate" in the middle of the carry chain to implement
  this feature.
  This limits the speed of the ALU.
  A block diagram of the DEC KS10 ALU is illustrated below.
</p>

<p align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/cpu/alu_dec.png"><br>
  <b>CPU: ALU Implementation (DEC KS10)</b>
</p>

<p>
  In the FPGA implementation, maintaining the integrity of the
  carry chain is very important to the speed of the ALU.
  To that end, the KS10 FPGA ALU is implemented both ways: as a
  single 40-bit wide ALU and as two independent 20-bit ALUs.
  Gates are cheap. The two different types of operations occur in
  parallel and the correct output is selected at the module output.
  Instead of the microcode enabling the carry between the two
  halves of the ALU, the microcode selects between the 40-bit ALU
  with the carry between the two halves and the 40-bit ALU with
  no carry between the two halves. This is illustrated below.
</p>

<p align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/cpu/alu_fpga.png"><br>
  <b>CPU: ALU Implementation (KS10 FPGA)</b>
</p>

<p>
  This saves ‘cutting’ the 40-bit ALU carry chain in the middle
  and maintains the ALU speed.
</p>

<p>
  This design change actually makes the description of the KS10
  FPGA much simpler than the alternative.
  The operation of the 40-bit Q-shifter and the 40-bit F-shifter
  is much more visible than in the original DEC KS10 design.
</p>

<p>
  So why is the ALU 40-bits wide instead of 36-bits?
</p>

<p>
  Notice that the ALU is sign extended by two bits on the left,
  and zero padded by two bits on the right.
  The ALU is implemented with 4-bit wide slices.
  This implementation gave the DEC hardware access to the CRY2
  (Carry 2) signal which is available at the interface between
  the first and second ALU chip.
  If this was implemented as a 36-bit wide ALU, this signal
  would be buried inside the am2901 chip and not accessible.
  There may be other signals also.
</p>

<p>The FPGA implemented the CRY2 output completely differently.</p>

<p>
  The ALU Code is located in the repository at:
  <a href="https://github.com/KS10FPGA/KS10FPGA/blob/master/fpga/ks10/cpu/alu.v">
    https://github.com/KS10FPGA/KS10FPGA/blob/master/fpga/ks10/cpu/alu.v
  </a>
</p>

<h3>CPU: Arithmetic Processor Flags (APR)</h3>

<h3>CPU: Backplane Bus Interface (BUS)</h3>

<p>
  The CPU Backplane Interface is the interface between the CPU
  and the backplane peripherals.
  The major function of the backplane is to determine the KS10
  addressing mode.
  The KS10 understands four addressing modes. Namely:
  <ol>
    <li>Extended Address – This is a full 20-bit address</li>
    <li>Physical Address – This is a 18-bit address</li>
    <li>Paged Address – This is a 20-bit virtual address</li>
    <li>WRU Address – A "Who Are You (WRU)" cycle is part of the
      interrupt acknowledge bus cycle.
      It addresses whatever device is asserting the highest priority
      interrupt request.
    </li>
  </ol>
</p>

<p align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/cpu/extd_addr.png"><br>
  <b>CPU: Extended Addressing</b>
</p>

<p align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/cpu/phys_addr.png"><br>
  <b>CPU: Physical Addressing</b>
</p>

<p align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/cpu/paged_addr.png"><br>
  <b>CPU: Paged Addressing</b>
</p>

<p align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/cpu/wru_addr.png"><br>
  <b>CPU: WRU Addressing</b>
</p>

<p>
  The Bus Address Multiplexer is simply a 36-bit wide 4-input
  multiplexer as illustrated below.
</p>

<p>The Bus Interface Block diagram is illustrated below:</p>

<p align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/cpu/bus.png"><br>
  <b>CPU: Bus Interface Block Diagram</b>
</p>

<p>
  The Bus Interface Code is located in the repository at:
  <a href="https://github.com/KS10FPGA/KS10FPGA/blob/master/fpga/ks10/cpu/bus.v">
    https://github.com/KS10FPGA/KS10FPGA/blob/master/fpga/ks10/cpu/bus.v
  </a>
</p>

<h3>CPU: DBM Multiplexer (DBM)</h3>

<p>
  The DBM Mux is used to access the SCAD, Timer, VMA Register,
  Bus Interface, and the Number field of the microcode.
  It can perform left-half/right-half bus swap and it is also
  used to do hardware byte selection when the byte is exactly 7 bits.
</p>

<p>
  The DBM Mux is controlled by the microcode DBM Select (DBM_SEL)
  field, the byte select mux is controlled by the microcode SPECIAL
  (DBM_SPEC) field.
</p>

<p>The DBM Block diagram is illustrated below:</p>

<p align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/cpu/dbm.png"><br>
  <b>CPU: DBM Block Diagram</b>
</p>

<p>
  The DBM Code is located in the repository at:
  <a href="https://github.com/KS10FPGA/KS10FPGA/blob/master/fpga/ks10/cpu/dbm.v">
    https://github.com/KS10FPGA/KS10FPGA/blob/master/fpga/ks10/cpu/dbm.v
  </a>
</p>

<h3>CPU: DBUS Multiplexer (DBUS)</h3>

<p>
  The DBUS module is essentially a 36-bit wide 4-to-1 multiplexer.
  The DBUS multiplexer selects between the FLAGS, the ALU Output (DP),
  the DBM Multiplexer, and the RAMFILE.
  On a memory read operation, the DBUS Multiplexer also selects
  between the RAMFILE (where the ACs are stored) if an AC is being
  read and memory if an AC is not being read.
</p>

<p>
  When a memory request is made, the memory contents are supplied to
  this block via the DBM input.
  When a memory request is made to one of the AC registers, the
  forceRAMFILE bit is asserted and the contents of the RAMFILE is
  selected instead of the memory contents.
</p>

<p>
  The forceRAMFILE signal is implemented very differently than the
  DEC KS10.
  In the KS10 FPGA implementation, the forceRAMFILE signal is asserted
  when the KS10 Bus input to the DBM Multiplexer is selected (i.e.,
  during a memory read) and the VMA points to one of the ACs.
  That is VMA[18:31] is zero.
</p>

<p>The Block Diagram of the DBUS Multiplexer is illustrated below:</p>

<p align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/cpu/dbus.png"><br>
  <b>CPU: DBUS Block Diagram</b>
</p>

<p>
  The DBUS Code is located in the repository at:
  <a href="https://github.com/KS10FPGA/KS10FPGA/blob/master/fpga/ks10/cpu/dbus.v">
    https://github.com/KS10FPGA/KS10FPGA/blob/master/fpga/ks10/cpu/dbus.v
  </a>
</p>

<h3>CPU: Byte Dispatch (DISP_BYTE)</h3>

<h3>CPU: Next Instruction Dispatch (DISP_NI)</h3>

<h3>CPU: Page Fail / Interrupt Dispatch (DISP_PF)</h3>

<h3>CPU: Console Interface (INTF)</h3>

<h3>CPU: Microsequencer (USEQ)</h3>

<p>
  The microsequencer is a device that sequences through the
  microcode.
  The microsequencer has various inputs that control the execution
  sequence but the only output from the microsequencer block is the
  Control ROM (CROM) which provides the KS10 microcode.
  This microcode is used to control the various blocks of the KS10
  hardware.
</p>

<p>The DEC KS10 CPU was implemented using 2048 words of 108-bit wide
  <a href="https://en.wikipedia.org/wiki/Microcode#Horizontal_microcode">
    horizontal microcode&nbsp;
  </a>
  (as opposed to
  <a href="https://en.wikipedia.org/wiki/Microcode#Vertical_microcode">
    vertical microcode</a>).
</p>

<p>
  The microarchitecture supports 12-bit addressing of microcode
  (4096 words) but the DEC KS10 only implemented 2048 words microcode.
  The KS10 FPGA implements all 4096 words of microcode.
</p>

<p>
  The microcode begins execution at address 0000. The microsequencer
  continuously re-executes instruction at address 0000 while the
  RESET signal is asserted and will only execute the next instruction
  after the RESET signal has been negated.
  This design assumes that the RESET negation is synchronized to the
  clock and that the RESET signal is asserted for a few clock cycles
  minimum to ensure that the instruction at address 0000 has been
  executed at least once.
  It also assumes that the instruction at address 0000 can be
  re-executed without any side-effects.
</p>

<p>
  The Page Fail hardware is hard coded to vector to the Page Fail
  handler address.
  The Page Fail vector hardware is a bunch of “OR Gates” which just
  assert all of the microcode ROM address bits - therefore the Page
  Fail handler is located at 3777 (octal) for the DEC KS10 and 7777
  (octal) for the KS10 FPGA.
  In general, the hardware addressing (Reset, Page Fail, Skip, and
  Dispatch) must match the addresses in the microcode.
  Therefore the hardware cannot be modified without appropriate
  changes to the microcode
</p>

<p>
  The addressing the microsequencer is very minimalistic.
  Whereas a modern implementation might use a multiplexer to
  control the addressing, the KS10 uses simple “OR” gates.
  Therefore the SKIP, DISPATCH, and PAGE FAIL logic can only
  modify the addressing by setting bits – never clearing
  address bits.
</p>

<p>
  On a normal microcode instruction, the SKIP, DISPATCH,
  and PAGE FAIL addresses are zero.
  The Control ROM supplies the next address from the microcode
 "Jump" field.
</p>

<p>
  When a SKIP is to be performed (a primitive conditional
  branch-like instruction), the SKIP entity conditionally supplies
  an address of 0000 or 0001.
  This conditionally sets the LSB of the address. Of course
  the microcode must be designed such that the two destination
  addresses are appropriate.
</p>

<p>
  The DISPATCH is similar to a SKIP except that an N-way branch
  can be executed.
  Again, the microcode must be designed such that all of the
  possible destination addresses are correct.
  The microcode uses a 512-way branch to quickly decode
  instruction opcodes, and additional N-way branches to quickly
  decode addressing modes.
  The opcode dispatch address is provided by the Dispatch ROM (DROM).
</p>

<p>A block diagram of the Microsequencer is illustrated below.</p>

<p align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/cpu/useq.png"><br>
  <b>CPU: Microsequencer Block Diagram</b>
</p>

<p>
  The major modules that implement the Microsequencer are
  detailed in the following sections.
</p>

<p>
  The Microsequencer Code is located in the repository at:
  <a href="https://github.com/KS10FPGA/KS10FPGA/blob/master/fpga/ks10/cpu/useq/useq.v">
    https://github.com/KS10FPGA/KS10FPGA/blob/master/fpga/ks10/cpu/useq/useq.v
  </a>
</p>

<h4>CPU: Microsequencer Dispatch (DISPATCH)</h4>

<p>
  The dispatch logic allows the microcode to perform an N-way
  branch based on a set of inputs.
  Implementation wise, it is a large multiplexer that is controlled
  by the microcode that provides a 12-bit dispatch address output.
</p>

<p>
  The multiplexer is broken into two halves: the upper 8-bits
  are controlled independently from the lower 4-bits.
  This segregation into halves provides many 16-way dispatches
  and a few larger (up to 512-way) dispatches.
</p>

<p>
  The instruction opcode decode dispatch is a 512-way dispatch
  where the address is supplied by the dispatch ROM.
</p>

<p>
  The DEC KS10 dispatch logic was fairly convoluted (and very
  difficult to understand) in order to minimize logic and limit
  the size of the Dispatch ROM.
  For example, the instruction opcode decode dispatch is constrained
  to be in the address range between 1400 (octal) and 1700 (octal)
  in the microcode.
  The DEC KS10 design used a lot of hardwired logic to generate
  addresses in this address range - only the least significant bits
  were stored in the Dispatch ROM.
  In the KS10 FPGA, the entire dispatch address is stored in the
  dispatch ROM which significantly simplifies the logic description.
</p>

<p>
  The logic synthesis tool is ‘smart enough’ to determine that
  the data contents of those ROM bits is constant for all addresses,
  remove the data from the ROM, and replace the ROM contents with
  hardwired logic just like the DEC KS10 – except that the design
  intent is much more evident in the FPGA version.
</p>

<p>
  Obviously the design of dispatch logic and the design of the
  microcode must be compatible.
</p>

<p>
  The Microsequencer Dispatch Code is located in the repository at:
  <a href="https://github.com/KS10FPGA/KS10FPGA/blob/master/fpga/ks10/cpu/useq/dispatch.v">
    https://github.com/KS10FPGA/KS10FPGA/blob/master/fpga/ks10/cpu/useq/dispatch.v
  </a>
</p>

<h4>CPU: Microsequencer Skip (SKIP)</h4>

<p>
  The skip logic provides a means for the microcode to perform a
  conditional jump operation based on a boolean value.
  For the most part, the SKIP logic is a big 24:1 multiplexer that
  generates this boolean value.
</p>

<p>
  The skipADDR output is always either 0000 (octal) for "no skip"
  condition or 0001 (octal) for a "skip" condition.
  Skips always occur from even addresses to odd addresses because
  the SKIP block addressing is implemented with an "OR Gate".
  It is not a multiplex operation
</p>

<p>
  The Microseqencer Skip Code is located in the repository at:
  <a href="https://github.com/KS10FPGA/KS10FPGA/blob/master/fpga/ks10/cpu/useq/skip.v">
    https://github.com/KS10FPGA/KS10FPGA/blob/master/fpga/ks10/cpu/useq/skip.v
  </a>
</p>

<h4>CPU: Microsequencer Stack (STACK)</h4>

<p>
  This microsequencer stack provides a mechanism for the microcode to
  'call' and 'return' from microcode subroutines.
</p>

<p>
  The microsequencer stack is implemented quite a bit differently
  than the KS10 simply because the FPGA provides Dual Port RAMs.
</p>

<ul>
  <li>The addrOUT 'read' port of the Dual Port RAM provides the
    return address. This port always points to the top-of-stack
    and can always be read independently.
  </li>
  <li>The addrIN 'write' port of the Dual Port RAM is used to store
    the next 'call' address.
    This port always points to the address past the top-of-stack
    and can always be written independently.
  </li>
</ul>

<p>A block diagram of the microseqencer stack is illustrated below.</p>

<p align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/cpu/stack.png"><br>
  <b>CPU: Microseqencer Stack</b>
</p>

<p>
  When the 'call' input to the block is asserted, the 'call' address
  is stored, the stack pointer is incremented and the return address
  automatically becomes available at the new top-of-stack.
</p>

<p>
  When the 'ret' (return) input to the block is asserted,
  the stack pointer is decremented.
  The return address is always available at the addrOUT[0:11] port.
</p>

<p>
  This implementation saves all the KS10 logic to dynamically change
  RAM address depending if a 'call' or 'return' instruction is being
  processed.
  It also allows the stack to always update in a single clock cycle.
</p>

<p>
  The 'call' and 'return' operation of the microcode is quite a bit
  different than modern computers. The microsequencer stores the
  address of the 'call' instruction on the stack.
  The microcoded 'return' instruction must include a dispatch offset
  to the address in order to return to an instruction after the 'call'
  instruction.
</p>

<p>
  When a Page Fail exception occurs, the microcode vectors to the
  'Page Fail' handler - and simultaneously asserts the 'call' input.
  When the Page Fail handler code has completed execution, the
  microsequencer returns to the microcode instruction (the read
  or write operation that caused the Page Fail exception) and
  re-executes that instruction.
</p>

<p>
  The Microseqencer Stack Code is located in the repository at:
  <a href="https://github.com/KS10FPGA/KS10FPGA/blob/master/fpga/ks10/cpu/useq/stack.v">
    https://github.com/KS10FPGA/KS10FPGA/blob/master/fpga/ks10/cpu/useq/stack.v
  </a>
</p>

<h4>CPU: Microsequencer Control ROM (CROM)</h4>

<p>
  The Control ROM contains the executable microcode of the
  microsequencer.
</p>

<p>
  This module of the KS10 FPGA microsequencer is implemented
  significantly different than the DEC KS10 circuit but performs
  exactly the same function.
</p>

<p>
  The DEC KS10 implementation has several implementation issues
  which must be addressed in an FPGA design. These are:
  <ol>
    <li>The DEC KS10 microcode is stored in a RAM which must be
      loaded by the console processor at power-up.
      This is complicated and unnecessary.
      The FPGA can provide ROM for this function.
    </li>
    <li>The Control RAM is asynchronous.
      The FPGA provides synchronous memory.
    </li>
  </ol>
</p>

<p>
  In the KS10 FPGA, the Control RAM is replaced by a synchronous
  ROM which is not writeable.
  This simplifies the boot procedure.
  In the DEC KS10, the Control RAM microcode is post-processed to
  remove unused fields and rearrange the bits (I assume to optimize
  the hardware design).
  For example, the microcode listing defines a 108-bit wide microcode
  word whereas the hardware is only 96-bits wide.
  In the KS10 FPGA, the post-processing step has been elided as it
  is unnecessary.
  The Verilog synthesis tool is smart enough to identify and remove
  unused (or constant) data fields in the ROM.
  Also, the post-processing also adds parity which is not really
  necessary for the FPGA.
</p>

<p>
  The DEC KS10 microsequencer had a 12-bit address which could
  have supported 4096 words of microcode; however, only half of
  the memory was actually implemented in the production hardware.
  Unfortunately, over time, the microcode grew to be larger 2048
  words. When that occured, DEC shipped three version of the
  microcode – each matching a specific application.
  When you booted the machine, the boot disk (or tape) had the
  correct version of the microcode installed so boot process
  could load the correct microcode into Control RAM.
</p>

<p>The various types of microcode are detailed below:</p>

<table border="1" align="center">
  <thead>
    <col width="150">
    <col width="150">
    <col width="450">
    <tr>
      <td colspan="3" align="center"><b>CPU: KS10 Microcode Variations</b></td>
    </tr>
    <tr>
      <th>Filename</th>
      <th colspan="2">Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>KS10.MCR</td>
      <td colspan="2" align="left">
        <p>Diagnostic microcode.<p>
        <p>Includes TOPS10 paging and TOPS20 paging but does not include
          the UBABLT instructions.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>T10KI.MCR</td>
      <td colspan="2" align="left">
        <p>TOPS10 microcode.</p>
        <p>Includes TOPS10 paging and UBABLT instructions but does not
          include TOPS20 paging.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>T10KL.MCR</td>
      <td colspan="2" align="left">
        <p>TOPS20 microcode.</p>
        <p>
          Includes TOPS20 paging and UBABLT instructions but does not
          include TOPS10 paging.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td rowspan="11">CRAM4K.MCR</td>
      <td colspan="2" align="left">
        <p><b>*NEW*</b> KS10 FPGA Unified microcode.</p>
        <p>
          Includes TOPS10 paging, TOPS20 paging, and UBABLT
          instructions.
        </p>
        <p>
          The APRID instruction reports 470130_010001 which is
          decoded below:
        </p>
      </td>
    </tr>
    <tr align="center">
      <td><b>Option</b></td>
      <td><b>Description</b></td>
    </tr>
    <tr align="center">
      <td>INHCST=1</td>
      <td align="left">Allow inhibit of CST update if CSB = 0</td>
    </tr>
    <tr align="center">
      <td>NOCST=0</td>
      <td align="left">Include support for writing the CST></td>
    </tr>
    <tr align="center">
      <td>NONSTD=0</td>
      <td align="left">Standard microcode</td>
    </tr>
    <tr align="center">
      <td>UBABLT=1</td>
      <td align="left">Support UBABLT instructions</td>
    </tr>
    <tr align="center">
      <td>KIPAG=1</td>
      <td align="left">Support KI paging</td>
    </tr>
    <tr align="center">
      <td>KLPAG=1</td>
      <td align="left">Support KL paging</td>
    </tr>
    <tr align="center">
      <td>MCV=130</td>
      <td align="left">Microcode version</td>
    </tr>
    <tr align="center">
      <td>HO=0</td>
      <td align="left">Hardware options</td>
    </tr>
    <tr align="center">
      <td>HSN=4097</td>
      <td align="left">Hardware Serial Number</td>
    </tr>
  </tbody>
</table>

<p>
  Fortunately all three versions of microcode were derived from
  a single codebase using conditional compiles to remove microcode
  as required.
</p>

<p>
  It was desirable for the KS10 FPGA to have the microcode in ROM.
  The additional microcode memory allowed the KS10 FPGA to support
  a functional superset of all of the DEC microcode.
</p>

<p>
  Implementing the new version of microcode only required some
  minor modifications to the conditional compiles and some new
  build command files.
  A small design change was required to move the PAGE-FAIL entry
  point from 3777 (octal) to 7777 (octal) - which was a hardware
  constraint.
</p>

<p>
  When a page failure occurs, the PAGE-FAIL address is generated
  in the hardware by setting all of the microcode address bits to
  one (using 12 OR gates).
  In the DEC KS10, the MSB of the address was unused and the
  microcode was limited to 2048 words, this created a PAGE-FAIL
  entry point of 3777 (octal) in the microcode.
  Once the full microcode memory was implemented, the correct
  entry point of 7777 (octal) was exposed to the microcode.
</p>

<p>
  The contents of the Control ROM are extracted from the microcode listing
  file by a simple AWK script.
</p>

<p>
  The Control ROM Code is located in the repository at:
  <a href="https://github.com/KS10FPGA/KS10FPGA/blob/master/fpga/ks10/cpu/useq/crom.v">
    https://github.com/KS10FPGA/KS10FPGA/blob/master/fpga/ks10/cpu/useq/crom.v
  </a>
</p>

<p>
  The microcode output listing is located in the repository at:
  <a href="https://github.com/KS10FPGA/KS10FPGA/blob/master/fpga/ks10/cpu/useq/ks10.mcr">
    https://github.com/KS10FPGA/KS10FPGA/blob/master/fpga/ks10/cpu/useq/ks10.mcr
  </a>
</p>

<p>
  The microcode field definitions of the Control ROM is located in
  the repository at:
  <a href="https://github.com/KS10FPGA/KS10FPGA/blob/master/fpga/ks10/cpu/useq/crom.vh">
    https://github.com/KS10FPGA/KS10FPGA/blob/master/fpga/ks10/cpu/useq/crom.vh
  </a>
</p>

<h4>CPU: Microsequencer Dispatch ROM (DROM)</h4>

<p>
  The Dispatch ROM maps the instruction (from the Instruction Register)
  to the address of microcode in the Control ROM that decodes and
  executes that instruction.
</p>

<p>
  The DEC KS10 implementation of the Dispatch ROM is problematic for
  an FPGA implementation because the DROM in the KS10 is asynchronous
  whereas FPGA memories are synchronous.
</p>

<p>
  Fortunately the DROM is addressed by the Instruction Register (IR)
  - which is loaded synchronously.
  Therefore the KS10 FPGA absorbed a copy of the OPCODE portion of IR
  directly into Dispatch ROM addressing.
  Simply put: When we load the IR, we also simultaneously and
  synchronously lookup the contents of the Dispatch ROM.
</p>

<p>The Dispatch ROM is a 512 x 36 bit synchronous ROM.</p>

<p>
  The DEC KS10 Dispatch ROM contents (as created by the microcode
  assembler) is post-processed to remove unused microcode fields and
  rearrange the bits.
  In the KS10 FPGA implementation, the Dispatch ROM contents matches
  the format of the microcode listing and the post-processing step
  is elided.
  The Verilog synthesis tool is smart enough to remove unused
  microcode fields from the ROM.
</p>

<p>
  The Dispatch ROM contents are extracted from the microcode listing
  file by a simple AWK script.
</p>

<p>
  The Dispatch ROM Code is located in the repository at:
  <a href="https://github.com/KS10FPGA/KS10FPGA/blob/master/fpga/ks10/cpu/useq/drom.v">
    https://github.com/KS10FPGA/KS10FPGA/blob/master/fpga/ks10/cpu/useq/drom.v
  </a>
</p>

<p>
  The microcode output listing is located in the repository at:
  <a href="https://github.com/KS10FPGA/KS10FPGA/blob/master/fpga/ks10/cpu/useq/ks10.mcr">
    https://github.com/KS10FPGA/KS10FPGA/blob/master/fpga/ks10/cpu/useq/ks10.mcr
  </a>
</p>

<p>
  The microcode field definitions of the Dispatch ROM is located in the repository at:
  <a href="https://github.com/KS10FPGA/KS10FPGA/blob/master/fpga/ks10/cpu/useq/drom.vh">
    https://github.com/KS10FPGA/KS10FPGA/blob/master/fpga/ks10/cpu/useq/drom.vh
  </a>
</p>

<h3>CPU: Non-existent Device (NXD)</h3>

<h3>CPU: Non-existent Memory (NXM)</h3>

<h3>CPU: Pager (PAGER)</h3>

<p>
  The KS10 CPU proper provides an 18-bit virtual address space for
  programs. The Pager provides an address translation mechanism that
  allows the KS10 CPU to access more than 256K words of memory.
</p>

<p>
  The Pager adds two more bits of addressing which creates a
  20-bit physical address from the 18-bit virtual address.
</p>

<p>
  The Pager translates virtual addresses/page numbers to physical
  addresses/page numbers.
  There are 512 virtual pages which map to 2048 physical pages.
</p>

<p>The address translation is illustrated below:</p>

<p align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/cpu/pager_translation.png"><br>
  <b>CPU: Pager Address Translation</b>
</p>

<p>
  Physically, the pager sits between the CPU and the KS10 Backplane
  Bus on the address bus.
</p>

<p>
  The DEC KS10 Page Translation Memory (Page Tables) were implemented
  using asynchronous memory which does not translate to an FPGA very
  efficiently.
  Since the Page Translation Memory is addressed by the VMA register
  and the VMA register is loaded synchronously, the FPGA implementation
  simply absorbs the VMA register into the Page Translation Memory
  addressing.
  In other words, when the VMA register is loaded, the VMA address is
  synchronously loaded into the Page Translation Memory.
  The Page Table is interleaved with odd and even memories so that
  the memory can be swept two entries at a time.
  The Page Table addressing is rearranged from that of the DEC KS10.
  On the DEC KS10 the two memories are interleaved by the MSB of
  the address.
  On the KS10 FPGA, the two memories are interleaved by the LSB of
  the address. When the interleaving is done this way, the Xilinx
  synthesis tool can infer a dual port memory with different aspect
  ratios on the two ports as follows:
  <ul>
    <li>The Page Table is address by the write port as 256 x 30-bit
      memory. The 30-bit wide write port allows the page memory to
      be written and swept two entries at a time.
    </li>
    <li>The Page Table is address by the read port as 512 x 15-bit
      memory. The 15-bit wide read port allows for simple page
      lookups.</li>
  </ul>
</p>

<p>
  Referring to the block diagram below, the CPU writes data into
  the Page Table via the left port of dual port memory.
  The page translation data which consists of the virtual page
  number and the page flags is written to the dual port memory two
  entries at a time.
  This is consistent with the format of the User Page Tables and
  the Executive Page Tables.
  In general, the 'dp' (ALU) bus is the source of the data.
  The Page Table is also swept two entries at a time.
  This port is write-only.
</p>

<p>
  On the right port of the dual port memory, the virtual address
  is used to address the Page Translation Memory.
  The output of this memory provides the Physical Page Number that
  is used to build the Physical Address.
  This port is read-only.
</p>

<p align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/cpu/pager.png"><br>
  <b>CPU: Pager Block Diagram</b>
</p>

<p>
  The Page Flags are:
  <ul>
    <li>Page Valid - this flag indicates that the page information
      has been initialized.
    </li>
    <li>Page Writable - this flag indicates that the page can be written.</li>
    <li>Page Cacheable – this flag indicates that the page is cacheable.</li>
    <li>Page User – this flag indicates that the page has only
      user-mode access privledges.
    </li>
  </ul>
</p>

<p>
  Note: All page flags are cleared when the Page Table is swept,
  although clearing the Page Valid flag is sufficient.
</p>

<p>
  The Pager Code is located in the repository at:
  <a href="https://github.com/KS10FPGA/KS10FPGA/blob/master/fpga/ks10/cpu/pager.sv">
    https://github.com/KS10FPGA/KS10FPGA/blob/master/fpga/ks10/cpu/pager.sv
  </a>
</p>

<h3>CPU: PC Flags (PCFLAGS)</h3>

<h3>CPU: Priority Interrupt (PI)</h3>

<p>
  The KS10 Priority Interrupt Controller is responsible for controlling
  the KS10 CPU’s response to interrupt requests.
  The Priority Interrupt Controller maintains a notion of the Current
  Interrupt Priority, whether an individual interrupt is enabled and
  whether the Priority Interrupt Controller is enabled.
</p>

<p>
  When an interrupt input is asserted, the interrupt controller
  determines if the new interrupt is of a higher priority than the
  current interrupt state.
  If it is, and interrupt request to the KS10 CPU is made.
</p>

<p>
  The KS10 supports three interrupt sources which are enumerated below:
  <ol>
    <li>Arithmetic Processor (APR) Interrupts</li>
    <li>IO Bus (UBA) Interrupts</li>
    <li>Software Interrupts (Program Requests)</li>
  </ol>
</p>

<p>
  Each of the interrupt sources can provide 7 interrupt requests.
  The highest interrupt request priority is interrupt 1;
  the lowest interrupt request priority is interrupt 7.
</p>

<p>
  The Priority Interrupt Register state is stored inside the
  ALU Register 14 (octal).
  When the "specLOADPI" microcode instruction is executed,
  the Priority Interrupt Register state is loaded from the ALU
  into the Priority Interrupt hardware via the DP bus.
  Notice that the format of the Priority Interrupt Register
  is closely resembles the operand of the Executive Mode RDPI instruction.
</p>

<p>
  The format of the Priority Interrupt Register is enumerated in the
  following diagram:
</p>

<p align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/cpu/pi_reg.png"><br>
  <b>CPU: Priority Interrupt Register</b>
</p>

<p>
  The block diagram of the Priority Interrupt controller is
  illustrated below:
</p>

<p align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/cpu/pi_block.png">
  <b>CPU: Priority Interrupt Block Diagram</b>
</p>

<p>
  The Priority Interrupt code is located in the repository at:
  <a href="https://github.com/KS10FPGA/KS10FPGA/blob/master/fpga/ks10/cpu/pi.v">
    https://github.com/KS10FPGA/KS10FPGA/blob/master/fpga/ks10/cpu/pi.v
  </a>
</p>

<h3>CPU: Previous Context (PXCT)</h3>

<h3>CPU: KS10 RAM File (RAMFILE)</h3>

<p>
  The RAMFILE contains storage for CPU implementation.
  This is essentially everything that is not stored in the ALU register set.
  The microcode does not use any of the KS10 memory.
</p>

<p>
  The RAMFILE is a dedicated chunk of memory which is organized as 1Kx36.
  The RAMFILE is address as follows:
</p>

<table border="1" align="center">
  <thead>
    <col width="200">
    <col width="350">
    <tr>
      <td colspan="5" align="center"><b>CPU: KS10 RAMFILE Addressing</b></td>
    </tr>
    <tr>
      <th>Address (octal)</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>0000-0017</td>
      <td><p align="left">AC Block 0</td>
    </tr>
    <tr align="center">
      <td>0020-0037</td>
      <td><p align="left">AC Block 1</td>
    </tr>
    <tr align="center">
      <td>0040-0057</td>
      <td><p align="left">AC Block 2</td>
    </tr>
    <tr align="center">
      <td>0060-0077</td>
      <td><p align="left">AC Block 3</td>
    </tr>
    <tr align="center">
      <td>0100-0117</td>
      <td><p align="left">AC Block 4</td>
    </tr>
    <tr align="center">
      <td>0120-0137</td>
      <td><p align="left">AC Block 5</td>
    </tr>
    <tr align="center">
      <td>0140-0157</td>
      <td><p align="left">AC Block 6</td>
    </tr>
    <tr align="center">
      <td>0160-0177</td>
      <td><p align="left">AC Block 7</td>
    </tr>
    <tr align="center">
      <td>0200-0777</td>
      <td><p align="left">Workspace</td>
    </tr>
    <tr align="center">
      <td>1000-1777</td>
      <td><p align="left">Cache (Not implemented)</td>
    </tr>
  </tbody>
</table>

<p>
  Access to the RAMFILE ACs are selected using the AC field of the
  instruction as follows:
  <ol>
    <li>Access to an AC in the current context using the AC field of
      the instruction.
    </li>
    <li>Access to an AC in the current context using the XR field of
      the instruction.
    </li>
    <li>Access to an AC in the previous context using the XR field of
      the instruction.
    </li>
    <li>Access to an AC in the current context using a plain address.</li>
    <li>Access to an AC in the previous context using a plain address.</li>
    <li>Access to RAMFILE storage.</li>
    <li>Access to the cache (Cache is not implemented)</li>
  </ol>
</p>

<p>
  In the original DEC KS10 implementation, this module was controlled
  only indirectly by the microcode.
  The relevant portions of the Control ROM microcode were multiplexed
  onto the DBM bus by the DBM multiplexer and the contents of the DBM
  bus were used to control the operation of the RAMFILE.
  Presumably this was done in order to limit the interconnect between
  circuit cards.
  The KS10 FPGA is implementation different in that it is controlled
  directly by the Control ROM microcode.
  The RAMFILE control paths through the DBM multiplexer have been elided.
  This is faster and simpler than the original design.
</p>

<p>
  This RAMFILE addressing included a 74LS181 ALU in the DEC KS10
  which was used for AC register-based indexing.
  Only the adder was required and that is all that is implemented.
  This adder is controlled by one of the overloaded usages of
  the CROM Number field.
</p>

<p>
  The RAMFILE Code is located in the repository at:
  <a href="https://github.com/KS10FPGA/KS10FPGA/blob/master/fpga/ks10/cpu/ramfile.v">
    https://github.com/KS10FPGA/KS10FPGA/blob/master/fpga/ks10/cpu/ramfile.v
  </a>
</p>

<h3>CPU: Instruction Register (IR)</h3>

<p>
  This module implements the instruction register.
  Various fields of the IR can be independently tested by the hardware.
<p>

<h3>CPU: Step Count Adder (SCAD)</h3>

<p>
  The Step Count Adder (SCAD) is a small 10-bit accumulator and
  register set that is used for loop counting and for floating-point
  exponentiation.
</p>

<p>
  This block includes the Step Count Register (SC) and the
  Floating-point Exponent Register (FE).
  The SCAD accumulator can be multiplexed to either register.
</p>

<p>
  The Step Count Register (SC) is controlled by the microcode and
  used for generic loop counting.
  It is used, for example, in multi-bit shifts, multiplication, division, etc.
</p>

<p>
  The Floating-point Exponent Register (FE) is used to keep track
  of the floating-point exponent during mathematical operations.
  In floating-point operation it is common for the exponent to be
  incremented or decremented as the ALU is shifted right or left.
</p>

<p>
  The SCAD ALU can perform a load, add, subtract, bit-wise OR,
  increment, and decrement operations. A block diagram of the
  SCAD is illustrated below.
</p>

<p align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/cpu/scad.png"><br>
  <b>CPU: SCAD Block Diagram</b>
</p>

<p>
  The SCAD Code is located in the repository at:
  <a href="https://github.com/KS10FPGA/KS10FPGA/blob/master/fpga/ks10/cpu/scad.v">
    https://github.com/KS10FPGA/KS10FPGA/blob/master/fpga/ks10/cpu/scad.v
  </a>
</p>

<h3>CPU: Interval Timer (TIMER)</h3>

<p>
  The PDP-10 Interval Timer is used by the Monitor to measure
  elapsed time, run times, and time-of-day. The timer provides
  two basic units of time: a 10 microsecond clock where greater
  precision is required, and a 1 millisecond clock for normal operation.
</p>

<p>
  The KS10 implements this function by providing a 12-bit timer
  that is clocked at 4.1 MHz.
  The RDTIME instruction microcode reads the timer register
  contents and divides the result by 41 to support the 10
  microsecond timing.
  The 4.1 MHz clock is divided by 4096 in the 12-bit timer which
  overflows every 0.999024 milliseconds.
  This timer overflow generates a Timer Interrupt to the CPU.
  You might note that the timer interrupt actually occurs 0.1
  percent fast. This timing error is fixed in the microcode so
  that the time-of-date is correct.
</p>

<p>
  The Interval Timer Register is multiplexed into the CPU via
  the DBM Multiplexer.
  In the KS10 implementation (like the KS10), the Interval Timer
  Register input to the bottom half of the DBM is actually 18-bits
  wide: there are six bits of padding which are always zero,
  ten bits of timer, and the two timer LSBs which are always
  read as zero. This is illustrated below:
</p>

<p align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/cpu/timer_reg.png"><br>
  <b>CPU: Interval Timer Register</b>
</p>

<p>
  The microcode seems to read all 18-bits that are presented
  to the DBM and does not perform any masking.
  Whenever the Interval Timer Register is read, its two least
  significant bits are ignored so the register’s contents
  approximately represent a count in microseconds.
  The upper 6 bits are just unused and unnecessary.
</p>

<p>
  The time base value is a 71-bit value that is stored in the RAMFILE.
  The 12 LSBs of the time base corresponds to the Interval Timer
  Register.
  The Write Time Base instruction (WRTIM) can initialize the
  time base as a number of milliseconds but cannot alter the
  Interval Timer contents - the 12 LSBs are ignored.
</p>

<p>
  The KS10 FPGA actually does not contain a 4.1 MHz clock source
  like the DEC KS10.
  The KS10 FPGA generates the 4.1 MHz clock enable signal using
  a 32-bit Fractional-N divider operating at 50 MHz.
  The Fractional-N divider uses an accumulator instead of a divider
  to create the output signal - the accumulator maintains the
  fractional time when the count overflows.
  The accumulator keeps the average output frequency correct
  although the output will jitter by 20 nanoseconds as the output
  is still synchronous to the input clock.
  The 32-bit accumulator was chosen so that the frequency error
  caused by the Fractional-N Divider implementation is less than
  the frequency error of the oscillator device. Gates are cheap.
</p>

<p>
  As stated above, a Timer Interrupt is generated when the
  Interval Timer overflows which is approximately every millisecond.
  Once asserted, the Timer Interrupt is cleared by a microcode instruction.
</p>

<p>
  A block diagram of the TIMER module is illustrated below.
</p>

<p align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/cpu/timer_blk.png"><br>
  <b>CPU: Interval Timer Block Diagram</b>
</p>

<p>
  The TIMER Code is located in the repository at:
  <a href="https://github.com/KS10FPGA/KS10FPGA/blob/master/fpga/ks10/cpu/timer.v">
    https://github.com/KS10FPGA/KS10FPGA/blob/master/fpga/ks10/cpu/timer.v
  </a>
</p>

<h2>CPU: Performance / DSKFAA0 Benchmark Summary</h2>

<p>
  The following table is the result of executing the
  "DSKFAA0 DECSYSTEM 2020 INSTRUCTION TIMING DIAGNOSTIC"
  on the KS10 FPGA and on a DEC KS10.
</p>

<p>
  Thanks to Michael Thompson for providing benchmark timing
  for the DEC KS10.
</p>

<table>
  <thead>
    <tr>
      <th>#</th>
      <th>DEC KS10 Timing</th>
      <th>(uS )</th>
      <th>KS10 FPGA Timing</th>
      <th>(uS)</th>
      <th>Speedup</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center">1</td>
      <td align="left">BASIC CLOCK CYCLE IS 151 NSEC.</td>
      <td align="right">0.151</td>
      <td align="left">BASIC CLOCK CYCLE IS 32 NSEC.</td>
      <td align="right">0.032</td>
      <td align="right">4.72</td>
    </tr>
    <tr>
      <td align="center">2</td>
      <td align="left">INDEXING TAKES 303 NSEC.</td>
      <td align="right">0.303</td>
      <td align="left">INDEXING TAKES 80 NSEC.</td>
      <td align="right">0.080</td>
      <td align="right">3.79</td>
    </tr>
    <tr>
      <td align="center">3</td>
      <td align="left">INDIRECT TAKES 910 NSEC.</td>
      <td align="right">0.910</td>
      <td align="left">INDIRECT TAKES 240 NSEC.</td>
      <td align="right">0.240</td>
      <td align="right">3.79</td>
    </tr>
    <tr>
      <td align="center">4</td>
      <td align="left">INDEXING AND INDIRECT TAKES 910 NSEC.</td>
      <td align="right">0.910</td>
      <td align="left">INDEXING AND INDIRECT TAKES 240 NSEC.</td>
      <td align="right">0.240</td>
      <td align="right">3.79</td>
    </tr>
    <tr>
      <td align="center">5</td>
      <td align="left">MOVEI TAKES 1.22 USEC.</td>
      <td align="right">1.220</td>
      <td align="left">MOVEI TAKES 402 NSEC.</td>
      <td align="right">0.402</td>
      <td align="right">3.03</td>
    </tr>
    <tr>
      <td align="center">6</td>
      <td align="left">MOVSI TAKES 1.52 USEC.</td>
      <td align="right">1.520</td>
      <td align="left">MOVSI TAKES 482 NSEC.</td>
      <td align="right">0.482</td>
      <td align="right">3.15</td>
    </tr>
    <tr>
      <td align="center">7</td>
      <td align="left">MOVE FROM AC TAKES 1.52 USEC.</td>
      <td align="right">1.520</td>
      <td align="left">MOVE FROM AC TAKES 482 NSEC.</td>
      <td align="right">0.482</td>
      <td align="right">3.15</td>
    </tr>
    <tr>
      <td align="center">8</td>
      <td align="left">MOVE FROM MEMORY TAKES 1.52 USEC.</td>
      <td align="right">1.520</td>
      <td align="left">MOVE FROM MEMORY TAKES 482 NSEC.</td>
      <td align="right">0.562</td>
      <td align="right">2.70</td>
    </tr>
    <tr>
      <td align="center">9</td>
      <td align="left">MOVE TO MEMORY TAKES 2.28 USEC.</td>
      <td align="right">2.280</td>
      <td align="left">MOVE TO MEMORY TAKES 562 NSEC.</td>
      <td align="right">0.562</td>
      <td align="right">4.06</td>
    </tr>
    <tr>
      <td align="center">10</td>
      <td align="left">HRR FROM MEMORY TAKES 1.82 USEC.</td>
      <td align="right">1.820</td>
      <td align="left">HRR FROM MEMORY TAKES 562 NSEC.</td>
      <td align="right">0.562</td>
      <td align="right">3.24</td>
    </tr>
    <tr>
      <td align="center">11</td>
      <td align="left">HRRZ FROM MEMORY TAKES 1.82 USEC.</td>
      <td align="right">1.820</td>
      <td align="left">HRRZ FROM MEMORY TAKES 562 NSEC.</td>
      <td align="right">0.562</td>
      <td align="right">3.24</td>
    </tr>
    <tr>
      <td align="center">12</td>
      <td align="left">HLRZ FROM MEMORY TAKES 2.13 USEC.</td>
      <td align="right">2.130</td>
      <td align="left">HLRZ FROM MEMORY TAKES 642 NSEC.</td>
      <td align="right">0.642</td>
      <td align="right">3.32</td>
    </tr>
    <tr>
      <td align="center">13</td>
      <td align="left">SETZ TAKES 1.52 USEC.</td>
      <td align="right">1.520</td>
      <td align="left">SETZ TAKES 482 NSEC.</td>
      <td align="right">0.482</td>
      <td align="right">3.15</td>
    </tr>
    <tr>
      <td align="center">14</td>
      <td align="left">SETZM TAKES 1.97 USEC.</td>
      <td align="right">1.970</td>
      <td align="left">SETZM TAKES 482 NSEC.</td>
      <td align="right">0.482</td>
      <td align="right">4.09</td>
    </tr>
    <tr>
      <td align="center">15</td>
      <td align="left">SETZB TAKES 2.28 USEC.</td>
      <td align="right">2.280</td>
      <td align="left">SETZB TAKES 562 NSEC.</td>
      <td align="right">0.562</td>
      <td align="right">4.06</td>
    </tr>
    <tr>
      <td align="center">16</td>
      <td align="left">SETO TAKES 1.52 USEC.</td>
      <td align="right">1.520</td>
      <td align="left">SETO TAKES 482 NSEC.</td>
      <td align="right">0.482</td>
      <td align="right">3.15</td>
    </tr>
    <tr>
      <td align="center">17</td>
      <td align="left">SETOM TAKES 1.97 USEC.</td>
      <td align="right">1.970</td>
      <td align="left">SETOM TAKES 482 NSEC.</td>
      <td align="right">0.482</td>
      <td align="right">4.09</td>
    </tr>
    <tr>
      <td align="center">18</td>
      <td align="left">SETOB TAKES 2.28 USEC.</td>
      <td align="right">2.280</td>
      <td align="left">SETOB TAKES 562 NSEC.</td>
      <td align="right">0.562</td>
      <td align="right">4.06</td>
    </tr>
    <tr>
      <td align="center">19</td>
      <td align="left">JRST TAKES 914 NSEC.</td>
      <td align="right">0.914</td>
      <td align="left">JRST TAKES 241 NSEC.</td>
      <td align="right">0.241</td>
      <td align="right">3.79</td>
    </tr>
    <tr>
      <td align="center">20</td>
      <td align="left">JRSTF @MEM TAKES 4.25 USEC.</td>
      <td align="right">4.250</td>
      <td align="left">JRSTF @MEM TAKES 1.13 USEC.</td>
      <td align="right">1.130</td>
      <td align="right">3.76</td>
    </tr>
    <tr>
      <td align="center">21</td>
      <td align="left">JUMPA TAKES 1.22 USEC.</td>
      <td align="right">1.220</td>
      <td align="left">JUMPA TAKES 322 NSEC.</td>
      <td align="right">0.322</td>
      <td align="right">3.79</td>
    </tr>
    <tr>
      <td align="center">22</td>
      <td align="left">JUMP THAT DOESN'T TAKES 1.97 USEC.</td>
      <td align="right">1.970</td>
      <td align="left">JUMP THAT DOESN'T TAKES 482 NSEC.</td>
      <td align="right">0.482</td>
      <td align="right">4.09</td>
    </tr>
    <tr>
      <td align="center">23</td>
      <td align="left">JUMP THAT DOES TAKES 1.97 USEC.</td>
      <td align="right">1.970</td>
      <td align="left">JUMP THAT DOES TAKES 482 NSEC.</td>
      <td align="right">0.482</td>
      <td align="right">4.09</td>
    </tr>
    <tr>
      <td align="center">24</td>
      <td align="left">JSR TAKES 2.74 USEC.</td>
      <td align="right">2.740</td>
      <td align="left">JSR TAKES 644 NSEC.</td>
      <td align="right">0.644</td>
      <td align="right">4.25</td>
    </tr>
    <tr>
      <td align="center">25</td>
      <td align="left">JSP TAKES 1.82 USEC.</td>
      <td align="right">1.820</td>
      <td align="left">JSP TAKES 482 NSEC.</td>
      <td align="right">0.482</td>
      <td align="right">3.78</td>
    </tr>
    <tr>
      <td align="center">26</td>
      <td align="left">AOBJN TAKES 1.97 USEC.</td>
      <td align="right">1.970</td>
      <td align="left">AOBJN TAKES 482 NSEC.</td>
      <td align="right">0.482</td>
      <td align="right">4.09</td>
    </tr>
    <tr>
      <td align="center">27</td>
      <td align="left">SOJ TAKES 1.82 USEC.</td>
      <td align="right">1.820</td>
      <td align="left">SOJ TAKES 482 NSEC.</td>
      <td align="right">0.482</td>
      <td align="right">3.78</td>
    </tr>
    <tr>
      <td align="center">28</td>
      <td align="left">SOS TAKES 3.34 USEC.</td>
      <td align="right">3.340</td>
      <td align="left">SOS TAKES 803 NSEC.</td>
      <td align="right">0.803</td>
      <td align="right">4.16</td>
    </tr>
    <tr>
      <td align="center">29</td>
      <td align="left">AOJ TAKES 1.82 USEC.</td>
      <td align="right">1.820</td>
      <td align="left">AOJ TAKES 482 NSEC.</td>
      <td align="right">0.482</td>
      <td align="right">3.78</td>
    </tr>
    <tr>
      <td align="center">30</td>
      <td align="left">AOS TAKES 3.34 USEC.</td>
      <td align="right">3.340</td>
      <td align="left">AOS TAKES 803 NSEC.</td>
      <td align="right">0.803</td>
      <td align="right">4.16</td>
    </tr>
    <tr>
      <td align="center">31</td>
      <td align="left">JFFO (1B0) TAKES 3.95 USEC.</td>
      <td align="right">3.950</td>
      <td align="left">JFFO (1B0) TAKES 1.04 USEC.</td>
      <td align="right">1.040</td>
      <td align="right">3.80</td>
    </tr>
    <tr>
      <td align="center">32</td>
      <td align="left">JFFO (1B35) TAKES 14.55 USEC.</td>
      <td align="right">14.550</td>
      <td align="left">JFFO (1B35) TAKES 3.85 USEC.</td>
      <td align="right">3.850</td>
      <td align="right">3.78</td>
    </tr>
    <tr>
      <td align="center">33</td>
      <td align="left">PUSH TAKES 2.73 USEC.</td>
      <td align="right">2.730</td>
      <td align="left">PUSH TAKES 643 NSEC.</td>
      <td align="right">0.643</td>
      <td align="right">4.25</td>
    </tr>
    <tr>
      <td align="center">34</td>
      <td align="left">POP TAKES 3.79 USEC.</td>
      <td align="right">3.790</td>
      <td align="left">POP TAKES 883 NSEC.</td>
      <td align="right">0.883</td>
      <td align="right">4.29</td>
    </tr>
    <tr>
      <td align="center">35</td>
      <td align="left">MUUO TAKES 15.34 USEC.</td>
      <td align="right">15.340</td>
      <td align="left">MUUO TAKES 3.05 USEC.</td>
      <td align="right">3.050</td>
      <td align="right">5.03</td>
    </tr>
    <tr>
      <td align="center">36</td>
      <td align="left">LUUO TAKES 4.07 USEC.</td>
      <td align="right">4.070</td>
      <td align="left">LUUO TAKES 722 NSEC.</td>
      <td align="right">0.722</td>
      <td align="right">5.64</td>
    </tr>
    <tr>
      <td align="center">37</td>
      <td align="left">PUSHJ TAKES 2.73 USEC.</td>
      <td align="right">2.730</td>
      <td align="left">PUSHJ TAKES 723 NSEC.</td>
      <td align="right">0.723</td>
      <td align="right">3.78</td>
    </tr>
    <tr>
      <td align="center">38</td>
      <td align="left">ADD IMMEDIATE TAKES 1.67 USEC.</td>
      <td align="right">1.670</td>
      <td align="left">ADD IMMEDIATE TAKES 482 NSEC.</td>
      <td align="right">0.482</td>
      <td align="right">3.46</td>
    </tr>
    <tr>
      <td align="center">39</td>
      <td align="left">ADD FROM MEMORY TAKES 1.97 USEC.</td>
      <td align="right">1.970</td>
      <td align="left">ADD FROM MEMORY TAKES 562 NSEC.</td>
      <td align="right">0.562</td>
      <td align="right">3.51</td>
    </tr>
    <tr>
      <td align="center">40</td>
      <td align="left">ADD TO MEMORY TAKES 4.15 USEC.</td>
      <td align="right">4.150</td>
      <td align="left">ADD TO MEMORY TAKES 903 NSEC.</td>
      <td align="right">0.903</td>
      <td align="right">4.60</td>
    </tr>
    <tr>
      <td align="center">41</td>
      <td align="left">MUL (9 ADD/SUB|18 SHIFTS) TAKES 15.76 USEC.</td>
      <td align="right">15.760</td>
      <td align="left">MUL (9 ADD/SUB|18 SHIFTS) TAKES 4.10 USEC.</td>
      <td align="right">4.100</td>
      <td align="right">3.84</td>
    </tr>
    <tr>
      <td align="center">42</td>
      <td align="left">IMULI TAKES 14.70 USEC.</td>
      <td align="right">14.700</td>
      <td align="left">IMULI TAKES 3.93 USEC.</td>
      <td align="right">3.930</td>
      <td align="right">3.74</td>
    </tr>
    <tr>
      <td align="center">43</td>
      <td align="left">DIV TAKES 22.81 USEC.</td>
      <td align="right">22.810</td>
      <td align="left">DIV TAKES 4.02 USEC.</td>
      <td align="right">4.020</td>
      <td align="right">5.67</td>
    </tr>
    <tr>
      <td align="center">44</td>
      <td align="left">IDIVI TAKES 19.40 USEC.</td>
      <td align="right">19.400</td>
      <td align="left">IDIVI TAKES 4.10 USEC.</td>
      <td align="right">4.100</td>
      <td align="right">4.73</td>
    </tr>
    <tr>
      <td align="center">45</td>
      <td align="left">FIX A FLOATING POINT ONE TAKES 13.04 USEC.</td>
      <td align="right">13.040</td>
      <td align="left">FIX A FLOATING POINT ONE TAKES 3.37 USEC.</td>
      <td align="right">3.370</td>
      <td align="right">3.87</td>
    </tr>
    <tr>
      <td align="center">46</td>
      <td align="left">FLTR AN INTERGER ONE TAKES 17.74 USEC.</td>
      <td align="right">17.740</td>
      <td align="left">FLTR AN INTERGER ONE TAKES 3.45 USEC.</td>
      <td align="right">3.450</td>
      <td align="right">5.14</td>
    </tr>
    <tr>
      <td align="center">47</td>
      <td align="left">FAD (1 RIGHT SHIFT) TAKES 6.83 USEC.</td>
      <td align="right">6.830</td>
      <td align="left">FAD (1 RIGHT SHIFT) TAKES 1.68 USEC.</td>
      <td align="right">1.680</td>
      <td align="right">4.07</td>
    </tr>
    <tr>
      <td align="center">48</td>
      <td align="left">FAD (8 SHIFT RIGHT|3 LEFT) TAKES 11.07 USEC.</td>
      <td align="right">11.070</td>
      <td align="left">FAD (8 SHIFT RIGHT|3 LEFT) TAKES 2.65 USEC.</td>
      <td align="right">2.650</td>
      <td align="right">4.18</td>
    </tr>
    <tr>
      <td align="center">49</td>
      <td align="left">FMP (7 ADD/SUB|14 SHIFTS) TAKES 18.34 USEC.</td>
      <td align="right">18.340</td>
      <td align="left">FMP (7 ADD/SUB|14 SHIFTS) TAKES 4.02 USEC.</td>
      <td align="right">4.020</td>
      <td align="right">4.56</td>
    </tr>
    <tr>
      <td align="center">50</td>
      <td align="left">FDV TAKES 22.74 USEC.</td>
      <td align="right">22.740</td>
      <td align="left">FDV TAKES 4.02 USEC.</td>
      <td align="right">4.020</td>
      <td align="right">5.66</td>
    </tr>
    <tr>
      <td align="center">51</td>
      <td align="left">DMOVE FROM MEMORY TAKES 2.73 USEC.</td>
      <td align="right">2.730</td>
      <td align="left">DMOVE FROM MEMORY TAKES 722 NSEC.</td>
      <td align="right">0.722</td>
      <td align="right">3.78</td>
    </tr>
    <tr>
      <td align="center">52</td>
      <td align="left">DMOVEM TO MEMORY TAKES 3.50 USEC.</td>
      <td align="right">3.500</td>
      <td align="left">DMOVEM TO MEMORY TAKES 803 NSEC.</td>
      <td align="right">0.803</td>
      <td align="right">4.36</td>
    </tr>
    <tr>
      <td align="center">53</td>
      <td align="left">DFAD (1 RIGHT SHIFT) TAKES 12.73 USEC.</td>
      <td align="right">12.730</td>
      <td align="left">DFAD (1 RIGHT SHIFT) TAKES 3.21 USEC.</td>
      <td align="right">3.210</td>
      <td align="right">3.97</td>
    </tr>
    <tr>
      <td align="center">54</td>
      <td align="left">DFAD (8 SHIFT RIGHT|1 LEFT) TAKES 14.86 USEC.</td>
      <td align="right">14.860</td>
      <td align="left">DFAD (8 SHIFT RIGHT|1 LEFT) TAKES 3.76 USEC.</td>
      <td align="right">3.760</td>
      <td align="right">3.95</td>
    </tr>
    <tr>
      <td align="center">55</td>
      <td align="left">DFMP (7 ADD/SUB|32 SHIFTS) TAKES 63.35 USEC.</td>
      <td align="right">65.350</td>
      <td align="left">DFMP (7 ADD/SUB|32 SHIFTS) TAKES 3.78 USEC.</td>
      <td align="right">3.780</td>
      <td align="right">17.29</td>
    </tr>
    <tr>
      <td align="center">56</td>
      <td align="left">DFDV TAKES 52.74 USEC.</td>
      <td align="right">52.740</td>
      <td align="left">DFDV TAKES 3.78 USEC.</td>
      <td align="right">3.780</td>
      <td align="right">13.95</td>
    </tr>
    <tr>
      <td align="center">57</td>
      <td align="left">CONO PI TAKES 7.28 USEC.</td>
      <td align="right">7.280</td>
      <td align="left">CONO PI TAKES 1.61 USEC.</td>
      <td align="right">1.610</td>
      <td align="right">4.52</td>
    </tr>
    <tr>
      <td align="center">58</td>
      <td align="left">CONI PI TAKES 2.88 USEC.</td>
      <td align="right">2.880</td>
      <td align="left">CONI PI TAKES 723 NSEC.</td>
      <td align="right">0.723</td>
      <td align="right">3.98</td>
    </tr>
    <tr>
      <td align="center">59</td>
      <td align="left">CONO PAG TAKES 109.13 USEC.</td>
      <td align="right">109.130</td>
      <td align="left">CONO PAG TAKES 27.45 USEC.</td>
      <td align="right">27.450</td>
      <td align="right">3.98</td>
    </tr>
    <tr>
      <td align="center">60</td>
      <td align="left">DATAO PAG LOAD UBR TAKES 109.94 USEC.</td>
      <td align="right">109.940</td>
      <td align="left">DATAO PAG LOAD UBR TAKES 27.45 USEC.</td>
      <td align="right">27.450</td>
      <td align="right">4.01</td>
    </tr>
    <tr>
      <td align="center">61</td>
      <td align="left">DATAO PAG LOAD AC BLK TAKES 3.65 USEC.</td>
      <td align="right">3.650</td>
      <td align="left">DATAO PAG LOAD AC BLK TAKES 963 NSEC.</td>
      <td align="right">0.963</td>
      <td align="right">3.79</td>
    </tr>
    <tr>
      <td align="center">62</td>
      <td align="left">WRIO TAKES 14.25 USEC.</td>
      <td align="right">14.250</td>
      <td align="left">WRIO TAKES 2.45 USEC.</td>
      <td align="right">2.450</td>
      <td align="right">5.82</td>
    </tr>
    <tr>
      <td align="center">63</td>
      <td align="left">RDIO TAKES 15.46 USEC.</td>
      <td align="right">15.460</td>
      <td align="left">RDIO TAKES 2.78 USEC.</td>
      <td align="right">2.780</td>
      <td align="right">5.56</td>
    </tr>
    <tr>
      <td align="center">64</td>
      <td align="left">LOGICAL SHIFT (35 PLACES LEFT) TAKES 7.43 USEC.</td>
      <td align="right">7.430</td>
      <td align="left">LOGICAL SHIFT (35 PLACES LEFT) TAKES 2.19 USEC.</td>
      <td align="right">2.190</td>
      <td align="right">3.39</td>
    </tr>
    <tr>
      <td align="center">65</td>
      <td align="left">LOGICAL SHIFT (35 PLACES RIGHT) TAKES 7.43 USEC.</td>
      <td align="right">7.430</td>
      <td align="left">LOGICAL SHIFT (35 PLACES RIGHT) TAKES 2.19 USEC.</td>
      <td align="right">2.190</td>
      <td align="right">3.39</td>
    </tr>
    <tr>
      <td align="center">66</td>
      <td align="left">LOGICAL SHIFT COMBINED (71 PLACES LEFT) TAKES 25.46 USEC.</td>
      <td align="right">25.460</td>
      <td align="left">LOGICAL SHIFT COMBINED (71 PLACES LEFT) TAKES 2.25 USEC.</td>
      <td align="right">2.250</td>
      <td align="right">11.32</td>
    </tr>
    <tr>
      <td align="center">67</td>
      <td align="left">LOGICAL SHIFT COMBINED (71 PLACES RIGHT) TAKES 25.76 USEC.</td>
      <td align="right">25.760</td>
      <td align="left">LOGICAL SHIFT COMBINED (71 PLACES RIGHT) TAKES 2.25 USEC.</td>
      <td align="right">2.250</td>
      <td align="right">11.45</td>
    </tr>
    <tr>
      <td align="center">68</td>
      <td align="left">INCREMENT BYTE POINTER TAKES 3.04 USEC.</td>
      <td align="right">3.040</td>
      <td align="left">INCREMENT BYTE POINTER TAKES 724 NSEC.</td>
      <td align="right">0.724</td>
      <td align="right">4.20</td>
    </tr>
    <tr>
      <td align="center">69</td>
      <td align="left">ILDB (7 BITS) TAKES 5.92 USEC.</td>
      <td align="right">5.920</td>
      <td align="left">ILDB (7 BITS) TAKES 1.45 USEC.</td>
      <td align="right">1.450</td>
      <td align="right">4.08</td>
    </tr>
    <tr>
      <td align="center">70</td>
      <td align="left">IDPB (7 BITS) TAKES 6.98 USEC.</td>
      <td align="right">6.980</td>
      <td align="left">IDPB (7 BITS) TAKES 1.61 USEC.</td>
      <td align="right">1.610</td>
      <td align="right">4.34</td>
    </tr>
    <tr>
      <td align="center">71</td>
      <td align="left">ILDB (6 BITS) TAKES 9.86 USEC.</td>
      <td align="right">9.860</td>
      <td align="left">ILDB (6 BITS) TAKES 2.77 USEC.</td>
      <td align="right">2.770</td>
      <td align="right">3.56</td>
    </tr>
    <tr>
      <td align="center">72</td>
      <td align="left">IDPB (6 BITS) TAKES 15.01 USEC.</td>
      <td align="right">15.010</td>
      <td align="left">IDPB (6 BITS) TAKES 4.71 USEC.</td>
      <td align="right">4.710</td>
      <td align="right">3.19</td>
    </tr>
    <tr>
      <td align="center">73</td>
      <td align="left">LDB (7 BITS|POS 6) TAKES 4.70 USEC.</td>
      <td align="right">4.700</td>
      <td align="left">LDB (7 BITS|POS 6) TAKES 1.20 USEC.</td>
      <td align="right">1.200</td>
      <td align="right">3.92</td>
    </tr>
    <tr>
      <td align="center">74</td>
      <td align="left">LDB (7 BITS|POS 13) TAKES 4.70 USEC.</td>
      <td align="right">4.700</td>
      <td align="left">LDB (7 BITS|POS 13) TAKES 1.20 USEC.</td>
      <td align="right">1.200</td>
      <td align="right">3.92</td>
    </tr>
    <tr>
      <td align="center">75</td>
      <td align="left">LDB (7 BITS|POS 20) TAKES 4.70 USEC.</td>
      <td align="right">4.700</td>
      <td align="left">LDB (7 BITS|POS 20) TAKES 1.20 USEC.</td>
      <td align="right">1.200</td>
      <td align="right">3.92</td>
    </tr>
    <tr>
      <td align="center">76</td>
      <td align="left">LDB (7 BITS|POS 27) TAKES 4.70 USEC.</td>
      <td align="right">4.700</td>
      <td align="left">LDB (7 BITS|POS 27) TAKES 1.20 USEC.</td>
      <td align="right">1.200</td>
      <td align="right">3.92</td>
    </tr>
    <tr>
      <td align="center">77</td>
      <td align="left">LDB (7 BITS|POS 34) TAKES 4.70 USEC.</td>
      <td align="right">4.700</td>
      <td align="left">LDB (7 BITS|POS 34) TAKES 1.20 USEC.</td>
      <td align="right">1.200</td>
      <td align="right">3.92</td>
    </tr>
    <tr>
      <td align="center">78</td>
      <td align="left">DPB (7 BITS|POS 6) TAKES 5.76 USEC.</td>
      <td align="right">5.760</td>
      <td align="left">DPB (7 BITS|POS 6) TAKES 1.37 USEC.</td>
      <td align="right">1.370</td>
      <td align="right">4.20</td>
    </tr>
    <tr>
      <td align="center">79</td>
      <td align="left">DPB (7 BITS|POS 13) TAKES 5.76 USEC.</td>
      <td align="right">5.760</td>
      <td align="left">DPB (7 BITS|POS 13) TAKES 1.37 USEC.</td>
      <td align="right">1.370</td>
      <td align="right">4.20</td>
    </tr>
    <tr>
      <td align="center">80</td>
      <td align="left">DPB (7 BITS|POS 20) TAKES 5.76 USEC.</td>
      <td align="right">5.760</td>
      <td align="left">DPB (7 BITS|POS 20) TAKES 1.37 USEC.</td>
      <td align="right">1.370</td>
      <td align="right">4.20</td>
    </tr>
    <tr>
      <td align="center">81</td>
      <td align="left">DPB (7 BITS|POS 27) TAKES 5.76 USEC.</td>
      <td align="right">5.760</td>
      <td align="left">DPB (7 BITS|POS 27) TAKES 1.37 USEC.</td>
      <td align="right">1.370</td>
      <td align="right">4.20</td>
    </tr>
    <tr>
      <td align="center">82</td>
      <td align="left">DPB (7 BITS|POS 34) TAKES 5.76 USEC.</td>
      <td align="right">5.760</td>
      <td align="left">DPB (7 BITS|POS 34) TAKES 1.37 USEC.</td>
      <td align="right">1.370</td>
      <td align="right">4.20</td>
    </tr>
    <tr>
      <td align="center">83</td>
      <td align="left">LDB (6 BITS|POS 5) TAKES 9.70 USEC.</td>
      <td align="right">9.700</td>
      <td align="left">LDB (6 BITS|POS 5) TAKES 2.23 USEC.</td>
      <td align="right">2.230</td>
      <td align="right">4.35</td>
    </tr>
    <tr>
      <td align="center">84</td>
      <td align="left">LDB (6 BITS|POS 11) TAKES 8.79 USEC.</td>
      <td align="right">8.790</td>
      <td align="left">LDB (6 BITS|POS 11) TAKES 2.02 USEC.</td>
      <td align="right">2.020</td>
      <td align="right">4.35</td>
    </tr>
    <tr>
      <td align="center">85</td>
      <td align="left">LDB (6 BITS|POS 17) TAKES 7.88 USEC.</td>
      <td align="right">7.880</td>
      <td align="left">LDB (6 BITS|POS 17) TAKES 2.01 USEC.</td>
      <td align="right">2.010</td>
      <td align="right">3.92</td>
    </tr>
    <tr>
      <td align="center">86</td>
      <td align="left">LDB (6 BITS|POS 23) TAKES 9.40 USEC.</td>
      <td align="right">9.400</td>
      <td align="left">LDB (6 BITS|POS 23) TAKES 2.11 USEC.</td>
      <td align="right">2.110</td>
      <td align="right">4.45</td>
    </tr>
    <tr>
      <td align="center">87</td>
      <td align="left">LDB (6 BITS|POS 29) TAKES 8.49 USEC.</td>
      <td align="right">8.490</td>
      <td align="left">LDB (6 BITS|POS 29) TAKES 2.13 USEC.</td>
      <td align="right">2.130</td>
      <td align="right">3.99</td>
    </tr>
    <tr>
      <td align="center">88</td>
      <td align="left">LDB (6 BITS|POS 35) TAKES 7.58 USEC.</td>
      <td align="right">7.580</td>
      <td align="left">LDB (6 BITS|POS 35) TAKES 1.96 USEC.</td>
      <td align="right">1.960</td>
      <td align="right">3.87</td>
    </tr>
    <tr>
      <td align="center">89</td>
      <td align="left">DPB (6 BITS|POS 5) TAKES 14.86 USEC.</td>
      <td align="right">14.860</td>
      <td align="left">DPB (6 BITS|POS 5) TAKES 5.02 USEC.</td>
      <td align="right">5.020</td>
      <td align="right">2.96</td>
    </tr>
    <tr>
      <td align="center">90</td>
      <td align="left">DPB (6 BITS|POS 11) TAKES 13.95 USEC.</td>
      <td align="right">13.950</td>
      <td align="left">DPB (6 BITS|POS 11) TAKES 4.66 USEC.</td>
      <td align="right">4.660</td>
      <td align="right">2.99</td>
    </tr>
    <tr>
      <td align="center">91</td>
      <td align="left">DPB (6 BITS|POS 17) TAKES 13.04 USEC.</td>
      <td align="right">13.040</td>
      <td align="left">DPB (6 BITS|POS 17) TAKES 4.10 USEC.</td>
      <td align="right">4.100</td>
      <td align="right">3.18</td>
    </tr>
    <tr>
      <td align="center">92</td>
      <td align="left">DPB (6 BITS|POS 23) TAKES 12.13 USEC.</td>
      <td align="right">12.130</td>
      <td align="left">DPB (6 BITS|POS 23) TAKES 3.42 USEC.</td>
      <td align="right">3.420</td>
      <td align="right">3.55</td>
    </tr>
    <tr>
      <td align="center">93</td>
      <td align="left">DPB (6 BITS|POS 29) TAKES 11.22 USEC.</td>
      <td align="right">11.220</td>
      <td align="left">DPB (6 BITS|POS 29) TAKES 3.13 USEC.</td>
      <td align="right">3.130</td>
      <td align="right">3.58</td>
    </tr>
    <tr>
      <td align="center">94</td>
      <td align="left">DPB (6 BITS|POS 35) TAKES 10.31 USEC.</td>
      <td align="right">10.310</td>
      <td align="left">DPB (6 BITS|POS 35) TAKES 2.75 USEC.</td>
      <td align="right">2.750</td>
      <td align="right">3.75</td>
    </tr>
    <tr>
      <td align="center">95</td>
      <td align="left">JFCL TAKES 1.67 USEC.</td>
      <td align="right">1.670</td>
      <td align="left">JFCL TAKES 402 NSEC.</td>
      <td align="right">0.402</td>
      <td align="right">4.15</td>
    </tr>
    <tr>
      <td align="center">96</td>
      <td align="left">CAI NO-OP TAKES 1.22 USEC.</td>
      <td align="right">1.220</td>
      <td align="left">CAI NO-OP TAKES 322 NSEC.</td>
      <td align="right">0.322</td>
      <td align="right">3.79</td>
    </tr>
    <tr>
      <td align="center">97</td>
      <td align="left">CAI THAT DOESN'T SKIP TAKES 2.13 USEC.</td>
      <td align="right">2.130</td>
      <td align="left">CAI THAT DOESN'T SKIP TAKES 482 NSEC.</td>
      <td align="right">0.482</td>
      <td align="right">4.42</td>
    </tr>
    <tr>
      <td align="center">98</td>
      <td align="left">CAI THAT SKIPS TAKES 2.13 USEC.</td>
      <td align="right">2.130</td>
      <td align="left">CAI THAT SKIPS TAKES 483 NSEC.</td>
      <td align="right">0.483</td>
      <td align="right">4.41</td>
    </tr>
    <tr>
      <td align="center">99</td>
      <td align="left">CAM NO-OP TO AC TAKES 1.97 USEC.</td>
      <td align="right">1.970</td>
      <td align="left">CAM NO-OP TO AC TAKES 482 NSEC.</td>
      <td align="right">0.482</td>
      <td align="right">4.09</td>
    </tr>
    <tr>
      <td align="center">100</td>
      <td align="left">CAM TO AC THAT DOESN'T SKIP TAKES 2.43 USEC.</td>
      <td align="right">2.430</td>
      <td align="left">CAM TO AC THAT DOESN'T SKIP TAKES 562 NSEC.</td>
      <td align="right">0.562</td>
      <td align="right">4.32</td>
    </tr>
    <tr>
      <td align="center">101</td>
      <td align="left">CAM TO AC THAT SKIPS TAKES 2.43 USEC.</td>
      <td align="right">2.430</td>
      <td align="left">CAM TO AC THAT SKIPS TAKES 563 NSEC.</td>
      <td align="right">0.563</td>
      <td align="right">4.32</td>
    </tr>
    <tr>
      <td align="center">102</td>
      <td align="left">CAM NO-OP TO MEMORY TAKES 1.97 USEC.</td>
      <td align="right">1.970</td>
      <td align="left">CAM NO-OP TO MEMORY TAKES 482 NSEC.</td>
      <td align="right">0.482</td>
      <td align="right">4.09</td>
    </tr>
    <tr>
      <td align="center">103</td>
      <td align="left">CAM TO MEMORY THAT DOESN'T SKIP TAKES 2.43 USEC.</td>
      <td align="right">2.430</td>
      <td align="left">CAM TO MEMORY THAT DOESN'T SKIP TAKES 562 NSEC.</td>
      <td align="right">0.562</td>
      <td align="right">4.32</td>
    </tr>
    <tr>
      <td align="center">104</td>
      <td align="left">CAM TO MEMORY THAT SKIPS TAKES 2.43 USEC.</td>
      <td align="right">2.430</td>
      <td align="left">CAM TO MEMORY THAT SKIPS TAKES 563 NSEC.</td>
      <td align="right">0.563</td>
      <td align="right">4.32</td>
    </tr>
    <tr>
      <td align="center">105</td>
      <td align="left">TLN NO SKIP TAKES 2.28 USEC.</td>
      <td align="right">2.280</td>
      <td align="left">TLN NO SKIP TAKES 562 NSEC.</td>
      <td align="right">0.562</td>
      <td align="right">4.06</td>
    </tr>
    <tr>
      <td align="center">106</td>
      <td align="left">TLN SKIP TAKES 2.28 USEC.</td>
      <td align="right">2.280</td>
      <td align="left">TLN SKIP TAKES 563 NSEC.</td>
      <td align="right">0.563</td>
      <td align="right">4.05</td>
    </tr>
    <tr>
      <td align="center">107</td>
      <td align="left">TRN NO SKIP TAKES 1.97 USEC.</td>
      <td align="right">1.970</td>
      <td align="left">TRN NO SKIP TAKES 482 NSEC.</td>
      <td align="right">0.482</td>
      <td align="right">4.09</td>
    </tr>
    <tr>
      <td align="center">108</td>
      <td align="left">TRN SKIP TAKES 1.98 USEC.</td>
      <td align="right">1.980</td>
      <td align="left">TRN SKIP TAKES 483 NSEC.</td>
      <td align="right">0.483</td>
      <td align="right">4.10</td>
    </tr>
    <tr>
      <td align="center">109</td>
      <td align="left">TDN NO SKIP TAKES 2.28 USEC.</td>
      <td align="right">2.280</td>
      <td align="left">TDN NO SKIP TAKES 562 NSEC.</td>
      <td align="right">0.562</td>
      <td align="right">4.06</td>
    </tr>
    <tr>
      <td align="center">110</td>
      <td align="left">TDN SKIP TAKES 2.28 USEC.</td>
      <td align="right">2.280</td>
      <td align="left">TDN SKIP TAKES 563 NSEC.</td>
      <td align="right">0.563</td>
      <td align="right">4.05</td>
    </tr>
    <tr>
      <td align="center">111</td>
      <td align="left">TSN NO SKIP TAKES 2.58 USEC.</td>
      <td align="right">2.580</td>
      <td align="left">TSN NO SKIP TAKES 642 NSEC.</td>
      <td align="right">0.642</td>
      <td align="right">4.02</td>
    </tr>
    <tr>
      <td align="center">112</td>
      <td align="left">TSN SKIP TAKES 2.59 USEC.</td>
      <td align="right">2.590</td>
      <td align="left">TSN SKIP TAKES 644 NSEC.</td>
      <td align="right">0.644</td>
      <td align="right">4.02</td>
    </tr>
    <tr>
      <td align="center">113</td>
      <td align="left">SKIP TO AC THAT DOESN'T TAKES 2.58 USEC.</td>
      <td align="right">2.580</td>
      <td align="left">SKIP TO AC THAT DOESN'T TAKES 642 NSEC.</td>
      <td align="right">0.642</td>
      <td align="right">4.02</td>
    </tr>
    <tr>
      <td align="center">114</td>
      <td align="left">SKIP TO AC THAT DOES TAKES 2.59 USEC.</td>
      <td align="right">2.590</td>
      <td align="left">SKIP TO AC THAT DOES TAKES 644 NSEC.</td>
      <td align="right">0.644</td>
      <td align="right">4.02</td>
    </tr>
    <tr>
      <td align="center">115</td>
      <td align="left">SKIP TO MEMORY THAT DOESN'T TAKES 2.58 USEC.</td>
      <td align="right">2.580</td>
      <td align="left">SKIP TO MEMORY THAT DOESN'T TAKES 642 NSEC.</td>
      <td align="right">0.642</td>
      <td align="right">4.02</td>
    </tr>
    <tr>
      <td align="center">116</td>
      <td align="left">SKIP TO MEMORY THAT DOES TAKES 2.59 USEC.</td>
      <td align="right">2.590</td>
      <td align="left">SKIP TO MEMORY THAT DOES TAKES 644 NSEC.</td>
      <td align="right">0.644</td>
      <td align="right">4.02</td>
    </tr>
    <tr>
      <td align="center">117</td>
      <td align="left">EQV AC TO AC TAKES 1.82 USEC.</td>
      <td align="right">1.820</td>
      <td align="left">EQV AC TO AC TAKES 562 NSEC.</td>
      <td align="right">0.562</td>
      <td align="right">3.24</td>
    </tr>
    <tr>
      <td align="center">118</td>
      <td align="left">EQV MEMORY TO AC TAKES 1.82 USEC.</td>
      <td align="right">1.820</td>
      <td align="left">EQV MEMORY TO AC TAKES 562 NSEC.</td>
      <td align="right">0.562</td>
      <td align="right">3.24</td>
    </tr>
    <tr>
      <td align="center">119</td>
      <td align="left">EXCHANGE AN AC WITH AN AC TAKES 2.58 USEC.</td>
      <td align="right">2.580</td>
      <td align="left">EXCHANGE AN AC WITH AN AC TAKES 642 NSEC.</td>
      <td align="right">0.642</td>
      <td align="right">4.02</td>
    </tr>
    <tr>
      <td align="center">120</td>
      <td align="left">EXCHANGE AN AC WITH MEMORY TAKES 2.58 USEC.</td>
      <td align="right">2.580</td>
      <td align="left">EXCHANGE AN AC WITH MEMORY TAKES 642 NSEC.</td>
      <td align="right">0.642</td>
      <td align="right">4.02</td>
    </tr>
    <tr>
      <td align="center">121</td>
      <td align="left">EXECUTE TAKES 2.12 USEC.</td>
      <td align="right">2.120</td>
      <td align="left">EXECUTE TAKES 561 NSEC.</td>
      <td align="right">0.561</td>
      <td align="right">3.78</td>
    </tr>
    <tr>
      <td align="center">122</td>
      <td align="left">BLT MEMORY TO MEMORY TAKES 7.43 USEC.</td>
      <td align="right">7.430</td>
      <td align="left">BLT MEMORY TO MEMORY TAKES 1.77 USEC.</td>
      <td align="right">1.770</td>
      <td align="right">4.20</td>
    </tr>
    <tr>
      <td align="center">123</td>
      <td align="left">BLT AC TO MEMORY TAKES 7.43 USEC.</td>
      <td align="right">7.430</td>
      <td align="left">BLT AC TO MEMORY TAKES 1.77 USEC.</td>
      <td align="right">1.770</td>
      <td align="right">4.20</td>
    </tr>
  </tbody>
</table>

<h2>CPU: Status</h2>

<p>
  The CPU design is very stable with the exception of the Pager.
  At this point, it is simpler to document what does not work correctly.
</p>

<ul>
  <li>
    <p>DSKCGB fails the EXTEND/EDIT instruction on the Start Significance
      (SIGST) pattern only.
      All other tests pass.
    </p>
    <p>See <a href="https://github.com/KS10FPGA/KS10FPGA/issues/4">
        https://github.com/KS10FPGA/KS10FPGA/issues/4
      </a>
      for additional information.
    </p>
  </li>
  <li>
    <p>DSKDA fails the BLK instruction test. The BLT instruction should
      be interruptable and is not due to a Pager issue.
      All other tests pass.
    </p>
    <p>See <a href="https://github.com/KS10FPGA/KS10FPGA/issues/5">
        https://github.com/KS10FPGA/KS10FPGA/issues/5
      </a>
      for additional information.
    </p>
  </li>
  <li>
    <p>DSKEB fails. The KS10 FPGA uses high-speed single-cycle memory
      and operates at cache speeds.
      DSKEB measures loop timing and expects to see a faster execution
      speed with the cache enable - which doesn't occur.
      DSKEB fails as expected. This is as intended and will not be fixed.
    </p>
    <p>See <a href="https://github.com/KS10FPGA/KS10FPGA/issues/6">
        https://github.com/KS10FPGA/KS10FPGA/issues/6
      </a>
      for additional information.
    </p>
  </li>
  <li>
    <p>DSKEA - DECSYSTEM 2020 PAGING HARDWARE DIAGNOSTIC has numerous
      failures. The pager has serious issues.
    </p>
  </li>
  <li>
    <p>DSKEC - DECSYSTEM KS10 KL-PAGING TEST has numerous failures.
      The pager has serious issues.
    </p>
  </li>
</ul>

<p>The diagnostic status of the KS10 CPU is summarized below:</p>

<pre>
                           DIAGNOSTIC                            Result
---------------------------------------------------------------- ------
DSKAAA0 DECSYSTEM 2020 BASIC INSTRUCTION DIAGNOSTIC ( 1) . . . . <span style="color: #00b050">Pass</span>
DSKABA0 DECSYSTEM 2020 BASIC INSTRUCTION DIAGNOSTIC ( 2) . . . . <span style="color: #00b050">Pass</span>
DSKACA0 DECSYSTEM 2020 BASIC INSTRUCTION DIAGNOSTIC ( 3) . . . . <span style="color: #00b050">Pass</span>
DSKADA0 DECSYSTEM 2020 BASIC INSTRUCTION DIAGNOSTIC ( 4) . . . . <span style="color: #00b050">Pass</span>
DSKAEA0 DECSYSTEM 2020 BASIC INSTRUCTION DIAGNOSTIC ( 5) . . . . <span style="color: #00b050">Pass</span>
DSKAFA0 DECSYSTEM 2020 BASIC INSTRUCTION DIAGNOSTIC ( 6) . . . . <span style="color: #00b050">Pass</span>
DSKAGA0 DECSYSTEM 2020 BASIC INSTRUCTION DIAGNOSTIC ( 7) . . . . <span style="color: #00b050">Pass</span>
DSKAHA0 DECSYSTEM 2020 BASIC INSTRUCTION DIAGNOSTIC ( 8) . . . . <span style="color: #00b050">Pass</span>
DSKAIA0 DECSYSTEM 2020 BASIC INSTRUCTION DIAGNOSTIC ( 9) . . . . <span style="color: #00b050">Pass</span>
DSKAJA0 DECSYSTEM 2020 BASIC INSTRUCTION DIAGNOSTIC (10) . . . . <span style="color: #00b050">Pass</span>
DSKAKA0 DECSYSTEM 2020 BASIC INSTRUCTION DIAGNOSTIC (11) . . . . <span style="color: #00b050">Pass</span>
DSKALA0 DECSYSTEM 2020 BASIC INSTRUCTION DIAGNOSTIC (12) . . . . <span style="color: #00b050">Pass</span>
DSKAMA0 DECSYSTEM 2020 BASIC INSTRUCTION DIAGNOSTIC (13) . . . . <span style="color: #00b050">Pass</span>
DSKBAA0 DECSYSTEM 2020 BASIC INSTRUCTION RELIABILITY DIAGNOSTIC  <span style="color: #00b050">Pass</span>
DSKCAA0 DECSYSTEM 2020 ADVANCED INSTRUCTION DIAGNOSTIC (1) . . . <span style="color: #00b050">Pass</span>
DSKCBA0 DECSYSTEM 2020 ADVANCED INSTRUCTION DIAGNOSTIC (2) . . . <span style="color: #00b050">Pass</span>
DSKCCA0 DECSYSTEM 2020 ADVANCED INSTRUCTION DIAGNOSTIC (3) . . . <span style="color: #00b050">Pass</span>
DSKCDA0 DECSYSTEM 2020 ADVANCED INSTRUCTION DIAGNOSTIC (4) . . . <span style="color: #00b050">Pass</span>
DSKCEA0 DECSYSTEM 2020 ADVANCED INSTRUCTION DIAGNOSTIC (5) . . . <span style="color: #00b050">Pass</span>
DSKCFC0 DECSYSTEM 2020 ADVANCED INSTRUCTION DIAGNOSTIC (6) . . . <span style="color: #00b050">Pass</span>
DSKCGB0 DECSYSTEM 2020 ADVANCED INSTRUCTION DIAGNOSTIC (7) . . .   <a href="https://github.com/KS10FPGA/KS10FPGA/issues/4"><span style="color: #ff0000"><u>Fail</u></span></a>
DSKDAB0 DECSYSTEM 2020 CPU AND MEMORY RELIABILITY DIAGNOSTIC . .   <a href="https://github.com/KS10FPGA/KS10FPGA/issues/5"><span style="color: #ff0000"><u>Fail</u></span></a>
DSKEAA0 DECSYSTEM 2020 PAGING HARDWARE DIAGNOSTIC  . . . . . . .   <a href="https://github.com/KS10FPGA/KS10FPGA/issues/1"><span style="color: #ff0000"><u>Fail</u></span></a>
DSKEBA0 KS10 - CACHE DIAGNOSTIC  . . . . . . . . . . . . . . . . <a href="https://github.com/KS10FPGA/KS10FPGA/issues/6"><span style="color: #00b050"><u>Pass</u></span></a>
DSKECB0 KS10 - KL-PAGING DIAGNOSTIC  . . . . . . . . . . . . . .   <a href="https://github.com/KS10FPGA/KS10FPGA/issues/7"><span style="color: #ff0000"><u>Fail</u></span></a>
DSKFAA0 DECSYSTEM 2020 INSTRUCTION TIMING DIAGNOSTIC . . . . . . <span style="color: #00b050">Pass</span>

</pre>

<p>
  Click on the underlined <span style="color: #00b050"><u>Pass</u></span>/<span style="color: #ff0000"><u>Fail</u></span>
  issues links in the table above for more information regarding status.
</p>

