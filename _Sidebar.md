<!--
Copyright 2023 Rob Doyle
SPDX-License-Identifier: GPL-2.0
-->

<h1>The KS10 FPGA Project</h1>

<ul style="list-style: none;">

<!-- Project -->

  <li><a href="https://github.com/KS10FPGA/KS10FPGA/wiki">Home</a>
    <ul style="list-style: none;">
      <li><a href="Home#project-goals">Project Goals</a></li>
      <li><a href="Home#the-dec-ks10">The DEC KS10</a></li>
      <li><a href="Home#the-ks10-fpga">The KS10 FPGA</a></li>
      <li><a href="Home#dec-ks10-documentation">DEC KS10 Documentation</a></li>
    </ul>
  </li>

<!-- Host Computer -->

  <li><a href="Host-Computer">The Host Computer System</a>
    <ul style="list-style: none;">
      <li><a href="Host-Computer#building-the-console-processor-executable">Building the Console Processor Executable</a></li>
      <li><a href="Host-Computer#building-the-fpga-firmware">Building the FPGA Firmware</a></li>
      <li><a href="Host-Computer#co-simulating-the-fpga-rtl-and-pdp-10-software">Co-simulating the FPGA RTL and PDP-10 Software</a></li>
      <li><a href="Host-Computer#building-the-custom-ks10-development-tools">Building the Custom KS10 Development Tools</a></li>
      <ul style="list-style: none;">
        <li><a href="Host-Computer#asm10">asm10 - A Tiny PDP10 Assembler</a></li>
        <li><a href="Host-Computer#tapeutils">tapeutils - PDP10 Tape Utilities</a></li>
        <li><a href="Host-Computer#sav2verilog">sav2verilog - Extract a PDP10 SAV file to Verilog</a></li>
      </ul>
      <li><a href="Host-Computer#extracting-the-ks10-diagnostics-from-magtape">Extracting the KS10 Diagnostics From Magtape</a></li>
      <li><a href="Host-Computer#initializing-the-rp06-disk-drives">Initializing the RP06 Disk Drives</a></li>
  </li>

<!-- Console Processor -->

  <li><a href="Console-Processor">Console Processor</a>
    <ul style="list-style: none;">
      <li><a href="Hardware">Hardware</a>
        <ul style="list-style: none;">
          <li><a href="Hardware#de10-nano-development-kit">DE10-Nano Development Kit</a></li>
          <li><a href="Hardware#ks10-fpga-daughter-board">KS10 FPGA Daughter Board</a></li>
          <li><a href="Hardware#schematic-and-pwb-layout-design-information">Daughter Board Schematic and PWB Layout</a></li>
          <li><a href="Hardware#hardware-status">Hardware Status</a></li>
        </ul>
      </li>
      <li><a href="KS10-Console-Software">KS10 Console Software</a>
        <ul style="list-style: none;">
          <li><a href="KS10-Console-Software#software-operation">KS10 Console Software Operation</a></li>
          <li><a href="KS10-Console-Software#console-commands">KS10 Console Commands</a></li>
          <li><a href="KS10-Console-Software#status">KS10 Console Software Status</a></li>
        </ul>
      </li>
    </ul>
  </li>
<!-- FPGA -->
  <li><a href="KS10-FPGA">KS10 FPGA</a>
    <ul style="list-style: none;">
      <li><a href="KS10-Blackplane-Bus">KS10 Backplane Bus</a>
        <ul style="list-style: none;">
          <li><a href="KS10-Blackplane-Bus#bus-ks10-memory-read-cycle">Memory Read Bus Cycle</a></li>
          <li><a href="KS10-Blackplane-Bus#bus-ks10-memory-write-cycle">Memory Write Bus Cycle</a></li>
          <li><a href="KS10-Blackplane-Bus#bus-ks10-word-io-read-cycle-36-bit-or-16-bit">Word IO Read Bus Cycle</a></li>
          <li><a href="KS10-Blackplane-Bus#bus-ks10-byte-io-read-cycle">Byte IO Read Bus Cycle</a></li>
          <li><a href="KS10-Blackplane-Bus#bus-ks10-word-io-write-cycle-36-bit-or-16-bit">Word IO Write Bus Cycle</a></li>
          <li><a href="KS10-Blackplane-Bus#bus-ks10-byte-io-write-cycle">Byte IO Write Bus Cycle</li>
          <li><a href="KS10-Blackplane-Bus#bus-ks10-who-are-you-wru-cycle">Who Are You (WRU) Bus Cycle</a></li>
          <li><a href="KS10-Blackplane-Bus#bus-ks10-interrupt-vector-cycle">Interrupt Vector Bus Cycle</a></li>
          <li><a href="KS10-Blackplane-Bus#bus-ks10-interrupt-sequence">Interrupt Sequence</a></li>
        </ul>
      </li>
<!-- FPGA/Console Interface -->
      <li><a href="Console-Interface">Console Interface</a>
        <ul style="list-style: none;">
          <li><a href="Console-Interface#con-ks10-console-interface">Console Interface Bus Design</a></li>
          <li><a href="Console-Interface#con-ks10-interface-register-set">Console Interface Memory Map</a></li>
          <ul style="list-style: none;">
            <li><a href="Console-Interface#con-ks10-console-address-register-conar">Console Address Register (CONAR)</a></li>
            <li><a href="Console-Interface#con-ks10-console-data-register-condr">Console Data Register (CONDR)</a></li>
            <li><a href="Console-Interface#con-ks10-console-instruction-register-conir">Console Instruction Register (CONIR)</a></li>
            <li><a href="Console-Interface#con-ks10-console-controlstatus-register-concsr">Console Control/Status Register (CONCSR)</a></li>
            <li><a href="Console-Interface#con-dz11-console-control-register-dzccr">DZ Console Control Register (DZCCR)</a></li>
            <li><a href="Console-Interface#con-lp20-console-control-register-lpccr">LP Console Control Register (LPCCR)</a></li>
            <li><a href="Console-Interface#con-magtape-console-control-register-mtccr">MT Console Control Register (MTCCR)</a></li>
            <li><a href="Console-Interface#con-rp-console-control-register-rpccr">RP Console Control Register (RPCCR)</a></li>
            <li><a href="Console-Interface#con-dup11-console-control-register-dupccr">DUP Console Control Register (DUPCCR)</a></li>
            <li><a href="Console-Interface#con-kmc11-console-register-kmcccr">KMC Console Control Register (KMCCCR)</a></li>
            <li><a href="Console-Interface#con-ks10-breakpoint-address-registers-brar03">KS10 Breakpoint Address Registers (BRAR[0:3])</a></li>
            <li><a href="Console-Interface#con-ks10-breakpoint-mask-registers-brmr03">KS10 Breakpoint Mask Registers (BRMR[0:3])</a></li>
            <li><a href="Console-Interface#con-ks10-instruction-trace-register-itr">Instruction Trace Register (ITR)</a></li>
            <li><a href="Console-Interface#con-pc-and-ir-pcir-registers">Program Counter and Instruction Register (PCIR)</a></li>
            <li><a href="Console-Interface#con-mt-data-interface-register-mtdir">MT Data Interface Register (MTDIR)</a></li>
            <li><a href="Console-Interface#con-mt-debug-register-mtdebug">MT Debug Register (MTDEBUG)</a></li>
            <li><a href="Console-Interface#con-rp-debug-register-rpdebug">RP Debug Register (RPDEBUG)</a></li>
            <li><a href="Console-Interface#con-ks10-firmware-version-register-fvr">Firmware Version Register (FVER)</a></li>
          </ul>
          <li><a href="Console-Interface#con-ks10-console-communications-area">Console Communications Area</a></li>
          <li><a href="Console-Interface#con-ks10-control-interface">Controlling the KS10</a></li>
          <li><a href="Console-Interface#con-console-status">FPGA Status</a></li>
        </ul>
      </li>
<!-- FPGA/CPU -->
      <li><a href="Central-Processing-Unit (CPU)">Central Processing Unit</a>
        <ul style="list-style: none;">
          <li><a href="Central-Processing-Unit%20(CPU)#cpu-arithmetic-logic-unit-alu">Arithmetic Logic Unit (ALU)</a></li>
          <li><a href="Central-Processing-Unit%20(CPU)#cpu-arithmetic-processor-flags-apr">Arithmetic Processor Flags (APR)</a></li>
          <li><a href="Central-Processing-Unit%20(CPU)#cpu-backplane-bus-interface-bus">Backplane Bus Interface (BUS)</a></li>
          <li><a href="Central-Processing-Unit%20(CPU)#cpu-dbm-multiplexer-dbm">DBM Multiplexer (DBM)</a></li>
          <li><a href="Central-Processing-Unit%20(CPU)#cpu-dbus-multiplexer-dbus">DBUS Multiplexer (DBUS)</a></li>
          <li><a href="Central-Processing-Unit%20(CPU)#cpu-byte-dispatch-disp_byte">Byte Dispatch (DISP_BYTE)</a></li>
          <li><a href="Central-Processing-Unit%20(CPU)#cpu-next-instruction-dispatch-disp_ni">Next Instruction Dispatch (DISP_NI)</a></li>
          <li><a href="Central-Processing-Unit%20(CPU)#cpu-page-fail--interrupt-dispatch-disp_pf">Page Fail / Interrupt Dispatch (DISP_PF)</a></li>
          <li><a href="Central-Processing-Unit%20(CPU)#cpu-console-interface-intf">Console Interface (INTF)</a></li>
          <li><a href="Central-Processing-Unit%20(CPU)#cpu-non-existent-device-nxd">Non-existent Device (NXD)</a></li>
          <li><a href="Central-Processing-Unit%20(CPU)#cpu-non-existent-memory-nxm">Non-existent Memory (NXM)</a></li>
          <li><a href="Central-Processing-Unit%20(CPU)#cpu-pager-pager">Pager (PAGER)</a></li>
          <li><a href="Central-Processing-Unit%20(CPU)#cpu-pc-flags-pcflags">PC Flags (PCFLAGS)</a></li>
          <li><a href="Central-Processing-Unit%20(CPU)#cpu-priority-interrupt-pi">Priority Interrupt (PI)</a></li>
          <li><a href="Central-Processing-Unit%20(CPU)#cpu-previous-context-pxct">Previous Context (PXCT)</a></li>
          <li><a href="Central-Processing-Unit%20(CPU)#cpu-ram-file-ramfile">RAM File (RAMFILE)</a></li>
          <li><a href="Central-Processing-Unit%20(CPU)#cpu-instruction-register-ir">Instruction Register (IR)</a></li>
          <li><a href="Central-Processing-Unit%20(CPU)#cpu-step-count-adder-scad">Step Count Adder (SCAD)</a></li>
          <li><a href="Central-Processing-Unit%20(CPU)#cpu-interval-timer-timer">Interval Timer (TIMER)</a></li>
          <li><a href="Central-Processing-Unit%20(CPU)#cpu-readwrite-timing-timing">Read/Write Timing (TIMING)</a></li>
          <li><a href="Central-Processing-Unit%20(CPU)#cpu-virtual-memory-address-vma">Virtual Memory Address (VMA)</a></li>
          <li><a href="Central-Processing-Unit%20(CPU)#cpu-status">FPGA Status</a></li>
        </ul>
      </li>
<!-- FPGA/MEM -->
      <li><a href="Memory-Controller-and-Memory">Memory Controller and Memory</a>
        <ul style="list-style: none;">
          <li><a href="Memory-Controller-and-Memory#mem-adp-modifications-to-memory-controller">ADP Modifications to Memory Controller</a></li>
          <li><a href="Memory-Controller-and-Memory#mem-memory-controller-register-set">Memory Controller Register Set</a></li>
          <li><a href="Memory-Controller-and-Memory#mem-memory-status-register-msr">Memory Status Register</a></li>
          <li><a href="Memory-Controller-and-Memory#mem-ssram-memory-interface">SSRAM Memory Interface</a></li>
          <li><a href="Memory-Controller-and-Memory#mem-status">FPGA Status</a></li>
        </ul>
      </li>
<!-- FPGA/UBA -->
      <li><a href="IO-Bus-Bridge">IO Bus Bridge (UBA)</a>
        <ul style="list-style: none;">
          <li><a href="IO-Bus-Bridge#uba-register-set">Register Set</a>
            <ul style="list-style: none;">
              <li><a href="IO-Bus-Bridge#uba-status-register-ubasr">Control/Status Register (CSR)</a></li>
              <li><a href="IO-Bus-Bridge#uba-maintenance-register-ubamr">Maintenance Register (MR)</a></li>
            </ul>
          </li>
          <li><a href="IO-Bus-Bridge#uba-address-translation-paging">IO Address Translation (Paging)</a></li>
          <li><a href="IO-Bus-Bridge#uba-paging-memory-ubapag">Paging Memory (UBAPAG)</a></li>
          <li><a href="IO-Bus-Bridge#uba-page-failure">Page Failure</a></li>
          <li><a href="IO-Bus-Bridge#uba-io-data-translation">IO Data Translation</a></li>
          <li><a href="IO-Bus-Bridge#status">FPGA Status</a></li>
        </ul>
      </li>
<!--  FPGA/RH11 -->
      <li><a href="RH11-Massbus-Controller">Massbus Controller (RH11)</a>
        <ul style="list-style: none;">
          <li><a href="RH11-Massbus-Controller#rh-register-set-summary">Massbus Controller</a></li>
          <li><a href="RH11-Massbus-Controller#rh-massbuss-register-set">Register Set</a></li>
          <ul style="list-style: none;">
            <li><a href="RH11-Massbus-Controller#rh-control-and-status-1-rhcs1-register">Control/Status Register #1 (RHCS1)</a></li>
            <li><a href="RH11-Massbus-Controller#rh-word-count-rhwc-register">Word Count Register (RHWC)</a></li>
            <li><a href="RH11-Massbus-Controller#rh-bus-address-rhba-register">Bus Address Register (RHBA)</a></li>
            <li><a href="RH11-Massbus-Controller#rh-control-and-status-2-rhcs2-register">Control/Status Register #2 (RHCS2)</a></li>
            <li><a href="RH11-Massbus-Controller#rh-data-buffer-rhdb-register">Data Buffer Register (RPDB)</a></li>
          </ul>
          <li><a href="RH11-Massbus-Controller#rh-status">FPGA Status</a></li>
        </ul>
      </li>
<!--  FPGA/RP -->
      <li><a href="Massbus-Disk-Controller-(RP)">Massbus Disk Controller (RP)</a>
        <ul style="list-style: none;">
          <li><a href="Massbus-Disk-Controller-(RP)#rp-massbus-disk-controller-rp">Disk Parameters</a></li>
          <li><a href="Massbus-Disk-Controller-(RP)#rp-massbus-disk-controller-implementation">Disk Addressing</a></li>
          <li><a href="Massbus-Disk-Controller-(RP)#rp-device-registers-summary">Register Set</a>
            <ul style="list-style: none;">
              <li><a href="Massbus-Disk-Controller-(RP)#rp-control-and-status-1-register-rpcs1">Disk Address Register (RPDA)</a></li>
              <li><a href="Massbus-Disk-Controller-(RP)#rp-drive-status-register-rpds">Drive Status Register (RPDS)</a></li>
              <li><a href="Massbus-Disk-Controller-(RP)#rp-error-1-register-rper1">Error #1 Register (RPER1)</a></li>
              <li><a href="Massbus-Disk-Controller-(RP)#rp-attention-summary-register-rpas">Attention Summary Register (RPAS)</a></li>
              <li><a href="Massbus-Disk-Controller-(RP)#rp-look-ahead-register-rpla">Look Ahead Register (RPLA)</a></li>
              <li><a href="Massbus-Disk-Controller-(RP)#rp-maintenance-register-rpmr">Maintenance Register (RPMR)</a></li>
              <li><a href="Massbus-Disk-Controller-(RP)#rp-drive-type-register-rpdt">Drive Type Register (RPDT)</a></li>
              <li><a href="Massbus-Disk-Controller-(RP)#rp-serial-number-register-rpsn">Serial Number Register (RPSN)</a></li>
              <li><a href="Massbus-Disk-Controller-(RP)#rp-offset-register-rpof">Offset Register (RPOF)</a></li>
              <li><a href="Massbus-Disk-Controller-(RP)#rp-desired-cylinder-register-rpdc">Desired Cylinder Register (RPDC)</a></li>
              <li><a href="Massbus-Disk-Controller-(RP)#rp-current-cylinder-register-rpcc">Current Cylinder Register (RPCC)</a></li>
              <li><a href="Massbus-Disk-Controller-(RP)#rp-error-status-2-register-rper2">Error Status #2 Register (RPER2)</a></li>
              <li><a href="Massbus-Disk-Controller-(RP)#rp-error-status-3-register-rper3">Error Status #3 Register (RPER3)</a></li>
              <li><a href="Massbus-Disk-Controller-(RP)#rp-error-position-register-rpec1">Error Position Register (RPEC1)</a></li>
              <li><a href="Massbus-Disk-Controller-(RP)#rp-error-pattern-register-rpec2">Error Pattern Register (RPEC2)</a></li>
            </ul>
          </li>
          <li><a href="Massbus-Disk-Controller-(RP)#rp-functions">Disk Controller Functions</a></li>
          <li><a href="Massbus-Disk-Controller-(RP)#rp-status">FPGA Status</a></li>
        </ul>
      </li>
<!-- FPGA/MT -->
      <li><a href="Massbus-Tape-Controller-(MT)#mt-massbus-tape-controller-mt">Massbus Tape Controller (MT)</a>
        <ul style="list-style: none;">
          <li><a href="Massbus-Tape-Controller-(MT)#mt-device-registers-summary">Device Registers Summary</a></li>
          <li><a href="Massbus-Tape-Controller-(MT)#mt-register-set">Register Set</a>
            <ul style="list-style: none;">
              <li><a href="Massbus-Tape-Controller-(MT)#mt-control-and-status-1-register-mtcs1">Control and Status Register #1 (MTCS1)</a></li>
              <li><a href="RH11-Massbus-Controller#rh-word-count-rhwc-register">Word Count Register (MTWC)</a></li>
              <li><a href="RH11-Massbus-Controller#rh-bus-address-rhba-register">Bus Address Register (MTBA)</a></li>
              <li><a href="Massbus-Tape-Controller-(MT)#mt-frame-count-register-mtfc">Frame Count Register (MTFC)</a></li>
              <li><a href="RH11-Massbus-Controller#rh-control-and-status-2-rhcs2-register">Control and Status Register #2 (MTCS2)</a></li>
              <li><a href="Massbus-Tape-Controller-(MT)#mt-drive-status-register-mtds">Drive Status Register (MTDS)</a></li>
              <li><a href="Massbus-Tape-Controller-(MT)#mt-error-register-mter">Error Register (MTER)</a></li>
              <li><a href="Massbus-Tape-Controller-(MT)#mt-attention-summary-register-mtas">Attention Summary Register (MTAS)</a></li>
              <li><a href="Massbus-Tape-Controller-(MT)#mt-character-check-register-mtcc">Check Character Register (MTCC)</a></li>
              <li><a href="RH11-Massbus-Controller#rh-data-buffer-rhdb-register">Data Buffer Register (MTDB)</a></li>
              <li><a href="Massbus-Tape-Controller-(MT)#mt-maintenance-register-mtmr">Maintenance Register (MTMR)</a></li>
              <li><a href="Massbus-Tape-Controller-(MT)#mt-drive-type-register-mtdt">Drive Type Register (MTDT)</a></li>
              <li><a href="Massbus-Tape-Controller-(MT)#mt-serial-number-register-mtsn">Serial Number Register (MTSN)</a></li>
              <li><a href="Massbus-Tape-Controller-(MT)#mt-tape-control-register-mttc">Tape Control Register (MTTC)</a></li>
            </ul>
          </li>
          <li><a href="Massbus-Tape-Controller-(MT)mt-#functions">Functions</a></li>
          <li><a href="Massbus-Tape-Controller-(MT)#mt-data-interface-register-mtdir">MT Data Interface Register (MTDIR)</a></li>
          <li><a href="Massbus-Tape-Controller-(MT)#mt-timing-parameters">Timing Parameters</a></li>
          <li><a href="Massbus-Tape-Controller-(MT)#mt-console-processor-software">Console Processor Software</a></li>
          <ul style="list-style: none;">
            <li><a href="Massbus-Tape-Controller-(MT)#mt-beginning-of-tape-bot">Beginning of Tape (BOT)</a></li>
            <li><a href="Massbus-Tape-Controller-(MT)#mt-end-of-tape-eot">End of Tape (EOT)</a></li>
            <li><a href="Massbus-Tape-Controller-(MT)#mt-tape-formatting">PDP-10 Tape Formatting</a></li>
            <ul style="list-style: none;">
              <li><a href="Massbus-Tape-Controller-(MT)#mt-tape-format-pdp-10-core-dump-format">PDP-10 Core Dump Format</a></li>
              <li><a href="Massbus-Tape-Controller-(MT)#mt-tape-format-pdp-10-seven-track-format">PDP-10 Seven Track Format</a></li>
              <li><a href="Massbus-Tape-Controller-(MT)#mt-tape-format-pdp-10-ascii-format">PDP-10 ASCII Format</a></li>
              <li><a href="Massbus-Tape-Controller-(MT)#mt-tape-format-pdp-10-compatible-format">PDP-10 Compatible Format</a></li>
            </ul>
          </ul>
          <li><a href="Massbus-Tape-Controller-(MT)#mt-rh11tm03tu45-status">RH11/TMO3/TU45 Status</a></li>
        </ul>
      </li>
<!--  FPGA/DZ11 -->
      <li><a href="DZ11-Terminal-Multiplexer">DZ11 Terminal Multiplexer</a>
        <ul style="list-style: none;">
          <li><a href="DZ11-Terminal-Multiplexer#dz-dz11-register-set">Register Set</a>
            <ul style="list-style: none;">
              <li><a href="DZ11-Terminal-Multiplexer#dz-control-and-status-register-dzcsr">Control/Status Register (CSR)</a></li>
              <li><a href="DZ11-Terminal-Multiplexer#dz-receiver-buffer-register-dzrbuf">Receiver Buffer Register (RBUF)</a></li>
              <li><a href="DZ11-Terminal-Multiplexer#dz-line-parameter-register-dzlpr">Line Parameter Register (LPR)</a></li>
              <li><a href="DZ11-Terminal-Multiplexer#dz-transmit-control-register-dztcr">Transmit Control Register (TCR)</a></li>
              <li><a href="DZ11-Terminal-Multiplexer#dz-modem-status-register-dzmsr">Modem Status Register (MSR)</a></li>
              <li><a href="DZ11-Terminal-Multiplexer#dz-transmit-data-register-dztdr">Transmit Data Register (TDR)</a></li>
            </ul>
          </li>
          <li><a href="DZ11-Terminal-Multiplexer#dz-interrupts">DZ11 Interrupts</a></li>
          <li><a href="DZ11-Terminal-Multiplexer#dz-status">FPGA Status</a></li>
        </ul>
      </li>
<!-- FPGA/LP20 -->
      <li><a href="LP20-Printer-Controller">LP20 Printer Controller</a>
        <ul style="list-style: none;">
          <li><a href="LP20-Printer-Controller#lp-lp20-registers">LP20 Registers</a>
            <ul style="list-style: none;">
              <li><a href="LP20-Printer-Controller#lp-controlstatus-a-register-lpcsra">Control/Status Register A (CSRA)</a></li>
              <li><a href="LP20-Printer-Controller#lp-controlstatus-b-register-lpcsrb">Control/Status Register B (CSRB)</a></li>
              <li><a href="LP20-Printer-Controller#lp-bus-address-register-lpbar">Bus Address Register (BAR)</a></li>
              <li><a href="LP20-Printer-Controller#lp-byte-count-register-lpbctr">Byte Count Register (BCTR)</a></li>
              <li><a href="LP20-Printer-Controller#lp-page-count-register-lppctr">Page Count Register (PCTR)</a></li>
              <li><a href="LP20-Printer-Controller#lp-ram-data-register-lpramd">RAM Data Register (RAMD)</a></li>
              <li><a href="LP20-Printer-Controller#lp-column-counter-register-lpcctr--character-buffer-register-lpcbuf">Column Counter Register (CCTR) / Character Buffer Register (CBUF)</a></li>
              <li><a href="LP20-Printer-Controller#lp-checksum-register-lpcksm--printer-data-register-lppdat">Printer Data Register (PDAT) / Checksum Register (CKSM)</a></li>
            </ul>
          </li>
          <li><a href="LP20-Printer-Controller#lp-interrupts">LP20 Interrupts</a></li>
          <li><a href="LP20-Printer-Controller#lp-modes">LP20 Modes</a>
            <ul style="list-style: none;">
              <li><a href="LP20-Printer-Controller#lp-print-mode">Print Mode</a></li>
              <li><a href="LP20-Printer-Controller#lp-test-mode">Test Mode</a></li>
              <li><a href="LP20-Printer-Controller#lp-load-davfu-mode">Load DAVFU Mode</a></li>
              <li><a href="LP20-Printer-Controller#lp-load-translation-ram-mode">Load Translation RAM Mode</a></li>
            </ul>
          </li>
          <li><a href="LP20-Printer-Controller#lp-fpga-status">FPGA Status</a></li>
        </ul>
      </li>
<!-- FPGA/LP26 -->
      <li><a href="LP26-Line-Printer">LP26 Line Printer</a>
        <ul style="list-style: none;">
          <li><a href="LP26-Line-Printer#lp-lp26-vertical-format-units">Vertical Format Units</a>
            <ul style="list-style: none;">
              <li><a href="LP26-Line-Printer#tape-controlled-vertical-format-unit-tcvfu">Tape Controlled Vertical Format Units (TCVFU)</a></li>
              <li><a href="LP26-Line-Printer#direct-access-vertical-format-unit-davfu">Direct Access Vertical Format Units (DAVFU)</a></li>
              <li><a href="LP26-Line-Printer#error-conditions">Error Conditions and Responses</a></li>
            </ul>
          </li>
        </ul>
      </li>
<!-- FPGA/DUP11 -->
      <li><a href="DUP11-Bit-Synchronous-Serial-Interface">DUP11 Bit Synchronous Serial Interface</a>
        <ul style="list-style: none;">
          <li><a href="DUP11-Bit-Synchronous-Serial-Interface#dup-synchronous-serial-protocols">Synchronous Serial Protocols</a>
            <ul style="list-style: none;">
              <li><a href="DUP11-Bit-Synchronous-Serial-Interface#dup-sdlcadccp-protocol">SDLC/ADCCP Protocol</a></li>
              <li><a href="DUP11-Bit-Synchronous-Serial-Interface#dup-ddcmpbisync-protocol">DDCMP/BISYNC Protocol</a></li>
            </ul>
          </li>
          <li><a href="DUP11-Bit-Synchronous-Serial-Interface#dup-dup11-registers">DUP11 Registers</a>
            <ul style="list-style: none;">
              <li><a href="DUP11-Bit-Synchronous-Serial-Interface#dup-receiver-controlstatus-register-rxcsr">DUP11 Receiver Control/Status Register (RXCSR)</a></li>
              <li><a href="DUP11-Bit-Synchronous-Serial-Interface#dup-received-data-buffer-rxdbuf">DUP11 Received Data Buffer (RXDBUF)</a></li>
              <li><a href="DUP11-Bit-Synchronous-Serial-Interface#dup-parameter-controlstatus-register-parcsr">DUP11 Parameter Control/Status Register (PARCSR)</a></li>
              <li><a href="DUP11-Bit-Synchronous-Serial-Interface#dup-transmitter-controlstatus-register-txcsr">DUP11 Transmitter Control/Status Register (TXCSR)</a></li>
              <li><a href="DUP11-Bit-Synchronous-Serial-Interface#dup-transmitter-data-buffer-txdbuf">DUP11 Transmitter Data Buffer (TXDBUF)</a></li>
            </ul>
          </li>
          <li><a href="DUP11-Bit-Synchronous-Serial-Interface#dup-interrupts">DUP11 Interrupts</a>
            <ul style="list-style: none;">
              <li><a href="DUP11-Bit-Synchronous-Serial-Interface#dup-receiver-interrupt">Receiver Interrupt</a></li>
              <li><a href="DUP11-Bit-Synchronous-Serial-Interface#dup-transmitter-interrupt">Transmitter Interrupt</a></li>
            </ul>
          </li>
          <li><a href="DUP11-Bit-Synchronous-Serial-Interface#dup-fpga-status">FPGA Status</a></li>
        </ul>
      </li>
<!-- FPGA/KMC11 -->
      <li><a href="KMC11-General-Purpose-Microprocessor">KMC11 General Purpose Microprocessor</a>
        <ul style="list-style: none;">
          <li><a href="KMC11-General-Purpose-Microprocessor#kmc-kmc11-register-summary">KMC11 Interface Registers</a>
            <ul style="list-style: none;">
              <li><a href="KMC11-General-Purpose-Microprocessor#kmc-control-and-status-registers">KMC11 Control and Status Registers</a></li>
              <li><a href="KMC11-General-Purpose-Microprocessor#kmc-maintenance-register">KMC11 Maintenance Register</a></li>
              <li><a href="KMC11-General-Purpose-Microprocessor#kmc-maintenance-address-register">KMC11 Maintenance Address Register</a></li>
              <li><a href="KMC11-General-Purpose-Microprocessor#kmc-maintenance-instruction-register">KMC11 Maintenance Instruction Register</a></li>
            </ul>
          </li>
          <li><a href="KMC11-General-Purpose-Microprocessor#kmc-microprocessor-registers">KMC11 Microprocessor Registers</a>
            <ul style="list-style: none;">
              <li><a href="KMC11-General-Purpose-Microprocessor#kmc-misc-register-kmcmisc">KMC11 MISC Register</a></li>
              <li><a href="KMC11-General-Purpose-Microprocessor#kmc-npr-control-register-kmcnprc">KMC11 NPR Control Register</a></li>
            </ul>
          </li>
          <li><a href="KMC11-General-Purpose-Microprocessor#kmc-dskma-transcript">DSKMA Transcript</a></li>
          <li><a href="KMC11-General-Purpose-Microprocessor#kmc-status">KMC11 Status</a></li>
        </ul>
      </li>
<!-- FPGA/TCU -->
      <li><a href="Timing-Control-Unit-(TCU)">Timing Control Unit (TCU)</a>
        <ul style="list-style: none;">
          <li><a href="Timing-Control-Unit-(TCU)">TCU: Register Set</a>
            <ul style="list-style: none;">
              <li><a href="Timing-Control-Unit-%28TCU%29/#tcu-the-year-month-and-day-control">Year, Month, Day</a></li>
              <li><a href="Timing-Control-Unit-%28TCU%29/#tcu-the-hours-and-minutes-control">Hour, Minutes</a></li>
              <li><a href="Timing-Control-Unit-%28TCU%29/#tcu-the-seconds-control">Seconds</a></li>
              <li><a href="Timing-Control-Unit-%28TCU%29/#tcu-status-register">Status</a></li>
            </ul>
          </li>
        </ul>
      </li>
<!-- FPGA/UBE -->
      <li><a href="Unibus-Adapter-Exerciser">Unibus Adapter Exerciser (UBE)</a>
        <ul style="list-style: none;">
          <li><a href="Unibus-Adapter-Exerciser#ube-interface-registers">UBE Register Set</a>
            <ul style="list-style: none;">
              <li><a href="Unibus-Adapter-Exerciser#ube-data-buffer-register-ubedb">UBE Data Buffer Register(UBEDB)</a></li>
              <li><a href="Unibus-Adapter-Exerciser#ube-cycle-count-register-ubecc">UBE Cycle Count Register (UBECC)</a></li>
              <li><a href="Unibus-Adapter-Exerciser#ube-buffer-address-register-ubeba">UBE Base Address Register(UBEBA)</a></li>
              <li><a href="Unibus-Adapter-Exerciser#ube-controlstatus-register-1-ubecsr1">UBE Control/Status Register #1 (UBECSR1)</a></li>
              <li><a href="Unibus-Adapter-Exerciser#ube-clear-error-register-ubeclr">UBE Clear Error Register(UBECLR)</a></li>
              <li><a href="Unibus-Adapter-Exerciser#ube-controlstatus-register-2-ubecsr2">UBE Control/Status Register #2 (UBECSR2)</a></li>
              <li><a href="Unibus-Adapter-Exerciser#ube-simultaneous-go-register-simgo">UBE Simultaneous GO Register(SIMGO)</a></li>
            </ul>
          </li>
          <li><a href="Unibus-Adapter-Exerciser#ube-status">UBE Status</a></li>
        </ul>
      </li>
    </ul>
  </li>

  <!-- Software -->

  <li>Software:
    <ul style="list-style: none;">
      <li><a href="Benchmarks">Benchmarks</a></li>
      <li><a href="Creating-the-REDPACK">Creating the REDPACK</a></li>
      <li><a href="Exploring-the-REDPACK">Exploring the REDPACK</a></li>
      <li><a href="Building-the-Microcode">Building the Microcode</a></li>
    </ul>
  </li>

</ul>


