The Unibus Adapter Exerciser (UBE) is a device that is used to test the KS10 Unibus Adapter.

There is virtually no engineering information available for the UBE available. The information provided here is reverse engineered from the DSUBA
software and documentation.

<div>
  <div align="center">
    <table border="1">
      <thead>
        <col width="200">
        <col width="200">
        <col width="200">
        <col width="200">
        <tr>
          <td colspan="4"><p align="center"><strong>Unibus Adapter Exerciser Configuration</strong></p></td>
        </tr>
        <tr>
          <td><p align="center"><strong>Device</strong></p></td>
          <td><p align="center"><strong>Interrupt<br>(BR)</strong></p></td>
          <td><p align="center"><strong>Interrupt<br>Vector</strong></p></td>
          <td><p align="center"><strong>Base<br>Address</strong></p></td>
        </tr>
      </thead>
      <tr>
        <td><p align="center">UBE #1</p></td>
        <td><p align="center">Programmable</p></td>
        <td><p align="center">000510</p></td>
        <td><p align="center">770000</p></td>
      </tr>
      <tr>
        <td><p align="center">UBE #2</p></td>
        <td><p align="center">Programmable</p></td>
        <td><p align="center">000520</p></td>
        <td><p align="center">770020</p></td>
      </tr>
      <tr>
        <td><p align="center">UBE #3</p></td>
        <td><p align="center">Programmable</p></td>
        <td><p align="center">000530</p></td>
        <td><p align="center">770040</p></td>
      </tr>
      <tr>
        <td><p align="center">UBE #4</p></td>
        <td><p align="center">Programmable</p></td>
        <td><p align="center">000540</p></td>
        <td><p align="center">770060</p></td>
      </tr>
      <tr>
        <td><p align="center">UBE #5</p></td>
        <td><p align="center">Programmable</p></td>
        <td><p align="center">000550</p></td>
        <td><p align="center">770100</p></td>
      </tr>
      <tr>
        <td><p align="center">UBE #6</p></td>
        <td><p align="center">Programmable</p></td>
        <td><p align="center">000560</p></td>
        <td><p align="center">770120</p></td>
      </tr>
      <tr>
        <td><p align="center">UBE #7</p></td>
        <td><p align="center">Programmable</p></td>
        <td><p align="center">000570</p></td>
        <td><p align="center">770140</p></td>
      </tr>
      <tr>
        <td><p align="center">UBE #8</p></td>
        <td><p align="center">Programmable</p></td>
        <td><p align="center">000600</p></td>
        <td><p align="center">770160</p></td>
      </tr>
      <tr>
        <td><p align="center">UBE #9</p></td>
        <td><p align="center">Programmable</p></td>
        <td><p align="center">000610</p></td>
        <td><p align="center">770200</p></td>
      </tr>
      <tr>
        <td><p align="center">UBE #10</p></td>
        <td><p align="center">Programmable</p></td>
        <td><p align="center">000620</p></td>
        <td><p align="center">770220</p></td>
      </tr>
      <tr>
        <td><p align="center">UBE #11</p></td>
        <td><p align="center">Programmable</p></td>
        <td><p align="center">000630</p></td>
        <td><p align="center">770240</p></td>
      </tr>
      <tr>
        <td><p align="center">UBE #12</p></td>
        <td><p align="center">Programmable</p></td>
        <td><p align="center">000640</p></td>
        <td><p align="center">770260</p></td>
      </tr>
     </table>
  </div>
</div>

# UBE Interface Registers

These registers are visible to the KS10 processor

A summary of UBE interface registers is summarized below:

<div>
  <div align="center">
    <table border="1">
      <thead>
        <col width="200">
        <col width="100">
        <col width="100">
        <col width="350">
        <tr>
          <td colspan="5"><p align="center"><strong>UBE Register Summary</strong></p></td>
        </tr>
        <tr>
          <td><p align="center"><strong>IO Addr</strong></p></td>
          <td><p align="center"><strong>Register<br>Name</strong></p></td>
          <td><p align="center"><strong>Access</strong></p></td>
          <td><p align="center"><strong>Register Description</strong></p></td>
        </tr>
      </thead>
      <tr>
        <td><p align="center">Base + 0</p></td>
        <td><p align="center">UBEDB<br>UBEDB1</p></td>
        <td><p align="center">Byte (R/W)</p></td>
        <td><p>UBE Data Register</p></td>
      </tr>
      <tr>
        <td><p align="center">Base + 2</p></td>
        <td><p align="center">UBECC<br>UBECC1</p></td>
        <td><p align="center">Byte (R/W)</p></td>
        <td><p>UBE Cycle Count Register</p></td>
      </tr>
      <tr>
        <td><p align="center">Base + 4</p></td>
        <td><p align="center">UBEBA<br>UBEBA1</td>
        <td><p align="center">Byte (R/W)</td>
        <td><p>UBE Buffer Address Register</p></td>
      </tr>
      <tr>
        <td><p align="center">Base + 6</p></td>
        <td><p align="center">UBECSR1<br>UBEC1A</td>
        <td><p align="center">Byte (R/W)</td>
        <td><p>UBE Control/Status Register #1</p></td>
      </tr>
      <tr>
        <td><p align="center">Base + o10</p></td>
        <td><p align="center">UBECLR</td>
        <td><p align="center">Byte (R/W)</td>
        <td><p>UBE Clear Error Register</p></td>
      </tr>
      <tr>
        <td><p align="center">Base + o16</p></td>
        <td><p align="center">UBECSR2<br>UBEC1B</td>
        <td><p align="center">Byte (R/W)</td>
        <td><p>UBE Control/Status Register #2</p></td>
      </tr>
      <tr>
        <td><p align="center">770014</p></td>
        <td><p align="center">SIMGO</td>
        <td><p align="center">Byte (R/W)</td>
        <td><p>Simultaneous GO Register</p></td>
      </tr>
    </table>
  </div>
</div>
