The DEC KS10 system architecture supported up to three IO Bridges that interfaced the KS10 backplane to standard Unibus Devices.  These Unibus Adapters are commonly referred to as UBA1, UBA3, and UBA4; although the KS10 Technical Manual only documents the possibility of UBA1 and UBA3.

Apparently there is a limitation in the KS10 backplane wiring that prevents the use of UBA2, but UBA4 works in "non-standard" systems.  TOPS-10 looks for devices on all four but never finds UBA2 installed. TOPS-20 looks at UBA1, UBA3, and UBA4.  The DECSYSTEM 2020 UNIBUS ADAPTER EXERCISER (DSUBA) will test UBA1, UBA3, and UBA4.    

The KS10 FPGA implements register-compatible IO Bridges but does not attempt to implement the Unibus hardware or protocol inside the FPGA.  The KS10 FPGA IO Bus implementation provides a 36-bit control/address bus and a 36-bit data bus whereas Unibus provides a 16-bit address bus and an 18-bit data bus.

For now, only UBA1 and UBA3 are implemented in the FPGA.
