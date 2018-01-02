The DUP11 Synchronous Serial Interface provides a relatively high speed (for the time) interface to other computers.

The DUP11 Verilog implementation is fully parameterized: the base IO address and the interrupt vector are controlled by module parameters. Two DUP11s could be instantiated and attached to the IO Bus Bridge (UBA) adapters - however only on DUP11 is currently instantiated in the code.

<div>
  <div align="center">
    <table border="1">
      <thead>
        <col width="200">
        <col width="200">
        <col width="200">
        <col width="200">
        <col width="200">
        <tr>
          <td colspan="5"><p align="center"><strong>DUP11 Configuration</strong></p></td>
        </tr>
        <tr>
          <td><p align="center"><strong>Device</strong></p></td>
          <td><p align="center"><strong>UBA</strong></p></td>
          <td><p align="center"><strong>Interrupt</strong></p></td>
          <td><p align="center"><strong>Interrupt<br>Vector</strong></p></td>
          <td><p align="center"><strong>Base<br>Address</strong></p></td>
        </tr>
      </thead>
      <tr>
        <td><p align="center">DUP11 #1</p></td>
        <td><p align="center">UBA 3</p></td>
        <td><p align="center">5</p></td>
        <td><p align="center">00560</p></td>
        <td><p align="center">760300</p></td>
      </tr>
      <tr>
        <td><p align="center">DUP11 #2</p></td>
        <td><p align="center">UBA 3</p></td>
        <td><p align="center">5</p></td>
        <td><p align="center">00600</p></td>
        <td><p align="center">760310</p></td>
      </tr>
     </table>
  </div>
</div>

# Synchronous Serial Protocols

## SDLC/ADCCP Protocol

## DDCMP/BISYNC Protocol

# DUP11 Registers

<div>
  <div align="center">
    <table border="1">
      <thead>
        <col width="100">
        <col width="100">
        <col width="100">
        <col width="100">
        <col width="600">
        <tr>
          <td colspan="5"><p align="center"><strong>DUP11 Register Summary</strong></p></td>
        </tr>
        <tr>
          <td><p align="center"><strong>IO Addr<br>(Dev 1)</strong></p></td>
          <td><p align="center"><strong>IO Addr<br>(Dev 2)</strong></p></td>
          <td><p align="center"><strong>Register<br>Name</strong></p></td>
          <td><p align="center"><strong>Access</strong></p></td>
          <td><p align="center"><strong>Register Description</strong></p></td>
        </tr>
      </thead>
      <tr>
        <td><p align="center">760300</p></td>
        <td><p align="center">760310</p></td>
        <td><p align="center">RXCSR</p></td>
        <td><p align="center">Byte (R/W)</p></td>
        <td><p>Receiver Control/Status Register</p></td>
      </tr>
      <tr>
        <td><p align="center">760302</p></td>
        <td><p align="center">760312</p></td>
        <td><p align="center">RXDBUF</td>
        <td><p align="center">Word (R/O)</td>
        <td><p>Receiver Buffer Register</p></td>
      </tr>
      <tr>
        <td><p align="center">760302</p></td>
        <td><p align="center">760312</p></td>
        <td><p align="center">PARCSR</p></td>
        <td><p align="center">Word (W/O)</p></td>
        <td><p>Parameter Control/Status Register</p></td>
      </tr>
      <tr>
        <td><p align="center">760304</p></td>
        <td><p align="center">760314</p></td>
        <td><p align="center">TXCSR</p></td>
        <td><p align="center">Byte (R/W)</p></td>
        <td><p>Transmitter Control/Status Register</p></td>
      </tr>
      <tr>
        <td><p align="center">760306</p></td>
        <td><p align="center">760316</p></td>
        <td><p align="center">TXDBUF</p></td>
        <td><p align="center">Byte (R/W)</p></td>
        <td><p>Transmitter Data Buffer</p></td>
      </tr>
    </table>
  </div>
</div>

## DUP11 Receiver Control/Status Register (RXCSR)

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
          <p><strong>DUP11 RX Control/Status Register (RXCSR) – IO Address 760300</strong></p>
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
        <td><p align="center">15</p></td>
        <td><p align="center">DSCA</p></td>
        <td><p align="center">R</p></td>
        <td>
           <p>Data Set Change A</p>
           <p>This bit is set when:</p>
           <ol>
             <li>Any transition on the Ring Indication Line (RXCSR[RI]), or</li>
             <li>Any transition on the Clear to Send Line (RXCSR[CTS]), or</li>
             <li>Configuration W5 is installed and any transition on the Data Carrier Detect Line (RXCSR[DCD]), or</li>
             <li>Configuration W5 is installed and any transition on the Data Set Ready Line (RXCSR[DSR]), or</li>
             <li>Configuration W5 is installed and any transition on the Secondary Received Data Line (RXCSR[SECRX]).</li>
           </ol>
           <p>This bit is cleared by:</p>
           <ol>
             <li>Controller Clear (TXCSR[INIT]), or</li>
             <li>IO Bridge Clear (UBACSR[INI] = 1), or</li>
             <li>fter this register, RXCSR, is read.</li>
           </ol>
           <p>If the Data Set Change interrupt is enabled (RXCSR[DSCIE] = 1), the assertion of this bit causes an 
              interrupt to the receiver vector.</p>
           <p>Writes ignored.</p>
           <p>Note: Configuration W5 is normally not installed.</p>
           <p>The manual entitled DUP11Bit Synchronous Interface Maintenance Manual (EK-DUP11-MM-003) says that
              "A positive transition on the Ring line greater than 10 ms” will set DSCA.  This statement is misleading
               if not incorrect.  Refer to Figure 4-31 for the schematic of the Ring Indication Line.  This circuit
               detects both rising and falling edges.  The DSDUA diagnostic Test 61 will fail if the circuit only
               detects rising edges.  The 10 millisecond debounce is not implemented."</p>
          </td>
      </tr>
      <tr>
        <td><p align="center">14</p></td>
        <td><p align="center">RI</p></td>
        <td><p align="center">R</p></td>
        <td>
           <p>Ring Indication</p>
           <p>This bit reflects the state of the modem Ring Indication modem signal</p>
           <p>Writes ignored.</p>
        </td>
      </tr>
      <tr>
        <td><p align="center">13</p></td>
        <td><p align="center">CTS</p></td>
        <td><p align="center">R</p></td>
        <td>
           <p>Clear To Send</p>
           <p>This bit reflects the state of the Clear to Send modem signal.</p>
           <p>Writes ignored.</p>
        </td>
      </tr>
      <tr>
        <td><p align="center">12</p></td>
        <td><p align="center">DCD</p></td>
        <td><p align="center">R</p></td>
        <td>
           <p>Data Carrier Detect</p>
           <p>This bit reflects the state of the Data Carrier Detect modem signal.</p>
           <p>Writes ignored.</p>
        </td>
      </tr>
      <tr>
        <td><p align="center">11</p></td>
        <td><p align="center">RXACT</p></td>
        <td><p align="center">R</p></td>
        <td>
           <p>Receiver Active</p>
           <p>This bit is set when:</p>
           <ol>
             <li>In SDLC or ADCCP mode (PARCSR[DECMD] = 0) and the first character of a message is received, or</li>
             <li>In DDCMP or BISYNC mode (PARCSR[DECMD] = 1) and the first character after the two SYNC symbols is 
                 received.</li>
           </ol>
           <p>This bit is cleared by:</p>
           <ol>
             <li>The Receive Enable (RXCSR[RXEN]) transitions to disabled, or</li>
             <li>In SDLC or ADCCP Mode (PARCSR[DECMD] = 0) and an ABORT sequence is received, or</li>
             <li>Controller Clear (TXCSR[INIT]), or</li>
             <li>IO Bridge Clear (UBACSR[INI] = 1).</li>
           </ol>
           <p>Writes ignored.</p>
        </td>
      </tr>
      <tr>
        <td><p align="center">10</p></td>
        <td><p align="center">SECRX</p></td>
        <td><p align="center">R</p></td>
        <td>
          <p>Secondary Received Data</p>
          <p>This bit would normally reflect the state of the Secondary Received Data modem signal.  The secondary
             receive data function is not implemented.  This bit is looped-back to the SECTX bit, therefore this
             bit reflects the state of the RXCSR[SECTX] bit.</p>
          <p>Writes ignored.</p>
        </td>
      </tr>
      <tr>
        <td><p align="center">9</p></td>
        <td><p align="center">DSR</p></td>
        <td><p align="center">R</p></td>
        <td>
          <p>Data Set Ready</p>
          <p>This bit reflects the state of the Data Set Ready modem signal.</p>
          <p>Writes ignored.</p>
        </td>
      </tr>
      <tr>
        <td><p align="center">8</p></td>
        <td><p align="center">STRSYN</p></td>
        <td><p align="center">R/W</p></td>
        <td>
          <p>Strip Sync/p>
          <p>Once the receiver is synchronized, any received characters that match the Sync Character (PARCSR[SYNADR])
             and are contiguous with the sync sequence are not presented to the program (i.e., the receiver done
             (RXCSR[RXDONE] will not be set).  This strips extra sync characters that may be present in the sync 
             sequence./p>
          <p>This bit is set by writing a 1.</p>
          <p>This bit is cleared by:</p>
           <ol>
             <li>Writing a 0, or</li>
             <li>Controller Clear (TXCSR[INIT]), or</li>
             <li>IO Bridge Clear (UBACSR[INI] = 1).</li>
           </ol>
          <p>Note: This bit is only used with the DDCMP and BISYNC protocols (PARCSR[DECMD] = 1).  Setting this
             bit in SDLC and ADCCP mode (PARCSR[DECMD] = 0)  will disable the receiver.</p>
        </td>
      </tr>
      <tr>
        <td><p align="center">7</p></td>
        <td><p align="center">RXDONE</p></td>
        <td><p align="center">R</p></td>
        <td>
          <p>Receive Done.</p>
          <p>This bit indicates that data is available in the Receiver Buffer Register (RXDBUF[RXDBUF]).</p>
          <p>This bit is set when:</p>
          <p></p>
           <ol>
             <li>The receiver is active (RXCSR[RXACT] = 1) and a character is transferred from the Receiver
               Shift Register into the Receiver Buffer (RXDBUF[RXDBUF]), or</li>
             <li>In SDLC/ADCCP mode and an Abort Sequence is received, or</li>
             <li>In DDCMP/BISYNC mode, and the Strip Sync bit is not set (RXCSR[STRSYN] = 0), and a SYN character
               is received immediately following the SYNC character.</li>
             <li></li>
           </ol>
          <p>This bit is cleared by:</p>
          <ol>
            <li>Reading the Receiver Buffer (RXDBUF[RXDBUF]), or</li>
            <li>Controller Clear (TXCSR[INIT]), or</li>
            <li>IO Bridge Clear (UBACSR[INI] = 1).</li>
          </ol>
          <p>Receiver Done is NOT set when a the Address Character is received and the receiver is configured
            for Secondary Station Mode  (PARCSR[SSM]  = 1).</p>
          <p>Writes ignored.</p>
        </td>
      </tr>
      <tr>
        <td><p align="center">6</p></td>
        <td><p align="center">RXIE</p></td>
        <td><p align="center">R/W</p></td>
        <td>
          <p>Receiver Interrupt Enable</p>
          <p>When this bit is asserted, an receiver interrupt is generated when the receiver has data (RXCSR[RXDONE] = 1).</p>
          <p>This bit is set by writing a 1.</p>
          <p>This bit is cleared by:</p>
           <ol>
             <li>Writing a 0, or</li>
             <li>Configuration W3 is installed and Controller Clear (TXCSR[INIT]), or</li>
             <li>Configuration W3 is installed and IO Bridge Clear (UBACSR[INI] = 1).</li>
           </ol>
        </td>
      </tr>
      <tr>
        <td><p align="center">5</p></td>
        <td><p align="center">DSCIE</p></td>
        <td><p align="center">R/W</p></td>
        <td>
          <p>Data Set Change Interrupt Enable</p>
          <p>When enabled causes a receiver interrupt request when the Data Set Change A (RXCSR[DSCA]) bit is set.</p>
          <p>This bit is set by writing a 1.</p>
          <p>This bit is cleared by:</p>
           <ol>
             <li>Writing a 0, or</li>
             <li>Configuration W3 is installed and Controller Clear (TXCSR[INIT]), or</li>
             <li>Configuration W3 is installed and IO Bridge Clear (UBACSR[INI] = 1).</li>
           </ol>
        </td>
      </tr>
      <tr>
        <td><p align="center">4</p></td>
        <td><p align="center">RXEN</p></td>
        <td><p align="center">R/W</p></td>
        <td>
          <p>Receiver Enable</p>
          <p>When initially set, this causes the receiver to search for the synchronization sequence irrespective of mode.
            Once synchronization has been attained, clearing this bit will asynchronously (to the receiver clock) reset
            the receiver state.</p>
          <p>This bit is set by writing a 1.</p>
          <p>This bit is cleared by:</p>
          <ol>
            <li>Writing a 0, or</li>
            <li>Configuration W3 is installed and Controller Clear (TXCSR[INIT]), or</li>
            <li>Configuration W3 is installed and IO Bridge Clear (UBACSR[INI] = 1).</li>
          </ol>
        </td>
      </tr>
      <tr>
        <td><p align="center">3</p></td>
        <td><p align="center">SECTX</p></td>
        <td><p align="center">R/W</p></td>
        <td>
          <p>Secondary Transmitted Data</p>
          <p>Secondary mode is selected by asserting PARCSR[SECMODE].  The secondary transmit data function is not implemented.
            It simply loops back to the Secondary Receiver Input.</p>
          <p>This bit is set by writing a ‘1’.</p>
          <p>This bit is cleared by:</p>
          <ol>
             <li>Writing a 0, or</li>
             <li>Configuration W3 is installed and Controller Clear (TXCSR[INIT]), or</li>
             <li>Configuration W3 is installed and IO Bridge Clear (UBACSR[INI] = 1).</li>
           </ol>
          <p>Note: Configuration W3 is normally installed.</p>
        </td>
      </tr>
      <tr>
        <td><p align="center">2</p></td>
        <td><p align="center">RTS</p></td>
        <td><p align="center">R/W</p></td>
        <td>
          <p>Request to Send</p>
          <p>This bit asserts the RTS signal to the Modem.</p>
          <p>This bit is set by writing a ‘1’.</p>
          <p>This bit is cleared by:</p>
           <ol>
             <li>Writing a 0, or</li>
             <li>Configuration W3 is installed and Controller Clear (TXCSR[INIT]), or</li>
             <li>Configuration W3 is installed and IO Bridge Clear (UBACSR[INI] = 1).</li>
           </ol>
          <p>Note: Configuration W3 is normally installed.</p>
        </td>
      </tr>
      <tr>
        <td><p align="center">1</p></td>
        <td><p align="center">DTR</p></td>
        <td><p align="center">R/W</p></td>
        <td>
          <p>Data Terminal Ready</p>
          <p>This bit asserts the DTR signal to the Modem.</p>
          <p>This bit is set by writing a ‘1’.</p>
          <p>This bit is cleared by:</p>
           <ol>
             <li>Writing a 0, or</li>
             <li>Configuration W3 is installed and Controller Clear (TXCSR[INIT]), or</li>
             <li>Configuration W3 is installed and IO Bridge Clear (UBACSR[INI] = 1).</li>
           </ol>
          <p>Note: Configuration W3 is normally installed.</p>
        </td>
      </tr>
      <tr>
        <td><p align="center">0</p></td>
        <td><p align="center">DSCB</p></td>
        <td><p align="center">R</p></td>
        <td>
          <p>Data Set Change B</p>
          <p>This bit is set when:</p>
           <ol>
             <li>Configuration W6 is installed and a transition of the Data Carrier Detect (RXCSR[DCD) signal, or</li>
             <li>Configuration W6 is installed and a transition of the Data Set Ready (RXCSR[DSR]) signal, or</li>
             <li>Configuration W6 is installed and a transition of the Secondary Received Data (RXCSR[SECRX]) signal</li>
          </ol>
          <p>This bit is cleared by:</p>
           <ol>
             <li>RXCSR is read, or</li>
             <li>Controller Clear (TXCSR[INIT]), or</li>
             <li>IO Bridge Clear (UBACSR[INI] = 1)</li>
          </ol>
          <p>Writes ignored.</p>
          <p>Note: Configuration W6 is normally installed.</p>
        </td>
      </tr>
    </tbody>
    </table>
  </div>
</div>


## DUP11 Received Data Buffer (RXDBUF)

## DUP11 Parameter Control/Status Register (PARCSR)

## DUP11 Transmitter Control/Status Register (TXCSR)

## DUP11 Transmitter Data Buffer (TXDBUF)

# DUP11 Interrupts

## Receiver Interrupt

## Transmitter Interrupt

# FPGA Status

