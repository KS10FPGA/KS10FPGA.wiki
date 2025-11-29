<!--
Copyright 2023 Rob Doyle
SPDX-License-Identifier: GPL-2.0
-->

<h1>The KS10 FPGA Project</h1>

<ul style="list-style: none;">

<!-- Project -->

  <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki">Home</a>
    <ul style="list-style: none;">
      <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki#project-goals">Project Goals</a></li>
      <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki#the-dec-ks10">The DEC KS10</a></li>
      <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki#the-ks10-fpga">The KS10 FPGA</a></li>
      <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki#ks10-documentation">DEC KS10 Documentation</a></li>
    </ul>
  </li>

<!-- Host Computer -->

  <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Host-Computer">The Host Computer System</a>
    <ul style="list-style: none;">
      <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Host-Computer#building-the-console-processor-executable">Building the Console Processor Executable</a></li>
      <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Host-Computer#building-the-fpga-firmware">Building the FPGA Firmware</a></li>
      <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Host-Computer#co-simulating-the-fpga-rtl-and-pdp-10-software">Co-simulating the FPGA RTL and PDP-10 Software</a></li>
      <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Host-Computer#building-the-custom-ks10-development-tools">Building the Custom KS10 Development Tools</a></li>
      <ul style="list-style: none;">
        <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Host-Computer#asm10">asm10 - A Tiny PDP10 Assembler</a></li>
        <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Host-Computer#tapeutils">tapeutils - PDP10 Tape Utilities</a></li>
        <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Host-Computer#sav2verilog">sav2verilog - Extract a PDP10 SAV file to Verilog</a></li>
      </ul>
      <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Host-Computer#extracting-the-ks10-diagnostics-from-magtape">Extracting the KS10 Diagnostics From Magtape</a></li>
      <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Host-Computer#initializing-the-rp06-disk-drives">Initializing the RP06 Disk Drives</a></li>
  </li>

<!-- Console Processor -->

  <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Console-Processor">Console Processor</a>
    <ul style="list-style: none;">
      <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Hardware">Hardware</a>
        <ul style="list-style: none;">
          <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Hardware#de10-nano-development-kit">DE10-Nano Development Kit</a></li>
          <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Hardware#ks10-fpga-daughter-board">KS10 FPGA Daughter Board</a></li>
          <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Hardware#schematic-and-pwb-layout-design-information">Daughter Board Schematic and PWB Layout</a></li>
          <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Hardware#hardware-status">Hardware Status</a></li>
        </ul>
      </li>
      <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/KS10-Console-Software">KS10 Console Software</a>
        <ul style="list-style: none;">
          <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/KS10-Console-Software#software-operation">KS10 Console Software Operation</a></li>
          <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/KS10-Console-Software#console-commands">KS10 Console Commands</a></li>
          <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/KS10-Console-Software#status">KS10 Console Software Status</a></li>
        </ul>
      </li>
    </ul>
  </li>
<!-- FPGA -->
  <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/KS10-FPGA">KS10 FPGA</a>
    <ul style="list-style: none;">
      <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/KS10-Blackplane-Bus">KS10 Backplane Bus</a>
        <ul style="list-style: none;">
          <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/KS10-Blackplane-Bus#memory-read-bus-cycle">Memory Read Bus Cycle</a></li>
          <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/KS10-Blackplane-Bus#memory-write-bus-cycle">Memory Write Bus Cycle</a></li>
          <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/KS10-Blackplane-Bus#word-io-read-bus-cycle-36-bit-or-16-bit">Word IO Read Bus Cycle</a></li>
          <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/KS10-Blackplane-Bus#byte-io-read-bus-cycle">Byte IO Read Bus Cycle</a></li>
          <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/KS10-Blackplane-Bus#word-io-write-bus-cycle-36-bit-or-16-bit">Word IO Write Bus Cycle</a></li>
          <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/KS10-Blackplane-Bus#byte-io-write-bus-cycle">Byte IO Write Bus Cycle</li>
          <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/KS10-Blackplane-Bus#who-are-you-wru-bus-cycle">Who Are You (WRU) Bus Cycle</a></li>
          <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/KS10-Blackplane-Bus#interrupt-vector-bus-cycle">Interrupt Vector Bus Cycle</a></li>
          <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/KS10-Blackplane-Bus#interrupt-sequence">Interrupt Sequence</a></li>
        </ul>
      </li>
<!-- FPGA/Console Interface -->
      <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Console-Interface">Console Interface</a>
        <ul style="list-style: none;">
          <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Console-Interface#console-interface-bus-design">Console Interface Bus Design</a></li>
          <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Console-Interface#console-interface-memory-map">Console Interface Memory Map</a></li>
          <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Console-Interface#console-interface-register-set">Console Interface Register Set</a></li>
          <ul style="list-style: none;">
            <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Console-Interface#console-address-register-conar">Console Address Register (CONAR)</a></li>
            <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Console-Interface#console-data-register-condr">Console Data Register (CONDR)</a></li>
            <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Console-Interface#console-instruction-register-conir">Console Instruction Register (CONIR)</a></li>
            <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Console-Interface#console-controlstatus-register-concsr">Console Control/Status Register (CONCSR)</a></li>
            <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Console-Interface#dz11-console-control-register-dzccr">DZ Console Control Register (DZCCR)</a></li>
            <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Console-Interface#lp20-console-control-register-lpccr">LP Console Control Register (LPCCR)</a></li>
            <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Console-Interface#magtape-console-control-register-mtccr">MT Console Control Register (MTCCR)</a></li>
            <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Console-Interface#rp-console-control-register-rpccr">RP Console Control Register (RPCCR)</a></li>
            <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Console-Interface#dup11-console-control-register-dupccr">DUP Console Control Register (DUPCCR)</a></li>
            <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Console-Interface#kmc11-console-control-register-kmcccr">KMC Console Control Register (KMCCCR)</a></li>
            <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Console-Interface#instruction-trace-register-itr">Instruction Trace Register (ITR)</a></li>
            <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Console-Interface#pc-and-ir-pcir-registers">Program Counter and Instruction Register (PCIR)</a></li>
            <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Console-Interface#mt-data-interface-register">MT Data Interface Register (MTDIR)</a></li>
            <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Console-Interface#mt-debug-register">MT Debug Register (MTDEBUG)</a></li>
            <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Console-Interface#rp-debug-register">RP Debug Register (RPDEBUG)</a></li>
            <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Console-Interface#breakpoint-address-register-brar">Breakpoint Address Register #0 (BRAR0)</a></li>
            <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Console-Interface#breakpoint-mask-register-brmr">Breakpoint Mask Register #0 (BRMR0)</a></li>
            <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Console-Interface#breakpoint-address-register-brar">Breakpoint Address Register #1 (BRAR1)</a></li>
            <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Console-Interface#breakpoint-mask-register-brmr">Breakpoint Mask Register #1 (BRMR1)</a></li>
            <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Console-Interface#breakpoint-address-register-brar">Breakpoint Address Register #2 (BRAR2)</a></li>
            <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Console-Interface#breakpoint-mask-register-brmr">Breakpoint Mask Register #2 (BRMR2)</a></li>
            <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Console-Interface#breakpoint-address-register-brar">Breakpoint Address Register #3 (BRAR3)</a></li>
            <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Console-Interface#breakpoint-mask-register-brmr">Breakpoint Mask Register #3 (BRMR3)</a></li>
            <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Console-Interface#firmware-version-register-fvr">Firmware Version Register (FVER)</a></li>
          </ul>
          <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Console-Interface#controlling-the-ks10">Controlling the KS10</a></li>
          <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Console-Interface#status">FPGA Status</a></li>
        </ul>
      </li>
<!-- FPGA/CPU -->
      <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Central-Processing-Unit (CPU)">Central Processing Unit</a>
        <ul style="list-style: none;">
          <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Central-Processing-Unit%20(CPU)#arithmetic-logic-unit-alu">Arithmetic Logic Unit (ALU)</a></li>
          <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Central-Processing-Unit%20(CPU)#arithmetic-processor-flags-apr">Arithmetic Processor Flags (APR)</a></li>
          <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Central-Processing-Unit%20(CPU)#backplane-bus-interface-bus">Backplane Bus Interface (BUS)</a></li>
          <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Central-Processing-Unit%20(CPU)#dbm-multiplexer-dbm">DBM Multiplexer (DBM)</a></li>
          <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Central-Processing-Unit%20(CPU)#dbus-multiplexer-dbus">DBUS Multiplexer (DBUS)</a></li>
          <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Central-Processing-Unit%20(CPU)#byte-dispatch-disp_byte">Byte Dispatch (DISP_BYTE)</a></li>
          <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Central-Processing-Unit%20(CPU)#next-instruction-dispatch-disp_ni">Next Instruction Dispatch (DISP_NI)</a></li>
          <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Central-Processing-Unit%20(CPU)#page-fail--interrupt-dispatch-disp_pf">Page Fail / Interrupt Dispatch (DISP_PF)</a></li>
          <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Central-Processing-Unit%20(CPU)#console-interface-intf">Console Interface (INTF)</a></li>
          <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Central-Processing-Unit%20(CPU)#non-existent-device-nxd">Non-existent Device (NXD)</a></li>
          <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Central-Processing-Unit%20(CPU)#non-existent-memory-nxm">Non-existent Memory (NXM)</a></li>
          <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Central-Processing-Unit%20(CPU)#pager-pager">Pager (PAGER)</a></li>
          <ul style="list-style: none;">
            <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Pager-Problems">Pager-Problems</a></li>
          </ul>
          <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Central-Processing-Unit%20(CPU)#pc-flags-pcflags">PC Flags (PCFLAGS)</a></li>
          <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Central-Processing-Unit%20(CPU)#priority-interrupt-pi">Priority Interrupt (PI)</a></li>
          <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Central-Processing-Unit%20(CPU)#previous-context-pxct">Previous Context (PXCT)</a></li>
          <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Central-Processing-Unit%20(CPU)#ram-file-ramfile">RAM File (RAMFILE)</a></li>
          <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Central-Processing-Unit%20(CPU)#instruction-register-ir">Instruction Register (IR)</a></li>
          <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Central-Processing-Unit%20(CPU)#step-count-adder-scad">Step Count Adder (SCAD)</a></li>
          <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Central-Processing-Unit%20(CPU)#interval-timer-timer">Interval Timer (TIMER)</a></li>
          <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Central-Processing-Unit%20(CPU)#readwrite-timing-timing">Read/Write Timing (TIMING)</a></li>
          <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Central-Processing-Unit%20(CPU)#virtual-memory-address-vma">Virtual Memory Address (VMA)</a></li>
          <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Central-Processing-Unit%20(CPU)#status">FPGA Status</a></li>
        </ul>
      </li>
<!-- FPGA/MEM -->
      <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Memory-Controller-and-Memory">Memory Controller and Memory</a>
        <ul style="list-style: none;">
          <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Memory-Controller-and-Memory#memory-controller-register-set">Memory Controller Register Set</a></li>
          <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Memory-Controller-and-Memory#memory-status-register-msr">Memory Status Register</a></li>
          <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Memory-Controller-and-Memory#ssram-memory-interface">SSRAM Memory Interface</a></li>
          <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Memory-Controller-and-Memory#status">FPGA Status</a></li>
        </ul>
      </li>
<!-- FPGA/UBA -->
      <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/IO-Bus-Bridge">IO Bus Bridge (UBA)</a>
        <ul style="list-style: none;">
          <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/IO-Bus-Bridge#uba-register-set">Register Set</a>
            <ul style="list-style: none;">
              <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/IO-Bus-Bridge#paging-memory">Paging Memory</a></li>
              <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/IO-Bus-Bridge#control-status-register-ubacsr">Control/Status Register (CSR)</a></li>
              <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/IO-Bus-Bridge#maintenance-register">Maintenance Register (MR)</a></li>
            </ul>
          </li>
          <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/IO-Bus-Bridge#io-address-translation-paging">IO Address Translation (Paging)</a></li>
          <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/IO-Bus-Bridge#io-data-translation">IO Data Translation</a></li>
          <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/IO-Bus-Bridge#status">FPGA Status</a></li>
        </ul>
      </li>
<!--  FPGA/RH11 -->
      <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/RH11-Massbus-Controller">Massbus Controller (RH11)</a>
              <ul style="list-style: none;">
          <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/RH11-Massbus-Controller#register-set">Register Set</a>
            <ul style="list-style: none;">
              <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/RH11-Massbus-Controller#rh11-control-and-status-1-rhcs1-register">Control/Status Register #1 (RHCS1)</a></li>
              <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/RH11-Massbus-Controller#rh11-word-count-rhwc-register">Word Count Register (RHWC)</a></li>
              <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/RH11-Massbus-Controller#rh11-bus-address-rhba-register">Bus Address Register (RHBA)</a></li>
              <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/RH11-Massbus-Controller#rh11-control-and-status-2-rhcs2-register">Control/Status Register #2 (RHCS2)</a></li>
              <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/RH11-Massbus-Controller#rh11-data-buffer-rhdb-register">Data Buffer Register (RPDB)</a></li>
            </ul>
          </li>
          <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/RH11-Massbus-Controller#status">FPGA Status</a></li>
        </ul>
      </li>
<!--  FPGA/RP -->
      <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Disk-Controller-(RP)">Massbus Disk Controller (RP)</a>
        <ul style="list-style: none;">
          <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Disk-Controller-(RP)#disk-parameters">Disk Parameters</a></li>
          <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Disk-Controller-(RP)#disk-addressing">Disk Addressing</a></li>
          <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Disk-Controller-(RP)#register-set">Register Set</a>
            <ul style="list-style: none;">
              <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Disk-Controller-(RP)#rpxx-control-and-status-1-register-rpcs1">Disk Address Register (RPDA)</a></li>
              <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Disk-Controller-(RP)#rpxx-drive-status-register-rpds">Drive Status Register (RPDS)</a></li>
              <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Disk-Controller-(RP)#rpxx-error-1-register-rper1">Error #1 Register (RPER1)</a></li>
              <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Disk-Controller-(RP)#rpxx-attention-summary-register-rpas">Attention Summary Register (RPAS)</a></li>
              <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Disk-Controller-(RP)#rpxx-look-ahead-register-rpla">Look Ahead Register (RPLA)</a></li>
              <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Disk-Controller-(RP)#rpxx-maintenance-register-rpmr">Maintenance Register (RPMR)</a></li>
              <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Disk-Controller-(RP)#rpxx-drive-type-register-rpdt">Drive Type Register (RPDT)</a></li>
              <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Disk-Controller-(RP)#rpxx-serial-number-register-rpsn">Serial Number Register (RPSN)</a></li>
              <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Disk-Controller-(RP)#rpxx-offset-register-rpof">Offset Register (RPOF)</a></li>
              <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Disk-Controller-(RP)#rpxx-desired-cylinder-register-rpdc">Desired Cylinder Register (RPDC)</a></li>
              <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Disk-Controller-(RP)#rpxx-current-cylinder-register-rpcc">Current Cylinder Register (RPCC)</a></li>
              <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Disk-Controller-(RP)#rpxx-error-status-2-register-rper2">Error Status #2 Register (RPER2)</a></li>
              <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Disk-Controller-(RP)#rpxx-error-status-3-register-rper3">Error Status #3 Register (RPER3)</a></li>
              <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Disk-Controller-(RP)#rpxx-error-position-register-rpec1">Error Position Register (RPEC1)</a></li>
              <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Disk-Controller-(RP)#rpxx-error-pattern-register-rpec2">Error Pattern Register (RPEC2)</a></li>
            </ul>
          </li>
          <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Disk-Controller-(RP)#functions">Disk Controller Functions</a></li>
          <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Disk-Controller-(RP)#status">FPGA Status</a></li>
        </ul>
      </li>
<!-- FPGA/MT -->
      <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Tape-Controller-(MT)#tm03tu77-mt-tape-simulator">Massbus Tape Controller (MT)</a>
        <ul style="list-style: none;">
          <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Tape-Controller-(MT)#device-registers-summary">Device Registers Summary</a></li>
          <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Tape-Controller-(MT)#register-set">Register Set</a>
            <ul style="list-style: none;">
              <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Tape-Controller-(MT)#mt-control-and-status-1-register-mtcs1">Control and Status Register #1 (MTCS1)</a></li>
              <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/RH11-Massbus-Controller#rh11-word-count-rhwc-register">Word Count Register (MTWC)</a></li>
              <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/RH11-Massbus-Controller#rh11-bus-address-rhba-register">Bus Address Register (MTBA)</a></li>
              <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Tape-Controller-(MT)#mt-frame-count-register-mtfc">Frame Count Register (MTFC)</a></li>
              <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/RH11-Massbus-Controller#rh11-control-and-status-2-rhcs2-register">Control and Status Register #2 (MTCS2)</a></li>
              <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Tape-Controller-(MT)#mt-drive-status-register-mtds">Drive Status Register (MTDS)</a></li>
              <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Tape-Controller-(MT)#mt-error-register-mter">Error Register (MTER)</a></li>
              <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Tape-Controller-(MT)#mt-attention-summary-register-mtas">Attention Summary Register (MTAS)</a></li>
              <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Tape-Controller-(MT)#mt-character-check-register-mtcc">Check Character Register (MTCC)</a></li>
              <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/RH11-Massbus-Controller#rh11-data-buffer-rhdb-register">Data Buffer Register (MTDB)</a></li>
              <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Tape-Controller-(MT)#mt-maintenance-register-mtmr">Maintenance Register (MTMR)</a></li>
              <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Tape-Controller-(MT)#mt-drive-type-register-mtdt">Drive Type Register (MTDT)</a></li>
              <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Tape-Controller-(MT)#mt-serial-number-register-mtsn">Serial Number Register (MTSN)</a></li>
              <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Tape-Controller-(MT)#mt-tape-control-register-mttc">Tape Control Register (MTTC)</a></li>
            </ul>
          </li>
          <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Tape-Controller-(MT)#functions">Functions</a></li>
          <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Tape-Controller-(MT)#mt-data-interface-register-mtdir">MT Data Interface Register (MTDIR)</a></li>
          <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Tape-Controller-(MT)#timing-parameters">Timing Parameters</a></li>
          <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Tape-Controller-(MT)#console-processor-software">Console Processor Software</a></li>
          <ul style="list-style: none;">
            <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Tape-Controller-(MT)#beginning-of-tape-bot">Beginning of Tape (BOT)</a></li>
            <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Tape-Controller-(MT)#end-of-tape-eot">End of Tape (EOT)</a></li>
            <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Tape-Controller-(MT)#tape-formatting">PDP-10 Tape Formatting</a></li>
            <ul style="list-style: none;">
              <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Tape-Controller-(MT)#pdp-10-core-dump-format">PDP-10 Core Dump Format</a></li>
              <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Tape-Controller-(MT)#pdp-10-seven-track-format">PDP-10 Seven Track Format</a></li>
              <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Tape-Controller-(MT)#pdp-10-ascii-format">PDP-10 ASCII Format</a></li>
              <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Tape-Controller-(MT)#pdp-10-compatible-format">PDP-10 Compatible Format</a></li>
            </ul>
          </ul>
          <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Tape-Controller-(MT)#status">Status</a></li>
        </ul>
      </li>
<!--  FPGA/DZ11 -->
      <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/DZ11-Terminal-Multiplexer">DZ11 Terminal Multiplexer</a>
        <ul style="list-style: none;">
          <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/DZ11-Terminal-Multiplexer#dz11-register-set">Register Set</a>
            <ul style="list-style: none;">
              <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/DZ11-Terminal-Multiplexer#dz11-control-and-status-register-csr">Control/Status Register (CSR)</a></li>
              <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/DZ11-Terminal-Multiplexer#dz11-receiver-buffer-register-rbuf">Receiver Buffer Register (RBUF)</a></li>
              <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/DZ11-Terminal-Multiplexer#dz11-line-parameter-register-lpr">Line Parameter Register (LPR)</a></li>
              <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/DZ11-Terminal-Multiplexer#dz11-transmit-control-register-tcr">Transmit Control Register (TCR)</a></li>
              <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/DZ11-Terminal-Multiplexer#dz11-modem-status-register-msr">Modem Status Register (MSR)</a></li>
              <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/DZ11-Terminal-Multiplexer#dz11-transmit-data-register-tdr">Transmit Data Register (TDR)</a></li>
            </ul>
          </li>
          <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/DZ11-Terminal-Multiplexer#dz11-interrupts">DZ11 Interrupts</a></li>
          <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/DZ11-Terminal-Multiplexer#dz11-status">FPGA Status</a></li>
        </ul>
      </li>
<!-- FPGA/LP20 -->
      <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/LP20-Printer-Controller">LP20 Printer Controller</a>
        <ul style="list-style: none;">
          <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/LP26-Line-Printer">LP20 Registers</a>
            <ul style="list-style: none;">
              <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/LP20-Printer-Controller#controlstatus-a-register-csra">Control/Status Register A (CSRA)</a></li>
              <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/LP20-Printer-Controller#controlstatus-b-register-csrb">Control/Status Register B (CSRB)</a></li>
              <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/LP20-Printer-Controller#bus-address-register-bar">Bus Address Register (BAR)</a></li>
              <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/LP20-Printer-Controller#byte-count-register-bctr">Byte Count Register (BCTR)</a></li>
              <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/LP20-Printer-Controller#page-count-register-pctr">Page Count Register (PCTR)</a></li>
              <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/LP20-Printer-Controller#ram-data-register-ramd">RAM Data Register (RAMD)</a></li>
              <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/LP20-Printer-Controller#column-counter-register-cctr--character-buffer-register-cbuf">Column Counter Register (CCTR) / Character Buffer Register (CBUF)</a></li>
              <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/LP20-Printer-Controller#checksum-register-cksm--printer-data-register-pdat">Printer Data Register (PDAT) / Checksum Register (CKSM)</a></li>
            </ul>
          </li>
          <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/LP20-Printer-Controller#lp20-interrupts">LP20 Interrupts</a></li>
          <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/LP20-Printer-Controller#lp20-modes">LP20 Modes</a>
            <ul style="list-style: none;">
              <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/LP20-Printer-Controller#print-mode">Print Mode</a></li>
              <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/LP20-Printer-Controller#test-mode">Test Mode</a></li>
              <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/LP20-Printer-Controller#load-davfu-mode">Load DAVFU Mode</a></li>
              <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/LP20-Printer-Controller#load-translation-ram-mode">Load Translation RAM Mode</a></li>
            </ul>
          </li>
          <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/LP20-Printer-Controller#fpga-status">FPGA Status</a></li>
        </ul>
      </li>
<!-- FPGA/LP26 -->
      <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/LP26-Line-Printer">LP26 Line Printer</a>
        <ul style="list-style: none;">
          <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/LP26-Line-Printer#vertical-format-units">Vertical Format Units</a>
            <ul style="list-style: none;">
              <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/LP26-Line-Printer#tape-controlled-vertical-format-unit-tcvfu">Tape Controlled Vertical Format Units (TCVFU)</a></li>
              <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/LP26-Line-Printer#direct-access-vertical-format-unit-davfu">Direct Access Vertical Format Units (DAVFU)</a></li>
              <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/LP26-Line-Printer#error-conditions">Error Conditions and Responses</a></li>
            </ul>
          </li>
        </ul>
      </li>
<!-- FPGA/DUP11 -->
      <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/DUP11-Bit-Synchronous-Serial-Interface">DUP11 Bit Synchronous Serial Interface</a>
        <ul style="list-style: none;">
          <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/DUP11-Bit-Synchronous-Serial-Interface#synchronous-serial-protocols">Synchronous Serial Protocols</a>
            <ul style="list-style: none;">
              <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/DUP11-Bit-Synchronous-Serial-Interface#sdlcadccp-protocol">SDLC/ADCCP Protocol</a></li>
              <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/DUP11-Bit-Synchronous-Serial-Interface#ddcmpbisync-protocol">DDCMP/BISYNC Protocol</a></li>
            </ul>
          </li>
          <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/DUP11-Bit-Synchronous-Serial-Interface#dup11-registers">DUP11 Registers</a>
            <ul style="list-style: none;">
              <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/DUP11-Bit-Synchronous-Serial-Interface#dup11-registers">DUP11 Receiver Control/Status Register (RXCSR)</a></li>
              <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/DUP11-Bit-Synchronous-Serial-Interface#dup11-received-data-buffer-rxdbuf">DUP11 Received Data Buffer (RXDBUF)</a></li>
              <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/DUP11-Bit-Synchronous-Serial-Interface#dup11-parameter-controlstatus-register-parcsr">DUP11 Parameter Control/Status Register (PARCSR)</a></li>
              <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/DUP11-Bit-Synchronous-Serial-Interface#dup11-transmitter-controlstatus-register-txcsr">DUP11 Transmitter Control/Status Register (TXCSR)</a></li>
              <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/DUP11-Bit-Synchronous-Serial-Interface#dup11-transmitter-data-buffer-txdbuf">DUP11 Transmitter Data Buffer (TXDBUF)</a></li>
            </ul>
          </li>
          <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/DUP11-Bit-Synchronous-Serial-Interface#dup11-interrupts">DUP11 Interrupts</a>
            <ul style="list-style: none;">
              <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/DUP11-Bit-Synchronous-Serial-Interface#receiver-interrupt">Receiver Interrupt</a></li>
              <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/DUP11-Bit-Synchronous-Serial-Interface#transmitter-interrupt">Transmitter Interrupt</a></li>
            </ul>
          </li>
          <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/DUP11-Bit-Synchronous-Serial-Interface#fpga-status">FPGA Status</a></li>
        </ul>
      </li>
<!-- FPGA/KMC11 -->
      <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/KMC11-General-Purpose-Microprocessor">KMC11 General Purpose Microprocessor</a>
        <ul style="list-style: none;">
          <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/KMC11-General-Purpose-Microprocessor#kmc11-interface-registers">KMC11 Interface Registers</a>
            <ul style="list-style: none;">
              <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/KMC11-General-Purpose-Microprocessor#kmc11-control-and-status-registers">KMC11 Control and Status Registers</a></li>
              <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/KMC11-General-Purpose-Microprocessor#kmc11-maintenance-register">KMC11 Maintenance Register</a></li>
              <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/KMC11-General-Purpose-Microprocessor#kmc11-maintenance-address-register">KMC11 Maintenance Address Register</a></li>
              <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/KMC11-General-Purpose-Microprocessor#kmc11-maintenance-instruction-register">KMC11 Maintenance Instruction Register</a></li>
            </ul>
          </li>
          <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/KMC11-General-Purpose-Microprocessor#kmc11-microprocessor-registers">KMC11 Microprocessor Registers</a>
            <ul style="list-style: none;">
              <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/KMC11-General-Purpose-Microprocessor#kmc11-misc-register">KMC11 MISC Register</a></li>
              <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/KMC11-General-Purpose-Microprocessor#kmc11-npr-control-register">KMC11 NPR Control Register</a></li>
            </ul>
          </li>
          <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/KMC11-General-Purpose-Microprocessor#kmc11-status">KMC11 Status</a></li>
        </ul>
      </li>
<!-- FPGA/UBE -->
      <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Unibus-Adapter-Exerciser">Unibus Adapter Exerciser (UBE)</a>
        <ul style="list-style: none;">
          <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Unibus-Adapter-Exerciser#ube-interface-registers">UBE Register Set</a>
            <ul style="list-style: none;">
              <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Unibus-Adapter-Exerciser#ube-data-buffer-register-ubedb">UBE Data Buffer Register(UBEDB)</a></li>
              <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Unibus-Adapter-Exerciser#ube-cycle-count-register-ubecc">UBE Cycle Count Register (UBECC)</a></li>
              <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Unibus-Adapter-Exerciser#ube-buffer-address-register-ubeba">UBE Base Address Register(UBEBA)</a></li>
              <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Unibus-Adapter-Exerciser#ube-controlstatus-register-1-ubecsr1">UBE Control/Status Register #1 (UBECSR1)</a></li>
              <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Unibus-Adapter-Exerciser#ube-clear-error-register-ubeclr">UBE Clear Error Register(UBECLR)</a></li>
              <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Unibus-Adapter-Exerciser#ube-controlstatus-register-2-ubecsr2">UBE Control/Status Register #2 (UBECSR2)</a></li>
              <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Unibus-Adapter-Exerciser#ube-simultaneous-go-register-simgo">UBE Simultaneous GO Register(SIMGO)</a></li>
            </ul>
          </li>
          <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Unibus-Adapter-Exerciser#ube-status">UBE Status</a></li>
        </ul>
      </li>
    </ul>
  </li>

  <!-- Software -->

  <li>Software:
    <ul style="list-style: none;">
      <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Benchmarks">Benchmarks</a></li>
      <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Creating-the-REDPACK">Creating the REDPACK</a></li>
      <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Exploring-the-REDPACK">Exploring the REDPACK</a></li>
      <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Building-the-Microcode">Building the Microcode</a></li>
    </ul>
  </li>

</ul>


