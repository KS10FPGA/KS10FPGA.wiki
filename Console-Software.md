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

## Status

Right now the Console Microcontroller’s software functionality is still very basic. Software is being added as required to debug the KS10 FPGA firmware and hardware.

The TCP/IP stack contains a mini- telnet echo application that can be used to test the lwIP stack.  Eventually I would like to add telnet interfaces to the Console CTY and the DZ11 TTYs.  I would also like to add KS10 networking.