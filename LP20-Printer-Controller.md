The LP20 Line Printer System is a Unibus-based hard-copy line printer system.  In this implementation, the LP20 interfaces the KS10 FPGA IO Bus to a simulated LP26 Line Printer.  This design is fully register compatible with the DEC LP20 and passes all relevant diagnostics.  The interface to an external printer is via a simple full-duplex RS232 connection.  Handshaking uses the XON/XOFF protocol.

A summary of LP20 registers is shown below.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/lp20/reg_summary.png"></p>
<p align="center">LP20 Register Summary</p>

# LP20 Registers

This section provides programming and implementation details of the LP20 registers.

## Control/Status A Register (CSRA)

The Control/Status A Register provide general printer control and status and is both byte and word addressable.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/lp20/csra_reg_def.png"></p>
<p align="center">Control/Status A Register (CSRA)</p>

<div>
<div align="center">
<table style="margin-left: 36.9pt; border-collapse: collapse; border: none; width: 728.094px;" border="1" cellspacing="0" cellpadding="0">
<thead>
<tr style="page-break-inside: avoid;">
<td style="width: 649.094px; border: 1pt solid windowtext; background: #c6d9f1; padding: 0in 5.4pt; text-align: center;" colspan="5" valign="top" align="center">
<p style="page-break-after: avoid;"><strong>Control/Status A Register (CSRA) &ndash; IO Address 775400</strong></p>
</td>
</tr>
<tr style="page-break-inside: avoid;">
<td style="width: 51px; border-right: 1pt solid windowtext; border-bottom: 1pt solid windowtext; border-left: 1pt solid windowtext; border-image: initial; border-top: none; background: #c6d9f1; padding: 0in 5.4pt; text-align: center;" valign="top">
<p style="page-break-after: avoid; margin: 3.0pt 0in 3.0pt 0in;" align="center"><strong>Bit(s)</strong></p>
</td>
<td style="width: 79px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; background: #c6d9f1; padding: 0in 5.4pt; text-align: center;" valign="top">
<p style="page-break-after: avoid; margin: 3.0pt 0in 3.0pt 0in;" align="center"><strong>Mnemonic</strong></p>
</td>
<td style="width: 41px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; background: #c6d9f1; padding: 0in 5.4pt; text-align: center;" valign="top">
<p style="page-break-after: avoid; margin: 3.0pt 0in 3.0pt 0in;" align="center"><strong>R/W</strong></p>
</td>
<td style="width: 478.094px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; background: #c6d9f1; padding: 0in 5.4pt; text-align: center;" colspan="2" valign="top">
<p style="page-break-after: avoid; margin: 3.0pt 0in 3.0pt 0in;" align="center"><strong>Description</strong></p>
</td>
</tr>
</thead>
<tbody>
<tr style="page-break-inside: avoid;">
<td style="width: 51px; border-right: 1pt solid windowtext; border-bottom: 1pt solid windowtext; border-left: 1pt solid windowtext; border-image: initial; border-top: none; padding: 0in 5.4pt;">
<p style="text-align: center; margin: 3.0pt 0in 3.0pt 0in;" align="center">15</p>
</td>
<td style="width: 79px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 0in 5.4pt;">
<p style="text-align: center; margin: 3.0pt 0in 3.0pt 0in;" align="center">ERR</p>
</td>
<td style="width: 41px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 0in 5.4pt;">
<p style="text-align: center; margin: 3.0pt 0in 3.0pt 0in;" align="center">R</p>
</td>
<td style="width: 478.094px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 0in 5.4pt;" colspan="2" valign="top">
<p style="margin: 3.0pt 0in 3.0pt 0in;">Composite Error</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt 0in;" align="left">This bit is set when any of the following transition to active</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">1.&nbsp;&nbsp;&nbsp;&nbsp; Memory Parity Error (CSRB[MPE]), or</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">2.&nbsp;&nbsp;&nbsp;&nbsp; RAM Parity Error (CSRB[RPE]), or</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">3.&nbsp;&nbsp;&nbsp;&nbsp; Line Printer Parity Error (CSRB[LPE]), or</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">4.&nbsp;&nbsp;&nbsp;&nbsp; Unibus Time-out Error (CSRB[MTE]), or</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">5.&nbsp;&nbsp;&nbsp;&nbsp; Demand time-out Error (CSRB[DTE]), or</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">6.&nbsp;&nbsp;&nbsp;&nbsp; Printer Offline (CSRB[OFFL]), or</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">7.&nbsp;&nbsp;&nbsp;&nbsp; DAVFU Not Ready (CSRB[DVOF]), or</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">8.&nbsp;&nbsp;&nbsp;&nbsp; Go Error (CSRB[GOE]).</p>
<p style="margin: 3.0pt 0in 3.0pt 0in;">This bit is cleared by:</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">1.&nbsp;&nbsp;&nbsp;&nbsp; Issuing and <em>Error Clear</em> (CSRA[ECLR] = 1), or</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">2.&nbsp;&nbsp;&nbsp;&nbsp; Issuing a <em>Controller Clear </em>(CSRA[INIT] = 1), or</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">3.&nbsp;&nbsp;&nbsp;&nbsp; Issuing an <em>IO </em>Bridge<em> Clear </em>(UBACSR[INI] = 1).</p>
<p style="margin: 3.0pt 0in 3.0pt 0in;">Writes ignored.</p>
</td>
</tr>
<tr style="page-break-inside: avoid;">
<td style="width: 51px; border-right: 1pt solid windowtext; border-bottom: 1pt solid windowtext; border-left: 1pt solid windowtext; border-image: initial; border-top: none; padding: 0in 5.4pt;">
<p style="text-align: center; margin: 3.0pt 0in 3.0pt 0in;" align="center">14</p>
</td>
<td style="width: 79px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 0in 5.4pt;">
<p style="text-align: center; margin: 3.0pt 0in 3.0pt 0in;" align="center">PCZ</p>
</td>
<td style="width: 41px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 0in 5.4pt;">
<p style="text-align: center; margin: 3.0pt 0in 3.0pt 0in;" align="center">R</p>
</td>
<td style="width: 478.094px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 0in 5.4pt;" colspan="2" valign="top">
<p style="text-align: left; margin: 3.0pt 0in 3.0pt 0in;" align="left">Page Counter Zero.</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt 0in;" align="left">This bit is set when the Page Counter is decremented to zero.</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt 0in;" align="left">This bit is cleared by:</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">1.&nbsp;&nbsp;&nbsp;&nbsp; Writing to the Page Count Register, or</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">2.&nbsp;&nbsp;&nbsp;&nbsp; Issuing a <em>Controller Clear </em>(CSRA[INIT] = 1), or</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">3.&nbsp;&nbsp;&nbsp;&nbsp; Issuing an <em>IO Bridge Clear</em> (UBACSR[INI] = 1).</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt 0in;" align="left">Writes ignored</p>
</td>
</tr>
<tr style="page-break-inside: avoid;">
<td style="width: 51px; border-right: 1pt solid windowtext; border-bottom: 1pt solid windowtext; border-left: 1pt solid windowtext; border-image: initial; border-top: none; padding: 0in 5.4pt;">
<p style="text-align: center; margin: 3.0pt 0in 3.0pt 0in;" align="center">13</p>
</td>
<td style="width: 79px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 0in 5.4pt;">
<p style="text-align: center; margin: 3.0pt 0in 3.0pt 0in;" align="center">UNDC</p>
</td>
<td style="width: 41px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 0in 5.4pt;">
<p style="text-align: center; margin: 3.0pt 0in 3.0pt 0in;" align="center">R</p>
</td>
<td style="width: 478.094px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 0in 5.4pt;" colspan="2" valign="top">
<p style="margin: 3.0pt 0in 3.0pt 0in;">Undefined Character</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt 0in;" align="left">This bit is set when:</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">1.&nbsp;&nbsp;&nbsp;&nbsp; Mode is Load RAM Mode (CSRA[MODE] = 3), and</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">2.&nbsp;&nbsp;&nbsp;&nbsp; DMA read occurs, and</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">3.&nbsp;&nbsp;&nbsp;&nbsp; One or more of the following conditions exists:</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt 35.55pt;" align="left">a.&nbsp;&nbsp;&nbsp;&nbsp; The output of the Translation RAM indicates Interrupt asserted (RAMD[INT] = 1) and Translate negated (RAMD[TRANS]&nbsp; = 0), or</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt 35.55pt;" align="left">b.&nbsp;&nbsp;&nbsp; The output of the Translation RAM indicates Interrupt asserted (RAMD[INT] = 1) and Delimiter Hold asserted (CSRA[DHLD] = 1) and Translate asserted (RAMD[TRANS] = 1).</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt 0in;" align="left">This bit is cleared by issuing a Go Command (CSRA[GO] = 1).</p>
<p style="margin: 3.0pt 0in 3.0pt 0in;">Writes ignored.</p>
</td>
</tr>
<tr style="page-break-inside: avoid;">
<td style="width: 51px; border-right: 1pt solid windowtext; border-bottom: 1pt solid windowtext; border-left: 1pt solid windowtext; border-image: initial; border-top: none; padding: 0in 5.4pt;">
<p style="text-align: center; margin: 3.0pt 0in 3.0pt 0in;" align="center">12</p>
</td>
<td style="width: 79px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 0in 5.4pt;">
<p style="text-align: center; margin: 3.0pt 0in 3.0pt 0in;" align="center">VFURDY</p>
</td>
<td style="width: 41px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 0in 5.4pt;">
<p style="text-align: center; margin: 3.0pt 0in 3.0pt 0in;" align="center">R</p>
</td>
<td style="width: 478.094px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 0in 5.4pt;" colspan="2" valign="top">
<p style="text-align: left; margin: 3.0pt 0in 3.0pt 0in;" align="left">Direct Access Vertical Format Unit&nbsp; (DAVFU) Ready</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt 0in;" align="left">This bit is asserted when the DAVFU is loaded properly and is ready to use.&nbsp; The VFU is physically located in the printer.</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt 0in;" align="left">This bit is set when:</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">1.&nbsp;&nbsp;&nbsp;&nbsp; The printer is configured to use an Optical Vertical Format Unit (CSRB[OVFU] = 1), or</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">2.&nbsp;&nbsp;&nbsp;&nbsp; The printer is configured for a DAVFU and a START character, at least one data word (two bytes of DMA), and a STOP character is written to the DAVFU.</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt 0in;" align="left">This bit is cleared when:</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">1.&nbsp;&nbsp;&nbsp;&nbsp; The LP20 is configured to load the DAVFU (CSRA[MODE] = 2) &nbsp;and a START character is written to the DAVFU with no corresponding STOP character, or</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">2.&nbsp;&nbsp;&nbsp;&nbsp; The LP20 is configured to load the DAVFU (CSRA[MODE] = 2)&nbsp; and a START character is written to the DAVFU followed immediately by a STOP character (no data), or</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">3.&nbsp;&nbsp;&nbsp;&nbsp; The LP20 is configured to load the DAVFU (CSRA[MODE] = 2)&nbsp; and a STOP character is written to the DAVFU which is not preceded by a START character.</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">4.&nbsp;&nbsp;&nbsp;&nbsp; The LP20 is configured to load the DAVFU (CSRA[MODE] = 2)&nbsp; and a START character is written to the DAVFU and the DMA completes without transmitting a STOP character, or</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">5.&nbsp;&nbsp;&nbsp;&nbsp; The printer&rsquo;s VFU overruns the end of the DAVFU or OVFU tape.</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">6.&nbsp;&nbsp;&nbsp;&nbsp; The printer is re-configured from an Optical Vertical Format Unit to a DAVFU.</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt 0in;" align="left">The selection between an Optical Vertical Format Unit (OVFU) and Direct Access Vertical Format Unit (DAVFU) is controlled by the OVFU Field in the 2LP20 Console Control Register (LPCCR) (LPCCR{OVFU]).&nbsp; Therefor the console microcontroller can select between the two types of printers.&nbsp; The DAVFU is physically located in the printer; therefore, resetting the LP20 does not reset the DAVFU.</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt 0in;" align="left">Writes ignored.</p>
</td>
</tr>
<tr style="page-break-inside: avoid;">
<td style="width: 51px; border-right: 1pt solid windowtext; border-bottom: 1pt solid windowtext; border-left: 1pt solid windowtext; border-image: initial; border-top: none; padding: 0in 5.4pt;">
<p style="text-align: center; margin: 3.0pt 0in 3.0pt 0in;" align="center">11</p>
</td>
<td style="width: 79px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 0in 5.4pt;">
<p style="text-align: center; margin: 3.0pt 0in 3.0pt 0in;" align="center">ONLINE</p>
</td>
<td style="width: 41px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 0in 5.4pt;">
<p style="text-align: center; margin: 3.0pt 0in 3.0pt 0in;" align="center">R</p>
</td>
<td style="width: 478.094px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 0in 5.4pt;" colspan="2" valign="top">
<p style="text-align: left; margin: 3.0pt 0in 3.0pt 0in;" align="left">Online</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt 0in;" align="left">This bit indicates the printer online/offline status.</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt 0in;" align="left">This bit is set when the Console Microcontroller manually commands the printer to be online by asserting the LPCCR[SETONLN] bit in the LP20 Console Control Register.</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt 0in;" align="left">This bit is cleared when:</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">1.&nbsp;&nbsp;&nbsp;&nbsp; The Console Microcontroller manually commands the printer to be offline by asserting the LPCCR[SETOFFLN] bit in the LP20 Console Control Register, or</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">2.&nbsp;&nbsp;&nbsp;&nbsp; Any error programming the DAVFU.&nbsp; Specifically:</p>
<p style="text-align: left; text-indent: -22.5pt; margin: 3.0pt 0in 3.0pt 40.05pt;" align="left">a.&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Writing more than 144 words (288 bytes) to the DAVFU, or</p>
<p style="text-align: left; text-indent: -22.5pt; margin: 3.0pt 0in 3.0pt 40.05pt;" align="left">b.&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Writing an odd number of bytes to the DAVFU.</p>
<p style="text-align: left; text-indent: -22.5pt; margin: 3.0pt 0in 3.0pt 40.05pt;" align="left">c.&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; The printer&rsquo;s VFU overruns the end of the OVFU tape or the end of the DAVFU.</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt 0in;" align="left">Writes ignored.</p>
</td>
</tr>
<tr style="page-break-inside: avoid;">
<td style="width: 51px; border-right: 1pt solid windowtext; border-bottom: 1pt solid windowtext; border-left: 1pt solid windowtext; border-image: initial; border-top: none; padding: 0in 5.4pt;">
<p style="text-align: center; margin: 3.0pt 0in 3.0pt 0in;" align="center">10</p>
</td>
<td style="width: 79px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 0in 5.4pt;">
<p style="text-align: center; margin: 3.0pt 0in 3.0pt 0in;" align="center">DHLD</p>
</td>
<td style="width: 41px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 0in 5.4pt;">
<p style="text-align: center; margin: 3.0pt 0in 3.0pt 0in;" align="center">R/W</p>
</td>
<td style="width: 478.094px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 0in 5.4pt;" colspan="2" valign="top">
<p style="margin: 3.0pt 0in 3.0pt 0in;">Delimiter Hold</p>
<p style="margin: 3.0pt 0in 3.0pt 0in;">This bit is set when the last received character was a Delimiter.</p>
<p style="margin: 3.0pt 0in 3.0pt 0in;">This bit is set under the following conditions:</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">1.&nbsp;&nbsp;&nbsp;&nbsp; Writing a one to it, or</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">2.&nbsp;&nbsp;&nbsp;&nbsp; Set during a DMA read cycle as follows:</p>
<p style="text-align: left; text-indent: -13.5pt; margin: 3.0pt 0in 3.0pt 35.55pt;" align="left">a.&nbsp;&nbsp; DMA read cycle, and</p>
<p style="text-align: left; text-indent: -13.5pt; margin: 3.0pt 0in 3.0pt 35.55pt;" align="left">b.&nbsp; The Mode is Print Mode (CSRA[MODE] = 0) or the Mode is Test Mode (CSRA[MODE] = 1), and</p>
<p style="text-align: left; text-indent: -13.5pt; margin: 3.0pt 0in 3.0pt 35.55pt;" align="left">c.&nbsp;&nbsp; A Composite Error condition is not present (CSRA[ERR] = 0) , and</p>
<p style="text-align: left; text-indent: -13.5pt; margin: 3.0pt 0in 3.0pt 35.55pt;" align="left">d.&nbsp; The Delimiter Bit in the Translation RAM is set (RAMD[DEL] = 1).</p>
<p style="margin: 3.0pt 0in 3.0pt 0in;">This bit is cleared when:</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">1.&nbsp;&nbsp;&nbsp;&nbsp; Writing a zero to it, or</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">2.&nbsp;&nbsp;&nbsp;&nbsp; Issuing a <em>Controller Clear </em>(CSRA[INIT] = 1), or</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">3.&nbsp;&nbsp;&nbsp;&nbsp; Issuing an <em>IO Bridge Clear </em>(UBACSR[INI] = 1).</p>
</td>
</tr>
<tr style="page-break-inside: avoid;">
<td style="width: 51px; border-right: 1pt solid windowtext; border-bottom: 1pt solid windowtext; border-left: 1pt solid windowtext; border-image: initial; border-top: none; padding: 0in 5.4pt;">
<p style="text-align: center; margin: 3.0pt 0in 3.0pt 0in;" align="center">9</p>
</td>
<td style="width: 79px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 0in 5.4pt;">
<p style="text-align: center; margin: 3.0pt 0in 3.0pt 0in;" align="center">ECLR</p>
</td>
<td style="width: 41px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 0in 5.4pt;">
<p style="text-align: center; margin: 3.0pt 0in 3.0pt 0in;" align="center">W</p>
</td>
<td style="width: 478.094px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 0in 5.4pt;" colspan="2" valign="top">
<p style="margin: 3.0pt 0in 3.0pt 0in;">Error Clear</p>
<p style="margin: 3.0pt 0in 3.0pt 0in;">Asserting this bit clears the following status bits:</p>
<p style="margin: 3.0pt 0in 3.0pt .25in;">1.&nbsp;&nbsp;&nbsp;&nbsp; Composite Error (CSRA[ECLR]), and</p>
<p style="margin: 3.0pt 0in 3.0pt .25in;">2.&nbsp;&nbsp;&nbsp;&nbsp; Go Bit (CSRA[GO])</p>
<p style="margin: 3.0pt 0in 3.0pt .25in;">3.&nbsp;&nbsp;&nbsp;&nbsp; Memory Parity Error (CSRB[MPE])</p>
<p style="margin: 3.0pt 0in 3.0pt .25in;">4.&nbsp;&nbsp;&nbsp;&nbsp; RAM Parity Error (CSRB[RPE])</p>
<p style="margin: 3.0pt 0in 3.0pt .25in;">5.&nbsp;&nbsp;&nbsp;&nbsp; IO Bus Timeout Error (CSRB[MSYN])</p>
<p style="margin: 3.0pt 0in 3.0pt .25in;">6.&nbsp;&nbsp;&nbsp;&nbsp; Go Error (CSRB[GOE])</p>
<p style="margin: 3.0pt 0in 3.0pt 0in;">This bit is always read as zero.</p>
</td>
</tr>
<tr style="page-break-inside: avoid;">
<td style="width: 51px; border-right: 1pt solid windowtext; border-bottom: 1pt solid windowtext; border-left: 1pt solid windowtext; border-image: initial; border-top: none; padding: 0in 5.4pt;">
<p style="text-align: center; margin: 3.0pt 0in 3.0pt 0in;" align="center">8</p>
</td>
<td style="width: 79px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 0in 5.4pt;">
<p style="text-align: center; margin: 3.0pt 0in 3.0pt 0in;" align="center">INIT</p>
</td>
<td style="width: 41px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 0in 5.4pt;">
<p style="text-align: center; margin: 3.0pt 0in 3.0pt 0in;" align="center">W</p>
</td>
<td style="width: 478.094px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 0in 5.4pt;" colspan="2" valign="top">
<p style="margin: 3.0pt 0in 3.0pt 0in;">Controller Clear.</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt 0in;" align="left">Asserting this bit does the following:</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">1.&nbsp;&nbsp;&nbsp;&nbsp; Resets the Base Address Register (BAR) to zero,</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">2.&nbsp;&nbsp;&nbsp;&nbsp; Resets the Column Counter Register (CCTR) to zero,</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">3.&nbsp;&nbsp;&nbsp;&nbsp; Resets the Byte Counter Register (BCTR) to zero,</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">4.&nbsp;&nbsp;&nbsp;&nbsp; Reset the Page Counter Register (PCTR) to zero,</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">5.&nbsp;&nbsp;&nbsp;&nbsp; Clears the <em>Delimiter Hold</em> (CSRA[DHLD]),</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">6.&nbsp;&nbsp;&nbsp;&nbsp; Clears the <em>Interrupt Enable</em> (CSRA[IE])</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">7.&nbsp;&nbsp;&nbsp;&nbsp; Clears the <em>Mode</em> (CSRA[MODE[3:2]])</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">8.&nbsp;&nbsp;&nbsp;&nbsp; Clears the <em>Parity Test</em> (CSRA[PAR])</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">9.&nbsp;&nbsp;&nbsp;&nbsp; Clears the <em>Go Bit</em> (CSRA[GO])</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">10.&nbsp; Sets the <em>Done Status</em> (CSRB[DONE])</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">11.&nbsp; Clears the <em>Test Mode </em>(CSRB[TEST[10:8]])</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt 0in;" align="left">Setting this bit does not alter the Checksum Register (LPCKSM), the Character Buffer Register (LPCBUF), the Translation RAM, or the Translation RAM Address.</p>
<p style="text-align: left; text-indent: 0in; margin: 3.0pt 0in 3.0pt 0in;" align="left">This bit is always read as zero.</p>
</td>
</tr>
<tr style="page-break-inside: avoid;">
<td style="width: 51px; border-right: 1pt solid windowtext; border-bottom: 1pt solid windowtext; border-left: 1pt solid windowtext; border-image: initial; border-top: none; padding: 0in 5.4pt;">
<p style="text-align: center; margin: 3.0pt 0in 3.0pt 0in;" align="center">7</p>
</td>
<td style="width: 79px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 0in 5.4pt;">
<p style="text-align: center; margin: 3.0pt 0in 3.0pt 0in;" align="center">DONE</p>
</td>
<td style="width: 41px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 0in 5.4pt;">
<p style="text-align: center; margin: 3.0pt 0in 3.0pt 0in;" align="center">R</p>
</td>
<td style="width: 478.094px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 0in 5.4pt;" colspan="2" valign="top">
<p style="margin: 3.0pt 0in 3.0pt 0in;">Done</p>
<p style="margin: 3.0pt 0in 3.0pt 0in;">This bit indicates the status of the DMA controller.</p>
<p style="margin: 3.0pt 0in 3.0pt 0in;">This bit is set when:</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">1.&nbsp;&nbsp;&nbsp;&nbsp; Byte Counter is incremented to zero, or</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">2.&nbsp;&nbsp;&nbsp;&nbsp; Issuing a <em>Controller Clear </em>(CSRA[INIT] = 1), or</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">3.&nbsp;&nbsp;&nbsp;&nbsp; Issuing an <em>IO Bridge Clear </em>(UBACSR[INI] = 1).</p>
<p style="margin: 3.0pt 0in 3.0pt 0in;">This bit is cleared when the Byte Counter is written.</p>
<p style="margin: 3.0pt 0in 3.0pt 0in;">Writes are ignored.</p>
</td>
</tr>
<tr style="page-break-inside: avoid;">
<td style="width: 51px; border-right: 1pt solid windowtext; border-bottom: 1pt solid windowtext; border-left: 1pt solid windowtext; border-image: initial; border-top: none; padding: 0in 5.4pt;">
<p style="text-align: center; margin: 3.0pt 0in 3.0pt 0in;" align="center">6</p>
</td>
<td style="width: 79px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 0in 5.4pt;">
<p style="text-align: center; margin: 3.0pt 0in 3.0pt 0in;" align="center">IE</p>
</td>
<td style="width: 41px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 0in 5.4pt;">
<p style="text-align: center; margin: 3.0pt 0in 3.0pt 0in;" align="center">R/W</p>
</td>
<td style="width: 478.094px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 0in 5.4pt;" colspan="2" valign="top">
<p style="margin: 3.0pt 0in 3.0pt 0in;">Interrupt Enable</p>
<p style="margin: 3.0pt 0in 3.0pt 0in;">These bits are set by writing to this register.</p>
<p style="margin: 3.0pt 0in 3.0pt 0in;">These bits are cleared by:</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">1.&nbsp;&nbsp;&nbsp;&nbsp; Writing to this register, or</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">2.&nbsp;&nbsp;&nbsp;&nbsp; Issuing a <em>Controller Clear </em>(CSRA[INIT] = 1), or</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">3.&nbsp;&nbsp;&nbsp;&nbsp; Issuing an <em>IO Bridge Clear </em>(UBACSR[INI] = 1).</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt 0in;" align="left">When this bit is asserted, the following conditions will cause an interrupt:</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">1.&nbsp;&nbsp;&nbsp;&nbsp; Composite Error (CSRA[ERR] = 1), or</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">2.&nbsp;&nbsp;&nbsp;&nbsp; Page Zero (CSRA[PCZ] = 1), or</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">3.&nbsp;&nbsp;&nbsp;&nbsp; Undefined Characters (CSRA[UNDC] = 1), or</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">4.&nbsp;&nbsp;&nbsp;&nbsp; The DMA completes (CSRA[DONE] = 1).</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">5.&nbsp;&nbsp;&nbsp;&nbsp; DAVFU Ready (CSRA[DVON]) changes state, or</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">6.&nbsp;&nbsp;&nbsp;&nbsp; On-line (CSRA[ONLINE]) changes state.</p>
</td>
</tr>
<tr style="page-break-inside: avoid;">
<td style="width: 51px; border-right: 1pt solid windowtext; border-bottom: 1pt solid windowtext; border-left: 1pt solid windowtext; border-image: initial; border-top: none; padding: 0in 5.4pt;">
<p style="text-align: center; margin: 3.0pt 0in 3.0pt 0in;" align="center">5-4</p>
</td>
<td style="width: 79px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 0in 5.4pt;">
<p style="text-align: center; margin: 3.0pt 0in 3.0pt 0in;" align="center">ADDR</p>
</td>
<td style="width: 41px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 0in 5.4pt;">
<p style="text-align: center; margin: 3.0pt 0in 3.0pt 0in;" align="center">R/W</p>
</td>
<td style="width: 478.094px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 0in 5.4pt;" colspan="2" valign="top">
<p style="text-align: left; margin: 3.0pt 0in 3.0pt 0in;" align="left">Bus Address Extension [17:16]</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt 0in;" align="left">These bits are set by writing to this register.</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt 0in;" align="left">These bits are cleared by:</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">1.&nbsp;&nbsp;&nbsp;&nbsp; Writing to this register, or</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">2.&nbsp;&nbsp;&nbsp;&nbsp; Issuing a <em>Controller Clear </em>(CSRA[INIT] = 1), or</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">3.&nbsp;&nbsp;&nbsp;&nbsp; Issuing an <em>IO Bridge Clear </em>(UBACSR[INI] = 1).</p>
</td>
</tr>
<tr style="page-break-inside: avoid; height: 20.0pt;">
<td style="width: 51px; border-right: 1pt solid windowtext; border-bottom: 1pt solid windowtext; border-left: 1pt solid windowtext; border-image: initial; border-top: none; padding: 0in 5.4pt; height: 20pt;" rowspan="5">
<p style="text-align: center; margin: 3.0pt 0in 3.0pt 0in;" align="center">3-2</p>
</td>
<td style="width: 79px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 0in 5.4pt; height: 20pt;" rowspan="5">
<p style="text-align: center; margin: 3.0pt 0in 3.0pt 0in;" align="center">MODE</p>
</td>
<td style="width: 41px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 0in 5.4pt; height: 20pt;" rowspan="5">
<p style="text-align: center; margin: 3.0pt 0in 3.0pt 0in;" align="center">R/W</p>
</td>
<td style="width: 478.094px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 0in 5.4pt; height: 20pt;" colspan="2" valign="top">
<p style="text-align: left; margin: 3.0pt 0in 3.0pt 0in;" align="left">Mode</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt 0in;" align="left">These bits are set by writing to this register.</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt 0in;" align="left">These bits are cleared by:</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">1.&nbsp;&nbsp;&nbsp;&nbsp; Writing to this register, or</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">2.&nbsp;&nbsp;&nbsp;&nbsp; Issuing a <em>Controller Clear </em>(CSRA[INIT] = 1), or</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">3.&nbsp;&nbsp;&nbsp;&nbsp; Issuing an IO<em> Bridge Clear </em>(UBACSR[INI] = 1).</p>
</td>
</tr>
<tr style="page-break-inside: avoid; height: 9.6pt;">
<td style="width: 41px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 0in 5.4pt; height: 9.6pt;">
<p style="text-align: center; margin: 3.0pt 0in 3.0pt 0in;" align="center">0</p>
</td>
<td style="width: 437.094px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 0in 5.4pt; height: 9.6pt;" valign="top">
<p style="text-align: left; margin: 3.0pt 0in 3.0pt 0in;" align="left">Print Mode</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt 0in;" align="left">This mode allows data to be printed via DMA.</p>
</td>
</tr>
<tr style="page-break-inside: avoid; height: 9.6pt;">
<td style="width: 41px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 0in 5.4pt; height: 9.6pt;">
<p style="text-align: center; margin: 3.0pt 0in 3.0pt 0in;" align="center">1</p>
</td>
<td style="width: 437.094px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 0in 5.4pt; height: 9.6pt;" valign="top">
<p style="text-align: left; margin: 3.0pt 0in 3.0pt 0in;" align="left">Test Mode</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt 0in;" align="left">This mode allows data to be printed via DMA.&nbsp; Except it is never printed.</p>
</td>
</tr>
<tr style="page-break-inside: avoid; height: 9.6pt;">
<td style="width: 41px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 0in 5.4pt; height: 9.6pt;">
<p style="text-align: center; margin: 3.0pt 0in 3.0pt 0in;" align="center">2</p>
</td>
<td style="width: 437.094px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 0in 5.4pt; height: 9.6pt;" valign="top">
<p style="text-align: left; margin: 3.0pt 0in 3.0pt 0in;" align="left">Load DAVFU Mode</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt 0in;" align="left">This mode allows the DAVFU to be loaded via DMA.</p>
</td>
</tr>
<tr style="page-break-inside: avoid; height: 7.1pt;">
<td style="width: 41px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 0in 5.4pt; height: 7.1pt;">
<p style="text-align: center; margin: 3.0pt 0in 3.0pt 0in;" align="center">3</p>
</td>
<td style="width: 437.094px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 0in 5.4pt; height: 7.1pt;" valign="top">
<p style="text-align: left; margin: 3.0pt 0in 3.0pt 0in;" align="left">Load RAM Mode</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt 0in;" align="left">This mode allows the translation RAM to be loaded via DMA.</p>
</td>
</tr>
<tr style="page-break-inside: avoid;">
<td style="width: 51px; border-right: 1pt solid windowtext; border-bottom: 1pt solid windowtext; border-left: 1pt solid windowtext; border-image: initial; border-top: none; padding: 0in 5.4pt;">
<p style="text-align: center; margin: 3.0pt 0in 3.0pt 0in;" align="center">1</p>
</td>
<td style="width: 79px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 0in 5.4pt;">
<p style="text-align: center; margin: 3.0pt 0in 3.0pt 0in;" align="center">PAR</p>
</td>
<td style="width: 41px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 0in 5.4pt;">
<p style="text-align: center; margin: 3.0pt 0in 3.0pt 0in;" align="center">R/W</p>
</td>
<td style="width: 478.094px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 0in 5.4pt;" colspan="2" valign="top">
<p style="text-align: left; margin: 3.0pt 0in 3.0pt 0in;" align="left">Parity Test Enable</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt 0in;" align="left">When asserted, this bit enables the following parity errors to be reported as errors, otherwise they are ignored.</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">1.&nbsp;&nbsp;&nbsp;&nbsp; Translation RAM Parity Errors, and</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">2.&nbsp;&nbsp;&nbsp;&nbsp; Line Printer Parity Errors, and</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">3.&nbsp;&nbsp;&nbsp;&nbsp; Memory Parity Errors.</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt 0in;" align="left">This bit is set by writing one to this register.</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt 0in;" align="left">This bit is cleared by:</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">1.&nbsp;&nbsp;&nbsp;&nbsp; Writing zero to this register, or</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">2.&nbsp;&nbsp;&nbsp;&nbsp; Issuing a <em>Controller Clear </em>(CSRA[INIT] = 1), or</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">3.&nbsp;&nbsp;&nbsp;&nbsp; Issuing an <em>IO Bridge Clear </em>(UBACSR[INI] = 1).</p>
</td>
</tr>
<tr style="page-break-inside: avoid;">
<td style="width: 51px; border-right: 1pt solid windowtext; border-bottom: 1pt solid windowtext; border-left: 1pt solid windowtext; border-image: initial; border-top: none; padding: 0in 5.4pt;">
<p style="text-align: center; margin: 3.0pt 0in 3.0pt 0in;" align="center">0</p>
</td>
<td style="width: 79px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 0in 5.4pt;">
<p style="text-align: center; margin: 3.0pt 0in 3.0pt 0in;" align="center">GO</p>
</td>
<td style="width: 41px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 0in 5.4pt;">
<p style="text-align: center; margin: 3.0pt 0in 3.0pt 0in;" align="center">R/W</p>
</td>
<td style="width: 478.094px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 0in 5.4pt;" colspan="2" valign="top">
<p style="text-align: left; margin: 3.0pt 0in 3.0pt 0in;" align="left">Go.</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt 0in;" align="left">This bit starts a DMA transfer from KS10 memory to the LP20.</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt 0in;" align="left">This bit is set and DMA will start when:</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">1.&nbsp;&nbsp;&nbsp;&nbsp; Writing one to this register, and</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">2.&nbsp;&nbsp;&nbsp;&nbsp; Composite Error (CSRA[ERR]) is not asserted.</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt 0in;" align="left">This bit is cleared and DMA will stop when:</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">1.&nbsp;&nbsp;&nbsp;&nbsp; Writing zero to this register, or</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">2.&nbsp;&nbsp;&nbsp;&nbsp; The Byte Counter increments to zero (CSRA[DONE] = 1), or</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">3.&nbsp;&nbsp;&nbsp;&nbsp; The Page Counter decrements to zero (CSRA[PGZ] = 1),or </p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">4.&nbsp;&nbsp;&nbsp;&nbsp; An Undefined Character (CSRA[UNDC]).</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt 0in;" align="left">If an Composite Error (CSRA[ERR]) condition exists at the time this command is issued:</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">1.&nbsp;&nbsp;&nbsp;&nbsp; the DMA operation will not start, and</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">2.&nbsp;&nbsp;&nbsp;&nbsp; the GO Error indication (CSRB[GOE]) will be indicated.</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt 0in;" align="left">Note: CSRA[GO] must be asserted after all of the other bits in CSRA are set to the desired state.&nbsp; Changing the register contents simultaneously with setting the GO bit can result in undefined behavior.</p>
</td>
</tr>
</tbody>
</table>
</div>
<p>&nbsp;</p>
</div>

## Control/Status B Register (CSRB)

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/lp20/csrb_reg_def.png"></p>
<p align="center">Control/Status B Register (CSRB)</p>

<div>
<div align="center">
<table style="border-collapse: collapse; border: none; width: 755px;" border="1" cellspacing="0" cellpadding="0">
<thead>
<tr style="page-break-inside: avoid;">
<td style="width: 676px; border: 1pt solid windowtext; background: #c6d9f1; padding: 0in 5.4pt; text-align: center;" colspan="5" valign="top" align="center">
<p style="page-break-after: avoid;"><strong>Control/Status B Register (CSRB) &ndash; IO Address 775402</strong></p>
</td>
</tr>
<tr style="page-break-inside: avoid;">
<td style="width: 51px; border-right: 1pt solid windowtext; border-bottom: 1pt solid windowtext; border-left: 1pt solid windowtext; border-image: initial; border-top: none; background: #c6d9f1; padding: 0in 5.4pt; text-align: center;" valign="top">
<p style="page-break-after: avoid; margin: 3.0pt 0in 3.0pt 0in;" align="center"><strong>Bit(s)</strong></p>
</td>
<td style="width: 79px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; background: #c6d9f1; padding: 0in 5.4pt; text-align: center;" valign="top">
<p style="page-break-after: avoid; margin: 3.0pt 0in 3.0pt 0in;" align="center"><strong>Mnemonic</strong></p>
</td>
<td style="width: 41px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; background: #c6d9f1; padding: 0in 5.4pt; text-align: center;" valign="top">
<p style="page-break-after: avoid; margin: 3.0pt 0in 3.0pt 0in;" align="center"><strong>R/W</strong></p>
</td>
<td style="width: 505px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; background: #c6d9f1; padding: 0in 5.4pt; text-align: center;" colspan="2" valign="top">
<p style="break-after: avoid; margin: 3pt 0in; text-align: center;" align="center"><strong>Description</strong></p>
</td>
</tr>
</thead>
<tbody>
<tr style="page-break-inside: avoid;">
<td style="width: 51px; border-right: 1pt solid windowtext; border-bottom: 1pt solid windowtext; border-left: 1pt solid windowtext; border-image: initial; border-top: none; padding: 0in 5.4pt;">
<p style="text-align: center; page-break-after: avoid; margin: 3.0pt 0in 3.0pt 0in;" align="center">15</p>
</td>
<td style="width: 79px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 0in 5.4pt;">
<p style="text-align: center; page-break-after: avoid; margin: 3.0pt 0in 3.0pt 0in;" align="center">VAL</p>
</td>
<td style="width: 41px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 0in 5.4pt;">
<p style="text-align: center; page-break-after: avoid; margin: 3.0pt 0in 3.0pt 0in;" align="center">R</p>
</td>
<td style="width: 505px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 0in 5.4pt;" colspan="2" valign="top">
<p style="text-align: left; page-break-after: avoid; margin: 3.0pt 0in 3.0pt 0in;" align="left">Valid Data</p>
<p style="text-align: left; page-break-after: avoid; margin: 3.0pt 0in 3.0pt 0in;" align="left">This bit toggles with each character that is sent to the printer.</p>
<p style="text-align: left; page-break-after: avoid; margin: 3.0pt 0in 3.0pt 0in;" align="left">This bit is held clear when DMA is not active (CSRA[GO] = 0).</p>
<p style="text-align: left; page-break-after: avoid; margin: 3.0pt 0in 3.0pt 0in;" align="left">This bit toggles when DMA is active and a character is sent to the printer.</p>
</td>
</tr>
<tr style="page-break-inside: avoid;">
<td style="width: 51px; border-right: 1pt solid windowtext; border-bottom: 1pt solid windowtext; border-left: 1pt solid windowtext; border-image: initial; border-top: none; padding: 0in 5.4pt;">
<p style="text-align: center; margin: 3.0pt 0in 3.0pt 0in;" align="center">14</p>
</td>
<td style="width: 79px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 0in 5.4pt;">
<p style="text-align: center; margin: 3.0pt 0in 3.0pt 0in;" align="center">-</p>
</td>
<td style="width: 41px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 0in 5.4pt;">
<p style="text-align: center; margin: 3.0pt 0in 3.0pt 0in;" align="center">R</p>
</td>
<td style="width: 505px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 0in 5.4pt;" colspan="2" valign="top">
<p style="text-align: left; margin: 3.0pt 0in 3.0pt 0in;" align="left">Reserved.</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt 0in;" align="left">Always read as zero.</p>
</td>
</tr>
<tr style="page-break-inside: avoid;">
<td style="width: 51px; border-right: 1pt solid windowtext; border-bottom: 1pt solid windowtext; border-left: 1pt solid windowtext; border-image: initial; border-top: none; padding: 0in 5.4pt;">
<p style="text-align: center; margin: 3.0pt 0in 3.0pt 0in;" align="center">13</p>
</td>
<td style="width: 79px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 0in 5.4pt;">
<p style="text-align: center; margin: 3.0pt 0in 3.0pt 0in;" align="center">NRDY</p>
</td>
<td style="width: 41px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 0in 5.4pt;">
<p style="text-align: center; margin: 3.0pt 0in 3.0pt 0in;" align="center">R</p>
</td>
<td style="width: 505px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 0in 5.4pt;" colspan="2" valign="top">
<p style="text-align: left; margin: 3.0pt 0in 3.0pt 0in;" align="left">Printer Not Ready</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt 0in;" align="left">According to the LP26 manual, this bit is NEGATED when:</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">1.&nbsp;&nbsp;&nbsp;&nbsp; Power and DC voltage are up, and</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">2.&nbsp;&nbsp;&nbsp;&nbsp; All interlocks are closed, and</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">3.&nbsp;&nbsp;&nbsp;&nbsp; Paper has been loaded, and</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">4.&nbsp;&nbsp;&nbsp;&nbsp; No printer faults are present, and</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">5.&nbsp;&nbsp;&nbsp;&nbsp; The alarm indicator is off.</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt 0in;" align="left">This is not implemented.&nbsp; The printer is always ready and this bit is always read as zero.</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt 0in;" align="left">Writes are ignored.</p>
</td>
</tr>
<tr style="page-break-inside: avoid;">
<td style="width: 51px; border-right: 1pt solid windowtext; border-bottom: 1pt solid windowtext; border-left: 1pt solid windowtext; border-image: initial; border-top: none; padding: 0in 5.4pt;">
<p style="text-align: center; margin: 3.0pt 0in 3.0pt 0in;" align="center">12</p>
</td>
<td style="width: 79px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 0in 5.4pt;">
<p style="text-align: center; margin: 3.0pt 0in 3.0pt 0in;" align="center">DPAR</p>
</td>
<td style="width: 41px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 0in 5.4pt;">
<p style="text-align: center; margin: 3.0pt 0in 3.0pt 0in;" align="center">R</p>
</td>
<td style="width: 505px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 0in 5.4pt;" colspan="2" valign="top">
<p style="text-align: left; margin: 3.0pt 0in 3.0pt 0in;" align="left">LPT Data Parity</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt 0in;" align="left">This bit reflects the printer data parity as sent to the printer.&nbsp; The printer expects odd parity; therefore, if the data has an even number of bits set to &lsquo;1&rsquo;, the parity (reflected in the CSRB[DPAR] bit) will be &lsquo;1&rsquo;.</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt 0in;" align="left">The parity is inverted in LPT Parity Test Mode (CSRB[TEST] == 5).&nbsp; This is used to test the parity.</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt 0in;" align="left">Writes are ignored.</p>
</td>
</tr>
<tr style="page-break-inside: avoid; height: 73.3pt;">
<td style="width: 51px; border-right: 1pt solid windowtext; border-bottom: 1pt solid windowtext; border-left: 1pt solid windowtext; border-image: initial; border-top: none; padding: 0in 5.4pt; height: 73.3pt;">
<p style="text-align: center; margin: 3.0pt 0in 3.0pt 0in;" align="center">11</p>
</td>
<td style="width: 79px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 0in 5.4pt; height: 73.3pt;">
<p style="text-align: center; margin: 3.0pt 0in 3.0pt 0in;" align="center">OVFU</p>
</td>
<td style="width: 41px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 0in 5.4pt; height: 73.3pt;">
<p style="text-align: center; margin: 3.0pt 0in 3.0pt 0in;" align="center">R</p>
</td>
<td style="width: 505px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 0in 5.4pt; height: 73.3pt;" colspan="2" valign="top">
<p style="text-align: left; margin: 3.0pt 0in 3.0pt 0in;" align="left">Optical vertical format unit</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt 0in;" align="left">This OVFU bit is asserted when an Optical Vertical Format Unit is installed.</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt 0in;" align="left">This bit reflects the LPCCR[OVFU] configuration parameter of the 2LP20 Console Control Register (LPCCR).</p>
</td>
</tr>
<tr style="page-break-inside: avoid; height: 10.4pt;">
<td style="width: 51px; border-right: 1pt solid windowtext; border-bottom: 1pt solid windowtext; border-left: 1pt solid windowtext; border-image: initial; border-top: none; padding: 0in 5.4pt; height: 10.4pt;" rowspan="9">
<p style="text-align: center; page-break-after: avoid; margin: 3.0pt 0in 3.0pt 0in;" align="center">10-8</p>
</td>
<td style="width: 79px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 0in 5.4pt; height: 10.4pt;" rowspan="9">
<p style="text-align: center; page-break-after: avoid; margin: 3.0pt 0in 3.0pt 0in;" align="center">TEST</p>
</td>
<td style="width: 41px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 0in 5.4pt; height: 10.4pt;" rowspan="9">
<p style="text-align: center; page-break-after: avoid; margin: 3.0pt 0in 3.0pt 0in;" align="center">R/W</p>
</td>
<td style="width: 505px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 0in 5.4pt; height: 10.4pt;" colspan="2" valign="top">
<p style="text-align: left; page-break-after: avoid; margin: 3.0pt 0in 3.0pt 0in;" align="left">Test Mode</p>
</td>
</tr>
<tr style="page-break-inside: avoid; height: 9.6pt;">
<td style="width: 35px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 0in 5.4pt; height: 9.6pt;" valign="top">
<p style="text-align: center; page-break-after: avoid; margin: 3.0pt 0in 3.0pt 0in;" align="center">0</p>
</td>
<td style="width: 470px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 0in 5.4pt; height: 9.6pt;" valign="top">
<p style="text-align: left; page-break-after: avoid; margin: 3.0pt 0in 3.0pt 0in;" align="left">Normal operation</p>
</td>
</tr>
<tr style="page-break-inside: avoid; height: 6.4pt;">
<td style="width: 35px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 0in 5.4pt; height: 6.4pt;" valign="top">
<p style="text-align: center; page-break-after: avoid; margin: 3.0pt 0in 3.0pt 0in;" align="center">1</p>
</td>
<td style="width: 470px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 0in 5.4pt; height: 6.4pt;" valign="top">
<p style="text-align: left; page-break-after: avoid; margin: 3.0pt 0in 3.0pt 0in;" align="left">DEM Time Test</p>
</td>
</tr>
<tr style="page-break-inside: avoid; height: 9.6pt;">
<td style="width: 35px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 0in 5.4pt; height: 9.6pt;" valign="top">
<p style="text-align: center; page-break-after: avoid; margin: 3.0pt 0in 3.0pt 0in;" align="center">2</p>
</td>
<td style="width: 470px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 0in 5.4pt; height: 9.6pt;" valign="top">
<p style="text-align: left; page-break-after: avoid; margin: 3.0pt 0in 3.0pt 0in;" align="left">MSYN Time Test</p>
</td>
</tr>
<tr style="page-break-inside: avoid; height: 6.4pt;">
<td style="width: 35px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 0in 5.4pt; height: 6.4pt;" valign="top">
<p style="text-align: center; page-break-after: avoid; margin: 3.0pt 0in 3.0pt 0in;" align="center">3</p>
</td>
<td style="width: 470px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 0in 5.4pt; height: 6.4pt;" valign="top">
<p style="text-align: left; page-break-after: avoid; margin: 3.0pt 0in 3.0pt 0in;" align="left">RAM Parity Test</p>
</td>
</tr>
<tr style="page-break-inside: avoid; height: 9.6pt;">
<td style="width: 35px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 0in 5.4pt; height: 9.6pt;" valign="top">
<p style="text-align: center; page-break-after: avoid; margin: 3.0pt 0in 3.0pt 0in;" align="center">4</p>
</td>
<td style="width: 470px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 0in 5.4pt; height: 9.6pt;" valign="top">
<p style="text-align: left; page-break-after: avoid; margin: 3.0pt 0in 3.0pt 0in;" align="left">Memory Parity Test</p>
</td>
</tr>
<tr style="page-break-inside: avoid; height: 13.6pt;">
<td style="width: 35px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 0in 5.4pt; height: 13.6pt;" valign="top">
<p style="text-align: center; page-break-after: avoid; margin: 3.0pt 0in 3.0pt 0in;" align="center">5</p>
</td>
<td style="width: 470px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 0in 5.4pt; height: 13.6pt;" valign="top">
<p style="text-align: left; page-break-after: avoid; margin: 3.0pt 0in 3.0pt 0in;" align="left">LPT Parity Test</p>
</td>
</tr>
<tr style="page-break-inside: avoid; height: 6.3pt;">
<td style="width: 35px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 0in 5.4pt; height: 6.3pt;" valign="top">
<p style="text-align: center; page-break-after: avoid; margin: 3.0pt 0in 3.0pt 0in;" align="center">6</p>
</td>
<td style="width: 470px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 0in 5.4pt; height: 6.3pt;" valign="top">
<p style="text-align: left; page-break-after: avoid; margin: 3.0pt 0in 3.0pt 0in;" align="left">Page Counter Test</p>
</td>
</tr>
<tr style="page-break-inside: avoid; height: 15.25pt;">
<td style="width: 35px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 0in 5.4pt; height: 15.25pt;" valign="top">
<p style="text-align: center; margin: 3.0pt 0in 3.0pt 0in;" align="center">7</p>
</td>
<td style="width: 470px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 0in 5.4pt; height: 15.25pt;" valign="top">
<p style="text-align: left; margin: 3.0pt 0in 3.0pt 0in;" align="left">Not used.&nbsp; Does nothing.</p>
</td>
</tr>
<tr style="page-break-inside: avoid;">
<td style="width: 51px; border-right: 1pt solid windowtext; border-bottom: 1pt solid windowtext; border-left: 1pt solid windowtext; border-image: initial; border-top: none; padding: 0in 5.4pt;">
<p style="text-align: center; margin: 3.0pt 0in 3.0pt 0in;" align="center">7</p>
</td>
<td style="width: 79px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 0in 5.4pt;">
<p style="text-align: center; margin: 3.0pt 0in 3.0pt 0in;" align="center">OFFLINE</p>
</td>
<td style="width: 41px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 0in 5.4pt;">
<p style="text-align: center; margin: 3.0pt 0in 3.0pt 0in;" align="center">R</p>
</td>
<td style="width: 505px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 0in 5.4pt;" colspan="2" valign="top">
<p style="text-align: left; margin: 3.0pt 0in 3.0pt 0in;" align="left">Off-line</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt 0in;" align="left">This bit reflects the negation of the Online status (CSRA[ONLINE]). Refer there for a description of this bit.</p>
</td>
</tr>
<tr style="page-break-inside: avoid;">
<td style="width: 51px; border-right: 1pt solid windowtext; border-bottom: 1pt solid windowtext; border-left: 1pt solid windowtext; border-image: initial; border-top: none; padding: 0in 5.4pt;">
<p style="text-align: center; margin: 3.0pt 0in 3.0pt 0in;" align="center">6</p>
</td>
<td style="width: 79px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 0in 5.4pt;">
<p style="text-align: center; margin: 3.0pt 0in 3.0pt 0in;" align="center">VFUE</p>
</td>
<td style="width: 41px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 0in 5.4pt;">
<p style="text-align: center; margin: 3.0pt 0in 3.0pt 0in;" align="center">R</p>
</td>
<td style="width: 505px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 0in 5.4pt;" colspan="2" valign="top">
<p style="text-align: left; margin: 3.0pt 0in 3.0pt 0in;" align="left">DAVFU Error</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt 0in;" align="left">This is the negation of the Direct Access Vertical Format Unit (DAVFU) Ready (CSRA[VFURDY]).</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt 0in;" align="left">Refer there for a description of this bit.</p>
</td>
</tr>
<tr style="page-break-inside: avoid;">
<td style="width: 51px; border-right: 1pt solid windowtext; border-bottom: 1pt solid windowtext; border-left: 1pt solid windowtext; border-image: initial; border-top: none; padding: 0in 5.4pt;">
<p style="text-align: center; margin: 3.0pt 0in 3.0pt 0in;" align="center">5</p>
</td>
<td style="width: 79px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 0in 5.4pt;">
<p style="text-align: center; margin: 3.0pt 0in 3.0pt 0in;" align="center">LPE</p>
</td>
<td style="width: 41px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 0in 5.4pt;">
<p style="text-align: center; margin: 3.0pt 0in 3.0pt 0in;" align="center">R</p>
</td>
<td style="width: 505px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 0in 5.4pt;" colspan="2" valign="top">
<p style="text-align: left; margin: 3.0pt 0in 3.0pt 0in;" align="left">Line Printer Parity Error</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt 0in;" align="left">This bit would normally indicate parity error when transferring data to the line printer.&nbsp;&nbsp; Line printer parity is not implemented in the KS10 FPGA however this is implemented as required to pass the diagnostic tests.</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt 0in;" align="left">This bit is set when:</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">6.&nbsp;&nbsp;&nbsp;&nbsp; The controller is in LPT Parity Test Mode (CSRB[TEST] = 5), and</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">7.&nbsp;&nbsp;&nbsp;&nbsp; DMA Data is written to the printer, and</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">8.&nbsp;&nbsp;&nbsp;&nbsp; Parity Test is enabled (CSRA[PAR] = 1)</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt 0in;" align="left">This bit is cleared when:</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">1.&nbsp;&nbsp;&nbsp;&nbsp; Parity Test is disabled (CSRA[PAR] = 0) or</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">2.&nbsp;&nbsp;&nbsp;&nbsp; The controller is no longer in LPT Parity Test Mode (CSRB[TEST]&nbsp; !=5 ) and DMA Data is written to the printer</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt 0in;" align="left">Writes are ignored.</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt 0in;" align="left">Issuing an <em>IO Bridge Clear</em> (UBACSR[INI] = 1), <em>Controller Clear</em> (CSRA[INIT] = 1), or <em>Error Clear</em> (CSRA[ECLR] = 1) does not clear LPE.</p>
</td>
</tr>
<tr style="page-break-inside: avoid;">
<td style="width: 51px; border-right: 1pt solid windowtext; border-bottom: 1pt solid windowtext; border-left: 1pt solid windowtext; border-image: initial; border-top: none; padding: 0in 5.4pt;">
<p style="text-align: center; margin: 3.0pt 0in 3.0pt 0in;" align="center">4</p>
</td>
<td style="width: 79px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 0in 5.4pt;">
<p style="text-align: center; margin: 3.0pt 0in 3.0pt 0in;" align="center">MPE</p>
</td>
<td style="width: 41px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 0in 5.4pt;">
<p style="text-align: center; margin: 3.0pt 0in 3.0pt 0in;" align="center">R</p>
</td>
<td style="width: 505px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 0in 5.4pt;" colspan="2" valign="top">
<p style="text-align: left; margin: 3.0pt 0in 3.0pt 0in;" align="left">Memory Parity Error</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt 0in;" align="left">This bit would normally indicate a memory parity error during a DMA operation.&nbsp; Memory parity is not implemented in the KS10 FPGA but this is implemented as required to pass the diagnostic tests.</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt 0in;" align="left">This bit is set when:</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">1.&nbsp;&nbsp;&nbsp;&nbsp; Parity Tests are enabled (CSRA[PAR] = 1), and</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">2.&nbsp;&nbsp;&nbsp;&nbsp; The Mode is set to <em>Load RAM Mode</em> (CSRA[MODE] = 3), and</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">3.&nbsp;&nbsp;&nbsp;&nbsp; The Selected Test is Memory Parity Test (CSRB[TEST] = 4), and</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">4.&nbsp;&nbsp;&nbsp;&nbsp; A DMA cycle is issued (CSRA[GO] = 1) which accesses memory.</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt 0in;" align="left">This bit is cleared when</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">1.&nbsp;&nbsp;&nbsp;&nbsp; Issuing an <em>IO Bridge Clear </em>(UBACSR[INI] = 1), or</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">2.&nbsp;&nbsp;&nbsp;&nbsp; Issuing a <em>Controller </em>Clear (CSRA[INIT] = 1), or</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">3.&nbsp;&nbsp;&nbsp;&nbsp; Issuing an <em>Error Clear</em> (CSRA[ECLR] = 1).</p>
</td>
</tr>
<tr style="page-break-inside: avoid;">
<td style="width: 51px; border-right: 1pt solid windowtext; border-bottom: 1pt solid windowtext; border-left: 1pt solid windowtext; border-image: initial; border-top: none; padding: 0in 5.4pt;">
<p style="text-align: center; margin: 3.0pt 0in 3.0pt 0in;" align="center">3</p>
</td>
<td style="width: 79px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 0in 5.4pt;">
<p style="text-align: center; margin: 3.0pt 0in 3.0pt 0in;" align="center">RPE</p>
</td>
<td style="width: 41px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 0in 5.4pt;">
<p style="text-align: center; margin: 3.0pt 0in 3.0pt 0in;" align="center">R</p>
</td>
<td style="width: 505px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 0in 5.4pt;" colspan="2" valign="top">
<p style="text-align: left; margin: 3.0pt 0in 3.0pt 0in;" align="left">RAM Parity Error</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt 0in;" align="left">This bit indicates a parity failure of the Translation RAM.</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt 0in;" align="left">Note: The parity stored in the Translation RAM is inverted by setting the Test Mode to RAM Parity (CSRB[TEST] = 3).&nbsp; Similarly, the parity read from the Translation RAM is inverted by setting the Test Mode to RAM Parity (CSRB[TEST] = 3).&nbsp;&nbsp; Errors do not occur when the data is written and read with the same state of the RAM Parity Test Mode.</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt 0in;" align="left">This bit is set by:</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">1.&nbsp;&nbsp;&nbsp;&nbsp; Parity Test are enabled (CSRA[PAR] = 1) , and</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">2.&nbsp;&nbsp;&nbsp;&nbsp; Not in Load DAVFU Mode (CSRA[MODE]&nbsp; != 2), and</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">3.&nbsp;&nbsp;&nbsp;&nbsp; Enabling Parity Test (CSRA[PAR] = 1) , and</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">4.&nbsp;&nbsp;&nbsp;&nbsp; Reading RAM data which was stored with inverted parity. This occurs when the data is written with the RAM Test mode in one state and is read with the RAM Test mode in the other state.</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt 0in;" align="left">This bit is cleared by:</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">1.&nbsp;&nbsp;&nbsp;&nbsp; Issuing an <em>IO Bridge Clear </em>(UBACSR[INI] = 1), or</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">2.&nbsp;&nbsp;&nbsp;&nbsp; Issuing a Controller<em> Clear </em>(CSRA[INIT] = 1), or</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">3.&nbsp;&nbsp;&nbsp;&nbsp; Issuing an Error Clear (CSRA[ECLR] = 1).</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt 0in;" align="left">Writes are ignored.</p>
</td>
</tr>
<tr style="page-break-inside: avoid;">
<td style="width: 51px; border-right: 1pt solid windowtext; border-bottom: 1pt solid windowtext; border-left: 1pt solid windowtext; border-image: initial; border-top: none; padding: 0in 5.4pt;">
<p style="text-align: center; margin: 3.0pt 0in 3.0pt 0in;" align="center">2</p>
</td>
<td style="width: 79px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 0in 5.4pt;">
<p style="text-align: center; margin: 3.0pt 0in 3.0pt 0in;" align="center">MSYN</p>
</td>
<td style="width: 41px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 0in 5.4pt;">
<p style="text-align: center; margin: 3.0pt 0in 3.0pt 0in;" align="center">R</p>
</td>
<td style="width: 505px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 0in 5.4pt;" colspan="2" valign="top">
<p style="text-align: left; margin: 3.0pt 0in 3.0pt 0in;" align="left">IO Bus Time-out Error</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt 0in;" align="left">This bit is set if the LP20 issues a bus request that is not acknowledged.</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt 0in;" align="left">This bit is set by:</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">1.&nbsp;&nbsp;&nbsp;&nbsp; Enabling Parity Test (CSRA[PAR] = 1) , and</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">2.&nbsp;&nbsp;&nbsp;&nbsp; Enabling Test Mode (CSRA[MODE] = 2), and</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">3.&nbsp;&nbsp;&nbsp;&nbsp; Setting the Test to MSYN Time Test (CSRB[TEST] = 2), and</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">4.&nbsp;&nbsp;&nbsp;&nbsp; Issuing a DMA operation (CSRA[GO] = 1).</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt 0in;" align="left">This bit is cleared by:</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">1.&nbsp;&nbsp;&nbsp;&nbsp; Issuing an <em>IO Bridge Clear </em>(UBACSR[INI] = 1), or</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">2.&nbsp;&nbsp;&nbsp;&nbsp; Issuing a Controller<em> Clear </em>(CSRA[INIT] = 1), or</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">3.&nbsp;&nbsp;&nbsp;&nbsp; Issuing an Error Clear (CSRA[ECLR] = 1).</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt 0in;" align="left">Writes are ignored.</p>
</td>
</tr>
<tr style="page-break-inside: avoid;">
<td style="width: 51px; border-right: 1pt solid windowtext; border-bottom: 1pt solid windowtext; border-left: 1pt solid windowtext; border-image: initial; border-top: none; padding: 0in 5.4pt;">
<p style="text-align: center; margin: 3.0pt 0in 3.0pt 0in;" align="center">1</p>
</td>
<td style="width: 79px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 0in 5.4pt;">
<p style="text-align: center; margin: 3.0pt 0in 3.0pt 0in;" align="center">DTE</p>
</td>
<td style="width: 41px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 0in 5.4pt;">
<p style="text-align: center; margin: 3.0pt 0in 3.0pt 0in;" align="center">R</p>
</td>
<td style="width: 505px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 0in 5.4pt;" colspan="2" valign="top">
<p style="text-align: left; margin: 3.0pt 0in 3.0pt 0in;" align="left">Demand Time-out Error</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt 0in;" align="left">This bit would normally indicate a handshaking timeout issue between the LP20 and the printer.&nbsp; This interface is not implemented in the KS10 FPGA.</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt 0in;" align="left">This bit is set by:</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">1.&nbsp;&nbsp;&nbsp;&nbsp; Enabling Test Mode (CSRA[MODE] = 2), and</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">2.&nbsp;&nbsp;&nbsp;&nbsp; Setting the Test to Demand Time Test (CSRB[TEST] = 1)</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt 0in;" align="left">This bit is cleared by:</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">1.&nbsp;&nbsp;&nbsp;&nbsp; Issuing an <em>IO Bridge Clear </em>(UBACSR[INI] = 1), or</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">2.&nbsp;&nbsp;&nbsp;&nbsp; Issuing a Controller<em> Clear </em>(CSRA[INIT] = 1), or</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt .25in;" align="left">3.&nbsp;&nbsp;&nbsp;&nbsp; Issuing an Error Clear (CSRA[ECLR] = 1).</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt 0in;" align="left">Writes are ignored.</p>
</td>
</tr>
<tr style="page-break-inside: avoid; height: .7in;">
<td style="width: 51px; border-right: 1pt solid windowtext; border-bottom: 1pt solid windowtext; border-left: 1pt solid windowtext; border-image: initial; border-top: none; padding: 0in 5.4pt; height: 0.7in;" rowspan="2">
<p style="text-align: center; page-break-after: avoid; margin: 3.0pt 0in 3.0pt 0in;" align="center">0</p>
</td>
<td style="width: 79px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 0in 5.4pt; height: 0.7in;" rowspan="2">
<p style="text-align: center; page-break-after: avoid; margin: 3.0pt 0in 3.0pt 0in;" align="center">GOE</p>
</td>
<td style="width: 41px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 0in 5.4pt; height: 0.7in;">
<p style="text-align: center; page-break-after: avoid; margin: 3.0pt 0in 3.0pt 0in;" align="center">R</p>
</td>
<td style="width: 505px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 0in 5.4pt; height: 0.7in;" colspan="2" valign="top">
<p style="text-align: left; page-break-after: avoid; margin: 3.0pt 0in 3.0pt 0in;" align="left">Go Error</p>
<p style="text-align: left; page-break-after: avoid; margin: 3.0pt 0in 3.0pt 0in;" align="left">This bit is set when an Composite Error (CSRA[ERR]) is present and a GO Command (CSRA[GO]) is issued.</p>
<p style="text-align: left; page-break-after: avoid; margin: 3.0pt 0in 3.0pt 0in;" align="left">This bit is cleared by:</p>
<p style="text-align: left; page-break-after: avoid; margin: 3.0pt 0in 3.0pt .25in;" align="left">1.&nbsp;&nbsp;&nbsp;&nbsp; Writing to this register, or</p>
<p style="text-align: left; page-break-after: avoid; margin: 3.0pt 0in 3.0pt .25in;" align="left">2.&nbsp;&nbsp;&nbsp;&nbsp; Issuing an <em>IO Bridge Clear </em>(UBACSR[INI] = 1), or</p>
<p style="text-align: left; page-break-after: avoid; margin: 3.0pt 0in 3.0pt .25in;" align="left">3.&nbsp;&nbsp;&nbsp;&nbsp; Issuing a <em>Controller Clear </em>(CSRA[INIT] = 1)</p>
<p style="text-align: left; page-break-after: avoid; margin: 3.0pt 0in 3.0pt 0in;" align="left">The Go Error Indication is read-only.</p>
</td>
</tr>
<tr style="page-break-inside: avoid; height: 33.7pt;">
<td style="width: 41px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 0in 5.4pt; height: 33.7pt;">
<p style="text-align: center; margin: 3.0pt 0in 3.0pt 0in;" align="center">W</p>
</td>
<td style="width: 505px; border-top: none; border-left: none; border-bottom: 1pt solid windowtext; border-right: 1pt solid windowtext; padding: 0in 5.4pt; height: 33.7pt;" colspan="2" valign="top">
<p style="text-align: left; margin: 3.0pt 0in 3.0pt 0in;" align="left">Page Decrement</p>
<p style="text-align: left; margin: 3.0pt 0in 3.0pt 0in;" align="left">This is unrelated to the Go Error status described above: when the LP20 is in Page Counter Test Mode ((CSRA[MODE] = 1) and (CSRB[TEST] = 6)), asserting this bit will decrement the Page Counter in the Page Count Register.&nbsp; This magic test mode is write-only.</p>
</td>
</tr>
</tbody>
</table>
</div>
<p>&nbsp;</p>
</div>

## Bus Address Register (BAR)

The Bus Address Register provides the virtual address of the DMA data.  This virtual address is translated to a physical address by the IO Bus Bridge (UBA).

The Bus Address Register is written under the following conditions:
1.  Cleared by issuing a Controller Clear (CSRA[INIT] = 1), or
2.  Cleared by issuing an IO Bridge Clear (UBACSR[INI] = 1), or
3.  Modified by a program write to the BAR register, or
4.  Incremented in every DMA mode after each DMA transaction.

The Bus Address Register is only word addressable.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/lp20/bar_reg_def.png"></p>
<p align="center">Bus Address Register (BAR)</p>

<div>
  <div align="center">
    <table border="1">
    <thead>
      <col width="51">
      <col width="79">
      <col width="41">
      <col width="855">
      <tr>
        <td style="border: 1pt solid windowtext;" colspan="4" align="center">
          <p><strong>Bus Address Register (BAR) &ndash; IO Address 775404</strong></p>
        </td>
      </tr>
      <tr>
        <td><p align="center"><strong>Bit(s)</strong></p></td>
        <td><p align="center"><strong>Mnemonic</strong></p></td>
        <td><p align="center"><strong>R/W</strong></p></td>
        <td><p align="center"><strong>Description</strong></p></td>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><p align="center">15:0</p></td>
        <td><p align="center">ADDR</p></td>
        <td><p align="center">R/W</p></td>
        <td><p>Bus Address</p></td>
      </tr>
    </tbody>
    </table>
  </div>
</div>

## Byte Count Register (BCTR)

The Byte Count Register controls the length of a DMA operation.  The twos-complement of the number of bytes to load is written into the BCTR.  Each DMA cycle increments the BCTR.  When the BCTR increments to zero, the DMA operation is complete.

The Byte Count Register is word addressable.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/lp20/bctr_reg_def.png"></p>
<p align="center">Byte Count Register (BCTR)</p>

<div>
  <div align="center">
    <table border="1">
    <thead>
      <col width="51">
      <col width="79">
      <col width="41">
      <col width="855">
      <tr>
        <td style="border: 1pt solid windowtext;" colspan="4" align="center">
          <p><strong>Byte Count Register (BCTR) &ndash; IO Address 775406</strong></p>
        </td>
      </tr>
      <tr>
        <td><p align="center"><strong>Bit(s)</strong></p></td>
        <td><p align="center"><strong>Mnemonic</strong></p></td>
        <td><p align="center"><strong>R/W</strong></p></td>
        <td><p align="center"><strong>Description</strong></p></td>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><p align="center">15:12</p></td>
        <td><p align="center">-</p></td>
        <td><p align="center">R</p></td>
        <td><p>Reserved</p></td>
      </tr>
      <tr>
        <td><p align="center">11:0</p></td>
        <td><p align="center">COUNT</p></td>
        <td><p align="center">R/W</p></td>
        <td><p>Byte Counter</p></td>
      </tr>
    </tbody>
    </table>
  </div>
</div>

## Page Count Register (PCTR)

The Page Count is loaded with a prescribed number of pages – presumably the number of pages in a box of fan-fold paper.  As each page is printed, the PCTR is decremented.  When the PCTR is decremented to zero, the Page Count Zero (CSRA[PCZ]) bit is asserted and an interrupt is generated.  Again, presumably to wake up the operator and change the paper.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/lp20/pctr_reg_def.png"></p>
<p align="center">Page Count Register (PCTR)</p>

The Page Count Register is word addressable.

<div>
  <div align="center">
    <table border="1">
    <thead>
      <col width="51">
      <col width="79">
      <col width="41">
      <col width="855">
      <tr>
        <td style="border: 1pt solid windowtext;" colspan="4" align="center">
          <p><strong>Page Count Register (PCTR) &ndash; IO Address 775410</strong></p>
        </td>
      </tr>
      <tr>
        <td><p align="center"><strong>Bit(s)</strong></p></td>
        <td><p align="center"><strong>Mnemonic</strong></p></td>
        <td><p align="center"><strong>R/W</strong></p></td>
        <td><p align="center"><strong>Description</strong></p></td>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><p align="center">15:12</p></td>
        <td><p align="center">-</p></td>
        <td><p align="center">R</p></td>
        <td><p>Reserved</p></td>
      </tr>
      <tr>
        <td><p align="center">11:0</p></td>
        <td><p align="center">COUNT</p></td>
        <td><p align="center">R/W</p></td>
        <td><p>Page Counter</p></td>
      </tr>
    </tbody>
    </table>
  </div>
</div>

## RAM Data Register (RAMD)

The RAM Data Register is written under the following conditions:
1.  Program write to the RAMD register, or
2.  DMA read in Load RAM Mode (CSRA[MODE] = 3)

The RAM Address Register is modified under the following conditions:
1.  Cleared by issuing a Go Command (CSRA[GO] = 1) in Load RAM Mode (CSRA[MODE] = 3)
2.  Cleared by issuing a Controller Clear (CSRA[INIT] = 1), or
3.  Cleared by issuing an IO Bridge Clear (UBACSR[INI] = 1), or
4.  Modified by a write to the CBUF register, or
5.  Modified by a DMA write in Print Mode (CSRA[MODE] = 0), or
6.  Modified by a DMA write in Test Mode (CSRA[MODE] = 1), or
7.  Incremented in Load RAM Mode (CSRA[MODE] = 3) after each DMA transaction.

The RAM Data Register is word addressable.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/lp20/ramd_reg_def.png"></p>
<p align="center">RAM Data Register (RAMD)</p>

<div>
  <div align="center">
    <table border="1">
    <thead>
      <col width="51">
      <col width="79">
      <col width="41">
      <col width="855">
      <tr>
        <td style="border: 1pt solid windowtext;" colspan="4" align="center">
          <p><strong>RAM Data Register (RAMD) &ndash; IO Address 775412</strong></p>
        </td>
      </tr>
      <tr>
        <td><p align="center"><strong>Bit(s)</strong></p></td>
        <td><p align="center"><strong>Mnemonic</strong></p></td>
        <td><p align="center"><strong>R/W</strong></p></td>
        <td><p align="center"><strong>Description</strong></p></td>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><p align="center">15:13</p></td>
        <td><p align="center">-</p></td>
        <td><p align="center">R</p></td>
        <td><p>Reserved</p></td>
      </tr>
      <tr>
        <td><p align="center">12</p></td>
        <td><p align="center">RAP</p></td>
        <td><p align="center">R/W</p></td>
        <td><p>RAM Parity</p></td>
      </tr>
      <tr>
        <td><p align="center">11</p></td>
        <td><p align="center">INT</p></td>
        <td><p align="center">R/W</p></td>
        <td>
           <p>Interrupt Bit</p>
           <p>When asserted, causes the controller to generate an interrupt to the processor instead of generating a data strobe to the line printer.</p>
        </td>
      </tr>
      <tr>
        <td><p align="center">10</p></td>
        <td><p align="center">DEL</p></td>
        <td><p align="center">R/W</p></td>
        <td>
          <p>Delimiter Bit</p>
          <p>When asserted causes the current and next printer data characters to be taken from the Translation RAM (RAMD) instead of the character buffer (CBUF).</p>
         </td>
      </tr>
      <tr>
        <td><p align="center">9</p></td>
        <td><p align="center">TRAN</p></td>
        <td><p align="center">R/W</p></td>
        <td>
          <p>Translate Bit</p>
          <p>When asserted causes the character in RAM be sent to the printer otherwise the character in the character buffer is sent to the printer. </p>
        </td>
      </tr>
      <tr>
        <td><p align="center">8</p></td>
        <td><p align="center">PI</p></td>
        <td><p align="center">R/W</p></td>
        <td>
          <p>Paper Instruction Bit</p>
          <p>When asserted causes the printer to interpret the character as a carriage control character rather than data to be printed.</p>
        </td>
      </tr>
      <tr>
        <td><p align="center">7:0</p></td>
        <td><p align="center">DATA</p></td>
        <td><p align="center">R/W</p></td>
        <td><p>RAM Data</p></td>
      </tr>
    </tbody>
    </table>
  </div>
</div>

## Column Counter Register (CCTR) / Character Buffer Register (CBUF)

The column counter is normally used by the DEC LP20 to implement tab characters.  When a tab character is found, the LP20 replaces the tab character with a sequence of 1 to 8 spaces.  Similarly, the LP20 also causes the printer to wrap text to the next line after column 132.

The Character Buffer Register is written under the following conditions:
1.  Cleared by issuing a Controller Clear (CSRA[INIT] = 1), or
2.  Cleared by issuing an IO Bridge Clear (UBACSR[INI] = 1), or
3.  Modified by a program write to the CBUF register, or
4.  Modified by a DMA write in Print Mode (CSRA[MODE] = 0), or
5.  Modified by a DMA write in Test Mode (CSRA[MODE] = 1), or
6.  Modified by a DMA write in Load DVFU Mode (CSRA[MODE] = 2).

The Column Counter Register altered when loading Translation RAM via DMA.

The Column Counter Register and Character Buffer Register are byte addressable.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/lp20/cctr_cbuf_reg_def.png"></p>
<p align="center">Column Counter Register (CCTR) / Character Buffer Register (CBUF)</p>

<div>
  <div align="center">
    <table border="1">
    <thead>
      <col width="51">
      <col width="79">
      <col width="41">
      <col width="855">
      <tr>
        <td style="border: 1pt solid windowtext;" colspan="4" align="center">
          <p><strong>CCTR and CBUF Register</strong></p>
          <p><strong>Column Counter Register (CCTR) – IO Address 775414</strong></p>
          <p><strong>Character Buffer Register (CBUF) – IO Address 775415</strong></p>
        </td>
      </tr>
      <tr>
        <td><p align="center"><strong>Bit(s)</strong></p></td>
        <td><p align="center"><strong>Mnemonic</strong></p></td>
        <td><p align="center"><strong>R/W</strong></p></td>
        <td><p align="center"><strong>Description</strong></p></td>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><p align="center">15:8</p></td>
        <td><p align="center">CCTR</p></td>
        <td><p align="center">R/W</p></td>
        <td><p>Column Counter</p></td>
      </tr>
      <tr>
        <td><p align="center">7:0</p></td>
        <td><p align="center">CBUF</p></td>
        <td><p align="center">R/W</p></td>
        <td><p>Character Buffer</p></td>
      </tr>
    </tbody>
    </table>
  </div>
</div>

## Checksum Register (CKSM) / Printer Data Register (PDAT)

The Checksum Register is used to verify the integrity of DMA transfers.  The Checksum Register is set to zero when the DMA operation starts and the register accumulates the data bytes during the DMA operation. When the DMA operation has completed, the checksum is reported in this register.

The Checksum Register and Printer Data Register are byte addressable.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/lp20/cksm_pdat_reg_def.png"></p>
<p align="center">Printer Data Register (PDAT) / Checksum Register (CKSM)</p>

<div>
  <div align="center">
    <table border="1">
    <thead>
      <col width="51">
      <col width="79">
      <col width="41">
      <col width="855">
      <tr>
        <td style="border: 1pt solid windowtext;" colspan="4" align="center">
          <p><strong>PDAT and CKSM Register</strong></p>
          <p><strong>Printer Data Register (PDAT) – IO Address 775416</strong></p>
          <p><strong>Checksum Register (CKSM) – IO Address 775417</strong></p>
        </td>
      </tr>
      <tr>
        <td><p align="center"><strong>Bit(s)</strong></p></td>
        <td><p align="center"><strong>Mnemonic</strong></p></td>
        <td><p align="center"><strong>R/W</strong></p></td>
        <td><p align="center"><strong>Description</strong></p></td>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><p align="center">15:8</p></td>
        <td><p align="center">CKSM</p></td>
        <td><p align="center">R</p></td>
        <td><p>Checksum</p></td>
      </tr>
      <tr>
        <td><p align="center">7:0</p></td>
        <td><p align="center">PDAT</p></td>
        <td><p align="center">R</p></td>
        <td><p>Printer Data</p></td>
      </tr>
    </tbody>
    </table>
  </div>
</div>

# LP20 Interrupts

# LP20 Modes

The LP20 has four major modes: Print Mode, Test Mode, Load DAVFU Mode, and Load RAM Mode.  These modes are described in the following sections.

## Print Mode

The Print Mode is the normal mode of operation.

## Test Mode

In Test Mode, the print characters are not printed and the printer handshake lines are looped back to the LP20.  This mode behaves as-if the printer output was routed to the bit-bucket – even if a printer is not present.  Optionally other hardware tests are enabled for hardware testing.

These optional tests are described in the following sections.

### Normal Test Mode

In Normal Test Mode, no additional test modes are enabled.  As stated above, nothing is output to the printer.

### Demand Timeout Test Mode

The Demand Timeout Test Mode disables the handshake acknowledge from the printer.  This causes the printer interface to timeout and assert a Demand Timeout Error (CSRB[DTE]).

In the KS10 FPGA, the Demand Timeout Error is asserted while the unit is in Demand Timeout Test Mode.

### SSYN Timeout Test Mode

The SSYN Timeout Test Mode disables the DMA acknowledge from the memory subsystem.  This will cause the DMA controller to timeout and assert a IO Bus Time-out Error (CSRB[MSYN]).

### RAM Parity Test Mode

In RAM Parity Test Mode, the parity written to the RAM and the parity read from RAM are inverted.

A RAM parity error will occur if the RAM is written with the RAM Parity Test Mode in one state and the RAM is read with the RAM Parity Test Mode in other state.

### Memory Parity Test Mode

Memory parity is not implemented.  In Memory Parity Test Mode, every DMA access of memory will generate a Memory Parity Error (CSRB[MPE]).

### Line Printer Parity Test Mode

Line printer parity is not implemented.   In Line Printer Parity Test Mode, every printed character will generate a Line Printer Parity Error (CSRB[LPE]).

### Page Counter Test Mode

The Page Counter Test Mode allows the Page Counter hardware to be tested and is enabled by setting the controller into Test Mode (set CSRA[MODE[2:0]] = 2) and selecting the Page Counter Test Mode (CSRB[TEST[2:0]]) = 6).

In this mode, Page Counter is incremented every time a ‘1’ written to the Go Error bit in the CSRB (CRSB[GOE] = 1).

## Load DAVFU Mode

The Load DAVFU Mode allows the DAVFU to be updated via DMA.

## Load Translation RAM Mode

The Load RAM Mode allows the Translation RAM to be updated via DMA.
