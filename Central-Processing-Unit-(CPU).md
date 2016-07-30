<p align="center">
<img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/CPU.png"/>
</p>


## Status

The CPU design is very stable with the exception of the Pager.

The diagnostic status of the KS10 CPU is summarized below:

<pre>
DSKAAA0 DECSYSTEM 2020 BASIC INSTRUCTION DIAGNOSTIC ( 1) . . . . <span style="color: #00b050">Pass</span>   <span style="color: #00b050">Pass</span>
DSKABA0 DECSYSTEM 2020 BASIC INSTRUCTION DIAGNOSTIC ( 2) . . . . <span style="color: #00b050">Pass</span>   <span style="color: #00b050">Pass</span>
DSKACA0 DECSYSTEM 2020 BASIC INSTRUCTION DIAGNOSTIC ( 3) . . . . <span style="color: #00b050">Pass</span>   <span style="color: #00b050">Pass</span>
DSKADA0 DECSYSTEM 2020 BASIC INSTRUCTION DIAGNOSTIC ( 4) . . . . <span style="color: #00b050">Pass</span>   <span style="color: #00b050">Pass</span>
DSKAEA0 DECSYSTEM 2020 BASIC INSTRUCTION DIAGNOSTIC ( 5) . . . . <span style="color: #00b050">Pass</span>   <span style="color: #00b050">Pass</span>
DSKAFA0 DECSYSTEM 2020 BASIC INSTRUCTION DIAGNOSTIC ( 6) . . . . <span style="color: #00b050">Pass</span>   <span style="color: #00b050">Pass</span>
DSKAGA0 DECSYSTEM 2020 BASIC INSTRUCTION DIAGNOSTIC ( 7) . . . . <span style="color: #00b050">Pass</span>   <span style="color: #00b050">Pass</span>
DSKAHA0 DECSYSTEM 2020 BASIC INSTRUCTION DIAGNOSTIC ( 8) . . . . <span style="color: #00b050">Pass</span>   <span style="color: #00b050">Pass</span>
DSKAIA0 DECSYSTEM 2020 BASIC INSTRUCTION DIAGNOSTIC ( 9) . . . . <span style="color: #00b050">Pass</span>   <span style="color: #00b050">Pass</span>
DSKAJA0 DECSYSTEM 2020 BASIC INSTRUCTION DIAGNOSTIC (10) . . . . <span style="color: #00b050">Pass</span>   <span style="color: #00b050">Pass</span>
DSKAKA0 DECSYSTEM 2020 BASIC INSTRUCTION DIAGNOSTIC (11) . . . . <span style="color: #00b050">Pass</span>   <span style="color: #00b050">Pass</span>
DSKALA0 DECSYSTEM 2020 BASIC INSTRUCTION DIAGNOSTIC (12) . . . . <span style="color: #00b050">Pass</span>   <span style="color: #00b050">Pass</span>
DSKAMA0 DECSYSTEM 2020 BASIC INSTRUCTION DIAGNOSTIC (13) . . . . <span style="color: #00b050">Pass</span>   <span style="color: #00b050">Pass</span>
DSKBAA0 DECSYSTEM 2020 BASIC INSTRUCTION RELIABILITY DIAGNOSTIC  <span style="color: #ff0000">Fail</span>   <span style="color: #00b050">Pass</span>
DSKCAA0 DECSYSTEM 2020 ADVANCED INSTRUCTION DIAGNOSTIC (1) . . . <span style="color: #00b050">Pass</span>   <span style="color: #00b050">Pass</span>
DSKCBA0 DECSYSTEM 2020 ADVANCED INSTRUCTION DIAGNOSTIC (2) . . . <span style="color: #00b050">Pass</span>   <span style="color: #00b050">Pass</span>
DSKCCA0 DECSYSTEM 2020 ADVANCED INSTRUCTION DIAGNOSTIC (3) . . . <span style="color: #00b050">Pass</span>   <span style="color: #00b050">Pass</span>
DSKCDA0 DECSYSTEM 2020 ADVANCED INSTRUCTION DIAGNOSTIC (4) . . . <span style="color: #00b050">Pass</span>   <span style="color: #00b050">Pass</span>
DSKCEA0 DECSYSTEM 2020 ADVANCED INSTRUCTION DIAGNOSTIC (5) . . . <span style="color: #00b050">Pass</span>   <span style="color: #00b050">Pass</span>
DSKCFC0 DECSYSTEM 2020 ADVANCED INSTRUCTION DIAGNOSTIC (6) . . . <span style="color: #00b050">Pass</span>   <span style="color: #00b050">Pass</span>
DSKCGB0 DECSYSTEM 2020 ADVANCED INSTRUCTION DIAGNOSTIC (7) . . . <span style="color: #ff0000">Fail</span>   <span style="color: #ff0000">Fail</span>
DSKDAB0 DECSYSTEM 2020 CPU AND MEMORY RELIABILITY DIAGNOSTIC . . <span style="color: #ff0000">Fail</span>   <span style="color: #ff0000">Fail</span>
DSKEAA0 DECSYSTEM 2020 PAGING HARDWARE DIAGNOSTIC  . . . . . . . <span style="color: #00b050">Pass</span>   <span style="color: #ff0000">Fail</span>
DSKEBA0 KS10 - CACHE DIAGNOSTIC  . . . . . . . . . . . . . . . . <span style="color: #ff0000">Fail</span>   <span style="color: #ff0000">Fail</span>
DSKECB0 KS10 - KL-PAGING DIAGNOSTIC  . . . . . . . . . . . . . . <span style="color: #ff0000">Fail</span>   <span style="color: #ff0000">Fail</span>
DSKFAA0 DECSYSTEM 2020 INSTRUCTION TIMING DIAGNOSTIC . . . . . . <span style="color: #ff0000">Fail</span>   <span style="color: #00b050">Pass</span>
</pre>

\* Passes relevant tests with paging disabled.