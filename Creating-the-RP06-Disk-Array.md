# Creating the RP06 Disk Array

The KS10 FPGA currently supports an array of eight RP06 disk drives that uses a
single SD Card as storage media for all eight disk drives. As such, the SD Card
that is used by the RP06 Disk Array must be partitioned for the eight disk
drives and each partition must be formatted with a PDP-10 filesystem.

In order to keep things simple, the Massbus Disk Controller uses the same
'bits-on-disk' format as SIMH. This allows SIMH to be used to create disk
images. Unlike SIMH, the PDP-10 filesystem is NOT a file inside a
FAT32/NTFS/HPFS or some other recognizable filesystem; the PDP-10 filesystem
is just raw data that is binary transferred to the SD Card.

Your host computer will see the PDP-10 formatted SD Card as an unformatted
SD Card and may even offer to format it for you. Don't do that.

Because there are many generations of somewhat compatible SD Cards, each
with somewhat different characteristics, the Massbus Disk Controller firmware
only supports 8 GB to 32 GB SDHC cards.  In general, SDSC-type cards are too
small to support the disk array and 64 GB (and larger) SDXC-type cards have
a different electrical interface.

Although the system seems work with many difference different brands of SD
Cards, I generally do all my testing with SanDisk brand cards.

## Background

By default, the Massbus Disk Controller is configured to support eight RP06
Massbus disk drives. The RP06 Massbus Disk Drive is the largest disk that
is generally supported by all available versions of DEC TOPS-10 and TOPS-20.

Although the Massbus Disk Controller could in theory be configured for other DEC
disk drives, I've only tested it using the RP06 configuration.

The description of the Massbus Disk Controller is available from
<a href="https://github.com/KS10FPGA/KS10FPGA/wiki/RPxx-Disk-Simulator">
https://github.com/KS10FPGA/KS10FPGA/wiki/RPxx-Disk-Simulator</a>.

## Disk Partitioning

At this point it is necessary to explain the SDHC Card partitioning - which is
very simple. The SD Card stores data in sectors that are addressed using a
Linear Sector Address. Each RP06 disk drive is allocated a 1 GB address space
and storage on the SDHC Card. The first RP06 disk, <code>UNIT 0</code>, occupies
the first 1 GB of storage. The second RP06 disk, <code>UNIT 1</code>, occupies
the second 1 GB or storage, etc. The fixed-sized 1 GB partitions makes the disk
addressing simple and allows this partitioning scheme to work with the largest
Massbus disk drives like the RP07.

In this case, efficiency is complicated and storage is cheap.

## Disk Formatting

The github repository has 3 compressed (.gz) RP06 disk images that reside in the
<code>fpga/testbench</code> directory.  When unzipped, these images are used by
the SD Card Simulator when simulating the KS10 FPGA and are also used as the
source for the disk images on the target SD Card.  These compressed disk images
are: <code>dskb.rp06.gz</code>, <code>dskc.rp06.gz</code>, and
<code>red405a2.rp06.gz</code>.

I think I got the TOPS-10 V7.4 DSKB image and the DSKC image from:
<a href="http://www.steubentech.com/~talon/pdp10/">http://www.steubentech.com/~talon/pdp10/</a>

The TOPS-20 RED405A2 image is a RED Pack image that I created as using the
procedure described in the WIKI section entitled
"<a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Creating-the-REDPACK">Creating the REDPACK</a>".

Until the pager issues are resolved, I just use the REDPACK image.

The formatting procedure simply copies these disk images to the correct
locations on the SD Card.

## Cygwin Programming Procedure

To program the RP06 Disk Array, you will need an SD Card Reader/Writer for your
host computer. I use a very inexpensive
<a href="https://www.sabrent.com/product/CR-BMC3/4-slot-usb-3-0-super-speed-memory-card-reader/#description">
Sabrent CR-BMC3</a> Reader/Writer - but surely every Reader/Writer will work.

Please read the following section very carefully.

Selecting the correct device for the SD Card is a little tricky under Cygwin.

### Step 1: Select the disk device

Open a cygwin shell with administrator privledges.

<b>The escalated privledges should be a warning that 'really bad things will
happen' if you are careless following this procedure.</b>

First, we need to determine the device to which the PDP-10 data will be written.

<b>If you select the wrong device, this procedure will corrupt the destination
disk drive and perhaps make your host computer unusable. You will certainly lose
all of the data on that device. Be very careful.</b>

To lessen the probability of doing something stupid that I will regret, I've
created some rules in the <code>Makefile</code> that formalizes and semi-automates
this process.

Lastly, be aware that disk devices are not static. They move around especially
if you plug the SD Card Reader into a different USB Port. Use this procedure
every time you program the SD Card.

To start, navigate to the <code>fpga/testbench</code> directory as follows:

<pre>
$ cd &lt;directory&gt;/fpga/testbench
</pre>

Install the SD Card in a USB-based SD Card reader and type the <code>make check</code> command.
My host computer responds as follows.  Yours will be different.

<pre>
<b>$ make check</b>
cat /proc/partitions
major minor  #blocks  name   win-mounts

    8     0 1953514584 sda
    8     1    460800 sda1
    8     2    204800 sda2
    8     3 1952248745 sda3   C:\
    8     4    599040 sda4
    8    16 1953514584 sdb
    8    17 1953511424 sdb1   F:\
    8    32  30870528 sdc
    8    33  30870480 sdc1   S:\
    8    48         0 sdd
    8    64         0 sde
    8    80  15558144 sdf
    8    81  15558144 sdf1   M:\
    8    96         0 sdg
    8   112         0 sdh
    8   128     10240 sdi
    8   129      9216 sdi1   E:\

Device is currently /dev/sde
</pre>

Because an 16 GB SD Card was inserted into the reader, it is <em>plausible</em>
that <code>/dev/sdf</code> is the device of interest by examining the size of
the storage associated with the device.

The last line also indicates that the <code>Makefile</code> is configured to
program the <code>/dev/sde</code>disk device - which is probably the wrong
device.

I don't know about you - but I'm not willing to destroy one of my computer's
filesystems by accidently writing a PDP-10 filesystem over the top of it.

We need to change the makefile to use the correct device and we need to verify
the assumption that <code>/dev/sdf</code> is the correct device to use.

Edit the makefile and change the line:

<pre>
DEV   := sde
</pre>

to

<pre>
DEV   := sdf
</pre>

Editing the makefile will configure the makefile such that the device to be
programmed is now <code>/dev/sdf</code>.

Next, unplug the SD Card from the reader and re-issue the same command:

<pre>
<b>$ make check</b>
cat /proc/partitions
major minor  #blocks  name   win-mounts

    8     0 1953514584 sda
    8     1    460800 sda1
    8     2    204800 sda2
    8     3 1952248745 sda3   C:\
    8     4    599040 sda4
    8    16 1953514584 sdb
    8    17 1953511424 sdb1   F:\
    8    32  30870528 sdc
    8    33  30870480 sdc1   S:\
    8    48         0 sdd
    8    64         0 sde
    8    80         0 sdf
    8    96         0 sdg
    8   112         0 sdh
    8   128     10240 sdi
    8   129      9216 sdi1   E:\

Device is currently /dev/sdf
</pre>

Note that size of <code>/dev/sdf</code> is now zero. That makes me more
confident that <code>/dev/sdf</code> is the correct device to write the
PDP-10 filesystem image to.

Verify that the last line of the output of this command,
<code>Device is currently /dev/sdf</code> in this example, is correct for your
installation.

Remove and replace your SD Card as often as necessary to convince yourself
beyond doubt that you've identified the proper disk device.

### Step 2: Programming the selected disk device

If you are not completely certain that you've selected the correct disk device -
<b>Stop Now!</b>

Reinstall the SD Card into the reader.

For now, the <code>Makefile</code> rule will only program UNIT0, UNIT1, and UNIT2.
UNIT3 through UNIT7 are not programmed.

Type the following command. Read all the warnings. If you are OK with proceeding,
type <b>YES</b> at the prompt.

This procedure takes about 35 minutes on my host computer.

<pre>
<b>$ make rp06_disk</b>

The disk /dev/sdf is partitioned as follows:
    8    80  15558144 sdf
    8    81  15558144 sdf1   M:\

This script will destroy all of the data on /dev/sdf
This script will destroy all of the data on /dev/sdf
This script will destroy all of the data on /dev/sdf

You've been warned.  If you don't know what you're doing.   Stop now!

Are you sure you want to do that? [YES/NO] <b>YES</b>
This will take a while.  Please be patient.

Programming UNIT0:
314793472 bytes (315 MB, 300 MiB) copied, 767 s, 410 kB/s
615600+0 records in
615600+0 records out
315187200 bytes (315 MB, 301 MiB) copied, 767.872 s, 410 kB/s

Programming UNIT1:
314801152 bytes (315 MB, 300 MiB) copied, 774 s, 407 kB/s
615600+0 records in
615600+0 records out
315187200 bytes (315 MB, 301 MiB) copied, 774.876 s, 407 kB/s

Programming UNIT2:
218776576 bytes (219 MB, 209 MiB) copied, 541 s, 404 kB/s
427624+0 records in
427624+0 records out
218943488 bytes (219 MB, 209 MiB) copied, 541.389 s, 404 kB/s
</pre>

Install this SD Card into the KS10 IO Board's SD Card slot.

## WSL Programming Procedure

## Linux Programming Procedure
