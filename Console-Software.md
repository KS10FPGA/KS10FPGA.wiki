The console software is an application built on top of the SafeRTOS Real Time Operating System (RTOS) for embedded processors. SafeRTOS provides rudimentary priority-based multitasking, queue-based intertask communications, semaphores, other simple OS features. More interestingly, the SafeRTOS executable is built-in to the Console Microcontroller’s ROM – so it doesn’t use any Flash Memory.

The console software uses a mix of off-the-shelf and custom software components. The off-the-shelf software components that are used by the console software are listed below:

<ul>
  <li>Revision 9107 of the Stellaris Peripheral Driver Library – Copyright (c) 2005-2012 Texas Instruments Incorporated. This library is located in the internal ROM of the LM3S9B96 microcontroller.</li>
  <li>SafeRTOS – Copyright (C) Wittenstein High Integrity Systems. The SafeRTOS object code is also located in the internal ROM of the LM3S9B96 microcontroller.</li>
  <li>FatFs R0.09b – FAT Filesystem – Copyright (C) 2013, ChaN, all right reserved.</li>
  <li>lwIP TCP/IP stack – Copyright (c) 2001-2004 Swedish Institute of Computer Science.</li>
</ul>

The Console Microcontroller is implemented using a mix of C and C++ software – most of the KS10 console software is implemented in C++ while the COTS FAT32 filesystem software and the lwIP TCP/IP stack is implemented in plain old C. All code is built using a GCC embedded ARM toolset.

The code can be programmed into the LM3S9B96 microcontroller using the openocd application via the USB hardware that is included on the board.

## Software Operation

The console software initializes the microcontroller, performs a few self-tests on the hardware, loads the Xilinx FPGA with firmware, displays the contents of the KS10 FPGA Firmware Revision Register, initializes the SD Card device, and mounts a FAT32 filesystem on the SDHC Card device.

When the console has been initialized, the console microcontroller starts the KS10 FPGA and the KS10 FPGA begins executing microcode. The KS10 microcode initializes the Arithmetic Logic Unit (ALU) registers, initializes variables stored in the RAMFILE, and performs a basic built-in test of the ALU. After this is completed, the KS10 FPGA microcode halts. 
When the console microcontroller detects that the KS10 has halted, the console checks the KS10 status to ensure that the KS10 selftests have completed successfully, and waits for the operator to select a boot device and read the boot code into KS10 memory.

The console microcontroller can load code using PDP-10 Magtape images (.SAV files) from the SD Card.
Lastly, the console microcontroller sets a starting address for the KS10 to begin execution and starts the KS10.   For some boot devices, the starting address can be obtained by reading the boot media.

The console boot sequence to the Diagnostic Monitor is as follows:

<pre>
CPU : Console alive.
CPU : Device identifier is 0x10040203.
NET : MAC Address is 01:1a:b6:00:64:00
NET : Successfully started telnet task.
NET : Telnet servers started.
SDHC: Card inserted.
SDHC: SDHC Card Initialized Successfully.
SDHC: Manufacturer ID  : 0x03
SDHC: OEM ID           : SD
SDHC: Product Name     : SS08G
SDHC: Product Revision : 8.0
SDHC: Product SN       : 2509bfc2
SDHC: Manufacture Date : 3/2014
SDHC: FAT filesystem successfully mounted on SD media.
KS10: EPI interface initialized.
FPGA: Programming with firmware from Serial Flash. . . . . . .
FPGA: Programmed successfully.
KS10: FPGA Firmware is REV 00.10
KS10: Console Interface Register test completed successfully.
KS10: Halted.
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
KS10: RH11 successfully initialized SDHC media.
KS10> <b>DS UNIT=2</b>
KS10> <b>BT 1</b>
KS10: Running.

* SMMON [DSQDC] - DECSYSTEM 2020 DIAGNOSTIC MONITOR - VER 0.3 *

SMMON CMD - <b>F</b>

BEWARE.TXT      2       CONVRT.SAV      32
CZDLDD.BIN      26      CZDLDG.BIN      27
CZDMCC.BIN      32      CZDMEC.BIN      28
CZDMED.BIN      28      CZDMFB.BIN      31
CZDMFC.BIN      32      CZDMGD.BIN      27
CZDMHB.BIN      19      CZDMHC.BIN      19
CZDPBC.BIN      26      CZDPCD.BIN      22
CZDPDD.BIN      21      CZDPEB.BIN      11
CZM9BA.BIN      8       CZM9BD.BIN      12
CZQMCF.BIN      27      CZQMCG.BIN      27
DECX11.BIN      62      DECX11.CNF      1
DECX11.MAP      2       DIAG.DN22       1
DMPBOT.BIN      1       DS65B.BIN       63
DSANA.SAV       137     DSANAL.KMC      7
DSANAM.KMC      6       DSANB.SAV       35
DSCDA.SAV       51      DSDUA.SAV       74
DSDZA.SAV       51      DSKAA.SAV       19
DSKAB.SAV       21      DSKAC.SAV       15
DSKAD.SAV       17      DSKAE.SAV       13
DSKAF.SAV       16      DSKAG.SAV       8
DSKAH.SAV       33      DSKAI.SAV       38
DSKAJ.SAV       26      DSKAK.SAV       48
DSKAL.SAV       52      DSKAM.SAV       33
DSKBA.SAV       98      DSKCA.SAV       26
DSKCB.SAV       13      DSKCC.SAV       27
DSKCD.SAV       49      DSKCE.SAV       39
DSKCF.SAV       72      DSKCG.SAV       48
DSKDA.SAV       110     DSKEA.SAV       40
DSKEB.SAV       29      DSKEC.SAV       25
DSKFA.SAV       14      DSKMA.SAV       77
DSLPA.SAV       119     DSLTA.SAV       8
DSMMA.SAV       34      DSMMB.SAV       6
DSMMC.SAV       16      DSMMD.SAV       11
DSPCA.SAV       90      DSPCB.SAV       71
DSRHA.SAV       46      DSRMA.SAV       190
DSRMB.SAV       191     DSRPA.SAV       200
DSTUA.SAV       181     DSTUB.SAV       97
DSUBA.SAV       50      DSXLA.INP       9
DUMP0.DMP       112     DZDMCB.BIN      32
DZDMEB.BIN      27      DZDMFB.BIN      31
DZDMHB.BIN      19      GKAAA0.BIC      15
GKABC0.BIC      16      KS10.MCL        442
KS10.MCR        1777    KS10.RAM        48
KS10.RSQ        8       KS10.ULD        165
SMAPT.HLP       1       SMAPT.SAV       12
SMBC2.EXE       136     SMBC2.SAV       125
SMCPU.CMD       1       SMDDT.HLP       8
SMDDT.SAV       27      SMFILE.EXE      168
SMFILE.HLP      2       SMFILE.TXT      15
SMFLT.CMD       1       SMMAG.EXE       36
SMMAG.SAV       18      SMMON.EXE       36
SMMON.SAV       25      SMTAPE.DIR      14
SMTAPE.MTA      3       SMTAPE.RAM      48
SMTAPE.RDI      4       SMTAPE.SAV      30
SMUSR.CMD       1       SUBSM.SAV       23
SUBUSR.SAV      18      ZDLDB0.BIN      20
ZDPBBX.BIN      26      ZDPCBX.BIN      22
ZDPDBX.BIN      22      ZDPEA0.BIN      12
ZDPFB0.BIN      4
SMMON CMD -
</pre>

This SD Card has mostly diagnostic programs loaded on it.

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