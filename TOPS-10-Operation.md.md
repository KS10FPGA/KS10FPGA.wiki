<pre>
KS10: Console started.
KS10: Copyright 2012-2022 (c) Rob Doyle.  All rights reserved.
KS10: FPGA Firmware is REV 00.39
KS10: Console Interface Register test completed successfully.
KS10: Halt Status thread started.
KS10: CTY thread started.
KS10: Booting KS10.
KS10: Running.
KS10: Halted.
KS10: Processing Initialization File "ks10.ini".
KS10: Attached file "red405a2.tap" to slave 0. (4487568 bytes)
TAPE: Unit 0: Tape file is valid.
KS10: Attached file "blank.tap" to slave 1. (4 bytes)
TAPE: Unit 1: Tape file is invalid. Missing logical EOT.
KS10: RP06 successfully initialized SDHC media.
TAPE: Unit 0: Tape thread started.
TAPE: Unit 1: Tape thread started.
KS10: Halt Cause: Microcode Startup. (PC=000000)
KS10> <b>RP BOOT --UNIT=0</b>
KS10: Reading Home Block.
KS10: Reading FE File Page.
KS10: Reading Monitor Pre-Boot Page.
KS10: Booting from address 0001000.
KS10: Running.
BOOT V3(47)<br>
BOOT><b>&lt;RET&gt;</b>
[Loading from DSKB:SYSTEM.EXE[1,4]]<br>
VNW 10-14-99
Why reload: <b>NEW</b>
Date: <b>12-12</b>
Time: <b>13:13</b><br>
Startup option: <b>GO</b>
%Unit RPA2 -   TOPS-20 system pack mounted - Unit considered off-line<br>
VNW 13:13:03 CTY system 2020
Connected to Node (0) Line # 12
Welcome to TOPS-10 7.03
Steuben Technologies Distribution Revision 1.4
Installed software:
BASIC,COBOL(68 and 74), FORTRAN, ALGOL10A
,BLISS-36 V4.2, SORT, RMS, APLSFV2,KERMIT(K10MIT 3(136)), SED
DBMS V5A, IQL3A V30, Message System V11CK, HAUNT, ADVENT<br>
Although the software is installed, not all of it is tested.
and some of it like DBMS and the message system needs to be set up.
refer to the software notebooks and the documents on the
distrobution tape extracted files for the products you need.
at pdp-10.trailing-edge.com<br>
For more information,updates and to report bugs or make comments please
go to http://www.steubentech.com/~talon/pdp10
or email me at wschaub@steubentech.com<br>
to login as a normal user type login public
to login as operator login as 1,2 password mcp
to run advent type r dsk:adv under the public account (42,42)<br>
to remove this message login as 1,2 and delete sys:notice.txt<br>
.LOGIN 1,2
.R OPSER
[OPRPAF Processing auto command file]
?OPRALF LOOKUP failure 0
*
[CCPWFD Waiting for file daemon to start]
<b>LOGIN 1,2 mcp</b>
!13:13:28(0)
        Job 9  VNW  TTY13
!dir%%TTY STOMPER - Starting<br>
!13:13:42(0)
        [LGNJSP Other jobs same PPN]
        [LGNLAS Last access to [1,2] succeeded on 14-Aug-7:17:33:28]
        13:13   12-Dec-99   Sunday
        .
        140B    SFD     6  <775>   15-Oct-99    DSKB:   [1,2]
        EDT     SFD     4  <775>   15-Oct-99
        BASIC   SFD     1  <775>   15-Oct-99
        TMP     SFD     1  <775>   31-Dec-02
        ADV     F4     22  <057>   14-Aug-07
        FORDOC  SFD     1  <775>   14-Aug-07
        FORRUN  SFD     1  <775>   14-Aug-07
        FORTES  SFD     1  <775>   14-Aug-07
        FOROTS  SFD     1  <775>   14-Aug-07
        FORCOM  SFD     2  <775>   14-Aug-07
        FORTOO  SFD     5  <775>   14-Aug-07
        TEXT           32  <057>   14-Aug-07
        IOFIL   FOR     1  <057>   14-Aug-07
        IOFIL   REL     2  <057>   14-Aug-07
        ADV     REL    38  <057>   14-Aug-07
        ADV     DAT    33  <057>   14-Aug-07
        BACKUP  LOG     8  <057>   14-Aug-07
        ADVSYS  REL    38  <057>   14-Aug-07
        ADV     EXE    48  <057>   14-Aug-07
        Total of 245 blocks in 19 files on DSKB: [1,2]
        K10MIT  SFD     1  <775>   23-Oct-06    DSKC:
        FORDOC  SFD     1  <775>   14-Aug-07
        FORRUN  SFD     1  <775>   14-Aug-07
        FORTES  SFD     1  <775>   14-Aug-07
        FOROTS  SFD     1  <775>   14-Aug-07
        FORCOM  SFD     1  <775>   14-Aug-07
        FORTOO  SFD     1  <775>   14-Aug-07
        Total of 7 blocks in 7 files on DSKC: [1,2]
        Grand total of 252 blocks in 26 files
        .
*<b>R DSK:ADV</b>
!13:14:12(0)
        PAUSE
        INIT DONE
        Type G to Continue, X to Exit, T To Trace.
        *
*<b>G</b>
!13:14:20(0)
        WELCOME TO ADVENTURE!!  WOULD YOU LIKE INSTRUCTIONS?
*<b>YES</b>
!13:14:23(0)
        SOMEWHERE NEARBY IS COLOSSAL CAVE, WHERE OTHERS HAVE FOUND
        FORTUNES IN TREASURE AND GOLD, THOUGH IT IS RUMORED
        THAT SOME WHO ENTER ARE NEVER SEEN AGAIN. MAGIC IS SAID
        TO WORK IN THE CAVE.  I WILL BE YOUR EYES AND HANDS. DIRECT
        ME WITH COMMANDS OF 1 OR 2 WORDS.
        (ERRORS, SUGGESTIONS, COMPLAINTS TO CROWTHER)
        (IF STUCK TYPE HELP FOR SOME HINTS)
        YOU ARE STANDING AT THE END OF A ROAD BEFORE A SMALL BRICK
        BUILDING . AROUND YOU IS A FOREST. A SMALL
        STREAM FLOWS OUT OF THE BUILDING AND DOWN A GULLY.
</pre>