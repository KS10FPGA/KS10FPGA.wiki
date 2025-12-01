<h1>Console Processor Software</h1>

<p>The console software is relatively simple multi-threaded Linux application.</p>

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
  When the Console Processor detects that the KS10 has halted, the console checks
  the KS10 status to ensure that the KS10 internal selftests have completed
  successfully, and waits for the operator to select a boot device, read the boot
  code into KS10 memory, and begin execution at the proper entry point.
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

The KS10 FPGA Console interface does not even intend to replicate the DEC KS10 Console Interface.

The following table summarizes the Console Commands.

<div id="user-content-toc">
  <div align="center" id="user-content-toc">
    <table border="1">
      <thead>
        <col width="100">
        <col width="700">
        <tr>
          <td colspan="2"><p align="center"><strong>Console Commands</strong></p></td>
        </tr>
        <tr>
          <td><p align="center"><strong>Command</strong></p></td>
          <td><p align="center"><strong>Description</strong></p></td>
        </tr>
      </thead>
<!--- Bang Command -->
      <tr>
        <td style="vertical-align:top" align="center"><b>!</b></td>
        <td align="left">
	  <p><b>Bang</b></p>
          <p>
	    The "bang" command escapes to a sub-subprogram. The "bang" command is
            executed by entering the "!" character.
	  </p>
          <p>Usage: ! [--help] &lt;options&gt;</p>
          <p>"!" without options will start a bash sub-shell</p>
          <p>"!" with options will execute the options as a program</p>
          <p>For example:</p>
	  <ul style="list-style: none;">
            <li><b>!</b> - start bash shell</li>
            <li><b>!ls -al</b> - will list a directory</li>
          </ul>
	</td>
      </tr>
<!--- Help Command -->
      <tr>
        <td style="vertical-align:top" align="center"><b>?</b></td>
        <td align="left">
	  <p><b>Help</b></p>
	  <p>The "help" command prints a summary of the available commands</p>
	  <p>Usage: <b>?</b></p>
	</td>
      </tr>
<!--- BR Command -->
      <tr>
        <td style="vertical-align:top" align="center"><b>BR</b></td>
        <td align="left">
	  <p><b>Breakpoint</b></p>
	  <p>The "BR" command controls the breakpoint hardware</p>
	  <p>
            When a breakpoint condtion is triggered, the breakpoint hardware will halt the
            processor. There are four independant sets of breakpoint registers which allows
            up to four independant breakpoints to be configured simultaneously. The
            breakpoint device monitors the address on the KS10 backplane bus and when an
            address match is detected, the breakpoint hardware asserts the <i>Console Halt</i>
            signal to the KS10 which stops the KS10 at the completion of the current
            instruction.
	  <p>
	  <p>
	    Note: The breakpoint functionality is a feature that was added to the KS10
	    FPGA to add additional hardware debug capabilities to the KS10 processor.
	  </p>
          <p>usage: BR[0-3] [options] [--mask maskbits]</p>
	  <p>
	    There are four sets of breakpoint registers. The breakpoint(s) are selected
	    as follows:
	  </p>
	  <ul style="list-style: none">
            <li><b>BR </b> : Will select all breakpoints</li>
            <li><b>BR0</b> : Will select breakpoint 0</li>
            <li><b>BR1</b> : Will select breakpoint 1</li>
            <li><b>BR2</b> : Will select breakpoint 2</li>
            <li><b>BR3</b> : Will select breakpoint 3</li>
	  </ul>
	  <p>
	    When no options are provided, the command will display the selected breakpoint's
	    configuration.
	  </p>
	  <p>Valid options are:</p>
	  <ul style="list-style: none">
	    <li><b>--help</b></li>
	    <ul style="list-style: none">
              <li>Print help message and exit.</li>
	    </ul>
	  </ul>
          <p>
	    Exactly one (and only one) of the following <i>options</i>
	    must be provided:
	  </p>
	  <ul style="list-style: none">
            <li><b>--disable</b></li>
	    <ul style="list-style: none">
	      <li>Disable the specified breakpoint and exit.</li>
	    </ul>
            <li><b>--fetch addr</b></li>
	    <ul style="list-style: none">
	      <li>Break on an instruction fetch at the specified address.<li>
	    </ul>
            <li><b>--mem addr</b></li>
	    <ul style="list-style: none">
	      <li>
		Break on a memory read or memory write at the specified
		address.
	      </li>
	    </ul>
	    <li><b>--memrd addr</b></li>
	    <ul style="list-style: none">
	      <li>Break on a memory read at the specified address.</li>
	    </ul>
	    <li><b>--memwr addr</b></li>
	    <ul style="list-style: none">
	      <li>Break on a memory write at the specified address.</li>
	    </ul>	
            <li><b>--io addr</b></li>
	    <ul style="list-style: none">
	      <li>Break on an IO read or an IO write at the specified address.</li>
	    </ul>	
	    <li><b>--iord addr</b></li>
	    <ul style="list-style: none">
	      <li>Break on an IO read at the specified adress.</li>
	    </ul>
	    <li><b>--iowr addr</b></li>
	    <ul style="list-style: none">
	      <li>Break on an IO write at the specified adress.</li>
	    </ul>	
            <li><b>--raw BRAR,BRMR</b></li>
	    <ul style="list-style: none">
	      <li>Provide low level inputs to the Debug Breakpoint Address
		Register (BRAR) and Debug Breakpoint Mask Register (BRMR).
		See the register descriptions for usage.
	      </li>
	    </ul>
	  </ul>
	  <p>The addr parameter may be modified with the "mask" option:</p>
	  <ul style="list-style: none">
            <li><b>--mask maskbits</b></li>
	    <ul style="list-style: none">
	      <li>
		Set an address match mask. This parameter modifies the
		specified address. The mask parameter is a 22-bit
		constant that is masked against bits 14-35 of the address bus.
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
            The addr, mask, brar and brmr parameters described above are 22-bit constants
            that are matched against the KS10 Backplane Bus address bits 14-35.
          </p>
          <p>Examples:</p>
	  <ul style="list-style: none">
            <li><b>BR</b> with no options will print the status of all four breakpoint settings.</li>
            <li><b>BR0</b> with no otions will print the status of breakpoint #0.</li>
            <li><b>BR --disable</b> will disable all breakpoints.</li>
            <li><b>BR1 --disable</b> will disable breakpoint #1.</li>
            <li>
	      <b>BR2 --fetch 030000</b> will configure breakpoint #2 to break on an
	      instruction fetch at address 030000.
	    </li>
            <li>
	      <b>BR2 --fetch 030000 --mask 3</b> will configure breakpoint #2 to break
	      on any instruction fetch between address 030000 and address 030003.
	    </li>
            <li>
	      <b>BR3 --io 03772440 --mask 037</b>
	      will configure breakpoint #3 trigger on either IO Reads or IO Writes
	      to the Magtape Controller. The Magtape Controller has an IO addresses
	      range from 03772440 to 03772477 inclusive.
	    </li>
          </ul>
	</td>
      </tr>
<!--- CE Command -->
      <tr>
        <td style="vertical-align:top" align="center"><b>CE</b></td>
        <td align="left">
          <p>The "CE" commands controls the operation of the KS10 cache.</p>
          <p>Usage: CE [options]</p>
          <p>When no options are provided, the command will display the cache status.</p>
          <p>Valid options are:</p>
 	  <ul style="list-style: none">
            <li><b>[--en[able]]</b></li>
 	    <ul style="list-style: none">
	      <li>Enable the cache.</li>
	    </ul>
            <li><b>[--dis[able]]</b></li>
 	    <ul style="list-style: none">
	      <li>Disable the cache.</li>
	    </ul>
          </ul>
	  <p>
	    Although this command tells the KS10 to enable the cache, it doesn't do
            anything. The KS10 FPGA uses very fast SSRAM memory and every memory
            cycle completes in a single KS10 clock cycle. Therefore a cache would
	    not provide increased performance.
          </p>
	</td>
      </tr>
      <tr>
        <td><p align="center">?</p></td>
        <td align="left">
	</td>
      </tr>
      <tr>
        <td><p align="center">?</p></td>
        <td align="left">
	</td>
      </tr>
<!--
-->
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
          <td colspan="3"><p align="center"><strong>Console Commands</strong></p></td>
        </tr>
        <tr>
          <td><p align="center"><strong>Command</strong></p></td>
          <td><p align="center"><strong>Command<br>Name</strong></p></td>
          <td><p align="center"><strong>Description</strong></p></td>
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
<!--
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
-->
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
<!--
    rp boot
    rp conf
    rp dump
    rp reset
    rp stat
    rp test
-->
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
          <td colspan="2"><p align="center"><strong>Command Line Editor Control Keys</strong></p></td>
        </tr>
        <tr>
          <td><p align="center"><strong>Keystroke</strong></p></td>
          <td><p align="center"><strong>Description</strong></p></td>
        </tr>
      </thead>
      <tr>
        <td><p align="center">^A</p></td>
        <td><p align="left">Move to beginning of line.</p></td>
      </tr>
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
          <td colspan="2"><p align="center"><strong>Command Line Editor Cursor Keys</strong></p></td>
        </tr>
        <tr>
          <td><p align="center"><strong>Keystroke</strong></p></td>
          <td><p align="center"><strong>Description</strong></p></td>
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
          <td colspan="2"><p align="center"><strong>Console Character Manipulation</strong></p></td>
        </tr>
        <tr>
          <td><p align="center"><strong>Keystroke</strong></p></td>
          <td><p align="center"><strong>Description</strong></p></td>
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

