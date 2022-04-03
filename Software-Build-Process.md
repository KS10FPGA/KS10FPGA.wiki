# Console Software Build Process

The KS10 Console Processor application is a multi-threaded Linux application
that controls and interacts with the the KS10 processor.

## Building the Software

The console software can be built three different ways: Cygwin host, Windows
Subsystem for Linux (WSL) host, an native (on target).

Cross-compiling the software is definitely the fastest option.

These three build processes are illustrated below.

Yes I know that I run the DE10-Nano target as root. Yes I'm aware that there
are good reasons not to do that.

### Cygwin Software Build

The Cygwin build uses an ARM cross-compiler to buld the target software and then
transfers the binary executable to the DE10-Nano target using Secure Copy (scp).

The installation procedure for the ARM cross-compiler is detailed in the
<a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Hardware#host-software">Host Software</a>
section of this wiki.

Note: The executable is statically linked so that the libraries on the DE10-Nano
don't have to match the libraries on the host system.

<pre>
$ make
arm-none-linux-gnueabihf-g++ -static -Os -W -Wall -pthread -pipe -Wformat=0 commands.cpp config.cpp cursor.cpp dasm.cpp dz11.cpp dup11.cpp hist.cpp cmdline.cpp ks10.cpp lp20.cpp mt.cpp rp.cpp rh11.cpp tape.cpp main.cpp -o console
make xfer
make[1]: Entering directory '/cygdrive/f/pdpx/pdp10/ks10/code'
scp -B console root@ks10:/home/root/
console                                                                                                                 100% 4134KB   2.3MB/s   00:01
make[1]: Leaving directory '/cygdrive/f/pdpx/pdp10/ks10/code'
</pre>

### Windows Subsystem for Linux (WSL) Software Build

The WSL build uses an ARM cross-compiler to buld the target software and then
transfers the binary executable to the DE10-Nano target using Secure Copy (scp).

The installation procedure for the ARM cross-compiler is detailed in the
<a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Hardware#host-software">Host Software</a>
section of this wiki.

Note: The executable is statically linked so that the libraries on the DE10-Nano don't have to match the libraries on the host system.

<pre>
$ make
arm-linux-gnueabihf-g++ -static -Os -W -Wall -pthread -pipe -Wformat=0 commands.cpp config.cpp cursor.cpp dasm.cpp dz11.cpp dup11.cpp hist.cpp cmdline.cpp ks10.cpp lp20.cpp mt.cpp rp.cpp rh11.cpp tape.cpp main.cpp -o console
make xfer
make[1]: Entering directory '/mnt/f/pdpx/pdp10/ks10/code'
scp -B console root@ks10:/home/root/
console                                                                                                                         100% 1102KB   5.0MB/s   00:00
make[1]: Leaving directory '/mnt/f/pdpx/pdp10/ks10/code'
</pre>

### On Target Software Build

The source files may be copied to the DE10-Nano target and compiled natively as follows:

<pre>
$make
g++  -O2 -W -Wall -pthread -pipe -Wformat=0 commands.cpp config.cpp cursor.cpp dasm.cpp dz11.cpp dup11.cpp hist.cpp cmdline.cpp ks10.cpp lp20.cpp mt.cpp rp.cpp rh11.cpp tape.cpp main.cpp -o console
make xfer
make[1]: Entering directory '/home/root'
make[1]: Nothing to be done for 'xfer'.
make[1]: Leaving directory '/home/root'
</pre>

## Software \"Things to do\"

There are plenty of design changes that should be made to the software.

### Multiple Magtape Transports

The TM03 Tape formatter can host 8 slave Tape Transports.  SIMH supports
all 8 Tape Transports. In the KS10 FPGA, only one Tape Transport is
implemented for no particularly good reason. This is mostly a Linux
Console Processor Software limitation although some minor FPGA changes
are necessary.

### Console Processor Interrupts

There are several places where the KS10 Console application interacts with the
KS10 processor. In the orignal DEC KS10, this interface used interrupts so that
the KS10 could make requests of the Intel 8080 Console Processor.

The KS10 Console Processor Linux application should also use interrupts to
perform these same functions but does not. Instead, for now (because I'm lazy),
the Linux application creates a number of threads which busy-poll status
registers in the KS10.

Specifically, the following interupts should exist but do not:
<ul>
   <li>Halt Status. The console needs to know if the KS10 is running or is
       halted.  The KS10 FPGA firmware provides a interrupt bit which is
       asserted when the KS10 processor transistions from <b>RUN</b> to
       <b>HALT</b> or when the KS10 processor transistions from <b>HALT</b> to
       <b>RUN</b>. This should be routed to a interrupt. The thread-based
       polling works most of the time but sometimes misses transitions.
   </li>
   <li>Console Character available. The KS10 processor provides character
       IO to the Console (CTY) via the
       <a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Console-Interface#console-communications-area">Console Communications Area</a>.
       This is shared memory area that both the KS10 processor and the Console
       Processor use to communcate. Most data on this interface is not
       particularly interactive with the exeption of the
       <a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Console-Interface#cty-output-word">CTY Output Word</a>
       which is how the KS10 processor can output a character to the CTY.
       The communcations protocol described in the link above describes
       how this inteface works in the DEC KS10 and how it should be
       implemented in the KS10 FPGA.
   </li>
   <li>Magtape File Server Request.  This is a interface that is not present
       on the original KS10. SIMH uses tape files to store the contents of
       Magtapes in a portable manner.  The KS10 FPGA adopts this SIMH tape
       file conventions so that it can read an write SIMH tape files. To
       accomplish this, the Tape Controller in the FPGA interacts with a
       Linux thread that can read tape file data from the Linux filesystem,
       format it into 36-bit data like the TM03, and make the data available
       to the FPGA-based Tape Controller.  It also works in the opposite
       direction for writing Magtape tape files. The data transfer really
       should be implemented using an interrupt.
   </li>
</ul>

There is an example of how to implement a single interrupt at
<a href="https://github.com/intel-iot-devkit/terasic-de10-nano-kit/blob/master/code-samples/gpio-leds/poll_KEY0_pb_state.c">
https://github.com/intel-iot-devkit/terasic-de10-nano-kit/blob/master/code-samples/gpio-leds/poll_KEY0_pb_state.c</a>
The example works as described; however, I was unable to modify the design
such that the interrupt would re-trigger -- the program seems to need to
exit and be restarted after every button push.

If this application was made to work such that each time KEY0 was pressed
the interrupt would re-trigger, it would be fairly simple FPGA change to
wire the KS10 interrupt to the KEY0 signal. It would also be fairly
simple to provide an interrupt status register such that a single
interrupt could be de-multiplexed and used for all of the applications
described above.
