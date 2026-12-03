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

<h2>The Console Software</h2>

<p>
  The KS10 Console Application is a Linux application that is started as
  follows:
</p>

<p><b>$</b>&nbsp;./console<p>

<p>
  At startup and before any other initialization files are processed, the
  console application will execute the commands the file: "ks10.ini".  If this
  file is missing, this initialization will be elided.
</p>

<p>usage: console [options]</p>

<p>Valid options are:</p>

<ul>
  <b>--help</b>
  <ul>
    <p>Print console help message and exit.</p>
  </ul>
  <b>--debug</b>
  <ul>
    <p>Enable verbose debugging at startup.</p>
    <p>
      In addition to verbose debugging, this option will:
      <ul>
        <li>
          Perform verbose built-in-tests (BIT) of the KS10 FPGA Interface
          registers.
        </li>
        <li>
          Print the results of the initialization commands as they are
          executed.
        </li>
      </ul>
    <p>
  </ul>
  <b>--ini=&lt;inifile&gt;</b>
  <ul>
    <p>
      Execute the commands in the initialization file "initfile" after startup
      and after the commands in the file "ks10.ini" have been executed.
    </p>
  </ul>
  <b>--ver[sion]</b>
  <ul>
    <p>Print the build date and exit.</p>
  </ul>
</ul>

<h2>The Console Software Initialization Script</h2>

<p>
  The Initialization Script executes Console Commands (see below) in order.
  The Console Software initialization script that I use is provided below.
</p>

<pre>
cpu --cache=enable --timer=enable --trap=enable
dz config --line=0 --co=true --ri=false
dz config --line=1 --co=true --ri=false
dz config --line=2 --co=true --ri=false
dz config --line=3 --co=true --ri=false
dz config --line=4 --co=true --ri=false
dz config --line=5 --co=true --ri=false
dz config --line=6 --co=true --ri=false
dz config --line=7 --co=true --ri=false
rp config --unit=0 --present=true  --online=true  --wprot=false
rp config --unit=1 --present=true  --online=true  --wprot=false
rp config --unit=2 --present=true  --online=true  --wprot=false
rp config --unit=3 --present=false --online=false --wprot=true
rp config --unit=4 --present=false --online=false --wprot=true
rp config --unit=5 --present=false --online=false --wprot=true
rp config --unit=6 --present=false --online=false --wprot=true
rp config --unit=7 --present=false --online=true  --wprot=false
mt mount  --tcu=0 --slave=0 --present=true  --online=true  --wlock=false --length=2400 --den=1600 --fmt=CORE --attach=red405a2.tap
mt mount  --tcu=0 --slave=1 --present=true  --online=false --wlock=true  --length=800  --den=5    --fmt=2    --attach=blank.tap
mt mount  --tcu=0 --slave=2 --present=false
mt mount  --tcu=0 --slave=3 --present=false
mt mount  --tcu=0 --slave=4 --present=false
mt mount  --tcu=0 --slave=5 --present=false
mt mount  --tcu=0 --slave=6 --present=false
mt mount  --tcu=0 --slave=7 --present=false
du config --h325=true --w3=true --w6=true
lp config --baudrate=115200 --parity=n --bits=8 --stop=2 --vfu=digital --online
rp stat --summary
</pre>

<h2>Console Software Operation</h2>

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
S10: Console started.
KS10: Copyright 2012-2022 (c) Rob Doyle.  All rights reserved.
KS10: FPGA Firmware is REV 00.39
KS10: Console Interface Register test completed successfully.
KS10: Halt Status thread started.
KS10: CTY thread started.
KS10: Booting KS10.
KS10: <span style="color: #00b050">Running.</span>
KS10: <span style="color: #ff0000">Halted.</span>
KS10: Processing Initialization File "ks10.ini".
KS10: Attached file "red405a2.tap" to slave 0. (28589419 bytes)
KS10: Attached file "blank.tap" to slave 1. (0 bytes)
TAPE: <span style="color: #ff0000">Unit 1: Error: readHeader() - fread() returned 0.</span>
TAPE: <span style="color: #ff0000">Unit 1: Tape file is invalid. Missing logical EOT.</span>
TAPE: Unit 1: Tape thread started.
TAPE: Unit 0: Tape thread started.
KS10: Halt Cause: Microcode Startup. (PC=000000)
KS10> rp stat --summary
KS10: RP06 successfully initialized SDHC media.
<b>KS10></b> <u>rp boot --unit=2 --diag</u>
KS10: Reading Home Block.
KS10: Reading FE File Page.
KS10: Reading Monitor Pre-Boot Page.
KS10: Booting from address 0001000.
KS10: <span style="color: #00b050">Running.</span>
&bsp;
* SMMON [DSQDC] - DECSYSTEM 2020 DIAGNOSTIC MONITOR - VER 0.3 *
&nbsp;
SMMON CMD -
</pre>

<h2>Console Numbering</h2>

<p>
  The KS10 Console uses C language-like literals:
  <ul>
    <li>
      Hex-literal numbers (base 16) begin with '0x' or '0X' followed by one or
      more hexadecimal digits
    </li>
    <li>
      Decimal-literal numbers (base 10) begin with a non-zero decimal digit
      followed by zero or more decimal digits.
    </li>
    <li>
      Octal-literal numbers (base 8) begin with '0' followed by zero or
      more octal digits.
    </li>
  </ul>
</p>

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
        <col width="130">
        <col width="650">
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
          <p>For examples:</p>
          <ul>
            <b>!</b>
            <ul>
              <p>This command will start a shell.</p>
            </ul>
            <b>! ls -al</b>
            <ul>
              <p>This command will list the current directory</p>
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
            <b>--fetch &lt;addr&gt;</b>
            <ul>
              <p>Break on an instruction fetch at the specified address.</p>
              <p>
                The &lt;addr&gt; parameter must be a valid KS10 memory address.
              </p>
            </ul>
            <b>--mem &lt;addr&gt;</b>
            <ul>
              <p>
                Break on a memory read or memory write at the specified
                address.
              </p>
              <p>
                The &lt;addr&gt; parameter must be a valid KS10 memory address.
              </p>
            </ul>
            <b>--memrd &lt;addr&gt;</b>
            <ul>
              <p>Break on a memory read at the specified address.</p>
              <p>
                The &lt;addr&gt; parameter must be a valid KS10 memory address.
              </p>
            </ul>
            <b>--memwr &lt;addr&gt;</b>
            <ul>
              <p>Break on a memory write at the specified address.</p>
              <p>
                The &lt;addr&gt; parameter must be a valid KS10 memory address.
              </p>
            </ul>
            <b>--io &lt;addr&gt;</b>
            <ul>
              <p>
                Break on an IO read or an IO write at the specified address.
              </p>
              <p>The &lt;addr&gt; parameter must be a valid KS10 IO address</p>
            </ul>
            <b>--iord &lt;addr&gt;</b>
            <ul>
              <p>Break on an IO read at the specified adress.</p>
              <p>The &lt;addr&gt; parameter must be a valid KS10 IO address</p>
            </ul>
            <b>--iowr &lt;addr&gt;</b>
            <ul>
              <p>Break on an IO write at the specified adress.</p>
              <p>
                The &lt;addr&gt; parameter must be a valid KS10 IO address.
              </p>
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
          <p>
            The &lt;addr&gt; parameter may be modified with the <b>--mask</b>
            option:
          </p>
          <ul>
            <b>--mask &lt;maskbits&gt;</b>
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
                If &lt;maskbits&gt; is "3", the two LSBs of the address
                comparison are ignored. See example below.
              </p>
            </ul>
          </ul>
          <p>Examples:</p>
          <ul>
            <p>
	      <b>KS10></b>&nbsp;<u>br</u>
	      <ul>
		This command (with no options) will print the status
		of all four breakpoint settings.
	      </ul>
            </p>
            <p>
              <b>KS10></b>&nbsp;<u>br0</u>
	      <ul>
		This command (with no otions) will print the status
		of breakpoint #0.
	      </ul>
            </p>
            <p>
              <b>KS10></b>&nbsp;<u>br --disable</u><br>
              <ul>
                This command will disable all breakpoints.
	      </ul>
            </p>
            <p>
              <b>KS10></b>&nbsp;<u>br1 --disable</u><br>
	      <ul>
		The command will will disable breakpoint #1.
	      </ul>
            </p>
            <p>
              <b>KS10></b>&nbsp;<u>br2 --fetch 030000</u>
	      <ul>
		This command will configure breakpoint #2 to break with an
		instruction fetch at address 030000.
	      </ul>
            </p>
            <p>
              <b>KS10></b>&nbsp;<u>br2 --fetch 030000 --mask 3</u>
	      <ul>
		This command will configure breakpoint #2 to break on any
		instruction fetch between address 030000 and address 030003.
	      </ul>            </p>
            <p>
              <b>KS10></b>&nbsp;<u>br3 --io 03772440 --mask 037</u>
	      <ul>
		This command will configure breakpoint #3 trigger on either
		IO Reads or IO Writes to the Magtape Controller. The Magtape
		Controller has an IO addresses range from 03772440 to 03772477
		inclusive.
	      </ul>
            </p>
          </ul>
          <p>Example transcript:</p>
          <pre align="left">
    <b>KS10></b> br0
    br0: breakpoint disabled
    &nbsp;
    <b>KS10></b> br --disable
    br: all breakpoints disabled
            &nbsp;
    <b>KS10></b> br1 --fetch 020000
            &nbsp;
    <b>KS10></b> br2 --fetch 030000 --mask 3
            &nbsp;
    <b>KS10></b> br3 --io 03776730
            &nbsp;
    <b>KS10></b> br
    br0: breakpoint disabled
    BRAR1: 140000020000
           FLAGS   : Fetch Read
           ADDRESS : 00020000
    BRMR1: 140003777777
           FLAGS   : Fetch Read
           ADDRESS : 03777777
    BRAR2: 140000030000
           FLAGS   : Fetch Read
           ADDRESS : 00030000
    BRMR2: 140003777774
           FLAGS   : Fetch Read
           ADDRESS : 03777774
    BRAR3: 050203776730
           FLAGS   : Read Write IO
           ADDRESS : 03776730
    BRMR3: 050217777777
           FLAGS   : Read Write IO
           ADDRESS : 17777777
          </pre>
        </td>
      </tr>
<!--- ce command -->
      <tr>
        <td style="vertical-align:top" align="center"><b>ce</b></td>
        <td align="left">
          <p><b>Cache Enable</b><p>
          <p>The "ce" command enables or disables the KS10 cache.</p>
          <p>
            <span style="color: #ff0000">
              This command is deprecated. Use the "cpu --cache" command instead.
            </span>
          </p>
          <p>Usage: ce [--help] {--en[able] | --di[sable]}</p>
          <p>
            When no options are provided, the command will display the cache
            status.
          </p>
          <p>Valid options are:</p>
          <ul>
            <b>--help</b>
            <ul>
              <p>Print Cache Enable help.</p>
            </ul>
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
            doesn't do anything. The KS10 FPGA uses very fast Synchronous
            Static RAM (SSRAM) memory where every memory cycle completes in
            a single KS10 clock cycle.
            Therefore a cache could not provide increased performance.
          </p>
	  <p>
	    Example:
	  </p>
	  <ul>
            <p><b>KS10></b>&nbsp;<u>ce --disable</u></p>
	    <ul>
	      This command will disable the KS10 cache.
	    </ul>
	  </ul>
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
            <b>--step [&lt;stepcount&gt;]</b>
            <ul>
              <p>Single step the KS10 CPU one or more instructions.</p>
              <p>
	        If the &lt;stepcount&gt; option is provided, the KS10 will
                single-step the number of instructions indicated by the
                &lt;stepcount&gt; option. If the &lt;stepcount&gt; option
                is not provided, the KS10 will single-step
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
              <p>Normally the KS10 timer should be enabled.</p>
            </ul>
            <b>--trap {en[able]  | di[sable]}</b>
            <ul>
              <p>Enable or disable the KS10 traps system.</p>
              <p>Normally the KS10 traps should be enabled.</p>
            </ul>
            <b>--speed {full | ks10}</b>
            <ul>
              <p>Enable or disable the full KS10 speed.</p>
              <p>Normally the KS10 full speed should be enabled.</p>
            </ul>
            <b>--memsize {512k | 1M}</b>
            <ul>
              <p>Set memory size to 512k or 1M bytes.</p>
              <p>Normally the KS10 is set to 1M bytes.</p>
            </ul>
          </ul>
          <p>Example transcript:</p>
          <pre align="left">
    SMMON CMD - ^E
    <b>KS10></b> cpu --halt
    KS10: <span style="color: #ff0000">Halted.</span>
    KS10: Halt Cause: Console Halt. (PC=021640)
    <b>KS10></b> cpu --stat
    KS10: Halt Cause: Console Halt. (PC=021640)
          Halt Status Block Address is 376000
          PC  is 000000021650     HR  is 702300000100
          MAG is 377777777777     ONE is 000000000001
          AR  is 000000000100     ARX is 000000000001
          BR  is 000000376000     BRX is 774777000067
          EBR is 000000000000     UBR is 400000000000
          MSK is 777777777777     FLG is 000000000000
          PI  is 000000000000     X1  is 000001000001
          TO  is 045201776700     T1  is 000000000002
          VMA is 140000021650
    <b>KS10></b> cpu --continue
    cp cont: continued.
    KS10: <span style="color: #00b050">Running.</span>
    SMMON CMD -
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
          </p>
          <p>
            <span style="color: #ff0000">
              This command is deprecated. Use the "cpu --continue" command
              instead.
            </span>
          </p>
          <p>Usage: co [--help]</p>
          <p>Valid options are:</p>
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
          <p>Usage: da[sm] [--help] &lt;addr&gt; [&lt;length&gt;]</p>
          <b>--help</b>
          <ul>
            <p>Print "help" message.</p>
          </ul>
          <p>
            When no options are provided, the command will disassemble the
            instruction at the address specified by the &lt;addr&gt;
            parameter. &lt;addr&gt; must be a valid KS10 memory address.
          </p>
          <p>
            When a <i>length</i> parameter is provided, the command will
            disassmble the number of instructions specified.
          </p>
          <p>Example transcript:</p>
          <pre align="left">
    <b>KS10></b> dasm 020020 20
    KS10: Memory disassembly:
    0020020: 200000 000044  200 00 0 00 000044      MOVE    44
    0020021: 202000 026035  202 00 0 00 026035      MOVEM   26035
    0020022: 402000 020014  402 00 0 00 020014      SETZM   20014
    0020023: 402000 020007  402 00 0 00 020007      SETZM   20007
    0020024: 402000 020006  402 00 0 00 020006      SETZM   20006
    0020025: 265000 020026  265 00 0 00 020026      JSP     20026
    0020026: 603000 010000  603 00 0 00 010000      TLNE    10000
    0020027: 476000 020006  476 00 0 00 020006      SETOM   20006
    0020030: 332000 020006  332 00 0 00 020006      SKIPE   20006
    0020031: 254000 020035  254 00 0 00 020035      JRST    20035
    0020032: 700600 010000  700 14 0 00 010000      WRPI    10000
    0020033: 700200 200000  700 04 0 00 200000      WRAPR   200000
    0020034: 701200 000000  701 04 0 00 000000      WREBR
    0020035: 200740 025363  200 17 0 00 025363      MOVE    17,25363
    0020036: 402000 020010  402 00 0 00 020010      SETZM   20010
    0020037: 402000 020011  402 00 0 00 020011      SETZM   20011
          </pre>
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
          <p>Usage: du[p] [--help] &lt;command&gt; [&lt;optionss&gt;]</p>
          <b>--help</b>
          <ul>
            <p>Print <b>"dup"</b> help.</p>
          </ul>
	  <p>Valid &lt;commands&gt; are:</p>
	  <ul>
	    <b>conf[ig]</b>
	    <ul>
	      <p>
		The <b>"du[p] conf[ig]"</b> command allows the
		DUP11 configuration to be examined or modified.
	      </p>
	      <p>See <b>"dup config --help"</b></p>
	    </ul>
	  </ul>
	  <ul>
	    <b>dump</b>
	    <ul>
	      <p>
		The <b>"du[p] dump"</b> command will dump the DUP11
		registers for debugging purposes.
	      </p>
	      <p>See <b>"dup dump --help"</b></p>
	    </ul>
	  </ul>
	  <ul>
	    <b>stat[us]</b>
	    <ul>
	      <p>
		The <b>"du[p] stat[us]"</b> command will dump the DUP11
		registers for debugging purposes.
	      </p>
	      <p>See <b>"dup status --help"</b></p>
	    </ul>
	  </ul>
        </td>
      </tr>
<!--- dup conf command -->
      <tr>
        <td style="vertical-align:top" align="center"><b>du conf</b></td>
        <td align="left">
          <p><b>DUP11 Configuration</b></p>
	  <p>
	    The <b>"du[p] conf[ig]"</b> allows the DUP11 configuration to
	    be examined or modified.
	  </p>
          <p>Usage: <b>dup conf[ig]</b> [--help] [&lt;options&gt;]</p>
          <p>
            With no options, the command prints the current configuration.
          </p>
          <b>--help</b>
          <ul>
            <p>Print <b>"dup config"</b> help.</p>
          </ul>
          <p>Valid options are:</p>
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
	  </ul>
          <p>Examples:</p>
          <ul>
            <b><u>KS10>&nbsp;dup config</u></b>
            <ul>
              <p>Prints the DUP11 configuration.</p>
            </ul>
            <b><u>KS10>&nbsp;dup config --w3=true --dcd=true --ri=true --loop=true</u></b>
            <ul>
              <p>
                Installs the W3 jumper, asserts Data Carrier Detect, asserts
                Ring Indication, and installs the H325 loopback plug.
              </p>
	    </ul>
          </ul>
          <p>Example transcript:</p>
          <pre align="left">
    <b>KS10></b> dup config
    DUPCCR                    : 0x00000d00
    Ring Indication     (RI)  : False
    Clear to Send       (CTS) : False
    Data Set Ready      (DSR) : False
    Data Carrier Detect (DCD) : False
    Data Terminal Ready (DTR) : False
    Request to Send     (RTS) : False
    Jumper W3                 : True
    Jumper W5                 : False
    Jumper W6                 : True
    Loopback (H325 Installed) : True
          </pre>
	</td>
      </tr>
<!--- dup dump command -->
      <tr>
        <td style="vertical-align:top" align="center"><b>du dump</b></td>
        <td align="left">
          <p><b>DUP11 Register Dump</b></p>
	  <p>
	    The <b>"du[p] dump"</b> command will dump the DUP11 registers
	    for debugging purposes.
	  </p>
	  <p>Usage: dup dump [--help]</p>
	  <p><b>--help</b></p>
	  <ul>
	    <p>Print "dup dump" help.</p>
	  </ul>
	  <p>Example:</p>
	  <ul>
	    <p><b>KS10></b>&nbsp;<u>dup dump</u></p>
            <ul>
              <p>Print the DUP11 registers.</p>
            </ul>
	  </ul>
          <p>Example transcript:</p>
          <pre align="left">
    <b>KS10></b> dup dump
    KS10: Register Dump
    UBAS  : 000000000000
    RXCSR : 000000
    TXCSR : 000000
    DUPCCR: 0x0000ff00
          </pre>
       </td>
      </tr>
<!--- dup status command -->
      <tr>
        <td style="vertical-align:top" align="center"><b>du stat</b></td>
        <td align="left">
          <p><b>DUP11 Register Dump</b></p>
	  <p>
	    The <b>"du[p] stat[us]"</b> command will dump the DUP11 registers
	    for debugging purposes.
	  </p>
	  <p>Usage: du[p] stat[us] [--help]</p>
	  <p><b>--help</b></p>
	  <ul>
	    <p>Print "dup stat" help.</p>
	  </ul>
	  <p>Example:</p>
	  <ul>
	    <p><b>KS10></b>&nbsp;<u>dup stat</u></p>
            <ul>
              <p>Print the DUP11 registers.</p>
            </ul>
	  </ul>
          <p>Example transcript:</p>
          <pre align="left">
    <b>KS10></b> dup stat
    KS10: Register Dump
    UBAS  : 000000000000
    RXCSR : 000000
    TXCSR : 000000
    DUPCCR: 0x0000ff00
          </pre>
	</td>
      </tr>
<!--- dz command -->
      <tr>
        <td style="vertical-align:top" align="center"><b>dz</b></td>
        <td align="left">
          <p><b>DZ11 Interface</b></p>
          <p>
            The "dz" command provides an interface to configure and test
            the DZ11 device.
         </p>
          <p>Usage: dz [--help] &lt;command&gt; [&lt;options&gt;]</p>
          <p>Valid commands are:</p>
	  <ul>
	    <b>conf[ig]</b>
            <ul>
              <p>
		The <b>"dz conf[ig]"</b> command allows the
		DZ11 configuration to be examined or modified.
	      </p>
	      <p>See <b>"dz config --help"</b></p>
            </ul>
            <b>stat[us]</b>
            <ul>
	      <p>
		The <b>"dz stat[us]"</b> command will dump the DZ11
		registers for debugging purposes.
	      </p>
	      <p>See <b>"dz stat[us] --help"</b></p>
            </ul>
            <b>test</b>
            <ul>
              <p>
                The <b>"dz test"</b> command performs various tests
                on the DZ11.
              </p>
	      <p>See <b>"dz test --help"</b></p>
            </ul>
	  </ul>
        </td>
      </tr>
<!--- dz conf[ig] command -->
      <tr>
        <td style="vertical-align:top" align="center"><b>dz conf[ig]</b></td>
        <td align="left">
          <p><b>DZ11 Configuration</b></p>
          <p>
            The <b>"dz conf[ig]"</b> command provides an interface  to modify or display the
            DZ11 configuration.
          </p>
          <p>Usage: dz conf[ig] [--help] [&lt;options&gt;]</p>
          <p>
            With no options, the command prints the current configuration.
          </p>
          <b>--help</b>
          <ul>
            <p>Print <b>"dz config"</b> help.</p>
          </ul>
          <p>Valid options are:</p>
          <ul>
            <b>--line=linenum</b>
            <ul>
              <p>Set line number. The line number <i>must</i> be set before
                the other options can be set.
              </p>
            </ul>
            <b>--co={t[rue]} | {f[alse}</b>
            <ul>
              <p>Set Carrier Sense state for the selected line number.</p>
            </ul>
            <b>--ri={t[rue]} | {f[alse}</b>
            <ul>
              <p>Set Ring Indication state for the selected line number.</p>
            </ul>
          </ul>
	  <p>Examples:</p>
	  <ul>
            <p><b>KS10></b>&nbsp;<u>dz config</u></p>
            <ul>
              This command will print the DZ11 configuration.
            </ul>
	  </ul>
          <p>Example transcript:</p>
          <pre align="left">
    <b>KS10></b> dz conf
    CO = Carrier Sense
    RI = Ring Indication
    +------+---------+---------+
    | LINE |   CO    |   RI    |
    +------+---------+---------+
    |   0  |  true   |  false  |
    |   1  |  true   |  false  |
    |   2  |  true   |  false  |
    |   3  |  true   |  false  |
    |   4  |  true   |  false  |
    |   5  |  true   |  false  |
    |   6  |  true   |  false  |
    |   7  |  true   |  false  |
    +------+---------+---------+
          </pre>
        </td>
      </tr>
<!--- dz stat[us] command -->
      <tr>
        <td style="vertical-align:top" align="center"><b>dz stat[us]</b></td>
        <td align="left">
          <p><b>DZ11 Register Dump</b></p>
          <p>The <b>dz stat[us]</b>will dump DZ11 registers.</p>
          <p>This command allows no options.</p>
          <p>Usage: dz stat[us] [--help] </p>
          <ul>
            <b>--help</b>
            <ul>
              <p>Print "dz status" help.</p>
            </ul>
          </ul>
	  <p>Examples:</p>
	  <ul>
            <p><b>KS10></b>&nbsp;<u>dz status</u></p>
            <ul>
              <p>This command will dump the DZ11 registers.</p>
            </ul>
	  </ul>
          <p>Example transcript:</p>
          <pre align="left">
    <b>KS10></b> dz stat
    KS10: dz register dump
          UBAS : 000000000000
          CSR  : 000000
          TCR  : 000000
          MSR  : 177400
          DZCCR: 0x0000ff00
          </pre>
        </td>
      </tr>
<!--- dz test command -->
      <tr>
        <td style="vertical-align:top" align="center"><b>dz test</b></td>
        <td align="left">
          <p><b>DZ11 Test Interface</b></p>
          <p>Test the DZ11 functionality.<p>
          <p>Usage: dz test> [--help] [&lt;options&gt;]</p>
          <p>
            The <b>dz test</b> command performs various tests on the
            DZ11.
          </p>
          <ul>
            <b>--help</b>
            <ul>
              <p>Print <b>"dz test"</b> help.</p>
            </ul>
          </ul>
          <p>Valid &lt;options&gt; are:</p>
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
              <p>
                This command can also be aborted by typing ^C on the console.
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
              <p>
                This command can also be aborted by typing ^C on the console.
              </p>
            </ul>
          </ul>
          <p>Examples:</p>
          <ul>
            <p><b>KS10></b>&nbsp;<u>dz test --echo 2</u></p>
            <ul>
              <p>This will echo characters typed on line 2 back to line 2.</p>
            </ul>
          </ul>
          <p>Example transcript:</p>
          <pre align="left">
    <b>KS10></b> dz test --echo 2
    Characters typed on TTY2 should echo back to TTY2.
    Type ^C on TTY2 to exit.
          </pre>
        </td>
      </tr>
<!--- ex command -->
      <tr>
        <td style="vertical-align:top" align="center"><b>ex</b></td>
        <td align="left">
          <p><b>Execute</b></p>
          <p>
            The "ex" command executes the instruction provided as an option.
            It this by storing the instrucion in the Console Instruction
            Register (CIR) and executing it.
          <p>
          <p>Usage: ex [--help] &lt;instruction&gt;</p>
          <b>--help</b>
          <ul>
            <p>Print "help" message.</p>
          </ul>
          <p>
            &lt;instruction&gt; must be a 36-bit number representing a valid
            KS10 instruction.
          </p>
          <p>Example:</p>
          <ul>
            <p><b>KS10></b>&nbsp;<u>ex 0254200000000</u></p>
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
            With no options provided, this command will load the disk-based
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
          <p>Examples:</p>
          <ul>
            <p><b>KS10></b>&nbsp;<u>go diag/dsdza.sav 30001</u></p>
            <ul>
              <p>
                Executes the DSDZA diagnostic using the "SMMON"
                diagnostic monitor and begins executing the
                the DSDZA program at address 30001.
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
          <p><b>Help</b></p>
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
            <span style="color: #ff0000">
              This command is deprecated. Use the "cpu --stat" command instead.
            </span>
          </p>
          <p>Usage: hs [--help]</p>
          <p>
            The "hs" command prints the contents of the "Halt Status Block".
          </p>
          <p>This command accepts no arguments.</p>
        </td>
      </tr>
<!--- lp command -->
      <tr>
        <td style="vertical-align:top" align="center"><b>lp</b></td>
        <td align="left">
          <p><b>LP20/LP26 Line Printer Interface</b></p>
          <p>
            The "lp" command provides an interface to configure and test
            the LP20 printer controller and the LP26 printer device.
          </p>
          <p>Usage: lp [--help] &lt;command&gt; [&lt;options&gt;]</p>
          <p>Valid commands are:</p>
	  <ul>
	    <b>conf[ig]</b>
            <ul>
              <p>
		The <b>"lp conf[ig]"</b> command allows the
		LP20/LP26 configuration to be examined or modified.
	      </p>
	      <p>See <b>"lp config --help"</b></p>
            </ul>
            <b>dump</b>
            <ul>
	      <p>
		The <b>"lp dump"</b> command will dump the LP20
		registers for debugging purposes.
	      </p>
	      <p>See <b>"lp dump --help"</b></p>
            </ul>
            <b>prin[t]</b>
            <ul>
	      <p>
		The <b>"lp prin[t]"</b> command will print a file to the LP26.
	      </p>
	      <p>See <b>"lp print[t] --help"</b></p>
            </ul>
            <b>stat[us]</b>
            <ul>
	      <p>
		The <b>"lp stat[us]"</b> command will dump the LP20
		registers for debugging purposes.
	      </p>
	      <p>See <b>"lp stat[us] --help"</b></p>
            </ul>
          </ul>
        </td>
      </tr>
<!--- lp config command -->
      <tr>
        <td style="vertical-align:top" align="center"><b>lp conf[ig]</b></td>
        <td align="left">
          <p><b>LP20/LP26 Line Printer Configuration</b></p>
          <p>
            The "lp config"  command allows the LP20/LP20 configuration to be
            examined or modified.
          </p>
          <p>Usage: lp conf[ig] [--help] &lt;[options]&gt;</p>
          <p>
            With no options, this command will display the LP20/LP26
            configuration.
          </p>
          <p>Valid options are:</p>
          <ul>
            <b>--help</b>
            <ul>
              <p>Print "lp config" help message and exit.</p>
            </ul>
            <b>--baud[rate]=&lt;speed&gt;</b>
            <ul>
              <p>
                Set the baudrate for the serial printer. Valid baud rate are:
              </p>
              <ul>
                <p>
                  50, 75, 110, 134.5, 150, 300,
                  600, 1200, 1800, 2000, 2400, 3600,
                  4800, 7200, 9600, 19200, 38400, 57600,
                  115200, 230400, 480800, 921600.
                </p>
              </ul>
              <p>The default baudrate is 115200 baud.</p>
              <p>Note: The baudrates are decimal numbers/</p>
            </ul>
            <b>--bits={5,&nbsp;6,&nbsp;7,&nbsp;8}</b>
            <ul>
              <p>
                Sets the number of bits-per-character for the printer serial
                port.
              </p>
              <p>The default is 8 bits per character.</p>
              <p>
                The printer will likely malfunction if the &lt;bitcnt&gt;
                is not set to 8. Don't change this unless you know what you
                are doing.
              </p>
            </ul>
            <b>--on[line]</b>
            <ul>
              <p>Set printer on-line. The default is online.</p>
            </ul>
            <b>--off[line]</b>
            <ul>
              <p>Set printer off-line. The default is online.</p>
            </ul>
            <b>--par[ity]={no, even, odd, mark}</b>
            <ul>
              <p>Set the parity for the printer serial interface.<p>
              <p>The default is no parity.</p>
            </ul>
            <b>--stop={1,2}</b>
            <ul>
              <p>
                Set the number of stop bits for the printer serial interface.
                Only one stop bit or two stop bits are valid.
              </p>
            </ul>
            <b>--vfu={o[ptical],&nbsp;d[igital]}</b>
            <ul>
              <p>
                Configure the LP26 too use the Digital Vertical Format Unit
                (DVFU) or Optical Vertical Format Unit (OVFU).
              </p>
              <p>The default is to use a DVFU.</p>
            </ul>
          </ul>
          <p>Example transcript</p>
          <pre align="left">
    <b>KS10></b> lp config
            LPCCR                     : 0x01d90005
            Vertical Format Unit      : Digital
            Printer Status            : Online, 6 LPI
            Printer Serial Config     : "9600,N,8,2,X"
    <b>KS10></b> lp config --baud=115200 --vfu=o --offline
    <b>KS10></b> lp config
            LPCCR                     : 0x02590006
            Vertical Format Unit      : Optical
            Printer Status            : Offline, 6 LPI
            Printer Serial Config     : "115200,N,8,2,X"
          </pre>
        </td>
      </tr>
<!--- lp dump command -->
      <tr>
        <td style="vertical-align:top" align="center"><b>lp dump</b></td>
        <td align="left">
          <p><b>LP20 Line Printer Register Dump</b></p>
          <p>
            The "lp dump" commmand will print the LP20 registers for debugging
            purposes.
          </p>
          <p>Usage: lp dump</p>
          <p>This command accepts no arguments.</p>
          <p>Example transcript:</p>
          <pre align="left">
    <b>KS10></b> lp dump
    KS10: Register Dump
          UBAS: 000000404000
          CSRA: 004200
          CSRB: 110100
          BAR : 004035
          BCTR: 000000
          PCTR: 000000
          RAMD: 010000
          CCTR: 000000
          CBUF: 000012
          CKSM: 000305
          PDAT: 000012
          LPCCR: 0x02590005
          </pre>
        </td>
      </tr>
<!--- lp print Command -->
      <tr>
        <td style="vertical-align:top" align="center"><b>lp prin[t]</b></td>
        <td align="left">
          <p><b>Print a file on the LP26</b></p>
          <p>
            The "lp print"  command will print a file on the LP26 printer
            as it is currently configured.
          </p>
          <p>Usage: lp print &lt;filename&gt;<p>
          <p>Example transcript:</p>
          <pre align="left">
    <b>KS10></b> lp print ks10.ini
    <b>KS10></b>
        </td>
      </tr>
<!--- lp stat command -->
      <tr>
        <td style="vertical-align:top" align="center"><b>lp stat[us]</b></td>
        <td align="left">
          <p><b>LP20 Line Printer Register Dump</b></p>
          <p>
            The "lp stat" commmand will print the LP20 registers for debugging
            purposes.
          </p>
          <p>Usage: lp stat</p>
          <p>This command accepts no arguments.</p>
          <p>Example transcript:</p>
          <pre align="left">
    <b>KS10></b> lp stat
    KS10: Register Dump
          UBAS: 000000404000
          CSRA: 004200
          CSRB: 110100
          BAR : 004035
          BCTR: 000000
          PCTR: 000000
          RAMD: 010000
          CCTR: 000000
          CBUF: 000012
          CKSM: 000305
          PDAT: 000012
          LPCCR: 0x02590005
          </pre>
        </td>
      </tr>
<!--- lp test command -->
      <tr>
        <td style="vertical-align:top" align="center"><b>lp test</b></td>
        <td align="left">
          <p><b>LP20/LP26 Line Printer Test</b></p>
          <p>
            The "lp test" command will test the LP20/LP26 by printing a
            simple message.
          </p>
          <p>Usage: lp test</p>
          <p>This command accepts no arguments.</p>
          <p>Example transcript:</p>
          <pre align="left">
    <b>KS10></b> lp test
    DMA 49 bytes
    DMA Completed
    <b>KS10></b>
          </pre>
          <p>The following is output on the printer serial port:</p>
          <pre align="left">
    Hello! Test.
    One.  Two.  Three.  Four.  Five.
          </pre>
        </td>
      </tr>
  <!--- mr command -->
      <tr>
        <td style="vertical-align:top" align="center"><b>mr</b></td>
        <td align="left">
          <p><b>Master Reset</b></p>
          <p>The "mr" command resets KS10 and all of the peripherals.</p>
          <p>Usage: mr [--help] [{--on | --off | --status}]</p>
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
          <p>Example transcript:</p>
          <pre align="left">
    <b>KS10></b> mr
    KS10: <span style="color: #00b050">Running.</span>
    KS10: <span style="color: #ff0000">Halted.</span>
    KS10: Halt Cause: Microcode Startup. (PC=000000)
    <b>KS10></b> mr --stat
    mr: The KS10 is not reset.
    <b>KS10></b>
        </pre>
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
          <p>Usage: mt [--help] &lt;command&gt; [&lt;options&gt;]</p>
	  <p>Valid commands are:</p>
	  <ul>
	    <p>
	      <b>
		boo[t]<br>
		deb[ug]<br>
		dum[p]<br>
                era[se]<br>
                mou[nt]<br>
                pre[set]<br>
                res[et]<br>
                rew[ind]<br>
                spa[ce]<br>
                sta[tus]<br>
                tes[t]<br>
                unl[oad]<br>
	      </b>
	    </p>
	  </ul>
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
              mt sta[tus] --help<br>
              mt tes[t]   --help<br>
              mt unl[oad] --help<br>
            </b>
          </ul>
          <p>Options</p>
          <ul>
            <b>--help</b>
            <ul>
              <p>Print "mt" help message.</p>
	    </ul>
          </ul>
        </td>
      </tr>
<!--- mt boot command -->
      <tr>
        <td style="vertical-align:top" align="center"><b>mt boo[t]</b></td>
        <td align="left">
          <p><b>Magtape Boot </b></p>
          <p>
            The <b>"mt boot"</b> command allows the KS10 to boot from a
            Magtape device
          </p>
          <p>Usage: mt boot [--help] &lt;options&gt;</p>
          <p>Valid options are:</p>
          <ul>
            <b>--help</b>
            <ul>
              <p>Print <b>"mt boot"</b>help.</p>
            </ul>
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
                option will be rejected and generate an error message.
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
                option will be rejected and generate an error message.
              </p>
              <p>This is the same command as <b>--slave=&lt;slavenum&gt;</b><p>
            </ul>
          </ul>
          <p>Examples:</p>
	  <ul>
	    <p><b>KS10></b>&nbsp;<u>mt boot</u></p>
            <ul>
              TODO
            </ul>
	  </ul>
          <p>Example transcript:</p>
          <pre align="left">
    <b>KS10></b> mt boot
    KS10: mt boot: monitor mode
    KS10: Unit 0: Rewind commmand.
    KS10: Unit 0: Space forward commmand.
    KS10: Unit 0: Read forward command.
    KS10: mt boot: starting address 0001000.
    KS10: <span style="color: #00b050">Running.</span>
    &nbsp;
    <b>MTBOOT ></b>g
    &nbsp;
    **********
    *BUGHLT "SKDPF1"
    **********
    KS10: <span style="color: #ff0000">Halted.</span>
    KS10> KS10: Halt Cause: Halt Instruction. (PC=004712)
    &nbsp;
    <b>KS10> dasm 4710 3</b>
    KS10: Memory disassembly:
    0004710: 436700 000031  436 16 0 00 000031      ORM     16,31
    0004711: 700200 012003  700 04 0 00 012003      WRAPR   12003
    0004712: 254200 004712  254 04 0 00 004712      HALT    4712
    <b>KS10></b>
          </pre>
          <p>
            The "boot" sequence crashes because the pager is still broken. Someday...
          </p>
          <p>
            In the snippet above, the "Space forward command" skips over the i8080
            "microcode" as it not used by the KS10 FPGA project.
            The "microcode" is the first file on the tape.
          </p>
          <p>
            For more information on the RED405a2 tape, see:
            <a href="http://www.bitsavers.org/pdf/dec/pdp10/KS10/red20.txt">
              http://www.bitsavers.org/pdf/dec/pdp10/KS10/red20.txt
            </a>
            especially Chapter 2.
          </p>
	</td>
      </tr>
<!--- mt debug command -->
      <tr>
        <td style="vertical-align:top" align="center"><b>mt debug</b></td>
        <td align="left">
          <b>Magtape Debug</b>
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
	    <p>
              Select debug mask.  Debug masks can be OR'd together to allow multiple
              debug streams.
            </p>
	    <p>
              Valid &lt;debugmask&gt; values and meanings are summarized below:
            </p>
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
		  <td><p align="left">Disable debugging messages.</p></td>
		</tr>
		<tr>
		  <td><p align="center">0x00000001</p></td>
		  <td><p align="left">Print command decoding debug info.</p></td>
		</tr>
		<tr>
		  <td><p align="center">0x00000002</p></td>
		  <td><p align="left">Print tape file header debug info.</p></td>
		</tr>
		<tr>
		  <td><p align="center">0x00000004</p></td>
		  <td><p align="left">Print "Unload" command debug info.</p></td>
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
		  <td><p align="left">Print tape position debug info.</p></td>
		</tr>
	      </table>
	    </div>
	  </ul>
          <p>Examples:</p>
          <ul>
	    <p><b>KS10></b>&nbsp;<u>mt debug</u></p>
            <ul>
              TODO
            </ul>
	  </ul>
	</td>
      </tr>
<!--- mt dump command -->
      <tr>
        <td style="vertical-align:top" align="center"><b>mt dum[p]</b></td>
        <td align="left">
          <p><b>Magtape Dump</b></p>
          <p>
            The <b>"mt dump"</b> command prints a "dump" of the RH11 registers,
            the TM03 regisers, and the tape transport registgers.
          </p>
          <p>Example transcript:</p>
          <pre align="left">
    <b>KS10></b> mt dump
          MTCS1 = 004200 (DVA RDY FUN=No-Op)
          MTCS2 = 000100 (IR UNIT=0)
          MTDS  = 010701 (MOL DPR DRY SSC SLA )
          MTER  = 000000
          MTWC  = 000000 (65536)
          MTFC  = 000000 (0, 65536)
          MTTC  = 100000 (ACCL DEN="200 BPI NRZ" FMT="PDP-10 Core Dump" Slave=0)
          MTBA  = 000000
          MTAS  = 000000
          MTCC  = 000000
          MTDB  = 000000
          MTMR  = 000000
          MTDT  = 142054
          MTSN  = 000030
          MTCCR = 0x00030102
    <b>KS10></b>
    </pre>
	</td>
      </tr>
<!--- mt erase command -->
      <tr>
        <td style="vertical-align:top" align="center"><b>mt era[se]</b></td>
        <td align="left">
          <p><b>Magtape Erase</b></p>
          <p>
            The <b>"mt erase"</b> command writes an erase gap on the Magtape at
            the current location. This is accomplished by issuing an "erase"
            command to the selected tape transport.
          </p>
          <p>Examples:</p>
	  <ul>
	    <p><b>KS10></b>&nbsp;<u>mt erase</u></p>
            <ul>
              TODO
            </ul>
	  </ul>
	</td>
      </tr>
<!--- mt mount command -->
      <tr>
        <td style="vertical-align:top" align="center"><b>mt mou[nt]</b></td>
        <td align="left">
          <p><b>Magtape Mount</b></p>
          <p>
            The <b>"mt mount"</b> command allows the Magtape configuration
            to be set. On a DEC KS10 system, these controls would be located
            on the Magtape drive. This includes selecting one of the many tape
            drives and then:
            <ol>
              <li>Configure the Tape Drive to be present or not present</li>
              <li>Attach a Tape File</li>
              <li>Configure the tape density</li>
              <li>Configure the tape format</li>
              <li>Configure the tape length</li>
              <li>Configure the tape protection (Write Enabled or Write Locked)</li>
              <li>Configure the Tape Drive to be on-line or off-line</li>
            </ol>
          </p>
          <p>
            The KS10 system could support 8 Tape Formatters or Tape Control
            Units (TCUs) and each TCU could support 8 Tape Drives (Units).
            In the KS10 FPGA, not all TCU and slaves are implemented.
            See below.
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
	      <p>Valid &lt;densitynum&gt; options are:</p>
	      <ul>
                <p>
		  "800" which is 800 BPI NRZ mode, or<br>
                  "1600" which  is 1600 BPI Phase Encoded mode.
		</p>
                <p>The default density is "1600" BPI.</p>
	      </ul>
	    </ul>
	    <b>--format=&lt;formattype&gt;</b>
            <ul>
              <p>Select the Magtape format.</p>
	      <p>Valid &lt;formattype&gt; options are:</p>
	      <ul>
		<p>
                  "CORE" which is PDP-10 Core Dump format, or<br>
		  "NORM" which is PDP-10 Normal Mode format.
		</p>
                <p>The default format is "CORE".</p>
	      </ul>
	    </ul>
            <b>--length=&lt;tapelength&gt;</b>
            <ul>
              <p>Select Tape length in feet.</p>
	      <p>
		Valid &lt;tapelength&gt; options are between 300
		feet to 3600 feet.
	      </p>
	      <p>
		This parameter is used to calcululate how long a rewind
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
                Set the 'Drive Present' status for the selected Tape
                Drive (slave). The default is not present.
                This setting is reflected in the Drive Present bit in the
                Magtape Drive Status Register (MTDS[DPR]) for the
                selected Tape Drive.
                The default Unit is 0.
              </p>
	    </ul>
            <b>--tcu=&lt;tcunum&gt;</b>
            <ul>
              <p>
                Select the Magtape Tape Control Unit (TCU). Presumably the
                KS10 could support 8 TCUs (aka formatters; aka TM03s) and
                each TCU could support 8 Tape Drives. For now only TCU 0
                is implemented. Any non-zero option will be rejected and
              </p>
            </ul>
            <b>--unit=&lt;unitnum&gt;</b>
            <ul>
              <p>
                Select the Magtape Unit (Slave Device). Each TCU can
                support 8 Tape Drives. For now only Unit 0 is implemented.
                Any non-zero option will generate an error message.
                generate an error message. The default Unit is 0.
              </p>
            </ul>
            <b>--wlock={t|f}</b>
            <ul>
              <p>
                Set Write Lock (WRL) status for the selected Tape Drive
                (slave). This simulates the "write ring" function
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
	  <p>Examples:</p>
          <ul>
	    <p>
	      <b>mt mount --slave=0 --file=red405a2.tap --present=t --online=t --wprot=t --slave=2 --present=f</b>
	    </p>
	    <p>
	      Set Tape Drive 0 to indicate that the Tape Drive is present,
              on-line, and write protected; then set Tape Drive 2 to indicate
              not present.
	    </p>
          </ul>
	</td>
      </tr>
<!--- mt preset command -->
      <tr>
        <td style="vertical-align:top" align="center"><b>mt pre[set]</b></td>
        <td align="left">
          <p><b>Magtape Preset</b></p>
          <p>
            The Preset Command (aka Read-in Preset) initializes some of the
            Magtape registers to default settings and causes Slave 0 to rewind.
            This is part of the tape transport initialization sequence.
          </p>
          <p>Examples:</p>
          <ul>
	    <p><b>KS10></b>&nbsp;<u>mt preset</u></p>
            <ul>
              <p>
                TODO
              </p>
            </ul>
          </ul>
	</td>
      </tr>
<!--- mt reset command -->
      <tr>
        <td style="vertical-align:top" align="center"><b>mt res[et]</b></td>
        <td align="left">
          <p><b>Magtape Reset</b></p>
          <p>
            This command allows the operator to reset a specific tape controller
            and tape transport. The KS10 system could support 8 Tape Formatters
            or Tape Control Units (TCUs) and each TCU could support 8 Tape
            Transports (Units). In the KS10 FPGA, not all TCU and slaves are
            implemented.
          </p>
          <p>
            The reset command resets the RH11/TCU/Tape Transport by issuing a
            Controller Clear to the RH11. This is accomplished by asserting the
            RHCS2[CLR] bit. All devices attached to t he RH11 are reset by this
            operation.
          </p>
          <p>Usage: [--help] [slave=&lt;slavenum&gt;] [tcu=&lt;tcunum&gt;] [unit=&lt;unitnum&gt;]
          <p>Valid options are:</p>
          <ul>
            <b>--help</b>
            <ul>
              <p>Print "mt reset" help.</p>
            </ul>
            <b>--slave=&lt;slavenum&gt;</b>
            <ul>
              <p>
                Select the Magtape Unit (Slave Device). Each TCU can
                support 8 Tape Drives. For now only Slave/Unit 0 is implemented.
                Any non-zero option will generate an error message.
              </p>
              <p>
                The <b>--slave</b> and <b>--unit</b> functions are
                equivalent.
              </p>
              <p>
                The default &lt;slavenum&gt; is 0.
              </p>
            </ul>
            <b>--tcu=&lt;tcunum&gt;</b>
            <ul>
              <p>
                Select the Magtape Tape Control Unit (TCU). Presumably the
                KS10 could support 8 TCUs (aka formatters; aka TM03s) and
                each TCU could support 8 Tape Drives. For now only TCU 0
                is implemented. Any non-zero option will be rejected and
                generate an error message.
              </p>
              <p>
                The default &lt;tcunum&gt; is 0.
              </p>
            </ul>
            <b>--unit=&lt;unitnum&gt;</b>
            <ul>
              <p>
                Select the Magtape Unit (Slave Device). Each TCU can
                support 8 Tape Drives. For now only Slave/Unit 0 is implemented.
                Any non-zero option will generate an error message.
              </p>
              <p>
                The <b>--slave</b> and <b>--unit</b> functions are
                equivalent.
              </p>
              <p>
                The default &lt;unitnum&gt; is 0.
              </p>
              </p>
            </ul>
          </ul>
          <p>Example transcript:</p>
          <pre align="left">
    <b>KS10></b> mt reset
    <b>KS10></b>
          </pre>
	</td>
      </tr>
<!--- mt rewind command -->
      <tr>
        <td style="vertical-align:top" align="center"><b>mt rew[ind]</b></td>
        <td align="left">
          <p><b>Magtape Rewind</b></p>
          <p>
            The <b>"mt rew[ind]"</b> command allows the operator to rewinds the
            magtape back to the beginning of the tape. This is accomplished by
            issuing an "rewind" command to the tape transport.
          </p>
          <p>Options:</p>
          <b>--help</b>
          <ul>
            <p>Print "mt rewind" help.</p>
          </ul>
          <p>Example transcript:</p>
          <pre align="left">
    <b>KS10></b> mt erase
    KS10: Unit 0: Rewind commmand.
    <b>KS10></b>
          </pre>
	</td>
      </tr>
<!--- mt space command -->
      <tr>
        <td style="vertical-align:top" align="center"><b>mt spa[ce]</b></td>
        <td align="left">
          <p><b>Magtape Space</b></p>
          <p>
            The <b>"mt space"</b> command allows the operator to move the tape
            forward (toward EOT) or reverse(toward BOT) on the selected tape
            transport.
          </p>
          <p>
            This is accomplished by issuing an "space" command to the tape
            transport.
          </p>
          <p>Usage: mt space [--help] [--slave=&ltslavenum&gt;] [--tcu=&lt;tcunum&gt;] [--unit=&lt;unitnum&gt; {--for[ward] | --rev[erse]} {--fil[es]=&lt;filenum&gt; | --rec[ords]=&lt;recnum&gt;}</p>
          <p>Options:</p>
          <b>--help</b>
          <ul>
            <p>Print "mt space" help.</p>
          </ul>
          <b>--for[ward]</b>
          <ul>
            <p>Space forward.</p>
            <p>The default direction for the "mt space" command is forward.</p>
          </ul>
          <b>--rev[erse]</b>
          <ul>
            <p>Space reverse.</p>
            <p>The default direction for the "mt space" command is forward.</p>
          </ul>
          <b>--fil[es]=&lt;filenum&gt;</b>
          <ul>
            <p></p>
          </ul>
          <b>--rec[ords]=&lt;recnum&gt;</b>
          <ul>
            <p></p>
          </ul>
          <b>--slave=&lt;slavenum&gt;</b>
          <ul>
            <p>Select the Magtape Slave device.</p>
            <p>
              Only Slave 0 is currently implemented. Selecting anyhthing
              else will result in an error.
            </p>
            <p>The default is Slave 0.</p>
            <p>This is the same command as <b>--unit=&lt;unitnum&gt;</b><p>
          </ul>
          <b>--tcu=&lt;tcunum&gt;</b>
          <ul>
            <p>Select the Magtape Tape Control Unit (TCU).</p>
            <p>
              Only TCU 0 is currently implemented. Selecting anything
              else will result in an error.
            </p>
            <p>The default is TCU 0.</p>
          </ul>
          <b>--unit=&lt;unitnum&gt;</b>
          <ul>
            <p>Select the Magtape Unit.</p>
            <p>This is the same command as <b>--slave=&lt;slavenum&gt;</b><p>
          </ul>
          <p>Examples:</p>
          <ul>
	    <p><b>KS10></b>&nbsp;<u>mt space</u></p>
            <ul>
              <p>TODO
              </p>
            </ul>
          </ul>
	</td>
      </tr>
<!--- mt status command -->
      <tr>
        <td style="vertical-align:top" align="center"><b>mt stat[us]</b></td>
        <td align="left">
          <p><b>Magtape Status</b></p>
          <p>The "mt stat" command prints the MT status.</p>
          <p>Example transcript:</p>
          <pre align="left">
    <b>KS10></b> mt stat
    KS10: MT status is 0x0100000000000000
          State  = 1
          ErrNum = 0
          ErrVal = 0
          WrCnt  = 0
          RdCnt  = 0
          LEDs   = 0x00
    <b>KS10></b>1
          </pre>
	</td>
      </tr>
<!--- mt test command -->
      <tr>
        <td style="vertical-align:top" align="center"><b>mt tes[t]</b></td>
        <td align="left">
          <p><b>Magtape Test</b></p>
          <p>
            The "mt test" command performs various tests on the RH11, TM03 TCU,
            and TU77 tape transports.
          </p>
          <p>Usage: rp test [--help] &lt;options&gt;</p>
          <p>Valid options are:</p>
          <ul>
            <b>--help</b>
            <ul>
              <p>Print "mt test" help.</p>
            </ul>
            <b>--dump</b>
            <ul>
              <p>Dump registers</p>
            </ul>
            <b>--fifo</b>
            <ul>
              <p>Test RH11 FIFO (aka SILO)</p>
            </ul>
            <b>--init</b>
            <ul>
              <p>Test RH11/TM03/TU77 initialization<p>
            </ul>
            <b>--preset</b>
            <ul>
              <p>Preset tape</p>
            </ul>
            <b>--read</b>
            <ul>
              <p>Test read operation</p>
            </ul>
            <b>--rewind</b>
            <ul>
              <p>Rewind tape</p>
            </ul>
            <b>--unload</b>
            <ul>
              <p>Unload tape</p>
            </ul>
            <b>--writ[e]</b>
            <ul>
              <p>Test write operation</p>
            </ul>
            <b>--wrchk</b>
            <ul>
              <p>Test write check operation</p>
            </ul>
            <b>--reset</b>
            <ul>
              <p>Reset RH11/TM03/TU77 functions</p>
            </ul>
            <b>--tcu=&lt;tcunum&gt;</b>
            <ul>
              <p>
                Select the Magtape Tape Control Unit (TCU). Presumably the
                KS10 could support 8 TCUs (aka formatters; aka TM03s) and
                each TCU could support 8 Tape Drives. For now only TCU 0
                is implemented. Any non-zero option will be rejected and
                generate an error message.
              </p>
              <p>The default TCU is 0.</p>
            </ul>
            <b>--unit=&lt;unitnum&gt;</b>
            <ul>
              <p>
                Select the Magtape Unit (Slave Device). Each TCU can
                support 8 Tape Drives. For now only Unit 0 is implemented.
                Any non-zero option will generate an error message.
              </p>
              <p>The default Unit is 0.</p>
            </ul>
          </ul>
          <p>Examples:</p>
          <ul>
	    <p><b>KS10></b>&nbsp;<u>mt test</u></p>
            <ul>
              <p>
                TODO
              </p>
            </ul>
          </ul>
	</td>
      </tr>
<!--- mt unload command -->
      <tr>
        <td style="vertical-align:top" align="center"><b>mt unl[oad]</b></td>
        <td align="left">
          <p><b>Magtape Unload</b></p>
          <p>
            The <b>"mt unload"</b> command rewinds the tape past the beginning
            of the tape and places the tape transport off-line. This is
            accomplished by issuing an "unload" command to the tape transport.
          </p>
          <p>Examples transcript:</p>
          <pre align="left">
    <b>KS10></b> mt unload
    mt unload: unit 0 unloaded.
    TAPE: Unit 0: Tape thread exited.
    <b>KS10></b>
      </pre>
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
          <p><b>Read from IO or Memory</b></p>
          <p>
            The <b>"read"</b> command will read from memory or Unibus IO.
            See also "wr" command.
          </p>
          <p>Usage: rd [--help] {io | mem} &lt;addr&gt;</p>
          <p>One of the following commands must be provided:</p>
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
          <p>Options:</p>
          <ul>
            <b>--help</b>
            <ul>
              <p>Print <b>"rd help"</b> message.</p>
            </ul>
          </ul>
        </td>
      </tr>
<!--- rd io command -->
      <tr>
        <td style="vertical-align:top" align="center"><b>rd io</b></td>
        <td align="left">
          <p><b>Read from IO</b></p>
          <p>
            The <b>"rd io"</b> command allows the console to read from
            KS10 IO devices.
          </p>
          <p>Usage: rd io [--help] &lt;addr&gt;</p>
          <p>Where:</p>
          <ul>
            <p>&lt;addr&gt; is a valid KS10 IO address.</p>
          </ul>
          <p>Options:</p>
          <ul>
            <b>--help</b>
            <ul>
              Print <b>"rd io"</b> help message.
            </ul>
          </ul>
          <p>Example:</p>
          <ul>
            <p><b>KS10></b>&nbsp;<u>rd io 01000000</u></p>
            <ul>
              <p>Read from address 01000000 (octal).</p>
              <p>
                This command prints the contents of the Memory Status
                Register. See See the
		<a href="wiki/Memory-Controller-and-Memory#mem-memory-status-register-msr">
		  Memory Staus Register
                </a> for details.
            </ul>
          </ul>
	</td>
      </tr>
<!--- rd mem command -->
      <tr>
        <td style="vertical-align:top" align="center"><b>rd mem</b></td>
        <td align="left">
          <p><b>Read from Memory</b></p>
          <p>
            The <b>"rd mem"</b> command allows the console to read from
            KS10 memory.
          </p>
          <p>Usage: rd io [--help] &lt;addr&gt;</p>
          <p>Where:</p>
          <ul>
            <p>&lt;addr&gt; is a valid KS10 memory address.</p>
          </ul>
          <p>Options:</p>
          <ul>
            <b>--help</b>
            <ul>
              Print <b>"rd mem"</b> help message.
            </ul>
          </ul>
          <p>Examples:</p>
          <ul>
	    <p><b>KS10></b>&nbsp;<u>rd mem 020000</u></p>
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
          <p>Usage: rp [--help] &lt;command&gt; [&lt;options&gt;]</p>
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
                The <b>"rp boot"</b> command configures and boots the KS10 from
                one of the RPxx disk drives.
              </p>
              <p>See <b>rp boot --help.</b><p>
            </ul>
            <b>conf[ig]</b>
            <ul>
              <p>
                The <b>"rp conf[ig]"</b> configures the RPxx disk drives.
              <p>See <b>rp conf --help.</b><p>
              <p>
            </ul>
            <b>dump</b>
            <ul>
              The <b>"rp dump"</b> command prints the contents of the RPxx
              registers.
              <p>See <b>rp conf --help.</b><p>
            </ul>
            <b>reset</b>
            <ul>
              The <b>"rp reset"</b> command resets the currntly configured
              RPxx devices.
              <p>See <b>rp reset --help.</b><p>
            </ul>
            <b>stat</b>
            <ul>
              The <b>"rp stat"</b> command prints the contents of the RPxx
              registers.
              <p>See <b>rp stat --help.</b></p>
            </ul>
            <b>test</b>
            <ul>
              The <b>"rp test"</b> command allows various functions of the
              RPxx devices to be tested.
              <p>See <b>rp test --help.</b></p>
            </ul>
          </ul>
        </td>
      </tr>
<!--- rp boot command -->
      <tr>
        <td style="vertical-align:top" align="center"><b>rp boot</b></td>
        <td align="left">
          <p><b>RP Disk Drive Interface</b></p>
	  <p>The <b>"rp boot"</b> command allows the KS10 to boot from a disk drive.</p>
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
                The default value of 0776700 is the only correct base
		address for the disk drives. Don't change this unless
		you know what you are doing.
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
	  <ul>
	    <p><b>KS10></b>&nbsp;<u>rp boot</u></p>
            <ul>
              Boot to monitor from disk unit 0 with the default addresses.
            </ul>
	  </ul>
          <p>Example transcript:</p>
         <pre align="left">
    <b>KS10></b> rp boot --unit=2 --diag
    KS10: Reading Home Block.
    KS10: Reading FE File Page.
    KS10: Reading Monitor Pre-Boot Page.
    KS10: Booting from address 0001000.
    KS10: Running.
    &nbsp;
    * SMMON [DSQDC] - DECSYSTEM 2020 DIAGNOSTIC MONITOR - VER 0.3 *
    &nbsp;
    SMMON CMD -
         </pre>
	</td>
      </tr>
 <!--- rp config command -->
      <tr>
        <td style="vertical-align:top" align="center"><b>rp conf[ig]</b></td>
        <td align="left">
          <p><b>RP Disk Drive Configuration</b></p>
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
            With no options, the command prints the current RPxx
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
	  <ul>
	    <p><b>KS10></b>&nbsp;<u>rp config</u></p>
	    <ul>
	      TODO
	    </ul>
	  </ul>
	</td>
      </tr>
<!--- rp dump command -->
      <tr>
        <td style="vertical-align:top" align="center"><b>rp dump</b></td>
        <td align="left">
          <p><b>RP Disk Drive Interface</b></p>
          The <b>"rp dump"</b> command prints the contents of the RPxx
          registers.
          <p>Usage: rp dump</p>
          <p>This command accepts no options.</p>
          <b>--help</b>
          <ul>
            <p>Print <b>"rp dump"</b> help message.</p>
          </ul>
	  <p>Example:</p>
	  <ul>
	    <p><b>KS10></b>&nbsp;<u>rp dump</u></p>
	    <ul>
	      TODO
	    </ul>
	  </ul>
	</td>
      </tr>
<!--- rp reset command -->
      <tr>
	<td style="vertical-align:top" align="center"><b>rp reset</b></td>
        <td align="left">
          <p>
            The <b>"rp test --reset"</b> resets the RH11/RPxx by issuing a
            Controller Clear to the RH11. This is accomplished by
            asserting the RHCS2[CLR] bit.
          </p>
          <b>--help</b>
          <ul>
            <p>Print <b>"rp dump"</b> help message.</p>
          </ul>
	  <p>Example:</p>
	  <ul>
	    <p><b>KS10></b>&nbsp;<u>rp reset</u></p>
	    <ul>
	      TODO
	    </ul>
	  </ul>
	</td>
      </tr>
<!--- rp stat command -->
      <tr>
        <td style="vertical-align:top" align="center"><b>rp stat</b></td>
        <td align="left">
         <p>
	   <b>RP Disk Drive Status</b>
	 </p>
          <p>
            The <b>"rp stat"</b> provides visibilty to the RPxx controller
            state machine.
          </p>
          <p>
            Without options, the <b>"rp stat"</b> command prints the
            status of the RP state machine.
          </p>
          <p>Usage: rp stat [--help] [--sum[mary]]</p>
	  <p>Options:</p>
	  <ul>
            <b>--help</b>
            <ul>
              <p>Print the <b>"rp stat"</b> help message.</p>
            </ul>
            <b>--sum[mary]</b>
            <ul>
              <p>Print status summary only.</p>
            </ul>
          </ul>
	  <p>Example:</p>
	  <ul>
	    <p><b>KS10></b>&nbsp;<u>rp stat</u></p>
	    <ul>
	      TODO
	    </ul>
	  </ul>
	</td>
      </tr>
<!--- rp test command -->
      <tr>
        <td style="vertical-align:top" align="center"><b>rp test</b></td>
        <td align="left">
          <p><b>RP Disk Drive Test Interface</b></p>
          <p>
            The <b>"rp test"</b> command performs various tests on the RH11
            and RP disks.
          </p>
          <p>Usage: rp test [--help] &lt;options&gt;</p>
          <b>--help</b>
          <ul>
            <p>Print "rp test" help.</p>
          </ul>
          <p>Valid "rp test" &lt;options&gt; are:</p>
	  <ul>
            <b>--dump</b>
            <ul>
              <p>
                The "rp test --dump"  command will dump the RH11/RPxx
                registers.
              </p>
	      <p>Example:</p>
	      <ul>
	        <p><b>KS10></b>&nbsp;<u>rp test --dump</u></p>
	        <ul>
		  <p>TODO</p>
	        </ul>
              </ul>
              <p>Example transcript:</p>
              <pre align="left">
    <b>KS10></b> rp test --dump
    KS10: RPCS1 = 144200
          RPWC  = 000000
          RPBA  = 000000
          RPDA  = 000000
          RPCS2 = 100100
          RPDS  = 110600
          RPER  = 000000
          RPAS  = 000207
          RPLA  = 002020
          RPDB  = 000000
          RPMR  = 000000
          RPDT  = 020022
          RPSN  = 000021
          RPOF  = 000000
          RPDC  = 000000
          RPCC  = 002040
          RPCCR = 0x00078778
              </pre>
            </ul>
            <b>--fifo</b>
            <ul>
              <p>This command will test RH11 FIFO (aka SILO).</p>
	      <p>
		The SILO is just implemented for testing purposes. It is not
		used for data transfers.
	      </p>
	      <p>Example:</p>
	      <ul>
		<p><b>KS10></b>&nbsp;<u>rp test --fifo</u></p>
		<ul>
		  <p>TODO</p>
		</ul>
	      </ul>
              <p>Example transcript:</p>
              <pre align="left">
    <b>KS10></b> rp test --fifo
    KS10: RHDB FIFO test passed.
              </pre>
            </ul>
            <b>--init</b>
            <ul>
              <p>This command tests RH11 and RPxx initialization.</p>
	      <p>The command accomplished this initialization by:</p>
	      <ol>
		<li>Issuing a Controller Clear command.</li>
		<li>Selecting the disk.</li>
		<li>Verifying that the disk is on-line (RPDS[MOL]).</li>
		<li>Verifying that Volume Valid is asserted (RPDS[VV]).</li>
		<li>Issuing a Preset command.</li>
		<li>Verifying that Volume Valid is asserted again (RPDS[VV]).</li>
	      </ol>
	      <p>Example:</p>
	      <ul>
		<p><b>KS10></b>&nbsp;<u>rp test --init</u></p>
		<ul>
		  <p>TODO</p>
		</ul>
	      </ul>
              <p>Example transcript:</p>
              <pre align="left">
    <b>KS10></b> rp test --init
    KS10: Disk initialization test passed.
              </pre>
	    </ul>
            <b>--read</b>
            <ul>
              <p>This command will test the RPxx read operations.</p>
	      <p>
		On the RP06, cylinders 809-814 are maintenance cylinders that
		can be scribbled without corrupting the filesystem data.
	      </p>
	      <p>
		The "rp test --write" writes a data pattern to cylinder 809.
		This command reads the pattern back from cylinder 809 and
		verifies that it is correct.
	      </p>
	      <p>Example:</p>
	      <ul>
		<p><b>KS10></b>&nbsp;<u>rp test --read</u></p>
		<ul>
		  <p>TODO</p>
		</ul>
	      </ul>
            </ul>
            <b>--reset</b>
            <ul>
              <p>
		This command will reset the RH11/RPxx by issuing a
		Controller Clear to the RH11. This is accomplished by
		asserting the RHCS2[CLR] bit.
              </p>
	      <p>Example:</p>
	      <ul>
		<p><b>KS10></b>&nbsp;<u>rp reset</u></p>
		<ul>
		  <p>TODO</p>
		</ul>
	      </ul>
            </ul>
            <b>--write</b>
            <ul>
              <p>This command will test the RPxx write operations.</p>
	      <p>
		On the RP06, cylinders 809-814 are maintenance cylinders that
		can be scribbled without corrupting filesystem data.
	      </p>
	      <p>
		This command writes a data pattern to cylinder 809.
		The "rp test --read" command reads the pattern back from
		cylinder 809 and verifies that it is correct.
	      </p>
	      <p>Example:</p>
	      <ul>
		<p><b>KS10></b>&nbsp;<u>rp test --write</u></p>
		<ul>
		  <p>TODO</p>
		</ul>
	      </ul>
            </ul>
            <b>--wrchk</b>
            <ul>
              <p>This command will test the RPxx write check operations.</p>
	      <p>
		On the RP06, cylinders 809-814 are maintenance cylinders that
		can be scribbled without corrupting filesystem data.
	      </p>
	      <p>
		The "rp test --write" command writes a data pattern to cylinder
		809. The "rp test --wrchk" command reads the pattern back from
		cylinder 809 and verifies that that it is the same as the data
		transferred by the write check command.
	      <p>
	      <p>Example:</p>
	      <ul>
		<p><b>KS10></b>&nbsp;<u>rp test --wrchk</u></p>
		<ul>
		  <p>TODO</p>
		</ul>
	      </ul>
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
          <p>
            <span style="color: #ff0000">
              This command is deprecated. Use the "cpu --step" command instead.
            </span>
          </p>
          <p>Usage: si [--help] [&lt;stepcount&gt;]</p>
	  <p>Where:</p>
	  <ul>
	    If &lt;stepcount&gt; is provided, the KS10 will single-step the
	    number of instructions indicated by the &lt;stepcount&gt; option.
	    If the &lt;stepcount&gt; is not provided, the KS10 will single-step
	    once.
	  </ul>
          <b>--help</b>
          <ul>
            <p>Print "help" message.</p>
          </ul>
          <p>Examples:</p>
          <ul>
	    <p><b>KS10></b>&nbsp;<u>si 3</u></p>
            <ul>
              <p>Step 3 instructions.</p>
            </ul>
          </ul>
          <p>Example transcript:</p>
          <pre align="left">
    SMMON CMD - ^E
    <b>KS10></b> cpu --halt
    KS10: <span style="color: #ff0000">Halted.</span>
    KS10> KS10: Halt Cause: Console Halt. (PC=021605)
    <b>KS10></b> cpu --step 3
    021605  254000 021604   254 00 0 00 021604      JRST    21604
    021604  264000 021647   264 00 0 00 021647      JSR     21647
    021650  264000 021625   264 00 0 00 021625      JSR     21625
    si: single stepped 3 instructions
    <b>KS10></b> cpu --continue
    cp cont: continued.
    KS10: <span style="color: #00b050">Running.</span>
    &nbsp;
    SMMON CMD -
          </pre>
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
	  <p>This command requires no options.</p>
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
            The "st" command starts the KS10 at supplied address. This command
            sets the program counter at the specified location and begins
            execution.
          </p>
          <p>Usage: st [--help] &lt;addr&gt;</p>
	  <p>Where:</p>
	  <ul>
            &lt;addr&gt; is a valid KS10 address were code execution should
            begin.
	  </ul>
	  <p>Options:</p>
	  <ul>
            <b>--help</b>
            <ul>
              <p>Print "help" message.</p>
            </ul>
	  </ul>
          <p>Examples:</p>
          <ul>
	    <p><b>KS10></b>&nbsp;<u>st 30000</u></p>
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
	  <p>Options:</p>
	  <ul>
            <b>--help</b>
            <ul>
              <p>Print Timer Enable help.</p>
            </ul>
            <b>--en[able]</b>
            <ul>
              <p>Enable timer.</p>
            </ul>
            <b>--dis[able]</b>
            <ul>
              <p>Disable timer.</p>
            </ul>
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
	  <p>Options:</p>
	  <ul>
            <b>--help</b>
            <ul>
              <p>Print Trap Enable help.</p>
            </ul>
            <b>--en[able]</b>
            <ul>
              <p>Enable traps.</p>
            </ul>
            <b>--dis[able]</b>
            <ul>
              <p>Disable traps.</p>
            </ul>
	  </ul>
        </td>
      </tr>
<!--- wr command -->
      <tr>
        <td style="vertical-align:top" align="center"><b>wr</b></td>
        <td align="left">
          <p><b>Write</b></p>
          <p>
            The "wr" command will write to KS10 memory or Unibus IO.
            See also "rd" command.
          </p>
          <p>Usage: wr [--help] {io  | mem} &lt;addr&gt; &lt;data&gt;</p>
          <p>One of the following commands must be provided:</p>
          <ul>
            <b>mem</b>
            <ul>
              <p>Write to memory</p>
              <p>See "wr mem --help" command.</p>
            </ul>
            <b>io</b>
            <ul>
              <p>Write to IO</p>
              <p>See "wr io --help" command</p>
            </ul>
          </ul>
	  <p>Options:</p>
	  <ul>
            <b>--help</b>
            <ul>
              <p>Print "wr help" message.</p>
            </ul>
	  </ul>
        </td>
      </tr>
<!--- wr io command -->
      <tr>
        <td style="vertical-align:top" align="center"><b>wr io</b></td>
        <td align="left">
          <p><b>Write to IO</b></p>
	  <p>
	    The <b>"wr io"</b> allows the console to write data to the
	    KS10 IO devices.
	  </p>
          <p>Usage: wr io [--help] &lt;addr&gt; &lt;data&gt;</p>
	  <p>Where:</p>
	  <ul>
            <p>
	      &lt;addr&gt; is a valid KS10 IO address.<br>
              &lt;data&gt; is a 16-bit, 18-bit, or 36-bit value depending on
	      the IO device's register width.
	    </p>
	  </ul>
	  <p>Options:</p>
	  <ul>
            <b>--help</b>
            <ul>
              <p>Print "wr io" help message.</p>
            </ul>
	  </ul>
	  <p>Example:</p>
	  <ul>
	    <p><b>KS10></b>&nbsp;<u>wr io 01000000 0</u></p>
	    <ul>
              <p>Write 0 (octal) to address 01000000 (octal).</p>
	      <p>
		This command clears the Power Fail (PF) bit in the Memory
                Status Register.  See the
		<a href="wiki/Memory-Controller-and-Memory#mem-memory-status-register-msr">
		  Memory Staus Register
		</a> for details.
	      </p>
	    </ul>
	  </ul>
	</td>
      </tr>
<!--- wr mem command -->
      <tr>
        <td style="vertical-align:top" align="center"><b>wr mem</b></td>
        <td align="left">
          <p><b>Write to Memory</b></p>
	  <p>
	    The <b>"wr mem"</b> command allows the console to write data to
            KS10 memory.
	  </p>
          <p>Usage: wr mem [--help] &lt;addr&gt; &lt;data&gt;</p>
	  <p>Where:
          <ul>
	    &lt;addr&gt; is a valid KS10 memory address.<br>
            &lt;data&gt; 36-bit value.
	  </ul>
	  <p>Options:</p>
	  <ul>
            <b>--help</b>
            <ul>
              <p>Print "wr mem" help message.</p>
            </ul>
	  </ul>
	  <p>Example:</p>
	  <ul>
	    <p><b>KS10></b>&nbsp;<u>wr mem 020000 0254000</u></p>
            <ul>
              <p>Write 254000 (octal) to address 20000 (octal).</p>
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
          <p>This command accepts no options.</p>
          <p>Example transcript:</p>
          <pre align="left">
    <b>KS10></b> dasm 2000 20
    KS10: Memory disassembly:
    0002000: 254000 002021  254 00 0 00 002021      JRST    2021
    0002001: 254000 002030  254 00 0 00 002030      JRST    2030
    0002002: 254000 002051  254 00 0 00 002051      JRST    2051
    0002003: 254000 002127  254 00 0 00 002127      JRST    2127
    0002004: 777777 777777  777 17 1 17 777777      UUO777  17,@-1(17)
    0002005: 636542 626456  636 13 0 02 626456      TDZN    13,-151322(2)
    0002006: 000000 000003  000 00 0 00 000003      UUO     3
    0002007: 777777 777777  777 17 1 17 777777      UUO777  17,@-1(17)
    0002010: 254200 002010  254 04 0 00 002010      HALT    2010
    0002011: 254200 002011  254 04 0 00 002011      HALT    2011
    0002012: 254200 002012  254 04 0 00 002012      HALT    2012
    0002013: 254200 002013  254 04 0 00 002013      HALT    2013
    0002014: 254200 002014  254 04 0 00 002014      HALT    2014
    0002015: 254200 002015  254 04 0 00 002015      HALT    2015
    0002016: 254200 002016  254 04 0 00 002016      HALT    2016
    0002017: 254200 002017  254 04 0 00 002017      HALT    2017
    <b>KS10></b> zm
    zm: Zeroing memory (1024 kW). This takes about 30 seconds.
    <b>KS10></b> dasm 2000 20
    0002000: 000000 000000  000 00 0 00 000000      UUO
    0002001: 000000 000000  000 00 0 00 000000      UUO
    0002002: 000000 000000  000 00 0 00 000000      UUO
    0002003: 000000 000000  000 00 0 00 000000      UUO
    0002004: 000000 000000  000 00 0 00 000000      UUO
    0002005: 000000 000000  000 00 0 00 000000      UUO
    0002006: 000000 000000  000 00 0 00 000000      UUO
    0002007: 000000 000000  000 00 0 00 000000      UUO
    0002010: 000000 000000  000 00 0 00 000000      UUO
    0002011: 000000 000000  000 00 0 00 000000      UUO
    0002012: 000000 000000  000 00 0 00 000000      UUO
    0002013: 000000 000000  000 00 0 00 000000      UUO
    0002014: 000000 000000  000 00 0 00 000000      UUO
    0002015: 000000 000000  000 00 0 00 000000      UUO
    0002016: 000000 000000  000 00 0 00 000000      UUO
    0002017: 000000 000000  000 00 0 00 000000      UUO
    <b>KS10></b>
          </pre>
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

