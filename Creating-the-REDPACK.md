
The Reliability Exerciser and Diagnostic Pack (RED PACK) is a very useful
diagnostic tool that DEC provided to its Field Service Engineers to help
maintain and repair the KS10.

The procedure for creating the RED PACK is described in the RED PACK help
file which is available from:
[http://pdp-10.trailing-edge.com/red405a2/11/red/red20.hlp](http://pdp-10.trailing-edge.com/red405a2/11/red/red20.hlp)

Some work-arounds for the SIMH simulator was provided by Peter Hettkamp
as a response to my query on the alt.sys.pdp10 newsgroup. Thanks Peter.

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
set rpa0 rp06
att rpa0 red405a2.rp06
set tua0 format=e11
set tua0 locked
att tua0 ./red405a2.tap
</b></pre>

In the transcript below, responses that must by provided by the users are shown
in <b><u>bold and are underscored</u></b>.

Start SIMH as follows:

<pre>
$ <b><u>./pdp10 red405a2.cmd</u></b>
</pre>
 
PDP-10 simulator V4.0-0 Beta        git commit id: 8204a203<br>
sim> <b><u>boot tua0</u></b><br>

The RED405A2 tape is a KS10 boot tape. The first file on a bootable tape is the
microcode for the KS10 console processor. SIMH does not understand the microcode file.
Interrupt SIMH by typing ^E.  Then boot again from tua0. This time, the tape is
positioned at the second file on the tape, which is MTBOOT:

<b><u>^E</u></b><br>
Simulation stopped, PC: 775451<br>
sim> <b><u>boot tua0</u></b><br>
<br>
MTBOOT ><b><u>/L</l></b>

The /G143 is used to load the initial monitor.  Note: the parameters are
set per the instructions in “red20.hlp” file that was downloaded.

MTBOOT ><b><u>/G143</u></b>
<br>
[FOR ADDITIONAL INFORMATION TYPE "?" TO ANY OF THE FOLLOWING QUESTIONS.]<br>
<br>
DO YOU WANT TO REPLACE THE FILE SYSTEM ON THE PUBLIC STRUCTURE? <b><u>Y</u></b><br>
<br>
DO YOU WANT TO DEFINE THE PUBLIC STRUCTURE? <b><u>Y</u></b><br>
<br>
HOW MANY PACKS ARE IN THIS STRUCTURE: <b><u>1</u></b><br>
<br>
ON WHICH "CHANNEL,UNIT" IS LOGICAL PACK # 0 MOUNTED: <b><u>?</u></b><br>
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
ON WHICH "CHANNEL,UNIT" IS LOGICAL PACK # 0 MOUNTED: <b><u>0,0</u></b><br>
<br>
DO YOU WANT THE DEFAULT SWAPPING SPACE? <b><u>N</u></b><br>
<br>
HOW MANY PAGES FOR SWAPPING? <b><u>5000</b><br>
<br>
DO YOU WANT THE DEFAULT SIZE FRONT END FILE SYSTEM? <b><u>N</u></b><br>
<br>
HOW MANY PAGES FOR THE FRONT END FILE SYSTEM? <b><u>0</u></b><br>
<br>
DO YOU WANT THE DEFAULT SIZE BOOTSTRAP AREA? <b><u>N</u></b><br>
<br>
HOW MANY PAGES FOR THE BOOTSTRAP FILE? <b><u>100</u></b><br>
<br>
[STRUCTURE "PS" SUCCESSFULLY DEFINED]<br>
<br>
[PS MOUNTED]<br>
?PS UNIT 0 HAS NO BAT BLOCKS.<br>
DO YOU WANT TO WRITE A SET OF PROTOTYPE BAT BLOCKS? <b><u>Y</u></b><br>
<br>
%%NO SETSPD<br>
<br>
System restarting, wait...<br>
ENTER CURRENT DATE AND TIME: <b><u>23-NOV-2015 21:24</u></b><br>
<br>
YOU HAVE ENTERED MONDAY, 23-NOVEMBER-2015 9:24PM,<br>
 IS THIS CORRECT (Y,N) <b><u>Y</u></b><br>
WHY RELOAD? <b><u>RED 405 BUILD</u></b>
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

<b><u>^C</u></b><br>
MX><b><u>G</u></b>ET FILE <b><u>MTA0:</u></b><br>
<br>
INTERRUPT AT 0<br>
MX><b><u>G</u></b>ET FILE <b><u>MTA0:</u></b><br>
<br>
This loaded the TOPS-20 EXEC. To start TOPS-20, enter an "S", the mini-exec
completes the START command.

MX><b><u>S</u></b>TART

 TOPS-20 Command processor 4(560)<br>
<br>
Enable capabilities.<br>
<br>
<b><u>@ENABLE</u></b>

At this point, we have an empty public structure file system on the RP06,
and a running TOP-20 EXEC. Up to this point, this followed the usual
procedure to install TOPS-20.

Create a file named SERIAL which contains the serial number of this KS10.
The script below edits the microcode to embed the serial number from this
file into the microcode. At boot time on a real KS10, the console process
would load the microcode into the KS10 microcode CRAM.

The serial number used by SIMH is hardwired to be 4097. We'll just set
the serial number to 4097 in the procedure below.

Since the KS10 FPGA microcode is stored in ROM and is created when the
FPGA is synthesized, this doesn't do anything for the KS10 FPGA either.

<b><u>$COPY TTY: SERIAL</u></b><br>
 TTY: => SERIAL..1<br>

<b><u>4097</u></b><br>
<b><u>^Z</u></b>

Copy the installer command script from MTA0:

$<b><u>COPY MTA0: INSTALL.CMD</b></u><br>
 MTA0: => INSTALL.CMD.1 [OK]<br>

Execute the installer command script.  Everything runs automatically.
You'll see a $ prompt.  Don't type at the $ prompt. The script is running
in the background.  Please be patient.  This will take about 10 minutes.

$<b><u>TAKE INSTALL.CMD</u></b><br>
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

At this point, the RED PACK RP06 disk has been created. Type ^E to get back to SIMH.

<b><u>^E</u></b><br>
Simulation stopped, PC: 000003 (SOJG 2,3)<br>

Ask TOPS-20 to shut down.

sim> <b><u>set cty stop</b><br>
sim> <b><u>c</b><br>
\*\*HALTED\*\*

HALT instruction, PC: 010612 (JSR 0,5210)

Exit SIMH.

sim> <b><u>quit</u></b><br>
Goodbye

