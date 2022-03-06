# Console Processor Software

The console software is relatively simple multi-threaded Linux application.

One thread simply polls the KS10 hardware status for changes in the RUN/HALT
state and polls for CTY output characters.  In a more advanced implementation,
this function would be implemented with a pair of interrupts - but for now,
that is an unnecessary complication.

The other thread performs all of the other tasks.

The software uses the pthread library for multi-threading and uses a pthread
mutex to ensure atomic operations on the KS10 FPGA AXI4-Lite IO interface.

## Software Operation

At startup, the console software checks and displays the contents of the KS10
FPGA Firmware Revision Register and performs some self-tests on the KS10
Console Interface Registers.  Once the KS10 FPGA firmware version has been
verified to be compatible with the KS10 console software, the console software
starts the KS10 FPGA which begins executing microcode. The KS10 microcode
initializes the Arithmetic Logic Unit (ALU) registers, initializes variables
stored in the RAMFILE, and performs a basic built-in test of the ALU. After
this is completed, the KS10 FPGA processor halts and reports selftest status
back to the Console Processor.

When the Console Processor detects that the KS10 has halted, the console checks
the KS10 status to ensure that the KS10 internal selftests have completed
successfully, and waits for the operator to select a boot device, read the boot
code into KS10 memory, and begin execution at the proper entry point.

The console boot sequence to the Diagnostic Monitor is as follows:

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

## Console Commands

The KS10 FPGA Console interface does not even intend to replicate the DEC KS10 Console Interface.

The following table enumerates the Console Commands.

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
        <td><p align="center">Disassemble</p></td>
        <td><p align="left">Disassemble memory.</p></td>
      </tr>
      <tr>
        <td><p align="center">dz</p></td>
        <td><p align="center">dz11</p></td>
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
        <td><p align="center">lp</p></td>
        <td><p align="center">lp20</p></td>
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
        <td><p align="center">rp</p></td>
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

## Status

The Console Processor's software constantly evolving as required to support
FPGA development.

