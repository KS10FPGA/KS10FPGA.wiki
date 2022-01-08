
The KS10 FPGA includes one or more RH11 Massbus Controllers.  Typically one Massbus Controller
attached to UBA1 interfaces to a Disk Controller.  The other Massbus Controller is attached to
UBA3 and interfaces to a Tape Controller.  In the KS10 FPGA, the Tape Controller is not implemented.

The RH11 FPGA implementation is fully parameterized and may be configured as follows:

<div>
  <div align="center">
    <table border="1">
      <thead>
        <col width="100">
        <col width="100">
        <col width="100">
        <col width="100">
        <col width="100">
        <col width="250">
        <tr>
          <td colspan="6"><p align="center"><strong>RH11 Configuration</strong></p></td>
        </tr>
        <tr>
          <td><p align="center"><strong>Device</strong></p></td>
          <td><p align="center"><strong>UBA</strong></p></td>
          <td><p align="center"><strong>Interrupt</strong></p></td>
          <td><p align="center"><strong>Interrupt<br>Vector</strong></p></td>
          <td><p align="center"><strong>Base<br>Address</strong></p></td>
          <td><p align="center"><strong>Use</strong></p></td>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td><p align="center">RH11 #1</p></td>
          <td><p align="center">UBA1</p></td>
          <td><p align="center">6</p></td>
          <td><p align="center">000254</p></td>
          <td><p align="center">776700</p></td>
          <td><p align="left">Disk Controller</p></td>
        </tr>
        <tr>
          <td><p align="center">RH11 #2</p></td>
          <td><p align="center">UBA3</p></td>
          <td><p align="center">6</p></td>
          <td><p align="center">000224</p></td>
          <td><p align="center">772440</p></td>
          <td><p align="left">Tape Controller</p></td>
        </tr>
      </tbody>
    </table>
  </div>
</div>

Right now, the RH11 is hard-wired to a Disk Controller that is register compatible with the RP03/04/06 series of disk drives.  At present, there isn't a clean interface between the RH11 and the Disk Drives that would allow a TU45 to be connected to the Massbus instead of the Disk Array.

## Register Set

The RH11 Massbus Controller exposes two different types of registers to the programmer:

<ul>
  <li>Controller Registers that are located in the RH11 Massbus Controller which apply to all disk/tape drives, and</li>
  <li>Device Registers that are located inside the individual disk/tape drives and apply only to that device.</li>
</ul>

In a real KS10, the Controller Registers were part of the RH11 Controller, and the Device Registers were located in the
disk drives or tape drives on the device side of the Massbus cabling.  This hierarchy is maintained in the KS10 FPGA
although the Massbus cabling is more a logical concept than a physical implementation.

The RH11 Massbus Controller maintains state and reports status that is applicable to the entire Massbus system.
For example the Controller RPCS2 register has 3 bits which select which of the 8 disk/tape devices is addressed to receive commands or report status.
That controller state includes the following registers:

<div>
  <div align="center">
    <table border="1">
      <thead>
        <col width="100">
        <col width="100">
        <col width="100">
        <col width="450">
        <tr>
          <td colspan="4"><p align="center"><strong>RH11 Controller Register Summary</strong></p></td>
        </tr>
        <tr>
          <td><p align="center"><strong>Unibus<br>Address</strong></p></td>
          <td><p align="center"><strong>Register<br>Name</strong></p></td>
          <td><p align="center"><strong>R/W</strong></p></td>
          <td><p align="center"><strong>Register Description</strong></p></td>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td><p align="center">776700<br>772440</p></td>
          <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/RH11-Massbus-Controller#rh11-control-and-status-1-rhcs1-register">RHCS1</a></p></td>
          <td><p align="center">R/W</p></td>
          <td><p align="left">Control and Status Register #1</p></td>
        </tr>
        <tr>
          <td><p align="center">776702<br>772442</p></td>
          <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/RH11-Massbus-Controller#rh11-word-count-rhwc-register">RHWC</a></p></td>
          <td><p align="center">R/W</p></td>
          <td><p align="left">Word Count Register</p></td>
        </tr>
        <tr>
          <td><p align="center">776704<br>772444</p></td>
          <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/RH11-Massbus-Controller#rh11-word-count-rhba-register">RHBA</a></p></td>
          <td><p align="center">R/W</p></td>
          <td><p align="left">Bus Address Register</p></td>
        </tr>
        <tr>
          <td><p align="center">776706<br>772446</p></td>
          <td><p align="center">Massbus Register 05</a></p></td>
          <td><p align="center">R/W</p></td>
          <td><p align="left">Massbus Register 05</p></td>
        </tr>
        <tr>
          <td><p align="center">776710<br>772450</p></td>
          <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/RH11-Massbus-Controller#rh11-control-and-status-2-rhcs2-register">RHCS2</a></p></td>
          <td><p align="center">R/W</p></td>
          <td><p align="left">Control and Status Register #2</p></td>
        </tr>
        <tr>
          <td><p align="center">776722<br>772462</p></td>
          <td><p align="center"><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/RH11-Massbus-Controller#rh11-data-buffer-rhdb-register">RHDB</a></p></td>
          <td><p align="center">R/W</p></td>
          <td><p align="left">Data Buffer Register</p></td>
        </tr>
      </tbody>
    </table>
  </div>
</div>

## Massbus Register Set

The Massbus register are mapped at various locations in the RH11 address space.  In implementation, a ROM maps IO Bus addresses (Unibus) to
Massbus addresses.

The exact details of Massbus registers depend on the types of devices that are attached to the Massbus - the RH11 just passes the Massbus registers  through the RH11 interface.  Note: RPxx disk drives are different that RMxx disk drives; and tape drives are different than disk drives.

The MASSBUS Register addresses are summarized below.

<div>
  <div align="center">
    <table border="1">
      <thead>
        <col width="100">
        <col width="100">
        <col width="100">
        <col width="100">
        <col width="300">
        <tr>
          <td colspan="5"><p align="center"><strong>Massbus Register Address Cross Reference</strong></p></td>
        </tr>
        <tr>
          <td><p align="center"><strong>Reg # (octal)</strong></p></td>
          <td><p align="center"><strong>RP Register Name</strong></p></td>
          <td><p align="center"><strong>RM Register Name</strong></p></td>
          <td><p align="center"><strong>TU Register Name</strong></p></td>
          <td><p align="center"><strong>Comment</strong></p></td>
        </tr>
      </thead>
      <tr>
        <td><p align="center">0</p></td>
        <td><p align="center">RPCS1</p></td>
        <td><p align="center">RMCS1</p></td>
        <td><p align="center">MTCS1</p></td>
        <td>Compatible</td>
      </tr>
      <tr>
        <td><p align="center">1</p></td>
        <td><p align="center">RPDS</td>
        <td><p align="center">RMDS</td>
        <td><p align="center">MTDS</p></td>
        <td>Compatible</td>
      </tr>
      <tr>
        <td><p align="center">2</p></td>
        <td><p align="center">RPER1</p></td>
        <td><p align="center">RMER1</p></td>
        <td><p align="center">MTER</p></td>
        <td>Compatible</td>
      </tr>
      <tr>
        <td><p align="center">3</p></td>
        <td><p align="center">RPMR</p></td>
        <td><p align="center">RMMR1</p></td>
        <td><p align="center">MTMR</p></td>
        <td>Compatible</td>
      </tr>
      <tr>
        <td><p align="center">4</p></td>
        <td><p align="center">RPAS</p></td>
        <td><p align="center">RMAS</p></td>
        <td><p align="center">-</p></td>
        <td></td>
      </tr>
      <tr>
        <td><p align="center">5</p></td>
        <td><p align="center">RPDA</p></td>
        <td><p align="center">RMDA</p></td>
        <td><p align="center">MTFC</p></td>
        <td></td>
      </tr>
      <tr>
        <td><p align="center">6</p></td>
        <td><p align="center">RPDT</p></td>
        <td><p align="center">RMDT</p></td>
        <td><p align="center">MTDT</p></td>
        <td>Compatible</td>
      </tr>
      <tr>
        <td><p align="center">7</p></td>
        <td><p align="center">RPLA</p></td>
        <td><p align="center">RMLA</p></td>
        <td><p align="center">MTCC</p></td>
        <td></td>
      </tr>
      <tr>
        <td><p align="center">10</p></td>
        <td><p align="center">RPSN</p></td>
        <td><p align="center">RMSN</p></td>
        <td><p align="center">MTSN</p></td>
        <td>Compatible</td>
      </tr>
      <tr>
        <td><p align="center">11</p></td>
        <td><p align="center">RPOF</p></td>
        <td><p align="center">RMOF</p></td>
        <td><p align="center">MTTC</p></td>
        <td></td>
      </tr>
      <tr>
        <td><p align="center">12</p></td>
        <td><p align="center">RPDC</p></td>
        <td><p align="center">RMDC</p></td>
        <td><p align="center">-</p></td>
        <td></td>
      </tr>
      <tr>
        <td><p align="center">13</p></td>
        <td><p align="center">RPCC</p></td>
        <td><p align="center">RMHR</p></td>
        <td><p align="center">-</p></td>
        <td>RMHR is read-write whereas RPCC is read-only.</td>
       </tr>
      <tr>
        <td><p align="center">14</p></td>
        <td><p align="center">RPER2</p></td>
        <td><p align="center">RMMR2</p></td>
        <td><p align="center">-</p></td>
        <td>RPER2 and RMER2 are compatible since neither is implemented.</td>
      </tr>
      <tr>
        <td><p align="center">15</p></td>
        <td><p align="center">RPER3</p></td>
        <td><p align="center">RMER2</p></td>
        <td><p align="center">-</p></td>
        <td>RPER3 and RMER2 are compatible since neither is implemented.  The RMER2 is read-only but maybe nobody will notice.</td>
      </tr>
      <tr>
        <td><p align="center">16</p></td>
        <td><p align="center">RPEC1</p></td>
        <td><p align="center">RMEC1</p></td>
        <td><p align="center">-</p></td>
        <td></td>
       </tr>
      <tr>
        <td><p align="center">17</p></td>
        <td><p align="center">RPEC2</p></td>
        <td><p align="center">RMEC2</p></td>
        <td><p align="center">-</p></td>
        <td></td>
      </tr>
    </table>
  </div>



### RH11 Control and Status #1 (RHCS1) Register

This register provides high level control and status of the disk/tape system.

This register may be accessed as a byte or a word.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/rh11/cs1.png"></p>
<p align="center">Control and Status #1 Register (RHCS1)</p>

<div>
  <div align="center">
    <table border="1">
      <thead>
        <col width="100">
        <col width="100">
        <col width="100">
        <col width="450">
        <tr>
          <td colspan="4"><p align="center"><strong>RH11 Control and Status Register #1 (RHCS1) – IO Address 776700</strong></p></td>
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
          <td><p align="center">SC</p></td>
          <td><p align="center">R</p></td>
          <td>
            <p align="left">
              Special Conditions<br>
              SC is asserted under the following conditions:
              <ol>
                <li>A Transfer Error (RHCS1[TRE]) occurs, or</li>
                <li>A Massbus Control Parity Error (RHCS1[CPE]) occurs, or</li>
                <li>An Attention signal from the drive (RPDS[ATA]) occurs.</li>
              </ol>
              SC is combinationally derived from those registers – clearing that register will clear SC.<br>
              This causes an interrupt if Ready (RHCS1[RDY]) is also asserted.
            </p>
          </td>
        </tr>
        <tr>
          <td><p align="center">14</p></td>
          <td><p align="center">TRE</p></td>
          <td><p align="center">R/W</p></td>
          <td>
            <p align="left">
              Transfer Error<br>
              TRE is asserted when any of the following bits transition to asserted:
              <ol>
                <li>Data Late Error (RHCS2[DLT]), or</li>
                <li>Write Check Error (RHCS2[WCE]), or</li>
                <li>Unibus Parity Error (RHCS2[UPE]), or</li>
                <li>Non-Existent Drive (RHCS2[NED]), or</li>
                <li>Non-Existent Memory (RHCS2[NEM]), or</li>
                <li>Program Error (RHCS2[PGE]), or</li>
                <li>Missed Transfer Error (RHCS2[MXF]), or</li>
                <li>Massbus Data Parity Error (RHCS2[DPE]), or</li>
                <li>The addressed Composite Error (RPDS[ERR]).</li>
              </ol>
              TRE is negated by:
              <ol>
                <li>Writing a '0', or</li>
                <li>IO Bridge Clear, or </li>
                <li>Controller Clear, or</li>
                <li>Error Clear.</li>
              </ol>
              Note: These transitions are not detected independently.  The big “OR” comes before the edge detection – not after.<br>
            </p>
          </td>
        </tr>
        <tr>
          <td><p align="center">13</p></td>
          <td><p align="center">CPE</p></td>
          <td><p align="center">R</p></td>
          <td>
            <p>Controller Bus Parity Error</p>
            <p>CPE is asserted by a massbus device that is sending incorrect parity on the control bus to the RH11.</p>
            <p>The KS10 FPGA does not implement parity on massbus; but the massbus devices do have a means to perform parity tests.
               In the KS10 FPGA, instead of this testing parity, this test mode simply forces parity errors.</p>
            <p>For example, CPE is asserted when a TM02/TM03 Maintenance Register is configured for even parity (MTMR[MM] = 1)
               and (MTMR[MOP] = 2) and a massbus register is read.</p>
            <p>CPE is negated by:</p>
            <ol>
              <li>IO Bridge Clear, or</li>
              <li>Controller Clear</li>
            </ol>
            <p>Writes ignored.</p>
            <p>This is tested by DSTUA TST10.</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">12</p></td>
          <td><p align="center">-</p></td>
          <td><p align="center">R</p></td>
          <td>
            <p align="left">
              Writes ignored.<br>
              Always read as zero.<br>
            </p>
          </td
        </tr>
        <tr>
          <td><p align="center">11</p></td>
          <td><p align="center">DVA</p></td>
          <td><p align="center">R</p></td>
          <td>
            <p align="left">
              Drive Available.<br>
              See device.<br>
            </p>
          </td
        </tr>
        <tr>
          <td><p align="center">10</p></td>
          <td><p align="center">PSEL</p></td>
          <td><p align="center">R/W</p></td>
          <td>
            <p align="left">
              Port Select<br>
              Not implemented.<br>
              PSEL is asserted when written to '1' when ready (RHCS1[RDY] asserted).<br>
              PSEL is negated when:
              <ol>
                <li>Written to '0' when ready (RHCS1[RDY] asserted), or</li>
                <li>IO Bridge Clear, or </li>
                <li>Controller Clear.</li>
              </ol>
            </p>
          </td
        </tr>
        <tr>
          <td><p align="center">9-8</p></td>
          <td><p align="center">A[17:16]</p></td>
          <td><p align="center">R/W</p></td>
          <td>
            <p align="left">
              Address Extension Bits. See RHBA Register.<br>
              A[17:16] is asserted when written to '1' when ready (RHCS1[RDY] asserted).<br>
              A[17:16] is incremented as part of the RHBA register.<br>
              A[17:16] is negated when:
              <ol>
                <li>Written to '0' when ready (RHCS1[RDY] asserted), or</li>
                <li>IO Bridge Clear, or </li>
                <li>Controller Clear.</li>
              </ol>
            </p>
          </td
        </tr>
        <tr>
          <td><p align="center">7</p></td>
          <td><p align="center">RDY<br>(DONE)</p></td>
          <td><p align="center">R</p></td>
          <td>
            <p align="left">
              Ready<br>
              RDY is negated when a command is starts execution.<br>
              RDY is asserted when:
              <ol>
                <li>When the command has completed, or </li>
                <li>By an IO Bridge Clear, or </li>
                <li>By a Controller Clear.</li>
              </ol>
            </p>
          </td
        </tr>
        <tr>
          <td><p align="center">6</p></td>
          <td><p align="center">IE</p></td>
          <td><p align="center">R/W</p></td>
          <td>
            <p align="left">
              Interrupt Enable<br>
              IE is asserted by writing a '1' to IE.<br>
              IE is negated by:
              <ol>
                <li>Writing a '0' to IE, or </li>
                <li>An IO Bridge Clear, or </li>
                <li>A Controller Clear, or</li>
                <li>An Interrupt Acknowledge bus cycle.</li>
              </ol>
              Note: Writing to RHCS1[RDY] and IE simultaneously causes an immediate interrupt.
            </p>
          </td
        </tr>
        <tr>
          <td><p align="center">5-1</p></td>
          <td><p align="center">FUN</p></td>
          <td><p align="center">R/W</p></td>
          <td>
            <p align="left">
              Function.<br>
              See device.<br>
            </p>
          </td
        </tr>
        <tr>
          <td><p align="center">0</p></td>
          <td><p align="center">GO</p></td>
          <td><p align="center">R/W</p></td>
          <td>
            <p align="left">
              GO.<br>
              See device.<br>
            </p>
          </td
        </tr>
      </tbody>
    </table>
  </div>
</div>


### RH11 Word Count (RHWC) Register

The program loads the RPWC Register with the two-complement number of the words to be read from or written to the disk/tape drive.

Each time a 36-bit word is transferred, the word count is incremented by two.

Disks always read and write full sectors. On writes, partial sectors are filled with zero.

Tapes always transfer an even number of words.

This register may be accessed as a byte or a word.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/rh11/wc.png"></p>
<p align="center">RH11 Word Count Register (RHWC)</p>

<div>
  <div align="center">
    <table border="1">
      <thead>
        <col width="100">
        <col width="100">
        <col width="100">
        <col width="450">
        <tr>
          <td colspan="4"><p align="center"><strong>RH11 Word Count Register (RHWC) – IO Address 776702</strong></p></td>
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
          <td><p align="center">15-0</p></td>
          <td><p align="center">WC</p></td>
          <td><p align="center">R/W</p></td>
          <td>
            <p align="left">Word Count<br>
              WC is altered by writing and increments by two each time a 36-bit word is read from or written to the disk/tape drive.<br>
              When the disk/tape drive has completed reading or writing data, the register contents should be zero.  There is no reset mechanism.
            </p>
          </td>
        </tr>
      </tbody>
    </table>
  </div>
</div>

### RH11 Bus Address (RHBA) Register

The program loads the starting address (virtual address) of source memory (for writes) or the destination memory (for reads).   The LSB is wired to zero, therefore the address is always even – supporting word addressing.  Each time a 36-bit word is transferred, the address is incremented by two (bit 1 is incremented).  If RHCS2[BAI] is asserted, the address increment is elided.

The RH11 supports a magic-mode whereby the bus address can decremented - supporting a 'reverse write-check' and a 'reverse read' operation.  The documents imply that this was never supported and this is not implemented.

This register may be accessed as a byte or a word.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/rh11/ba.png"></p>
<p align="center">RH11 Bus Address Register (RPBA)</p>

<div>
  <div align="center">
    <table border="1">
      <thead>
        <col width="100">
        <col width="100">
        <col width="100">
        <col width="450">
        <tr>
          <td colspan="4"><p align="center"><strong>RH11 Bus Address Register (RHBA) – IO Address 776704</strong></p></td>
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
          <td><p align="center">15-1</p></td>
          <td><p align="center">BA[15:1]</p></td>
          <td><p align="center">R/W</p></td>
          <td>
            <p align="left">Bus Address. See also RHCS1[A17:A16].<br>
              BA is altered by writing and increments by two each time a 36-bit word is read from or written to the disk/tape drive.<br>
              BA is cleared by:
              <ol>
                <li>Writing the register to zero, or</li>
                <li>IO Bridge Clear, or</li>
                <li>Controller Clear.</li>
              </ol>
             </p>
          </td>
        </tr>
        <tr>
          <td><p align="center">0</p></td>
          <td><p align="center">BA[0]</p></td>
          <td><p align="center">R</p></td>
          <td>
            <p align="left">Bus Address (Bit 0).<br>
              WC is altered by writing and increments by two each time a 36-bit word is read from or written to the disk/tape drive.<br>
              Writes ignored.  Always read as zero.
            </p>
          </td>
        </tr>
      </tbody>
    </table>
  </div>
</div>


### RH11 Control and Status #2 (RHCS2) Register

This register indicates the status of the controller.

This register may be written as a byte or a word.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/rh11/cs2.png"></p>
<p align="center">RH11 Control and Status Register #2 (RHCS2)</p>

<div>
  <div align="center">
    <table border="1">
      <thead>
        <col width="100">
        <col width="100">
        <col width="100">
        <col width="450">
        <tr>
          <td colspan="4"><p align="center"><strong>RH11 Control and Status Register #2 (RHCS2) – IO Address 776710</strong></p></td>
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
          <td><p align="center">DLT</p></td>
          <td><p align="center">R</p></td>
          <td>
            <p align="left">
              Device Late<br>
              DLT is asserted under the following conditions:
              <ol>
                <li>Issuing a Read Command or Write Check Command with a full SILO. This can be simulated by
                    storing 66 words into the FIFO via writes to the rhDB register.</li>
                <li>Issuing a Write Command with an empty SILO or by reading rhDB with an empty FIFO.</li>
              </ol>
              Otherwise the DLT is not implemented as far as disk/tape operation is concerned.  Disk/tape data bypasses the SILO.<br>
              DLT is negated by:
              <ol>
                 <li>IO Bridge Clear, or</li>
                <li>Controller Clear, or</li>
                <li>Error Clear</li>
              </ol>
             </p>
          </td>
        </tr>
        <tr>
          <td><p align="center">14</p></td>
          <td><p align="center">WCE</p></td>
          <td><p align="center">R</p></td>
          <td>
            <p align="left">
              Write Check Error<br>
              WCE is asserted by the Write Check Command when the data read from disk/tape does not match the data read from memory.<br>
              WCE is negated by:
              <ol>
                 <li>IO Bridge Clear, or</li>
                <li>Controller Clear, or</li>
                <li>Error Clear</li>
              </ol>
              Note: The manual states that “The RMBA will contain the address plus two of the failing ''word in memory
              and the RMDB will contain the failing word from the disk.”. The RMDB operation is not implemented.
            </p>
          </td>
        </tr>
        <tr>
          <td><p align="center">13</p></td>
          <td><p align="center">UPE</p></td>
          <td><p align="center">R/W</p></td>
          <td>
            <p align="left">
              Unibus Parity Error<br>
              UPE is asserted by writing a '1' to UPE.<br>
              UPE is negated by:
              <ol>
                <li>Writing a '0' to UPE, or</li>
                <li>IO Bridge Clear, or</li>
                <li>Controller Clear, or</li>
                <li>Error Clear</li>
              </ol>
            </p>
          </td>
        </tr>
        <tr>
          <td><p align="center">12</p></td>
          <td><p align="center">NED</p></td>
          <td><p align="center">R</p></td>
          <td>
            <p align="left">
              Non-existent Drive<br>
              NED is asserted by reading or writing to a drive that is not present.<br>
              NED is negated by:
              <ol>
                <li>IO Bridge Clear, or</li>
                <li>Controller Clear, or</li>
                <li>Error Clear</li>
              </ol>
            </p>
          </td>
        </tr>
        <tr>
          <td><p align="center">11</p></td>
          <td><p align="center">NEM</p></td>
          <td><p align="center">R</p></td>
          <td>
            <p align="left">
              Non-existent Memory<br>
              NEM is asserted by reading or writing to memory that is not present.<br>
              NEM is negated by:
              <ol>
                <li>IO Bridge Clear, or</li>
                <li>Controller Clear, or</li>
                <li>Error Clear</li>
              </ol>
            </p>
          </td>
        </tr>
        <tr>
          <td><p align="center">10</p></td>
          <td><p align="center">PGE</p></td>
          <td><p align="center">R</p></td>
          <td>
            <p align="left">
              Program Error<br>
              PGE is asserted by attempting to execute a command when when the drive is not ready.
              I.e., asserting RHCS1[GO] with RHCS1[RDY] negated.<br>
              PGE is negated by:
              <ol>
                <li>IO Bridge Clear, or</li>
                <li>Controller Clear, or</li>
                <li>Error Clear</li>
              </ol>
            </p>
          </td>
        </tr>
        <tr>
          <td><p align="center">9</p></td>
          <td><p align="center">MXF</p></td>
          <td><p align="center">R/W</p></td>
          <td>
            <p align="left">
              Missed Transfer<br>
              Does nothing.<br>
              MXF asserting by writing a '1' to PGE.<br>
              MXF is negated by:
              <ol>
                <li>Writing a '0' to MXF, or</li>
                <li>IO Bridge Clear, or</li>
                <li>Controller Clear, or</li>
                <li>Error Clear</li>
              </ol>
            </p>
          </td>
        </tr>
        <tr>
          <td><p align="center">8</p></td>
          <td><p align="center">DPE</p></td>
          <td><p align="center">R/W</p></td>
          <td>
            <p>Data Bus Parity Error</p>
            <p>DPE is asserted by a massbus device that is sending incorrect parity on the data bus to the RH11.</p>
            <p>The KS10 FPGA does not implement parity on massbus; but the massbus devices do have a means to perform parity tests.
               In the KS10 FPGA, instead of this testing parity, this test mode simply forces parity errors.</p>
            <p>For example, DPE is asserted when a TM02/TM03 Maintenance Register is configuresd for even parity (MTMR[MM] = 1)
               and (MTMR[MOP] = 2) and a tape read operation is performed.</p>
            <p>DPE is negated by:</p>
            <ol>
              <li>IO Bridge Clear, or</li>
              <li>Controller Clear</li>
            </ol>
            <p>Writes ignored.</p>
            <p>This is tested by DSTUA TST165.</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">7</p></td>
          <td><p align="center">OR</p></td>
          <td><p align="center">R</p></td>
          <td>
            <p align="left">
              Output Ready<br>
              Writes ignored.<br>
              OR is asserted when the data SILO is not empty.<br>
              OR is negated by:
              <ol>
                <li>Data SILO is empty, or</li>
                <li>IO Bridge Clear, or</li>
                <li>Controller Clear, or</li>
                <li>Error Clear</li>
              </ol>
            </p>
          </td>
        </tr>
        <tr>
          <td><p align="center">6</p></td>
          <td><p align="center">IR</p></td>
          <td><p align="center">R</p></td>
          <td>
            <p align="left">
              Input Ready<br>
              Writes ignored.<br>
              IR is asserted when the data SILO is not full.<br>
              IR is negated by:
              <ol>
                <li>Data SILO is full, or</li>
                <li>IO Bridge Clear, or</li>
                <li>Controller Clear, or</li>
                <li>Error Clear</li>
              </ol>
            </p>
          </td>
        </tr>
        <tr>
          <td><p align="center">5</p></td>
          <td><p align="center">CLR</p></td>
          <td><p align="center">W</p></td>
          <td>
            <p>Controller Clear</p>
            <p>Always read as zero.</p>
            <p>Writing to CLR resets many of the controller registers.</p>
            <p>For disk drives, CLR resets the selected RP/RM disk drive as defined.</p>
            <p>For tape drives, CLR resets the selected TM02/TM03 as defined and resets the selected slave tape drive.
               It does <strong>NOT</strong> reset unselected slave tape drives.</p>
          </td>
        </tr>
        <tr>
          <td><p align="center">4</p></td>
          <td><p align="center">PAT</p></td>
          <td><p align="center">R/W</p></td>
          <td>
            <p>Parity Test</p>
            <p>PAT is asserted to a massbus device to verify that the massbus device can detect parity errors.</p>
            <p>The KS10 FPGA does not implement parity on massbus; but asserting this signal wil force a parity error to be detected.</p>
            <p>For example, asserting PAT and performing a write to a massbus register will cause MTER[CPAR] or RPER1[CPAR] depending
               on the massbus device.</p>
            <p>PAT is asserted by writing a '1' to PAT.</p>
              PAT is negated by:
              <ol>
                <li>Writing a '0' to PAT, or</li>
                <li>IO Bridge Clear, or</li>
                <li>Controller Clear, or</li>
                <li>Error Clear</li>
              </ol>
              <p>Control bus parity testing on a TM02/TM02 is performed by DSTUA TST6.</p>
            </p>
          </td>
        </tr>
        <tr>
          <td><p align="center">3</p></td>
          <td><p align="center">BAI</p></td>
          <td><p align="center">R/W</p></td>
          <td>
            <p align="left">
              Bus Address Increment Inhibit<br>
              When BAI is asserted, the Bus Address is not incremented when words are transferred to/from the disk/tape.<br>
              BAI is asserted by writing a '1' to BAI  when the drive is ready (RHCS1[RDY] is asserted).<br>
              BAI is negated by:
              <ol>
                <li>Writing a '0' to BAI when the drive is ready (RHCS1[RDY] is asserted), or</li>
                <li>IO Bridge Clear, or</li>
                <li>Controller Clear, or</li>
                <li>Error Clear</li>
              </ol>
            </p>
          </td>
        </tr>
        <tr>
          <td><p align="center">2-0</p></td>
          <td><p align="center">UNIT</p></td>
          <td><p align="center">R/W</p></td>
          <td>
            <p align="left">
              Unit Select<br>
              UNIT selects the active disk/tape drive.<br>
              UNIT is altered by writing to UNIT.<br>
              UNIT is negated by:
              <ol>
                <li>Writing a '0' to UNIT, or</li>
                <li>IO Bridge Clear, or</li>
                <li>Controller Clear, or</li>
                <li>Error Clear</li>
              </ol>
            </p>
          </td>
        </tr>
      </tbody>
    </table>
  </div>
</div>



### RH11 Data Buffer (RHDB) Register

The RHDB register interfaces to the data SILO for read and write operations.   The disk/tape unit as implemented does not use the data SILO – disk/tape data flows directly between memory and the SD Card; however, the data SILO operation is tested as part of the DSRPA diagnostic program.   Therefore the RHDB register and data SILO is implemented as required by that diagnostic.   Data can be written to the SILO and read back from the SILO but has no other effect on the disk/tape operation.

The Input Ready flag of the Control and Status #2 (RHCS2[IR]) is asserted when the data SILO is not full.   The 66th write to the data SILO after reset should cause the SILO to indicate that the data SILO is full.

The Output Ready flag of the Control and Status #2 (RHCS2[OR]) is asserted when the data SILO is not empty.
RHDB is a SILO input/output so I don’t see how it could be byte addressable.

<p align="center"><img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/rh11/db.png"></p>
<p align="center">RH11 Data Buffer Register (RPDB)</p>

<div>
  <div align="center">
    <table border="1">
      <thead>
        <col width="100">
        <col width="100">
        <col width="100">
        <col width="450">
        <tr>
          <td colspan="4"><p align="center"><strong>RH11 Data Buffer Register (RHDB) – IO Address 776722</strong></p></td>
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
          <td><p align="center">15-0</p></td>
          <td><p align="center">DB[15:0]</p></td>
          <td><p align="center">R/W</p></td>
          <td>
            <p align="left">Data Buffer<br>
              The DB register is only implemented as required to pass certain diagnostic tests.
              Normally disk/tape data would pass through the DB SILO, but in this implementation, the DB SILO is only for diagnostics.<br>
              DB is a read/write register that interfaces to the data SILO.<br>
              Data written to the DB register is pushed into the SILO.<br>
              Data read from the DB register is popped from the SILO.<br>
              The SILO is cleared by:
              <ol>
                <li>Writing a '1' to the Transfer Error bit (RKCS1[TRE] asserted), or</li>
                <li>Issuing a GO command (RHCS1[GO] asserted) with a valid Function selected</li>
                <li>IO Bridge Clear, or</li>
                <li>Controller Clear.</li>
              </ol>
            </p>
          </td>
        </tr>
      </tbody>
    </table>
  </div>
</div>

## RH11 Interrupts

The RH11 Interrupt is a strange combination of edge-triggered and level-triggered conditions.

The interrupt flip-flop is set under the following conditions:

<ol>
  <li>When controller transitions to ready (RHCSR1[RDY]) with interrupts enabled (RHCSR[IE]), or</li>
  <li>When the Control Register #1 (RHCS1) is written and Interrupt Enable (RHCS1[IE]) and Data Ready(RHCS1[RDY]) both asserted.</li>
</ol>

The interrupt flip-flop is cleared on IO Bridge Clear, Controller Clear, or an Interrupt Acknowledge bus cycle that addresses the RH11.

An interrupt request is generated under the following conditions:

<ol>
  <li>The interrupt flip-flop is set, or</li>
  <li>Special Conditions (RHCSR1[SC]) and Ready (RHCS1[RDY]) are both set.</li>
</ol>

## Status

The RH11 Massbus Controller and RP06 Disk array appears to be working.  I built an RP06 Reliability Exerciser and Diagnostic Pack (RED Pack) from the <a href="http://pdp-10.trailing-edge.com/tapes/red405a2.tap.bz2">tape image</a> in SIMH and copied the disk image to the Secure Digital (SDHC) Card.  To my complete surprise, I can actually navigate around the Tops-20 RP06 Red Pack disk and successfully execute many of the tests successfully.  The RED Pack was used to "demonstrate to the customer, the forty-eight hour Hardware Reliability portion of System Acceptance" - so it is a very useful hardware debugging aid.  A transcript from the TTY has been captured in the document entitled <a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Exploring-the-REDPACK">Exploring the REDPACK</a>.

The diagnostic status of the RH11 and RP06 is summarized below:

<pre>
                           DIAGNOSTIC                            Result
---------------------------------------------------------------- ------
DSRPAC0 DECSYSTEM 2020 KS10/RH11 - RP06 BASIC DEVICE DIAGNOSTIC  <a href="https://github.com/KS10FPGA/KS10FPGA/issues/8"><span style="color: #00b050">Pass *</span></a>
DSRMAB0 DECSYSTEM 2020 RM03-RH11 BASIC DRIVE DIAGNOSTIC          <span style="color: #ff0000">N/A </span>
DSRMB   DECSYSTEM 2020 RH11 - RM03/RP06 - RELIABILITY DIAGNOSTIC <span style="color: #ff0000">????</span>
</pre>

\* Includes expected failures because the RP06 Diagnostic Mode is not fully implemented.  The RP06 Diagnostic Mode is only used by the diagnostic program and is not required for any of the Monitor programs.  Follow link above to see actual diagnostic report.



