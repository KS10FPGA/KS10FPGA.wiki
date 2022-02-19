
The Reliability Exerciser and Diagnostic Pack (RED PACK) is a very useful
diagnostic tool that DEC provided to its Field Service Engineers to help
maintain and repair the KS10.

The procedure for creating the RED PACK using the SIMH simulator was provided 
by Peter Hettkamp as a response to my query on the alt.sys.pdp10 newsgroup.
Thanks Peter.

Download and unzip the RED PACK tape image and help file from
pdp-10.trailing-edge.com as follows:

<pre><b>
$ wget http://pdp-10.trailing-edge.com/tapes/red405a2.tap.bz2 red405a2.tap.bz2
$ wget http://pdp-10.trailing-edge.com/red405a2/11/red/red20.hlp red20.hlp
$ bunzip2 red405a2.tap.bz2
</b></pre>

Use your favorite editor to create a command script for SIMH.
I use the following script:

<pre><b>
$ cat red405a2.cmd
set rp0 rp06
att rp0 red405a2.rp06
set tu0 format=e11
set tu0 locked
att tu0 ./red405a2.tap
</b></pre>

Start SIMH as follows:

<pre>
$ <b>./pdp10 red405a2.cmd</b>
</pre>
 
PDP-10 simulator V4.0-0 Beta        git commit id: 8204a203<br>
sim> <b>boot tu0</b><br>

The RED405A2 tape is a KS10 boot tape.  The first file on a bootable tape is the
microcode for the KS10 console processor. The SIMH does not make
complete sense out of it.  Interrupt SIMH by typing ^E.  Then boot again
from tu0. This time, the tape is positioned at the second file on the tape,
which is MTBOOT:

<b>^E</b>
Simulation stopped, PC: 775451<br>
sim> <b>boot tu0</b><br>

MTBOOT ><b>/L</b>

The /G143 is used to load the initial monitor.  Note: the parameters are
set per the instructions in “red20.hlp” file that was downloaded.

MTBOOT ><b>/G143</b>
<br>
[FOR ADDITIONAL INFORMATION TYPE "?" TO ANY OF THE FOLLOWING QUESTIONS.]<br>
<br>
DO YOU WANT TO REPLACE THE FILE SYSTEM ON THE PUBLIC STRUCTURE? <b>Y</b><br>
<br>
DO YOU WANT TO DEFINE THE PUBLIC STRUCTURE? <b>Y</b><br>
<br>
HOW MANY PACKS ARE IN THIS STRUCTURE: <b>1</b><br>
<br>
ON WHICH "CHANNEL,UNIT" IS LOGICAL PACK # 0 MOUNTED: ?<br>
[ENTER A PAIR OF NUMBERS SEPARATED BY A COMMA THAT SPECIFY THE<br>
 CHANNEL AND UNIT UPON WHICH THE APPROPRIATE PACK IS MOUNTED.<br>
 THE FOLLOWING IS A LIST OF VALID CHANNEL,UNIT PAIRS:<br>
0,0 ;TYPE=RP06<br>
0,1 ;TYPE=RP06,OFFLINE<br>
0,2 ;TYPE=RP06,OFFLINE<br>
0,3 ;TYPE=RP06,OFFLINE<br>
0,4 ;TYPE=RP06,OFFLINE<br>
0,5 ;TYPE=RP06,OFFLINE<br>
0,6 ;TYPE=RP06,OFFLINE<br>
0,7 ;TYPE=RP06,OFFLINE<br>
]<br>
<br>
ON WHICH "CHANNEL,UNIT" IS LOGICAL PACK # 0 MOUNTED: <b>0,0</b><br>
<br>
DO YOU WANT THE DEFAULT SWAPPING SPACE? <b>N</b><br>
<br>
HOW MANY PAGES FOR SWAPPING? <b>5000</b><br>
<br>
DO YOU WANT THE DEFAULT SIZE FRONT END FILE SYSTEM? <b>N</b><br>
<br>
HOW MANY PAGES FOR THE FRONT END FILE SYSTEM? <b>0</b><br>
<br>
DO YOU WANT THE DEFAULT SIZE BOOTSTRAP AREA? <b>N</b><br>
<br>
HOW MANY PAGES FOR THE BOOTSTRAP FILE? <b>100</b><br>
<br>
[STRUCTURE "PS" SUCCESSFULLY DEFINED]<br>
<br>
[PS MOUNTED]<br>
<br>
%%NO SETSPD<br>
<br>
System restarting, wait...<br>
ENTER CURRENT DATE AND TIME: <b>23-NOV-2015 21:24</b><br>
<br>
YOU HAVE ENTERED MONDAY, 23-NOVEMBER-2015 9:24PM,<br>
 IS THIS CORRECT (Y,N) <b>Y</b><br>
WHY RELOAD? <b>RED 405 BUILD</b>
<br>
<SYSTEM>ACCOUNTS-TABLE.BIN NOT FOUND - ACCOUNT VALIDATION IS DISABLED
<br>
RUNNING DDMP<br>
<br>
<br>
NO SYSJOB<br>
NO EXEC<br>

At this point, press ^C to grab the computer's attention. The monitor
responds with a mini-exec prompt. We use this mini-exec to load the exec
from the tape.  Please note that you only type G, the mini-exec fills in
the "ET FILE "... The error message at this point is expected, the tape
drive needs to space past the current file mark. We repeat the GET FILE
command.

<b>^C</b><br>
MX><b>G</b>ET FILE <b>MTA0:</b><br>
<br>
INTERRUPT AT 0<br>
MX><b>G</b>ET FILE <b>MTA0:</b><br>
<br>
This loaded the TOPS-20 EXEC. To start TOPS-20, enter an "S", the mini-exec
completes the START command.

MX><b>S</b>TART

 TOPS-20 Command processor 4(560)<br>
Enable capabilities.<br>
<b>@ENABLE</b>

At this point, we have an empty public structure file system on the RP06,
and a running TOP-20 EXEC. Up to this point, this followed the usual
procedure to install TOPS-20.

Create a file named SERIAL which contains the serial number of this KS10.
The serial number used by SIMH is hardwired to be 4097. This serial number is
embedded in the KS10 microcode that would be downloaded into the KS10 - if
this was a real KS10.  Since the KS10 FPGA microcode is in ROM, this
doesn't do anything.  

<b>$COPY TTY: SERIAL</b>
 TTY: => SERIAL..1<br>

<b>4097</b><br>
<b>^Z</b>

Copy the installer command script from MTA0:

$<b>COPY MTA0: INSTALL.CMD</b><br>
 MTA0: => INSTALL.CMD.1 [OK]<br>

Execute the installer command script.  Everything runs automatically.

$<b>TAKE INSTALL.CMD</b><br>
 <SUBSYS>MIC.EXE.1 SAVED<br>
 MTA0: => RESTORE.MIC.1 [OK]<br>
 END OF INSTALL.CMD.1<br>
$;<UETP.LIB>RESTORE.MIC.1,  7-JUN-79 14:43:12, EDIT BY EIBEN<br>
;USES THE ORIGINAL RED-TAPE 1 TO BUILD RED-PACK<br>
DAYTIME<br>
 MONDAY, NOVEMBER 23, 2015 21:28:52<br>
$TERMINAL NO PAGE<br>
$ENA<br>
$RU MTA0:<br>
DLUSER>STR PS:<br>
DLUSER>LOA MTA0:<br>
<br>
DONE.<br>
DLUSER>EXIT<br>
$RU MTA0:<br>
DUMPER>TAPE MTA0:<br>
DUMPER>REST <\*>\*.\*<br>
<br>
<br>
DUMPER TAPE # 1, RED405-ORIGINAL :<DIAGNOSTICS>, FRIDAY,  7-AUG-81 2139<br>
LOADING FILE(S) INTO PS:<DIAGNOSTICS><br>
<br>
END OF SAVESET<br>
DUMPER>REST <\*>\*.\*<br>
<br>
<br>
DUMPER TAPE # 1, RED405-ORIGINAL :<F-S>, FRIDAY,  7-AUG-81 2142<br>
LOADING FILE(S) INTO PS:<F-S><br>
<br>
END OF SAVESET<br>
DUMPER>REST <\*>\*.\*<br>
<br>
<br>
DUMPER TAPE # 1, RED405-ORIGINAL :<RED>, FRIDAY,  7-AUG-81 2142<br>
LOADING FILE(S) INTO PS:<RED><br>
<br>
END OF SAVESET<br>
DUMPER>REST <\*>\*.\*<br>
<br>
<br>
DUMPER TAPE # 1, RED405-ORIGINAL :<SUBSYS>, FRIDAY,  7-AUG-81 2143<br>
LOADING FILE(S) INTO PS:<SUBSYS><br>
<br>
END OF SAVESET<br>
DUMPER>REST <\*>\*.\*<br>
<br>
<br>
DUMPER TAPE # 1, RED405-ORIGINAL :<SYSTEM>, FRIDAY,  7-AUG-81 2148<br>
LOADING FILE(S) INTO PS:<SYSTEM><br>
<br>
END OF SAVESET<br>
DUMPER>REST <\*>\*.\*<br>
<br>
<br>
DUMPER TAPE # 1, RED405-ORIGINAL :<UETP.LIB>, FRIDAY,  7-AUG-81 2149<br>
LOADING FILE(S) INTO PS:<UETP.LIB><br>
<br>
END OF SAVESET<br>
DUMPER>REST <\*>\*.\*<br>
<br>
<br>
DUMPER TAPE # 1, RED405-ORIGINAL :<UETP.LIB>, FRIDAY,  7-AUG-81 2153<br>
LOADING FILE(S) INTO PS:<REL><br>
<br>
END OF SAVESET<br>
DUMPER>REST <\*>\*.\*<br>
<br>
<br>
DUMPER TAPE # 1, RED405-ORIGINAL :<UETP.MIC>, FRIDAY,  7-AUG-81 2153<br>
LOADING FILE(S) INTO PS:<UETP.MIC><br>
<br>
END OF SAVESET<br>
DUMPER>REST <\*>\*.\*<br>
<br>
<br>
DUMPER TAPE # 1, RED405-ORIGINAL :<UNSUPPORTED>, FRIDAY,  7-AUG-81 2153<br>
LOADING FILE(S) INTO PS:<UNSUPPORTED><br>
<br>
END OF SAVESET<br>
DUMPER>REW<br>
DUMPER>EXIT<br>
$TV<br>
<br>
\*;Y$$<br>
INPUT FILE: <OPERATOR>SERIAL<br>
6 CHARS<br>
\*BJ$1XZ$$<br>
\*<br>
;Y$$<br>
INPUT FILE: <UETP.LIB>PS-MICRO.MIC<br>
1315 CHARS<br>
\*SSERIAL $K$GZ$$<br>
\*<br>
;U$$<br>
OUTPUT FILE: <UETP.LIB>PS-MICRO.MIC<br>
\*;Y$$<br>
INPUT FILE: <UETP.LIB>RED-MICRO.MIC<br>
1362 CHARS<br>
\*SSERIAL $K$GZ$$<br>
\*<br>
;X$$<br>
OUTPUT FILE: <UETP.LIB>RED-MICRO.MIC<br>
<br>
$RU <SYSTEM>MAKDMP<br>
<br>
MAX SIZE OF MEMORY IN K (512): 512<br>
$DO PS-MICRO<br>
$;<UETP.LIB>PS-MICRO.MIC.1,  7-JUN-79 14:15:50, EDIT BY EIBEN<br>
;WRITES 8080-FILE AREA<br>
DAYTIME<br>
 MONDAY, NOVEMBER 23, 2015 21:29:30<br>
$TERMINAL NO PAGE<br>
$ENA<br>
$CONN <DIAGNOSTICS><br>
$RUN <DIAGNOSTICS>SMFILE.EXE<br>
<br>
DECSYSTEM 2020 DIAGNOSTICS FE-FILE PROGRAM<br>
VERSION 0.3, TOPS-20, KS10, CPU#=4097<br>
[FOR HELP TYPE "HELP"]<br>
SMFILE>;        WE WANT TO UPDATE THE BOOTSTRAP AREA ON PS:<br>
WRI SET PS:<ROOT-DIRECTORY>BOOTSTRAP.BIN<br>
SMFILE>;        WE WANT TO START CLEAN<br>
WRITE RESET<br>
SMFILE>;        WE HAVE TO READ M-CODE IN FIRST<br>
READ KS10.ULD<br>
SMFILE>;        WHAT VERSION OF M-CODE ARE WE HANDLING?<br>
EXA CRAM 137<br>
SHOULD BE:      000137/35770707000001170000377760454102<br>
<br>
C    J   #  ALU S/D  A/B RBM SPEC DISP SKIP T C SC FE FM MC DV MP C/LR M<br>
0 3577 000117 3 771 0005 437   00   70   70 0 0  0  0  0  0  0  0  4 0 0<br>
<br>
SMFILE>;        WE HAVE TO SPECIFY A DEC-CERTIFIED SERIAL-NUMBER<br>
SERIAL 4097<br>
SMFILE>WRITE CRAM<br>
SMFILE>;        AND THE BOOT FOR THE MONITOR<br>
WRITE BOOT <SYSTEM>SMBOOT.EXE<br>
SMFILE>;        AND OUR DIAGNOSTIC BOOT<br>
WRITE DIAGBT SMMON.EXE<br>
SMFILE>;        AND BOOT-CHECK 2<br>
WRITE BC2 SMBC2.EXE<br>
SMFILE>;        AT LAST WE HAVE TO UPDATE THE HOME-BLOCKS<br>
WRITE DONE<br>
<br>
[HOME BLOCKS SET]<br>
SMFILE>;        NOW WE WRITE OUT THE SAME M-CODE FOR LATER USE ON MAGTAPE<br>
OUTPUT CRAM PS:<SYSTEM>KS10.RAM<br>
SMFILE>;        WE WANT A NEW M-CODE FOR DIAGNOSTICS<br>
OUTPUT CRAM PS:<DIAGNOSTICS>SMTAPE.RAM<br>
SMFILE>;        WE ALSO NEED THE MONITOR-MAGTAPE BOOT<br>
OUTPUT MTBOOT <SYSTEM>SMMTBT.EXE PS:<SYSTEM>MTBOOT.RDI<br>
SMFILE>;LETS CHECK A LITTLE BIT , WHAT WE HAVE DONE<br>
WRI SET PS:<ROOT-DIRECTORY>BOOTSTRAP.BIN<br>
SMFILE>;        WHAT DISK WERE WE USING?<br>
INF DISK<br>
<br>
USING PS        RP06<br>
<br>
SMFILE>;        DID WE APPROACH BOUNDARIES?<br>
INF FREE<br>
<br>
FRONT-END FREE PAGES = 28<br>
<br>
SMFILE>;        WHERE ARE WE LOCATED?<br>
INF FEFILE<br>
<br>
DISK ADDRESS IN HOME BLOCK = 100000 000574<br>
LENGTH IN HOME BLOCK =       000000 000620<br>
8080 POINTER IN HOME BLOCK = 000100 000000<br>
<br>
SMFILE>;        DID WE GO INTO "FUTURE" STUFF?<br>
INF IND<br>
<br>
THE FOLLOWING FRONT-END INDIRECT FILES EXIST:<br>
<br>
FRONT-END FREE PAGES = 28<br>
<br>
SMFILE>;        ..AND FINALLY GO BACK TO MONITOR-MODE<br>
EXIT<br>
$DISABLE<br>
@DAYTIME<br>
 MONDAY, NOVEMBER 23, 2015 21:29:53<br>
@TERMINAL PAGE<br>
@UNL MTA0:<br>
@CONN<br>
@DAYTIME<br>
 MONDAY, NOVEMBER 23, 2015 21:29:57<br>
@TERMINAL PAGE<br>
@<br>
[MICEMF - END OF MIC FILE: RESTORE.MIC.1 ]<br>
@KMIC<br>
@<br>
Simulation stopped, PC: 000003 (SOJG 2,3)<br>

At this point, the REDPACK has been created and SIMH has halted. Exit SIMH.

sim> <b>QUIT</b><br>
Goodbye

