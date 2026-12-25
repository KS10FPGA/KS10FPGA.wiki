

<h1>The Timing Control Unit (TCU)</h1>

<p>
  The Digital Pathways Timing Control Unit (TCU-l50) is a self supporting
  time keeper designed to operate in a UBA slot of the KS10 processor.
</p>

<p>
  The Timing Control Unit can provide you with the following timing
  information:
  <ol>
    <li>Year, Month, and Days</li>
    <li>Hours and Minutes</li>
    <li>Second</li>
    <li>System Status</li>
  </ol>
</p>

<p>
  The TCU is programmed by simple commands from the host computer. These
  command initialize the YYYY, MM, DD, HH, MM, and SS data fields from
  the host computer.
</p>

<h2>TCU: The Timing Controller Unit Register Set</h2>

<table border="1" align="center">
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="800">
    <tr>
      <td colspan="4" align="center"><b>TCU: Register Summary</b></td>
    </tr> 
    <tr>
      <th>Register Offset</th>
      <th>Register Name</th>
      <th>Access</th>
      <th>Register Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>3760770</td>
      <td><a href="Timing-Control-Unit-%28TCU%29/#tcu-the-year-month-and-day-control">Year, Month, and Day</a></td>
      <td>36-bit word<br>(R/W)</td>
      <td align="left">Year, Month, and Day Register</td>
    </tr>
    <tr align="center">
      <td>3760772</td>
      <td><a href="Timing-Control-Unit-%28TCU%29/#tcu-the-hours-and-minutes-control">Hour and Minute</a></td>
      <td>36-bit word<br>(R/W)</td>
      <td align="left">Hour and Minute Register</td>
    </tr>
    <tr align="center">
      <td>3760774</td>
      <td><a href="Timing-Control-Unit-%28TCU%29/#tcu-the-seconds-control">Seconds</a></td>
      <td>36-bit word<br>(R/W)</td>
      <td align="left">Seconds Register</td>
    </tr>
    <tr align="center">
      <td>3760776</td>
      <td><a href="Timing-Control-Unit-%28TCU%29/#tcu-status-register">Status</a></td>
      <td>36-bit word<br>(R)</td>
      <td align="left">Status Register</td>
    </tr>
  </tbody>
</table>

<h2>TCU: The Year, Month, and Day Control</h2>

<p>
  This register contains the year, month, and day of the time.
</p>

<p align="center">
  <img width="404" height="44" alt="tcuYYYYMMDD" src="https://github.com/user-attachments/assets/08ca046e-6a33-4577-94b4-d466b52b2694" /><br>
  <b>TCU: The Year, Month, and Day control</b>
</p>

<table border="1" align="center">
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="800">
    <tr>
      <td colspan="4" align="center"><b>TCU: Year, Month, and Day – IO Address 3760770</b></td>
    </tr>
    <tr align="center">
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>15-9</td>
      <td>Year</td>
      <td>R/W</td>
      <td align="left">
        <p>Year</p>
        <p>Year is asserted when data is written to this register.</p>
        <p>Year is negated when the Unibus 3 is reset.</li>
      </td>
    </tr>
    <tr align="center">
      <td>8-5</td>
      <td>Month</td>
      <td>R/W</td>
      <td align="left">
        <p>Month</p>
        <p>Month is asserted when data is written to this register</p>
        <p>Month is negated when the Unibus 3 is reset</p>
      </td>
    </tr>
    <tr align="center">
      <td>4-0</td>
      <td>Day</td>
      <td>R/W</td>
      <td align="left">
        <p>Day</p>
        <p>Day is asserted when data is written to this register</p>
        <p>Day is negated when the Unibus 3 is reset</p>
      </td>
    </tr>
  </tbody>
</table>

<h2>TCU: The Hours and Minutes Control</h2>

<p>
  This register contains the hour and minute of the time.
</p>

<p align="center">
  <img width="404" height="44" alt="tcuHHMM" src="https://github.com/user-attachments/assets/d3610d40-b0c2-45d7-a1e0-e971fa435b9b" /><br>
  <b>TCU: The Hour and Minutes Control</b>
</p>

<table border="1" align="center">
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="800">
    <tr>
      <td colspan="4" align="center"><b>TCU: Hours and Minutes– IO Address 3760772</b></td>
    </tr>
    <tr align="center">
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>15-13</td>
      <td>-</td>
      <td>R</td>
      <td align="left">
        <p>Always read as zero</p>
      </td>
    </tr>
    <tr align="center">
      <td>12-8</td>
      <td>Hour</td>
      <td>R/W</td>
      <td align="left">
        <p>Hour</p>
        <p>Hour is asserted when data is written to this register.</p>
        <p>Hour is negated when the Unibus 3 is reset.</li>
      </td>
    </tr>
    <tr align="center">
      <td>7-6</td>
      <td>-</td>
      <td>R</td>
      <td align="left">
        <p>Always read as zero</p>
      </td>
    </tr>
    <tr align="center">
      <td>5-0</td>
      <td>Minutes</td>
      <td>R/W</td>
      <td align="left">
        <p>Day</p>
        <p>Minutes is asserted when data is written to this register</p>
        <p>Minutes is negated when the Unibus 3 is reset</p>
      </td>
    </tr>
  </tbody>
</table>

<h2>TCU: The Seconds Control</h2>

<p>
  This register contains the seconds of the time.
</p>

<p align="center">
  <img width="404" height="44" alt="tcuSS" src="https://github.com/user-attachments/assets/84c91f11-ad15-46fc-a893-31d1a2388b59" /><br>
  <b>TCU: The Seconds Control</b>
</p>

<table border="1" align="center">
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="800">
    <tr>
      <td colspan="4" align="center"><b>TCU: Seconds – IO Address 3760774</b></td>
    </tr>
    <tr align="center">
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>15-6</td>
      <td>-</td>
      <td>R</td>
      <td align="left">
        <p>Always read as zero</p>
      </td>
    </tr>
    <tr align="center">
      <td>5-0</td>
      <td>Seconds</td>
      <td>R/W</td>
      <td align="left">
        <p>Seconds</p>
        <p>Seconds is asserted when data is written to this register</p>
        <p>Seconds is negated when the K10 Unibus 3 is reset</p>
      </td>
    </tr>
  </tbody>
</table>

<h2>TCU: Status Register</h2>

<p>
  The status register returns the register status of all of the various registers.
</p>

<p align="center">
  <img width="404" height="44" alt="tcuSTATUS" src="https://github.com/user-attachments/assets/2232046a-1100-4a4d-afac-5ab5ba6a0444" /><br>
  <b>TCU: Status</b>
</p>

<table border="1" align="center">
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="800">
    <tr>
      <td colspan="4" align="center"><b>TCU: Status – IO Address 3760776</b></td>
    </tr>
    <tr align="center">
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>15</td>
      <td>Fast Clock<br>YYYYMMDD</td>
      <td>R</td>
      <td align="left">
        <p>Fast Clock YYYYMMDD</p>
        <p>Fast Clock is never asserted</p>
      </td>
    </tr>
    <tr align="center">
      <td>14</td>
      <td>Fast Clock HHMM</td>
      <td>R</td>
      <td align="left">
        <p>Fast Clock HHMM</p>
        <p>Fast Clock is never asserted</p>
      </td>
    </tr>
    <tr align="center">
      <td>13-8</td>
      <td>-</td>
      <td>R</td>
      <td align="left">
        <p>Always read as zero</p>
      </td>
    </tr>
    <tr align="center">
      <td>7</td>
      <td>Ready</td>
      <td>R</td>
      <td align="left">
        <p>Ready</p>
        <p>Ready is always asserted</p>
      </td>
    </tr>
    <tr align="center">
      <td>6-0</td>
      <td>-</td>
      <td>R</td>
      <td align="left">
        <p>Always read as zero</p>
      </td>
    </tr>
  </tbody>
</table>