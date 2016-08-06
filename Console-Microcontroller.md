Unlike modern computers, the KS10 processor can’t actually bootstrap itself from reset without support from the console microcontroller.   Early PDP10 computers required the operator to key in the bootstrap program from the front panel interface using switches and lights.  The DEC KS10 simplified the boot processes when it employed an Intel 8080 microprocessor and a board full of support circuitry to perform this function.

The KS10 Console provides boot and debug functionality to the KS10 Processor.  Because of the extensive changes that are required for the KS10 FPGA implementation, the KS10 FPGA Console is significantly different than the original DEC KS10 Console and uses a more modern microcontroller.

The console microcontroller loads the firmware into the FPGA, loads the KS10 executable into memory, and starts the KS10 processor. Once the KS10 FPGA is operating, the console provides the Console TTY (CTY) interface. The KS10 executable can be either one of the diagnostic programs or the monitor program.

Whereas the DEC KS10 could boot from 9 track magtapes or RPxx disks attached to the Massbus, the KS10 FGPA can boot from a FAT32 formatted SD Card connected to the Console, or from an SD Card emulating an RPxx disk attached to the KS10 FPGA.   Both SD Card interfaces support the Secure Digital Card High Capacity (SDHC) devices.  Software and firmware to support the other SD Card formats is untested and should be considered experimental.

## Status

The console hardware is fully implemented, robust, and stable.  The console software is still basic but is stable and useful.

The diagnostic status of the KS10 Console is summarized below:

<pre>
                           DIAGNOSTIC                            SIM   TARGET
---------------------------------------------------------------- ----   ----
DSLTA   DECSYSTEM 2020 TELETYPE TEST . . . . . . . . . . . . . . Pass   Pass
</pre>