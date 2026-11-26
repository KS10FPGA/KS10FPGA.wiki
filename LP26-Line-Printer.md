<!--
Copyright 2023 Rob Doyle
SPDX-License-Identifier: GPL-2.0
-->

<h1>LP: LP26 Printer</h1>

<p>
  The LP26 was a DEC badged Dataproducts B600 printer. Quoting the
  service manual:
</p>

<p>
  "B-series printers are general purpose, continuous steel band,
  solid font impact printers designed as output devices for use with
  electronic information processing systems such as data
  communications/data entry terminals and dedicated minicomputer-based
  systems where reliable operation in a medium duty cycle environment
  is required.
  They are designed to provide a throughput of 300 or 600 lines per
  minute in a typical printing application, using a 64-character ASCII
  character set."
</p>

<p>
  The LP26 (and the LP20 interface) provided support for both
  Tape Controlled  Vertical Format Units and the newer Direct
  Access Vertical Format Units.
</p>

<h2>LP: LP26 Characteristics</h2>

<p>The LP26 Printer has the following characteristics:</p>

<table border="1" align="center">
  <thead>
    <col width="350">
    <col width="350">
    <col width="400">
    <tr>
      <td colspan="3"><p align="center"><b>LP: LP26 Characteristics</b></p></td>
    </tr>
    <tr>
      <th>Item</th>
      <th>Specification</th>
      <th>Remarks</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Print Speed</td>
      <td>600 Lines Per Minute</td>
      <td></td>
    </tr>
    <tr>
      <td>Character Set</td>
      <td>64 or 96 Character Uppercase ASCII</td>
      <td></td>
    </tr>
    <tr>
      <td>Printable Columns</td>
      <td>132 Standard</td>
      <td>136 Optional</td>
    </tr>
    <tr>
      <td>Maximum Form Length</td>
      <td>143 Lines</td>
      <td></td>
    </tr>
    <tr>
      <td>Horizontal Characters per Inch</td>
      <td>10 Charcters per Inch (CPI)</td>
      <td>15 CPI optional</td>
    </tr>
    <tr>
      <td>Vertical Lines per Inch</td>
      <td>6 or 8 Lines per Inch (LPI)</td>
      <td></td>
    </tr>
    <tr>
      <td>Vertical Format Unit</td>
      <td>
        <p>Tape Controlled Vertical Format Unit (TCVFU)</p>
        <p>Direct Acess Vertical Format Unit (DAVFU)</td>
      <td>Maximum 12 Forms</td>
    </tr>
    <tr>
      <td>Interface</td>
      <td>8-bit parallel with handshaking
        <ul>
          <li>Data[7:0]</li>
          <li>Demand</li>
          <li>Ready</li>
          <li>Strobe</li>
        </ul>
      </td>
      <td></td>
    </tr>
    <tr>
      <td>Print Method</td>
      <td>Impact</td>
      <td></td>
    </tr>
    <tr>
      <td>Manufacturer Info</td>
      <td>Dataproducts B600</td>
      <td></td>
    </tr>

  </tbody>
</table>

<p>A photo of a Data Products B600 (LP26) is shown below:</p>

<p align="center">
  <img src="images/lp26/lp26.png"><br>
  <b>LP: LP26 Printer Photo</b>
</p>

<h2>LP: LP26 Vertical Format Units</h2>

<h3>LP: LP26 Tape Controlled Vertical Format Unit (TCVFU)</h3>

<p>
  The Tape Controlled Vertical Format Unit used a Punched Paper Tape to
  set the vertical formatting. The TCVFU was re-programmed by swapping
  the tape.
  In the LP26, the vertical formatting data was from read from tape
  optically and processed digitally.
</p>

<h3>LP: LP26 Direct Access Vertical Format Unit (DAVFU)</h3>

<p>
  The DAVFU was fully write-only software programmable. Like the
  the TCVFU, the DAVFU supported 144 lines and 12 channels.
</p>

<h4>LP: LP26 DAVFU Loading</h4>

<p>
  Data is loaded into the DAVFU started with a Start Load Code,
  a sequence of data bytes, followed by a Stop Load Code.
  The DAVFU programming works on 12-bit words, so two bytes of data
  are required to create a single DAVFU word.
  Data is loaded into the DAVFU, low byte first followed by the high byte.
  Only the six LSBs from each word are used.
  As the DAVFU is loaded with data, the VFU keeps track of the
  number of lines on the page.
  Any attempt to overrun the page size will result in the printer going
  OFFLINE and indicating that the DAVFU is no longer ready
  (CSRA[DAVFU] = 0).
  This is tested by the printer diagnostics DSLPA Test 114.
</p>

<h5>LP: LP26 DAVFU Start Load Codes</h5>

<p>
  The DVFU Start Load Code of 154 (octal) with the PI line asserted
  initiates the DVFU memory load routine using 6 LPI as the line spacing,
  regardless of the current printer line spacing.
</p>

<p>
  The DVFU Start Load Code of 155 (octal) with the PI line asserted
  initiates the DVFU memory load routine using 8 LPI as the line
  spacing, regardless of the current printer line spacing.
</p>

<p>
  The DVFU Start Load Code of 156 (octal) with the PI line asserted
  initiates the DVFU memory load routine using the current printer
  line spacing as the DVFU line spacing.
</p>

<p>
  Note: When the DVFU is being loaded, the data bits transferred to
  the printer are munged as follows:
</p>

<p align="center">
  <img src="images/lp26/data_mung.png"><br>
  <b>LP: LP26 Printer Data Munging</b>
</p>

<p>
  Note: Not only are the bits munged, the bits are renumbered from
  [7:0] to [8:1] at the printer interface.
</p>

<p>
  Because the MSB of the data is used to set the PI bit, the apparent
  start codes as seen by the KS10 software are 354, 355, and 356 and
  these are the values you will see in the Diagnostics and in the
  Monitor software.
</p>

<h5>LP: LP26 DAVFU Stop Load Codes</h5>

<p>
  The DVFU Stop Load Code of 157 (octal) with the PI line asserted
  terminates the DVFU memory load routine. Per all the reasons described
  in the previous section, the apparent Stop Code is 357 (octal).
</p>

<h4>LP: LP26 DAVFU Use</h4>

<p>
  The DAVFU can generate absolute page motion (go directly to a
  position on the paper) or relative page motion (slew some lines
  down on the page).
</p>

<p>These are described in the following sections:</p>

<h5>LP: LP26 DAVFU Absolute Motion (Channel Codes)</h5>

<p>
  In this mode, the DAVFU moves directly to the next line in the
  form having the specified channel number.
  This occurs when the RAMD[PI] bit is asserted, and data bit-5 of
  the data (SLEW) is not asserted.
  Under these conditions, the four least significant bits of the
  data specify the DVFU channel number.
  The DVFU moves the paper downward, on line at a time, until the
  associated channel is found.
  The channel number must be between 1 and 12 otherwise an error
  condition exists.
</p>

<table border="1" align="center">
  <thead>
    <col width="100">
    <col width="60">
    <col width="60">
    <col width="60">
    <col width="60">
    <col width="60">
    <col width="60">
    <col width="60">
    <col width="60">
    <col width="60">
    <col width="100">
    <tr>
      <td colspan="11"><p align="center"><b>LP: LP26 Absolute Motion Commands</b></p></td>
    </tr>
    <tr>
      <th rowspan="2"><b>Code<br>Octal</th>
      <th rowspan="2"><b>PI</th>
      <th colspan="8"><b>Data Bits</th>
      <th rowspan="2"><b>Lines<br>Slewed</th>
    </tr>
    <tr align="center">
      <td><b>8</b></td>
      <td><b>7</b></td>
      <td><b>6</b></td>
      <td><b>5</b></td>
      <td><b>4</b></td>
      <td><b>3</b></td>
      <td><b>2</b></td>
      <td><b>1</b></td>
    </tr>
  </thead>
  <tr align="center">
    <td>000</td>
    <td>1</td>
    <td>x</td>
    <td>x</td>
    <td>x</td>
    <td>0</td>
    <td>0</td>
    <td>0</td>
    <td>0</td>
    <td>0</td>
    <td>1</td>
  </tr>
  <tr align="center">
    <td>001</td>
    <td>1</td>
    <td>x</td>
    <td>x</td>
    <td>x</td>
    <td>0</td>
    <td>0</td>
    <td>0</td>
    <td>0</td>
    <td>1</td>
    <td>2</td>
  </tr>
  <tr align="center">
    <td>002</td>
    <td>1</td>
    <td>x</td>
    <td>x</td>
    <td>x</td>
    <td>0</td>
    <td>0</td>
    <td>0</td>
    <td>1</td>
    <td>0</td>
    <td>3</td>
  </tr>
  <tr align="center">
    <td>003</td>
    <td>1</td>
    <td>x</td>
    <td>x</td>
    <td>x</td>
    <td>0</td>
    <td>0</td>
    <td>0</td>
    <td>1</td>
    <td>1</td>
    <td>4</td>
  </tr>
  <tr align="center">
    <td>004</td>
    <td>1</td>
    <td>x</td>
    <td>x</td>
    <td>x</td>
    <td>0</td>
    <td>0</td>
    <td>1</td>
    <td>0</td>
    <td>0</td>
    <td>5</td>
  </tr>
  <tr align="center">
    <td>005</td>
    <td>1</td>
    <td>x</td>
    <td>x</td>
    <td>x</td>
    <td>0</td>
    <td>0</td>
    <td>1</td>
    <td>0</td>
    <td>1</td>
    <td>6</td>
  </tr>
  <tr align="center">
    <td>006</td>
    <td>1</td>
    <td>x</td>
    <td>x</td>
    <td>x</td>
    <td>0</td>
    <td>0</td>
    <td>1</td>
    <td>1</td>
    <td>0</td>
    <td>7</td>
  </tr>
  <tr align="center">
    <td>007</td>
    <td>1</td>
    <td>x</td>
    <td>x</td>
    <td>x</td>
    <td>0</td>
    <td>0</td>
    <td>1</td>
    <td>1</td>
    <td>1</td>
    <td>8</td>
  </tr>
  <tr align="center">
    <td>010</td>
    <td>1</td>
    <td>x</td>
    <td>x</td>
    <td>x</td>
    <td>0</td>
    <td>1</td>
    <td>0</td>
    <td>0</td>
    <td>0</td>
    <td>9</td>
  </tr>
  <tr align="center">
    <td>011</td>
    <td>1</td>
    <td>x</td>
    <td>x</td>
    <td>x</td>
    <td>0</td>
    <td>1</td>
    <td>0</td>
    <td>0</td>
    <td>1</td>
    <td>10</td>
  </tr>
  <tr align="center">
    <td>012</td>
    <td>1</td>
    <td>x</td>
    <td>x</td>
    <td>x</td>
    <td>0</td>
    <td>1</td>
    <td>0</td>
    <td>1</td>
    <td>0</td>
    <td>11</td>
  </tr>
  <tr align="center">
    <td>013</td>
    <td>1</td>
    <td>x</td>
    <td>x</td>
    <td>x</td>
    <td>0</td>
    <td>1</td>
    <td>0</td>
    <td>1</td>
    <td>1</td>
    <td>12</td>
  </tr>
  <tr align="center">
    <td>014</td>
    <td>1</td>
    <td>x</td>
    <td>x</td>
    <td>x</td>
    <td>0</td>
    <td>1</td>
    <td>1</td>
    <td>0</td>
    <td>0</td>
    <td>13*</td>
  </tr>
  <tr align="center">
    <td>015</td>
    <td>1</td>
    <td>x</td>
    <td>x</td>
    <td>x</td>
    <td>0</td>
    <td>1</td>
    <td>1</td>
    <td>0</td>
    <td>1</td>
    <td>14*</td>
  </tr>
  <tr align="center">
    <td>016</td>
    <td>1</td>
    <td>x</td>
    <td>x</td>
    <td>x</td>
    <td>0</td>
    <td>1</td>
    <td>1</td>
    <td>1</td>
    <td>0</td>
    <td>15*</td>
  </tr>
  <tr align="center">
    <td>017</td>
    <td>1</td>
    <td>x</td>
    <td>x</td>
    <td>x</td>
    <td>0</td>
    <td>1</td>
    <td>1</td>
    <td>1</td>
    <td>1</td>
    <td>16*</td>
  </tr>
</table>

<p>
  *Note: This setting is invalid. Using this setting will result
  in the Printer going OFFLINE and indicating DAVFU not ready
  (CSRA[VFURDY] = '0')
</p>

<p>
  Channel commands move perform the vertical motion before printing
  the buffer.
</p>

<h5>LP: LP26 DAVFU Relative Motion (Slew)</h5>

<p>
  Another method of moving paper using the PI line results in vertical
  slews of a specified number of lines within the form, relative to the
  current print line.
</p>

<p>
  This occurs when the RAMD[PI] bit is asserted, and data bit-5 of the
  data (SLEW) is asserted.
</p>

<p>
  Under these conditions, the four least significant bits of the
  data specify the number of lines to slew relative to the current
  line on the paper.
  This relative motion will occur even the DAVFU is un-programmed.
  The channel numbers are decoded as follows:
</p>

<table border="1" align="center">
  <thead>
    <col width="100">
    <col width="60">
    <col width="60">
    <col width="60">
    <col width="60">
    <col width="60">
    <col width="60">
    <col width="60">
    <col width="60">
    <col width="60">
    <col width="100">
    <tr>
      <td colspan="11"><p align="center"><b>LP: LP26 Slew Commands</b></p></td>
    </tr>
    <tr>
      <th rowspan="2">Code<br>Octal</th>
      <th rowspan="2">PI</th>
      <th colspan="8">Data Bits</th>
      <th rowspan="2">Channel</th>
    </tr>
    <tr align="center">
      <td><b>8</b></td>
      <td><b>7</b></td>
      <td><b>6</b></td>
      <td><b>5</b></td>
      <td><b>4</b></td>
      <td><b>3</b></td>
      <td><b>2</b></td>
      <td><b>1</b></td>
    </tr>
  </thead>
  <tr align="center">
    <td>000</td>
    <td>1</td>
    <td>x</td>
    <td>x</td>
    <td>x</td>
    <td>1</td>
    <td>0</td>
    <td>0</td>
    <td>0</td>
    <td>0</td>
    <td>0 (CR)*</td>
  </tr>
  <tr align="center">
    <td>001</td>
    <td>1</td>
    <td>x</td>
    <td>x</td>
    <td>x</td>
    <td>1</td>
    <td>0</td>
    <td>0</td>
    <td>0</td>
    <td>1</td>
    <td>1</td>
  </tr>
  <tr align="center">
    <td>002</td>
    <td>1</td>
    <td>x</td>
    <td>x</td>
    <td>x</td>
    <td>1</td>
    <td>0</td>
    <td>0</td>
    <td>1</td>
    <td>0</td>
    <td>2</td>
  </tr>
  <tr align="center">
    <td>003</td>
    <td>1</td>
    <td>x</td>
    <td>x</td>
    <td>x</td>
    <td>1</td>
    <td>0</td>
    <td>0</td>
    <td>1</td>
    <td>1</td>
    <td>3</td>
  </tr>
  <tr align="center">
    <td>004</td>
    <td>1</td>
    <td>x</td>
    <td>x</td>
    <td>x</td>
    <td>1</td>
    <td>0</td>
    <td>1</td>
    <td>0</td>
    <td>0</td>
    <td>4</td>
  </tr>
  <tr align="center">
    <td>005</td>
    <td>1</td>
    <td>x</td>
    <td>x</td>
    <td>x</td>
    <td>1</td>
    <td>0</td>
    <td>1</td>
    <td>0</td>
    <td>1</td>
    <td>5</td>
  </tr>
  <tr align="center">
    <td>006</td>
    <td>1</td>
    <td>x</td>
    <td>x</td>
    <td>x</td>
    <td>1</td>
    <td>0</td>
    <td>1</td>
    <td>1</td>
    <td>0</td>
    <td>6</td>
  </tr>
  <tr align="center">
    <td>007</td>
    <td>1</td>
    <td>x</td>
    <td>x</td>
    <td>x</td>
    <td>1</td>
    <td>0</td>
    <td>1</td>
    <td>1</td>
    <td>1</td>
    <td>7</td>
  </tr>
  <tr align="center">
    <td>010</td>
    <td>1</td>
    <td>x</td>
    <td>x</td>
    <td>x</td>
    <td>1</td>
    <td>1</td>
    <td>0</td>
    <td>0</td>
    <td>0</td>
    <td>8</td>
  </tr>
  <tr align="center">
    <td>011</td>
    <td>1</td>
    <td>x</td>
    <td>x</td>
    <td>x</td>
    <td>1</td>
    <td>1</td>
    <td>0</td>
    <td>0</td>
    <td>1</td>
    <td>9</td>
  </tr>
  <tr align="center">
    <td>012</td>
    <td>1</td>
    <td>x</td>
    <td>x</td>
    <td>x</td>
    <td>1</td>
    <td>1</td>
    <td>0</td>
    <td>1</td>
    <td>0</td>
    <td>10</td>
  </tr>
  <tr align="center">
    <td>013</td>
    <td>1</td>
    <td>x</td>
    <td>x</td>
    <td>x</td>
    <td>1</td>
    <td>1</td>
    <td>0</td>
    <td>1</td>
    <td>1</td>
    <td>11</td>
  </tr>
  <tr align="center">
    <td>014</td>
    <td>1</td>
    <td>x</td>
    <td>x</td>
    <td>x</td>
    <td>1</td>
    <td>1</td>
    <td>1</td>
    <td>0</td>
    <td>0</td>
    <td>12</td>
  </tr>
  <tr align="center">
    <td>015</td>
    <td>1</td>
    <td>x</td>
    <td>x</td>
    <td>x</td>
    <td>1</td>
    <td>1</td>
    <td>1</td>
    <td>0</td>
    <td>1</td>
    <td>13</td>
  </tr>
  <tr align="center">
    <td>016</td>
    <td>1</td>
    <td>x</td>
    <td>x</td>
    <td>x</td>
    <td>1</td>
    <td>1</td>
    <td>1</td>
    <td>1</td>
    <td>0</td>
    <td>14</td>
  </tr>
  <tr align="center">
    <td>017</td>
    <td>1</td>
    <td>x</td>
    <td>x</td>
    <td>x</td>
    <td>1</td>
    <td>1</td>
    <td>1</td>
    <td>1</td>
    <td>1</td>
    <td>15</td>
  </tr>
</table>

<p>*Note: Treated as a Carriage Return.</p>

<h3>LP: LP26 Error Conditions</h3>

<p>
  ANSI compliant printers support up to 143 lines-per-page.
  Attempting to load more than 143 lines will result in the
  printer going off-line and asserting a not ready DAVFU status
  (CSRA[DAVFU] = 0) indication.
  This length is not arbitrary but is consistent with the ANSI
  standard and is tested by the DSLPA Diagnostic Test 112.
</p>

<p>
  The DAVFU memory can be cleared (and the DAVFU made "Not Ready") by
  any of the following methods:
  <ol>
    <li>Sending two Start Load Codes, or</li>
    <li>Sending a Start Load Code with no Stop Load Code, or</li>
    <li>Sending a Start Load Code followed immediately by a Stop Load Code
      with no data.
    </li>
  </ol>
</p>

