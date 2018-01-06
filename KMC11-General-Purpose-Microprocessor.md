--------------------------------------------------------------------------------
The KMC11 is a communications co-processor that is used to off-load DUP11 data
movement tasks from the KS10 to the KMC11.

The KS10 supports only a single KMC11; however, a single KMC11 can manage
several DUP11 Synchronous Serial Interfaces.

The KMC11 Verilog implementation is fully parameterized: the base IO address
and the interrupt vector are controlled by module parameters.

The KMC11 configuration is illustrated below:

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
        <td><p align="center">KMC1111 #1</p></td>
        <td><p align="center">UBA 3</p></td>
        <td><p align="center">5</p></td>
        <td><p align="center">000540</br>000544</p></td>
        <td><p align="center">760540</p></td>
      </tr>
     </table>
  </div>
</div>

# KMC11 Registers