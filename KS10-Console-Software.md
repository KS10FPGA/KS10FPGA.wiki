<h1>Console Processor Software</h1>

<p>
  The console software is relatively simple multi-threaded Linux
  application.
</p>

<p>
  One thread simply polls the KS10 hardware status for changes in the RUN/HALT
  state and polls for CTY output characters.  In a more advanced implementation,
  this function would be implemented with a pair of interrupts - but for now,
  that is an unnecessary complication.
</p>

<p>The other thread performs all of the other tasks.</p>

<p>
  The software uses the C++ library for multi-threading and uses mutexes
  to ensure atomic operations on the KS10 FPGA AXI4-Lite IO interface.
</p>

<h2>Software Operation</h2>

<p>
  At startup, the console software checks and displays the contents of the KS10
  FPGA Firmware Revision Register and performs some self-tests on the KS10
  Console Interface Registers.  Once the KS10 FPGA firmware version has been
  verified to be compatible with the KS10 console software, the console software
  starts the KS10 FPGA which begins executing microcode. The KS10 microcode
  initializes the Arithmetic Logic Unit (ALU) registers, initializes variables
  stored in the RAMFILE, and performs a basic built-in test of the ALU. After
  this is completed, the KS10 FPGA processor halts and reports selftest status
  back to the Console Processor.
</p>

<p>
  When the Console Processor detects that the KS10 has halted, the console
  checks the KS10 status to ensure that the KS10 internal selftests have
  completed successfully, and waits for the operator to select a boot device,
  read the boot code into KS10 memory, and begin execution at the proper entry
  point.
</p>

<p>The console boot sequence to the Diagnostic Monitor is as follows:</p>

<pre>
KS10: Console started.
KS10: Copyright 2012-2022 (c) Rob Doyle.  All rights reserved.
KS10: FPGA Firmware is REV 00.37
KS10: Console Interface Register test completed successfully.
KS10: Halt Status thread started.
KS10: Tape thread started.
KS10: CTY thread started.
TAPE: Successfully opened tape file: "red405a2.tap" (28589419 bytes).
KS10: Booting KS10.
KS10: Running.
KS10: Halted.
TAPE: Tape file is valid.
KS10: RP06 successfully initialized SDHC media.
KS10: Halt Cause: Microcode Startup. (PC=000000)
KS10> <b>rp boot</b>
KS10: Reading Home Block.
KS10: Reading FE File Page.
KS10: Reading Monitor Pre-Boot Page.
KS10: Booting from address 0001000.
KS10: Running.

* SMMON [DSQDC] - DECSYSTEM 2020 DIAGNOSTIC MONITOR - VER 0.3 *

SMMON CMD -
</pre>

<h2>Console Commands</h2>

<p>
  The KS10 FPGA Console interface does not even intend to replicate the DEC
  KS10 Console Interface.
</p>

<p>The following table summarizes the Console Commands.</p>

<div>
  <div align="center">
    <table border="1">
      <thead>
        <col width="100">
        <col width="700">
        <tr>
          <td colspan="2"><p align="center"><b>Console Commands</b></p></td>
        </tr>
        <tr>
          <td><p align="center"><b>Command</b></p></td>
          <td><p align="center"><b>Description</b></p></td>
        </tr>
      </thead>
<!--- bang command -->
      <tr>
        <td style="vertical-align:top" align="center"><b>!</b></td>
        <td align="left">
          <p><b>Bang</b></p>
          <p>
            The "bang" command escapes to a sub-subprogram. The "bang" command
            is executed by entering the "!" character.
          </p>
          <p>Usage: ! [--help] &lt;options&gt;</p>
          <p>"!" without options will start a bash sub-shell</p>
          <p>"!" with options will execute the options as a program</p>
          <p>For example:</p>
          <ul>
            <b>!</b>
            <ul>
              <p>Start a shell.</p>
            </ul>
            <b>! ls -al</b>
            <ul>
              <p>List the current directory</p>
            </ul>
          </ul>
        </td>
      </tr>
<!--- help command -->
      <tr>
        <td style="vertical-align:top" align="center"><b>?</b></td>
        <td align="left">
          <p><b>Help</b></p>
          <p>The "help" command prints a summary of the available commands</p>
          <p>Usage: <b>?</b></p>
        </td>
      </tr>
<!--- br command -->
      <tr>
        <td style="vertical-align:top" align="center"><b>br</b></td>
        <td align="left">
          <p><b>Breakpoint</b></p>
          <p>The "br" command controls the breakpoint hardware</p>
          <p>
            When a breakpoint condtion is triggered, the breakpoint hardware
            will halt the processor. There are four independant sets of
            breakpoint registers which allows up to four independant
            breakpoints to be configured simultaneously. The breakpoint device
            monitors the address on the KS10 backplane bus and when an address
            match is detected, the breakpoint hardware asserts the
            <i>Console Halt</i> signal to the KS10 which stops the KS10 at the
            completion of the current instruction.
          </p>
          <p>
            Note: The breakpoint functionality is a feature that was added to
            the KS10 FPGA to add additional hardware debug capabilities to the
            KS10 processor.
          </p>
          <p>usage: br[0-3] [--help] [options] [--mask maskbits]</p>
          <p>
            There are four sets of breakpoint registers. The breakpoint(s) are
            selected as follows:
          </p>
          <ul>
            <b>br </b> : will select all breakpoints<br>
            <b>br0</b> : Will select breakpoint 0<br>
            <b>br1</b> : Will select breakpoint 1<br>
            <b>br2</b> : Will select breakpoint 2<br>
            <b>br3</b> : Will select breakpoint 3<br>
          </ul>
          <p>
            When no options are provided, the command will display the selected
            breakpoint's configuration.
          </p>
          <b>--help</b>
          <ul>
            <p>Print breakpoint help message and exit.</p>
          </ul>
          <p>
            Exactly one of the following <i>options</i>
            may be provided:
          </p>
          <ul>
            <b>--disable</b>
            <ul>
              <p>Disable the specified breakpoint and exit.</p>
            </ul>
            <b>--fetch addr</b>
            <ul>
              <p>Break on an instruction fetch at the specified address.</p>
              <p>The addr parameter must be a valid KS10 memory address</p>
            </ul>
            <b>--mem addr</b>
            <ul>
              <p>
                Break on a memory read or memory write at the specified
                address.
              </p>
              <p>The addr parameter must be a valid KS10 memory address</p>
            </ul>
            <b>--memrd addr</b>
            <ul>
              <p>Break on a memory read at the specified address.</p>
              <p>The addr parameter must be a valid KS10 memory address</p>
            </ul>
            <b>--memwr addr</b>
            <ul>
              <p>Break on a memory write at the specified address.</p>
              <p>The addr parameter must be a valid KS10 memory address</p>
            </ul>
            <b>--io addr</b>
            <ul>
              <p>
                Break on an IO read or an IO write at the specified address.
              </p>
              <p>The addr parameter must be a valid KS10 IO address</p>
            </ul>
            <b>--iord addr</b>
            <ul>
              <p>Break on an IO read at the specified adress.</p>
              <p>The addr parameter must be a valid KS10 IO address</p>
            </ul>
            <b>--iowr addr</b>
            <ul>
              <p>Break on an IO write at the specified adress.</p>
              <p>The addr parameter must be a valid KS10 IO address</p>
            </ul>
            <b>--raw brar,brmr</b>
            <ul>
              <p>
                Provide low level inputs to the Debug Breakpoint Address
                Register (BRAR) and Debug Breakpoint Mask Register (BRMR).
              </p>
              <p>
                The "brar" parameters must be a valid BRAR register parameters.
                See the
                <a href="Console-Interface#con-ks10-breakpoint-address-registers-brar03">
                  KS10 Breakpoint Address Register (BRAR)
                </a>
                for more information.
              </p>
              <p>
                The "brmr" parameters must be a valid BRMR register parameters.
                See the
                <a href="Console-Interface#con-ks10-breakpoint-mask-registers-brmr03">
                  KS10 Breakpoint Mask Register (BRMR)
                </a>
                for more information.
              </p>
            </ul>
          </ul>
          <p>The addr parameter may be modified with the "mask" option:</p>
          <ul>
            <b>--mask maskbits</b>
            <ul>
              <p>
                Set an address match mask. This parameter modifies the
                specified address. The mask parameter is a 22-bit constant
                that is masked against bits 14-35 of the address bus. Bits
                that are asserted in the address mask are ignored when
                performing the address match comparison.
              </p>
              <p>
                The default mask is 0 and therefore all address bits are
                relevant to the address match logic.
              </p>
              <p>
                If maskbits is "3", the two LSBs of the address comparison
                are ignored. See example below.
              </p>
            </ul>
          </ul>
          <p>Examples:</p>
          <ul>
            <p>
              <b>br</b> with no options will print the status of all four
              breakpoint settings.
            </p>
            <p>
              <b>br0</b> with no otions will print the status of breakpoint
              #0.
            </p>
            <p>
              <b>br --disable</b> will disable all breakpoints.
            </p>
            <p>
              <b>br1 --disable</b> will disable breakpoint #1.
            </p>
            <p>
              <b>br2 --fetch 030000</b> will configure breakpoint #2 to break
              on an instruction fetch at address 030000.
            </p>
            <p>
              <b>br2 --fetch 030000 --mask 3</b> will configure breakpoint #2
              to break on any instruction fetch between address 030000 and
              address 030003.
            </p>
            <p>
              <b>br3 --io 03772440 --mask 037</b>
              will configure breakpoint #3 trigger on either IO Reads or IO
              Writes to the Magtape Controller. The Magtape Controller has an
              IO addresses range from 03772440 to 03772477 inclusive.
            </p>
          </ul>
        </td>
      </tr>
<!--- ce command -->
      <tr>
        <td style="vertical-align:top" align="center"><b>ce</b></td>
        <td align="left">
          <p><b>Cache Enable</b><p>
          <p>The "ce" command enables or disables the KS10 cache.</p>
          <p>Usage: ce [--help] [--enable | --disable]</p>
          <p>
            <span style="color: #ff0000">
              This command is deprecated. Use the "cpu --cache" command instead.
            </span>
          </p>
          <p>
            When no options are provided, the command will display the cache
            status.
          </p>
          <p>Valid options are:</p>
          <ul>
            <b>--en[able]</b>
            <ul>
              <p>Enable the cache.</p>
            </ul>
            <b>--di[sable]</b>
            <ul>
              <p>Disable the cache.</p>
            </ul>
          </ul>
          <p>
            Although this command tells the KS10 to enable the cache, it
            doesn't do anything. The KS10 FPGA uses very fast SSRAM memory
            and every memory cycle completes in a single KS10 clock cycle.
            Therefore a cache could not provide increased performance.
          </p>
        </td>
      </tr>
<!--- cp command -->
      <tr>
        <td style="vertical-align:top" align="center"><b>cp</b></td>
        <td align="left">
          <p><b>CPU Control</b></p>
          <p>The "cp[u]" command controls the operation of the KS10 CPU.</p>
          <p>Usage: cp[u] [options]</p>
          <p>
            When no options are provided, the command will display the KS10
            CPU status.
          </p>
          <p>Valid options are:</p>
          <ul>
            <b>--reset</b>
            <ul>
              <p>Reset the KS10 and peripherals.</p>
            </ul>
            <b>--stat[us]</b>
            <ul>
              <p>Display KS10 CPU status.</p>
            </ul>
            <b>--co[ntinue]</b>
            <ul>
              <p>Continue the KS10 CPU from a halted state.</p>
            </ul>
            <b>--ha[lt]</b>
            <ul>
              <p>Halt the KS10 CPU.</p>
            </ul>
            <b>--step [count]</b>
            <ul>
              <p>Single step the KS10 CPU one or more instructions.</p>
            </ul>
            <b>--cache {en[able] | di[sable]}</b>
            <ul>
              <p>Enable or disable the KS10 cache.</p>
              <p>
                Although this command tells the KS10 to enable the cache, it
                doesn't do anything. The KS10 FPGA uses very fast SSRAM memory
                and every memory cycle completes in a single KS10 clock cycle.
                Therefore a cache could not provide increased performance.
              </p>
            </ul>
            <b>--timer {en[able] | di[sable]}</b>
            <ul>
              <p>Enable or disable the KS10 timer system.</p>
            </ul>
            <b>--trap {en[able]  | di[sable]}</b>
            <ul>
              <p>Enable or disable the KS10 traps system.</p>
            </ul>
          </ul>
        </td>
      </tr>
<!--- co command -->
      <tr>
        <td style="vertical-align:top" align="center"><b>co</b></td>
        <td align="left">
          <p><b>Continue</b></p>
          <p>
            With no options provided, the "co" command <i>'continues'</i>
            the KS10. If the KS10 is halted, this command will cause the KS10
            to continue execution from the location where is was halted.
          <p>
          <p>
            <span style="color: #ff0000">
              This command is deprecated. Use the "cpu --conrinue" command
              instead.
            </span>
          </p>
          <p>Usage: co [--help]</p>
          <p>Valid arguments are:</p>
          <ul>  
            <b>--help</b>
            <ul>
              <p>Print a "help" message for this command.</p>
            </ul>
          </ul>
        </td>
      </tr>
<!--- cl command -->
      <tr>
        <td style="vertical-align:top" align="center"><b>cl</b></td>
        <td align="left">
          <p><b>Clear Screen</b></p>
          <p>The "cl" command clears the console screen.</p>
          <p>This command accepts no options.</p>
        </td>
      </tr>
<!--- da command -->
      <tr>
        <td style="vertical-align:top" align="center"><b>da</b></td>
        <td align="left">
          <p><b>Disassemble (dasm)</b></p>
          <p>The "da" command disassembles memory.</p>
          <p>Usage: da [--help] &lt;addr&gt; [&lt;length&gt;]</p>
          <b>--help</b>
          <ul>
            <p>Print "help" message.</p>
          </ul>
          <p>
            When no options are provided, the command will disassemble the
            instruction at the address specified by the &lt;addr&gt;
            parameter.
          </p>
          <p>
            When a <i>length</i> parameter is provided, the command will
            disassmble the number of instructions specified.
          </p>
        </td>
      </tr>
<!--- du command -->
      <tr>
        <td style="vertical-align:top" align="center"><b>du</b></td>
        <td align="left">
          <p><b>DUP11 Interface</b></p>
          <p>
            The "du[p]" command provides an interface to configure and test
            the DUP11 device.
          </p>
          <p>Usage: dup [--help] &lt;command&gt; [&lt;args&gt;]</p>
          <b>--help</b>
          <ul>
            <p>Print <b>"dup"</b> help.</p>
          </ul>
          <p>Valid commands are:</p>
          <ul>
            <b>dup conf[ig]</b>
            <ul>
              <p>Print or modify the DUP11 configuration.<p>
              <p>Usage: <b>dup conf[ig]</b> [--help] [&lt;args&gt;]</p>
              <p>
                With no arguments, the command prints the current configuration.
              </p>
              <b>--help</b>
              <ul>
                <p>Print <b>"dup config"</b> help.</p>
              </ul>
              <p>Valid arguments are:</p>
              <ul>
                <b>--loop={t[rue]} | {f[alse}</b> 
                <ul>
                  <p>Set status of H325 loopback plug.</p>
                </ul>
                <b>--h325={t[rue]} | {f[alse}</b>
                <ul>
                  <p>Set status of H325 loopback plug.</p>
                </ul>
                <b>--ri={t[rue]}  | {f[alse}</b>
                <ul>
                  <p>Set Ring Indication state.</p>
                </ul>
                <b>--ctr={t[rue]} | {f[alse}</b>
                <ul>
                  <p>Set Clear to Send state.</p>
                </ul>
                <b>--dsr={t[rue]} | {f[alse}</b>
                <ul>
                  <p>Set Data Set Ready state.</p>
                </ul>
                <b>--dcd={t[rue]} | {f[alse}</b>
                <ul>
                  <p>Set Data Carrier Detect state.</p>
                </ul>
                <b>--w3={t[rue]} | {f[alse}</b>
                <ul>
                  <p>Install or remove jumper W3.</p>
                </ul>
                <b>--w5={t[rue]} | {f[alse}</b>
                <ul>
                  <p>Install or remove jumper W5.</p>
                </ul>
                <b>--w6={t[rue]} | {f[alse}</b>
                <ul>
                  <p>Install or remove jumper W6.</p>
                </ul>
              </li>
            </ul>
          </ul>
          <ul>
            <b>dup dump</b>
            <ul>
              <p>Dump DUP11 registers. This command allows no options.</p>
            </ul>
            <b>dup stat[us]</b>
            <ul>
              <p>Dump DUP11 registers. This command allows no options.</p>
            </ul>
          </ul>
          <p>Examples:</p>
          <ul>
            <b>dup config</b>
            <ul>
              <p>Prints the DUP11 configuration.</p>
            </ul>
            <b>dup config --w3=true --dcd=true --ri=true --loop=true</b>
            <ul>
              <p>
                Installs the W3 jumper, asserts Data Carrier Detect, asserts
                Ring Indication, and installs the H325 loopback plug.
              </p>
            </ul>
            <b>dup dump</b>
            <ul>
              <p>Dump the DUP11 registers</p>
            </ul>
          </ul>
        </td>
      </tr>
<!--- dz command -->
      <tr>
        <td style="vertical-align:top" align="center"><b>dz</b></td>
        <td align="left">
          <p><b>DZ11 Interface</b></p>
          <p>
            The "dz" command provides an interface to to configure and test
            the DZ11 device.
          </p>
          <p>Usage: dz [--help] &lt;command&gt; [&lt;args&gt;]</p>
          <p>Valid commands are:</p>
          <ul>
            <b>conf[ig]</b>
            <ul>
              <p>Print or modify the DZ11 configuration.</p>
              <p>Usage: <b>dz conf[ig]</b> [--help] [&lt;args&gt;]</p>
              <p>
                With no arguments, the command prints the current configuration.
              </p>
              <b>--help</b>
              <ul>
                <p>Print <b>"dz config"</b> help.</p>
              </ul>
              <p>Valid arguments are:</p>
              <ul>
                <b>--line=linenum</b>
                <ul>
                  <p>Set line number.</p>
                  <p>
                    The line number <i>must</i> be set before the other
                    arguments can be set.
                  </p>
                </ul>
                <b>--co={t[rue]} | {f[alse}</b>
                <ul>
                  <p>Set Carrier Sense state for the selected line number.</p>
                </ul>
                <b>--dtr={t[rue]} | {f[alse}</b>
                <ul>
                  <p>
                    Set Data Terminal Ready state for the selected line
                    number.
                  </p>
                </ul>
                <b>--ri={t[rue]} | {f[alse}</b>
                <ul>
                  <p>Set Ring Indication state for the selected line number.</p>
                </ul>
              </ul>
            </ul>
            <b>stat[us]</b>
            <ul>
              <p>Dump DZ11 registers. This command allows no options.</p>
            </ul>
            <b>test</b>
            <ul>
              <p>Test the DZ11 functionality.<p>
              <p>
                The <b>dz test</b> command performs various tests on the
                DZ11.
              </p>
              <p>Usage: <b>dz test</b> [--help] [&lt;args&gt;]</p>
              <ul>
                <b>--help</b>
                <ul>
                  <p>Print <b>"dz test"</b> help.</p>
                </ul>
              </ul>
              <p>Valid &lt;args&gt; are:</p>
              <ul>
                <b>--tx port</b>
                <ul>
                  <p>
                    Test transmitter. This test will transmit a message out
                    selected serial port at 9600N81. Valid values of port is
                    0-7.
                  </p>
                </ul>
                <b>--rx port</b>
                <ul>
                  <p>
                    Test receiver. This test will print the characters
                    received from the selected serial port at 9600N81 on the
                    console. Type ^C on the TTY to exit. Valid values
                    of port is 0-7.
                  </p>
                </ul>
                <b>--ec[ho] port</b>
                <ul>
                  <p>
                    Loopback transmitter to receiver at 9600N81. This will
                    echo characters received on the selected serial port
                    back to the associated serial port. Type ^C on the TTY
                    to exit. Valid values of port is 0-7.
                  </p>
                </ul>
              </ul>
            <p>Examples:</p>
            <ul>
              <b>dz test --echo 2</b>
              <ul>
                <p>This will echo characters typed on line 2 back to line 2.</p>
              </ul>
            </ul>
          </ul>
        </td>
      </tr>
<!--- ex command -->
      <tr>
        <td style="vertical-align:top" align="center"><b>ex</b></td>
        <td align="left">
          <p><b>Execute</b></p>
          <p>
            The "ex" command executes the instruction provided as an argument.
            It this by storing the instrucion in the Console Instruction
            Register (CIR) and executing it.
          <p>
          <p>Usage: ex [--help] &lt;instruction&gt;</p>
          <b>--help</b>
          <ul>
            <p>Print "help" message.</p>
          </ul>
          <p>
            The &lt;instruction&gt; is a 36-bit number representing a KS10
            instruction.
          </p>
          <p>Example</p>
          <ul>
            <b>ex 0254200000000</b>
            <ul>
              <p>Execute a Halt instruction.</p>
            </ul>
          </ul>
        </td>
      </tr>
<!--- go command -->
      <tr>
        <td style="vertical-align:top" align="center"><b>go</b></td>
        <td align="left">
          <p><b>Go</b></p>
          <p>Execute a diagnostic program.</p>
          <p>
            The "go" command loads and executes either the disk diagnostic
            monitor or the magtape diagnostic monitor and optionally loads
            and executes a diagnostic program for that monitor program.
          </p>
          <p>
            Usage: go [--help] [--mt] [&lt;diagnostic_filename.sav&gt; addr]
          </p>
          <p>
            With no arguments provided, this command will load the disk-based
            "SMMON" diagnostic monitor into memory and execute it. More
            specifically, this commmand will load the following executables
            into memory in the following order:
          </p>
          <ul>
            <p>
              SUBSM from diag/subsm.sav. and<br>
              SMDDT from diag/smddt.sav, and<br>
              SMMON from diag/smmon.sav.<br>
            </p>
          </ul>
          <p>
            If both the &lt;diagnostic_filename.sav&gt; parameter and the
            &lt;addr&gt; parameters are provided, then after the diagnostic
            monitor is loaded per above, the diagnostic program,
            &lt;diagnostic_filename.sav&gt;, is additionally loaded into
            memory. Program execution begins as at the address specified by
            the &lt;addr&gt; parameter.
          </p>
          <p>
            Note: Loading diagnostic programs this way does not require a
            working boot device such as a disk drive or magtape because the
            console program loads the executable into memory.
          </p>
          <b>--help</b>
          <ul>
            <p>Print help message.</p>
          </ul>
          <p>Valid options are:</p>
          <ul>
            <b>--mt</b>
            <ul>
              <p>
                When the <b>--mt</b> option is provided, this command will
                load the "SMMAG" magtape diagnostic monitor into memory
                instead of the "SMMON" disk diagnostic montor in the following
                order:
                <ul>
                  <p>
                    SUBSM from diag/subsm.sav, and<br>
                    SMDDT from diag/smddt.sav, and<br>
                    SMMAG from diag/smmag.sav.<br>
                  </p>
                </ul>
              </p>
            </ul>
          </ul>
          <p>Example:</p>
          <ul>
            <p><b>go diag/dsdza.sav 30001</b></p>
            <ul>
              <p>
                Executes the DSDZA diagnostic using the "SMMON"
                diagnostic monitor beginning at address 30001.
              </p>
            </ul>
          </ul>
        </td>
      </tr>
<!--- ha command -->
      <tr>
        <td style="vertical-align:top" align="center"><b>ha</b></td>
        <td align="left">
          <p><b>Halt</b></p>
          <p>
            <span style="color: #ff0000">
              This command is deprecated. Use the "cpu --halt" command instead.
            </span>
          </p>
          <p>Usage: ha [--help]</p>
          <p>
            With no options provided, the "ha" command will halt the KS10 CPU.
          </p>
          <b>--help</b>
          <ul>
            <p>Print "help" message.</p>
          </ul>
        </td>
      </tr>
<!--- he command -->
      <tr>
        <td style="vertical-align:top" align="center"><b>he</b></td>
        <td align="left">
          <p><b>He[lp]</b></p>
          <p>The "help" command prints a summary of the available commands</p>
          <p>Usage: he[lp]</p>
        </td>
      </tr>
<!--- hs command -->
      <tr>
        <td style="vertical-align:top" align="center"><b>hs</b></td>
        <td align="left">
          <p><b>Halt Status</b></p>
          <p>
            The "hs" command prints the contents of the "Halt Status Block".
          </p>
          <p>Usage: hs</p>
        </td>
      </tr>
<!--- lp command -->
      <tr>
        <td style="vertical-align:top" align="center"><b>lp</b></td>
        <td align="left">
          <p><b>Line Printer Interface</b></p>
        </td>
      </tr>
<!--- mr command -->
      <tr>
        <td style="vertical-align:top" align="center"><b>mr</b></td>
        <td align="left">
          <p><b>Master Reset</b></p>
          <p>The "mr" command resets KS10 and all of the peripherals.</p>
          <p>Usage: mr [--help] [--on | --off | --status]</p>
          <p>
            With no options will this command will momentarily reset the KS10
            and then allow the KS10 to begin execution from cold start.
          </p>
          <p>
            When the KS10 is started from <b>RESET</b>, the KS10 will perform
            a selftest and initialize the ALU. When the microcode
            initialization is completed, the KS10 will enter the <b>HALT</b>
            state and wait for further console interaction.
          </p>
          <b>--help</b>
          <ul>
            <p>Print "mr help" message.</p>
          </ul>
          <p>Valid options are:</p>
          <ul>
            <b>--on</b>
            <ul>
              <p>Continuously reset the KS10.</p>
            </ul>
            <b>--off </b>
            <ul>
              <p>Unreset the KS10.</p>
            </ul>
            <b>--stat[us]</b>
            <ul>
              <p>Dislay reset status.</p>
            </ul>
          </ul>
        </td>
      </tr>
<!--- mt command -->
      <tr>
        <td style="vertical-align:top" align="center"><b>mt</b></td>
        <td align="left">
          <p><b>Magtape Interface</b></p>
          <p>
            The "mt" commmand provides an interface to configure and operate
            the TM03 Tape Controller/Formatter and one or more TU77 Tape
            Transports.
          </p>
          <p>Usage: mt [--help] &lt;command&gt; [&lt;args&gt;]</p>
          <ul>
            <b>--help</b>
            <ul>
              <p>Print "mt" help message.</p>
              <p>See also:</p>
              <ul>
                <b>
                  mt boo[t]   --help<br>
                  mt deb[ug] --help<br>
                  mt dum[p]   --help<br>
                  mt era[se]  --help<br>
                  mt mou[nt]  --help<br>
                  mt pre[set] --help<br>
                  mt res[et]  --help<br>
                  mt rew[ind] --help<br>
                  mt spa[ce]  --help<br>
                  mt sta[t]   --help<br>
                  mt tes[t]   --help<br>
                  mt unl[oad] --help<br>
                </b>
              </ul>
            </ul>
          </ul>
          <p>Valid commands are:</p>
          <ul>
            <b>boo[t]</b>
            <ul>
              <p>
                The <b>"mt boot"</b> command allows the KS10 to boot from a
                Magtape device
              </p>
              <p>Usage: mt boot [--help] &lt;options&gt;</p>
              <p><b>--help</b></p>
              <ul>
                <p>Print <b>"mt boot"</b>help.</p>
              </ul>
              <p>Valid options are:</p>
              <ul>
                <b>--base=&lt;baseaddr&gt;</b>
                <ul>
                  <p>Set the base address of the RH11.</p>
                  <p>
                    The default value of 0772440 is the only correct
                    &lt;baseaddr&gt; for the MagTape's RH11.
                    Don't change this unless you know what you are doing.
                  </p>
                </ul>
                <b>--diag[nostic]</b>
                <ul>
                  <p>
                    Boot to the diagnostic monitor program instead of normal
                    monitor.
                  </p>
                </ul>
                <b>--slave=&lt;slavenum&gt;</b>
                <ul>
                  <p>
                    Select the Magtape Slave Device for boot. Each TCU can
                    support 8 slave devices.
                  </p>
                </ul>
                <b>--tcu=&lt;tcunum&gt;</b>
                <ul>
                  <p>Select the Magtape Tape Control Unit (TCU).</p>
                  <p>
                    The KS10 could support 8 TCUs (aka formatters; aka TM03s)
                    and each TCU could support 8 Tape Drives. For now only
                    TCU 0 is implemented. Therefore the default value of 0
                    is the only correct value for &lt;tcunum&gt;.  Any non-zero
                    argument will be rejected and generate an error message.
                  </p>
                  <p>This is the same command as <b>--unit=&lt;unitnum&gt;</b><p>
                </ul>
                <b>--uba=&lt;ubanum&gt;</b>
                <ul>
                  <p>Set the Unibus Adapter (UBA) for the RH11.</p>
                  <p>
                    The default value of 3 is the only correct UBA for the
                    MagTape. Don't change this unless you know what you are
                    doing.
                  </p>
                </ul>
                <b>--unit=&lt;unitnum&gt;</b>
                <ul>
                  <p>Select the Magtape Tape Control Unit (TCU).</p>
                  <p>
                    The KS10 could support 8 TCUs (aka formatters; aka TM03s)
                    and each TCU could support 8 Tape Drives. For now only
                    TCU 0 is implemented. Therefore the default value of 0
                    is the only correct value for &lt;unitnum&gt;.  Any non-zero
                    argument will be rejected and generate an error message.
                  </p>
                  <p>This is the same command as <b>--slave=&lt;slavenum&gt;</b><p>
                </ul>
              </ul>
              <p>Examples:</p>
            </ul>
            <b>deg[ug]</b>
            <ul>
              <p>
                The <b>"mt debug"</b> command allows the Magtape system to be
                debugged by writing debug messages to the console.
	      </p>
	      <p>Usage: mt debug [--help] [--mask=&lt;debugmask&gt;]</p>
	      <b>--help</b>
	      <ul>
		<p>Print <b>"mt debug"</b> help.</p>
	      </ul>
	      <b>--mask=&lt;debugmask&gt;</b>
	      <ul>
		<p>Select debug mask.</p>
		<p>Valid &lt;debugmask&gt; values and meanings are summarized below:</p>
		<div align="left">
		  <table>
		    <thead>
		      <col width="150">
		      <col width="400">
		      <tr>
			<td colspan="2">
			  <p align="center">
			    <b>Debug Mask Descriptions</b>
			  </p>
			</td>
		      </tr>
		      <tr>
			<td><p align="center"><b>Debug Mask</b></p></td>
			<td><p align="center"><b>Description</b></p></td>
		      </tr>
		    </thead>
		    <tr>
		      <td><p align="center">0x00000000</p></td>
		      <td><p align="left">Disable MT debugging messages.</p></td>
		    </tr>
		    <tr>
		      <td><p align="center">0x00000001</p></td>
		      <td><p align="left">TOP</p></td>
		    </tr>
		    <tr>
		      <td><p align="center">0x00000002</p></td>
		      <td><p align="left">HEADER</p></td>
		    </tr>
		    <tr>
		      <td><p align="center">0x00000004</p></td>
		      <td><p align="left">UNLOAD</p></td>
		    </tr>
		    <tr>
		      <td><p align="center">0x00000008</p></td>
		      <td><p align="left">Print "Rewind" command debug info.</p></td>
		    </tr>
		    <tr>
		      <td><p align="center">0x00000010</p></td>
		      <td><p align="left">Print "Preset" command debug info.</p></td>
		    </tr>
		    <tr>
		      <td><p align="center">0x00000020</p></td>
		      <td><p align="left">Print "Erase" command debug info.</p></td>
		    </tr>
		    <tr>
		      <td><p align="center">0x00000040</p></td>
		      <td><p align="left">Print "Write Tape Mark" debug info.</p></td>
		    </tr>
		    <tr>
		      <td><p align="center">0x00000080</p></td>
		      <td><p align="left">Print "Read Forward" command debug info.</p></td>
		    </tr>
		    <tr>
		      <td><p align="center">0x00000100</p></td>
		      <td><p align="left"></p>Print "Read Reverse" command debug info.</td>
		    </tr>
		    <tr>
		      <td><p align="center">0x00000200</p></td>
		      <td><p align="left">Print "Write Check Forward" command debug info.</p></td>
		    </tr>
		    <tr>
		      <td><p align="center">0x00000400</p></td>
		      <td><p align="left">Print "Write Check Reverse" command debug info.</p></td>
		    </tr>
		    <tr>
		      <td><p align="center">0x00000800</p></td>
		      <td><p align="left">Print "Write Forward" command debug info.</p></td>
		    </tr>
		    <tr>
		      <td><p align="center">0x00001000</p></td>
		      <td><p align="left">Print "Space Forward" command debug info.</p></td>
		    </tr>
		    <tr>
		      <td><p align="center">0x00002000</p></td>
		      <td><p align="left">Print "Space Reverse" command debug info.</p></td>
		    </tr>
		    <tr>
		      <td><p align="center">0x00004000</p></td>
		      <td><p align="left">Print BOT and EOT debug info.</p></td>
		    </tr>
		    <tr>
		      <td><p align="center">0x00008000</p></td>
		      <td><p align="left">Print delay and timing debug info.</p></td>
		    </tr>
		    <tr>
		      <td><p align="center">0x00010000</p></td>
		      <td><p align="left">Print tape file validation debug info.</p></td>
		    </tr>
		    <tr>
		      <td><p align="center">0x00020000</p></td>
		      <td><p align="left">Print data debug info.</p></td>
		    </tr>
		    <tr>
		      <td><p align="center">0x00040000</p></td>
		      <td><p align="left">Print tape position debug info.POS</p></td>
		    </tr>
		  </table>
		</div>
	      </ul>
            </ul>
            <b>dum[p]</b>
            <ul>
              <p>
                The <b>"mt dump"</b> command prints a "dump" of the RH11 registers,
                the TM03 regisers, and the tape transport registgers.
              </p>
            </ul>
            <b>era[se]</b>
            <ul>
              <p>
                The <b>"mt erase"</b> command writes an erase gap on the Magtape at
                the current location. This is accomplished by issuing an "erase"
                command to the selected tape transport.
              </p>
            </ul>
            <b>mou[nt]</b>
            <ul>
              <p>
                The <b>"mt mount"</b> command allows the Magtape configuration
                to be set. On a DEC KS10 system, these controls would be located
                on the Magtape drive. This includes selecting one of the many tape
                drives and then:
                <ol>
                  <li>Setting the Tape Drive Present or Not Present</li>
                  <li>Attaching a Tape File</li>
                  <li>Setting the tape density</li>
                  <li>Setting the tape format</li>
                  <li>Setting the tape length</li>
                  <li>Setting the tape protection (Write Enabled or Write Locked)</li>
                  <li>Setting the Tape Drive on-line or off-line</li>
                </ol>
              </p>
              <p>
                The KS10 system could support 8 Tape Formatters or Tape Control Units
                (TCUs) and each TCU could support 8 Tape Drives (Units). In the KS10
                FPGA, not all TCU and slaves are implemented. See below.
              </p>
              <p>
                The Tape Drive can be unmounted by issuing the "mt unload" command.
              </p>
              <p>Usage: mt mount [--help] [options]</p>
              <b>--help</b>
              <ul>
                <p>Print <b>"mt mount"</b>help.
              </ul>
              <p>Valid options are:</p>
              <ul>
                <b>--attach=&lt;filename&gt;</b>
                <ul>
                  <p>
                    Attach the Tape File to the selected device. The file
                    must have read permissions and must have write
                    permissions if the device is not Write Locked. See below.
                    This command will not create a new file. If you want to
                    mount an empty Tape File, create a zero length file and
                    attach it.
                  </p>
                </ul>
                <b>--density=&lt;densitynum&gt;</b>
                <ul>
                  <p>Set the Magtape density.</p>
		  <p>Valid &lt;densitynum&gt; arguments are:</p>
		  <ul>
                    <p>
		      "800" which is 800 BPI NRZ mode, or<br>
                      "1600" which  is 1600 BPI Phase Encoded mode.
		    </p>
                    <p>The default density is "1600" BPI.</p>
		  </ul>
                  </p>
                </ul>
                <b>--format=&lt;formattype&gt;</b>
                <ul>
                  <p>Select the Magtape format.</p>
		  <p>Valid &lt;formattype&gt; arguments are:</p>
		  <ul>
		    <p>
                      "CORE" which is PDP-10 Core Dump format, or<br>
		      "NORM" which is PDP-10 Normal Mode format.
		    </p>
                    <p>The default format is "CORE".</p>
		    </ul>
                  </p>
                </ul>
                <b>--length=&lt;tapelength&gt;</b>
                <ul>
                  <p>Select Tape length in feet.</p>
		  <p>
		    Valid &lt;tapelength&gt; arguments are between 300
		    feet to 3600 feet.
		  </p>
		  <p>
		    This is just used to calcululate how long a rewind
                    should take but is otherwise irrelevant.
		  </p>
		  <p>The default tape length is 2400 feet.</p>
                </ul>
                <b>--online={t|f}</b>
                <ul>
                  <p>
                    Set the Media Online(MOL) status for the selected Tape
                    Drive (slave). The default is offline.
                    This setting is reflected in the Media On-line bit in
                    the Magtape Drive Status Register (MTDS[MOL]) for the
                    selected Tape Drive.
                  </p>
                </ul>
                <b>--present={t|f}</b>>
		<ul>
		  <p>
                    Set the \'Drive Present\' status for the selected Tape
                    Drive (slave). The default is not present.
                    This setting is reflected in the Drive Present bit in the
                    Magtape Drive Status Register (MTDS[DPR]) for the
                    selected Tape Drive.
                    The default Unit is 0.
                  </p>
		</ul>
                <b>--tcu=tcunum</b>
                <ul>
                  <p>
                    Select the Magtape Tape Control Unit (TCU). Presumably the
                    KS10 could support 8 TCUs (aka formatters; aka TM03s) and
                    each TCU could support 8 Tape Drives. For now only TCU 0
                    is implemented. Any non-zero argument will be rejected and
                  </p>
                </ul>
                <b>--unit=unitnum</b>
                <ul>
                  <p>
                    Select the Magtape Unit (Slave Device). Each TCU can
                    support 8 Tape Drives. For now only Unit 0 is implemented.
                    Any non-zero argument will generate an error message.
                    generate an error message. The default Unit is 0.
                  </p>
                </ul>
                <b>--wlock={t|f}</b>
                <ul>
                  <p>
                    Set Write Lock (WRL) status for the selected Tape Drive
                    (slave). This simulates the \write ring\ function
                    that was provided by the tape media. The default is
                    Write Locked.
                    This setting is reflected in the Write Lock bit in the
                    Magtape Drive Status Register (MTDS[WRL])for the
                    selected Tape Drive.
                  </p>
                </ul>
                <b>--print</b>
                <ul>
                  <p>
                    Print the configuration for all drives and exit.
                  </p>
                </ul>
              </ul>
	      <p>Example:</p>
              <ul>
		<p>
		  <b>mt mount --slave=0 --file=red405a2.tap --present=t --online=t --wprot=t --slave=2 --present=f</b>
		</p>
		<p>
		  Set Tape Drive 0 to indicate that the Tape Drive is present, on-line, and write
		  protected; then set Tape Drive 2 to indicate not present.
		</p>
              </ul>
            </ul>
            <b>pre[set]</b>
            <ul>
              <p>Preset the Magtape</p>
            </ul>
            <b>res[et]</b>
            <ul>
              <p>Reset the Magtape hardware</p>
            </ul>
            <b>rew[ind]</b>
            <ul>
              <p>
                The <b>"mt rewind"</b> command rewinds the magtape back to the
                beginning of the tape. This is accomplished is issuing an "rewind"
                command to the tape transport.
              </p>
            </ul>
            <b>spa[ce]</b>
            <ul>
              <p>Skip records or files on the Magtape</p>
            </ul>
            <b>sta[t]</b>
            <ul>
              <p>Print MT status</p>
            </ul>
            <b>tes[t]</b>
            <ul>
              <p>Test MT functionality</p>
            </ul>
            <b>unl[oad]</b>
            <ul>
              <p>
                The <b>"mt unload"</b> command rewinds the tape past the beginning
                of the tape and places the tape transport off-line. This is
                accomplished by issuing an "unload" command to the tape transport.
              </p>
            </ul>
          </ul>  
        </td>
      </tr>
<!--- qu command -->
      <tr>
        <td style="vertical-align:top" align="center"><b>qu</b></td>
        <td align="left">
          <p><b>Quit</b></p>
          <p>
            The "qu[it]" command closes the KS10 console and returns to the
            Linux prompt. The KS10 continues unaffected.
          </p>
          <p>Usage: quit<p>
        </td>
      </tr>
<!--- rd command -->
      <tr>
        <td style="vertical-align:top" align="center"><b>rd</b></td>
        <td align="left">
          <p><b>Read</b></p>
          <p>
            The "read" command will read from memory or Unibus IO.
            See also "wr" command.
          </p>
          <p>Usage: rd [--help] [mem &lt;addr&gt; | io &lt;addr&gt;]</p>
          <b>--help</b>
          <ul>
            <p>Print <b>"rd help"</b> message.</p>
          </ul>
          <p>Valid commands are:</p>
          <ul>
            <b>mem</b>
            <ul>
              <p>Read from memory</p>
              <p>Usage: rd mem &lt;addr&gt;</p>
              <p>&lt;addr&gt; is a valid KS10 memory address.</p>
            </ul>
            <b>io</b>
            <ul>
              <p>Read from IO</p>
              <p>Usage: rd io &lt;addr&gt;</p>
              <p>&lt;addr&gt; is a valid KS10 IO address.</p>
            </ul>
          </ul>
          <p>Example:</p>
          <ul>
            <b>rd mem 020000</b>
            <ul>
              <p>
                Read and print the contents of memory at address 20000 (octal).
              </p>
            </ul>
          </ul>
        </td>
      </tr>
<!--- rp command -->
      <tr>
        <td style="vertical-align:top" align="center"><b>rp</b></td>
        <td align="left">
          <p><b>RP Disk Drive Interface</b></p>
          <p>The "rp" commmand provides an interface to configure and
            operate the RPxx disk drive.
          </p>
          <p>Usage: rp [--help] &lt;command&gt; [&lt;args&gt;]</p>
          <ul>
            <b>--help</b>
            <ul>
              <p>Print <b>"rp"</b> help message.</p>
            </ul>
          </ul>
          <p>Valid commands are:</p>
          <ul>
            <b>boot</b>
            <ul>
              <p>
                The <b>"rp boot"</b> command boots the KS10 from a disk drive.
              </p>
              <p>Usage: rp boot [--help] &lt;options&gt;</p>
              <ul>
                <b>--help</b>
                <ul>
                  <p>Print <b>"rp boot"</b> help message.</p>
                </ul>
              </ul>
              <p>Valid options are:</p>
              <ul>
                <b>--base=addr</b>
                <ul>
                  <p>Set the base address of the RH11.</p>
                  <p>
                    The default value of
                    0776700 is the only correct base address for the disks.
                    Don't change this unless you know what you are doing.
                    The default base address is 0776700.
                  </p>
                </ul>
                <b>--diag[nostic]</b>
                <ul>
                  <p>
                    Boot to the diagnostic monitor program instead of normal
                    monitor.
                  </p>
                </ul>
                <b>--print</b>
                <ul>
                  <p>Print the boot parameters and exit. Do not boot.</p>
                </ul>
                <b>--uba=num</b>
                <ul>
                  <p>Set the Unibus Adapter (UBA) for the RH11.</p>
                  <p>
                    The default value of 1 is the only correct UBA for the
                    disk. Don't change this unless you know what you are
                    doing.
                  </p>
                </ul>
                <b>--unit=unitnum</b>
                <ul>
                  <p>Set the boot disk unit. The default unit is 0.</p>
                </ul>
              </ul>
              <p>Examples:</p>
            </ul>
            <b>conf[ig]</b>
            <ul>
              <p>
                The <b>"rp conf[ig]"</b> command allows the RPxx configuration
                to be set and stored on the file system. On a real DEC KS10
                system, these controls would be located on the disk drive. The
                configurations provided with this command is written to the RP
                Console Control Register (RPCCR).
              </p>
              <p>
                Usage: rp config [--help] [--unit=[0-7] &lt;options&gt;
                [unit=[0-7] &lt;options&gt;]]
              </p>
              <p>
                With no arguments, the command prints the current RPxx
                configuration.
              </p>
              <ul>
                <b>--help</b>
                <ul>
                  <p>Print <b>"rp config"</b> help message.</p>
                </ul>
              </ul>
              <ul>
                <b>--unit</b>
                <ul>
                  <p>Select the RPxx unit to be configured.</p>
                </ul>
              </ul>
              <p>Valid options are:</p>
              <ul>
                <b>--dpr={t[rue] | f[alse]}</b>
                <ul>
                  <p>
                    Set the Drive Present status for the selected Disk Drive
                    This setting is reflected in the Drive Present bit in the
                    Disk Drive Status Register (RPDS[DPR]) for the selected
                    Disk Drive.
                  </p>
                </ul>
                <b>--mol={t[rue] | f[alse]}</b>
                <ul>
                  <p>
                    Set the Media Online(MOL) status for the selected Disk
                    Drive. This setting is reflected in the Media On-line
                    bit in the Disk Drive Status Register (RPDS[MOL]) for
                    the selected Disk Drive.
                  </p>
                </ul>
                <b>--wrl={t[rue] | f[alse]}</b>
                <ul>
                  <p>
                    Set the Write Lock (WRL) status for the selected Disk Drive.
                    This setting is reflected in the Write Lock bit in the
                    Disk Drive Status Register (RPDS[WRL]) for the selected
                    Disk Drive.
                  </p>
                </ul>
              </ul>
              <p>Examples:</p>
            </ul>
            <b>dump</b>
            <ul>
              The <b>"rp dump"</b> command prints the contents of the RPxx
              registers.
              <p>Usage: rp dump</p>
              <p>This command accepts no arguments.</p>
            </ul>
            <b>reset</b>
            <ul>
              <p>
                The <b>"rp reset"</b> resets the RH11/RPxx by issuing a
                Controller Clear to the RH11. This is accomplished by
                asserting the RHCS2[CLR] bit.
              </p>
            </ul>
            <ul>
              <p>
              </p>
            </ul>
            <b>stat</b>
            <ul>
              <p>
                The <b>"rp stat"</b> provides visibilty to the RPxx controller
                state machine.
              </p>
              <p>
                Without arguments, the <b>"rp stat"</b> command prints the
                status of the RP state machine.
              </p>
              <p>Usage: rp stat [--help] [--sum[mary]]</p>
              <b>--help</b>
              <ul>
                <p>Print <b>"rp stat"</b> help message.</p>
              </ul>
              <b>--sum[mary]</b>
              <ul>
                <p>Print summary only.</p>
              </ul>
            </ul>
            <b>test</b>
            <ul>
              <p>
                The <b>"rp test"</b> command performs various tests on the RH11
                and RP disks.
              </p>
              <p>Usage: rp test [--help] command</p>
              <b>--help</b>
              <ul>
                <p>Print "rp test" help.</p>
              </ul>
              <p>Valid "rp test" commands are:</p>
              <b>--dump</b>
              <ul>
                <p>Dump registers.</p>
              </ul>
              <b>--fifo</b>
              <ul>
                <p>Test RH11 FIFO (aka SILO)</p>
              </ul>
              <b>--init</b>
              <ul>
              <p>Test RH11 and RP initialization</p>
              </ul>
              <b>--read</b>
              <ul>
                <p>Test RP read operations</p>
              </ul>
              <b>--reset</b>
              <ul>
                <p>Reset RH11 and RP functions</p>
              </ul>
              <b>--write</b>
              <ul>
                <p>Test RP write operations</p>
              </ul>
              <b>--wrchk</b>
              <ul>
                <p>Test RP write check operation</p>
              </ul>
            </ul>
        </td>
      </tr>
<!--- si command -->
      <tr>
        <td style="vertical-align:top" align="center"><b>si</b></td>
        <td align="left">
          <p><b>Step Instruction</b></p>
          <p>The "si" command steps the KS10 one or more instructions.</p>
          <p>Usage: si [--help] &lt;step count&gt;</p>
          <p><b>--help</b></p>
          <ul>
            <p>Print "help" message.</p>
          </ul>
          <p>Example:</p>
          <ul>
            <b>si 3</b>
            <ul>
              <p>Step 3 instructions.</p>
            </ul>
          </ul>
         </td>
      </tr>
<!--- sh command -->
      <tr>
        <td style="vertical-align:top" align="center"><b>sh</b></td>
        <td align="left">
          <p><b>Shutdown</b></p>
          <p>
            The "sh" command shuts down the KS10 monitor program:
            either TOPS10 or TOPS20.
          </p>
          <p>
            It accomplishes this by depositing non-zero data in KS10 memory
            location 30.
            This causes TOPS20 to shut down without issuing a warning.
          </p>
          <p>See
            <a href="wiki/Console-Interface#con-ks10-halt-switch">
              Console Interface Halt Switch Register (KS10 Memory Address
              000030)
            </a>
          </p>
          <p>Usage: sh [--help]</p>
          <b>--help</b>
          <ul>
            <p>Print "help" message.</p>
          </ul>
        </td>
      </tr>
<!--- st command -->
      <tr>
        <td style="vertical-align:top" align="center"><b>st</b></td>
        <td align="left">
          <p><b>Start Execution</b></p>
          <p>
            The "st" command starts the KS10 at supplied address. This co
            mmand sets the program counter at the specified location and
            begins execution.
          </p>
          <p>Usage: st [--help] &lt;addr&gt;</p>
          <b>--help</b>
          <ul>
            <p>Print "help" message.</p>
          </ul>
          <p>
            Start execution at the address provided by the &lt;addr&gt;
            parameter.
          </p>
          <p>Example:</p>
          <ul>
            <b>st 30000</b>
            <ul>
              <p>Begin execution at address 30000 (octal).</p>
            </ul>
          </ul>
        </td>
      </tr>
<!--- te command -->
      <tr>
        <td style="vertical-align:top" align="center"><b>te</b></td>
        <td align="left">
          <p><b>Timer Enable</b><p>
          <p>
            The "tp" commands controls the operation of the KS10 system timer.
          </p>
          <p>Usage: te [--help] [--en[able] | --dis[able]]</p>
          <p>
            <span style="color: #ff0000">
              This command is deprecated. Use the "cpu --timer" command instead.
            </span>
          </p>
          <p>
            When no options are provided, the command will display the timer
            status.
          </p>
          <b>--help</b>
          <ul>
            <p>Print "te" help.</p>
          </ul>
          <b>--en[able]</b>
          <ul>
            <p>Enable timer.</p>
          </ul>
          <b>--dis[able]</b>
          <ul>
            <p>Disable timer.</p>
          </ul>
        </td>
      </tr>
<!--- tp command -->
      <tr>
        <td style="vertical-align:top" align="center"><b>tp</b></td>
        <td align="left">
          <p><b>Trap Enable</b><p>
          <p>
            The "tp" commands controls the operation of the KS10 system traps.
          </p>
          <p>Usage: tp [--help] [--en[able] | --dis[able]]</p>
          <p>
            <span style="color: #ff0000">
              This command is deprecated. Use the "cpu --trap" command instead.
            </span>
          </p>
          <p>
            When no options are provided, the command will display the trap
            status.
          </p>
          <b>--help</b>
          <ul>
            <p>Print "tp" help.</p>
          </ul>
          <b>--en[able]</b>
          <ul>
            <p>Enable traps.</p>
          </ul>
          <b>--dis[able]</b>
          <ul>
            <p>Disable traps.</p>
          </ul>
        </td>
      </tr>
<!--- wr command -->
      <tr>
        <td style="vertical-align:top" align="center"><b>wr</b></td>
        <td align="left">
          <p><b>Write</b></p>
          <p>
            The "write" command will write to memory or Unibus IO.
            See also "rd" command.
          </p>
          <p>Usage: wr [--help} &lt;command&gt [&lt;args&gt;]</p>
          <b>--help</b>
          <ul>
            <p>Print "help" message.</p>
          </ul>
          <p>Valid commands are:</p>
          <ul>
            <b>mem</b>
            <ul>
              <p>Write to memory</p>
              <p>Usage: wr mem &lt;addr&gt; &lt;data&gt;</p>
              <p>&lt;addr&gt; is a valid KS10 memory address.</p>
              <p>&lt;data&gt; is a 36-bit value.</p>
            </ul>
            <b>io</b>
            <ul>
              <p>Write to IO</p>
              <p>Usage: wr io &lt;addr&gt; &lt;data&gt;</p>
              <p>&lt;addr&gt; is a valid KS10 IO address.</p>
              <p>
                &lt;data&gt; is a 16-bit, 18-bit, or 36-bit value
                depending on the register width.
              </p>
            </ul>
          </ul>
          <p>Example:</p>
          <ul>
            <b>wr mem 020000 0254000</b>
            <ul>
              <p>Write 254000(octal) to address 20000 (octal).</p>
            </ul>
          </ul>
        </td>
      </tr>
<!--- zm command -->
      <tr>
        <td style="vertical-align:top" align="center"><b>zm</b></td>
        <td align="left">
          <p><b>Zero Memory</b></p>
          <p>The "zero memory" command clears all 1MW of KS10 memory.</p>
          <p>Usage: <b>zm</b></p>
          <p>This command accepts no arguments</p>
        </td>
      </tr>
    </table>
  </div>>
<table>  

<h2>Command Line Editor Control Keys</h2>

<p>The following command line editor control keys are implemented:</p>

<div>
  <div align="center">
    <table border="1">
      <thead>
        <col width="100">
        <col width="600">
        <tr>
          <td colspan="2">
            <p align="center">
              <b>Command Line Editor Control Keys</b>
            </p>
          </td>
        </tr>
        <tr>
          <td><p align="center"><b>Keystroke</b></p></td>
          <td><p align="center"><b>Description</b></p></td>
        </tr>
      </thead>
      <tr>
        <td><p align="center">^A</p></td>
        <td><p align="left">Move to beginning of line</p></td>
      </tr>
      <tr>
        <td><p align="center">^B</p></td>
        <td><p align="left">Move backward one character</p></td>
      </tr>
      <tr>
        <td><p align="center">^D</p></td>
        <td><p align="left">Delete the character under the cursor</p></td>
      </tr>
      <tr>
        <td><p align="center">^E</p></td>
        <td><p align="left">Move to end of line</p></td>
      </tr>
      <tr>
        <td><p align="center">^F</p></td>
        <td><p align="left">Move forward one character</p></td>
      </tr>
      <tr>
        <td><p align="center">^K</p></td>
        <td><p align="left">Delete from cursor to end of line</p></td>
      </tr>
      <tr>
        <td><p align="center">^L</p></td>
        <td><p align="left">Redraw command line</p></td>
      </tr>
      <tr>
        <td><p align="center">^N</p></td>
        <td><p align="left">Next line</p></td>
      </tr>
      <tr>
        <td><p align="center">^P</p></td>
        <td><p align="left">Previous line</p></td>
      </tr>
      <tr>
        <td><p align="center">^T</p></td>
        <td>
          <p align="left">
            Transpose the character under the cursor and the previous
            character.
          </p>
        </td>
      </tr>
      <tr>
        <td><p align="center">^U</p></td>
        <td><p align="left">Clear line</p></td>
      </tr>
    </table>
  </div>
<div>

<h2>Command Line Editor Cursor Keys</h2>

<p>The following command line editor cursor keys are implemented:</p>

<div>
  <div align="center">
    <table border="1">
      <thead>
        <col width="100">
        <col width="600">
        <tr>
          <td colspan="2">
            <p align="center">
              <b>Command Line Editor Cursor Keys</b>
            </p>
          </td>
        </tr>
        <tr>
          <td><p align="center"><b>Keystroke</b></p></td>
          <td><p align="center"><b>Description</b></p></td>
        </tr>
      </thead>
      <tr>
        <td><p align="center">BKSP</p></td>
        <td>
          <p align="left">
            Backspace and delete the character under the cursor.
          </p>
        </td>
      </tr>
      <tr>
        <td><p align="center">DEL</p></td>
        <td><p align="left">Delete the character under the cursor</p></td>
      </tr>
      <tr>
        <td><p align="center">HOME</p></td>
        <td><p align="left">Move to beginning of line</p></td>
      </tr>
      <tr>
        <td><p align="center">END</p></td>
        <td><p align="left">Move to end of line</p></td>
      </tr>
      <tr>
        <td><p align="center">CURSOR UP</p></td>
        <td><p align="left">Previous line</p></td>
      </tr>
      <tr>
        <td><p align="center">CURSOR DOWN</p></td>
        <td><p align="left">Next line</p></td>
      </tr>
      <tr>
        <td><p align="center">CURSOR RIGHT</p></td>
        <td><p align="left">Move forward one character</p></td>
      </tr>
      <tr>
        <td><p align="center">CURSOR LEFT</p></td>
        <td><p align="left">Move backward one character</p></td>
      </tr>
    </table>
  </div>
<div>

<h2>Console Character Manipulation</h2>

<p>
  When the console is acting as a console CTY for the KS10, some of the
  keystrokes that would normally control the console program are directed to
  the KS10 instead of the console program.
</p>

<p>
  When the KS10 is halted or disconnected from the KS10 (via the ^E key), the
  default operation of these keys are restored.
</p>

<p>
  The CTY character manipulation that is performed by the console is:
</p>

<div>
  <div align="center">
    <table border="1">
      <thead>
        <col width="100">
        <col width="600">
        <tr>
          <td colspan="2">
            <p align="center">
              <b>Console Character Manipulation</b>
            </p>
          </td>
        </tr>
        <tr>
          <td><p align="center"><b>Keystroke</b></p></td>
          <td><p align="center"><b>Description</b></p></td>
        </tr>
      </thead>
      <tr>
        <td><p align="center">^C</p></td>
        <td>
          <p align="left">
            ^C is caught and sent to the KS10 monitor program instead of
            performing the default <code>INTR</code> action to the console
            program.
          </p>
        </td>
      </tr>
      <tr>
        <td><p align="center">^E</p></td>
        <td>
          <p align="left">
            ^E will disconnect the console from the KS10 CTY and escape back
            to the <code>KS10></code> console prompt.<br><br> You can
            re-connect back to the KS10 at any time with the <code>CO</code>
            (Continue) command. If the KS10 is still running, the the
            <code>CO</code> command will re-attach the console to the
            KS10. If the KS10 is halted, the <code>CO</code> command will
            restart the KS10 and then attach the console to the KS10.<br><br>
            When you type ^E to disconnsect the console from the KS10, the
            default signal actions for ^C <code>QUIT</code>,
            ^Z <code>SUSP</code>, and ^\ <code>QUIT</code> characters are
            restored.<br><br> If you want to exit from a running KS10 program
            program back to the Linux shell, type "^E^C".
          </p>
        </td>
      </tr>
      <tr>
        <td><p align="center">^L</p></td>
        <td>
          <p align="left">
            ^L will set the printer on-line. This is useful for the interacting
            with the DSLPA diagnostic that keeps settting the printer off-line.
          </p>
        </td>
      </tr>
      <tr>
        <td><p align="center">^T</p></td>
        <td>
          <p align="left">
            ^T prints the current program counter, prints the memory contents
            at the current program counter, and disassmbles the current
            instruction. This command generally satifies my curiousity about
            "what's it doing?".<br><br>
            This capability is a hardware enhancement to the KS10 FPGA whereby
            the contents of the Program Counter and Instruction Register are
            available to the console and and does not require the KS10 to be
            operating. The output looks something like:
<pre>
057713  712153 000010   712 03 0 13 000010      RDIO    3,10(13)
</pre>
           or
<pre>
021627  606000 000400   606 00 0 00 000400      TRNN    400
</pre>
          </p>
        </td>
      </tr>
      <tr>
        <td><p align="center">^Z</p></td>
        <td>
          <p align="left">
            ^Z is caught and sent to the KS10 monitor program instead of
            performing the default <code>SUSP</code> action to the console
            program.
          </p>
        </td>
      </tr>
      <tr>
        <td><p align="center">^\</p></td>
        <td>
          <p align="left">
            ^\ is caught and sent to the KS10 monitor program instead of
            performing the default <code>QUIT</code> action to the console
            program.
          </p>
        </td>
      </tr>
      <tr>
        <td colspan="2">
          <p>
            Note: You can type an escape character before the ^E, ^T, and ^L
            which will send the ^E, ^T, or ^L character to the monitor running
            on the KS10 instead of performing the operations described above.
          </p>
        </td>
      </tr>
    </table>
  </div>
<div>

<h2>Status</h2>

<p>
  The Console Processor's software constantly evolving as required to support
  FPGA development.
</p>

