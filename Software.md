The console software is relatively simple multi-threaded Linux application.

One thread simply polls the KS10 hardware status for changes in the RUN/HALT
state and polls for CTY output characters.  In a more advanced implementation,
this function would be implemented with a pair of interrupts - but for now,
that is an unnecessary complication.

The other thread performs all of the other tasks.

The software uses the pthread library for multi-threading and uses a pthread 
mutex to ensure atomic operations on the KS10 FPGA AXI4-Lite IO interface.

## Software Operation

At startup, the console software checks and displays the contents of the KS10 FPGA Firmware Revision Register and performs some self-tests on the KS10 Console Interface Registers.  Once the KS10 FPGA firmware version has been verified to be compatible with the KS10 console software, the console software starts the KS10 FPGA which begins executing microcode. The KS10 microcode initializes the Arithmetic Logic Unit (ALU) registers, initializes variables stored in the RAMFILE, and performs a basic built-in test of the ALU. After this is completed, the KS10 FPGA processor halts and reports selftest status back to the Console Processor.

When the Console Processor detects that the KS10 has halted, the console checks the KS10 status to ensure that the KS10 internal selftests have completed successfully, and waits for the operator to select a boot device, read the boot code into KS10 memory, and begin execution at the proper entry point.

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

The following table enumerates the details and status of the Console Commands.

| Command | Argument | Description                    |    Detailed Description                                                                                                                |     Status      |
|---------|----------|--------------------------------|----------------------------------------------------------------------------------------------------------------------------------------|-----------------|
|   BC    |          | Boot Check                     | Check the KS10 boot path                                                                                                               | Not implemented |
|   BT    |          | Boot to Monitor from Disk      | This command boots to the Monitor from the selected RPxx disk drive.                                                                   |                 |
|   BT    |     1    | Boot to Diagnostics from Disk  | This command boots to the Diagnostic Monitor the from the selected RPxx disk drive.                                                    |                 |
|   CE    | {1 \| 0} | Cache Enable                   | Enable/Disable the KS10 cache.                                                                                                         | Not implemented |
|   CH    |          | Clock Halt                     | Halt the KS10 clock.                                                                                                                   |                 |
|   CO    |          | Continue                       | Continue KS10 program execution. The KS10 will exit the HALT state and begin program execution. The console program enters user mode.  |                 |
|   CP    |   arg    | Clock Pulse                    | Clock the KS10 arg times.                                                                                                              | Not implemented |
|   CS    |          | Clock Start                    | Start the KS10 clock.                                                                                                                  | Not implemented |
|   DB    |   arg    | Deposit Bus                    | Deposit $(arg) onto KS10 bus. This is a console loopback selftest command.                                                             | Not implemented |
|   DC    |   arg    | Deposit CRAM                   | Deposit $(arg) into CRAM memory at address previously set by EC or LC command.                                                         | Not implemented |
|   DF    |   arg    | Deposit CRAM                   | Deposit $(arg) into CRAM address at address and diagnostic function previous loaded by LC and LF command.                              | Not implemented |
|   DK    |   arg    | Deposit 8080 Memory            | Deposit $(arg) into 8080 memory at address previously set by LK command.                                                               | Not implemented |
|   DI    |   arg    | Deposit KS10 IO                | Deposit $(arg) into KS10 IO at address previously set by an LI or EI command. (IO can be 8-bit, 16-bit, 18-bit or 36-bit)              |                 |
|   DM    |   arg    | Deposit KS10 Memory            | Deposit $(arg) into KS10 memory at address previously set by LA command.                                                               |                 |
|   DN    |   arg    | Deposit Next                   | Deposit $(arg) into next KS10 memory address at address previously set by LA command.                                                  |                 |
|   DR    |   arg    | Deposit 8080 IO                | Deposit $(arg) into 8080 IO at address previously set by LR command.                                                                   | Not implemented |
|   DS    |          | Show Disk Boot Parameters      | Show UBA address, RH11 Base Address, and RP06 Unit Number                                                                              |                 |
|   DS    |   arg    | Set Disk Boot Parameters       | DS {UBA=n} {BASE=nnnnnnn} {UNIT=n} <br>UBA must be 1<br>BASE must be 776700<br>UNIT must be 0-7 <br>All others are invalid             |                 |
|   EB    |          | Examine Bus                    | Examine the KS10 bus. This is a console loopback selftest command.                                                                     | Not implemented |
|   EC    |   arg    | Examine CRAM                   | Examine CRAM at address $(arg)                                                                                                         | Not implemented |
|   EI    |          | Examine KS10 I/O               | Examine KS10 IO at address previously set by an LI command.                                                                            |                 |
|   EI    |   arg    | Examine KS10 I/O               | Examine KS10 IO at address $(arg)                                                                                                      |                 |
|   EJ    |          | Examine CRAM Jumps             | Examine CRAM Curr, Next, J, Sub fields.                                                                                                | Not implemented |
|   EK    |          | Examine 8080 memory            | Examine 8080 memory at address previously set by an LK command.                                                                        | Not implemented |
|   EK    |   arg    | Examine 8080 memory            | Examine 8080 memory at address $(arg)                                                                                                  | Not implemented |
|   EM    |          | Examine KS10 Memory            | Examine KS10 Memory at address previously set by an LA command.                                                                        |                 |
|   EM    |   arg    | Examine KS10 Memory            | Examine KS10 Memory at address $(arg)                                                                                                  |                 |
|   ER    |          | Examine 8080 IO                | Examine 8080 IO at address previously set by an LR command.                                                                            | Not implemented |
|   ER    |   arg    | Examine 8080 IO                | Examine 8080 IO at address $(arg)                                                                                                      | Not implemented |
|   EX    |   arg    | Execute Instruction            | Execute single KS10 instruction.  The KS10 will exit the HALT state, execute a single instruction, and return to the HALT state.       |                 |
|   HA    |          | Halt                           | Halt the KS10.                                                                                                                         |                 |
|   KL    | {1 \| 0} | KLINIK mode                    | Enable/Disable KLINIK                                                                                                                  | Not implemented |
|   LA    |   arg    | Sset KS10 Memory Address       | Set KS10 FPGA memory address to $(arg). The valid address range is 0000000-3777777.                                                    |                 |
|   LB    |          | Load Bootstrap to Monitor      | This command boots to the Monitor the from the selected disk drive.                                                                    |                 |
|   LB    |    1     | Load Bootstrap to Diagnostic Monitor | This command boots to the Diagnostic Monitor from the selected disk drive.                                                       |                 |
|   LC    |   arg    | Set CRAM Address               | Set CRAM address to $(arg)                                                                                                             | Not implemented |
|   LF    |   arg    | Set CRAM Word Select           | Set CRAM word select to $(arg)                                                                                                         | Not implemented |
|   LI    |   arg    | Set KS10 IO Address            | Set KS10 IO address to $(arg)                                                                                                          |                 |
|   LK    |   arg    | Set 8080 Memory Address        | Set 8080 memory address to $(arg)                                                                                                      | Not implemented |
|   LR    |   arg    | Set 8080 IO address            | Set 8080 IO address to $(arg)                                                                                                          | Not implemented |
|   LT    |          | Lamp Test                      | Blink the indicator lights.                                                                                                            | Not implemented |
|   MB    |          | Load Bootstrap to Monitor      | Load the monitor boot program from the tape selected last.                                                                             | Not implemented |
|   MK    |   arg    | Mark Microcode                 | Mark microcode word at CRAM address $(arg).                                                                                            | Not implemented |
|   MM    |          | Set KLINK state to APT         |                                                                                                                                        | Not implemented |
|   MR    |          | Master Reset                   | Momentarily reset the KS10.                                                                                                            |                 |
|   MR    |{on\|off} | Master Reset                   | Set the KS10 reset state.                                                                                                              |                 |
|   MS    |          | Show Magtape Boot Parameters   | Show UBA address, RH11 Base Address, TU45 Unit Number, Slave Number, and Density                                                       | Not implemented |
|   MS    |   arg    | Set Magtape Boot Parameters    | Set Magtape Boot Parameters                                                                                                            | Not implemented |
|   MT    |          | Boot to Monitor from Magtape   | This command boots to the Monitor from the selected Magtape drive.                                                                     | Not implemented |
|   MT    |    1     | Boot to Diagnostics from Magtape | This command boots to the Diagnostic Monitor from the selected Magtape drive.                                                        | Not implemented |
|   PE    |   arg    | Parity Enable                  | Parity Enable.                                                                                                                         | Not implemented |
|   PM    |          | Pulse Microcode                | Pulse Microcode.  Issue CP and EJ                                                                                                      | Not implemented |
|   PW    |          | KLINIK Password                | Sets or clears KLINIK password                                                                                                         | Not implemented |
|   RC    |          | Repeat                         | Repeat last command or last command string until any CTY key is depressed.                                                             | Not implemented |
|   RP    |   arg    | Repeat                         | Repeat last command or last command string, $(arg) times.                                                                              | Not implemented |
|   SC    | {1 \| 0} | Soft CRAM Errors               | Enable/Disable soft CRAM errors.                                                                                                       | Not implemented |
|   SD    |   DIR    | SD Directory                   | Show directory of Secure Digital Card (new command)                                                                                    |                 |
|   SH    |          | Shutdown                       | Deposits nonzero data into KS10 memory location 30 to allow orderly shutdown of the monitor.                                           |                 |
|   SI    |          | Single Step                    | Executes next KS10 instruction.                                                                                                        |                 |
|   SM    |   arg    | Start Microcode                | Start microcode at address $(arg)                                                                                                      | Not implemented |
|   ST    |   arg    | Start                          | Start KS10 program at address $(arg). Console program enters user mode.                                                                |                 |
|   TE    | {1 \| 0} | Timer Enable                   | Enable/Disable KS10 CPU Interval Timer.                                                                                                |                 |
|   TP    | {1 \| 0} | Trap Enable                    | Enable/Disable KS10 CPU traps.                                                                                                         |                 |
|   TT    |          | Tranfer KLINIK                 | Tranfer KLINIK line to user mode.                                                                                                      | Not implemented |
|   UM    |   arg    | Unmark Microcode Word          | Unmark microcode word at CRAM at address $(arg)                                                                                        | Not implemented |
|   VD    |          | Verify Disk                    | Verify CRAM against disk.                                                                                                              | Not implemented |
|   VT    |          | Verify Tape                    | Verify CRAM against tape.                                                                                                              | Not implemented |
|   ZM    |          | Zero Memory                    | Deposit 0 into all KS10 memory locations.                                                                                              |                 |

## Status

Right now the Console Processor's software functionality is still very basic due to the recent hardware platform changes.

