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
            <li><b>!</b></li>
            <ul>
              <li>will start a shell</li>
            </ul>
            <li><b>! ls -al</b></li>
            <ul>
              <li>will list the current directory</li>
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
          <p>usage: br[0-3] [options] [--mask maskbits]</p>
          <p>
            There are four sets of breakpoint registers. The breakpoint(s) are
	    selected as follows:
          </p>
          <ul>
            <li><b>br </b> : Will select all breakpoints</li>
            <li><b>br0</b> : Will select breakpoint 0</li>
            <li><b>br1</b> : Will select breakpoint 1</li>
            <li><b>br2</b> : Will select breakpoint 2</li>
            <li><b>br3</b> : Will select breakpoint 3</li>
          </ul>
          <p>
            When no options are provided, the command will display the selected
	    breakpoint's configuration.
          </p>
          <p>Valid options are:</p>
          <ul>
            <li><b>--help</b></li>
            <ul>
              <li>Print help message and exit.</li>
            </ul>
          </ul>
          <p>
            Exactly one (and only one) of the following <i>options</i>
            must be provided:
          </p>
          <ul>
            <li><b>--disable</b></li>
            <ul>
              <li>Disable the specified breakpoint and exit.</li>
            </ul>       
            <li><b>--fetch addr</b></li>
            <ul>
              <li>Break on an instruction fetch at the specified address.</li>
            </ul>       
            <li><b>--mem addr</b></li>
            <ul>
              <li>
		Break on a memory read or memory write at the specified	address.
	      </li>
            </ul>       
            <li><b>--memrd addr</b></li>
            <ul>
              <li>Break on a memory read at the specified address.</li>
            </ul>
            <li><b>--memwr addr</b></li>
            <ul>
              <li>Break on a memory write at the specified address.</li>
            </ul>       
            <li><b>--io addr</b></li>
            <ul>
              <li>
		Break on an IO read or an IO write at the specified address.
	      </li>
            </ul>       
            <li><b>--iord addr</b></li>
            <ul>
              <li>Break on an IO read at the specified adress.</li>
            </ul>
            <li><b>--iowr addr</b></li>
            <ul>
              <li>Break on an IO write at the specified adress.</li>
            </ul>       
            <li><b>--raw brar,brmr</b></li>
            <ul>
              <li>Provide low level inputs to the Debug Breakpoint Address
                Register (BRAR) and Debug Breakpoint Mask Register (BRMR).
                See the register descriptions for usage.
              </li>
            </ul>
          </ul>
          <p>The addr parameter may be modified with the "mask" option:</p>
          <ul>
            <li><b>--mask maskbits</b></li>
            <ul>
              <li>
                Set an address match mask. This parameter modifies the
		specified address. The mask parameter is a 22-bit constant
		that is masked against bits 14-35 of the address bus.
                Bits that are asserted in the address mask are ignored when
                performing the address match comparison.
                <p>The default mask is 0 and therefore all address bits are
                  relevant to the address match logic.
                </p>
                <p>
                  If maskbits is "3", the two LSBs of the address comparison
                  are ignored. See example below.
                </p>
              </li>
            </ul>
          </ul>
          <p>
            The addr, mask, brar and brmr parameters described above are
	    22-bit constants that are matched against the KS10 Backplane Bus
	    address bits 14-35.
          </p>
          <p>Examples:</p>
          <ul>
            <li><b>br</b> with no options will print the status of all four
	      breakpoint settings.
	    </li>
            <li><b>br0</b> with no otions will print the status of breakpoint
	      #0.
	    </li>
            <li><b>br --disable</b> will disable all breakpoints.</li>
            <li><b>br1 --disable</b> will disable breakpoint #1.</li>
            <li>
              <b>br2 --fetch 030000</b> will configure breakpoint #2 to break
	      on an instruction fetch at address 030000.
            </li>
            <li>
              <b>br2 --fetch 030000 --mask 3</b> will configure breakpoint #2
	      to break on any instruction fetch between address 030000 and
	      address 030003.
            </li>
            <li>
              <b>br3 --io 03772440 --mask 037</b>
              will configure breakpoint #3 trigger on either IO Reads or IO
	      Writes to the Magtape Controller. The Magtape Controller has an
	      IO addresses range from 03772440 to 03772477 inclusive.
            </li>
          </ul>
        </td>
      </tr>
<!--- ce command -->
      <tr>
        <td style="vertical-align:top" align="center"><b>ce</b></td>
        <td align="left">
          <p><b>Cache Enable</b><p>
          <p>The "ce" commands controls the operation of the KS10 cache.</p>
          <p>Usage: ce [options]</p>
          <p>
	    <span style="color: #ff0000">This command is deprecated. Use
	      the "cpu --cache" command instead.</span>
	  </p>
          <p>
	    When no options are provided, the command will display the cache
	    status.
	  </p>
          <p>Valid options are:</p>
          <ul>
            <li><b>--en[able]</b></li>
            <ul> 
              <li>Enable the cache.</li>
            </ul>
            <li><b>--dis[able]</b></li>
            <ul>
              <li>Disable the cache.</li>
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
            <li><b>--reset</b></li>
            <ul> 
              <li>Reset the KS10 and peripherals</li>
            </ul>
            <li><b>--stat[us]</b></li>
            <ul> 
              <li>Display KS10 CPU status.</li>
            </ul>
            <li><b>--co[ntinue]</b></li>
            <ul> 
              <li>Continue the KS10 CPU from a halted state.</li>
            </ul>
            <li><b>--ha[lt]</b></li>
            <ul>
              <li>Halt the KS10 CPU.</li>
            </ul>
            <li><b>--step [count]</b></li> 
            <ul>
              <li>Single step the KS10 CPU one or more instructions.</li> 
            </ul>
            <li><b>--cache {en[able] | di[sable]}</b></li>
            <ul>
              <li>Control the KS10 cache.</li> 
            </ul>
            <li><b>--timer {en[able] | di[sable]}</b></li>
            <ul>
              <li>Control the KS10 timer system.</li> 
            </ul>
            <li><b>--trap {en[able]  | di[sable]}</b></li>
            <ul>
              <li>Control the KS10 traps system.</li> 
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
            the KS10. If the KS10 is halted, this command will cause the
            KS10 to continue execution from the
            location where is was halted.
          <p>
          <p>
	    <span style="color: #ff0000">This command is deprecated.
	      Use the "cpu" command instead.</span>
	  </p>
          <p>Usage: co [--help]<p>
          <ul>  
            <li><b>--help</b></li>
            <ul>
              <li>Print a "help" message for this command.</li> 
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
          <p>Usage: da [--help] address [length]</p>
          <p>
            When no options are provided, the command will disassemble the
            instruction at the specified <i>address</i>.
          </p>
          <p>
            When a <i>length</i> parameter is provided, the command will
            disassmble the number of instructions specified.
          </p>
          <li><b>--help</b></li>
          <ul>
            <li>Print a "help" message for this command.</li> 
          </ul>
        </td>
      </tr>
<!--- du command -->
      <tr>
        <td style="vertical-align:top" align="center"><b>du</b></td>
        <td align="left">
          <p><b>DUP11 Interface</b></p>
          <p>
            The "du[p]" command provides an interface to configure
            and test the DUP11 device.
          </p>
          <p>Usage: dup &lt;command&gt; [&lt;args&gt;]</p>
          <p>Valid commands are:</p>
          <ul>
            <li><b>dup conf[ig]</b></li>
            <ul>
              <li>Print or modify the DUP11 configuration.
                <p>Usage: <b>dup conf[ig]</b> [&lt;args&gt;]</p>
                <p>
		  With no arguments, the command prints the current
		  configuration.
		</p>
                <p>Valid arguments2 are:</p>
                <ul>
                  <li><b>[--help]</b></li>
                  <ul>
                    <li>Print <b>"DUP config"</b> help.</li>
                  </ul>
                  <li><b>[--loop={t[rue]} | {f[alse}]</b></li> 
                  <ul>
                    <li>Set status of H325 loopback plug.</li>
                  </ul>
                  <li><b>[--h325={t[rue]} | {f[alse}]</b></li>
                  <ul>
                    <li>Set status of H325 loopback plug.</li>
                  </ul>
                  <li><b>[--ri={t[rue]}  | {f[alse}]</b></li>
                  <ul>
                    <li>Set Ring Indication state.</li>
                  </ul>
                  <li><b>[--ctr={t[rue]} | {f[alse}]</b></li>
                  <ul>
                    <li>Set Clear to Send state.</li>
                  </ul>
                  <li><b>[--dsr={t[rue]} | {f[alse}]</b></li>
                  <ul>
                    <li>Set Data Set Ready state.</li>
                  </ul>
                  <li><b>[--dcd={t[rue]} | {f[alse}]</b></li>
                  <ul>
                    <li>Set Data Carrier Detect state.</li>
                  </ul>
                  <li><b>[--w3={t[rue]} | {f[alse}]  </b></li>
                  <ul>
                    <li>Install or remove jumper W3.</li>
                  </ul>
                  <li><b>[--w5={t[rue]} | {f[alse}] </b></li>
                  <ul>
                    <li>Install or remove jumper W5.</li>
                  </ul>
                  <li><b>[--w6={t[rue]} | {f[alse}]</b></li>
                  <ul>
                    <li>Install or remove jumper W6.</li>
                  </ul>
                </ul>
              </li>
            </ul>
          </ul>
          <ul>
            <li><b>dup dump</b></li>
            <ul>
              <li>Dump DUP11 registers. This command allows no options.</li>
            </ul>
            <li><b>dup stat[us]</b></li>
            <ul>
              <li>Dump DUP11 registers. This command allows no options.</li>
            </ul>
          </ul>
          <p>Examples:</p>
          <ul>
            <li><b>dup config</b></li>
            <ul>
              <li>Prints the DUP11 configuration</li>
            </ul>
            <li>
	      <b>dup config --w3=true --dcd=true --ri=true --loop=true</b>
	    </li>
            <ul>
              <li>Installs the W3 jumper, asserts Data Carrier Detect
                and Ring Indication and installs the H325 loopback plug.
              </li>
            </ul>
            <li><b>dup dump</b></li>
            <ul>
              <li>Dump the DUP11 registers</li>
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
            The "dz" command provides an interface to to configure and
            test the DZ11 device.
          </p>
          <p>Usage: dz [--help] &lt;command&gt; [&lt;args&gt;]</p>
          <p>Valid commands are:</p>
          <ul>
            <li><b>conf[ig]</b>
              <ul>
		<li>
                  Print or modify the DZ11 configuration.
                  <p>Usage: <b>dz conf[ig]</b> [&lt;args&gt;]</p>
                  <p>
		    With no arguments, the command prints the current
		    configuration.
		  </p>
                  <p>Valid arguments are:</p>
                  <ul>
                    <li><b>[--help]</b></li>
                    <ul>
                      <li>Print <b>dz config</b> help message.</li>
                    </ul>
                    <li><b>[--line=linenum]</b></li> 
                    <ul>
                      <li>Set line number.</li>
                    </ul>
                    <li><b>[--co={t[rue]} | {f[alse}]</b></li>
                    <ul>
                      <li>
			Set Carrier Sense state for the selected line number.
		      </li>
                    </ul>
                    <li><b>[--dtr={t[rue]} | {f[alse}]</b></li> 
                    <ul>
                      <li>
			Set Data Terminal Ready state for the selected line
			number.
		      </li>
                    </ul>
                    <li><b>[--ri={t[rue]} | {f[alse}]</b></li> 
                    <ul>
                      <li>
			Set Ring Indication state for the selected line number.
		      </li>
                    </ul>
                  </ul>
		</li>
	      </ul>
	    </li>
            <li><b>stat[us]</b>
              <ul>
                <li>Dump DZ11 registers. This command allows no options.</li>
              </ul>
	    </li>
            <li><b>test</b>
              <ul>
                <li>Test the DZ11 functionality.
                  <p>
		    The <b>dz test</b> command performs various tests on the
		    DZ11.
		  </p>
                  <p>Usage: <b>dz test</b> [&lt;args&gt;]</p>
                  <p>Valid args are:</p>
                  <ul>
                    <li><b>[--help]</b></li>
                    <ul>
                      <li>Print <b>dz test</b> help.</li>
                    </ul>
                    <li><b>[--tx port]</b></li> 
                    <ul>
                      <li>
			Test transmitter. This test will transmit a message out
                        selected serial port at 9600N81. Valid values of port
			is 0-7.
		      </li>
                    </ul>
                    <li><b>[--rx port]</b></li>
                    <ul>
                      <li>
			Test receiver. This test will print the characters
                        received from the selected serial port at 9600N81 on
			the console. Type ^C on the TTY to exit. Valid values
			of port is 0-7.
		      </li>
                    </ul>
                    <li><b>[--ec[ho] port]</b></li>
                    <ul>
                      <li>
			Loopback transmitter to receiver at 9600N81. This will
			echo characters received on the selected serial port
			back to the associated serial port. Type ^C on the TTY
			to exit. Valid values of port is 0-7.
		      </li>
                    </ul>
		  </ul>
                </li>
              </ul>
	    </li>
	  </ul>
          <p>Examples:</p>
          <ul>
            <li><b>dz config</b> (with no options)</li>
            <ul>
              <li>Prints the DZ11 configuration.</li>
            </ul>
            <li><b>dz config --line=0 --ri=true --line=2 --co=false</b></li>
            <ul>
              <li>
		Asserts Ring Indication on line 0 and negates Carrier Sense
		on line 2.
	      </li>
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
	    The "ex" command executes the instruction provided as
	    an argument. It this by storing the instrucion in the
	    Console Instruction Register (CIR) and executing it.
	    The instruction is expected to be a 36-bit octal number.
	  <p>
          <p>Usage: ex [--help] &lt;instruction&gt;</p>
	  <p><b>--help</b></p>
	  <ul>
	    <li>Print "help" message.</li>
	  </ul>
	  <p>Example</p>
	  <ul>
	    <li>ex 0254200000000</li>
	    <ul>
	      <li>Execute a Halt instruction</li>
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
	    The "go" command loads and executes either the disk
	    diagnostic monitor or the magtape diagnostic monitor
	    and optionally loads and executes a diagnostic program
	    for that monitor program.
	  </p>
          <p>
            Usage: go [--help] [--mt] [diagnostic_filename.sav addr]
	  </p>
	  <p>
            With no arguments provided, this command will load the
	    disk-based "SMMON" diagnostic monitor into memory and
	    execute it. More specifically, this commmand will load
	    the following executables into memory in the following
	    order:
	  </p>
	  <ul>
            <li>SUBSM from diag/subsm.sav. and</li>
            <li>SMDDT from diag/smddt.sav, and</li>
            <li>SMMON from diag/smmon.sav.</li>
	  </ul>
	  <p>
            If both the "diagnostic_filename.sav" and "addr" parameters are
	    provided, then after the diagnostic monitor is loaded per above,
	    the diagnostic program is additionally loaded into memory.
	    Program execution begins as at the specified address.
	  </p>
          <p>
            Note: Loading diagnostic programs this way does not
	    require a working boot device such as a disk drive or
	    magtape because the console program loads the executable
	    into memory.
	  </p>
          <p>Valid options are:</p>
          <ul>
	    <li><b>--help</b></li>
	    <ul>
	      <li>Print help message</li>
	    </ul>
	    <li><b>--mt</b></li>
	    <ul>
	      <li>
		When the <b>--mt</b> option is provided, this command
		will load the "SMMAG" diagnostic monitor into memory
		instead of the "SMMON" diagnostic montor in the following
		order:
		<ul>
		  <li>SUBSM from diag/subsm.sav, and</li>
		  <li>SMDDT from diag/smddt.sav, and</li>
		  <li>SMMAG from diag/smmag.sav.</li>
    		</ul>
	      </li>
	    </ul>
	  </ul>
          <p>Example</p>
	  <ul>
	    <li>go diag/dsdza.sav 30001</li>
	    <ul>
	      <li>
		Executes the DSDZA diagnostic using the "SMMON"
		diagnostic monitor.
	      </li>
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
	    <span style="color: #ff0000">This command is deprecated. Use
	      the "cpu --halt" command instead.</span>
	  </p>
	  <p>Usage: ha [options]</p>
	  <p>With no options provided, the "ha" command will halt the KS10 CPU.</p>
	  <p>Valid options are:</p>
	  <ul>
	    <li><b>--halt</b></li>
	    <ul>
	      <li>Print "help" message.</li>
	    </ul>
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
          <p>Usage: mr &lt;options&gt;</p>
          <p>
            With no options will this command will momentarily reset
	    the KS10 and then allow the KS10 to begin execution from
	    cold start.
	  </p>
	  <p>
	    When the KS10 is started from <b>RESET</b>, the KS10 will
	    peform a selftest and initialize the ALU. When the microcode
	    initialization is completed, the KS10 will enter the <b>HALT</b>
	    state and wait for further console interaction.
	  </p>
          <p>Valid options are:</p>
	  <ul>
	    <li><b>--help</b></li>
	    <ul>
	      <li>Print "help" message.</li>
	    </ul>
            <li><b>--on</b></li>
	    <ul>
	      <li>Continuously reset the KS10.</li>
	    </ul>
            <li><b>--off </b></li>
	    <ul>
	      <li>Unreset the KS10.</li>
	    </ul>
            <li><b>--stat[us]</b></li>
	    <ul>
	      <li> Dislay reset status.</li>
	    </ul>
	  </ul>
        </td>
      </tr>
<!--- mt command -->
      <tr>
        <td style="vertical-align:top" align="center"><b>mt</b></td>
        <td align="left">
	  <p><b>Magtape Interface</b></p>
        </td>
      </tr>
<!--- qu command -->
      <tr>
        <td style="vertical-align:top" align="center"><b>qu</b></td>
        <td align="left">
	  <p><b>Quit</b></p>
	  <p>
	    The "qu[it]" command closes the KS10 console and returns to
	    the Linux prompt. The KS10 continues unaffected.
	  </p>
	  <p>Usage: quit<p>
        </td>
      </tr>
<!--- rd command -->
      <tr>
        <td style="vertical-align:top" align="center"><b>rd</b></td>
        <td align="left">
	  <p><b>Read</b></p>
	  <p>The "read" command will read from memory or Unibus IO. See also "wr" command.</p>
	  <p>Usage: rd [--help} &lt;command&gt [&lt;args&gt;]<p>
	  <p><b>--help</b></p>
	  <ul>
	    <li>Print "help" message.</li>
	  </ul>
	  <p>Valid commands are:</p>
          <ul>
            <li><b>mem</b>
              <ul>
		<li>Read from memory
		  <p>Usage: rd mem &lt;addr&gt;</p>
		</li>
	      </ul>
            <li><b>io</b>
              <ul>
		<li>Read from IO
		  <p>Usage: rd io &lt;addr&gt;</p>
		</li>
	      </ul>
	  </ul>
	  <p>Example:</p>
	  <ul>
	    <li>rd mem 020000
	      <p>Read and print the contents of memory at address 20000 (octal).</p>
	    </li>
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
	  <p>Valid commands are:</p>
	  <ul>
	    <li><b>boot</b>
	      <ul>
		The <b>"rp boot"</b> command boots the KS10 from a disk drive.
		<p>Usage: rp boot [--help] &lt;options&gt;</p>
		<ul>
		  <li><b>--help</b></li>
		  Print "rp boot" help message.
		</ul>
		<p><br>Valid options are:</p>
		<ul>
		  <li><b>[--base=addr]</li></b>
		  Set the base address of the RH11. The default value of
                  0776700 is the only correct base address for the disks.
                  Don't change this unless you know what you are doing.
                  The default base address is 0776700.
		  <li><b>[--diag[nostic]</li></b>
		  Boot to the diagnostic monitor program instead of normal
                  monitor.
		  <li><b>[--print]</li></b>
		  Print the boot parameters and exit. Do not boot.
		  <li><b>[--uba=num]</li></b>
		  Set the Unibus Adapter (UBA) for the RH11. The default
                  value of 1 is the only correct UBA for the disk.
                  Don't change this unless you know what you are doing.
		  <li><b>[--unit=unit]</li></b>
		  Set the boot disk unit. The default unit is 0.
		</ul>
	      </ul>
	    </li>
	    <li><b>conf[ig]</b>
	      <ul>
		<p>
		  The <b>"rp conf[ig]"</b> command allows the RPxx configuration
		  to be set and stored on the file system. On a real DEC
		  KS10 system, these controls would be located on the disk
		  drive.
		  The configurations provided with this command is written
		  to the RP Console Control Register (RPCCR).
		</p>
		<p>Usage: <b>rp config</b> [--help] [--unit=[0-7] &lt;options&gt; [unit=[0-7] &lt;options&gt;]]</p>
		<p>
		  With no arguments, the command prints the current
		  RPxx configuration.
		</p>
		<ul>
                  <li><b>[--help]</b></li>
                  Print <b>rp config</b> help message.
		</ul>
		<ul>
                  <li><b>[--unit]</b></li>
                  Select the RPxx unit to be configured.
		</ul>
		<p><br>Valid options are:</p>
		<ul>
		  <li><b>[--dpr={t[rue] | f[alse]}]</b></li>
                  Set the Drive Present status for the selected Disk Drive
                  This setting is reflected in the Drive Present bit in
                  the Disk Drive Status Register (RPDS[DPR]) for the
                  selected Disk Drive.
		  <li><b>[--mol={t[rue] | f[alse]}]</b></li>
		  Set the Media Online(MOL) status for the selected Disk
                  Drive. This setting is reflected in the Media On-line
                  bit in the Disk Drive Status Register (RPDS[MOL]) for
                  the selected Disk Drive.
		  <li><b>[--wrl={t[rue] | f[alse]}]</b></li>
                  Set the Write Lock (WRL) status for the selected Disk Drive.
                  This setting is reflected in the Write Lock bit in the
                  Disk Drive Status Register (RPDS[WRL]) for the selected
                  Disk Drive.
		</ul>
	      </ul>
	    </li>
	    <li><b>dump</b></li>
	    <li><b>reset</b></li>
	    <li><b>stat</b>
	    <ul>
	      <p>
		Without arguments, the <b>"rp stat"</b> command prints the
		status of the RP state machine.
	      </p>
	      <p>Usage: rp stat [--help]</p>
	      <p>Valid rp stat commands are:</p>
	      <ul>
		<li><b>[--help]</b></li>
		Print "rp stat" help.
		<li><b>[--sum[mary]]</b></li>
		Print summary only.
	      </ul>
	    </li>
	    <li><b>test</b></li>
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
	    <li>Print "help" message.</li>
	  </ul>
	  <p>Example:</p>
	  <ul>
	    <li>si 3</li>
	    <ul>
	      <li>step 3 instructions</li>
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
	      Console Interface Halt Switch Register (KS10 Memory Address 000030)
	    </a>
	  </p>
          <p>Usage: sh [--help]</p>
	  <p><b>--help</b></p>
	  <ul>
	    <li>Print "help" message.</li>
	  </ul>
        </td>
      </tr>
<!--- st command -->
      <tr>
        <td style="vertical-align:top" align="center"><b>st</b></td>
        <td align="left">
	  <p><b>Start Execution</b></p>
	  <p>
	    The "st" command starts the KS10 at supplied address.
	    This command sets the program counter at the specified
	    location and begins execution.
	  </p>
	  <p>Usage: st [-help] &lt;addr&gt;</p>
	  <p><b>--help</b></p>
	  <ul>
	    <li>Print "help" message.</li>
	  </ul>
	  <p>Example:</p>
	  <ul>
	    <li>st 30000
	      <ul>
		<li>Begin execution at address 30000 (octal).</li>
	      </ul>
	    </li>
	  </ul>
        </td>
      </tr>
<!--- te command -->
      <tr>
        <td style="vertical-align:top" align="center"><b>te</b></td>
        <td align="left">
          <p><b>Timer Enable</b><p>
          <p>The "tp" commands controls the operation of the KS10 system timer.</p>
          <p>Usage: te [options]</p>
          <p>
	    <span style="color: #ff0000">This command is deprecated. Use
	      the "cpu --timer" command instead.</span>
	  </p>
          <p>
	    When no options are provided, the command will display the timer
	    status.
	  </p>
          <p>Valid options are:</p>
          <ul>
            <li><b>--en[able]</b></li>
            <ul> 
              <li>Enable timer.</li>
            </ul>
            <li><b>--dis[able]</b></li>
            <ul>
              <li>Disable timer.</li>
            </ul>
          </ul>
        </td>
      </tr>
<!--- tp command -->
      <tr>
        <td style="vertical-align:top" align="center"><b>tp</b></td>
        <td align="left">
          <p><b>Trap Enable</b><p>
          <p>The "tp" commands controls the operation of the KS10 system traps.</p>
          <p>Usage: tp [options]</p>
          <p>
	    <span style="color: #ff0000">This command is deprecated. Use
	      the "cpu --trap" command instead.</span>
	  </p>
          <p>
	    When no options are provided, the command will display the trap
	    status.
	  </p>
          <p>Valid options are:</p>
          <ul>
            <li><b>--en[able]</b></li>
            <ul> 
              <li>Enable traps.</li>
            </ul>
            <li><b>--dis[able]</b></li>
            <ul>
              <li>Disable traps.</li>
            </ul>
          </ul>
        </td>
      </tr>
<!--- wr command -->
      <tr>
        <td style="vertical-align:top" align="center"><b>wr</b></td>
        <td align="left">
	  <p><b>Write</b></p>
	  <p>The "write" command will write to memory or Unibus IO. See also "rd" command.</p>
	  <p>Usage: wr [--help} &lt;command&gt [&lt;args&gt;]<p>
	  <p><b>--help</b></p>
	  <ul>
	    <li>Print "help" message.</li>
	  </ul>
	  <p>Valid commands are:</p>
          <ul>
            <li><b>mem</b>
              <ul>
		<li>Write to memory
		  <p>Usage: wr mem &lt;addr&gt; &lt;data&gt;</p>
		</li>
	      </ul>
            <li><b>io</b>
              <ul>
		<li>Write to IO
		  <p>Usage: wr io &lt;addr&gt; &lt;data&gt;</p>
		</li>
	      </ul>
	  </ul>
	  <p>Example:</p>
	  <ul>
	    <li>wr mem 020000 0254000
	      <p>Write 254000(octal) to address 20000 (octal).</p>
	    </li>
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



<div>
  <div align="center">
    <table border="1">
      <thead>
        <col width="100">
        <col width="100">
        <col width="500">
        <tr>
          <td colspan="3"><p align="center"><b>Console Commands</b></p></td>
        </tr>
        <tr>
          <td><p align="center"><b>Command</b></p></td>
          <td><p align="center"><b>Command<br>Name</b></p></td>
          <td><p align="center"><b>Description</b></p></td>
        </tr>
      </thead>
      <tr>
        <td><p align="center">!</p></td>
        <td><p align="center">Bang</p></td>
        <td><p align="left">Escape to sub-shell or execute sub-program.</p></td>
      </tr>
      <tr>
        <td><p align="center">?</p></td>
        <td><p align="center">Help</p></td>
        <td><p align="left">Print a summary of all commands.</p></td>
      </tr>
      <tr>
        <td><p align="center">br</p></td>
        <td><p align="center">Breakpoint</p></td>
        <td><p align="left">Set a hardware breakpoint at an address.</p></td>
      </tr>
      <tr>
        <td><p align="center">ce</p></td>
        <td><p align="center">Cache<br>Enable</p></td>
        <td><p align="left">Enable or disable the KS10 cache.</p></td>
      </tr>
      <tr>
        <td><p align="center">cl</p></td>
        <td><p align="center">Clear<br>Screen</p></td>
        <td><p align="left">Clear the console screen.</p></td>
      </tr>
      <tr>
        <td><p align="center">co</p></td>
        <td><p align="center">Continue</p></td>
        <td><p align="left">Continue execution after halt.</p></td>
      </tr>
      <tr>
        <td><p align="center">cp</p></td>
        <td><p align="center">CPU</p></td>
        <td><p align="left">Configure/control the CPU.</p></td>
      </tr>
      <tr>
        <td><p align="center">da</p></td>
        <td><p align="center">DASM</p></td>
        <td><p align="left">Disassemble memory.</p></td>
      </tr>
      <tr>
        <td><p align="center">du</p></td>
        <td><p align="center">DUP11</p></td>
        <td><p align="left">DUP11 Interface.</p></td>
      </tr>
      <tr>
        <td><p align="center">dz</p></td>
        <td><p align="center">DZ11</p></td>
        <td><p align="left">DZ11 Interface.</p></td>
      </tr>
      <tr>
        <td><p align="center">ex</p></td>
        <td><p align="center">Execute</p></td>
        <td><p align="left">Execute a single KS10 instruction and stop.</p></td>
      </tr>
      <tr>
        <td><p align="center">go</p></td>
        <td><p align="center">go</p></td>
        <td><p align="left">Load a program from console and optionally execute it.</p></td>
      </tr>
      <tr>
        <td><p align="center">ha</p></td>
        <td><p align="center">Halt</p></td>
        <td><p align="left">Halt the KS10 processor.</p></td>
      </tr>
      <tr>
        <td><p align="center">he</p></td>
        <td><p align="center">Help</p></td>
        <td><p align="left">Print a summary of all commands.</p></td>
      </tr>
      <tr>
        <td><p align="center">hs</p></td>
        <td><p align="center">Halt<br>Status</p></td>
        <td><p align="left">Print the Halt Status Block.</p></td>
      </tr>
      <tr>
        <td><p align="center">lp</p></td>
        <td><p align="center">LP20</p></td>
        <td><p align="left"> lp (line printer) interface.</p></td>
      </tr>
      <tr>
        <td><p align="center">mr</p></td>
        <td><p align="center">Master<br>Reset</p></td>
        <td><p align="left">Reset the KS10 and all peripherals.</p></td>
      </tr>
      <tr>
        <td><p align="center">mt</p></td>
        <td><p align="center">Magtape</p></td>
        <td><p align="left">mt (magtape) interface.</p></td> 
<pre>
    mt debug
    mt dump
    mt erase
    mt mount
    mt preset
    mt reset
    mt rewind
    mt space
    mt stat
    mt test
    mt unload
</pre>
      </tr>
      <tr>
        <td><p align="center">qu</p></td>
        <td><p align="center">Quit</p></td>
        <td><p align="left">Exit the KS10 console program.</p></td>
      </tr>
      <tr>
        <td><p align="center">rd</p></td>
        <td><p align="center">Read</p></td>
        <td><p align="left">Read memory, IO, and/or registers.</p></td>
      </tr>
      <tr>
        <td><p align="center">rp</p></td>
        <td><p align="center">RP</p></td>
        <td><p align="left">rp (disk) interface.</p></td>
      </tr>
      <tr>
        <td><p align="center">si</p></td>
        <td><p align="center">Step<br>Instruction</p></td>
        <td><p align="left">Single step instruction(s).</p></td>
      </tr>
      <tr>
        <td><p align="center">sh</p></td>
        <td><p align="center">Shutdown<br>Monitor</p></td>
        <td><p align="left">Shutdown the monitor and return to the console application.</p></td>
      </tr>
      <tr>
        <td><p align="center">st</p></td>
        <td><p align="center">Start<br>Execution</p></td>
        <td><p align="left">Start KS10 program execution at an address.</p></td>
      </tr>
      <tr>
        <td><p align="center">te</p></td>
        <td><p align="center">Timer<br>Enable</p></td>
        <td><p align="left">Enable/disable the KS10 system timer.</p></td>
      </tr>
      <tr>
        <td><p align="center">tp</p></td>
        <td><p align="center">Trap<br>Enable</p></td>
        <td><p align="left">Enable/disable the KS10 system traps.</p></td>
      </tr>
      <tr>
        <td><p align="center">wr</p></td>
        <td><p align="center">Write<p></td>
        <td><p align="left">Write to memory, IO, and/or registers.</p></td>
      </tr>
      <tr>
        <td><p align="center">zm</p></td>
        <td><p align="center">Zero<br>Memory<p></td>
        <td><p align="left">Clear memory.</p></td>
      </tr>
    </table>
  </div>
<div>

## Command Line Editor Control Keys

The following command line editor control keys are implemented:

<div>
  <div align="center">
    <table border="1">
      <thead>
        <col width="100">
        <col width="600">
        <tr>
          <td colspan="2"><p align="center"><b>Command Line Editor Control Keys</b></p></td>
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
        <td><p align="left">Transpose the character under the cursor and the previous character.</p></td>
      </tr>
      <tr>
        <td><p align="center">^U</p></td>
        <td><p align="left">Clear line</p></td>
      </tr>
    </table>
  </div>
<div>

### Command Line Editor Cursor Keys
The following command line editor cursor keys are implemented:

<div>
  <div align="center">
    <table border="1">
      <thead>
        <col width="100">
        <col width="600">
        <tr>
          <td colspan="2"><p align="center"><b>Command Line Editor Cursor Keys</b></p></td>
        </tr>
        <tr>
          <td><p align="center"><b>Keystroke</b></p></td>
          <td><p align="center"><b>Description</b></p></td>
        </tr>
      </thead>
      <tr>
        <td><p align="center">BKSP</p></td>
        <td><p align="left">Backspace and delete the character under the cursor.</p></td>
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

## Console Character Manipulation

When the console is acting as a console CTY for the KS10, some of the keystrokes
that would normally control the console program are directed to the KS10 instead
of the console program.

When the KS10 is halted or disconnected from the KS10 (via the ^E key), the
default operation of these keys are restored.

The CTY character manipulation that is performed by the console is:

<div>
  <div align="center">
    <table border="1">
      <thead>
        <col width="100">
        <col width="600">
        <tr>
          <td colspan="2"><p align="center"><b>Console Character Manipulation</b></p></td>
        </tr>
        <tr>
          <td><p align="center"><b>Keystroke</b></p></td>
          <td><p align="center"><b>Description</b></p></td>
        </tr>
      </thead>
      <tr>
        <td><p align="center">^C</p></td>
        <td>
          <p align="left">^C is caught and sent to the KS10 monitor program
            instead of performing the default <code>INTR</code> action to the
            console program.
          </p>
        </td>
      </tr>
      <tr>
        <td><p align="center">^E</p></td>
        <td>
          <p align="left">^E will disconnect the console from the KS10 CTY and
            escape back to the <code>KS10></code> console prompt.<br><br>
            You can re-connect back to the KS10 at any time with the
            <code>CO</code> (Continue) command. If the KS10 is still running,
            the the <code>CO</code> command will re-attach the console to the
            KS10. If the KS10 is halted, the <code>CO</code> command will
            restart the KS10 and then attach the console to the KS10.<br><br>
            When you type ^E to disconnsect the console from the KS10, the
            default signal actions for ^C <code>QUIT</code>, ^Z <code>SUSP</code>,
            and ^\ <code>QUIT</code> characters are restored.<br><br>
            If you want to exit from a running KS10 program program back to the
            Linux shell, type "^E^C".
          </p>
        </td>
      </tr>
      <tr>
        <td><p align="center">^L</p></td>
        <td>
          <p align="left">^L will set the printer on-line. This is useful for
            the interacting with the DSLPA diagnostic that keeps settting the
            printer off-line.
          </p>
        </td>
      </tr>
      <tr>
        <td><p align="center">^T</p></td>
        <td>
          <p align="left">^T prints the current program counter, prints the
            memory contents at the current program counter, and disassmbles the
            current instruction. This command generally satifies my curiousity
            about "what's it doing?".<br><br>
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
          <p align="left">^Z is caught and sent to the KS10 monitor program
            instead of performing the default <code>SUSP</code> action to the
            console program.
          </p>
        </td>
      </tr>
      <tr>
        <td><p align="center">^\</p></td>
        <td>
          <p align="left">^\ is caught and sent to the KS10 monitor program
            instead of performing the default <code>QUIT</code> action to the
            console program.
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

