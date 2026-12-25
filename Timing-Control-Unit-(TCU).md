<h1>The Timing Control Unit (TCU)</h1>

<p>
  The Digital Pathways Timing Control Unit (TCU-l50) is a self supporting
  time keeper designed to operate in a UBA slot of the KS10 processor.
</p>

<p>
  The Timing Control Unit can provide you with the following information:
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
<h2>The Timing Controller Unit Register Set</h2>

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
      <td>760770</td>
      <td><a href="TDU: YYYYMMDD Register">YYYYMMDD Register</a></td>
      <td>36-bit word<br>(R/W)</td>
      <td align="left">YYYYMMDD Register</td>
    </tr>
    <tr align="center">
      <td>763100</td>
      <td><a href="TDU: HHMM Register">HHMM Register</a></td>
      <td>36-bit word<br>(R/W)</td>
      <td align="left">HHMM Register</td>
    </tr>
    <tr align="center">
      <td>763101</td>
      <td><a href="TDU: SS Register">SS Register</a></td>
      <td>36-bit word<br>(R/W)</td>
      <td align="left">SS Register</td>
    </tr>
    <tr align="center">
      <td>763101</td>
      <td><a href="TDU Status Register">Status Register</a></td>
      <td>36-bit word<br>(R)</td>
      <td align="left">Status Register</td>
    </tr>
  </tbody>
</table>

<h3>The Year, Month, and Day Control</h3>
<h3>The Hours and Minutes Control</h3>

<p>
</p>

<h3>The Seconds Control</h3>

<p>
</p>

<h3>The Status Control</h3>

<p>
</p>
