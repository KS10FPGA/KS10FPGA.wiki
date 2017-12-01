The LP20 Line Printer System is a Unibus-based hard-copy line printer system.  In this implementation, the LP20 interfaces the KS10 FPGA IO Bus to a simulated LP26 Line Printer.  This design is fully register compatible with the DEC LP20 and passes all relevant diagnostics.  The interface to an external printer is via a simple full-duplex RS232 connection.  Handshaking uses the XON/XOFF protocol.

A summary of LP20 registers is shown below.
