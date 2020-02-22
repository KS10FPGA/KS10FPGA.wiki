The console software is relatively simple multi-threaded Linux application.

One thread simply polls the KS10 hardware status for changes in the RUN/HALT
state and polls for CTY output characters.  In a more advanced implementation,
this function would be implemented with a pair of interrupts - but for now,
that is an unnecessary complication.

The other thread performs all of the other tasks.

The software uses the pthread library for multi-threading and uses a pthread 
mutex to ensure atomic operations on the KS10 FPGA AXI4-Lite IO interface.

## Software Operation

The console software checks and displays the contents of the KS10 FPGA Firmware Revision Register and performs some self-tests on the KS10 Console Interface Registers.  Once the KS10 FPGA firmware version has been verified to be compatible with the KS10 console software, the console software starts the KS10 FPGA which begins executing microcode. The KS10 microcode initializes the Arithmetic Logic Unit (ALU) registers, initializes variables stored in the RAMFILE, and performs a basic built-in test of the ALU. After this is completed, the KS10 FPGA processor halts and reports selftest status. 

When the console processor detects that the KS10 has halted, the console checks the KS10 status to ensure that the KS10 internal selftests have completed successfully, and waits for the operator to select a boot device, read the boot code into KS10 memory, and begin execution at the proper entry point.

The console boot sequence to the Diagnostic Monitor is as follows:

<pre>
KS10: Console started.
KS10: Copyright 2012-2020 (c) Rob Doyle.  All rights reserved.
KS10: FPGA Firmware is REV 00.20
KS10: Console Interface Register test completed successfully.
KS10: Status thread started.
KS10: Booting...
KS10: Running.
KS10: Halted.
KS10: RH11 failed to initialize SDHC media.
KS10: RH11 status is 0x0100000000000000
  State  = 1
  ErrNum = 0
  ErrVal = 0
  WrCnt  = 0
  RdCnt  = 0
  Res1   = 0x00
  Res2   = 0x00
  Res3   = 0x00
KS10: Halt Cause: Microcode Startup. (PC=000000)
  Halt Status Block Address is 376000
  PC  is 000000000000     HR  is 702300000100
  MAG is 377777777777     ONE is 000000000001
  AR  is 000000000100     ARX is 000000000001
  BR  is 000000376000     BRX is 000373000420
  EBR is 000000000000     UBR is 000000000000
  MSK is 777777777777     FLG is 000000000000
  PI  is 000000000000     X1  is 000001000001
  TO  is 000000000000     T1  is 000000000002
  VMA is 140000000000
KS10> DS UNIT=2
KS10> BT 1
</pre>

## Console Commands

The KS10 FPGA implementation is quite a bit different than the original DEC KS10.  Commands to manipulate magtape parameters, microcode RAM contents, start/stop/single-step clocks, KLINK mode, 8080 microprocessor register and memory have been deleted and will not be implemented.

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

## SafeRTOS Threading

SafeRTOS is a multi-thread Real Time Operating System (RTOS) for embedded processors.  This RTOS is built into the microcontroller ROM so it does not require any ROM storage. The KS10 Console operating context includes 6 threads and 4 interrupts. 

A threading diagram is illustrated below:

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/sw/threading.png"></p>
<p align="center">KS10 Console Threading Diagram</p>

The sections that follow describe how the KS10 Console software is hosted by the operating system.

### Main Task

The LM3S9B96 microcontroller begins execution at the reset vector.  The Main Task performs some basic hardware initialization, prints a startup message on the CTY serial port, ensures the processor is at an appropriated revision, and starts the SafeRTOS operating system. This task also immediately starts the telnet/lwIP task, the Console Task, and then starts the SafeRTOS scheduler.  

The SafeRTOS scheduler never returns back 
to the Main Task and therefore the Main Task no longer exists once the SafeRTOS scheduler is started.

### Console Task

The bulk of the Console operation occurs within the context of the Console Task.  This task executes from startup approximately as follows:

<ol>
  <li>Start the Telnet/lwIP Task.</li>
  <li>Start the SD Task.</li>
  <li>Program the FPGA with firmware.</li>
  <li>Once the FPGA is programmed, check the FPGA Version Register to ensure an appropriate response.</li>
  <li>Selftest the various KS10 interface registers.</li>
  <li>Enable KS10 interrupts.</li>
  <li>Release the KS10 from reset.  The KS10 will perform a rudimentary ALU self-test, compute some constants (power-of-ten tables), halt, and indicate self-test status back to the console microcontroller.</li>
  <li>Wait for the KS10 to halt.</li>
  <li>Create the UART character queue that allows the UART Interrupt to transfer characters to the RTOS tasks.</li>
  <li>Configure the KS10.</li>
  <li>Once the KS10 is configured, the Console Task receives characters, performs line buffering, and creates a command line.  When a newline is detected, a Command Task is created and a pointer to the command line is provided as an argument to the task.  The command is processed by the Command Task.   When the command is completed it terminates, and the Console Task resumes operation.</li>
</ol>


### Command Task

All commands execute within the context of the Command Task.  When a command is to be executed, the task is created.  When the command completes execution, the Command Task terminates.

The Console Task can suspend the Command Task when an XOFF (^S) character is received. This suspends the UART output.

The Console Task can resume the Command Task when an XON (^Q) character is received.  This resumes the UART output.

The Command Task is terminated (deleted) when an ETX (^C) character is received.  When the Console Task terminates, the processing resumes in the Console Task - which outputs the command prompt.

### Telnet/lwIP Task

This task provides a very basic telnet echo program on top of lwIP that is used to exercise the Ethernet capabilities of the Console Microcontroller.

Currently this has no practical purpose. In the future, the software may allow the DZ11 Terminal Multiplexer to be accessed via Ethernet instead of RS-232. It would be nice to implement KS10 networking.

For now this is just a place-holder for useful functionality.

### Secure Digital (SD) Task

The SD Task is very simple.  It simply polls SD Card detection input and determines if an SD Card had been inserted or ejected.

When the card is ejected, the SD card is no longer accessible.

When the SD card is inserted, the card is initialized.  If the initialization is successful, the FAT filesystem is mounted on top of the SD Card.  If that is successful, the SD Card can be accessed by the KS10 Console.

### Idle Task

The Idle Task is executed when no other task needs to be executing.  In this application, it does absolutely nothing but waste CPU cycles.

### UART Interrupt

The UART receiver is serviced by the UART Interrupt.  The UART interrupt simply queues received characters to either the Console Task or the Command Task.  The UART transmitter is serviced by the Console Task or Command Task directly.

### KS10 CTY Interrupt

The CTY communication between the KS10 and the Console includes and interrupt in both the KS10 Processor and in the Console Microcontroller and a chunk of KS10 that is accessible by both devices.

The CTY Interrupt simply gets a character from the console communications block and prints it.

### KS10 Halt Interrupt

The KS10 FPGA provides a RUN/HALT signal that is attached to a console microcontroller interrupt pin.  When this RUN/HALT signal transitions state in either direction, a Halt Interrupt is created.
When the KS10 transitions from RUN to HALT, a halt message and a Halt Status Dump is displayed on the CTY.
When the KS10 transitions from HALT to RUN, a run message is displayed on the CTY.

### Ethernet Interrupt

An Ethernet Interrupt is generated when an Ethernet packet is received.  The Ethernet interrupt does not actually read the packet from the hardware; it simply notifies the Telnet/lwIP task that Ethernet data is available.

The interrupt simply writes dummy data to a SafeRTOS queue that ‘wakes’ the Telnet/lwIP Task which is performing a “blocking wait” on the queue status.

## Status

Right now the Console Microcontroller’s software functionality is still very basic. Software is being added as required to debug the KS10 FPGA firmware and hardware.

The TCP/IP stack contains a mini- telnet echo application that can be used to test the lwIP stack.  Eventually I would like to add telnet interfaces to the Console CTY and the DZ11 TTYs.  I would also like to add KS10 networking.