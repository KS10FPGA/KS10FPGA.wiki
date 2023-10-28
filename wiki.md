<!--
Copyright 2023 Rob Doyle
SPDX-License-Identifier: GPL-2.0
Filename: TOC.md
-->

<p align="center">
  <font size="28">
    <br>
    <br>
    <br>
    <br>
    <br>
    <b>The KS10 FPGA Project</b>
    <br>
    <br>
    <br>
    <br>
    <br>
    <br>
    <br>
  </font>
</p>

<p align="left">
  Copyright 2023<br>
  Rob Doyle<br>
  doyle (at) cox (dot) net
</p>

<p>
  <font size="28">
    <br>
    <br>
    <br>
    <br>
  </font>
</p>

<h1>Table of Contents</h1>
<p>
&nbsp;&nbsp;1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="/wiki/wiki#1-the-ks10-fpga-project">The KS10 FPGA Project</a><br>
&nbsp;&nbsp;1.1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="/wiki/wiki#11-project-goals">Project Goals</a><br>
&nbsp;&nbsp;1.2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The&nbsp;DEC&nbsp;KS10<br>
&nbsp;&nbsp;1.3&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The&nbsp;KS10&nbsp;FPGA<br>
&nbsp;&nbsp;1.4&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;KS10&nbsp;FPGA&nbsp;Status<br>
&nbsp;&nbsp;1.5&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DEC&nbsp;KS10&nbsp;Documentation<br>
&nbsp;&nbsp;2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The&nbsp;Host&nbsp;Computer&nbsp;System<br>
&nbsp;&nbsp;2.1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Cloning&nbsp;the&nbsp;KS10&nbsp;FPGA&nbsp;Github&nbsp;Repository<br>
&nbsp;&nbsp;2.2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The&nbsp;Installation&nbsp;Tree<br>
&nbsp;&nbsp;2.3&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Building&nbsp;the&nbsp;Console&nbsp;Processor&nbsp;Executable<br>
&nbsp;&nbsp;2.3.1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Cygwin&nbsp;Software&nbsp;Build<br>
&nbsp;&nbsp;2.3.2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Windows&nbsp;Subsystem&nbsp;for&nbsp;Linux&nbsp;(WSL)&nbsp;Software&nbsp;Build<br>
&nbsp;&nbsp;2.3.3&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;On&nbsp;Target&nbsp;Software&nbsp;Build<br>
&nbsp;&nbsp;2.4&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;FPGA&nbsp;Firmware&nbsp;Tooling<br>
&nbsp;&nbsp;2.4.1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Quartus&nbsp;18.1&nbsp;for&nbsp;Windows&nbsp;FPGA&nbsp;Firmware&nbsp;Build&nbsp;Process<br>
&nbsp;&nbsp;2.4.2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Quartus&nbsp;21.1&nbsp;for&nbsp;Windows&nbsp;FPGA&nbsp;Firmware&nbsp;Build&nbsp;Process<br>
&nbsp;&nbsp;2.4.3&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Quartus&nbsp;21.1&nbsp;for&nbsp;Linux/WSL&nbsp;FPGA&nbsp;Firmware&nbsp;Build&nbsp;Process<br>
&nbsp;&nbsp;2.5&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Building&nbsp;the&nbsp;FPGA&nbsp;Firmware<br>
&nbsp;&nbsp;2.5.1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;FPGA&nbsp;Firmware&nbsp;Build&nbsp;Rules<br>
&nbsp;&nbsp;2.6&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Building&nbsp;the&nbsp;Custom&nbsp;KS10&nbsp;Development&nbsp;Tools<br>
&nbsp;&nbsp;2.6.1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;asm10<br>
&nbsp;&nbsp;2.6.2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;tapeutils<br>
&nbsp;&nbsp;2.6.3&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;sav2verilog<br>
&nbsp;&nbsp;2.6.4&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Merge18&nbsp;and&nbsp;merge36<br>
&nbsp;&nbsp;2.7&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Co-simulating&nbsp;the&nbsp;FPGA&nbsp;RTL&nbsp;and&nbsp;PDP-10&nbsp;Software<br>
&nbsp;&nbsp;2.7.1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Simulating&nbsp;with&nbsp;ModelSim<br>
&nbsp;&nbsp;2.7.1.1&nbsp;&nbsp;&nbsp;&nbsp;ModelSim&nbsp;Limitations<br>
&nbsp;&nbsp;2.7.2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Simulating&nbsp;with&nbsp;QuestaSim<br>
&nbsp;&nbsp;2.7.3&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Simulation&nbsp;using&nbsp;Icarus&nbsp;Verilog<br>
&nbsp;&nbsp;2.7.4&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Co-simulating&nbsp;FPGA&nbsp;and&nbsp;PDP-10&nbsp;Software<br>
&nbsp;&nbsp;2.7.5&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Extracting&nbsp;the&nbsp;RED&nbsp;PACK&nbsp;from&nbsp;Magtape<br>
&nbsp;&nbsp;2.8&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Extracting&nbsp;the&nbsp;KS10&nbsp;Diagnostics&nbsp;from&nbsp;Magtape<br>
&nbsp;&nbsp;2.9&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Initializing&nbsp;the&nbsp;RP06&nbsp;Disk&nbsp;Drives<br>
&nbsp;&nbsp;2.9.1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Background<br>
&nbsp;&nbsp;2.9.2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Disk&nbsp;Partitioning<br>
&nbsp;&nbsp;2.9.3&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Disk&nbsp;Formatting<br>
&nbsp;&nbsp;2.9.4&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Cygwin&nbsp;Programming&nbsp;Procedure<br>
&nbsp;&nbsp;2.9.4.1&nbsp;&nbsp;&nbsp;&nbsp;Step&nbsp;1:&nbsp;Select&nbsp;the&nbsp;disk&nbsp;device<br>
&nbsp;&nbsp;2.9.4.2&nbsp;&nbsp;&nbsp;&nbsp;Step&nbsp;2:&nbsp;Programming&nbsp;the&nbsp;selected&nbsp;disk&nbsp;device<br>
&nbsp;&nbsp;2.9.5&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;WSL&nbsp;Programming&nbsp;Procedure<br>
&nbsp;&nbsp;2.9.6&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Linux&nbsp;Programming&nbsp;Procedure<br>
&nbsp;&nbsp;3&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Console&nbsp;Processor<br>
&nbsp;&nbsp;3.1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Status<br>
&nbsp;&nbsp;4&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Console&nbsp;Hardware<br>
&nbsp;&nbsp;4.1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Target&nbsp;Hardware<br>
&nbsp;&nbsp;4.1.1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DE10-NANO&nbsp;Development&nbsp;Kit<br>
&nbsp;&nbsp;4.1.2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Intel&nbsp;Cyclone&nbsp;5&nbsp;System&nbsp;on&nbsp;a&nbsp;Chip<br>
&nbsp;&nbsp;4.1.3&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;KS10&nbsp;FPGA&nbsp;Daughter&nbsp;Board<br>
&nbsp;&nbsp;4.1.4&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;USB&nbsp;Hub<br>
&nbsp;&nbsp;4.2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Schematic&nbsp;and&nbsp;PWB&nbsp;Layout&nbsp;Design&nbsp;Information<br>
&nbsp;&nbsp;4.3&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;My&nbsp;Target&nbsp;Configuration<br>
&nbsp;&nbsp;4.3.1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;WiFi<br>
&nbsp;&nbsp;4.4&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Other&nbsp;Issues&nbsp;that&nbsp;needed&nbsp;to&nbsp;be&nbsp;solved.<br>
&nbsp;&nbsp;4.5&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Hardware&nbsp;Status<br>
&nbsp;&nbsp;5&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;BUS:&nbsp;KS10&nbsp;Backplane&nbsp;Bus&nbsp;Cycles<br>
&nbsp;&nbsp;5.1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;BUS:&nbsp;KS10&nbsp;Address&nbsp;Bus<br>
&nbsp;&nbsp;5.2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;BUS:&nbsp;KS10&nbsp;Data&nbsp;Bus<br>
&nbsp;&nbsp;5.2.1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;BUS:&nbsp;KS10&nbsp;Bus&nbsp;Cycles<br>
&nbsp;&nbsp;5.2.2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;BUS:&nbsp;KS10&nbsp;Memory&nbsp;Read&nbsp;and&nbsp;Write&nbsp;Cycles<br>
&nbsp;&nbsp;5.2.2.1&nbsp;&nbsp;&nbsp;&nbsp;BUS:&nbsp;KS10&nbsp;Memory&nbsp;Read&nbsp;Cycle<br>
&nbsp;&nbsp;5.2.2.2&nbsp;&nbsp;&nbsp;&nbsp;BUS:&nbsp;KS10&nbsp;Memory&nbsp;Write&nbsp;Cycle<br>
&nbsp;&nbsp;5.2.3&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;BUS:&nbsp;KS10&nbsp;IO&nbsp;Read&nbsp;and&nbsp;Write&nbsp;Cycle<br>
&nbsp;&nbsp;5.2.3.1&nbsp;&nbsp;&nbsp;&nbsp;BUS:&nbsp;KS10&nbsp;Word&nbsp;IO&nbsp;Read&nbsp;Cycle&nbsp;(36-bit&nbsp;or&nbsp;16-bit)<br>
&nbsp;&nbsp;5.2.3.2&nbsp;&nbsp;&nbsp;&nbsp;BUS:&nbsp;KS10&nbsp;Byte&nbsp;IO&nbsp;Read&nbsp;Cycle<br>
&nbsp;&nbsp;5.2.3.3&nbsp;&nbsp;&nbsp;&nbsp;BUS:&nbsp;KS10&nbsp;Word&nbsp;IO&nbsp;Write&nbsp;Cycle&nbsp;(36-bit&nbsp;or&nbsp;16-bit)<br>
&nbsp;&nbsp;5.2.3.4&nbsp;&nbsp;&nbsp;&nbsp;BUS:&nbsp;KS10&nbsp;Byte&nbsp;IO&nbsp;Write&nbsp;Cycle<br>
&nbsp;&nbsp;5.2.4&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;BUS:&nbsp;KS10&nbsp;Who&nbsp;Are&nbsp;You&nbsp;(WRU)&nbsp;Cycle<br>
&nbsp;&nbsp;5.2.5&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;BUS:&nbsp;KS10&nbsp;Interrupt&nbsp;Vector&nbsp;Cycle<br>
&nbsp;&nbsp;5.3&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;BUS:&nbsp;KS10&nbsp;Interrupt&nbsp;Sequence<br>
&nbsp;&nbsp;6&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CON:&nbsp;KS10&nbsp;Console&nbsp;Interface<br>
&nbsp;&nbsp;6.1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CON:&nbsp;KS10&nbsp;Interface&nbsp;Register&nbsp;Set<br>
&nbsp;&nbsp;6.1.1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CON:&nbsp;KS10&nbsp;Console&nbsp;Address&nbsp;Register&nbsp;(CONAR)<br>
&nbsp;&nbsp;6.1.2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CON:&nbsp;KS10&nbsp;Console&nbsp;Data&nbsp;Register&nbsp;(CONDR)<br>
&nbsp;&nbsp;6.1.3&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CON:&nbsp;KS10&nbsp;Console&nbsp;Instruction&nbsp;Register&nbsp;(CONIR)<br>
&nbsp;&nbsp;6.1.4&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CON:&nbsp;KS10&nbsp;Console&nbsp;Control/Status&nbsp;Register&nbsp;(CONCSR)<br>
&nbsp;&nbsp;6.1.5&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CON:&nbsp;DZ11&nbsp;Console&nbsp;Control&nbsp;Register&nbsp;(DZCCR)<br>
&nbsp;&nbsp;6.1.6&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CON:&nbsp;LP20&nbsp;Console&nbsp;Control&nbsp;Register&nbsp;(LPCCR)<br>
&nbsp;&nbsp;6.1.7&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CON:&nbsp;Magtape&nbsp;Console&nbsp;Control&nbsp;Register&nbsp;(MTCCR)<br>
&nbsp;&nbsp;6.1.8&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CON:&nbsp;RP&nbsp;Console&nbsp;Control&nbsp;Register&nbsp;(RPCCR)<br>
&nbsp;&nbsp;6.1.9&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CON:&nbsp;DUP11&nbsp;Console&nbsp;Control&nbsp;Register&nbsp;(DUPCCR)<br>
&nbsp;&nbsp;6.1.10&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CON:&nbsp;KMC11&nbsp;Control&nbsp;Register&nbsp;(KMCCCR)<br>
&nbsp;&nbsp;6.1.11&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CON:&nbsp;KS10&nbsp;Breakpoint&nbsp;Address&nbsp;Registers&nbsp;(BRAR[0:3])<br>
&nbsp;&nbsp;6.1.12&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CON:&nbsp;KS10&nbsp;Breakpoint&nbsp;Mask&nbsp;Registers&nbsp;(BRMR[0:3])<br>
&nbsp;&nbsp;6.1.13&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CON:&nbsp;KS10&nbsp;Instruction&nbsp;Trace&nbsp;Register&nbsp;(ITR)<br>
&nbsp;&nbsp;6.1.14&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CON:&nbsp;PC&nbsp;and&nbsp;IR&nbsp;(PCIR)&nbsp;Registers<br>
&nbsp;&nbsp;6.1.15&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CON:&nbsp;MT&nbsp;Data&nbsp;Interface&nbsp;Register&nbsp;(MTDIR)<br>
&nbsp;&nbsp;6.1.16&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CON:&nbsp;MT&nbsp;Debug&nbsp;Register&nbsp;(MTDEBUG)<br>
&nbsp;&nbsp;6.1.17&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CON:&nbsp;RP&nbsp;Debug&nbsp;Register&nbsp;(RPDEBUG)<br>
&nbsp;&nbsp;6.1.18&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CON:&nbsp;KS10&nbsp;Firmware&nbsp;Version&nbsp;Register&nbsp;(FVR)<br>
&nbsp;&nbsp;6.2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CON:&nbsp;KS10&nbsp;Control&nbsp;Interface<br>
&nbsp;&nbsp;6.2.1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CON:&nbsp;The&nbsp;RUN&nbsp;bit<br>
&nbsp;&nbsp;6.2.2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CON:&nbsp;The&nbsp;CONT&nbsp;bit<br>
&nbsp;&nbsp;6.2.3&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CON:&nbsp;The&nbsp;EXEC&nbsp;bit<br>
&nbsp;&nbsp;6.3&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CON:&nbsp;KS10&nbsp;Console&nbsp;Communications&nbsp;Area<br>
&nbsp;&nbsp;6.3.1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CON:&nbsp;KS10&nbsp;Halt&nbsp;Switch<br>
&nbsp;&nbsp;6.3.2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CON:&nbsp;KS10&nbsp;Keep&nbsp;Alive&nbsp;Word<br>
&nbsp;&nbsp;6.3.3&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CON:&nbsp;KS10&nbsp;CTY&nbsp;Input&nbsp;Word<br>
&nbsp;&nbsp;6.3.4&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CON:&nbsp;KS10&nbsp;CTY&nbsp;Output&nbsp;Word<br>
&nbsp;&nbsp;6.3.5&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CON:&nbsp;KS10&nbsp;KLINIK&nbsp;Input&nbsp;Word<br>
&nbsp;&nbsp;6.3.6&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CON:&nbsp;KS10&nbsp;KLINIK&nbsp;Output&nbsp;Word<br>
&nbsp;&nbsp;6.3.7&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CON:&nbsp;KS10&nbsp;Boot&nbsp;RH11&nbsp;Address<br>
&nbsp;&nbsp;6.3.8&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CON:&nbsp;KS10&nbsp;Boot&nbsp;Unit&nbsp;Number<br>
&nbsp;&nbsp;6.3.9&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CON:&nbsp;Magtape&nbsp;Parameters<br>
&nbsp;&nbsp;6.4&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CON:&nbsp;Console&nbsp;Status<br>
&nbsp;&nbsp;7&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;KS10:&nbsp;The&nbsp;KS10&nbsp;FPGA&nbsp;Block&nbsp;Diagram<br>
&nbsp;&nbsp;8&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CPU:&nbsp;The&nbsp;KS10&nbsp;CPU<br>
&nbsp;&nbsp;8.1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CPU:&nbsp;Functional&nbsp;Blocks<br>
&nbsp;&nbsp;8.1.1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CPU:&nbsp;Arithmetic&nbsp;Logic&nbsp;Unit&nbsp;(ALU)<br>
&nbsp;&nbsp;8.1.2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CPU:&nbsp;Arithmetic&nbsp;Processor&nbsp;Flags&nbsp;(APR)<br>
&nbsp;&nbsp;8.1.3&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CPU:&nbsp;Backplane&nbsp;Bus&nbsp;Interface&nbsp;(BUS)<br>
&nbsp;&nbsp;8.1.4&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CPU:&nbsp;DBM&nbsp;Multiplexer&nbsp;(DBM)<br>
&nbsp;&nbsp;8.1.5&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CPU:&nbsp;DBUS&nbsp;Multiplexer&nbsp;(DBUS)<br>
&nbsp;&nbsp;8.1.6&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CPU:&nbsp;Byte&nbsp;Dispatch&nbsp;(DISP_BYTE)<br>
&nbsp;&nbsp;8.1.7&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CPU:&nbsp;Next&nbsp;Instruction&nbsp;Dispatch&nbsp;(DISP_NI)<br>
&nbsp;&nbsp;8.1.8&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CPU:&nbsp;Page&nbsp;Fail&nbsp;/&nbsp;Interrupt&nbsp;Dispatch&nbsp;(DISP_PF)<br>
&nbsp;&nbsp;8.1.9&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CPU:&nbsp;Console&nbsp;Interface&nbsp;(INTF)<br>
&nbsp;&nbsp;8.1.10&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CPU:&nbsp;Microsequencer&nbsp;(USEQ)<br>
&nbsp;&nbsp;8.1.10.1&nbsp;&nbsp;&nbsp;CPU:&nbsp;Microsequencer&nbsp;Dispatch&nbsp;(DISPATCH)<br>
&nbsp;&nbsp;8.1.10.2&nbsp;&nbsp;&nbsp;CPU:&nbsp;Microsequencer&nbsp;Skip&nbsp;(SKIP)<br>
&nbsp;&nbsp;8.1.10.3&nbsp;&nbsp;&nbsp;CPU:&nbsp;Microsequencer&nbsp;Stack&nbsp;(STACK)<br>
&nbsp;&nbsp;8.1.10.4&nbsp;&nbsp;&nbsp;CPU:&nbsp;Microsequencer&nbsp;Control&nbsp;ROM&nbsp;(CROM)<br>
&nbsp;&nbsp;8.1.10.5&nbsp;&nbsp;&nbsp;CPU:&nbsp;Microsequencer&nbsp;Dispatch&nbsp;ROM&nbsp;(DROM)<br>
&nbsp;&nbsp;8.1.11&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CPU:&nbsp;Non-existent&nbsp;Device&nbsp;(NXD)<br>
&nbsp;&nbsp;8.1.12&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CPU:&nbsp;Non-existent&nbsp;Memory&nbsp;(NXM)<br>
&nbsp;&nbsp;8.1.13&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CPU:&nbsp;Pager&nbsp;(PAGER)<br>
&nbsp;&nbsp;8.1.14&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CPU:&nbsp;PC&nbsp;Flags&nbsp;(PCFLAGS)<br>
&nbsp;&nbsp;8.1.15&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CPU:&nbsp;Priority&nbsp;Interrupt&nbsp;(PI)<br>
&nbsp;&nbsp;8.1.16&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CPU:&nbsp;Previous&nbsp;Context&nbsp;(PXCT)<br>
&nbsp;&nbsp;8.1.17&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CPU:&nbsp;KS10&nbsp;RAM&nbsp;File&nbsp;(RAMFILE)<br>
&nbsp;&nbsp;8.1.18&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CPU:&nbsp;Instruction&nbsp;Register&nbsp;(IR)<br>
&nbsp;&nbsp;8.1.19&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CPU:&nbsp;Step&nbsp;Count&nbsp;Adder&nbsp;(SCAD)<br>
&nbsp;&nbsp;8.1.20&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CPU:&nbsp;Interval&nbsp;Timer&nbsp;(TIMER)<br>
&nbsp;&nbsp;8.2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CPU:&nbsp;Performance&nbsp;/&nbsp;DSKFAA0&nbsp;Benchmark&nbsp;Summary<br>
&nbsp;&nbsp;8.3&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CPU:&nbsp;Status<br>
&nbsp;&nbsp;9&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;MEM:&nbsp;DEC&nbsp;KS10&nbsp;Memory&nbsp;Controller&nbsp;<br>
&nbsp;&nbsp;9.1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;MEM:&nbsp;ADP&nbsp;Modifications&nbsp;to&nbsp;Memory&nbsp;Controller<br>
&nbsp;&nbsp;9.2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;MEM:&nbsp;Memory&nbsp;Controller&nbsp;Register&nbsp;Set<br>
&nbsp;&nbsp;9.2.1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;MEM:&nbsp;Memory&nbsp;Status&nbsp;Register&nbsp;(MSR)<br>
&nbsp;&nbsp;9.3&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;MEM:&nbsp;SSRAM&nbsp;Memory&nbsp;Interface<br>
&nbsp;&nbsp;9.3.1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;MEM:&nbsp;x18-bit&nbsp;SSRAM&nbsp;Interface<br>
&nbsp;&nbsp;9.3.1.1&nbsp;&nbsp;&nbsp;&nbsp;MEM:&nbsp;SSRAM&nbsp;Read&nbsp;and&nbsp;Write&nbsp;Cycles<br>
&nbsp;&nbsp;9.3.1.1.1&nbsp;&nbsp;MEM:&nbsp;SSRAM&nbsp;Read&nbsp;Cycle<br>
&nbsp;&nbsp;9.3.1.2&nbsp;&nbsp;&nbsp;&nbsp;MEM:&nbsp;SSRAM&nbsp;Write&nbsp;Cycle<br>
&nbsp;&nbsp;9.3.2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;MEM:&nbsp;36-bit&nbsp;SSRAM&nbsp;Interface<br>
&nbsp;&nbsp;9.3.2.1&nbsp;&nbsp;&nbsp;&nbsp;MEM:&nbsp;SSRAM&nbsp;Read&nbsp;Cycle<br>
&nbsp;&nbsp;9.3.2.2&nbsp;&nbsp;&nbsp;&nbsp;MEM:&nbsp;SSRAM&nbsp;Write&nbsp;Cycle<br>
&nbsp;&nbsp;9.4&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;MEM:&nbsp;Status<br>
&nbsp;&nbsp;10&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;UBA:&nbsp;IO&nbsp;Bus&nbsp;Bridge<br>
&nbsp;&nbsp;10.1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;UBA:&nbsp;Register&nbsp;Set<br>
&nbsp;&nbsp;10.1.1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;UBA:&nbsp;Status&nbsp;Register&nbsp;(UBASR)<br>
&nbsp;&nbsp;10.1.2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;UBA:&nbsp;Maintenance&nbsp;Register&nbsp;(UBAMR)<br>
&nbsp;&nbsp;10.2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;UBA:&nbsp;Address&nbsp;Translation&nbsp;(Paging)<br>
&nbsp;&nbsp;10.2.1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;UBA:&nbsp;Paging&nbsp;Memory&nbsp;(UBAPAG)<br>
&nbsp;&nbsp;10.2.2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;UBA:&nbsp;Page&nbsp;Failure<br>
&nbsp;&nbsp;10.3&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;UBA:&nbsp;IO&nbsp;Data&nbsp;Translation<br>
&nbsp;&nbsp;10.4&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;UBA:&nbsp;DSUBA&nbsp;Transcripts<br>
&nbsp;&nbsp;10.4.1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;UBA:&nbsp;DSUBA&nbsp;Transcript&nbsp;With&nbsp;No&nbsp;UBEs&nbsp;Attached<br>
&nbsp;&nbsp;10.4.2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;UBA:&nbsp;DSUBA&nbsp;Transcript&nbsp;With&nbsp;UBEs&nbsp;Attached<br>
&nbsp;&nbsp;10.5&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;UBA:&nbsp;Status<br>
&nbsp;&nbsp;11&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;RH:&nbsp;Massbus&nbsp;Controller<br>
&nbsp;&nbsp;11.1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;RH:&nbsp;Register&nbsp;Set&nbsp;Summary<br>
&nbsp;&nbsp;11.2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;RH:&nbsp;Massbus&nbsp;Register&nbsp;Set<br>
&nbsp;&nbsp;11.2.1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;RH:&nbsp;Control&nbsp;and&nbsp;Status&nbsp;#1&nbsp;(RHCS1)&nbsp;Register<br>
&nbsp;&nbsp;11.2.2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;RH:&nbsp;Word&nbsp;Count&nbsp;(RHWC)&nbsp;Register<br>
&nbsp;&nbsp;11.2.3&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;RH:&nbsp;Bus&nbsp;Address&nbsp;(RHBA)&nbsp;Register<br>
&nbsp;&nbsp;11.2.4&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;RH:&nbsp;Control&nbsp;and&nbsp;Status&nbsp;#2&nbsp;(RHCS2)&nbsp;Register<br>
&nbsp;&nbsp;11.2.5&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;RH:&nbsp;Data&nbsp;Buffer&nbsp;(RHDB)&nbsp;Register<br>
&nbsp;&nbsp;11.3&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;RH:&nbsp;Interrupts<br>
&nbsp;&nbsp;11.4&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;RH:&nbsp;Status<br>
&nbsp;&nbsp;12&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;RP:&nbsp;Massbus&nbsp;Disk&nbsp;Controller&nbsp;(RP)<br>
&nbsp;&nbsp;12.1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;RP:&nbsp;Massbus&nbsp;Disk&nbsp;Controller&nbsp;Implementation<br>
&nbsp;&nbsp;12.2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;RP:&nbsp;Disk&nbsp;Parameters<br>
&nbsp;&nbsp;12.3&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;RP:&nbsp;Compatibility&nbsp;between&nbsp;Massbus&nbsp;Disk&nbsp;Drives&nbsp;and&nbsp;the&nbsp;SD&nbsp;Card<br>
&nbsp;&nbsp;12.3.1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;RP:&nbsp;Sector&nbsp;Size<br>
&nbsp;&nbsp;12.3.2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;RP:&nbsp;Sector&nbsp;Addressing<br>
&nbsp;&nbsp;12.3.3&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;RP:&nbsp;Data&nbsp;Transfer&nbsp;Rates<br>
&nbsp;&nbsp;12.3.4&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;RP:&nbsp;Seek&nbsp;time&nbsp;and&nbsp;Search&nbsp;Time<br>
&nbsp;&nbsp;12.3.5&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;RP:&nbsp;Partial&nbsp;Reads&nbsp;and&nbsp;Writes<br>
&nbsp;&nbsp;12.3.6&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;RP:&nbsp;The&nbsp;RP06&nbsp;Disk&nbsp;in&nbsp;Detail<br>
&nbsp;&nbsp;12.4&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;RP:&nbsp;Device&nbsp;Registers&nbsp;Summary<br>
&nbsp;&nbsp;12.5&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;RP:&nbsp;Register&nbsp;Set<br>
&nbsp;&nbsp;12.5.1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;RP:&nbsp;Control&nbsp;and&nbsp;Status&nbsp;#1&nbsp;Register&nbsp;(RPCS1)<br>
&nbsp;&nbsp;12.5.2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;RP:&nbsp;Disk&nbsp;Address&nbsp;Register&nbsp;(RPDA)<br>
&nbsp;&nbsp;12.5.3&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;RP:&nbsp;Drive&nbsp;Status&nbsp;Register&nbsp;(RPDS)<br>
&nbsp;&nbsp;12.5.4&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;RP:&nbsp;Error&nbsp;#1&nbsp;Register&nbsp;(RPER1)<br>
&nbsp;&nbsp;12.5.5&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;RP:&nbsp;Attention&nbsp;Summary&nbsp;Register&nbsp;(RPAS)<br>
&nbsp;&nbsp;12.5.6&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;RP:&nbsp;Look&nbsp;Ahead&nbsp;Register&nbsp;(RPLA)<br>
&nbsp;&nbsp;12.5.7&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;RP:&nbsp;Maintenance&nbsp;Register&nbsp;(RPMR)<br>
&nbsp;&nbsp;12.5.8&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;RP:&nbsp;Drive&nbsp;Type&nbsp;Register&nbsp;(RPDT)<br>
&nbsp;&nbsp;12.5.9&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;RP:&nbsp;Serial&nbsp;Number&nbsp;Register&nbsp;(RPSN)<br>
&nbsp;&nbsp;12.5.10&nbsp;&nbsp;&nbsp;&nbsp;RP:&nbsp;Offset&nbsp;Register&nbsp;(RPOF)<br>
&nbsp;&nbsp;12.5.11&nbsp;&nbsp;&nbsp;&nbsp;RP:&nbsp;Desired&nbsp;Cylinder&nbsp;Register&nbsp;(RPDC)<br>
&nbsp;&nbsp;12.5.12&nbsp;&nbsp;&nbsp;&nbsp;RP:&nbsp;Current&nbsp;Cylinder&nbsp;Register&nbsp;(RPCC)<br>
&nbsp;&nbsp;12.5.13&nbsp;&nbsp;&nbsp;&nbsp;RP:&nbsp;Error&nbsp;Status&nbsp;#2&nbsp;Register&nbsp;(RPER2)<br>
&nbsp;&nbsp;12.5.14&nbsp;&nbsp;&nbsp;&nbsp;RP:&nbsp;Error&nbsp;Status&nbsp;#3&nbsp;Register&nbsp;(RPER3)<br>
&nbsp;&nbsp;12.5.15&nbsp;&nbsp;&nbsp;&nbsp;RP:&nbsp;Error&nbsp;Position&nbsp;Register&nbsp;(RPEC1)<br>
&nbsp;&nbsp;12.5.16&nbsp;&nbsp;&nbsp;&nbsp;RP:&nbsp;Error&nbsp;Pattern&nbsp;Register&nbsp;(RPEC2)<br>
&nbsp;&nbsp;12.6&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;RP:&nbsp;Functions<br>
&nbsp;&nbsp;12.7&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;RP:&nbsp;Status<br>
&nbsp;&nbsp;12.8&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;RP:&nbsp;Emulated&nbsp;Disk&nbsp;Benchmarks<br>
&nbsp;&nbsp;13&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;MT:&nbsp;Massbus&nbsp;Tape&nbsp;Controller&nbsp;(MT)<br>
&nbsp;&nbsp;13.1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;MT:&nbsp;Device&nbsp;Registers&nbsp;Summary<br>
&nbsp;&nbsp;13.2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;MT:&nbsp;Register&nbsp;Set<br>
&nbsp;&nbsp;13.2.1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;MT:&nbsp;Control&nbsp;and&nbsp;Status&nbsp;#1&nbsp;Register&nbsp;(MTCS1)<br>
&nbsp;&nbsp;13.2.2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;MT:&nbsp;Frame&nbsp;Count&nbsp;Register&nbsp;(MTFC)<br>
&nbsp;&nbsp;13.2.3&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;MT:&nbsp;Drive&nbsp;Status&nbsp;Register&nbsp;(MTDS)<br>
&nbsp;&nbsp;13.2.4&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;MT:&nbsp;Error&nbsp;Register&nbsp;(MTER)<br>
&nbsp;&nbsp;13.2.5&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;MT:&nbsp;Attention&nbsp;Summary&nbsp;Register&nbsp;(MTAS)<br>
&nbsp;&nbsp;13.2.6&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;MT:&nbsp;Character&nbsp;Check&nbsp;Register&nbsp;(MTCC)<br>
&nbsp;&nbsp;13.2.7&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;MT:&nbsp;Maintenance&nbsp;Register&nbsp;(MTMR)<br>
&nbsp;&nbsp;13.2.8&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;MT:&nbsp;Drive&nbsp;Type&nbsp;Register&nbsp;(MTDT)<br>
&nbsp;&nbsp;13.2.9&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;MT:&nbsp;Serial&nbsp;Number&nbsp;Register&nbsp;(MTSN)<br>
&nbsp;&nbsp;13.2.10&nbsp;&nbsp;&nbsp;&nbsp;MT:&nbsp;Tape&nbsp;Control&nbsp;Register&nbsp;(MTTC)<br>
&nbsp;&nbsp;13.3&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;MT:&nbsp;Functions<br>
&nbsp;&nbsp;13.4&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;MT:&nbsp;Data&nbsp;Interface&nbsp;Register&nbsp;(MTDIR)<br>
&nbsp;&nbsp;13.5&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;MT:&nbsp;Timing&nbsp;Parameters<br>
&nbsp;&nbsp;13.6&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;MT:&nbsp;Console&nbsp;Processor&nbsp;Software<br>
&nbsp;&nbsp;13.6.1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;MT:&nbsp;Beginning&nbsp;of&nbsp;Tape&nbsp;(BOT)<br>
&nbsp;&nbsp;13.6.2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;MT:&nbsp;End&nbsp;of&nbsp;Tape&nbsp;(EOT)<br>
&nbsp;&nbsp;13.7&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;MT:&nbsp;Tape&nbsp;Formatting<br>
&nbsp;&nbsp;13.7.1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;MT:&nbsp;Tape&nbsp;Format:&nbsp;PDP-10&nbsp;Core&nbsp;Dump&nbsp;Format<br>
&nbsp;&nbsp;13.7.2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;MT:&nbsp;Tape&nbsp;Format:&nbsp;PDP-10&nbsp;Seven&nbsp;Track&nbsp;Format<br>
&nbsp;&nbsp;13.7.3&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;MT:&nbsp;Tape&nbsp;Format:&nbsp;PDP-10&nbsp;ASCII&nbsp;Format<br>
&nbsp;&nbsp;13.7.4&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;MT:&nbsp;Tape&nbsp;Format:&nbsp;PDP-10&nbsp;Compatible&nbsp;Format<br>
&nbsp;&nbsp;13.7.5&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;MT:&nbsp;Tape&nbsp;Format:&nbsp;PDP-11&nbsp;Normal&nbsp;Tape&nbsp;Format<br>
&nbsp;&nbsp;13.7.6&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;MT:&nbsp;Tape&nbsp;Format:&nbsp;PDP-15&nbsp;Normal&nbsp;Tape<br>
&nbsp;&nbsp;13.8&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;MT:&nbsp;RH11/TM03/TU45&nbsp;Status<br>
&nbsp;&nbsp;13.8.1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;MT:&nbsp;Diagnostic&nbsp;Transcripts<br>
&nbsp;&nbsp;13.8.1.1&nbsp;&nbsp;&nbsp;MT:&nbsp;DSTUA&nbsp;Basic&nbsp;Device&nbsp;Diagnostic&nbsp;Results<br>
&nbsp;&nbsp;13.8.1.2&nbsp;&nbsp;&nbsp;MT:&nbsp;DSTUB&nbsp;Reliability&nbsp;Diagnostic&nbsp;Results<br>
&nbsp;&nbsp;13.8.2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;MT:&nbsp;Status<br>
&nbsp;&nbsp;14&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DZ:&nbsp;Terminal&nbsp;Multiplexer<br>
&nbsp;&nbsp;14.1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DZ:&nbsp;DZ11&nbsp;Register&nbsp;Set<br>
&nbsp;&nbsp;14.1.1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DZ:&nbsp;Control&nbsp;and&nbsp;Status&nbsp;Register&nbsp;(DZCSR)<br>
&nbsp;&nbsp;14.1.2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DZ:&nbsp;Receiver&nbsp;Buffer&nbsp;Register&nbsp;(DZRBUF)<br>
&nbsp;&nbsp;14.1.3&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DZ:&nbsp;Line&nbsp;Parameter&nbsp;Register&nbsp;(DZLPR)<br>
&nbsp;&nbsp;14.1.4&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DZ:&nbsp;Transmit&nbsp;Control&nbsp;Register&nbsp;(DZTCR)<br>
&nbsp;&nbsp;14.1.5&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DZ:&nbsp;Modem&nbsp;Status&nbsp;Register&nbsp;(DZMSR)<br>
&nbsp;&nbsp;14.1.6&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DZ:&nbsp;Transmit&nbsp;Data&nbsp;Register&nbsp;(DZTDR)<br>
&nbsp;&nbsp;14.2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DZ:&nbsp;Interrupts<br>
&nbsp;&nbsp;14.2.1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DZ:&nbsp;Transmitter&nbsp;Interrupt<br>
&nbsp;&nbsp;14.2.2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DZ:&nbsp;Receiver&nbsp;Interrupt<br>
&nbsp;&nbsp;14.3&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DZ:&nbsp;Status<br>
&nbsp;&nbsp;15&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;LP:&nbsp;LP20&nbsp;Printer&nbsp;Controller<br>
&nbsp;&nbsp;15.1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;LP:&nbsp;LP20&nbsp;Registers<br>
&nbsp;&nbsp;15.1.1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;LP:&nbsp;Control/Status&nbsp;A&nbsp;Register&nbsp;(LPCSRA)<br>
&nbsp;&nbsp;15.1.2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;LP:&nbsp;Control/Status&nbsp;B&nbsp;Register&nbsp;(LPCSRB)<br>
&nbsp;&nbsp;15.1.3&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;LP:&nbsp;Bus&nbsp;Address&nbsp;Register&nbsp;(LPBAR)<br>
&nbsp;&nbsp;15.1.4&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;LP:&nbsp;Byte&nbsp;Count&nbsp;Register&nbsp;(LPBCTR)<br>
&nbsp;&nbsp;15.1.5&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;LP:&nbsp;Page&nbsp;Count&nbsp;Register&nbsp;(LPPCTR)<br>
&nbsp;&nbsp;15.1.6&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;LP:&nbsp;RAM&nbsp;Data&nbsp;Register&nbsp;(LPRAMD)<br>
&nbsp;&nbsp;15.1.7&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;LP:&nbsp;Column&nbsp;Counter&nbsp;Register&nbsp;(LPCCTR)&nbsp;/&nbsp;Character&nbsp;Buffer&nbsp;Register&nbsp;(LPCBUF)<br>
&nbsp;&nbsp;15.1.8&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;LP:&nbsp;Checksum&nbsp;Register&nbsp;(LPCKSM)&nbsp;/&nbsp;Printer&nbsp;Data&nbsp;Register&nbsp;(LPPDAT)<br>
&nbsp;&nbsp;15.2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;LP:&nbsp;Interrupts<br>
&nbsp;&nbsp;15.3&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;LP:&nbsp;Modes<br>
&nbsp;&nbsp;15.3.1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;LP:&nbsp;Print&nbsp;Mode<br>
&nbsp;&nbsp;15.3.2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;LP:&nbsp;Test&nbsp;Mode<br>
&nbsp;&nbsp;15.3.3&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;LP:&nbsp;Normal&nbsp;Test&nbsp;Mode<br>
&nbsp;&nbsp;15.3.4&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;LP:&nbsp;Demand&nbsp;Timeout&nbsp;Test&nbsp;Mode<br>
&nbsp;&nbsp;15.3.5&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;LP:&nbsp;SSYN&nbsp;Timeout&nbsp;Test&nbsp;Mode<br>
&nbsp;&nbsp;15.3.6&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;LP:&nbsp;RAM&nbsp;Parity&nbsp;Test&nbsp;Mode<br>
&nbsp;&nbsp;15.3.7&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;LP:&nbsp;Memory&nbsp;Parity&nbsp;Test&nbsp;Mode<br>
&nbsp;&nbsp;15.3.8&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;LP:&nbsp;Line&nbsp;Printer&nbsp;Parity&nbsp;Test&nbsp;Mode<br>
&nbsp;&nbsp;15.3.9&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;LP:&nbsp;Page&nbsp;Counter&nbsp;Test&nbsp;Mode<br>
&nbsp;&nbsp;15.3.10&nbsp;&nbsp;&nbsp;&nbsp;LP:&nbsp;Load&nbsp;DAVFU&nbsp;Mode<br>
&nbsp;&nbsp;15.3.11&nbsp;&nbsp;&nbsp;&nbsp;LP:&nbsp;Load&nbsp;Translation&nbsp;RAM&nbsp;Mode<br>
&nbsp;&nbsp;15.4&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;LP:&nbsp;DSLPA&nbsp;Transcript<br>
&nbsp;&nbsp;15.5&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;LP:&nbsp;FPGA&nbsp;Status<br>
&nbsp;&nbsp;16&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;LP:&nbsp;LP26&nbsp;Printer<br>
&nbsp;&nbsp;16.1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;LP:&nbsp;LP26&nbsp;Characteristics<br>
&nbsp;&nbsp;16.2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;LP:&nbsp;LP26&nbsp;Vertical&nbsp;Format&nbsp;Units<br>
&nbsp;&nbsp;16.2.1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;LP:&nbsp;LP26&nbsp;Tape&nbsp;Controlled&nbsp;Vertical&nbsp;Format&nbsp;Unit&nbsp;(TCVFU)<br>
&nbsp;&nbsp;16.2.2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;LP:&nbsp;LP26&nbsp;Direct&nbsp;Access&nbsp;Vertical&nbsp;Format&nbsp;Unit&nbsp;(DAVFU)<br>
&nbsp;&nbsp;16.2.2.1&nbsp;&nbsp;&nbsp;LP:&nbsp;LP26&nbsp;DAVFU&nbsp;Loading<br>
&nbsp;&nbsp;16.2.2.1.1&nbsp;LP:&nbsp;LP26&nbsp;DAVFU&nbsp;Start&nbsp;Load&nbsp;Codes<br>
&nbsp;&nbsp;16.2.2.1.2&nbsp;LP:&nbsp;LP26&nbsp;DAVFU&nbsp;Stop&nbsp;Load&nbsp;Codes<br>
&nbsp;&nbsp;16.2.2.2&nbsp;&nbsp;&nbsp;LP:&nbsp;LP26&nbsp;DAVFU&nbsp;Use<br>
&nbsp;&nbsp;16.2.2.2.1&nbsp;LP:&nbsp;LP26&nbsp;DAVFU&nbsp;Absolute&nbsp;Motion&nbsp;(Channel&nbsp;Codes)<br>
&nbsp;&nbsp;16.2.2.2.2&nbsp;LP:&nbsp;LP26&nbsp;DAVFU&nbsp;Relative&nbsp;Motion&nbsp;(Slew)<br>
&nbsp;&nbsp;16.2.3&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;LP:&nbsp;LP26&nbsp;Error&nbsp;Conditions<br>
&nbsp;&nbsp;17&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DUP:&nbsp;DUP11&nbsp;Synchronous&nbsp;Serial&nbsp;Interface<br>
&nbsp;&nbsp;17.1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DUP:&nbsp;Synchronous&nbsp;Serial&nbsp;Protocols<br>
&nbsp;&nbsp;17.1.1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DUP:&nbsp;SDLC/ADCCP&nbsp;Protocol<br>
&nbsp;&nbsp;17.1.2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DUP:&nbsp;DDCMP/BISYNC&nbsp;Protocol<br>
&nbsp;&nbsp;17.2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DUP:&nbsp;DUP11&nbsp;Registers<br>
&nbsp;&nbsp;17.2.1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DUP:&nbsp;Receiver&nbsp;Control/Status&nbsp;Register&nbsp;(RXCSR)<br>
&nbsp;&nbsp;17.2.2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DUP:&nbsp;Received&nbsp;Data&nbsp;Buffer&nbsp;(RXDBUF)<br>
&nbsp;&nbsp;17.2.3&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DUP:&nbsp;Parameter&nbsp;Control/Status&nbsp;Register&nbsp;(PARCSR)<br>
&nbsp;&nbsp;17.2.4&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DUP:&nbsp;Transmitter&nbsp;Control/Status&nbsp;Register&nbsp;(TXCSR)<br>
&nbsp;&nbsp;17.2.5&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DUP:&nbsp;Transmitter&nbsp;Data&nbsp;Buffer&nbsp;(TXDBUF)<br>
&nbsp;&nbsp;17.3&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DUP:&nbsp;Interrupts<br>
&nbsp;&nbsp;17.3.1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DUP:&nbsp;Receiver&nbsp;Interrupt<br>
&nbsp;&nbsp;17.3.2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DUP:&nbsp;Transmitter&nbsp;Interrupt<br>
&nbsp;&nbsp;17.4&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DUP:&nbsp;DSDUA&nbsp;Transcript<br>
&nbsp;&nbsp;17.5&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DUP:&nbsp;FPGA&nbsp;Status<br>
&nbsp;&nbsp;18&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;KMC:&nbsp;KMC11&nbsp;Microprocessor<br>
&nbsp;&nbsp;18.1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;KMC:&nbsp;KMC11&nbsp;Register&nbsp;Summary<br>
&nbsp;&nbsp;18.1.1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;KMC:&nbsp;Control&nbsp;and&nbsp;Status&nbsp;Registers<br>
&nbsp;&nbsp;18.1.2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;KMC:&nbsp;Maintenance&nbsp;Register<br>
&nbsp;&nbsp;18.1.3&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;KMC:&nbsp;Maintenance&nbsp;Address&nbsp;Register<br>
&nbsp;&nbsp;18.1.4&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;KMC:&nbsp;Maintenance&nbsp;Instruction&nbsp;Register<br>
&nbsp;&nbsp;18.2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;KMC:&nbsp;Microprocessor&nbsp;Registers<br>
&nbsp;&nbsp;18.2.1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;KMC:&nbsp;NPR&nbsp;Input&nbsp;Data&nbsp;(NPRID)&nbsp;Register<br>
&nbsp;&nbsp;18.2.2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;KMC:&nbsp;NPR&nbsp;Output&nbsp;Data&nbsp;(NPROD)&nbsp;Register<br>
&nbsp;&nbsp;18.2.3&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;KMC:&nbsp;NPR&nbsp;Input&nbsp;Address&nbsp;(NPRIA)&nbsp;Register<br>
&nbsp;&nbsp;18.2.4&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;KMC:&nbsp;NPR&nbsp;Output&nbsp;Address&nbsp;(NPROA)&nbsp;Register<br>
&nbsp;&nbsp;18.2.5&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;KMC:&nbsp;CSR0&nbsp;Register<br>
&nbsp;&nbsp;18.2.6&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;KMC:&nbsp;CSR1&nbsp;Register<br>
&nbsp;&nbsp;18.2.7&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;KMC:&nbsp;CSR2&nbsp;Register<br>
&nbsp;&nbsp;18.2.8&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;KMC:&nbsp;CSR3&nbsp;Register<br>
&nbsp;&nbsp;18.2.9&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;KMC:&nbsp;CSR4&nbsp;Register<br>
&nbsp;&nbsp;18.2.10&nbsp;&nbsp;&nbsp;&nbsp;KMC:&nbsp;CSR5&nbsp;Register<br>
&nbsp;&nbsp;18.2.11&nbsp;&nbsp;&nbsp;&nbsp;KMC:&nbsp;CSR6&nbsp;Register<br>
&nbsp;&nbsp;18.2.12&nbsp;&nbsp;&nbsp;&nbsp;KMC:&nbsp;CSR7&nbsp;Register<br>
&nbsp;&nbsp;18.2.13&nbsp;&nbsp;&nbsp;&nbsp;KMC:&nbsp;NPR&nbsp;Control&nbsp;Register&nbsp;(KMCNPRC)<br>
&nbsp;&nbsp;18.2.14&nbsp;&nbsp;&nbsp;&nbsp;KMC:&nbsp;MISC&nbsp;Register&nbsp;(KMCMISC)<br>
&nbsp;&nbsp;18.3&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;KMC:&nbsp;DSKMA&nbsp;Transcript<br>
&nbsp;&nbsp;18.4&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;KMC:&nbsp;Status<br>
&nbsp;&nbsp;19&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;UBE:&nbsp;Unibus&nbsp;Adapter&nbsp;Exerciser<br>
&nbsp;&nbsp;19.1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;UBE:&nbsp;Interface&nbsp;Registers<br>
&nbsp;&nbsp;19.1.1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;UBE:&nbsp;Data&nbsp;Buffer&nbsp;Register&nbsp;(UBEDB)<br>
&nbsp;&nbsp;19.1.2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;UBE:&nbsp;Cycle&nbsp;Count&nbsp;Register&nbsp;(UBECC)<br>
&nbsp;&nbsp;19.1.3&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;UBE:&nbsp;Buffer&nbsp;Address&nbsp;Register&nbsp;(UBEBA)<br>
&nbsp;&nbsp;19.1.4&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;UBE:&nbsp;Control/Status&nbsp;Register&nbsp;#1&nbsp;(UBECSR1)<br>
&nbsp;&nbsp;19.1.5&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;UBE:&nbsp;Clear&nbsp;Error&nbsp;Register&nbsp;(UBECLR)<br>
&nbsp;&nbsp;19.1.6&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;UBE:&nbsp;Control/Status&nbsp;Register&nbsp;#2&nbsp;(UBECSR2)<br>
&nbsp;&nbsp;19.1.7&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;UBE:&nbsp;Simultaneous&nbsp;GO&nbsp;Register&nbsp;(SIMGO)<br>
&nbsp;&nbsp;19.2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;UBE:&nbsp;DSUBA&nbsp;Transcript<br>
&nbsp;&nbsp;19.3&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;UBE:&nbsp;Status<br>
&nbsp;&nbsp;20&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DSKFAA0&nbsp;Benchmark&nbsp;Summary<br>
&nbsp;&nbsp;21&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Creating&nbsp;the&nbsp;REDPACK<br>
&nbsp;&nbsp;22&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Exploring&nbsp;the&nbsp;REDPACK<br>
&nbsp;&nbsp;23&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Building&nbsp;the&nbsp;Microcode<br>
</p>

<h1>List of Figures</h1>
<p>
  Figure 1 - The DEC KS10<br>
  Figure 2 - The DEC KS10 with Covers Removed<br>
  Figure 3 - KS10 FPGA in Mini-ITX chassis<br>
  Figure 4 - KS10 FPGA Block Diagram<br>
  Figure 5 - KS10 FPGA design on Intel Cyclone 5 System on Chip (SoC)<br>
  Figure 6 - KS10 FPGA Hardware (Side View)<br>
  Figure 7 - KS10 FPGA Hardware (Front View)<br>
  Figure 8 - KS10 FPGA Hardware Configuration<br>
  Figure 9 - BUS: KS10 FPGA Block Diagram<br>
  Figure 10 - BUS: KS10 Address Bus Definition<br>
  Figure 11 - BUS: KS10 Memory Read Cycle<br>
  Figure 12 - BUS: KS10 Memory Write Cycle<br>
  Figure 13 - BUS: KS10 Word IO Read Cycle<br>
  Figure 14 - BUS: KS10 Byte IO Read Cycle<br>
  Figure 15 - BUS: KS10 Word IO Write Cycle<br>
  Figure 16 - BUS: KS10 Byte IO Write Cycle<br>
  Figure 17 - BUS: KS10 WRU Cycle<br>
  Figure 18 - BUS: KS10 Interrupt Vector Cycle<br>
  Figure 19 - CON: KS10 Console Address Register (CONAR)<br>
  Figure 20 - CON: KS10 Console Address Register (CONAR) Bit Definitions<br>
  Figure 21 - CON: KS10 Console Data Register (CONDR)<br>
  Figure 22 - CON: KS10 Console Instruction Register (CONIR)<br>
  Figure 23 - CON: KS10 Console Control/Status Register (CONCSR)<br>
  Figure 24 - CON: DZ11 Console Control Register (DZCCR)<br>
  Figure 25 - CON: LP Console Control Register (LPCCR)<br>
  Figure 26 - CON: MT Console Control Register (MTCCR)<br>
  Figure 27 - CON: RP Console Control Register (RPCCR)<br>
  Figure 28 - CON: DUP11 Console Control Register (DUPCCR)<br>
  Figure 29 - CON: KS10 Breakpoint Address Register (BRAR[0:3])<br>
  Figure 30 - CON: KS10 Breakpoint Mask Register (BRMR[0:3])<br>
  Figure 31 - CON: KS10 Instruction Trace Register (ITR)<br>
  Figure 32 - CON: KS10 Program Counter and Instruction Register (PCIR)<br>
  Figure 33 - CON: MT Debug Register (MTDEBUG)<br>
  Figure 34 - CON: RP Debug Register (RPDEBUG)<br>
  Figure 35 - CON: KS10 Firmware Version Register (FVR)<br>
  Figure 36 - CON: KS10 Control State Diagram<br>
  Figure 37 - CON: KS10 CTY Input Word (KS10 Memory Address 000032)<br>
  Figure 38 - CON: KS10 CTY Output Word (KS10 Memory Address 000033)<br>
  Figure 39 - KS10: FPGA Block Diagram<br>
  Figure 40 - CPU: Block Diagram<br>
  Figure 41 - CPU: ALU Implementation (DEC KS10)<br>
  Figure 42 - CPU: ALU Implementation (KS10 FPGA)<br>
  Figure 43 - CPU: Extended Addressing<br>
  Figure 44 - CPU: Physical Addressing<br>
  Figure 45 - CPU: Paged Addressing<br>
  Figure 46 - CPU: WRU Addressing<br>
  Figure 47 - CPU: Bus Interface Block Diagram<br>
  Figure 48 - CPU: DBM Block Diagram<br>
  Figure 49 - CPU: DBUS Block Diagram<br>
  Figure 50 - CPU: Microsequencer Block Diagram<br>
  Figure 51 - CPU: Microseqencer Stack<br>
  Figure 52 - CPU: Pager Address Translation<br>
  Figure 53 - CPU: Pager Block Diagram<br>
  Figure 54 - CPU: Priority Interrupt Register<br>
  Figure 55 - CPU: Priority Interrupt Block Diagram<br>
  Figure 56 - CPU: SCAD Block Diagram<br>
  Figure 57 - CPU: Interval Timer Register<br>
  Figure 58 - CPU: Interval Timer Block Diagram<br>
  Figure 59 - MEM: Memory Status Register (Read)<br>
  Figure 60 - MEM: Memory Status Register (Write)<br>
  Figure 61 - MEM: Burst Mode SSRAM Address and Data Mapping<br>
  Figure 62 - MEM: SSRAM Write Cycle followed by and Read Cycle<br>
  Figure 63 - MEM: SSRAM Read Cycle<br>
  Figure 64 - MEM: SSRAM Read Cycle Timing Parameters<br>
  Figure 65 - MEM: SSRAM Write Cycle<br>
  Figure 66 - MEM: SSRAM Write Cycle Timing Parameters<br>
  Figure 67 - UBA: Status Register (UBASR)<br>
  Figure 68 - UBA: Maintenance Register (UBAMR)<br>
  Figure 69 - UBA: Address Translation (Paging)<br>
  Figure 70 - UBA: Paging RAM (Write)<br>
  Figure 71 - UBA: Paging RAM (Read)<br>
  Figure 72 - UBA: Byte and Word Translation into a 36-bit Word<br>
  Figure 73 - RH: Control and Status #1 Register (RHCS1)<br>
  Figure 74 - RH: Word Count Register (RHWC)<br>
  Figure 75 - RH: Bus Address Register (RPBA)<br>
  Figure 76 - RH: Control and Status Register #2 (RHCS2)<br>
  Figure 77 - RH: Data Buffer Register (RPDB)<br>
  Figure 78 - RP: Massbus Disk Controller Block Diagram<br>
  Figure 79 - RP: Massbus Disk Addressing<br>
  Figure 80 - RP: Control and Status Register #1 (RPCS1)<br>
  Figure 81 - RP: Disk Address Register (RPDA)<br>
  Figure 82 - RP: Drive Status Register (RPDS)<br>
  Figure 83 - RP: Error Register #1 (RPER1)<br>
  Figure 84 - RP: Attention Summary Register (RPAS)<br>
  Figure 85 - RP: Look Ahead Register (RPLA)<br>
  Figure 86 - RP: Maintenance Register (RPMR)<br>
  Figure 87 - RP: Drive Type Register (RPDT)<br>
  Figure 88 - RP: Serial Number Register (RPSN)<br>
  Figure 89 - RP: Offset Register (RPOF)<br>
  Figure 90 - RP: Desired Cylinder Register (RPDC)<br>
  Figure 91 - RP: Current Cylinder Register (RPCC)<br>
  Figure 92 - RP: Error Status #2 (RPER2)<br>
  Figure 93 - RP: Error Status #3 (RPER3)<br>
  Figure 94 - RP: Error Position Register (RPEC1)<br>
  Figure 95 - RP: Error Pattern Register (RPEC2)<br>
  Figure 96 - MT: Control and Status Register #1 (MTCS1)<br>
  Figure 97 - MT: Frame Register (MTFC)<br>
  Figure 98 - MT: Drive Status Register (MTDS)<br>
  Figure 99 - MT: Error Register (MTER)<br>
  Figure 100 - MT: Attention Summary Register (MTAS)<br>
  Figure 101 - MT: Character Check (MTCC)<br>
  Figure 102 - MT: Maintenance Register (MTMR)<br>
  Figure 103 - MT: Drive Type Register (MTDT)<br>
  Figure 104 - MT: Serial Number Register (MTSN)<br>
  Figure 105 - MT: Tape Control Register (MTTC)<br>
  Figure 106 - MT: Tape Format: PDP-10 Core Dump Format<br>
  Figure 107 - MT: Tape Format: PDP-10 Seven Track Format<br>
  Figure 108 - MT: Tape Format: PDP-10 ASCII Format<br>
  Figure 109 - MT: Tape Format: PDP-10 Compatible Format<br>
  Figure 110 - DZ: DZ11 Block Diagram<br>
  Figure 111 - DZ: Control and Status Register (DZCSR) <br>
  Figure 112 - DZ: Receiver Buffer Register (DZRBUF)<br>
  Figure 113 - DZ: Line Parameter Register (DZLPR)<br>
  Figure 114 - DZ: Transmit Control Register (DZTCR)<br>
  Figure 115 - DZ: Modem Status Register (DZMSR)<br>
  Figure 116 - DZ: Transmit Data Register (DZTDR)<br>
  Figure 117 - LP: Control/Status Register A (LPCSRA)<br>
  Figure 118 - LP: Control/Status Register B (LPCSRB)<br>
  Figure 119 - LP: Bus Address Register (LPBAR)<br>
  Figure 120 - LP: Byte Count Register (LPBCTR)<br>
  Figure 121 - LP: Page Count Register (LPPCTR)<br>
  Figure 122 - LP: RAM Data Register (LPRAMD)<br>
  Figure 123 - LP: Column Counter Register (LPCCTR) / Character Buffer Register (LPCBUF)<br>
  Figure 124 - LP: Printer Data Register (LPPDAT) / Checksum Register (LPCKSM)<br>
  Figure 125 - LP: LP26 Printer Photo<br>
  Figure 126 - LP: LP26 Printer Data Munging<br>
  Figure 127 - DUP: SDLC/ADCCP Protocol<br>
  Figure 128 - DUP: DDCMP/BISYNC Protocol<br>
  Figure 129 - DUP: Receiver Control/Status Register (RXCSR)<br>
  Figure 130 - DUP: Received Data Buffer (RXDBUF)<br>
  Figure 131 - DUP: Parameter Control/Status Register (PARCSR)<br>
  Figure 132 - DUP: Transmitter Control/Status Register (TXCSR)<br>
  Figure 133 - DUP: Transmitter Data Buffer (TXDBUF)<br>
  Figure 134 - KMC: Register Set<br>
  Figure 135 - KMC: NPR Control Register (KMCNPRC)<br>
  Figure 136 - KMC: MISC Register (KMCMISC)<br>
  Figure 137 - UBE: Data Buffer Register (UBEDB)<br>
  Figure 138 - UBE: Cycle Count Register (UBECC)<br>
  Figure 139 - UBE: Buffer Address Register (UBEBA<br>
  Figure 140 - UBE: Control/Status Register #1 (UBECSR1)<br>
  Figure 141 - UBE: Clear Error Register (UBECLR)<br>
  Figure 142 - UBE: Control/Status Register #2 (UBECSR2)<br>
  Figure 143 - UBE: Simultaneous GO Register (SIMGO)<br>
</p>

<h1>List of Tables</h1>
<p>
  Table 1 - BUS: KS10 Bus Arbiter Operations<br>
  Table 2 - BUS: KS10 Address Flag Definitions<br>
  Table 3 - CON: KS10 Interface Register Inventory<br>
  Table 4 - CON: KS10 Console Control/Status Register Definitions<br>
  Table 5 - CON: DZ11 Console Control Register (DZCCR) Definition<br>
  Table 6 - CON: LP20 Console Control Register (LPCCR) Definitions<br>
  Table 7 - CON: MT Console Control Register (MTCCR)<br>
  Table 8 - CON: RP Console Control Register (RPCCR)<br>
  Table 9 - CON: DUP11 Console Control Register (DUPCCR) Definition<br>
  Table 10 - CON: KS10 Breakpoint Address Register (BRAR[0:3]) Definitions<br>
  Table 11 - CON: KS10 Breakpoint Mask Register (BRMR[0:3]) Definitions<br>
  Table 12 - CON: KS10 Instruction Trace Register (ITR) Definitions<br>
  Table 13 - CON: KS10 Program Counter and Instruction Register (PCIR) Definitions<br>
  Table 14 - CON: MT Data Interface Register (MTDIR)<br>
  Table 15 - CON: MT Debug Register (MTDEBUG) Definitions<br>
  Table 16 - CON: RP Debug Register (RPDEBUG) Definitions<br>
  Table 17 - CON: KS10 Firmware Version Register (FVR) Definitions<br>
  Table 18 - CON: KS10 Control Interface<br>
  Table 19 - CON: KS10 Console Communications Area<br>
  Table 20 - CON: KS10 Halt Switch (KS10 Memory Address 000030)<br>
  Table 21 - CON: KS10 Keep Alive Word (KS10 Memory Address 000031)<br>
  Table 22 - CON: KS10 CTY Output Word (KS10 Memory Address 000032)<br>
  Table 23 - CON: KS10 CTY Output Word (KS10 Memory Address 000032)<br>
  Table 24 - CON: KS10 KLINIK Input Word (KS10 Memory Address 000034)<br>
  Table 25 - CON: KS10 KLINIK Output Word (KS10 Memory Address 000035)<br>
  Table 26 - CON: KS10 Boot RH11 Address Word (KS10 Memory Address 000036)<br>
  Table 27 - CON: KS10 Boot Unit Number (KS10 Memory Address 000037)<br>
  Table 28 - CON: KS10 Boot Magtape Parameter Word (KS10 Memory Address 000040)<br>
  Table 29 - CPU: KS10 Microcode Variations<br>
  Table 30 - CPU: KS10 RAMFILE Addressing<br>
  Table 31 - MEM: Memory Controller Register Summary<br>
  Table 32 - MEM: Memory Status Register (MSR) Definitions<br>
  Table 33 - UBA: Register Summary<br>
  Table 34 - UBA: Status Register (UBASR) Definitions - IO Address 763100<br>
  Table 35 - UBA: Maintenance Register (UBAMR) Definitions - IO Address 763101<br>
  Table 36 - UBA: Paging RAM Definitions - IO Addresses 763000-763077<br>
  Table 37 - UBA: Byte and Word Address Translation<br>
  Table 38 - UBA: Supported Device NPR Operations<br>
  Table 39 - RH: Configuration<br>
  Table 40 - RH: Device Registers<br>
  Table 41 - RH: Massbus Register Address Cross Reference<br>
  Table 42 - RH: Control and Status Register #1 (RHCS1) – IO Address 776700<br>
  Table 43 - RH: Word Count Register (RHWC) – IO Address 776702<br>
  Table 44 - RH: Bus Address Register (RHBA) – IO Address 776704<br>
  Table 45 - RH: Control and Status Register #2 (RHCS2) – IO Address 776710<br>
  Table 46 - RH: Data Buffer Register (RHDB) – IO Address 776722<br>
  Table 47 - RP: Common PDP-10 Disk Parameters<br>
  Table 48 - RP: Device Registers<br>
  Table 49 - RP: Control and Status Register #1 (RPCS1) – IO Address 776700<br>
  Table 50 - RP: Disk Address Register (RPDA) – IO Address 776706<br>
  Table 51 - RP: Drive Status Register (RPDS) – IO Address 776712<br>
  Table 52 - RP: Error Register #1 (RPER1) – IO Address 776714<br>
  Table 53 - RP: Attention Summary (RPAS) – IO Address 776716<br>
  Table 54 - RP: Look Ahead (RPLA) – IO Address 776720<br>
  Table 55 - RP: Maintenance Register (RPMR) – IO Address 776724<br>
  Table 56 - RP: Drive Type Register (RPDT) – IO Address 776726<br>
  Table 57 - RP: Serial Number Register (RPSN) – IO Address 776730<br>
  Table 58 - RP: Offset Register (RPOF) – IO Address 776732<br>
  Table 59 - RP: Desired Cylinder (RPDC) – IO Address 776734<br>
  Table 60 - RP: Current Cylinder (RPCC) – IO Address 776736<br>
  Table 61 - RP: Error Status Register #2 (RPER2) – IO Address 776740<br>
  Table 62 - RP: Error Status Register #3 (RPER3) – IO Address 776742<br>
  Table 63 - RP: Error Position Register (RPEC1) – IO Address 776744<br>
  Table 64 - RP: Error Pattern Register (RPEC2) – IO Address 776746<br>
  Table 65 - RP: Command Function Codes<br>
  Table 66 - MT: Device Registers<br>
  Table 67 - MT: Control and Status Register #1 (MTCS1) – IO Address 772440<br>
  Table 68 - MT: Frame Count Register (MTFC) – IO Address 772446<br>
  Table 69 - MT: Drive Status Register (MTDS) – IO Address 772452<br>
  Table 70 - MT: Error Register (MTER) – IO Address 772454<br>
  Table 71 - MT: Attention Summary (MTAS) – IO Address 772456<br>
  Table 72 - MT: Character Check (MTCC) – IO Address 772460<br>
  Table 73 - MT: Maintenance Register (MTMR) – IO Address 772464<br>
  Table 74 - MT: Drive Type Register (MTDT) – IO Address 776726<br>
  Table 75 - MT: Serial Number Register (MTSN) – IO Address 772470<br>
  Table 76 - MT: Tape Control Register (MTTC) – IO Address 772472<br>
  Table 77 - MT: Command Function Codes<br>
  Table 78 - MT: Data Interface Register (MTDIR)<br>
  Table 79 - MT: Timing Parameters<br>
  Table 80 - DZ: DZ11 Configuration<br>
  Table 81 - DZ: DZ11 Register Summary<br>
  Table 82 - DZ: Control/Status Register (DZCSR) - IO Address 760010<br>
  Table 83 - DZ: Receiver Buffer Register (DZRBUF) - IO Address 760012<br>
  Table 84 - DZ: Line Parameter Register (DZLPR) - IO Address 760012<br>
  Table 85 - DZ: Transmit Control Register (DZTCR) - IO Address 760014<br>
  Table 86 - DZ: Modem Status Register (DZMSR) - IO Address 760016<br>
  Table 87 - DZ: Transmitter Data Register (DZTDR) - IO Address 760016<br>
  Table 88 - LP: LP20 Register Summary<br>
  Table 89 - LP: Control/Status A Register (LPCSRA) - IO Address 775400<br>
  Table 90 - LP: Control/Status B Register (LPCSRB) - IO Address 775402<br>
  Table 91 - LP: Bus Address Register (LPBAR) - IO Address 775404<br>
  Table 92 - LP: Byte Count Register (LPBCTR) - IO Address 775406<br>
  Table 93 - LP: Page Count Register (LPPCTR) - IO Address 775410<br>
  Table 94 - LP: RAM Data Register (LPRAMD) - IO Address 775412<br>
  Table 95 - LP: LP26 Characteristics<br>
  Table 96 - LP: LP26 Absolute Motion Commands<br>
  Table 97 - LP: LP26 Slew Commands<br>
  Table 98 - DUP: DUP11 Configuration<br>
  Table 99 - DUP: DUP11 Register Summary<br>
  Table 100 - DUP: RX Control/Status Register (RXCSR) – IO Address 760300<br>
  Table 101 - DUP: RX Data Buffer Register (RXDBUF) – IO Address 760302<br>
  Table 102 - DUP: Param Control/Status Register (PARCSR) - IO Address 760302<br>
  Table 103 - DUP: TX Control/Status Register (TXCSR) - IO Address 760304<br>
  Table 104 - DUP: TX Data Buffer (TXDBUF) - IO Address 760306<br>
  Table 105 - KMC: KMC11 Configuration<br>
  Table 106 - KMC: KMC11 Register Summary<br>
  Table 107 - KMC: Maintenance Register (KMCMAINT) – IO Address 760541<br>
  Table 108 - KMC: Maintenance Address Register (KMCMAR) – IO Address 760544<br>
  Table 109 - KMC: Maintenance Instruction Register (KMCMIR) – IO Address 760546<br>
  Table 110 - KMC: NPR Control Register (KMCNPRC)<br>
  Table 111 - KMC: MISC Register (KMCMISC)<br>
  Table 112 - UBE: Unibus Adapter Exerciser Configuration<br>
  Table 113 - UBE: Register Summary<br>
  Table 114 - UBE: Data Buffer Register (UBEDB) – IO Offset 0<br>
  Table 115 - UBE: Cycle Count Register (UBECC) – IO Offset 2<br>
  Table 116 - UBE: Buffer Address Register (UBEBA) – IO Offset 4<br>
  Table 117 - UBE: Control/Status Register #1 (UBECSR1) – IO Offset 6<br>
  Table 118 - UBE: Clear Error Register (UBECLR) – IO Offset o10<br>
  Table 119 - UBE: Control/Status Register #2 (UBECSR2) – IO Offset o16<br>
  Table 120 - UBE: Simultaneous GO Register (SIMGO) – IO Address 770014<br>
  Table 121 - DSKFAA0 Benchmark Timing<br>
</p>

<!--
Copyright 2023 Rob Doyle
SPDX-License-Identifier: GPL-2.0
-->

<h1>1 The KS10 FPGA Project</h1>

<p>The Digital Equipment Corporation (DEC) KS10 was a low cost implementation
  of the popular PDP-10 mainframe computer.
  I learned to how to program computers while typing on a VT52 on the
  Penn State KA10 - and I’ve always wanted to own a PDP-10.
  That'll never happen, but maybe I can build my own...
</p>

<p>Some photos of a KS10 are illustrated below:</p>

<table>
  <td>
    <figure align="center">
      <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/ks10.png" width="317" height="593">
  <figcaption><b>Figure 1 - The DEC KS10</b></figcaption>
      <p>(Photo from LCM)</p>
    </figure>
  </td>
  <td>
    <figure align="center">
      <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/ks10-open.png" width="317" height="593">
  <figcaption><b>Figure 2 - The DEC KS10 with Covers Removed</b></figcaption>
      <p>(Photo from RICM)</p>
    </figure>
  </td>
</table>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/mini_itx.png" width="375" height="106">
  <figcaption><b>Figure 3 - KS10 FPGA in Mini-ITX chassis</b></figcaption>
</figure>

<h2>1.1 Project Goals</h1>

<p>The goal of this project is to re-implement the DEC KS10 using
  modern components and technology.
  It is intended that this will closely, but not exactly, replicate the
  KS10 design in FPGA hardware.  I have no desire to exactly replicate
  the KS10 timing: there are too many places where the logic is
  difficult to replicate.
  The DEC KS10 used a lot of asynchronous parts (asynchronous memory,
  asynchronous logic, FIFOs/SILOs, one-shots, delay lines, RC delays,
  etc) that don't map very well to modern components - especially FPGAs.
  I've elected to redesign circuitry as necessary to use the FPGA
  resources.
  This project <em>will</em> retain microcode compatibility with the
  DEC KS10.
</p>

<h2>1.2 The DEC KS10</h1>

<p>The DEC KS10 was implemented in 1978 using AMD am29xx TTL bit-slice
  device and 74LSxx SSI and MSI devices.
  The DEC KS10 had a 6.66 MHz clock cycle.
</p>

<p>The DEC KS10 consisted of the following circuit boards:
  <ul>
    <li>4 board CPU set</li>
    <li>Console based on Intel 8080 microprocessor</li>
    <li>Memory Controller</li>
    <li>8 Memory boards (64K x 36 with ECC)</li>
    <li>2 (or more) Unibus Adapters</li>
    <li>Disk IO (RH11/RP)</li>
    <li>TTY IO (DZ11)</li>
    <li>Tape Unit (RH11/TM03/TU)</li>
    <li>Power Supply</li>
  </ul>
</p>

<p>In addition to implementing these basic functions, the KS10
  FPGA implements:
  <ul>
    <li>Synchronous COM Unit (DUP11)</li>
    <li>General Purpose Processor (KMC11)</li>
    <li>Printer controller and printer (LP20/LP26)</li>
    <li>3rd Unibus Adapter (UBA4)</li>
    <li>Unibus Exercisers</li>
  </ul>
</p>

<p>The CPU, Console, Memory Controller, and Unibus Adapters boards
  are all interconnected by the KS10 backplane bus.
</p>

<h2>1.3 The KS10 FPGA</h1>

<p>The Console Processor and the entire KS10 Central Processing Unit
  (CPU) is implemented in a single Intel Cyclone 5 System on a Chip (SoC)
  Field Programmable Gate Array (FPGA).
  In addition to the FPGA, this SoC includes a dual core ARM processor
  which provides the platform for the Console Processor and provides
  capabilities for modern networking.
  The FPGA is firmware is written in Verilog and currently consists of
  about 33,000 lines of code plus comments.
  The Console Software is multi-threaded Linux application that is
  written in C++.
</p>

<p>The KS10 FPGA peripherals are significantly different than the
  legacy DEC KS10 peripherals.
  Modern peripherals like Secure Digital High-Capacity (SDHC) solid-state
  disk drives replace the Moving Head RP06 disk drives and TU77
  9-track magtape drives.
  Even though the physical devices are different, the original hardware
  interfaces have been retained.
  The disk drives use the same bits-on-disk formatting as the SIMH
  simulator so that files and disk images may be moved between SIMH
  and the target hardware without modification.
  Universal Serial Bus (USB) and Ethernet devices are provided in
  addition to standard legacy RS-232 devices.
</p>

<p>A block diagram of the KS10 FPGA is presented below:</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/KS10blk.png"/>
  <figcaption><b>Figure 4 - KS10 FPGA Block Diagram</b></figcaption>
</figure>

<p>The latest revision of the KS10 FPGA Processor Manual is available from:
  <a href="https://github.com/KS10FPGA/KS10FPGA/wiki/ks10_manual_rd47.pdf">
    KS10 FPGA Processor Manual (Rev 47)]
  </a>
  Please note that the Processor Manual is not actively maintained as most of
  the documentation has been shifted to this WIKI.
</p>

<h2>1.4 KS10 FPGA Status</h1>

<pre>
DSKAAA0 DECSYSTEM 2020 BASIC INSTRUCTION DIAGNOSTIC ( 1) . . . . . . . . . . . . <span style="color: #00b050">Pass</span>
DSKABA0 DECSYSTEM 2020 BASIC INSTRUCTION DIAGNOSTIC ( 2) . . . . . . . . . . . . <span style="color: #00b050">Pass</span>
DSKACA0 DECSYSTEM 2020 BASIC INSTRUCTION DIAGNOSTIC ( 3) . . . . . . . . . . . . <span style="color: #00b050">Pass</span>
DSKADA0 DECSYSTEM 2020 BASIC INSTRUCTION DIAGNOSTIC ( 4) . . . . . . . . . . . . <span style="color: #00b050">Pass</span>
DSKAEA0 DECSYSTEM 2020 BASIC INSTRUCTION DIAGNOSTIC ( 5) . . . . . . . . . . . . <span style="color: #00b050">Pass</span>
DSKAFA0 DECSYSTEM 2020 BASIC INSTRUCTION DIAGNOSTIC ( 6) . . . . . . . . . . . . <span style="color: #00b050">Pass</span>
DSKAGA0 DECSYSTEM 2020 BASIC INSTRUCTION DIAGNOSTIC ( 7) . . . . . . . . . . . . <span style="color: #00b050">Pass</span>
DSKAHA0 DECSYSTEM 2020 BASIC INSTRUCTION DIAGNOSTIC ( 8) . . . . . . . . . . . . <span style="color: #00b050">Pass</span>
DSKAIA0 DECSYSTEM 2020 BASIC INSTRUCTION DIAGNOSTIC ( 9) . . . . . . . . . . . . <span style="color: #00b050">Pass</span>
DSKAJA0 DECSYSTEM 2020 BASIC INSTRUCTION DIAGNOSTIC (10) . . . . . . . . . . . . <span style="color: #00b050">Pass</span>
DSKAKA0 DECSYSTEM 2020 BASIC INSTRUCTION DIAGNOSTIC (11) . . . . . . . . . . . . <span style="color: #00b050">Pass</span>
DSKALA0 DECSYSTEM 2020 BASIC INSTRUCTION DIAGNOSTIC (12) . . . . . . . . . . . . <span style="color: #00b050">Pass</span>
DSKAMA0 DECSYSTEM 2020 BASIC INSTRUCTION DIAGNOSTIC (13) . . . . . . . . . . . . <span style="color: #00b050">Pass</span>
DSKBAA0 DECSYSTEM 2020 BASIC INSTRUCTION RELIABILITY DIAGNOSTIC  . . . . . . . . <span style="color: #00b050">Pass</span>
DSKCAA0 DECSYSTEM 2020 ADVANCED INSTRUCTION DIAGNOSTIC (1) . . . . . . . . . . . <span style="color: #00b050">Pass</span>
DSKCBA0 DECSYSTEM 2020 ADVANCED INSTRUCTION DIAGNOSTIC (2) . . . . . . . . . . . <span style="color: #00b050">Pass</span>
DSKCCA0 DECSYSTEM 2020 ADVANCED INSTRUCTION DIAGNOSTIC (3) . . . . . . . . . . . <span style="color: #00b050">Pass</span>
DSKCDA0 DECSYSTEM 2020 ADVANCED INSTRUCTION DIAGNOSTIC (4) . . . . . . . . . . . <span style="color: #00b050">Pass</span>
DSKCEA0 DECSYSTEM 2020 ADVANCED INSTRUCTION DIAGNOSTIC (5) . . . . . . . . . . . <span style="color: #00b050">Pass</span>
DSKCFC0 DECSYSTEM 2020 ADVANCED INSTRUCTION DIAGNOSTIC (6) . . . . . . . . . . . <span style="color: #00b050">Pass</span>
DSKCGB0 DECSYSTEM 2020 ADVANCED INSTRUCTION DIAGNOSTIC (7) . . . . . . . . . . . . . <a href="https://github.com/KS10FPGA/KS10FPGA/issues/4">Fail</a>
DSKDAB0 DECSYSTEM 2020 CPU AND MEMORY RELIABILITY DIAGNOSTIC . . . . . . . . . . . . <a href="https://github.com/KS10FPGA/KS10FPGA/issues/5">Fail</a>
DSKEAA0 DECSYSTEM 2020 PAGING HARDWARE DIAGNOSTIC  . . . . . . . . . . . . . . . . . <a href="https://github.com/KS10FPGA/KS10FPGA/issues/1">Fail</a>
DSKEBA0 KS10 - CACHE DIAGNOSTIC  . . . . . . . . . . . . . . . . . . . . . . . . <a href="https://github.com/KS10FPGA/KS10FPGA/issues/6">Pass*</a>
DSKECB0 KS10 - KL-PAGING DIAGNOSTIC  . . . . . . . . . . . . . . . . . . . . . . . . <a href="https://github.com/KS10FPGA/KS10FPGA/issues/7">Fail</a>
DSKFAA0 DECSYSTEM 2020 INSTRUCTION TIMING DIAGNOSTIC . . . . . . . . . . . . . . <span style="color: #00b050">Pass</span>
DSDUAB0 DSDUA DECSYSTEM 2020 DUP-11 DIAGNOSTICS  . . . . . . . . . . . . . . . . <span style="color: #00b050">Pass</span>
DSDZAB0 DECSYSTEM 2020 DZ11 ASYNC. LINE MUX DIAGNOSTICS (DSDZA). . . . . . . . . <span style="color: #00b050">Pass</span>
DSKMAA0 DECSYSTEM 2020 KMC11 DIAGNOSTICS . . . . . . . . . . . . . . . . . . . . <span style="color: #00b050">Pass</span>
DSLPA   DECSYSTEM 2020 LINE PRINTER DIAGNOSTIC [DSLPA] . . . . . . . . . . . . . <span style="color: #00b050">Pass</span>
DSLTA   DECSYSTEM 2020 TELETYPE TEST . . . . . . . . . . . . . . . . . . . . . . <span style="color: #00b050">Pass</span>
DSMMAB0 DECSYSTEM 2020 KS10 1024K MEMORY DIAGNOSTIC (DSMMA)  . . . . . . . . . . <span style="color: #00b050">Pass</span>
DSMMBA0 DECSYSTEM 2020 BLT/FLOATING 1-0 MEMORY EXERCISER TEST (DSMMB)  . . . . . <span style="color: #00b050">Pass</span>
DSMMCB0 DECSYSTEM 2020 FAST AC DIAGNOSTIC (DSMMC)  . . . . . . . . . . . . . . . <span style="color: #00b050">Pass</span>
DSMMDC0 DECSYSTEM 2020 MEMORY DIAGNOSTIC (DSMMD) . . . . . . . . . . . . . . . . <span style="color: #00b050">Pass</span>
DSRMAB0 DECSYSTEM 2020 RM03-RH11 BASIC DRIVE DIAGNOSTIC  . . . . . . . . . . . . . . <span style="color: #ff0000">Fail</span>
DSRMB   DECSYSTEM 2020 RH11 - RM03/RP06 - RELIABILITY DIAGNOSTIC . . . . . . . . . . <span style="color: #ff0000">Fail</span>
DSRPAC0 DECSYSTEM 2020 RP06-RH11 BASIC DRIVE DIAGNOSTIC [DSRPA]  . . . . . . . . <a href="https://github.com/KS10FPGA/KS10FPGA/issues/8">Pass**</a>
DSTUA   DECSYSTEM 2020 RH11-TM02/03-TU45/TU77 BASIC DEVICE DIAGNOSTIC (DSTUA)  . . . <span style="color: #ff0000">Fail</span>
DSTUB   DECSYSTEM 2020 RH11-TM02/03-TU16/TU45/TU77 RELIABILITY DIAGNOSTIC(DSTUB) <span style="color: #00b050">Pass</span>
DSUBAC0 DECSYSTEM 2020 UNIBUS ADAPTER EXERCISER  [ DSUBA ] . . . . . . . . . . . <span style="color: #00b050">Pass</span>
</pre>

<p>* This includes expected failures because the cache is not implemented.
  The FPGA main memory uses very fast Synchronous SRAM that can perform
  reads and writes in a single CPU clock cycle - just like a cache.
</p>

<p>** This includes expected failures because parts of the RP06
  Diagnostic Mode is not implemented.
  The RP06 Diagnostic Mode is only used by the diagnostic program
  and is not required for any of the Monitor programs.
</p>

<h2>1.5 DEC KS10 Documentation</h1>

<p>The KS10 Hardware Documents (schematics) are available from:
  <a href="http://www.bitsavers.org/pdf/dec/pdp10/KS10/">
    http://www.bitsavers.org/pdf/dec/pdp10/KS10/
  </a>
</p>

<p>KS10 Software is available from:
  <a href="http://pdp-10.trailing-edge.com/">
    http://pdp-10.trailing-edge.com/
  </a>
</p>
<!--
Copyright 2023 Rob Doyle
SPDX-License-Identifier: GPL-2.0
-->

<h1>2 The Host Computer System</h1>

<p>All software development and FPGA firmware development is performed
  on a host computer that is attached to the KS10 FPGA target device.
</p>

<p>Currently most of the development is performed on a Cygwin (Windows)
  system, for now.
  Gradually, the build system is being expanded to build the KS10
  project using Linux tools and/or using the Windows System for Linux (WSL)
  tools. This tool expansion is on-going.
</p>

<p>Numerous unix utilities are employed to automate the build processes.
  Performing these tasks manually would be onerous and prone to mistakes.
  There are no plan to expand the development tooling to use non-unix -like
  tools.
</p>

<p>The Host Computer system is used to build the software, to build
  the FPGA firmware, and to build and run the simulation tooling.
</p>

<h2>2.1 Cloning the KS10 FPGA Github Repository</h2>

<p>The KS10 FPGA software uses some submodules that are maintained
  outside of the KS10 FPGA repository.
  You <b>must</b> clone the repository as follows:
</p>

<pre>
  <b>
  $ cd &lt;install_directory&gt;
  $ git clone --recurse-submodules https://github.com/KS10FPGA/KS10FPGA
  </b>
</pre>

<h2>2.2 The Installation Tree</h2>

<p>For your reference I've illustrated the directory structure of my
  build tree below.
</p>

<p>Note: Some directories are private (for now) have been not been
  exported to github.
</p>

<pre>
<b>$ tree -d</b>
.
├── Tape and Disk Images
│   ├── Console SDHC
│   ├── DE10-Nano Image
│   ├── KLAD Sources
│   ├── KS10 Diagnostics
│   ├── KS10 Formatter
│   ├── KS10 Microcode
│   ├── RED PACK 405A2
│   ├── TOPS10
│   └── TOPS20
├── code
│   ├── fpga_loader_prog
│   └── gpio
├── fpga
│   ├── de10_top
│   │   ├── ise
│   │   ├── iverilog
│   │   ├── quartus
│   │   └── questa
│   ├── ks10
│   │   ├── arb
│   │   ├── breakpoint
│   │   ├── cpu
│   │   │   └── useq
│   │   ├── csl
│   │   ├── debug
│   │   ├── dup11
│   │   ├── dz11
│   │   ├── kmc11
│   │   ├── lp20
│   │   ├── lp26
│   │   ├── mem
│   │   ├── mt
│   │   ├── rh11
│   │   ├── rpxx
│   │   │   └── sd
│   │   ├── trace
│   │   ├── uba
│   │   ├── ube
│   │   └── utils
│   │       ├── uart
│   │       └── usrt
│   └── testbench
├── maindec
├── microcode
│   ├── ITS
│   ├── V130
│   └── V130R1
├── tools
│   ├── asm10
│   ├── mtdump
│   ├── seqparse
│   └── tapeutils
└── wiki
    └── images
        ├── cpu
        ├── csl
        ├── dup11
        ├── dz11
        ├── hw
        ├── kmc11
        ├── lp20
        ├── lp26
        ├── mem
        ├── mt
        ├── rh11
        ├── rpxx
        └── uba
</pre>

<h2>2.3 Building the Console Processor Executable</h2>

<p>The KS10 Console Processor application is a multi-threaded Linux
  application that controls and interacts with the the KS10 processor.
</p>

<p>The console software can be built four different ways:</p>

<ul>
  <li>cross-compiled on a Cygwin host, or</li>
  <li>cross-compiled on a Linux host, or</li>
  <li>cross-compiled on a Windows Subsystem for Linux (WSL) host, or</li>
  <li>compiled natively on the target.</li>
</ul>

<p>Of all the options, cross-compiling the software is definitely the
  fastest.
</p>

<p>These build processes are illustrated below.</p>

<p>Yes I know that I run the DE10-Nano target as root.
  Yes I'm aware that there are good reasons not to do that.
</p>

<h3>2.3.1 Cygwin Software Build</h3>

<p>The Cygwin build uses an ARM cross-compiler to buld the target
  software and then transfers the binary executable to the DE10-Nano
  target using Secure Copy (scp).
</p>

<p>The installation procedure for the ARM cross-compiler is detailed in the
  <a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Hardware#host-software">
    Host Software
  </a>
  section of this wiki.
</p>

<p>Note: The executable is statically linked so that the libraries
  on the DE10-Nano don't have to match the libraries on the host system.
</p>

<p>The software is built in the <code>code</code> directory as follows:</p>

<pre>
<b>$ cd code</b>
<b>$ make</b>
arm-none-linux-gnueabihf-g++ -static -Os -W -Wall -pthread -pipe -Wformat=0 commands.cpp config.cpp cursor.cpp dasm.cpp dz11.cpp dup11.cpp hist.cpp cmdline.cpp ks10.cpp lp20.cpp mt.cpp rp.cpp rh11.cpp tape.cpp main.cpp -o console
make xfer
make[1]: Entering directory '/cygdrive/f/pdpx/pdp10/ks10/code'
scp -B console root@ks10:/home/root/
console                                                                                                                 100% 4134KB   2.3MB/s   00:01
make[1]: Leaving directory '/cygdrive/f/pdpx/pdp10/ks10/code'
</pre>

<h3>2.3.2 Windows Subsystem for Linux (WSL) Software Build</h3>

<p>The WSL build uses an ARM cross-compiler to buld the target
  software and then transfers the binary executable to the
  DE10-Nano target using Secure Copy (scp).
</p>

<p>The installation procedure for the ARM cross-compiler is detailed in the
  <a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Hardware#host-software">
    Host Software
  </a>
  section of this wiki.
</p>

<p>Note: The executable is statically linked so that the libraries
  on the DE10-Nano don't have to match the libraries on the host system.
</p>

<p>The software is built in the <code>code</code> directory as follows:</p>

<pre>
<b>$ cd code</b>
<b>$ make</b>
arm-linux-gnueabihf-g++ -static -Os -W -Wall -pthread -pipe -Wformat=0 commands.cpp config.cpp cursor.cpp dasm.cpp dz11.cpp dup11.cpp hist.cpp cmdline.cpp ks10.cpp lp20.cpp mt.cpp rp.cpp rh11.cpp tape.cpp main.cpp -o console
make xfer
make[1]: Entering directory '/mnt/f/pdpx/pdp10/ks10/code'
scp -B console root@ks10:/home/root/
console                                                                                                                         100% 1102KB   5.0MB/s   00:00
make[1]: Leaving directory '/mnt/f/pdpx/pdp10/ks10/code'
</pre>

<h3>2.3.3 On Target Software Build</h3>

<p>The source files may be copied to the DE10-Nano target and compiled
  natively as follows:
</p>

<pre>
<b>$ make</b>
g++  -O2 -W -Wall -pthread -pipe -Wformat=0 commands.cpp config.cpp cursor.cpp dasm.cpp dz11.cpp dup11.cpp hist.cpp cmdline.cpp ks10.cpp lp20.cpp mt.cpp rp.cpp rh11.cpp tape.cpp main.cpp -o console
make xfer
make[1]: Entering directory '/home/root'
make[1]: Nothing to be done for 'xfer'.
make[1]: Leaving directory '/home/root'
</pre>

<h2>2.4 FPGA Firmware Tooling</h2>

<p>For now, the FPGA build process <em>requires</em> the Cygwin environment
  using Quartus 18.1.
</p>

<h3>2.4.1 Quartus 18.1 for Windows FPGA Firmware Build Process</h3>

<p>As stated above, the FPGA build process <em>requires</em> the
  Cygwin environment using Quartus 18.1.
</p>

<h3>2.4.2 Quartus 21.1 for Windows FPGA Firmware Build Process</h3>

<p>I have Quartus 21.1 for Windows installed but the
  <code>qsys-generate</code> build fails using my scripts as
  well as when using the Quartus IDE.
  Apparently it is a known issue and the workaround is to use Linux.
  I tried the workaround described at:
  https://forum.rocketboards.org/t/de10-nano-manual-instructions-fail-to-compile-ghrd-on-ubuntu-solved/1282
  and didn't have any success - but I haven't spent much time debugging this.
  All of the other Quartus 21.1 executables work properly.
</p>

<h3>2.4.3 Quartus 21.1 for Linux/WSL FPGA Firmware Build Process</h3>

I also have Quartus 21.1 for Linux using WSL installed.  The <code>qsys-generate</code>
build also fails using my script as well as when using the Quartus IDE.  It
fails differently -- it hangs forever with no progress after a certain point.

Both Quartus 21.1 for Windows and Quartus 21.1 for Linux both build the
the rest of the FPGA firmware which is everything but the SOC. It is only
<code>qsys-generate</code> that is broken.

I was also unable to make the Quartus Linux tool recognize the USB
Programmer. It fails with a
<code>
Error (213013): Programming hardware cable not detected
</code>
message.

I tried all the fixes at:
[https://www.jackenhack.com/quartus-prime-fpga-usb-blaster-problems-ubuntu-18-04/](https://www.jackenhack.com/quartus-prime-fpga-usb-blaster-problems-ubuntu-18-04/).  Nothing affected this issue.  I think the issue is related to WSL not forwarding the USB device into the virtual machine and is not related to Linux.  See below:

<pre>
<b>$ lsusb</b>
Bus 002 Device 001: ID 1d6b:0003 Linux Foundation 3.0 root hub
Bus 001 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub
</pre>

<h2>2.5 Building the FPGA Firmware</h2>

The FPGA Firmware build process is rather elaborate and roughly proceeds
as follows:

<ol>
  <li>Extract the microcode from the DEC microcode listing files.
      The KS10 FPGA contains two microcode ROMS: the Dispatch ROM and the
      Control ROM which are both part of the
      <a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Central-Processing-Unit%20(CPU)#microsequencer-useq">microsequencer</a>.
      A pair of awk scripts
      (<a href="https://github.com/KS10FPGA/KS10FPGA/blob/master/fpga/ks10/cpu/useq/crom.awk">crom.awk</a> and
      <a href="https://github.com/KS10FPGA/KS10FPGA/blob/master/fpga/ks10/cpu/useq/drom.awk">drom.awk</a>)
      extract the microcode from the
      <a href="https://github.com/KS10FPGA/KS10FPGA/blob/master/fpga/ks10/cpu/useq/ks10.mcr">DEC microcode listing file</a>
      and generate files that are used to initialize the two ROMS. Lastly, the
      KS10 CPU Serial Number is built into the microcode. The "crom.awk"
      microcode extraction tool also edits the microcode to store a non-default
      KS10 CPU Serial Number in the microcode.
  </li>
  <li>
      Quartus "qsys-generate" (aka Plaform Designer) takes the system-on-a-chip
      (SOC) description files and generates the top level SOC verilog files which
      can built with the KS10 RTL files. The SOC description files include things
      like the interface beteen the FPGA fabric and the
      <a href="https://www.intel.com/content/www/us/en/docs/programmable/683126/21-2/hard-processor-system-technical-reference.html">
         Intel Hard Processing System (HPS)</a>
      This interface includes memory interfaces, peripheral interfaces, the
      AXI4-lite slave interface which is the primary interface between the KS10
      and the ARM processors, interrupts, GPIO, etc.
  </li>
  <li>
      "quartus-map" analyzes and synthesizes the design.
  </li>
  <li>
      "quartus-fit" place-and-routes the design.
  </li>
  <li>
      "quartus-asm" assembles the design and creates and SRAM Object File (".sof").
  </li>
  <li>
      "quartus-sta" peforms a static timing analysis.
  </li>
  <li>
      Optionally "quartus-pgm" programs the FPGA (not the flash) via the JTAG
      interface.
  </li>
</ol>

<h3>2.5.1 FPGA Firmware Build Rules</h3>

The <code>fpga/makefile</code> has several targets that are useful when
building the FPGA firmware.

The default target simply builds the FPGA firmware and creates the
"de10_ks10.sof" SRAM Object File. The "de10_ks10.sof" file is used later to
program the FPGA. This is illustrated below:

<pre>
<b>$ make</b>
</pre>

The "pgm1" target will load whatever firmware is already built into the FPGA via
the JTAG interface.

<pre>
<b>$ make pgm1</b>
</pre>

The "pgm" target builds the FPGA firmware, creates the "de10_ks10.sof" file,
and loads the firmware into the FPGA via the JTAG interface as follows:

<pre>
<b>$ make pgm</b>
</pre>

A transcript of today's build of the FPGA is shown below.  Obviously this just
a 'snapshot' of the state of the design and will change as the design evolves.

Quartus is notorious for emitting a ton of "less than useful" (annoying)
warnings and information messages during the build process. In general there is
so junk in the output that it is difficult to find important messages that
should not be ignored.  I've done my best to filter out the noise and leave
the genuinely interesting messages in the output transcript.

<pre>
<b>$ make pgm</b>
Creating de10_top/quartus/de10_ks10.qsf
Creating de10_top/quartus/files.qsf
awk -v SERIALNUM=4097 -f ks10/cpu/useq/crom.awk < ks10/cpu/useq/ks10.mcr > ks10/cpu/useq/crom.dat
/cygdrive/c/intelFPGA_lite/18.1/quartus/bin64/quartus_map --read_settings_files=on --write_settings_files=off --rev=de10_ks10 --verilog_macro=QUARTUS \
--verilog_macro=SYNTHESIS --verilog_macro=SERIALNUM=4097 --verilog_macro=MAJOR_VER=\"00\" --verilog_macro=MINOR_VER=\"37\" --verilog_macro=CLKFRQ=12500000 \
--verilog_macro=SSRAMx18 --verilog_macro=RPXX_SIMSEEK --verilog_macro=RPXX_SIMDMD --verilog_macro=UBA1 --verilog_macro=RH11A --verilog_macro=UBA3 \
--verilog_macro=RH11B --verilog_macro=LP20 --verilog_macro=DZ11 --verilog_macro=DUP11 --verilog_macro=KMC11 --verilog_macro=UBA4 --verilog_macro=UBE1 \
--verilog_macro=UBE2 --verilog_macro=UBE3 --verilog_macro=UBE4  de10_top/quartus/de10_ks10
Info: *******************************************************************
Info: Running Quartus Prime Analysis & Synthesis
    Info: Version 18.1.0 Build 625 09/12/2018 SJ Lite Edition
    Info: Copyright (C) 2018  Intel Corporation. All rights reserved.
    Info: Your use of Intel Corporation's design tools, logic functions
    Info: and other software and tools, and its AMPP partner logic
    Info: functions, and any output files from any of the foregoing
    Info: (including device programming or simulation files), and any
    Info: associated documentation or information are expressly subject
    Info: to the terms and conditions of the Intel Program License
    Info: Subscription Agreement, the Intel Quartus Prime License Agreement,
    Info: the Intel FPGA IP License Agreement, or other applicable license
    Info: agreement, including, without limitation, that your use is for
    Info: the sole purpose of programming logic devices manufactured by
    Info: Intel and sold by Intel or its authorized distributors.  Please
    Info: refer to the applicable agreement for further details.
    Info: Processing started: Sat Mar 05 04:14:13 2022
Info: Command: quartus_map --read_settings_files=on --write_settings_files=off --rev=de10_ks10 --verilog_macro=QUARTUS --verilog_macro=SYNTHESIS \
--verilog_macro=SERIALNUM=4097 --verilog_macro=MAJOR_VER="00" --verilog_macro=MINOR_VER="37" --verilog_macro=CLKFRQ=12500000 --verilog_macro=SSRAMx18 \
--verilog_macro=RPXX_SIMSEEK --verilog_macro=RPXX_SIMDMD --verilog_macro=UBA1 --verilog_macro=RH11A --verilog_macro=UBA3 --verilog_macro=RH11B \
--verilog_macro=LP20 --verilog_macro=DZ11 --verilog_macro=DUP11 --verilog_macro=KMC11 --verilog_macro=UBA4 --verilog_macro=UBE1 --verilog_macro=UBE2 \
--verilog_macro=UBE3 --verilog_macro=UBE4 de10_top/quartus/de10_ks10
Info (20032): Parallel compilation is enabled and will use up to 16 processors
Info (12127): Elaborating entity "de10_ks10" for the top level hierarchy
Warning (10034): Output port "ESD_ADDR" at de10_ks10.v(160) has no driver File: F:/pdpx/pdp10/ks10/fpga/de10_top/quartus/de10_ks10.v Line: 160
Warning (10034): Output port "ESD_SCLK" at de10_ks10.v(153) has no driver File: F:/pdpx/pdp10/ks10/fpga/de10_top/quartus/de10_ks10.v Line: 153
Warning (10034): Output port "ESD_DO" at de10_ks10.v(155) has no driver File: F:/pdpx/pdp10/ks10/fpga/de10_top/quartus/de10_ks10.v Line: 155
Warning (10034): Output port "ESD_CS_N" at de10_ks10.v(156) has no driver File: F:/pdpx/pdp10/ks10/fpga/de10_top/quartus/de10_ks10.v Line: 156
Warning (10034): Output port "ESD_RST_N" at de10_ks10.v(157) has no driver File: F:/pdpx/pdp10/ks10/fpga/de10_top/quartus/de10_ks10.v Line: 157
Warning (10034): Output port "ESD_RD_N" at de10_ks10.v(158) has no driver File: F:/pdpx/pdp10/ks10/fpga/de10_top/quartus/de10_ks10.v Line: 158
Warning (10034): Output port "ESD_WR_N" at de10_ks10.v(159) has no driver File: F:/pdpx/pdp10/ks10/fpga/de10_top/quartus/de10_ks10.v Line: 159
Warning (10030): Net "dupTXFIFO" at ks10.sv(347) has no driver or initial value, using a default initial value '0' File: F:/pdpx/pdp10/ks10/fpga/ks10/ks10.sv Line: 347
Warning (10030): Net "dupTXE" at ks10.sv(338) has no driver or initial value, using a default initial value '0' File: F:/pdpx/pdp10/ks10/fpga/ks10/ks10.sv Line: 338
Warning (10030): Net "dupRXF" at ks10.sv(348) has no driver or initial value, using a default initial value '0' File: F:/pdpx/pdp10/ks10/fpga/ks10/ks10.sv Line: 348
Info (10008): Verilog HDL or VHDL information: EDA Netlist Writer cannot regroup multidimensional array "wire_to_nowhere_64" into its bus
Info (10041): Inferred latch for "dpreg[35]" at cpu.sv(202) File: F:/pdpx/pdp10/ks10/fpga/ks10/cpu/cpu.sv Line: 202
Info (10041): Inferred latch for "dpreg[34]" at cpu.sv(202) File: F:/pdpx/pdp10/ks10/fpga/ks10/cpu/cpu.sv Line: 202
Info (10041): Inferred latch for "dpreg[33]" at cpu.sv(202) File: F:/pdpx/pdp10/ks10/fpga/ks10/cpu/cpu.sv Line: 202
Info (10041): Inferred latch for "dpreg[32]" at cpu.sv(202) File: F:/pdpx/pdp10/ks10/fpga/ks10/cpu/cpu.sv Line: 202
Info (10041): Inferred latch for "dpreg[31]" at cpu.sv(202) File: F:/pdpx/pdp10/ks10/fpga/ks10/cpu/cpu.sv Line: 202
Info (10041): Inferred latch for "dpreg[30]" at cpu.sv(202) File: F:/pdpx/pdp10/ks10/fpga/ks10/cpu/cpu.sv Line: 202
Info (10041): Inferred latch for "dpreg[29]" at cpu.sv(202) File: F:/pdpx/pdp10/ks10/fpga/ks10/cpu/cpu.sv Line: 202
Info (10041): Inferred latch for "dpreg[28]" at cpu.sv(202) File: F:/pdpx/pdp10/ks10/fpga/ks10/cpu/cpu.sv Line: 202
Info (10041): Inferred latch for "dpreg[27]" at cpu.sv(202) File: F:/pdpx/pdp10/ks10/fpga/ks10/cpu/cpu.sv Line: 202
Info (10041): Inferred latch for "dpreg[26]" at cpu.sv(202) File: F:/pdpx/pdp10/ks10/fpga/ks10/cpu/cpu.sv Line: 202
Info (10041): Inferred latch for "dpreg[25]" at cpu.sv(202) File: F:/pdpx/pdp10/ks10/fpga/ks10/cpu/cpu.sv Line: 202
Info (10041): Inferred latch for "dpreg[24]" at cpu.sv(202) File: F:/pdpx/pdp10/ks10/fpga/ks10/cpu/cpu.sv Line: 202
Info (10041): Inferred latch for "dpreg[23]" at cpu.sv(202) File: F:/pdpx/pdp10/ks10/fpga/ks10/cpu/cpu.sv Line: 202
Info (10041): Inferred latch for "dpreg[22]" at cpu.sv(202) File: F:/pdpx/pdp10/ks10/fpga/ks10/cpu/cpu.sv Line: 202
Info (10041): Inferred latch for "dpreg[21]" at cpu.sv(202) File: F:/pdpx/pdp10/ks10/fpga/ks10/cpu/cpu.sv Line: 202
Info (10041): Inferred latch for "dpreg[20]" at cpu.sv(202) File: F:/pdpx/pdp10/ks10/fpga/ks10/cpu/cpu.sv Line: 202
Info (10041): Inferred latch for "dpreg[19]" at cpu.sv(202) File: F:/pdpx/pdp10/ks10/fpga/ks10/cpu/cpu.sv Line: 202
Info (10041): Inferred latch for "dpreg[18]" at cpu.sv(202) File: F:/pdpx/pdp10/ks10/fpga/ks10/cpu/cpu.sv Line: 202
Info (10041): Inferred latch for "dpreg[17]" at cpu.sv(202) File: F:/pdpx/pdp10/ks10/fpga/ks10/cpu/cpu.sv Line: 202
Info (10041): Inferred latch for "dpreg[16]" at cpu.sv(202) File: F:/pdpx/pdp10/ks10/fpga/ks10/cpu/cpu.sv Line: 202
Info (10041): Inferred latch for "dpreg[15]" at cpu.sv(202) File: F:/pdpx/pdp10/ks10/fpga/ks10/cpu/cpu.sv Line: 202
Info (10041): Inferred latch for "dpreg[14]" at cpu.sv(202) File: F:/pdpx/pdp10/ks10/fpga/ks10/cpu/cpu.sv Line: 202
Info (10041): Inferred latch for "dpreg[13]" at cpu.sv(202) File: F:/pdpx/pdp10/ks10/fpga/ks10/cpu/cpu.sv Line: 202
Info (10041): Inferred latch for "dpreg[12]" at cpu.sv(202) File: F:/pdpx/pdp10/ks10/fpga/ks10/cpu/cpu.sv Line: 202
Info (10041): Inferred latch for "dpreg[11]" at cpu.sv(202) File: F:/pdpx/pdp10/ks10/fpga/ks10/cpu/cpu.sv Line: 202
Info (10041): Inferred latch for "dpreg[10]" at cpu.sv(202) File: F:/pdpx/pdp10/ks10/fpga/ks10/cpu/cpu.sv Line: 202
Info (10041): Inferred latch for "dpreg[9]" at cpu.sv(202) File: F:/pdpx/pdp10/ks10/fpga/ks10/cpu/cpu.sv Line: 202
Info (10041): Inferred latch for "dpreg[8]" at cpu.sv(202) File: F:/pdpx/pdp10/ks10/fpga/ks10/cpu/cpu.sv Line: 202
Info (10041): Inferred latch for "dpreg[7]" at cpu.sv(202) File: F:/pdpx/pdp10/ks10/fpga/ks10/cpu/cpu.sv Line: 202
Info (10041): Inferred latch for "dpreg[6]" at cpu.sv(202) File: F:/pdpx/pdp10/ks10/fpga/ks10/cpu/cpu.sv Line: 202
Info (10041): Inferred latch for "dpreg[5]" at cpu.sv(202) File: F:/pdpx/pdp10/ks10/fpga/ks10/cpu/cpu.sv Line: 202
Info (10041): Inferred latch for "dpreg[4]" at cpu.sv(202) File: F:/pdpx/pdp10/ks10/fpga/ks10/cpu/cpu.sv Line: 202
Info (10041): Inferred latch for "dpreg[3]" at cpu.sv(202) File: F:/pdpx/pdp10/ks10/fpga/ks10/cpu/cpu.sv Line: 202
Info (10041): Inferred latch for "dpreg[2]" at cpu.sv(202) File: F:/pdpx/pdp10/ks10/fpga/ks10/cpu/cpu.sv Line: 202
Info (10041): Inferred latch for "dpreg[1]" at cpu.sv(202) File: F:/pdpx/pdp10/ks10/fpga/ks10/cpu/cpu.sv Line: 202
Info (10041): Inferred latch for "dpreg[0]" at cpu.sv(202) File: F:/pdpx/pdp10/ks10/fpga/ks10/cpu/cpu.sv Line: 202
Info (10264): Verilog HDL Case Statement information at debug.v(102): all case item expressions in this case statement are onehot File: F:/pdpx/pdp10/ks10/fpga/ks10/debug/debug.v Line: 102
Info (10264): Verilog HDL Case Statement information at uart_tx.v(392): all case item expressions in this case statement are onehot File: F:/pdpx/pdp10/ks10/fpga/ks10/utils/uart/uart_tx.v Line: 392
Info (19000): Inferred 15 megafunctions from design logic
    Info (276029): Inferred altsyncram megafunction from the following design logic: "soc_system:u0|KS10:ks10|RH11:uRH11B|RHDB:DB|mem_rtl_0"
    Info (276029): Inferred altsyncram megafunction from the following design logic: "soc_system:u0|KS10:ks10|KMC11:uKMC11|KMCMEM:uMEM|ram_rtl_0"
    Info (276029): Inferred altsyncram megafunction from the following design logic: "soc_system:u0|KS10:ks10|KMC11:uKMC11|KMCSEQ:uSEQ|kmcCRAM_MEM_rtl_0"
    Info (276029): Inferred altsyncram megafunction from the following design logic: "soc_system:u0|KS10:ks10|LP26:uLP26|lpDVFUDAT_rtl_0"
    Info (276029): Inferred altsyncram megafunction from the following design logic: "soc_system:u0|KS10:ks10|LP26:uLP26|lpLINBUF_rtl_0"
    Info (276029): Inferred altsyncram megafunction from the following design logic: "soc_system:u0|KS10:ks10|LP20:uLP20|LPRAMD:RAMD|ramDATA_rtl_0"
    Info (276029): Inferred altsyncram megafunction from the following design logic: "soc_system:u0|KS10:ks10|LP20:uLP20|LPRAMD:RAMD|ramCTRL_rtl_0"
    Info (276029): Inferred altsyncram megafunction from the following design logic: "soc_system:u0|KS10:ks10|DZ11:uDZ11|DZRBUF:RBUF|FIFO:RBUF|mem_rtl_0"
    Info (276029): Inferred altsyncram megafunction from the following design logic: "soc_system:u0|KS10:ks10|RH11:uRH11A|RHDB:DB|mem_rtl_0"
    Info (276029): Inferred altsyncram megafunction from the following design logic: "soc_system:u0|KS10:ks10|DEBUG:uDEBUG|FIFO:TRACE_BUFFER|mem_rtl_0"
    Info (276029): Inferred altsyncram megafunction from the following design logic: "soc_system:u0|KS10:ks10|CPU:uCPU|RAMFILE:uRAMFILE|ram_rtl_0"
    Info (276029): Inferred altsyncram megafunction from the following design logic: "soc_system:u0|KS10:ks10|CPU:uCPU|PAGER:uPAGER|pageTABLE_rtl_0"
    Info (276029): Inferred altsyncram megafunction from the following design logic: "soc_system:u0|KS10:ks10|CPU:uCPU|USEQ:uUSEQ|STACK:uSTACK|stack_rtl_0"
    Info (276029): Inferred altsyncram megafunction from the following design logic: "soc_system:u0|KS10:ks10|CPU:uCPU|USEQ:uUSEQ|CROM:uCROM|CROM_rtl_0"
    Info (276029): Inferred altsyncram megafunction from the following design logic: "soc_system:u0|KS10:ks10|CPU:uCPU|DROM:uDROM|DROM_rtl_0"
Warning (14284): Synthesized away the following node(s):
    Warning (14285): Synthesized away the following RAM node(s):
Warning (13039): The following bidirectional pins have no drivers
    Warning (13040): bidirectional pin "ESD_DIO" has no driver File: F:/pdpx/pdp10/ks10/fpga/de10_top/quartus/de10_ks10.v Line: 161
Warning (13009): TRI or OPNDRN buffers permanently enabled
Warning (13024): Output pins are stuck at VCC or GND
    Warning (13410): Pin "LED_PWR_N" is stuck at GND File: F:/pdpx/pdp10/ks10/fpga/de10_top/quartus/de10_ks10.v Line: 148
    Warning (13410): Pin "LED_BOOT_N" is stuck at GND File: F:/pdpx/pdp10/ks10/fpga/de10_top/quartus/de10_ks10.v Line: 150
    Warning (13410): Pin "ESD_SCLK" is stuck at GND File: F:/pdpx/pdp10/ks10/fpga/de10_top/quartus/de10_ks10.v Line: 153
    Warning (13410): Pin "ESD_DO" is stuck at GND File: F:/pdpx/pdp10/ks10/fpga/de10_top/quartus/de10_ks10.v Line: 155
    Warning (13410): Pin "ESD_CS_N" is stuck at GND File: F:/pdpx/pdp10/ks10/fpga/de10_top/quartus/de10_ks10.v Line: 156
    Warning (13410): Pin "ESD_RST_N" is stuck at GND File: F:/pdpx/pdp10/ks10/fpga/de10_top/quartus/de10_ks10.v Line: 157
    Warning (13410): Pin "ESD_RD_N" is stuck at GND File: F:/pdpx/pdp10/ks10/fpga/de10_top/quartus/de10_ks10.v Line: 158
    Warning (13410): Pin "ESD_WR_N" is stuck at GND File: F:/pdpx/pdp10/ks10/fpga/de10_top/quartus/de10_ks10.v Line: 159
    Warning (13410): Pin "ESD_ADDR[0]" is stuck at GND File: F:/pdpx/pdp10/ks10/fpga/de10_top/quartus/de10_ks10.v Line: 160
    Warning (13410): Pin "ESD_ADDR[1]" is stuck at GND File: F:/pdpx/pdp10/ks10/fpga/de10_top/quartus/de10_ks10.v Line: 160
    Warning (13410): Pin "ESD_ADDR[2]" is stuck at GND File: F:/pdpx/pdp10/ks10/fpga/de10_top/quartus/de10_ks10.v Line: 160
    Warning (13410): Pin "ESD_ADDR[3]" is stuck at GND File: F:/pdpx/pdp10/ks10/fpga/de10_top/quartus/de10_ks10.v Line: 160
    Warning (13410): Pin "ESD_ADDR[4]" is stuck at GND File: F:/pdpx/pdp10/ks10/fpga/de10_top/quartus/de10_ks10.v Line: 160
Info (286031): Timing-Driven Synthesis is running on partition "Top"
Info (17049): 320 registers lost all their fanouts during netlist optimizations.
Info (286031): Timing-Driven Synthesis is running on partition "soc_system_hps_hps_io_border:border"
Info (144001): Generated suppressed messages file F:/pdpx/pdp10/ks10/fpga/de10_top/quartus/output_files/de10_ks10.map.smsg
Info (16010): Generating hard_block partition "hard_block:auto_generated_inst"
    Info (16011): Adding 14 node(s), including 0 DDIO, 4 PLL, 0 transceiver and 0 LCELL
Warning (21074): Design contains 12 input pin(s) that do not drive logic
    Warning (15610): No output dependent on input pin "SW_BOOT_N" File: F:/pdpx/pdp10/ks10/fpga/de10_top/quartus/de10_ks10.v Line: 146
    Warning (15610): No output dependent on input pin "SW_HALT_N" File: F:/pdpx/pdp10/ks10/fpga/de10_top/quartus/de10_ks10.v Line: 147
    Warning (15610): No output dependent on input pin "ESD_DI" File: F:/pdpx/pdp10/ks10/fpga/de10_top/quartus/de10_ks10.v Line: 154
    Warning (15610): No output dependent on input pin "KEY[0]" File: F:/pdpx/pdp10/ks10/fpga/de10_top/quartus/de10_ks10.v Line: 163
    Warning (15610): No output dependent on input pin "KEY[1]" File: F:/pdpx/pdp10/ks10/fpga/de10_top/quartus/de10_ks10.v Line: 163
    Warning (15610): No output dependent on input pin "SW[0]" File: F:/pdpx/pdp10/ks10/fpga/de10_top/quartus/de10_ks10.v Line: 164
    Warning (15610): No output dependent on input pin "SW[1]" File: F:/pdpx/pdp10/ks10/fpga/de10_top/quartus/de10_ks10.v Line: 164
    Warning (15610): No output dependent on input pin "SW[2]" File: F:/pdpx/pdp10/ks10/fpga/de10_top/quartus/de10_ks10.v Line: 164
    Warning (15610): No output dependent on input pin "SW[3]" File: F:/pdpx/pdp10/ks10/fpga/de10_top/quartus/de10_ks10.v Line: 164
    Warning (15610): No output dependent on input pin "SPARE0" File: F:/pdpx/pdp10/ks10/fpga/de10_top/quartus/de10_ks10.v Line: 165
    Warning (15610): No output dependent on input pin "SPARE1" File: F:/pdpx/pdp10/ks10/fpga/de10_top/quartus/de10_ks10.v Line: 166
    Warning (15610): No output dependent on input pin "SPARE2" File: F:/pdpx/pdp10/ks10/fpga/de10_top/quartus/de10_ks10.v Line: 168
Info (21057): Implemented 27513 device resources after synthesis - the final resource count might be different
    Info (21058): Implemented 37 input pins
    Info (21059): Implemented 102 output pins
    Info (21060): Implemented 84 bidirectional pins
    Info (21061): Implemented 26305 logic cells
    Info (21064): Implemented 332 RAM segments
    Info (21065): Implemented 4 PLLs
    Info (21066): Implemented 1 delay-locked loops
Info: Quartus Prime Analysis & Synthesis was successful. 0 errors, 42 warnings
    Info: Peak virtual memory: 5457 megabytes
    Info: Processing ended: Sat Mar 05 04:18:39 2022
    Info: Elapsed time: 00:04:26
    Info: Total CPU time (on all processors): 00:03:42
/cygdrive/c/intelFPGA_lite/18.1/quartus/bin64/quartus_fit --read_settings_files=off --write_settings_files=off --rev=de10_ks10 de10_top/quartus/de10_ks10
Info: *******************************************************************
Info: Running Quartus Prime Fitter
    Info: Version 18.1.0 Build 625 09/12/2018 SJ Lite Edition
    Info: Copyright (C) 2018  Intel Corporation. All rights reserved.
    Info: Your use of Intel Corporation's design tools, logic functions
    Info: and other software and tools, and its AMPP partner logic
    Info: functions, and any output files from any of the foregoing
    Info: (including device programming or simulation files), and any
    Info: associated documentation or information are expressly subject
    Info: to the terms and conditions of the Intel Program License
    Info: Subscription Agreement, the Intel Quartus Prime License Agreement,
    Info: the Intel FPGA IP License Agreement, or other applicable license
    Info: agreement, including, without limitation, that your use is for
    Info: the sole purpose of programming logic devices manufactured by
    Info: Intel and sold by Intel or its authorized distributors.  Please
    Info: refer to the applicable agreement for further details.
    Info: Processing started: Sat Mar 05 04:18:40 2022
Info: Command: quartus_fit --read_settings_files=off --write_settings_files=off --rev=de10_ks10 de10_top/quartus/de10_ks10
Info: qfit2_default_script.tcl version: #1
Info: Project  = de10_ks10
Info: Revision = de10_ks10
Info (20032): Parallel compilation is enabled and will use up to 16 processors
Info (119006): Selected device 5CSEBA6U23I7 for design "de10_ks10"
Info (21077): Low junction temperature is -40 degrees C
Info (21077): High junction temperature is 100 degrees C
Info (171003): Fitter is performing an Auto Fit compilation, which may decrease Fitter effort to reduce compilation time
Info (176045): Design uses memory blocks. Violating setup or hold times of memory block address registers for either read or write operations could cause memory contents to be corrupted. Make sure that all memory block address registers meet the setup and hold time requirements.
Critical Warning (169085): No exact pin location assignment(s) for 72 pins of 223 total pins. For the list of pins please refer to the I/O Assignment Warnings table in the fitter report.
Critical Warning (174073): No exact pin location assignment(s) for 1 RUP, RDN, or RZQ pins of 1 total RUP, RDN or RZQ pins
    Info (174074): RUP, RDN, or RZQ pin HPS_DDR3_RZQ not assigned to an exact location on the device File: F:/pdpx/pdp10/ks10/fpga/de10_top/quartus/de10_ks10.v Line: 78
Info (184020): Starting Fitter periphery placement operations
Warning (177007): PLL(s) placed in location FRACTIONALPLL_X0_Y15_N0 do not have a PLL clock to compensate specified - the Fitter will attempt to compensate all PLL clocks
    Info (177008): PLL soc_system:u0|KS10:ks10|altera_pll:PLL|general[0].gpll~FRACTIONAL_PLL
Info (11178): Promoted 5 clocks (5 global)
    Info (11162): soc_system:u0|soc_system_hps:hps|soc_system_hps_fpga_interfaces:fpga_interfaces|h2f_rst_n[0]~CLKENA0 with 4 fanout uses global clock CLKCTRL_G11
    Info (11162): soc_system:u0|KS10:ks10|altera_pll:PLL|outclk_wire[0]~CLKENA0 with 11740 fanout uses global clock CLKCTRL_G7
    Info (11162): soc_system:u0|KS10:ks10|altera_pll:PLL|outclk_wire[1]~CLKENA0 with 41 fanout uses global clock CLKCTRL_G5
    Info (11162): soc_system:u0|KS10:ks10|altera_pll:PLL|outclk_wire[3]~CLKENA0 with 41 fanout uses global clock CLKCTRL_G2
    Info (11162): soc_system:u0|KS10:ks10|altera_pll:PLL|outclk_wire[2]~CLKENA0 with 5 fanout uses global clock CLKCTRL_G6
Info (11191): Automatically promoted 1 clock (1 global)
    Info (11162): FPGA_CLK1_50~inputCLKENA0 with 60 fanout uses global clock CLKCTRL_G4
Info (184021): Fitter periphery placement operations ending: elapsed time is 00:00:03
Warning (335093): The Timing Analyzer is analyzing 36 combinational loops as latches. For more details, run the Check Timing command in the Timing Analyzer or view the "User-Specified and Inferred Latches" table in the Analysis & Synthesis report.
Info (332104): Reading SDC File: 'de10_ks10.sdc'
Warning (332174): Ignored filter at de10_ks10.sdc(45): SSRAM_CLK could not be matched with a clock File: F:/PDPx/pdp10/ks10/fpga/de10_top/quartus/de10_ks10.sdc Line: 45
Warning (332049): Ignored set_input_delay at de10_ks10.sdc(45): Argument -clock is an empty collection File: F:/PDPx/pdp10/ks10/fpga/de10_top/quartus/de10_ks10.sdc Line: 45
    Info (332050): set_input_delay  -clock [get_clocks SSRAM_CLK] -max  6.5 [get_ports {SSRAM_D*}] File: F:/PDPx/pdp10/ks10/fpga/de10_top/quartus/de10_ks10.sdc Line: 45
Info (332110): Deriving PLL clocks
    Info (332110): create_generated_clock -source {u0|ks10|PLL|general[0].gpll~FRACTIONAL_PLL|refclkin} -multiply_by 6 -duty_cycle 50.00 -name {u0|ks10|PLL|general[0].gpll~FRACTIONAL_PLL|vcoph[0]} {u0|ks10|PLL|general[0].gpll~FRACTIONAL_PLL|vcoph[0]}
    Info (332110): create_generated_clock -source {u0|ks10|PLL|general[0].gpll~PLL_OUTPUT_COUNTER|vco0ph[0]} -divide_by 24 -duty_cycle 50.00 -name {u0|ks10|PLL|general[0].gpll~PLL_OUTPUT_COUNTER|divclk} {u0|ks10|PLL|general[0].gpll~PLL_OUTPUT_COUNTER|divclk}
    Info (332110): create_generated_clock -source {u0|ks10|PLL|general[1].gpll~PLL_OUTPUT_COUNTER|vco0ph[0]} -divide_by 24 -phase 90.00 -duty_cycle 50.00 -name {u0|ks10|PLL|general[1].gpll~PLL_OUTPUT_COUNTER|divclk} {u0|ks10|PLL|general[1].gpll~PLL_OUTPUT_COUNTER|divclk}
    Info (332110): create_generated_clock -source {u0|ks10|PLL|general[3].gpll~PLL_OUTPUT_COUNTER|vco0ph[0]} -divide_by 24 -phase 270.00 -duty_cycle 50.00 -name {u0|ks10|PLL|general[3].gpll~PLL_OUTPUT_COUNTER|divclk} {u0|ks10|PLL|general[3].gpll~PLL_OUTPUT_COUNTER|divclk}
    Info (332110): create_generated_clock -source {u0|ks10|PLL|general[2].gpll~PLL_OUTPUT_COUNTER|vco0ph[0]} -divide_by 24 -phase 180.00 -duty_cycle 50.00 -name {u0|ks10|PLL|general[2].gpll~PLL_OUTPUT_COUNTER|divclk} {u0|ks10|PLL|general[2].gpll~PLL_OUTPUT_COUNTER|divclk}
Info (332151): Clock uncertainty is not calculated until you update the timing netlist.
Info (332104): Reading SDC File: 'soc_system/synthesis/submodules/altera_reset_controller.sdc'
Info (332104): Reading SDC File: 'soc_system/synthesis/submodules/altera_avalon_st_handshake_clock_crosser.sdc'
Info (332104): Reading SDC File: 'soc_system/synthesis/submodules/hps_sdram_p0.sdc'
Info (332151): Clock uncertainty is not calculated until you update the timing netlist.
Info (332104): Reading SDC File: 'soc_system/synthesis/submodules/soc_system_hps_hps_io_border.sdc'
Info (332097): The following timing edges are non-unate.  The Timing Analyzer will assume pos-unate behavior for these edges in the clock network.
    Info (332098): From: u0|hps|fpga_interfaces|hps2fpga_light_weight|clk  to: soc_system:u0|soc_system_hps:hps|soc_system_hps_fpga_interfaces:fpga_interfaces|hps2fpga_light_weight~FF_3425
    Info (332098): From: u0|hps|hps_io|border|i2c0_inst|i2c_clk  to: soc_system:u0|soc_system_hps:hps|soc_system_hps_hps_io:hps_io|soc_system_hps_hps_io_border:border|i2c0_inst~FF_3393
    Info (332098): From: u0|hps|hps_io|border|i2c1_inst|i2c_clk  to: soc_system:u0|soc_system_hps:hps|soc_system_hps_hps_io:hps_io|soc_system_hps_hps_io_border:border|i2c1_inst~FF_3393
    Info (332098): From: u0|hps|hps_io|border|usb1_inst|usb_ulpi_clk  to: soc_system:u0|soc_system_hps:hps|soc_system_hps_hps_io:hps_io|soc_system_hps_hps_io_border:border|usb1_inst~FF_3474
    Info (332098): Cell: u0|ks10|PLL|general[0].gpll~FRACTIONAL_PLL  from: refclkin  to: fbclk
    Info (332098): Cell: u0|ks10|PLL|general[0].gpll~PLL_OUTPUT_COUNTER  from: vco0ph[0]  to: divclk
    Info (332098): Cell: u0|ks10|PLL|general[0].gpll~PLL_REFCLK_SELECT  from: clkin[0]  to: clkout
    Info (332098): Cell: u0|ks10|PLL|general[1].gpll~PLL_OUTPUT_COUNTER  from: vco0ph[0]  to: divclk
    Info (332098): Cell: u0|ks10|PLL|general[2].gpll~PLL_OUTPUT_COUNTER  from: vco0ph[0]  to: divclk
    Info (332098): Cell: u0|ks10|PLL|general[3].gpll~PLL_OUTPUT_COUNTER  from: vco0ph[0]  to: divclk
Info (332123): Deriving Clock Uncertainty. Please refer to report_sdc in the Timing Analyzer to see clock uncertainties.
Info (332152): The following assignments are ignored by the derive_clock_uncertainty command
Info (332171): The following clock uncertainty values are less than the recommended values that would be applied by the derive_clock_uncertainty command
Info (332129): Detected timing requirements -- optimizing circuit to achieve only the specified requirements
Info (332111): Found 27 clocks
    Info (332111):   Period   Clock Name
    Info (332111): ======== ============
    Info (332111):   20.000 FPGA_CLK1_50
    Info (332111):    2.500 HPS_DDR3_CK_N
    Info (332111):    2.500 HPS_DDR3_CK_P
    Info (332111):    2.500 HPS_DDR3_DQS_N[0]_OUT
    Info (332111):    2.500 HPS_DDR3_DQS_N[1]_OUT
    Info (332111):    2.500 HPS_DDR3_DQS_N[2]_OUT
    Info (332111):    2.500 HPS_DDR3_DQS_N[3]_OUT
    Info (332111):    2.500 HPS_DDR3_DQS_P[0]_IN
    Info (332111):    2.500 HPS_DDR3_DQS_P[0]_OUT
    Info (332111):    2.500 HPS_DDR3_DQS_P[1]_IN
    Info (332111):    2.500 HPS_DDR3_DQS_P[1]_OUT
    Info (332111):    2.500 HPS_DDR3_DQS_P[2]_IN
    Info (332111):    2.500 HPS_DDR3_DQS_P[2]_OUT
    Info (332111):    2.500 HPS_DDR3_DQS_P[3]_IN
    Info (332111):    2.500 HPS_DDR3_DQS_P[3]_OUT
    Info (332111): 1000.000 HPS_I2C0_SCL
    Info (332111): 1000.000 HPS_I2C1_SCL
    Info (332111):   16.666  HPS_USB_CLK
    Info (332111):   50.000      SD_SCLK
    Info (332111):    2.500 soc_system:u0|soc_system_hps:hps|soc_system_hps_hps_io:hps_io|soc_system_hps_hps_io_border:border|hps_sdram:hps_sdram_inst|hps_sdram_pll:pll|afi_clk_write_clk
    Info (332111):    2.500 soc_system:u0|soc_system_hps:hps|soc_system_hps_hps_io:hps_io|soc_system_hps_hps_io_border:border|hps_sdram:hps_sdram_inst|hps_sdram_pll:pll|pll_write_clk_dq_write_clk
    Info (332111):    2.500 u0|hps|hps_io|border|hps_sdram_inst|hps_sdram_p0_sampling_clock
    Info (332111):    3.333 u0|ks10|PLL|general[0].gpll~FRACTIONAL_PLL|vcoph[0]
    Info (332111):   80.000 u0|ks10|PLL|general[0].gpll~PLL_OUTPUT_COUNTER|divclk
    Info (332111):   80.000 u0|ks10|PLL|general[1].gpll~PLL_OUTPUT_COUNTER|divclk
    Info (332111):   80.000 u0|ks10|PLL|general[2].gpll~PLL_OUTPUT_COUNTER|divclk
    Info (332111):   80.000 u0|ks10|PLL|general[3].gpll~PLL_OUTPUT_COUNTER|divclk
Info (176233): Starting register packing
Info (176235): Finished register packing
    Extra Info (176218): Packed 2 registers into blocks of type I/O output buffer
    Extra Info (176220): Created 1 register duplicates
Warning (15705): Ignored locations or region assignments to the following nodes
Info (11798): Fitter preparation operations ending: elapsed time is 00:00:33
Info (170189): Fitter placement preparation operations beginning
Info (14951): The Fitter is using Advanced Physical Optimization.
Info (170190): Fitter placement preparation operations ending: elapsed time is 00:00:33
Info (170191): Fitter placement operations beginning
Info (170137): Fitter placement was successful
Info (170192): Fitter placement operations ending: elapsed time is 00:00:31
Info (170193): Fitter routing operations beginning
Info (170195): Router estimated average interconnect usage is 12% of the available device resources
    Info (170196): Router estimated peak interconnect usage is 42% of the available device resources in the region that extends from location X33_Y23 to location X44_Y34
Info (170199): The Fitter performed an Auto Fit compilation.  Optimizations were skipped to reduce compilation time.
    Info (170201): Optimizations that may affect the design's routability were skipped
    Info (170200): Optimizations that may affect the design's timing were skipped
Info (170194): Fitter routing operations ending: elapsed time is 00:00:50
Info (11888): Total time spent on timing analysis during the Fitter is 68.39 seconds.
Info (334003): Started post-fitting delay annotation
Info (334004): Delay annotation completed successfully
Info (334003): Started post-fitting delay annotation
Info (334004): Delay annotation completed successfully
Info (11801): Fitter post-fit operations ending: elapsed time is 00:00:46
Warning (171167): Found invalid Fitter assignments. See the Ignored Assignments panel in the Fitter Compilation Report for more information.
Warning (169064): Following 2 pins have no output enable or a GND or VCC output enable - later changes to this connectivity may change fitting results
    Info (169065): Pin ESD_DIO has a permanently disabled output enable File: F:/pdpx/pdp10/ks10/fpga/de10_top/quartus/de10_ks10.v Line: 161
Info (169186): Following groups of pins have the same dynamic on-chip termination control
Info (144001): Generated suppressed messages file F:/pdpx/pdp10/ks10/fpga/de10_top/quartus/output_files/de10_ks10.fit.smsg
Info: Quartus Prime Fitter was successful. 0 errors, 9 warnings
    Info: Peak virtual memory: 9293 megabytes
    Info: Processing ended: Sat Mar 05 04:23:28 2022
    Info: Elapsed time: 00:04:48
    Info: Total CPU time (on all processors): 00:23:08
/cygdrive/c/intelFPGA_lite/18.1/quartus/bin64/quartus_asm --read_settings_files=off --write_settings_files=off --rev=de10_ks10 de10_top/quartus/de10_ks10
Info: *******************************************************************
Info: Running Quartus Prime Assembler
    Info: Version 18.1.0 Build 625 09/12/2018 SJ Lite Edition
    Info: Copyright (C) 2018  Intel Corporation. All rights reserved.
    Info: Your use of Intel Corporation's design tools, logic functions
    Info: and other software and tools, and its AMPP partner logic
    Info: functions, and any output files from any of the foregoing
    Info: (including device programming or simulation files), and any
    Info: associated documentation or information are expressly subject
    Info: to the terms and conditions of the Intel Program License
    Info: Subscription Agreement, the Intel Quartus Prime License Agreement,
    Info: the Intel FPGA IP License Agreement, or other applicable license
    Info: agreement, including, without limitation, that your use is for
    Info: the sole purpose of programming logic devices manufactured by
    Info: Intel and sold by Intel or its authorized distributors.  Please
    Info: refer to the applicable agreement for further details.
    Info: Processing started: Sat Mar 05 04:23:31 2022
Info: Command: quartus_asm --read_settings_files=off --write_settings_files=off --rev=de10_ks10 de10_top/quartus/de10_ks10
Info (115030): Assembler is generating device programming files
Info (11878): Hard Processor Subsystem configuration has not changed and a Preloader software update is not required
Info: Quartus Prime Assembler was successful. 0 errors, 0 warnings
    Info: Peak virtual memory: 5076 megabytes
    Info: Processing ended: Sat Mar 05 04:23:48 2022
    Info: Elapsed time: 00:00:17
    Info: Total CPU time (on all processors): 00:00:17
/cygdrive/c/intelFPGA_lite/18.1/quartus/bin64/quartus_pgm --mode=jtag --operation=p\;de10_top/quartus/output_files/de10_ks10.sof"@2" --quiet
Info: *******************************************************************
Info: Running Quartus Prime Programmer
    Info: Version 18.1.0 Build 625 09/12/2018 SJ Lite Edition
    Info: Copyright (C) 2018  Intel Corporation. All rights reserved.
    Info: Your use of Intel Corporation's design tools, logic functions
    Info: and other software and tools, and its AMPP partner logic
    Info: functions, and any output files from any of the foregoing
    Info: (including device programming or simulation files), and any
    Info: associated documentation or information are expressly subject
    Info: to the terms and conditions of the Intel Program License
    Info: Subscription Agreement, the Intel Quartus Prime License Agreement,
    Info: the Intel FPGA IP License Agreement, or other applicable license
    Info: agreement, including, without limitation, that your use is for
    Info: the sole purpose of programming logic devices manufactured by
    Info: Intel and sold by Intel or its authorized distributors.  Please
    Info: refer to the applicable agreement for further details.
    Info: Processing started: Sat Mar 05 04:23:48 2022
Info: Command: quartus_pgm --mode=jtag --operation=p;de10_top/quartus/output_files/de10_ks10.sof@2 --quiet
Info (213045): Using programming cable "DE-SoC [USB-1]"
Info (213011): Using programming file de10_top/quartus/output_files/de10_ks10.sof with checksum 0x03CDB876 for device 5CSEBA6U23@2
Info (209060): Started Programmer operation at Sat Mar 05 04:23:50 2022
Info (209016): Configuring device index 2
Info (209017): Device 2 contains JTAG ID code 0x02D020DD
Info (209007): Configuration succeeded -- 1 device(s) configured
Info (209011): Successfully performed operation(s)
Info (209061): Ended Programmer operation at Sat Mar 05 04:23:53 2022
Info: Quartus Prime Programmer was successful. 0 errors, 0 warnings
    Info: Peak virtual memory: 4442 megabytes
    Info: Processing ended: Sat Mar 05 04:23:53 2022
    Info: Elapsed time: 00:00:05
    Info: Total CPU time (on all processors): 00:00:01
/cygdrive/c/intelFPGA_lite/18.1/quartus/bin64/jtagconfig
1) DE-SoC [USB-1]
  4BA00477   SOCVHPS
  02D020DD   5CSEBA6(.|ES)/5CSEMA6/..

</pre>

For now, the FPGA firmware is volatile - it is not stored in the Target Flash
Memory and must be programmed each time the DE10-Nano is reset.  This keeps the
development platform in a factory default configuration during development. I
have a tool that is close to complete that will will allow the KS10 software to
load its own firmware into the FPGA at startup. Right now, it will load the FPGA
firmware after the Quartus tool has loaded the FPGA firmware once.  I suspect
that there is a register that is uninitialized in my programming software.

Or we can program the Target Flash Memory when things are stable enough.

<h2>2.6 Building the Custom KS10 Development Tools</h2>

I generally try to use scripts (like awk) that don't require compiling in the
build tooling.  However, the are a few tools that require a host-based C/C++
complier to build.  These tools, usage, and build process are listed below.

<h3>2.6.1 asm10</h3>

Asm10 is a tiny, very basic, nearly useless PDP10 assembler. I use it to
create small standalone diagnostic programs. This program was authored by
David Bridgham. It was slightly modified by me and is included here with
his permission.

The asm10 documentation is located at:<br>
<a href="https://github.com/KS10FPGA/KS10FPGA/tree/master/tools/asm10#readme">https://github.com/KS10FPGA/KS10FPGA/tree/master/tools/asm10#readme</a>

Build the <code>asm10</code> tool as follows:

<pre>
$ <b>cd &lt;install_directory&gt;/tools/asm10</b>
$ <b>make</b>
gcc -g -O3 -W -Wall -Wno-char-subscripts asm10.c ctype-asm.c opcodes.c pseudo.c sym.c -DKS10 -o asm10
$

</pre>

<code>asm10</code> is used to build the disk and tape bootloaders as well as test software.

<h3>2.6.2 tapeutils</h3>

The <code>tapeutils</code> are a group of programs that can read and write
various types of PDP10 tape files. These originally were originally unix
programs and is maintained externally to the KS10 project at:
<a href="https://github.com/brouhaha/tapeutils">https://github.com/brouhaha/tapeutils</a>
and is configured as a submodule of the KS10 FPGA git module.  Think of this as a
git repository inside of a git repository.

<!--
This has been fixed...

Currently, the 'tapeutil' package needs a one line patch to make it build properly
with cygwin. I've written a issue report and I've sent a pull request to the author
so that it will work here.

For now, the one line patch that must be applied to 'read.c' is:

```diff
$ diff --git a/read20.c b/read20.c
index 92ee00a..b152bf7 100644<br>
--- a/read20.c
+++ b/read20.c
@@ -86,7 +86,7 @@ char *expression = 0;
 char *re_comp_error;     /* Error message from re_comp() */
 extern char *re_comp();

-#if defined(__APPLE__) || defined(__OpenBSD__)
+#if defined(__APPLE__) || defined(__OpenBSD__) || defined(__CYGWIN__)
 static regex_t re_regexp;

 char *re_comp(char *s)
```
-->


For example, the RTL simulation tooling uses the <code>t10backup</code> program
to extract diagnostic programs from diagnostic tape images.

Build <code>tapeutils</code> tool as follows:

<pre>
$ <b>cd &lt;install_directory&gt;/tools/tapeutils</b>
$ <b>make</b>
cc -g -Wall   -c -o tapecopy.o tapecopy.c
cc -g -Wall   -c -o tapeio.o tapeio.c
cc -g  tapecopy.o tapeio.o   -o tapecopy
cc -g -Wall   -c -o tapedump.o tapedump.c
cc -g  tapedump.o tapeio.o   -o tapedump
cc -g -Wall   -c -o taperead.o taperead.c
cc -g  taperead.o tapeio.o   -o taperead
cc -g -Wall   -c -o tapewrite.o tapewrite.c
cc -g  tapewrite.o tapeio.o   -o tapewrite
cc -g -Wall   -c -o t10backup.o t10backup.c
In file included from t10backup.c:28:
t10backup.c: In function ‘downcase’:
t10backup.c:361:17: warning: array subscript has type ‘char’ [-Wchar-subscripts]
  361 |     if (isupper(*s)) *s = tolower(*s);
      |                 ^~
t10backup.c: In function ‘buildfilenames’:
t10backup.c:376:30: warning: ‘%s’ directive writing up to 99 bytes into a region of size between 0 and 99 [-Wformat-overflow=]
  376 |   sprintf (filespec [6], "%s.%s", filename, fileext);
      |                              ^~             ~~~~~~~
t10backup.c:376:3: note: ‘sprintf’ output between 2 and 200 bytes into a destination of size 100
  376 |   sprintf (filespec [6], "%s.%s", filename, fileext);
      |   ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
cc -g  t10backup.o tapeio.o   -o t10backup
cc -g -Wall   -c -o read20.o read20.c
In file included from read20.c:22:
read20.c: In function ‘main’:
read20.c:868:22: warning: array subscript has type ‘char’ [-Wchar-subscripts]
  868 |      argc && isdigit(**argv);
      |                      ^~~~~~
cc -g  read20.o tapeio.o   -o read20
cc -g -Wall   -c -o tapex.o tapex.c
In file included from tapex.c:28:
tapex.c: In function ‘downcase’:
tapex.c:298:17: warning: array subscript has type ‘char’ [-Wchar-subscripts]
  298 |     if (isupper(*s)) *s = tolower(*s);
      |                 ^~
tapex.c: In function ‘buildfilenames’:
tapex.c:313:27: warning: ‘%s’ directive writing up to 999 bytes into a region of size 100 [-Wformat-overflow=]
  313 |   sprintf (filespec [6], "%s.%s", filename, fileext);
      |                           ^~      ~~~~~~~~
tapex.c:313:3: note: ‘sprintf’ output between 2 and 1100 bytes into a destination of size 100
  313 |   sprintf (filespec [6], "%s.%s", filename, fileext);
      |   ^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
cc -g  tapex.o tapeio.o   -o tapex
$
</pre>

The tapeutils compilation will generate some warnings with modern compilers.
You can safely ignore the warnings.

<code>t10backup</code> is used to extract the diagnostic programs from the
diagnostic tape.

<h3>2.6.3 sav2verilog</h3>

When used in a simulation environment, the "sav2verilog" utility reads a PDP10
Save File (.SAV file), and creates verilog code that can be used to initalize
the simulated KS10 SSRAM memory to the contents of the .SAV file. This allows
the simulation to immediately beging executing the program without having to
simulate reading the executable from the disk drive or tape drive. This
significantly speeds up the simulation.

Specifically, "sav2verilog" program creates verilog 36-bit memory initialization
code that can be read by the <code>$readmemh()</code> function.

The sav2verilog documentation is located at:
<a href="https://github.com/KS10FPGA/KS10FPGA/tree/master/tools/sav2verilog#readme">https://github.com/KS10FPGA/KS10FPGA/tree/master/tools/sav2verilog#readme</a>

Build <code>sav2verilog</code> tool as follows:

<pre>
$ <b>cd &lt;install_directory&gt;/tools/sav2verilog</b>
$ <b>make</b>
gcc -O2 -W -Wall -Dx36 sav2verilog.c -o sav2verilog
$
</pre>

An example of the output of the <code>sav2verilog</code>utility is illustrated
below.

<pre>
//
// Do not edit this file.
// It was created by ../../tools/sav2verilog/sav2verilog DSQDA.SAV DSQDA.DAT
//

@50
0c6000400		// mem[000120] = 030600002000
000003180		// mem[000121] = 000000030600
@5b
0c5fc31ff		// mem[000133] = 030577030777
@5f
000000003		// mem[000137] = 000000000003
@120
560003000		// mem[000440] = 254000030000
560001000		// mem[000441] = 254000010000
560002000		// mem[000442] = 254000020000
560000401		// mem[000443] = 254000002001
@200
560000411		// mem[001000] = 254000002021
560000418		// mem[001001] = 254000002030
560000429		// mem[001002] = 254000002051
560000457		// mem[001003] = 254000002127
fffffffff		// mem[001004] = 777777777777
cf58b2d2e		// mem[001005] = 636542626456
000000003		// mem[001006] = 000000000003
fffffffff		// mem[001007] = 777777777777
562000208		// mem[001010] = 254200001010
562000209		// mem[001011] = 254200001011
56200020a		// mem[001012] = 254200001012
56200020b		// mem[001013] = 254200001013
56200020c		// mem[001014] = 254200001014
56200020d		// mem[001015] = 254200001015
56200020e		// mem[001016] = 254200001016
56200020f		// mem[001017] = 254200001017
562000210		// mem[001020] = 254200001020
</pre>

When the <code>$readmemh()</code> function is invoked, it starts reading data
records and address records.

In this case, a data record is simply a 36-bit (9 hex digit) hexadecimal value
that is to be stored at the current address. When the data record is read the
current address is incremented.

An address record begins with an '@' (at) character and is followed by a
hexadecimal address.

Both data records and address records can contain comments.

In summary, the information in the output file has two parts:

<ul>
  <li>
    The information before the <code>//</code> comment character is used by the
    <code>$readmemh()</code>verilog function and is provided in hexadecimal.
  </li>
  <li>
    The information after the  <code>//</code> comment character can be read
    and understood by some humans and is provided in octal. For example, most
    real PDP-10 programmers will recognize opcode 254 in the data above as a
    JRST instruction.
  </li>
</ul>

For more information about the <code>$readmemh()</code> function, consult a
good verilog reference.

<code>sav2verilog</code> is used to convert the .SAV files that are extracted
from the diagnostic tape into a format that can be merged and loaded into
the SSRAM memory.

<h3>2.6.4 Merge18 and merge36</h3>

These are awk scripts that concatinate diagnostic files together.

There are two versions: they both read 18-bit and 36-bit files; but
merge18 emits an 18-bit file and merge36 emits a 36-bit file.

<h2>2.7 Co-simulating the FPGA RTL and PDP-10 Software</h2>

<h3>2.7.1 Simulating with ModelSim</h3>

A 'free' version of ModelSim is available with the older Quartus tools from the
Intel website. I've done most of my simulation using ModelSim.

<h4>2.7.1.1 ModelSim Limitations</h4>

The 'free' version of ModelSim is limited to 10,000 lines of code. When the
design exceeds 10,000 lines of code, the simualtor slows down by a factor of
10 (my guess) and becomes useless.  The complete KS10 FPGA with all peripherals
included exceeded that line count a long time ago.

In order to simulate the design, some of the peripherals need to be elided from
the design.  The `fpga/makefile` makes adding and deleting peripherals simple.
Note: there is absolutely no issue fitting the entire design with all the
peripherals in the FPGA - the FPGA is less than 25 percent utilized.

<h3>2.7.2 Simulating with QuestaSim</h3>

A 'free' version of QuestaSim is available with the newer Quartus tools from the
Intel website. I've made a few changes to the makefile to support QuestaSim,
but I have not used it very much.

<h3>2.7.3 Simulation using Icarus Verilog</h3>

I don't use Icarus Verilog for simulation very much anymore. It is slower than
ModelSim.  I do occasionally verify that "iverilog" can 'parse and elaborate'
the design and I will fix syntax errors that might sneek into the design.

The advantage of Icarus Verilog is that it is Open Source and free to use.

<h3>2.7.4 Co-simulating FPGA and PDP-10 Software</h3>

It is often necessary to simulate the KS10 FPGA executing PDP-10 diagnostic
software while simultaneously observing the FPGA behavior. Fortunately it has
been a long time since the KS10 executed an diagnostic program incorrectly -
excluding the known pager issues. At this point of time, most of the debugging
involves peripheral devices that fail diagnostic tests.

The simulation is started in one of two ways:

<ol>
   <li>
     The simulator can be configured to boot the KS10 just like on the target
     by copying the boot loader into memory and executing it. The boot loader
     will access the simulated RP06 boot disk and load the diagnostic monitor
     from the RP06 disk drive.  This is generally the slower option of the two
     since the boot process spends a lot of time waiting for the disk drives.
   </li>
   <li>
     The simulator can load the diagnostic monitor and the diagnostic program
     directly into simulated memory before the simulation is started. The
     'make' tooling automates much of this process - but not all. The 'make'
     rules control scripts that extract the executables from tape files,
     merge executables together, and format the executable in a manner that
     way that verilog can used to initialize the simulated memory. Having
     gone to all the effort, the simulation startup is much faster.
   </li>
</ol>

I will illustrate how I simulate the KS10 FPGA and execute the diagnostics
using method (2) above.

First, build all the tools described above. They are required for the
simulation environment to build properly. I use a cygwin development
environment and that will be used here.

During simulation, the KS10 FPGA RTL code emits a lot of debugging
output that is written to files in the FPGA directory. In general,
each devices provides it's own debugging stream this is directed
to an output file.

Lets assume that I want to debug the RH11/TM03/TU45 tape system using
the DSTUB diagostic. These are the steps I would follow:

<ol>
  <li>Open a cygwin terminal. Issue the following commands:</li>
  <ul>
    <li><code>$ <b>cd &lt;project directory&gt;/fpga</code></li></b>
    <li><code>$ <b>touch cty_out.txt</b></code></li>
    <li><code>$ <b>tail -f cty_out.txt</code></b></li>
    <p>
      Note: you only need to <code>touch</code> the "cty_out.txt" file once to create the file.
    </p>
  </ul>
  <p>
    The simulator outputs the KS10 Console (CTY) to the file "cty_out.txt".
    The <code>tail</code> command will follow the KS10 Console output,
    character-by-character, on the cygwin terminal.
  </p>
  <li>Open a second cygwin terminal. Issue the following commands:</li>
  <ul>
    <li><code>$ <b>cd &lt;project directory&gt;/fpga</code></b>
    <li><code>$ <b>touch mtstatus.txt</b></code></li>
    <li><code>$ <b>tail -f mtstatus.txt</code></b>
    <p>
      Note: you only need to <code>touch</code> the "mtstatus.txt" file once to create the file.
    </p>
  </ul>
  <p>
    The simulator outputs various types of magtape status information
    to the file "mtstatus.txt". The <code>tail</code> command will follow
    the file output, character by character, on the cygwin terminal.
  </p>
  <li>Open a third cygwin terminal. Issue the following commands:</li>
  <ul>
    <li><code>$ <b>cd &lt;project directory&gt;/fpga</code></b>
    <li><code>$ <b>make DIAG=DSTUB vsim</code></b><br>
    <p>
      When the <a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Host-Computer-(Sim-Transcript)">build script (click to view)</a>
      has completed, the Modelsim application will open in a new window. The
      modelsim transcript window will constantly update with the Time and the
      Program Counter (PC). Other less useful information will scroll by quickly.<br>
    </p>
    <p>
      Beware: Some of the diagnostic programs take more than a week to simulate from
      start to finish on my fastest computer. I usually use the KS10 FPGA target to
      isolate problems and then patch the diagnostic to start at the failing test
      instead of at starting the beginning of the diagnostic tests.
    </p>
    <p>
      A screen capture of the terminals are shown below:
    </p>
    <table>
      <td>
        <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/simulation/mtstatus.txt.png" width="550">
      </td>
      <td>
        <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/simulation/cty_out.txt.png" width="550">
      </td>
    </table>
    <p>
      A screen capture of Modelsim application is shown below:
    </p>
    <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/simulation/Modelsim.png">
  </ul>
  <p>
    Note: The supported diagnostic names (and descriptions) are:
    <pre>
  DSKAA - DECSYSTEM 2020 BASIC INSTRUCTION DIAGNOSTIC ( 1)
  DSKAB - DECSYSTEM 2020 BASIC INSTRUCTION DIAGNOSTIC ( 2)
  DSKAC - DECSYSTEM 2020 BASIC INSTRUCTION DIAGNOSTIC ( 3)
  DSKAD - DECSYSTEM 2020 BASIC INSTRUCTION DIAGNOSTIC ( 4)
  DSKAE - DECSYSTEM 2020 BASIC INSTRUCTION DIAGNOSTIC ( 5)
  DSKAF - DECSYSTEM 2020 BASIC INSTRUCTION DIAGNOSTIC ( 6)
  DSKAG - DECSYSTEM 2020 BASIC INSTRUCTION DIAGNOSTIC ( 7)
  DSKAH - DECSYSTEM 2020 BASIC INSTRUCTION DIAGNOSTIC ( 8)
  DSKAI - DECSYSTEM 2020 BASIC INSTRUCTION DIAGNOSTIC ( 9)
  DSKAJ - DECSYSTEM 2020 BASIC INSTRUCTION DIAGNOSTIC (10)
  DSKAK - DECSYSTEM 2020 BASIC INSTRUCTION DIAGNOSTIC (11)
  DSKAL - DECSYSTEM 2020 BASIC INSTRUCTION DIAGNOSTIC (12)
  DSKAM - DECSYSTEM 2020 BASIC INSTRUCTION DIAGNOSTIC (13)
  DSKBA - DECSYSTEM 2020 BASIC INSTRUCTION RELIABILITY DIAGNOSTIC
  DSKCA - DECSYSTEM 2020 ADVANCED INSTRUCTION DIAGNOSTIC (1)
  DSKCB - DECSYSTEM 2020 ADVANCED INSTRUCTION DIAGNOSTIC (2)
  DSKCC - DECSYSTEM 2020 ADVANCED INSTRUCTION DIAGNOSTIC (3)
  DSKCD - DECSYSTEM 2020 ADVANCED INSTRUCTION DIAGNOSTIC (4)
  DSKCE - DECSYSTEM 2020 ADVANCED INSTRUCTION DIAGNOSTIC (5)
  DSKCF - DECSYSTEM 2020 ADVANCED INSTRUCTION DIAGNOSTIC (6)
  DSKCG - DECSYSTEM 2020 ADVANCED INSTRUCTION DIAGNOSTIC (7)
  DSKDA - DECSYSTEM 2020 CPU AND MEMORY RELIABILITY DIAGNOSTIC
  DSKEA - DECSYSTEM 2020 PAGING HARDWARE DIAGNOSTIC
  DSKEB - KS10 - CACHE DIAGNOSTIC
  DSKEC - KS10 - KL-PAGING DIAGNOSTIC
  DSKFA - DECSYSTEM 2020 INSTRUCTION TIMING DIAGNOSTIC
  DSDUA - DSDUA DECSYSTEM 2020 DUP-11 DIAGNOSTICS
  DSDZA - DECSYSTEM 2020 DZ11 ASYNC
  DSKMA - DECSYSTEM 2020 KMC11 DIAGNOSTICS
  DSLPA - DECSYSTEM 2020 LINE PRINTER DIAGNOSTIC [DSLPA]
  DSLTA - DECSYSTEM 2020 TELETYPE TEST
  DSMMA - DECSYSTEM 2020 KS10 1024K MEMORY DIAGNOSTIC (DSMMA)
  DSMMB - DECSYSTEM 2020 BLT/FLOATING 1-0 MEMORY EXERCISER TEST (DSMMB)
  DSMMC - DECSYSTEM 2020 FAST AC DIAGNOSTIC (DSMMC)
  DSMMD - DECSYSTEM 2020 MEMORY DIAGNOSTIC (DSMMD)
  DSRMA - DECSYSTEM 2020 RM03-RH11 BASIC DRIVE DIAGNOSTIC
  DSRMB - DECSYSTEM 2020 RH11 - RM03/RP06 - RELIABILITY DIAGNOSTIC
  DSRPA - DECSYSTEM 2020 RP06-RH11 BASIC DRIVE DIAGNOSTIC [DSRPA]
  DSTUA - DECSYSTEM 2020 RH11-TM02/03-TU45/TU77 BASIC DEVICE DIAGNOSTIC (DSTUA)
  DSTUB - DECSYSTEM 2020 RH11-TM02/03-TU16/TU45/TU77 RELIABILITY DIAGNOSTIC(DSTUB)
  DSUBA - DECSYSTEM 2020 UNIBUS ADAPTER EXERCISER  [ DSUBA ]
    </pre>
  </p>
</ol>

<h3>2.7.5 Extracting the RED PACK from Magtape</h3>

The DE10-Nano Console Program expects to find the RED PACK tape in the same
directory and the console executable.

"red405a2.tap" is a magtape image of the diagnostics. It doesn't quite work
yet, but the console will whine if it doesn't find the file.  Because of
the pager issues, the magtape will boot past the <code>MTBOOT></code> prompt
and BUGHLT.

Unzip the "red405a2.tap" tape file and copy it to the DE10 Nano as follows:

<pre>
  <b>
$ cd &lt;install_directory&gt;/Tape\ and\ Disk\ Images/RED\ PACK\ 405A2/
$ gunzip -k red405a2.tap.gz
$ scp red405a2.tap root@ks10:
  </b>
</pre>

Your process to copy the "red405a2.tap" file from the repository to the
DE10 Nano will probably be different than what is illustrated above. For
example, the secure copy command above assumes that the DE10-Nano's host
name is "ks10", a root user name, and a password.

<h2>2.8 Extracting the KS10 Diagnostics from Magtape</h2>

The DE10-Nano Console Program also expects to find various diagnostic
programs in the "diag" subdirectory of the directory where the console
executable is located.

On the DE10-Nano, you will need to create a 'diag' sub-directory of the
directory where the console application is located.  I used the <code>ssh</code>
command below to accomplish this.

Next, the "extract.sh" bash script unzips the tape file and uses the 't10backup'
tape utility (described above) to extract all of the diagnostic programs from
 the "ks_diag_gs.tap.gz" tape file. All of the diagnostic programs are put in the
"files" sub-directory on the host computer. If you didn't build the tape utilities
above, this will fail.

Lastly, I use the <code>scp</code> command below to copy all the diagnostics
from the 'files' directory on the host to the 'diag' directory on the DE10-Nano
target.

<pre>
  <b>
$ cd &lt;install_directory&gt;/Tape\ and\ Disk\ Images/KS10\ Diagnostics/
$ ssh root@ks10
  </b>
Last login: Sat Apr 16 16:44:36 2022
root@ks10:~# mkdir diag
root@ks10:~# exit
logout
Connection to ks10 closed.
  <b>
$ ./extract.sh
$ scp files/* root@ks10:diag
  </b>
beware.txt       100%  837    48.8KB/s   00:00
convrt.sav       100%   20KB 920.3KB/s   00:00
czdmgd.bin       100%   17KB 822.6KB/s   00:00
czm9ba.bin       100% 5061   306.7KB/s   00:00
czqmcf.bin       100%   17KB 878.2KB/s   00:00
decx11.bin       100%   39KB 786.4KB/s   00:00
decx11.cnf       100%   64     7.5KB/s   00:00
decx11.map       100%  724    37.2KB/s   00:00
diag.dn22        100%  225    19.2KB/s   00:00
dmpbot.bin       100%  461    38.5KB/s   00:00
dscda.sav        100%   32KB   1.5MB/s   00:00
dsdua.sav        100%   46KB   1.5MB/s   00:00
dsdza.sav        100%   32KB 604.6KB/s   00:00
dskaa.sav        100%   12KB 647.4KB/s   00:00
dskab.sav        100%   13KB 944.3KB/s   00:00
dskac.sav        100% 9284   593.8KB/s   00:00
dskad.sav        100%   10KB 478.6KB/s   00:00
dskae.sav        100% 7779   385.2KB/s   00:00
dskaf.sav        100%   10KB 552.6KB/s   00:00
dskag.sav        100% 4559   280.3KB/s   00:00
dskah.sav        100%   20KB   1.0MB/s   00:00
dskai.sav        100%   23KB 418.3KB/s   00:00
dskaj.sav        100%   16KB 649.4KB/s   00:00
dskak.sav        100%   30KB   1.3MB/s   00:00
dskal.sav        100%   32KB   1.3MB/s   00:00
dskam.sav        100%   20KB 385.1KB/s   00:00
dskba.sav        100%   61KB   1.6MB/s   00:00
dskca.sav        100%   16KB 829.5KB/s   00:00
dskcb.sav        100% 8069   408.5KB/s   00:00
dskcc.sav        100%   16KB 321.8KB/s   00:00
dskcd.sav        100%   30KB   1.5MB/s   00:00
dskce.sav        100%   24KB   1.2MB/s   00:00
dskcf.sav        100%   45KB 805.8KB/s   00:00
dskcg.sav        100%   30KB   1.5MB/s   00:00
dskda.sav        100%   68KB   1.5MB/s   00:00
dskea.sav        100%   25KB 986.9KB/s   00:00
dskeb.sav        100%   18KB   2.2MB/s   00:00
dskec.sav        100%   15KB 758.1KB/s   00:00
dskfa.sav        100% 8729   396.2KB/s   00:00
dskma.sav        100%   48KB   2.2MB/s   00:00
dslpa.sav        100%   74KB   1.6MB/s   00:00
dslta.sav        100% 4649   265.1KB/s   00:00
dsmma.sav        100%   21KB 412.0KB/s   00:00
dsmmb.sav        100% 3389   206.0KB/s   00:00
dsmmc.sav        100% 9839   477.7KB/s   00:00
dsmmd.sav        100% 6939   463.6KB/s   00:00
dsrha.sav        100%   28KB   1.3MB/s   00:00
dsrma.sav        100%  119KB   2.9MB/s   00:00
dsrmb.sav        100%  119KB   2.5MB/s   00:00
dsrpa.sav        100%  125KB   1.8MB/s   00:00
dstua.sav        100%  113KB   3.6MB/s   00:00
dstub.sav        100%   60KB   2.1MB/s   00:00
dsuba.sav        100%   31KB 525.9KB/s   00:00
dsxla.inp        100% 4332   288.5KB/s   00:00
dump0.dmp        100%   70KB   1.7MB/s   00:00
dzdmeb.bin       100%   17KB   1.1MB/s   00:00
dzdmfb.bin       100%   19KB 341.8KB/s   00:00
dzdmhb.bin       100%   12KB 596.8KB/s   00:00
gkaaa0.bic       100% 9561   808.2KB/s   00:00
gkabc0.bic       100%   10KB 916.3KB/s   00:00
ks10.mcl         100%  276KB   3.3MB/s   00:00
ks10.mcr         100% 1111KB   5.9MB/s   00:00
ks10.ram         100%   30KB   1.6MB/s   00:00
ks10.rsq         100% 5120   275.9KB/s   00:00
ks10.uld         100%  103KB   3.3MB/s   00:00
red-tape-3.txt   100%    0     0.0KB/s   00:00
smapt.hlp        100%  567    36.7KB/s   00:00
smapt.sav        100% 7305   373.0KB/s   00:00
smbc2.exe        100%   85KB   2.2MB/s   00:00
smbc2.sav        100%   78KB   2.3MB/s   00:00
smcpu.cmd        100%  402    20.6KB/s   00:00
smddt.hlp        100% 4521   140.8KB/s   00:00
smddt.sav        100%   17KB 766.3KB/s   00:00
smfile.exe       100%  105KB   2.9MB/s   00:00
smfile.hlp       100%  811    50.1KB/s   00:00
smfile.txt       100% 9441   494.5KB/s   00:00
smflt.cmd        100%  397    23.7KB/s   00:00
smmag.exe        100%   22KB   1.1MB/s   00:00
smmag.sav        100%   11KB 690.7KB/s   00:00
smmon.exe        100%   22KB   1.0MB/s   00:00
smmon.sav        100%   16KB 293.8KB/s   00:00
smtape.dir       100% 6981   364.7KB/s   00:00
smtape.mta       100% 1120    66.2KB/s   00:00
smtape.ram       100%   30KB   1.3MB/s   00:00
smtape.rdi       100% 2556   153.3KB/s   00:00
smtape.sav       100%   18KB 821.3KB/s   00:00
smusr.cmd        100%  354    23.2KB/s   00:00
subsm.sav        100%   14KB   1.0MB/s   00:00
subusr.sav       100%   11KB 671.3KB/s   00:00
zdldb0.bin       100%   12KB 256.0KB/s   00:00
zdpbbx.bin       100%   16KB 916.6KB/s   00:00
zdpcbx.bin       100%   14KB 741.1KB/s   00:00
zdpdbx.bin       100%   14KB 759.0KB/s   00:00
zdpea0.bin       100% 7650   471.2KB/s   00:00
zdpfb0.bin       100% 2550   138.2KB/s   00:00
</pre>

Summary: My DE10-Nano directory tree looks like:

<pre>
$ tree -a

.
├── .ks10
│   ├── dup11.cfg
│   ├── dz11.cfg
│   ├── lp20.cfg
│   ├── mt.cfg
│   └── rp.cfg
├── cmdline.cpp
├── cmdline.hpp
├── commands.cpp
├── commands.hpp
├── config.cpp
├── config.hpp
├── console
├── cursor.cpp
├── cursor.hpp
├── dasm.cpp
├── dasm.hpp
├── diag
│   ├── beware.txt
│   ├── convrt.sav
│   ├── czdmgd.bin
│   ├── czm9ba.bin
│   ├── czqmcf.bin
│   ├── decx11.bin
│   ├── decx11.cnf
│   ├── decx11.map
│   ├── diag.dn22
│   ├── dmpbot.bin
│   ├── dscda.sav
│   ├── dsdua.sav
│   ├── dsdza.sav
│   ├── dskaa.sav
│   ├── dskab.sav
│   ├── dskac.sav
│   ├── dskad.sav
│   ├── dskae.sav
│   ├── dskaf.sav
│   ├── dskag.sav
│   ├── dskah.sav
│   ├── dskai.sav
│   ├── dskaj.sav
│   ├── dskak.sav
│   ├── dskal.sav
│   ├── dskam.sav
│   ├── dskba.sav
│   ├── dskca.sav
│   ├── dskcb.sav
│   ├── dskcc.sav
│   ├── dskcd.sav
│   ├── dskce.sav
│   ├── dskcf.sav
│   ├── dskcg.sav
│   ├── dskda.sav
│   ├── dskea.sav
│   ├── dskeb.sav
│   ├── dskec.sav
│   ├── dskfa.sav
│   ├── dskma.sav
│   ├── dslpa.sav
│   ├── dslta.sav
│   ├── dsmma.sav
│   ├── dsmmb.sav
│   ├── dsmmc.sav
│   ├── dsmmd.sav
│   ├── dsrha.sav
│   ├── dsrma.sav
│   ├── dsrmb.sav
│   ├── dsrpa.sav
│   ├── dstua.sav
│   ├── dstub.sav
│   ├── dsuba.sav
│   ├── dsxla.inp
│   ├── dump0.dmp
│   ├── dzdmcb.bin
│   ├── dzdmeb.bin
│   ├── dzdmfb.bin
│   ├── dzdmhb.bin
│   ├── gkaaa0.bic
│   ├── gkabc0.bic
│   ├── ks10.mcl
│   ├── ks10.mcr
│   ├── ks10.ram
│   ├── ks10.rsq
│   ├── ks10.uld
│   ├── red-tape-3.txt
│   ├── smapt.hlp
│   ├── smapt.sav
│   ├── smbc2.exe
│   ├── smbc2.sav
│   ├── smcpu.cmd
│   ├── smddt.hlp
│   ├── smddt.sav
│   ├── smfile.exe
│   ├── smfile.hlp
│   ├── smfile.txt
│   ├── smflt.cmd
│   ├── smmag.exe
│   ├── smmag.sav
│   ├── smmon.exe
│   ├── smmon.sav
│   ├── smtape.dir
│   ├── smtape.mta
│   ├── smtape.ram
│   ├── smtape.rdi
│   ├── smtape.sav
│   ├── smusr.cmd
│   ├── subsm.sav
│   ├── subusr.sav
│   ├── zdldb0.bin
│   ├── zdpbbx.bin
│   ├── zdpcbx.bin
│   ├── zdpdbx.bin
│   ├── zdpea0.bin
│   └── zdpfb0.bin
├── dup11.cpp
├── dup11.hpp
├── dz11.cpp
├── dz11.hpp
├── hist.cpp
├── hist.hpp
├── ks10.cpp
├── ks10.hpp
├── lp20.cpp
├── lp20.hpp
├── main.cpp
├── makefile
├── mt.cpp
├── mt.hpp
├── pty.cpp
├── red405a2.tap
├── rh11.cpp
├── rh11.hpp
├── rp.cpp
├── rp.hpp
├── tape.cpp
├── tape.hpp
├── uba.hpp
└── vt100.hpp
</pre>

<h2>2.9 Initializing the RP06 Disk Drives</h2>

The KS10 FPGA currently supports an array of eight RP06 disk drives that uses a
single SD Card as storage media for all eight disk drives. As such, the SD Card
that is used by the RP06 Disk Array must be partitioned for the eight disk
drives and each partition must be formatted with a PDP-10 filesystem.

In order to keep things simple, the Massbus Disk Controller uses the same
'bits-on-disk' format as SIMH. This allows SIMH to be used to create disk
images. Unlike SIMH, the PDP-10 filesystem is NOT a file inside a
FAT32/NTFS/HPFS or some other recognizable filesystem; the PDP-10 filesystem
is just raw data that is binary transferred to the SD Card.

Your host computer will see the PDP-10 formatted SD Card as an unformatted
SD Card and may even offer to format it for you. Don't do that.

Because there are many generations of somewhat compatible SD Cards, each
with somewhat different characteristics, the Massbus Disk Controller firmware
only supports 8 GB to 32 GB SDHC cards.  In general, SDSC-type cards are too
small to support the disk array and 64 GB (and larger) SDXC-type cards have
a different electrical interface.

Although the system seems work with many difference different brands of SD
Cards, I generally do all my testing with SanDisk brand cards.

<h3>2.9.1 Background</h3>

By default, the Massbus Disk Controller is configured to support eight RP06
Massbus disk drives. The RP06 Massbus Disk Drive is the largest disk that
is generally supported by all available versions of DEC TOPS-10 and TOPS-20.

Although the Massbus Disk Controller could in theory be configured for other DEC
disk drives, I've only tested it using the RP06 configuration.

The description of the Massbus Disk Controller is available from
<a href="https://github.com/KS10FPGA/KS10FPGA/wiki/RPxx-Disk-Simulator">
https://github.com/KS10FPGA/KS10FPGA/wiki/RPxx-Disk-Simulator</a>.

<h3>2.9.2 Disk Partitioning</h3>

At this point it is necessary to explain the SDHC Card partitioning - which is
very simple. The SD Card stores data in sectors that are addressed using a
Linear Sector Address. Each RP06 disk drive is allocated a 1 GB address space
and storage on the SDHC Card. The first RP06 disk, UNIT 0, occupies the first
1 GB of storage. The second RP06 disk, UNIT 1, occupies the second 1 GB of
storage, etc. The fixed-sized 1 GB partitions makes the disk addressing
simple and allows this partitioning scheme to work with the largest Massbus
disk drives like the RP07.

In this case, efficiency is complicated and storage is cheap.

<h3>2.9.3 Disk Formatting</h3>

The github repository has 3 compressed (.gz) RP06 disk images that reside in the
<code>fpga/testbench</code> directory.  When unzipped, these images are used by
the SD Card Simulator when simulating the KS10 FPGA and are also used as the
source for the disk images on the target SD Card.  These compressed disk images
are: <code>dskb.rp06.gz</code>, <code>dskc.rp06.gz</code>, and
<code>red405a2.rp06.gz</code>.

I think I got the TOPS-10 V7.4 DSKB image and the DSKC image from:
<a href="http://www.steubentech.com/~talon/pdp10/">http://www.steubentech.com/~talon/pdp10/</a>

The TOPS-20 RED405A2 image is a RED Pack image that I created as using the
procedure described in the WIKI section entitled
"<a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Creating-the-REDPACK">Creating the REDPACK</a>".

Until the pager issues are resolved, I just use the REDPACK image.

The formatting procedure simply copies these disk images to the correct
locations on the SD Card.

<h3>2.9.4 Cygwin Programming Procedure</h2>

To program the RP06 Disk Array, you will need an SD Card Reader/Writer for your
host computer. I use a very inexpensive
<a href="https://www.sabrent.com/product/CR-BMC3/4-slot-usb-3-0-super-speed-memory-card-reader/#description">
Sabrent CR-BMC3</a> Reader/Writer - but surely every Reader/Writer will work.

Please read the following section very carefully.

Selecting the correct device for the SD Card is a little tricky under Cygwin.

<h4>2.9.4.1 Step 1: Select the disk device</h4>

Open a cygwin shell with administrator privledges.

<b>The escalated privledges should be a warning that 'really bad things will
happen' if you are careless following this procedure.</b>

First, we need to determine the device to which the PDP-10 data will be written.

<b>If you select the wrong device, this procedure will corrupt the destination
disk drive and perhaps make your host computer unusable. You will certainly lose
all of the data on that device. Be very careful.</b>

To lessen the probability of doing something stupid that I will regret, I've
created some rules in the <code>Makefile</code> that formalizes and semi-automates
this process.

Lastly, be aware that disk devices are not static. They move around especially
if you plug the SD Card Reader into a different USB Port. Use this procedure
every time you program the SD Card.

To start, navigate to the <code>fpga/testbench</code> directory as follows:

<pre>
$ cd &lt;directory&gt;/fpga/testbench
</pre>

Install the SD Card in a USB-based SD Card reader and type the <code>make check</code> command.
My host computer responds as follows.  Yours will be different.

<pre>
<b>$ make check</b>
cat /proc/partitions
major minor  #blocks  name   win-mounts

    8     0 1953514584 sda
    8     1    460800 sda1
    8     2    204800 sda2
    8     3 1952248745 sda3   C:\
    8     4    599040 sda4
    8    16 1953514584 sdb
    8    17 1953511424 sdb1   F:\
    8    32  30870528 sdc
    8    33  30870480 sdc1   S:\
    8    48         0 sdd
    8    64         0 sde
    8    80  15558144 sdf
    8    81  15558144 sdf1   M:\
    8    96         0 sdg
    8   112         0 sdh
    8   128     10240 sdi
    8   129      9216 sdi1   E:\

Device is currently /dev/sde
</pre>

Because an 16 GB SD Card was inserted into the reader, it is <em>plausible</em>
that <code>/dev/sdf</code> is the device of interest by examining the size of
the storage associated with the device.

The last line also indicates that the <code>Makefile</code> is configured to
program the <code>/dev/sde</code>disk device - which is probably the wrong
device.

I don't know about you - but I'm not willing to destroy one of my computer's
filesystems by accidently writing a PDP-10 filesystem over the top of it.

We need to change the makefile to use the correct device and we need to verify
the assumption that <code>/dev/sdf</code> is the correct device to use.

Edit the makefile and change the line:

<pre>
DEV   := sde
</pre>

to

<pre>
DEV   := sdf
</pre>

Editing the makefile will configure the makefile such that the device to be
programmed is now <code>/dev/sdf</code>.

Next, unplug the SD Card from the reader and re-issue the same command:

<pre>
<b>$ make check</b>
cat /proc/partitions
major minor  #blocks  name   win-mounts

    8     0 1953514584 sda
    8     1    460800 sda1
    8     2    204800 sda2
    8     3 1952248745 sda3   C:\
    8     4    599040 sda4
    8    16 1953514584 sdb
    8    17 1953511424 sdb1   F:\
    8    32  30870528 sdc
    8    33  30870480 sdc1   S:\
    8    48         0 sdd
    8    64         0 sde
    8    80         0 sdf
    8    96         0 sdg
    8   112         0 sdh
    8   128     10240 sdi
    8   129      9216 sdi1   E:\

Device is currently /dev/sdf
</pre>

Note that size of <code>/dev/sdf</code> is now zero. That makes me more
confident that <code>/dev/sdf</code> is the correct device to write the
PDP-10 filesystem image to.

Verify that the last line of the output of this command,
<code>Device is currently /dev/sdf</code> in this example, is correct for your
installation.

Remove and replace your SD Card as often as necessary to convince yourself
beyond doubt that you've identified the proper disk device.

<h4>2.9.4.2 Step 2: Programming the selected disk device</h4>

If you are not completely certain that you've selected the correct disk device -
<b>Stop Now!</b>

Reinstall the SD Card into the reader.

For now, the <code>Makefile</code> rule will only program UNIT0, UNIT1, and UNIT2.
UNIT3 through UNIT7 are not programmed.

Type the following command. Read all the warnings. If you are OK with proceeding,
type <b>YES</b> at the prompt.

This procedure takes about 35 minutes on my very fast host computer mostly
because the SD Card is very slow.

<pre>
<b>$ make rp06_disk</b>

The disk /dev/sdf is partitioned as follows:
    8    80  15558144 sdf
    8    81  15558144 sdf1   M:\

This script will destroy all of the data on /dev/sdf
This script will destroy all of the data on /dev/sdf
This script will destroy all of the data on /dev/sdf

You've been warned.  If you don't know what you're doing.   Stop now!

Are you sure you want to do that? [YES/NO] <b>YES</b>
This will take a while.  Please be patient.

Programming UNIT0:
314793472 bytes (315 MB, 300 MiB) copied, 767 s, 410 kB/s
615600+0 records in
615600+0 records out
315187200 bytes (315 MB, 301 MiB) copied, 767.872 s, 410 kB/s

Programming UNIT1:
314801152 bytes (315 MB, 300 MiB) copied, 774 s, 407 kB/s
615600+0 records in
615600+0 records out
315187200 bytes (315 MB, 301 MiB) copied, 774.876 s, 407 kB/s

Programming UNIT2:
218776576 bytes (219 MB, 209 MiB) copied, 541 s, 404 kB/s
427624+0 records in
427624+0 records out
218943488 bytes (219 MB, 209 MiB) copied, 541.389 s, 404 kB/s
</pre>

<p>Install this SD Card into the KS10 IO Board's SD Card slot.</p>

<h3>2.9.5 WSL Programming Procedure</h3>

<p>I haven't figure out how to access an unformatted SD Card.
  It doesn't show up as a device in the <code>/dev</code> directory.
</p>

<h3>2.9.6 Linux Programming Procedure</h3>

<p>This will be very similar to Cygwin.</p>

<!--
Copyright 2023 Rob Doyle
SPDX-License-Identifier: GPL-2.0
-->

<h1>3 Console Processor</h1>

<p>Unlike modern computers, the KS10 processor can’t actually bootstrap
  itself from reset without support from the console processor.
  Early PDP10 computers required the operator to key in the bootstrap
  program from the front panel interface using switches and lights.
  The DEC KS10 simplified the boot processes when it employed an
  Intel 8080 microprocessor and a board full of support circuitry to
  perform this function.
</p>

<p>The KS10 Console provides boot and debug functionality to the
  KS10 Processor.
  Because of the extensive changes that are required for the KS10 FPGA
  implementation, the KS10 FPGA Console is significantly different
  than the original DEC KS10 Console and uses a more modern implementation.
</p>

<p>Physically, the Console Processor is a
  <a href="https://www.intel.com/content/dam/www/programmable/us/en/pdfs/literature/hb/cyclone-v/cv_54001.pdf">
    Arm Cortex-A9 Hard Processor System (HPS)
  </a>.
  The HPS runs
  <a href="https://en.wikipedia.org/wiki/%C3%85ngstr%C3%B6m_distribution">
    Ångström Linux
  </a>
  and the HPS provides the following peripherals (not part of the FPGA):
  <ul>
    <li>10/100/1000 Ethernet Media Access Controller (EMAC)</li>
    <li>USB 2.0 On-The-GO (OTG) controller (USB)</li>
    <li>Secure Digital/Multimedia Card (SD/MMC/SDIO)</li>
    <li>Universal Asynchronous Receiver/Transmitter (UART)</li>
    <li>Lightweight HPS-to-FPGA bridge that supports an
      <a href="https://en.wikipedia.org/wiki/Advanced_eXtensible_Interface">
        AXI4-Lite memory-mapped interface
      </a>
      to the KS10 Console interface register set.
    </li>
  </ul>
</p>

<p>The KS10 Console Interface Registers are memory mapped on the FPGA
  side of the
  <a href="https://en.wikipedia.org/wiki/Advanced_eXtensible_Interface">
    AXI4-Lite
  </a>
  HPS-to-FPGA bridge and all interactions between the KS10 Processor
  and the Console Processor are transacted across that bus interface.
</p>

<p>The Console Interface Registers provide a means for the Console
  Processor to control the KS10 and to collect KS10 status.
  The Console Interface Registers also provide a means for the Console
  Processor to have full access to the KS10 Backplane Bus which allows
  the Console Processor to read and write to KS10 memory or read
  and write to any of the Unibus Input/Output (IO) devices.
</p>

<p>This interface allows the Console Processor to load bootstrap
  executables or diagnostic executables directly into the KS10 memory.
</p>

<h2>3.1 Status</h2>

The console hardware is fully implemented, robust, and stable.  The console software is still basic but is stable and useful.

The diagnostic status of the KS10 Console is summarized below:

<pre>
                           DIAGNOSTIC                            Result
---------------------------------------------------------------- ------
DSLTA   DECSYSTEM 2020 TELETYPE TEST . . . . . . . . . . . . . . <span style="color: #00b050">Pass</span>
</pre>
<h1>4 Console Hardware</h1>

<p>The KS10 Hardware is a system comprised of an off-the-shelf Terasic
  DE10-Nano Development Kit attached to a custom KS10 Daughter Board.
</p>

<h2>4.1 Target Hardware</h2>

<h3>4.1.1 DE10-NANO Development Kit</h3>

<p>The
  <a href="https://www.terasic.com.tw/cgi-bin/page/archive.pl?Language=English&No=1046">
    DE10-Nano Development Kit
  </a>
  provides the bulk of the functionality for the KS10 system.
  The DE10-Nano provides:
  <ol>
    <li>HPS (Hard Processor System)</li>
    <ol type="a">
      <li>800MHz Dual-core ARM Cortex-A9 processor (Linux CPU).</li>
      <li>1GB DDR3 32-bit SDRAM (Linux memory).</li>
      <li>1 Gigabit Ethernet PHY with RJ45 connector (Linux device).</li>
      <li>USB OTG Port, USB Micro-AB connector (Linux device).</li>
      <li>Micro SD card socket (Linux filesystem).</li>
      <li>UART to USB, USB Mini-B connector (Linux console).</li>
    </ol>
    <li>FPGA Device</li>
    <ol type="a">
      <li>50 MHz clock sources for the HPS and FPGA.</li>
      <li>Intel Cyclone® V SE 5CSEBA6U23 device (110K LEs).</li>
      <li>Serial Flash Memory for FPGA and Software Storage.</li>
      <li>USB-Blaster II for onboard JTAG programming.</li>
      <li>HDMI video output compatible with DVI 1.0 and HDCP v1.4 (Linux device
          implemented in FPGA).
      </li>
      <li>Two 40-pin expansion headers (used by KS10 FPGA daughter board).</li>
      <li>One Arduino expansion header (used by KS10 FPGA daughter board).</li>
      <li>Status LEDs, switches, buttons, ADCs, Accelerometer, and other toys
        (not used).
      </li>
    </ol>
  </ol>
</p>

<h3>4.1.2 Intel Cyclone 5 System on a Chip</h3>

<p>The Intel Quartus tooling uses a program called Plaform Designer
  (aka Qsys) to configure the Intel Cyclone 5 System on Chip (SoC).
</p>

<p>A block diagram of the KS10 design as implemented on the Intel Cyclone 5
  System on Chip (SoC) is illustrated below:
</p>

<figure align="center">
  <img src="images/soc.png">
  <figcaption><b>Figure 5 - KS10 FPGA design on Intel Cyclone 5 System on Chip (SoC)</b></figcaption>
</figure>

<p>The DE10-Nano was chosen for this application mostly because it has
  two 40-pin expansion headers plus Arduino-compatible expansion headers.
  This provides enough FPGA IO to add external memory to the FPGA.
</p>

<p>Whereas the DEC KS10 Console Processor was implemented in an
  Intel 8080 microprocessor, this device implements the KS10 Console
  Processing as a Linux application.
</p>

<h3>4.1.3 KS10 FPGA Daughter Board</h3>


<p>While the DE10-Nano provides a lot of useful IO for the Console
  Processor, it does not provide the functionality that is unique to
  the KS10.
</p>

<p>The KS10 FPGA Daughter Board contains KS10 memory and IO interfaces
  that are not present on the DE10-Nano board. These include:
  <ol>
    <li>
      1 MW of KS10 Memory using a very high speed
      <a href="https://www.cypress.com/file/157951/download">
        Cypress Semiconductor CY7C1463KV33 2M x 18-bit Pipelined
        Synchronous Static RAM
      </a>.
      The KS10 FPGA performs all memory accesses using a two 18-bit
      word burst.
      The two word burst saves a lot of pins and does not affect
      performance because of the speed.
    </li>
    <li>SDHC (Secure Digital) card slot (used by the RP06 Disks).</li>
    <li>8x RS-232 to 2x USB (used by the DZ11 and LP20). The RS-232
      to USB connectivity is provided by two
      <a href="https://www.ftdichip.com/Support/Documents/DataSheets/Modules/DS_FT4232H_Mini_Module.pdf">
        FTDI FT4232 Mini Modules</a> - each providing 4x RS-232 devices.
    </li>
    <li>Connector for external KS10 front panel switches and status
      LEDs.
    </li>
    <li>Connector for 8x external RP06 disk drives.</li>
  </ol>
</p>

<p>Some photographs of the KS10 FPGA Daughter Board are presented below:</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/KS10_bd_side.jpg">
  <!-- <img src="images/KS10_bd_side.jpg"> -->
  <figcaption><b>Figure 6 - KS10 FPGA Hardware (Side View)</b></figcaption>
</figure>


<figure align="center">
  <!-- <img src="images/KS10_bd_front.jpg"> -->
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/KS10_bd_front.jpg">
  <figcaption><b>Figure 7 - KS10 FPGA Hardware (Front View)</b></figcaption>
</figure>

<p>Additionally, I've chosen to add a
  <a href="https://github.com/MiSTer-devel/Main_MiSTer/wiki/USB-Hub-daughter-board">
    MiSTer USB HUB Daughter Board
  </a>
  to the board stack underneath the DE10-Nano board (not shown).
  The KS10 has 5 USB connections and the USB Hub simplifies wiring greatly.
</p>

<h3>4.1.4 USB Hub</h3>

<p>I used a
  <a href="https://github.com/MiSTer-devel/Main_MiSTer/wiki/USB-Hub-daughter-board">
    MiSTer USB Hub
  </a>
  for all the USB connections. There are a lot of USB connections.
</p>

<h2>4.2 Schematic and PWB Layout Design Information</h2>

<p>The Schematic and PWB Layout was generated using the
  <a href="https://www.expresspcb.com/">
    ExpressPCB Classic
  </a>
  tool set.
</p>

<p>A document that provides schematics, PWB layout information,
  Bill of Material, and Assembly Information is available from:
  <a href="https://github.com/KS10FPGA/KS10FPGA/wiki/DE10-Nano-IO_RD04.pdf">
    https://github.com/KS10FPGA/KS10FPGA/wiki/DE10-Nano-IO_RD04.pdf
  </a>
</p>

<p>A zip file containing ExpressPCB Schematic and PWB Layout files
  is also available from:
  <a href="https://github.com/KS10FPGA/KS10FPGA/wiki/DE10-Nano-IO_RD04-order.zip">
    https://github.com/KS10FPGA/KS10FPGA/wiki/DE10-Nano-IO_RD04-order.zip
  </a>
</p>

<p>I have an <b>untested</b> version of the Schematic and PWB layout
  that was captured in KICAD.
  If you are interested in that, please contact me.
</p>

<h2>4.3 My Target Configuration</h2>

<p>My KS10 development target configuration may be a little unique
  but is illustrated below for your amusement.
</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/hardware.png"><br>
  <figcaption><b>Figure 8 - KS10 FPGA Hardware Configuration</b></figcaption>
</figure>

<h3>4.3.1 WiFi</h3>

<p>It is nice to give the DE10-Nano a connection to the internet.
  The DE10-Nano does not have a built-in real-time clock and the DE10-Nano
  is just plain stupid when it does not have access to a Network Time
  Server.
  Simple things like <i>'make'</i> don't work because the file modification
  times are random.
  It is also nice to grab KS10 software directly from
  <a href="https://github.com/KS10FPGA/KS10FPGA/tree/master/code">
    GitHub
  </a>
  on occasions.
</p>

<p>There <i>are</i> a few
  <a href="https://www.terasic.com.tw/cgi-bin/page/archive.pl?Language=English&No=1027">
    supported USB/WiFi devices
  </a>
  that can be connected to the DE10-Nano's
  <a href="https://en.wikipedia.org/wiki/USB_On-The-Go">USB-OTG
  </a>
  port. I bought one, I couldn't find a lot of documentation on how to
  configure the DE10-Nano to use it, and I couldn't make it work.
  Even if it did work, you give up the Ethernet over USB
  <a href="https://en.wikipedia.org/wiki/RNDIS">
    Remote Network Driver Interface Specification (RNDIS)
  </a>
  connection between the Host PC and and the KS10.
  In the end, I decided it was not the preferred solution.
<p>

<p>For a WIFI connection, I selected an
  <a href="https://www.iogear.com/product/GWU637/">
    IOGEAR Universal Wi-Fi N Transmitter - Ethernet
    to Wi-Fi N 300Mbps (MPN GWU637)
  </a>
  Ethernet to WiFi adapter.
  I selected this device because it had decent reviews but mostly because
  Amazon Prime could deliver it on the same day that I ordered it.
  The low-level technical documentation is a little thin (users are
  dummies), but the little device is smart enough to forward DHCP from
  the WiFi to the Ethernet and forward the DE10-Nano MAC address from the
  Ethernet to the WiFi.
</p>

<p>I had one little problem that took some time to sort. The device
  is configured via a on-board http server.
  The configuration process would malfunction when selecting the WiFi
  SSID and password.
  Apparently the firmware as delivered does not work with Chrome or
  Mozilla. It does work with Internet Explorer (who uses that anymore?).
  There is a
  <a href="https://www.iogear.com/support/dm/driver/GWU637">
    firmware update
  </a>
  that fixes the browser compatibility issues.
</p>

<h2>4.4 Other Issues that needed to be solved.</h2>

<p>By default, the DE10 Nano Ethernet interface is configured
  for DHCP. That is the correct setting.
  My Ethernet is configured as follows:
  <pre>
$ <b>cat /var/lib/connman/ethernet_000000000000_cable/settings</b>
[ethernet_000000000000_cable]
Name=Wired
AutoConnect=true
Modified=2022-02-26T07:46:13.860356Z
IPv4.method=dhcp
IPv6.method=auto
IPv6.privacy=disabled
IPv4.DHCP.LastAddress=192.168.0.108
$
  </pre>
</p>

<p>I wanted my router to assign the same IP address (192.168.0.13)
  to the DE10-Nano always.
  My router provides an Address Reservation feature. When the router sees
  a DHCP request, it examines the MAC address, and if that MAC address is
  in the Address Reservation table, it assigns the device the IP address
  from the Address Reservation table.
  Address reservation allows devices to have a consistent IP addresses
  without having to configure the devices to do static IP.
</p>

<p>However, by default, U-Boot assigns random MAC addresses to the
  Ethernet MAC. This defeats the Address Reservation function of the
  router. For this to work, U-Boot must be reconfigured to provide the
  same MAC address always. You can program the Ethernet MAC address in
  U-Boot as follows:
</p>

<p>When you see the "Hit any key to stop autoboot:" message at bootup,
  hit the 'any' key.
  You should see the U-Boot prompt. Type the following commands.
  <pre>
    => setenv ethaddr 00:11:22:33:44:55 (for example)
    => saveenv
    => boot
  </pre>
</p>

<p>You can pick your favorite MAC address for your DE10-Nano.</p>

<h2>4.5 Hardware Status</h2>

<p>The KS10 Daughter Board is fully debugged: the 1MW x 36 Synchronous
  Static RAM works, the Secure Digital (SDHC) card slot works,
  and the two FTDI FT4232 Mini Modules work.
</p>
<h1>5 BUS: KS10 Backplane Bus Cycles</h1>

<p>The original DEC KS10 used a tri-state bus for the KS10 backplane.
  The KS10 FPGA uses a variant of this bus which is suitable for an
  FPGA implementation.
  It turns out that the operation this bus is wired into the KS10
  microcode and significant design changes to this bus would require
  changes to the KS10 microcode.
</p>

<p>The DEC KS10 backplane bus was implemented using a multiplexed
  address and data protocol.
  The address and control information was asserted onto the first of the
  bus cycles and the data was asserted onto the bus on a later bus cycle.
  This has been replaced by design with an independent address bus and
  data bus.
  This design change increases memory bandwidth with a slight increase
  in the amount of routing resources that the FPGA requires.
</p>

<p>Because most FPGAs don’t support tri-state buses, the backplane is
  more of a logical notion.
  In actual implementation,the backplane is more of a big multiplexer
  than a bus structure.
</p>

<p>The KS10 FGPA backplane supports multiple initiators and multiple
  targets.
  The bus is arbitrated on a cycle-by-cycle basis.
  This simplifies the bus implementation.
</p>

<p>BUS: The Bus Arbiter Operations are summarized below:</p>

<table border="1">
  <tr><th colspan=20><b>Table 1 - BUS: KS10 Bus Arbiter Operations</b></th></tr>
  <thead>
    <col width="200">
    <col width="200">
    <col width="200">
    <col width="200">
    <tr>
      <th>Device</th>
      <th>Initiator</th>
      <th>Target</th>
      <th>Priority</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>CPU</td>
      <td>Yes</td>
      <td>No</td>
      <td>Lowest</td>
    </tr>
    <tr align="center">
      <td>Console</td>
      <td>Yes</td>
      <td>Yes</td>
      <td>Middle</td>
    </tr>
    <tr align="center">
      <td>Memory Controller</td>
      <td>No</td>
      <td>Memory Only</td>
      <td>N/A</td>
    </tr>
    <tr align="center">
      <td>IO Bridge #1</td>
      <td>Yes</td>
      <td>Yes</td>
      <td>Highest</td>
    </tr>
    <tr align="center">
      <td>IO Bridge #3</td>
      <td>Yes</td>
      <td>Yes</td>
      <td>Highest</td>
    </tr>
    <tr align="center">
      <td>IO Bridge #4</td>
      <td>Yes</td>
      <td>Yes</td>
      <td>Highest</td>
    </tr>
  </tbody>
</table>

<p>A block diagram of the KS10 FPGA illustrating the KS10 Backplane Bus
  with peripherals installed is shown below:
<p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/KS10blk.png">
  <figcaption><b>Figure 9 - BUS: KS10 FPGA Block Diagram</b></figcaption>
</figure>

<h2>5.1 BUS: KS10 Address Bus</h2>

<p>The KS10 FPGA address bus contains control flags in the upper bits
  and address in the lower bits.
  Although the control flags aren’t technically part of the address,
  they are often decoded with the address and this paradigm nicely
  simplifies the bus design.
</p>

<p>The DEC KS10 uses a slightly different format for the bus control
  signals than the DEC KS10.
  The KS10 FPGA uses the standard VMA layout for the bus control
  signals and relies on the Verilog optimizer to remove the unused signals.
</p>

<p>The address and control ‘flags’ are defined as follows:</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/addrbus.png">
  <figcaption><b>Figure 10 - BUS: KS10 Address Bus Definition</b></figcaption>
</figure>

<table border="1">
  <tr><th colspan=20><b>Table 2 - BUS: KS10 Address Flag Definitions</b></th></tr>
  <thead>
    <col width="100">
    <col width="150">
    <col width="150">
    <col width="400">
    <tr>
      <th>Bit</th>
      <th>Mnemonic</th>
      <th colspan="2">Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>0</td>
      <td>USER</td>
      <td colspan="2" align="left">
        <p>User Mode</p>
        <p>This signal probably isn’t useful for anything outside
          of the CPU.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>1</td>
      <td>EXEC</td>
      <td colspan="2" align="left">
        <p>Exec Mode</p>
        <p>Not used. Always zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>2</td>
      <td>FETCH</td>
      <td colspan="2" align="left">
        <p>Instruction Fetch</p>
        <p>When FETCH is asserted, the CPU is fetching an instruction
          for potential execution. Note: Some instructions are
          pre-fetched and not executed.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>3</td>
      <td>READ</td>
      <td colspan="2" align="left">
        <p>Read Cycle</p>
        <p>When READ is asserted, this indicates that a read cycle
          is in progress.
        <p>This may be either a memory read or an IO read.</p>
        <p>See the IO bit below.</p>
      </td>
    </tr>
    <tr align="center">
      <td>4</td>
      <td>WRTEST</td>
      <td colspan="2" align="left">
        <p>Write Test</p>
        <p>When WRTEST is asserted, this will create a page fault
          on a virtual memory page that is not writeable.
        </p>
        <p>This signal will never be asserted independently of WRITE.</p>
        <p>This signal probably isn’t useful for anything outside
          of the CPU.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>5</td>
      <td>WRITE</td>
      <td colspan="2" align="left">
        <p>Write Cycle</p>
        <p>When asserted, this indicates that a write cycle is in progress.
        <p>This may be either a memory write or an IO write.</p>
        <p>See the IO bit below.</p>
      </td>
    </tr>
    <tr align="center">
      <td>6</td>
      <td>EXTENDED</td>
      <td colspan="2" align="left">
        <p>Extended Address Cycle</p>
        <p>This signal probably isn’t useful for anything outside of
          the CPU.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>7</td>
      <td>CACHEINH</td>
      <td colspan="2" align="left">
        <p>Cache Inhibit</p>
        <p>This signal probably isn’t useful for anything outside of
          the CPU or Cache Controller.
      </p>
      </td>
    </tr>
    <tr align="center">
      <td>8</td>
      <td>PHYSICAL</td>
      <td colspan="2" align="left">
        <p>Physical Address</p>
        <p>PHYSICAL distinguishes between physical and virtual addresses.</p>
        <p>IO addresses are always PHYSICAL.</p>
      </td>
    </tr>
    <tr align="center">
      <td>9</td>
      <td>PREVIOUS</td>
      <td colspan="2" align="left">
        <p>VMA Previous Context</p>
        <p>This signal probably isn’t useful for anything outside
          of the CPU.
      </p>
      </td>
    </tr>
    <tr align="center">
      <td>10</td>
      <td>IO</td>
      <td colspan="2" align="left">
        <p>IO Cycle</p>
        <p>When IO is asserted, this indicates an IO Cycle;
          otherwise it is a Memory Cycle.
        </p>
        <p>IO Cycles can be wither WORD operations or BYTE operations.</p>
        <p>See the IOBYTE below.</p>
      </td>
    </tr>
    <tr align="center">
      <td rowspan="8">11</td>
      <td rowspan="8">WRU</td>
      <td colspan="2" align="left">
        <p>Who Are You</p>
        <p>When an interrupt is detected by the CPU, the CPU asserts the
          WRU bit and asserts the current interrupt priority onto the
          Address Bus bits 15-17.
          When this occurs, the UBA that is asserting the interrupt request
          should respond with its identifier listed below on the Data Bus:
        </p>
      </td>
    </tr>
    <tr align="center">
      <td><b>UBA</b></td>
      <td><b>IDENTIFIER</b></td>
    </tr>
    <tr align="center">
      <td>UBA0</td>
      <td align="left">36'o000000_400000</td>
    </tr>
    <tr align="center">
      <td>UBA1</td>
      <td align="left">36'o000000_200000</td>
    </tr>
    <tr align="center">
      <td>UBA2</td>
      <td align="left">36'o000000_100000</td>
    </tr>
    <tr align="center">
      <td>UBA3</td>
      <td align="left">36'o000000_040000</td>
    </tr>
    <tr align="center">
      <td>UBA4</td>
      <td align="left">36'o000000_020000</td>
    </tr>
    <tr align="center">
      <td colspan="2" align="left">
        <p>If no device responds to this request, the microcode assumes
          that the CPU's APR has requested the interrupt.</p>
        <p>Although the KS10 only supports 3 or 4 UBA devices (depending
          on how you count), there is nothing in the microcode to
          limit the IDENTIFIER responses.
          Therefore if you respond with a IDENTIFIER of 36'o000000_000001,
          presumably the CPU will attempt to get a interrupt vector
          from UBA15.</p>
        <b>Note: The WRU Bus Cycle Interrupt Identifier shown on
          Figure 5-15 (top) of the KS10-Based DECSYSTEM-2020
          Technical Manual (EK-OKS10-TM-002) is incorrect.
        </b>
      </td>
    </tr>
    <tr align="center">
      <td>12</td>
      <td>VECTOR</td>
      <td colspan="2" align="left">
        <p>Read Interrupt Vector from UBA</p>
        <p>When the CPU is ready to handle and interrupt, the CPU
          asserts VECTOR and asserts the a UBA device number onto
          Address Bus bits 14-17.
          The addressed UBA should respond with the 36-bit interrupt
          vector associated with the device that requested the interrupt
          on the Data Bus.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>13</td>
      <td>IOBYTE</td>
      <td colspan="2" align="left">
        <p>IO BYTE</p>
        <p>When IOBYTE is asserted, this indicates that a byte
          (8-bit object) is being addressed.</p>
        <p>The LSB of the address is used to determine if the
          high byte or low byte is to be accessed.
        </p>
      </td>
    </tr>
</table>

<h2>5.2 BUS: KS10 Data Bus</h2>

<p>The KS10 FPGA data bus always provides 36-bit data between the
  source and destination.
</p>

<h3>5.2.1 BUS: KS10 Bus Cycles</h2>

<p>The various types of bus cycles are described in detail below.</p>

<h3>5.2.2 BUS: KS10 Memory Read and Write Cycles</h3>

<p>Memory read cycles are always 36-bit bus cycles with a 20-bit address.</p>

<h4>5.2.2.1 BUS: KS10 Memory Read Cycle</h4>

<p>Memory Read Cycles always assert READ (bit 3), negate WRITE (bit 5),
  and negate IO (bit 10).
</p>

<p>If PHYSICAL (bit 8) is asserted, this address refers to a physical
  address (one of the ACs, for example) instead of a virtual (memory)
  address.
</p>

<p>If FETCH (bit 2) is asserted, this is an instruction fetch.</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/mem_read_cycle.png">
  <figcaption><b>Figure 11 - BUS: KS10 Memory Read Cycle</b></figcaption>
</figure>

<h4>5.2.2.2 BUS: KS10 Memory Write Cycle</h4>

<p>Memory Write Cycles always assert WRITE (bit 5), negate READ (bit 3),
  and negate IO (bit 10).
</p>

<p>If PHYSICAL (bit 8) is asserted, this address refers to a physical
  address (one of the ACs, for example) instead of a virtual address
  (memory).</p>

<p>If WRTEST (bit 4) is also asserted, the PAGER will also test the
  address for a non-writable page access violation.
</p>

<figure align="center">
<img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/mem_write_cycle.png">
  <figcaption><b>Figure 12 - BUS: KS10 Memory Write Cycle</b></figcaption>
</figure>

<h3>5.2.3 BUS: KS10 IO Read and Write Cycle</h3>

<p>The KS10 FPGA IO Bus is implemented quite a bit different than the
  DEC KS10 Unibus.
  Whereas the DEC Unibus was limited to 16-bit registers and in some
  cases 18-bit NPR data (the RH11 is 18-bit), the IO Bus in the KS10
  FPGA is more like an extension of the KS10 Backplane bus where the 36-bit
  address and a 36-bit data is arbitrated and bridged by the UBA.
  This greatly increases the bandwidth of the IO operations.
</p>

<p>From a hardware point of view, IO Read operations are always
  36-bit and can transfer 36-bit data, 16-bit data, or 8-bit data.
</p>

<p>The Memory Status Register (address o100000) is an example of a
  36-bit IO register.
</p>

<p>When a 16-bit or 8-bit Unibus register read, the device right
  justifies the 16-bit data (reads are always 16-bit) and pads the
  upper 20 data bits with zero.
  For 8-bit reads, the CPU microcode masks and shifts the 16-bit
  data as required to select the proper 8-bit byte.
</p>

<p>Similarly, IO Write operations are always 36-bit and can transfer
  36-bit data, 16-bit data, or 8-bit data.
</p>

<p>When a 16-bit or 8-bit Unibus register written, the device truncates
  the upper 20-bits of data and is left with 16-bit, right justified data.
  The IO BYTE bit and the LSB of the address can be used to select
  either or both byte-lanes for writing.
</p>

<h4>5.2.3.1 BUS: KS10 Word IO Read Cycle (36-bit or 16-bit)</h4>

<p>Word IO Read Cycles always assert READ (bit 3), negate WRITE (bit 5),
  assert PHYSICAL (bit 8), assert IO (bit 10), and negate IO BYTE (bit 13).
  The hardware register size (and padding) determines whether 36-bit
  or 16-bit data is read.
</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/word_io_read_cycle.png">
  <figcaption><b>Figure 13 - BUS: KS10 Word IO Read Cycle</b></figcaption>
</figure>

<h4>5.2.3.2 BUS: KS10 Byte IO Read Cycle</h4>

<p>Word IO Read Cycles always assert READ (bit 3), negate WRITE
  (bit 5), assert PHYSICAL (bit 8), assert IO (bit 10), and assert
  IO BYTE (bit 13).
</p>

<p>When B is negated (Address bit 35), the low byte is read.</p>
<p>When B is asserted (Address bit 35), the high byte is read.</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/byte_io_read_cycle.png">
  <figcaption><b>Figure 14 - BUS: KS10 Byte IO Read Cycle</b></figcaption>
</figure>

<h4>5.2.3.3 BUS: KS10 Word IO Write Cycle (36-bit or 16-bit)</h4>

<p>Word IO Write Cycles always negate READ (bit 3), assert WRITE
  (bit 5), assert PHYSICAL (bit 8), assert IO (bit 10), and negate
  IO BYTE (bit 13).
</p>

<p>The hardware register size determines whether 36-bit or 16-bit
  data is written.
</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/word_io_write_cycle.png">
  <figcaption><b>Figure 15 - BUS: KS10 Word IO Write Cycle</b></figcaption>
</figure>

<h4>5.2.3.4 BUS: KS10 Byte IO Write Cycle</h4>

<p>Word IO Write Cycles always negate READ (bit 3), assert WRITE
  (bit 5), assert PHYSICAL (bit 8), assert IO (bit 10), and assert
  IO BYTE (bit 13).
</p>

<p>When B is negated (Address bit 35), the low byte is written.</p>

<p>When B is asserted (Address bit 35), the high byte is written.</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/byte_io_write_cycle.png">
  <figcaption><b>Figure 16 - BUS: KS10 Byte IO Write Cycle</b></figcaption>
</figure>

<h3>5.2.4 BUS: KS10 Who Are You (WRU) Cycle</h3>

<p>The WRU Cycle is an IO READ bus cycle that to determine which UBA,
  if any, is currently requesting an interrupt.
</p>

<p>WRU Cycles always assert READ (bit 3), negate WRITE (bit 5),
  assert PHYSICAL (bit 8), assert IO (bit 10), and assert WRU (bit 11).
</p>

<p>The address bits (ADDR[18:0]) are ignored and the requested PI Level
  is asserted onto PI bits (ADDR[15:17]).
</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/wru_cycle.png">
  <figcaption><b>Figure 17 - BUS: KS10 WRU Cycle</b></figcaption>
</figure>

<h3>5.2.5 BUS: KS10 Interrupt Vector Cycle</h3>

<p>Vector Cycles always assert READ (bit 3), negate WRITE (bit 5),
  assert PHYSICAL (bit 8), assert IO (bit 10), and assert VECT (bit 12).
</p>

<p> The address bits (ADDR[18:0]) are ignored and the requested UBA
  number is asserted onto UBA # bits (ADDR[14:17]).
</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/vector_cycle.png">
  <figcaption><b>Figure 18 - BUS: KS10 Interrupt Vector Cycle</b></figcaption>
</figure>

<h2>5.3 BUS: KS10 Interrupt Sequence</h2>

<p>The interrupt sequence is as follows:
  <ol>
    <li>The IO Device asserts one of the Device Interrupt Request
      (devINTR[7:4]) signals.
    </li>
    <li>
      <p>The IO Bus Bridge “ORs” the Device Interrupt Request signals
        (devINTR[7:4]) from each of the IO Devices together.
      </p>
      <p>Next the IO Bus Bridge maps the Device Interrupt Request signals
        to one of the 7 CPU interrupt request priorities using the
        High Priority and Low Priority register settings in the
        IO Bus Bridge Control and Status Register.
      </p>
      <p>Next, the IO Bus Bridge asserts the CPU Interrupt signals onto
        the busINTR[1:7] pins of the Backplane Bus.
      </p>
      <p>See the Priority Interrupt High (PIH) and the Priority Interrupt
        Low (PIL) bits of the
        <a href="https://github.com/KS10FPGA/KS10FPGA/wiki/IO-Bus-Bridge#uba-status-register-ubasr">
          UBA Status Register (UBACSR)
        </a>
        for more information on how this interrupt priority mapping occurs.
      </p>
    </li>
    <li>The Backplane Bus Arbiter “ORs” together the External Priority
      Interrupt signals from each of the IO Bus Bridges and sends the
      result to the Priority Interrupt Controller inside CPU.
    </li>
    <li>
      <p>The Priority Interrupt Controller inside the CPU selects the
        highest priority interrupt and interrupts the CPU by asserting
        the “pageFAIL” signal.
      </p>
      <p>The CPU microcode eventually notices that the “pageFAIL” signal
        is asserted and dispatches to the interrupt processing microcode.
      </p>
      <p>There, the CPU issues a Who Are You (WRU) bus cycle with the
        interrupt priority that is being handled.
      </p>
    </li>
    <li>
      <p>All the IO Bus Bridges receive the WRU bus cycle and each
        IO Bus Bridge compares the interrupt priority associated with
        the WRU with the interrupt priority it may be asserting.
      </p>
      <p>If the priority of the WRU bus cycle matches the priority
        of the IO Bus Bridge, the IO Bus Bridge responds with its
        WRU identifier response.
        <ol type="a">
          <li>It is possible that more than one IO Bus Bridge is
            asserting the same interrupt. If so, the KS10 Backplane
            Bus Arbiter selects the highest priority IO Bus Bridge’s
            WRU response.<br>
            Note: the lowest UBA number is the highest priority IO Bus Bridge.
          </li>
          <li>It is also possible that more than one device attached to
            the IO Bus Bridge is asserting that same interrupt request.
            For the purpose of WRU bus cycle, this is irrelevant.
            This will be resolved later during the Interrupt Vector Cycle.
          </li>
        </ol>
      </p>
      <p>When this occurs, the microcode in the CPU remembers the UBA
        number associated with the interrupt.
      </p>
      <p>Note: the WRU identifiers are enumerated in the WIKI section
        above describing
        <a href="https://github.com/KS10FPGA/KS10FPGA/wiki/KS10-Blackplane-Bus#ks10-address-bus">
          Bus Cycles
        </a>.
      </p>
    </li>
    <li>
      <p>The microcode in the CPU examines the identifier that is
        received, if any.
      </p>
      <p>If no identifier is received, the CPU handles the interrupt
        as an APR interrupt.
      </p>
      <p>If an identifier is received, the CPU performs an Interrupt
        Vector bus cycle which is addressed to the IO Bus Bridge that
        was associated with the WRU identifier that was arbitrated
        and received by the CPU.
      </p>
    </li>
    <li>
      <p>The addressed IO Bus Bridge arbitrates the the Interrupt Vector
        bus cycle to the highest priority device that is asserting the
        highest priority interrupt; but note, the interrupt priority
        selection occurs before the device selection.
      </p>
      <p>The selected device responds with its associated Interrupt Vector
        and the IO Bridge forwards the Interrupt Vector back to the CPU.
      </p>
      <p>The device uses the Interrupt Vector bus cycle as an Interrupt
        Acknowledge indication.
      </p>
      <p>Note: as an implementation detail, the timing of the Interrupt
        Acknowledge with respect to the Interrupt Vector bus cycle is
        important:
        <ol type="a">
          <li>If the interrupt clears during the Interrupt Vector bus cycle,
            the interrupt vector will be misread by the microcode.
          </li>
          <li>If the interrupt clears much after the Interrupt Vector
            bus cycle is complete, the interrupt will be recognized twice.
          </li>
        </ol>
      </p>
      <p>Therefore, it is recommend that IO devices acknowledge that the
        interrupt (clear the interrupt) immediately after the
        Interrupt Vector bus cycle.
      </p>
    </li>
    <li>The CPU software handles the interrupt as described by the
      KS10 Architecture.
    </li>
</ol>

<!--
Copyright 2023 Rob Doyle
SPDX-License-Identifier: GPL-2.0
-->

<h1>6 CON: KS10 Console Interface</h1>

<p>At startup, the
  <a href="https://www.intel.com/content/dam/www/programmable/us/en/pdfs/literature/hb/cyclone-v/cv_54001.pdf">
    Intel Cyclone 5 Arm Cortex-A9 Hard Processor System (HPS)
  </a> boots
  <a href="https://en.wikipedia.org/wiki/%C3%85ngstr%C3%B6m_distribution">
    Ångström Linux
  </a>
  as would any small system.
  The HPS hardware provides a 32-bit wide memory-mapped
  <a href="https://en.wikipedia.org/wiki/Advanced_eXtensible_Interface">AXI4-Lite</a>
  interface to the FPGA.
  The KS10 FPGA implements a similarly configured AXI4-Lite slave device
  which can receive AXI4 communications from the HPS.
</p>

<p>Therefore, architecturally, the KS10 is a slave peripheral of the
  HPS system and all aspects of the KS10 are controlled by the HPS.
  This design echoes the design of the DEC KS10 where the Console Processor
  was a much less capable Intel 8080.
</p>

<p>Beyond the obvious register interface, the interface should provide
  two interrupts from the KS10 to the console processor in order to handle
  asynchronous events.
</p>

<p>In this system, The CTY either communicates with the console processor
  if the KS10 is halted or communicates with the KS10 if the KS10 is
  running.
  The best implementation of this has an interrupt that triggers any time
  that the KS10 run/halt status changes.
</p>

<p>Also the characters from the KS10 to the CTY occur asynchronously.
  A second interrupt that indicates that a character is available would
  be nice but not mandatory.
</p>

<p>For now, neither of these interrupts are present. The console
  processor creates a thread that polls the RUN/HALT state and polls
  for a character to be received.
  It is not the best implementation but it is acceptable.
</p>

<p>
  As noted previously, the KS10 implements a mix of 32-bit, 36-bit,
  and 64-bit AXI4-Lite slave memory-mapped registers that that the
  HPS can access. These are:
</p>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 3 - CON: KS10 Interface Register Inventory</b></th></tr>
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="450">
    <tr>
      <th>Address</th>
      <th>Width(Bits)</th>
      <th>Name</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>0x00</td>
      <td>36</td>
      <td><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Console-Interface#console-address-register-conar">CONAR</a></td>
      <td align="left">Console Address Register</td>
    </tr>
    <tr align="center">
      <td>0x08</td>
      <td>36</td>
      <td><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Console-Interface#console-data-register-condr">CONDR</a></td>
      <td align="left">Console Data Register</td>
    </tr>
    <tr align="center">
      <td>0x10</td>
      <td>36</td>
      <td><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Console-Interface#console-instruction-register-conir">CONIR</a></td>
      <td align="left">Console Instruction Register</td>
    </tr>
    <tr align="center">
      <td>0x18</td>
      <td>32</td>
      <td><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Console-Interface#console-controlstatus-register-concsr">CONCSR</a></td>
      <td align="left">Console Control/Status Register</td>
    </tr>
    <tr align="center">
      <td>0x1c</td>
      <td>32</td>
      <td><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Console-Interface#dz11-console-control-register-dzccr">DZCCR</a></td>
      <td align="left">DZ11 Console Control Register </td>
    </tr>
    <tr align="center">
      <td>0x20</td>
      <td>32</td>
      <td><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Console-Interface#lp20-console-control-register-lpccr">LPCCR</a></td>
      <td align="left">LP20 Console Control Register</td>
    </tr>
    <tr align="center">
      <td>0x24</td>
      <td>32</td>
      <td><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Console-Interface#rp-console-control-register-rpccr">RPCCR</a></td>
      <td align="left">RPxx Console Control Register </td>
    </tr>
    <tr align="center">
      <td>0x28</td>
      <td>32</td>
      <td><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Console-Interface#magtape-console-control-register-mtccr">MTCCR</a></td>
      <td align="left">MT Console Control Register </td>
    </tr>
    <tr align="center">
      <td>0x2c</td>
      <td>32</td>
      <td><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Console-Interface#dup11-console-control-register-dupccr">DUPCCR</a></td>
      <td align="left">DUP11 Console Control Register </td>
    </tr>
    <tr align="center">
      <td>0x30</td>
      <td>32</td>
      <td><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Console-Interface#kmc11-console-control-register-kmcccr">KMCCCR</a></td>
      <td align="left">KMC11 Console Control Register (not implemented)</td>
    </tr>
    <tr align="center">
      <td>0x34</td>
      <td>32</td>
      <td>-</td>
      <td align="left">Reserved</td>
    </tr>
    <tr align="center">
      <td>0x38</td>
      <td>32</td>
      <td>-</td>
      <td align="left">Reserved</td>
    </tr>
    <tr align="center">
      <td>0x3c</td>
      <td>32</td>
      <td>-</td>
      <td align="left">Reserved</td>
    </tr>
    <tr align="center">
      <td>0x40</td>
      <td>32</td>
      <td>-</td>
      <td align="left">Reserved</td>
    </tr>
    <tr align="center">
      <td>0x44</td>
      <td>32</td>
      <td>-</td>
      <td align="left">Reserved</td>
    </tr>
    <tr align="center">
      <td>0x48</td>
      <td>32</td>
      <td>-</td>
      <td align="left">Reserved</td>
    </tr>
    <tr align="center">
      <td>0x4c</td>
      <td>32</td>
      <td>-</td>
      <td align="left">Reserved</td>
    </tr>
    <tr align="center">
      <td>0x50</td>
      <td>64</td>
      <td><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Console-Interface#instruction-trace-register-itr">ITR</a></td>
      <td align="left">Instruction Trace Register</td>
    </tr>
    <tr align="center">
      <td>0x58</td>
      <td>64</td>
      <td><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Console-Interface#pc-and-ir-pcir-registers">PCIR</a></td>
      <td align="left">PC and IR Registers</td>
    </tr>
    <tr align="center">
      <td>0x60</td>
      <td>64</td>
      <td><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Console-Interface#mt-data-interface-register">MTDIR</a></td>
      <td align="left">MT Data Interface Register</td>
    </tr>
    <tr align="center">
      <td>0x68</td>
      <td>64</td>
      <td><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Console-Interface#mt-debug-register">MTDEBUG</a></td>
      <td align="left">MT Debug Register</td>
    </tr>
    <tr align="center">
      <td>0x70</td>
      <td>64</td>
      <td><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Console-Interface#rp-debug-register">RPDEBUG</a></td>
      <td align="left">RP Debug Register</td>
    </tr>
    <tr align="center">
      <td>0x78</td>
      <td>32</td>
      <td>-</td>
      <td align="left">Reserved</td>
    </tr>
    <tr align="center">
      <td>0x7c</td>
      <td>32</td>
      <td>-</td>
      <td align="left">Reserved</td>
    </tr>
    <tr align="center">
      <td>0x80</td>
      <td>36</td>
      <td><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Console-Interface#breakpoint-address-registers-brar03">BRAR[0]</a></td>
      <td align="left">Breakpoint Address Register #0</td>
    </tr>
    <tr align="center">
      <td>0x88</td>
      <td>36</td>
      <td><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Console-Interface#breakpoint-mask-registers-brmr03">BRMR[0]</a></td>
      <td align="left">Breakpoint Mask Register #0</td>
    </tr>
    <tr align="center">
      <td>0x90</td>
      <td>36</td>
      <td><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Console-Interface#breakpoint-address-registers-brar03">BRAR[1]</a></td>
      <td align="left">Breakpoint Address Register #1</td>
    </tr>
    <tr align="center">
      <td>0x98</td>
      <td>36</td>
      <td><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Console-Interface#breakpoint-mask-registers-brmr03">BRMR[1]</a></td>
      <td align="left">Breakpoint Mask Register #1</td>
    </tr>
    <tr align="center">
      <td>0xa0</td>
      <td>36</td>
      <td><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Console-Interface#breakpoint-address-registers-brar03">BRAR[2]</a></td>
      <td align="left">Breakpoint Address Register #2</td>
    </tr>
    <tr align="center">
      <td>0xa8</td>
      <td>36</td>
      <td><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Console-Interface#breakpoint-mask-registers-brmr03">BRMR[2]</a></td>
      <td align="left">Breakpoint Mask Register #2</td>
    </tr>
    <tr align="center">
      <td>0xb0</td>
      <td>36</td>
      <td><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Console-Interface#breakpoint-address-registers-brar03">BRAR[3]</a></td>
      <td align="left">Breakpoint Address Register #3</td>
    </tr>
    <tr align="center">
      <td>0xb8</td>
      <td>36</td>
      <td><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Console-Interface#breakpoint-mask-registers-brmr03">BRMR[3]</a></td>
      <td align="left">Breakpoint Mask Register #3</td>
    </tr>
    <tr align="center">
      <td>0xbc</td>
      <td>32</td>
      <td>-</td>
      <td align="left">Reserved</td>
    </tr>
    <tr align="center">
      <td>0xc0</td>
      <td>32</td>
      <td>-</td>
      <td align="left">Reserved</td>
    </tr>
    <tr align="center">
      <td>0xc4</td>
      <td>32</td>
      <td>-</td>
      <td align="left">Reserved</td>
    </tr>
    <tr align="center">
      <td>0xc8</td>
      <td>32</td>
      <td>-</td>
      <td align="left">Reserved</td>
    </tr>
    <tr align="center">
      <td>0xcc</td>
      <td>32</td>
      <td>-</td>
      <td align="left">Reserved</td>
    </tr>
    <tr align="center">
      <td>0xd0</td>
      <td>32</td>
      <td>-</td>
      <td align="left">Reserved</td>
    </tr>
    <tr align="center">
      <td>0xd4</td>
      <td>32</td>
      <td>-</td>
      <td align="left">Reserved</td>
    </tr>
    <tr align="center">
      <td>0xd8</td>
      <td>32</td>
      <td>-</td>
      <td align="left">Reserved</td>
    </tr>
    <tr align="center">
      <td>0xdc</td>
      <td>32</td>
      <td>-</td>
      <td align="left">Reserved</td>
    </tr>
    <tr align="center">
      <td>0xe0</td>
      <td>32</td>
      <td>-</td>
      <td align="left">Reserved</td>
    </tr>
    <tr align="center">
      <td>0xe4</td>
      <td>32</td>
      <td>-</td>
      <td align="left">Reserved</td>
    </tr>
    <tr align="center">
      <td>0xe8</td>
      <td>32</td>
      <td>-</td>
      <td align="left">Reserved</td>
    </tr>
    <tr align="center">
      <td>0xec</td>
      <td>32</td>
      <td>-</td>
      <td align="left">Reserved</td>
    </tr>
    <tr align="center">
      <td>0xf0</td>
      <td>32</td>
      <td>-</td>
      <td align="left">Reserved</td>
    </tr>
    <tr align="center">
      <td>0xf4</td>
      <td>32</td>
      <td>-</td>
      <td align="left">Reserved</td>
    </tr>
    <tr align="center">
      <td>0xf8</td>
      <td>64</td>
      <td><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Console-Interface#firmware-version-register-fvr">FVER</a></td>
      <td align="left">Firmware Version Register</td>
    </tr>
  </tbody>
</table>

<p>A few of these registers are recognizable to someone familiar with the
  DEC KS10.
  Most of them are modern additions that I've found useful enough to
  implement.
  These registers will be described in the following sections.
</p>

<p>Note: A 64-bit aligned address space is reserved for each of the
  36-bit register and each 36-bit register is right justified in that
  64-bit address space.
</p>

<h2>6.1 CON: KS10 Interface Register Set</h2>

<p>The following sections detail the Console Interface register set.</p>

<h3>6.1.1 CON: KS10 Console Address Register (CONAR)</h3>

<p>The address that is used by the KS10 FPGA backplane bus is supplied by
  the Console Address Register.
</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/csl/car.png">
  <figcaption><b>Figure 19 - CON: KS10 Console Address Register (CONAR)</b></figcaption>
</figure>
L
<p>The address register definition is identical to the backplane bus
  definition that is described in Section 3.1, i.e., the bits of the
  Console Address Register are directly applied, 1:1, to the address
  bus of the backplane. This is illustrated below:
</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/csl/car_def.png">
  <figcaption><b>Figure 20 - CON: KS10 Console Address Register (CONAR) Bit Definitions</b></figcaption>
</figure>

<h3>6.1.2 CON: KS10 Console Data Register (CONDR)</h3>

The Console Data Register is a 36-bit register that provides the data during a
console-initiated memory or IO write transaction. The Console Data Register also
receives the data that that is read during a console-initiated memory or IO read
transaction.

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/csl/cdr.png">
  <figcaption><b>Figure 21 - CON: KS10 Console Data Register (CONDR)</b></figcaption>
</figure>

<h3>6.1.3 CON: KS10 Console Instruction Register (CONIR)</h3>

The Console Instruction Register is a 36-bit IO register located at IO Address
o200000. After the KS10 Microcode initializes the KS10 micro-machine it fetches
the contents of the Console Instruction Register and executes that instruction.

Normally this is a JRST instruction that jumps to the starting address of the
boot loader or diagnostic code although the implementation places no constraints
on the instruction that placed in this register. A JRST Instruction is opcode
o254.

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/csl/cir.png">
  <figcaption><b>Figure 22 - CON: KS10 Console Instruction Register (CONIR)</b></figcaption>
</figure>

<h3>6.1.4 CON: KS10 Console Control/Status Register (CONCSR)</h3>

<p>The Console Control/Status Register is used to control the KS10 FPGA
  and to obtain status from the KS10 FPGA.
</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/csl/ccsr.png">
  <figcaption><b>Figure 23 - CON: KS10 Console Control/Status Register (CONCSR)</b></figcaption>
</figure>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 4 - CON: KS10 Console Control/Status Register Definitions</b></th></tr>
  <thead>
    <col width="75">
    <col width="100">
    <col width="75">
    <col width="75">
    <col width="425">
    <tr align="center">
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <th>Init</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>0-14</td>
      <td>Reserved</td>
      <td>R</td>
      <td>-</td>
      <td align="left">
        <p>Reserved
        <p>Writes ignored.
        <p>Always read as zero.
      </td>
    </tr>
    <tr align="center">
      <td>15</td>
      <td>GO/BUSY</td>
      <td>R/W</td>
      <td>0</td>
      <td align="left">
        <p>GO/Busy</p>
        <p>When GO is asserted, this bit starts a state-machine that performs a memory or IO transaction.</p>
        <p>BUSY (read) remains asserted until the memory or IO transaction is completed.</p>
        <p>When the bus transaction has completed, this bit will be negated automatically.</p>
        <p>Note: The Console Address Register and Console Data Register should not be modified when this bit is asserted.</p>
      </td>
    </tr>
    <tr align="center">
      <td>16-21</td>
      <td>Reserved</td>
      <td>R</td>
      <td>-</td>
      <td align="left">
        <p>Reserved</p>
        <p>Writes ignored.</p>
        <p>Always read as zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>22</td>
      <td>NXM/NXD</td>
      <td>R/W</td>
      <td>0</td>
      <td align="left">
        <p>Non-existent Memory or Non-existent Device</p>
        <p>NXM/NXD is asserted if the last console-initiated bus transaction is not acknowledged by a memory or IO device.</p>
        <p>This bit is reset by writing a zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>23</td>
      <td>HALT</td>
      <td>R</td>
      <td>-</td>
      <td align="left">
        <p>KS10 HALT Status</p>
        <p>Writes ignored.</p>
        <p>Halt is not RUN.</p>
      </td>
    </tr>
    <tr align="center">
      <td>24</td>
      <td>RUN</td>
      <td>R/W</td>
      <td>0</td>
      <td align="left">
        <p>KS10 Run Status</p>
        <p>When RUN is asserted, the KS10 will begin execution.</p>
        <p>When the RUN bit is negated, the KS10 will stop execution.</p>
        <p>The RUN bit is negated automatically by the KS10 microcode when a HALT condition occurs.</p>
        <p>See the section entitled
          <a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Console-Interface#controlling-the-ks10">"Controlling the KS10"</a>
          for additional information about the RUN bit.</p>
      </td>
    </tr>
    <tr align="center">
      <td>25</td>
      <td>CONT</td>
      <td>W</td>
      <td>0</td>
      <td align="left">
        <p>KS10 KS10 Continue</p>
        <p>When CONT is asserted, the KS10 will exit the HALT state execute at least one instruction.</p>
        <p>The CONT bit is automatically cleared by the KS10 microcode once it is sampled and is always read as zero.</p>
        <p>See the section entitled
          <a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Console-Interface#controlling-the-ks10">"Controlling the KS10"</a>
          for additional information about the CONT bit.</p>
      </td>
    </tr>
    <tr align="center">
      <td>26</td>
      <td>EXEC</td>
      <td>W</td>
      <td>0</td>
      <td align="left">
        <p>KS10 Execute</p>
        <p>When EXEC is asserted, the KS10 will exit the HALT State and execute the instruction in the Console Instruction Register (CONIR).</p>
        <p>The EXEC bit is automatically cleared by the KS10 microcode once it is sampled and is always read as zero.</p>
        <p>See the section entitled
          <a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Console-Interface#controlling-the-ks10">"Controlling the KS10"</a>
          for additional information about the EXEC bit.</p>
      </td>
    </tr>
    <tr align="center">
      <td>27</td>
      <td>TIMER EN</td>
      <td>R/W</td>
      <td>0</td>
      <td align="left">
        <p>Timer Enable</p>
        <p>This bit enables the KS10 one millisecond interval timer.</p>
    </tr>
    <tr align="center">
      <td>28</td>
      <td>TRAP EN</td>
      <td>R/W</td>
      <td>0</td>
      <td align="left">
        <p>Trap Enable</p>
        <p>This bit enables KS10 traps.</p>
      </td>
    </tr>
    <tr align="center">
      <td>29</td>
      <td>CACHE EN</td>
      <td>R/W</td>
      <td>0</td>
      <td align="left">
        <p>Cache Enable</p>
        <p>This bit enables the KS10 cache.</p>
      </td>
    </tr>
    <tr align="center">
      <td>30</td>
      <td>KS10_INTR</td>
      <td>W</td>
      <td>0</td>
      <td align="left">
        <p>This bit generates an interrupt from the Console to the KS10.</p>
        <p>Writing a ‘1’ will generate the interrupt; writing a '0' does nothing.</p>
        <p>This bit is always read as zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>31</td>
      <td>KS10_RESET</td>
      <td>R/W</td>
      <td>1</td>
      <td align="left">
        <p>When KS10_RESET is asserted, the KS10 is held in reset.</p>
        <p>KS10_RESET asserted (and the KS10 is held in reset) at power-up, otherwise KS10_RESET reflects the last value written.</p>
        <p>Note: The console microcontroller should initialize the most of the interface registers before negating the KS10_RESET signal.</p>
        <p>Note also: This does not reset any of the peripherals.</p>
      </td>
    </tr>
  </tbody>
</table>

<h3>6.1.5 CON: DZ11 Console Control Register (DZCCR)</h3>

<p>The DZ11 Modem Control lines are not available external to the KS10
  FPGA Board.
  The DZ11 Console Control Register is used to configure the DZ11 Modem
  Status register.
  It also controls the DZ11 loopback.
</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/csl/dz11ccr.png">
  <figcaption><b>Figure 24 - CON: DZ11 Console Control Register (DZCCR)</b></figcaption>
</figure>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 5 - CON: DZ11 Console Control Register (DZCCR) Definition</b></th></tr>
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="450">
    <tr align="center">
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>0-15</td>
      <td>Reserved</td>
      <td>R/W</td>
      <td align="left">
        <p>Reserved
        <p>Unused bits are read/write.</p>
      </td>
    </tr>
    <tr align="center">
      <td>16-23</td>
      <td>CO[7:0]</td>
      <td>R/W</td>
      <td align="left">
        <p>Carrier Sense</p>
        <p>These bits are reflected in the DZ11 Modem Status Register bits 15 through 8.</p>
      </td>
    </tr>
    <tr align="center">
      <td>24-31</td>
      <td>RI[7:0]</td>
      <td>R/W</td>
      <td align="left">
        <p>Ring Indication</p>
        <p>These bits are reflected in the DZ11 Modem Status Register bits 7 through 0.</p>
      </td>
    </tr>
  </tbody>
</table>

<h3>6.1.6 CON: LP20 Console Control Register (LPCCR)</h3>

<p>The LP20 Console Control Register controls the interface between the
  KS10 and the serial printer.
  It also provides feedback on the number of line per inch and whether the
  printer is on-line.
  Lastly the operator can control whether the simulated printer has a
  optical vertical format unit or a digital (programmable) vertical
  format unit. It can also set the serial bus parameters to the printer.
</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/csl/lpccr.png">
  <figcaption><b>Figure 25 - CON: LP Console Control Register (LPCCR)</b></figcaption>
</figure>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 6 - CON: LP20 Console Control Register (LPCCR) Definitions</b></th></tr>
  <thead>
    <col width="75">
    <col width="75">
    <col width="75">
    <col width="75">
    <col width="450">
    <tr align="center">
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <th colspan="2">Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>0-5</td>
      <td>-</td>
      <td>R/W</td>
      <td colspan="2" align="left">Unused.</td>
    </tr>
    <tr align="center">
      <td rowspan=24>6-10</td>
      <td rowspan=24>SPEED</td>
      <td rowspan=24>R/W</td>
      <td colspan="2" align="left">Baud Rate</td>
    </tr>
    <tr align="center">
      <td>0</td>
      <td align="left">50 Baud</td>
    </tr>
    <tr align="center">
      <td>1</td>
      <td align="left">75 Baud</td>
    </tr>
    <tr align="center">
      <td>2</td>
      <td align="left">110 Baud</td>
    </tr>
    <tr align="center">
      <td>3</td>
      <td align="left">134.5 Baud</td>
    </tr>
    <tr align="center">
      <td>4</td>
      <td align="left">150 Baud</td>
    </tr>
    <tr align="center">
      <td>5</td>
      <td align="left">300 Baud</td>
    </tr>
    <tr align="center">
      <td>6</td>
      <td align="left">600 Baud</td>
    </tr>
    <tr align="center">
      <td>7</td>
      <td align="left">1200 Baud</td>
    </tr>
    <tr align="center">
      <td>8</td>
      <td align="left">1800 Baud</td>
    </tr>
    <tr align="center">
      <td>9</td>
      <td align="left">2000 Baud</td>
    </tr>
    <tr align="center">
      <td>10</td>
      <td align="left">2400 Baud</td>
    </tr>
    <tr align="center">
      <td>11</td>
      <td align="left">3600 Baud</td>
    </tr>
    <tr align="center">
      <td>12</td>
      <td align="left">4800 Baud</td>
    </tr>
    <tr align="center">
      <td>13</td>
      <td align="left">7200 Baud</td>
    </tr>
    <tr align="center">
      <td>14</td>
      <td align="left">9600 Baud</td>
    </tr>
    <tr align="center">
      <td>15</td>
      <td align="left">19200 Baud</td>
    </tr>
    <tr align="center">
      <td>16</td>
      <td align="left">38400 Baud</td>
    </tr>
    <tr align="center">
      <td>17</td>
      <td align="left">57600 Baud</td>
    </tr>
    <tr align="center">
      <td>18</td>
      <td align="left">115200 Baud</td>
    </tr>
    <tr align="center">
      <td>19</td>
      <td align="left">230400 Baud</td>
    </tr>
    <tr align="center">
      <td>20</td>
      <td align="left">460800 Baud</td>
    </tr>
    <tr align="center">
      <td>21</td>
      <td align="left">921600 Baud</td>
    </tr>
    <tr align="center">
      <td>22-31</td>
      <td align="left">Reserved</td>
    </tr>
    <tr align="center">
      <td rowspan="5">11-12</td>
      <td rowspan="5">LENGTH</td>
      <td rowspan="5">R/W</td>
      <td colspan="2" align="left">Number of Bits</td>
    </tr>
    <tr align="center">
      <td>0</td>
      <td align="left">5 Bits</td>
    </tr>
    <tr align="center">
      <td>1</td>
      <td align="left">6 Bits</td>
    </tr>
    <tr align="center">
      <td>2</td>
      <td align="left">7 Bits</td>
    </tr>
    <tr align="center">
      <td>3</td>
      <td align="left">8 Bits</td>
    </tr>
    <tr align="center">
      <td rowspan="5">13-14</td>
      <td rowspan="5">PARITY</td>
      <td rowspan="5">R/W</td>
      <td colspan="5" align="left">Parity Type</td>
    </tr>
    <tr align="center">
      <td>0</td>
      <td align="left">No Parity</td>
    </tr>
    <tr align="center">
      <td>1</td>
      <td align="left">Odd Parity</td>
    </tr>
    <tr align="center">
      <td>2</td>
      <td align="left">Even Parity</td>
    </tr>
    <tr align="center">
      <td>3</td>
      <td align="left">Mark Parity</td>
    </tr>
    <tr align="center">
      <td rowspan=3>15</td>
      <td rowspan=3>STOPS</td>
      <td rowspan=3>R/W</td>
      <td colspan="2" align="left">Number of Stop Bits</td>
    </tr>
    <tr align="center">
      <td>0</td>
      <td align="left">1 Stop Bit</td>
    </tr>
    <tr align="center">
      <td>1</td>
      <td align="left">2 Stop Bits</td>
    </tr>
    <tr align="center">
      <td>16-28</td>
      <td>-</td>
      <td>R</td>
      <td colspan="2" align="left">Reserved</td>
    </tr>
    <tr align="center">
      <td rowspan=3>29</td>
      <td rowspan=3>SIXLPI</td>
      <td rowspan=3>R</td>
      <td colspan="2" align="left">LPI</td>
    </tr>
    <tr align="center">
      <td>0</td>
      <td align="left">8 LPI</td>
    </tr>
    <tr align="center">
      <td>1</td>
      <td align="left">6 LPI</td>
    </tr>
    <tr align="center">
      <td rowspan=3>30</td>
      <td rowspan=3>OVFU</td>
      <td rowspan=3>R/W</td>
      <td colspan="2" align="left">Vertical Formatting Unit</td>
    </tr>
    <tr align="center">
      <td>0</td>
      <td align="left">Digital Vertical Format Unit</td>
    </tr>
    <tr align="center">
      <td>1</td>
      <td align="left">Optical Vertical Format Unit/p></td>
    </tr>
    <tr align="center">
      <td rowspan=3>31</td>
      <td rowspan=3>ONLINE</td>
      <td rowspan=3>R/W</td>
      <td colspan="2" align="left">Printer State</td>
    </tr>
    <tr align="center">
      <td>0</td>
      <td align="left">Printer Of-line</td>
    </tr>
    <tr align="center">
      <td>1</td>
      <td align="left">Printer On-line</td>
    </tr>
  </tbody>
</table>

<h3>6.1.7 CON: Magtape Console Control Register (MTCCR)</h3>

<p>The Magtape Console Control Register controls the status of the
  various TU-45 tape drives.
  Normally, these controls would be present on the tape drive but
  need to be emulated in this application.
</p>

<p>Note: The format of this register is very similar to the RPCCR; but
  there are a few differences.
  The KS10 FPGA supports only a single TM03 Tape Control Unit (TCU), or
  formatter, which is Unit 0.
  The single TCU can support 8 slave drives.
</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/csl/mtccr.png">
  <figcaption><b>Figure 26 - CON: MT Console Control Register (MTCCR)</b></figcaption>
</figure>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 7 - CON: MT Console Control Register (MTCCR)</b></th></tr>
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="450">
    <tr align="center">
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>0-7</td>
      <td>-</td>
      <td>R/W</td>
      <td align="left">
        <p>Reserved</p>
        <p>Unused.</p>
      </td>
    </tr>
    <tr align="center">
      <td>8</td>
      <td>DPR[7]</td>
      <td>R/W</td>
      <td align="left">Drive 7 Present</td>
    </tr>
    <tr align="center">
      <td>9</td>
      <td>DPR[6]</td>
      <td>R/W</td>
      <td align="left">Drive 6 Present</td>
    </tr>
    <tr align="center">
      <td>10</td>
      <td>DPR[5]</td>
      <td>R/W</td>
      <td align="left">Drive 5 Present</td>
    </tr>
    <tr align="center">
      <td>11</td>
      <td>DPR[4]</td>
      <td>R/W</td>
      <td align="left">Drive 4 Present</td>
    </tr>
    <tr align="center">
      <td>12</td>
      <td>DPR[3]</td>
      <td>R/W</td>
      <td align="left">Drive 3 Present</td>
    </tr>
    <tr align="center">
      <td>13</td>
      <td>DPR[2]</td>
      <td>R/W</td>
      <td align="left">Drive 2 Present</td>
    </tr>
    <tr align="center">
      <td>14</td>
      <td>DPR[1]</td>
      <td>R/W</td>
      <td align="left">Drive 1 Present</td>
    </tr>
    <tr align="center">
      <td>15</td>
      <td>DPR[0]</td>
      <td>R/W</td>
      <td align="left">Drive 0 Present</td>
    </tr>
    <tr align="center">
      <td>16</td>
      <td>MOL[7]</td>
      <td>R/W</td>
      <td align="left">Drive 7 Media On-line</td>
    </tr>
    <tr align="center">
      <td>17</td>
      <td>MOL[6]</td>
      <td>R/W</td>
      <td align="left">Drive 6 Media On-line</td>
    </tr>
    <tr align="center">
      <td>18</td>
      <td>MOL[5]</td>
      <td>R/W</td>
      <td align="left">Drive 5 Media On-line</td>
    </tr>
    <tr align="center">
      <td>19</td>
      <td>MOL[4]</td>
      <td>R/W</td>
      <td align="left">Drive 4 Media On-line</td>
    </tr>
    <tr align="center">
      <td>20</td>
      <td>MOL[3]</td>
      <td>R/W</td>
      <td align="left">Drive 3 Media On-line</td>
    </tr>
    <tr align="center">
      <td>21</td>
      <td>MOL[2]</td>
      <td>R/W</td>
      <td align="left">Drive 2 Media On-line</td>
    </tr>
    <tr align="center">
      <td>22</td>
      <td>MOL[1]</td>
      <td>R/W</td>
      <td align="left">Drive 1 Media On-line</td>
    </tr>
    <tr align="center">
      <td>23</td>
      <td>MOL[0]</td>
      <td>R/W</td>
      <td align="left">Drive 0 Media On-line</td>
    </tr>
    <tr align="center">
      <td>24</td>
      <td>WRL[7]</td>
      <td>R/W</td>
      <td align="left">Drive 7 Write Locked</td>
    </tr>
    <tr align="center">
      <td>25</td>
      <td>WRL[6]</td>
      <td>R/W</td>
      <td align="left">Drive 6 Write Locked</td>
    </tr>
    <tr align="center">
      <td>26</td>
      <td>WRL[5]</td>
      <td>R/W</td>
      <td align="left">Drive 5 Write Locked</td>
    </tr>
    <tr align="center">
      <td>27</td>
      <td>WRL[4]</td>
      <td>R/W</td>
      <td align="left">Drive 4 Write Locked</td>
    </tr>
    <tr align="center">
      <td>28</td>
      <td>WRL[3]</td>
      <td>R/W</td>
      <td align="left">Drive 3 Write Locked</td>
    </tr>
    <tr align="center">
      <td>29</td>
      <td>WRL[2]</td>
      <td>R/W</td>
      <td align="left">Drive 2 Write Locked</td>
    </tr>
    <tr align="center">
      <td>30</td>
      <td>WRL[1]</td>
      <td>R/W</td>
      <td align="left">Drive 1 Write Locked</td>
    </tr>
    <tr align="center">
      <td>31</td>
      <td>WRL[0]</td>
      <td>R/W</td>
      <td align="left">Drive 0 Write Locked</td>
    </tr>
  </tbody>
</table>

<h3>6.1.8 CON: RP Console Control Register (RPCCR)</h3>

<p>The RP Console Control Register controls the status of the various
  RP06 disk drives.
  Real RP06 disk drives provided controls are not emulated in the FPGA
  because of the SDHC media. These are:
</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/csl/rpccr.png">
  <figcaption><b>Figure 27 - CON: RP Console Control Register (RPCCR)</b></figcaption>
</figure>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 8 - CON: RP Console Control Register (RPCCR)</b></th></tr>
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="450">
    <tr align="center">
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>0-7</td>
      <td>-</td>
      <td>R/W</td>
      <td align="left">
        <p>Reserved</p>
        <p>Unused.</p>
      </td>
    </tr>
    <tr align="center">
      <td>8</td>
      <td>DPR[7]</td>
      <td>R/W</td>
      <td align="left">Drive 7 Present</td>
    </tr>
    <tr align="center">
      <td>9</td>
      <td>DPR[6]</td>
      <td>R/W</td>
      <td align="left">Drive 6 Present</td>
    </tr>
    <tr align="center">
      <td>10</td>
      <td>DPR[5]</td>
      <td>R/W</td>
      <td align="left">Drive 5 Present</td>
    </tr>
    <tr align="center">
      <td>11</td>
      <td>DPR[4]</td>
      <td>R/W</td>
      <td align="left">Drive 4 Present</td>
    </tr>
    <tr align="center">
      <td>12</td>
      <td>DPR[3]</td>
      <td>R/W</td>
      <td align="left">Drive 3 Present</td>
    </tr>
    <tr align="center">
      <td>13</td>
      <td>DPR[2]</td>
      <td>R/W</td>
      <td align="left">Drive 2 Present</td>
    </tr>
    <tr align="center">
      <td>14</td>
      <td>DPR[1]</td>
      <td>R/W</td>
      <td align="left">Drive 1 Present</td>
    </tr>
    <tr align="center">
      <td>15</td>
      <td>DPR[0]</td>
      <td>R/W</td>
      <td align="left">Drive 0 Present</td>
    </tr>
    <tr align="center">
      <td>16</td>
      <td>MOL[7]</td>
      <td>R/W</td>
      <td align="left">Drive 7 Media On-line</td>
    </tr>
    <tr align="center">
      <td>17</td>
      <td>MOL[6]</td>
      <td>R/W</td>
      <td align="left">Drive 6 Media On-line</td>
    </tr>
    <tr align="center">
      <td>18</td>
      <td>MOL[5]</td>
      <td>R/W</td>
      <td align="left">Drive 5 Media On-line</td>
    </tr>
    <tr align="center">
      <td>19</td>
      <td>MOL[4]</td>
      <td>R/W</td>
      <td align="left">Drive 4 Media On-line</td>
    </tr>
    <tr align="center">
      <td>20</td>
      <td>MOL[3]</td>
      <td>R/W</td>
      <td align="left">Drive 3 Media On-line</td>
    </tr>
    <tr align="center">
      <td>21</td>
      <td>MOL[2]</td>
      <td>R/W</td>
      <td align="left">Drive 2 Media On-line</td>
    </tr>
    <tr align="center">
      <td>22</td>
      <td>MOL[1]</td>
      <td>R/W</td>
      <td align="left">Drive 1 Media On-line</td>
    </tr>
    <tr align="center">
      <td>23</td>
      <td>MOL[0]</td>
      <td>R/W</td>
      <td align="left">Drive 0 Media On-line</td>
    </tr>
    <tr align="center">
      <td>24</td>
      <td>WRL[7]</td>
      <td>R/W</td>
      <td align="left">Drive 7 Write Locked</td>
    </tr>
    <tr align="center">
      <td>25</td>
      <td>WRL[6]</td>
      <td>R/W</td>
      <td align="left">Drive 6 Write Locked</td>
    </tr>
    <tr align="center">
      <td>26</td>
      <td>WRL[5]</td>
      <td>R/W</td>
      <td align="left">Drive 5 Write Locked</td>
    </tr>
    <tr align="center">
      <td>27</td>
      <td>WRL[4]</td>
      <td>R/W</td>
      <td align="left">Drive 4 Write Locked</td>
    </tr>
    <tr align="center">
      <td>28</td>
      <td>WRL[3]</td>
      <td>R/W</td>
      <td align="left">Drive 3 Write Locked</td>
    </tr>
    <tr align="center">
      <td>29</td>
      <td>WRL[2]</td>
      <td>R/W</td>
      <td align="left">Drive 2 Write Locked</td>
    </tr>
    <tr align="center">
      <td>30</td>
      <td>WRL[1]</td>
      <td>R/W</td>
      <td align="left">Drive 1 Write Locked</td>
    </tr>
    <tr align="center">
      <td>31</td>
      <td>WRL[0]</td>
      <td>R/W</td>
      <td align="left">Drive 0 Write Locked</td>
    </tr>
  </tbody>
</table>

<h3>6.1.9 CON: DUP11 Console Control Register (DUPCCR)</h3>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/csl/dupccr.png">
  <figcaption><b>Figure 28 - CON: DUP11 Console Control Register (DUPCCR)</b></figcaption>
</figure>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 9 - CON: DUP11 Console Control Register (DUPCCR) Definition</b></th></tr>
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="450">
    <tr align="center">
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>0</td>
      <td>Reserved</td>
      <td>R/W</td>
      <td align="left">
        <p>Reserved</p>
        <p>Unused bits are read/write</p>
      </td>
    </tr>
    <tr align="center">
      <td>1</td>
      <td>TXE</td>
      <td>R</td>
      <td align="left">Transmitter FIFO empty</td>
    </tr>
    <tr align="center">
      <td>2-3</td>
      <td>-</td>
      <td>R/W</td>
      <td align="left">
        <p>Reserved</p>
        <p>Unused bits are read/write.</p>
      </td>
    </tr>
    <tr align="center">
      <td>4</td>
      <td>RI</td>
      <td>R/W</td>
      <td align="left">Ring indication</td>
    </tr>
    <tr align="center">
      <td>5</td>
      <td>CTS</td>
      <td>R/W</td>
      <td align="left">Clear to Send</td>
    </tr>
    <tr align="center">
      <td>6</td>
      <td>DSR</td>
      <td>R/W</td>
      <td align="left">Data Set Ready</td>
    </tr>
    <tr align="center">
      <td>7</td>
      <td>DCD</td>
      <td>R/W</td>
      <td align="left">Data Carrier Detect</td>
    </tr>
    <tr align="center">
      <td>8-15</td>
      <td>TXFIFO</td>
      <td>R</td>
      <td align="left">Transmitter FIFO</td>
    </tr>
    <tr align="center">
      <td>16</td>
      <td>RXF</td>
      <td>R</td>
      <td align="left">Receiver FIFO Full</td>
    </tr>
    <tr align="center">
      <td>17</td>
      <td>DTR</td>
      <td>R</td>
      <td align="left">Data terminal ready</td>
    </tr>
    <tr align="center">
      <td>18</td>
      <td>RTS</td>
      <td>R</td>
      <td align="left">Request to send</td>
    </tr>
    <tr align="center">
      <td>20</td>
      <td>H325</td>
      <td>R/W</td>
      <td align="left">Install H325 Loopback Plug</td>
    </tr>
    <tr align="center">
      <td>21</td>
      <td>W3</td>
      <td>R/W</td>
      <td align="left">Install W3 Jumper Plug</td>
    </tr>
    <tr align="center">
      <td>22</td>
      <td>W5</td>
      <td>R/W</td>
      <td align="left">Install W5 Jumper Plug</td>
    </tr>
    <tr align="center">
      <td>23</td>
      <td>W6</td>
      <td>R/W</td>
      <td align="left">Install W6 Jumper Plug</td>
    </tr>
    <tr align="center">
      <td>24-31</td>
      <td>RXFIFO</td>
      <td>R/W</td>
      <td align="left">RXFIFO Interface</td>
    </tr>
  </tbody>
</table>

<h3>6.1.10 CON: KMC11 Control Register (KMCCCR)</h3>

<h3>6.1.11 CON: KS10 Breakpoint Address Registers (BRAR[0:3])</h3>

<p>The Breakpoint Facility monitors the address on the KS10 Backplane
  Bus and halts the KS10 CPU when the “Address Match” conditions are
  met.
</p>

<p>The Breakpoint Address Register are a set of 36-bit registers that
sets the breakpoint address. The Breakpoint Mask Register is another
set of 36-bit registers that controls which bits of the Breakpoint
Address are used in the breakpoint comparison and which bits are
ignored.
</p>

<p>It should be noted that the Breakpoint Register examines the KS10
  Backplane and therefore operates on Physical Addresses and not on
  Virtual Addresses.
  Also, the breakpoint facility will only breakpoint on addresses
  generated by the CPU. It will not breakpoint on DMA operations.
</p>

<p>In actual implmentation, there are 4 sets of breakpoint registers,
  BRAR[0:3] and BRMR[0:3]. BRAR[0] and BRMR[0] are paired together.
  Likewise, BRAR[1] and BRMR[1] are paired together, etc.
</p>

<p>Because the KS10 backplane implementation has both a READ bit
  and a WRITE bit associated with the address, a naive breakpoint
  implementation could not break on either reads or writes - it
  could only breakpoint on reads <em>and</em> breakpoint on writes.
  The KS10 FPGA actually implements two address comparisons for
  each breakpoint register: one address comparison for reads and
  one address comparison for writes. Therefore for this
  implementation allows breakpoint on reads <em>or</em>
  breakpoint on writes.
</p>

<p>It goes without saying that there are a lot of bus-cycles
  that could be detected with the breakpoint system that are
  not really useful.
</p>

<p>The Breakpoint Address Register is illustrated below:</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/csl/dbar.png">
  <figcaption><b>Figure 29 - CON: KS10 Breakpoint Address Register (BRAR[0:3])</b></figcaption>
</figure>

<p>The bit definitions of the Breakpoint Address Register
  Definition are illustrated below:
</p>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 10 - CON: KS10 Breakpoint Address Register (BRAR[0:3]) Definitions</b></th></tr>
  <thead>
    <col width="75">
    <col width="125">
    <col width="75">
    <col width="75">
    <col width="400">
    <tr align="center">
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <th colspan="2">Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td rowspan="15">0-13</td>
      <td rowspan="15">FLAGS</td>
      <td rowspan="15">R/W</td>
      <td colspan="2" align="left"><b>Flags</b></td>
    </tr>
    <tr align="center">
      <td>0</td>
      <td align="left">User Mode</td>
    </tr>
    <tr align="center">
      <td>1</td>
      <td align="left">Not used</td>
    </tr>
    <tr align="center">
      <td>2</td>
      <td align="left">Fetch Cycle</td>
    </tr>
    <tr align="center">
      <td>3</td>
      <td align="left">Read Cycle</td>
    </tr>
    <tr align="center">
      <td>4</td>
      <td align="left">Write Test Cycle</td>
    </tr>
    <tr align="center">
      <td>5</td>
      <td align="left">Write Cycle</td>
    </tr>
    <tr align="center">
      <td>6</td>
      <td align="left">Extended Cycle</td>
    </tr>
    <tr align="center">
      <td>7</td>
      <td align="left">Cache Enabled</td>
    </tr>
    <tr align="center">
      <td>8</td>
      <td align="left">Physical Address</td>
    </tr>
    <tr align="center">
      <td>9</td>
      <td align="left">PCXT</td>
    </tr>
    <tr align="center">
      <td>10</td>
      <td align="left">IO Cycle</td>
    </tr>
    <tr align="center">
      <td>11</td>
      <td align="left">IO Who Are You Cycle</td>
    </tr>
    <tr align="center">
      <td>12</td>
      <td align="left">IO Interrupt Cycle</td>
    </tr>
    <tr align="center">
      <td>13</td>
      <td align="left">IO Byte Cycle</td>
    </tr>
    <tr align="center">
      <td rowspan="16">14-35</td>
      <td rowspan="16">ADDRESS</td>
      <td rowspan="16">R/W</td>
      <td colspan="2" align="left">Address</td>
    </tr>
  </tbody>
</table>

<h3>6.1.12 CON: KS10 Breakpoint Mask Registers (BRMR[0:3])</h3>

<p>The Breakpoint Mask Register(s) (BRMR) provides a mechanism to
  include or ignore the various address and flag bits that are
  associated with the Backplane.
  When a bit is asserted in the BRMR, the associated bit in the
  Breakpoint Address Register (BRAR) will be included in the
  breakpoint comparison.
  When the bit is negated in the BRMR, the bit will be ignored
  in the breakpoint comparison.
</p>

<p>Note: If the READ bit in the BRMR is set, the breakpoint system
  will breakpoint only on reads.
  If the WRITE bit in the BRMR is set, the breakpoint system wil
  l breakpoint on only writes.  If both the READ and WRITE bits
  in the BRMR are both set, the breakpoint will trigger on
  either reads or writes.
</p>

<p>The Breakpoint Mask Register (BRMR[0:3])is illustrated below:</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/csl/dbmr.png">
  <figcaption><b>Figure 30 - CON: KS10 Breakpoint Mask Register (BRMR[0:3])</b></figcaption>
</figure>

<p>The bit definitions of the Breakpoint Mask Register (BRMR[0:3])
  Definition is illustrated below:
</p>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 11 - CON: KS10 Breakpoint Mask Register (BRMR[0:3]) Definitions</b></th></tr>
  <thead>
    <col width="75">
    <col width="125">
    <col width="75">
    <col width="75">
    <col width="400">
    <tr align="center">
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <th colspan="2">Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td rowspan="15">0-13</td>
      <td rowspan="15">FLAGS</td>
      <td rowspan="15">R/W</td>
      <td colspan="2" align="left"><b>Flags</b></td>
    </tr>
    <tr align="center">
      <td>0</td>
      <td align="left">User Mode</td>
    </tr>
    <tr align="center">
      <td>1</td>
      <td align="left">Not used</td>
    </tr>
    <tr align="center">
      <td>2</td>
      <td align="left">Fetch Cycle</td>
    </tr>
    <tr align="center">
      <td>3</td>
      <td align="left">Read Cycle</td>
    </tr>
    <tr align="center">
      <td>4</td>
      <td align="left">Write Test Cycle</td>
    </tr>
    <tr align="center">
      <td>5</td>
      <td align="left">Write Cycle</td>
    </tr>
    <tr align="center">
      <td>6</td>
      <td align="left">Extended Cycle</td>
    </tr>
    <tr align="center">
      <td>7</td>
      <td align="left">Cache Enabled</td>
    </tr>
    <tr align="center">
      <td>8</td>
      <td align="left">Physical Address</td>
    </tr>
    <tr align="center">
      <td>9</td>
      <td align="left">PCXT</td>
    </tr>
    <tr align="center">
      <td>10</td>
      <td align="left">IO Cycle</td>
    </tr>
    <tr align="center">
      <td>11</td>
      <td align="left">IO Who Are You Cycle</td>
    </tr>
    <tr align="center">
      <td>12</td>
      <td align="left">IO Interrupt Cycle</td>
    </tr>
    <tr align="center">
      <td>13</td>
      <td align="left">IO Byte Cycle</td>
    </tr>
    <tr align="center">
      <td rowspan="16">14-35</td>
      <td rowspan="16">ADDRESS</td>
      <td rowspan="16">R/W</td>
      <td colspan="2" align="left">Address</td>
    </tr>
  </tbody>
</table>

<h3>6.1.13 CON: KS10 Instruction Trace Register (ITR)</h3>

<p>The Instruction Trace Register allows certain CPU registers to be
  stored as program execution occurs.
  As the program executes, the Program Counter (PC) and the Instruction
  Register (IR) is stored in the Trace Buffer when an instruction is
  executed.
</p>

<p>The Trace Buffer is a simple stack. When the most significant word
  (bits 0-15) of the Instruction Trace Register is read, the buffer
  state is updated.
</p>

<p>The Instruction Trace Register is defined below:</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/csl/itr.png">
  <figcaption><b>Figure 31 - CON: KS10 Instruction Trace Register (ITR)</b></figcaption>
</figure>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 12 - CON: KS10 Instruction Trace Register (ITR) Definitions</b></th></tr>
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="450">
    <tr align="center">
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>0</td>
      <td>CLR</td>
      <td>W</td>
      <td align="left">
        <p>Clear
        <p>Asserting CLR will reset the trace buffer. When this occurs,
          FULL is negated and EMPTY is asserted.</p>
        <p>Always read as zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>1</td>
      <td>FULL</td>
      <td>R</td>
      <td align="left">
        <p>Buffer Full</p>
        <p>Full is asserted when the buffer is full.</p>
        <p>Full is negated by asserting CLR.</p>
        <p>Writes ignored.</p>
      </td>
    </tr>
    <tr align="center">
      <td>2</td>
      <td>EMPTY</td>
      <td>R</td>
      <td align="left">
        <p>Buffer Empty</p>
        <p>Empty is asserted when the buffer is empty.</p>
        <p>Empty is asserted by asserting CLR.</p>
        <p>Writes ignored.</p>
      </td>
    </tr>
    <tr align="center">
      <td>3-7</td>
      <td>SIZE[4:0]</td>
      <td>R</td>
      <td align="left">
        <p>Buffer Size</p>
        <p>The trace buffer size is parameterized. The buffer size is fixed
          when the FPGA is built. This field reports the actual
          log2(buffer_size) as implemented in the FPGA. In other words, if
          the trace buffer size is 4096 entries, this field reports 12.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>8-9</td>
      <td>-</td>
      <td>R</td>
      <td align="left">
        <p>Reserved</p>
        <p>Writes ignored.</p>
        <p>Always read as zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>10-27</td>
      <td>PC[18:35]</td>
      <td>R</td>
      <td align="left">
        <p>Program Counter</p>
        <p>Writes ignored.</p>
        <p>The PC register contains the captured value Program Counter.</p>
      </td>
    </tr>
    <tr align="center">
      <td>28-63</td>
      <td>IR[0:35]</td>
      <td>R</td>
      <td align="left">
        <p>Instruction Register</p>
        <p>Writes ignored.</p>
        <p>The IR register contains the captured value of the Instruction Register.</p>
      </td>
    </tr>
  </tbody>
</table>

<h3>6.1.14 CON: PC and IR (PCIR) Registers</h3>

<p>Sometimes it's nice just to know what is happening and what code
  is executing.
  Typing a ^T on the CTY when the KS10 is executing will capture the
  PCIR register and print the captured, disassembled instruction on
  the CTY.
</p>

<p>The Program Counter and Instruction Register is defined below:</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/csl/pcir.png">
  <figcaption><b>Figure 32 - CON: KS10 Program Counter and Instruction Register (PCIR)</b></figcaption>
</figure>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 13 - CON: KS10 Program Counter and Instruction Register (PCIR) Definitions</b></th></tr>
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="450">
    <tr align="center">
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>0-9</td>
      <td>-</td>
      <td>R/W</td>
      <td align="left">
        <p>Reserved</p>
        <p>Writes ignored.</p>
        <p>Always read as zero.
      </td>
    </tr>
    <tr align="center">
      <td>10-27</td>
      <td>PC[18:35]</td>
      <td>R</td>
      <td align="left">
        <p>Program Counter</p>
        <p>Writes ignored.</p>
        <p>The PC register is loaded with the last value
          of the Program Counter.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>28-63</td>
      <td>IR[0:35]</td>
      <td>R</td>
      <td align="left">
        <p>Instruction Register</p>
        <p>The IR register is loaded with the last value of the
          Instruction Register.
        </p>
      </td>
    </tr>
  </tbody>
</table>

<h3>6.1.15 CON: MT Data Interface Register (MTDIR)</h3>

<p>This register is the interface between the Console Processor and
  the MT Tape Controller.
</p>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 14 - CON: MT Data Interface Register (MTDIR)</b></th></tr>
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="350">
    <tr align="center">
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <th colspan="2" align="left">Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>63</td>
      <td>READ</td>
      <td>R</td>
      <td colspan="2" align="left">
        <p>Tape Read Mode</p>
        <p>READ is deprecated and should be ignored.</p>
      </td>
    </tr>
    <tr align="center">
      <td>62</td>
      <td>STB</td>
      <td>R/W</td>
      <td colspan="2" align="left">
        <p>Strobe</p>
        <p>During read functions, the console processor will provide
          tape data from a file to the Tape Controller by asserting
          data onto the DATA bits and then asserting STB.
          Alternately STB and DATA can be asserted simultaneously in a
          single atomic 64-bit write operation, if that can be guaranteed.
          In this case, the Tape Controller automatically negates the
          STB signal once the data has been read.
          In read mode, the console processor cannot negate the STB
          signal once asserted.
        </p>
        <p>Note: Read functions include Read Forward, Read Reverse,
          Write Check Forward, and Write Check Reverse.
        </p>
        <p>During write functions, the Tape Controller will provide
          data to the console processor to write to a file, by asserting
          STB and asserting data on the DATA bits. When the console
          processor has read the data it should negate the STB signal.
          DATA should be ignored if STB is negated.
          In write mode, The console processor cannot assert STB.
        </p>
        <p>Note: The only write function is Write Forward.</p>
      </td>
    </tr>
    <tr align="center">
      <td>61</td>
      <td>INIT</td>
      <td>R</td>
      <td colspan="2" align="left">
        <p>Initialize</p>
        <p>INIT is deprecated and should be ignored.</p>
      </td>
    </tr>
    <tr align="center">
      <td>60</td>
      <td>READY</td>
      <td>R/W</td>
      <td colspan="2" align="left">
        <p>Ready</p>
        <p>The Tape Controller in the FPGA negates the READY bit to
          notify the console software to process a command.
          When the console software has completed the command,
          it asserts READY.
        </p>
        <p>Note: the console processor can only assert the READY bit.
          It cannot negate the READY bit.
        </p>
        <p>The MTDS[DRY] bit reflects the state of this bit.</p>
        <p>The MTCS1[GO] bit reflects the negated state of this bit.</p>
      </td>
    </tr>
    <tr align="center">
      <td>59</td>
      <td>INCFC</td>
      <td>W</td>
      <td colspan="2" align="left">
        <p>Increment Frame Counter</p>
        <p>The console processor should assert INCFC to notify the tape
          controller to increment the Frame Counter.
        </p>
        <p>The tape controller automatically negates the INCFC bit
          when the Frame Counter has been incremented.
        </p>
        <p>Negating the INCFC bit has no effect.</p>
        <p>Always read as zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>58-56</td>
      <td>SS[2:0]</td>
      <td>R</td>
      <td colspan="2" align="left">
        <p>Slave select</p>
        <p>Writes ignored.</p>
        <p>SS reflects the contents of the MTTC[SS] register.</p>
      </td>
    </tr>
    <tr align="center">
      <td>55-53</td>
      <td>DEN[2:0]</td>
      <td>R</td>
      <td colspan="2" align="left">
        <p>Density</p>
        <p>Writes ignored.</p>
        <p>DEN reflects the contents of the MTTC[DEN] register.</p>
      </td>
    </tr>
    <tr align="center">
      <td>52-48</td>
      <td>FUN[4:0]</td>
      <td>R</td>
      <td colspan="2" align="left">
        <p>Function</p>
        <p>Writes ignored.</p>
        <p>FUN reflects the contents of the MTCS1[FUN] register.</p>
      </td>
    </tr>
    <tr align="center">
      <td>47-44</td>
      <td>FMT[3:0]</td>
      <td>R</td>
      <td colspan="2" align="left">
        <p>Format</p>
        <p>Writes ignored.</p>
        <p>FMT reflects the contents of the MTTC[FMT] register.</p>
      </td>
    </tr>
    <tr align="center">
      <td>43</td>
      <td>WCZ</td>
      <td>R</td>
      <td colspan="2" align="left">
        <p>Word Count is Zero</p>
        <p>Writes ignored.</p>
        <p>WCZ is asserted when the contents of the Word Count Register
          is zero.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>42</td>
      <td>FCZ</td>
      <td>W</td>
      <td colspan="2" align="left">
        <p>Frame Count is Zero</p>
        <p>Writes ignored.</p>
        <p>FCZ is asserted when the contents of the Frame Count Register is zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>41</td>
      <td>SETBOT</td>
      <td>W</td>
      <td colspan="2" align="left">
        <p>Set Beginning-of-Tape</p>
        <p>When SETBOT is asserted, the Beginning-of-Tape indication (MTDS[BOT]) will be asserted.</p>
        <p>Negating the SETBOT bit has no effect.</p>
        <p>Always read as zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>40</td>
      <td>CLRBOT</td>
      <td>W</td>
      <td colspan="2" align="left">
        <p>Clear Beginning-of-Tape</p>
        <p>When CLRBOT is asserted, the Beginning-of-Tape indication (MTDS[BOT]) will be negated.</p>
        <p>Negating the CLRBOT bit has no effect.</p>
        <p>Always read as zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>39</td>
      <td>SETEOT</td>
      <td>W</td>
      <td colspan="2" align="left">
        <p>Set End-of-Tape</p>
        <p>When SETEOT is asserted, the End-of-Tape indication (MTDS[EOT]) will be asserted.</p>
        <p>Negating the SETEOT bit has no effect.</p>
        <p>Always read as zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>38</td>
      <td>CLREOT</td>
      <td>W</td>
      <td colspan="2" align="left">
        <p>Clear End-of-Tape</p>
        <p>When CLREOT is asserted, the End-of-Tape indication (MTDS[EOT]) will be negated.</p>
        <p>Negating the CLREOT bit has no effect.</p>
        <p>Always read as zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>37</td>
      <td>SETTM</td>
      <td>W</td>
      <td colspan="2" align="left">
        <p>Set Tape Mark</p>
        <p>When SETTM is asserted, the Tape Mark indication (MTDS[TM]) will be asserted.</p>
        <p>Negating the SETTM bit has no effect.</p>
        <p>Always read as zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>36</td>
      <td>CLRTM</td>
      <td>W</td>
      <td colspan="2" align="left">
        <p>Clear Tape Mark</p>
        <p>When CLRTM is asserted, the Tape Mark indication (MTDS[TM]) will be negated.</p>
        <p>Negating the CLRTM bit has no effect.</p>
        <p>Always read as zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>35-0</td>
      <td>DATA[0:35]</td>
      <td>R/W</td>
      <td colspan="2" align="left">
        <p>Tape Data</p>
        <p>See operation of the STB bit above for a description of how to read and write to the DATA bits.</p>
        <p>During read operations, DATA is write-only. During write operations, DATA is read-only.</p>
        <p>The console processor performs all of the tape formatting which involves translating bytes on the tape into 36-bit PDP-10 words
          and vice-versa. The console processor supports the same formats that the DEC TM03 supports.</p>
        <p>Note: There is an endian swap in this register.</p>
      </td>
    </tr>
  </tbody>
</table>

<h3>6.1.16 CON: MT Debug Register (MTDEBUG)</h3>

<p>The MT Debug Register is a register that is not present on a DEC KS10.
  It is present only to facilitate debugging the KS10 FPGA MT Tape Controller.
</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/csl/mtdebug.png">
  <figcaption><b>Figure 33 - CON: MT Debug Register (MTDEBUG)</b></figcaption>
</figure>

<p>The bit definitions of the MT Debug Register is defined below.</p>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 15 - CON: MT Debug Register (MTDEBUG) Definitions</b></th></tr>
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="450">
    <tr align="center">
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>0-7</td>
      <td>STATE</td>
      <td>R</td>
      <td align="left">
        <p>Tape Controller State Machine State</p>
        <p>STATE contains the current state of the Tape Controller
          State Machine.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>8-15</td>
      <td>-</td>
      <td>R</td>
      <td align="left">Reserved</td>
    </tr>
    <tr align="center">
      <td>16-23</td>
      <td>-</td>
      <td>R</td>
      <td align="left">Reserved</td>
    </tr>
    <tr align="center">
      <td>24-31</td>
      <td>-</td>
      <td>R</td>
      <td align="left">Reserved</td>
    </tr>
    <tr align="center">
      <td>32-47</td>
      <td>WRCNT</td>
      <td>R</td>
      <td align="left">
        <p>Number of Tape Writes</p>
        <p>This is a 16-bit counter that is incremented on each write
          operation.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>48-63</td>
      <td>RDCNT</td>
      <td>R</td>
      <td align="left">
        <p>Number of Tape Reads</p>
        <p>This is a 16-bit counter that is incremented on each read
          operation.
        </p>
      </td>
    </tr>
  </tbody>
</table>

<h3>6.1.17 CON: RP Debug Register (RPDEBUG)</h3>

<p>The RP Debug Register is a register that is not present on a DEC KS10.
  It ispresent only to facilitate debugging the KS10 FPGA RP Disk Controller.
  The FPGA design makes it difficult to probe inside the RP06 controllers
  to get status.
  This register also provides Disk Drive blinking lights.
</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/csl/rpdebug.png">
  <figcaption><b>Figure 34 - CON: RP Debug Register (RPDEBUG)</b></figcaption>
</figure>

<p>The bit definitions of the RP Debug Register is defined below.</p>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 16 - CON: RP Debug Register (RPDEBUG) Definitions</b></th></tr>
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="450">
    <tr align="center">
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>0-7</td>
      <td>STATE</td>
      <td>R</td>
      <td align="left">
        <p>SDHC Card State Machine State</p>
        <p>STATE contains the current state of the State Machine that
          manages the interface to the SD Card.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>8-15</td>
      <td>ERRNUM</td>
      <td>R</td>
      <td align="left">
        <p>Error Number</p>
        <p>When the State Machine detects an issue with the SD Card
          interface, the State Machine records ERRNUM which uniquely
          describes the circumstances of the failure.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>16-23</td>
      <td>ERRVAL</td>
      <td>R</td>
      <td align="left">
        <p>Error Value</p>
        <p>When the State Machine detects an unexpected or incorrect
          response from the SD Card, the State Machine records response
          of the SD Card in ERRVAL.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>24</td>
      <td>DISK0</td>
      <td>R</td>
      <td align="left">Disk 0 Activity LED</td>
    </tr>
    <tr align="center">
      <td>25</td>
      <td>DISK1</td>
      <td>R</td>
      <td align="left">Disk 1 Activity LED</td>
    </tr>
    <tr align="center">
      <td>26</td>
      <td>DISK2</td>
      <td>R</td>
      <td align="left">Disk 2 Activity LED</td>
    </tr>
    <tr align="center">
      <td>27</td>
      <td>DISK3</td>
      <td>R</td>
      <td align="left">Disk 3 Activity LED</td>
    </tr>
    <tr align="center">
      <td>28</td>
      <td>DISK4</td>
      <td>R</td>
      <td align="left">Disk 4 Activity LED</td>
    </tr>
    <tr align="center">
      <td>29</td>
      <td>DISK5</td>
      <td>R</td>
      <td align="left">Disk 5 Activity LED</td>
    </tr>
    <tr align="center">
      <td>30</td>
      <td>DISK6</td>
      <td>R</td>
      <td align="left">Disk 6 Activity LED</td>
    </tr>
    <tr align="center">
      <td>31</td>
      <td>DISK7</td>
      <td>R</td>
      <td align="left">Disk 7 Activity LED</td>
    </tr>
    <tr align="center">
      <td>32-47</td>
      <td>WRCNT</td>
      <td>R</td>
      <td align="left">
        <p>Number of Disk Writes</p>
        <p>This is a 16-bit counter that is incremented on each write
          operation.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>48-63</td>
      <td>RDCNT</td>
      <td>R</td>
      <td align="left">
        <p>Number of Disk Reads</p>
        <p>This is a 16-bit counter that is incremented on each read
          operation.
        </p>
      </td>
    </tr>
  </tbody>
</table>

<h3>6.1.18 CON: KS10 Firmware Version Register (FVR)</h3>

<p>The Firmware Version Register is used for basic diagnostics and
  to allow the console to print the firmware revision of the FPGA.
</p>

<p>One of the first tests that the console will perform is to attempt
  to read the contents of the Firmware Version Register from the FPGA.
  If the result is not consistent with the expected results, the
  console will print an error message and not attempt to boot the
  KS10 processor.
</p>

<p>This test verifies that the FPGA is programmed and that there is
  a working bus connection between the console microcontroller and
  the FPGA.
</p>

<p>The format of the Firmware Version Register is summarized below.</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/csl/fvr.png">
  <figcaption><b>Figure 35 - CON: KS10 Firmware Version Register (FVR)</b></figcaption>
</figure>

<p>The bit definitions of the Firmware Version Register is defined below.</p>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 17 - CON: KS10 Firmware Version Register (FVR) Definitions</b></th></tr>
  <thead>
    <col width="75">
    <col width="75">
    <col width="75">
    <col width="75">
    <col width="450">
    <tr align="center">
      <th>Byte</th>
      <th>Value</th>
      <th>ASCII</th>
      <th>R/W</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>0</td>
      <td>0x52</td>
      <td>'R'</td>
      <td>R</td>
      <td align="left">Always 'R'</td>
    </tr>
    <tr align="center">
      <td>1</td>
      <td>0x45</td>
      <td>'E'</td>
      <td>R</td>
      <td align="left">Always 'E'</td>
    </tr>
    <tr align="center">
      <td>2</td>
      <td>0x56</td>
      <td>'V'</td>
      <td>R</td>
      <td align="left">Always 'V'</td>
    </tr>
    <tr align="center">
      <td>3</td>
      <td>*</td>
      <td>*</td>
      <td>R</td>
      <td align="left">Major Revision MS Byte</td>
    </tr>
    <tr align="center">
      <td>4</td>
      <td>*</td>
      <td>*</td>
      <td>R</td>
      <td align="left">Major Revision LS Byte</td>
    </tr>
    <tr align="center">
      <td>5</td>
      <td>0x2e</td>
      <td>'.'</td>
      <td>R</td>
      <td align="left">Always '.'</td>
    </tr>
    <tr align="center">
      <td>6</td>
      <td>*</td>
      <td>*</td>
      <td>R</td>
      <td align="left">Minor Revision MS Byte</td>
    </tr>
    <tr align="center">
      <td>7</td>
      <td>*</td>
      <td>*</td>
      <td>R</td>
      <td align="left">Minor Revision LS Byte</td>
    </tr>
    <tr align="center">
      <td colspan="5" align="left">
        <p>* Contents depend of firmware revision which is built into the
          firmware.
        </p>
        <p>When printed, the firmware version register looks something
          like "REV23.45"
        </p>
      </td>
    </tr>
  </tbody>
</table>

<h2>6.2 CON: KS10 Control Interface</h2>

<p>This section describes the signals that are generated by the Console
  Microcontroller that control the operation of the KS10.
</p>

<p>The <code>RUN</code> bit, the <code>CONT</code> bit, and the
  <code>EXEC</code> bit control the KS10 operation as illustrated below:
</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/csl/ks10_ctrl.png">
  <figcaption><b>Figure 36 - CON: KS10 Control State Diagram</b></figcaption>
</figure>

<p>When in the <code>HALT State</code>, the table below enumerates the
  types of operations that the KS10 will perform when the control bits
  are set in the various states.
</p>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 18 - CON: KS10 Control Interface</b></th></tr>
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="450">
    <tr align="center">
      <th>CONT</th>
      <th>EXEC</th>
      <th>RUN</th>
      <th>Operation</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>0</td>
      <td>X</td>
      <td>X</td>
      <td align="left">Remain in HALT State.</td>
    </tr>
    <tr align="center">
      <td>1</td>
      <td>0</td>
      <td>0</td>
      <td align="left">Execute the single instruction at current PC
        (i.e., single step).
      </td>
    </tr>
    <tr align="center">
      <td>1</td>
      <td>0</td>
      <td>1</td>
      <td align="left">Continue execution at current PC.</td>
    </tr>
    <tr align="center">
      <td>1</td>
      <td>1</td>
      <td>0</td>
      <td align="left">Execute the single instruction in the
        Console Instruction Register.
      </td>
    </tr>
    <tr align="center">
      <td>1</td>
      <td>1</td>
      <td>1</td>
      <td align="left">Begin execution with the instruction in the
        Console Instruction Register.
      </td>
    </tr>
  </tbody>
</table>

<p>The operation of these bits is also detailed in the following sections.</p>

<h3>6.2.1 CON: The RUN bit</h3>

<p>The <code>RUN</code> bit controls whether the KS10 is in the
  <code>RUN State</code> or <code>HALT State</code>.
</p>

<p>Setting the <code>RUN</code> bit will allow the KS10 to execute one or
  more instructions.
  The RUN bit is examined by the microcode at the end of each instruction.
</p>

<p>When the <code>RUN</code> bit is asserted, the KS10 will execute the
  next instruction.
</p>

<p>When the <code>RUN</code> bit is cleared, the KS10 will finish the
  current instruction and enter the <code>Halt State</code>.
</p>

<h3>6.2.2 CON: The CONT bit</h3>

<p>When the KS10 is in the <code>HALT State</code>, setting the
  <code>CONT</code> bit will cause the KS10 to exit the
  <code>HALT State</code> and execute at least one instruction.
  At the end of that instruction, the <code>RUN</code> bit is examined.
</p>

<p>If the <code>RUN</code> bit is asserted, the KS10 will continue
  to execute instructions.
</p>

<p>If the <code>RUN</code> bit is negated, the KS10 will re-enter the
  <code>HALT State</code> - essentially single-stepping the processor.
</p>

<h3>6.2.3 CON: The EXEC bit</h3>

<p>When the KS10 is in the <code>HALT State</code>, setting the
  <code>CONT</code> bit and <code>EXEC</code> bit will cause the
  KS10 to exit the <code>HALT State</code> and execute the
  instruction in the Console Instruction Register (CIR).
  At the end of that instruction, the <code>RUN</code> bit is
  examined.
</p>

<p>If the <code>RUN</code> bit is asserted, the KS10 will continue
  to execute instructions.
  This technique is used by the Console at startup to cause the KS10
  to begin executing the boot loader or diagnostic program at a specific
  address.
  In this case, a JRST instruction which performs a jump to the starting
  address of the boot loader is placed into the Console Instruction Register.
</p>

<p>If the <code>RUN</code> bit is negated, the KS10 will re-enter the
  <code>HALT State</code> - essentially executing the single instruction
  in the   Console Instruction Register (CIR).
</p>

<h2>6.3 CON: KS10 Console Communications Area</h2>

<p>The Console Communications Area is a region of KS10 memory that is
  accessible by both the KS10 and the Console Processor.
  This memory is used to communicate between the two devices.
</p>

<p>Most of the information in this section is not very well documented.
  It has mostly been obtained by reading the monitor source code and
  reading the I8080 "microcode".
</p>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 19 - CON: KS10 Console Communications Area</b></th></tr>
  <thead>
    <col width="100">
    <col width="200">
    <col width="450">
    <tr align="center">
      <th>Address</th>
      <th>Value</th>
      <th>Summary</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>000030</td>
      <td>000000_000000</td>
      <td align="left">
        <p><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Console-Interface#halt-switch">Halt Switch</a></p>
        <p>The Halt Switch memory location is used by the console processor
          to shutdown or restart the monitor program.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>000031</td>
      <td>003740_000000</td>
      <td align="left">
        <p><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Console-Interface#keep-alive">Keep Alive</a></p>
        <p>The Keep Alive memory location is used by the console processor
          to periodically check the status of the monitor program executing
          in the KS10 and take action (reboot) if necessary.
          The console processor can also interact with the monitor program
          at startup so that the reason for the reboot is captured in the
          log files.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>000032</td>
      <td></td>
      <td align="left">
        <p><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Console-Interface#cty-input-word">CTY Input Word</a></p>
        <p>This memory location contains the CTY Input Word.
          This is used to send characters from the console processor to
          the KS10.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>000033</td>
      <td></td>
      <td align="left">
        <p><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Console-Interface#cty-output-word">CTY Output Word</a></p>
        <p>This memory location contains the CTY Output Word.
          This is used by the KS10 to send characters to the console
          processor.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>000034</td>
      <td></td>
      <td align="left">
        <p><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Console-Interface#klinik-input-word">KLINIK Input Word</a>
        <p>KLINIK Input Word. KLINIK is not implemented.</p>
      </td>
    </tr>
    <tr align="center">
      <td>000035</td>
      <td></td>
      <td align="left">
        <p><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Console-Interface#klinik-output-word">KLINIK Output Word</a></p>
        <p>KLINIK Output Word. KLINIK is not implemented.</p></td>
    </tr>
    <tr align="center">
      <td>000036</td>
      <td align="left">
        <p>RP Disk: 1776700</p>
        <p>MT Tape: 3772440</p>
      </td>
      <td align="left">
        <p><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Console-Interface#rh11-address">RH11 Address</a></p>
        <p>This memory location contains to address of the RH11 Massbus
          Controller for the boot device. The RH11 address includes
          the UBA number.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>000037</td>
      <td></td>
      <td align="left">
        <p><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Console-Interface#unit-number">Unit Number</a></p>
        <p>This memory location contains the unit number of the boot device.</p>
      </td>
    </tr>
    <tr align="center">
      <td>000040</td>
      <td>000000_002000</td>
      <td align="left">
        <p><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Console-Interface#magtape-parameters">Magtape Parameters</a></p>
        <p>This memory location contains the magtape parameters of the
          boot device. The contents of this memory location is used to
          set the MT Tape Control Register (MTTC) if the boot device is
          a magtape.
          If the boot device is a disk drive, this parameter is ignored.
        </p>
      </td>
    </tr>
  </tbody>
</table>

<h3>6.3.1 CON: KS10 Halt Switch</h3>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 20 - CON: KS10 Halt Switch (KS10 Memory Address 000030)</b></th></tr>
  <thead>
    <col width="100">
    <col width="150">
    <col width="500">
    <tr align="center">
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>0-35</td>
      <td>HALT</td>
      <td align="left">
        <p>Halt Switch</p>
        <p>This register is initialized to zero at startup.
          The console processor can request that the monitor shut itself
          down by storing a non-zero value to this location.
          If the value written is the base address of the RH11 disk
          controller (01776700) the monitor will reboot.
        </p>
      </td>
    </tr>
  </tbody>
</table>

<h3>6.3.2 CON: KS10 Keep Alive Word</h3>

<p>The Keep Alive Word bits-fields are aligned on bytes because of the
  i8080 interface. The i8080 has a 32-bit interface to this 36-bit memory
  location. The bits are organized into bytes as follows:
<ul>
  <li>Bits 0-3 are not accessed by the i8080.</li>
  <li>Bits 4-11 (Byte 0) are configuration bits.</li>
  <li>Bits 12-19 (Byte 1) are also configuration bits.</li>
  <li>Bits 20-27 (Byte 2) is the keep alive byte.</li>
  <li>Bits 28-35 (Byte 3) are the "Why reload?" bits.</li>
</ul>
</p>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 21 - CON: KS10 Keep Alive Word (KS10 Memory Address 000031)</b></th></tr>
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="450">
    <tr align="center">
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th>Byte</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>0-3</td>
      <td>-</td>
      <td>-</td>
      <td align="left">
        This part of the Keep Alive Word is not accessible by the 8080
        and is not used.
      </td>
    </tr>
    <tr align="center">
      <td>4</td>
      <td>KSRLD</td>
      <td rowspan="8">
        <p>Byte 0</p>
        <p>Configuration</p>
      </td>
      <td align="left">
        <p>Reload Request</p>
        <p>The KS10 asserts this bit to ask the console processor to
          reload the KS10.
        </p>
        <p>When this occurs, the console processor will:
          <ul>
            <li>negate KSRLD, and</li>
            <li>negate KPACT, and</li>
            <li>negate KPALIV, and</li>
            <li>negate bits 28-35, and</li>
            <li>assert FORREL.</li>
          </ul>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>5</td>
      <td>KPACT</td>
      <td align="left">
        <p>Keep Alive Active</p>
        <p>The console processor will reload the KS10 if this is
          asserted and KPALIV does not change.
        </p>
        <p>The KS10 increments the KPALIV field every second and the
          console processor periodically checks the KPALIV bits.
          If the console processor does not detect a change in the
          KPALIV field after 15 seconds, the console processor
          will reboot the KS10.
        </p>
        <p>When this occurs, the console processor will:
          <ul>
            <li>negate bits 28-35, and</li>
            <li>assert KEPFAL.</li>
          </ul>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>6</td>
      <td>KLACT</td>
      <td align="left">
        <p>KLINIK Active</p>
        <p>KLINIK is not implemented.</p>
      </td>
    </tr>
    <tr align="center">
      <td>7</td>
      <td>PAREN</td>
      <td align="left">
        <p>Memory Parity Error Detect Enabled</p>
        <p>The console processor normally sets PAREN at startup.
          The KS10 FPGA doesn't implement parity so this has no effect.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>8</td>
      <td>CRMPAR</td>
      <td align="left">
        <p>CRAM Parity Error Detect Enabled</p>
        <p>The console processor normally sets CRMPAR at startup.
          The KS10 FPGA doesn't implement parity so this has no effect.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>9</td>
      <td>DRMPAR</td>
      <td align="left">
        <p>DRAM Parity Error Detect Enabled</p>
        <p>The console processor normally sets DRMPAR at startup.
          The KS10 FPGA doesn't implement parity so this has no effect.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>10</td>
      <td>CASHEN</td>
      <td align="left">
        <p>Cache Enabled</p>
        <p>The console processor normally sets CASHEN at startup.</p>
      </td>
    </tr>
    <tr align="center">
      <td>11</td>
      <td>MILSEN</td>
      <td align="left">
        <p>1 Millisecond Timer Enabled</p>
        <p>The console processor normally sets MILSEN at startup.</p>
      </td>
    </tr>
    <tr align="center">
      <td>12</td>
      <td>TRPENA</td>
      <td rowspan="3">
        <p>Byte 1</p>
        <p>Configuration</p>
      </td>
      <td align="left">
        <p>Traps Enabled</p>
        <p>The console processor normally sets TRPENA at startup.</p>
      </td>
    </tr>
    <tr align="center">
      <td>13</td>
      <td>MFGMOD</td>
      <td align="left">
        <p>Manufacturing Mode</p>
        <p>The console processor always sets this to zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>14-19</td>
      <td>-</td>
      <td align="left">
        <p>Reserved</p>
        <p>Reserved bits should be set to zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>20-27</td>
      <td>KPALIV</td>
      <td>
        <p>Byte 2</p>
        <p>Keep alive byte</p>
      </td>
      <td align="left">
        <p>Keep Alive</p>
        <p>When operating properly, the KS10 increments KPALIV every second.
          See description of KPACT above for more information.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>28-32</td>
      <td>-</td>
      <td rowspan="5">
        <p>Byte 3</p>
        <p>Why reload?</p>
      </td>
      <td align="left">
        <p>Reserved</p>
        <p>Reserved bits should be set to zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>32</td>
      <td>AUTOBT</td>
      <td align="left">
        <p>Auto boot</p>
        <p>AUTOBT is asserted by the console processor at startup or
          when the boot switch is activated.
          The monitor uses this bit to log why the startup is occurring.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>33</td>
      <td>PWRFAL</td>
      <td align="left">
        <p>Power Fail Restart</p>
        <p>PWRFAL is asserted by the console processor before a startup
          that was caused by a power failure.
          The monitor uses this bit to log why the startup is occurring.
        </p>
        <p>The KS10 FPGA doesn't implement power fail.</p>
        <p>It looks like the KS10 didn't support power fail either.
          The comments for the Version 5.2 I8080 microcode states:
        </p>
        <b>(5.2G) THIS CODE WAS FOR HANDLING POWER FAIL RESTART WITH BATTERY
          BACKUP. SINCE THERE IS NO BATTERY BACKUP ANY MORE, IT IS TAKEN OUT.
        </b>
      </td>
    </tr>
    <tr align="center">
      <td>34</td>
      <td>FORREL</td>
      <td align="left">
        <p>Forced Reload</p>
        <p>FORREL is asserted by the console processor before a startup
          that was caused by a reload request.
          The monitor uses this bit to log why the startup is occurring.
        </p>
        <p>The misnomer "Forced Reload" is inconsistently applied to this bit.</p>
      </td>
    </tr>
    <tr align="center">
      <td>35</td>
      <td>KEPFAL</td>
      <td align="left">
        <p>Keep alive failure</p>
        <p>KEPFAL is asserted by the console processor before a startup
          that was caused by a keep-alive failure.
          The monitor uses this bit to log why the startup is occurring.
        </p>
      </td>
    </tr>
  </tbody>
</table>

<h3>6.3.3 CON: KS10 CTY Input Word</h3>

<p>The CTY input protocol uses KS10 memory location 000032 to transfer
  the CTY character plus a 1-bit flag (Valid) from the Console Processor
  to the KS10.
</p>

<p>This is illustrated below:</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/csl/ctyin.png">
  <figcaption><b>Figure 37 - CON: KS10 CTY Input Word (KS10 Memory Address 000032)</b></figcaption>
</figure>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 22 - CON: KS10 CTY Output Word (KS10 Memory Address 000032)</b></th></tr>
  <thead>
    <col width="100">
    <col width="150">
    <col width="500">
    <tr align="center">
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>0-26</td>
      <td>Reserved</td>
      <td align="left">Ignored for reads and writes.</td>
    </tr>
    <tr align="center">
      <td>27</td>
      <td>VALID</td>
      <td align="left">
        <p>Asserted by Console Processor when character is available for the KS10 to read.</p>
        <p>Cleared by the KS10 after the character has been read.</p>
      </td>
    </tr>
    <tr align="center">
      <td>28-35</td>
      <td>CTY Character</td>
      <td align="left">
        <p>ASCII Character.</p>
        <p>Asserted by Console Processor when character is available for the KS10 to read.
          Cleared by the KS10 after the character has been read.
        </p>
      </td>
    </tr>
  </tbody>
</table>

<p>The procedure from transferring a character from the Console Processor
  to the KS10 is as follows:
  <ol>
    <li>The Console Processor verifies that there is no character already
      in the buffer to the KS10 by checking the VALID bit of location 000032.
      If the VALID bit it is still set, the Console Processor should wait
      until later.
    </li>
    <li>The Console Processor places a character with the VALID bit set
      in memory location 0000032.
    </li>
    <li>The Console Processor Interrupts the KS10 by setting the
      KS10_INTR bit in the Console Control/Status Register.
    </li>
  </ol>
</p>

<p>The CTY Input Word should be initialized to zero by the Console Processor
  before starting the KS10.
</p>

<h3>6.3.4 CON: KS10 CTY Output Word</h3>

<p>The CTY output protocol uses KS10 memory location 000033 to transfer
  the CTY character plus a 1-bit flag (Valid) from the KS10 to the
  Console Processor.
</p>

<p>This is illustrated below:</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/csl/ctyout.png">
  <figcaption><b>Figure 38 - CON: KS10 CTY Output Word (KS10 Memory Address 000033)</b></figcaption>
</figure>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 23 - CON: KS10 CTY Output Word (KS10 Memory Address 000032)</b></th></tr>
  <thead>
    <col width="100">
    <col width="150">
    <col width="500">
    <tr align="center">
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>0-26</td>
      <td>Reserved</td>
      <td align="left">Ignored for reads and writes.</td>
    </tr>
    <tr align="center">
      <td>27</td>
      <td>VALID</td>
      <td align="left">
        <p>Asserted by KS10 when character is available for the Console
          to read.
        </p>
        <p>Cleared by the Console after the character has been read.</p>
      </td>
    </tr>
    <tr align="center">
      <td>28-35</td>
      <td>CTY Character</td>
      <td align="left">
        <p>ASCII Character.</p>
        <p>Asserted by KS10 when character is available for the Console
          to read.
        </p>
        <p>Cleared by the Console after the character has been read.</p>
      </td>
    </tr>
  </tbody>
</table>

<p>The procedure for transferring a character from the KS10 to the
  Console is a follows:
  <ol>
    <li>The KS10 places a character with the VALID bit set in memory
      location 0000032.
    </li>
    <li>The KS10 interrupts the Console Processor.</li>
    <li>The Console Processor is interrupted.</li>
    <li>If the VALID bit is asserted, the Console Processor extracts the
      character from location 000032 bits 28-35 and outputs the character
      on the CTY serial output port.
      If the VALID bit is negated, the interrupt function should not
      process a character from the KS10.
      Note: the interrupt may indicate that another character should be
      transferred to the KS10.
    </li>
    <li>The Console Processor zeros location 000032. This zeros the
      VALID bit.
    </li>
    <li>The Console Processor Interrupts the KS10 by setting the
      KS10_INTR bit in the Console Control/Status Register.
    </li>
  </ol>
</p>

<p>The CTY Output Word should be initialized to zero by the Console
  Processor before starting the KS10.
</p>

<h3>6.3.5 CON: KS10 KLINIK Input Word</h3>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 24 - CON: KS10 KLINIK Input Word (KS10 Memory Address 000034)</b></th></tr>
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="450">
    <tr align="center">
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th colspan="2">Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>0-25</td>
      <td>Reserved</td>
      <td colspan="2" align="left">Ignored for reads and writes.</td>
    </tr>
    <tr align="center">
      <td rowspan="6">26-27</td>
      <td rowspan="6">KLCHR</td>
      <td colspan="2" align="left">Meaning:
    </tr>
    <td><b>KLCHR[1:0]</b></td>
    <td><b>Description</b></td>
    <tr align="center">
      <td>0</td>
      <td align="left">Nothing</td>
    </tr>
    <tr align="center">
      <td>1</td>
      <td align="left">Character Available</td>
    </tr>
    <tr align="center">
      <td>2</td>
      <td align="left">KLINIK Initialized</td>
    </tr>
    <tr align="center">
      <td>3</td>
      <td align="left">Carrier Lost</td>
    </tr>
    <tr align="center">
      <td>28-35</td>
      <td>KLIICH</td>
      <td colspan="2" align="left">KLINIK character (ASCII).</td>
    </tr>
  </tbody>
</table>

<h3>6.3.6 CON: KS10 KLINIK Output Word</h3>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 25 - CON: KS10 KLINIK Output Word (KS10 Memory Address 000035)</b></th></tr>
  <thead>
    <col width="100">
    <col width="100">
    <col width="550">
    <tr align="center">
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>0-25</td>
      <td>Reserved</td>
      <td align="left">Ignored for reads and writes.</td>
    </tr>
    <tr align="center">
      <td>26</td>
      <td>KLHUP</td>
      <td align="left">KLINIK hang-up request</td>
    </tr>
    <tr align="center">
      <td>27</td>
      <td>VALID</td>
      <td align="left">KLINIK character available</td>
    </tr>
    <tr align="center">
      <td>28-35</td>
      <td>KLIICH</td>
      <td align="left">KLINIK character (ASCII).</td>
    </tr>
  </tbody>
</table>

<h3>6.3.7 CON: KS10 Boot RH11 Address</h3>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 26 - CON: KS10 Boot RH11 Address Word (KS10 Memory Address 000036)</b></th></tr>
  <thead>
    <col width="100">
    <col width="100">
    <col width="550">
    <tr align="center">
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>0-13</td>
      <td>Reserved</td>
      <td align="left">Ignored for reads and writes.</td>
    </tr>
    <tr align="center">
      <td>14-35</td>
      <td>ADDR</td>
      <td align="left">RH11 Base Address (including UBA).</td>
    </tr>
  </tbody>
</table>

<h3>6.3.8 CON: KS10 Boot Unit Number</h3>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 27 - CON: KS10 Boot Unit Number (KS10 Memory Address 000037)</b></th></tr>
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="450">
    <tr align="center">
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th colspan="2">Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>0-32</td>
      <td>Reserved</td>
      <td colspan="2" align="left">Ignored for reads and writes.</td>
    </tr>
    <tr align="center">
      <td rowspan="10">33-35</td>
      <td rowspan="10">UNIT</td>
      <td colspan="2" align="left">Unit Select</td>
    </tr>
    <tr align="center">
      <td><b>UNIT[2:0]</b></td>
      <td><b>Description</b></td>
    </tr>
    <tr align="center">
      <td>0</td>
      <td align="left">Device 0.</td>
    </tr>
    <tr align="center">
      <td>1</td>
      <td align="left">Device 1.</td>
    </tr>
    <tr align="center">
      <td>2</td>
      <td align="left">Device 2.</td>
    </tr align="left">
    <tr align="center">
      <td>3</td>
      <td align="left">Device 3.</td>
    </tr>
    <tr align="center">
      <td>4</td>
      <td align="left">Device 4.</td>
    </tr>
    <tr align="center">
      <td>5</td>
      <td align="left">Device 5.</td>
    </tr>
    <tr align="center">
      <td>6</td>
      <td align="left">Device 6.</td>
    </tr>
    <tr align="center">
      <td>7</td>
      <td align="left">Device 7.</td>
    </tr>
  </tbody>
</table>

<h3>6.3.9 CON: Magtape Parameters</h3>

<p>This 36-bit parameter gets copied (right justified) to a 16-bit
  Magtape Tape Control (MTTC) Register.
  It allows the operator to set the Tape Format, Tape Density, and Tape
  Transport (Slave Unit).
</p>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 28 - CON: KS10 Boot Magtape Parameter Word (KS10 Memory Address 000040)</b></th></tr>
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="450">
    <tr>
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th colspan="2">Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>0-24</td>
      <td>-</td>
      <td colspan="2" align="left">
        <p>Reserved</p>
        <p>Ignored.</p>
      </td>
    </tr>
    <tr align="center">
      <td rowspan="10">25-27</td>
      <td rowspan="10">DEN[2:0]</td>
      <td colspan="2" align="left">Density Select</td>
    </tr>
    <tr align="center">
      <td><b>DEN[2:0]</b></td>
      <td align="left"><b>Description</b></td>
    </tr>
    <tr align="center">
      <td>0</td>
      <td align="left">Format Unknown.</td>
    </tr>
    <tr align="center">
      <td>1</td>
      <td align="left">800 BPI NRZ.</td>
    </tr>
    <tr align="center">
      <td>2</td>
      <td align="left">Format Unknown.</td>
    </tr>
    <tr align="center">
      <td>3</td>
      <td align="left">800 BPI NRZ.</td>
    </tr>
    <tr align="center">
      <td>4</td>
      <td align="left">1600 BPI PE.</td>
    </tr>
    <tr align="center">
      <td>5</td>
      <td align="left">Format Unknown.</td>
    </tr>
    <tr align="center">
      <td>6</td>
      <td align="left">Format Unknown.</td>
    </tr>
    <tr align="center">
      <td>7</td>
      <td align="left">Format Unknown.</td>
    </tr>
    <tr align="center">
      <td rowspan="8">28-31</td>
      <td rowspan="8">FMT[3:0]</td>
      <td colspan="2" align="left">Format Select</td>
    </tr>
    <tr align="center">
      <td><b>FMT[3:0]<br>(decimal)</b></td>
      <td><b>Description</b></td>
    </tr>
    <tr align="center">
      <td>0</td>
      <td align="left" align="left">
        <p>PDP-10 Core Dump</p>
        <p>4x 8-bit characters plus 1x 4-bit character.</p>
      </td>
    </tr>
    <tr align="center">
      <td>1</td>
      <td align="left">
        <p>PDP-15 Core Dump</p>
        <p>3x 6-bit characters.</p>
      </td>
    </tr>
    <tr align="center">
      <td>3</td>
      <td align="left">
        <p>PDP-10 Normal</p>
        <p>4x 8-bit characters.</p>
      </td>
    </tr>
    <tr align="center">
      <td>12</td>
      <td align="left">
        <p>PDP-11 Normal</p>
        <p>2x 8-bit characters.</p>
      </td>
    </tr>
    <tr align="center">
      <td>13</td>
      <td align="left">
        <p>PDP-11 Core Dump</p>
        <p>4x 4-bit characters.</p>
      </td>
    </tr>
    <tr align="center">
      <td>14</td>
      <td align="left">
        <p>PDP-15 Normal</p>
        <p>2x 8-bit characters.</p>
      </td>
    </tr>
    <tr align="center">
      <td>32</td>
      <td>-</td>
      <td colspan="2" align="left">
        <p>Reserved</p>
        <p>Ignored.</p>
      </td>
    </tr>
    <tr align="center">
      <td>33-35</td>
      <td>SS[2:0]</td>
      <td colspan="2" align="left">
        <p>Slave Select</p>
        <p>Specifies the unit number of the tape transport.</p>
      </td>
    </tr>
  </tbody>
</table>

<h2>6.4 CON: Console Status</h2>

<p>The Console Interface is stable with no known deficiencies.</p>

<p>The diagnostic status of the KS10 Console Interface is summarized below:</p>

<pre>
                           DIAGNOSTIC                            Result
---------------------------------------------------------------- ------
DSLTA   DECSYSTEM 2020 TELETYPE TEST . . . . . . . . . . . . . . <span style="color: #00b050">Pass</span>
</pre>
<!--
Copyright 2023 Rob Doyle
SPDX-License-Identifier: GPL-2.0
-->

<h1>7 KS10: The KS10 FPGA Block Diagram</h1>

<p>The KS10 FPGA consists of the KS10 CPU, Memory Subsystem,
  Console Subsystem, and some IO Bus Bridges.
</p>

<p>IO Bus Bridge #1 supports a single RH-11 Massbus Controller
  attached to 8x RP06 Disk Drives. This interface was generally
  limited to this single peripheral because of Unibus performance
  issues.
</p>

<p>IO Bus Bridge #2 was not originally implementable because
  of a KS10 backplane design limitation. This could be fixed
  in the KS10 FPGA, but no software would support it.
</p>

<p>IO Bus Bridge #3 supports the bulk of the peripherals including
  a RH11 Massbus Controller attached to 8x TM03/TU77 Tape Drives,
  a DZ-11 8-Port Terminal Multiplexer, a LP20 Line Printer Controller,
  a DUP11 Communications Controller,
  and a KMC11 General Purpose Microcontroller.
</p>

<p>IO Bus Bridge #4 supports 4x Unibus Exercisers which are used
  to test the IO Bridge (UBA) implementation.
</p>

<p>Note: UBA1, UBA3, and UBA4 are testable by the DSUBA diagnostic.</p>

<p>The block diagram of the KS10 FPGA System is illustrated below:</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/KS10blk.png"/>
  <figcaption><b>Figure 39 - KS10: FPGA Block Diagram</b></figcaption>
</figure>

<p>Each of the major blocks has an independent wiki page which
  describes its design and operation.
</p>
<!--
Copyright 2023 Rob Doyle
SPDX-License-Identifier: GPL-2.0
-->

<h1>8 CPU: The KS10 CPU</h1>

<p>The CPU module is a big module that glues all of the CPU subsections
  together.
  The subsections are illustrated below in the block diagram.
</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/cpu.png">
  <figcaption><b>Figure 40 - CPU: Block Diagram</b></figcaption>
</figure>

<p>The CPU Code is located in the repository at:
  <a href="https://github.com/KS10FPGA/KS10FPGA/blob/master/fpga/ks10/cpu/cpu.v">
    https://github.com/KS10FPGA/KS10FPGA/blob/master/fpga/ks10/cpu/cpu.v
  </a>
</p>

<h2>8.1 CPU: Functional Blocks</h2>

<h3>8.1.1 CPU: Arithmetic Logic Unit (ALU)</h3>

<p>The DEC KS10 ALU implementation used ten cascaded AM2901 4-bit
  processor slices.
  Some quick study showed that this did not work well with an FPGA
  implementation.
  Most FPGAs have optimized (very fast) carry logic that is provided
  to support counters and adders.
  This carry logic is much faster than the AM2902 parallel carry
  devices that supported the AM2901 slices in the KS10.
</p>

<p>It turns out that the Verilog (and VHDL) synthesis tools could
  not infer that there was a single 40-bit carry chain from the
  Register Transfer Logic (RTL) description of the ten cascaded
  4-bit slices. The resulting ALU was very slow.
</p>

<p>A complicating architectural features of the PDP-10 ALU is the
  requirement to operate as a single 36-bit ALU or to operate as
  two independent 18-bit ALUs with no carry between the lower
  18-bits and upper 18-bits.
  In order to accomplish this, the DEC engineers inserted an
  "AND Gate" in the middle of the carry chain to implement
  this feature.
  This limits the speed of the ALU.
  A block diagram of the DEC KS10 ALU is illustrated below.
</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/cpu/alu_dec.png">
  <figcaption><b>Figure 41 - CPU: ALU Implementation (DEC KS10)</b></figcaption>
</figure>

<p>In the FPGA implementation, maintaining the integrity of the
  carry chain is very important to the speed of the ALU.
  To that end, the KS10 FPGA ALU is implemented both ways: as a
  single 40-bit wide ALU and as two independent 20-bit ALUs.
  Gates are cheap. The two different types of operations occur in
  parallel and the correct output is selected at the module output.
  Instead of the microcode enabling the carry between the two
  halves of the ALU, the microcode selects between the 40-bit ALU
  with the carry between the two halves and the 40-bit ALU with
  no carry between the two halves. This is illustrated below.
</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/cpu/alu_fpga.png">
  <figcaption><b>Figure 42 - CPU: ALU Implementation (KS10 FPGA)</b></figcaption>
</figure>

<p>This saves ‘cutting’ the 40-bit ALU carry chain in the middle
  and maintains the ALU speed.
</p>

<p>This design change actually makes the description of the KS10
  FPGA much simpler than the alternative.
  The operation of the 40-bit Q-shifter and the 40-bit F-shifter
  is much more visible than in the original DEC KS10 design.
</p>

<p>So why is the ALU 40-bits wide instead of 36-bits?</p>

<p>Notice that the ALU is sign extended by two bits on the left,
  and zero padded by two bits on the right.
  The ALU is implemented with 4-bit wide slices.
  This implementation gave the DEC hardware access to the CRY2
  (Carry 2) signal which is available at the interface between
  the first and second ALU chip.
  If this was implemented as a 36-bit wide ALU, this signal
  would be buried inside the am2901 chip and not accessible.
  There may be other signals also.
</p>

<p>The FPGA implemented the CRY2 output completely differently.</p>

<p>The ALU Code is located in the repository at:
  <a href="https://github.com/KS10FPGA/KS10FPGA/blob/master/fpga/ks10/cpu/alu.v">
    https://github.com/KS10FPGA/KS10FPGA/blob/master/fpga/ks10/cpu/alu.v
  </a>
</p>

<h3>8.1.2 CPU: Arithmetic Processor Flags (APR)</h3>

<h3>8.1.3 CPU: Backplane Bus Interface (BUS)</h3>

<p>The CPU Backplane Interface is the interface between the CPU
  and the backplane peripherals.
  The major function of the backplane is to determine the KS10
  addressing mode.
  The KS10 understands four addressing modes. Namely:
  <ol>
    <li>Extended Address – This is a full 20-bit address</li>
    <li>Physical Address – This is a 18-bit address</li>
    <li>Paged Address – This is a 20-bit virtual address</li>
    <li>WRU Address – A "Who Are You (WRU)" cycle is part of the
      interrupt acknowledge bus cycle.
      It addresses whatever device is asserting the highest priority
      interrupt request.
    </li>
  </ol>
</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/cpu/extd_addr.png">
  <figcaption><b>Figure 43 - CPU: Extended Addressing</b></figcaption>
</figure>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/cpu/phys_addr.png">
  <figcaption><b>Figure 44 - CPU: Physical Addressing</b></figcaption>
</figure>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/cpu/paged_addr.png">
  <figcaption><b>Figure 45 - CPU: Paged Addressing</b></figcaption>
</figure>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/cpu/wru_addr.png">
  <figcaption><b>Figure 46 - CPU: WRU Addressing</b></figcaption>
</figure>

<p>The Bus Address Multiplexer is simply a 36-bit wide 4-input
  multiplexer as illustrated below.
</p>

<p>The Bus Interface Block diagram is illustrated below:</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/cpu/bus.png">
  <figcaption><b>Figure 47 - CPU: Bus Interface Block Diagram</b></figcaption>
</figure>

<p>The Bus Interface Code is located in the repository at:
  <a href="https://github.com/KS10FPGA/KS10FPGA/blob/master/fpga/ks10/cpu/bus.v">
    https://github.com/KS10FPGA/KS10FPGA/blob/master/fpga/ks10/cpu/bus.v
  </a>
</p>

<h3>8.1.4 CPU: DBM Multiplexer (DBM)</h3>

<p>The DBM Mux is used to access the SCAD, Timer, VMA Register,
  Bus Interface, and the Number field of the microcode.
  It can perform left-half/right-half bus swap and it is also
  used to do hardware byte selection when the byte is exactly 7 bits.
</p>

<p>The DBM Mux is controlled by the microcode DBM Select (DBM_SEL)
  field, the byte select mux is controlled by the microcode SPECIAL
  (DBM_SPEC) field.
</p>

<p>The DBM Block diagram is illustrated below:</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/cpu/dbm.png">
  <figcaption><b>Figure 48 - CPU: DBM Block Diagram</b></figcaption>
</figure>

<p>The DBM Code is located in the repository at:
  <a href="https://github.com/KS10FPGA/KS10FPGA/blob/master/fpga/ks10/cpu/dbm.v">
    https://github.com/KS10FPGA/KS10FPGA/blob/master/fpga/ks10/cpu/dbm.v
  </a>
</p>

<h3>8.1.5 CPU: DBUS Multiplexer (DBUS)</h3>

<p>The DBUS module is essentially a 36-bit wide 4-to-1 multiplexer.
  The DBUS multiplexer selects between the FLAGS, the ALU Output (DP),
  the DBM Multiplexer, and the RAMFILE.
  On a memory read operation, the DBUS Multiplexer also selects
  between the RAMFILE (where the ACs are stored) if an AC is being
  read and memory if an AC is not being read.
</p>

<p>When a memory request is made, the memory contents are supplied to
  this block via the DBM input.
  When a memory request is made to one of the AC registers, the
  forceRAMFILE bit is asserted and the contents of the RAMFILE is
  selected instead of the memory contents.
</p>

<p>The forceRAMFILE signal is implemented very differently than the
  DEC KS10.
  In the KS10 FPGA implementation, the forceRAMFILE signal is asserted
  when the KS10 Bus input to the DBM Multiplexer is selected (i.e.,
  during a memory read) and the VMA points to one of the ACs.
  That is VMA[18:31] is zero.
</p>

<p>The Block Diagram of the DBUS Multiplexer is illustrated below:</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/cpu/dbus.png">
  <figcaption><b>Figure 49 - CPU: DBUS Block Diagram</b></figcaption>
</figure>

<p>The DBUS Code is located in the repository at:
  <a href="https://github.com/KS10FPGA/KS10FPGA/blob/master/fpga/ks10/cpu/dbus.v">
    https://github.com/KS10FPGA/KS10FPGA/blob/master/fpga/ks10/cpu/dbus.v
  </a>
</p>

<h3>8.1.6 CPU: Byte Dispatch (DISP_BYTE)</h3>

<h3>8.1.7 CPU: Next Instruction Dispatch (DISP_NI)</h3>

<h3>8.1.8 CPU: Page Fail / Interrupt Dispatch (DISP_PF)</h3>

<h3>8.1.9 CPU: Console Interface (INTF)</h3>

<h3>8.1.10 CPU: Microsequencer (USEQ)</h3>

<p>The microsequencer is a device that sequences through the
  microcode.
  The microsequencer has various inputs that control the execution
  sequence but the only output from the microsequencer block is the
  Control ROM (CROM) which provides the KS10 microcode.
  This microcode is used to control the various blocks of the KS10
  hardware.
</p>

<p>The DEC KS10 CPU was implemented using 2048 words of 108-bit wide
  <a href="https://en.wikipedia.org/wiki/Microcode#Horizontal_microcode">
    horizontal microcode&nbsp;
  </a>
  (as opposed to
  <a href="https://en.wikipedia.org/wiki/Microcode#Vertical_microcode">
    vertical microcode</a>).
</p>

<p>The microarchitecture supports 12-bit addressing of microcode
  (4096 words) but the DEC KS10 only implemented 2048 words microcode.
  The KS10 FPGA implements all 4096 words of microcode.
</p>

<p>The microcode begins execution at address 0000. The microsequencer
  continuously re-executes instruction at address 0000 while the
  RESET signal is asserted and will only execute the next instruction
  after the RESET signal has been negated.
  This design assumes that the RESET negation is synchronized to the
  clock and that the RESET signal is asserted for a few clock cycles
  minimum to ensure that the instruction at address 0000 has been
  executed at least once.
  It also assumes that the instruction at address 0000 can be
  re-executed without any side-effects.
</p>

<p>The Page Fail hardware is hard coded to vector to the Page Fail
  handler address.
  The Page Fail vector hardware is a bunch of “OR Gates” which just
  assert all of the microcode ROM address bits - therefore the Page
  Fail handler is located at 3777 (octal) for the DEC KS10 and 7777
  (octal) for the KS10 FPGA.
  In general, the hardware addressing (Reset, Page Fail, Skip, and
  Dispatch) must match the addresses in the microcode.
  Therefore the hardware cannot be modified without appropriate
  changes to the microcode
</p>

<p>The addressing the microsequencer is very minimalistic.
  Whereas a modern implementation might use a multiplexer to
  control the addressing, the KS10 uses simple “OR” gates.
  Therefore the SKIP, DISPATCH, and PAGE FAIL logic can only
  modify the addressing by setting bits – never clearing
  address bits.
</p>

<p>On a normal microcode instruction, the SKIP, DISPATCH,
  and PAGE FAIL addresses are zero.
  The Control ROM supplies the next address from the microcode
 "Jump" field.
</p>

<p>When a SKIP is to be performed (a primitive conditional
  branch-like instruction), the SKIP entity conditionally supplies
  an address of 0000 or 0001.
  This conditionally sets the LSB of the address. Of course
  the microcode must be designed such that the two destination
  addresses are appropriate.
</p>

<p>The DISPATCH is similar to a SKIP except that an N-way branch
  can be executed.
  Again, the microcode must be designed such that all of the
  possible destination addresses are correct.
  The microcode uses a 512-way branch to quickly decode
  instruction opcodes, and additional N-way branches to quickly
  decode addressing modes.
  The opcode dispatch address is provided by the Dispatch ROM (DROM).
</p>

<p>A block diagram of the Microsequencer is illustrated below.</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/cpu/useq.png">
  <figcaption><b>Figure 50 - CPU: Microsequencer Block Diagram</b></figcaption>
</figure>

<p>The major modules that implement the Microsequencer are
  detailed in the following sections.
</p>

<p>The Microsequencer Code is located in the repository at:
  <a href="https://github.com/KS10FPGA/KS10FPGA/blob/master/fpga/ks10/cpu/useq/useq.v">
    https://github.com/KS10FPGA/KS10FPGA/blob/master/fpga/ks10/cpu/useq/useq.v
  </a>
</p>

<h4>8.1.10.1 CPU: Microsequencer Dispatch (DISPATCH)</h4>

<p>The dispatch logic allows the microcode to perform an N-way
  branch based on a set of inputs.
  Implementation wise, it is a large multiplexer that is controlled
  by the microcode that provides a 12-bit dispatch address output.
</p>

<p>The multiplexer is broken into two halves: the upper 8-bits
  are controlled independently from the lower 4-bits.
  This segregation into halves provides many 16-way dispatches
  and a few larger (up to 512-way) dispatches.
</p>

<p>The instruction opcode decode dispatch is a 512-way dispatch
  where the address is supplied by the dispatch ROM.
</p>

<p>The DEC KS10 dispatch logic was fairly convoluted (and very
  difficult to understand) in order to minimize logic and limit
  the size of the Dispatch ROM.
  For example, the instruction opcode decode dispatch is constrained
  to be in the address range between 1400 (octal) and 1700 (octal)
  in the microcode.
  The DEC KS10 design used a lot of hardwired logic to generate
  addresses in this address range - only the least significant bits
  were stored in the Dispatch ROM.
  In the KS10 FPGA, the entire dispatch address is stored in the
  dispatch ROM which significantly simplifies the logic description.
</p>

<p>The logic synthesis tool is ‘smart enough’ to determine that
  the data contents of those ROM bits is constant for all addresses,
  remove the data from the ROM, and replace the ROM contents with
  hardwired logic just like the DEC KS10 – except that the design
  intent is much more evident in the FPGA version.
</p>

<p>Obviously the design of dispatch logic and the design of the
  microcode must be compatible.
</p>

<p>The Microsequencer Dispatch Code is located in the repository at:
  <a href="https://github.com/KS10FPGA/KS10FPGA/blob/master/fpga/ks10/cpu/useq/dispatch.v">
    https://github.com/KS10FPGA/KS10FPGA/blob/master/fpga/ks10/cpu/useq/dispatch.v
  </a>
</p>

<h4>8.1.10.2 CPU: Microsequencer Skip (SKIP)</h4>

<p>The skip logic provides a means for the microcode to perform a
  conditional jump operation based on a boolean value.
  For the most part, the SKIP logic is a big 24:1 multiplexer that
  generates this boolean value.
</p>

<p>The skipADDR output is always either 0000 (octal) for "no skip"
  condition or 0001 (octal) for a "skip" condition.
  Skips always occur from even addresses to odd addresses because
  the SKIP block addressing is implemented with an "OR Gate".
  It is not a multiplex operation
</p>

<p>The Microseqencer Skip Code is located in the repository at:
  <a href="https://github.com/KS10FPGA/KS10FPGA/blob/master/fpga/ks10/cpu/useq/skip.v">
    https://github.com/KS10FPGA/KS10FPGA/blob/master/fpga/ks10/cpu/useq/skip.v
  </a>
</p>

<h4>8.1.10.3 CPU: Microsequencer Stack (STACK)</h4>

<p>This microsequencer stack provides a mechanism for the microcode to
  'call' and 'return' from microcode subroutines.
</p>

<p>The microsequencer stack is implemented quite a bit differently
  than the KS10 simply because the FPGA provides Dual Port RAMs.
</p>

<ul>
  <li>The addrOUT 'read' port of the Dual Port RAM provides the
    return address. This port always points to the top-of-stack
    and can always be read independently.
  </li>
  <li>The addrIN 'write' port of the Dual Port RAM is used to store
    the next 'call' address.
    This port always points to the address past the top-of-stack
    and can always be written independently.
  </li>
</ul>

<p>A block diagram of the microseqencer stack is illustrated below.</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/cpu/stack.png">
  <figcaption><b>Figure 51 - CPU: Microseqencer Stack</b></figcaption>
</figure>

<p>When the 'call' input to the block is asserted, the 'call' address
  is stored, the stack pointer is incremented and the return address
  automatically becomes available at the new top-of-stack.
</p>

<p>When the 'ret' (return) input to the block is asserted,
  the stack pointer is decremented.
  The return address is always available at the addrOUT[0:11] port.
</p>

<p>This implementation saves all the KS10 logic to dynamically change
  RAM address depending if a 'call' or 'return' instruction is being
  processed.
  It also allows the stack to always update in a single clock cycle.
</p>

<p>The 'call' and 'return' operation of the microcode is quite a bit
  different than modern computers. The microsequencer stores the
  address of the 'call' instruction on the stack.
  The microcoded 'return' instruction must include a dispatch offset
  to the address in order to return to an instruction after the 'call'
  instruction.
</p>

<p>When a Page Fail exception occurs, the microcode vectors to the
  'Page Fail' handler - and simultaneously asserts the 'call' input.
  When the Page Fail handler code has completed execution, the
  microsequencer returns to the microcode instruction (the read
  or write operation that caused the Page Fail exception) and
  re-executes that instruction.
</p>

<p>The Microseqencer Stack Code is located in the repository at:
  <a href="https://github.com/KS10FPGA/KS10FPGA/blob/master/fpga/ks10/cpu/useq/stack.v">
    https://github.com/KS10FPGA/KS10FPGA/blob/master/fpga/ks10/cpu/useq/stack.v
  </a>
</p>

<h4>8.1.10.4 CPU: Microsequencer Control ROM (CROM)</h4>

<p>The Control ROM contains the executable microcode of the
  microsequencer.
</p>

<p>This module of the KS10 FPGA microsequencer is implemented
  significantly different than the DEC KS10 circuit but performs
  exactly the same function.
</p>

<p>The DEC KS10 implementation has several implementation issues
  which must be addressed in an FPGA design. These are:
  <ol>
    <li>The DEC KS10 microcode is stored in a RAM which must be
      loaded by the console processor at power-up.
      This is complicated and unnecessary.
      The FPGA can provide ROM for this function.
    </li>
    <li>The Control RAM is asynchronous.
      The FPGA provides synchronous memory.
    </li>
  </ol>
</p>

<p>In the KS10 FPGA, the Control RAM is replaced by a synchronous
  ROM which is not writeable.
  This simplifies the boot procedure.
  In the DEC KS10, the Control RAM microcode is post-processed to
  remove unused fields and rearrange the bits (I assume to optimize
  the hardware design).
  For example, the microcode listing defines a 108-bit wide microcode
  word whereas the hardware is only 96-bits wide.
  In the KS10 FPGA, the post-processing step has been elided as it
  is unnecessary.
  The Verilog synthesis tool is smart enough to identify and remove
  unused (or constant) data fields in the ROM.
  Also, the post-processing also adds parity which is not really
  necessary for the FPGA.
</p>

<p>The DEC KS10 microsequencer had a 12-bit address which could
  have supported 4096 words of microcode; however, only half of
  the memory was actually implemented in the production hardware.
  Unfortunately, over time, the microcode grew to be larger 2048
  words. When that occured, DEC shipped three version of the
  microcode – each matching a specific application.
  When you booted the machine, the boot disk (or tape) had the
  correct version of the microcode installed so boot process
  could load the correct microcode into Control RAM.
</p>

<p>The various types of microcode are detailed below:</p>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 29 - CPU: KS10 Microcode Variations</b></th></tr>
  <thead>
    <col width="150">
    <col width="150">
    <col width="450">
    <tr>
      <th>Filename</th>
      <th colspan="2">Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>KS10.MCR</td>
      <td colspan="2" align="left">
        <p>Diagnostic microcode.<p>
        <p>Includes TOPS10 paging and TOPS20 paging but does not include
          the UBABLT instructions.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>T10KI.MCR</td>
      <td colspan="2" align="left">
        <p>TOPS10 microcode.</p>
        <p>Includes TOPS10 paging and UBABLT instructions but does not
          include TOPS20 paging.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>T10KL.MCR</td>
      <td colspan="2" align="left">
        <p>TOPS20 microcode.</p>
        <p>
          Includes TOPS20 paging and UBABLT instructions but does not
          include TOPS10 paging.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td rowspan="11">CRAM4K.MCR</td>
      <td colspan="2" align="left">
        <p><b>*NEW*</b> KS10 FPGA Unified microcode.</p>
        <p>
          Includes TOPS10 paging, TOPS20 paging, and UBABLT
          instructions.
        </p>
        <p>
          The APRID instruction reports 470130_010001 which is
          decoded below:
        </p>
      </td>
    </tr>
    <tr align="center">
      <td><b>Option</b></td>
      <td><b>Description</b></td>
    </tr>
    <tr align="center">
      <td>INHCST=1</td>
      <td align="left">Allow inhibit of CST update if CSB = 0</td>
    </tr>
    <tr align="center">
      <td>NOCST=0</td>
      <td align="left">Include support for writing the CST></td>
    </tr>
    <tr align="center">
      <td>NONSTD=0</td>
      <td align="left">Standard microcode</td>
    </tr>
    <tr align="center">
      <td>UBABLT=1</td>
      <td align="left">Support UBABLT instructions</td>
    </tr>
    <tr align="center">
      <td>KIPAG=1</td>
      <td align="left">Support KI paging</td>
    </tr>
    <tr align="center">
      <td>KLPAG=1</td>
      <td align="left">Support KL paging</td>
    </tr>
    <tr align="center">
      <td>MCV=130</td>
      <td align="left">Microcode version</td>
    </tr>
    <tr align="center">
      <td>HO=0</td>
      <td align="left">Hardware options</td>
    </tr>
    <tr align="center">
      <td>HSN=4097</td>
      <td align="left">Hardware Serial Number</td>
    </tr>
  </tbody>
</table>

<p>Fortunately all three versions of microcode were derived from
  a single codebase using conditional compiles to remove microcode
  as required.
</p>

<p>It was desirable for the KS10 FPGA to have the microcode in ROM.
  The additional microcode memory allowed the KS10 FPGA to support
  a functional superset of all of the DEC microcode.
</p>

<p>Implementing the new version of microcode only required some
  minor modifications to the conditional compiles and some new
  build command files.
  A small design change was required to move the PAGE-FAIL entry
  point from 3777 (octal) to 7777 (octal) - which was a hardware
  constraint.
</p>

<p>When a page failure occurs, the PAGE-FAIL address is generated
  in the hardware by setting all of the microcode address bits to
  one (using 12 OR gates).
  In the DEC KS10, the MSB of the address was unused and the
  microcode was limited to 2048 words, this created a PAGE-FAIL
  entry point of 3777 (octal) in the microcode.
  Once the full microcode memory was implemented, the correct
  entry point of 7777 (octal) was exposed to the microcode.
</p>

<p>The contents of the Control ROM are extracted from the microcode listing
  file by a simple AWK script.
</p>

<p>The Control ROM Code is located in the repository at:
  <a href="https://github.com/KS10FPGA/KS10FPGA/blob/master/fpga/ks10/cpu/useq/crom.v">
    https://github.com/KS10FPGA/KS10FPGA/blob/master/fpga/ks10/cpu/useq/crom.v
  </a>
</p>

<p>The microcode output listing is located in the repository at:
  <a href="https://github.com/KS10FPGA/KS10FPGA/blob/master/fpga/ks10/cpu/useq/ks10.mcr">
    https://github.com/KS10FPGA/KS10FPGA/blob/master/fpga/ks10/cpu/useq/ks10.mcr
  </a>
</p>

<p>The microcode field definitions of the Control ROM is located in
  the repository at:
  <a href="https://github.com/KS10FPGA/KS10FPGA/blob/master/fpga/ks10/cpu/useq/crom.vh">
    https://github.com/KS10FPGA/KS10FPGA/blob/master/fpga/ks10/cpu/useq/crom.vh
  </a>
</p>

<h4>8.1.10.5 CPU: Microsequencer Dispatch ROM (DROM)</h4>

<p>The Dispatch ROM maps the instruction (from the Instruction Register)
  to the address of microcode in the Control ROM that decodes and
  executes that instruction.
</p>

<p>The DEC KS10 implementation of the Dispatch ROM is problematic for
  an FPGA implementation because the DROM in the KS10 is asynchronous
  whereas FPGA memories are synchronous.
</p>

<p>Fortunately the DROM is addressed by the Instruction Register (IR)
  - which is loaded synchronously.
  Therefore the KS10 FPGA absorbed a copy of the OPCODE portion of IR
  directly into Dispatch ROM addressing.
  Simply put: When we load the IR, we also simultaneously and
  synchronously lookup the contents of the Dispatch ROM.
</p>

<p>The Dispatch ROM is a 512 x 36 bit synchronous ROM.</p>

<p>The DEC KS10 Dispatch ROM contents (as created by the microcode
  assembler) is post-processed to remove unused microcode fields and
  rearrange the bits.
  In the KS10 FPGA implementation, the Dispatch ROM contents matches
  the format of the microcode listing and the post-processing step
  is elided.
  The Verilog synthesis tool is smart enough to remove unused
  microcode fields from the ROM.
</p>

<p>The Dispatch ROM contents are extracted from the microcode listing
  file by a simple AWK script.
</p>

<p>The Dispatch ROM Code is located in the repository at:
  <a href="https://github.com/KS10FPGA/KS10FPGA/blob/master/fpga/ks10/cpu/useq/drom.v">
    https://github.com/KS10FPGA/KS10FPGA/blob/master/fpga/ks10/cpu/useq/drom.v
  </a>
</p>

<p>The microcode output listing is located in the repository at:
  <a href="https://github.com/KS10FPGA/KS10FPGA/blob/master/fpga/ks10/cpu/useq/ks10.mcr">
    https://github.com/KS10FPGA/KS10FPGA/blob/master/fpga/ks10/cpu/useq/ks10.mcr
  </a>
</p>

<p>The microcode field definitions of the Dispatch ROM is located in the repository at:
  <a href="https://github.com/KS10FPGA/KS10FPGA/blob/master/fpga/ks10/cpu/useq/drom.vh">
    https://github.com/KS10FPGA/KS10FPGA/blob/master/fpga/ks10/cpu/useq/drom.vh
  </a>
</p>

<h3>8.1.11 CPU: Non-existent Device (NXD)</h3>

<h3>8.1.12 CPU: Non-existent Memory (NXM)</h3>

<h3>8.1.13 CPU: Pager (PAGER)</h3>

<p>The KS10 CPU proper provides an 18-bit virtual address space for
  programs. The Pager provides an address translation mechanism that
  allows the KS10 CPU to access more than 256K words of memory.
</p>

<p>The Pager adds two more bits of addressing which creates a
  20-bit physical address from the 18-bit virtual address.
</p>

<p>The Pager translates virtual addresses/page numbers to physical
  addresses/page numbers.
  There are 512 virtual pages which map to 2048 physical pages.
</p>

<p>The address translation is illustrated below:</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/cpu/pager_translation.png">
  <figcaption><b>Figure 52 - CPU: Pager Address Translation</b></figcaption>
</figure>

<p>Physically, the pager sits between the CPU and the KS10 Backplane
  Bus on the address bus.
</p>

<p>The DEC KS10 Page Translation Memory (Page Tables) were implemented
  using asynchronous memory which does not translate to an FPGA very
  efficiently.
  Since the Page Translation Memory is addressed by the VMA register
  and the VMA register is loaded synchronously, the FPGA implementation
  simply absorbs the VMA register into the Page Translation Memory
  addressing.
  In other words, when the VMA register is loaded, the VMA address is
  synchronously loaded into the Page Translation Memory.
  The Page Table is interleaved with odd and even memories so that
  the memory can be swept two entries at a time.
  The Page Table addressing is rearranged from that of the DEC KS10.
  On the DEC KS10 the two memories are interleaved by the MSB of
  the address.
  On the KS10 FPGA, the two memories are interleaved by the LSB of
  the address. When the interleaving is done this way, the Xilinx
  synthesis tool can infer a dual port memory with different aspect
  ratios on the two ports as follows:
  <ul>
    <li>The Page Table is address by the write port as 256 x 30-bit
      memory. The 30-bit wide write port allows the page memory to
      be written and swept two entries at a time.
    </li>
    <li>The Page Table is address by the read port as 512 x 15-bit
      memory. The 15-bit wide read port allows for simple page
      lookups.</li>
  </ul>
</p>

<p>Referring to the block diagram below, the CPU writes data into
  the Page Table via the left port of dual port memory.
  The page translation data which consists of the virtual page
  number and the page flags is written to the dual port memory two
  entries at a time.
  This is consistent with the format of the User Page Tables and
  the Executive Page Tables.
  In general, the 'dp' (ALU) bus is the source of the data.
  The Page Table is also swept two entries at a time.
  This port is write-only.
</p>

<p>On the right port of the dual port memory, the virtual address
  is used to address the Page Translation Memory.
  The output of this memory provides the Physical Page Number that
  is used to build the Physical Address.
  This port is read-only.
</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/cpu/pager.png">
  <figcaption><b>Figure 53 - CPU: Pager Block Diagram</b></figcaption>
</figure>

<p>The Page Flags are:
  <ul>
    <li>Page Valid - this flag indicates that the page information
      has been initialized.
    </li>
    <li>Page Writable - this flag indicates that the page can be written.</li>
    <li>Page Cacheable – this flag indicates that the page is cacheable.</li>
    <li>Page User – this flag indicates that the page has only
      user-mode access privledges.
    </li>
  </ul>
</p>

<p>Note: All page flags are cleared when the Page Table is swept,
  although clearing the Page Valid flag is sufficient.
</p>

<p>The Pager Code is located in the repository at:
  <a href="https://github.com/KS10FPGA/KS10FPGA/blob/master/fpga/ks10/cpu/pager.sv">
    https://github.com/KS10FPGA/KS10FPGA/blob/master/fpga/ks10/cpu/pager.sv
  </a>
</p>

<h3>8.1.14 CPU: PC Flags (PCFLAGS)</h3>

<h3>8.1.15 CPU: Priority Interrupt (PI)</h3>

<p>The KS10 Priority Interrupt Controller is responsible for controlling
  the KS10 CPU’s response to interrupt requests.
  The Priority Interrupt Controller maintains a notion of the Current
  Interrupt Priority, whether an individual interrupt is enabled and
  whether the Priority Interrupt Controller is enabled.
</p>

<p>When an interrupt input is asserted, the interrupt controller
  determines if the new interrupt is of a higher priority than the
  current interrupt state.
  If it is, and interrupt request to the KS10 CPU is made.
</p>

<p>The KS10 supports three interrupt sources which are enumerated below:
  <ol>
    <li>Arithmetic Processor (APR) Interrupts</li>
    <li>IO Bus (UBA) Interrupts</li>
    <li>Software Interrupts (Program Requests)</li>
  </ol>
</p>

<p>Each of the interrupt sources can provide 7 interrupt requests.
  The highest interrupt request priority is interrupt 1;
  the lowest interrupt request priority is interrupt 7.
</p>

<p>The Priority Interrupt Register state is stored inside the
  ALU Register 14 (octal).
  When the "specLOADPI" microcode instruction is executed,
  the Priority Interrupt Register state is loaded from the ALU
  into the Priority Interrupt hardware via the DP bus.
  Notice that the format of the Priority Interrupt Register
  is closely resembles the operand of the Executive Mode RDPI instruction.
</p>

<p>The format of the Priority Interrupt Register is enumerated in the
  following diagram:
</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/cpu/pi_reg.png">
  <figcaption><b>Figure 54 - CPU: Priority Interrupt Register</b></figcaption>
</figure>

<p>The block diagram of the Priority Interrupt controller is
  illustrated below:
</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/cpu/pi_block.png">
  <figcaption><b>Figure 55 - CPU: Priority Interrupt Block Diagram</b></figcaption>
</figure>

<p>The Priority Interrupt code is located in the repository at:
  <a href="https://github.com/KS10FPGA/KS10FPGA/blob/master/fpga/ks10/cpu/pi.v">
    https://github.com/KS10FPGA/KS10FPGA/blob/master/fpga/ks10/cpu/pi.v
  </a>
</p>

<h3>8.1.16 CPU: Previous Context (PXCT)</h3>

<h3>8.1.17 CPU: KS10 RAM File (RAMFILE)</h3>

<p>The RAMFILE contains storage for CPU implementation.
  This is essentially everything that is not stored in the ALU register set.
  The microcode does not use any of the KS10 memory.
</p>

<p>The RAMFILE is a dedicated chunk of memory which is organized as 1Kx36.
  The RAMFILE is address as follows:
</p>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 30 - CPU: KS10 RAMFILE Addressing</b></th></tr>
  <thead>
    <col width="200">
    <col width="350">
    <tr>
      <th>Address (octal)</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>0000-0017</td>
      <td><p align="left">AC Block 0</td>
    </tr>
    <tr align="center">
      <td>0020-0037</td>
      <td><p align="left">AC Block 1</td>
    </tr>
    <tr align="center">
      <td>0040-0057</td>
      <td><p align="left">AC Block 2</td>
    </tr>
    <tr align="center">
      <td>0060-0077</td>
      <td><p align="left">AC Block 3</td>
    </tr>
    <tr align="center">
      <td>0100-0117</td>
      <td><p align="left">AC Block 4</td>
    </tr>
    <tr align="center">
      <td>0120-0137</td>
      <td><p align="left">AC Block 5</td>
    </tr>
    <tr align="center">
      <td>0140-0157</td>
      <td><p align="left">AC Block 6</td>
    </tr>
    <tr align="center">
      <td>0160-0177</td>
      <td><p align="left">AC Block 7</td>
    </tr>
    <tr align="center">
      <td>0200-0777</td>
      <td><p align="left">Workspace</td>
    </tr>
    <tr align="center">
      <td>1000-1777</td>
      <td><p align="left">Cache (Not implemented)</td>
    </tr>
  </tbody>
</table>

<p>Access to the RAMFILE ACs are selected using the AC field of the
  instruction as follows:
  <ol>
    <li>Access to an AC in the current context using the AC field of
      the instruction.
    </li>
    <li>Access to an AC in the current context using the XR field of
      the instruction.
    </li>
    <li>Access to an AC in the previous context using the XR field of
      the instruction.
    </li>
    <li>Access to an AC in the current context using a plain address.</li>
    <li>Access to an AC in the previous context using a plain address.</li>
    <li>Access to RAMFILE storage.</li>
    <li>Access to the cache (Cache is not implemented)</li>
  </ol>
</p>

<p>In the original DEC KS10 implementation, this module was controlled
  only indirectly by the microcode.
  The relevant portions of the Control ROM microcode were multiplexed
  onto the DBM bus by the DBM multiplexer and the contents of the DBM
  bus were used to control the operation of the RAMFILE.
  Presumably this was done in order to limit the interconnect between
  circuit cards.
  The KS10 FPGA is implementation different in that it is controlled
  directly by the Control ROM microcode.
  The RAMFILE control paths through the DBM multiplexer have been elided.
  This is faster and simpler than the original design.
</p>

<p>This RAMFILE addressing included a 74LS181 ALU in the DEC KS10
  which was used for AC register-based indexing.
  Only the adder was required and that is all that is implemented.
  This adder is controlled by one of the overloaded usages of
  the CROM Number field.
</p>

<p>The RAMFILE Code is located in the repository at:
  <a href="https://github.com/KS10FPGA/KS10FPGA/blob/master/fpga/ks10/cpu/ramfile.v">
    https://github.com/KS10FPGA/KS10FPGA/blob/master/fpga/ks10/cpu/ramfile.v
  </a>
</p>

<h3>8.1.18 CPU: Instruction Register (IR)</h3>

<p>This module implements the instruction register.
  Various fields of the IR can be independently tested by the hardware.
<p>

<h3>8.1.19 CPU: Step Count Adder (SCAD)</h3>

<p>The Step Count Adder (SCAD) is a small 10-bit accumulator and
  register set that is used for loop counting and for floating-point
  exponentiation.
</p>

<p>This block includes the Step Count Register (SC) and the
  Floating-point Exponent Register (FE).
  The SCAD accumulator can be multiplexed to either register.
</p>

<p>The Step Count Register (SC) is controlled by the microcode and
  used for generic loop counting.
  It is used, for example, in multi-bit shifts, multiplication, division, etc.
</p>

<p>The Floating-point Exponent Register (FE) is used to keep track
  of the floating-point exponent during mathematical operations.
  In floating-point operation it is common for the exponent to be
  incremented or decremented as the ALU is shifted right or left.
</p>

<p>The SCAD ALU can perform a load, add, subtract, bit-wise OR,
  increment, and decrement operations. A block diagram of the
  SCAD is illustrated below.
</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/cpu/scad.png">
  <figcaption><b>Figure 56 - CPU: SCAD Block Diagram</b></figcaption>
</figure>

<p>The SCAD Code is located in the repository at:
  <a href="https://github.com/KS10FPGA/KS10FPGA/blob/master/fpga/ks10/cpu/scad.v">
    https://github.com/KS10FPGA/KS10FPGA/blob/master/fpga/ks10/cpu/scad.v
  </a>
</p>

<h3>8.1.20 CPU: Interval Timer (TIMER)</h3>

<p>The PDP-10 Interval Timer is used by the Monitor to measure
  elapsed time, run times, and time-of-day. The timer provides
  two basic units of time: a 10 microsecond clock where greater
  precision is required, and a 1 millisecond clock for normal operation.
</p>

<p>The KS10 implements this function by providing a 12-bit timer
  that is clocked at 4.1 MHz.
  The RDTIME instruction microcode reads the timer register
  contents and divides the result by 41 to support the 10
  microsecond timing.
  The 4.1 MHz clock is divided by 4096 in the 12-bit timer which
  overflows every 0.999024 milliseconds.
  This timer overflow generates a Timer Interrupt to the CPU.
  You might note that the timer interrupt actually occurs 0.1
  percent fast. This timing error is fixed in the microcode so
  that the time-of-date is correct.
</p>

<p>The Interval Timer Register is multiplexed into the CPU via
  the DBM Multiplexer.
  In the KS10 implementation (like the KS10), the Interval Timer
  Register input to the bottom half of the DBM is actually 18-bits
  wide: there are six bits of padding which are always zero,
  ten bits of timer, and the two timer LSBs which are always
  read as zero. This is illustrated below:
</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/cpu/timer_reg.png">
  <figcaption><b>Figure 57 - CPU: Interval Timer Register</b></figcaption>
</figure>

<p>The microcode seems to read all 18-bits that are presented
  to the DBM and does not perform any masking.
  Whenever the Interval Timer Register is read, its two least
  significant bits are ignored so the register’s contents
  approximately represent a count in microseconds.
  The upper 6 bits are just unused and unnecessary.
</p>

<p>The time base value is a 71-bit value that is stored in the RAMFILE.
  The 12 LSBs of the time base corresponds to the Interval Timer
  Register.
  The Write Time Base instruction (WRTIM) can initialize the
  time base as a number of milliseconds but cannot alter the
  Interval Timer contents - the 12 LSBs are ignored.
</p>

<p>The KS10 FPGA actually does not contain a 4.1 MHz clock source
  like the DEC KS10.
  The KS10 FPGA generates the 4.1 MHz clock enable signal using
  a 32-bit Fractional-N divider operating at 50 MHz.
  The Fractional-N divider uses an accumulator instead of a divider
  to create the output signal - the accumulator maintains the
  fractional time when the count overflows.
  The accumulator keeps the average output frequency correct
  although the output will jitter by 20 nanoseconds as the output
  is still synchronous to the input clock.
  The 32-bit accumulator was chosen so that the frequency error
  caused by the Fractional-N Divider implementation is less than
  the frequency error of the oscillator device. Gates are cheap.
</p>

<p>As stated above, a Timer Interrupt is generated when the
  Interval Timer overflows which is approximately every millisecond.
  Once asserted, the Timer Interrupt is cleared by a microcode instruction.
</p>

<p>A block diagram of the TIMER module is illustrated below.</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/cpu/timer_blk.png">
  <figcaption><b>Figure 58 - CPU: Interval Timer Block Diagram</b></figcaption>
</figure>

<p>The TIMER Code is located in the repository at:
  <a href="https://github.com/KS10FPGA/KS10FPGA/blob/master/fpga/ks10/cpu/timer.v">
    https://github.com/KS10FPGA/KS10FPGA/blob/master/fpga/ks10/cpu/timer.v
  </a>
</p>

<h2>8.2 CPU: Performance / DSKFAA0 Benchmark Summary</h2>

<p>The following table is the result of executing the
  "DSKFAA0 DECSYSTEM 2020 INSTRUCTION TIMING DIAGNOSTIC"
  on the KS10 FPGA and on a DEC KS10.
</p>

<p>Thanks to Michael Thompson for providing benchmark timing
  for the DEC KS10.
</p>

<table>
  <thead>
    <tr>
      <th>#</th>
      <th>DEC KS10 Timing</th>
      <th>(uS )</th>
      <th>KS10 FPGA Timing</th>
      <th>(uS)</th>
      <th>Speedup</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center">1</td>
      <td align="left">BASIC CLOCK CYCLE IS 151 NSEC.</td>
      <td align="right">0.151</td>
      <td align="left">BASIC CLOCK CYCLE IS 32 NSEC.</td>
      <td align="right">0.032</td>
      <td align="right">4.72</td>
    </tr>
    <tr>
      <td align="center">2</td>
      <td align="left">INDEXING TAKES 303 NSEC.</td>
      <td align="right">0.303</td>
      <td align="left">INDEXING TAKES 80 NSEC.</td>
      <td align="right">0.080</td>
      <td align="right">3.79</td>
    </tr>
    <tr>
      <td align="center">3</td>
      <td align="left">INDIRECT TAKES 910 NSEC.</td>
      <td align="right">0.910</td>
      <td align="left">INDIRECT TAKES 240 NSEC.</td>
      <td align="right">0.240</td>
      <td align="right">3.79</td>
    </tr>
    <tr>
      <td align="center">4</td>
      <td align="left">INDEXING AND INDIRECT TAKES 910 NSEC.</td>
      <td align="right">0.910</td>
      <td align="left">INDEXING AND INDIRECT TAKES 240 NSEC.</td>
      <td align="right">0.240</td>
      <td align="right">3.79</td>
    </tr>
    <tr>
      <td align="center">5</td>
      <td align="left">MOVEI TAKES 1.22 USEC.</td>
      <td align="right">1.220</td>
      <td align="left">MOVEI TAKES 402 NSEC.</td>
      <td align="right">0.402</td>
      <td align="right">3.03</td>
    </tr>
    <tr>
      <td align="center">6</td>
      <td align="left">MOVSI TAKES 1.52 USEC.</td>
      <td align="right">1.520</td>
      <td align="left">MOVSI TAKES 482 NSEC.</td>
      <td align="right">0.482</td>
      <td align="right">3.15</td>
    </tr>
    <tr>
      <td align="center">7</td>
      <td align="left">MOVE FROM AC TAKES 1.52 USEC.</td>
      <td align="right">1.520</td>
      <td align="left">MOVE FROM AC TAKES 482 NSEC.</td>
      <td align="right">0.482</td>
      <td align="right">3.15</td>
    </tr>
    <tr>
      <td align="center">8</td>
      <td align="left">MOVE FROM MEMORY TAKES 1.52 USEC.</td>
      <td align="right">1.520</td>
      <td align="left">MOVE FROM MEMORY TAKES 482 NSEC.</td>
      <td align="right">0.562</td>
      <td align="right">2.70</td>
    </tr>
    <tr>
      <td align="center">9</td>
      <td align="left">MOVE TO MEMORY TAKES 2.28 USEC.</td>
      <td align="right">2.280</td>
      <td align="left">MOVE TO MEMORY TAKES 562 NSEC.</td>
      <td align="right">0.562</td>
      <td align="right">4.06</td>
    </tr>
    <tr>
      <td align="center">10</td>
      <td align="left">HRR FROM MEMORY TAKES 1.82 USEC.</td>
      <td align="right">1.820</td>
      <td align="left">HRR FROM MEMORY TAKES 562 NSEC.</td>
      <td align="right">0.562</td>
      <td align="right">3.24</td>
    </tr>
    <tr>
      <td align="center">11</td>
      <td align="left">HRRZ FROM MEMORY TAKES 1.82 USEC.</td>
      <td align="right">1.820</td>
      <td align="left">HRRZ FROM MEMORY TAKES 562 NSEC.</td>
      <td align="right">0.562</td>
      <td align="right">3.24</td>
    </tr>
    <tr>
      <td align="center">12</td>
      <td align="left">HLRZ FROM MEMORY TAKES 2.13 USEC.</td>
      <td align="right">2.130</td>
      <td align="left">HLRZ FROM MEMORY TAKES 642 NSEC.</td>
      <td align="right">0.642</td>
      <td align="right">3.32</td>
    </tr>
    <tr>
      <td align="center">13</td>
      <td align="left">SETZ TAKES 1.52 USEC.</td>
      <td align="right">1.520</td>
      <td align="left">SETZ TAKES 482 NSEC.</td>
      <td align="right">0.482</td>
      <td align="right">3.15</td>
    </tr>
    <tr>
      <td align="center">14</td>
      <td align="left">SETZM TAKES 1.97 USEC.</td>
      <td align="right">1.970</td>
      <td align="left">SETZM TAKES 482 NSEC.</td>
      <td align="right">0.482</td>
      <td align="right">4.09</td>
    </tr>
    <tr>
      <td align="center">15</td>
      <td align="left">SETZB TAKES 2.28 USEC.</td>
      <td align="right">2.280</td>
      <td align="left">SETZB TAKES 562 NSEC.</td>
      <td align="right">0.562</td>
      <td align="right">4.06</td>
    </tr>
    <tr>
      <td align="center">16</td>
      <td align="left">SETO TAKES 1.52 USEC.</td>
      <td align="right">1.520</td>
      <td align="left">SETO TAKES 482 NSEC.</td>
      <td align="right">0.482</td>
      <td align="right">3.15</td>
    </tr>
    <tr>
      <td align="center">17</td>
      <td align="left">SETOM TAKES 1.97 USEC.</td>
      <td align="right">1.970</td>
      <td align="left">SETOM TAKES 482 NSEC.</td>
      <td align="right">0.482</td>
      <td align="right">4.09</td>
    </tr>
    <tr>
      <td align="center">18</td>
      <td align="left">SETOB TAKES 2.28 USEC.</td>
      <td align="right">2.280</td>
      <td align="left">SETOB TAKES 562 NSEC.</td>
      <td align="right">0.562</td>
      <td align="right">4.06</td>
    </tr>
    <tr>
      <td align="center">19</td>
      <td align="left">JRST TAKES 914 NSEC.</td>
      <td align="right">0.914</td>
      <td align="left">JRST TAKES 241 NSEC.</td>
      <td align="right">0.241</td>
      <td align="right">3.79</td>
    </tr>
    <tr>
      <td align="center">20</td>
      <td align="left">JRSTF @MEM TAKES 4.25 USEC.</td>
      <td align="right">4.250</td>
      <td align="left">JRSTF @MEM TAKES 1.13 USEC.</td>
      <td align="right">1.130</td>
      <td align="right">3.76</td>
    </tr>
    <tr>
      <td align="center">21</td>
      <td align="left">JUMPA TAKES 1.22 USEC.</td>
      <td align="right">1.220</td>
      <td align="left">JUMPA TAKES 322 NSEC.</td>
      <td align="right">0.322</td>
      <td align="right">3.79</td>
    </tr>
    <tr>
      <td align="center">22</td>
      <td align="left">JUMP THAT DOESN'T TAKES 1.97 USEC.</td>
      <td align="right">1.970</td>
      <td align="left">JUMP THAT DOESN'T TAKES 482 NSEC.</td>
      <td align="right">0.482</td>
      <td align="right">4.09</td>
    </tr>
    <tr>
      <td align="center">23</td>
      <td align="left">JUMP THAT DOES TAKES 1.97 USEC.</td>
      <td align="right">1.970</td>
      <td align="left">JUMP THAT DOES TAKES 482 NSEC.</td>
      <td align="right">0.482</td>
      <td align="right">4.09</td>
    </tr>
    <tr>
      <td align="center">24</td>
      <td align="left">JSR TAKES 2.74 USEC.</td>
      <td align="right">2.740</td>
      <td align="left">JSR TAKES 644 NSEC.</td>
      <td align="right">0.644</td>
      <td align="right">4.25</td>
    </tr>
    <tr>
      <td align="center">25</td>
      <td align="left">JSP TAKES 1.82 USEC.</td>
      <td align="right">1.820</td>
      <td align="left">JSP TAKES 482 NSEC.</td>
      <td align="right">0.482</td>
      <td align="right">3.78</td>
    </tr>
    <tr>
      <td align="center">26</td>
      <td align="left">AOBJN TAKES 1.97 USEC.</td>
      <td align="right">1.970</td>
      <td align="left">AOBJN TAKES 482 NSEC.</td>
      <td align="right">0.482</td>
      <td align="right">4.09</td>
    </tr>
    <tr>
      <td align="center">27</td>
      <td align="left">SOJ TAKES 1.82 USEC.</td>
      <td align="right">1.820</td>
      <td align="left">SOJ TAKES 482 NSEC.</td>
      <td align="right">0.482</td>
      <td align="right">3.78</td>
    </tr>
    <tr>
      <td align="center">28</td>
      <td align="left">SOS TAKES 3.34 USEC.</td>
      <td align="right">3.340</td>
      <td align="left">SOS TAKES 803 NSEC.</td>
      <td align="right">0.803</td>
      <td align="right">4.16</td>
    </tr>
    <tr>
      <td align="center">29</td>
      <td align="left">AOJ TAKES 1.82 USEC.</td>
      <td align="right">1.820</td>
      <td align="left">AOJ TAKES 482 NSEC.</td>
      <td align="right">0.482</td>
      <td align="right">3.78</td>
    </tr>
    <tr>
      <td align="center">30</td>
      <td align="left">AOS TAKES 3.34 USEC.</td>
      <td align="right">3.340</td>
      <td align="left">AOS TAKES 803 NSEC.</td>
      <td align="right">0.803</td>
      <td align="right">4.16</td>
    </tr>
    <tr>
      <td align="center">31</td>
      <td align="left">JFFO (1B0) TAKES 3.95 USEC.</td>
      <td align="right">3.950</td>
      <td align="left">JFFO (1B0) TAKES 1.04 USEC.</td>
      <td align="right">1.040</td>
      <td align="right">3.80</td>
    </tr>
    <tr>
      <td align="center">32</td>
      <td align="left">JFFO (1B35) TAKES 14.55 USEC.</td>
      <td align="right">14.550</td>
      <td align="left">JFFO (1B35) TAKES 3.85 USEC.</td>
      <td align="right">3.850</td>
      <td align="right">3.78</td>
    </tr>
    <tr>
      <td align="center">33</td>
      <td align="left">PUSH TAKES 2.73 USEC.</td>
      <td align="right">2.730</td>
      <td align="left">PUSH TAKES 643 NSEC.</td>
      <td align="right">0.643</td>
      <td align="right">4.25</td>
    </tr>
    <tr>
      <td align="center">34</td>
      <td align="left">POP TAKES 3.79 USEC.</td>
      <td align="right">3.790</td>
      <td align="left">POP TAKES 883 NSEC.</td>
      <td align="right">0.883</td>
      <td align="right">4.29</td>
    </tr>
    <tr>
      <td align="center">35</td>
      <td align="left">MUUO TAKES 15.34 USEC.</td>
      <td align="right">15.340</td>
      <td align="left">MUUO TAKES 3.05 USEC.</td>
      <td align="right">3.050</td>
      <td align="right">5.03</td>
    </tr>
    <tr>
      <td align="center">36</td>
      <td align="left">LUUO TAKES 4.07 USEC.</td>
      <td align="right">4.070</td>
      <td align="left">LUUO TAKES 722 NSEC.</td>
      <td align="right">0.722</td>
      <td align="right">5.64</td>
    </tr>
    <tr>
      <td align="center">37</td>
      <td align="left">PUSHJ TAKES 2.73 USEC.</td>
      <td align="right">2.730</td>
      <td align="left">PUSHJ TAKES 723 NSEC.</td>
      <td align="right">0.723</td>
      <td align="right">3.78</td>
    </tr>
    <tr>
      <td align="center">38</td>
      <td align="left">ADD IMMEDIATE TAKES 1.67 USEC.</td>
      <td align="right">1.670</td>
      <td align="left">ADD IMMEDIATE TAKES 482 NSEC.</td>
      <td align="right">0.482</td>
      <td align="right">3.46</td>
    </tr>
    <tr>
      <td align="center">39</td>
      <td align="left">ADD FROM MEMORY TAKES 1.97 USEC.</td>
      <td align="right">1.970</td>
      <td align="left">ADD FROM MEMORY TAKES 562 NSEC.</td>
      <td align="right">0.562</td>
      <td align="right">3.51</td>
    </tr>
    <tr>
      <td align="center">40</td>
      <td align="left">ADD TO MEMORY TAKES 4.15 USEC.</td>
      <td align="right">4.150</td>
      <td align="left">ADD TO MEMORY TAKES 903 NSEC.</td>
      <td align="right">0.903</td>
      <td align="right">4.60</td>
    </tr>
    <tr>
      <td align="center">41</td>
      <td align="left">MUL (9 ADD/SUB|18 SHIFTS) TAKES 15.76 USEC.</td>
      <td align="right">15.760</td>
      <td align="left">MUL (9 ADD/SUB|18 SHIFTS) TAKES 4.10 USEC.</td>
      <td align="right">4.100</td>
      <td align="right">3.84</td>
    </tr>
    <tr>
      <td align="center">42</td>
      <td align="left">IMULI TAKES 14.70 USEC.</td>
      <td align="right">14.700</td>
      <td align="left">IMULI TAKES 3.93 USEC.</td>
      <td align="right">3.930</td>
      <td align="right">3.74</td>
    </tr>
    <tr>
      <td align="center">43</td>
      <td align="left">DIV TAKES 22.81 USEC.</td>
      <td align="right">22.810</td>
      <td align="left">DIV TAKES 4.02 USEC.</td>
      <td align="right">4.020</td>
      <td align="right">5.67</td>
    </tr>
    <tr>
      <td align="center">44</td>
      <td align="left">IDIVI TAKES 19.40 USEC.</td>
      <td align="right">19.400</td>
      <td align="left">IDIVI TAKES 4.10 USEC.</td>
      <td align="right">4.100</td>
      <td align="right">4.73</td>
    </tr>
    <tr>
      <td align="center">45</td>
      <td align="left">FIX A FLOATING POINT ONE TAKES 13.04 USEC.</td>
      <td align="right">13.040</td>
      <td align="left">FIX A FLOATING POINT ONE TAKES 3.37 USEC.</td>
      <td align="right">3.370</td>
      <td align="right">3.87</td>
    </tr>
    <tr>
      <td align="center">46</td>
      <td align="left">FLTR AN INTERGER ONE TAKES 17.74 USEC.</td>
      <td align="right">17.740</td>
      <td align="left">FLTR AN INTERGER ONE TAKES 3.45 USEC.</td>
      <td align="right">3.450</td>
      <td align="right">5.14</td>
    </tr>
    <tr>
      <td align="center">47</td>
      <td align="left">FAD (1 RIGHT SHIFT) TAKES 6.83 USEC.</td>
      <td align="right">6.830</td>
      <td align="left">FAD (1 RIGHT SHIFT) TAKES 1.68 USEC.</td>
      <td align="right">1.680</td>
      <td align="right">4.07</td>
    </tr>
    <tr>
      <td align="center">48</td>
      <td align="left">FAD (8 SHIFT RIGHT|3 LEFT) TAKES 11.07 USEC.</td>
      <td align="right">11.070</td>
      <td align="left">FAD (8 SHIFT RIGHT|3 LEFT) TAKES 2.65 USEC.</td>
      <td align="right">2.650</td>
      <td align="right">4.18</td>
    </tr>
    <tr>
      <td align="center">49</td>
      <td align="left">FMP (7 ADD/SUB|14 SHIFTS) TAKES 18.34 USEC.</td>
      <td align="right">18.340</td>
      <td align="left">FMP (7 ADD/SUB|14 SHIFTS) TAKES 4.02 USEC.</td>
      <td align="right">4.020</td>
      <td align="right">4.56</td>
    </tr>
    <tr>
      <td align="center">50</td>
      <td align="left">FDV TAKES 22.74 USEC.</td>
      <td align="right">22.740</td>
      <td align="left">FDV TAKES 4.02 USEC.</td>
      <td align="right">4.020</td>
      <td align="right">5.66</td>
    </tr>
    <tr>
      <td align="center">51</td>
      <td align="left">DMOVE FROM MEMORY TAKES 2.73 USEC.</td>
      <td align="right">2.730</td>
      <td align="left">DMOVE FROM MEMORY TAKES 722 NSEC.</td>
      <td align="right">0.722</td>
      <td align="right">3.78</td>
    </tr>
    <tr>
      <td align="center">52</td>
      <td align="left">DMOVEM TO MEMORY TAKES 3.50 USEC.</td>
      <td align="right">3.500</td>
      <td align="left">DMOVEM TO MEMORY TAKES 803 NSEC.</td>
      <td align="right">0.803</td>
      <td align="right">4.36</td>
    </tr>
    <tr>
      <td align="center">53</td>
      <td align="left">DFAD (1 RIGHT SHIFT) TAKES 12.73 USEC.</td>
      <td align="right">12.730</td>
      <td align="left">DFAD (1 RIGHT SHIFT) TAKES 3.21 USEC.</td>
      <td align="right">3.210</td>
      <td align="right">3.97</td>
    </tr>
    <tr>
      <td align="center">54</td>
      <td align="left">DFAD (8 SHIFT RIGHT|1 LEFT) TAKES 14.86 USEC.</td>
      <td align="right">14.860</td>
      <td align="left">DFAD (8 SHIFT RIGHT|1 LEFT) TAKES 3.76 USEC.</td>
      <td align="right">3.760</td>
      <td align="right">3.95</td>
    </tr>
    <tr>
      <td align="center">55</td>
      <td align="left">DFMP (7 ADD/SUB|32 SHIFTS) TAKES 63.35 USEC.</td>
      <td align="right">65.350</td>
      <td align="left">DFMP (7 ADD/SUB|32 SHIFTS) TAKES 3.78 USEC.</td>
      <td align="right">3.780</td>
      <td align="right">17.29</td>
    </tr>
    <tr>
      <td align="center">56</td>
      <td align="left">DFDV TAKES 52.74 USEC.</td>
      <td align="right">52.740</td>
      <td align="left">DFDV TAKES 3.78 USEC.</td>
      <td align="right">3.780</td>
      <td align="right">13.95</td>
    </tr>
    <tr>
      <td align="center">57</td>
      <td align="left">CONO PI TAKES 7.28 USEC.</td>
      <td align="right">7.280</td>
      <td align="left">CONO PI TAKES 1.61 USEC.</td>
      <td align="right">1.610</td>
      <td align="right">4.52</td>
    </tr>
    <tr>
      <td align="center">58</td>
      <td align="left">CONI PI TAKES 2.88 USEC.</td>
      <td align="right">2.880</td>
      <td align="left">CONI PI TAKES 723 NSEC.</td>
      <td align="right">0.723</td>
      <td align="right">3.98</td>
    </tr>
    <tr>
      <td align="center">59</td>
      <td align="left">CONO PAG TAKES 109.13 USEC.</td>
      <td align="right">109.130</td>
      <td align="left">CONO PAG TAKES 27.45 USEC.</td>
      <td align="right">27.450</td>
      <td align="right">3.98</td>
    </tr>
    <tr>
      <td align="center">60</td>
      <td align="left">DATAO PAG LOAD UBR TAKES 109.94 USEC.</td>
      <td align="right">109.940</td>
      <td align="left">DATAO PAG LOAD UBR TAKES 27.45 USEC.</td>
      <td align="right">27.450</td>
      <td align="right">4.01</td>
    </tr>
    <tr>
      <td align="center">61</td>
      <td align="left">DATAO PAG LOAD AC BLK TAKES 3.65 USEC.</td>
      <td align="right">3.650</td>
      <td align="left">DATAO PAG LOAD AC BLK TAKES 963 NSEC.</td>
      <td align="right">0.963</td>
      <td align="right">3.79</td>
    </tr>
    <tr>
      <td align="center">62</td>
      <td align="left">WRIO TAKES 14.25 USEC.</td>
      <td align="right">14.250</td>
      <td align="left">WRIO TAKES 2.45 USEC.</td>
      <td align="right">2.450</td>
      <td align="right">5.82</td>
    </tr>
    <tr>
      <td align="center">63</td>
      <td align="left">RDIO TAKES 15.46 USEC.</td>
      <td align="right">15.460</td>
      <td align="left">RDIO TAKES 2.78 USEC.</td>
      <td align="right">2.780</td>
      <td align="right">5.56</td>
    </tr>
    <tr>
      <td align="center">64</td>
      <td align="left">LOGICAL SHIFT (35 PLACES LEFT) TAKES 7.43 USEC.</td>
      <td align="right">7.430</td>
      <td align="left">LOGICAL SHIFT (35 PLACES LEFT) TAKES 2.19 USEC.</td>
      <td align="right">2.190</td>
      <td align="right">3.39</td>
    </tr>
    <tr>
      <td align="center">65</td>
      <td align="left">LOGICAL SHIFT (35 PLACES RIGHT) TAKES 7.43 USEC.</td>
      <td align="right">7.430</td>
      <td align="left">LOGICAL SHIFT (35 PLACES RIGHT) TAKES 2.19 USEC.</td>
      <td align="right">2.190</td>
      <td align="right">3.39</td>
    </tr>
    <tr>
      <td align="center">66</td>
      <td align="left">LOGICAL SHIFT COMBINED (71 PLACES LEFT) TAKES 25.46 USEC.</td>
      <td align="right">25.460</td>
      <td align="left">LOGICAL SHIFT COMBINED (71 PLACES LEFT) TAKES 2.25 USEC.</td>
      <td align="right">2.250</td>
      <td align="right">11.32</td>
    </tr>
    <tr>
      <td align="center">67</td>
      <td align="left">LOGICAL SHIFT COMBINED (71 PLACES RIGHT) TAKES 25.76 USEC.</td>
      <td align="right">25.760</td>
      <td align="left">LOGICAL SHIFT COMBINED (71 PLACES RIGHT) TAKES 2.25 USEC.</td>
      <td align="right">2.250</td>
      <td align="right">11.45</td>
    </tr>
    <tr>
      <td align="center">68</td>
      <td align="left">INCREMENT BYTE POINTER TAKES 3.04 USEC.</td>
      <td align="right">3.040</td>
      <td align="left">INCREMENT BYTE POINTER TAKES 724 NSEC.</td>
      <td align="right">0.724</td>
      <td align="right">4.20</td>
    </tr>
    <tr>
      <td align="center">69</td>
      <td align="left">ILDB (7 BITS) TAKES 5.92 USEC.</td>
      <td align="right">5.920</td>
      <td align="left">ILDB (7 BITS) TAKES 1.45 USEC.</td>
      <td align="right">1.450</td>
      <td align="right">4.08</td>
    </tr>
    <tr>
      <td align="center">70</td>
      <td align="left">IDPB (7 BITS) TAKES 6.98 USEC.</td>
      <td align="right">6.980</td>
      <td align="left">IDPB (7 BITS) TAKES 1.61 USEC.</td>
      <td align="right">1.610</td>
      <td align="right">4.34</td>
    </tr>
    <tr>
      <td align="center">71</td>
      <td align="left">ILDB (6 BITS) TAKES 9.86 USEC.</td>
      <td align="right">9.860</td>
      <td align="left">ILDB (6 BITS) TAKES 2.77 USEC.</td>
      <td align="right">2.770</td>
      <td align="right">3.56</td>
    </tr>
    <tr>
      <td align="center">72</td>
      <td align="left">IDPB (6 BITS) TAKES 15.01 USEC.</td>
      <td align="right">15.010</td>
      <td align="left">IDPB (6 BITS) TAKES 4.71 USEC.</td>
      <td align="right">4.710</td>
      <td align="right">3.19</td>
    </tr>
    <tr>
      <td align="center">73</td>
      <td align="left">LDB (7 BITS|POS 6) TAKES 4.70 USEC.</td>
      <td align="right">4.700</td>
      <td align="left">LDB (7 BITS|POS 6) TAKES 1.20 USEC.</td>
      <td align="right">1.200</td>
      <td align="right">3.92</td>
    </tr>
    <tr>
      <td align="center">74</td>
      <td align="left">LDB (7 BITS|POS 13) TAKES 4.70 USEC.</td>
      <td align="right">4.700</td>
      <td align="left">LDB (7 BITS|POS 13) TAKES 1.20 USEC.</td>
      <td align="right">1.200</td>
      <td align="right">3.92</td>
    </tr>
    <tr>
      <td align="center">75</td>
      <td align="left">LDB (7 BITS|POS 20) TAKES 4.70 USEC.</td>
      <td align="right">4.700</td>
      <td align="left">LDB (7 BITS|POS 20) TAKES 1.20 USEC.</td>
      <td align="right">1.200</td>
      <td align="right">3.92</td>
    </tr>
    <tr>
      <td align="center">76</td>
      <td align="left">LDB (7 BITS|POS 27) TAKES 4.70 USEC.</td>
      <td align="right">4.700</td>
      <td align="left">LDB (7 BITS|POS 27) TAKES 1.20 USEC.</td>
      <td align="right">1.200</td>
      <td align="right">3.92</td>
    </tr>
    <tr>
      <td align="center">77</td>
      <td align="left">LDB (7 BITS|POS 34) TAKES 4.70 USEC.</td>
      <td align="right">4.700</td>
      <td align="left">LDB (7 BITS|POS 34) TAKES 1.20 USEC.</td>
      <td align="right">1.200</td>
      <td align="right">3.92</td>
    </tr>
    <tr>
      <td align="center">78</td>
      <td align="left">DPB (7 BITS|POS 6) TAKES 5.76 USEC.</td>
      <td align="right">5.760</td>
      <td align="left">DPB (7 BITS|POS 6) TAKES 1.37 USEC.</td>
      <td align="right">1.370</td>
      <td align="right">4.20</td>
    </tr>
    <tr>
      <td align="center">79</td>
      <td align="left">DPB (7 BITS|POS 13) TAKES 5.76 USEC.</td>
      <td align="right">5.760</td>
      <td align="left">DPB (7 BITS|POS 13) TAKES 1.37 USEC.</td>
      <td align="right">1.370</td>
      <td align="right">4.20</td>
    </tr>
    <tr>
      <td align="center">80</td>
      <td align="left">DPB (7 BITS|POS 20) TAKES 5.76 USEC.</td>
      <td align="right">5.760</td>
      <td align="left">DPB (7 BITS|POS 20) TAKES 1.37 USEC.</td>
      <td align="right">1.370</td>
      <td align="right">4.20</td>
    </tr>
    <tr>
      <td align="center">81</td>
      <td align="left">DPB (7 BITS|POS 27) TAKES 5.76 USEC.</td>
      <td align="right">5.760</td>
      <td align="left">DPB (7 BITS|POS 27) TAKES 1.37 USEC.</td>
      <td align="right">1.370</td>
      <td align="right">4.20</td>
    </tr>
    <tr>
      <td align="center">82</td>
      <td align="left">DPB (7 BITS|POS 34) TAKES 5.76 USEC.</td>
      <td align="right">5.760</td>
      <td align="left">DPB (7 BITS|POS 34) TAKES 1.37 USEC.</td>
      <td align="right">1.370</td>
      <td align="right">4.20</td>
    </tr>
    <tr>
      <td align="center">83</td>
      <td align="left">LDB (6 BITS|POS 5) TAKES 9.70 USEC.</td>
      <td align="right">9.700</td>
      <td align="left">LDB (6 BITS|POS 5) TAKES 2.23 USEC.</td>
      <td align="right">2.230</td>
      <td align="right">4.35</td>
    </tr>
    <tr>
      <td align="center">84</td>
      <td align="left">LDB (6 BITS|POS 11) TAKES 8.79 USEC.</td>
      <td align="right">8.790</td>
      <td align="left">LDB (6 BITS|POS 11) TAKES 2.02 USEC.</td>
      <td align="right">2.020</td>
      <td align="right">4.35</td>
    </tr>
    <tr>
      <td align="center">85</td>
      <td align="left">LDB (6 BITS|POS 17) TAKES 7.88 USEC.</td>
      <td align="right">7.880</td>
      <td align="left">LDB (6 BITS|POS 17) TAKES 2.01 USEC.</td>
      <td align="right">2.010</td>
      <td align="right">3.92</td>
    </tr>
    <tr>
      <td align="center">86</td>
      <td align="left">LDB (6 BITS|POS 23) TAKES 9.40 USEC.</td>
      <td align="right">9.400</td>
      <td align="left">LDB (6 BITS|POS 23) TAKES 2.11 USEC.</td>
      <td align="right">2.110</td>
      <td align="right">4.45</td>
    </tr>
    <tr>
      <td align="center">87</td>
      <td align="left">LDB (6 BITS|POS 29) TAKES 8.49 USEC.</td>
      <td align="right">8.490</td>
      <td align="left">LDB (6 BITS|POS 29) TAKES 2.13 USEC.</td>
      <td align="right">2.130</td>
      <td align="right">3.99</td>
    </tr>
    <tr>
      <td align="center">88</td>
      <td align="left">LDB (6 BITS|POS 35) TAKES 7.58 USEC.</td>
      <td align="right">7.580</td>
      <td align="left">LDB (6 BITS|POS 35) TAKES 1.96 USEC.</td>
      <td align="right">1.960</td>
      <td align="right">3.87</td>
    </tr>
    <tr>
      <td align="center">89</td>
      <td align="left">DPB (6 BITS|POS 5) TAKES 14.86 USEC.</td>
      <td align="right">14.860</td>
      <td align="left">DPB (6 BITS|POS 5) TAKES 5.02 USEC.</td>
      <td align="right">5.020</td>
      <td align="right">2.96</td>
    </tr>
    <tr>
      <td align="center">90</td>
      <td align="left">DPB (6 BITS|POS 11) TAKES 13.95 USEC.</td>
      <td align="right">13.950</td>
      <td align="left">DPB (6 BITS|POS 11) TAKES 4.66 USEC.</td>
      <td align="right">4.660</td>
      <td align="right">2.99</td>
    </tr>
    <tr>
      <td align="center">91</td>
      <td align="left">DPB (6 BITS|POS 17) TAKES 13.04 USEC.</td>
      <td align="right">13.040</td>
      <td align="left">DPB (6 BITS|POS 17) TAKES 4.10 USEC.</td>
      <td align="right">4.100</td>
      <td align="right">3.18</td>
    </tr>
    <tr>
      <td align="center">92</td>
      <td align="left">DPB (6 BITS|POS 23) TAKES 12.13 USEC.</td>
      <td align="right">12.130</td>
      <td align="left">DPB (6 BITS|POS 23) TAKES 3.42 USEC.</td>
      <td align="right">3.420</td>
      <td align="right">3.55</td>
    </tr>
    <tr>
      <td align="center">93</td>
      <td align="left">DPB (6 BITS|POS 29) TAKES 11.22 USEC.</td>
      <td align="right">11.220</td>
      <td align="left">DPB (6 BITS|POS 29) TAKES 3.13 USEC.</td>
      <td align="right">3.130</td>
      <td align="right">3.58</td>
    </tr>
    <tr>
      <td align="center">94</td>
      <td align="left">DPB (6 BITS|POS 35) TAKES 10.31 USEC.</td>
      <td align="right">10.310</td>
      <td align="left">DPB (6 BITS|POS 35) TAKES 2.75 USEC.</td>
      <td align="right">2.750</td>
      <td align="right">3.75</td>
    </tr>
    <tr>
      <td align="center">95</td>
      <td align="left">JFCL TAKES 1.67 USEC.</td>
      <td align="right">1.670</td>
      <td align="left">JFCL TAKES 402 NSEC.</td>
      <td align="right">0.402</td>
      <td align="right">4.15</td>
    </tr>
    <tr>
      <td align="center">96</td>
      <td align="left">CAI NO-OP TAKES 1.22 USEC.</td>
      <td align="right">1.220</td>
      <td align="left">CAI NO-OP TAKES 322 NSEC.</td>
      <td align="right">0.322</td>
      <td align="right">3.79</td>
    </tr>
    <tr>
      <td align="center">97</td>
      <td align="left">CAI THAT DOESN'T SKIP TAKES 2.13 USEC.</td>
      <td align="right">2.130</td>
      <td align="left">CAI THAT DOESN'T SKIP TAKES 482 NSEC.</td>
      <td align="right">0.482</td>
      <td align="right">4.42</td>
    </tr>
    <tr>
      <td align="center">98</td>
      <td align="left">CAI THAT SKIPS TAKES 2.13 USEC.</td>
      <td align="right">2.130</td>
      <td align="left">CAI THAT SKIPS TAKES 483 NSEC.</td>
      <td align="right">0.483</td>
      <td align="right">4.41</td>
    </tr>
    <tr>
      <td align="center">99</td>
      <td align="left">CAM NO-OP TO AC TAKES 1.97 USEC.</td>
      <td align="right">1.970</td>
      <td align="left">CAM NO-OP TO AC TAKES 482 NSEC.</td>
      <td align="right">0.482</td>
      <td align="right">4.09</td>
    </tr>
    <tr>
      <td align="center">100</td>
      <td align="left">CAM TO AC THAT DOESN'T SKIP TAKES 2.43 USEC.</td>
      <td align="right">2.430</td>
      <td align="left">CAM TO AC THAT DOESN'T SKIP TAKES 562 NSEC.</td>
      <td align="right">0.562</td>
      <td align="right">4.32</td>
    </tr>
    <tr>
      <td align="center">101</td>
      <td align="left">CAM TO AC THAT SKIPS TAKES 2.43 USEC.</td>
      <td align="right">2.430</td>
      <td align="left">CAM TO AC THAT SKIPS TAKES 563 NSEC.</td>
      <td align="right">0.563</td>
      <td align="right">4.32</td>
    </tr>
    <tr>
      <td align="center">102</td>
      <td align="left">CAM NO-OP TO MEMORY TAKES 1.97 USEC.</td>
      <td align="right">1.970</td>
      <td align="left">CAM NO-OP TO MEMORY TAKES 482 NSEC.</td>
      <td align="right">0.482</td>
      <td align="right">4.09</td>
    </tr>
    <tr>
      <td align="center">103</td>
      <td align="left">CAM TO MEMORY THAT DOESN'T SKIP TAKES 2.43 USEC.</td>
      <td align="right">2.430</td>
      <td align="left">CAM TO MEMORY THAT DOESN'T SKIP TAKES 562 NSEC.</td>
      <td align="right">0.562</td>
      <td align="right">4.32</td>
    </tr>
    <tr>
      <td align="center">104</td>
      <td align="left">CAM TO MEMORY THAT SKIPS TAKES 2.43 USEC.</td>
      <td align="right">2.430</td>
      <td align="left">CAM TO MEMORY THAT SKIPS TAKES 563 NSEC.</td>
      <td align="right">0.563</td>
      <td align="right">4.32</td>
    </tr>
    <tr>
      <td align="center">105</td>
      <td align="left">TLN NO SKIP TAKES 2.28 USEC.</td>
      <td align="right">2.280</td>
      <td align="left">TLN NO SKIP TAKES 562 NSEC.</td>
      <td align="right">0.562</td>
      <td align="right">4.06</td>
    </tr>
    <tr>
      <td align="center">106</td>
      <td align="left">TLN SKIP TAKES 2.28 USEC.</td>
      <td align="right">2.280</td>
      <td align="left">TLN SKIP TAKES 563 NSEC.</td>
      <td align="right">0.563</td>
      <td align="right">4.05</td>
    </tr>
    <tr>
      <td align="center">107</td>
      <td align="left">TRN NO SKIP TAKES 1.97 USEC.</td>
      <td align="right">1.970</td>
      <td align="left">TRN NO SKIP TAKES 482 NSEC.</td>
      <td align="right">0.482</td>
      <td align="right">4.09</td>
    </tr>
    <tr>
      <td align="center">108</td>
      <td align="left">TRN SKIP TAKES 1.98 USEC.</td>
      <td align="right">1.980</td>
      <td align="left">TRN SKIP TAKES 483 NSEC.</td>
      <td align="right">0.483</td>
      <td align="right">4.10</td>
    </tr>
    <tr>
      <td align="center">109</td>
      <td align="left">TDN NO SKIP TAKES 2.28 USEC.</td>
      <td align="right">2.280</td>
      <td align="left">TDN NO SKIP TAKES 562 NSEC.</td>
      <td align="right">0.562</td>
      <td align="right">4.06</td>
    </tr>
    <tr>
      <td align="center">110</td>
      <td align="left">TDN SKIP TAKES 2.28 USEC.</td>
      <td align="right">2.280</td>
      <td align="left">TDN SKIP TAKES 563 NSEC.</td>
      <td align="right">0.563</td>
      <td align="right">4.05</td>
    </tr>
    <tr>
      <td align="center">111</td>
      <td align="left">TSN NO SKIP TAKES 2.58 USEC.</td>
      <td align="right">2.580</td>
      <td align="left">TSN NO SKIP TAKES 642 NSEC.</td>
      <td align="right">0.642</td>
      <td align="right">4.02</td>
    </tr>
    <tr>
      <td align="center">112</td>
      <td align="left">TSN SKIP TAKES 2.59 USEC.</td>
      <td align="right">2.590</td>
      <td align="left">TSN SKIP TAKES 644 NSEC.</td>
      <td align="right">0.644</td>
      <td align="right">4.02</td>
    </tr>
    <tr>
      <td align="center">113</td>
      <td align="left">SKIP TO AC THAT DOESN'T TAKES 2.58 USEC.</td>
      <td align="right">2.580</td>
      <td align="left">SKIP TO AC THAT DOESN'T TAKES 642 NSEC.</td>
      <td align="right">0.642</td>
      <td align="right">4.02</td>
    </tr>
    <tr>
      <td align="center">114</td>
      <td align="left">SKIP TO AC THAT DOES TAKES 2.59 USEC.</td>
      <td align="right">2.590</td>
      <td align="left">SKIP TO AC THAT DOES TAKES 644 NSEC.</td>
      <td align="right">0.644</td>
      <td align="right">4.02</td>
    </tr>
    <tr>
      <td align="center">115</td>
      <td align="left">SKIP TO MEMORY THAT DOESN'T TAKES 2.58 USEC.</td>
      <td align="right">2.580</td>
      <td align="left">SKIP TO MEMORY THAT DOESN'T TAKES 642 NSEC.</td>
      <td align="right">0.642</td>
      <td align="right">4.02</td>
    </tr>
    <tr>
      <td align="center">116</td>
      <td align="left">SKIP TO MEMORY THAT DOES TAKES 2.59 USEC.</td>
      <td align="right">2.590</td>
      <td align="left">SKIP TO MEMORY THAT DOES TAKES 644 NSEC.</td>
      <td align="right">0.644</td>
      <td align="right">4.02</td>
    </tr>
    <tr>
      <td align="center">117</td>
      <td align="left">EQV AC TO AC TAKES 1.82 USEC.</td>
      <td align="right">1.820</td>
      <td align="left">EQV AC TO AC TAKES 562 NSEC.</td>
      <td align="right">0.562</td>
      <td align="right">3.24</td>
    </tr>
    <tr>
      <td align="center">118</td>
      <td align="left">EQV MEMORY TO AC TAKES 1.82 USEC.</td>
      <td align="right">1.820</td>
      <td align="left">EQV MEMORY TO AC TAKES 562 NSEC.</td>
      <td align="right">0.562</td>
      <td align="right">3.24</td>
    </tr>
    <tr>
      <td align="center">119</td>
      <td align="left">EXCHANGE AN AC WITH AN AC TAKES 2.58 USEC.</td>
      <td align="right">2.580</td>
      <td align="left">EXCHANGE AN AC WITH AN AC TAKES 642 NSEC.</td>
      <td align="right">0.642</td>
      <td align="right">4.02</td>
    </tr>
    <tr>
      <td align="center">120</td>
      <td align="left">EXCHANGE AN AC WITH MEMORY TAKES 2.58 USEC.</td>
      <td align="right">2.580</td>
      <td align="left">EXCHANGE AN AC WITH MEMORY TAKES 642 NSEC.</td>
      <td align="right">0.642</td>
      <td align="right">4.02</td>
    </tr>
    <tr>
      <td align="center">121</td>
      <td align="left">EXECUTE TAKES 2.12 USEC.</td>
      <td align="right">2.120</td>
      <td align="left">EXECUTE TAKES 561 NSEC.</td>
      <td align="right">0.561</td>
      <td align="right">3.78</td>
    </tr>
    <tr>
      <td align="center">122</td>
      <td align="left">BLT MEMORY TO MEMORY TAKES 7.43 USEC.</td>
      <td align="right">7.430</td>
      <td align="left">BLT MEMORY TO MEMORY TAKES 1.77 USEC.</td>
      <td align="right">1.770</td>
      <td align="right">4.20</td>
    </tr>
    <tr>
      <td align="center">123</td>
      <td align="left">BLT AC TO MEMORY TAKES 7.43 USEC.</td>
      <td align="right">7.430</td>
      <td align="left">BLT AC TO MEMORY TAKES 1.77 USEC.</td>
      <td align="right">1.770</td>
      <td align="right">4.20</td>
    </tr>
  </tbody>
</table>

<h2>8.3 CPU: Status</h2>

<p>The CPU design is very stable with the exception of the Pager.
  At this point, it is simpler to document what does not work correctly.
</p>

<ul>
  <li>
    <p>DSKCGB fails the EXTEND/EDIT instruction on the Start Significance
      (SIGST) pattern only.
      All other tests pass.
    </p>
    <p>See <a href="https://github.com/KS10FPGA/KS10FPGA/issues/4">
        https://github.com/KS10FPGA/KS10FPGA/issues/4
      </a>
      for additional information.
    </p>
  </li>
  <li>
    <p>DSKDA fails the BLK instruction test. The BLT instruction should
      be interruptable and is not due to a Pager issue.
      All other tests pass.
    </p>
    <p>See <a href="https://github.com/KS10FPGA/KS10FPGA/issues/5">
        https://github.com/KS10FPGA/KS10FPGA/issues/5
      </a>
      for additional information.
    </p>
  </li>
  <li>
    <p>DSKEB fails. The KS10 FPGA uses high-speed single-cycle memory
      and operates at cache speeds.
      DSKEB measures loop timing and expects to see a faster execution
      speed with the cache enable - which doesn't occur.
      DSKEB fails as expected. This is as intended and will not be fixed.
    </p>
    <p>See <a href="https://github.com/KS10FPGA/KS10FPGA/issues/6">
        https://github.com/KS10FPGA/KS10FPGA/issues/6
      </a>
      for additional information.
    </p>
  </li>
  <li>
    <p>DSKEA - DECSYSTEM 2020 PAGING HARDWARE DIAGNOSTIC has numerous
      failures. The pager has serious issues.
    </p>
  </li>
  <li>
    <p>DSKEC - DECSYSTEM KS10 KL-PAGING TEST has numerous failures.
      The pager has serious issues.
    </p>
  </li>
</ul>

<p>The diagnostic status of the KS10 CPU is summarized below:</p>

<pre>
                           DIAGNOSTIC                            Result
---------------------------------------------------------------- ------
DSKAAA0 DECSYSTEM 2020 BASIC INSTRUCTION DIAGNOSTIC ( 1) . . . . <span style="color: #00b050">Pass</span>
DSKABA0 DECSYSTEM 2020 BASIC INSTRUCTION DIAGNOSTIC ( 2) . . . . <span style="color: #00b050">Pass</span>
DSKACA0 DECSYSTEM 2020 BASIC INSTRUCTION DIAGNOSTIC ( 3) . . . . <span style="color: #00b050">Pass</span>
DSKADA0 DECSYSTEM 2020 BASIC INSTRUCTION DIAGNOSTIC ( 4) . . . . <span style="color: #00b050">Pass</span>
DSKAEA0 DECSYSTEM 2020 BASIC INSTRUCTION DIAGNOSTIC ( 5) . . . . <span style="color: #00b050">Pass</span>
DSKAFA0 DECSYSTEM 2020 BASIC INSTRUCTION DIAGNOSTIC ( 6) . . . . <span style="color: #00b050">Pass</span>
DSKAGA0 DECSYSTEM 2020 BASIC INSTRUCTION DIAGNOSTIC ( 7) . . . . <span style="color: #00b050">Pass</span>
DSKAHA0 DECSYSTEM 2020 BASIC INSTRUCTION DIAGNOSTIC ( 8) . . . . <span style="color: #00b050">Pass</span>
DSKAIA0 DECSYSTEM 2020 BASIC INSTRUCTION DIAGNOSTIC ( 9) . . . . <span style="color: #00b050">Pass</span>
DSKAJA0 DECSYSTEM 2020 BASIC INSTRUCTION DIAGNOSTIC (10) . . . . <span style="color: #00b050">Pass</span>
DSKAKA0 DECSYSTEM 2020 BASIC INSTRUCTION DIAGNOSTIC (11) . . . . <span style="color: #00b050">Pass</span>
DSKALA0 DECSYSTEM 2020 BASIC INSTRUCTION DIAGNOSTIC (12) . . . . <span style="color: #00b050">Pass</span>
DSKAMA0 DECSYSTEM 2020 BASIC INSTRUCTION DIAGNOSTIC (13) . . . . <span style="color: #00b050">Pass</span>
DSKBAA0 DECSYSTEM 2020 BASIC INSTRUCTION RELIABILITY DIAGNOSTIC  <span style="color: #00b050">Pass</span>
DSKCAA0 DECSYSTEM 2020 ADVANCED INSTRUCTION DIAGNOSTIC (1) . . . <span style="color: #00b050">Pass</span>
DSKCBA0 DECSYSTEM 2020 ADVANCED INSTRUCTION DIAGNOSTIC (2) . . . <span style="color: #00b050">Pass</span>
DSKCCA0 DECSYSTEM 2020 ADVANCED INSTRUCTION DIAGNOSTIC (3) . . . <span style="color: #00b050">Pass</span>
DSKCDA0 DECSYSTEM 2020 ADVANCED INSTRUCTION DIAGNOSTIC (4) . . . <span style="color: #00b050">Pass</span>
DSKCEA0 DECSYSTEM 2020 ADVANCED INSTRUCTION DIAGNOSTIC (5) . . . <span style="color: #00b050">Pass</span>
DSKCFC0 DECSYSTEM 2020 ADVANCED INSTRUCTION DIAGNOSTIC (6) . . . <span style="color: #00b050">Pass</span>
DSKCGB0 DECSYSTEM 2020 ADVANCED INSTRUCTION DIAGNOSTIC (7) . . .   <a href="https://github.com/KS10FPGA/KS10FPGA/issues/4"><span style="color: #ff0000"><u>Fail</u></span></a>
DSKDAB0 DECSYSTEM 2020 CPU AND MEMORY RELIABILITY DIAGNOSTIC . .   <a href="https://github.com/KS10FPGA/KS10FPGA/issues/5"><span style="color: #ff0000"><u>Fail</u></span></a>
DSKEAA0 DECSYSTEM 2020 PAGING HARDWARE DIAGNOSTIC  . . . . . . .   <a href="https://github.com/KS10FPGA/KS10FPGA/issues/1"><span style="color: #ff0000"><u>Fail</u></span></a>
DSKEBA0 KS10 - CACHE DIAGNOSTIC  . . . . . . . . . . . . . . . . <a href="https://github.com/KS10FPGA/KS10FPGA/issues/6"><span style="color: #00b050"><u>Pass</u></span></a>
DSKECB0 KS10 - KL-PAGING DIAGNOSTIC  . . . . . . . . . . . . . .   <a href="https://github.com/KS10FPGA/KS10FPGA/issues/7"><span style="color: #ff0000"><u>Fail</u></span></a>
DSKFAA0 DECSYSTEM 2020 INSTRUCTION TIMING DIAGNOSTIC . . . . . . <span style="color: #00b050">Pass</span>

</pre>

<p>Click on the underlined <span style="color: #00b050"><u>Pass</u></span>/<span style="color: #ff0000"><u>Fail</u></span>
  issues links in the table above for more information regarding status.
</p>

<!--
Copyright 2023 Rob Doyle
SPDX-License-Identifier: GPL-2.0
-->

<h1>9 MEM: DEC KS10 Memory Controller </h1>

<p>The KS10 had a memory controller card plus a maximum of 8 memory
  cards slots where each DEC memory card provided maximum of 64 MW
  of memory – for a total of 512 KW of memory.
  The memory cards used 16kx1 dynamic RAM chips.
</p>

<p>The DEC part number for the Memory Controller was M8618 and is
  designated as MMC on the schematics. The DEC part number for the
  MOS Memory Array was M8629 and is designated as MMA on the schematics.
</p>

<h2>9.1 MEM: ADP Modifications to Memory Controller</h2>

<p>It is common folklore that the KS10 was architecturally limited
  to 512 KW of memory. This is not true.
  This was either a memory technology limitation or a marketing
  limitation but was not an architectural limitation.
  The KS10 internal memory address paths have always supported 20-bit
  addressing.
</p>

<p>There were modifications made by ADP that provided 1 MW of memory
  instead of 512 KW of memory.
  This modification involved modifying the DEC Memory Controller and
  DEC Unibus Adapter by adding "white-wires".
  I'm guessing that these two boards did not provide all of the
  addressing that was required for a full memory configuration and that
  the modification to the UBA was to add an extra address line to the
  IO Pager circuit.
</p>

<p>Oddly enough, the CPU and Backplane properly properly implemented
  all of address wires. Even stranger, as pointed out by Michael Thompson,
  there must have been plans for the M8629 memory board to support
  different memory configurations.
  Per the schematic, the M8629-AA supported 16K chips, the M8629-BA
  supported 64K chips, and the M8629-CA supported 256K chips.
  The M8629 even provides some jumper wires on the board to select
  the proper board capacity (see M8629 Sheet MMA1).
  Apparently only the M8629-AA with 16K chips (64 KW) was never
  manufactured by DEC.
  If the M8629-CA had been manufactured, a single board would have
  provided 1MW of memory.
</p>

<p>Once the modifications were performed, the ADP system was populated
  with 4x of the original 64KW memory boards plus 3x new 256 KW memory
  boards.
</p>

<p>Note: Thanks to Michael Thompson for providing information detailed
  information about the ADP memory modifications. For additional
  information about a KS10 with the ADP system modifications, see:
<a href="https://www.ricomputermuseum.org/collections-gallery/equipment/dec-pdp-10-ks10-4165">
https://www.ricomputermuseum.org/collections-gallery/equipment/dec-pdp-10-ks10-4165</a>.
</p>

<h2>9.2 MEM: Memory Controller Register Set</h2>

<p>The KS10 FPGA Memory Controller attempts to be fully compatible with
  the DEC KS10 Memory Controller.
  Whereas the DEC KS10 Memory Controller interfaces to multiple boards
  utilizing dynamic MOS memory, the KS10 FPGA Memory Controller
  interfaces to a single Pipelined SSRAM device.
</p>

<p>The Memory Controller occupies the UBA0 address area and the system
  only supports one memory controller.
</p>

<p>The Memory Controller Registers are defined below:</p>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 31 - MEM: Memory Controller Register Summary</b></th></tr>
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="700">
    <tr>
      <th>UBA</th>
      <th>Register Offset</th>
      <th>Register Name</th>
      <th>Access</th>
      <th>Register Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>0</td>
      <td>100000</td>
      <td><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Memory-Controller-and-Memory#memory-status-register-msr">MSR</a></td>
      <td>36-bit word<br>(R/W)</td>
      <td align="left">Memory Status Register</td>
    </tr>
</table>

<h3>9.2.1 MEM: Memory Status Register (MSR)</h3>

<p>The Memory Status Register is a 36-bit IO register located at
  IO Address o100000.
</p>

<p>The Memory Status Register in the DEC KS10 provides status
  information about KS10 memory status.
</p>

<p>The KS10 FPGA does not require or support memory Error Detection
  and Correction (EDAC).
  The Memory Status Register bits are implemented as required to be
  compatible with a real KS10 but none of the underlying functionality
  is implemented.
  Having said that, most of the functionality of the Memory Controller
  is not tested.
</p>

<p>The Memory Status Register is a 'strange' register. Many of the
  bits are different depending on whether the register is being read
  or written. See below.
</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/mem/msr_read.png">
  <figcaption><b>Figure 59 - MEM: Memory Status Register (Read)</b></figcaption>
</figure>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/mem/msr_write.png">
  <figcaption><b>Figure 60 - MEM: Memory Status Register (Write)</b></figcaption>
</figure>

<table border="1">
  <tr><th colspan=20><b>Table 32 - MEM: Memory Status Register (MSR) Definitions</b></th></tr>
  <thead>
    <col width="51">
    <col width="79">
    <col width="41">
    <col width="427">
    <col width="427">
    <tr>
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <th>Read Description</th>
      <th>Write Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>0</td>
      <td>EH</td>
      <td>R/W</td>
      <td align="left" valign="top">
        <p><b>Error Hold</b></p>
        <p>EH is asserted when any Memory Error occurs.</p>
        <p>Not implemented in the KS10 FPGA.</p>
        <p>Always read as zero by the KS10 FPGA.</p>
      </td>
      <td align="left" valign="top">
        <p><b>Error Hold</b></p>
        <p>EH is negated by writing a '1' to EH.</p>
        <p>Not implemented in the KS10 FPGA.</p>
        <p>Writes are ignored by the KS10 FPGA.</p>
      </td>
    </tr>
    <tr align="center">
      <td>1</td>
      <td>UE</td>
      <td>R/W</td>
      <td align="left" valign="top">
        <p><b>Uncorrectable Read Error</b></p>
        <p>UE is asserted when an Uncorrectable Read Error occurs.</p>
        <p>Not implemented in the KS10 FPGA.</p>
        <p>Always read as zero by the KS10 FPGA.</p>
      </td>
      <td align="left" valign="top">
        <p><b>Uncorrectable Read Error</b></p>
        <p>UE is negated by writing a '1' to UE.</p>
        <p>Not implemented in the KS10 FPGA.</p>
        <p>Writes are ignored by the KS10 FPGA.</p>
      </td>
    </tr>
    <tr align="center">
      <td>2</td>
      <td>RE</td>
      <td>R/W</td>
      <td align="left" valign="top">
        <p><b>Refresh Error</b></p>
        <p>RE is asserted when a memory Refresh Error occurs.</p>
        <p>Not implemented in the KS10 FPGA.</p>
        <p>Always read as zero by the KS10 FPGA.</p>
      </td>
      <td align="left" valign="top">
        <p><b>Refresh Error</b></p>
        <p>RE is negated by writing a '1' to RE.</p>
        <p>Not implemented in the KS10 FPGA.</p>
        <p>Writes are ignored by the KS10 FPGA.</p>
      </td>
    </tr>
    <tr align="center">
      <td>3</td>
      <td>PE</td>
      <td>R/W</td>
      <td  align="left" valign="top">
        <p><b>Parity Error</b></p>
        <p>PE is asserted when:
          <ol>
            <li>A bus parity error is detected, or</li>
            <li>When '1' is written to PE.</li>
          </ol>
        </p>
        <p>PE is negated when '0' is written to PE.</p>
        <p>The KS10 FPGA does not implement bus parity detection.
      </td>
      <td align="left" valign="top">
        <p><b>Parity Error</b></p>
        <p>PE is asserted when '1' is written to PE.</p>
        <p>PE is negated when '0' is written to PE.</p>
      </td>
    </tr>
    <tr align="center">
      <td>4</td>
      <td>EE</td>
      <td>R</td>
      <td align="left" valign="top">
        <p><b>ECC Enable</b></p>
        <p>EE is asserted if the last write to the ECC Disable (MSR[ED])
          bit was '0'.
        </p>
        <p>EE is negated if the last write to the ECC Disable (MSR[ED])
          bit was '1'.
        </p>
      </td>
      <td align="left" valign="top">
        <p><b>ECC Enable</b></p>
        <p>Writes are ignored.</p>
      </td>
    </tr>
    <tr align="center">
      <td>5:11</td>
      <td>ECC</td>
      <td>R</td>
      <td align="left" valign="top">
        <p><b>ECC Check Bits</b></p>
        <p>ECC[5:11] contain the 7 ECC check bits from the last
          Uncorrectable Read Error. These check bits are named CP,
          C40, C20, C10, C4, C2, and C1.
        </p>
        <p>Not implemented in the KS10 FPGA.</p>
        <p>Always read as zero by the KS10 FPGA.</p>
      </td>
      <td align="left" valign="top">
        <p><b>Reserved</b></p>
        <p>Writes are Ignored.</p>
      </td>
    </tr>
    <tr align="center">
      <td>12</td>
      <td>PF</td>
      <td>R/W</td>
      <td align="left" valign="top">
        <p><b>Power Fail</b></p>
        <p>PF is asserted at power-up.</p>
        <p>PF is negated by writing '0' to PF.</p>
      </td>
      <td align="left" valign="top">
        <p><b>Power Fail</b></p>
        <p>PF is asserted at power-up.</p>
        <p>PF is negated by writing '0' to PF.</p>
      </td>
    </tr>
    <tr align="center">
      <td>13</td>
      <td>-</td>
      <td>R</td>
      <td align="left" valign="top">
        <p><b>Reserved</b></p>
        <p>Always read as zero.</p>
      </td>
      <td align="left" valign="top">
        <p><b>Reserved</b></p>
        <p>Writes are ignored.</p>
      </td>
    </tr>
    <tr align="center">
      <td>14:27</td>
      <td>ERA[14:27]</td>
      <td>R</td>
      <td align="left" valign="top">
        <p><b>Error Address bits 14:27</b></p>
        <p>Provides address bits 14-27 of the last memory error.</p>
        <p>Not implemented in the KS10 FPGA.</p>
        <p>Always read as zero by the KS10 FPGA.</p>
      </td>
      <td align="left" valign="top">
        <p><b>Reserved</b></p>
        <p>Writes are ignored.</p>
      </td>
    <tr align="center">
    </tr>
    <tr align="center">
      <td>28:34</td>
      <td>ERA[28:34]<br>FCB[28:34]</td>
      <td>R<br>W</td>
      <td align="left" valign="top">
        <p><b>Error Address bits 28-34</b></p>
        <p>Provides address bits 28-34 of the last memory error.</p>
        <p>Not implemented in the KS10 FPGA.</p>
        <p>Always read as zero by the KS10 FPGA.</p>
      </td>
      <td align="left" valign="top">
        <p><b>Force Check Bits</b></p>
        <p>There are 7 ECC check bits named
          CP, C40, C20, C10, C4, C2, and C1;
          and there are 7 FCB bits that are similarly named
          CP, C40, C20, C10, C4, C2, and C1.
        </p>
        <p>When you assert for example, FCB bit C40, the ECC
          check bit C40 is inverted and is re-written to the last memory
          location that was addressed.
        </p>
        <p>This permits robust memory testing as well as memory ECC
          testing.
        </p>
        <p>Not implemented in the KS10 FPGA.</p>
        <p>Writes are ignored by the KS10 FPGA.</p>
        <p>Note: I could be very wrong about how this works.
      </td>
    </tr>
    <tr align="center">
      <td>35</td>
      <td>ERA[35]<br>ED</td>
      <td>R<br>W</td>
      <td align="left" valign="top">
        <p><b>Error Address bit 35</b></p>
        <p>Provides address bit 35 of the last memory error.</p>
        <p>Not implemented in the KS10 FPGA.</p>
        <p>Always read as zero by the KS10 FPGA.</p>
      </td>
      <td align="left" valign="top">
        <p><b>ECC Disable</p></b>
        <p>Writing a '0' to ED asserts the ECC Enable bit (MSR[EE] = '1').</p>
        <p>Writing a '1' to ED negates the ECC Enable bit (MSR[EE] = '0').</p>
      </td>
    </tr>
  </tbody>
</table>

<h2>9.3 MEM: SSRAM Memory Interface</h2>

<p>The KS10 FPGA prototypes have supported two different memory interfaces.
The Xilinx Spartan 6 prototype implemented a 1M x 36-bit NoBL Pipelined
Synchronous Static RAM (SSRAM) while the DE10-nano prototype implemented
a 2M × 18 NoBL Flow-Through Synchronous Static RAM (SSRAM).
</p>

<p>These implementations will be described in the following sections.</p>

<p>Both devices are very high speed memories.</p>

<h3>9.3.1 MEM: x18-bit SSRAM Interface</h3>

<p>The DE10-nano prototype elected to use a slightly more complex
  memory architecture in order to save FPGA pins. This interface
  includes a Cypress CY7C1463KV33 18-bit SSRAM that operates with
  a 2-word burst
</p>

<p>The SSRAM interface operates at four times the CPU clock rate in
  order to perform these burst memory reads and memory writes in a
  single CPU clock cycle.
  In this system, the 36-bit data word is stored in two adjacent
  memory locations.
  Specifically, the burst operation is designed such that the high
  word of memory (DATA[0:17]) is stored first in memory followed by
  the low word of memory (DATA[18:35]).
</p>

<p>The burst mode addressing is relatively simple: the memory address
  is shifted left by 1 bit and is concatinated with A0 as the LSB.
  The high word occupies the even SSRAM addresses (A0 negated) while
  the low word occupies the odd addresses (A0 asserted).
  This is illustrated in the figure below.
</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/mem/ssram_addr_data.png">
  <figcaption><b>Figure 61 - MEM: Burst Mode SSRAM Address and Data Mapping</b></figcaption>
</figure>

<p>Although the SSRAM burst control pin (ADV/LD#) is wired to the FPGA,
  it is not used and is always negated. The output enable signal
  (ssramOE_N) is asserted during both read and write cycles.
  This is permitted per the datasheet.
  The SSRAM controls the data bus direction by pipelining the SSRAM
  Write Enable (SSRAM_WE_N) signal.
</p>

<p>The diagram below illustrates the SSRAM bus cycles that have been
  implemented.
</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/mem/ssram_x18_bus_cycle.png">
  <figcaption><b>Figure 62 - MEM: SSRAM Write Cycle followed by and Read Cycle</b></figcaption>
</figure>

<h4>9.3.1.1 MEM: SSRAM Read and Write Cycles</h4>

<h5>9.3.1.1.1 MEM: SSRAM Read Cycle</h5>

<p>In read cycles, the SSRAM Write Enable (SSRAM_WE_N) is always negated.</p>

<p>In T1:
  <ol>
    <li>At the beginning of T1, the FPGA asserts the address of the
      high-word of memory (DATA[0:17]) on the SSRAM Address Bus.
      SSRAM_A[0] is negated.
    </li>
    <li>At the middle of T1, the SSRAM device samples the address of the
      high-word from the SSRAM Address Bus.
    </li>
  </ol>
</p>

<p>In T2:
  <ol>
    <li>At the beginning of T2, the FPGA asserts the address of the
      low-word of memory (DATA[18:35]) on the SSRAM Address Bus.
      SSRAM_A[0] is asserted.
    </li>
    <li>At the middle of T2, the SSRAM device samples the address of the
      low-word from the SSRAM Address Bus.
    </li>
    <li>At the middle of T2, the SSRAM drives the high-word of data
      (D[0:17]) onto the SSRAM Data bus.
    </li>
  </ol>
</p>

<p>In T3:
  <ol>
    <li>At the beginning of T3, the FPGA captures the high-word of data
      (D[0:17]). SSRAM_A[0] is negated - but this is a "don't care" for
      read cycles.
    </li>
    <li>At the middle of T3, the SSRAM drives the low-word of data
      (D[18:35]) onto the SSRAM Data bus.
    </li>
  </ol>
</p>

<p>In T4:
  <ol>
    <li>At the beginning of T4, the FPGA captures the high-word of data
      (D[18:35]). SSRAM_A[0] is asserted.
    </li>
  </ol>
</p>

<h4>9.3.1.2 MEM: SSRAM Write Cycle</h4>

<p>In T1:
  <ol>
    <li>The FPGA speculatively starts a read cycle because it hasn't
      determined the cycle type before the beginning of T1.
      The data from this read cycle is eventually ignored.
      During T1, The FPGA determines that this is a write cycle and
      prepares for write operation in T2 and later.
    </li>
    <li>At the beginning of T1, the FPGA asserts the address of the
      high-word of  memory (DATA[0:17]) on the SSRAM Address Bus.
      SSRAM_A[0] is negated.
    </li>
    <li>At the middle of T1, the SSRAM device samples the address
      of the high-word from the SSRAM Address Bus.
      Again, this is just speculation.
    </li>
  </ol>
</p>

<p>In T2:
  <ol>
    <li>At the beginning of T2, the FPGA asserts the address of the
      low-word of memory (DATA[18:35]) on the SSRAM Address Bus.
      SSRAM_A[0] is asserted.
      Also, the FPGA asserts SSRAM Write Enable (SSRAM_WE_N) which
      facilitates writing to the low-word of memory.
    </li>
    <li>
      At the middle of T2, the SSRAM device samples the address of the
      low-word from the SSRAM Address Bus.
      Also the SSRAM drives the high-word of data (D[0:17]) onto the
      SSRAM Data bus.
      The data read from the FPGA was speculated incorrectly and is
      ignored by the FPGA.
    </li>
  </ol>
</p>

<p>In T3:
  <ol>
    <li>At the beginning of T3, the FPGA asserts the address of the
      high-word of memory (DATA[0:17]) on the SSRAM Address Bus.
      SSRAM_A[0] is negated.
      Again, the FPGA asserts SSRAM Write Enable (SSRAM_WE_N) which
      facilitates writing to the  high-word of memory.
      Lastly, the FPGA drives the low-word of memory (DATA[18:35])
      on the SSRAM Data Bus.
    </li>
    <li>At the middle of T3, the SSRAM samples SSRAM_D[18:35].</li>
  </ol>
</p>

<p>In T4:
  <ol>
    <li>At the beginning of T4, the FPGA asserts the address of the
      low-word of memory (DATA[18:35]) on the SSRAM Address Bus.
      SSRAM_A[0] is asserted.
      The FPGA negates SSRAM Write Enable which starts a dummy read
      cycle where the data will be available and ignored in the next T1.
      Lastly, the FPGA drives the high-word of memory (DATA[0:17])
      on the SSRAM Data Bus.
    </li>
    <li>At the middle of T4, the SSRAM samples SSRAM_D[0:17].</li>
  </ol>
</p>

<p>From the description, you can observe that A0 is negated in T1,
  is asserted in T2, is negated in T3, and is asserted in T4.
  In other words, A0 just alternates.
</p>

<p>It is also worth noting that the SSRAM is read high-word first because
  the read cycle starts in T1, while the SSRAM is written low-word first
  because the write cycle starts in T2.
</p>

<h3>9.3.2 MEM: 36-bit SSRAM Interface</h3>

<b>This interface supports the older prototype board. It is not
  actively maintained.
</b>

<p>The Xilinx Spartan 6 KS10 Memory Interface is design to accommodate a
  Cypress CY7C1460AV33 1M x 36-bit NoBL Pipelined Synchronous Static RAM
  (SSRAM).
</p>

<p>This memory has a 2 stage pipeline between the address signals
  and the memory array. The device is capable of operating at a
  166 MHz clock rate.
</p>

<p>Because the memory device has a 2 stage pipeline, portions of the
  memory controller operate at four times the CPU clock rate.
  This creates the illusion that memory reads and memory writes
  complete in a single CPU clock cycle.
  For write operations the write enable signal (ssramWE_N) is asserted
  at the beginning (rising edge) of T2.
  The SSRAM device registers the address (ssramADDR[0:19]) and data
  (ssramDATA[0:35]) on the rising edge of the SSRAM Clock (ssramCLK).
  The write operation actually completes two clock cycles later at
  the beginning (rising edge) of T4.
  The address and data buses are generally unstable or contain the
  previous address and data during T1.
</p>

<p>The memWRITE signal controls the SSRAM data bus interface direction.
  If the memWRITE signal is asserted, the FPGA asserts the busDATAI[0:35]
  signals onto the SSRAM data bus. If the memWRITE signal is negated, the
  FPGA tristates SSRAM data bus and the SSRAM data may be read from the
  SSRAM device.
</p>

<h4>9.3.2.1 MEM: SSRAM Read Cycle</h4>

<p>In this mode, the SSRAM device will configure the direction of the
  SSRAM data bus based on the operation of the write enable signal
  (ssramWE_N).
  The data bus will be an output from the SSRAM except for two clock
  cycles after the write enable signal is asserted.
</p>

<p>For reads, the address is sampled continuously but the memory device
  is enabled only in T4.
</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/mem/ssram_read.png">
  <figcaption><b>Figure 63 - MEM: SSRAM Read Cycle</b></figcaption>
</figure>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/mem/ssram_read_timing.png">
  <figcaption><b>Figure 64 - MEM: SSRAM Read Cycle Timing Parameters</b></figcaption>
</figure>

<h4>9.3.2.2 MEM: SSRAM Write Cycle</h4>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/mem/ssram_write.png">
  <figcaption><b>Figure 65 - MEM: SSRAM Write Cycle</b></figcaption>
</figure>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/mem/ssram_write_timing.png">
  <figcaption><b>Figure 66 - MEM: SSRAM Write Cycle Timing Parameters</b></figcaption>
</figure>

<h2>9.4 MEM: Status</h2>

<p>The Memory Controller and Memory is stable with no known deficiencies.</p>

<p>The diagnostic status of the KS10 memory controller (and memory) is
  summarized below:
</p>

<pre>
                           DIAGNOSTIC                             RESULT
----------------------------------------------------------------  ------
DSMMAB0 DECSYSTEM 2020 KS10 1024K MEM DIAG . . . . . . . . . . .  <span style="color: #00b050">Pass</span>
DSMMBA0 DECSYSTEM 2020 BLT/FLOATING 1-0 MEMORY EXERCISER TEST  .  <span style="color: #00b050">Pass</span>
DSMMCB0 DECSYSTEM 2020 FAST AC DIAGNOSTIC  . . . . . . . . . . .  <span style="color: #00b050">Pass</span>
DSMMDC0 DECSYSTEM 2020 MEM DIAG  . . . . . . . . . . . . . . . .  <span style="color: #00b050">Pass</span>
</pre>
<!--
Copyright 2023 Rob Doyle
SPDX-License-Identifier: GPL-2.0
-->

<h1>10 UBA: IO Bus Bridge</h1>

<p>The KS10 FPGA IO Bus Bridge interfaces the peripherals on the IO bus
  to the KS10 backplane bus. In the DEC KS10, the IO Bus was Unibus.
  Here the KS10 FPGA diverts significantly from the DEC design and
  implements a completely different, but compatible IO Bus design.
  This includes register-compatibility and compatible Virtual Address
  to Physical Address translation for the IO Bus.
  For these reasons, I've chosen to call this a IO Bus Bridge instead
  of a  Unibus Adapter - although many places use the term Unibus
  and UBA to maintain consistency with the DEC KS10 documentation.
  This is discussed below.
</p>

<p>The DEC KS10 system architecture supported up to three IO
  Bridges that interfaced the KS10 backplane to standard Unibus
  Devices.
  These UnibusAdapters are commonly referred to as UBA1, UBA3,
  and UBA4; although the KS10 Technical Manual only documents
  the possibility of UBA1 and UBA3.
</p>

<p>Apparently there is a limitation in the KS10 backplane wiring
  that prevents the use of UBA2, but UBA4 works in "non-standard"
  systems.
  TOPS-10 looks for devices on all four but never finds UBA2
  installed. TOPS-20 only looks for UBA1, UBA3, and UBA4.
</p>

<p>Lastly, and most importantly, the DSUBA diagnostic will test
  UBA1, UBA3, and UBA4 per below.
  The KS10 FPGA does implement the mostly undocumented
  Maintenance Loopback Modes as required to pass the DSUBA
  diagnostics.
</p>

<pre>
DECSYSTEM 2020 UNIBUS ADAPTER EXERCISER  [ DSUBA ]
VERSION 0.4, SV=0.3, CPU#=2020, MCV=130, MCO=470, HO=0, KASW=003740 000000

TTY SWITCH CONTROL ? - 0,S OR Y <CR> - 0
SWITCHES = 000000 000000

MEMORY MAP =
FROM     TO          SIZE/K
00000000 03777777       1024


WHICH UNIBUS ADAPTER? (1,3,4):
</pre>

<p>The IO Bus Bridge is fully parameterized so all of these
  configurations are supported by the UBA Verilog module.
  UBA1, UBA3, and UBA4 are implemented in the FPGA.
  Each UBA adapter can currently support up to 5 devices.
</p>

<p>In KS10 systems, UBA1 supports the RH11 Massbus Disk Controller
  exclusively.
  This is done to meet the disk performance requirements.
  UBA3 supports the RH11 Massbus Tape Controller and everything
  else in the KS10 system. For now, UBA4 has four Unibus Exercisers
  (UBE) devices attached which are used to test the UBA.
</p>

<p>The KS10 FPGA IO Bus implementation provides a synchronous
  36-bit non-multiplexed control/address bus and a 36-bit data
  bus whereas Unibus provides an asynchronous 16-bit address bus
  and an 18-bit data bus.
  The KS10 FPGA IO Bus also uses significantly fewer clock cycles
  to implement the IO bus protocol.
</p>

<h2>10.1 UBA: Register Set</h2>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 33 - UBA: Register Summary</b></th></tr>
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="800">
    <tr>
      <th>Register Offset</th>
      <th>Register Name</th>
      <th>Access</th>
      <th>Register Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>763000<br>-<br>763077</td>
      <td><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/IO-Bus-Bridge#uba-paging-memory">UBAPAG</a></td>
      <td>36-bit word<br>(R/W)</td>
      <td align="left">IO Bridge Paging RAM</td>
    </tr>
    <tr>
      <td>763100</td>
      <td><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/IO-Bus-Bridge#uba-status-register-ubasr">UBASR</a></td>
      <td>36-bit word<br>(R/W)</td>
      <td align="left">IO Bridge Status Register</td>
    </tr>
    <tr>
      <td>763101</td>
      <td><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/IO-Bus-Bridge#uba-maintenance-register-ubamr">UBAMR</a></td>
      <td>36-bit word<br>(W)</td>
      <td align="left">IO Bridge Maintenance Register</td>
    </tr>
  </tbody>
</table>

<h3>10.1.1 UBA: Status Register (UBASR)</h3>

<p>The IO Bridge Status Register (UBASR) is a 36-bit IO register located
  at IO Address o763100 and is compatible with the Unibus Status Register
  of the DEC KS10.
</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/uba/csr.png">
  <figcaption><b>Figure 67 - UBA: Status Register (UBASR)</b></figcaption>
</figure>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 34 - UBA: Status Register (UBASR) Definitions - IO Address 763100</b></th></tr>
  <thead>
    <col width="80">
    <col width="80">
    <col width="80">
    <col width="800">
    <tr>
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <th>Description</th>
    </tr>
  </thead>
  <tr align="center">
    <td>18</td>
    <td>TMO</td>
    <td>R/W</td>
    <td align="left">
      <p>Adapter Timeout</p>
      <p>The TMO bit is set under the following conditions:
        <ol>
          <li>Adapter accesses memory that does not exist, or</li>
          <li>Device creates an NPR access with A17 asserted, or</li>
          <li>Device creates an NPR access with A1 asserted, or</li>
          <li>Device creates an NPR access with A0 asserted, or</li>
          <li>Device creates an NPR access with the Page Valid Flag
            negated, or
          </li>
        </ol>
      </p>
      <p>The TMO bit is negated by:
        <ol>
          <li>Writing a one to TMO, or</li>
          <li>Issuing a <em>IO Bridge Clear</em> (UBACSR[INI] = '1')</li>
        </ol>
      </p>
    </td>
  </tr>
  <tr align="center">
    <td>19</td>
    <td>BMD</td>
    <td>R</td>
    <td align="left">
      <p>Bad Memory Data</p>
      <p>Not implemented.</p>
      <p>Always read as zero.</p>
      <p>Writes are ignored.</p>
    </td>
  </tr>
  <tr align="center">
    <td>20</td>
    <td>BPE</td>
    <td>R</td>
    <td align="left">
      <p>Bus Parity Error</p>
      <p>Not implemented.</p>
      <p>Always read as zero.</p>
      <p>Writes are ignored.</p>
    </td>
  </tr>
  <tr align="center">
    <td>21</td>
    <td>NXD</td>
    <td>R/W</td>
    <td align="left">
      <p>Non Existent Device</p>
      <p>The NXD bit is asserted when accessing an IO device attached to
        this IO Bridge that does not exist; i.e., no IO device
        acknowledges a request at the IO address that was provided.
      </p>
      <p>The NXD bit is negated by:
        <ol>
          <li>Writing a one to NXD, or</li>
          <li>Issuing a <em>IO Bridge Clear</em> (UBACSR[INI] = '1')</li>
        </ol>
      </p>
    </td>
  </tr>
  <tr align="center">
    <td>22</td>
    <td>-</td>
    <td>-</td>
    <td align="left">
      <p>Reserved</p>
      <p>Always read as zero.</p>
      <p>Writes are ignored.</p>
    </td>
  </tr>
  <tr align="center">
    <td>23</td>
    <td>-</td>
    <td>-</td>
    <td align="left">
      <p>Reserved</p>
      <p>Always read as zero.</p>
      <p>Writes are ignored.</p>
    </td>
  </tr>
  <tr align="center">
    <td>24</td>
    <td>HI</td>
    <td>R</td>
    <td align="left">
      <p>HI Interrupt</p>
      <p>HI is asserted when there is an active IRQ on BR7 or BR6.</p>
      <p>Writes are ignored.</p>
    </td>
  </tr>
  <tr align="center">
    <td>25</td>
    <td>LO</td>
    <td>R</td>
    <td align="left">
      <p>LO Interrupt</p>
      <p>LO is asserted when there is an active IRQ on BR5 or BR4.</p>
      <p>Writes are ignored.</p>
    </td>
  </tr>
  <tr align="center">
    <td>26</td>
    <td>PWR</td>
    <td>R</td>
    <td align="left">
      <p>Power Fail</p>
      <p>The PWR bit is asserted when any of the IO devices asserts the
        ACLO signal; otherwise PWR is negated.
      </p>
      <p>None of the proper IO devices generate the ACLO signal, however
        the PWR bit is tested by the Unibus Exerciser (UBE) in DSUBA
        TEST45.
      </p>
      <p>The KS10 FPGA version of the IO Bus does not implement the
        Unibus DCLO signal since it is not used by anything and is not
        tested.
      <p>
      <p>Writes are ignored.</p>
    </td>
  </tr>
  <tr align="center">
    <td>28</td>
    <td>DXF</td>
    <td>R/W</td>
    <td align="left">
      <p>Disable Transfer</p>
      <p>Not implemented.</p>
      <p>DXF is asserted by writing a '1' to DXF.</p>
      <p>DXF is negated by:
        <ol>
          <li>Writing a '0' to DXF, or</li>
          <li>Issuing a <em>IO Bridge Clear</em> (UBACSR[INI] = '1')</li>
        </ol>
      </p>
    </td>
  </tr>
  <tr align="center">
    <td>29</td>
    <td>INI</td>
    <td>R/W</td>
    <td align="left">
      <p>Initialize. AKA <em>IO Bridge Clear</em></p>
      <p>Writing '1' to INI resets all devices on this IO Bridge.</p>
      <p>The KS10 has a one-shot that asserts this signal for 1 μS.
        This bit remains asserted only for that period.
      </p>
    </td>
  </tr>
  <tr align="center">
    <td>30:32</td>
    <td>PIH</td>
    <td>R/W</td>
    <td align="left">
      <p>Priority Interrupt High</p>
      <p>PIH maps the priority of the high priority device interrupts,
        devINTR[7] and devINTR[6], to the CPU interrupt priority defined
        by the PIH register.
      </p>
      <p>PIH is set by writing to this register.</p>
      <p>PIH is cleared by:
        <ol>
          <li>Writing a zero to PIH, or</li>
          <li>Issuing an <em>IO Bridge Clear</em> (UBACSR[INI] = '1').</li>
        </ol>
      </p>
      <p>Note: There are seven CPU interrupt priorities - Priority 1
        through Priority 7.
      </p>
      <p>Setting PIH to 0 disables all high priority interrupts from
        this IO Bridge.
      </p>
    </td>
  </tr>
  <tr align="center">
    <td>33:35</td>
    <td>PIL</td>
    <td>R/W</td>
    <td align="left">
      <p>Priority Interrupt Low</p>
      <p>PIL maps the priority of the low priority device interrupts,
        devINTR[5] and devINTR[4], to the CPU interrupt priority defined
        by the PIL register.
      </p>
      <p>PIL is set by writing to this register.</p>
      <p>PIL is cleared by:
        <ol>
          <li>Writing a zero to PIL, or</li>
          <li>Issuing an <em>IO Bridge Clear</em> (UBACSR[INI] = '1').</li>
        </ol>
      </p>
      <p>Note: There are seven CPU interrupt priorities - Priority 1
        through Priority 7.
      </p>
      <p>Setting PIL to 0 disables all low priority interrupts from
        this IO Bridge.
      </p>
    </td>
  </tr>
</table>

<h3>10.1.2 UBA: Maintenance Register (UBAMR)</h3>

<p>The IO Bridge Maintenance Register (UBAMR) is a 36-bit IO register
  located at IO Address o763101 and controls the maintenance loopback
  feature of the IO Bus Bridge.
  The UBAMR is compatible with the Unibus Maintenance Register of the
  DEC KS10.
  Only some of the Maintenance Loopback features of the IO Bridge
  is implemented as required to pass the DSUBA diagnostics.
</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/uba/mr.png">
  <figcaption><b>Figure 68 - UBA: Maintenance Register (UBAMR)</b></figcaption>
</figure>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 35 - UBA: Maintenance Register (UBAMR) Definitions - IO Address 763101</b></th></tr>
  <thead>
    <col width="51">
    <col width="79">
    <col width="41">
    <col width="855">
    <tr>
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>0:34</td>
      <td>-</td>
      <td>-</td>
      <td align="left">
        <p>Reserved.</p>
        <p>Always read as zero.</p>
        <p>Writes are ignored.</p>
      </td>
    </tr>
    <tr align="center">
      <td>35</td>
      <td>MAINT</td>
      <td>W</td>
      <td align="left">
        <p>Maintenance Mode</p>
        <p>MAINT is asserted by writing a '1' to MAINT.</p>
        <p>MAINT is negated by:
          <ol>
            <li>Writing a '0' to MAINT, or</li>
            <li>Issuing a <em>IO Bridge Clear</em> (UBACSR[INI] = '1')</li>
          </ol>
        </p>
        <p>Always read as zero.</p>
      </td>
    </tr>
  </tbody>
</table>

<h2>10.2 UBA: Address Translation (Paging)</h2>

<p>The KS10 supports a 20-bit physical address while the IO devices
  only support a limited 16-bit address. The IO Bus Bridge provides
  a Paging mechanism that allows IO devices to access the entire
  physical memory of the KS10.
  This address translation is illustrated below.
</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/uba/paging.png">
  <figcaption><b>Figure 69 - UBA: Address Translation (Paging)</b></figcaption>
</figure>

<p>Please be aware that KS10 address and data is big-endian
  (Bit 0, on the left, is the Most Significant Bit (MSB)) while
  the IO Bus address and data (like Unibus) is little-endian
  (Bit 0, on the right, is the Least Significant Bit (LSB)).
</p>

<h3>10.2.1 UBA: Paging Memory (UBAPAG)</h3>

<p>The Address Translation is managed by a Translation (Paging)
  Memory that is located on the IO Bus Bridge.
</p>

<p>The IO Bus Page Translation Memory is a sequence of memory
  locations at IO Address o76300 – o763077 and is register-compatible
  with the Unibus Paging Memory of the DEC KS10.
</p>

<p>The paging memory is a lookup table that is used to translate the
  IO Virtual Address to the KS10 Physical Address. For each of the 64
  Virtual Pages there are a possible 2048 Physical Pages.
</p>

<p>The format of the IO Bridge Paging Memory when written is
  summarized below.
</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/uba/paging_write.png">
  <figcaption><b>Figure 70 - UBA: Paging RAM (Write)</b></figcaption>
</figure>

<p>The format of the IO Bridge Paging Memory when read is summarized below.</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/uba/paging_read.png">
  <figcaption><b>Figure 71 - UBA: Paging RAM (Read)</b></figcaption>
</figure>

<p>The bit definitions of the Paging RAM are defined below. The
  "Read Reverse", "Enable 16-bit IO Transfers", and "Fast Transfer Mode"
  bits in the paging RAM control the type of KS10 Bus to IO Bus
  (Unibus) translation that occurs in the IO Bridge.
</p>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 36 - UBA: Paging RAM Definitions - IO Addresses 763000-763077</b></th></tr>
  <thead>
    <col width="80">
    <col width="80">
    <col width="80">
    <col width="800">
    <tr>
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <th>Description</th>
    </tr>
  </thead>
  <tr align="center">
    <td>5/18</td>
    <td>RRV</td>
    <td>R/W</td>
    <td align="left">
      <p>Read Reverse</p>
      <p>In normal mode (not "Read Reverse" mode), when a 16-bit or
        18-bit NPR operation occurs, the access  to the Even Word occurs
        first and writes the entire 36-bit word. The access to the
        Odd Word is a Read-Pause-Write (or Read/Modify/Write) access.
        In Read Reverse mode, when a 16-bit or 18-bit Word is being
        accessed, the access to the Odd Word occurs first and is a
        Read-Pause-Write (or Read/Modify/Write) access. The access to
        the Even Word is also a Read-Pause-Write (or Read/Modify/Write)
        access.
      </p>
    </td>
  </tr>
  <tr align="center">
    <td>6/19</td>
    <td>E16</td>
    <td>R/W</td>
    <td align="left">
      <p>Enable 16-bit</p>
      <p>Enable 16-bit NPR operations and disable 18-bit NPR operations.</p>
    </td>
  </tr>
  <tr align="center">
    <td>7/20</td>
    <td>FTM</td>
    <td>R/W</td>
    <td align="left">
      <p>Fast Transfer Mode.</p>
      <p>In this mode, reads from even words on Unibus are stored in the
        UBA and not immediately transferred to memory. When the odd word
        is accessed, the even word and odd word is transferred in a
        single 36-bit KS10 operation.
        This is used by the RH11 to efficiently transfer data been
        memory and disk drives. This is implemented as required for the
        maintenance loopback diagnostics.
      </p>
      <p>This bit is ignored for IO Bus transactions which are always
        36-bit.
      </p>
    </td>
  </tr>
  <tr align="center">
    <td>8/21</td>
    <td>VLD</td>
    <td>R/W</td>
    <td align="left">
      <p>Page valid.</p>
      <p>This bit is set when the page data is loaded.</p>
    </td>
  </tr>
  <tr align="center">
    <td>16:26<br>25:36</td>
    <td>PPM</td>
    <td>R/W</td>
    <td align="left">Physical Page Number.</td>
  </tr>
</table>

<h3>10.2.2 UBA: Page Failure</h3>

<p>An IO Bridge Page Failure occurs when:
  <ol>
    <li>IO Address Bit 17 is asserted. This bit must be zero for a memory
      operation.
    </li>
    <li>The paging data for this page is requests Fast Transfer Mode (FTM)
      and IO Address Bit 0 is asserted.
    </li>
    <li>The paging data for this page is requests Fast Transfer Mode (FTM)
      and IO Address Bit 1 is asserted.
    </li>
    <li>The paging data for this page is not valid (see VLD bit).</li>
  </ol>
</p>

<p>Paging only occurs on memory operations and never occurs on IO
  operations.
</p>

<p>In Fast Transfer Mode (FTM), the device transfers 36-bit data
  and the two LSBs must be zero.
  The more modern term for this would be an "alignment error".
</p>

<h2>10.3 UBA: IO Data Translation</h2>

<p>The KS10 supports 36-bit IO addressing to internal devices,
  16/18-bit IO addressing to UBA devices, and 8-bit addressing
  to UBA devices.
</p>

<p>The DEC UBA data translation between the KS10 Backplane Bus
  and IO Bus is governed by a few rules:
  <ol>
    <li>In normal mode (not "Read Reverse" mode), when a 16-bit or 18-bit
      NPR operation occurs, the access to the Even Word normally occurs
      first and is a normal access. The access to the Odd Word is a
      Read-Pause-Write (or Read/Modify/Write) access.
    </li>
    <li>In Read Reverse mode, when a 16-bit or 18-bit NPR operation occurs,
      the access to the Odd Word occurs first and is a Read-Pause-Write
      (Read/Modify/Write) access. The access to the Even Word is also a
      Read-Pause-Write (Read/Modify/Write) access.
    </li>
    <li>In normal mode (not "Read Reverse" mode), when a Byte is being
      accessed, the access to the Even Word Low Byte occurs first and is a
      normal access. The accesses to the Even Word High Byte,
      Odd Word Low Byte, Odd Word High Byte follow in order and are
      Read-Pause-Write(Read/Modify/Write) accesses.
    </li>
    <li>In Fast Transfer Mode, accesses to Even Words are stored by the
      IO Bridge. When the Odd Word is accessed, the 36-bit result of these
      two operations are combined into a single 36-bit access.
    </li>
  </ol>
</p>

<p>Note: I don't really know if Read Reverse mode works with Byte
  Transfers or works in Fast Transfer Mode.
</p>

<p>Byte and Word translation is based on the two LSBs of the IO
  address and is illustrated below.
</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/uba/byteword.png">
  <figcaption><b>Figure 72 - UBA: Byte and Word Translation into a 36-bit Word</b></figcaption>
</figure>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 37 - UBA: Byte and Word Address Translation</b></th></tr>
  <thead>
    <col width="80">
    <col width="80">
    <col width="80">
    <col width="800">
    <tr>
      <th>BYTE<br>OP</th>
      <th>UBA<br>A1</th>
      <th>UBA<br>A0</th>
      <th>UBA Transaction Description</th>
    </tr>
  </thead>
  <tr align="center">
    <td>0</td>
    <td>0</td>
    <td>0</td>
    <td align="left">Even word</td>
  </tr>
  <tr align="center">
    <td>0</td>
    <td>1</td>
    <td>0</td>
    <td align="left">Odd word</td>
  </tr>
  <tr align="center">
    <td>1</td>
    <td>0</td>
    <td>0</td>
    <td align="left">Even word, low byte</td>
  </tr>
  <tr align="center">
    <td>1</td>
    <td>0</td>
    <td>1</td>
    <td align="left">Even word, high byte</td>
  </tr>
  <tr align="center">
    <td>1</td>
    <td>1</td>
    <td>0</td>
    <td align="left">Odd word, low byte</td>
  </tr>
  <tr align="center">
    <td>1</td>
    <td>1</td>
    <td>1</td>
    <td align="left">Odd word, high byte</td>
  </tr>
</table>

<p>Having acknowledged the DEC UBA design, the KS10 FPGA is not implemented
  the same way. As noted previously, the KS10 FPGA IO Bus is 36-bit wide and
  does not require the IO Bus Bridge to perform any of these data translation
  operations. The interface and IO translation between the IO device and the
  KS10 backplane is performed by the device. For example, the RH11 always
  operates in Fast Transfer Mode.
</p>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 38 - UBA: Supported Device NPR Operations</b></th></tr>
  <thead>
    <col width="80">
    <col width="80">
    <col width="80">
    <col width="80">
    <col width="720">
    <tr>
      <th>Device</th>
      <th>NPR<br>Mode</th>
      <th>NPR<br>In</th>
      <th>NPR<br>Out</th>
      <th>Comments</th>
    </tr>
  </thead>
  <tr align="center">
    <td>DUP11</td>
    <td>N/A</td>
    <td>No</td>
    <td>No</td>
    <td align="left">Does not support NPR operations.</td>
  </tr>
  <tr align="center">
    <td>DZ11</td>
    <td>N/A</td>
    <td>No</td>
    <td>No</td>
    <td align="left">Does not support NPR operations.</td>
  </tr>
  <tr align="center">
    <td>KMC11</td>
    <td>RPW</td>
    <td>Yes</td>
    <td>Yes</td>
    <td align="left">Supports both memory and IO NPR operations.</td>
  </tr>
  <tr align="center">
    <td>LP20</td>
    <td>RPW</td>
    <td>Yes</td>
    <td>No</td>
    <td align="left">
      <p>Supports NPR operations to load translation RAM and to
        transfer printer data from memory to the character buffer.
      </p>
    </td>
  </tr>
  <tr align="center">
    <td>RH11</td>
    <td>FTM</td>
    <td>Yes</td>
    <td>Yes</td>
    <td align="left">Always Fast Transfer Mode (FTM)</td>
  </tr>
  <tr align="center">
    <td>UBE</td>
    <td>FTM<br>RPW<br>RRV</td>
    <td>Yes</td>
    <td>Yes</td>
    <td align="left">Testing only.</td>
  </tr>
</table>

<h2>10.4 UBA: DSUBA Transcripts</h2>

<h3>10.4.1 UBA: DSUBA Transcript With No UBEs Attached</h3>

<pre>
SMMON CMD - DSUBA

DECSYSTEM 2020 UNIBUS ADAPTER EXERCISER  [ DSUBA ]
VERSION 0.4, SV=0.3, CPU#=2020, MCV=130, MCO=470, HO=0, KASW=003740 000000

TTY SWITCH CONTROL ? - 0,S OR Y <CR> - 0
SWITCHES = 000000 000000

MEMORY MAP =
FROM     TO          SIZE/K
00000000 03777777       1024


WHICH UNIBUS ADAPTER? (1,3,4):1


***** NO EXERCISERS ON UNIBUS *****

 - TESTING UNIBUS ADAPTER 1


***** WARNING: NO EXERCISERS ON BUS,-UBE MEDIATED TESTS ABORTED *****
END PASS 1.
</pre>

<h3>10.4.2 UBA: DSUBA Transcript With UBEs Attached</h3>

<p>Although there seems to be address definitions and interrupt
  definitions 12 Unibus Exercisers (UBEs), the DSUBA diagnostic
  probes for them in order and only uses the first four that are
  found - even if more are provided.
</p>

<pre>
SMMON CMD - DSUBA

DECSYSTEM 2020 UNIBUS ADAPTER EXERCISER  [ DSUBA ]
VERSION 0.4, SV=0.3, CPU#=2020, MCV=130, MCO=470, HO=0, KASW=003740 000000

TTY SWITCH CONTROL ? - 0,S OR Y <CR> - 0
SWITCHES = 000000 000000

MEMORY MAP =
FROM     TO          SIZE/K
00000000 03777777       1024


WHICH UNIBUS ADAPTER? (1,3,4):4

UBE     BASE ADDRESS    VECTOR
______________________________
01      4770000         0510
02      4770020         0520
03      4770040         0530
04      4770060         0540

END PASS 1.
</pre>

<h2>10.5 UBA: Status</h2>

<p>The diagnostic status of the KS10 IO Bus Bridge is summarized below:</p>

<pre>
                           DIAGNOSTIC                            Result
---------------------------------------------------------------- ------
DSUBAC0 DECSYSTEM 2020 UNIBUS ADAPTER EXERCISER  . . . . . . . . <span style="color: #00b050">Pass</span>
</pre>
<!--
Copyright 2023 Rob Doyle
SPDX-License-Identifier: GPL-2.0
-->

<h1>11 RH: Massbus Controller</h1>

<p>In-essence, the RH11 is a Unibus to Massbus bus bridge.</p>

<p>The KS10 FPGA includes one or two RH11 Massbus Controllers - depending
  on how the KS10 FPGA is configured. In the KS10 system, one RH11 is
  attached to the UBA1 Unibus Bridge and provides a Massbus interface
  to up 8 Disk Drives.
  An optional second RH11 is attached to UBA3 and provides a Massbus
  interface to control up to 8 Tape Controllers (or Tape Formatters).
</p>

<p>There were several variants of the RH11; most of them were intended
  for use in PDP-11 systems.
  Of these variants, the RH11-C was created for use in the KS10 and uses
  the M9724-YA card which adds a Unibus "Bus Hog" mode (enabled by a jumper)
  that greatly improves the performance of Disk Drives.
  In "Bus Hog" mode, the RH11-C can do unarbitrated Unibus block transfers.
  Normally, the RH11-C that interfaces with the Disk Drives is configured
  for "Bus Hog" mode while the RH11-C that is controlling the Tape Drives
  is not configured for "Bus Hog" mode.
  Note: when the RH11-C is configured in "Bus Hog" mode, the RH11-C can
  be the only peripheral device attached to that Unibus since the DMA
  (or as DEC call it: "NPR") operations are unarbitrated.

<p>The KS10 FPGA always arbitrates IO Bus accesses; therefore this
  "Bus Hog" mode is not implemented.
</p>

<p>Lastly, the KS10 FPGA "Massbus" implementation looks nothing like
  the DEC "Massbus".
  The KS10 FPGA implementation is a 36-bit wide synchronous bus that
  is similar to the KS10 Backplane Bus and the KS10 FPGA IO Bus
  implementation.
</p>

<p>The following RH11 documentation is available:
  <ul>
    <li><a href="https://bitsavers.org/pdf/dec/unibus/RH11-B_revA_Engineering_Drawings_Aug1982.pdf">RH11-B Engineering Drawings (Schematic), Rev A, 1977</a></li>
    <li><a href="https://bitsavers.org/pdf/dec/unibus/RH11-C_Engineering_Drawings.pdf">RH11-C Engineering Drawings (Schematic), Rev A, 1977</a></li>
    <li><a href="https://bitsavers.org/pdf/dec/unibus/RH11-AB_Rev_J_Engineering_Drawings.pdf">RH11-A, RH11-B Engineering Drawings (Schematic), Rev J, 1978</a></li>
    <li><a href="http://www.bitsavers.org/pdf/dec/unibus/RH11-AB_Engineering_Drawings_Apr78.pdf">RH11-A, RH11-B Engineering Drawings (Schematic), Rev K, 1978</a></li>
    <li><a href="http://www.bitsavers.org/pdf/dec/unibus/RH11-AB_OptionDescr.pdf">RH11-A, RH11-B Option Description, Rev B, 1979</a></li>
    <li><a href="http://www.bitsavers.org/pdf/dec/unibus/RH11_Peripheral_Controller_Course.pdf">RH11 Peripheral Controller Course Documents, 1979</a></li>
    <li><a href="https://manx-docs.org/collections/antonio/arc-db/EY-D3024-WB-001.pdf">RH11/RH70 Massbus Controllers - A Self-Paced Course, 1979</a></li>
  </ul>
</p>

<p>The RH11 FPGA implementation is fully parameterized and may be
  configured as follows:
</p>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 39 - RH: Configuration</b></th></tr>
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="250">
    <tr>
      <th>Device</th>
      <th>UBA</th>
      <th>Interrupt</th>
      <th>Interrupt Vector</th>
      <th>Base Address</th>
      <th>Use</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>RH11 #1</td>
      <td>UBA1</td>
      <td>6</td>
      <td>000254</td>
      <td>776700</td>
      <td align="left">Disk Controller</td>
    </tr>
    <tr align="center">
      <td>RH11 #3</td>
      <td>UBA3</td>
      <td>6</td>
      <td>000224</td>
      <td>772440</td>
      <td align="left">Tape Controller</td>
    </tr>
  </tbody>
</table>

<p>The Massbus Interface between the RH11 and the disk and tape devices
  is implemented as a SystemVerilog 'interface' which encapsulates the
  Massbus signals.
  This interface does support both disk drives and tape drives.
</p>

<h2>11.1 RH: Register Set Summary</h2>

<p>The RH11 Massbus Controller exposes two different types of registers
  to the programmer:
  <ul>
    <li>Controller Registers that are located in the RH11 Massbus
      Controller that apply to all disk/tape drives, and
    </li>
    <li>Device Registers that are located inside the individual
      disk/tape drives and apply only to that device.
    </li>
  </ul>
</p>

<p>In a real KS10, the Controller Registers were part of the RH11
  Controller and the Device Registers were located in the disk drives
  or tape drives on the device side of the Massbus cabling.
  This hierarchy is maintained in the KS10 FPGA although the Massbus
  cabling is more a logical concept than a physical implementation.
</p>

<p>The RH11 Massbus Controller maintains state and reports status
  that is applicable to the entire Massbus system. For example the
  Controller RPCS2 register has 3 bits which select which of the 8
  disk/tape devices is addressed to receive commands or report status.
  That controller state includes the following registers:
</p>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 40 - RH: Device Registers</b></th></tr>
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="450">
    <tr>
      <th>Unibus<br>Address</th>
      <th>Register<br>Name</th>
      <th>R/W</th>
      <th>Register Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td><br>776700<br>772440</br></td>
      <td>
        <a href="https://github.com/KS10FPGA/KS10FPGA/wiki/RH11-Massbus-Controller#rh11-control-and-status-1-rhcs1-register">RHCS1</a><br>
        <a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Disk-Controller-(RP)#rpxx-control-and-status-1-register-rpcs1">RPCS1</a><br>
        <a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Tape-Controller-(MT)#mt-control-and-status-1-register-mtcs1">MTCS1</a>
      </td>
      <td>R/W</td>
      <td align="left">
        <p>Control and Status Register #1</p>
        <p>Portions of this register are in the RH11. Portions of this
          register are in the Massbus device and vary by device.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>776702<br>772442</td>
      <td>
        <a href="https://github.com/KS10FPGA/KS10FPGA/wiki/RH11-Massbus-Controller#rh11-word-count-rhwc-register">RHWC</a>
      </td>
      <td>R/W</td>
      <td><p align="left">Word Count Register</td>
    </tr>
    <tr align="center">
      <td>776704<br>772444</td>
      <td><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/RH11-Massbus-Controller#rh11-word-count-rhba-register">RHBA</a></td>
      <td>R/W</td>
      <td align="left">Bus Address Register</td>
    </tr>
    <tr align="center">
      <td>776710<br>772450</td>
      <td><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/RH11-Massbus-Controller#rh11-control-and-status-2-rhcs2-register">RHCS2</a></td>
      <td>R/W</td>
      <td align="left">Control and Status Register #2</td>
    </tr>
    <tr align="center">
      <td>776722<br>772462</td>
      <td><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/RH11-Massbus-Controller#rh11-data-buffer-rhdb-register">RHDB</a></td>
      <td>R/W</td>
      <td align="left">Data Buffer Register</td>
    </tr>
  </tbody>
</table>

<h2>11.2 RH: Massbus Register Set</h2>

<p>The Massbus register are mapped at various locations in the RH11
  address space.
  In implementation, a ROM maps IO Bus addresses (Unibus) to Massbus
  addresses.
</p>

<p>The exact details of Massbus registers depend on the types of devices
  that are attached to the Massbus - the RH11 just passes the Massbus
  registers  through the RH11 interface.
  Note: RPxx disk drives are different that RMxx disk drives;
  and tape drives are different than disk drives.
</p>

<p>The Massbus Register addresses are summarized below:</p>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 41 - RH: Massbus Register Address Cross Reference</b></th></tr>
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="300">
    <tr>
      <th>Reg # (octal)</th>
      <th>RP Register Name</th>
      <th>RM Register Name</th>
      <th>TU Register Name</th>
      <th>Comment</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>0</td>
      <td>RPCS1</td>
      <td>RMCS1</td>
      <td>MTCS1</td>
      <td align="left">Compatible between RP, RM, and TU.</td>
    </tr>
    <tr align="center">
      <td>1</td>
      <td>RPDS</td>
      <td>RMDS</td>
      <td>MTDS</td>
      <td align="left">Compatible between RP, RM, and TU.</td>
    </tr>
    <tr align="center">
      <td>2</td>
      <td>RPER1</td>
      <td>RMER1</td>
      <td>MTER</td>
      <td align="left">Compatible between RP, RM, and TU.</td>
    </tr>
    <tr align="center">
      <td>3</td>
      <td>RPMR</td>
      <td>RMMR1</td>
      <td>MTMR</td>
      <td align="left">Compatible between RP, RM, and TU.</td>
    </tr>
    <tr align="center">
      <td>4</td>
      <td>RPAS</td>
      <td>RMAS</td>
      <td>-</td>
      <td align="left"></td>
    </tr>
    <tr align="center">
      <td>5</td>
      <td>RPDA</td>
      <td>RMDA</td>
      <td>MTFC</td>
      <td align="left"></td>
    </tr>
    <tr align="center">
      <td>6</td>
      <td>RPDT</td>
      <td>RMDT</td>
      <td>MTDT</td>
      <td align="left">Compatible between RP, RM, and TU.</td>
    </tr>
    <tr align="center">
      <td>7</td>
      <td>RPLA</td>
      <td>RMLA</td>
      <td>MTCC</td>
      <td align="left"></td>
    </tr>
    <tr align="center">
      <td>10</td>
      <td>RPSN</td>
      <td>RMSN</td>
      <td>MTSN</td>
      <td align="left">Compatible between RP, RM, and TU.</td>
    </tr>
    <tr align="center">
      <td>11</td>
      <td>RPOF</td>
      <td>RMOF</td>
      <td>MTTC</td>
      <td align="left"></td>
    </tr>
    <tr align="center">
      <td>12</td>
      <td>RPDC</td>
      <td>RMDC</td>
      <td>-</td>
      <td align="left"></td>
    </tr>
    <tr align="center">
      <td>13</td>
      <td>RPCC</td>
      <td>RMHR</td>
      <td>-</td>
      <td align="left">RMHR is read-write whereas RPCC is read-only.</td>
    </tr>
    <tr align="center">
      <td>14</td>
      <td>RPER2</td>
      <td>RMMR2</td>
      <td>-</td>
      <td align="left">RPER2 and RMER2 are compatible since neither is
        implemented.
      </td>
    </tr>
    <tr align="center">
      <td>15</td>
      <td>RPER3</td>
      <td>RMER2</td>
      <td>-</td>
      <td align="left">
        RPER3 and RMER2 are compatible since neither is implemented.
        The RMER2 is read-only but maybe nobody will notice.
      </td>
    </tr>
    <tr align="center">
      <td>16</td>
      <td>RPEC1</td>
      <td>RMEC1</td>
      <td>-</td>
      <td align="left"></td>
    </tr>
    <tr align="center">
      <td>17</td>
      <td>RPEC2</td>
      <td>RMEC2</td>
      <td>-</td>
      <td align="left"></td>
    </tr>
  </tbody>
</table>

<h3>11.2.1 RH: Control and Status #1 (RHCS1) Register</h3>

<p>This register provides high level control and status of the disk/tape
  system.
</p>

<p>This register may be accessed as a byte or a word.</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/rh11/cs1.png">
  <figcaption><b>Figure 73 - RH: Control and Status #1 Register (RHCS1)</b></figcaption>
</figure>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 42 - RH: Control and Status Register #1 (RHCS1) – IO Address 776700</b></th></tr>
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="450">
    <tr>
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>15</td>
      <td>SC</td>
      <td>R</td>
      <td align="left">
        <p>Special Conditions</p>
        <p>SC is asserted under the following conditions:
          <ol>
            <li>A Transfer Error (RHCS1[TRE]) occurs, or</li>
            <li>A Massbus Control Parity Error (RHCS1[CPE]) occurs, or</li>
            <li>An Attention signal from the drive (RPDS[ATA]) occurs.</li>
          </ol>
        </p>
        <p>SC is combinatorially derived from those registers –
          clearing that register will clear SC. This will cause an
          interrupt if Ready (RHCS1[RDY]) is also asserted.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>14</td>
      <td>TRE</td>
      <td>R/W</td>
      <td align="left">
        <p>Transfer Error</p>
        <p>TRE is asserted when any of the following bits transition to
          asserted:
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
        </p>
        <p>TRE is negated by:
          <ol>
            <li>Writing a '0' to TRE, or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'),
              or
            </li>
            <li>Asserting <em>Controller Clear</em> (RHCS2[CLR] = '1'),
              or
            </li>
            <li>Asserting <em>Error Clear</em>.</li>
          </ol>
        </p>
        <p>Note: These transitions are not detected independently.
          The big “OR” comes before the edge detection – not after.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>13</td>
      <td>CPE</td>
      <td>R</td>
      <td align="left">
        <p>Controller Bus Parity Error</p>
        <p>A CPE is created by a Massbus device that is sending incorrect
          parity on the Massbus Control Bus to the RH11.
        </p>
        <p>The KS10 FPGA does not implement parity on Massbus, so the
          Massbus devices simply force parity errors.
        </p>
        <p>CPE is asserted by:
          <ol>
            <li>Reading a Massbus register on a RM-type Disk Drive when
              with any of the Invert Parity Check bits asserted
              (RMCS3[IPCK] != 0).
            </li>
            <li>Reading a Massbus register in the TM02/TM03 Tape Controller
              when the Maintenance Register is configured for even parity
              ((MTMR[MM] = '1') and (MTMR[MOP] = 2)). This is tested by
              DSTUA TST10.
            </li>
          </ol>
        </p>
        <p>CPE is negated by:
          <ol>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or </li>
            <li>Asserting <em>Controller Clear</em> (RHCS2[CLR] = '1')</li>
          </ol>
        </p>
        <p>Writes ignored.</p>
        <p>
          Apparently an RP-type Disk Drives cannot generate intentionally
          incorrect parity to test the RH11.
        </p>
    </tr>
    <tr align="center">
      <td>12</td>
      <td>-</td>
      <td>R</td>
      <td align="left">
        <p>Reserved</p>
        <p>Writes ignored.</p>
        <p>Always read as zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>11</td>
      <td>DVA</td>
      <td>R</td>
      <td align="left">
        <p>Drive Available.</p>
        <p>See device.</p>
      </td>
    </tr>
    <tr align="center">
      <td>10</td>
      <td>PSEL</td>
      <td>R/W</td>
      <td align="left">
        <p>Port Select</p>
        <p>Not implemented.</p>
        <p>PSEL is asserted by writing to '1' to PSEL when ready
          (RHCS1[RDY] = '1').
        </p>
        <p>PSEL is negated when:
          <ol>
            <li>Writing '0' to PSEL when the device is ready
              (RHCS1[RDY] = '1'), or
            </li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or</li>
            <li>Asserting <em>Controller Clear</em> (RHCS2[CLR] = '1').</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>9-8</td>
      <td>A[17:16]</td>
      <td>R/W</td>
      <td align="left">
        <p>Address Extension Bits. See RHBA Register.</p>
        <p>A[17:16] may be modified by writing when ready (RHCS1[RDY]
          asserted).
        </p>
        <p>A[17:16] is incremented as part of the RHBA register.</p>
        <p>A[17:16] is negated when:
          <ol>
            <li>Writing to '00' to A[17:16] when the device is ready
              (RHCS1[RDY] = '1'), or
            </li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or</li>
            <li>Asserting <em>Controller Clear</em> (RHCS2[CLR] = '1').</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>7</td>
      <td>RDY<br>(DONE)</td>
      <td>R</td>
      <td align="left">
        <p>Ready</p>
        <p>RDY is negated when a command starts execution.</p>
        <p>RDY is asserted when:
          <ol>
            <li>When the command has completed, or </li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'),
              or
            </li>
            <li>Asserting <em>Controller Clear</em> (RHCS2[CLR] = '1').</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>6</td>
      <td>IE</td>
      <td>R/W</td>
      <td align="left">
        <p>Interrupt Enable</p>
        <p>IE is asserted by writing a '1' to IE.</p>
        <p>IE is negated by:
          <ol>
            <li>Writing '0' to IE, or </li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'),
              or
            </li>
            <li>Asserting <em>Controller Clear</em> (RHCS2[CLR] = '1'),
              or
            </li>
            <li>An Interrupt Acknowledge bus cycle.</li>
          </ol>
        <p>Note: Asserting RHCS1[RDY] and IE simultaneously causes an
          immediate interrupt.
        </p>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>5-1</td>
      <td>FUN</td>
      <td>R/W</td>
      <td align="left">
        <p>Function</p>
        <p>See device.</p>
      </td>
    </tr>
    <tr align="center">
      <td>0</td>
      <td>GO</td>
      <td>R/W</td>
      <td align="left">
        <p>GO</p>
        <p>See device.</p>
      </td>
    </tr>
  </tbody>
</table>

<h3>11.2.2 RH: Word Count (RHWC) Register</h3>

<p>The program loads the RPWC Register with the two-complement number
  of the words to be read from or written to the disk/tape drive.
</p>

<p>Each time a 36-bit word is transferred, the word count is incremented
  by two.
</p>

<p>Disks always read and write full sectors. On writes, partial sectors
  are filled with zero.
</p>

<p>Tapes always transfer an even number of words.</p>

<p>This register may be accessed as a byte or a word.</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/rh11/wc.png">
  <figcaption><b>Figure 74 - RH: Word Count Register (RHWC)</b></figcaption>
</figure>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 43 - RH: Word Count Register (RHWC) – IO Address 776702</b></th></tr>
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="450">
    <tr>
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>15-0</td>
      <td>WC</td>
      <td>R/W</td>
      <td align="left">
        <p>Word Count</p>
        <p>WC is altered by writing and increments by two each time a
          36-bit word is read from or written to the disk/tape drive.
        </p>
        <p>When the disk/tape drive has completed reading or writing data,
          the register contents should be zero. There is no reset
          mechanism.
        </p>
      </td>
    </tr>
  </tbody>
</table>

<h3>11.2.3 RH: Bus Address (RHBA) Register</h3>

<p>The Bus Address register contains the virtual address of the source memory
for writes or the virtual address of the destination memory for reads.
</p>

<p>For forward operations, the program loads the starting address. Each time
a 36-bit word is transferred, the address is incremented by two.
</p>

<p>For reverse operations, the program loads the ending address. Each time
a 36-bit word is transferred, the address is decremented by two.
</p>

<p>This register may be accessed as a byte or a word.</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/rh11/ba.png">
  <figcaption><b>Figure 75 - RH: Bus Address Register (RPBA)</b></figcaption>
</figure>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 44 - RH: Bus Address Register (RHBA) – IO Address 776704</b></th></tr>
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="450">
    <tr>
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>15-1</td>
      <td>BA[15:1]</td>
      <td>R/W</td>
      <td align="left">
        <p>Bus Address. See also RHCS1[A17:A16].</p>
        <p>BA is altered by writing</p>
        <p>If Bus Address Increment Inhibit (RHCS2[BAI]) is negated:
          <ol>
            <li>BA[17:1] is incremented by two each time a 36-bit word
              is transferred to or from the disk or tape drive during
              a forward operation, or </li>
            <li> BA[17:1] is decremented by two each time a 36-bit word
              is transferred to or from the disk or tape drive during
              a reverse operation</li>
          </ol>
          otherwise; if Bus Address Increment Inhibit (RHCS2[BAI]) is
          asserted, BA[17:1] is not modified when transferring to or
          from the disk or tape drive.
        </p>
        <p>BA[17:1] is cleared by:
          <ol>
            <li>Writing the zero to BA[15:0], or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'),
              or
            </li>
            <li>Asserting <em>Controller Clear</em> (RHCS2[CLR] = '1').</li>
          </ol>
        </p>
        <p>The disk controller and tape controller is hardwired to only
          transfer 36-bit words to/from memory. The address increment
          described above is consistent with the 36-bit transfer.
        </p>
        <p>Note: Only tape drives perform reverse operations. Don't
          attempt a reverse operation on a disk drive.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>0</td>
      <td>BA[0]</td>
      <td>R</td>
      <td align="left">
        <p>Bus Address (Bit 0)</p>
        <p>Writes ignored.</p>
        <p>Always read as zero.</p>
      </td>
    </tr>
  </tbody>
</table>

<h3>11.2.4 RH: Control and Status #2 (RHCS2) Register</h3>

<p>This register indicates the status of the controller.</p>

<p>This register may be written as a byte or a word.</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/rh11/cs2.png">
  <figcaption><b>Figure 76 - RH: Control and Status Register #2 (RHCS2)</b></figcaption>
</figure>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 45 - RH: Control and Status Register #2 (RHCS2) – IO Address 776710</b></th></tr>
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="450">
    <tr>
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>15</td>
      <td>DLT</td>
      <td>R</td>
      <td align="left">
        <p>Device Late</p>
        <p>DLT is asserted under the following conditions:
          <ol>
            <li>Issuing a Read Command or Write Check Command with a full
              SILO. This can be simulated by storing 66 words into the FIFO
              via writes to the RHDB register, or
            </li>
            <li>
              Issuing a Write Command with an empty SILO or by reading RHDB
              with an empty FIFO.
            </li>
          </ol>
        <p>Otherwise the DLT is not implemented as far as disk/tape
          operation is concerned. Disk/tape data bypasses the SILO.
        </p>
        <p>DLT is negated by:
          <ol>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'),
              or
            </li>
            <li>Asserting <em>Controller Clear</em> (RHCS2[CLR] = '1'),
              or
            </li>
            <li>Asserting <em>Error Clear</em>.</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>14</td>
      <td>WCE</td>
      <td>R</td>
      <td align="left">
        <p>Write Check Error</p>
        <p>WCE is asserted by the Write Check Command when the data read
          from disk/tape does not match the data read from memory.
        </p>
        <p>WCE is negated by:
          <ol>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'),
              or
            </li>
            <li>Asserting <em>Controller Clear</em> (RHCS2[CLR] = '1'),
              or
            </li>
            <li>Asserting <em>Error Clear</em>.</li>
          </ol>
          Note: The manual states that “The RMBA will contain the address
          plus two of the failing ''word in memory and the RMDB will
          contain the failing word from the disk.”. The RMDB operation
          is not implemented.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>13</td>
      <td>UPE</td>
      <td>R/W</td>
      <td align="left">
        <p>Unibus Parity Error</p>
        <p>UPE is asserted by writing a '1' to UPE.</p>
        <p>UPE is negated by:
          <ol>
            <li>Writing a '0' to UPE, or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'),
              or
            </li>
            <li>Asserting <em>Controller Clear</em> (RHCS2[CLR] = '1'),
              or
            </li>
            <li>Asserting <em>Error Clear</em>.</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>12</td>
      <td>NED</td>
      <td>R</td>
      <td align="left">
        <p>Non-existent Drive</p>
        <p>NED is asserted by reading or writing to a drive that is
          not present.
        </p>
        <p>NED is negated by:
          <ol>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'),
              or
            </li>
            <li>Asserting <em>Controller Clear</em> (RHCS2[CLR] = '1'),
              or
            </li>
            <li>Asserting <em>Error Clear</em>.</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>11</td>
      <td>NEM</td>
      <td>R</td>
      <td align="left">
        <p>Non-existent Memory</p>
        <p>NEM is asserted by reading or writing to memory that is
          not present.
        </p>
        <p>NEM is negated by:
          <ol>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'),
              or
            </li>
            <li>Asserting <em>Controller Clear</em> (RHCS2[CLR] = '1'),
              or
            </li>
            <li>Asserting <em>Error Clear</em>.</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>10</td>
      <td>PGE</td>
      <td>R</td>
      <td align="left">
        <p>Program Error</p>
        <p>PGE is asserted by attempting to execute a command when when
          the drive is not ready. I.e., asserting RHCS1[GO] with
          RHCS1[RDY] negated.
        </p>
        <p>PGE is negated by:
          <ol>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'),
              or
            </li>
            <li>Asserting <em>Controller Clear</em> (RHCS2[CLR] = '1'),
              or
            </li>
            <li>Asserting Asserting <em>Error Clear</em>.</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>9</td>
      <td>MXF</td>
      <td>R/W</td>
      <td align="left">
        <p>Missed Transfer</p>
        <p>Does nothing.</p>
        <p>MXF asserting by writing a '1' to MXF.</p>
        <p>MXF is negated by:
          <ol>
            <li>Writing a '0' to MXF, or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'),
              or
            </li>
            <li>Asserting <em>Controller Clear</em> (RHCS2[CLR] = '1'),
              or
            </li>
            <li>Asserting <em>Error Clear</em>.</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>8</td>
      <td>DPE</td>
      <td>R/W</td>
      <td align="left">
        <p>Data Bus Parity Error</p>
        <p>DPE is asserted by a Massbus device that is sending incorrect
          parity on the data bus to the RH11.
        </p>
        <p>The KS10 FPGA does not implement parity on Massbus; but the
          Massbus devices do have a means to perform parity tests. In the
          KS10 FPGA, instead of this testing parity, this test mode simply
          forces parity errors.
        </p>
        <p>For example, DPE is asserted when a TM02/TM03 Maintenance
          Register is configured for even parity ((MTMR[MM] = 1) and
          (MTMR[MOP] = 2)) and a tape read operation is performed.
        </p>
        <p>DPE is negated by:</p>
        <ol>
          <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or
          </li>
          <li>Asserting <em>Controller Clear</em> (RHCS2[CLR] = '1')</li>
        </ol>
        <p>Writes ignored.</p>
        <p>This is tested by DSTUA TST165.</p>
      </td>
    </tr>
    <tr align="center">
      <td>7</td>
      <td>OR</td>
      <td>R</td>
      <td align="left">
        <p>Output Ready</p>
        <p>Writes ignored.</p>
        <p>OR is asserted when the data SILO is not empty.</p>
        <p>OR is negated when:
          <ol>
            <li>The Data SILO is empty, or</li>
            <li><em>IO Bridge Clear</em> is asserted (UBACSR[INI] = '1'),
              or
            </li>
            <li><em>Controller Clear</em> is asserted (RHCS2[CLR] = '1'),
              or
            </li>
            <li><em>Error Clear</em> is asserted.</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>6</td>
      <td>IR</td>
      <td>R</td>
      <td align="left">
        <p>Input Ready</p>
        <p>Writes ignored.</p>
        <p>IR is asserted when the data SILO is not full.</p>
        <p>IR is negated when:
          <ol>
            <li>The Data SILO is full, or</li>
            <li><em>IO Bridge Clear</em> is asserted (UBACSR[INI] = '1'),
              or
            </li>
            <li><em>Controller Clear</em> is asserted (RHCS2[CLR] = '1'),
              or
            </li>
            <li><em>Error Clear</em> is asserted.</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>5</td>
      <td>CLR</td>
      <td>W</td>
      <td align="left">
        <p>Controller Clear</p>
        <p>Always read as zero.</p>
        <p>Asserting CLR resets many of the controller registers.</p>
        <p>When disk drives are attached to the RH11, asserting CLR
          resets the selected RP/RM disk drive.
        </p>
        <p>When tape drives are attached to the RH11, asserting CLR
          resets the selected TM02/TM03 and resets the selected slave tape
          drive. It does <b>NOT</b> reset any unselected slave
          tape drives.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>4</td>
      <td>PAT</td>
      <td>R/W</td>
      <td align="left">
        <p>Parity Test</p>
        <p>PAT is asserted to a Massbus device to verify that the Massbus
          device can detect parity errors.
        </p>
        <p>The KS10 FPGA does not implement parity on Massbus; but
          asserting this signal wil force a parity error to be detected.
        </p>
        <p>For example, asserting PAT and performing a write to a Massbus
          register will cause MTER[CPAR] or RPER1[CPAR] depending on the
          Massbus device.
        </p>
        <p>PAT is asserted by writing a '1' to PAT.</p>
        <p>PAT is negated by:
          <ol>
            <li>Writing a '0' to PAT, or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'),
              or
            </li>
            <li>Asserting <em>Controller Clear</em> (RHCS2[CLR] = '1'),
              or
            </li>
            <li>Asserting <em>Error Clear</em>.</li>
          </ol>
        <p>Control bus parity testing on a TM02/TM03 is performed by
          DSTUA TST6.
        </p>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>3</td>
      <td>BAI</td>
      <td>R/W</td>
      <td align="left">
        <p>Bus Address Increment Inhibit</p>
        <p>When BAI is asserted, the Bus Address is not incremented or
          decremented when words are transferred to/from the disk/tape.
        </p>
        <p>BAI is asserted by writing a '1' to BAI when the drive is ready
          (RHCS1[RDY] = '1').
        </p>
        <p>BAI is negated by:
          <ol>
            <li>Writing a '0' to BAI when the drive is ready
              (RHCS1[RDY] = '1'), or
            </li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'),
              or
            </li>
            <li>Asserting <em>Controller Clear</em> (RHCS2[CLR] = '1'),
              or
            </li>
            <li>Asserting <em>Error Clear</em>.</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>2-0</td>
      <td>UNIT</td>
      <td>R/W</td>
      <td align="left">
        <p>Unit Select</p>
        <p>UNIT selects the active disk drive or active tape controller.</p>
        <p>UNIT is altered by writing to UNIT.</p>
        <p>UNIT is negated when:
          <ol>
            <li>Writing a '0' to UNIT, or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'),
              or
            </li>
            <li>Asserting <em>Controller Clear</em> (RHCS2[CLR] = '1'),
              or</li>
            <li>Asserting <em>Error Clear</em>.</li>
          </ol>
        </p>
      </td>
    </tr>
  </tbody>
</table>

<h3>11.2.5 RH: Data Buffer (RHDB) Register</h3>

<p>The RHDB register interfaces to the data SILO for read and write
  operations.
  The disk/tape unit as implemented does not use the data SILO –
  disk/tape data flows directly between memory and the SD Card;
  however, the data SILO operation is tested as part of the DSRPA
  diagnostic program.
  Therefore the RHDB register and data SILO is implemented as required
  by that diagnostic.
  Data can be written to the SILO and read back from the SILO but has
  no other effect on the disk/tape operation.
</p>

<p>The Input Ready flag of the Control and Status #2 (RHCS2[IR]) is
  asserted when the data SILO is not full.
  The 66th write to the data SILO after reset should cause the SILO to
  indicate that the data SILO is full.
</p>

<p>The Output Ready flag of the Control and Status #2 (RHCS2[OR])
  is asserted when the data SILO is not empty.
  RHDB is a SILO input/output so I don’t see how it could be byte
  addressable.
</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/rh11/db.png">
  <figcaption><b>Figure 77 - RH: Data Buffer Register (RPDB)</b></figcaption>
</figure>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 46 - RH: Data Buffer Register (RHDB) – IO Address 776722</b></th></tr>
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="450">
    <tr>
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>15-0</td>
      <td>DB[15:0]</td>
      <td>R/W</td>
      <td align="left">
        <p>Data Buffer</p>
        <p>The DB register is only implemented as required to pass certain
          diagnostic tests. Normally disk/tape data would pass through the
          DB SILO, but in this implementation, the DB SILO is only for
          diagnostics.
        </p>
        <p>DB is a read/write register that interfaces to the data SILO.</p>
        <p>Data written to the DB register is pushed into the SILO.</p>
        <p>Data read from the DB register is popped from the SILO.</p>
        <p>The SILO is cleared by:
          <ol>
            <li>Writing a '1' to the Transfer Error bit (RHCS1[TRE] = '1'),
              or
            </li>
            <li>Issuing a GO command (RHCS1[GO] = '1') with a valid
              Function selected, or
            </li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'),
              or
            </li>
            <li>Asserting <em>Controller Clear</em> (RHCS2[CLR] = '1').</li>
          </ol>
        </p>
      </td>
    </tr>
  </tbody>
</table>

<h2>11.3 RH: Interrupts</h2>

<p>The RH11 Interrupt is a strange combination of edge-triggered and
  level-triggered conditions. For a detailed description of the RH11
  interrupt logic, see the paper entitled
  <a href="http://bitsavers.trailing-edge.com/pdf/simh/pdp11interrupts.pdf">
    "PDP-11 Interrupts: Variations On A Theme"
  </a>
  by Bob Supnik.
</p>

<p>The <em>Interrupt Flip-Flop</em> is set under the following conditions:
  <ol>
    <li>When controller transitions to Ready (RHCSR1[RDY] = '1') with
      Interrupt Enable asserted (RHCSR[IE] = '1'), or
    </li>
    <li>When the Control Register #1 (RHCS1) is written with both Interrupt
      Enable asserted (RHCS1[IE] = '1') and Data Ready asserted
      (RHCS1[RDY] = '1').
    </li>
  </ol>
</p>

<p>The <em>Interrupt Flip-Flop</em> is cleared by:
  <ol>
    <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'),</li>
    <li>Asserting <em>Controller Clear</em> (RHCS2[CLR] = '1'), or </li>
    <li>Receiving and Interrupt Acknowledge bus cycle that addresses the
      RH11.
    </li>
  </ol>
</p>

<p>An <em>Interrupt Request</em> is generated under the following conditions:
  <ol>
    <li>The <em>Interrupt Flip-Flop</em> is set per above, or</li>
    <li>Special Conditions (RHCSR1[SC]) and Ready (RHCS1[RDY]) are both
      set.
    </li>
  </ol>
</p>

<p>The <em>Interrupt Request</em> is negated when the KS10 CPU acknowledges
  the interrupt.
</p>

<h2>11.4 RH: Status</h2>

<p>The RH11 Massbus Controller and RP06 Disk array appears to be working.
  I built an RP06 Reliability Exerciser and Diagnostic Pack (RED Pack)
  from the
  <a href="http://pdp-10.trailing-edge.com/tapes/red405a2.tap.bz2">
    tape image
  </a>
  in SIMH and copied the disk image to the Secure Digital (SDHC) Card.
  To my complete surprise, I can actually navigate around the Tops-20
  RP06 Red Pack disk and successfully execute many of the tests
  successfully.
  The RED Pack was used to "demonstrate to the customer, the forty-eight
  hour Hardware Reliability portion of System Acceptance" - so it is a
  very useful hardware debugging aid.
  A transcript from the TTY has been captured in the document entitled
  <a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Exploring-the-REDPACK">
    "Exploring the REDPACK"
  </a>.
</p>

<p>The diagnostic status of the RH11 and RP06 is summarized below:</p>

<pre>
                           DIAGNOSTIC                            Result
---------------------------------------------------------------- ------
DSRPAC0 DECSYSTEM 2020 KS10/RH11 - RP06 BASIC DEVICE DIAGNOSTIC  <a href="https://github.com/KS10FPGA/KS10FPGA/issues/8"><span style="color: #00b050">*Pass</span></a>
DSRMB   DECSYSTEM 2020 RH11 - RM03/RP06 - RELIABILITY DIAGNOSTIC <span style="color: #ff0000">????</span>
</pre>

<p>\* This includes expected failures because the RP06 Diagnostic Mode is not
implemented. The RP06 Diagnostic Mode is only used by the diagnostic program
  and is not required for any of the Monitor programs.
  See <a href="https://github.com/KS10FPGA/KS10FPGA/issues/8">
    DSRPA DECSYSTEM 2020 RP06-RH11 Basic Drive Diagnostic Failure (Issue #8)
  </a>
</p>
<!--
Copyright 2023 Rob Doyle
SPDX-License-Identifier: GPL-2.0
-->

<h1>12 RP: Massbus Disk Controller (RP)</h1>

<p>This Massbus Disk Controller provides an Massbus interface to 8 Disk Drives.
  A block diagram of the RH11 Massbus Interface and the Massbus Disk Controller
  is illustrated below:
</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/rp/Massbus_disk_controller.png">
  <figcaption><b>Figure 78 - RP: Massbus Disk Controller Block Diagram</b></figcaption>
</figure>

<p>Unlike a genuine DEC Massbus-based system whereas each disk drive has
  an independent Massbus interface and has independent rotating storage
  media; the implementation in the KS10 FPGA shares the Massbus interface
  and uses a single modern inexpensive solid state Secure Digital High
  Capacity (SDHC) as the storage media for all 8 disk drives.
</p>

<p>Although the term "Massbus" is used above, the Massbus implementation
  in the KS10 FPGA barely resembles a DEC Massbus implementation although
  it serves exactly the same purpose. The Massbus interface differs in the
  following areas:
</p>

<ul>
  <li>Data paths in the KS10 FPGA are not tristate or bi-directional and
    are 36-bits wide. There is a separate data path for data going to
    the Massbus device and for data coming from the Massbus device.
  </li>
  <li>The interface is fully synchronous and operates at the CPU clock speed.
    It is much faster than Massbus.
  </li>
  <li>Massbus register addressing is retained.</li>
  <li>Control bus and data bus parity is not implemented.</li>
</ul>

<p>While the picture above shows RP06 drives, the disk controller is fully
  parameterized to support the implementation of varying sized (and geometry)
  disk drives and <em>can</em> control any type of supported disk drives.
  Having said that, only the RP06 has received any testing at all.
</p>

<p>The Massbus Disk Controller can be conditionally compiled to support the
  following disk drive types:
</p>

<ul>
  <li>RP04</li>
  <li>RP05</li>
  <li>RP06</li>
  <li>RP07</li>
  <li>RM03</li>
  <li>RM05</li>
  <li>RM80</li>
</ul>

<p>Note: the RMxx series disks will probably require some design changes
  to fully support and I'm only aware of diagnostics for the RP06 and
  the RM03.
</p>

<h2>12.1 RP: Massbus Disk Controller Implementation</h2>

<p>In the block diagram above, the Massbus Controller Interface provides
  the interface to the Massbus. The interface selects one of the disk
  drives and it multiplexes status responses and data from the selected
  disk drive back onto the Massbus.
</p>

<p>Each disk drive simulates rotational latency and seek timing. Each disk
  drive maintains a notion of the current ‘head position’ and will simulate
  a delay that would appropriate for a disk drive as the heads are moved to
  different tracks or sectors based on the command inputs.
  This can be accomplished with varying degrees of precision: it goes
  without saying that the Secure Digital(SD) disk chip has zero seek
  delay and zero rotational latency.
  This is done strictly for compatibility with the original disk systems.
  Some experimentation will be required to determine if this simulation
  fidelity is required, or not.
  When a command is issued, the disk drive determines if the command requires
  access to the SD Card storage media.
  If access to the SD Card is required, the disk drive calculates a 32-bit
  Linear Sector Address for the SD Card based on the Cylinder, Head, and
  Sector.
  Lastly the disk issues a request to access the SD Card after the seek and
  search timing delays have expired.
</p>

<p>The Disk Completion Monitor arbitrates between the various requests to
  access the SD Card.
</p>

<p>The SD Card Interface State Machine configures the SD Card and performs
  read, write, and write-check operations.
</p>

<h2>12.2 RP: Disk Parameters</h2>

<p>These disk geometries are summarized as follows:</p>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 47 - RP: Common PDP-10 Disk Parameters</b></th></tr>
  <thead>
    <col width="200">
    <col width="80">
    <col width="80">
    <col width="80">
    <col width="80">
    <col width="80">
    <col width="80">
    <tr>
      <th>Parameter</th>
      <th>RM02/RM03</th>
      <th>RM05</th>
      <th>RM80</th>
      <th>RP04/RP05</th>
      <th>RP06</th>
      <th>RP07</th>
    </tr>
  </thead>
  <body>
    <tr align="center">
      <td>36-bit Words per Sector</td>
      <td>128</td>
      <td>128</td>
      <td>128</td>
      <td>128</td>
      <td>128</td>
      <td>128</td>
    </tr>
    <tr align="center">
      <td>Sector per Track</td>
      <td>30</td>
      <td>30</td>
      <td>30</td>
      <td>20</td>
      <td>20</td>
      <td>43</td>
    </tr>
    <tr align="center">
      <td>Tracks per Cylinder</td>
      <td>5</td>
      <td>19</td>
      <td>14</td>
      <td>19</td>
      <td>19</td>
      <td>32</td>
    </tr>
    <tr align="center">
      <td>Cylinders per Pack<br>(Including FE cylinders)</td>
      <td>823</td>
      <td>823</td>
      <td>559</td>
      <td>411</td>
      <td>815</td>
      <td>630</td>
    </tr>
    <tr align="center">
      <td>PDP10 Disk Size (words)</td>
      <td>15,801,600</td>
      <td>60,046,080</td>
      <td>30,051,840</td>
      <td>19,991,040</td>
      <td>39,641,600</td>
      <td>110,960,640</td>
    </tr>
    <tr align="center">
      <td>SIMH Disk Size (bytes)</td>
      <td>126,412,800</td>
      <td>480,368,640</td>
      <td>240,414,720</td>
      <td>159,928,320</td>
      <td>317,132,800</td>
      <td>887,685,120</td>
    </tr>
  </body>
</table>

<p>See
  <a href="https://groups.google.com/forum/#!msg/alt.sys.pdp10/PmbYHKCUqmY/TRIFBkROulsJ">
    this discussion
  </a>
  regarding TOPS-10 and Tops-20 support of the RP07.
</p>

<p>The disk type is altered by modifying the 'condition compiles' in the
  Verilog code. Right now, only the RP06 has received any testing at all.
  The other disk types will be implemented and tested at a later time.
</p>

<h2>12.3 RP: Compatibility between Massbus Disk Drives and the SD Card</h2>

<p>The SD Card is actually a pretty good match to the Massbus disk drives
  of the day. Compatibility issues between the disk drives and SD Card
  storage will be discussed in the following sections.
</p>

<h3>12.3.1 RP: Sector Size</h3>

<p>As background, the DEC PDP-10 Massbus disks all used 128 36-bit words
  per sector.
</p>

<p>The SD Card, by default, supports a 512-byte sector size. The mapping
  between the two different types of storage media is important to
  understand.
</p>

<p>As with SIMH, the KS10 FPGA stores the 36-bit data in an 64-bit (8-byte)
  data word.
  It is a simple calculation to show that a sector of PDP-10 disk storage
  requires exactly 1024 bytes of SD Card storage.
  Therefore each sector of the Massbus disk requires exactly two sectors
  of SD storage.
</p>

<p>Thus the mapping between PDP-10 disk sectors and SD Card sectors is
  straight forward.
</p>

<h3>12.3.2 RP: Sector Addressing</h3>

<p>Massbus disks used Cylinder, Track, and Sector addressing while the
  SD Card uses a 32-bit Linear Sector Address.
</p>

<p>The Massbus Disk controller in the FPGA simply calculates the Linear
  Sector Address based on the Cylinder, Track, and Sector address using
  the following equation:
</p>

<pre>
  Linear Sector Address = ((((C * N<sub>H</sub>) + T) * N<sub>S</sub>) + S) * 2

  Where:

  C = Requested Cylinder from the Desired Cylinder (RPDC) Register
  T = Track/Surface/Head from the Disk Address (RPDA) Register
  S = Sector from the Disk Address (RPDA) Register
  N<sub>H</sub> = Number of Heads (RP06=19)
  N<sub>S</sub> = Number of Sectors per Cylinder (RP06=20)
</pre>

<p>Note, in the case of the RP06, the constant N<sub>H</sub> is 19 and
  the constant N<sub>S</sub> is 20.
  The multiplication by these two constants is troublesome but not
  impossible. The KS10 FPGA implements this algorithm using a state
  machine that performs repeated additions. Because the Massbus Disk
  Controller simulates disk motion, there are a lot of clock cycles
  available to perform repeated additions to implement this equation.
</p>

<p>The linear sector addressing used by the KS10 FPGA exactly matches the
  mapping used by SIMH, although SIMH uses byte offsets (<code>off_t</code>)
  applied to the <code>lseek()</code> function.
</p>

<h3>12.3.3 RP: Data Transfer Rates</h3>

<p>The RP06 disk drive spins at 3600 RPM (or 60 rotations per second).</p>

<p>In 18-bit mode, a track of data contains 20 sectors. Each sector contains
  672 bytes of header plus data. Therefore the data transfer rate of the
  RP06 in 18-bit mode can be calculated to be 806,400 bytes per second.
</p>

<p>In 16-bit mode, a track of data contains 22 sectors. Each sector contains
  608 bytes of header plus data. Therefore the data transfer rate of the
  RP06 in 16-bit mode is calculated to be 802,560 bytes per second.
</p>

<p>These calculations are consistent with the advertised data transfer rate
  of 806,000 bytes per second that is documented in the
  <a href="http://www.bitsavers.org/www.computer.museum.uq.edu.au/pdf/Memorex%20677-01%20DEC%20and%20677-51%20DEC%20Disc%20Storage%20Drives%20Technical%20Manual.pdf">
    Memorex 677 Disc Storage Device Technical Manual
  </a>
  in Section 1.1.1.
</p>

<p>The SD Card interface is clocked at a rate that is relatively consistent
  with the transfer rate of the disk drive.
</p>

<h3>12.3.4 RP: Seek time and Search Time</h3>

<p>The SD Card has no inherent seek time (head motion) or search time
  (rotational latency). These delays are emulated (added) by the FPGA
  firmware.
</p>

<p>The Massbus Disk Controller can be conditionally compiled in one of two
  modes: "fast and loose" or "slow but accurate". The "slow but accurate"
  mode is required to pass many of the DSRPA diagnostics.
  In this mode, the FPGA simulates head motion (seek times), disk rotation
  (search times), and data transfer rates.
  The "fast and loose" mode just uses the SD Card with very little external
  delays. That seems to be good enough for everything but everything except
  the diagnostics and is consistent with the SIMH implementation.
</p>

<h3>12.3.5 RP: Partial Reads and Writes</h3>

<p>A Massbus disk drive always reads full sectors. On writes, a Massbus
  disk drive may be presented a partial sector of data.
  In that case, the remainder of the sector is filled with zero.
  The FPGA firmware fills the SD Card with zeros on partial writes
  as appropriate.
</p>

<h3>12.3.6 RP: The RP06 Disk in Detail</h3>

<p>As an example, the RP06 has 5 platters. Each platter has 4 heads -
  which is a bit unusual in that each surface of the platter has two heads.
  One of the heads is a dedicated servo track therefore there are only
  19 tracks available for data storage.
</p>

<p>The RP06 has 20 sectors per track in an 18-bit mode and has 22 sectors
  per track in a 16-bit mode. Currently, the KS10 FPGA can only read/write
  data in an 18-bit mode; the 16-bit mode is only partly implemented as
  required for the DSRPA diagnostics.
</p>

<p>The RP06 has 815 cylinders, 19 tracks per cylinder, and 20 sectors per
  track.
  The last 5 cylinders are dedicated to maintenance and are not used by
  the PDP-10 operating systems.
</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/rp/disk_addresssing.png">
  <figcaption><b>Figure 79 - RP: Massbus Disk Addressing</b></figcaption>
</figure>

<h2>12.4 RP: Device Registers Summary</h2>

<p>Each of the individual disk drives maintains its own state. In this
  context, that device state includes everything that would normally be
  associated with the physical disk drive.
  That device state includes the following registers:
</p>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 48 - RP: Device Registers</b></th></tr>
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="300">
    <tr>
      <th>Unibus Address</th>
      <th>Massbus Address<br>(Octal)</th>
      <th>RP Register Name</th>
      <th>RM Register Name</th>
      <th>R/W</th>
      <th>Register Description</th>
    </tr>
  </thead>
  <tr align="center">
    <td>776700</td>
    <td>0</td>
    <td><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Disk-Controller-(RP)#rp-control-and-status-1-register-rpcs1">RPCS1</a></td>
    <td><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Disk-Controller-(RP)#rp-control-and-status-1-register-rpcs1">RMCS1</a></td>
    <td>R/W</td>
    <td align="left">Control and Status Register #1</td>
  </tr>
  <tr align="center">
    <td>776702</td>
    <td>-</td>
    <td><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/RH11-Massbus-Controller#rh11-word-count-rhwc-register">RPWC</a></td>
    <td><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/RH11-Massbus-Controller#rh11-word-count-rhwc-register">RMWC</a></td>
    <td>R/W</td>
    <td align="left">Word Count Register</td>
  </tr>
  <tr align="center">
    <td>776704</td>
    <td>-</td>
    <td><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/RH11-Massbus-Controller#rh11-bus-address-rhba-register">RPBA</a></td>
    <td><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/RH11-Massbus-Controller#rh11-bus-address-rhba-register">RMBA</a></td>
    <td>R/W</td>
    <td align="left">Bus Address Register</td>
  </tr>
  <tr align="center">
    <td>776706</td>
    <td>5</td>
    <td><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Disk-Controller-(RP)#rp-disk-address-register-rpda">RPDA</a></td>
    <td><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Disk-Controller-(RP)#rp-disk-address-register-rpda">RMDA</a></td>
    <td>R/W</td>
    <td align="left">Disk Address Register</td>
  </tr>
  <tr align="center">
    <td>776710</td>
    <td>-</td>
    <td><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/RH11-Massbus-Controller#rh11-control-and-status-2-rhcs2-register">RHCS2</a></td>
    <td><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/RH11-Massbus-Controller#rh11-control-and-status-2-rhcs2-register">RMCS2</a></td>
    <td>R/W</td>
    <td align="left">Control and Status Register #2</td>
  </tr>
  <tr align="center">
    <td>776712</td>
    <td>1</td>
    <td><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Disk-Controller-(RP)#rp-drive-status-register-rpds">RPDS</a></td>
    <td><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Disk-Controller-(RP)#rp-drive-status-register-rpds">RMDS</a></td>
    <td>R</td>
    <td align="left">Drive Status Register</td>
  </tr>
  <tr align="center">
    <td>776714</td>
    <td>2</td>
    <td><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Disk-Controller-(RP)#rp-error-1-register-rper1">RPER1</a></td>
    <td><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Disk-Controller-(RP)#rp-error-1-register-rper1">RMER1</a></td>
    <td>R/W</td>
    <td align="left">Error Register #1 Register</td>
  </tr>
  <tr align="center">
    <td>776716</td>
    <td>4</td>
    <td><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Disk-Controller-(RP)#rp-attention-summary-register-rpas">RPAS</a></td>
    <td><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Disk-Controller-(RP)#rp-attention-summary-register-rpas">RMAS</a></td>
    <td>R/W</td>
    <td align="left">Attention Summary Register</td>
  </tr>
  <tr align="center">
    <td>776720</td>
    <td>7</td>
    <td><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Disk-Controller-(RP)#rp-look-ahead-register-rpla">RPLA</a></td>
    <td><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Disk-Controller-(RP)#rp-look-ahead-register-rpla">RMLA</a></td>
    <td>R</td>
    <td align="left">Look Ahead Register</td>
  </tr>
  <tr align="center">
    <td>776724</td>
    <td>3</td>
    <td><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Disk-Controller-(RP)#rp-maintenance-register-rpmr">RPMR</a></td>
    <td><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Disk-Controller-(RP)#rp-maintenance-register-rpmr">RMMR1</a></td>
    <td>R/W</td>
    <td align="left">Maintenance Register</td>
  </tr>
  <tr align="center">
    <td>776726</td>
    <td>6</td>
    <td><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Disk-Controller-(RP)#rp-drive-type-register-rpdt">RPDT</a></td>
    <td><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Disk-Controller-(RP)#rp-drive-type-register-rpdt">RMDT</a></td>
    <td>R</td>
    <td align="left">Drive Type Register</td>
  </tr>
  <tr align="center">
    <td>776730</td>
    <td>10</td>
    <td><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Disk-Controller-(RP)#rp-serial-number-register-rpsn">RPSN</a></td>
    <td><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Disk-Controller-(RP)#rp-serial-number-register-rpsn">RMSN</a></td>
    <td>R</td>
    <td align="left">Serial Number Register</td>
  </tr>
  <tr align="center">
    <td>776732</td>
    <td>11</td>
    <td><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Disk-Controller-(RP)#rp-offset-register-rpof">RPOF</a></td>
    <td><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Disk-Controller-(RP)#rp-offset-register-rpof">RMOF</a></td>
    <td>R/W</td>
    <td align="left">Offset Register</td>
  </tr>
  <tr align="center">
    <td>776734</td>
    <td>12</td>
    <td><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Disk-Controller-(RP)#rp-desired-cylinder-register-rpdc">RPDC</a></td>
    <td><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Disk-Controller-(RP)#rp-desired-cylinder-register-rpdc">RMDC</a></td>
    <td>R/W</td>
    <td align="left">Desired Cylinder Register</td>
  </tr>
  <tr align="center">
    <td rowspan="2">776736</td>
    <td rowspan="2">13</td>
    <td><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Disk-Controller-(RP)#rp-current-cylinder-register-rpcc">RPCC</a></td>
    <td>-</td>
    <td>R</td>
    <td align="left">Current Cylinder</td>
  </tr>
  <tr align="center">
    <td>-</td>
    <td>RMHR</td>
    <td>R</td>
    <td align="left">Holding Register</td>
  </tr>
  <tr align="center">
    <td rowspan="2">776740</td>
    <td rowspan="2">14</td>
    <td><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Disk-Controller-(RP)#rp-error-status-2-register-rper2">RPER2</a></td>
    <td>-</td>
    <td>R/W</td>
    <td align="left"><p align="left">Error Register #2</td>
  </tr>
  <tr align="center">
    <td>-</td>
    <td>RMMR2</td>
    <td>R</td>
    <td align="left">Maintenance Register #2</td>
  </tr>
  <tr align="center">
    <td rowspan="2">776742</td>
    <td rowspan="2">15</td>
    <td><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Disk-Controller-(RP)#rp-error-status-3-register-rper3">RPER3</a></td>
    <td>-</td>
    <td>R/W</td>
    <td align="left">Error Register #3</td>
  </tr>
  <tr align="center">
    <td>-</td>
    <td>RMER2</td>
    <td>R/W</td>
    <td align="left">Error Register #2</td>
  </tr>
  <tr align="center">
    <td>776744</td>
    <td>16</td>
    <td><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Disk-Controller-(RP)#rp-error-position-register-rpec1">RPEC1</a></td>
    <td><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Disk-Controller-(RP)#rp-error-position-register-rpec1">RMEC1</a></td>
    <td>R</td>
    <td align="left">ECC Position Register</td>
  </tr>
  <tr align="center">
    <td>776746</td>
    <td>17</td>
    <td><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Disk-Controller-(RP)#rp-error-pattern-register-rpec2">RPEC2</a></td>
    <td><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Disk-Controller-(RP)#rp-error-pattern-register-rpec2">RMEC2</a></td>
    <td>R</td>
    <td align="left">ECC Pattern Register</td>
  </tr>
</table>

<h2>12.5 RP: Register Set</h2>

<h3>12.5.1 RP: Control and Status #1 Register (RPCS1)</h3>

<p>Some of the bits in the RPCS1 Register are implemented in the RH11 Controller
  and some bits are implemented in the RP Device.
</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/rp/cs1.png">
  <figcaption><b>Figure 80 - RP: Control and Status Register #1 (RPCS1)</b></figcaption>
</figure>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 49 - RP: Control and Status Register #1 (RPCS1) – IO Address 776700</b></th></tr>
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="50">
    <col width="400">
    <tr>
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <th colspan="2">Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>15</td>
      <td>SC</td>
      <td>R</td>
      <td colspan="2" align="left"><p>See RH controller</td>
    </tr>
    <tr align="center">
      <td>14</td>
      <td>TRE</td>
      <td>R/W</td>
      <td colspan="2" align="left"><p>See RH controller</td>
    </tr>
    <tr align="center">
      <td>13</td>
      <td>CPE</td>
      <td>R</td>
      <td colspan="2" align="left"><p>See RH controller</td>
    </tr>
    <tr align="center">
      <td>12</td>
      <td>0</td>
      <td>R</td>
      <td colspan="2" align="left"><p>See RH controller</td>
    </tr>
    <tr align="center">
      <td>11</td>
      <td>DVA</td>
      <td>R</td>
      <td colspan="2" align="left">
        <p>Drive available</p>
        <p>Always read as '1'.</p>
      </td>
    </tr>
    <tr align="center">
      <td>10</td>
      <td>PSEL</td>
      <td>R/W</td>
      <td colspan="2" align="left">See RH controller</td>
    </tr>
    <tr align="center">
      <td>9</td>
      <td>A17</td>
      <td>R/W</td>
      <td colspan="2" align="left">See RH controller</td>
    </tr>
    <tr align="center">
      <td>8</td>
      <td>A16</td>
      <td>R/W</td>
      <td colspan="2" align="left">See RH controller</td>
    </tr>
    <tr align="center">
      <td>7</td>
      <td>RDY</td>
      <td>R</td>
      <td colspan="2" align="left">See RH controller</td>
    </tr>
    <tr align="center">
      <td>6</td>
      <td>IE</td>
      <td>R/W</td>
      <td colspan="2" align="left">See RH controller</td>
    </tr>
    <tr align="center">
      <td rowspan="24">5-1</td>
      <td rowspan="24">FUN</td>
      <td rowspan="24">R/W</td>
      <td colspan="2" align="left">
        <p>Controller Function</p>
        <p>FUN is only modified by writing to this field.</p>
        <p>FUN is <b>NOT</b> reset by either:
          <ol>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1') or</li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1').</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td><b>Code<br>(octal)</b></td>
      <td align="left"><b>Description</b></td>
    </tr>
    <tr align="center">
      <td>00</td>
      <td align="left">No operation</td>
    </tr>
    <tr align="center">
      <td>01</td>
      <td align="left">Unload</td>
    </tr>
    <tr align="center">
      <td>02</td>
      <td align="left">Seek</td>
    </tr>
    <tr align="center">
      <td>03</td>
      <td align="left">Recalibrate</td>
    </tr>
    <tr align="center">
      <td>04</td>
      <td align="left">Drive Clear</td>
    </tr>
    <tr align="center">
      <td>05</td>
      <td align="left">Release</td>
    </tr>
    <tr align="center">
      <td>06</td>
      <td align="left">Offset</td>
    </tr>
    <tr align="center">
      <td>07</td>
      <td align="left">Return to center</td>
    </tr>
    <tr align="center">
      <td>10</td>
      <td align="left">Read-in preset</td>
    </tr>
    <tr align="center">
      <td>11</td>
      <td align="left">Pack acknowledge</td>
    </tr>
    <tr align="center">
      <td>12-13</td>
      <td align="left">Illegal function(s)</td>
    </tr>
    <tr align="center">
      <td>14</td>
      <td align="left">Search</td>
    </tr>
    <tr align="center">
      <td>15-23</td>
      <td align="left">Illegal function(s)</td>
    </tr>
    <tr align="center">
      <td>24</td>
      <td align="left">Write check data</td>
    </tr>
    <tr align="center">
      <td>25</td>
      <td align="left">Write check header and data</td>
    </tr>
    <tr align="center">
      <td>26-27</td>
      <td align="left">Illegal function(s)</td>
    </tr>
    <tr align="center">
      <td>30</td>
      <td align="left">Write data</td>
    </tr>
    <tr align="center">
      <td>31</td>
      <td align="left">Write header and data</td>
    </tr>
    <tr align="center">
      <td>32-33</td>
      <td align="left">Illegal function(s)</td>
    </tr>
    <tr align="center">
      <td>34</td>
      <td align="left">Read data</td>
    </tr>
    <tr align="center">
      <td>35</td>
      <td align="left">Read header and data</td>
    </tr>
    <tr align="center">
      <td>36-37</td>
      <td align="left">Illegal function(s)</td>
    </tr>
    <tr align="center">
      <td>0</td>
      <td>GO</td>
      <td>R/W</td>
      <td colspan="2" align="left">
        <p>Execute function specified in FUN field.</p>
        <p>Set by writing a 1 with Parity Test (RHCS2[PAT]) negated.</p>
        <p>Cleared when the command completes.</p>
        <p>This register is <b>NOT</b> reset by either:
          <ol>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1') or</li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1').</li>
          </ol>
        </p>
        <p>Note: The unit will not execute a command with incorrect parity.</p>
      </td>
    </tr>
  </tbody>
</table>

<h3>12.5.2 RP: Disk Address Register (RPDA)</h3>

<p>This register addresses the sector and track of the selected unit.</p>

<p>The Sector Address is used by the "search command" - either implied or
  otherwise.
</p>

<p>The Track Address selects the disk head.</p>

<p>The disk address is incremented after the sector has been transferred
  to the controller.
</p>

</p>The address increment is accomplished as follows:</p>

<pre>
  if (sector == last_sector)
      begin
          sector &lt;= 0;
          if (track == last_track)
              begin
                  track &lt;= 0
                  cylinder &lt;= cylinder + 1
              end
          else
              track &lt;= track + 1
          end
      else
          sector &lt;= sector + 1
      end
</pre>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/rp/da.png">
  <figcaption><b>Figure 81 - RP: Disk Address Register (RPDA)</b></figcaption>
</figure>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 50 - RP: Disk Address Register (RPDA) – IO Address 776706</b></th></tr>
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="450">
    <tr>
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>15-8</td>
      <td>TA</td>
      <td>R/W</td>
      <td align="left">
        <p>Track address.</p>
        <p>Altered by writing.</p>
        <p>Cleared by Read-in Preset command.</p>
        <p>This register is <b>NOT</b> reset by either:
          <ol>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1') or</li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1').</li>
          </ol>
        </p>
        <p>Note: The track address must be valid for the type of disk. The
          number bits in this register field that are actually implemented
          will depend on the disk drive parameters.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>7-0</td>
      <td>SA</td>
      <td>R/W</td>
      <td align="left">
        <p>Sector address.</p>
        <p> Altered by writing.</p>
        <p>Cleared by Read-in Preset command.</p>
        <p>This register is <b>NOT</b> reset by either:
          <ol>
            <li>Assertingc <em>IO Bridge Clear</em> (UBACSR[INI] = '1') or</li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1').</li>
          </ol>
        </p>
        <p>Note: The sector address must be valid for the type of disk. The
          number bits in this register field that are actually implemented
          will depend on the disk drive parameters.
        </p>
      </td>
    </tr>
  </tbody>
</table>

<h3>12.5.3 RP: Drive Status Register (RPDS)</h3>

<p>This register reports the status of the disk drive.</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/rp/ds.png">
  <figcaption><b>Figure 82 - RP: Drive Status Register (RPDS)</b></figcaption>
</figure>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 51 - RP: Drive Status Register (RPDS) – IO Address 776712</b></th></tr>
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="450">
    <tr>
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>15</td>
      <td>ATA</td>
      <td>R</td>
      <td align="left">
        <p>Attention Active</p>
        <p>ATA is asserted under the following conditions:
          <ol>
            <li>The disk transitions to "on-line" or "off-line"
              (i.e., RPDS[MOL] changes state), or
            </li>
            <li>Go with Composite Error (RPDS[ERR]) asserted, or</li>
            <li>One of the following “Positioning Commands” completes:</li>
            <ol type="a">
              <li>Unload, or</li>
              <li>Recalibrate, or</li>
              <li>Search, or</li>
              <li>Seek, or</li>
              <li>Offset, or</li>
              <li>Return-to-centerline.</li>
            </ol>
          </ol>
        </p>
        <p>ATA is negated under the following conditions:
          <ol>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or</li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or</li>
            <li>Issuing a <em>Drive Clear</em> (RPCS1[FUN] = 4) command, or</li>
            <li>Writing a ‘1’ to the bit associated with this drive in the
              Attention Summary (RPAS) pseudo register, or
            </li>
            <li>Writing to RPCS1 under the following conditions:</li>
            <ol type="a">
              <li>Go-bit (RPCS1[GO]) asserted, and
              <li>No Parity Error (RPCS2[PAT] negated), and
              <li>No Composite Error (RPDS[ERR] negated)
            </ol>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>14</td>
      <td>ERR</td>
      <td>R</td>
      <td align="left">
        <p>Composite Error</p>
        <p>ERR is asserted if any bits in RPER1, RPER2, or RPER3 are set.
          This bit is combinationally derived from those registers – clearing
          that bit in that register will negate ERR.
        </p>
        <p>When ERR is asserted, the only command that is accepted is the
          <em>Drive Clear</em> (RPCS1[FUN] = 4) command.</p>
      </td>
    </tr>
    <tr align="center">
      <td>13</td>
      <td>PIP</td>
      <td>R</td>
      <td align="left">
        <p>Positioning in progress</p>
        <p>PIP is asserted when of the following "Positioning Commands" is
          active:
          <ol>
            <li>Unload, or </li>
            <li>Recalibrate, or </li>
            <li>Seek, or </li>
            <li>Offset, or </li>
            <li>Return-to-Center operation.
          </ol>
        </p>
        <p>PIP is negated when the positioning command completes.</p>
        <p>PIP is not set during an implied seek or a mid-transfer seek.</p>
        <p>Note: The RP05/RP06 Control Logic Maintenance Manual
          (EK-RP056-MM-01) Table 2-1 says that PIP is asserted during a
          search operation. This is incorrect. The RP06 will fail the DSRPA
          diagnostics TEST-276 if PIP is set during a search operation.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>12</td>
      <td>MOL</td>
      <td>R</td>
      <td align="left">
        <p>Media On-line</p>
        <p>MOL is asserted when an SD Card is inserted in the SD socket and
          has been initialized successfully.
        </p>
        <p>MOL is negated when the SD Card is removed from the SD Socket.</p>
      </td>
    </tr>
    <tr align="center">
      <td>11</td>
      <td>WRL</td>
      <td>R</td>
      <td align="left">
        <p>Write Lock</p>
        <p>On a 'real' disk drive, this would be controlled by a switch on
          the disk drive.
          In the KS10 FPGA, this is controlled by the RH11 Console Control
          Register which allows the operator to write protect the disk
          drive.
        </p>
    </tr>
    <tr align="center">
      <td>10</td>
      <td>LST</td>
      <td>R</td>
      <td align="left">
        <p>Last Sector Transferred</p>
        <p>LST is asserted when the last addressable sector has been read
          or written.
        </p>
        <p>LST is negated when RPDA is written.</p>
      </td>
    </tr>
    <tr align="center">
      <td>9</td>
      <td>PGM</td>
      <td>R</td>
      <td align="left">
        <p>Programmable</p>
        <p>PGM is always read as zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>8</td>
      <td>DPR</td>
      <td>R</td>
      <td align="left">
        <p>Drive Present</p>
        <p>On a 'real' disk drive, this would be controlled by the disk
          drive.
        </p>
        <p>In the KS10 FPGA, this is controlled by the RH11 Console Control
          Register which allows the operator to take disk drive offline.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>7</td>
      <td>DRY</td>
      <td>R</td>
      <td align="left">
        <p>Drive Ready</p>
        <p>DRY is asserted at the completion of every command.</p>
        <p>DRY is negated at the start of every command.</p>
      </td>
    </tr>
    <tr align="center">
      <td>6</td>
      <td>VV</td>
      <td>R</td>
      <td align="left">
        <p>Volume Valid</p>
        <p>VV is asserted under the following conditions:
          <ol>
            <li>A Pack Acknowledge command is issued with no Composite Error
              (RPDS[ERR] = '0'), or
            </li>
            <li>A Read-in Preset command is issued with no Composite Error
              (RPDS[ERR] = '0').
            </li>
          </ol>
        </p>
        <p>VV is negated when the device transitions from off-line
          (RPDS[MOL] = '0') to online (RPDS[MOL] = '1'). This normally occurs
          when the SD card is inserted  into the SD slot.
        </p>
        <p>VV is <b>NOT</b> cleared by Cleared by:
          <ol>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or</li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or</li>
            <li>Issuing a <em>Drive Clear</em> (RPCS1[FUN] = 4) command.</li>
          </ol>
        </p>
        <p>Notes:
          <ol>
            <li>Simply removing the SD Card from the SD Reader does not
              clear VV. Removing then reinstalling the SD Card clears VV.
              See DSRPA TEST-167.
            </li>
            <li>Executing a Pack Acknowledge command or a Read-in Preset
              Command with a Composite Error asserted (RPDS[ERR] = '1')
              does not set VV. See DSRPA TEST-170. Test 170 requires
              that the OPERATOR INTERVENTION tests are enabled.
            </li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>5</td>
      <td>DE1</td>
      <td>R</td>
      <td align="left">
        <p>Difference Equals 1</p>
        <p>Always read as zero.</p>
        <p>DE1 is a signal from RP04 disk which indicates head load sequence
          status.
        </p>
        <p>DE1 is not implemented by the RP05/RP06 disk and is ignored by
          the diagnostics.
        </p>
        <p>See Note 2 on M7789/MB1. On the schematic, this pin has pulldown
          resistor.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>4</td>
      <td>DL64</td>
      <td>R</td>
      <td align="left">
        <p>Difference less than 64</p>
        <p>Always read as zero.</p>
        <p>DL64 is a signal from RP04 disk which indicates head load sequence
          status.
        </p>
        <p>DL64 is not implemented by the RP05/RP06 disk and is ignored by the
          diagnostics.
        </p>
        <p>See Note 2 on M7789/MB1. On the schematic, this pin has pulldown
          resistor.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>3</td>
      <td>GRV</td>
      <td>R</td>
      <td align="left">
        <p>Go Reverse</p>
        <p>Always read as zero.</p>
        <p>GRV is a signal from RP04 disk which indicates head load sequence
          status.
        </p>
        <p>GRV is not implemented by the RP05/RP06 disk and is ignored by the
          diagnostics.
        </p>
        <p>See Note 2 on M7789/MB1. On the schematic, this pin has pulldown
          resistor.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>2</td>
      <td>DIGB</td>
      <td>R</td>
      <td align="left">
        <p>Drive to Inner Guard Buffer</p>
        <p>Always read as zero.</p>
        <p>DIGB is a signal from RP04 disk which indicates head load sequence
          status.
        </p>
        <p>DIGB is not implemented by the RP05/RP06 disk and is ignored by
          the diagnostics.
        </p>
        <p>See Note 2 on M7789/MB1. On the schematic, this pin has pulldown
          resistor.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>1</td>
      <td>DF20</td>
      <td>R</td>
      <td align="left">
        <p>Drive Forward 20 inches/sec</p>
        <p>Always read as zero.</p>
        <p>DF20 is a signal from RP04 disk which indicates head load sequence
          status.
        </p>
        <p>DF20 is not implemented by the RP05/RP06 disk and is ignored by
          the diagnostics.
        </p>
        <p>See Note 2 on M7789/MB1. On the schematic, this pin has pulldown
          resistor.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>0</td>
      <td>DF5</td>
      <td>R</td>
      <td align="left">
        <p>Drive Forward 5 inches/sec</p>
        <p>Always read as zero.</p>
        <p>DF5 is a signal from RP04 disk which indicates head load sequence
          status.
        </p>
        <p>DF5 is not implemented by the RP05/RP06 disk and is ignored by the
          diagnostics.
        </p>
        <p>See Note 2 on M7789/MB1. On the schematic, this pin has pulldown
          resistor.
        </p>
      </td>
    </tr>
  </tbody>
</table>

<h3>12.5.4 RP: Error #1 Register (RPER1)</h3>

<p>This register contains the error status of the addressed drive.</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/rp/er1.png">
  <figcaption><b>Figure 83 - RP: Error Register #1 (RPER1)</b></figcaption>
</figure>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 52 - RP: Error Register #1 (RPER1) – IO Address 776714</b></th></tr>
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="450">
    <tr>
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>15</td>
      <td>DCK</td>
      <td>R/W</td>
      <td align="left">
        <p>Data Check</p>
        <p>DCK is implemented only as necessary to pass certain diagnostic
          tests.
        </p>
        <p>DCK is asserted under the following conditions:
          <ol>
            <li>Writing a '1' to DCK, or </li>
            <li>DCK is asserted in Diagnostic Mode (RPMR[DMD] = '1') when
              the data ECC check fails.
            </li>
          </ol>
        </p>
        <p>DCK is negated under the following conditions:
          <ol>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or </li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or </li>
            <li>Issuing a <em>Drive Clear</em> (RPCS1[FUN] = 4) command.</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>14</td>
      <td>UNS</td>
      <td>R/W</td>
      <td align="left">
        <p>Unsafe</p>
        <p>Not implemented.</p>
        <p>UNS is asserted by writing a '1' to DCK.</p>
        <p>UNS is negated under the following conditions:
          <ol>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or </li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or </li>
            <li>Issuing a <em>Drive Clear</em> (RPCS1[FUN] = 4) command.</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>13</td>
      <td>OPI</td>
      <td>R/W</td>
      <td align="left">
        <p>Operation Incomplete</p>
        <p>OPI is implemented only as necessary to pass certain diagnostic
          tests.
        </p>
        <p>OPI is asserted under the following conditions:
          <ol>
            <li>Writing a '1' to OPI, or </li>
            <li>OPI is asserted in Diagnostic Mode (RPMR[DMD] = '1') when a
              search operation or an search associated with a read or write
              operation is performed and three Diagnostic Index Pulses have
              been created (RPMR[DIND] = '1'). On a disk drive this would
              indicate that the Sector Pulse was missing.
            </li>
          </ol>
        </p>
        <p>OPI is negated under the following conditions:
          <ol>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or </li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or </li>
            <li>Issuing a <em>Drive Clear</em> (RPCS1[FUN] = 4) command.</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>12</td>
      <td>DTE</td>
      <td>R/W</td>
      <td align="left">
        <p>Drive Timing Error</p>
        <p>DTE is implemented only as necessary to pass certain diagnostic
          tests.
        </p>
        <p>DTE is asserted under the following conditions:
          <ol>
            <li>Writing a '1' to DTE, or </li>
            <li>OPI is asserted in Diagnostic Mode (RPMR[DMD] = '1') when
              a sector pulse is created (RPMR[DIND] = '1') during a data
              transfer. This indicates that the data was not written in time.
            </li>
          </ol>
        </p>
        <p>DTE is negated under the following conditions:
          <ol>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or </li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or </li>
            <li>Issuing a <em>Drive Clear</em> (RPCS1[FUN] = 4) command.</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>11</td>
      <td>WLE</td>
      <td>R/W</td>
      <td align="left">
        <p>Write Lock Error</p>
        <p>WLE is asserted by issuing a Write Command on a write protected
          drive.
        </p>
        <p>WLE is negated under the following conditions:
          <ol>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or </li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or </li>
            <li>Issuing a <em>Drive Clear</em> (RPCS1[FUN] = 4) command.</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>10</td>
      <td>IAE</td>
      <td>R/W</td>
      <td align="left">
        <p>Invalid Address Error</p>
        <p>IAE is asserted when an invalid cylinder, sector, or track is
          selected and any of the following commands is executed:
          <ol>
            <li>Read, or</li>
            <li>Read Header, or</li>
            <li>Write, or</li>
            <li>Write Header, </li>
            <li>Write Check, or</li>
            <li>Write Check Header, or</li>
            <li>Search, or</li>
            <li>Seek</li>
          </ol>
        </p>
        <p>IAE is negated under the following conditions:
          <ol>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or </li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or </li>
            <li>Issuing a <em>Drive Clear</em> (RPCS1[FUN] = 4) command.</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>9</td>
      <td>AOE</td>
      <td>R/W</td>
      <td align="left">
        <p>Address Overflow Error</p>
        <p>AOE is implemented only as necessary to pass certain diagnostic
          tests.
        </p>
        <p>AOE is asserted under the following conditions:
          <ol>
            <li>Writing a '1' to AOE, or </li>
            <li>AOE is asserted when the controller requests a data transfer
              beyond last sector of the last cylinder of the last track on
              the pack.
            </li>
          </ol>
        </p>
        <p>AOE is negated under the following conditions:
          <ol>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or </li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or </li>
            <li>Issuing a <em>Drive Clear</em> (RPCS1[FUN] = 4) command.</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>8</td>
      <td>HCRC</td>
      <td>R/W</td>
      <td align="left">
        <p>Header CRC Error</p>
        <p>HCRC is implemented only as necessary to pass certain diagnostic
          tests.
        </p>
        <p>HCRC is asserted under the following conditions:
          <ol>
            <li>Writing a '1' to HCRC, or </li>
            <li>HCRC is asserted a header CRC error is detected and
              Header Compare Inhibit is not enabled (rpOF[HCI] = '0').
            </li>
          </ol>
        </p>
        <p>HCRC is negated under the following conditions:
          <ol>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or </li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or </li>
            <li>Issuing a <em>Drive Clear</em> (RPCS1[FUN] = 4) command.</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>7</td>
      <td>HCE</td>
      <td>R/W</td>
      <td align="left">
        <p>Header Compare Error</p>
        <p>HCE is not implemented.</p>
        <p>HCE is asserted by writing a '1' to HCE.</p>
        <p>HCE is negated under the following conditions:
          <ol>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or </li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or </li>
            <li>Issuing a <em>Drive Clear</em> (RPCS1[FUN] = 4) command.</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>5</td>
      <td>WCF</td>
      <td>R/W</td>
      <td align="left">
        <p>Write Clock Failure</p>
        <p>WCF is not implemented.</p>
        <p>WCF is asserted by writing a '1' to WCF.</p>
        <p>WCF is negated under the following conditions:
          <ol>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or </li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or </li>
            <li>Issuing a <em>Drive Clear</em> (RPCS1[FUN] = 4) command.</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>4</td>
      <td>FER</td>
      <td>R/W</td>
      <td align="left">
        <p>Format Error</p>
        <p>FER is not implemented.</p>
        <p>FER is asserted by writing a '1' to FER.</p>
        <p>FER is negated under the following conditions:
          <ol>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or </li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or </li>
            <li>Issuing a <em>Drive Clear</em> (RPCS1[FUN] = 4) command.</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>3</td>
      <td>PAR</td>
      <td>R/W</td>
      <td align="left">
        <p>Parity Error</p>
        <p>PAR is implemented only as necessary to pass certain diagnostic
          tests. Normal parity is not implemented.
        </p>
        <p>PAR is asserted under the following conditions:
          <ol>
            <li>Writing a '1' to PAR, or</li>
            <li>Writing to any to Massbus Device Register when Parity Test
              (RPCS2[PAT] = '1') is active.
            </li>
          </ol>
        </p>
        <p>PAR is negated under the following conditions:
          <ol>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or</li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or</li>
            <li>Issuing a <em>Drive Clear</em> (RPCS1[FUN] = 4) command.</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>2</td>
      <td>RMR</td>
      <td>R/W</td>
      <td align="left">
        <p>Register Modification Refused</p>
        <p>RMR is asserted under the following conditions:
          <ol>
            <li>Writing a '1' to RMR, or</li>
            <li>Writing to any Massbus Device Register except RPAS or RPMR
              when the unit is not ready (RPDS[DRY] = '0').
            </li>
          </ol>
        </p>
        <p>RMR is negated under the following conditions:
          <ol>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or </li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or </li>
            <li>Issuing a <em>Drive Clear</em> (RPCS1[FUN] = 4) command.</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>1</td>
      <td>ILR</td>
      <td>R/W</td>
      <td align="left">
        <p>Illegal Register</p>
        <p>ILR should probably be asserted if a Massbus address greater
          than 017 (or an address past RPEC2) is accessed.
          ILR isn't implemented because it isn't tested.
          ILR <em>is</em> tested by the MT controller.
        </p>
        <p>ILR is asserted by writing a '1' to ILR.</p>
        <p>ILR is negated under the following conditions:
          <ol>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or </li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or </li>
            <li>Issuing a <em>Drive Clear</em> (RPCS1[FUN] = 4) command.</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>0</td>
      <td>ILF</td>
      <td>R/W</td>
      <td align="left">
        <p>Illegal Function</p>
        <p>ILF is asserted under the following conditions:
          <ol>
            <li>Writing a '1' to ILF, or</li>
            <li>Executing an illegal function, or</li>
            <li>Executing any command other than <em>Drive Clear</em>
              (RPCS1[FUN] = 4) with  a Composite Error (RPDS[ERR]) = '1')
              active.
            </li>
          </ol>
        </p>
        <p>ILF is negated under the following conditions:
          <ol>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or </li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or </li>
            <li>Issuing a <em>Drive Clear</em> (RPCS1[FUN] = 4) command.</li>
          </ol>
        </p>
      </td>
    </tr>
  </tbody>
</table>

<h3>12.5.5 RP: Attention Summary Register (RPAS)</h3>

<p>The Attention Summary Pseudo Register allows the program to examine or modify
  the status of all disk drives in a single operation.
</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/rp/as.png">
  <figcaption><b>Figure 84 - RP: Attention Summary Register (RPAS)</b></figcaption>
</figure>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 53 - RP: Attention Summary (RPAS) – IO Address 776716</b></th></tr>
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="450">
    <tr>
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>15-8</td>
      <td>-</td>
      <td>R</td>
      <td align="left">
        <p>Writes ignored. </p>
        <p>Always read as zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>7</td>
      <td>ATA7</td>
      <td>R/W</td>
      <td align="left">
        <p>Attention Active on Disk 7</p>
        <p>ATA7 reflects value of Disk 7's RPDS[ATA].</p>
        <p>ATA7 is negated by writing 1 to Disk 7's RPDS[ATA].</p>
      </td>
    </tr>
    <tr align="center">
      <td>6</td>
      <td>ATA6</td>
      <td>R/W</td>
      <td align="left">
        <p>Attention Active on Disk 6</p>
        <p>ATA6 reflects value of Disk 6's RPDS[ATA].</p>
        <p>ATA6 is negated by writing 1 to Disk 6's RPDS[ATA].</p>
      </td>
    </tr>
    <tr align="center">
      <td>5</td>
      <td>ATA5</td>
      <td>R/W</td>
      <td align="left">
        <p>Attention Active on Disk 5</p>
        <p>ATA5 reflects value of Disk 5's RPDS[ATA].</p>
        <p>ATA5 is negated by writing 1 to Disk 5's RPDS[ATA].</p>
      </td>
    </tr>
    <tr align="center">
      <td>4</td>
      <td>ATA4</td>
      <td>R/W</td>
      <td align="left">
        <p>Attention Active on Disk 4</p>
        <p>ATA4 reflects value of Disk 4's RPDS[ATA].</p>
        <p>ATA4 is negated by writing 1 to Disk 4's RPDS[ATA].</p>
      </td>
    </tr>
    <tr align="center">
      <td>3</td>
      <td>ATA3</td>
      <td>R/W</td>
      <td align="left">
        <p>Attention Active on Disk 3</p>
        <p>ATA3 reflects value of Disk 3's RPDS[ATA].</p>
        <p>ATA3 is negated by writing 1 to Disk 3's RPDS[ATA].</p>
      </td>
    </tr>
    <tr align="center">
      <td>2</td>
      <td>ATA2</td>
      <td>R/W</td>
      <td align="left">
        <p>Attention Active on Disk 2</p>
        <p>ATA2 reflects value of Disk 2's RPDS[ATA].</p>
        <p>ATA2 is negated by writing 1 to Disk 2's RPDS[ATA].</p>
      </td>
    </tr>
    <tr align="center">
      <td>1</td>
      <td>ATA1</td>
      <td>R/W</td>
      <td align="left">
        <p>Attention Active on Disk 1</p>
        <p>ATA1 reflects value of Disk 1's RPDS[ATA].</p>
        <p>ATA1 is negated by writing 1 to Disk 1's RPDS[ATA].</p>
      </td>
    </tr>
    <tr align="center">
      <td>0</td>
      <td>ATA0</td>
      <td>R/W</td>
      <td align="left">
        <p>Attention Active on Disk 0</p>
        <p>ATA0 reflects value of Disk 0's RPDS[ATA].</p>
        <p>ATA0 is negated by writing 1 to Disk 0's RPDS[ATA].</p>
      </td>
    </tr>
  </tbody>
</table>

<h3>12.5.6 RP: Look Ahead Register (RPLA)</h3>

<p>This register would normally report the sector “under the head”. Highly
  optimized software could look at the current sector and optimally access
  data based on the actual sector position. This is not really necessary
  for Secure Digital (SDHC) media as it has no rotational latency.
</p>

<p>HOWEVER –</p>

<p>Some DSRPA diagnostics expect that the bit fields in the RPLA register
  change in a sensible manner - i.e., the disk rotates at 3600 RPM and
  the sectors change accordingly. Also some diagnostics expect that when
  a search command completes, the contents of the RPLA register are
  consistent with the sector specified in the RPDA register.
</p>

<p>The RP has special Diagnostic Mode hardware that allows the sector
  addressing to be tested via the Maintenance Mode Register (RPMR) and
  the Look Ahead Register (RPLA).
  This is enabled when the unit is in Diagnostic Mode (RPMR[DMD] asserted).
</p>

<p>In 18-bit mode (RPMR[FMT22] negated), there are 20 sectors per track.
  There are 672 bytes per sector and therefore 13440 bytes per track.
  Of the 672 bytes of data per sector, 576 bytes are payload and 96 bytes
  are pre-header, header, header gap, ECC, data gap, and tolerance gap.
</p>

<p>In 16-bit mode, (RPMR[FMT22] asserted), there are 22 sectors per track.
  There are 608 bytes per sector and therefore 13376 bytes per track.
  Of the 608 bytes of data per sector, 512 bytes are payload and 96 bytes
  are pre-header, header, header gap, ECC, data gap, and tolerance gap.
</p>

<p>The sector byte counter can be reset by simulating an index pulse by
  setting then clearing the Diagnostic Index Pulse bit of the
  Maintenance Register (RPMR[DIND]).
  Thereafter, the sector byte counter can be incremented by bit-banging the
  Diagnostic Sector Clock (RPMR[DSCK]) bit. The result can be observed via
  the Look Ahead Register.
</p>

<p>The Look Ahead Extension (RPLA[LAE]) field is incremented to 1 on the
  127th clock pulse, incremented to 2 on the 255th clock pulse, and
  incremented to 3 on the 511th clock pulse.x
  In 18-bit mode (RPMR[FMT22] negated), the Look Ahead Extension field is
  incremented back to 0 and the Look Ahead Sector (RLPA[LAS]) field is
  incremented on the 672nd clock pulse.
  In 16-bit mode, (RPMR[FMT22] asserted), the Look Ahead Extension field is
  incremented back to 0 and the Look Ahead Sector (RLPA[LAS]) field is
  incremented on the 609th clock pulse.
</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/rpxx/la.png">
  <figcaption><b>Figure 85 - RP: Look Ahead Register (RPLA)</b></figcaption>
</figure>

<table border="1 "align="center">
  <tr><th colspan=20><b>Table 54 - RP: Look Ahead (RPLA) – IO Address 776720</b></th></tr>
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="50">
    <col width="50">
    <col width="350">
    <tr>
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <th colspan="3">Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>15-12</td>
      <td>-</td>
      <td>R</td>
      <td colspan="3" align="left">
        <p>Writes ignored.</p>
        <p>Always read as zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>11-6</td>
      <td>LAS</td>
      <td>R</td>
      <td colspan="3" align="left">
        <p>Look Ahead Sector</p>
        <p>LAS is implemented only as necessary to pass certain diagnostic
          tests.
        </p>
        <p>In Diagnostic Mode (RPMR[DMD] asserted), LAS indicates the Sector
          ‘under the head’ as follows:
          <ol>
            <li>In 16-bit mode (RPMR[FMT22] = '1'), LAS is incremented after
              608 sector clocks. This mode stores 608 bytes per sector.
            </li>
            <li>In 18-bit mode(RPMR[FMT22] = '0'), LAS is incremented after
              672 sector clocks. This mode stores 672 bytes per sector.
            </li>
          </ol>
        </p>
        <p>Writes ignored.</p>
      </td>
    </tr>
    <tr align="center">
      <td rowspan="6">5-4</td>
      <td rowspan="6">LAE</td>
      <td rowspan="6">R</td>
      <td colspan="3" align="left">
        <p>Look Ahead Extension</p>
        <p>Look Ahead Extension is also only implemented as necessary to pass
          certain diagnostic tests.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td><b>BIT<br>5</b></td>
      <td><b>BIT<br>4</b></td>
      <td><b>Description</b></td>
    </tr>
    <tr align="center">
      <td>0</td>
      <td>0</td>
      <td align="left">
        <p>First quarter</p>
        <p>This is asserted during the sector clocks 0 thru 127.</p>
      </td>
    </tr>
    <tr align="center">
      <td>0</td>
      <td>1</td>
      <td align="left">
        <p>Second quarter</p>
        <p>This is asserted during the sector clocks 128 thru 255.</p>
      </td>
    </tr>
    <tr align="center">
      <td>1</td>
      <td>0</td>
      <td align="left">
        <p>Third quarter</p>
        <p>This is asserted during the sector clocks 256 thru 511.</p>
      </td>
    </tr>
    <tr align="center">
      <td>1</td>
      <td>1</td>
      <td align="left">
        <p>Fourth quarter</p>
        <p>This is asserted during the sector clocks above 512.</p>
      </td>
    </tr>
    <tr align="center">
      <td>3-0</td>
      <td>-</td>
      <td>R</td>
      <td colspan="3" align="left">
        <p>Writes ignored.</p>
        <p>Always read as zero.</p></td>
    </tr>
  </tbody>
</table>

<h3>12.5.7 RP: Maintenance Register (RPMR)</h3>

<p>The maintenance register is implemented as much as is required to pass
  diagnostic tests.
</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/rpxx/mr.png">
  <figcaption><b>Figure 86 - RP: Maintenance Register (RPMR)</b></figcaption>
</figure>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 55 - RP: Maintenance Register (RPMR) – IO Address 776724</b></th></tr>
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="450">
    <tr>
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th>R/W</td>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>15-10</td>
      <td>-</td>
      <td>R</td>
      <td align="left">
        <p>The M7774 schematic (Sheet RG2) implies that these bits were used
          by the RP04.
          I cannot confirm that. They are tied to GND on the RP06 backplane.
        </p>
        <p>Writes ignored.</p>
        <p>Always read as zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>9</td>
      <td>SBD</td>
      <td>R</td>
      <td align="left">
        <p>Sync Byte Detected</p>
        <p>SBD is implemented in Diagnostic Mode only and is asserted when
          Sync Bytes are detected in the Disk Header. This implementation
          is only required to pass certain diagnostics.
        </p>
        <p>Writes ignored.</p>
        <p>Sync Bytes separate various fields in the disk header.</p>
        <p>Note: On a real RPxx disk, after the sector pulse, the data is
          stored on the disk as follows:
          <ol>
            <li>Pre-header sync ending with a Sync Byte (20 words)</li>
            <li>Header Field (5 words)</li>
            <li>Header Gap ending with a Sync Byte (6 words)</li>
            <li>Data Field (256 18-bit words)</li>
            <li>ECC Field (2 words)</li>
            <li>Data Gap (1 word)</li>
            <li>Tolerance Gap which is unwritten space until the next sector
              pulse. This allows some variation in the disk rotation speed.
            </li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>8</td>
      <td>ZD</td>
      <td>R</td>
      <td align="left">
        <p>Zero detect</p>
        <p>ZD is implemented in Diagnostic Mode only and is asserted
          if the ECC is zero after reading the ECC field.
          This implementation is only required to pass certain
          diagnostics.
        </p>
        <p>Read only.</p>
        <p>Writes ignored.</p>
      </td>
    </tr>
    <tr align="center">
      <td>7</td>
      <td>DFE</td>
      <td>R</td>
      <td align="left">
        <p>Data Field Envelope</p>
        <p>DFE is implemented in Diagnostic Mode only and is asserted
          when the Data Field of the sector is under the disk head.
          This field of the disk stores 256 words of data.
          This corresponds to 4608 bits in 18-bit mode or
          4096 bits in 16-bit mode.
        </p>
        <p>DFE is asserted on the bits (set by RPMR[DCLK]) of the sector as
          follows:
          <ol>
            <li>In 16-bit mode (RPMR[FMT22] = '1'), DFE is asserted when the
              number of bits is between 496 and 4591 (or one bit less than
              256 16-bit words).
            </li>
            <li>In 18-bit mode (RPMR[FMT22] = '0'), DFE is asserted when the
              number of bits is between 496 and 5103 (or one bit less than
              256 18-bit words).
            </li>
          </ol>
        </p>
        <p>Read only.</p>
        <p>Writes ignored.</p>
        <p>Note: The EK-RP056-MM-01 (Dec 1975) Maintenance Manual documents
          this bit in the wrong position of the RPMR. See MP-00086 Schematics
          (M7774/RG2) and DSRPA diagnostic.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>6</td>
      <td>ECE</td>
      <td>R</td>
      <td align="left">
        <p>Error Correction Envelope</p>
        <p>ECE is asserted when the ECC Field or the sector is under the
          disk head. This field of the disk stores 2x 16-bit words of data
          or a 32 bits.
        </p>
        <p>DFE is asserted on the bits (set by RPMR[DCLK]) of the sector as
          follows:
          <ol>
            <li>4592nd to 4623nd bits (16-bit mode)</li>
            <li>5104th to 5135th bits (18-bit mode)</li>
          </ol>
        </p>
        <p>Read only.</p>
        <p>Writes ignored.</p>
        <p>Note: The EK-RP056-MM-01 (Dec 1975) Maintenance Manual documents
          this bit in the wrong position of the RPMR. See MP-00086 Schematics
          (M7774/RG2) and DSRPA diagnostic.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>5</td>
      <td>DWRD</td>
      <td>R/W</td>
      <td align="left">
        <p>Diagnostic Write Data</p>
        <p>In Diagnostic Mode (RPMR[DMD] asserted) and during a Write Data
          Command or Write Header Command the bits that would have been
          written to the disk can be read serially from this bit. This
          includes the sector header (if applicable), data fields, ECC
          fields, and data gap. These bits are clocked by the falling edge
          of the Diagnostic Data Clock (RPMR[DCLK]).
        </p>
        <p>Read only.</p>
        <p>Writes ignored.</p>
      </td>
    </tr>
    <tr align="center">
      <td>4</td>
      <td>DRDD</td>
      <td>R/W</td>
      <td align="left">
        <p>Diagnostic Read Data</p>
        <p>In Diagnostic Mode (RPMR[DMD] asserted) and during a Read
          Command, Read Header Command, Write Check Command, or Write
          Check Header Command, the bits that are read by this port
          are handled by the controller as if they had been read by
          the disk drive. This includes the sector header (if applicable),
          data fields, ECC fields, and data gap. These bits are clocked
          by the falling edge of the Diagnostic Data Clock (RPMR[DCLK]).
        </p>
        <p>Reading this bit returns the last value that was written.</p>
        <p>When RPMR[DMD] is negated, this signal is held in reset.</p>
        <p>Read only.</p>
        <p>Writes ignored.</p>
      </td>
    </tr>
    <tr align="center">
      <td>3</td>
      <td>DSCK</td>
      <td>R/W</td>
      <td align="left">
        <p>Diagnostic Sector Clock</p>
        <p>In Normal Mode (RPMR[DMD] = '0'), writes are ignored and DSC
          is read as zero. In this mode on a real RP06, the sector clock
          is used to read bytes into the data shift register.
          The KS10 FPGA implementation using a SD Card does not require
          a sector clock so this is not implemented.
        </p>
        <p>In Diagnostic Mode (RPMR[DMD] = '1'), DSC becomes read/write.
          In this mode, writing a '1' to DSCK generates a sector clock.
          The Sector Counter (and Sector Extension Counter) is incremented
          once per byte of data and may be observed by reading the RPLA
          register contents.
          See the RPLA register description. This allows the drive
          electronics to be tested  without a functioning disk drive
          but is only implemented as required to pass certain diagnostic
          tests.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>2</td>
      <td>DIND</td>
      <td>R/W</td>
      <td align="left">
        <p>Diagnostic Index Pulse</p>
        <p>In Normal Mode (RPMR[DMD] = '0'), writes are ignored and DIND is
          read as zero. In this mode on a real RP06,the Sector Pulse is read
          optically from the disk media and is asserted immediately before the
          first sector on the cylinder. The KS10 FPGA implementation using
          an SD Card does not require a Index Pulse so this is not implemented.
        </p>
        <p>In Diagnostic Mode (RPMR[DMD] = '1'), DIND becomes read/write.
          In this mode, the Sector Pulse can be simulated by writing to DIND.
          This resets the Sector Counter (see RPLA register).
          This allows the drive electronics to be tested without a
          functioning disk drive but is only implemented as required to
          pass certain diagnostic tests.
        </p>
</p>
</td>
</tr>
<tr align="center">
  <td>1</td>
  <td>DCLK</td>
  <td>R/W</td>
  <td align="left">
    <p>Diagnostic Data Clock</p>
    <p>In Normal Mode (RPMR[DMD] = '0'), writes are ignored and DCLK is
      read as zero. In this mode on a real RP06, the Data Clock is encoded
      with the Data and is stored on the rotating media. The Data Clock is
      recovered by the drive electronics as the signal from the read head
      is read from the disk drive. The KS10 FPGA implementation using
      an SD Card does not require a Data Clock so this is not implemented.
    </p>
    <p>In Diagnostic Mode (RPMR[DMD] = '1'), DCLK becomes read/write. In
      this mode, the Data Clock can be simulated by writing to DCLK.
      Each rising edge of the DCLK clocks one bit of data as if the data
      was read from the disk drive. This allows the drive electronics to
      be tested without a functioning disk drive but is only implemented
      as required to pass certain diagnostic tests.
    </p>
  </td>
</tr>
<tr align="center">
  <td>0</td>
  <td>DMD</td>
  <td>R/W</td>
  <td align="left">
    <p>Diagnostic Mode</p>
    <p>Asserting DMD configures the disk drive into Diagnostic Mode.</p>
  </td>
</tr>
</tbody>
</table>

<h3>12.5.8 RP: Drive Type Register (RPDT)</h3>

<p>This register indicates the type of disk drive or tape drive that is
  connected to the controller.
</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/rpxx/dt.png">
  <figcaption><b>Figure 87 - RP: Drive Type Register (RPDT)</b></figcaption>
</figure>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 56 - RP: Drive Type Register (RPDT) – IO Address 776726</b></th></tr>
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="350">
    <tr>
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <th>Drive</th>
      <th>Register Contents</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>15-14</td>
      <td>-</td>
      <td>R</td>
      <td>All</td>
      <td align="left">Always zero.</td>
    </tr>
    <tr align="center">
      <td>13</td>
      <td>MOH</td>
      <td>R</td>
      <td>All</td>
      <td align="left">
        <p>Always one.</p>
        <p>Indicates a 'moving head' disk drive.</p>
      </td>
    </tr>
    <tr align="center">
      <td>12</td>
      <td>-</td>
      <td>R</td>
      <td>All</td>
      <td align="left">Always zero.</td>
    </tr>
    <tr align="center">
      <td>11</td>
      <td>DRQ</td>
      <td>R</td>
      <td>All</td>
      <td align="left">
        <p>Always one.</p>
        <p>This is not a 'dual port' disk drive.</p>
      </td>
    </tr>
    <tr align="center">
      <td>10-8</td>
      <td>-</td>
      <td>R</td>
      <td>All</td>
      <td align="left">Always zero.</td>
    </tr>
    <tr align="center">
      <td rowspan="8">7-0</td>
      <td rowspan="8">DT</td>
      <td rowspan="8">R</td>
      <td>RP04</td>
      <td align="left">020<br>RPDT reports 020020</td>
    </tr>
    <tr align="center">
      <td>RP05</td>
      <td align="left">021<br>RPDT reports 020021</td>
    </tr>
    <tr align="center">
      <td>RP06</td>
      <td align="left">022<br>RPDT reports 020022</td>
    </tr>
    <tr align="center">
      <td>RM03</td>
      <td align="left">024<br>RPDT reports 020024</td>
    </tr>
    <tr align="center">
      <td>RM80</td>
      <td align="left">026<br>RPDT reports 020026</td>
    </tr>
    <tr align="center">
      <td>RM05</td>
      <td align="left">027<br>RPDT reports 020027</td>
    </tr>
    <tr align="center">
      <td>RP07</td>
      <td align="left">042<br>RPDT reports 020042</td>
    </tr>
  </tbody>
</table>

<h3>12.5.9 RP: Serial Number Register (RPSN)</h3>

<p>The RPSN register reports the Serial Number of the disk drive.
  The Serial Number is hardwired to the disk drive number.
  The values implemented in the FPGA are the same values that SIMH uses.
</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/rpxx/sn.png">
  <figcaption><b>Figure 88 - RP: Serial Number Register (RPSN)</b></figcaption>
</figure>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 57 - RP: Serial Number Register (RPSN) – IO Address 776730</b></th></tr>
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="350">
    <tr align="center">
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <th>Drive</th>
      <th>Register Contents</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td rowspan="8">15-0</td>
      <td rowspan="8">SN</td>
      <td rowspan="8">R</td>
      <td>0</td>
      <td align="left">000021</td>
    </tr>
    <tr align="center">
      <td>1</td>
      <td align="left">000022</td>
    </tr>
    <tr align="center">
      <td>2</td>
      <td align="left">000023</td>
    </tr>
    <tr align="center">
      <td>3</td>
      <td align="left">000024</td>
    </tr>
    <tr align="center">
      <td>4</td>
      <td align="left">000025</td>
    </tr>
    <tr align="center">
      <td>5</td>
      <td align="left">000026</td>
    </tr>
    <tr align="center">
      <td>6</td>
      <td align="left">000027</td>
    </tr>
    <tr align="center">
      <td>7</td>
      <td align="left">000030</td>
    </tr>
  </tbody>
</table>

<h3>12.5.10 RP: Offset Register (RPOF)</h3>

<p>An RPxx drive has the ability to offset its heads off of the track
  centerline in either direction. This would have been useful to read
  data of a disk drive where the head position was uncalibrated or
  where the disk had become damaged.
</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/rpxx/of.png">
  <figcaption><b>Figure 89 - RP: Offset Register (RPOF)</b></figcaption>
</figure>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 58 - RP: Offset Register (RPOF) – IO Address 776732</b></th></tr>
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="450">
    <tr>
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>15</td>
      <td>SCG</td>
      <td>R</td>
      <td align="left">
        <p>Sign Change</p>
        <p>Not implemented. A real disk would use this to verify head
          alignment.
        </p>
        <p>SCG is masked/ignored by diagnostics.</p>
        <p>Writes ignored.</p>
        <p>Always read as zero.</p>
        <p>Note: The document “RP04 Moving Head Disk Subsystem Maintenance
          Manual”(DEC-11-HRJPA-B-D) says that SCG is read/write while the
          schematic shows it as read-only.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>14-13</td>
      <td>-</td>
      <td>R</td>
      <td align="left">
        <p>Writes ignored.</p>
        <p>Always read as zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>12</td>
      <td>FMT22</td>
      <td>R/W</td>
      <td align="left">
        <p>Format</p>
        <p>FMT22 is implemented only as necessary to pass certain diagnostic
          tests.
        </p>
        <p>In Diagnostic Mode (RPMR[DMD] = '1'), FMT22 controls whether the
          disk is configured for 16-bit or 18-bit operation.
        </p>
        <p>When FMT22 is negated, the disk drive and controller is configured
          for 18-bit operation. When FMT22 is asserted, the disk drive and
          controller is configured for 16-bit operation.
        </p>
        <p>In this implementation and regardless of the settings when not in
          Diagnostic Mode, the disk drive always operates in 18-bit mode.
        </p>
        <p>FMT22 is asserted by writing a '1 to FMT22.</p>
        <p>FMT22 is negated by:
          <ol>
            <li>Writing a '0' to FMT22, or</li>
            <li>Executing a Read-in Preset command.</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>11</td>
      <td>ECI</td>
      <td>R/W</td>
      <td align="left">
        <p>Error Correction Inhibit</p>
        <p>ECI is implemented only as necessary to pass certain diagnostic
          tests.
        </p>
        <p>In Diagnostic Mode (RPMR[DMD] asserted), ECI inhibits the Error
          Correction when a ECC error is detected.
        </p>
        <p>ECI is asserted by writing a '1 to ECI.</p>
        <p>ECI is negated by:
          <ol>
            <li>Writing a '0' to ECI, or</li>
            <li>Executing a Read-in Preset command.</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>10</td>
      <td>HCI</td>
      <td>R/W</td>
      <td align="left">
        <p>Header Compare Inhibit</p>
        <p>HCI is implemented only as necessary to pass certain diagnostic
          tests.
        </p>
        <p>In Diagnostic Mode (RPMR[DMD] asserted), HCI prevents reporting
          the header CRC errors. See RPER1[HCRC].
        </p>
        <p>HCI is asserted by writing a '1 to HCI.</p>
        <p>HCI is negated by:
          <ol>
            <li>Writing a '0' to HCI, or</li>
            <li>Executing a Read-in Preset command.</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>9-8</td>
      <td>-</td>
      <td>R</td>
      <td align="left">
        <p>Writes ignored.</p>
        <p>Always read as zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>7</td>
      <td>OFD</td>
      <td>R/W</td>
      <td align="left">
        <p>Head offset Direction</p>
        <p>OFD is implemented only as necessary to pass certain diagnostic
          tests.
        </p>
        <p>OFD does nothing. Normally this would control the direction that
          the head is offset from the center of the track.
        </p>
        <p>OFD is asserted by writing a '1 to OFD.</p>
        <p>OFD is negated by:
          <ol>
            <li>Writing a '0' to OFD , or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or</li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or</li>
            <li>Executing a "Return to Center" command, or</li>
            <li>Executing a Seek command, or</li>
            <li>Executing a command that has an associated implied
              "Return to Center" command such as:
              <ol>
                <li>Write Command</li>
                <li>Write Header Command</li>
              </ol>
            </li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>6-0</td>
      <td>OFS</td>
      <td>R/W</td>
      <td align="left">
        <p>Head offset in 25 micro-inch increments</p>
        <p>OFS is implemented only as necessary to pass certain diagnostic
          tests.
        </p>
        <p>OFS does nothing. Normally this would control the distance that
          the head is offset from the center of the track.
        </p>
        <p>OFS is asserted by writing a '1 to OFS.</p>
        <p>OFS is negated by:
          <ol>
            <li>Writing a '0' to OFS , or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or</li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or</li>
            <li>Executing a "Return to Center" command, or</li>
            <li>Executing a Seek command, or</li>
            <li>Executing a command that has an associated implied
              "Return to Center" command such as:
              <ol>
                <li>Write Command</li>
                <li>Write Header Command</li>
              </ol>
            </li>
          </ol>
        </p>
      </td>
    </tr>
  </tbody>
</table>

<h3>12.5.11 RP: Desired Cylinder Register (RPDC)</h3>

<p>A seek operation, implied or otherwise, seeks to the cylinder that is
  specified in this register.
</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/rpxx/dc.png">
  <figcaption><b>Figure 90 - RP: Desired Cylinder Register (RPDC)</b></figcaption>
</figure>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 59 - RP: Desired Cylinder (RPDC) – IO Address 776734</b></th></tr>
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="450">
    <tr>
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>15-10</td>
      <td>-</td>
      <td>R</td>
      <td align="left">
        <p>Writes ignored.</p>
        <p>Always read as zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>9-0</td>
      <td>DCA</td>
      <td>R/W</td>
      <td align="left">
        <p>Desired Cylinder</p>
        <p>DCA is modified by writing.</p>
        <p>DCA Incremented following a read/write of the last sector of
          the last track of the cylinder.
        </p>
        <p>Cleared by:
          <ol>
            <li>Read-in Preset command, or</li>
            <li>Recalibrate command.</li>
          </ol>
        </p>
        <p>DCA is <b>NOT</b> reset by either
          asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or
          asserting <em>Controller Clear</em> (RHCS1[CLR] = '1').
        </p>
      </td>
    </tr>
  </tbody>
</table>

<h3>12.5.12 RP: Current Cylinder Register (RPCC)</h3>

<p>This register contains the current head position.</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/rpxx/cc.png">
  <figcaption><b>Figure 91 - RP: Current Cylinder Register (RPCC)</b></figcaption>
</figure>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 60 - RP: Current Cylinder (RPCC) – IO Address 776736</b></th></tr>
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="450">
    <tr>
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>15-10</td>
      <td>-</td>
      <td>R</td>
      <td align="left">
        <p>Writes ignored.</p>
        <p>Always read as zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>9-0</td>
      <td>CCA</td>
      <td>R</td>
      <td align="left">
        <p>Current Cylinder Address<p>
        <p>The Current Cylinder Address (CCA) is updated with the contents
          of the Desired Cylinder Address (DCA) under the following conditions:
          <ol>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or</li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or</li>
            <li>After the following commands that cause head motion:</li>
            <ol>
              <li>Unload Command</li>
              <li>Seek Command </li>
              <li>Implied seek, which includes the following commands:</li>
              <ol>
                <li>Read Command, or</li>
                <li>Write Command, or</li>
                <li>Write Check Command, or</li>
                <li>Search Command</li>
              </ol>
            </ol>
          </ol>
        <p>CCA is cleared by a Recalibrate Command. </p>
        <p>Note: In Diagnostic Mode (RPMR[DMD] = '1'), everything described
          above still occurs; however, the actual RP06 head does not move.
          This causes the controller and disk to become "unsynchronized".
          This behavior is tested by DSRPA TEST-270. Exiting Diagnostic Mode
          and executing a Recalibrate function restores synchronization.
        </p>
      </td>
    </tr>
  </tbody>
</table>

<h3>12.5.13 RP: Error Status #2 Register (RPER2)</h3>

<p>The RPER2 Register would normally report disk hardware status. This
  register is read/write but is never modified by the disk controller.
  This is tested by the DSRPA diagnostics.
</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/rpxx/er2.png">
  <figcaption><b>Figure 92 - RP: Error Status #2 (RPER2)</b></figcaption>
</figure>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 61 - RP: Error Status Register #2 (RPER2) – IO Address 776740</b></th></tr>
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="450">
    <tr>
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th>R/W</td>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>15</td>
      <td>-</td>
      <td>R/W</td>
      <td align="left">
        <p>Not used</p>
        <p>Asserted by writing a '1'.</p>
        <p>Negated by one of the following:
          <ol>
            <li>Writing a '0', or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or</li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or</li>
            <li>Issuing a <em>Drive Clear</em> (RPCS1[FUN] = 4) command.</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>14</td>
      <td>-</td>
      <td>R/W</td>
      <td align="left">
        <p>Not used</p>
        <p>Asserted by writing a '1'.</p>
        <p>Negated by one of the following:
          <ol>
            <li>Writing a '0', or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or</li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or</li>
            <li>Issuing a <em>Drive Clear</em> (RPCS1[FUN] = 4) command.</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>13</td>
      <td>PLO</br>(PLU)</td>
      <td>R/W</td>
      <td align="left">
        <p>PLO unsafe</p>
        <p>Not implemented.</p>
        <p>PLO is asserted by writing a '1' to PLO.</p>
        <p>PLO is negated by one of the following:
          <ol>
            <li>Writing a '0' to PLO, or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or</li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or</li>
            <li>Issuing a <em>Drive Clear</em> (RPCS1[FUN] = 4) command.</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>12</td>
      <td>IXE</td>
      <td>R/W</td>
      <td align="left">
        <p>
        <p>Index Error</p>
        <p>Not implemented.</p>
        <p>IXE is asserted by writing a '1' to TXE.</p>
        <p>IXE is negated by one of the following:
          <ol>
            <li>Writing a '0' to IXE, or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or</li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or</li>
            <li>Issuing a <em>Drive Clear</em> (RPCS1[FUN] = 4) command.</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>10</td>
      <td>NHS</td>
      <td>R/W</td>
      <td align="left">
        <p>
        <p>No Head Select</p>
        <p>Not implemented.</p>
        <p>NHS is asserted by writing a '1' to NHS.</p>
        <p>NHS is negated by one of the following:
          <ol>
            <li>Writing a '0' to NHS, or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or</li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or</li>
            <li>Issuing a <em>Drive Clear</em> (RPCS1[FUN] = 4) command.</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>9</td>
      <td>MHS</td>
      <td>R/W</td>
      <td align="left">
        <p>Multiple Head Select</p>
        <p>Not implemented.</p>
        <p>MHS is asserted by writing a '1' to NHS.</p>
        <p>MHS us negated by one of the following:
          <ol>
            <li>Writing a '0' to NHS, or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or</li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or</li>
            <li>Issuing a <em>Drive Clear</em> (RPCS1[FUN] = 4) command.</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>8</td>
      <td>WRU</td>
      <td>R/W</td>
      <td align="left">
        <p>Write Ready Unsafe</p>
        <p>Not implemented.</p>
        <p>WRU is asserted by writing a '1' to WRU.</p>
        <p>WRU is negated by one of the following:
          <ol>
            <li>Writing a '0' to WRU, or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or</li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or</li>
            <li>Issuing a <em>Drive Clear</em> (RPCS1[FUN] = 4) command.</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>7</td>
      <td>ABS</td>
      <td>R/W</td>
      <td align="left">
        <p>Abnormal Stop</p>
        <p>Not implemented.</p>
        <p>ABS is asserted by writing a '1' ABS.</p>
        <p>ABS is negated by one of the following:
          <ol>
            <li>Writing a '0' to ABS, or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or</li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or</li>
            <li>Issuing a <em>Drive Clear</em> (RPCS1[FUN] = 4) command.</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>6</td>
      <td>TUF</td>
      <td>R/W</td>
      <td align="left">
        <p>Transitions Unsafe</p>
        <p>Not implemented.</p>
        <p>TUF is asserted by writing a '1' to TUF.</p>
        <p>TUF is negated by one of the following:
          <ol>
            <li>Writing a '0' to TUF, or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or</li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or</li>
            <li>Issuing a <em>Drive Clear</em> (RPCS1[FUN] = 4) command.</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>5</td>
      <td>TDF</td>
      <td>R/W</td>
      <td align="left">
        <p>Transitions Detected Failure</p>
        <p>Not implemented.</p>
        <p>TDF is asserted by writing a '1' to TDF.</p>
        <p>TDF is negated by one of the following:
          <ol>
            <li>Writing a '0' to TDF, or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or</li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or</li>
            <li>Issuing a <em>Drive Clear</em> (RPCS1[FUN] = 4) command.</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>4</td>
      <td>RAW</td>
      <td>R/W</td>
      <td align="left">
        <p>
        <p>Read And Write</p>
        <p>Not implemented.</p>
        <p>RAW is asserted by writing a '1' to RAW.</p>
        <p>RAW is negated by one of the following:
          <ol>
            <li>Writing a '0' is to RAW, or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or</li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or</li>
            <li>Issuing a <em>Drive Clear</em> (RPCS1[FUN] = 4) command.</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>3</td>
      <td>CSU</td>
      <td>R/W</td>
      <td align="left">
        <p>Current Switch Unsafe</p>
        <p>Not implemented.</p>
        <p>CSU is asserted by writing a '1' to CSU.</p>
        <p>CSU is negated by one of the following:
          <ol>
            <li>Writing a '0' to CSU, or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or</li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or</li>
            <li>Issuing a <em>Drive Clear</em> (RPCS1[FUN] = 4) command.</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>2</td>
      <td>WSU</td>
      <td>R/W</td>
      <td align="left">
        <p>Write Select Unsafe</p>
        <p>Not implemented.</p>
        <p>WSU is asserted by writing a '1' to WSU.</p>
        <p>WSU is negated by one of the following:
          <ol>
            <li>Writing a '0' to WSU, or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or</li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or</li>
            <li>Issuing a <em>Drive Clear</em> (RPCS1[FUN] = 4) command.</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>1</td>
      <td>CSF</td>
      <td>R/W</td>
      <td align="left">
        <p>Current Sink Failure</p>
        <p>Not implemented.</p>
        <p>CSF is asserted by writing a '1' to CSF.</p>
        <p>CSF is negated by one of the following:
          <ol>
            <li>Writing a '0' to CSF, or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or</li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or</li>
            <li>Issuing a <em>Drive Clear</em> (RPCS1[FUN] = 4) command.</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>0</td>
      <td>WCU</td>
      <td>R/W</td>
      <td align="left">
        <p>Write Current Unsafe</p>
        <p>Not implemented.</p>
        <p>WCU is asserted by writing a '1' to WCU.</p>
        <p>WCU is negated by one of the following:
          <ol>
            <li>Writing a '0' to WCU, or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or</li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or</li>
            <li>Issuing a <em>Drive Clear</em> (RPCS1[FUN] = 4) command.</li>
          </ol>
        </p>
      </td>
    </tr>
  </tbody>
</table>

<h3>12.5.14 RP: Error Status #3 Register (RPER3)</h3>

<p>
  The RPER3 Register would normally report error status. This register is
  read/write but is never modified by the disk controller. This is tested by
  the DSRPA diagnostics.
</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/rpxx/er3.png">
  <figcaption><b>Figure 93 - RP: Error Status #3 (RPER3)</b></figcaption>
</figure>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 62 - RP: Error Status Register #3 (RPER3) – IO Address 776742</b></th></tr>
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="450">
    <tr>
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>15</td>
      <td>OCE<br>(OCYL)</td>
      <td>R/W</td>
      <td align="left">
        <p>Off Cylinder Error</p>
        <p>Not implemented.</p>
        <p>OCE is asserted by writing a '1' to OCE.</p>
        <p>OCE is negated by one of the following:
          <ol>
            <li>Writing a '0' to OCE, or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or</li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or</li>
            <li>Issuing a <em>Drive Clear</em> (RPCS1[FUN] = 4) command.</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>14</td>
      <td>SKI</td>
      <td>R/W</td>
      <td align="left">
        <p>Seek Incomplete</p>
        <p>Not implemented.</p>
        <p>SKI is asserted by one of the following:
          <ol>
            <li>Writing a '1' to SKI</li>
            <li>Set in Maintenance Mode if you attempt to seek off the edge of
              the disk.
            </li>
          </ol>
        </p>
        <p>SKI is negated by one of the following:
          <ol>
            <li>Writing a '0' to SKI, or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or</li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or</li>
            <li>Issuing a <em>Drive Clear</em> (RPCS1[FUN] = 4) command.</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>13</td>
      <td>OPE</td>
      <td>R/W</td>
      <td align="left">
        <p>Unused.</p>
        <p>OPE is asserted by writing a '1' to OPE.</p>
        <p>OPE is negated by one of the following:
          <ol>
            <li>Writing a '0' to OPE, or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or</li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or</li>
            <li>Issuing a <em>Drive Clear</em> (RPCS1[FUN] = 4) command.</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>12-7</td>
      <td>-</td>
      <td>R/W</td>
      <td align="left">
        <p>Unused.</p>
        <p>Set by writing a '1' to any bits in this range.</p>
        <p>Cleared by:
          <ol>
            <li>Writing a '0' to any bits in this range, or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or</li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or</li>
            <li>Issuing a <em>Drive Clear</em> (RPCS1[FUN] = 4) command.</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>6</td>
      <td>ACL</td>
      <td>R/W</td>
      <td align="left">
        <p>AC Low</p>
        <p>Not implemented.</p>
        <p>ACL is aserted by writing a '1' to ACL.</p>
        <p>ACL is negated by one of the following:
          <ol>
            <li>Writing a '0' to ACL, or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or</li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or</li>
            <li>Issuing a <em>Drive Clear</em> (RPCS1[FUN] = 4) command</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>5</td>
      <td>DCL</td>
      <td>R/W</td>
      <td align="left">
        <p>DC Low.</p>
        <p>Not implemented.</p>
        <p>DCL is asserted by writing a '1' to DCL.</p>
        <p>DCL is negated by one of the following:
          <ol>
            <li>Writing a '0' to DCL, or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or</li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or</li>
            <li>Issuing a <em>Drive Clear</em> (RPCS1[FUN] = 4) command.</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>4</td>
      <td>F35</td>
      <td>R/W</td>
      <td align="left">
        <p>35V Regulator Failure</p>
        <p>Not implemented.</p>
        <p>F35 is asserted by writing a '1' to F35.</p>
        <p>F35 is negated by one of the following:
          <ol>
            <li>Writing a '0' to F35, or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or</li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or</li>
            <li>Issuing a <em>Drive Clear</em> (RPCS1[FUN] = 4) command.</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>3-2</td>
      <td>-</td>
      <td>R/W</td>
      <td align="left">
        <p>Unused.</p>
        <p>Asserted by writing a '1' to any bits in this range.</p>
        <p>Negated by one of the following:
          <ol>
            <li>Writing a '0' to any bits in this range, or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or</li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or</li>
            <li>Issuing a <em>Drive Clear</em> (RPCS1[FUN] = 4) command.</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>1</td>
      <td>VLU<br>(WA0)</td>
      <td>R/W</td>
      <td align="left">
        <p>Velocity Unsafe.</p>
        <p>Not implemented. </p>
        <p>VLU is asserted by writing a '1' to VLU.</p>
        <p>VLU is negated by one of the following:
          <ol>
            <li>Writing a '0' to VLU</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or</li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or</li>
            <li>Issuing a <em>Drive Clear</em> (RPCS1[FUN] = 4) command.</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>0</td>
      <td>DCU</td>
      <td>R/W</td>
      <td align="left">
        <p>DC Unsafe</p>
        <p>Not implemented.</p>
        <p>DCU is asserted by writing a '1' to DCU.</p>
        <p>DCU is negated by one of the following:
          <ol>
            <li>Writing a '0' to DCU, or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or</li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or</li>
            <li>Issuing a <em>Drive Clear</em> (RPCS1[FUN] = 4) command.</li>
          </ol>
        </p>
      </td>
    </tr>
  </tbody>
</table>

<h3>12.5.15 RP: Error Position Register (RPEC1)</h3>

<p>
  The ECC in the RP06 disk is a “Fire Code” with the following generator
  polynomial:
</p>

<p>
  g(x) = x<sup>32</sup>
  + x<sup>23</sup>
  + x<sup>21</sup>
  + x<sup>11</sup>
  + x<sup>2</sup>
  + 1 =
  (x<sup>21</sup> + 1)
  (x<sup>11</sup> + x<sup>2</sup> + 1)
</p>

<p>
  The RPEC1 Register reports the error position. The ECC (Fire Code) in the
  RP06 is only useful with a record length of 4644 bits or less. This is a
  valid assumption because the maximum RP06 record length in 18-bit mode
  is 4608 bits – which is 128 36-bit words.
  The record length is smaller in 16-bit mode.
</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/rpxx/ec1.png">
  <figcaption><b>Figure 94 - RP: Error Position Register (RPEC1)</b></figcaption>
</figure>

<table border="1" align="center" align="center">
  <tr><th colspan=20><b>Table 63 - RP: Error Position Register (RPEC1) – IO Address 776744</b></th></tr>
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="450">
    <tr>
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
        <p>Writes ignored.</p>
        <p>Always read as zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>12-0</td>
      <td>EC1</td>
      <td>R</td>
      <td align="left">
        <p> Not implemented.</p>
        <p>Writes ignored.</p>
        <p>Always read as zero.</p>
      </td>
    </tr>
  </tbody>
</table>

<h3>12.5.16 RP: Error Pattern Register (RPEC2)</h3>

<p>
  The RPEC2 Register reports error correction data. The ECC (Fire Code) in the
  RP06 can only correct burst errors with a length of 11 bits or less.
</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/rpxx/ec2.png">
  <figcaption><b>Figure 95 - RP: Error Pattern Register (RPEC2)</b></figcaption>
</figure>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 64 - RP: Error Pattern Register (RPEC2) – IO Address 776746</b></th></tr>
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="450">
    <tr>
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>15-12</td>
      <td>-</td>
      <td>R</td>
      <td align="left">
        <p>Writes ignored.</p>
        <p>Always read as zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>11-0</td>
      <td>EC2</td>
      <td>R</td>
      <td align="left">
        <p>Not implemented.</p>
        <p>Writes ignored.</p>
        <p>Always read as zero.</p>
      </td>
    </tr>
  </tbody>
</table>

<h2>12.6 RP: Functions</h2>

<p>The RH11/RPxx can execute the following commands:</p>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 65 - RP: Command Function Codes</b></th></tr>
  <thead>
    <col width="100">
    <col width="100">
    <col width="150">
    <col width="150">
    <col width="250">
    <tr align="center">
      <th>Function Code<br>(Octal)</th>
      <th>Operation</th>
      <th colspan="3">Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>0</td>
      <td>No Op</td>
      <td colspan="3" align="left">
        <p>No op</p>
        <p>Executing a No Op sets Drive Ready (RPDS[DRY]) immediately and
          has no other effect.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>1</td>
      <td>Unload</td>
      <td colspan="3" align="left">
        <p>Unload</p>
        <p>
          On an real RPxx disk, the unload function would unload the heads,
          spin-down the disk, off-line the disk drive. After this operation,
          the operator could change the disk pack, set the disk drive back
          on-line, spin-up the disk, and reload the heads.
        </p>
        <p>
          Unload is not implemented on the KS10 FPGA. It should probably
          just set the drive offline.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td rowspan="15">2</td>
      <td rowspan="15">Seek</td>
      <td colspan="3" align="left">
        <p>Seek</p>
        <p>
          A seek operation moves the heads to the appropriate cylinder.
          The seek operation is governed by three registers: the Desired
          Cylinder Register (RPDC), the Current Cylinder Register (RPCC),
          and a register that retains the simulated position of the disk
          head.
        </p>
        <p>
          The seek operation (or an implied seek operation) is initiated
          when a seek command, search command, or data transfer command
          (read, write, or write check) is issued and the desired cylinder
          register is different than the current cylinder register.
        </p>
        <p>
          The disk will not perform the seek operation if the desired
          cylinder is the same as the current cylinder. This is tested
          by DSPRA TEST-262.
          The disk will not preform the seek operation to an invalid
          address.
        </p>
        <!--
            Will the disk still seek if the track address or the sector
            address is invalid? Right now an invalid cylinder, track, or
            sector will prevent the disk from seeking.
            TODO: Check the schematic.
          -->
        <p>
          The RP06 advertises a track-to-track seek time of 6 milliseconds
          and a track 0 to track 814 seek time of 53 milliseconds.
          In the accurate mode, the seek timing that is implemented in
          the KS10 FPGA is tabularized below:
        </p>
      </td>
    </tr>
    <tr>
      <td colspan="3" align="center">
        <b>RP: RP06 Seek Timing</b>
      </td>
    </tr>
    <tr align="center">
      <td><b>Seek Distance<br>(cylinders)</b></td>
      <td><b>Seek Time<br>(milliseconds)</b></td>
      <td><b>Comment</b></td>
    </tr>
    <tr align="center">
      <td>0</td>
      <td>N/A</td>
      <td></td>
    </tr>
    <tr align="center">
      <td>1</td>
      <td>5</td>
      <td></td>
    </tr>
    <tr align="center">
      <td>2-3</td>
      <td>10</td>
      <td></td>
    </tr>
    <tr align="center">
      <td>4-7</td>
      <td>15</td>
      <td></td>
    </tr>
    <tr align="center">
      <td>8-15</td>
      <td>20</td>
      <td></td>
    </tr>
    <tr align="center">
      <td>16-31</td>
      <td>25</td>
      <td></td>
    </tr>
    <tr align="center">
      <td>32-63</td>
      <td>30</td>
      <td></td>
    </tr>
    <tr align="center">
      <td>64-127</td>
      <td>35</td>
      <td></td>
    </tr>
    <tr align="center">
      <td>128-255</td>
      <td>40</td>
      <td></td>
    </tr>
    <tr align="center">
      <td>256-511</td>
      <td>45</td>
      <td></td>
    </tr>
    <tr align="center">
      <td>512-1023</td>
      <td>50</td>
      <td align="left">RP06 max is 813</td>
    </tr>
    <tr align="center">
      <td colspan="3" align="left">
        <p>
          When the RPXX is in Diagnostic Mode (RPMR[DMD] = '1') the disk
          head does not move when a seek command is issued. If the seek
          command is aborted by asserting a
          Controller Clear Command (RHCS1[CLR] = '1'), the
          current cylinder register is updated with the contents of the
          desired cylinder register.
          Therefore the current cylinder and the position of the disk
          head can become unsynchronized.
          A recalibrate command will restore synchronization.
        </p>
        <p>
          An Seek Incomplete error (RPER3[SKI] = '1') may only be created
          in Diagnostic Mode and is asserted when the current cylinder
          and the disk head are unsynchronized as describe above and the
          disk is commanded to seek off of the edge of the disk – either
          toward the center of the disk or toward the edge of the disk.
          A Seek Incomplete error also causes the controller to execute
          an auto-recalibrate operation.
          The Seek Incomplete error and auto-recalibration operation is
          tested by DSRPA TEST-270.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>3</td>
      <td>Recalibrate</td>
      <td colspan="3" align="left">
        <p>Recalibrate</p>
        <p>
          The recalibrate function drives the disk to cylinder 0 and clears
          the Current Cylinder register (RPCC). The recalibrate timing is the
          same as a seek from the current cylinder to cylinder 0.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>4</td>
      <td>Drive<br>Clear</td>
      <td colspan="3" align="left">
        <p>Drive Clear</p>
        <p>
          Resets the selected disk device only. This does not affect disk
          devices. The Drive Clear function clears GO (CSR1[GO]) immediately.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>5</td>
      <td>Release</td>
      <td colspan="3" align="left">
        <p>Release</p>
        <p>
          The release command is used by dual port operations. This command
          performs Drive Clear function and releases the Drive for use by
          the other controller. Dual port operation is not implemented so
          this command just performs a Drive Clear function.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>6</td>
      <td>Offset</td>
      <td colspan="3" align="left">
        <p>Offset</p>
        <p>
          The offset command moves the disk head off of the centerline of the
          track by some fraction of the track spacing ("micro"-seek) and is
          used to extract data from a misaligned disk pack (among other things).
        </p>
        <p>
          The amount of offset is controlled by the RPOF[OFS] bits.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>7</td>
      <td>Center</td>
      <td colspan="3" align="left">
        <p>Return to Centerline</p>
        <p>
          This function returns the head position back to the centerline of
          the track.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>10</td>
      <td>Preset</td>
      <td colspan="3" align="left">
        <p>Read-in Preset</p>
        <p>
          The Preset command does the following:
          <ol>
            <li>Sets the Volume Valid (RPDS[VV]) bit, and</li>
            <li>Clears the Sector Address Register (RPDA[SA]), and</li>
            <li>Clears the Track Address Register (RPDA[TA]), and</li>
            <li>Clears the Desired Cylinder Address Register (RPDC[DCA]),
              and
            </li>
            <li>Clears the 16-bit format bit (RPOF[FMT22]), and</li>
            <li>Clears the Header Compare Inhibit bit (RPOF[HCI]), and</li>
            <li>Clears the Error Correction Inhibit bit (RPOF[ECI]).</li>
          </ol>
        </p>
        <p>
          The Preset command is often used to initialize the device prior to
          bootstrap.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>11</td>
      <td>Pack Ack</td>
      <td colspan="3" align="left">
        <p>Pack Acknowledge</p>
        <p>
          If Composite Error is negated (RPDS[ERR] = '0'), the functions
          asserts Volume Valid bit in the Drive Status Register
          (RPDS[VV] = '1').
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>14</td>
      <td>Search</td>
      <td colspan="3" align="left">
        <p>Search</p>
        <p>
          A search operation occurs after the seek operation and after the
          head selection operation. The search operation reads the sector
          headers and finds a specific sector on the selected track.
        </p>
        <p>
          A search operation may include an implied seek operation.
        </p>
        <p>A search operation may be separate from all other operations or
          may be part of a data transfer operation. The search time is
          related to the rotation speed of the disk. The minimum search time
          is zero if the disk is exactly the correct position to start
          reading data. The maximum search time is one complete rotation
          of the disk. In the case of the RP06, the disk rotates at 3600
          RPM; therefore the maximum search time is 16.67 milliseconds and
          the average search time is 8.33 milliseconds.
        </p>
        <p>
          The KS10 FPGA can simulate the disk rotation such that the sector
          under the head is constantly changing at a rate that is correct for
          the disk drive. The sector under the head is visible via the RPLA
          register. This is a very accurate simulation of disk rotation but
          is very slow. This level of simulation fidelity is required to pass
          some of the DSRPA diagnostics. For example: the DSRPA TEST-302
          diagnostic watches the RPLA register and verifies that the sector
          under the head (RPLA register) is the same as the desired sector
          (RPDS register) when the seek operation completes.
        </p>
        <p>
          The KS10 FPGA can also simulate a seek operation as just a short
          time delay. This is essentially the tactic used by SIMH. This is
          faster but less accurate and will fail some of the diagnostic tests.
        </p>
        <p>
          The selection between the fast search operation or the accurate
          search operation is controlled by a conditional compile in the
          Verilog code. The code must be re-synthesized to change the type
          of seek operation.
        </p>
        <p>
          The search function can also operate in Diagnostic Mode. In
          Diagnostic Mode, the search operation completes when a Diagnostic
          Index Pulse is created via bit-banging the Diagnostic Index bit
          (RPMR[DIND]) of the Maintenance Register.
        </p>
        <p>
          Regardless of Diagnostic Mode, the search command completes on
          a Class B Error.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>24</td>
      <td>Write<br>Check</td>
      <td colspan="3" align="left">
        <p>Write Check</p>
        <p>
          The Write Check operation does a word-by-word comparison between
          the contents of memory and the data read from disk drive.
          The status registers are update during the operation as follows:
          <ul>
            <li>The Word Counter (RPWC) is incremented by two for every word
              compared with memory.
            </li>
            <li>The Base Address (RPBA) is incremented by four for every word
              compared with memory.
            </li>
          </ul>
        </p>
        <p>
          The Write Check operation terminates when the Word Count Register
          (RPWC) increments to zero.
        </p>
        <p>
          When completed, the Write Check operation asserts Drive Ready
          (MTDS[DRY] = '1').
        </p>
        <p>
          If a mismatch is detected, a Write Check Error is asserted
          (RPCS2[WCE] = '1').
        </p>
        <p>
          Note: as far as the disk drive is concerned, a Write Check operation
          is identical to a Read operation. The comparison is handled in the
          RH11.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>25</td>
      <td>Write<br>Check<br>Header</td>
      <td colspan="3" align="left">
        <p>Write Check Header</p>
        <p>
          I don't actually know how this works or if this is used for anything.
          It does not seem necessary for the diagnostic programs.
        </p>
        <p>
          When completed, the Write Check Header operation asserts Drive
          Ready (MTDS[DRY] = '1').
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>30</td>
      <td>Write</td>
      <td colspan="3" align="left">
        <p>Write</p>
        <p>
          The Write operation reads data from memory and transfers the data to
          the disk drive. The status registers are updated during the
          operation as follows:
          <ul>
            <li>The Word Counter (RPWC) is incremented by two for every word
              read from memory.
            </li>
            <li>The Base Address (RPBA) is incremented by four for every word
              read from memory.
            </li>
          </ul>
        </p>
        <p>
          The Write operation terminates when the Word Count Register (RPWC)
          increments to zero. If a partial sector is written, the remainder
          of the sector is written with zeros.
        </p>
        <p>
          When completed, the Write operation asserts Drive Ready
          (MTDS[DRY] = '1').
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>31</td>
      <td>Write<br>Header</td>
      <td colspan="3" align="left">
        <p>Write Header</p>
        <p>
          On a real disk drive, the Write Header operation is used during the
          disk format process to write the sector header onto the disk pack.
        </p>
        <p>
          On the KS10, the parts of Write Header operation is implemented
          which saves the sector data to a RAM Buffer in order to pass some
          diagnostics.
        </p>
        <p>
          When completed, the Write Header operation asserts Drive Ready
          (MTDS[DRY] = '1').
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>34</td>
      <td>Read</td>
      <td colspan="3" align="left">
        <p>Read</p>
        <p>
          The Read Forward operation reads data from the Disk Drive and
          transfers the data to memory. The status registers are updated
          during the operation as follows:
          <ul>
            <li>The Word Counter (RPWC) is incremented by two for every word
              written to memory.
            </li>
            <li>The Base Address (RPBA) is incremented by four for every word
              written to memory.
            </li>
          </ul>
        </p>
        <p>
          The Read operation terminates when the Word Count Register (RPWC)
          increments to zero.
        <p>
        <p>
          When completed, the Read command asserts Drive Ready
          (MTDS[DRY] = '1').
        </p>
        <p>
          Note: when a read of a partial sector is requested, only the
          requested data is written to memory. Whether or not the whole
          sector is read from the disk drive is unknown and is invisible
          to the system.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>35</td>
      <td>Read<br>Header</td>
      <td colspan="3" align="left">
        <p>Read Header</p>
        <p>
          On a real disk drive, the Read Header operation is used to readback
          the sector header off of the disk pack to verify that it is correct.
        </p>
        <p>
          On the KS10, the parts of Read Header operation is implemented which
          can readback the sector data from a RAM Buffer in order to pass some
          diagnostics.
        </p>
        <p>
          When completed, the Read Header operation asserts Drive Ready
          (MTDS[DRY] = '1').
        </p>
      </td>
    </tr>
  </tbody>
</table>

<h2>12.7 RP: Status</h2>

<p>The RH11 Massbus Controller and RP06 Disk array appears to be working.</p>

<p>There may be minor issues with interrupts as this is probably not tested
  by the DSRPA diagnostics.
</p>

<p>The diagnostic status of the RH11 and RP06 is summarized below:</p>

<pre>
  DIAGNOSTIC                            Result
  ---------------------------------------------------------------- ------
  DSRPAC0 DECSYSTEM 2020 KS10/RH11 - RP06 BASIC DEVICE DIAGNOSTIC  <a href="https://github.com/KS10FPGA/KS10FPGA/issues/8"><span style="color: #00b050"><u>Pass</u></span></a>
  DSRMB0  DECSYSTEM 2020 RH11 - RM03/RP06 - RELIABILITY DIAGNOSTIC <span style="color: #ff0000">Fail</span>
</pre>

<p>
  Click on the underlined <span style="color: #00b050"><u>Pass</u></span>/<span style="color: #ff0000"><u>Fail</u></span>
  issues links in the table above for more information regarding status.
</p>

<h2>12.8 RP: Emulated Disk Benchmarks</h2>

<pre>
  * SMMON [DSQDC] - DECSYSTEM 2020 DIAGNOSTIC MONITOR - VER 0.3 *

  SMMON CMD - <b>DSRMB</b>

  DSRMB - DECSYSTEM 2020 RH11 - RM03/RP06 - RELIABILITY DIAGNOSTIC
  VERSION 0.2, SV=0.3, CPU#=4097, MCV=130, MCO=470, HO=0, KASW=003740 000000

  TTY SWITCH CONTROL ? - 0,S OR Y &lt;CR&gt; - <b>Y</b>

  LH SWITCHES <# OR ?> - <b>10</b>
    RH SWITCHES <# OR ?> - <b>20000</b>
      SWITCHES = 000010 020000

      MEMORY MAP =
      FROM     TO          SIZE/K
      00000000 03777777       1024


      RH11 - 1 - MASSBUS CONFIGURATION
      DRIVE - STATUS OF UNIT FOUND

      0 - RP06, DRIVE SER. NO.=0011., (OFFLINE)
      1 - RP06, DRIVE SER. NO.=0012., (OFFLINE)
      2 - RP06, DRIVE SER. NO.=0013., (ONLINE), WRT PROTECTED
      *** 11 FORMATTED BY, DRIVE SER. NO.=0000.,
      NAME    ID      TYPE

      3 - RP06, DRIVE SER. NO.=0014., (OFFLINE)
      4 - RP06, DRIVE SER. NO.=0015., (OFFLINE)
      5 - RP06, DRIVE SER. NO.=0016., (OFFLINE)
      6 - RP06, DRIVE SER. NO.=0017., (ONLINE), WRT ENABLED
      *** 10 FORMATTED BY, DRIVE SER. NO.=0000.,
      NAME    ID      TYPE

      7 - RP06, DRIVE SER. NO.=0018., (ONLINE), WRT ENABLED
      *** 10 FORMATTED BY, DRIVE SER. NO.=0000.,
      NAME    ID      TYPE


      WHAT DRIVE(S) TO BE TESTED (00 TO 77, ALL, H=HELP)? - <b>7</b>

      TYPE "H" FOR TEST NAME HELP MESSAGE
      WHAT TEST ? - <b>13</b>

      PTIME

      POSITION TIMING TESTS - ALL TIMES IN MILLISECONDS

      DRIVE   HIGH    LOW     RANGE   AVERAGE
      -----   ----    ---     -----   -------

      ROTATIONAL VELOCITY

      07      2.3     1.8     0.5     1.9

      RECALIBRATE TEST - 100. ITERATIONS

      07      0.0     0.0     0.0     0.0

      ALL SINGLE CYLINDER FORWARD SEEKS

      07      5.0     5.0     0.0     5.0

      ALL SINGLE CYLINDER REVERSE SEEKS

      07      5.0     5.0     0.0     5.0

      INCREMENTAL FORWARD SEEKS

      07      50.1    5.0     45.0    43.8

      INCREMENTAL REVERSE SEEKS

      07      50.1    5.0     45.0    43.8

      500. RANDOM SEEKS

      07      50.1    5.0     45.0    40.4

      AVERAGE SEEK TIME - 100. ITERATIONS

      07      40.0    40.0    0.0     40.0

      MAXIMUM SEEK TIME - 100. ITERATIONS

      07      50.1    50.1    0.0     50.1

      ====================

      WHAT TEST ? -
</pre>
<!--
Copyright 2023 Rob Doyle
SPDX-License-Identifier: GPL-2.0
-->

<h1>13 MT: Massbus Tape Controller (MT)</h1>

<p>The Massbus Tape Controller is a tape system consisting of a TM03 Tape
  Controller/Formatter and one or more TU77 Tape Transports. A real
  TM03/TU77 system reads and writes tape data in the industry standard
  1600 BPI Phase Encoded (PE) or 800 BPI Non-Return-to-Zero Inverted
  (NRZI) mode. None of the tape controllers or transports supported by
  the KS10 supported 6250 BPI Group Code Recording (GCR) density.
</p>

<p>In this implementation, the tape system is similar to a client/server
  system where the FPGA-based tape controller (client) requests access
  to tape data (read and write) via a register interface.
  The Console Processor (server) reads and writes standard SIMH ".tap"
  files, translates the data between a stream of bytes on the tape and
  36-bit PDP-10 words (with some metadata on the side), and makes the
  data available to the FPGA-based tape controller.
  In this case, metadata refers to tape objects like beginning-of-tape (BOT),
  end-of-tape (EOT), Tape Marks (TMs).
</p>

<p>The SIMH ".tap" format doesn't really create a distinction between PE
  or NRZI tape formats. The tape controller implementation extends this
  abstraction in a way such that tapes are always appear to be read and
  written in the proper format.
</p>

<p>Once the files are stored using the Console Processor's Linux filesystem,
  the ".tap" files can be stored anywhere on my network.
</p>

<p>This SIMH Tape Format is documented at
  <a href="http://simh.trailing-edge.com/docs/simh_magtape.pdf">
    http://simh.trailing-edge.com/docs/simh_magtape.pdf
  </a>.
</p>

<p>The translation between bytes on the tape and 36-bit (or 32-bit) PDP-10
  data is documented in the
  <a href="http://bitsavers.org/pdf/dec/magtape/tm03/TM03_UsersGuide.pdf">
    TM03 Magnetic Tape Formatter Users Guide (EK-0TM03-UG-003)
  </a>.
</p>

<p>Although the DSTUA and DSTUB Magtape diagnostics support the TM02 Tape
  Controller/Formatter and other tape transports besides the TU77, only the
  TM03 and the TU77 are supported currently.
</p>

<p>I should probably mention that I have a pair of Kennedy 9400s that have
  the same "Pertec" interface as the TU77 - if I wanted the full experience
  watching of spinning tapes.
  Mercifully I don't have enough FPGA pins available on the DE-10 Nano to
  implement the Pertec interface without some kind of an IO expander
  because a Pertec interface requires a <em>LOT</em> of pins - a standard
  Pertec interface has two 50-pin connectors.
  It might be more interesting to think about designing a generic
  USB-to-Pertec adapter and just plugging <em>that</em> into KS10 FPGA
  system. It also could be used for other things.
</p>

<p>
  At 170 pounds each, this is not near the top of my list of things to
  think bout.
</p>

<h2>13.1 MT: Device Registers Summary</h2>

<p>Each of the individual tape drives maintains some of its own state.
  In this context, that device state includes everything that would
  normally be associated with the physical tape drive.
  That device state includes the following registers:
</p>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 66 - MT: Device Registers</b></th></tr>
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="300">
    <tr>
      <th>Unibus Address</th>
      <th>Massbus Address<br>(octal)</th>
      <th>TU Register Name</th>
      <th>R/W</th>
      <th>Register Description</th>
    </tr>
  </thead>
  <tr align="center">
    <td>772440</td>
    <td>0</td>
    <td><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Tape-Controller-(MT)#mt-control-and-status-1-register-mtcs1">MTCS1</a></td>
    <td>R/W</td>
    <td align="left">Control and Status Register #1</td>
  </tr>
  <tr align="center">
    <td>772442</td>
    <td>-</td>
    <td><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/RH11-Massbus-Controller#rh11-word-count-rhwc-register">MTWC</a></td>
    <td>R/W</td>
    <td align="left">Word Count Register</td>
  </tr>
  <tr align="center">
    <td>772444</td>
    <td>-</td>
    <td><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/RH11-Massbus-Controller#rh11-bus-address-rhba-register">MTBA</a></td>
    <td>R/W</td>
    <td align="left">Bus Address Register</td>
  </tr>
  <tr align="center">
    <td>772446</td>
    <td>5</td>
    <td><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Tape-Controller-(MT)#mt-frame-count-register-mtfc">MTFC</a></td>
    <td>R/W</td>
    <td align="left">Frame Count Register</td> </tr>
  <tr align="center">
    <td>772450</td>
    <td>-</td>
    <td><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/RH11-Massbus-Controller#rh11-control-and-status-2-rhcs2-register">MTCS2</a></td>
    <td>R</td>
    <td align="left">Control and Status Register #2</td>
  </tr>
  <tr align="center">
    <td>772452</td>
    <td>1</td>
    <td><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Tape-Controller-(MT)#mt-drive-status-register-mtds">MTDS</a></td>
    <td>R</td>
    <td align="left">Drive Status Register</td>
  </tr>
  <tr align="center">
    <td>772454</td>
    <td>2</td>
    <td><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Tape-Controller-(MT)#mt-error-register-mter">MTER</a></td>
    <td>R</td>
    <td align="left">Error Register</td>
  </tr>
  <tr align="center">
    <td>772456</td>
    <td>4</td>
    <td><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Tape-Controller-(MT)#mt-attention-summary-register-mtas">MTAS</a></td>
    <td>R/W</td>
    <td align="left">Attention Summary Register</td>
  </tr>
  <tr align="center">
    <td>772460</td>
    <td>7</td>
    <td><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Tape-Controller-(MT)#mt-character-check-register-mtcc">MTCC</a></td>
    <td>R</td>
    <td align="left">Check Character Register</td>
  </tr>
  <tr align="center">
    <td>772462</td>
    <td>-</td>
    <td><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/RH11-Massbus-Controller#rh11-data-buffer-rhdb-register">MTDB</a></td>
    <td>R/W</td>
    <td align="left">Data Buffer Register</td>
  </tr>
  <tr align="center">
    <td>772464</td>
    <td>3</td>
    <td><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Tape-Controller-(MT)#mt-maintenance-register-mtmr">MTMR</a></td>
    <td>R/W</td>
    <td align="left">Maintenance Register</td>
  </tr>
  <tr align="center">
    <td>772466</td>
    <td>6</td>
    <td><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Tape-Controller-(MT)#mt-drive-type-register-mtdt">MTDT</a></td>
    <td>R</td>
    <td align="left">Drive Type Register</td>
  </tr>
  <tr align="center">
    <td>772470</td>
    <td>10</td>
    <td><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Tape-Controller-(MT)#mt-serial-number-register-mtsn">MTSN</a></td>
    <td>R</td>
    <td align="left">Serial Number Register</td>
  </tr>
  <tr align="center">
    <td>772472</td>
    <td>11</td>
    <td><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Tape-Controller-(MT)#mt-tape-control-register-mttc">MTTC</a></td>
    <td>R/W</td>
    <td align="left">Tape Control Register</td>
  </tr>
</table>

<h2>13.2 MT: Register Set</h2>

<h3>13.2.1 MT: Control and Status #1 Register (MTCS1)</h3>

<p>Some of the bits in the MTCS1 Register are implemented in the RH11
  Controller and some bits are implemented in the MT Device.
</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/mt/cs1.png">
  <figcaption><b>Figure 96 - MT: Control and Status Register #1 (MTCS1)</b></figcaption>
</figure>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 67 - MT: Control and Status Register #1 (MTCS1) – IO Address 772440</b></th></tr>
  <thead align="center">
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="300">
    <tr>
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <th colspan="2">Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>15</td>
      <td>SC</td>
      <td>R</td>
      <td colspan="2" align="left">See RH11 controller.</td>
    </tr>
    <tr align="center">
      <td>14</td>
      <td>TRE</td>
      <td>R/W</td>
      <td colspan="2" align="left">See RH11 controller.</td>
    </tr>
    <tr align="center">
      <td>13</td>
      <td>CPE</td>
      <td>R</td>
      <td colspan="2" align="left">See RH11 controller.</td>
    </tr>
    <tr align="center">
      <td>12</td>
      <td>0</td>
      <td>R</td>
      <td colspan="2" align="left">See RH11 controller.</td>
    </tr>
    <tr align="center">
      <td>11</td>
      <td>DVA</td>
      <td>R</td>
      <td colspan="2" align="left">
        <p>Drive available</p>
        <p>Always read as '1'<p>
      </td>
    </tr>
    <tr align="center">
      <td>10</td>
      <td>PSEL</td>
      <td>R/W</td>
      <td colspan="2" align="left">See RH11 controller.</td>
    </tr>
    <tr align="center">
      <td>9</td>
      <td>A17</td>
      <td>R/W</td>
      <td colspan="2" align="left">See RH11 controller.</td>
    </tr>
    <tr align="center">
      <td>8</td>
      <td>A16</td>
      <td>R/W</td>
      <td colspan="2" align="left">See RH11 controller.</td>
    </tr>
    <tr align="center">
      <td>7</td>
      <td>RDY</td>
      <td>R</td>
      <td colspan="2" align="left">See RH11 controller.</td>
    </tr>
    <tr align="center">
      <td>6</td>
      <td>IE</td>
      <td>R/W</td>
      <td colspan="2" align="left">See RH controller.</td>
    </tr>
    <tr align="center">
      <td rowspan="23">5-1</td>
      <td rowspan="23">FUN[4:0]</td>
      <td rowspan="23">R/W</td>
      <td colspan="2" align="left">
        <p>Controller Function</p>
        <p>See the section entitled
          <a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Massbus-Tape-Controller-(MT)#functions">
            Simulator Functions
          </a> for a description of these functions.
        </p>
        <p>FUN is only modified by writing to this field.
        <p>FUN is <b>NOT</b> reset by:
          <ol>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1') or </li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1').</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td><b>Code<br>(octal)</b></td>
      <td><b>Description</b></td>
    </tr>
    <tr align="center">
      <td>00</td>
      <td align="left">No operation</td>
    </tr>
    <tr align="center">
      <td>01</td>
      <td align="left">Unload</td>
    </tr>
    <tr align="center">
      <td>02</td>
      <td align="left">Illegal function</td>
    </tr>
    <tr align="center">
      <td>03</td>
      <td align="left">Rewind</td>
    </tr>
    <tr align="center">
      <td>04</td>
      <td align="left">Drive Clear</td>
    </tr>
    <tr align="center">
      <td>05-07</td>
      <td align="left">Illegal function</td>
    </tr>
    <tr align="center">
      <td>010</td>
      <td align="left">Read-in Preset</td>
    </tr>
    <tr align="center">
      <td>011</td>
      <td align="left">Illegal function</td>
    </tr>
    <tr align="center">
      <td>012</td>
      <td align="left">Erase</td>
    </tr>
    <tr align="center">
      <td>013</td>
      <td align="left">Write Tape Mark</td>
    </tr>
    <tr align="center">
      <td>014</td>
      <td align="left">Space Forward</td>
    </tr>
    <tr align="center">
      <td>015</td>
      <td align="left">Space Reverse</td>
    </tr>
    <tr align="center">
      <td>016-023</td>
      <td align="left">Illegal function</td>
    </tr>
    <tr align="center">
      <td>024</td>
      <td align="left">Write check forward</td>
    </tr>
    <tr align="center">
      <td>025-026</td>
      <td align="left">Illegal function</td>
    </tr>
    <tr align="center">
      <td>027</td>
      <td align="left">Write check reverse</td>
    </tr>
    <tr align="center">
      <td>030</td>
      <td align="left">Write forward</td>
    </tr>
    <tr align="center">
      <td>031-033</td>
      <td align="left">Illegal function</td>
    </tr>
    <tr align="center">
      <td>034</td>
      <td align="left">Read forward</td>
    </tr>
    <tr align="center">
      <td>035-036</td>
      <td align="left">Illegal function</td>
    </tr>
    <tr align="center">
      <td>037</td>
      <td align="left">Read reverse</td>
    </tr>
    <tr align="center">
      <td>0</td>
      <td>GO</td>
      <td>R/W</td>
      <td colspan="2" align="left">
        <p>Execute function specified in FUN field.</p>
        <p>GO is asserted by writing a '1' with proper parity
          (Parity Test (MTCS2[PAT]) negated).
        </p>
        <p>GO is negated when the command completes. Technically on
          read-back, GO is Drive Ready (MTDS[DRY]) negated.
        </p>
        <p>GO is <b>NOT</b> reset by:
          <ol>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1') or </li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1').</li>
          </ol>
        </p>
        <p>As noted above, the unit will not execute a command with
          incorrect parity.
        </p>
      </td>
    </tr>
  </tbody>
</table>

<h3>13.2.2 MT: Frame Count Register (MTFC)</h3>

<p>The Frame Count Register counts tape events.</p>

<p>When writing to tapes, the Frame Count register is loaded with the
  two's complement of the number of frames to be written. When the Frame
  Count register overflows to zero, the write operation terminates.
</p>

<p>When reading or performing a write-check operation, the Frame Count
  need not be specified and is automatically reset to zero for those
  operation.
  When the read or write-check operation is complete, the Frame Count
  Register contains the number of frames read from tape.
</p>

<p>This register is located on the M8909 Board and is on Sheet MBI 8 of
  the schematic.
</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/mt/fc.png">
  <figcaption><b>Figure 97 - MT: Frame Register (MTFC)</b></figcaption>
</figure>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 68 - MT: Frame Count Register (MTFC) – IO Address 772446</b></th></tr>
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="450">
    <tr>
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>15-0</td>
      <td>FC</td>
      <td>R/W</td>
      <td align="left">
        <p>Frame Count.</p>
        <p>The Frame Count Register operates as follows:
          <ol>
            <li>During a data transfer operation (read/write), this register
              is incremented each time a tape character is transferred to or
              from the tape.
            </li>
            <li>During a space operation, this register is incremented each
              time a record is detected.
            </li>
          </ol>
        </p>
        <p>The contents of the Frame Count register may be read by the
          controller at any time; but the controller can only write into
          this register when the transport is not performing a space
          operation or data transfer operation (GO negated).
        </p>
        <p>Altered by writing.</p>
        <p>Cleared by TBD.</p>
      </td>
    </tr>
  </tbody>
</table>

<h3>13.2.3 MT: Drive Status Register (MTDS)</h3>

<p>This register reports the status of the tape drive.</p>

<p>This register is located on the M8933 Board and is on the schematic
  Sheet TCCM7.
</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/mt/ds.png">
  <figcaption><b>Figure 98 - MT: Drive Status Register (MTDS)</b></figcaption>
</figure>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 69 - MT: Drive Status Register (MTDS) – IO Address 772452</b></th></tr>
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="450">
    <tr>
      <th>Bits(s)</th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>15</td>
      <td>ATA</td>
      <td>R</td>
      <td align="left">
        <p>Attention Active</p>
        <p>ATA is asserted by the Tape Control Unit (TCU) under the following
          conditions:
          <ol>
            <li>The selected transport is indicating that a Slave Status
              Change has occurred (RPDS[SLAC] = '1'), or
            </li>
            <li>The selected transport have become ready after a non-data
              transfer operation, or
            </li>
            <li>At the completion of any command.</li>
          </ol>
        </p>
        <p>ATA is negated under the following conditions:
          <ol>
            <li>Asserting <em>IO Bridge Clear<em> (UBACSR[INI] = '1'), or</li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or</li>
            <li>Issuing a <em>Drive Clear</em> (MTCS2[FUN] = 4) command, or</li>
            <li>Writing a '1' to the bit associated with this drive in the
              Attention Summary (MTAS) pseudo register, or
            </li>
            <li>Writing to MTCS1 under the following conditions:
              <ol type="a">
                <li>Go-bit (MTCS1[GO]) asserted, and
                <li>No Parity Error (MTCS2[PAT] negated), and
                <li>No Composite Error (MTDS[ERR] negated)
              </ol>
            </li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>14</td>
      <td>ERR</td>
      <td>R</td>
      <td align="left">
        <p>Composite Error</p>
        <p>ERR is asserted by the Tape Control Unit (TCU)if any bits in MTER
          are asserted. This bit is combinatorially derived from those
          registers – clearing that bit in that register will negate ERR.
        </p>
        <p>Because every bit in the Error Register (MTER) is reset by any of
          the following methods, the ERR bit is also negated by:
          <ol>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or </li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or </li>
            <li>Issuing a <em>Drive Clear</em> (MTCS2[FUN] = 4) command.</li>
          </ol>
        </p>
        <p>When ERR is asserted , the only command that is accepted is
          the <em>Drive Clear</em> (MTCS2[FUN] = 4) command.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>13</td>
      <td>PIP</td>
      <td>R</td>
      <td align="left">
        <p>Positioning in progress</p>
        <p>PIP is asserted by the Tape Control Unit (TCU) during a Space
          Operation and is asserted by the selected Tape Transport during
          a Rewind Operation.
        </p>
        <p>PIP is negated when the positioning command completes.</p>
      </td>
    </tr>
    <tr align="center">
      <td>12</td>
      <td>MOL</td>
      <td>R</td>
      <td align="left">
        <p>Media On-line</p>
        <p>MOL is asserted by the selected Tape Transport.</p>
        <p>MOL is asserted when the selected slave is loaded and is on-line;
          otherwise negated.
        </p>
        <p>MOL is <b>NOT</b> affected by:
          <ol>
            <li>Asserting <em>IO Bridge Clear<em> (UBACSR[INI] = '1'),</li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or</li>
            <li>Issuing a <em>Drive Clear</em> (MTCS2[FUN] = 4) command.</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>11</td>
      <td>WRL</td>
      <td>R</td>
      <td align="left">
        <p>Write Lock</p>
        <p>WRL is asserted by the selected Tape Transport.</p>
        <p>On a 'real' tape drive, this would be asserted when a reel of
          tape without a write enable ring is loaded on the selected slave.
          In the KS10 FPGA, this is controlled by the MT Console Control
          Register which allows the operator to write protect the tape
          drive.
        </p>
        <p>WRL is <b>NOT</b> affected by
          <ol>
            <li>Asserting <em>IO Bridge Clear<em> (UBACSR[INI] = '1'),</li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or</li>
            <li>Issuing a <em>Drive Clear</em> (MTCS2[FUN] = 4) command.</li>
          </ol>
        </p>
    </tr>
    <tr align="center">
      <td>10</td>
      <td>EOT</td>
      <td>R</td>
      <td align="left">
        <p>End of Tape</p>
        <p>EOT is asserted by the selected Tape Transport.</p>
        <p>EOT is asserted when the EOT marker is recognized during forward
          tape motion.
        </p>
        <p>EOT is negated when when any of the following occur:
          <ol>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'),</li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or</li>
            <li>Issuing a <em>Drive Clear</em> (MTCS2[FUN] = 4) command, or</li>
            <li>When a <em>Rewind</em> (MTCS2[FUN] = 3) command completes,
              or
            </li>
            <li>The EOT marker is passed over during reverse tape motion.</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>9</td>
      <td>-</td>
      <td>R</td>
      <td align="left">
        <p>Reserved</p>
        <p>Writes ignored.</p>
        <p>Always read as zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>8</td>
      <td>DPR</td>
      <td>R</td>
      <td align="left">
        <p>Drive Present</p>
        <p>DPR is asserted by the Tape Control Unit (TCU).</p>
        <p>On a 'real' tape drive, this would be controlled by physically
          attaching the tape drive to the Massbus.
        </p>
        <p>In the KS10 FPGA, this is controlled by the MT Console Control
          Register which allows the operator to remove the tape drive.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>7</td>
      <td>DRY</td>
      <td>R</td>
      <td align="left">
        <p>Drive Ready</p>
        <p>DRY is asserted by the selected Tape Control Unit (TCU).</p>
        <p>DRY is asserted at the completion of every command.</p>
        <p>DRY is negated at the start of every valid command.</p>
        <p>DRY is GO (MTCS1[GO]) negated.
      </td>
    </tr>
    <tr align="center">
      <td>6</td>
      <td>SSC</td>
      <td>R</td>
      <td align="left">
        <p>Slave Status Change</p>
        <p>SSC is asserted when any Tape Transport, selected or not,
          requires attention due to one of the following conditions:
          <ol>
            <li>the completion of a <em>Rewind</em> command, or</li>
            <li>a power failure (not implemented), or</li>
            <li>the transport transitions to on-line, or</li>
            <li>the transport transitions to off-line.</li>
          </ol>
        </p>
        <p>Since SSC is a composite status of all slave devices,
          SSC is negated by:
          <ol>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or </li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or </li>
            <li>Issuing a <em>Drive Clear</em> (MTCS2[FUN] = 4)
              commands to every slave device.
            </li>
          </ol>
        </p>
        <p>Note: Issuing <em>Drive Clear</em> (MTCS2[FUN] = 4) command to
          the currently selected slave device will only negate SSC if
          the currently selected slave is the only slave that requires
          attention.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>5</td>
      <td>PES</td>
      <td>R</td>
      <td align="left">
        <p>Phase Encoded Status<p>
        <p>PES is asserted by the selected Tape Transport.</p>
        <p>PES emulates the PE/NRZI formatting state off the tape. Unlike a
          real tape, this state is only semi-persistent because it is not
          written on the tape. PES, however, is not affect  by the
          <em>Drive Clear</em> (MTCS2[FUN] = 4) command or the the
          Massbus Init signal which is good enough to pass the diagnostics.
        </p>
        <p>PES is negated when the tape transport is taken off-line (or
          unloaded), or the tape transport is written in NRZI mode
          (MTTC[DEN] != 4) at BOT.
        </p>
        <p>PES is asserted when the tape transport is written in PE mode
          (MTTC[DEN] == 4) at BOT.
        </p>
        <p>PES is <b>NOT</b> affected by
          <ol>
            <li>Asserting <em>IO Bridge Clear<em> (UBACSR[INI] = '1'),</li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or</li>
            <li>Issuing a <em>Drive Clear</em> (MTCS2[FUN] = 4) command.</li>
          </ol>
        </p>
        <p>Note: Writing to the tape file would create incompatabilities with
          SIMH which is undesirable.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>4</td>
      <td>SDWN</td>
      <td>R</td>
      <td align="left">
        <p>Settle Down</p>
        <p>SDWN is asserted for 14 milliseconds by the selected Tape
          Transport whenever a motion command (forward, reverse, or rewind)
          is negated.
        </p>
        <p>SDWN is used by the tape transport to delay commands that cause
          tape motion irection changes until after the tape stops. This
          delay is elided if the tape motion direction of the current
          command is in the same direction as the previous command.
        </p>
        <p>SDWN is <b>NOT</b> affected by:
          <ol>
            <li>Asserting <em>IO Bridge Clear<em> (UBACSR[INI] = '1'),</li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or</li>
            <li>Issuing a <em>Drive Clear</em> (MTCS2[FUN] = 4) command.</li>
          </ol>
        </p>
        <p>Note: The 14 millisecond period is defined (for the TU77) in the
          <a href="http://bitsavers.trailing-edge.com/pdf/dec/magtape/tu77/EK-2TU77-TM-002_TechJan84.pdf">
            TU77 Magnetic Tape Transport Technical Manual Volume 2
            (EK-2TUJ77-TM-002)</a> on the bottom of Page 5-11.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>3</td>
      <td>IDB</td>
      <td>R</td>
      <td align="left">
        <p>Identification Burst</p>
        <p>IDB is asserted by the selected Tape Transport.</p>
        <p>On a tape that is formatted for PE (see the PES bit), IDB
          is asserted during any Read Forward,
          Write Forward or Space Forward operation that begins at BOT.</p>
        <p>IDB is negated by:
          <ol>
            <li>Any another command is issued (not at BOT), or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or </li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or </li>
            <li>Issuing a <em>Drive Clear</em> (MTCS2[FUN] = 4)
              commands to every slave device.
            </li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>2</td>
      <td>TM</td>
      <td>R</td>
      <td align="left">
        <p>Tape Mark</p>
        <p>TM is asserted by the Tape Control Unit (TCU).</p>
        <p>TM is asserted when a tape mark is detected and remains set
          until the next tape motion operation is initiated.
        </p>
        <p>TM is negated by:
          <ol>
            <li>Asserting <em>IO Bridge Clear<em> (UBACSR[INI] = '1'), or </li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or </li>
            <li>Issuing a <em>Drive Clear</em> (MTCS2[FUN] = 4) command to
              every slave device.
            </li>
          </ol>
        </p>
        <p>Note: The SIMH tape format has a different mechanism for
          encoding Tape Marks.</p>
      </td>
    </tr>
    <tr align="center">
      <td>1</td>
      <td>BOT</td>
      <td>R</td>
      <td align="left">
        <p>Beginning of Tape</p>
        <p>BOT is asserted by the selected Tape Transport when passing BOT
          (Beginning of Tape) in the reverse direction.
        </p>
        <p>BOT is negated by the selected Tape Transport when passing BOT
          (Beginning of Tape) in the forward direction.
        </p>
        <p>MOL is <b>NOT</b> affected by:
          <ol>
            <li>Asserting <em>IO Bridge Clear<em> (UBACSR[INI] = '1'),</li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or</li>
            <li>Issuing a <em>Drive Clear</em> (MTCS2[FUN] = 4) command.</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>0</td>
      <td>SLA</td>
      <td>R</td>
      <td align="left">
        <p>Slave Attention</p>
        <p>SLA is asserted when the selected Tape Transport transitions
          from off-line to on-line.
        </p>
        <p>If interrupts are enabled, this raises an interrupt; since
          SLA asserts ATA, and ATA raises an interrupt.
        </p>
        <p>SLA is cleared by:
          <ol>
            <li>Asserting <em>IO Bridge Clear</em> (UBASR[INI] = '1'), or</li>
            <li>Issuing a <em>Drive Clear</em> (MTCS2[FUN] = 4).</li>
          </ol>
        </p>
      </td>
    </tr>
  </tbody>
</table>

<h3>13.2.4 MT: Error Register (MTER)</h3>

<p>This register contains the error status of the addressed drive.</p>

<p>This register is located on the M8909 Board and is on the schematic
Sheet MBI 10 and Sheet MBI 11.
</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/mt/er.png">
  <figcaption><b>Figure 99 - MT: Error Register (MTER)</b></figcaption>
</figure>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 70 - MT: Error Register (MTER) – IO Address 772454</b></th></tr>
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="450">
    <tr>
      <th>Bits(s)</th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>15</td>
      <td>COR/CRC</td>
      <td>R</td>
      <td align="left">
        <p>Correctable Data/CRC Error</p>
        <p>COR/CRC is set when:
          <ol>
            <li>a tape character is used to correct the data on-the-fly in
              PE mode.
            </li>
            <li>when the CRC character generated from read back data does
              not agree with the CRC read from tape in NRZI mode.
            </li>
          </ol>
        </p>
        <p>COR/CRC is negated under the following conditions:
          <ol>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or </li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or </li>
            <li>Issuing a <em>Drive Clear</em> (MTCS2[FUN] = 4).</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>14</td>
      <td>UNS</td>
      <td>R</td>
      <td align="left">
        <p>Unsafe</p>
        <p>UNS is asserted when:
          <ol>
            <li>MOL bit negated (MTDS[MOL] = '0'), and</li>
            <li>Any command code other than Drive Clear (MTCS2[FUN] = 4)
              is issued, and</li>
            <li>the GO bit is asserted (MTCS1[GO] = '1').</li>
          </ol>
        </p>
        <p>UNS is negated under the following conditions:
        <ol>
          <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or </li>
          <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or </li>
          <li>Issuing a <em>Drive Clear</em> (MTCS2[FUN] = 4).</li>
        </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>13</td>
      <td>OPI</td>
      <td>R</td>
      <td align="left">
        <p>Operation Incomplete</p>
        <p>OPI is asserted when:
          <ol>
            <li>read or space operation indicates that a tape record has
              not been detected within 4.3 sec from command initiation, or
            </li>
            <li>A write operation indicates that a read-after-write tape
              record has not been detected within 0.43 sec from command
              initiation.
            </li>
            <li>Can also indicate that NSG &gt; 0.8 inches.</li>
          </ol>
        </p>
        <p>OPI is negated under the following conditions:
          <ol>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or </li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or </li>
            <li>Issuing a <em>Drive Clear</em> (MTCS2[FUN] = 4).</li>
          </ol>
          </p>
      </td>
    </tr>
    <tr align="center">
      <td>12</td>
      <td>DTE</td>
      <td>R</td>
      <td align="left">
        <p>Drive Timing Error</p>
        <p>DTE is not implemented.</p>
        <p>Writes ignored.</p>
        <p>Always read as zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>11</td>
      <td>NEF</td>
      <td>R</td>
      <td align="left">
        <p>Non-Executable Function</p>
        <p>NEF is asserted when:
          <ol>
            <li>A write operation is issued on a write-protect transport
              (MTDS[WRL] = '1'), or
            </li>
            <li>A space reverse, read reverse, or write check reverse is
              issued when the tape is at BOT, or
            </li>
            <li>A space or write operation is issued when Frame Count Status
              is zero (MTTC[FCS] = '0'), or
            </li>
            <li>A read or write operation is attempted with an NRZI format
              (MTTC[DEN] &lt; 4) and the initial value in the Frame Count
              Register (MTFC) is less than 13 (two's complement).
            </li>
            <li>A write operation in NRZI format is issued on a PE
              formatted tape (MTDS[PE] = '1') when not at the beginning of tape
              (MTDS[BOT]).
            </li>
            <li>A write operation in PE format is issued on a NRZI formatted
              tape (MTDS[PE] = '0') when not at the beginning of tape
              (MTDS[BOT]).
            </li>
          </ol>
        </p>
        <p>NEF is negated under the following conditions:
          <ol>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or </li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or </li>
            <li>Issuing a <em>Drive Clear</em> (MTCS2[FUN] = 4).</li>
          </ol>
        </p>
        <p>Aqny conditions that create a Non-Executable Function Error causes
          cause the function to not execute.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>10</td>
      <td>CS/ITM</td>
      <td>R</td>
      <td align="left">
        <p>Correctable skew / Illegal Tape Mark</p>
        <p>CS/ITM is asserted when:
          <ol>
            <li>excessive but correctable skew is detected in data read back
              from tape in PE mode, or
            </li>
            <li>a bit pattern is detected on tape which has the general
              characteristics of an NRZI filemark.<br>
              (specifically, two single characters separated by seven
              blank character spaces) but which does not contain the
              exact data expected in an NRZI filemark).
            </li>
          </ol>
        </p>
        <p>CS/ITM is negated under the following conditions:
          <ol>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or </li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or </li>
            <li>Issuing a <em>Drive Clear</em> (MTCS2[FUN] = 4).</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>9</td>
      <td>FCE</td>
      <td>R</td>
      <td align="left">
        <p>Frame Count Error</p>
        <p>FCE is asserted when a space operation has terminated and the
          frame counter is not cleared.
        </p>
        <p>FCE is negated under the following conditions:
          <ol>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or </li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or </li>
            <li>Issuing a <em>Drive Clear</em> (MTCS2[FUN] = 4).</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>8</td>
      <td>NSG</td>
      <td>R</td>
      <td align="left">
        <p>Non-Standard Gap</p>
        <p>NSG is asserted after a data transfer operation and when any
          tape characters are read while the read head is scanning the
          first half of the inter-record gap.
        </p>
        <p>NSG is negated under the following conditions:
        <ol>
          <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or </li>
          <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or </li>
          <li>Issuing a <em>Drive Clear</em> (MTCS2[FUN] = 4).</li>
        </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>7</td>
      <td>PEF/LRC</td>
      <td>R</td>
      <td align="left">
        <p>PE Format Error/LRC</p>
        <p>This bit is asserted under the following conditions:
          <ol>
            <li>When an invalid preamble or postamble is detected in PE mode,
              or
            </li>
            <li>When the LRC character generated from readback data does not
              match the LRC character read from tape in NRZI mode.
            </li>
          </ol>
        </p>
        <p>PEF/LRC is negated under the following conditions:
          <ol>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or </li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or </li>
            <li>Issuing a <em>Drive Clear</em> (MTCS2[FUN] = 4).</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>6</td>
      <td>INC/VPE</td>
      <td>R</td>
      <td align="left">
        <p>In-correctable Data / Vertical Parity Error</p>
        <p>INC/VPE is asserted during an PE read operation when an
          uncorrectable error has occurred. (Not implemented)
        </p>
        <p>INC/VPE is asserted during an NRZI read operation when:
          <ol>
            <li>a vertical parity error occurs, or </li>
            <li>a frame containing all zeros and with even parity is written
              to the tape, or
            </li>
            <li>the data has occurs after the skew delay is over
              (not implemented).
            </li>
          </ol>
        <p>Note: A frame containing all zeros and with even parity has no
          flux changes on any channel and is indistinguishable from a gap on
          the tape. The tape transport 'fixes' this condition by flipping
          a data bit and applying even parity (i.e., two bits are set).
        </p>
        <p>INC/VPE is negated under the following conditions:
          <ol>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or </li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or </li>
            <li>Issuing a <em>Drive Clear</em> (MTCS2[FUN] = 4).</li>
          </ol>
        </p>
        <p>The SIMH tape format does not include parity and writing parity to
          the tape file would create incompatabilities with the SIMH which
          is undesirable.
        </p>
        <p>This feature is tested by DSTUA TST163.</p>
      </td>
    </tr>
    <tr align="center">
      <td>5</td>
      <td>DPAR</td>
      <td>R</td>
      <td align="left">
        <p>Data Bus Parity Error</p>
        <p>DPAR is not implemented because it is not testable. DPAR is not
          tested by the DSTUA diagnostics when attached to an RH11.
          See note in DSTUA TST67.
        </p>
        <p>Writes ignored.</p>
        <p>Always read as 0.</p>
      </td>
    </tr>
    <tr align="center">
      <td>4</td>
      <td>FMTE</td>
      <td>R</td>
      <td align="left">
        <p>Format Error</p>
        <p>FMTE is asserted when a data transfer function is issued with an
          unsupported format code (MTTC[FMT]). Any conditions that create a
          Format Error causes cause the transfer function to not execute.
        </p>
        <p>For a TM03, the only supported formats are (octal):
          <ol>
            <li>000 : PDP-10 Core Dump. Requires M8915 or M8915-YA
              <em>Bit Fiddler</em> board.
            </li>
            <li>003 : PDP-10 Normal. Requires M8915 or M8915-YA
              <em>Bit Fiddler</em> board.
            </li>
            <li>014 : PDP-11 Normal. Requires M8906 <em>Bit Fiddler</em>
              board.
            </li>
            <li>016 : PDP-15 Normal. Requires M8906 <em>Bit Fiddler</em>
              board.
            </li>
          </ol>
        </p>
        <p>All other formats except those described above are unsupported
          and generate a Format Error.
        </p>
        <p>FMTE is negated under the following conditions:
          <ol>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or </li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or </li>
            <li>Issuing a <em>Drive Clear</em> (MTCS2[FUN] = 4).</li>
          </ol>
        </p>
        <p>This is tested by DSTUA TST72.</p>
      </td>
    </tr>
    <tr align="center">
      <td>3</td>
      <td>CPAR</td>
      <td>R</td>
      <td align="left">
        <p>Control Bus Parity Error</p>
        <p>CPAR is asserted when Massbus device detects a parity error on the
          control bus.
        </p>
        <p>The KS10 FPGA does not implement parity on Massbus; but the
          Massbus devices do have a means to perform parity tests. In the
          KS10 FPGA, instead of this testing parity, this test mode simply
          forces parity errors.
        </p>
        <p>CPAR is asserted by asserting Parity Test on the RH11
          (MTCS2[PAT]) and writing to one of the following registers:
        </p>
        <ol>
          <li>Control/Status Register #1 (MTCS1)</li>
          <li>Frame Count Register (MTFC)</li>
          <li>Maintenance Register (MTMR)</li>
          <li>Tape Control Register (MTTC)</li>
        </ol>
        <p>CPAR is negated under the following conditions:
          <ol>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or </li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or </li>
            <li>Issuing a <em>Drive Clear</em> (MTCS2[FUN] = 4).</li>
          </ol>
        </p>
        <p>This is tested by DSTUA TST6.</p>
      </td>
    </tr>
    <tr align="center">
      <td>2</td>
      <td>RMR</td>
      <td>R</td>
      <td align="left">
        <p>Register Modification Refused</p>
        <p>RMR is asserted when the controller attempts to write into any
          implemented tape transport register except the Maintenance
          Register (MTMR) or the Attention Summary Register (MTAS) when the
          GO bit is asserted.</p>
        <p> RMR is negated under the following conditions:
          <ol>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or </li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or </li>
            <li>Issuing a <em>Drive Clear</em> (MTCS2[FUN] = 4).</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>1</td>
      <td>ILR</td>
      <td>R</td>
      <td align="left">
        <p>Illegal Register</p>
        <p>ILR is asserted when an attempt to read or write any register
          with an address higher than the MTTC register.
        </p>
        <p>ILR is negated under the following conditions:
          <ol>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or </li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or </li>
            <li>Issuing a <em>Drive Clear</em> (MTCS2[FUN] = 4).</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>0</td>
      <td>ILF</td>
      <td>R</td>
      <td align="left">
        <p>Illegal Function</p>
        <p>ILF is asserted when and illegal function (MTCS2[FUN]) is
          selected and GO is asserted (MTCS1[GO]).
        </p>
        <p>The illegal functions are (octal, without "GO" bit):
          02, 05, 06, 07, 011, 016, 017, 020, 021, 022, 023,
          025, 026, 031, 032, 033, 035, and 036.
        </p>
        <p>ILF is negated under the following conditions:
          <ol>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or </li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or </li>
            <li>Issuing a <em>Drive Clear</em> (MTCS2[FUN] = 4).</li>
          </ol>
        </p>
      </td>
    </tr>
  </tbody>
</table>

<h3>13.2.5 MT: Attention Summary Register (MTAS)</h3>

<p>The Attention Summary Pseudo Register allows the program to examine
  or modify the status of all tape drives in a single operation.
</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/mt/as.png">
  <figcaption><b>Figure 100 - MT: Attention Summary Register (MTAS)</b></figcaption>
</figure>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 71 - MT: Attention Summary (MTAS) – IO Address 772456</b></th></tr>
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="450">
    <tr>
      <th>Bits(s)</th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>15-8</td>
      <td>-</td>
      <td>R</td>
      <td align="left">
        <p>Writes ignored.</p>
        <p>Always read as zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>7</td>
      <td>ATA7</td>
      <td>R/W</td>
      <td align="left">
        <p>Attention Active on Tape 7</p>
        <p>ATA7 reflects value of Tape 7's MTDS[ATA].</p>
        <p>ATA7 is negated by writing 1 to Tape 7's MTDS[ATA].</p>
      </td>
    </tr>
    <tr align="center">
      <td>6</td>
      <td>ATA6</td>
      <td>R/W</td>
      <td align="left">
        <p>Attention Active on Tape 6</p>
        <p>ATA6 reflects value of Tape 6's MTDS[ATA].</p>
        <p>ATA6 is negated by writing 1 to Tape 6's MTDS[ATA].</p>
      </td>
    </tr>
    <tr align="center">
      <td>5</td>
      <td>ATA5</td>
      <td>R/W</td>
      <td align="left">
        <p>Attention Active on Tape 5</p>
        <p>ATA5 reflects value of Tape 5's MTDS[ATA].</p>
        <p>ATA5 is negated by writing 1 to Tape 5's MTDS[ATA].</p>
      </td>
    </tr>
    <tr align="center">
      <td>4</td>
      <td>ATA4</td>
      <td>R/W</td>
      <td align="left">
        <p>Attention Active on Tape 4</p>
        <p>ATA4 reflects value of Tape 4's MTDS[ATA].</p>
        <p>ATA4 is negated by writing 1 to Tape 4's MTDS[ATA].</p>
      </td>
    </tr>
    <tr align="center">
      <td>3</td>
      <td>ATA3</td>
      <td>R/W</td>
      <td align="left">
        <p>Attention Active on Tape 3</p>
        <p>ATA3 reflects value of Tape 3's MTDS[ATA].</p>
        <p>ATA3 is negated by writing 1 to Tape 3's MTDS[ATA].</p>
      </td>
    </tr>
    <tr align="center">
      <td>2</td>
      <td>ATA2</td>
      <td>R/W</td>
      <td align="left">
        <p>Attention Active on Tape 2</p>
        <p>ATA2 reflects value of Tape 2's MTDS[ATA].</p>
        <p>ATA2 is negated by writing 1 to Tape 2's MTDS[ATA].</p>
      </td>
    </tr>
    <tr align="center">
      <td>1</td>
      <td>ATA1</td>
      <td>R/W</td>
      <td align="left">
        <p>Attention Active on Tape 1</p>
        <p>ATA1 reflects value of Tape 1's MTDS[ATA].</p>
        <p>ATA1 is negated by writing 1 to Tape 1's MTDS[ATA].</p>
      </td>
    </tr>
    <tr align="center">
      <td>0</td>
      <td>ATA0</td>
      <td>R/W</td>
      <td align="left">
        <p>Attention Active on Tape 0</p>
        <p>ATA0 reflects value of Tape 0's MTDS[ATA].</p>
        <p>ATA0 is negated by writing 1 to Tape 0's MTDS[ATA].</p>
      </td>
    </tr>
  </tbody>
</table>

<h3>13.2.6 MT: Character Check Register (MTCC)</h3>

<p>The check character register is a nine-bit, read-only register that
  permits the programmer to check the validity of a data transfer.
</p>

<p>In NRZI mode, this register contains the CRCC for the operation.</p>

<p>In PE mode, at the end of a PE read operation, this register contains
  a "dead track" indication.
</p>

<p>This register is located on the M8905 Board and is on the schematic
  Sheet MR4.
</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/mt/cc.png">
  <figcaption><b>Figure 101 - MT: Character Check (MTCC)</b></figcaption>
</figure>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 72 - MT: Character Check (MTCC) – IO Address 772460</b></th></tr>
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="450">
    <tr>
      <th>Bits(s)</th>
      <th>Mnemonic</th>
      <td><b>R</b></td>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>15-9</td>
      <td>-</td>
      <td>R</td>
      <td align="left">
        <p>Reserved.</p>
        <p>Writes ignored.</p>
        <p>Always read as zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>8</td>
      <td>CRC<br>DTP</td>
      <td>R</td>
      <td align="left">
        <p>CRC Parity / Dead Track Parity</p>
        <p>Not implemented.</p>
        <p>Always read as zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>7-0</td>
      <td>CRC<br>DTD</td>
      <td>R</td>
      <td align="left">
        <p>CRC Data / Dead Track Data</p>
        <p>Not implemented.</p>
        <p>Always read as zero.</p>
      </td>
    </tr>
  </tbody>
</table>

<h3>13.2.7 MT: Maintenance Register (MTMR)</h3>

<p>The maintenance register is implemented as much as is required to pass
  diagnostic tests.
</p>

<p>This register is located on the M8905 Board and is on the schematic
  Sheet MR5.
</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/mt/mr.png">
  <figcaption><b>Figure 102 - MT: Maintenance Register (MTMR)</b></figcaption>
</figure>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 73 - MT: Maintenance Register (MTMR) – IO Address 772464</b></th></tr>
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="350">
    <tr>
      <th>Bits(s)</th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <th colspan="2">Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>15-7</td>
      <td>MDF[8:0]</td>
      <td>R/W</td>
      <td colspan="2" align="left">
        <p>Maintenance Data Field
        <p>Contains the Longitudinal Redundancy Check Character (LRCC) of
          the last record after NRZI transfers.
        <p>
        <p>Buffers the data generated during wraparound operations.<p>
        <p>MDF is negated under the following conditions:
          <ol>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or </li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or </li>
            <li>Issuing a <em>Drive Clear</em> (MTCS2[FUN] = 4).</li>
          </ol>
        </p>
        <p>Note: The LRCC parity is reported in the low order bit of this
          register (MDF[0]).
        <p>
      </td>
    </tr>
    <tr align="center">
      <td>6</td>
      <td>SWC2</td>
      <td>R</td>
      <td colspan="2" align="left">
        <p>Selected Slave Clock</p>
        <p>Writes ignored</p>
        <p>The SWC2 clock is generated by the tape transport and depends on
          the tape speed. The clock rate of the SWC2 bit is:
          <ul>
            <li>9000 Hz for 45 inch per second transports (TE16)
              at 200 bytes per inch
            </li>
            <li>7500 Hz for 75 inch per second transports (TU45)
              at 200 bytes per inch (clock divided by 2).
            </li>
            <li>6250 Hz for 125 inch per second transports (TU77)
              at 200 bytes per inch (clock divided by 4).
            </li>
          </ul>
        </p>
        <p>The clock dividers listed above are illustrated in the
          <a href="http://bitsavers.org/pdf/dec/magtape/tm03/TM03_TechnicalManual_Jul79.pdf">TM03 Technical Manual</a>,
          in Figure 4-30.
        </p>
        <p>This is tested by DSTUA TST104. The clock frequencies listed
          above are consistent with the values in the
          <code>TIMSWC</code> table.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>5</td>
      <td>MC</td>
      <td>R/W</td>
      <td colspan="2" align="left">
        <p>Maintenance Clock</p>
        <p>If the GO bit is asserted and the Maintenance Opcode is one of the
          following:
          <ol>
            <li>WRP1 (MTMR[MOP] = 04), or</li>
            <li>WRP2 (MTMR[MOP] = 05), or</li>
            <li>WRP3 (MTMR[MOP] = 06); then
          </ol>
        </p>
        <p>Then the MC bit toggles each time a write to the Maintenance Register
          (MTMR) is performed.
        </p>
        <p>Else, if the GO bit is asserted and the Maintenance Opcode
          is WRP0 (MTMR[MOP] = 03), the MC bit changes state after each
          read strobe occurs.
        </p>
        <p>MC is negated under the following conditions:
          <ol>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or </li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or </li>
            <li>Issuing a <em>Drive Clear</em> (MTCS2[FUN] = 4).</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td rowspan="15">4-1</td>
      <td rowspan="15">MOP[3:0]</td>
      <td rowspan="15">R/W</td>
      <td colspan="2" align="left">
        <p>Maintenance Opcode</p>
        <p>When the Tape Control Unit is in Maintenance Mode
          (MTMR[MM] = '1'), this register controls the type of
          maintenance action to be performed.
        </p>
        <p>MOP is negated under the following conditions:
          <ol>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or </li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or </li>
            <li>Issuing a <em>Drive Clear</em> (MTCS2[FUN] = 4).</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
    <tr align="center">
      <td><b>Opcode<br>(Octal)</b></td>
      <td><b>Remarks</b></td>
    </tr>
    <tr align="center">
      <td>00</td>
      <td align="left">
        <p>No OP</p>
        <p>Executing this opcode has no effect on the system.</p>
      </td>
    </tr>
    <tr align="center">
      <td>01</td>
      <td align="left">
        <p>IRD</p>
        <p>Interchange Read</p>
      </td>
    </tr>
    <tr align="center">
      <td>02</td>
      <td align="left">
        <p>MREP</p>
        <p>Even Parity</p>
        <p>When this bit is set and data is sent from the Tape Controller
          to the RH11, the RH11 will indicate Massbus Data Bus Parity
          Errors (MTCS2[DPE] = '1') on all data bus (NPR) transfers and/or
          will indicate Massbus Control Bus Parity Errors (MTCS1[CPE] = '1')
          on all control bus transfers (register reads).
        </p>
        <p> Note: The KS10 FPGA does not implement parity. Merely setting
          this bit causes CPE and DPE failures under the conditions described
          above. This is sufficient to pass the DSTUA parity tests.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>03</td>
      <td align="left">
        <p>WRP0</p>
        <p>Data Wraparound, Global.</p>
      </td>
    </tr>
    <tr align="center">
      <td>04</td>
      <td align="left">
        <p>WRP1</p>
        <p>Data Wraparound, Partial.</p>
      </td>
    </tr>
    <tr align="center">
      <td>05</td>
      <td align="left">
        <p>WRP2</p>
        <p>Data Wraparound, Formatter Write</p>
      </td>
    </tr>
    <tr align="center">
      <td>06</td>
      <td align="left">
        <p>WRP3</p>
        <p>Data Wraparound, Formatter Read</p>
      </td>
    </tr>
    <tr align="center">
      <td>07</td>
      <td align="left">
        <p>CROCC</p>
        <p>Cripple Reception of OCC</p>
      </td>
    </tr>
    <tr align="center">
      <td>010</td>
      <td align="left">
        <p>ILCC1</p>
        <p>In NRZI mode, suppress CRC check.</p>
        <p>In PE mode, suppress detection of data in logical track 1.</p>
      </td>
    </tr>
    <tr align="center">
      <td>011</td>
      <td align="left">
        <p>ITM12</p>
        <p>In NRZI mode, set Bit-5 of tape data.</p>
        <p>In PE mode, suppress detection of data in logical track 1 and 2.</p>
      </td>
    </tr>
    <tr align="center">
      <td>012</td>
      <td align="left">
        <p>MMEOR</p>
        <p>Maintenance Mode End of Record.</p>
      </td>
    </tr>
    <tr align="center">
      <td>013</td>
      <td align="left">
        <p>INCPRE</p>
        <p>Invert Bit-1 of preamble and postamble in PE mode.</p>
      </td>
    </tr>
    <tr align="center">
      <td>0</td>
      <td>MM</td>
      <td>R/W</td>
      <td colspan="2" align="left">
        <p>Maintenance Mode</p>
        <p>When MM is asserted, the Tape Control Unit enters a maintenance
          mode.
        </p>
        <p>MM is negated under the following conditions:
          <ol>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or </li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or </li>
            <li>Issuing a <em>Drive Clear</em> (MTCS2[FUN] = 4).</li>
          </ol>
        </p>
      </td>
    </tr>
  </tbody>
</table>

<h3>13.2.8 MT: Drive Type Register (MTDT)</h3>

<p>This register indicates the type of tape drive that is connected to
  the controller.
</p>

<p>This register is located on the M8933 Board and is on the schematic
  Sheet TCCM7.
</p>

<p>The information in the table below was extracted from the DSTUA
  diagnostic.
</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/mt/dt.png">
  <figcaption><b>Figure 103 - MT: Drive Type Register (MTDT)</b></figcaption>
</figure>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 74 - MT: Drive Type Register (MTDT) – IO Address 776726</b></th></tr>
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="350">
    <tr>
      <th>Bits(s)</th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <th>Drive</th>
      <th>Register Contents</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>15</td>
      <td>NSA</td>
      <td>R</td>
      <td>All</td>
      <td align="left">
        <p>Not Sector Addressed</p>
        <p>Writes Ignored.</p>
        <p>Always read as 1.</p>
      </td>
    </tr>
    <tr align="center">
      <td>14</td>
      <td>TAP</td>
      <td>R</td>
      <td>All</td>
      <td align="left">
        <p>Tape Transport</p>
        <p>Writes Ignored.</p>
        <p>Always read as 1.</p>
      </td>
    </tr>
    <tr align="center">
      <td>13</td>
      <td>MOH</td>
      <td>R</td>
      <td>All</td>
      <td align="left">
        <p>Moving Head</p>
        <p>Writes Ignored.</p>
        <p>Always read as 0.</p>
      </td>
    </tr>
    <tr align="center">
      <td>12</td>
      <td>7CH</td>
      <td>R</td>
      <td>All</td>
      <td align="left">
        <p>7 Channel</p>
        <p>Generally tape controller like the TM02/TM03 supported both
          7-track and 9-track tape transports - the only significant
          difference between the two is the type of head. The tape
          transports indicates to the controller the type of drive by
          asserting (or negating) the "7CH" wire which is indicated by
          this status bit.
        </p>
        <p>This design only supports 9-track devices simply because the
          PDP-10 SIMH tape file format stores data in 8-bit bytes.
          Vertical Odd Parity (the 9th bit) is not supported by SIMH
          because the tape file is assumed to be loss-less.
        </p>
        <p>Writes Ignored.</p>
        <p>7CH is read as 0.</p>
        <p>I don't know if mixing 7-track and 9-track devices on a single
          controller was supported or not. Probably not. You can mix TU16s
          and TE16s on the same salve bus; but, you cannot mix TU16s and
          TU45s on the same slave bus.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>11</td>
      <td>DRQ</td>
      <td>R</td>
      <td>All</td>
      <td align="left">
        <p>Drive Request Required.</p>
        <p>Writes Ignored.</p>
        <p>Always negated to indicate a single port device.</p>
      </td>
    </tr>
    <tr align="center">
      <td>10</td>
      <td>SPR</td>
      <td>R</td>
      <td>All</td>
      <td align="left">
        <p>Slave Present</p>
        <p>Writes Ignored.</p>
        <p>SPR is asserted after the transport is powered-up and the
          selection code has been written to the Tape Control Register
          (MTTC[SS]) register; otherwise negated.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>9-6</td>
      <td>-</td>
      <td>R</td>
      <td>All</td>
      <td align="left">
        <p>Reserved</p>
        <p>Writes Ignored.</p>
        <p>Always read as 0.</p>
      </td>
    </tr>
    <tr align="center">
      <td>5</td>
      <td>FMT</td>
      <td>R</td>
      <td>All</td>
      <td align="left">
        <p>Formatter Type</p>
        <p>Writes Ignored.</p>
        <p>This bit is asserted for a TM03 and negated for a TM02.</p>
      </td>
    </tr>
    <tr align="center">
      <td>4</td>
      <td>-</td>
      <td>R</td>
      <td>All</td>
      <td align="left">
        <p>Reserved</p>
        <p>Writes Ignored.</p>
        <p>Always read as 0.</p>
      </td>
    </tr>
    <tr align="center">
      <td rowspan="10">3-0</td>
      <td rowspan="10">DT</td>
      <td rowspan="10">R</td>
      <td colspan="2" align="center"><b>Drive Type</b></td>
    </tr>
    <tr align="center">
      <td><b>DT<br>(octal)</b></td>
      <td><b>Tape Unit Type</b></td>
    </tr>
    <tr align="center">
      <td>010</td>
      <td align="left">Unselected slave</td>
    </tr>
    <tr align="center">
      <td>011</td>
      <td align="left">TU16</td>
    </tr>
    <tr align="center">
      <td>012</td>
      <td align="left">TU45</td>
    </tr>
    <tr align="center">
      <td>013</td>
      <td align="left">TU16/TE16</td>
    </tr>
    <tr align="center">
      <td>014</td>
      <td align="left">TU77</td>
    </tr>
    <tr align="center">
      <td>015</td>
      <td align="left">Unknown</td>
    </tr>
    <tr align="center">
      <td>016</td>
      <td align="left">Unknown</td>
    </tr>
    <tr align="center">
      <td>017</td>
      <td align="left">Unknown</td>
    </tr>
  </tbody>
</table>

<h3>13.2.9 MT: Serial Number Register (MTSN)</h3>

<p>The MTSN register reports the Serial Number of the tape drive.
  The Serial Number is hardwired to the tape drive number.
  The values implemented in the FPGA are the same values that SIMH uses.
</p>

<p>This register is located on the M8908 Board (single sheet).</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/mt/sn.png">
  <figcaption><b>Figure 104 - MT: Serial Number Register (MTSN)</b></figcaption>
</figure>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 75 - MT: Serial Number Register (MTSN) – IO Address 772470</b></th></tr>
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="350">
    <tr>
      <th>Bits(s)</th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <th>Drive</th>
      <th>Register Contents</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td rowspan="8">15-0</td>
      <td rowspan="8">SN</td>
      <td rowspan="8">R</td>
      <td>0</td>
      <td align="left">000031</td>
    </tr>
    <tr align="center">
      <td>1</td>
      <td align="left">000032</td>
    </tr>
    <tr align="center">
      <td>2</td>
      <td align="left">000033</td>
    </tr>
    <tr align="center">
      <td>3</td>
      <td align="left">000034</td>
    </tr>
    <tr align="center">
      <td>4</td>
      <td align="left">000035</td>
    </tr>
    <tr align="center">
      <td>5</td>
      <td align="left">000036</td>
    </tr>
    <tr align="center">
      <td>6</td>
      <td align="left">000037</td>
    </tr>
    <tr align="center">
      <td>7</td>
      <td align="left">000040</td>
    </tr>
  </tbody>
</table>

<h3>13.2.10 MT: Tape Control Register (MTTC)</h3>

<p>This register is located on the M8905 Board and is on the schematic
  Sheet MR6.
</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/mt/tc.png">
  <figcaption><b>Figure 105 - MT: Tape Control Register (MTTC)</b></figcaption>
</figure>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 76 - MT: Tape Control Register (MTTC) – IO Address 772472</b></th></tr>
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="350">
    <tr>
      <th>Bits(s)</th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <th colspan="2" align="left">Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>15</td>
      <td>ACCL</td>
      <td>R</td>
      <td colspan="2" align="left">
        <p>Acceleration</p>
        <p>Writes ignored.</p>
        <p>The ACCL bit is asserted when the tape transport is getting
          up to speed or not moving.
        </p>
        <p>ACCL is asserted under the following conditions:
          <ol>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or</li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or</li>
            <li>Issuing a <em>Drive Clear</em> (MTCS2[FUN] = 4) command, or</li>
            <li>At the completion or a read or write command.</li>
          </ol>
        </p>
        <p>The ACCL bit is negated approximately 0.28 seconds after a
          <em>Read</em> command or <em>Write</em> command is initiated.
        </p>
        <p>In the TM03, the ACCL is negated after 16384 clock cycles
          the 800 BPI clock (60 KHz).
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>14</td>
      <td>FCS</td>
      <td>R</td>
      <td colspan="2" align="left">
        <p>Frame Count Status</p>
        <p>FCS is asserted when data is written into the Frame Count<br>
          Register (MTFC).</p>
        <p>FCS is negated when any of the following occur:
          <ol>
            <li>FCS is negated when data the Frame Count Register<br>
              (MTFC) overflows, indicating all of the frames have<br>
              been transferred.</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or</li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or</li>
            <li>Issuing a <em>Drive Clear</em> (MTCS2[FUN] = 4) command.</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>13</td>
      <td>SAC</td>
      <td>R</td>
      <td colspan="2" align="left">
        <p>Slave Access Change</p>
        <p>SAC is asserted when the Slave Select (MTTC[SS]) is modified.</p>
        <p>SAC is negated "on the next drive set pulse" - <br>
          whatever that means...</p>
        <p>Writes ignored.</p>
      </td>
    <tr align="center">
      <td>12</td>
      <td>EAODTE</td>
      <td>R/W</td>
      <td colspan="2" align="left">
        <p>Enable Abort On Data Transfer Errors</p>
        <p>EAODTE is modified by writing.</p>
        <p>EAODTE is negate when ...</p>
        <p>When asserted, EAODTE aborts read and write operations<br>
          when any of the following errors occur:
          <ol>
            <li>COR/CRC (MTER[COR/CRC]), or</li>
            <li>PEF/LRC (MTER[PEF/LRC]), or</li>
            <li>INC/VPE (MTER[INC/VPE]), or</li>
            <li>DPAR    (MTER[DPAR]).</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>11</td>
      <td>-</td>
      <td>R/W</td>
      <td colspan="2" align="left">
        <p>Reserved</p>
        <p>Does nothing.</p>
        <p>Altered by writes.</p>
      </td>
    </tr>
    <tr align="center">
      <td rowspan="11">10-8</td>
      <td rowspan="11">DEN[2:0]</td>
      <td rowspan="11">R/W</td>
      <td colspan="2" align="left">
        <p>Density Select</p>
        <p>DEN is modified by writes.</p>
        <p>DEN is <b>NOT</b> cleared by:
          <ol>
            <li>Asserting <em>IO Bridge Clear<em> (UBACSR[INI] = '1'),</li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or</li>
            <li>Issuing a <em>Drive Clear</em> (MTCS2[FUN] = 4) command.</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td><b>DEN[2:0]</b></td>
      <td><b>Description</b></td>
    </tr>
    <tr align="center">
      <td>0</td>
      <td align="left">
        <p>200 BPI NRZI (TM02/TE16/TU16).</p>
        <p>800 BPI NRZI (TM03).</p>
      </td>
    </tr>
    <tr align="center">
      <td>1</td>
      <td align="left">
        <p>556 BPI NRZI (TM02/TE16/TU16).</p>
        <p>800 BPI NRZI (TM03).</p>
      </td>
    </tr>
    <tr align="center">
      <td>2</td>
      <td align="left">
        <p>800 BPI NRZI (TM02/TE16/TU16).</p>
        <p>800 BPI NRZI (TM03).</p>
      </td>
    </tr>
    <tr align="center">
      <td>3</td>
      <td align="left">800 BPI NRZI.</td>
    </tr>
    <tr align="center">
      <td>4</td>
      <td align="left">1600 BPI PE.</td>
    </tr>
    <tr align="center">
      <td>5</td>
      <td align="left">Unknown.</td>
    </tr>
    <tr align="center">
      <td>6</td>
      <td align="left">Unknown.</td>
    </tr>
    <tr align="center">
      <td>7</td>
      <td align="left">Unknown.</td>
    </tr>
    <tr align="center">
      <td colspan="2" align="left">
        <p>It looks to me that only DEN[2] selects between 800 BPI NRZI
          and 1600 BPI PE density with this configuration of boards -
          the two LSBs (DEN[1:0]) are ignored.
          See notes regarding the description of the density initialization
          associated with the Preset function.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td rowspan="18">7-4</td>
      <td rowspan="18">FMT[3:0]</td>
      <td rowspan="18">R/W</td>
      <td colspan="2" align="left">
        <p>Format Select</p>
        <p>FMT is modified by writes.</p>
        <p>FMT is <b>NOT</b> cleared by:
          <ol>
            <li>Asserting <em>IO Bridge Clear<em> (UBACSR[INI] = '1'),</li>
            <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or</li>
            <li>Issuing a <em>Drive Clear</em> (MTCS2[FUN] = 4) command.</li>
          </ol>
        </p>
        <p>Apparently the TM02/TM03 supported multiple "Bit Fiddler" boards
          depending on the processor and tape transport. This section
          describes the M8915-YA which was used with the PDP-10 and the
          TU-77 Tape Transport.
        </p>
        <p>For additional information on Tape Formats, see:</p>
        <p><a href="http://www.bitsavers.org/pdf/dec/magtape/tu16/EK-TU16-MM-002_TU16_TM02_Tape_Drive_System_Maintenance_Manual.pdf">
            TU16/TM02 Tape Drive System Maintenance Manual - EK-TU16-MM-002</a>
        </p>
        <p><a href="http://bitsavers.org/pdf/dec/magtape/tm03/TM03_UsersGuide.pdf">
            TM03 Magnetic Tape Formatter Technical Manual - EK-0TM03-TM-002</a> Revised July 1979.
        </p>
        <p><a href="http://www.bitsavers.org/pdf/dec/pdp10/TOPS10_softwareNotebooks/vol03/AA_L412A_Tape_Processing_Manual_Jul82.pdf">
            TOPS-10 Tape Processing Manual, AA-L412A-TB</a>, July 1982, Section 6.1 entitled "DEC-Compatible Core Dump Mode (7- or 9-Track)"
          for tape formatting information.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td><b>FMT[3:0]<br>(octal)</b></td>
      <td><b>Description</b></td>
    </tr>
    <tr align="center">
      <td>0</td>
      <td align="left">
        <p>PDP-10 Core Dump (TM02/TM03)</p>
        <p>On a 9-track tape, the PDP-10 Core Dump mode stores one 36-bit
          word of data in five 8-bit bytes. Note that the last frame is
          only half used (4-bits are always zero on reads and ignored
          on writes).
        </p>
        <p>In the TM02, this format requires the M-TBD
          <em>Bit Fiddler</em> board.
        </p>
        <p>In the TM03, this format requires the M8915 or
          M8915-YA <em>Bit Fiddler</em> board.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>1</td>
      <td align="left">
        <p>PDP-10 Seven Track (TM02 only)</p>
        <p>6x 6-bit characters.</p>
        <p>In the TM02, this format requires the M8914
          <em>Bit Fiddler</em> board.
        </p>
        <p>In the TM03, this format is not supported.</p>
        <p>Because the KS10 FPGA only supports the TM03, this format is not
          supported.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>2</td>
      <td align="left">
        <p>PDP-10 ASCII (TM02 only)</p>
        <p>In the TM02, this format requires the M8914
          <em>Bit Fiddler</em> board.
        </p>
        <p>In the TM03, this format is not supported.</p>
        <p>Because the KS10 FPGA only supports the TM03, this format is not
          supported.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>3</td>
      <td align="left">
        <p>PDP-10 Compatibility (TM02/TM03)</p>
        <p>On a 9-track tape, the PDP-10 ASCII (8-bit) mode stores
          32-bit data in four 8-bit bytes.
        </p>
        <p>On reads, the contents of the 4 LSBs of 36-bit word are undefined.
          The 4 LSBs either contain zeroes or copies of the parity bits
          depending on the tape drive and/or tape formatter.
        </p>
        <p>On writes, the contents of the 4 LSBs of 36-bit word are ignored
          and are not written to tape.
        </p>
        <p>In the TM02, this format requires the M8914
          <em>Bit Fiddler</em> board.
        </p>
        <p>In the TM03, this format requires the M8915 or M8915-YA
          <em>Bit Fiddler</em> board.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>4</td>
      <td align="left">
        Reserved
      </td>
    </tr>
    <tr align="center">
      <td>5</td>
      <td align="left">
        Reserved
      </td>
    </tr>
    <tr align="center">
      <td>6</td>
      <td align="left">
        Reserved
      </td>
    </tr>
    <tr align="center">
      <td>7</td>
      <td align="left">
        Reserved
      </td>
    </tr>
    <tr align="center">
      <td>010</td>
      <td align="left">
        Reserved
      </td>
    </tr>
    <tr align="center">
      <td>011</td>
      <td align="left">
        Reserved
      </td>
    </tr>
    <tr align="center">
      <td>012</td>
      <td align="left">
        Reserved
      </td>
    </tr>
    <tr align="center">
      <td>013</td>
      <td align="left">
        Reserved
      </td>
    </tr>
    <tr align="center">
      <td>014</td>
      <td align="left">
        <p>PDP-11 Normal</p>
        <p>2x 8-bit characters.</p>
        <p>In the TM02, this format is not supported.</p>
        <p>In the TM03, this format requires the M8906
          <em>Bit Fiddler</em> board.</p>
        <p>In PDP-10 applications, this mode is not supported although it
          does not raise a Format Error (MTER[FMTE]) when selected.
          The Format Error is tested by DSTUA TST72.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>015</td>
      <td align="left">
        <p>PDP-11 Core Dump</p>
        <p>4x 4-bit characters.</p>
        <p>Not supported.</p>
      </td>
    </tr>
    <tr align="center">
      <td>016</td>
      <td align="left">
        <p>PDP-15 Normal</p>
        <p>2x 8-bit characters.</p>
        <p>This format requires the M8906 <em>Bit Fiddler</em> board.</p>
        <p>In PDP-10 applications, this mode is not supported although it
          does not raise a Format Error (MTER[FMTE]) when selected. The
          Format Error is tested by DSTUA TST72.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>017</td>
      <td>Reserved</td>
    </tr>
    <tr align="center">
      <td>3</td>
      <td>EVPAR</td>
      <td>R/W</td>
      <td colspan="2" align="left">
        <p>Tape Parity</p>
        <p>When asserted in NRZI mode, even parity will be written<br>
          on tape and even parity is expected on read-back.
        </p>
        <p>When negated in NRZI mode, odd parity will be written<br>
          on tape and odd parity is expected on read-back.
        </p>
        <p>Odd parity is always used in PE mode.</p>
        <p>EVPAR is modified by writing.</p>
        <p>EVPAR is negated by TBD.</p>
      </td>
    </tr>
    <td>2-0</td>
    <td>SS[2:0]</td>
    <td>R/W</td>
    <td colspan="2" align="left">
      <p>Slave Select</p>
      <p>Specifies the unit number of the tape transport.</p>
      <p>Modified by writing.</p>
      <p>SS[2:0] is <b>NOT</b> cleared by:
        <ol>
          <li>Asserting <em>IO Bridge Clear<em> (UBACSR[INI] = '1'),</li>
          <li>Asserting <em>Controller Clear</em> (RHCS1[CLR] = '1'), or</li>
          <li>Issuing a <em>Drive Clear</em> (MTCS2[FUN] = 4) command.</li>
        </ol>
      </p>
    </td>
    </tr>
  </tbody>
</table>

<h2>13.3 MT: Functions</h2>

<p>The TM02/TM03/TU77 can execute the following commands:</p>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 77 - MT: Command Function Codes</b></th></tr>
  <thead>
    <col width="100">
    <col width="100">
    <col width="550">
    <tr align="center">
      <th>Function Code<br>(Octal)</th>
      <th>Operation</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>0</td>
      <td>No Op</td>
      <td align="left">
        <p>Executing a No Op sets Drive Ready (MTDS[DRY]) immediately and
          has no other effect.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>01</td>
      <td>Unload</td>
      <td align="left">
        <p>The unload function initiates a rewind on the selected transport,
          places it off-line, and unloads tape.
        </p>
        <p>The rewind operation is detailed below and is not repeated here.</p>
        <p>Note: Operator intervention is required to bring the slave back
          ONLINE.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>03</td>
      <td>Rewind</td>
      <td align="left">
        <p>Rewinds to the Beginning-of-Tape (BOT) marker on selected
          transport.
        </p>
        <p>The rewind function operates as follows:
          <ol>
            <li>Before any motion begins, the TM03 checks the status of
              the settle-down (MTDS[SDWN]) status:
              <ol type="a">
                <li>If MTDS[SDWN] is negated, the transport begins rewinding
                  immediately.
                </li>
                <li>If MTDS[SDWN] is asserted and the previous tape motion
                  was in the reverse direction, the transport begins
                  rewinding immediately.
                </li>
                <li>If MTDS[SDWN] is asserted and the previous tape motion
                  was in the forward direction, the transport waits until
                  MTDS[SDWN] is asserted before beginning to rewind.
                  The settle-down period may be as long as 15 milliseconds.
                </li>
              </ol>
              <p>The MTDS[SDWN] logic described above allows the tape
                transport to transition between forward, stopped, and
                reverse tape motion with optimal timing.
              </p>
              <p>During this time, the status bits are set as follows:
                <ol type="a">
                  <li>Drive Ready negated (MTDS[DRY] = '0'), and</li>
                  <li>Attention Active negated (MTDS[ATA] = '0'), and</li>
                  <li>Slave Status Change negated (MTDS[SSC] = '0'), and</li>
                  <li>Slave Attention negated (MTDS[SLA] = '0'), and</li>
                  <li>Settle Down determined per above (MTDS[SDWN] = '0'),
                    and
                  </li>
                  <li>Positioning in Progress negated (MTDS[PIP] = '0').</li>
                </ol>
              </p>
            </li>
            <li>When the tape transport recognizes the rewind command
              and if the tape transports is already at BOT, the TM03
              will respond as follows:
              <ol type="a">
                <li>Drive Ready asserted (MTDS[DRY] = '1'), and</li>
                <li>Attention Active asserted (MTDS[ATA] = '1'), and</li>
                <li>Slave Status Change asserted (MTDS[SSC] = '1'), and</li>
                <li>Slave Attention negated (MTDS[SLA] = '0'), and</li>
                <li>Settle Down negated (MTDS[SDWN] = '0'), and</li>
                <li>Positioning in Progress negated (MTDS[PIP] = '0'), and</li>
                <li>Beginning of Tape is asserted (MTDS[BOT] = '1').</li>
              </ol>
            </li>
            <li>When the tape transport recognizes the rewind command and
              if the tape transports is not at BOT, the tape transports
              will initiate the rewind operation and the TM03 will respond
              as follows:
              <ol type="a">
                <li>Drive Ready asserted (MTDS[DRY] = '1'), and</li>
                <li>Attention Active asserted (MTDS[ATA] = '1'), and</li>
                <li>Slave Status Change negated (MTDS[SSC] = '0'), and</li>
                <li>Slave Attention negated (MTDS[SLA] = '0'), and</li>
                <li>Settle Down negated (MTDS[SDWN] = '0'), and</li>
                <li>Positioning in Progress asserted (MTDS[PIP] = '1'), and</li>
                <li>Beginning of Tape is negated (MTDS[BOT] = '0').</li>
              </ol>
              <p>If interrupts are enabled, the TM03 asserting
                Attention Active (MTDS[ATA]) will raise an interrupt. At
                this point the PDP-10 can clear Attention Active, switch
                to a different slave transport, and do other things while
                the first tape drive rewinds.
              <p>
              <p>At the completion of the rewind, when the tape drive
                arrives at BOT, the TM03 will respond as follows:
              </p>
              <ol type="a">
                <li>Drive Ready asserted (MTDS[DRY] = '1'), and</li>
                <li>Attention Active asserted (MTDS[ATA] = '1'), and</li>
                <li>Slave Status Change asserted (MTDS[SSC] = '1'), and</li>
                <li>Slave Attention negated (MTDS[SLA] = '0'), and</li>
                <li>Settle Down negated (MTDS[SDWN] = '0'), and</li>
                <li>Positioning in Progress asserted (MTDS[PIP] = '1'), and</li>
                <li>Beginning of Tape is negated (MTDS[BOT] = '0').</li>
              </ol>
              <p>If interrupts are enabled, the TM03 asserting Slave
                Status Change (MTDS[SSC]) will raise an interrupt. At
                this point the PDP-10 is notified that the rewind is
                complete even if it has selected a different tape drive.
              </p>
            </li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>04</td>
      <td>Drive<br>Clear</td>
      <td align="left">
        <p>Resets the TM03 and the selected transport devices only.
          This does not affect unselected transport devices.</p>
        <p>The Drive Clear function clears GO (CSR1[GO]) immediately.</p>
      </td>
    </tr>
    <tr align="center">
      <td>010</td>
      <td>Read-in<br>Preset</td>
      <td align="left">
        <p>The Read-In Preset function does the following:
          <ol>
            <li>Modifies the Tape Control register (MTTC) as follows:
              <ol type="a">
                <li>Sets Slave Select to Unit 0 (MTTC[SS] = '0'), and</li>
                <li>Sets Odd Parity (MTTC[EVPAR] = '0'), and</li>
                <li>Sets the format select to PDP-10 core dump format
                  (MTTC[FMT] = '0'), and
                </li>
                <li>Sets the density to 800 BPI NRZI (MTTC[DEN] = 2);
                  and then
                </li>
              </ol>
            </li>
            <li>Causes slave 0 to rewind.</li>
          </ol>
        </p>
        <p>The rewind operation is detailed above and is not repeated here.</p>
        <p>Note: The documentation that describes the density select
          initialization for this command is confusing and misleading.
          The TM03 Users Guide says that Read-in Preset command should
          set the density to "800 bit/inch NRZI". Table 2-7 in the TM03
          Users Guide shows that the correct register setting for
          "800 bit/inch NRZI" is 3 (not 2 as described above).
          Initializing this register to 3 will cause DSTUA TST106 to fail.
          Furthermore, the schematic M8905/MR6 clearly shows this register
          initialized to 2.
        </p>
        <p>It looks to me that only DEN[2] selects between 800 BPI NRZI
          and 1600 BPI PE density with this configuration of boards.
          The two LSBs (DEN[1:0]) are ignored.
          Therefore a register setting of either 2 and 3 would select
          800 BPI NRZI.
        </p>
        <p>Note also: Improper sequencing may cause spurious Unsafe
          indications (MTER[UNS]). This will occur when a Preset command
          is initiated which relies on the slave select change to
          slave 0 for the command to be valid. In this case, the slave
          change must occur before other errors are checked when the
          command is initiated.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>012</td>
      <td>Erase</td>
      <td align="left">
        <p>The Erase Function erases approximately 3 inches of tape.</p>
        <p>When 800 BPI density is selected, 2400 bytes of data is erased.
          When 1600 BPI density is selected, 4800 bytes of data is erased.
        </p>
        <p>Starting at the current position, erase the amount of tape
          indicated by the specified length and density as described above.
          If the gap that is written overwrites an existing record,
          the following record is shortened appropriately. The tape is
          positioned after the gap.
        </p>
        <p>When completed, Erase does the following:
          <ol>
            <li>Asserts Attention Active (MTDS[ATA] = '1'), and</li>
            <li>Asserts Drive Ready (MTDS[DRY] = '1').</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>013</td>
      <td>Write<br>Tape<br>Mark</td>
      <td align="left">
        <p>Writes a special tape mark meta-data character on the selected
          tape transport and positions the file just after the new tape
          mark.
        <p>
        <p>When completed, Write Tape Mark does the following:
          <ol>
            <li>Asserts Attention Active (MTDS[ATA] = '1'), and</li>
            <li>Asserts Drive Ready (MTDS[DRY] = '1').</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>014</td>
      <td>Space<br>Forward</td>
      <td align="left">
        <p>The Space Forward command moves the tape forward (toward EOT) on
          the selected transport over the number of records specified by the
          Frame Count register. Each time a new record is detected, the Frame
          Counter is incremented. The Space Forward function terminates when
          any of the following conditions exist:
          <ol>
            <li>A Tape Mark (TM) is detected. In that case, assert Tape Mark
              (MTDS[TM] = '1') and position the file just after the tape mark, or
            </li>
            <li>An end-of-file is detected. In that case, assert End-of-Tape
              (MTDS[EOT] = '1') and position the file at the end-of-file, or
            </li>
            <li>The contents of the Frame Counter register is incremented to
              zero.
            </li>
          </ol>
        </p>
        <p>When a TM or EOT is detected, the contents of the Frame Count
          Register indicates the number of records that were spaced over.
        </p>
        <p>When completed, the Space Forward function:
          <ol>
            <li>Asserts Attention Active (MTDS[ATA] = '1'), and</li>
            <li>Asserts Drive Ready (MTDS[DRY] = '1').</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>015</td>
      <td>Space<br>Reverse</td>
      <td align="left">
        <p>Moves the tape reverse (toward BOT) on the selected transport over
          the number of records specified by the Frame Count register. Each
          time a new record is detected, the Frame Counter is incremented.
          The Space Reverse function terminates when any of the following
          conditions exist:
          <ol>
            <li>A Tape Mark (TM) is detected. In that case, assert Tape Mark
              (MTDS[TM] = '1') and the file is positioned just before the tape
              mark, or
            </li>
            <li>An beginning-of-file is detected. In that case, assert
              Beginning-of-Tape (MTDS[BOT] = '1') and the file is positioned at
              the beginning-of-file, or
            </li>
            <li>The contents of the Frame Counter register is incremented to
              zero.
            </li>
          </ol>
        </p>
        <p>When a TM or BOT is detected, the contents of the Frame Count
          Register indicates the number of records that were spaced over.
        </p>
        <p>When completed, the Space Reverse function:
          <ol>
            <li>Asserts Attention Active (MTDS[ATA] = '1'), and</li>
            <li>Asserts Drive Ready (MTDS[DRY] = '1').</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>024</td>
      <td>Write<br>Check<br>Forward</td>
      <td align="left">
        <p>At the start of the Write Check Forward operation, the contents
          of the Frame Count Register is set to zero.
        </p>
        <p>The Write Check Forward operation does a word-by-word comparison
          between the contents of memory and the data read from tape when
          the tape is moving in the forward direction (towards EOT). The
          status registers are updated during the operation as follows:
          <ul>
            <li>The Frame Counter is incremented for every byte read from
              tape.
            </li>
            <li>The Word Counter is incremented by two for every word compared
              with memory.
            </li>
            <li>The Base Address is incremented by two for every word compared
              with memory.
            </li>
          </ul>
        </p>
        <p>Note: the number of bytes per word varies depending on the
          selected tape format and is usually either 4 bytes-per-word or
          5 bytes-per-word.
        </p>
        <p>The Write Check Forward operation terminates when any of the
          following conditions exist:
          <ol>
            <li>A Tape Mark is detected. In that case, assert Tape Mark
              (MTDS[TM] = '1') and position the file just after the tape
              mark, or
            </li>
            <li>An end-of-file is detected. In that case, assert End-of-Tape
              (MTDS[EOT] = '1') and position the file at the end-of-file, or
            </li>
            <li>The Frame Count Register (MTFC) increments to zero, or</li>
            <li>The Word Count Register (MTWC) increments to zero.</li>
          </ol>
        </p>
        <p>When completed, the Write Check Forward function asserts
          Drive Ready (MTDS[DRY] = '1') and the Frame Count Register
          contains the number of bytes (frames) read from the tape.
        </p>
        <p>If a mismatch is detected, a Write Check Error is asserted
          (MTCS2[WCE] = '1').
        </p>
        <p>Note: as far as the tape transport is concerned, a Write Check
          Forward operation is identical to a Read Forward operation.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>027</td>
      <td>Write<br>Check<br> Reverse</td>
      <td align="left">
        <p>At the start of the Write Check Reverse operation, the contents
          of the Frame Count Register is set to zero.
        </p>
        <p>The Write Check Reverse operation does a word-by-word comparison
          between the contents of memory and the data read from tape when
          the tape is moving in the backward direction (towards BOT).
          The status registers are updated during the operation as follows:
          <ul>
            <li>The Frame Counter is incremented for every byte read from
              tape.
            </li>
            <li>The Word Counter is incremented by two for every word
              compared with memory.
            </li>
            <li>The Base Address is decremented by two for every word
              compared with memory.
            </li>
          </ul>
        </p>
        <p>Note: the number of bytes per word varies depending on the
          selected tape format and is usually either 4 bytes-per-word
          or 5 bytes-per-word.
        </p>
        <p>The Write Check Reverse operation terminates when any of the
          following conditions exist:
          <ol>
            <li>A Tape Mark is detected. In that case, assert Tape Mark
              (MTDS[TM] = '1') and position the file just before the
              tape mark, or
            </li>
            <li>An beginning-of-file is detected. In that case, assert
              Beginning-of-Tape(MTDS[BOT] = '1') and position the file at
              the beginning-of-file, or
            </li>
            <li>The Frame Count Register (MTFC) increments to zero, or</li>
            <li>The Word Count Register (MTWC) increments to zero.</li>
          </ol>
        </p>
        <p>When completed, the Write Check Reverse function asserts
          Drive Ready (MTDS[DRY] = '1') and the Frame Count Register
          contains the number of bytes (frames) read from the tape.
        </p>
        <p>If a mismatch is detected, a Write Check Error is asserted
          (MTCS2[WCE] = '1').
        </p>
        <p>Note: as far as the tape transport is concerned, a Write Check
          Reverse operation is identical to a Read Reverse operation.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>030</td>
      <td>Write<br>Forward</td>
      <td align="left">
        <p>The Write Forward operation reads data from memory and
          transfers the data to the Tape File while moving the tape in
          the forward direction (towards EOT). The status registers are
          updated during the operation as follows:
          <ul>
            <li>The Frame Counter is incremented for every byte written
              from tape.
            </li>
            <li>The Word Counter is incremented by two for every word
              written to memory.
            </li>
            <li>The Base Address is incremented by two for every word written
              to memory.
            </li>
          </ul>
        </p>
        <p>Note: the number of bytes per word varies depending on the
          selected tape format and is usually  either 4 bytes-per-word
          or 5 bytes-per-word.
        </p>
        <p>The Read Forward operation terminates when any of the
          following conditions exist:
          <ol>
            <li>A Tape Mark is detected. In that case, assert Tape Mark
              (MTDS[TM] = '1') and position the file just after the tape
              mark, or
            </li>
            <li>An end-of-file is detected. In that case, assert
              End-of-Tape (MTDS[EOT] = '1') and position the file at the
              end-of-file, or
            </li>
            <li>The Frame Count Register (MTFC) increments to zero, or</li>
            <li>The Word Count Register (MTWC) increments to zero.</li>
          </ol>
        </p>
        <p>When completed, the Write Forward function asserts Drive Ready
          (MTDS[DRY] = '1').
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>034</td>
      <td>Read<br>Forward</td>
      <td align="left">
        <p>At the start of the Read Forward operation, the contents of the
          Frame Count Register is set to zero.
        </p>
        <p>The Read Forward operation reads data from the Tape File
          and transfers the data to memory while moving the tape in the
          forward direction (towards EOT). The status registers are
          updated during the operation as follows:
          <ul>
            <li>The Frame Counter is incremented for every byte read
              from tape.
            </li>
            <li>The Word Counter is incremented by two for every word
              written to memory.
            </li>
            <li>The Base Address is incremented by two for every word
              written to memory.
            </li>
          </ul>
        </p>
        <p>Note: the number of bytes per word varies depending on the
          selected tape format and is usually either 4 bytes-per-word
          or 5 bytes-per-word.
        </p>
        <p>The Read Forward operation terminates when any of the following
          conditions exist:
          <ol>
            <li>A Tape Mark is detected. In that case, assert Tape Mark
              (MTDS[TM] = '1') and position the file just after the tape
              mark, or
            </li>
            <li>An end-of-file is detected. In that case, assert
              End-of-Tape (MTDS[EOT] = '1') and position the file at the
              end-of-file, or
            </li>
            <li>The Word Count Register (MTWC) increments to zero.</li>
          </ol>
        </p>
        <p>When completed, the Read Forward function asserts Drive Ready
          (MTDS[DRY] = '1') and the Frame Count Register contains the
          number of bytes (frames) read from the tape.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>037</td>
      <td>Read<br>Reverse</td>
      <td align="left">
        <p>At the start of the Read Read operation, the contents of the
          Frame Count Register is set to zero.
        </p>
        <p>The Read Reverse operation reads data from the Tape File and
          transfers the data to memory while moving the tape in the reverse
          direction (toward BOT). The status registers are updated during
          the operation as follows:
          <ul>
            <li>The Frame Counter is incremented for every byte read
              from tape.
            </li>
            <li>The Word Counter is incremented by two for every word
              written to memory.
            </li>
          <li>The Base Address is decremented by two for every word
            written to memory.
          </li>
          </ul>
        </p>
        <p>Note: the number of bytes per word varies depending on the
          selected tape format and is usually either 4 bytes-per-word
          or 5 bytes-per-word.
        </p>
        <p>The Read Reverse operation terminates when any of the
          following conditions exist:
          <ol>
            <li>A Tape Mark is detected. In that case, assert Tape Mark
              (MTDS[TM] = '1') and position the file just before the
              tape mark, or
            </li>
            <li>A beginning-of-file is detected. In that case, assert
              Beginning-of-Tape (MTDS[BOT] = '1') and position the file
              at the beginning-of-file, or
            </li>
            <li>The Word Count Register (MTWC) increments to zero.</li>
          </ol>
        </p>
        <p>When completed, the Read Reverse function asserts Drive Ready
          (MTDS[DRY] = '1') and the Frame Count Register contains the number
          of bytes (frames) read from the tape.
        </p>
      </td>
    </tr>
  </tbody>
</table>

<h2>13.4 MT: Data Interface Register (MTDIR)</h2>

<p>The MTDIR is a KS10 FPGA register that allows the MT hardware to
  interact with the console processor.
</p>

<p>In the KS10 FPGA, the MT implementation is almost a client/server
  arrangement where the console processor performs all of the tape
  formatting and performs all of the file IO.
  The tape controller is implemented in the FPGA and makes file
  read/write requests of the console processor.
  The tape controller is the master. The console processor is slave.
</p>

<p>Tape formatting includes all of the conversion between bytes-in-a-file
  and 36-bit words.
</p>

<p>A general design rule, the bits in the MTDIR are either read-only
  or write-only. Some bits are listed as read/write but are really still
  exclusively read-only or write-only depending on the function being
  performed (or mode).
  This design eliminates the need for read/modify/write cycles and all
  the coherency issues that creates.
</p>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 78 - MT: Data Interface Register (MTDIR)</b></th></tr>
  <thead>
    <col width="100">
    <col width="100">
        <col width="100">
        <col width="100">
        <col width="350">
        <tr align="center">
          <th>Bits(s)</th>
          <th>Mnemonic</th>
          <th>R/W</th>
          <th colspan="2" align="left">Description</th>
        </tr>
      </thead>
      <tbody>
        <tr align="center">
          <td>63</td>
          <td>READ</td>
          <td>R</td>
          <td colspan="2" align="left">
            <p>Tape Read Mode</p>
            <p>READ is deprecated and should be ignored.</p>
          </td>
        </tr>
        <tr align="center">
          <td>62</td>
          <td>STB</td>
          <td>R/W</td>
          <td colspan="2" align="left">
            <p>Strobe</p>
            <p>During read functions, the console processor will provide
              tape data from a file to the Tape Controller by asserting
              data onto the DATA bits and then asserting STB. Alternately
              STB and DATA can be asserted simultaneously in a single atomic
              64-bit write operation, if that can be guaranteed. In this
              case, the Tape Controller automatically negates the STB
              signal once the data has been read. In read mode, the
              console processor cannot negate the STB signal once asserted.
            </p>
            <p>Note: Read functions include Read Forward, Read Reverse,
              Write Check Forward, and Write Check Reverse.
            </p>
            <p>During write functions, the Tape Controller will provide
              data to the console processor to write to a file, by asserting
              STB and asserting data on the DATA bits. When the console
              processor has read the data it should negate the STB signal.
              DATA should be ignored when STB is negated. In write mode,
              The console processor cannot assert STB.
            </p>
            <p>Note: The only write function is Write Forward.</p>
          </td>
        </tr>
        <tr align="center">
          <td>61</td>
          <td>INIT</td>
          <td>R</td>
          <td colspan="2" align="left">
            <p>Initialize</p>
            <p>INIT is deprecated and should be ignored.</p>
          </td>
        </tr>
        <tr align="center">
          <td>60</td>
          <td>READY</td>
          <td>R/W</td>
          <td colspan="2" align="left">
            <p>Ready</p>
            <p>The Tape Controller in the FPGA negates the READY bit to
              notify the console software to process a command. When the
              console software has completed the command, it asserts READY.
            </p>
            <p>Note: the console processor can only assert the READY bit.
              It cannot negate the READY bit.
            </p>
            <p>The MTDS[DRY] bit reflects the state of this bit.</p>
            <p>The MTCS1[GO] bit reflects the negated state of this bit.</p>
          </td>
        </tr>
        <tr align="center">
          <td>59</td>
          <td>INCFC</td>
          <td>W</td>
          <td colspan="2" align="left">
            <p>Increment Frame Counter</p>
            <p>The console processor should assert INCFC to notify the
              tape controller to increment the Frame Counter.
            </p>
            <p>The tape controller automatically negates the INCFC bit
              when the Frame Counter has been incremented.
            </p>
            <p>Negating the INCFC bit has no effect.</p>
            <p>Always read as zero.</p>
          </td>
        </tr>
        <tr align="center">
          <td>58-56</td>
          <td>SS[2:0]</td>
          <td>R</td>
          <td colspan="2" align="left">
            <p>Slave select</p>
            <p>Writes ignored.</p>
            <p>SS reflects the contents of the MTTC[SS] register.</p>
          </td>
        </tr>
        <tr align="center">
          <td>55-53</td>
          <td>DEN[2:0]</td>
          <td>R</td>
          <td colspan="2" align="left">
            <p>Density</p>
            <p>Writes ignored.</p>
            <p>DEN reflects the contents of the MTTC[DEN] register.</p>
          </td>
        </tr>
        <tr align="center">
          <td>52-48</td>
          <td>FUN[4:0]</td>
          <td>R</td>
          <td colspan="2" align="left">
            <p>Function</p>
            <p>Writes ignored.</p>
            <p>FUN reflects the contents of the MTCS1[FUN] register.</p>
          </td>
        </tr>
        <tr align="center">
          <td>47-44</td>
          <td>FMT[3:0]</td>
          <td>R</td>
          <td colspan="2" align="left">
            <p>Format</p>
            <p>Writes ignored.</p>
            <p>FMT reflects the contents of the MTTC[FMT] register.</p>
          </td>
        </tr>
        <tr align="center">
          <td>43</td>
          <td>WCZ</td>
          <td>R</td>
          <td colspan="2" align="left">
            <p>Word Count is Zero</p>
            <p>Writes ignored.</p>
            <p>WCZ is asserted when the contents of the Word Count Register
              is zero.
            </p>
          </td>
        </tr>
        <tr align="center">
          <td>42</td>
          <td>FCZ</td>
          <td>W</td>
          <td colspan="2" align="left">
            <p>Frame Count is Zero</p>
            <p>Writes ignored.</p>
            <p>FCZ is asserted when the contents of the Frame Count Register
              is zero.
            </p>
          </td>
        </tr>
        <tr align="center">
          <td>41</td>
          <td>SETBOT</td>
          <td>W</td>
          <td colspan="2" align="left">
            <p>Set Beginning-of-Tape</p>
            <p>When SETBOT is asserted, the Beginning-of-Tape indication
              (MTDS[BOT]) will be asserted.
            </p>
            <p>Negating the SETBOT bit has no effect.</p>
            <p>Always read as zero.</p>
          </td>
        </tr>
        <tr align="center">
          <td>40</td>
          <td>CLRBOT</td>
          <td>W</td>
          <td colspan="2" align="left">
            <p>Clear Beginning-of-Tape</p>
            <p>When CLRBOT is asserted, the Beginning-of-Tape indication
              (MTDS[BOT]) will be negated.
            </p>
            <p>Negating the CLRBOT bit has no effect.</p>
            <p>Always read as zero.</p>
          </td>
        </tr>
        <tr align="center">
          <td>39</td>
          <td>SETEOT</td>
          <td>W</td>
          <td colspan="2" align="left">
            <p>Set End-of-Tape</p>
            <p>When SETEOT is asserted, the End-of-Tape indication
              (MTDS[EOT]) will be asserted.
            </p>
            <p>Negating the SETEOT bit has no effect.</p>
            <p>Always read as zero.</p>
          </td>
        </tr>
        <tr align="center">
          <td>38</td>
          <td>CLREOT</td>
          <td>W</td>
          <td colspan="2" align="left">
            <p>Clear End-of-Tape</p>
            <p>When CLREOT is asserted, the End-of-Tape indication
              (MTDS[EOT]) will be negated.
            </p>
            <p>Negating the CLREOT bit has no effect.</p>
            <p>Always read as zero.</p>
          </td>
        </tr>
        <tr align="center">
          <td>37</td>
          <td>SETTM</td>
          <td>W</td>
          <td colspan="2" align="left">
            <p>Set Tape Mark</p>
            <p>When SETTM is asserted, the Tape Mark indication
              (MTDS[TM]) will be asserted.
            </p>
            <p>Negating the SETTM bit has no effect.</p>
            <p>Always read as zero.</p>
          </td>
        </tr>
        <tr align="center">
          <td>36</td>
          <td>CLRTM</td>
          <td>W</td>
          <td colspan="2" align="left">
            <p>Clear Tape Mark</p>
            <p>When CLRTM is asserted, the Tape Mark indication
              (MTDS[TM]) will be negated.
            </p>
            <p>Negating the CLRTM bit has no effect.</p>
            <p>Always read as zero.</p>
          </td>
        </tr>
        <tr align="center">
          <td>35-0</td>
          <td>DATA[0:35]</td>
          <td>R/W</td>
          <td colspan="2" align="left">
            <p>Tape Data</p>
            <p>See operation of the STB bit above for a description of how
              to read and write to the DATA bits.
            </p>
            <p>During read operations, DATA is write-only. During write
              operations, DATA is read-only.
            </p>
            <p>The console processor performs all of the tape formatting
              which involves translating bytes on the tape into 36-bit
              PDP-10 words and vice-versa. The console processor supports
              the same formats that the DEC TM03 supports.
            </p>
            <p>Note: There is an endian swap in this register.</p>
          </td>
        </tr>
      </tbody>
    </table>

<h2>13.5 MT: Timing Parameters</h2>

<p>The following timing parameters are extracted from the DSTUA
  diagnostic and apply to the TM03 attached to a TU77 only.
  Where possible, the design behind the timing parameters is documented.
</p>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 79 - MT: Timing Parameters</b></th></tr>
  <thead>
    <col width="100">
    <col width="100">
    <col width="550">
    <tr align="center">
      <th>Parameter></th>
      <th>Tested<br>By<br>DSTUA</th>
      <th colspan="2">Requirement></th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>TIMOPW</td>
      <td>TST74</td>
      <td align="left">
        <p>OPI on write</p>
        <p>... shall be greater than 7 seconds and less than 9 seconds
          (8 seconds nominal)
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>TIMOPR</td>
      <td>TST74</td>
      <td align="left">
        <p>OPI on write</p>
        <p>... shall be greater than 7 seconds and less than 9 seconds
          (8 seconds nominal)
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>TIMWAB</td>
      <td>TST123</td>
      <td align="left">
        <p>Write Forward Startup Delay at BOT</p>
        <p>At BOT and when a Write Forward command is issued, the time
          between GO asserting and ACCL negating shall be greater than
          49.3 ms and less than 55.6 ms (52.5 ms nominal).
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>TIMWU</td>
      <td>TST123</td>
      <td align="left">
        <p>Write Forward Shutdown Time at BOT</p>
        <p>At BOT and when a Write Forward command is issued, the time
          between the Frame Counter overflow and SDWN asserted shall be
          greater than 1.97 ms and less than 2.33 ms (2.15 ms nominal).
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>TIMWE</td>
      <td>TST123</td>
      <td align="left">
        <p>Write Forward Settledown Time at BOT</p>
        <p>At BOT and when a Write Forward command is issued, the time
          between the SDWN is asserted until  SDWN is negated shall be
          greater than 8.93 ms and less than 18.8 ms (13.9 ms nominal).
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>TIMWAN</td>
      <td>TST124</td>
      <td align="left">
        <p>Write Forward Startup Delay not at BOT</p>
        <p>When not at BOT and when a Write Forward command is issued, the
          time between GO asserted and ACCL negating shall be greater
          than 2.96 ms and less than 3.44 ms (3.2 ms nominal).
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>TIMRAB</td>
      <td>TST125</td>
      <td align="left">
        <p>Read Forward Startup Delay at BOT</p>
        <p>At BOT and when a Read Forward command is issued, the time
          between GO asserted and ACCL negating shall be greater than
          5.66 ms and less than 7.34 ms (6.5 ms nominal).
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>TIMRFU</td>
      <td>TST125</td>
      <td align="left">
        <p>Read Forward Shutdown Time at BOT</p>
        <p>At BOT and when a Read Forward command is issued, the time
          between GO asserted and ACCL negating shall be greater
          than 474 us and less than 800 us (636 us nominal).
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>TIMRFE</td>
      <td>TST125</td>
      <td align="left">
        <p>Read Forward Settledown Time at BOT</p>
        <p>At BOT and when a Read Forward command is issued, the time
          between the SDWN is asserted until SDWN is negated shall be
          greater than 8.10 ms and less than 18.9 ms (13.5 ms nominal).
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>TIMRAN</td>
      <td>TST126</td>
      <td align="left">
        <p>Read Forward Startup Delay not at BOT</p>
        <p>When not at BOT and when a Read Forward command is issued, the
          time between asserting GO and ACCL negating shall be greater
          than 475 us and less than 775 us (625 us nominal).
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>TIMRRA</td>
      <td>TST127</td>
      <td align="left">
        <p>Read Reverse Startup Delay not at BOT</p>
        <p>When not at BOT and when a Read Reverse command is issued, the
          time between asserting GO and ACCL negating shall be greater
          than 475 us and less than 775 us (625 us nominal).
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>TIMRRU</td>
      <td>TST127</td>
      <td align="left">
        <p>Read Reverse Shutdown Time not at BOT</p>
        <p>When not at BOT and when a Read Reverse command is issued, the
          time between when the final Frame Counter value is reached and
          when SDWN is asserted shall be greater than 427 us and less than
          703 us (565 us nominal).
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>TIMRRE</td>
      <td>TST127</td>
      <td align="left">
        <p>Read Forward Settledown Time not at BOT</p>
        <p>When not at BOT and when a Read Reverse command is issued, the
          time between the SDWN is asserted until  SDWN is negated shall
          be greater than 8.1 ms and less than 18.9 ms (13.5 ms nominal).
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>TSTDFR</td>
      <td>TST130</td>
      <td align="left">
        <p>Forward to Reverse Turn Around Time</p>
        <p>When a Read Reverse command follows a Write Forward command, the
          time between the Write Forward command asserting DRY and the Read
          Reverse command negating ACCL shall be greater than 9.47 ms and
          less than 19.4 ms (14.4 ms nominal).
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>TIMDRF</td>
      <td>TST131</td>
      <td align="left">
        <p>Reverse to forward Turn Around Time</p>
        <p>When a Read Forward command follows a Read Reverse command, the
          time between the Read Reverse command asserting DRY and the Read
          Forward command negating ACCL shall be greater than 9.57 ms and
          less than 19.4 ms (14.5 ms nominal).
        </p>
      </td>
    </tr>
  </tbody>
</table>

<h2>13.6 MT: Console Processor Software</h2>

<p>The console processor performs tape file IO operations for the
  FPGA-based Tape Controller in a manner that is compatible with the
  SIMH ".tap" file format.
</p>

<p>There are some fundamental differences between how a tape drive stores
  information and how a tape file stores information on disk drive.
  The SIMH "*.tap" file format attempts to minimize those differences
  but some still exist.
  Some of these differences are described in the following sections.
</p>

<h3>13.6.1 MT: Beginning of Tape (BOT)</h3>

<p>The tape is defined to be at BOT when the file pointer is at the beginning
  of file; or when the value returned by ftell() is zero.
</p>

<h3>13.6.2 MT: End of Tape (EOT)</h3>

<p>The Magtape has two notions of EOT: the logical EOT and the physical EOT.<p>

<p>The logical EOT is a sequence two tape marks and is purely a magtape
  storage convention. As such, the logical EOT is not relevant to this
  FPGA hardware design.
</p>

<p>The physical EOT on a classic Magtape drive is a length reflecting
  tape near the end of the tape that is sensed by the tape transport drive.
  In this system where the Magtape is simulated using a file, the physical
  EOT is indicated on read forward operations at the end-of-file (EOF).
  When writes are performed, the end-of-file (and therefore physical EOT)
  can change without indication except when the file size becomes greater
  than the number of bytes that the tape can store.
  When this file size is exceeded, the physical EOT is indicated on both
  read and writes.
</p>

<p>The number of bytes that the tape can store (bytes per tape) is a
  function of the length of the tape (in feet) and the recording density
  (in bytes per inch).
  Common tape lengths were 800 feet, 2400 feet, and 3600 feet.
  This system supports recording density of 800 bytes per inch and 1600
  bytes per inch.
  For example, a 2400 foot tape formatted at 1600 BPI can store 46,080,000
  bytes.
</p>

<p>Write operations include Erase, Write Tape Mark, and Write Forward.
  Read forward operations include Space Forward, Write Check Forward,
  and Read Forward.
</p>

<p>
  When the ".tap" file is opened, the file is validated for correctness.
  This ensures that there is a logical EOT before the physical EOT - and
  therefore EOT is known.
</p>

<h2>13.7 MT: Tape Formatting</h2>

<p>The console processor performs all of the formatting normally associated
  with the <em>Bit Fiddler</em> section of the TM03 formatter.
</p>

<p>For now, only the TM03 functionality is implemented in the KS10 FPGA.</p>

<p>The following PDP-10 tape formats are supported by the TM02 and TM03:</p>

<h3>13.7.1 MT: Tape Format: PDP-10 Core Dump Format</h3>

<p>On a 9-track tape transport, the PDP-10 core dump format stores one
  36-bit word of data in five 8-bit frames (8 bit of data plus one bit
  of parity).
</p>

<p>On writes, the 4 low-order bits of the last frame are set to zero.
  On reads, the 4 low-order bits of the last frame are ignored.
</p>

<p>This tape format was supported by both the TM02 and TM03 and is
  supported by the KS10 FPGA.
</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/mt/coredump_format.png">
  <figcaption><b>Figure 106 - MT: Tape Format: PDP-10 Core Dump Format</b></figcaption>
</figure>

<h3>13.7.2 MT: Tape Format: PDP-10 Seven Track Format</h3>

<p>On a 7-track tape transport, the PDP-10 core dump format stores one
  36-bit word of data in six frames where each frame stores a 6 bits of
  data (plus one bit of parity).
</p>

<p>This tape format was only supported by the TM02 tape control unit and
  was only supported when the tape TM02 was attached to a 7-track tape
  transport.
</p>

<p>Because the KS10 FPGA only implements the TM03 tape control and 9 track
  tape transports, this tape format is not supported.
</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/mt/7trk_format.png">
  <figcaption><b>Figure 107 - MT: Tape Format: PDP-10 Seven Track Format</b></figcaption>
</figure>

<h3>13.7.3 MT: Tape Format: PDP-10 ASCII Format</h3>

<p>This format was also called "interchange" depending on the reference
  and was used for ANSI compliant ASCII interchange between the PDP-10 and
  8-bit byte-oriented machines.
</p>

<p>This format stores one 7-bit ASCII "byte" in each frame of the tape.</p>

<p>Bit 35 must be zero to conform to ANSI standards. Bit 35 (in a non-standard
  compliant use) is written into the high-order bit of the last frame of
  each word.
  The other high-order bits are set to zero on write operations.
  When the tape is read, all five high-order bits are ORed, and the result
  is stored in bit 35.
</p>

<p>This format is only supported by the TM02 tape control unit. The KS10
  FPGA only implements the TM03 and therefore this format is not implemented.
</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/mt/ascii_format.png">
  <figcaption><b>Figure 108 - MT: Tape Format: PDP-10 ASCII Format</b></figcaption>
</figure>

<h3>13.7.4 MT: Tape Format: PDP-10 Compatible Format</h3>

<p>This format is also sometimes called "compatibility", "compat",
  "normal", or "eight-bit" format depending on the reference.
</p>

<p>This format is compatible with any machine that reads and writes
  8-bit bytes and I believe generally replaced the PDP-10 ASCII mode
  format described above. The format transfers 32-bit words.
</p>

<p>When a read operation is performed, four 8-bit frames are read into
  each 36-bit word (left justified) with the remaining four low-order
  bits of the word set to zero. When a write operation is performed,
  the 32 high-order bits of the 36-bit word are written into four 8-bit
  frames (plus parity). The four low-order bits are ignored.
</p>

<p>This tape format was supported by both the TM03 and is supported by
  the KS10 FPGA.
</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/mt/compat_format.png">
  <figcaption><b>Figure 109 - MT: Tape Format: PDP-10 Compatible Format</b></figcaption>
</figure>

<h3>13.7.5 MT: Tape Format: PDP-11 Normal Tape Format</h3>

<p>The TM03 formatter used by the PDP-10 also supported the PDP-11.</p>

<p>In PDP-10 applications, this mode is not supported although it
  <em>does</em> raise a Format Error (MTER[FMTE] asserted) when selected.
  The Format Error is tested by DSTUA TST72.
</p>

<p>See MTTC[FMT[3:0]] and MTER[FMTE] bit descriptions.

<h3>13.7.6 MT: Tape Format: PDP-15 Normal Tape</h3>

<p>The TM03 formatter used by the PDP-10 also supported the PDP-15.</p>

<p>In PDP-10 applications, this mode is not supported although it
  <em>does</em> raise a Format Error (MTER[FMTE] asserted) when selected.
  The Format Error is tested by DSTUA TST72.
</p>

<p>See MTTC[FMT[3:0]] and MTER[FMTE] bit descriptions.</p>

<h2>13.8 MT: RH11/TM03/TU45 Status</h2>

<h3>13.8.1 MT: Diagnostic Transcripts</h3>

<p>This section summarizes the results of executing the relevant diagnostic
  programs.
</p>

<h4>13.8.1.1 MT: DSTUA Basic Device Diagnostic Results</h4>

<pre>
DECSYSTEM 2020 RH11-TM02/03-TU45/TU77 BASIC DEVICE DIAGNOSTIC (DSTUA)
VERSION 0.3, SV=0.3, CPU#=2020, MCV=130, MCO=470, HO=0, KASW=003740 000000

TTY SWITCH CONTROL ? - 0,S OR Y &lt;CR&gt; - <b>Y</b>

LH SWITCHES <# OR ?> - <b>0</b>
RH SWITCHES <# OR ?> - <b>400000</b>
SWITCHES = 000000 400000

MEMORY MAP =
FROM     TO          SIZE/K
00000000 03777777       1024

SPECIFY TM (3=TM03,2=TM02,CR WILL TEST ALL ON-LINE DRIVES)

CONFIGURATION:
RH11#  3772440
TM03#0  TU77 #'S:  0

NOTE: ANY TAPES MOUNTED WRITE-ENABLED MAY BE WRITTEN ON.

WHAT TEST (H&lt;CR&gt; FOR HELP): <b>&lt;CR&gt;</b>

BASIC TEST

BASIC TEST PART 1
TST1
TST2

NOW TESTING TM03#0 USING TU77 SLAVE #0 ***********
TST3
TST4
TST5
TST6
TST7
TST10
TST11
TST12
TST13
TST13A
TST13B
TST13C
TST13D
TST13E
</pre>

<h4>13.8.1.2 MT: DSTUB Reliability Diagnostic Results</h4>

<p>The DSTUB diagnostics will run until it finds an EOT.
  I often shorten this test by loading a shorter tape;
  i.e., a tape this is shorter than 2400 feet.
</p>

<pre>
DECSYSTEM 2020 RH11-TM02/03-TU16/TU45/TU77 RELIABILITY DIAGNOSTIC(DSTUB)
VERSION 0.5, SV=0.3, CPU#=2020, MCV=130, MCO=470, HO=0, KASW=003740 000000

TTY SWITCH CONTROL ? - 0,S OR Y &lt;CR&gt; - <b>Y</b>

LH SWITCHES <# OR ?> - <b>0</b>
RH SWITCHES <# OR ?> - <b>400000</b>
SWITCHES = 000000 400000

MEMORY MAP =
FROM     TO          SIZE/K
00000000 03777777       1024

SPECIFY TM (3=TM03,2=TM02,CR WILL TEST ALL ON-LINE DRIVES)

CONFIGURATION:
RH11#  3772440
TM03#0  TU77 #'S:  0
   SN= 0018.


NOTE: ANY TAPES MOUNTED WRITE-ENABLED MAY BE WRITTEN ON.

WHAT TEST (H&lt;CR&gt; FOR HELP):
TYPE NUMBER OF PROGRAM PASSES (DECIMAL) (CR=INFINITE): <b>1</b>
TST2
1600BPI RELIABILITY TEST
TM03/TU77 0/0   SN= 0018.

TST3
800BPI RELIABILITY TEST

CURRENT TEST= 3;  CURRENT BUNCH= 1.;  STATISTICS:

TM03/TU77 0/0 IN 1600BPI MODE
        RECORDS*        SERS*   HERS*   BS/DERS NR OF WDS*
WRITE:  5106.           0.      0.      0.      10238195.
RD FWD: 5104.           0.      0.      0.      10238195.
RD REV: 5104.           0.      0.      0.      10238195.
NO DEAD TRKS

TM03/TU77 0/0 IN NRZI MODE
        RECORDS*        SERS*   HERS*   BS/DERS NR OF WDS*
WRITE:  2585.           0.      0.      0.      5121560.
RD FWD: 2583.           0.      0.      0.      5121560.
RD REV: 2583.           0.      0.      0.      5121560.

SMMON CMD -

</pre>

<h3>13.8.2 MT: Status</h3>

<p>The diagnostic status is summarized below:</p>

<pre>
                                   DIAGNOSTIC                                  Result
------------------------------------------------------------------------------ ------
DECSYSTEM 2020 RH11-TM02/03-TU45/TU77 BASIC DEVICE DIAGNOSTIC (DSTUA)            <span style="color: #ff0000">Fail</span>
DECSYSTEM 2020 RH11-TM02/03-TU16/TU45/TU77 RELIABILITY DIAGNOSTIC (DSTUB)      <span style="color: #00b050">Pass</span>

</pre>

<p>Click on the underlined <span style="color: #00b050"><u>Pass</u></span>/<span style="color: #ff0000"><u>Fail</u></span>
  issues links in the table above for more information regarding status.
</p>

<!--
Copyright 2023 Rob Doyle
SPDX-License-Identifier: GPL-2.0
-->

<h1>14 DZ: Terminal Multiplexer</h1>

<p>The DZ11 is an asynchronous multiplexer that provides an interface
  between the KS10 processor and eight asynchronous serial ports.
  It provides a means to control baud rate, character length,
  number of stop bits, parity, and transmitter/receiver interrupts
  for each of the eight serial ports.
  Lastly, the DZ11 provides some FIFO buffering (DEC called it a SILO)
  so that the KS10 processor did not need to service the DZ11 on every
  character that was received.
</p>

<p>While this implementation of the DZ11 was designed using the
  Programming Manual, Technical Manual, and Users Guide; the schematics
  have subsequently become available.
  The following documenation is available:
  <ul>
    <li><a href="https://vt100.net/mirror/hcps/dz11mm.pdf">DZ11 Maintenance Manual (EK-DZ11-MM-PRE)</a></li>
    <li><a href="http://bitsavers.org/pdf/dec/unibus/EK-DZ110-TM-002_DZ11_Asynchronous_Multiplexer_Technical_Manual_Oct78.pdf">DZ11 Asynchronous Multiplexer Technical Manual (EK-DZ110-TM-002)</a></li>
    <li><a href="http://bitsavers.org/pdf/dec/unibus/EK-DZ110-UG-002_DZ11_Users_Guide_Feb79.pdf">DZ11 Users Guide (EK-OZ110-UG-002)</a></li>
    <li><a href="http://bitsavers.org/pdf/dec/unibus/MP00132-DZ11-A-B-E_Rev_A_1977.pdf">DZ11-A, DZ11-B, DZ11-E Schematic, RS232, Rev A, 1977</a></li>
    <li><a href="http://bitsavers.org/pdf/dec/unibus/MP00253_DZ11-C-D-F_20ma_EngrDrws_197708.pdf">DZ11-C, DZ11-D, DZ11-F Schematic, 20mA, Rev A, 1977</a></li>
    <li><a href="http://bitsavers.org/pdf/dec/unibus/MP00132_DZ11_RevB_Engineering_Drawings_May78.pdf">DZ11-A, DZ11-B, DZ11-E Schematic, RS232, Rev B, 1978</a></li>
  </ul>
</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/dz11.png">
  <figcaption><b>Figure 110 - DZ: DZ11 Block Diagram</b></figcaption>
</figure>

<p>The DZ11 module is fully parameterized for IO Base Address,
  Interrupt Number, Interrupt Vector, and supports the four device
  configuration.
  The DZ11 configuration which is documented in the Appendix B.3
  of the KS10 Technical Manual and is summarized below.
</p>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 80 - DZ: DZ11 Configuration</b></th></tr>
  <thead>
    <col width="200">
    <col width="200">
    <col width="200">
    <col width="200">
    <col width="200">
    <tr>
      <th>Device</th>
      <th>UBA</th>
      <th>Interrupt</th>
      <th>Interrupt<br>Vector</th>
      <th>Base<br>Address</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>DZ11 #1</td>
      <td>UBA 3</td>
      <td>5</td>
      <td>000340 (RX)<br>000344 (TX)</td>
      <td>760010</td>
    </tr>
    <tr align="center">
      <td>DZ11 #2</td>
      <td>UBA 3</td>
      <td>5</td>
      <td>000350 (RX)<br>000354 (TX)</td>
      <td>760020</td>
    </tr>
    <tr align="center">
      <td>DZ11 #3</td>
      <td>UBA 3</td>
      <td>5</td>
      <td>000360 (RX)<br>000364 (TX)</td>
      <td>760030</td>
    </tr>
    <tr align="center">
      <td>DZ11 #4</td>
      <td>UBA 3</td>
      <td>5</td>
      <td>000370 (RX)<br>000374 (TX)</td>
      <td>760040</td>
    </tr>
<!--
    <tr align="center">
      <td>DZ11 #5</td>
      <td>UBA 3</td>
      <td>5</td>
      <td>000??? (RX)<br>000??? (TX)</td>
      <td>760050</td>
    </tr>
    <tr align="center">
      <td>DZ11 #6</td>
      <td>UBA 3</td>
      <td>5</td>
      <td>000??? (RX)<br>000??? (TX)</td>
      <td>760060</td>
    </tr>
    <tr align="center">
      <td>DZ11 #7</td>
      <td>UBA 3</td>
      <td>5</td>
      <td>000??? (RX)<br>000??? (TX)</td>
      <td>760070</td>
    </tr>
    <tr align="center">
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr align="center">
      <td>DZ11 #191</td>
      <td>UBA 3</td>
      <td>5</td>
      <td>000??? (RX)<br>000??? (TX)</td>
      <td>762770</td>
    </tr>
-->
  </tbody>
</table>

<p>The KS10 FPGA currently is only configured for the DZ11 at the 3760010
  IO Base Address.
</p>

<p>Note: Although the manual mentions the IO Addresses, Interrupt, and
  Interrupt Vector shown in the table above; at least the DSDZA
  diagnostic searches for adapters at IO Addresses between 3760010
  and 3762770 - which is consistent with the floating address space.
</p>

<p>Although the DZ11 supports 8 serial interface, the KS10 FPGA IO
  board only provides seven TTY interfaces.
  The other TTY interface is tied-off internally.
  The 8th serial interface is used by the LP20 interface.
</p>

<p>I have been thinking more and more about providing an alternate
  DZ11 design that routes the 8 TTY ports through an Ethernet
  interface.
  The DZ11 has a FIFO for the receive data which would make a clean
  interface between a telnet-like daemon in the console and the
  remainder of the DZ11 hardware.
  Something similar could be implemented for the transmit data.
</p>

<h2>14.1 DZ: DZ11 Register Set</h2>

<p>The KS10 FPGA implementation of the DZ11 attempts to be register
  compatible with the DEC DZ11.
  The register interface is summarized in the following sections.
</p>

<p>A summary of DZ11 registers is shown below:</p>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 81 - DZ: DZ11 Register Summary</b></th></tr>
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="800">
    <tr>
      <th>Register<br>Offset)</th>
      <th>Register<br>Name</th>
      <th>Access</th>
      <th>Register Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>760010</td>
      <td><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/DZ11-Terminal-Multiplexer#dz11-control-and-status-register-csr">CSR</a></td>
      <td>Byte<br>(R/W)</td>
      <td align="left">Control/Status Register</td>
    </tr>
    <tr align="center">
      <td>760012</td>
      <td><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/DZ11-Terminal-Multiplexer#dz11-receiver-buffer-register-rbuf">RBUF</a></td>
      <td>Word<br>(RO)</td>
      <td align="left">Receiver Buffer Register</td>
    </tr>
    <tr align="center">
      <td>760012</td>
      <td><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/DZ11-Terminal-Multiplexer#dz11-line-parameter-register-lpr">LPR</a></td>
      <td>Word<br>(WO)</td>
      <td align="left">Line Parameter Register</td>
    </tr>
    <tr align="center">
      <td>760014</td>
      <td><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/DZ11-Terminal-Multiplexer#dz11-transmit-control-register-tcr">TCR</a></td>
      <td>Byte<br>(R/W)</td>
      <td align="left">Transmit Control Register</td>
    </tr>
    <tr align="center">
      <td>760016</td>
      <td><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/DZ11-Terminal-Multiplexer#dz11-modem-status-register-msr">MSR</a></td>
      <td>Byte<br>(RO)</td>
      <td align="left">Modem Status Register</td>
    </tr>
    <tr align="center">
      <td>760016</td>
      <td><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/DZ11-Terminal-Multiplexer#dz11-transmit-data-register-tdr">TDR</a></td>
      <td>Byte<br>(WO)</td>
      <td align="left">Transmitter Data Register</td>
    </tr>
  </tbody>
</table>

<h3>14.1.1 DZ: Control and Status Register (DZCSR)</h3>

<p>The CSR controls the operation of the DZ11 and provides status
  information such as flags, interrupts, and maintenance.
</p>

<p>The CSR is read/write and can be accessed as bytes or words.</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/dz11/csr.png">
  <figcaption><b>Figure 111 - DZ: Control and Status Register (DZCSR) </b></figcaption>
</figure>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 82 - DZ: Control/Status Register (DZCSR) - IO Address 760010</b></th></tr>
  <thead>
    <col width="51">
    <col width="79">
    <col width="41">
    <col width="855">
    <tr>
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>15</td>
      <td>TRDY</td>
      <td>R</td>
      <td align="left">
        <p>Transmitter Ready</p>
        <p>This bit is set when a line with the LINE ENB bit asserted
          has an empty transmit buffer</p>
        <p>This bit is cleared by:
          <ol>
            <li>Loading Data into the Transmitter Buffer (TDR), or</li>
            <li>Negating the line (TCR[LIN]) associated with CSR[TLINE], or</li>
            <li>Asserting Controller Clear (CSR[CLR]), or</li>
            <li>Asserting IO Bridge Clear (UBACSR[INI]).</li>
          </ol>
        </p>
        <p>When this bit is asserted and transmitter interrupts are
          enabled (CSR[TIE] = 1), a transmitter interrupt is generated.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>14</td>
      <td>TIE</td>
      <td>R/W</td>
      <td align="left">
        <p>Transmitter Interrupt Enable</p>
        <p>Asserting this bit enables transmitter interrupts.</p>
        <p>This bit is set by writing a one.</p>
        <p>This bit is cleared by:
          <ol>
            <li>Writing a zero, or</li>
            <li>Asserting Controller Clear (CSR[CLR]), or</li>
            <li>Asserting IO Bridge Clear (UBACSR[INI]).</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>13</td>
      <td>SA</td>
      <td>R</td>
      <td align="left">
        <p>Silo Alarm</p>
        <p>This bit indicates the Receiver SILO status</p>
        <p>This bit is asserted when the 16th character has been
          written into the receive FIFO.
        </p>
        <p>This bit is cleared by:
          <ol>
            <li>Reading the Receiver Buffer Register (RBUF) or</li>
            <li>Negating the Silo Alarm Enable bit (CSR[SAE]), or</li>
            <li>Asserting Controller Clear (CSR[CLR]), or</li>
            <li>Asserting IO Bridge Clear (UBACSR[INI]).</li>
          </ol>
        </p>
        <p>When this bit is asserted and the Silo Alarm is enabled
          (CSR[SAE] = 1) and receiver interrupts are enabled (CSR[RIE] = 1),
          a receiver interrupt is generated.
        </p>
        <p>Note: The Silo Alarm (SA) is unrelated to the FIFO depth.
          The SA just independently counts characters.
          When the SA flag is asserted, the FIFO must be emptied
          because the SA flag will not be asserted again until
          another 16 characters are written to the FIFO.
          IOW, if you don’t empty the FIFO, the SA will be incorrect.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>12</td>
      <td>SAE</td>
      <td>R/W</td>
      <td align="left">
        <p>SILO Alarm Enable</p>
        <p>This bit enables the SILO Alarm (SA) interrupt.</p>
        <p>This bit is set by writing a one.</p>
        <p>This bit is cleared by:
          <ol>
            <li>Writing a zero, or</li>
            <li>Asserting Controller Clear (CSR[CLR]), or</li>
            <li>Asserting IO Bridge Clear (UBACSR[INI]).</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>11</td>
      <td>-</td>
      <td>R</td>
      <td align="left">
        <p>Reserved</p>
        <p>Writes ignored.</p>
        <p>Read as zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>10-8</td>
      <td>TLINE[2:0]</td>
      <td>R</td>
      <td align="left">
        <p>Transmit Line</p>
        <p>When a transmitter is ready (CSR[TRDY] = 1), these bits
          indicate which of the transmitters can accept a character
          to transmit.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>7</td>
      <td>RDONE</td>
      <td>R</td>
      <td align="left">
        <p>Receiver Done</p>
        <p>This bit is asserted when the Receiver FIFO is not empty.</p>
        <p>When this bit is asserted and the SILO Alarm Interrupt is
          disabled (CSR[SAE] = 0) and receiver interrupts are enabled
          (CSR[RIE] = 1), a receiver interrupt is generated.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>6</td>
      <td>RIE</td>
      <td>R/W</td>
      <td align="left">
        <p>Receiver Interrupt Enable</p>
        <p>This bit enables receiverer interrupts.</p>
        <p>This bit is set by writing a one.</p>
        <p>This bit is cleared by:
          <ol>
            <li>Writing a zero, or</li>
            <li>Asserting Controller Clear (CSR[CLR]), or</li>
            <li>Asserting IO Bridge Clear (UBACSR[INI]).</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>5</td>
      <td>TIE</td>
      <td>R/W</td>
      <td align="left">
        <p>Master Scan Enable</p>
        <p>This bit enables the receiver, transmitter, and FIFO</p>
        <p>This bit is set by writing a one.</p>
        <p>This bit is cleared by:
          <ol>
            <li>Writing a zero, or</li>
            <li>Asserting Controller Clear (CSR[CLR]), or</li>
            <li>Asserting IO Bridge Clear (UBACSR[INI]).</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>4</td>
      <td>CLR</td>
      <td>R/W</td>
      <td align="left">
        <p>Controller Clear</p>
        <p>When asserted, this bit clears the Receiver FIFO,
          all UARTS, and the CSR.
          This triggers a 15µS one-shot in the KS10.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>3</td>
      <td>MAINT</td>
      <td>R/W</td>
      <td align="left">
        <p>When this bit is asserted, the transmitted serial data is
          looped back to the receiver.
        </p>
        <p>This bit is set by writing a one.</p>
        <p>This bit is cleared by:
          <ol>
            <li>Writing a zero, or</li>
            <li>Asserting Controller Clear (CSR[CLR]), or</li>
            <li>Asserting IO Bridge Clear (UBACSR[INI]).</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>2-0</td>
      <td>-</td>
      <td>R</td>
      <td align="left">
        <p>Reserved</p>
        <p>Writes ignored.</p>
        <p>Read as zero.</p>
      </td>
    </tr>
  </tbody>
</table>

<h3>14.1.2 DZ: Receiver Buffer Register (DZRBUF)</h3>

<p>The RBUF contains the received character and receive character
  status bits.
</p>

<p>The RBUF is read/only and should only be accessed as a word.
  The RBUF register is essentially the interface to the receiver
  data FIFO. All of the bits in this register (except DVAL) are
  popped from the receiver data FIFO.
</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/dz11/rbuf.png">
  <figcaption><b>Figure 112 - DZ: Receiver Buffer Register (DZRBUF)</b></figcaption>
</figure>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 83 - DZ: Receiver Buffer Register (DZRBUF) - IO Address 760012</b></th></tr>
  <thead>
    <col width="51">
    <col width="79">
    <col width="41">
    <col width="855">
    <tr>
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>15</td>
      <td>DVAL</td>
      <td>R</td>
      <td align="left">
        <p>Data Valid.</p>
        <p>This bit is asserted when there is valid data at the FIFO output.
          I.e., the FIFO is not empty.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>14</td>
      <td>OVRE</td>
      <td>R</td>
      <td align="left">
        <p>Overrun Error.</p>
        <p>This bit is asserted when a received character has been
          replaced by this received character because the FIFO was full.
        </p>
        <p>The FIFO overwrites the last character when the FIFO is full
          and a character is written.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>13</td>
      <td>FRME</td>
      <td>R</td>
      <td align="left">
        <p>Framing Error.</p>
        <p>Asserted when any stop bits are missing.</p>
      </td>
    </tr>
    <tr align="center">
      <td>12</td>
      <td>PARE</td>
      <td>R</td>
      <td align="left">
        <p>Parity Error.</p>
        <p>Asserted when parity is enabled and the received parity
          is incorrect.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>11</td>
      <td>-</td>
      <td>R</td>
      <td align="left">
        <p>Reserved.</p>
        <p>Always read as zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>10-8</td>
      <td>RXLINE[2:0]</td>
      <td>R</td>
      <td align="left">
        <p>Received line.</p>
        <p>This field indicates the line number of the received
          character.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>7-0</td>
      <td>RXCHAR[7:0]</td>
      <td>R</td>
      <td align="left">Received character.</td>
    </tr>
  </tbody>
</table>

<h3>14.1.3 DZ: Line Parameter Register (DZLPR)</h3>

<p>The LPR controls the UART parameters for the selected UART.</p>

<p>The LPR is write-only and should only be accessed as a word.
  This IO address is shared with the Receiver Buffer Register.
  A lot of the design is constrained by the COM5016 baud rate
  generator and the AY-5-1012 UART chip that was selected for
  the original DZ11.
</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/dz11/lpr.png">
  <figcaption><b>Figure 113 - DZ: Line Parameter Register (DZLPR)</b></figcaption>
</figure>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 84 - DZ: Line Parameter Register (DZLPR) - IO Address 760012</b></th></tr>
  <thead>
    <col width="51">
    <col width="79">
    <col width="41">
    <col width="41">
    <col width="814">
    <tr>
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <td colspan="2"><b>Description</b></td>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>15<br>-<br>13</td>
      <td>-</td>
      <td>W</td>
      <td colspan="2" align="left">
        <p>Reserved</p>
        <p>Writes ignored.</p>
      </td>
    </tr>
    <tr align="center">
      <td>12</td>
      <td>RXEN</td>
      <td>W</td>
      <td colspan="2" align="left">
        <p>Receiver clock enable.</p>
        <p>This enables the UART receiver clock selected by LPR[LINE].</p>
        <p>This bit is set by writing a one.</p>
        <p>This bit is cleared by:
          <ol>
            <li>Writing a zero, or</li>
            <li>Asserting Controller Clear (CSR[CLR]), or</li>
            <li>Asserting IO Bridge Clear (UBACSR[INI]).</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td rowspan="18">11-8</td>
      <td rowspan="18">BAUD[3:0]</td>
      <td rowspan="18">W</td>
      <td colspan="2" align="left">Baud rate selection.</td>
    </tr>
    <tr align="center">
      <td><b>BAUD[3:0]</b></td>
      <td><b>Baud Rate</b></td>
    </tr>
    <tr align="center">
      <td>0000</td>
      <td align="left">50</td>
    </tr>
    <tr align="center">
      <td>0001</td>
      <td align="left">75</td>
    </tr>
    <tr align="center">
      <td>0010</td>
      <td align="left">110</td>
    </tr>
    <tr align="center">
      <td>0011</td>
      <td align="left">134.5</td>
    </tr>
    <tr align="center">
      <td>0100</td>
      <td align="left">150</td>
    </tr>
    <tr align="center">
      <td>0101</td>
      <td align="left">300</td>
    </tr>
    <tr align="center">
      <td>0110</td>
      <td align="left">600</td>
    </tr>
    <tr align="center">
      <td>0111</td>
      <td align="left">1200</td>
    </tr>
    <tr align="center">
      <td>1000</td>
      <td align="left">1800</td>
    </tr>
    <tr align="center">
      <td>1001</td>
      <td align="left">2000</td>
    </tr>
    <tr align="center">
      <td>1010</td>
      <td align="left">2400</td>
    </tr>
    <tr align="center">
      <td>1011</td>
      <td align="left">3600</td>
    </tr>
    <tr align="center">
      <td>1100</td>
      <td align="left">4800</td>
    </tr>
    <tr align="center">
      <td>1101</td>
      <td align="left">7200</td>
    </tr>
    <tr align="center">
      <td>1110</td>
      <td align="left">9600</td>
    </tr>
    <tr align="center">
      <td>1111</td>
      <td align="left">19200</td>
    </tr>
    <tr align="center">
      <td rowspan="6">7-6</td>
      <td rowspan="6">PAR[1:0]</td>
      <td rowspan="6">W</td>
      <td colspan="2" align="left">Parity selection.</td>
    </tr>
    <tr align="center">
      <td><b>PAR[1:0]</b></td>
      <td><b>Parity</b></td>
    </tr>
    <tr align="center">
      <td>00</td>
      <td align="left">No parity</td>
    </tr>
    <tr align="center">
      <td>01</td>
      <td align="left">Odd parity</td>
    </tr>
    <tr align="center">
      <td>10</td>
      <td align="left">No parity</td>
    </tr>
    <tr align="center">
      <td>11</td>
      <td align="left">Even parity</td>
    </tr>
    <tr align="center">
      <td rowspan="4">5</td>
      <td rowspan="4">STOP</td>
      <td rowspan="4">W</td>
      <td colspan="2" align="left">Number of Stop Bits.</td>
    </tr>
    <tr align="center">
      <td><b>Stop</b></td>
      <td><b>Number of Stop Bits.</b></td>
    </tr>
    <tr align="center">
      <td>0</td>
      <td align="left">1 Stop Bit</td>
    </tr>
    <tr align="center">
      <td>1</td>
      <td align="left">2 Stop Bits</td>
    </tr>
    <tr align="center">
      <td rowspan="6">4-3</td>
      <td rowspan="6">LEN[1:0]</td>
      <td rowspan="6">W</td>
      <td colspan="2" align="left">Character Length.</td>
    </tr>
    <tr align="center">
      <td><b>LEN[1:0]</b></td>
      <td><b>Character Length.</b></td>
    </tr>
    <tr align="center">
      <td>00</td>
      <td align="left">5 bits (Baudot)</td>
    </tr>
    <tr align="center">
      <td>01</td>
      <td align="left">6 bits</td>
    </tr>
    <tr align="center">
      <td>10</td>
      <td align="left">7 bits</td>
    </tr>
    <tr align="center">
      <td>11</td>
      <td align="left">8 bits</td>
    </tr>
    <tr align="center">
      <td>2-0</td>
      <td>LINE[2:0]</td>
      <td>R</td>
      <td colspan="2" align="left">Line Number</td>
    </tr>
  </tbody>
</table>

<h3>14.1.4 DZ: Transmit Control Register (DZTCR)</h3>

<p>The upper 8-bits of the TCR control the DTR signals for each line.
  The lower 8-bits of the TCR enable the UART transmitters for each line.
</p>

<p>The TCR is read/write and can be accessed as bytes or words.</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/dz11/tcr.png">
  <figcaption><b>Figure 114 - DZ: Transmit Control Register (DZTCR)</b></figcaption>
</figure>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 85 - DZ: Transmit Control Register (DZTCR) - IO Address 760014</b></th></tr>
  <thead>
    <col width="51">
    <col width="79">
    <col width="41">
    <col width="855">
    <tr>
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>15:8</td>
      <td>DTR[7:0]</td>
      <td>R/W</td>
      <td align="left">
        <p>Data Terminal Ready</p>
        <p>These 8 registers control the state of the Data Terminal
          Ready (DTR) output signal for each of the 8 UARTs.
        </p>
        <p>The DTR bits are asserted by writing ones.</p>
        <p>The DTR bits are negated by:
          <ol>
            <li>Writing zeros, or</li>
            <li>Asserting IO Bridge Clear (UBACSR[INI]).</li>
          </ol>
        </p>
        <p>Note: the DTR signals are implemented but are terminated
          (open) at the FPGA top level. The FPGA interface does not
          include these pins.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>7:0</td>
      <td>LIN[7:0]</td>
      <td>R/W</td>
      <td align="left">
        <p>Line Enable</p>
        <p>These 8 registers control whether or not the associated
          UART transmitter is enabled.
          When enabled, an empty transmitter buffer will trigger a
          transmitter interrupt and/or set the CSR[TRDY] bit.
        </p>
        <p>The LIN bits are asserted by writing ones.</p>
        <p>The LIN bits are negated by:
          <ol>
            <li>Writing zeros, or</li>
            <li>Asserting Controller Clear (CSR[CLR]), or</li>
            <li>Asserting IO Bridge Clear (UBACSR[INI]).</li>
          </ol>
        </p>
      </td>
    </tr>
  </tbody>
</table>

<h3>14.1.5 DZ: Modem Status Register (DZMSR)</h3>

<p>This MSR accepts CO and RI inputs for each of the receiver lines.  This
  register is read-only and the address is shared with the Transmit Data
  Register. The MSR can be accessed as either bytes or words.
</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/dz11/msr.png">
  <figcaption><b>Figure 115 - DZ: Modem Status Register (DZMSR)</b></figcaption>
</figure>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 86 - DZ: Modem Status Register (DZMSR) - IO Address 760016</b></th></tr>
  <thead>
    <col width="51">
    <col width="79">
    <col width="41">
    <col width="855">
    <tr>
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>15:8</td>
      <td>CO[7:0]</td>
      <td>R</td>
      <td align="left">
        <p>Carrier Detect</p>
        <p>These bits reflect the state of the 8 Carrier Detect (CO)
          signals.
        </p>
        <p>Note: these signals are controlled by the DZ11 Console
          Control Register but are otherwise unused.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>7:0</td>
      <td>RI[7:0]</td>
      <td>W</td>
      <td align="left">
        <p>Ring Indication.</p>
        <p>These bits reflect the state of the 8 Ring Indication (RI)
          signals.
        </p>
        <p>Note: these signals are controlled by the DZ11 Console Control
          Register but are otherwise unused.
        </p>
      </td>
    </tr>
  </tbody>
</table>

<h3>14.1.6 DZ: Transmit Data Register (DZTDR)</h3>

<p>Data written to the TDR is transmitted by selected transmitter UART.
  This register is write-only and the address is shared with the
  Modem Status Register.
  The TDR can be accessed as either bytes or words.
</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/dz11/tdr.png">
  <figcaption><b>Figure 116 - DZ: Transmit Data Register (DZTDR)</b></figcaption>
</figure>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 87 - DZ: Transmitter Data Register (DZTDR) - IO Address 760016</b></th></tr>
  <thead>
    <col width="51">
    <col width="79">
    <col width="41">
    <col width="855">
    <tr>
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>15:8</td>
      <td>BRK[7:0]</td>
      <td>W</td>
      <td align="left">
        <p>Break</p>
        <p>The BRK bits are asserted by writing ones.</p>
        <p>The BRK bits are negated by:
          <ol>
            <li>Writing zeros, or</li>
            <li>Asserting Controller Clear (DZCSR[CLR]), or</li>
            <li>Asserting IO Bridge Clear (UBACSR[INI]).</li>
          </ol>
        </p>
        <p>While a BRK bit is set, the associated line transmits
          zeros continuously.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>7:0</td>
      <td>TBUF[7:0]</td>
      <td>W</td>
      <td align="left">
        <p>Transmitter Buffer</p>
        <p>Data written to this register is written to the UART
          transmitter buffer that is selected by CSR[TLINE] register
          bits.
        </p>
      </td>
    </tr>
  </tbody>
</table>

<h2>14.2 DZ: Interrupts</h2>

<p>This section describes the DZ11 Interrupts.</p>

<h3>14.2.1 DZ: Transmitter Interrupt</h3>

<p>A transmitter interrupt occurs when the transmitter interrupt is
  enabled (CSR[TIE] = 1) and the transmitter ready signal (CSR[TRDY])
  transitions to asserted.
</p>

<h3>14.2.2 DZ: Receiver Interrupt</h3>

<p>A receiver interrupt occurs under one of two mutually exclusive
  conditions:
  <ol>
    <li>The SILO Alarm Interrupt is disabled (CSR[SAE] = 0) and the
      receiver done signal (CSR[RDONE]) is asserted, or
    </li>
    <li>The SILO Alarm Interrupt is enabled (CSR[SAE] = 1) and the
      SILO alarm signal (CSR[SA]) is asserted.
    </li>
  </ol>
</p>

<p>If the program then dismisses the receiver interrupt, the DZ11
  will interrupt when another character is available (which may be
  immediately if additional characters were placed in the silo
  while the interrupt was being serviced).
  Alternatively, the interrupt service routine may respond to the
  interrupt by emptying the silo before dismissing the interrupt.
</p>

<h2>14.3 DZ: Status</h2>

<p>The DZ11 is fully implemented, stable, and passes all diagnostics.</p>

<p>Note: The DSDZA diagnostic needs patched to in order to work correctly
  with the KS10 FPGA.
  The DSDZA diagnostic uses instruction-based timing loops for
  timeouts and these timeout need to be modified (increased significantly)
  to work with the faster FPGA implementation.
  Fortunately the delay count is tabularized with one entry for each
  baud rate.
  This table is called "DLYTBL:" and is at location 035650.
</p>

<p>The diagnostic status is summarized below:</p>

<pre>
                           DIAGNOSTIC                            Result
---------------------------------------------------------------- ------
DSDZAB0 DECSYSTEM 2020 DZ11 ASYNC L MUX  . . . . . . . . . . . . <span style="color: #00b050">Pass</span>
</pre>
<!--
Copyright 2023 Rob Doyle
SPDX-License-Identifier: GPL-2.0
-->

<h1>15 LP: LP20 Printer Controller</h1>

<p>The LP20 Line Printer System is a Unibus-based hard-copy line printer
  system. In this implementation, the LP20 interfaces the KS10 FPGA
  IO Bus to a simulated LP26 Line Printer.
  This design is fully register compatible with the DEC LP20 and passes
  all relevant diagnostics. The interface to an external printer is
  via a simple full-duplex RS232 connection. Handshaking uses the XON/XOFF
  protocol.
</p>

<p>The LP20 Verilog implementation is fully parameterized: the base
  IO address and the interrupt vector are controlled by module parameters.
  Several LP20s could be instantiated and attached to the IO Bus Bridge
  (UBA) adapters - however only a single LP20 is currently instantiated
  in the code.
</p>

<p>A summary of LP20 registers is shown below:</p>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 88 - LP: LP20 Register Summary</b></th></tr>
  <thead>
    <col width="80">
    <col width="80">
    <col width="80">
    <col width="80">
    <col width="800">
    <tr>
      <th>IO Addr<br>(Dev 1)</th>
      <th>IO Addr<br>(Dev 2)</th>
      <th>Register<br>Name</th>
      <th>Access</th>
      <th>Register Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>775400</td>
      <td>775420</td>
      <td><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/LP20-Printer-Controller#controlstatus-a-register-csra">CSRA</a></td>
      <td>Byte</td>
      <td align="left">Control/Status A Register</td>
    </tr>
    <tr align="center">
      <td>775402</td>
      <td>775422</td>
      <td><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/LP20-Printer-Controller#controlstatus-b-register-csrb">CSRB</a></td>
      <td>Byte</td>
      <td align="left">Control/Status B Register</td>
    </tr>
    <tr align="center">
      <td>775404</td>
      <td>775424</td>
      <td><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/LP20-Printer-Controller#bus-address-register-bar">BAR</a></td>
      <td>Word</td>
      <td align="left">Bus Address Register</td>
    </tr>
    <tr align="center">
      <td>775406</td>
      <td>775426</td>
      <td><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/LP20-Printer-Controller#byte-count-register-bctr">BCTR</a></td>
      <td>Word</td>
      <td align="left">Byte Count Register</td>
    </tr>
    <tr align="center">
      <td>775410</td>
      <td>775430</td>
      <td><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/LP20-Printer-Controller#page-count-register-pctr">PCTR</a></td>
      <td>Word</td>
      <td align="left">Page Count Register</td>
    </tr>
    <tr align="center">
      <td>775412</td>
      <td>775422</td>
      <td><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/LP20-Printer-Controller#ram-data-register-ramd">RAMD</a></td>
      <td>Word</td>
      <td align="left">Translation RAM Data Register</td>
    </tr>
    <tr align="center">
      <td>775414</td>
      <td>775434</td>
      <td><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/LP20-Printer-Controller#column-counter-register-cctr--character-buffer-register-cbuf">CBUF</a></td>
      <td>Byte</td>
      <td align="left">Character Buffer Register</td>
    </tr>
    <tr align="center">
      <td>775415</td>
      <td>775435</td>
      <td><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/LP20-Printer-Controller#column-counter-register-cctr--character-buffer-register-cbuf">CCTR</a></td>
      <td>Byte</td>
      <td align="left">Column Counter Register</td>
    </tr>
    <tr align="center">
      <td>775416</td>
      <td>775426</td>
      <td><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/LP20-Printer-Controller#checksum-register-cksm--printer-data-register-pdat">PDAT</a></td>
      <td>Byte</td>
      <td align="left">Printer Data Register</td>
    </tr>
    <tr align="center">
      <td>775417</td>
      <td>775437</td>
      <td><a href="https://github.com/KS10FPGA/KS10FPGA/wiki/LP20-Printer-Controller#checksum-register-cksm--printer-data-register-pdat">CKSM</a></td>
      <td>Byte</td>
      <td align="left">Checksum Register</td>
    </tr>
  </tbody>
</table>

<h2>15.1 LP: LP20 Registers</h2>

<p>This section provides programming and implementation details of the
  LP20 registers.
</p>

<h3>15.1.1 LP: Control/Status A Register (LPCSRA)</h3>

<p>The Control/Status A Register provide general printer control
  and status and is both byte and word addressable.
</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/lp20/csra_reg_def.png">
  <figcaption><b>Figure 117 - LP: Control/Status Register A (LPCSRA)</b></figcaption>
</figure>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 89 - LP: Control/Status A Register (LPCSRA) - IO Address 775400</b></th></tr>
  <thead>
    <col width="51">
    <col width="79">
    <col width="41">
    <col width="41">
    <col width="814">
    <tr>
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <th colspan="2">Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>15</td>
      <td>ERR</td>
      <td>R</td>
      <td colspan="2" align="left">
        <p>Composite Error</p>
        <p>ERR is set when any of the following transition to
          active:</p>
        <ol>
          <li>Memory Parity Error (CSRB[MPE]), or</li>
          <li>RAM Parity Error (CSRB[RPE]), or</li>
          <li>Line Printer Parity Error (CSRB[LPE]), or</li>
          <li>Unibus Time-out Error (CSRB[MTE]), or</li>
          <li>Demand time-out Error (CSRB[DTE]), or</li>
          <li>Printer Offline (CSRB[OFFL]), or</li>
          <li>DAVFU Not Ready (CSRB[DVOF]), or</li>
          <li>Go Error (CSRB[GOE]).</li>
        </ol>
        <p>ERR is cleared by:</p>
        <ol>
          <li>Asserting <em>Error Clear</em> (CSRA[ECLR] = '1'), or</li>
          <li>Asserting <em>Controller Clear</em> (CSRA[INIT] = '1'), or</li>
          <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1').</li>
        </ol>
        <p>Writes ignored.</p>
      </td>
    </tr>
    <tr align="center">
      <td>14</td>
      <td>PCZ</td>
      <td>R</td>
      <td colspan="2" align="left">
        <p>Page Counter Zero.</p>
        <p>PCZ is set when the Page Counter is decremented to zero.</p>
        <p>PCZ is cleared by:</p>
        <ol>
          <li>Writing to the Page Count Register, or</li>
          <li>Asserting <em>Controller Clear</em> (CSRA[INIT] = '1'), or</li>
          <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1').</li>
        </ol>
        <p>Writes ignored</p></td>
    </tr>
    <tr align="center">
      <td>13</td>
      <td>UNDC</td>
      <td>R</td>
      <td colspan="2" align="left">
        <p>Undefined Character</p>
        <p>UNDC set when:</p>
        <ol>
          <li>Mode is Load RAM Mode (CSRA[MODE] = 3), and</li>
          <li>DMA read occurs, and</li>
          <li>One or more of the following conditions exists:</li>
          <ol type="a">
            <li>The output of the Translation RAM indicates Interrupt
              asserted (RAMD[INT] = '1') and Translate negated
              (RAMD[TRANS]  = '0'), or
            </li>
            <li>The output of the Translation RAM indicates Interrupt
              asserted (RAMD[INT] = '1') and Delimiter Hold asserted
              (CSRA[DHLD] = '1') and Translate asserted
              (RAMD[TRANS] = '1').
            </li>
          </ol>
        </ol>
        <p>UNDC cleared by issuing a Go Command (CSRA[GO] = '1').</p>
        <p>Writes ignored.</p>
      </td>
    </tr>
    <tr align="center">
      <td>12</td>
      <td>VFURDY</td>
      <td>R</td>
      <td colspan="2" align="left">
        <p>Direct Access Vertical Format Unit  (DAVFU) Ready</p>
        <p>VFURDY is asserted when the DAVFU is loaded properly and
          is ready to use. The VFU is physically located in the
          printer.
        </p>
        <p>VFURDY is set when:</p>
        <ol>
          <li>The printer is configured to use an Optical Vertical
            Format Unit (CSRB[OVFU] = '1'), or
          </li>
          <li>The printer is configured for a DAVFU and a START
            character, at least one data word (two bytes of DMA), and
            a STOP character is written to the DAVFU.
          </li>
        </ol>
        <p>VFURDY is cleared when:</p>
        <ol>
          <li>The LP20 is configured to load the DAVFU
            (CSRA[MODE] = 2) and a START character is written to the
            DAVFU with no corresponding STOP character, or
          </li>
          <li>The LP20 is configured to load the DAVFU
            (CSRA[MODE] = 2) and a START character is written to the
            DAVFU followed immediately by a STOP character (no data),
            or
          </li>
          <li>The LP20 is configured to load the DAVFU
            (CSRA[MODE] = 2) and a STOP character is written to the
            DAVFU which is not preceded by a START character.
          </li>
          <li>The LP20 is configured to load the DAVFU
            (CSRA[MODE] = 2) and a START character is written to the
            DAVFU and the DMA completes without transmitting a STOP
            character, or
          </li>
          <li>The printer's VFU overruns the end of the DAVFU or OVFU
            tape.
          </li>
          <li>The printer is re-configured from an Optical Vertical
            Format Unit to a DAVFU.
          </li>
        </ol>
        <p>The selection between an Optical Vertical Format Unit (OVFU)
          and Direct Access Vertical Format Unit (DAVFU) is controlled
          by the OVFU Field in the LP20 Console Control Register (LPCCR)
          (LPCCR{OVFU]). Therefore the Console Processor can select
          between the two types of printers. The DAVFU is physically
          located in the printer; therefore, resetting the LP20 does
          not reset the DAVFU.
        </p>
        <p>Writes ignored.</p>
      </td>
    </tr>
    <tr align="center">
      <td>11</td>
      <td>ONLINE</td>
      <td>R</td>
      <td colspan="2" align="left">
        <p>Online</p>
        <p>This bit indicates the printer online/offline status.</p>
        <p>ONLINE is set when the Console Processor manually commands
          the printer to be online by writing a '1' to the LPCCR[ONLINE]
          bit in the LP20 Console Control Register.
        </p>
        <p>ONLINE is cleared when:</p>
        <ol>
          <li>The Console Processor manually commands the printer to
            be offline by writing a '0' to the LPCCR[ONLINE] bit in
            the LP20 Console Control Register, or
          </li>
          <li>Any error programming the DAVFU. Specifically:</li>
          <ol type="a">
            <li>Writing more than 144 words (288 bytes) to the DAVFU,
              or
            </li>
            <li>Writing an odd number of bytes to the DAVFU.</li>
            <li>The printer's VFU overruns the end of the OVFU tape
              or the end of the DAVFU.
            </li>
          </ol>
        </ol>
        <p>Writes ignored.</p>
      </td>
    </tr>
    <tr align="center">
      <td>10</td>
      <td>DHLD</td>
      <td>R/W</td>
      <td colspan="2" align="left">
        <p>Delimiter Hold</p>
        <p>DHLD is set when the last received character was a
          Delimiter.
        </p>
        <p>DHLD is set under the following conditions:</p>
        <ol>
          <li>Writing a one to DHLD, or</li>
          <li>Set during a DMA read cycle as follows:</li>
          <ol type="a">
            <li>DMA read cycle, and</li>
            <li>The Mode is Print Mode (CSRA[MODE] = '0') or
              the Mode is Test Mode (CSRA[MODE] = '1'), and
            </li>
            <li>A Composite Error condition is not present
              (CSRA[ERR] = '0'), and
            </li>
            <li>The Delimiter Bit in the Translation RAM is set
              (RAMD[DEL] = '1').
            </li>
          </ol>
        </ol>
        <p>DHLD is cleared when:</p>
        <ol>
          <li>Writing a zero to it, or</li>
          <li>Asserting <em>Controller Clear</em> (CSRA[INIT] = '1'), or</li>
          <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1').</li>
        </ol>
      </td>
    </tr>
    <tr align="center">
      <td>9</td>
      <td>ECLR</td>
      <td>W</td>
      <td colspan="2" align="left">
        <p>Error Clear</p>
        <p>Asserting ECLR clears the following status bits:</p>
        <ol>
          <li>Composite Error (CSRA[ECLR]), and</li>
          <li>Go Bit (CSRA[GO])</li>
          <li>Memory Parity Error (CSRB[MPE])</li>
          <li>RAM Parity Error (CSRB[RPE])</li>
          <li> IO Bus Timeout Error (CSRB[MSYN])</li>
          <li>Go Error (CSRB[GOE])</li>
        </ol>
        <p>This bit is always read as zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>8</td>
      <td>INIT</td>
      <td>W</td>
      <td colspan="2" align="left">
        <p>Controller Clear.</p>
        <p>Asserting this bit does the following:</p>
        <ol>
          <li>Resets the Base Address Register (BAR) to zero,</li>
          <li>Resets the Column Counter Register (CCTR) to zero,</li>
          <li>Resets the Byte Counter Register (BCTR) to zero,</li>
          <li>Reset the Page Counter Register (PCTR) to zero,</li>
          <li>Clears the <em>Delimiter Hold</em> (CSRA[DHLD]),</li>
          <li>Clears the <em>Interrupt Enable</em> (CSRA[IE])</li>
          <li>Clears the <em>Mode</em> (CSRA[MODE[3:2])</li>
          <li>Clears the <em>Parity Test</em> (CSRA[PAR])</li>
          <li>Clears the <em>Go Bit</em> (CSRA[GO])</li>
          <li>Sets the <em>Done Status</em> (CSRB[DONE])</li>
          <li>Clears the <em>Test Mode</em> (CSRB[TEST[10:8])</li>
        </ol>
        <p>Setting this bit does not alter the Checksum Register
          (LPCKSM), the Character Buffer Register (LPCBUF), the
          Translation RAM, or the Translation RAM Address.
        </p>
        <p>This bit is always read as zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>7</td>
      <td>DONE</td>
      <td>R</td>
      <td colspan="2" align="left">
        <p>Done</p>
        <p>This bit indicates the status of the DMA controller.</p>
        <p>This bit is set when:</p>
        <ol>
          <li>Byte Counter is incremented to zero, or</li>
          <li>Asserting <em>Controller Clear</em> (CSRA[INIT] = '1'), or</li>
          <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1').</li>
        </ol>
        <p>This bit is cleared when the Byte Counter is written.</p>
        <p>Writes are ignored.</p>
      </td>
    </tr>
    <tr align="center">
      <td>6</td>
      <td>IE</td>
      <td>R/W</td>
      <td colspan="2" align="left">
        <p>Interrupt Enable</p>
        <p>These bits are set by writing to this register.</p>
        <p>These bits are cleared by:</p>
        <ol>
          <li>Writing to this register, or</li>
          <li>Asserting <em>Controller Clear</em> (CSRA[INIT] = '1'), or</li>
          <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1').</li>
        </ol>
        <p>When this bit is asserted, the following conditions will
          cause an interrupt:
        </p>
        <ol>
          <li>Composite Error (CSRA[ERR] = '1'), or</li>
          <li>Page Zero (CSRA[PCZ] = '1'), or</li>
          <li>Undefined Characters (CSRA[UNDC] = '1'), or</li>
          <li>The DMA completes (CSRA[DONE] = '1').</li>
          <li>DAVFU Ready (CSRA[DVON]) changes state, or</li>
          <li>On-line (CSRA[ONLINE]) changes state.</li>
        </ol>
      </td>
    </tr>
    <tr align="center">
      <td>5-4</td>
      <td>ADDR</td>
      <td>R/W</td>
      <td colspan="2" align="left">
        <p>Bus Address Extension [17:16]</p>
        <p>These bits are set by writing to this register.</p>
        <p>These bits are cleared by:</p>
        <ol>
          <li>Writing to this register, or</li>
          <li>Asserting <em>Controller Clear</em> (CSRA[INIT] = '1'), or</li>
          <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1').</li>
        </ol>
      </td>
    </tr>
    <tr align="center">
      <td rowspan="5">3-2</td>
      <td rowspan="5">MODE</td>
      <td rowspan="5">R/W</td>
      <td colspan="2" align="left">
        <p>Mode</p>
        <p>These bits are set by writing to this register.</p>
        <p>These bits are cleared by:</p>
        <ol>
          <li>Writing to this register, or</li>
          <li>Asserting <em>Controller Clear</em> (CSRA[INIT] = '1'), or</li>
          <li>Asserting IO <em>Bridge Clear</em> (UBACSR[INI] = '1').</li>
        </ol>
        <p>The LP20 Modes are:</p>
      </td>
    </tr>
    <tr align="center">
      <td>0</td>
      <td align="left">
        <p>Print Mode<p>
        <p>This mode allows data to be printed via DMA.</p>
      </td>
    </tr>
    <tr align="center">
      <td>1</td>
      <td align="left">
        <p>Test Mode</p>
        <p>This mode allows data to be printed via DMA. Except it is
          never printed.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>2</td>
      <td align="left">
        <p>Load DAVFU Mode</p>
        <p>This mode allows the DAVFU to be loaded via DMA.</p>
      </td>
    </tr>
    <tr align="center">
      <td>3</td>
      <td align="left">
        <p>Load RAM Mode</p>
        <p>This mode allows the translation RAM to be loaded via DMA.</p>
      </td>
    </tr>
    <tr align="center">
      <td>1</td>
      <td>PAR</td>
      <td>R/W</td>
      <td colspan="2" align="left">
        <p>Parity Test Enable</p>
        <p>When asserted, this bit enables the following parity errors
          to be reported as errors, otherwise they are ignored.
        </p>
        <ol>
          <li>Translation RAM Parity Errors, and</li>
          <li>Line Printer Parity Errors, and</li>
          <li>Memory Parity Errors.</li>
        </ol>
        <p>This bit is set by writing one to this register.</p>
        <p>This bit is cleared by:</p>
        <ol>
          <li>Writing zero to this register, or</li>
          <li>Asserting <em>Controller Clear</em> (CSRA[INIT] = '1'), or</li>
          <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1').</li>
        </ol>
      </td>
    </tr>
    <tr align="center">
      <td>0</td>
      <td>GO</td>
      <td>R/W</td>
      <td colspan="2" align="left">
        <p>GO</p>
        <p>This bit starts a DMA transfer from KS10 memory to the LP20.</p>
        <p>This bit is set and DMA will start when:</p>
        <ol>
          <li>Writing one to this register, and</li>
          <li>Composite Error (CSRA[ERR]) is not asserted.</li>
        </ol>
        <p>This bit is cleared and DMA will stop when:</p>
        <ol>
          <li>Writing zero to this register, or</li>
          <li>The Byte Counter increments to zero (CSRA[DONE] = '1'),
            or
          </li>
          <li>The Page Counter decrements to zero (CSRA[PGZ] = '1'),
            or
          </li>
          <li>An Undefined Character (CSRA[UNDC]).</li>
        </ol>
        <p>If an Composite Error (CSRA[ERR]) condition exists at the
          time this command is issued:</p>
        <ol>
          <li>the DMA operation will not start, and</li>
          <li>the GO Error indication (CSRB[GOE]) will be indicated.</li>
        </ol>
        <p>Note: CSRA[GO] must be asserted after all of the other bits
          in CSRA are set to the desired state. Changing the register
          contents simultaneously with setting the GO bit can result
          in undefined behavior.
        </p>
      </td>
    </tr>
  </tbody>
</table>

<h3>15.1.2 LP: Control/Status B Register (LPCSRB)</h3>

<p>The Control/Status B Register provide general printer control and
  status and is both byte and word addressable.
</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/lp20/csrb_reg_def.png">
  <figcaption><b>Figure 118 - LP: Control/Status Register B (LPCSRB)</b></figcaption>
</figure>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 90 - LP: Control/Status B Register (LPCSRB) - IO Address 775402</b></th></tr>
  <thead>
    <col width="51">
    <col width="79">
    <col width="41">
    <col width="41">
    <col width="814">
    <tr align="center">
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <th colspan="2">Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>15</td>
      <td>VAL</td>
      <td>R</td>
      <td colspan="2" align="left">
        <p>Valid Data</p>
        <p>This bit toggles with each character that is sent to the
          printer.
        </p>
        <p>This bit is held clear when DMA is not active (CSRA[GO] = '0').</p>
        <p>This bit toggles when DMA is active and a character is sent to
          the printer.
        </p>
        <p>Always read as zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>14</td>
      <td>-</td>
      <td>R</td>
      <td colspan="2" align="left">
        <p>Reserved</p>
        <p>Writes ignored.</p>
        <p>Always read as zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>13</td>
      <td>NRDY</td>
      <td>R</td>
      <td colspan="2" align="left">
        <p>Printer Not Ready</p>
        <p>This bit is negated when:</p>
        <ol>
          <li>Power and DC voltage are up, and</li>
          <li>All interlocks are closed, and</li>
          <li>Paper has been loaded, and</li>
          <li>No printer faults are present, and</li>
          <li>The alarm indicator is off.</li>
        </ol>
        <p>This is not implemented. The printer is always ready and this
          bit is always read as zero.
        </p>
        <p>Writes are ignored.</p>
      </td>
    </tr>
    <tr align="center">
      <td>12</td>
      <td>DPAR</td>
      <td>R</td>
      <td colspan="2" align="left">
        <p>LPT Data Parity</p>
        <p>This bit reflects the printer data parity as sent to the printer.
          The printer expects odd parity; therefore, if the data has an even
          number of bits set to '1', the parity (reflected in the CSRB[DPAR]
          bit) will be '1'
        </p>
        <p>The parity is inverted in LPT Parity Test Mode (CSRB[TEST] == 5).
          This is used to test the parity.
        </p>
        <p>Writes ignored.</p>
      </td>
    </tr>
    <tr align="center">
      <td>11</td>
      <td>OVFU</td>
      <td>R</td>
      <td colspan="2" align="left">
        <p>Optical Vertical Format Unit</p>
        <p>This OVFU bit is asserted when an Optical Vertical Format Unit
          is installed.
        </p>
        <p>This bit reflects the LPCCR[OVFU] configuration parameter of
          the LP20 Console Control Register (LPCCR).
        </p>
        <p>Writes are ignored.</p>
      </td>
    </tr>
    <tr align="center">
      <td rowspan="9"><p>10-8</td>
      <td rowspan="9"><p>TEST</td>
      <td rowspan="9">R/W</td>
      <td colspan="2" align="left">
        <p>Test Mode</p>
        <p>When the LP20 is configured to be in Test Mode
          (CSRA[MODE] == '1'), these bits control which test is to be
          performed.
        </p>
        <p>In any of the tests modes, characters are not sent to the
          printer.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>0</td>
      <td align="left">
        <b>Normal operation</b>
        <p>No test modes are enabled.</p>
      </td>
    </tr>
    <tr align="center">
      <td>1</td>
      <td align="left">
        <b>DEM Time Test</b>
        <p>The Demand Timeout Test Mode tests handshaking between
          the LP20 and the printer.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>2</td>
      <td align="left">
        <b>SSYN Time Test</b>
        <p>The SSYN Timeout Test Mode tests the Unibus DMA.</p>
      </td>
    </tr>
    <tr align="center">
      <td>3</td>
      <td align="left">
        <b>RAM Parity Test</b>
        <p>
          The RAM Parity Mode tests the parity hardware of the
          printer RAM.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>4</td>
      <td align="left">
        <b>Memory Parity Test</b>
        <p>The Memory Parity Mode tests the parity of data passing
          between the IO Bus Bridge and the LP20.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>5</td>
      <td align="left">
        <b>LPT Parity Test</b>
        <p>The LPT Parity Mode tests the parity of data passing
          between the LP20 and the LPT.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>6</td>
      <td align="left">
        <b>Page Counter Test</b>
        <p>The Page Counter Test Mode allows the Page Counter
          hardware to be tested.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>7</td>
      <td align="left">
        <b>Not used</b>
        <p>Does nothing.</p>
      </td>
    </tr>
    <tr align="center">
      <td>7</td>
      <td>OFFLINE</td>
      <td>R</td>
      <td colspan="2" align="left">
        <p>Offline</p>
        <p>This bit reflects the negation of the Online status
          (CSRA[ONLINE]). Refer there for a description of this bit.
        </p>
        <p>Writes are ignored.</p>
      </td>
    </tr>
    <tr align="center">
      <td>6</td>
      <td>VFUE</td>
      <td>R</td>
      <td colspan="2" align="left">
        <p>DAVFU Error</p>
        <p>This is the negation of the Direct Access Vertical Format Unit
          (DAVFU) Ready (CSRA[VFURDY]).
        </p>
        <p>Refer there for a description of this bit.</p>
        <p>Writes are ignored.</p>
      </td>
    </tr>
    <tr align="center">
      <td>5</td>
      <td>LPE</td>
      <td>R</td>
      <td colspan="2" align="left">
        <p>Line Printer Parity Error</p>
        <p>This bit would normally indicate parity error when transferring
          data to the line printer. Line printer parity is not implemented
          in the KS10 FPGA however this is implemented as required to pass
          the diagnostic tests.
        </p>
        <p>LPE is set when:</p>
        <ol>
          <li>The controller is in LPT Parity Test Mode (CSRB[TEST] = 5),
            and
          </li>
          <li>DMA Data is written to the printer, and</li>
          <li>Parity Test is enabled (CSRA[PAR] = '1')</li>
        </ol>
        <p>LPE is cleared when:</p>
        <ol>
          <li>Parity Test is disabled (CSRA[PAR] = '0') or</li>
          <li>The controller is no longer in LPT Parity Test Mode
            (CSRB[TEST] !=5) and DMA Data is written to the printer.
          </li>
        </ol>
        <p>LPE is <b>NOT</b> cleared by:</p>
        <ol>
          <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or</li>
          <li>Asserting <em>Controller Clear</em> (CSRA[INIT] = '1'), or</li>
          <li>Asserting <em>Error Clear</em> (CSRA[ECLR] = '1').
        </ol>
        <p>Writes are ignored.</p>
      </td>
    </tr>
    <tr align="center">
      <td>4</td>
      <td>MPE</td>
      <td>R</td>
      <td colspan="2" align="left">
        <p>Memory Parity Error</p>
        <p>This bit would normally indicate a memory parity error during
          a DMA operation. Memory parity is not implemented in the KS10
          FPGA but this is implemented as required to pass the diagnostic
          tests.
        </p>
        <p>MPE is set when:</p>
        <ol>
          <li>Parity Tests are enabled (CSRA[PAR] = '1'), and</li>
          <li>The Mode is set to Load RAM Mode (CSRA[MODE] = 3), and</li>
          <li>The Selected Test is Memory Parity Test (CSRB[TEST] = 4),
            and
          </li>
          <li>A DMA cycle is issued (CSRA[GO] = '1') which accesses
            memory.
          </li>
        </ol>
        <p>MPE is cleared by:</p>
        <ol>
          <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or</li>
          <li>Asserting <em>Controller Clear</em> (CSRA[INIT] = '1'), or</li>
          <li>Asserting <em>Error Clear</em> (CSRA[ECLR] = '1').</li>
        </ol>
        <p>Writes are ignored.</p>
      </td>
    </tr>
    <tr align="center">
      <td>3</td>
      <td>RPE</td>
      <td>R</td>
      <td colspan="2" align="left">
        <p>RAM Parity Error</p>
        <p>This bit indicates a parity failure of the Translation RAM.</p>
        <p>The parity stored in the Translation RAM is inverted by setting
          the Test Mode to RAM Parity (CSRB[TEST] = 3). Similarly, the
          parity read from the Translation RAM is inverted by setting the
          Test Mode to RAM Parity (CSRB[TEST] = 3). Errors only occur when
          the data is written and read with a different state of the RAM
          Parity Test Mode.
        </p>
        <p>RPE is set when:</p>
        <ol>
          <li>Parity Test are enabled (CSRA[PAR] = '1') , and</li>
          <li>Not in Load DAVFU Mode (CSRA[MODE] != 2), and</li>
          <li>Enabling Parity Test (CSRA[PAR] = '1') , and</li>
          <li>Reading RAM data which was stored with inverted parity.
            This occurs when the data is written with the RAM Test mode
            in one state and is read with the RAM Test mode in the
            other state.
          </li>
        </ol>
        <p>RPE is cleared by:</p>
        <ol>
          <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or</li>
          <li>Asserting <em>Controller Clear</em> (CSRA[INIT] = '1'), or</li>
          <li>Asserting <em>Error Clear</em> (CSRA[ECLR] = '1').</li>
        </ol>
        <p>Writes are ignored.</p>
      </td>
    </tr>
    <tr align="center">
      <td>2</td>
      <td>MSYN</td>
      <td>R</td>
      <td colspan="2" align="left">
        <p>IO Bus Time-out Error</p>
        <p>This bit is set if the LP20 issues a bus request that is not
          acknowledged.
        </p>
        <p>MSYN is set by:</p>
        <ol>
          <li>Enabling Parity Test (CSRA[PAR] = '1') , and</li>
          <li>Enabling Test Mode (CSRA[MODE] = 2), and</li>
          <li>Setting the Test to MSYN Time Test (CSRB[TEST] = 2), and</li>
          <li>Asserting DMA operation (CSRA[GO] = '1')</li>
        </ol>
        <p>MSYN is cleared by:</p>
        <ol>
          <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or</li>
          <li>Asserting <em>Controller Clear</em> (CSRA[INIT] = '1'), or</li>
          <li>Asserting <em>Error Clear</em> (CSRA[ECLR] = '1').</li>
        </ol>
        <p>Writes are ignored.</p>
      </td>
    </tr>
    <tr align="center">
      <td>1</td>
      <td>DTE</td>
      <td>R</td>
      <td colspan="2" align="left">
        <p>Demand Timeout Error</p>
        <p>This bit would normally indicate a handshaking timeout issue
          between the LP20 and the printer. This interface is not
          implemented in the KS10 FPGA.
        </p>
        <p>DTE set by:</p>
        <ol>
          <li>Enabling Test Mode (CSRA[MODE] = 2), and</li>
          <li>Setting the Test to Demand Time Test (CSRB[TEST] = '1')</li>
        </ol>
        <p>DTE is cleared by:</p>
        <ol>
          <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or</li>
          <li>Asserting <em>Controller Clear</em> (CSRA[INIT] = '1'), or</li>
          <li>Asserting <em>Error Clear</em> (CSRA[ECLR] = '1').</li>
        </ol>
        <p>Writes are ignored.</p>
      </td>
    </tr>
    <tr align="center">
      <td rowspan="2"><p>0</td>
      <td rowspan="2"><p>GOE</td>
      <td>R</td>
      <td colspan="2" align="left">
        <p>GO Error</p>
        <p>GOE is set when an Composite Error (CSRA[ERR]) is present
          and a GO Command (CSRA[GO]) is issued.
        </p>
        <p>GOE is cleared by:</p>
        <ol>
          <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'), or</li>
          <li>Asserting <em>Controller Clear</em> (CSRA[INIT] = '1'), or</li>
          <li>Asserting <em>Error Clear</em> (CSRA[ECLR] = '1').</li>
        </ol>
        <p>The Go Error Indication is read-only.</p>
      </td>
    </tr>
    <tr align="center">
      <td>W</td>
      <td colspan="2" align="left">
        <p>Page Decrement</p>
        <p>This is unrelated to the Go Error status described above: when
          the LP20 is in Page Counter Test Mode ((CSRA[MODE] = '1') and
          (CSRB[TEST] = 6)), asserting this bit will decrement the Page
          Counter in the Page Count Register.
        </p>
        <p>This magic test mode is write-only.</p>
      </td>
    </tr>
  </tbody>
</table>

<h3>15.1.3 LP: Bus Address Register (LPBAR)</h3>

<p>The Bus Address Register provides the virtual address of the DMA data.
  This virtual address is translated to a physical address by the
  IO Bus Bridge (UBA).
</p>

<p>The Bus Address Register is word addressable only.</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/lp20/bar_reg_def.png">
  <figcaption><b>Figure 119 - LP: Bus Address Register (LPBAR)</b></figcaption>
</figure>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 91 - LP: Bus Address Register (LPBAR) - IO Address 775404</b></th></tr>
  <thead>
    <col width="51">
    <col width="79">
    <col width="41">
    <col width="855">
    <tr align="center">
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>15:0</td>
      <td>ADDR</td>
      <td>R/W</td>
      <td colspan="2" align="left">
        <p>Bus Address</p>
        <p>This register is modified by a program write.</p>
        <p>This register is incremented in DMA mode after DMA transaction.</p>
        <p>This register is cleared by:</p>
        <ol>
          <li>Asserting <em>Controller Clear</em> (CSRA[INIT] = '1'), or</li>
          <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1').</li>
        </ol>
      </td>
    </tr>
  </tbody>
</table>

<h3>15.1.4 LP: Byte Count Register (LPBCTR)</h3>

<p>The Byte Count Register controls the length of a DMA operation.
  The twos-complement of the number of bytes to load is written
  into the BCTR.
  Each DMA cycle increments the BCTR. When the BCTR increments to
  zero, the DMA operation is complete.
</p>

<p>The Byte Count Register is word addressable only.</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/lp20/bctr_reg_def.png">
  <figcaption><b>Figure 120 - LP: Byte Count Register (LPBCTR)</b></figcaption>
</figure>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 92 - LP: Byte Count Register (LPBCTR) - IO Address 775406</b></th></tr>
  <thead>
    <col width="51">
    <col width="79">
    <col width="41">
    <col width="855">
    <tr align="center">
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>15:12</td>
      <td>-</td>
      <td>R</td>
      <td align="left">Reserved</td>
    </tr>
    <tr align="center">
      <td>11:0</td>
      <td>COUNT</td>
      <td>R/W</td>
      <td align="left">Byte Counter</td>
    </tr>
  </tbody>
</table>

<h3>15.1.5 LP: Page Count Register (LPPCTR)</h3>

<p>The Page Count is loaded with a prescribed number of pages –
  presumably the number of pages in a box of fan-fold paper.
  As each page is printed, the PCTR is decremented.
  When the PCTR is decremented to zero, the Page Count Zero (CSRA[PCZ])
  bit is asserted and an interrupt is generated.
  Again, presumably to wake up the operator and change the paper.
</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/lp20/pctr_reg_def.png">
  <figcaption><b>Figure 121 - LP: Page Count Register (LPPCTR)</b></figcaption>
</figure>

<p>The Page Count Register is word addressable only.</p>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 93 - LP: Page Count Register (LPPCTR) - IO Address 775410</b></th></tr>
  <thead>
    <col width="51">
    <col width="79">
    <col width="41">
    <col width="855">
    <tr>
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>15:12</td>
      <td>-</td>
      <td>R</td>
      <td align="left">Reserved</td>
    </tr>
    <tr align="center">
      <td>11:0</td>
      <td>COUNT</td>
      <td>R/W</td>
      <td align="left">Page Counter</td>
    </tr>
  </tbody>
</table>

<h3>15.1.6 LP: RAM Data Register (LPRAMD)</h3>

<p>Data characters for the Translation RAM are written to the
  RAM Data Register.
</p>

<p>The RAM Data Register is word addressable only.</p>

<p>The RAM Address Register is modified under the following conditions:</p>
<ol>
  <li>Cleared by issuing a Go Command (CSRA[GO] = '1') in Load RAM Mode
    (CSRA[MODE] = 3), or
  </li>
  <li>Cleared by issuing a Controller Clear (CSRA[INIT] = '1'), or</li>
  <li>Cleared by issuing an IO Bridge Clear (UBACSR[INI] = '1'), or</li>
  <li>Modified by a write to the CBUF register, or</li>
  <li>Modified by a DMA write in Print Mode (CSRA[MODE] = '0'), or</li>
  <li>Modified by a DMA write in Test Mode (CSRA[MODE] = '1'), or</li>
  <li>Incremented in Load RAM Mode (CSRA[MODE] = 3) after each DMA
    transaction.
  </li>
</ol>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/lp20/ramd_reg_def.png">
  <figcaption><b>Figure 122 - LP: RAM Data Register (LPRAMD)</b></figcaption>
</figure>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 94 - LP: RAM Data Register (LPRAMD) - IO Address 775412</b></th></tr>
  <thead>
    <col width="51">
    <col width="79">
    <col width="41">
    <col width="855">
    <tr>
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>15:13</td>
      <td>-</td>
      <td>R</td>
      <td align="left">Reserved</td>
    </tr>
    <tr align="center">
      <td>12</td>
      <td>RAP</td>
      <td>R/W</td>
      <td align="left">RAM Parity</td>
    </tr>
    <tr align="center">
      <td>11</td>
      <td>INT</td>
      <td>R/W</td>
      <td align="left">
        <p>Interrupt Bit</p>
        <p>When asserted, causes the controller to generate an interrupt
          to the processor instead of generating a data strobe to the
          line printer.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>10</td>
      <td>DEL</td>
      <td>R/W</td>
      <td align="left">
        <p>Delimiter Bit</p>
        <p>When asserted causes the current and next printer data
          characters to be taken from the Translation RAM (RAMD) instead
          of the character buffer (CBUF).
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>9</td>
      <td>TRAN</td>
      <td>R/W</td>
      <td align="left">
        <p>Translate Bit</p>
        <p>When asserted causes the character in RAM be sent to the
          printer otherwise the character in the character buffer is
          sent to the printer.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>8</td>
      <td>PI</td>
      <td>R/W</td>
      <td align="left">
        <p>Paper Instruction Bit</p>
        <p>When asserted causes the printer to interpret the character
          as a carriage control character rather than data to be printed.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>7:0</td>
      <td>DATA</td>
      <td>R/W</td>
      <td align="left">
        <p>RAM Data</p>
        <p>The RAM Data Register is written under the following
          conditions:</p>
        <ol>
          <li>Program write to the RAMD register, or</li>
          <li>DMA read in Load RAM Mode (CSRA[MODE] = 3)</li>
        </ol>
      </td>
    </tr>
  </tbody>
</table>

<h3>15.1.7 LP: Column Counter Register (LPCCTR) / Character Buffer Register (LPCBUF)</h3>

<p>The column counter is normally used by the DEC LP20 to implement tab
  characters.
  When a tab character is found, the LP20 replaces the tab
  character with a sequence of 1 to 8 spaces.
  Similarly, the LP20 also causes the printer to wrap text to the next
  line after column 132.
</p>

<p>The Column Counter Register and Character Buffer Register are
  byte addressable.
</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/lp20/cctr_cbuf_reg_def.png">
  <figcaption><b>Figure 123 - LP: Column Counter Register (LPCCTR) / Character Buffer Register (LPCBUF)</b></figcaption>
</figure>

<table border="1" align="center">
  <caption>LP: CCTR and CBUF Register<br>
    Column Counter Register (LPCCTR) – IO Address 775414<br>
    Character Buffer Register (LPCBUF) – IO Address 775415
  </caption>
  <thead>
    <col width="51">
    <col width="79">
    <col width="41">
    <col width="855">
    <tr>
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>15:8</td>
      <td>CCTR</td>
      <td>R/W</td>
      <td align="left">
        <p>Column Counter</p>
        <p>This register is altered when loading Translation RAM via DMA.</p>
      </td>
    </tr>
    <tr align="center">
      <td>7:0</td>
      <td>CBUF</td>
      <td>R/W</td>
      <td align="left">
        <p>Character Buffer</p>
        <p>This register is modified by a program write.</p>
        <p>This register is modified by DMA as follows:</p>
        <ol>
          <li>DMA write in Print Mode (CSRA[MODE] = '0'), or</li>
          <li>DMA write in Test Mode (CSRA[MODE] = '1'), or</li>
          <li>DMA write in Load DVFU Mode (CSRA[MODE] = 2).</li>
        </ol>
        <p>This register is cleared by:</p>
        <ol>
          <li>Asserting <em>Controller Clear</em> (CSRA[INIT] = '1'), or</li>
          <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1').</li>
        </ol>
      </td>
    </tr>
  </tbody>
</table>

<h3>15.1.8 LP: Checksum Register (LPCKSM) / Printer Data Register (LPPDAT)</h3>

<p>The Checksum Register is used to verify the integrity of DMA
  transfers.
  The Checksum Register is set to zero when the DMA operation
  starts and the register accumulates the data bytes during the
  DMA operation.
  When the DMA operation has completed, the checksum is reported
  in this register.
</p>

<p>The Checksum Register and Printer Data Register are byte
  addressable.
</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/lp20/cksm_pdat_reg_def.png">
  <figcaption><b>Figure 124 - LP: Printer Data Register (LPPDAT) / Checksum Register (LPCKSM)</b></figcaption>
</figure>

<table border="1" align="center">
  <caption>
    LP20 LPPDAT and LPCKSM Register<br>
    Printer Data Register (LPPDAT) – IO Address 775416<br>
    Checksum Register (LPCKSM) – IO Address 775417
  </caption>
  <thead>
    <col width="51">
    <col width="79">
    <col width="41">
    <col width="855">
    <tr>
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>15:8</td>
      <td>CKSM</td>
      <td>R</td>
      <td align="left">Checksum</td>
    </tr>
    <tr align="center">
      <td>7:0</td>
      <td>PDAT</td>
      <td>R</td>
      <td align="left">Printer Data</td>
    </tr>
  </tbody>
</table>

<h2>15.2 LP: Interrupts</h2>

<h2>15.3 LP: Modes</h2>

<p>The LP20 has four major modes: Print Mode, Test Mode,
  Load DAVFU Mode,and Load RAM Mode. These modes are
  described in the following sections:
</p>

<h3>15.3.1 LP: Print Mode</h3>

<p>The Print Mode is the normal mode of operation.</p>

<h3>15.3.2 LP: Test Mode</h3>

<p>In Test Mode, the print characters are not printed and
  the printer handshake lines are looped back to the LP20.
  This mode behaves as-if the printer output was routed to
  the bit-bucket – even if a printer is not present.
  Optionally other hardware tests are enabled for hardware
  testing.
</p>

<p>These optional tests are described in the following sections:</p>

<h3>15.3.3 LP: Normal Test Mode</h3>

<p>In Normal Test Mode, no additional test modes are enabled.
  As stated above, nothing is output to the printer.
</p>

<h3>15.3.4 LP: Demand Timeout Test Mode</h3>

<p>The Demand Timeout Test Mode disables the handshake acknowledge
  from the printer. This causes the printer interface to timeout
  and assert a Demand Timeout Error (CSRB[DTE]).
</p>

<p>In the KS10 FPGA, the Demand Timeout Error is asserted while
  the unit is in Demand Timeout Test Mode.
</p>

<h3>15.3.5 LP: SSYN Timeout Test Mode</h3>

<p>The SSYN Timeout Test Mode disables the DMA acknowledge from
  the UNIBUS interface. This will cause the DMA controller to
  timeout and assert a IO Bus Time-out Error (CSRB[MSYN]).
</p>

<h3>15.3.6 LP: RAM Parity Test Mode</h3>

<p>In RAM Parity Test Mode, the parity written to the RAM and
  the parity read from RAM are inverted.
</p>

<p>A RAM parity error will occur if the RAM is written with the
  RAM Parity Test Mode in one state and the RAM is read with the
  RAM Parity Test Mode in other state.
  This is sufficient to pass the diagnostics.
</p>

<h3>15.3.7 LP: Memory Parity Test Mode</h3>

<p>Memory parity is not implemented. In Memory Parity Test Mode,
  every DMA access of memory will generate a Memory Parity Error
  (CSRB[MPE]).
  This is sufficient to pass the diagnostics.
</p>

<h3>15.3.8 LP: Line Printer Parity Test Mode</h3>

<p>Line printer parity is not implemented.  In Line Printer Parity
  Test Mode, every printed character will generate a Line Printer
  Parity Error (CSRB[LPE]).
  This is sufficient to pass the diagnostics.
</p>

<h3>15.3.9 LP: Page Counter Test Mode</h3>

<p>The Page Counter Test Mode allows the Page Counter hardware to
  be tested and is enabled by setting the controller into Test Mode1
  (CSRA[MODE[2:0] = 2) and selecting the Page Counter Test Mode
  (CSRB[TEST[2:0] = 6).
</p>

<p>In this mode, Page Counter is incremented every time a '1'
  written to the Go Error bit in the CSRB (CRSB[GOE] = '1').
</p>

<h3>15.3.10 LP: Load DAVFU Mode</h3>

<p>The Load DAVFU Mode allows the DAVFU to be updated via DMA.</p>

<h3>15.3.11 LP: Load Translation RAM Mode</h3>

<p>The Load RAM Mode allows the Translation RAM to be updated via DMA.</p>

<h2>15.4 LP: DSLPA Transcript</h2>

<p>A transcript of the Line Printer Diagnostic Tests is included below:</p>

<pre>
SMMON CMD - <b><u>DSLPA&lt;CR&gt;</u></b>

DECSYSTEM 2020 LINE PRINTER DIAGNOSTIC [DSLPA]
VERSION 0.7, SV=0.3, CPU#=4097, MCV=130, MCO=470, HO=0, KASW=003740 000000

TTY SWITCH CONTROL ? - 0,S OR Y <CR> - <b><u>Y&lt;CR&gt;</u></b>

LH SWITCHES <# OR ?> - <b><u>0&lt;CR&gt;</u></b>
RH SWITCHES <# OR ?> - <b><u>40&lt;CR&gt;</u></b>
SWITCHES = 000000 000040

IS THIS AN LP05, LP14 OR LP26 LINE PRINTER ? Y OR N &lt;CR&gt; - <b><u>Y&lt;CR&gt;</u></b>

DOES THIS LPT HAVE A DAVFU ? Y OR N &lt;CR&gt; - <b><u>Y&lt;CR&gt;</u></b>

TYPE ? TO GET FORMAT ON TERMINAL,
TYPE # TO GET FORMAT PRINTED ON THE LPT
COMMANDS: XX OR XX-YY OR A OR D

*<b><u>A</u></b>
STARTING *BASIC REGISTER TESTING*
STARTING *REGISTER DISTURB TESTING*
STARTING *RAM ADDRESS AND DATA TESTING*
STARTING *SPECIAL PURPOSE REGISTER TESTING*
STARTING *(RAM)NPR TESTING*
STARTING *TEST MODE LOGIC TESTING*
STARTING *BASIC INTERRUPT TESTING*
STARTING *MISC LOGIC TESTING*
STARTING *ADVANCED DAVFU TESTING*
CHANNEL-PASS NUMBER: (1-16, CR=ALL CHANNELS)
LPT WENT OFF LINE CORRECTLY - PLEASE RESET.
<b><u>^L</u></b>
LPT IS NOW ON LINE!
LPT WENT OFF LINE CORRECTLY - PLEASE RESET.
<b><u>^L</u></b>
LPT IS NOW ON LINE!
CHANNEL NUMBER: (1-12, CR=ALL CHANNELS)
TESTING CHANNEL NUMBER 1
LPT WENT OFF LINE CORRECTLY - PLEASE RESET.
<b><u>^L</u></b>
LPT IS NOW ON LINE!
TESTING CHANNEL NUMBER 2
LPT WENT OFF LINE CORRECTLY - PLEASE RESET.
<b><u>^L</u></b>
LPT IS NOW ON LINE!
TESTING CHANNEL NUMBER 3
LPT WENT OFF LINE CORRECTLY - PLEASE RESET.
<b><u>^L</u></b>
LPT IS NOW ON LINE!
TESTING CHANNEL NUMBER 4
LPT WENT OFF LINE CORRECTLY - PLEASE RESET.
<b><u>^L</u></b>
LPT IS NOW ON LINE!
TESTING CHANNEL NUMBER 5
LPT WENT OFF LINE CORRECTLY - PLEASE RESET.
<b><u>^L</u></b>
LPT IS NOW ON LINE!
TESTING CHANNEL NUMBER 6
LPT WENT OFF LINE CORRECTLY - PLEASE RESET.
<b><u>^L</u></b>
LPT IS NOW ON LINE!
TESTING CHANNEL NUMBER 7
LPT WENT OFF LINE CORRECTLY - PLEASE RESET.
<b><u>^L</u></b>
LPT IS NOW ON LINE!
TESTING CHANNEL NUMBER 8
LPT WENT OFF LINE CORRECTLY - PLEASE RESET.
<b><u>^L</u></b>
LPT IS NOW ON LINE!
TESTING CHANNEL NUMBER 9
LPT WENT OFF LINE CORRECTLY - PLEASE RESET.
<b><u>^L</u></b>
LPT IS NOW ON LINE!
TESTING CHANNEL NUMBER 10
LPT WENT OFF LINE CORRECTLY - PLEASE RESET.
<b><u>^L</u></b>
LPT IS NOW ON LINE!
TESTING CHANNEL NUMBER 11
LPT WENT OFF LINE CORRECTLY - PLEASE RESET.
<b><u>^L</u></b>
LPT IS NOW ON LINE!
TESTING CHANNEL NUMBER 12
LPT WENT OFF LINE CORRECTLY - PLEASE RESET.
<b><u>^L</u></b>
LPT IS NOW ON LINE!
STARTING *LP20 PATTERN PRINTING TESTS*
TEST 122: EVERY COLUMN PRINTS THE SAME CHARACTER
TEST 123: MODIFIED RIPPLE PATTERN
TEST 124: VERTICAL ALIGNMENT PATTERN
TEST 125: HORIZONTAL ALIGNMENT PATTERN
TEST 126: CHECK HORIZONTAL TABS
TEST 127: CHECK THE OVERFLOW CORRECTION LOGIC
TEST 130: COMPLEMENT PATTERN (" " AND "_")
TEST 131: COMPLEMENT PATTERN ("*" AND "U")
TEST 132: COMPLEMENT PATTERN ("RUBOUT" AND "NULL")
TEST 133: CARRIAGE RETURN WITHOUT LINEFEED
TEST 134: EXERCISE COLUMN COUNTER
TEST 135: ILLEGAL CHARACTERS (EXEC MODE ONLY)
TEST 136: EXERCISE COLUMN COUNTER
TEST 137: CHARACTER SPACING TEST
TEST 140: OVERPRINT TEST
TEST 141: DC0-4 TEST
TEST 142: DC3 TEST
TEST 143: DC1 TEST
TEST 144: DC2 TEST
TEST 145: DC4 TEST
TEST 146: DC0 TEST
TEST 147: VT TEST
TEST 150: PRINT SPEED TEST (EXEC MODE ONLY)
CHARACTER PRINT RATE = 2984 LINES PER MINUTE.
TEST 151: CARRIAGE RETURN WITHOUT LINEFEED (SHUTTLE TEST #2)
TEST 152: EXERCISES COLUMN COUNTER (PATTERN #2)
TEST 153: SWIRL TEST PATTERN

*<b><u>L</u></b>
TEST#           FUNCTION                TEST#           FUNCTION
-----           --------                -----           --------
 1      LP20 REGISTER ACCESS TEST        2      CSRA REGISTER R/W TEST
 3      CSRA HI-BYTE TEST                4      CSRA LO-BYTE TEST
 5      CSRA CLR TEST (LOINIT)           6      CSRA CLR TEST (UBINIT)
 7      CSRB REGISTER R/W TEST           10     CSRB HI-BYTE TEST
 11     CSRB LO-BYTE TEST                12     CSRB CLR TEST (LOINIT)
 13     CSRB CLR TEST (UBINIT)           14     BUSADR REGISTER R/W TEST
 15     BUSADR CLR TEST (LOINIT)         16     BUSADR CLR TEST (UBINIT)
 17     BYTCNT REGISTER R/W TEST         20     BYTCNT CLR TEST (LOINIT)
 21     BYTCNT CLR TEST (UBINIT)         22     PGCNTR REGISTER R/W TEST
 23     PGCNTR CLR TEST (LOINIT)         24     PGCNTR CLR TEST (UBINIT)
 25     RAMDAT REGISTER R/W TEST         26     CHARBF REGISTER R/W TEST
 27     CHARBF CLR TEST (LOINIT)         30     CHARBF CLR TEST (UBINIT)
 31     CHARBF LO-BYTE TEST              32     CHARBF HI-BYTE TEST
 33     PNTDAT HI-BYTE ADR TEST          34     PNTDAT LO-BYTE ADR TEST
 35     CSRA 0'S DISTURB TEST            36     CSRB 0'S DISTURB TEST
 37     BUSADR 0'S DISTURB TEST          40     BYTCNT 0'S DISTURB TEST
 41     PGCNTR 0'S DISTURB TEST          42     RAMDAT 0'S DISTURB TEST
 43     COLCNT 0'S DISTURB TEST          44     PNTDAT 0'S DISTURB TEST
 45     (RAM) BASIC ADR TEST             46     (RAM)BASIC PAR NET TEST (PR=1)
 47     (RAM)BASIC PAR NET TEST (PR=0)   50     (RAM) BASIC COMPLIMENT ADR TEST
 51     (RAM)FLOATING 1'S & 0'1 ADR TEST 52     (RAM)0'S & 1'S DISTURB TEST
 53     (RAM) PAR GEN NET TEST           54     (RAM) PAR GEN NET TEST (RAMTST)
 55     (RAM) DISABLE LOAD TEST          56     (RAM) DISABLE READ TEST
 57     PGCNTR DECREMENT TEST            60     PGCNTR DECREMENT CARRY TEST
 61     PGCNTR (GOERR)DECREMENT TEST     62     PGCNTR (PAGTST)DECREMENT TEST
 63     (RAM) 1 WORD NPR XFER TEST       64     (RAM) BASIC NPR DATA XFER TEST
 65     (RAM) SSYN TIMEOUT(SYNTIM)TEST   66     (RAM) SSYN TIMEOUT(ERROR)TEST
 67     DEMAND TEST (DEMTIM)             70     DEMAND TEST (LOINIT)
 71     DEMAND TEST (ERROR)              72     MEMTST TEST (MEMPAR)
 73     MEMTST TEST CLEAR (LOINIT)       74     MEMTST TEST (ERROR)
 75     GO ERROR TEST SET (GOERR)        76     GO ERROR CLEAR (GOERR)
 77     BASIC INTERRUPT TEST             100    DAVFU BASIC INTERRUPT TEST
 101    LPC9 SEL BYTE CNTR (CLR DONE)    102    LPR2 BYTE CNTR ZERO (SET DONE)
 103    LPD4 PAGE CNTR EMPTY (SET PAGZRO)104    LP8C CLR 1 L (CLEAR PAGE ZERO)
 105    LPC9 SEL PAGE CNTR L (CLR PAGZRO)106    CHECKSUM LOGIC TEST
 107    LINE-PRINTER PARITY TEST         110    DAVFU FORMAT MEMORY BIT
 111    DAVFU FORMAT MEMORY ADDRESS TEST 112    DAVFU OVERFLOW TEST
 113    DAVFU ODD NUMBER TEST            114    DAVFU NO STOPS TEST
 115    DAVFU OVERPRINT TIME-OUT TEST    116    DAVFU 8 LPI FORCE TEST
 117    DAVFU 6 LPI FORCE TEST           120    DELIMITER HOLD TEST

***************** PATTERN PRINTING TESTS *******************

 122    EVERY COLUMN                     123    MODIFIED RIPPLE PATTERN
 124    VERTICAL ALIGNMENT               125    HORIZONTAL ALIGNMENT
 126    HORIZONTAL TABS                  127    OVERFLOW CORRECTION
 130    COMPLEMENT " " AND "-"           131    COMPLEMENT "*" AND "U"
 132    COMPLEMENT "RUBOUT" AND "NULL"   133    SHUTTLE TEST #1
 134    COLUMN COUNTER (INCREASING)      135    ILLEGAL CHARACTERS (EXEC MODE)
 136    COLUMN COUNTER (DECREASING)      137    CHARACTER SPACING
 140    OVERPRINT TEST                   141    DC0 - DC4
 142    DC3 TEST                         143    DC1 TEST
 144    DC2 TEST                         145    DC4 TEST
 146    DC0 TEST                         147    VT TEST
 150    SPEED TEST (EXEC MODE ONLY)      151    SHUTTLE TEST #2
 152    COLUMN COUNTER (SPECIAL)         153    SWIRL PATTERN

*
</pre>

<p>Note in the transcript above, the <b><u>^L</u></b> keystroke
  is a console hack to quickly set the line printer back on-line.
</p>

<h2>15.5 LP: FPGA Status</h2>

<p>The LP20 Printer Controller and the LP26 printer emulation is stable
  with no known deficiencies. While the KS10 system supported printers
  other than the LP26, only the LP26 printer emulation is provided.
  The DSLPA diagnostics has provisions for testing an LP07 printer which
  will fail as expected because the LP07 and LP26 behave differently in
  some cases.
</p>

<pre>
                           DIAGNOSTIC                              Result
------------------------------------------------------------------ ------
  DSLPA DECSYSTEM 2020 LINE PRINTER DIAGNOSTIC [DSLPA]             <span style="color: #00b050">Pass</span>

</pre>
<!--
Copyright 2023 Rob Doyle
SPDX-License-Identifier: GPL-2.0
-->

<h1>16 LP: LP26 Printer</h1>

<p>The LP26 was a DEC badged Dataproducts B600 printer. Quoting the
  service manual:
</p>

<p>"B-series printers are general purpose, continuous steel band,
  solid font impact printers designed as output devices for use with
  electronic information processing systems such as data
  communications/data entry terminals and dedicated minicomputer-based
  systems where reliable operation in a medium duty cycle environment
  is required.
  They are designed to provide a throughput of 300 or 600 lines per
  minute in a typical printing application, using a 64-character ASCII
  character set."
</p>

<p>The LP26 (and the LP20 interface) provided support for both
  Tape Controlled  Vertical Format Units and the newer Direct
  Access Vertical Format Units.
</p>

<h2>16.1 LP: LP26 Characteristics</h2>

<p>The LP26 Printer has the following characteristics:</p>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 95 - LP: LP26 Characteristics</b></th></tr>
  <thead>
    <col width="350">
    <col width="350">
    <col width="400">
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

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/lp26/lp26.png">
  <figcaption><b>Figure 125 - LP: LP26 Printer Photo</b></figcaption>
</figure>

<h2>16.2 LP: LP26 Vertical Format Units</h2>

<h3>16.2.1 LP: LP26 Tape Controlled Vertical Format Unit (TCVFU)</h3>

<p>The Tape Controlled Vertical Format Unit used a Punched Paper Tape to
  set the vertical formatting. The TCVFU was re-programmed by swapping
  the tape.
  In the LP26, the vertical formatting data was from read from tape
  optically and processed digitally.
</p>

<h3>16.2.2 LP: LP26 Direct Access Vertical Format Unit (DAVFU)</h3>

<p>The DAVFU was fully write-only software programmable. Like the
  the TCVFU, the DAVFU supported 144 lines and 12 channels.
</p>

<h4>16.2.2.1 LP: LP26 DAVFU Loading</h4>

<p>Data is loaded into the DAVFU started with a Start Load Code,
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

<h5>16.2.2.1.1 LP: LP26 DAVFU Start Load Codes</h5>

<p>The DVFU Start Load Code of 154 (octal) with the PI line asserted
  initiates the DVFU memory load routine using 6 LPI as the line spacing,
  regardless of the current printer line spacing.
</p>

<p>The DVFU Start Load Code of 155 (octal) with the PI line asserted
  initiates the DVFU memory load routine using 8 LPI as the line
  spacing, regardless of the current printer line spacing.
</p>

<p>The DVFU Start Load Code of 156 (octal) with the PI line asserted
  initiates the DVFU memory load routine using the current printer
  line spacing as the DVFU line spacing.
</p>

<p>Note: When the DVFU is being loaded, the data bits transferred to
  the printer are munged as follows:
</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/lp26/data_mung.png">
  <figcaption><b>Figure 126 - LP: LP26 Printer Data Munging</b></figcaption>
</figure>

<p>Note: Not only are the bits munged, the bits are renumbered from
  [7:0] to [8:1] at the printer interface.
</p>

<p>Because the MSB of the data is used to set the PI bit, the apparent
  start codes as seen by the KS10 software are 354, 355, and 356 and
  these are the values you will see in the Diagnostics and in the
  Monitor software.
</p>

<h5>16.2.2.1.2 LP: LP26 DAVFU Stop Load Codes</h5>

<p>The DVFU Stop Load Code of 157 (octal) with the PI line asserted
  terminates the DVFU memory load routine. Per all the reasons described
  in the previous section, the apparent Stop Code is 357 (octal).
</p>

<h4>16.2.2.2 LP: LP26 DAVFU Use</h4>

<p>The DAVFU can generate absolute page motion (go directly to a
  position on the paper) or relative page motion (slew some lines
  down on the page).
</p>

<p>These are described in the following sections:</p>

<h5>16.2.2.2.1 LP: LP26 DAVFU Absolute Motion (Channel Codes)</h5>

<p>In this mode, the DAVFU moves directly to the next line in the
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
  <tr><th colspan=20><b>Table 96 - LP: LP26 Absolute Motion Commands</b></th></tr>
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

<p>*Note: This setting is invalid. Using this setting will result
  in the Printer going OFFLINE and indicating DAVFU not ready
  (CSRA[VFURDY] = '0')
</p>

<p>Channel commands move perform the vertical motion before printing
  the buffer.
</p>

<h5>16.2.2.2.2 LP: LP26 DAVFU Relative Motion (Slew)</h5>

<p>Another method of moving paper using the PI line results in vertical
  slews of a specified number of lines within the form, relative to the
  current print line.
</p>

<p>This occurs when the RAMD[PI] bit is asserted, and data bit-5 of the
  data (SLEW) is asserted.
</p>

<p>Under these conditions, the four least significant bits of the
  data specify the number of lines to slew relative to the current
  line on the paper.
  This relative motion will occur even the DAVFU is un-programmed.
  The channel numbers are decoded as follows:
</p>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 97 - LP: LP26 Slew Commands</b></th></tr>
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

<h3>16.2.3 LP: LP26 Error Conditions</h3>

<p>ANSI compliant printers support up to 143 lines-per-page.
  Attempting to load more than 143 lines will result in the
  printer going off-line and asserting a not ready DAVFU status
  (CSRA[DAVFU] = 0) indication.
  This length is not arbitrary but is consistent with the ANSI
  standard and is tested by the DSLPA Diagnostic Test 112.
</p>

<p> The DAVFU memory can be cleared (and the DAVFU made "Not Ready" by
  any of the following methods:
  <ol>
    <li>Sending two Start Load Codes, or</li>
    <li>Sending a Start Load Code with no Stop Load Code, or</li>
    <li>Sending a Start Load Code followed immediately by a Stop Load Code
      with no data.
    </li>
  </ol>
</p>

<!--
Copyright 2023 Rob Doyle
SPDX-License-Identifier: GPL-2.0
-->

<h1>17 DUP: DUP11 Synchronous Serial Interface</h1>

<p>The DUP11 Synchronous Serial Interface provides a relatively high
  speed for the time) interface to other computers.
</p>

<p>The DUP11 Verilog implementation is fully parameterized: the base
  IO address and the interrupt vector are controlled by module parameters.
  Two DUP11s could be instantiated and attached to the IO Bus Bridge
  (UBA) adapters - however only one DUP11 is currently instantiated
  in the code.
</p>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 98 - DUP: DUP11 Configuration</b></th></tr>
  <thead>
    <col width="200">
    <col width="200">
    <col width="200">
    <col width="200">
    <col width="200">
    <tr align="center">
      <th>Device</th>
      <th>UBA</th>
      <th>Interrupt</th>
      <th>Interrupt<br>Vector</th>
      <th>Base<br>Address</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>DUP11 #1</td>
      <td>UBA 3</td>
      <td>5</td>
      <td>000560<br>000564</td>
      <td>760300</td>
    </tr>
    <tr align="center">
      <td>DUP11 #2</td>
      <td>UBA 3</td>
      <td>5</td>
      <td>000600<br>000604</td>
      <td>760310</td>
    </tr>
  <tbody>
</table>

<p>A summary of DUP11 registers is shown below:</p>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 99 - DUP: DUP11 Register Summary</b></th></tr>
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="600">
    <tr align="center">
      <th>IO Addr<br>(Dev 1)</th>
      <th>IO Addr<br>(Dev 2)</th>
      <th>Register<br>Name</th>
      <th>Access</th>
      <th>Register Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>760300</td>
      <td>760310</td>
      <td>RXCSR</td>
      <td>Byte (R/W)</td>
      <td align="left">Receiver Control/Status Register</td>
    </tr>
    <tr align="center">
      <td>760302</td>
      <td>760312</td>
      <td>RXDBUF</td>
      <td>Word (R/O)</td>
      <td align="left">Receiver Buffer Register</td>
    </tr>
    <tr align="center">
      <td>760302</td>
      <td>760312</td>
      <td>PARCSR</td>
      <td>Word (W/O)</td>
      <td align="left">Parameter Control/Status Register</td>
    </tr>
    <tr align="center">
      <td>760304</td>
      <td>760314</td>
      <td>TXCSR</td>
      <td>Byte (R/W)</td>
      <td align="left">Transmitter Control/Status Register</td>
    </tr>
    <tr align="center">
      <td>760306</td>
      <td>760316</td>
      <td>TXDBUF</td>
    <td>Byte (R/W)</td>
      <td align="left">Transmitter Data Buffer</td>
    </tr>
  </tbody>
</table>

<h2>17.1 DUP: Synchronous Serial Protocols</h2>

<p>The DUP11 supports several synchronous serial protocols in hardware.
  This slightly lessens the CPU loading required to process these data
  streams.
</p>

<h3>17.1.1 DUP: SDLC/ADCCP Protocol</h3>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/dup11/sdlc_protocol.png">
  <figcaption><b>Figure 127 - DUP: SDLC/ADCCP Protocol</b></figcaption>
</figure>

<h3>17.1.2 DUP: DDCMP/BISYNC Protocol</h3>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/dup11/ddcmp_protocol.png">
  <figcaption><b>Figure 128 - DUP: DDCMP/BISYNC Protocol</b></figcaption>
</figure>

<h2>17.2 DUP: DUP11 Registers</h2>

<p>This section provides programming and implementation details of the
  DUP11 registers.
</p>

<h3>17.2.1 DUP: Receiver Control/Status Register (RXCSR)</h3>

<p>The RXCSR provides most of the control and status applicable to
  the serial receiver operation, including the modem control signals.
</p>

<p>The RXCSR is read/write and is word- and byte-addressable.</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/dup11/rxcsr.png">
  <figcaption><b>Figure 129 - DUP: Receiver Control/Status Register (RXCSR)</b></figcaption>
</figure>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 100 - DUP: RX Control/Status Register (RXCSR) – IO Address 760300</b></th></tr>
  <thead>
    <col width="51">
    <col width="79">
    <col width="41">
    <col width="855">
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
      <td>DSCA</td>
      <td>R</td>
      <td align="left">
        <p>Data Set Change A</p>
        <p>DSCA is asserted when:
          <ol>
            <li>Any transition on the Ring Indication Line (RXCSR[RI]),
              or
            </li>
            <li>Any transition on the Clear to Send Line (RXCSR[CTS]),
              or
            </li>
            <li>Configuration W5 is installed and any transition on the Data
              Carrier Detect Line (RXCSR[DCD]), or
            </li>
            <li>Configuration W5 is installed and any transition on the Data
              Set Ready Line (RXCSR[DSR]), or
            </li>
            <li>Configuration W5 is installed and any transition on the
              Secondary Received Data Line (RXCSR[SECRX]).
            </li>
          </ol>
        </p>
        <p>DSCA is negated by:
          <ol>
            <li>Asserting <em>Controller Clear</em> (TXCSR[INIT] = '1'), or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1'),
              or
            </li>
            <li>After this register, RXCSR, is read.</li>
          </ol>
        </p>
        <p>If the Data Set Change interrupt is enabled (RXCSR[DSCIE] = '1'),
          the assertion of this bit causes an interrupt to the receiver
          vector.
        </p>
        <p>Writes ignored.</p>
        <p>Note: Configuration W5 is normally not installed.</p>
        <p>The manual entitled DUP11Bit Synchronous Interface Maintenance
          Manual (EK-DUP11-MM-003) says that "A positive transition on the
          Ring line greater than 10 ms" will set DSCA. This statement is
          misleading if not incorrect. Refer to Figure 4-31 for the
          schematic  of the Ring Indication Line. This circuit detects both
          rising and falling edges. The DSDUA diagnostic Test 61 will fail
          if the circuit only detects rising edges.
        </p>
        <p>The 10 millisecond debounce is not implemented.</p>
      </td>
    </tr>
    <tr align="center">
      <td>14</td>
      <td>RI</td>
      <td>R</td>
      <td align="left">
        <p>Ring Indication</p>
        <p>RI reflects the state of the modem Ring Indication modem
          signal.
        </p>
        <p>Writes ignored.</p>
      </td>
    </tr>
    <tr align="center">
      <td>13</td>
      <td>CTS</td>
      <td>R</td>
      <td align="left">
        <p>Clear To Send</p>
        <p>CTS reflects the state of the Clear to Send modem signal.</p>
        <p>Writes ignored.</p>
      </td>
    </tr>
    <tr align="center">
      <td>12</td>
      <td>DCD</td>
      <td>R</td>
      <td align="left">
        <p>Data Carrier Detect</p>
        <p>DCD reflects the state of the Data Carrier Detect modem
          signal.
        </p>
        <p>Writes ignored.</p>
      </td>
    </tr>
    <tr align="center">
      <td>11</td>
      <td>RXACT</td>
      <td>R</td>
      <td align="left">
        <p>Receiver Active</p>
        <p>RXACT is asserted when:
          <ol>
            <li>In SDLC or ADCCP mode (PARCSR[DECMD] = '0') and the first
              character of a message is received, or
            </li>
            <li>In DDCMP or BISYNC mode (PARCSR[DECMD] = '1') and the first
              character after the two SYNC symbols is received.
            </li>
          </ol>
        </p>
        <p>RXACT is negated by:
          <ol>
            <li>The Receive Enable (RXCSR[RXEN]) transitions to disabled,
              or
            </li>
            <li>In SDLC or ADCCP Mode (PARCSR[DECMD] = '0') and an ABORT
              sequence is received, or
            </li>
            <li>Asserting <em>Controller Clear</em> (TXCSR[INIT] = '1'), or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1').</li>
          </ol>
        </p>
        <p>Writes ignored.</p>
      </td>
    </tr>
    <tr align="center">
      <td>10</td>
      <td>SECRX</td>
      <td>R</td>
      <td align="left">
        <p>Secondary Received Data</p>
        <p>SECRX would normally reflect the state of the Secondary
          Received Data modem signal. The secondary receive data function is
          not implemented. SECRX is looped-back to the SECTX bit,
          therefore this bit reflects the state of the RXCSR[SECTX] bit.
        </p>
        <p>Writes ignored.</p>
      </td>
    </tr>
    <tr align="center">
      <td>9</td>
      <td>DSR</td>
      <td>R</td>
      <td align="left">
        <p>Data Set Ready</p>
        <p>DSR reflects the state of the Data Set Ready modem signal.</p>
        <p>Writes ignored.</p>
      </td>
    </tr>
    <tr align="center">
      <td>8</td>
      <td>STRSYN</td>
      <td>R/W</td>
      <td align="left">
        <p>Strip Sync</p>
        <p>Once the receiver is synchronized, any received characters that
          match the Sync Character (PARCSR[SYNADR]) and are contiguous with
          the sync sequence are not presented to the program (i.e., the
          receiver done (RXCSR[RXDONE] will not be set). This strips extra
          sync characters that may be present in the sync sequence.
        </p>
        <p>STRSYN is asserted by writing a '1' to STRSYN.</p>
        <p>STRSYN is negated by:
          <ol>
            <li>Writing a '0' to STRSYN, or</li>
            <li>Asserting <em>Controller Clear</em> (TXCSR[INIT] = '1'), or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1').</li>
          </ol>
        </p>
        <p>Note: This bit is only used with the DDCMP and BISYNC protocols
          (PARCSR[DECMD] = '1'). Setting this bit in SDLC and ADCCP mode
          (PARCSR[DECMD] = '0')  will disable the receiver.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>7</td>
      <td>RXDONE</td>
      <td>R</td>
      <td align="left">
        <p>Receive Done.</p>
        <p>RXDONE indicates that data is available in the Receiver Buffer
          Register (RXDBUF[RXDBUF]).
        </p>
        <p>RXDONE is asserted when:
          <ol>
            <li>The receiver is active (RXCSR[RXACT] = '1') and a character is
              transferred from the Receiver Shift Register into the Receiver
              Buffer (RXDBUF[RXDBUF]), or
            </li>
            <li>In SDLC/ADCCP mode and an Abort Sequence is received, or</li>
            <li>In DDCMP/BISYNC mode, and the Strip Sync bit is not set
              (RXCSR[STRSYN] = '0'), and a SYN character is received
              immediately following the SYNC character.
            </li>
          </ol>
        </p>
        <p>RXDONE is negated by:
          <ol>
            <li>Reading the Receiver Buffer (RXDBUF[RXDBUF]), or</li>
            <li>Asserting <em>Controller Clear</em> (TXCSR[INIT] = '1'), or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1').</li>
          </ol>
        </p>
        <p>Receiver Done is NOT set when a the Address Character is received
          and the receiver is configured for Secondary Station Mode
          (PARCSR[SSM] = '1').
        </p>
        <p>Writes ignored.</p>
      </td>
    </tr>
    <tr align="center">
      <td>6</td>
      <td>RXIE</td>
      <td>R/W</td>
      <td align="left">
        <p>Receiver Interrupt Enable</p>
        <p>When this bit is asserted, an receiver interrupt is generated when
          the receiver has data (RXCSR[RXDONE] = '1').
        </p>
        <p>RXIE is asserted by writing a '1' to RXIE.</p>
        <p>RXIE is negated by:
          <ol>
            <li>Writing a '0' to RXIE, or</li>
            <li>Configuration W3 is installed and <em>Controller Clear</em>
              (TXCSR[INIT] = '1'), or
            </li>
            <li>Configuration W3 is installed and <em>IO Bridge Clear</em>
              (UBACSR[INI] = '1').
            </li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>5</td>
      <td>DSCIE</td>
      <td>R/W</td>
      <td align="left">
        <p>Data Set Change Interrupt Enable</p>
        <p>When DSCIE is asserted, a receiver interrupt request occurs
          when the Data Set Change A (RXCSR[DSCA]) bit is set.
        </p>
        <p>DSCIE is asserted by writing a '1' to DSCIE.</p>
        <p>DSCIE is negated by:
          <ol>
            <li>Writing a '0' to DSCIE, or</li>
            <li>Configuration W3 is installed and <em>Controller Clear</em>
              (TXCSR[INIT] = '1'), or
            </li>
            <li>Configuration W3 is installed and <em>IO Bridge Clear</em>
              (UBACSR[INI] = '1').
            </li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>4</td>
      <td>RXEN</td>
      <td>R/W</td>
      <td align="left">
        <p>Receiver Enable</p>
        <p>When RXEN is initially set, this causes the receiver to search
          for the synchronization sequence irrespective of mode.
          Once synchronization has been attained, clearing this bit
          will asynchronously (to the receiver clock) reset the
          receiver state.
        </p>
        <p>RXEN is asserted by writing a '1' to RXEN.</p>
        <p>RXEN is negated by:
          <ol>
            <li>Writing a '0' to RXEN, or</li>
            <li>Configuration W3 is installed and <em>Controller Clear</em>
              (TXCSR[INIT] = '1'), or
            </li>
            <li>Configuration W3 is installed and <em>IO Bridge Clear</em>
              (UBACSR[INI] = '1').
            </li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>3</td>
      <td>SECTX</td>
      <td>R/W</td>
      <td align="left">
        <p>Secondary Transmitted Data</p>
        <p>Secondary mode is selected by asserting PARCSR[SECMODE]. The
          secondary transmit data function is not implemented.
          It simply loops back to the Secondary Receiver Input.
        </p>
        <p>SECTX is asserted by writing a '1' to SECTX.</p>
        <p>SECTX is negated by:
          <ol>
            <li>Writing a '0' to SECTX, or</li>
            <li>Configuration W3 is installed and <em>Controller Clear</em>
              (TXCSR[INIT] = '1'), or
            </li>
            <li>Configuration W3 is installed and <em>IO Bridge Clear</em>
              (UBACSR[INI] = '1').
            </li>
          </ol>
        </p>
        <p>Note: Configuration W3 is normally installed.</p>
      </td>
    </tr>
    <tr align="center">
      <td>2</td>
      <td>RTS</td>
      <td>R/W</td>
      <td align="left">
        <p>Request to Send</p>
        <p>RTS asserts the Request to Send signal to the Modem.</p>
        <p>RTS is asserted by writing a '1' to RTS.</p>
        <p>RTS is negated by:
          <ol>
            <li>Writing a '0' to RTS, or</li>
            <li>Configuration W3 is installed and <em>Controller Clear</em>
              (TXCSR[INIT] = '1'), or
            </li>
            <li>Configuration W3 is installed and <em>IO Bridge Clear</em>
              (UBACSR[INI] = '1').
            </li>
          </ol>
        </p>
        <p>Note: Configuration W3 is normally installed.</p>
      </td>
    </tr>
    <tr align="center">
      <td>1</td>
      <td>DTR</td>
      <td>R/W</td>
      <td align="left">
        <p>Data Terminal Ready</p>
        <p>DTR asserts the Data Terminal Ready signal to the Modem.</p>
        <p>DTR is asserted by writing a '1' to DTR.</p>
        <p>DTR is negated by:
          <ol>
            <li>Writing a '0' to DTR, or</li>
            <li>Configuration W3 is installed and <em>Controller Clear</em>
              (TXCSR[INIT] = '1'), or
            </li>
            <li>Configuration W3 is installed and <em>IO Bridge Clear</em>
              (UBACSR[INI] = '1').
            </li>
          </ol>
        </p>
        <p>Note: Configuration W3 is normally installed.</p>
      </td>
    </tr>
    <tr align="center">
      <td>0</td>
      <td>DSCB</td>
      <td>R</td>
      <td align="left">
        <p>Data Set Change B</p>
        <p>DSCB is asserted when:
          <ol>
            <li>Configuration W6 is installed and a transition of the Data
              Carrier Detect (RXCSR[DCD) signal, or
            </li>
            <li>Configuration W6 is installed and a transition of the Data
              Set Ready (RXCSR[DSR]) signal, or
            </li>
            <li>Configuration W6 is installed and a transition of the
              Secondary Received Data (RXCSR[SECRX]) signal
            </li>
          </ol>
        </p>
        <p>DSCB is negated by:
          <ol>
            <li>RXCSR is read, or</li>
            <li>Asserting <em>Controller Clear</em> (TXCSR[INIT] = '1'), or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1')</li>
          </ol>
        </p>
        <p>Writes ignored.</p>
        <p>Note: Configuration W6 is normally installed.</p>
      </td>
    </tr>
  </tbody>
</table>

<h3>17.2.2 DUP: Received Data Buffer (RXDBUF)</h3>

<p>The upper byte of this register contains the remainder of the
  receiver status information, including the receiver error flags.
  The lower bytes provides access to the Receiver Buffer Register
  which contains the received data.
</p>

<p>The RXDBUF is read-only and word-addressable.</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/dup11/rxdbuf.png">
  <figcaption><b>Figure 130 - DUP: Received Data Buffer (RXDBUF)</b></figcaption>
</figure>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 101 - DUP: RX Data Buffer Register (RXDBUF) – IO Address 760302</b></th></tr>
  <thead>
    <col width="51">
    <col width="79">
    <col width="41">
    <col width="855">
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
      <td>RXERR</td>
      <td>R</td>
      <td align="left">
        <p>Receiver Error</p>
        <p>RXERR is asserted when any of the following bits are set:
          <ol>
            <li>Receiver Overrun Error (RXDBUF[RXOVRE]), or</li>
            <li>In SDLC/ADCCP Mode (PARCSR[DECMD] = '0') and
              Receiver CRC Error (RXDBUF[RXCRCE]), or
            </li>
            <li>In SDLC/ADCCP Mode (PARCSR[DECMD] = '0') and
              Receiver Abort Error (RXDBUF[RXABRT])
            </li>
        </p>
        </ol>
        <p>Clearing the errors above will clear this error.</p>
      </td>
    </tr>
    <tr align="center">
      <td>14</td>
      <td>RXOVRE</td>
      <td>R</td>
      <td align="left">
        <p>Receiver Overrun Error</p>
        <p>An overrun occurs data is present (RXCSR[RXDONE] = '1') but
          the data is not read from the Receiver Data Buffer
          (RXDBUF[RXDAT]) before the next character is received and
          stored in the Receiver Data Buffer.
        </p>
        <p>This bit is asserted when a receiver overrun occurs and
          data is lost.
        </p>
        <p>This bit is negated by:
          <ol>
            <li>Clearing Receiver Enable (RXCSR[RXEN]), or</li>
            <li>Asserting <em>Controller Clear</em> (TXCSR[INIT] = '1'), or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1').</li>
          </ol>
        </p>
        <p>Note: When set, this bit is only set until the next transfer
          from the receiver shift register to the Receiver Data Register
          (RXDBUF[RXDAT]).
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>13</td>
      <td>-</td>
      <td>R</td>
      <td align="left">
        <p>Reserved</p>
        <p>Writes ignored.</p>
        <p>Always read as zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>12</td>
      <td>RXCRCE</td>
      <td>R</td>
      <td align="left">
        <p>Receiver CRC Error</p>
        <p>RXCRCE is asserted when:
          <ol>
            <li>In SDLC/ADCCP mode (PARCSR[DECMD] = '0') and the receiver
              detects a CRC error in the message, or
            </li>
            <li>In DDCMP/BISYNC mode (PARCSR[DECMD=1) and the internal
              Receiver CRC Register is zero, or
            </li>
          </ol>
        </p>
        <p>RXCRCE is negated by:
          <ol>
            <li>Clearing the Receiver Enable (RXCSR[RXEN])</li>
            <li>Asserting <em>Controller Clear</em> (TXCSR[INIT] = '1'), or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1').</li>
          </ol>
        </p>
        <p>Note: When set, this bit is only set until the next transfer from
          the receiver shift register to the Receiver Data Register
          (RXDBUF[RXDAT]).
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>11</td>
      <td>-</td>
      <td>R</td>
      <td align="left">
        <p>Reserved</p>
        <p>Writes ignored.</p>
        <p>Always read as zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>10</td>
      <td>RXABRT</td>
      <td>R</td>
      <td align="left">
        <p>Receiver Abort Error</p>
        <p>RXABRT is asserted in SDLC/ADCCP Mode (PARCSR[DECMD] = '1')
          when an SDLC Abort Sequence is received.
        </p>
        <p>RXABRT is negated by:
          <ol>
            <li>Reading this register (RXDBUF), or </li>
            <li>Clearing the Receiver Enable (RXCSR[RXEN])</li>
            <li>Asserting <em>Controller Clear</em> (TXCSR[INIT] = '1'), or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1').</li>
          </ol>
        </p>
        <p>This bit is only asserted in SDLC/ADCCP mode (PARCSR[DECMD] = '0')
          – it is never asserted in DDCMP/ BISYNC mode.
        </p>
        <p>Note: An SDLC Abort Sequence is defined as a sequence of eight
          contiguous ones. When an Abort Sequence is received, the receiver
          state is reset.
        </p>
        <p>When an abort is detected, RXDONE is asserted, and RXACT if
          negated.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>9</td>
      <td>RXEOM</td>
      <td>R</td>
      <td align="left">
        <p>Receiver End of Message</p>
        <p>This bit is asserted in SDLC/ADCCP mode (PARCSR[DECMD] = '1'), and
          receiver synchronization was previously attained, and an End Flag
          character is received.
        </p>
        <p>This bit is negated by:
          <ol>
            <li>Clearing Receiver Enable (RXCSR[RXEN]), or</li>
            <li>Asserting <em>Controller Clear</em> (TXCSR[INIT] = '1'), or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1').</li>
          </ol>
        </p>
        <p>This bit is only asserted in SDLC/ADCCP mode (PARCSR[DECMD] = '0')
          – it is never asserted in DDCMP/BISYNC mode.
        </p>
        <p>When the End Flag is received, the contents of the Receiver Data
          Register (RXDBUF[RXDAT]) are undefined.
        </p>
        <p>Note: When set, this bit is only set until the next transfer from
          the receiver shift register to the Receiver Data Register
          (RXDBUF[RXDAT]).
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>8</td>
      <td>RXSOM</td>
      <td>R</td>
      <td align="left">
        <p>Receiver Start of Message</p>
        <p>RXSOM is asserted when:
          <ol>
            <li>In SDLC/ADCCP Mode (PARCSR[DECMD] = '0') and Primary Station
              Mode (PARCSR[SSM] = '0') and the first bit of the Control
              Character is received, or
            </li>
            <li>In SDLC/ADCCP Mode (PARCSR[DECMD] = '0') and Secondary Station
              Mode (PARCSR[SSM] = '1') and the first bit of the Address
              Character is received.
            </li>
          </ol>
        </p>
        <p>RXSOM is negated by:
          <ol>
            <li>Clearing Receiver Enable (RXCSR[RXEN]), or</li>
            <li>Asserting <em>Controller Clear</em> (TXCSR[INIT] = '1'), or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1').</li>
          </ol>
        </p>
        <p>This bit is only asserted in SDLC/ADCCP mode (PARCSR[DECMD] = '0')
          – it is never asserted in DDCMP/ BISYNC mode.
        </p>
        <p>In Primary Station Mode, the Address Character is treated like
          part of the synchronization process – if the address is incorrect,
          the hardware keeps searching for a flag character followed by the
          correct station address. In Secondary Station Mode, the Address
          character is reported to the KS10.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>7-0</td>
      <td>RXDAT</td>
      <td>R</td>
      <td align="left">
        <p>Receiver Data</p>
        <p>RXDAT is altered when by data is transferred to this receiver
          from the receiver shift register.
        </p>
        <p>RXDAT is negated by:
          <ol>
            <li>Clearing Receiver Enable (RXCSR[RXEN]), or</li>
            <li>Asserting <em>Controller Clear</em> (TXCSR[INIT] = '1'), or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1').</li>
          </ol>
        </p>
      </td>
    </tr>
  </tbody>
</table>

<h3>17.2.3 DUP: Parameter Control/Status Register (PARCSR)</h3>

<p>The high byte of this register contains the bits that control the
  DEC Mode, secondary address mode, and enable or disable the CRC logic.
</p>

<p>The low byte (bits 0-7) contains the 8-bit secondary station address
  that isused only when the secondary mode is enabled in the SDLC protocol.
  In DEC Mode operation, this register contains the SYNC character.
</p>

<p>The Parameter Control/Status Register is word accessible only and
  is write-only.
</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/dup11/parcsr.png">
  <figcaption><b>Figure 131 - DUP: Parameter Control/Status Register (PARCSR)</b></figcaption>
</figure>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 102 - DUP: Param Control/Status Register (PARCSR) - IO Address 760302</b></th></tr>
  <thead>
    <col width="51">
    <col width="79">
    <col width="41">
    <col width="855">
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
      <td>DECMD</td>
      <td>W</td>
      <td align="left">
        <p>DEC Mode</p>
        <p>This controls the operation of the receiver and transmitter
          protocol state machines.
        </p>
        <p>When negated, the device supports SDLC and ADCCP protocols. When
          asserted the device supports DDCMP and BISYNC protocols.
        </p>
        <p>DECMD is asserted by writing a '1' to DECMD.</p>
        <p>DECMD is negated by:
          <ol>
            <li>Writing a '0' to DECMD, or</li>
            <li>Asserting <em>Controller Clear</em> (TXCSR[INIT] = '1'), or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1').</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>14<br>-<br>13</td>
      <td>-</td>
      <td>W</td>
      <td align="left">
        <p>Reserved</p>
        <p>Writes ignored.</p>
        <p>Always read as zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>12</td>
      <td>SSM</td>
      <td>R/W</td>
      <td align="left">
        <p>Secondary Station Mode</p>
        <p>This bit is used in SLDC mode only. It is cleared in DDCMP and
          BISYNC modes. If set, only messages with the correct secondary
          address are presented to the program. If cleared, all characters
          after the last flag character are presented to the program.
        </p>
        <p>SSM is asserted by writing a '1' to SSM.</p>
        <p>SSM is negated by:
          <ol>
            <li>Writing a '0' to SSM, or</li>
            <li>Asserting <em>Controller Clear</em> (TXCSR[INIT] = '1'), or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1').</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>11<br>-<br>10</td>
      <td>-</td>
      <td>W</td>
      <td align="left">
        <p>Reserved</p>
        <p>Writes ignored.</p>
        <p>Always read as zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>9</td>
      <td>CRCI</td>
      <td>W</td>
      <td align="left">
        <p>CRC Inhibit</p>
        <p>This bit modifies the operation of the receiver and transmitter
          state machine to inhibit the transmission of the CRC and the
          testing of the received CRC.
        </p>
        <p>CRCI is asserted by writing a '1' to CRCI.</p>
        <p>CRCI is negated by:
          <ol>
            <li>Writing a '0' to CRCI, or</li>
            <li>Asserting <em>Controller Clear</em> (TXCSR[INIT] = '1'), or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1').</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>8</td>
      <td>-</td>
      <td>W</td>
      <td align="left">
        <p>Reserved</p>
        <p>Writes ignored.</p>
        <p>Always read as zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>7:0</td>
      <td>SYNADR</td>
      <td>R/W</td>
      <td align="left">
        <p>DDCMP Sync Character / Secondary Station Address</p>
        <p>When in DDCMP Mode (PARCSR[DECMD] = '1'), SYNADR is set to
          the SYN character and is used by the receiver to synchronize to the
          data stream.
        </p>
        <p>In SDLC/ADCCP mode and Secondary station mode, this parameter is
          loaded with the Secondary Station Address which immediately
          follows the Flag Character. If the character after Flag Character
          matches the contents of this field, then receiver synchronization
          occurs. If it mismatches, the receiver continues to search for a
          proper synchronization sequence and the message is dropped.
        </p>
        <p>SYNADR is negated by:
          <ol>
            <li>Writing a '0' to SYNADR, or</li>
            <li>Asserting <em>Controller Clear</em> (TXCSR[INIT] = '1'), or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1').</li>
          </ol>
        </p>
        <p>Note: This parameter is not used by the transmitter.</p>
      </td>
    </tr>
  </tbody>
</table>

<h3>17.2.4 DUP: Transmitter Control/Status Register (TXCSR)</h3>

<p>The TXCSR provides most of the control and status applicable to the
  transmitter operation; it also contains the bits to control the
  DUP11 operation in maintenance mode.
</p>

<p>The TXCSR is read/write and is byte addressable.</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/dup11/txcsr.png">
  <figcaption><b>Figure 132 - DUP: Transmitter Control/Status Register (TXCSR)</b></figcaption>
</figure>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 103 - DUP: TX Control/Status Register (TXCSR) - IO Address 760304</b></th></tr>
  <thead>
    <col width="51">
    <col width="79">
    <col width="41">
    <col width="41">
    <col width="814">
    <tr align="center">
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <td colspan="2"><b>Description</b></td>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>15</td>
      <td>TXDLE</td>
      <td>R</td>
      <td colspan="2" align="left">
        <p>Data Late Error</p>
        <p>TXDLE indicates that the transmitter serial port has
          underrun and there is no data available for the next character.
        </p>
        <p>TXDLE is asserted when no data is available
          (TXCSR[TXDONE] = '1'). This status is sampled in the middle
          of the last bit of the character being sent.
        </p>
        <p>TXDLE is negated by:
          <ol>
            <li>Starting a new message (TXDBUF[TXSOM] transitions to
              asserted), or
            </li>
            <li>Asserting <em>Controller Clear</em> (TXCSR[INIT] = '1'),
              or
            </li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1').</li>
          </ol>
        </p>
        <p>When this occurs in SDLC mode, the transmitter sends an abort
          character and terminates the transmission.
        </p>
        <p>When this occurs in DDCMP mode, the transmitter goes to a “Mark
          Hold” state, where the transmitter sends a sequence of ones until
          a new message is started.
        </p>
        <p>Writes ignored.</p>
      </td>
    </tr>
    <tr align="center">
      <td>14</td>
      <td>MDO</td>
      <td>R</td>
      <td colspan="2" align="left">
        <p>Maintenance Data Out</p>
        <p>When configured for Internal Maintenance Mode (TXCSR[MSEL] = 2),
          this bit reflects the transmitter output. This is used by the
          diagnostic program to test the transmitter.
        </p>
        <p>Writes ignored.</p>
    </tr>
    <tr align="center">
      <td>13</td>
      <td>MCO</td>
      <td>R/W</td>
      <td colspan="2" align="left">
        <p>Maintenance Clock Out</p>
        <p>When configured for Internal Maintenance Mode (TXCSR[MSEL] = 2),
          this bit provides the transmitter and receiver clock and allows
          the diagnostic software to single-step the transmitter and
          receiver hardware.
        </p>
        <p>A 0-to-1 transition of this bit causes the transmitter to
          transfer one bit of information to the serial line.
        </p>
        <p>A 1-to-0 transition of this bit causes the receiver to shift
          the contents of the receiver shift register and sample the serial
          input line.
        </p>
        <p>MCO is asserted by writing a '1' to MCO.</p>
        <p>MCO is negated by:
          <ol>
            <li>Writing a '0' to MCO, or</li>
            <li>Asserting <em>Controller Clear</em> (TXCSR[INIT] = '1'),
              or
            </li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1').</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td rowspan="5"><p>12<br>-<br>11</p></td>
      <td rowspan="5"><p>MSEL</p></td>
      <td rowspan="5"><p>R/W</p></td>
      <td colspan="2" align="left">
        <p>Maintenance Mode Select.</p>
        <p>The MSEL bits are asserted by writing ones to MSEL.</p>
        <p>The MSEL bits is negated by:
          <ol>
            <li>Writing zeros to MSEL, or</li>
            <li>Asserting <em>Controller Clear</em> (TXCSR[INIT] = '1'),
              or
            </li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1').</li>
          </ol>
        </p>
        <p>The various modes are detailed below:<p>
      </td>
    </tr>
    <tr align="center">
      <td>0</td>
      <td align="left">
        <p>User Mode (USER)<p>
        <p>This is the normal operating mode. In this mode, there is no
          loopback, internal or external, and the modem provides the clock
          signal for the DUP11 serial interface.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>1</td>
      <td align="left">
        <p>System Test Mode (SYS)</p>
        <p>This mode performs an external loopback. A modem is not
          required. In this mode, the clock signal for the DUP11 serial
          interface which is normally provided by the modem is generated
          internally by the DUP11. The modem control signals and transmit/
          received data signals must be looped back by an external device.
          In a DEC KS10 system, the “H325 Turn Around Connector” provided
          this loopback mechanism.
        </p>
        <p>The description of this bit in Table 3-5 of the document
          entitled “DUP11 Bit Synchronous Interface User's Manual
          (EK-DUP11-0P-002)” is incorrect. Similarly, the description of
          this bit in the document entitled “DUP11 Bit Synchronous
          Interface Maintenance Manual (EK-DUP11-MM-003)” is incorrect.
          It is correctly detailed in Table 4-2 of the latter document.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>2</td>
      <td align="left">
        <p>Internal Maintenance Mode (INT)</p>
        <p>In this mode, the KS10 bit-bangs the serial clock which allows
          the KS10 to single-step data through both the serial transmitter
          and receiver interfaces. The modem control signals and transmit/
          received data signals must be looped back by an external device.
          In a DEC KS10 system, the “H325 Turn Around Connector” provided
          this loopback mechanism.
        </p>
        <p>The description of this bit in Table 3-5 of the document
          entitled “DUP11 Bit Synchronous Interface User's Manual
          (EK-DUP11-0P-002)” is incorrect. Similarly, the description of
          this bit in the document entitled “DUP11 Bit Synchronous
          Interface Maintenance Manual (EK-DUP11-MM-003)” is incorrect.
          It is correctly detailed in Table 4-2 of the latter document.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>3</td>
      <td align="left">
        <p>External Maintenance Mode (EXT)</p>
        <p>This mode performs an internal loopback. In this mode, all of
          the loopback, clock and data, is performed onboard the DUP11.
          It cannot check external interfaces.
        </p>
        <p>The description of this bit in Table 3-5 of the document
          entitled “DUP11 Bit Synchronous Interface User's Manual
          (EK-DUP11-0P-002)” is incorrect. Similarly, the description of
          this bit in the document entitled “DUP11 Bit Synchronous
          Interface Maintenance Manual (EK-DUP11-MM-003)” is incorrect.
          It is correctly detailed in Table 4-2 of the latter document.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>10</td>
      <td>MDI</td>
      <td>R/W</td>
      <td colspan="2" align="left">
        <p>Maintenance Data In</p>
        <p>When configured for Internal Maintenance Mode (TXCSR[MSEL] = 2),
          this bit can be used as the receiver serial input.
        </p>
        <p>When this bit is set and the Maintenance Clock Out (TXCSR[MCO])
          bit makes a 1-to-0 transition, a logical 1 is transferred into
          the receiver shift register.
        </p>
        <p>MDI is asserted by writing a '1' to MDI.</p>
        <p>MDI is negated by:
          <ol>
            <li>Writing a '0' to MDI, or</li>
            <li>Asserting <em>Controller Clear</em> (TXCSR[INIT] = '1'),
              or
            </li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1').</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>9</td>
      <td>TXACT</td>
      <td>R</td>
      <td colspan="2" align="left">
        <p>Transmitter Active</p>
        <p>TXACT is asserted when the transmitter begins sending
          data on the serial output.
        </p>
        <p>TXACT is negated when:
          <ol>
            <li>Send is negated, or</li>
            <li>Asserting <em>Controller Clear</em> (TXCSR[INIT] = '1'),
              or
            </li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1').</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>8</td>
      <td>INIT</td>
      <td>W</td>
      <td colspan="2" align="left">
        <p>Device Reset (or <em>Controller Clear</em>).</p>
        <p>Asserting INIT does the following:
          <ol>
            <li>Resets Data Set Change A  (RXCSR[DSCHGA]), and</li>
            <li>Resets Receiver Interrupt Enable (RXCSR[RXIE]), and</li>
            <li>Resets Secondary Transmitted Data (RXCSR[SECTX]), and</li>
            <li>Resets Request To Send (RXCSR[RTS]), and</li>
            <li>Resets Data Terminal Ready (RXCSR[DTR]), and</li>
            <li>Resets Data Set Change B (RXCSR[DSCHGB]), and</li>
            <li>Resets Maintenance Clock Out (TXCSR[MCO]), and</li>
            <li>Resets Maintenance Select (TXCSR[MSEL]), and</li>
            <li>Resets Maintenance Data In (TXCSR[MDI]), and</li>
            <li>Sets Transmitter Done (TXCSR[TXDONE]), and</li>
            <li>Resets Transmitter Interrupt Enable (TXCSR[TXIE]), and</li>
            <li>Resets Send (TXCSR[SEND]), and</li>
            <li>Resets Transmit Abort (TXDBUF[ABRT]), and</li>
            <li>Resets Transmit End of Message (TXDBUF[TXEOM]), and</li>
            <li>Resets Transmit Start of Message (TXDBUF[TXSOM]), and</li>
            <li>Resets  Transmitter Data Buffer (TXDBUF[TXDBUF]).</li>
          </ol>
        </p>
        <p>INIT is always read as zero</p>
      </td>
    </tr>
    <tr align="center">
      <td>7</td>
      <td>TXDONE</td>
      <td>R</td>
      <td colspan="2" align="left">
        <p>Transmitter Done</p>
        <p>TXDONE reports the state of the transmitter.</p>
        <p>TXDONE is asserted when:
          <ol>
            <li>A character is transferred from Transmitter Data Buffer
              (TXDBUF[TXDBUF]) to the transmit shift register, or
            </li>
            <li>In SDLC Mode and a FLAG character has completed sending with
              the SEND bit asserted, or
            </li>
            <li>SDLC Mode and an ABORT character has completed sending with
              the SEND bit asserted, or
            </li>
            <li>Asserting <em>Controller Clear</em> (TXCSR[INIT] = '1', or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI]).</li>
          </ol>
        </p>
        <p>TXDONE is negated by:
          <ol>
            <li>Writing to the Transmitter Data Buffer (TXDBUF[TXDBUF])
              or
            </li>
            <li>TXACT transitions to inactive. This occurs at the end
              of the data transmission.
            </li>
        </p>
        </ol>
        <p>Writes ignored.</p>
      </td>
    </tr>
    <tr align="center">
      <td>6</td>
      <td>TXIE</td>
      <td>R/W</td>
      <td colspan="2" align="left">
        <p>Transmitter Interrupt Enable</p>
        <p>TXIE enables the transmitter interrupts.</p>
        <p>TXIE is asserted by writing a '1' to TXIE.</p>
        <p>TXIE is negated by:
          <ol>
            <li>Writing a '0' to TXIE, or</li>
            <li>Asserting <em>Controller Clear</em> (TXCSR[INIT] = '1'),
              or
            </li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1').</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>5</td>
      <td>-</td>
      <td>R</td>
      <td colspan="2" align="left">
        <p>Reserved</p>
        <p>Writes ignored.</p>
        <p>Always read as zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>4</td>
      <td>SEND</td>
      <td>R/W</td>
      <td colspan="2" align="left">
        <p>Send</p>
        <p>This bit should remain set until the TXEOM bit is loaded into
          the TXDBUF. If this bit is cleared at any other time, the current
          character is finished and the transmitter output goes to a mark
          hold state.
        </p>
        <p>If SEND is cleared while TXEOM is still asserted, the current
          character being transmitted is completed. Following this
          character, and depending on the protocol being used, any
          necessary CRC and/ or control characters are transmitted.
        </p>
        <p>SEND is asserted by writing a '1' to SEND.</p>
        <p>SEND is negated by:
          <ol>
            <li>Writing a '0' to SEND, or</li>
            <li>Asserting <em>Controller Clear</em> (TXCSR[INIT] = '1'),
              or
            </li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1').</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>3</td>
      <td>HDX</td>
      <td>R/W</td>
      <td colspan="2" align="left">
        <p>Half-Duplex Mode</p>
        <p>Not implemented.</p>
        <p>HDX is asserted by writing a '1' to HDX.</p>
        <p>HDX is negated by:
          <ol>
            <li>Writing a '0' to HDX, or</li>
            <li>Asserting <em>Controller Clear</em> (TXCSR[INIT] = '1'),
              or
            </li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1').</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>2-0</td>
      <td>-</td>
      <td>R</td>
      <td colspan="2" align="left">
        <p>Reserved</p>
        <p>Writes ignored.</p>
        <p>Always read as zero.</p>
      </td>
    </tr>
  </tbody>
</table>

<h3>17.2.5 DUP: Transmitter Data Buffer (TXDBUF)</h3>

<p>The high byte of this register contains the transmitter control
  and status information, plus two status bits from the Receiver CRC
  Register and Transmitter CRC Register.
</p>

<p>The low byte provides the transmitter data buffer that contains
  the information to be transmitted.
</p>

<p>The TXDBUF is read/write and is byte addressable.</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/dup11/txdbuf.png">
  <figcaption><b>Figure 133 - DUP: Transmitter Data Buffer (TXDBUF)</b></figcaption>
</figure>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 104 - DUP: TX Data Buffer (TXDBUF) - IO Address 760306</b></th></tr>
  <thead>
    <col width="51">
    <col width="79">
    <col width="41">
    <col width="855">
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
      <td>-</td>
      <td>R</td>
      <td align="left">
        <p>Reserved</p>
        <p>Writes ignored.</p>
        <p>Always read as zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>14</td>
      <td>RXCRC</td>
      <td>R</td>
      <td align="left">
        <p>Receiver CRC Register LSB.</p>
        <p>This bit contains the LSB of the Receiver CRC Register when
          configured Internal Maintenance Mode (TXCSR[MSEL] = 3). In all
          other modes, this register is zero.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>13</td>
      <td>-</td>
      <td>R</td>
      <td align="left">
        <p>Reserved</p>
        <p>Writes ignored.</p>
        <p>Always read as zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>12</td>
      <td>TXCRC</td>
      <td>R</td>
      <td align="left">
        <p>Transmitter CRC Register LSB.</p>
        <p>This bit contains the LSB of the Transmitter CRC Register when
          configured Internal Maintenance Mode (TXCSR[MSEL] = 3). In all
          other modes, this register is zero.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>11</td>
      <td>MNTT</td>
      <td>R</td>
      <td align="left">
        <p>Maintenance Timer</p>
        <p>This bit is used as a timing reference for the diagnostics.</p>
        <p>The diagnostic appears to use this signal as a delay reference
          for the modem control signals. For example, the Ring Indication
          Line has a 10 millisecond debounce period. The diagnostic changes
          the state of the line and waits, using this timer, before checking
          the input state.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>10</td>
      <td>TXABRT</td>
      <td>R/W</td>
      <td align="left">
        <p>Transmit Abort</p>
        <p>When this bit is asserted, an Abort Sequence is transmitted after
          the current character sent, if a character is in-process. The SEND
          bit should be asserted when the Abort Sequence is transmitted.
          TXDONE is set at the end of the Abort Sequence.
        </p>
        <p>TXABRT is asserted by writing a '1' to TXABRT.</p>
        <p>TXABRT is negated by:
          <ol>
            <li>Writing a '0' to TXABRT, or</li>
            <li>Asserting <em>Controller Clear</em> (TXCSR[INIT] = '1'),
              or
            </li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1').</li>
          </ol>
        </p>
        <p>Note: In the DUP11 implementation, an Abort Sequence is a sequence
          of more 8 contiguous ones.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>9</td>
      <td>TXEOM</td>
      <td>R/W</td>
      <td align="left">
        <p>Transmit End of Message</p>
        <p>Asserting this bit causes the contents of the CRC register to be
          transmitted after the current character.
        </p>
        <p>TXEOM is asserted by writing a '1' to TXEOM.</p>
        <p>TXEOM is negated by:
          <ol>
            <li>Writing a '0' to TXEOM, or</li>
            <li>Asserting <em>Controller Clear</em> (TXCSR[INIT] = '1'),
              or
            </li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1').</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>8</td>
      <td>TXSOM</td>
      <td>R/W</td>
      <td align="left">
        <p>Transmit Start of Message.</p>
        <p>In SDLC Mode, asserting TXSOM causes a Flag Character to be
          sent. If the TXDBUF[TXSOM] bit is still asserted at the end of the
          character, another Flag Character will be sent. At the end of each
          flag character, the CRC register is reset. The Flag Character is
          generated by the USRT transmitter – it does not come from the
          TXDBUF[TXDAT] register.
        </p>
        <p>In DDCMP Mode, asserting this bit causes the CRC register to be
          initialized at the end of each character that is transmitted.
          This is the only difference between data and SYN characters as
          they both come from the TXDBUF[TXDAT]
          register.
        </p>
        <p>TXSOM is asserted by writing a '1' to TXSOM.</p>
        <p>TXSOM is negated by:
          <ol>
            <li>Writing a '0' to TXSOM, or</li>
            <li>Asserting <em>Controller Clear</em> (TXCSR[INIT] = '1'),
              or
            </li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1').</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>7-0</td>
      <td>TXDAT</td>
      <td>R/W</td>
      <td align="left">
        <p>Transmit Data</p>
        <p>TXDAT is asserted by writing ones to TXDAT.</p>
        <p>TXDAT is negated by:
          <ol>
            <li>Writing a zeros to TXDAT, or</li>
            <li>Asserting <em>Controller Clear</em> (TXCSR[INIT] = '1'),
              or
            </li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1').</li>
          </ol>
        </p>
      </td>
    </tr>
  </tbody>
</table>

<h2>17.3 DUP: Interrupts</h2>

<h3>17.3.1 DUP: Receiver Interrupt</h3>

<h3>17.3.2 DUP: Transmitter Interrupt</h3>

<h2>17.4 DUP: DSDUA Transcript</h2>

<p>A transcript of the DUP11 Diagnostic Tests is included below:</p>

<pre>

SMMON CMD - DSDUA

DSDUA DECSYSTEM 2020 DUP-11 DIAGNOSTICS
VERSION 0.2, SV=0.3, CPU#=2020, MCV=130, MCO=470, HO=0, KASW=003740 000000

TTY SWITCH CONTROL ? - 0,S OR Y <CR> - 0
SWITCHES = 000000 000000


'COMMAND MODE' IS INDICATED WHEN THE PROGRAM TYPES
 AN "*" AT THE LEFT SIDE OF THE TERMINAL. TO RE-START
THE ONCE ONLY DIALOG FROM 'COMMAND MODE' TYPE "&".

IS THE DUP-11 UNIT #1 OR #2 ?1

DO YOU WANT A MAP OF THE DUP-11 STATUS ? Y OR N <CR> - Y

IS THE H325 TURN AROUND CONNECTER IN PLACE ? Y OR N <CR> - Y
* INITIAL DUP STATUS MAP *

UNIBUS ADAPTER IS #03
DUP11 IS          #01


********************
RXCSR :000000 041002
RXDBUF:000000 000000
TXCSR :000000 000200
TXDBUF:000000 000000
UASTAT:000000 002000


TYPE ? TO GET FORMAT ON (TERMINAL), OR % TO GET SUMMARY OF CONTROLLER
TESTS, (SEE TEXT FILE FOR CONTROL OF SUMMARY OUTPUT DEVICE SELECTION.)

*%


TEST.1-- *REGISTER ACCESS TEST*
TEST.2-- *TXCSR REGISTER R/W TEST*
TEST.3-- *TXCSR HI-BYTE TEST*
TEST.4-- *TXCSR LO-BYTE TEST*
TEST.5-- *TXCSR CLEAR TEST (MRESET)*
TEST.6-- *TXCSR CLEAR TEST (UBINIT)*
TEST.7-- *RXCSR REGISTER R/W TEST*
TEST.10-- *RXCSR HI-BYTE TEST*
TEST.11-- *RXCSR LO-BYTE TEST*
TEST.12-- *RXCSR CLEAR TEST (MRESET)*
TEST.13-- *RXCSR CLEAR TEST (UBINIT)*
TEST.14-- *TXDBUF REGISTER R/W TEST*
TEST.15-- *TXDBUF CLEAR TEST (MRESET)*
TEST.16-- *TXDBUF CLEAR TEST (UBINIT)*
TEST.17-- *PARCSR/RXDBUF CLEAR TEST (MRESET)*
TEST.20-- *PARCSR/RXDBUF CLEAR TEST (UBINIT)*
TEST.21-- *PARCSR REGISTER WRITE/RXDBUF READ TEST*
TEST.22-- *TXCSR REGISTER READ ONLY TEST*
TEST.23-- *RXCSR REGISTER READ ONLY TEST*
TEST.24-- *TXCSR 0'S DISTURB TEST*
TEST.25-- *TXDBUF 0'S DISTURB TEST*
TEST.26-- *RXCSR 0'S DISTURB TEST*
TEST.27-- *RXDBUF 0'S DISTURB TEST*
TEST.30-- *SYSTEM TEST MODE/FREE RUNNING CLOCK TEST*
TEST.31-- *INTERNAL MAINT MODE/STATIC XMITTER FCNS (SEND-TXDONE-TSOM)*
TEST.32-- *INTERNAL MAINT MODE/STATIC XMITTER FCNS (TXDBUF-TXACT-
           TSOM-TRANSMITTED DATA-TXDONE)*
TEST.33-- *INTERNAL MAINT MODE/IDLE FLAGS TEST*
TEST.34-- *INTERNAL MAINT MODE/BASIC XMITTER TEST*
TEST.35-- *INTERNAL MAINT MODE/ABORT SEQUENCE TEST*
TEST.36-- *MAINT MODE/DATA UNDER-RUN TEST*
TEST.37-- *INTERNAL MAINT MODE/'SEND//TEOM' INTERACTION TEST
           (WITHOUT BIT STUFF)*
TEST.40-- *INTERNAL MAINT MODE/'SEND/TEOM' INTERACTION TEST
           (WITH BIT STUFF)*
TEST.41-- *INTERNAL MAINT MODE/'DATA UNDER-RUN'TEST*
TEST.42-- *INTERNAL MAINT MODE/'TSOM//TEOM'TEST*
TEST.43--*INTERNAL MAINT MODE (TEST OF THE BCC OPERATION
          USING CRC.CCITT FOR THE POLYNOMIAL)TEST*
TEST.44-- *INTERNAL MAINT MODE/RCVR EN-RCVR ACTIVE-RSOM
           (PRIMARY MODE) TEST*
TEST.45-- *INTERNAL MAINT MODE/RCVR EN-RCVR ACTIVE-RSOM
           (SECONDARY MODE) TEST*
TEST.46-- *INTERNAL MAINT MODE/'REOMM//RXDONE' (PRIMARY MODE) TEST*
TEST.47-- *INTERNAL MAINT MODE/'REOM//RXDONE'
           (SHARED ZERO BIT IN FLAG-PRIMARY MODE)TEST*
TEST.50--*INTERNAL MAINT MODE/'REOM//RXDONE '(IN SECONDARY MODE) TEST *
TEST.51--*INTERNAL MAINT MODE /'ABORT//RXDONE' (PRIMARY MODE) TEST*
TEST.52--*INTERNAL MAINTNANCE MODE /'ABORT//RXDONE'
          (SECONDARY MODE) TEST*
TEST.53--*INTERNAL MAINTNANCE MODE /'RXDERR/OVRRUN' (PRIMARY MODE)TEST*
TEST.54--*INTERNAL MAINTNANCE MODE/'RXDERR//OVRRUN'(SECONDARY MODE)TEST*
TEST.55--*INTERNAL MAINT MODE/ 'TXDBUF//RXDBUF'
           (SPECIFIC DATA PATERNS THRU RECIEVER IN PRIMARY MODE) TEST*
TEST.56--*SYSTEM TEST MODE (VERIFY THAT THE DEVICE WILL WORK WITH ALL
          POSSIBLE SECONDARY STATION ADDRESSES)TEST*
TEST.57--*INTERNAL MAINTNANCE MODE(TEST OF THE BCC OPERATION USING
          CRC.CCITT FOR THE POLYNOMIAL)TEST*
TEST.60--*INTERNAL MAINT MODE (IDLE STATE) TEST*
TEST.61--*EXTERNAL MAINT MODE 'DTR//DSR!RING' TEST*
TEST.62--*EXTERNAL MAINT MODE 'RTS//CTS!CARDET' TEST*
TEST.63--*EXTERNAL MAINT MODE 'STD//SRD' TEST*
TEST.64--*EXTERNAL MAINT MODE (RXCSR) TEST*
TEST.65--*SYSTEM TEST MODE(TRANSMITTER INTERRUPT)TEST*
TEST.66--*SYSTEM TEST MODE(TRANSMITER INTERRUPT)TEST*
TEST.67--*EXTERNAL MAINT MODE(RECIEVER INTERRUPT)TEST*
TEST.70--*SYSTEM TEST MODE(RECIEVER INTERRUPT TEST)*
TEST.71--*SYSTEM TEST MODE(RECIEVER INTERRUPT) TEST*
TEST.72--*SYSTEM TEST MODE(INTERRUPTS)TEST*
TEST.73--*SYSTEM TEST MODE(INTERRUPT)TEST*
TEST.74--*SYSTEM TEST MODE 'RXDONE//INTERRUPT' TEST*
TEST.75--*SYSTEM TEST MODE 'TABORT//INTERRUPT' TEST*




*A
STARTING *BASIC REGISTER TESTING*
*ACCESSING REGISTER:000003760300
*ACCESSING REGISTER:000003760302
*ACCESSING REGISTER:000003760304
*ACCESSING REGISTER:000003760306
STARTING *REGISTER DISTURB TESTING*
STARTING *INTERNAL MAINTENANCE MODE (TRANSMITTER) TESTING*
STARTING *INTERNAL MAINTENANCE MODE (RECEIVER) TESTING*
STARTING *SYSTEM & EXTERNAL MAINTNANCE* TESTING
END PASS 1.

</pre>

<h2>17.5 DUP: FPGA Status</h2>

<p>The DSDUA diagnostics only tests the DUP11 in SDLC mode; it does
  not perform any testing in DDCMP mode.
  The documentation for DDCMP mode is somewhat limited.
</p>

<p>The diagnostic status is summarized below:</p>

<pre>
                           DIAGNOSTIC                              Result
------------------------------------------------------------------ ------
DSDUAB0 DECSYSTEM 2020 DUP-11 DIAGNOSTICS                          <span style="color: #00b050">Pass</span>

</pre>
<h1>18 KMC: KMC11 Microprocessor</h1>

<p>The KMC11 is a communications co-processor that is used to off-load
  DUP11 data movement tasks from the KS10 to the KMC11.
</p>

<p>The KS10 only supports a single KMC11; however, a single KMC11 can
  manage several DUP11 Synchronous Serial Interfaces.
</p>

<p>The KMC11 Verilog implementation is fully parameterized: the base
  IO address and the interrupt vector are controlled by module
  parameters.
</p>

<p>It should be noted that there are two somewhat incompatible versions
  of the KMC11: the KMC11A and the KMC11B. There is a programming manual
  for the KMC11A and a set of Engineering prints for the KMC11B.
  The KS10 diagnostics support the KMC11A.
</p>

<p>Between the two sets of documents and the DSKMA diagnostics,
  you can reverse engineer many of the implementation details.
</p>

<p>These documents are available for download from:</p>

<p>
  <a href="http://bitsavers.org/pdf/dec/unibus/KMC11_ProgMan.pdf">
    KMC11 Programmer's Manual (AA-4244B-TC)
  </a>
  </br>
  <a href="http://bitsavers.org/pdf/dec/unibus/MP01118_KMC11B_EngrDrws.pdf">
    KMC11B Field Maintenance Print Set (KMC11-B-1)
  </a>
</p>

<p>The KMC11A and the KMC11B are incompatible as follows:
  <ul>
    <li>The microcode loading procedure is completely different.
      On the KMC11A you must load the address and the load the
      instruction for each instruction.
      On the KMC11B the address will auto-increment after you load
      an instruction.
      This significantly reduces the time to load microcode.
    </li>
    <li>The KMC11A supports 1K words of microcode while the KMC11B
      supports 4K words of microcode.
    </li>
    <li>The KMC11A supports 1K bytes of data memory while the KMC11B
      supports 4K bytes of data memory.
    </li>
    <li>The KMC11B has additional status registers that can be read
      at upper INBUS* addresses.
    </li>
  </ul>
</p>

<p>Note: Only the KMC11A is supported by the KS10 diagnostics and by
  TOPS-10 and that is what is implemented.
</p>

<p>The KMC11 configuration is illustrated below:</P>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 105 - KMC: KMC11 Configuration</b></th></tr>
  <thead>
    <col width="150">
    <col width="150">
    <col width="150">
    <col width="150">
    <col width="150">
    <tr>
      <th>Device</th>
      <th>UBA</th>
      <th>Interrupt</th>
      <th>Interrupt<br>Vector</th>
      <th>Base<br>Address</th>
    </tr>
  </thead>
  <tr align="center">
    <td>KMC11 #1</td>
    <td>UBA 3</td>
    <td>5</td>
    <td>000540<br>000544</td>
    <td>760540</td>
  </tr>
</table>

<h2>18.1 KMC: KMC11 Register Summary</h2>

<p>These registers are visible to the KS10 processor.</p>

<p>A summary of KMC11 interface registers is summarized below:</p>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 106 - KMC: KMC11 Register Summary</b></th></tr>
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="450">
    <tr align="center">
      <th>IO Addr</th>
      <th>Register<br>Name</th>
      <th>Access</th>
      <th>Register Description</th>
    </tr>
  </thead>
  <tr align="center">
    <td>760540</td>
    <td>CSR0</td>
    <td>Byte (R/W)</td>
    <td align="left">Control and Status Register #0</td>
  </tr>
  <tr align="center">
    <td>760541</td>
    <td>CSR1</td>
    <td>Byte (R/W)</td>
    <td align="left">Control and Status Register #1</td>
  </tr>
  <tr align="center">
    <td>760542</td>
    <td>CSR2</td>
    <td>Byte (R/W)</td>
    <td align="left">Control and Status Register #2</td>
  </tr>
  <tr align="center">
    <td>760543</td>
    <td>CSR3</td>
    <td>Byte (R/W)</td>
    <td align="left">Control and Status Register #3</td>
  </tr>
  <tr align="center">
    <td>760544</td>
    <td>CSR4</td>
    <td>Byte (R/W)</td>
    <td align="left">Control and Status Register #4</td>
  </tr>
  <tr align="center">
    <td>760545</td>
    <td>CSR5</td>
    <td>Byte (R/W)</td>
    <td align="left">Control and Status Register #5</td>
  </tr>
  <tr align="center">
    <td>760546</td>
    <td>CSR6</td>
    <td>Byte (R/W)</td>
    <td align="left">Control and Status Register #6</td>
  </tr>
  <tr align="center">
    <td>760547</td>
    <td>CSR7</td>
    <td>Byte (R/W)</td>
    <td align="left">Control and Status Register #7</td>
  </tr>
</table>

<h3>18.1.1 KMC: Control and Status Registers</h3>

<p>The KMC11 Control and Status Registers are general purpose registers
  used for communications between the KS10 and the KMC11. These registers
  are implemented using multi-port memory so that they can be accessed
  by the KS10 and by the KMC11.
</p>

<p>These registers have no pre-defined purpose and can be used for
  anything.
</p>

<p>These registers are shadowed by a set of Maintenance Registers:
  specifically the Maintenance Register, the Maintenance Address
  Register, and the Maintenance Instruction Register. In general,
  these register are used for loading, controlling, and executing
  KMC11 microcode.
</p>

<p>These registers are read/write and are byte addressable.</p>

<p>These registers are illustrated below.</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/kmc11/kmc_ubaregs.png">
  <figcaption><b>Figure 134 - KMC: Register Set</b></figcaption>
</figure>

<h3>18.1.2 KMC: Maintenance Register</h3>

<p>The Maintenance Register is used for loading and controlling the
  operation of the KMC11.
</p>

<p>The Maintenance Register shadows the CSR1 register which exists
  in multi-port memory. Writes to that Unibus IO address go to both
  the Maintenance Register and to the CSR1 register in multi-port
  memory.
  Unibus IO reads return the value of the Maintenance Register - not CSR1.
</p>

<p>That implies that the KMC11 can observe the state of Maintenance
  Register. The KMC11 can modify the value of the value of CSR1 in
  the multi-port memory, but it cannot alter the state of the
  Maintenance Register.
</p>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 107 - KMC: Maintenance Register (KMCMAINT) – IO Address 760541</b></th></tr>
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="450">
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
      <td>RUN</td>
      <td>R/W</td>
      <td align="left">
        <p>RUN</p>
        <p>When RUN is asserted, the KMC11 begins to execute
          instructions.
        </p>
        <p>RUN is asserted by writing a '1'.</p>
        <p>RUN is negated by:
          <ol>
            <li>Writing a '0' to RUN, or</li>
            <li>Asserting <em>KMC11 Master Clear</em> (CSR1[MCLR]), or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI]).</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>14</td>
      <td>MCLR</td>
      <td>W</td>
      <td align="left">
        <p>Master Clear</p>
        <p>Asserting Master Clear has the following effect:
          <ol>
            <li>Effects the bits in the Maintenance Register as follows:
              <ol type="a">
                <li>Resets RUN, and</li>
                <li>Resets MCLR, and</li>
                <li>Resets CRAMWR, and</li>
                <li>Resets LUSTEP, and</li>
                <li>Resets LULOOP, and</li>
                <li>Resets CRAMOUT, and</li>
                <li>Resets CRAMIN, and</li>
                <li>Resets STEP.</li>
              </ol>
            </li>
            <li>Effects the bits in the MISC register as follows:
              <ol type="a">
                <li>Resets VECTXXX4, and</li>
                <li>Resets LAT, and</li>
                <li>Sets PGMCLK, and</li>
                <li>Resets BAI[17:16], and</li>
                <li>Resets ACLO, and</li>
                <li>Resets NXM, and</li>
              </ol>
            </li>
            <li>Effects the bits in the NPR register as follows:</li>
            <ol type="a">
              <li>Resets BYTEXFER</li>
              <li>Resets NPRO</li>
              <li>Resets BAEI[17:16]</li>
              <li>Resets NLXFER</li>
              <li>Resets NPRRQ</li>
            </ol>
            <li>Resets the ALU Zero-bit (Z), and</li>
            <li>Resets the ALU Carry-bit (C), and</li>
            <li>Resets the Branch Register (BRG), and</li>
            <li>Resets the Memory Address Register (MAR), and</li>
            <li>Resets the Program Counter (PC), and</li>
            <li>Resets the Maintenance Address Register, and</li>
            <li>Resets the Maintenance Instruction Register, and</li>
            <li>Resets all timing signals.</li>
          </ol>
        </p>
        <p>Asserting Master Clear does not alter the following:
          <ol>
            <li>The contents of the Multiport Memory, or</li>
            <li>The Control RAM (CRAM), or</li>
            <li>The Data Memory (MEM), or</li>
            <li>The scratchpad memory (SPR), or</li>
            <li>The state associated with NPR Requests, or</li>
            <li>The state associated with Interrupt Requests.</li>
          </ol>
        </p>
        <p>MCLR is always read as zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>13</td>
      <td>CRAMWR</td>
      <td>W</td>
      <td align="left">
        <p>CRAM Write</p>
        <p>This bit is used to write microcode into the Control RAM
          (CRAM).
        </p>
        <p>When CRAM Write CSR1[CRAMW] is asserted and CSR1[ROMOUT] is
          asserted, the contents of Maintenance Instruction Register is
          loaded into the CRAM at the address specified by Maintenance
          Address Register.
        </p>
        <p>CRAMWR is always read as zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>12</td>
      <td>LUSTEP</td>
      <td>R/W</td>
      <td align="left">
        <p>Line Unit Step</p>
        <p>LUSTEP is asserted by writing a '1' to LUSTEP.</p>
        <p>LUSTEP is negated by:
          <ol>
            <li>Writing a '0' to LUSTEP, or</li>
            <li>Asserting <em>KMC11 Master Clear</em> (CSR1[MCLR]), or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI]).</li>
          </ol>
        </p>
        <p>Note: I don't know what this does.</p>
      </td>
    </tr>
    <tr align="center">
      <td>11</td>
      <td>LULOOP</td>
      <td>R/W</td>
      <td align="left">
        <p>Line Unit Loopback</p>
        <p>LULOOP is asserted by writing '1' to LULOOP.</p>
        <p>LULOOP is negated by:
          <ol>
            <li>Writing a '0' to LULOOP, or</li>
            <li>Asserting <em>KMC11 Master Clear</em> (CSR1[MCLR]), or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI]).</li>
          </ol>
        </p>
        <p>Note: I don't know what this does.</p>
      </td>
    </tr>
    <tr align="center">
      <td>10</td>
      <td>CRAMOUT</td>
      <td>R/W</td>
      <td align="left">
        <p>CRAM Output</p>
        <p>When CRAM Output is negated:
          <ul>
            <li>Reads from SEL 4 return the contents of CSR4/5.</li>
            <li>Reads from SEL 6 return the contents of CSR6/7.</li>
            <li>The NPROD Register provides the data for an NPR output
              operation.
            </li>
          </ul>
        </p>
        <p>When CRAM Output is asserted:</p>
        <ul>
          <li>Reads from SEL 4 return the contents of the Maintenance
            Address Register.
          </li>
          <li>Reads from SEL 6 return the contents of the Maintenance
            Instruction Register.
          </li>
          <li>The Maintenance Address Register provides the data for an
            NPR output operation.
          </li>
        </ul>
        <p>CRAMOUT asserted by writing a '1' to CRAMOUT.</p>
        <p>CRAMOUT is negated by:
          <ol>
            <li>Writing a '0' to CRAMOUT, or</li>
            <li>Asserting <em>KMC11 Master Clear</em> (CSR1[MCLR]), or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI]).</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>9</td>
      <td>CRAMIN</td>
      <td>R/W</td>
      <td align="left">
        <p>CRAM Input (Control RAM Input)</p>
        <p>When CRAM Input is negated, single-stepped instructions
          execute the contents of the CRAM at the address pointed-to
          by the MAR.
        </p>
        <p>When CRAM Input is asserted, single-stepped instructions
          execute the contents of the Maintenance Instruction Register.
        </p>
        <p>CRAMIN is asserted by writing a '1' to CRAMIN.</p>
        <p>CRAMIN is negated by:
          <ol>
            <li>Writing a '0' to CRAMIN, or</li>
            <li>Asserting <em>KMC11 Master Clear</em> (CSR1[MCLR]), or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI]).</li>
          </ol>
        </p>
        <p>Once the Maintenance Instruction Register is loaded, it can
          either be stored into the CRAM by asserting CRAM Write or executed
          by asserting STEP.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>8</td>
      <td>STEP</td>
      <td>W</td>
      <td align="left">
        <p>Single Step Microprocessor</p>
        <p>When STEP is asserted, this bit steps the microprocessor
          through one instruction cycle.
        </p>
        <p>STEP is always read as zero.</p>
        <p>Note: The RUN bit should be negated before attempting to step
          the microprocessor.
        </p>
      </td>
    </tr>
  </tbody>
</table>

<p>The microcode is loaded into the KMC11 using the following procedure:
  <ol>
    <li>Assert only the CRAMOUT bit in CSR0, then</li>
    <li>Write the CRAM address into Maintenance Address Register (SEL 4),
      then
    </li>
    <li>Write the microcode instruction into Maintenance Instruction Register
      (SEL 6), then
    </li>
    <li>Assert CRAMWR (leaving CRAMOUT asserted) in CSR0.</li>
    <li>Negate CRAMWR (leaving CRAMOUT asserted) in CSR0.</li>
    <li>Repeat for each word of microcode.</li>
  </ol>
</p>

<p>The microcode may be verified using the following procedure:
  <ol>
    <li>Assert only the CRAMOUT bit in CSR0, then</li>
    <li>Write the CRAM address into Maintenance Address Register (SEL 4),
      then
    </li>
    <li>Read data from the Maintenance Instruction Register (SEL 6), then</li>
    <li>Clear CSR0.</li>
    <li>Repeat for each word of microcode.</li>
  </ol>
</p>

<p>A single microcode instruction may be executed by:
  <ol>
    <li>Assert only the CRAMIN bit is CSR0, then</li>
    <li>Write the microcode instruction into Maintenance Instruction
      Register (SEL 6), then
    </li>
    <li>Assert STEP (as well as CRAMIN) in CSR0, then</li>
    <li>Negate CRAMIN, CRAMOUT (if asserted), and STEP bits</li>
  </ol>
</p>

<h3>18.1.3 KMC: Maintenance Address Register</h3>

<p>The Maintenance Address Register is used to load microcode into the
  KMC11. Specifically, this register provides the address when microcode
  is written into the KMC11 Control RAM (CRAM).
</p>

<p>From the IO Bus (Unibus) perspective, the Maintenance Address Register
  shadows CSR4 and CSR5. Writes to SEL 4 are directed at both the CSRs and
  the Maintenance Address Register.
</p>

<p>When CSR1[CRAMOUT] is negated, reads to SEL 4 return the contents of
  CSR4 and CSR5. When CSR1[CRAMOUT] is asserted, reads to SEL 4 return
  the contents of the Maintenance Address Register.
</p>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 108 - KMC: Maintenance Address Register (KMCMAR) – IO Address 760544</b></th></tr>
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="450">
    <tr>
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>15-12</td>
      <td>-</td>
      <td>R</td>
      <td align="left">
        <p>Reserved</p>
        <p>Writes ignored</p>
        <p>Always read as zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>11-0</td>
      <td>ADDR</td>
      <td>R/W</td>
      <td align="left">
        <p>Control RAM Address</p>
        <p>The ADDR bits are modified by writing to ADDR.</p>
        <p>The ADDR bits are set to zero by:
          <ol>
            <li>Writing zeros to ADDR, or</li>
            <li>Asserting <em>KMC11 Master Clear</em> (CSR1[MCLR]), or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI]).</li>
          </ol>
        </p>
      </td>
    </tr>
  </tbody>
</table>

<h3>18.1.4 KMC: Maintenance Instruction Register</h3>

<p>The Maintenance Instruction Register is used to load microcode into
  the KMC11.
  Also, the KMC11 can execute a single instruction placed into this
  register.
</p>

<p>From the IO Bus (Unibus) perspective, the Maintenance Instruction
  Register shadows CSR6 and CSR7. Writes to SEL6 are directed at both
  the CSRs and the Maintenance Address Register.
</p>

<p>When CSR1[CRAMOUT] is negated, reads to SEL6 return the contents
  of CSR6 and CSR7.
  When CSR1[CRAMOUT] is asserted, reads to SEL6 return the contents
  of the Maintenance Instruction Register.
</p>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 109 - KMC: Maintenance Instruction Register (KMCMIR) – IO Address 760546</b></th></tr>
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="450">
    <tr>
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>15-0</td>
      <td>INST</td>
      <td>R/W</td>
      <td align="left">
        <p>Instruction</p>
        <p>These bits are modified by writing to INST.</p>
        <p>INST is reset to all zeros by:
          <ol>
            <li>Writing zeros to INST, or</li>
            <li>Asserting <em>KMC11 Master Clear</em> (CSR1[MCLR]), or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI]).</li>
          </ol>
        </p>
      </td>
    </tr>
  </tbody>
</table>

<h2>18.2 KMC: Microprocessor Registers</h2>

<p>The following registers are visible from the KMC11 and may or may
  not be visible to the KS10 depending on the register.
</p>

<h3>18.2.1 KMC: NPR Input Data (NPRID) Register</h3>

<p>The NPRID is destination for NPR Input operations.</p>

<p>NPRID is address 0/1 on the INBUS.

<h3>18.2.2 KMC: NPR Output Data (NPROD) Register</h3>

<p>The NPROD is source for NPR Output operations.

<p>NPROD is address 2/3 on the INBUS.

<h3>18.2.3 KMC: NPR Input Address (NPRIA) Register</h3>

<p>The NPRIA is source address for NPR Input operations.

<p>NPRIA is address 4/5 on the INBUS

<h3>18.2.4 KMC: NPR Output Address (NPROA) Register</h3>

<p>The NPROA is destination address for NPR Output operations.

<p>NPROA is address 6/7 on the INBUS.

<h3>18.2.5 KMC: CSR0 Register</h3>

<p>CSR0 is a general purpose register.

<p>CSR0 is address 0 on the INBUS*.

<h3>18.2.6 KMC: CSR1 Register</h3>

<p>CSR1 is a general purpose register.

<p>CSR1 is address 1 on the INBUS*.

<h3>18.2.7 KMC: CSR2 Register</h3>

<p>CSR2 is a general purpose register.

<p>CSR2 is address 2 on the INBUS*.

<h3>18.2.8 KMC: CSR3 Register</h3>

<p>CSR3 is a general purpose register.

<p>CSR3 is address 3 on the INBUS*.

<h3>18.2.9 KMC: CSR4 Register</h3>

<p>CSR4 is a general purpose register.

<p>CSR4 is address 4 on the INBUS*.

<h3>18.2.10 KMC: CSR5 Register</h3>

<p>CSR5 is a general purpose register.

<p>CSR5 is address 5 on the INBUS*.

<h3>18.2.11 KMC: CSR6 Register</h3>

<p>CSR6 is a general purpose register.

<p>CSR6 is address 6 on the INBUS*.

<h3>18.2.12 KMC: CSR7 Register</h3>

<p>CSR7 is a general purpose register.

<p>CSR7 is address 7 on the INBUS*.

<h3>18.2.13 KMC: NPR Control Register (KMCNPRC)</h3>

<p>The NPR Control Register is an 8-bit register in the KMC11
  Microprocessor that performs some basic IO. It is not addressable
  by the KS10 in any way.
</p>

<p>The NPR Control Register is as follows:</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/kmc11/kmc_nprc.png">
  <figcaption><b>Figure 135 - KMC: NPR Control Register (KMCNPRC)</b></figcaption>
</figure>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 110 - KMC: NPR Control Register (KMCNPRC)</b></th></tr>
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="450">
    <tr>
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>7</td>
      <td>BYTEXFER</td>
      <td>R/W</td>
      <td align="left">
        <p>Byte Transfer</p>
        <p>When BYTEXFER is asserted, NPR operations will be byte transfers;
          otherwise the NPR transfers will be 16-bit or 18-bit word
          transfers.
        </p>
        <p>BYTEXFER is asserted by writing a '1't o BYTEXFER.</p>
        <p>BYTEXFER is negated by:
          <ol>
            <li>Writing a '0' to BYTEXFER, or</li>
            <li>Asserting <em>KMC11 Master Clear</em> (CSR1[MCLR]), or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI]).</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>6</td>
      <td>MAR[10]</td>
      <td>R</td>
      <td align="left">
        <p>MAR[10]</p>
        <p>This provides access to the Memory Address Register bit 10.</p>
        <p>The KMC11 provides 1K of memory. This bit is set when the memory
          address increments (overflows) from the top of memory to the
          bottom of memory.
        </p>
        <p>Writes ignored.</p>
      </td>
    </tr>
    <tr align="center">
      <td>5</td>
      <td>MAR[8]</td>
      <td>R</td>
      <td align="left">
        <p>MAR[8]</p>
        <p>This provides access to the Memory Address Register bit 8.</p>
        <p>The memory address is segmented into 4x 256 byte pages. This bit
          is located at the page boundary. This is useful because the
          address increment can increment the page.
        </p>
        <p>Writes ignored.</p>
      </td>
    </tr>
    <tr align="center">
      <td>4</td>
      <td>NPRO</td>
      <td>R/W</td>
      <td align="left">
        <p>NPR Out</p>
        <p>When NPRO is asserted and NPRQ is asserted, the KMC11 will
          perform a NPR write operation. When NPRO is negated and NPRQ
          is asserted, the KMC11 will perform a NPR read operation.
        </p>
        <p>NPRO is asserted by writing a '1' to NPRO.</p>
        <p>This bit is negated by:
          <ol>
            <li>Writing a '0' to NPRO, or</li>
            <li>Asserting <em>KMC11 Master Clear</em> (CSR1[MCLR]), or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI]).</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>3-2</td>
      <td>BAEI[17:16]</td>
      <td>R/W</td>
      <td align="left">
        <p>Base Address Extension for NPR Reads (Bits 17:16)</p>
        <p>These bits provide the upper two bits of the NPR address
          during NPR read transactions.
        </p>
        <p>These bits are set by writing a ones.</p>
        <p>These bits are negated by:
          <ol>
            <li>Writing a zeros, or</li>
            <li>Asserting <em>KMC11 Master Clear</em> (CSR1[MCLR]), or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI]).</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>1</td>
      <td>NLXFER</td>
      <td>R/W</td>
      <td align="left">
        <p>Not Last Transfer</p>
        <p>When NLXFER is asserted, multiple NPR transactions can occur
          without renegotiating for access to the KS10 Backplane Bus.
          This is not implemented. Every NPR access is negotiated.
        </p>
        <p>NLXFER is assserted by writing a '1' to NLXFER.</p>
        <p>NLXFER is negated by:
          <ol>
            <li>Writing a '0' to NLXFER, or</li>
            <li>Asserting <em>KMC11 Master Clear</em> (CSR1[MCLR]), or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI]).</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>0</td>
      <td>NPRRQ</td>
      <td>R/W</td>
      <td align="left">
        <p>NPR Request</p>
        <p>Asserting this bit will start a single NPR transaction. When
          the NPR transaction is completed, this bit will automatically
          clear.
        </p>
      </td>
    </tr>
  </tbody>
</table>

<h3>18.2.14 KMC: MISC Register (KMCMISC)</h3>

<p>The MISC Register is an 8-bit register in the KMC11 Microprocessor
  that performs some basic IO. It is not addressable by the KS10 in
  any way.
</p>

<p>The MISC Register is as follows:</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/kmc11/kmc_misc.png">
  <figcaption><b>Figure 136 - KMC: MISC Register (KMCMISC)</b></figcaption>
</figure>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 111 - KMC: MISC Register (KMCMISC)</b></th></tr>
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="450">
    <tr>
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>7</td>
      <td>IRQO</td>
      <td>R/W</td>
      <td align="left">
        <p>Interrupt Request Out</p>
        <p>Asserting this bit creates an interrupt request to the KS10.</p>
        <p>IRQO is asserted by writing a '1' to IRQO.</p>
        <p>IRQO negated when the interrupt is acknowledged.</p>
      </td>
    </tr>
    <tr align="center">
      <td>6</td>
      <td>VECTXXX4</td>
      <td>R/W</td>
      <td align="left">
        <p>This selects between the two interrupt vectors. When this bit is
          asserted, the interrupt vector will be 000544 otherwise the
          interrupt vector will be 000540.</p>
        <p>VECTXXX4 is asserted by writing a '1' to VECTXXX4.</p>
        <p>VECTXXX4 is negated by:
          <ol>
            <li>Writing a '0' to VECTXXX4, or</li>
            <li>Asserting <em>KMC11 Master Clear</em> (CSR1[MCLR]), or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBASTAT[INI]).</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>5</td>
      <td>LAT</td>
      <td>R/W</td>
      <td align="left">
        <p>Latch</p>
        <p>This is just a bit that has no particular purpose</p>
        <p>LAT is asserted by writing a '1' to LAT.</p>
        <p>LAT is negated by:
          <ol>
            <li>Writing a '0' to LAT, or</li>
            <li>Asserting <em>KMC11 Master Clear</em> (CSR1[MCLR]), or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBASTAT[INI]).</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>4</td>
      <td>PGM</br>CLK</td>
      <td>R/W</td>
      <td align="left">
        <p>Retriggerable Timer</p>
        <p>This bit triggers a 50 microsecond re-triggerable timer. When
          triggered, the PGMCLK pin negates and remains negated for 50
          microseconds. If the PGMCLK pin is triggered while the timer is
          active, the timer is reset to 50 microseconds again.
        </p>
        <p>PGMCLK is asserted when:
          <ol>
            <li>The Timer expires, or</li>
            <li>Asserting <em>KMC11 Master Clear</em> (CSR1[MCLR]), or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBASTAT[INI]).</li>
          </ol>
        </p>
        <p>PGMCLK negated by writing a '1' when the timer is inactive.</p>
      </td>
    </tr>
    <tr align="center">
      <td>3-2</td>
      <td>BA[17:16]</td>
      <td>R/W</td>
      <td align="left">
        <p>DMA Read Bus Address 17:16</p>
        <p>These bits provide the upper two bits of the DMA address during
          DMA read transactions.</p>
        <p>These bits are asserted by writing ones.</p>
        <p>These bits is negated by:</p>
        <ol>
          <li>Writing zeros, or</li>
          <li>Asserting <em>KMC11 Master Clear</em> (CSR1[MCLR]), or</li>
          <li>Asserting <em>IO Bridge Clear</em> (UBASTAT[INI]).</li>
        </ol>
      </td>
    </tr>
    <tr align="center">
      <td>1</td>
      <td>ACLO</td>
      <td>R/W</td>
      <td align="left">
        <p>When ACLO is asserted, this indicates that the power is off for
          this device. When ACLO is asserted, the associated UBASR[PWR]
          bit is asserted.
        </p>
        <p>ACLO is asserted by writing a '1' to ACLO.</p>
        <p>ACLO is negated by:
          <ol>
            <li>Writing a '0' to ACLO, or</li>
            <li>Asserting <em>KMC11 Master Clear</em> (CSR1[MCLR]), or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBASTAT[INI]).</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>0</td>
      <td>NXM</td>
      <td>R</td>
      <td align="left">
        <p>Non-existent Memory</p>
        <p>Although the KS10 FPGA implements all memory, NXM will be asserted
          when a DMA access causes an IO Bus Bridge Paging Failure.
        </p>
        <p>NXM is asserted when the DMA operation times out waiting for
          a memory acknowledge.
        </p>
        <p>NXM is negated by:
          <ol>
            <li>Writing a '0' to NXM, or</li>
            <li>Asserting <em>KMC11 Master Clear</em> (CSR1[MCLR]), or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBASTAT[INI]).</li>
          </ol>
        </p>
      </td>
    </tr>
  </tbody>
</table>

<h2>18.3 KMC: DSKMA Transcript</h2>

<pre>
  SMMON CMD - DSKMA

  DSKMA DECSYSTEM 2020 KMC11 DIAGNOSTICS
  VERSION 0.1, SV=0.3, CPU#=2020, MCV=130, MCO=470, HO=0, KASW=003740 000000

  TTY SWITCH CONTROL ? - 0,S OR Y <CR> - 0
    SWITCHES = 000000 000000

    MEMORY MAP =
    FROM     TO          SIZE/K
    00000000 03777777       1024


    'COMMAND MODE' IS INDICATED WHEN THE PROGRAM
    TYPES AN "*" AT THE LEFT SIDE OF THE TERMINAL. TO RE-START
    FROM 'COMMAND MODE' TYPE "&".
    TYPE ? TO GET FORMAT ON (TERMINAL),
    OR % TO GET SUMMARY OF CONTROLLER TESTS.

    *%
    TEST.1--*REGISTER ACCESS TEST*
    TEST.2--*KMCSR CLEAR TEST*
    TEST.3--*REGISTER WRITE/DUAL READ TEST*
    TEST.4--*CONTROL STATUS REGISTER WRITE/READ (BIT0) TEST*
    TEST.5--*CONTROL STATUS REGISTER WRITE/READ (BIT1) TEST*
    TEST.6--*CONTROL STATUS REGISTER WRITE/READ (BIT2) TEST*
    TEST.7--*CONTROL STATUS REGISTER WRITE/READ (BIT5) TEST*
    TEST.10--*CONTROL STATUS REGISTER WRITE/READ (BIT6) TEST*
    TEST.11--*CONTROL STATUS REGISTER WRITE/READ (BIT7) TEST*
    TEST.12--*CONTROL STATUS REGISTER WRITE/READ (BIT9) TEST*
    TEST.13--*CONTROL STATUS REGISTER WRITE/READ (BIT11) TEST*
    TEST.14--*CONTROL STATUS REGISTER WRITE/READ (BIT12) TEST*
    TEST.15--*CONTROL OUT REGISTER WRITE/READ (BIT0) TEST*
    TEST.16--*CONTROL OUT REGISTER WRITE/READ (BIT1) TEST*
    TEST.17--*CONTROL OUT REGISTER WRITE/READ (BIT2) TEST*
    TEST.20--*CONTROL OUT REGISTER WRITE/READ (BIT6) TEST*
    TEST.21--*CONTROL OUT REGISTER WRITE/READ (BIT7) TEST*
    TEST.22--*CONTROL OUT REGISTER WRITE/READ (BIT12) TEST*
    TEST.23--*CONTROL OUT REGISTER WRITE/READ (BIT13) TEST*
    TEST.24--*PORT4 FLOATING BITS TEST*
    TEST.25--*PORT6 FLOATING BITS TEST*
    TEST.26--*CONTROL STATUS REGISTERS BYTE ADDRESSING WRITE/DUAL READ TEST*
    TEST.27--*MAINTENANCE INSTRUCTION REGISTER UBACLR TEST*
    TEST.30--*MAINTENANCE INSTRUCTION REGISTER MSTCLR TEST*
    TEST.31--*MICRO-PROCESSOR TEST*
    TEST.32--*MICRO PROCESSOR IBUS* REGISTER 0 WRITE/READ TEST*
    TEST.33--*MICRO PROCESSOR IBUS* REGISTER 2 WRITE/READ TEST*
    TEST.34--*MICRO PROCESSOR IBUS* REGISTER 4 WRITE/READ TEST*
    TEST.35--*MICRO PROCESSOR IBUS* REGISTER 5 WRITE/READ TEST*
    TEST.36--*MICRO PROCESSOR IBUS* REGISTER 10 WRITE/READ TEST*
    TEST.37--*MICRO PROCESSOR IBUS* REGISTER 11 WRITE/READ TEST*
    TEST.40--*MICRO PROCESSOR IBUS REGISTER 0 WRITE/READ TEST*
    TEST.41--*MICRO PROCESSOR IBUS REGISTER 1 WRITE/READ TEST*
    TEST.42--*MICRO PROCESSOR IBUS REGISTER 2 WRITE/READ TEST*
    TEST.43--*MICRO PROCESSOR IBUS REGISTER 3 WRITE/READ TEST*
    TEST.44--*MICRO PROCESSOR IBUS REGISTER 4 WRITE/READ TEST*
    TEST.45--*MICRO PROCESSOR IBUS REGISTER 5 WRITE/READ TEST*
    TEST.46--*MICRO PROCESSOR IBUS REGISTER 6 WRITE/READ TEST*
    TEST.47--*MICRO PROCESSOR IBUS REGISTER 7 WRITE/READ TEST*
    TEST.50--*MICRO PROCESSOR IBUS DUAL ADDRESS TEST*
    TEST.51--*MICRO PROCESSOR BR REGISTER WRITE/READ TEST*
    TEST.52--*SCRATCH PAD WRITE/READ TEST*
    TEST.53--*SCRATCH PAD DUAL ADDRESSING TEST*
    TEST.54--*VECTOR A INTERRUPT TEST*
    TEST.55--*VECTOR B INTERRUPT TEST*
    TEST.56--*HI PRIORITY INTERRUPT TEST*
    TEST.57--*LOW PRIORITY INTERRUPT TEST*
    TEST.60--*DATO NPR TEST*
    TEST.61--*DATI NPR TEST*
    TEST.62--*DATOB NPR TEST*
    TEST.63--*DATIB NPR TEST*
    TEST.64--*RANDOM MEM NPR TEST*
    TEST.65--*DATO TEST OF EA BITS 16 AND 17*
    TEST.66--*DATI TEST OF EA BITS 16 AND 17*
    TEST.67 --*DATI NPR NON-EXISTANT MEMORY TEST*
    TEST.70--*DATO NPR NON-EXISTANT MEMORY TEST*
    TEST.71--*FLOATING 1 MAIN MEMORY TEST*
    TEST.72--*FLOATING ZERO MAIN MEMORY TEST*
    TEST.73--*MAIN MEMORY DUAL ADDRESSING TEST*
    TEST.74--*MAR TEST*
    TEST.75--*ALU C BIT TEST*
    TEST.76--*(B) ALU TEST*
    TEST.77--*(A) ALU TEST*
    TEST.100--*(A+NOT B) ALU TEST*
    TEST.101--*(AB) ALU TEST*
    TEST.102--*(A+B) ALU TEST*
    TEST.103--*(A XOR B) ALU TEST*
    TEST.104--*(A PLUS B) ALU TEST*
    TEST.105--*(2A W/C) ALU TEST*
    TEST.106--*(A-B) ALU TEST*
    TEST.107--*(ADD W/C) ALU TEST*
    TEST.110--*(SUB W/C) ALU TEST*
    TEST.111--*(INC A) ALU TEST*
    TEST.112--*(2A) ALU TEST*
    TEST.113--*(A PLUSC) ALU TEST*
    TEST.114--*(2'S COMP SUB) ALU TEST*
    TEST.115--*(DEC A) ALU TEST*
    TEST.116--*(B) ALU TEST*
    TEST.117--*(A) ALU TEST*
    TEST.120--*(A + NOT B) ALU TEST*
    TEST.121--*(AB) ALU TEST*
    TEST.122--*(A+B) ALU TEST*
    TEST.123--*(A XOR B) ALU TEST*
    TEST.124--*(A PLUS B) ALU TEST*
    TEST.125--*(2A W/C) ALU TEST*
    TEST.126--*(A-B) ALU TEST*
    TEST.127--*(ADD W/C) ALU TEST*
    TEST.130--*(SUB W/C) ALU TEST*
    TEST.131--*(INC A) ALU TEST*
    TEST.132--*(2A) ALU TEST*
    TEST.133--*(A W/C) ALU TEST*
    TEST.134--*(2'S COMP W/C) ALU TEST*
    TEST.135--*(DEC A) ALU TEST*
    TEST.136.--*TEST OF PGM CLOCK BIT*
    TEST.137--*MICRO PROCESSOR NOISE TEST*
    TEST.140--*TEST OF BR RIGHT SHIFT*
    TEST.141--*CRAM TEST OF JUMP(I) ALWAYS*
    TEST.142--*CRAM TEST OF JUMP(I) ON C BIT SET*
    TEST.143--*CRAM TEST OF JUMP(I) ON Z BIT SET*
    TEST.144--*CRAM TEST OF JUMP(I) ON BR0 BIT SET*
    TEST.145--*CRAM TEST OF JUMP(I) ON BR1 BIT SET*
    TEST.146--*CRAM TEST OF JUMP(I) ON BR4 BIT SET*
    TEST.147--*CRAM TEST OF JUMP(I) ON BR7 BIT SET*
    TEST.150--*CRAM TEST OF JUMP(I) ON C BIT SET*
    TEST.151--*CRAM TEST OF JUMP(I) ON Z BIT SET*
    TEST.152--*CRAM TEST OF JUMP(I) ON BR0 BIT SET*
    TEST.153--*CRAM TEST OF JUMP(I) ON BR1 BIT SET*
    TEST.154--*CRAM TEST OF JUMP(I) ON BR4 BIT SET*
    TEST.155--*CRAM TEST OF JUMP(I) ON BR7 BIT SET*



    *A
    STARTTING REGISTER ACCESS & W-R TESTING
    STARTING MICRO PROCESSOR IBUS REG TESTS
    STARTING NPR TESTING
    STARTING MAIN MEMORY TESTING
    STARTING ALU TESTING
    STARTING JUMP(I) TESTING MICRO CODE WILL BE MODIFIED
    END PASS 1.

</pre>

<h2>18.4 KMC: Status</h2>

<p>The KMC11 is fully debugged and stable.</p>

<p>The diagnostic status is summarized below:</p>

<pre>
  DIAGNOSTIC                                                         Result
  ------------------------------------------------------------------ ------
  DSKMAA0 DECSYSTEM 2020 KMC11 DIAGNOSTICS                           <span style="color: #00b050">Pass</span>

</pre>
<!--
Copyright 2023 Rob Doyle
SPDX-License-Identifier: GPL-2.0
-->

<h1>19 UBE: Unibus Adapter Exerciser</h1>

<p>The Unibus Adapter Exerciser (UBE) is a device that is used to test
  the KS10 Unibus Adapter.
  As such, the UBE has been implemented as required to test the
  functionality of the UBA.
</p>

<p>There is virtually no engineering information available for the
  UBE available.
  The information provided here is reverse engineered from the DSUBA
  software and documentation.
</p>

<p>There are 12 known UBE devices. The UBE device is fully parameterized
  and can be configured as any of the UBE devices.
  The current firmware implements the first 4 UBE devices attached to UBA4.
  The DSUBA diagnostic searches for the UBE devices from the lowest
  IO address to the highest IO address and calls the first device to UBA1,
  calls the next device to UBA2. Therefore the IO assignments in the table
  below do not necessarily match the names that UBE inventory performs.
</p>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 112 - UBE: Unibus Adapter Exerciser Configuration</b></th></tr>
  <thead>
    <col width="187">
    <col width="187">
    <col width="187">
    <col width="187">
    <tr>
      <th>Device</th>
      <th>Interrupt (BR)</th>
      <th>Interrupt Vector</th>
      <th>Base Address</th>
    </tr>
  </thead>
  <tr align="center">
    <td>UBE #1</td>
    <td>Programmable</td>
    <td>000510</td>
    <td>770000</td>
  </tr>
  <tr align="center">
    <td>UBE #2</td>
    <td>Programmable</td>
    <td>000520</td>
    <td>770020</td>
  </tr>
  <tr align="center">
    <td>UBE #3</td>
    <td>Programmable</td>
    <td>000530</td>
    <td>770040</td>
  </tr>
  <tr align="center">
    <td>UBE #4</td>
    <td>Programmable</td>
    <td>000540</td>
    <td>770060</td>
  </tr>
  <tr align="center">
    <td>UBE #5</td>
    <td>Programmable</td>
    <td>000550</td>
    <td>770100</td>
  </tr>
  <tr align="center">
    <td>UBE #6</td>
    <td>Programmable</td>
    <td>000560</td>
    <td>770120</td>
  </tr>
  <tr align="center">
    <td>UBE #7</td>
    <td>Programmable</td>
    <td>000570</td>
    <td>770140</td>
  </tr>
  <tr align="center">
    <td>UBE #8</td>
    <td>Programmable</td>
    <td>000600</td>
    <td>770160</td>
  </tr>
  <tr align="center">
    <td>UBE #9</td>
    <td>Programmable</td>
    <td>000610</td>
    <td>770200</td>
  </tr>
  <tr align="center">
    <td>UBE #10</td>
    <td>Programmable</td>
    <td>000620</td>
    <td>770220</td>
  </tr>
  <tr align="center">
    <td>UBE #11</td>
    <td>Programmable</td>
    <td>000630</td>
    <td>770240</td>
  </tr>
  <tr align="center">
    <td>UBE #12</td>
    <td>Programmable</td>
    <td>000640</td>
    <td>770260</td>
  </tr>
</table>

<h2>19.1 UBE: Interface Registers</h2>

<p>These registers are visible to the KS10 processor</p>

<p>A summary of UBE interface registers is summarized below:</p>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 113 - UBE: Register Summary</b></th></tr>
  <thead>
    <col width="200">
    <col width="100">
    <col width="100">
    <col width="350">
    <tr>
      <th>IO Addr</th>
      <th>Register Name</th>
      <th>Access</th>
      <th>Register Description</th>
    </tr>
  </thead>
  <tr align="center">
    <td>Base + 0</td>
    <td>
      <a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Unibus-Adapter-Exerciser#ube-data-buffer-register-ubedb">UBEDB</a><br>
      <a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Unibus-Adapter-Exerciser#ube-data-buffer-register-ubedb">UBEDB1</a>
    </td>
    <td>Byte (R/W)</td>
    <td align="left">UBE Data Buffer Register</td>
  </tr>
  <tr align="center">
    <td>Base + 2</td>
    <td>
        <a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Unibus-Adapter-Exerciser#ube-cycle-count-register-ubecc">UBECC</a><br>
        <a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Unibus-Adapter-Exerciser#ube-cycle-count-register-ubecc">UBECC1</a>
    </td>
    <td>Byte (R/W)</td>
    <td align="left">UBE Cycle Count Register</td>
  </tr>
  <tr align="center">
    <td>Base + 4</td>
    <td>
        <a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Unibus-Adapter-Exerciser#ube-buffer-address-register-ubeba">UBEBA</a><br>
        <a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Unibus-Adapter-Exerciser#ube-buffer-address-register-ubeba">UBEBA1</a>
    </td>
    <td>Byte (R/W)</td>
    <td align="left">UBE Buffer Address Register</td>
  </tr>
  <tr align="center">
    <td>Base + 6</td>
    <td>
        <a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Unibus-Adapter-Exerciser#ube-controlstatus-register-1-ubecsr1">UBECSR1</a><br>
        <a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Unibus-Adapter-Exerciser#ube-controlstatus-register-1-ubecsr1">UBEC1A</a>
    </td>
    <td>Byte (R/W)</td>
    <td align="left">UBE Control/Status Register #1</td>
  </tr>
  <tr align="center">
    <td>Base + o10</td>
    <td>
        <a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Unibus-Adapter-Exerciser#ube-clear-error-register-ubeclr">UBECLR</a>
    </td>
    <td>Byte (R/W)</td>
    <td align="left">UBE Clear Error Register</td>
  </tr align="left">
  <tr align="center">
    <td>Base + o16</td>
    <td>
        <a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Unibus-Adapter-Exerciser#ube-controlstatus-register-2-ubecsr2">UBECSR2</a>
        <a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Unibus-Adapter-Exerciser#ube-controlstatus-register-2-ubecsr2">UBEC1B</a>
    </td>
    <td>Byte (R/W)</td>
    <td align="left">UBE Control/Status Register #2</td>
  </tr>
  <tr align="center">
    <td>770014</td>
    <td>
        <a href="https://github.com/KS10FPGA/KS10FPGA/wiki/Unibus-Adapter-Exerciser#ube-simultaneous-go-register-simgo">SIMGO</a>
    </td>
    <td>Byte (R/W)</td>
    <td align="left">Simultaneous GO Register</td>
  </tr>
</table>

<h3>19.1.1 UBE: Data Buffer Register (UBEDB)</h3>

<p>The UBE can test Unibus NPR (DMA) transfers between the UBE and KS10
  memory.
  When testing NPR transfers, the DB register is either a data source
  or data sink for the operation - depending on the direction of the transfer.
  The UBE can perform byte or word, input or output NPR operations.
</p>

<p>This register may be accessed as a byte or a word.</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/ube/ubedb.png">
  <figcaption><b>Figure 137 - UBE: Data Buffer Register (UBEDB)</b></figcaption>
</figure>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 114 - UBE: Data Buffer Register (UBEDB) – IO Offset 0</b></th></tr>
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="450">
    <tr>
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>15-0</td>
      <td>DB</td>
      <td>R/W</td>
      <td align="left">
        <p>Data Buffer</p>
        <p>This register is modified by writing to this register.</p>
        <p>The DB register is cleared by issuing an
          <em>IO Bridge Clear</em> (UBACSR[INI] = '1').
        </p>
      </td>
    </tr>
  </tbody>
</table>

<h3>19.1.2 UBE: Cycle Count Register (UBECC)</h3>

<p>The Cycle Count register is loaded with the two's complement of the
  number of NPR transfers to perform.
</p>

<p>The Cycle Count register is incremented by one each time an 16-bit
  or 18-bit word NPR occurs. The Cycle Count register is incremented
  by two every time a 36-bit (Fast Transfer Mode) NPR operation occurs.
</p>

<p>When the Cycle Count register is incremented to zero, the NPR
  operation is complete.
</p>

<p>This register may be accessed as a byte or a word.</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/ube/ubecc.png">
  <figcaption><b>Figure 138 - UBE: Cycle Count Register (UBECC)</b></figcaption>
</figure>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 115 - UBE: Cycle Count Register (UBECC) – IO Offset 2</b></th></tr>
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="450">
    <tr>
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>15-0</td>
      <td>CC</td>
      <td>R/W</td>
      <td align="left">
        <p>Cycle Count</p>
        <p>The Cycle Count register is modified by writing to this register
          and is incremented by one each time an 16-bit or 18-bit word NPR
          occurs. The Cycle register is also incremented by two every time
          a 36-bit (Fast Transfer Mode) NPR operation occurs.
        </p>
        <p>The Cycle Count register is cleared by issuing an
          <em>IO Bridge Clear</em> (UBACSR[INI] = '1').
        </p>
      </td>
    </tr>
  </tbody>
</table>

<h3>19.1.3 UBE: Buffer Address Register (UBEBA)</h3>

<p>The Buffer Address Register provides the starting virtual address of the
  KS10 memory for NPR reads and writes. The UBA Paging mechanisim converts
  this virtual address into the physical address for accessing the KS10 memory.
</p>

<p>After each 16-bit or 18-bit word is transferred, the address is
  incremented by two.
  After each 36-bit word is transferred in Fast Transfer Mode (FTM),
  the address is incremented by four.
  In Fast Transfer Mode, the 2 LSBs must be zero, or the UBA will
  generate an IO Page Fault as described in the section that details
  <a href="https://github.com/KS10FPGA/KS10FPGA/wiki/IO-Bus-Bridge#page-failure">
    IO Bridge Page Failures
  </a>.
</p>

<p>This register may be accessed as a byte or a word.</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/ube/ubeba.png">
  <figcaption><b>Figure 139 - UBE: Buffer Address Register (UBEBA</b></figcaption>
</figure>


<table border="1" align="center">
  <tr><th colspan=20><b>Table 116 - UBE: Buffer Address Register (UBEBA) – IO Offset 4</b></th></tr>
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="450">
    <tr>
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>15-0</td>
      <td>BA</td>
      <td>R/W</td>
      <td align="left">
        <p>Buffer Address</p>
        <p>The Buffer Address register is modified by writing to this
          register and incremented by two each time a 16-bit or 18-bit
          word is transferred. The Buffer Address register is also
          incremented by four each time a 36-bit word is transferred
          in Fast Transfer Mode (FTM).
        </p>
        <p>The BA register is cleared by issuing an
          <em>IO Bridge Clear</em> (UBACSR[INI] = '1').
        </p>
      </td>
    </tr>
  </tbody>
</table>

<h3>19.1.4 UBE: Control/Status Register #1 (UBECSR1)</h3>

<p>The UBE Control/Status Register #1 is the primary register that is
  used to control the operation of the UBE.
</p>

<p>This register controls NPR operations and controls the testing of
  various types interrupt operations.
</p>

<p>Some bits in the UBECSR1 are unknown: they either have no function or
  they are not tested by the DZUBA diagnostic. This is the best that
  can be done at this time. In some cases, I've made up names for the
  register bits in the register definition.
</p>

<p>This register may be accessed as a byte or a word.</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/ube/ubecsr1.png">
  <figcaption><b>Figure 140 - UBE: Control/Status Register #1 (UBECSR1)</b></figcaption>
</figure>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 117 - UBE: Control/Status Register #1 (UBECSR1) – IO Offset 6</b></th></tr>
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="450">
    <tr>
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>15</td>
      <td>ERR</td>
      <td>R</td>
      <td align="left">
        <p>Error</p>
        <p>The purpose of this bit is unknown.</p>
      </td>
    </tr>
    <tr align="center">
      <td>14</td>
      <td>UNK5</td>
      <td>R/W</td>
      <td align="left">
        <p>Unknown</p>
        <p>The purpose of this bit is unknown.</p>
        <p>The UNK5 register is asserted by writing a '1' to UNK5.</p>
        <p>The UNK5 register is negated by:
          <ol>
            <li>Writing a '0' to UNK5, or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1').</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>13</td>
      <td>UNK4</td>
      <td>R/W</td>
      <td align="left">
        <p>Unknown</p>
        <p>The purpose of this bit is unknown.</p>
        <p>The UNK4 register is asserted by writing a '1' to UNK4.</p>
        <p>The UNK4 register is negated by:
          <ol>
            <li>Writing a '0' to UNK4, or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1').</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>12</td>
      <td>UNK3</td>
      <td>R/W</td>
      <td align="left">
        <p>Unknown</p>
        <p>The purpose of this bit is unknown.</p>
        <p>The UNK3 register is asserted by writing a '1' to UNK3.</p>
        <p>The UNK3 register is negated by:
          <ol>
            <li>Writing a '0' to UNK3, or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1').</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>11</td>
      <td>FTM</td>
      <td>R/W</td>
      <td align="left">
        <p>Fast Transfer Mode</p>
        <p>In Fast Transfer Mode (FTM), even word transfers on Unibus are
          stored in the UBA and not immediately transferred to memory.
          When the odd word is accessed, the even word and odd word is
          transferred in a single 36-bit KS10 operation.
        </p>
        <p>The FTM register is asserted by writing a '1' to FTM.</p>
        <p>The FTM register is negated by:
          <ol>
            <li>Writing a '0' to FTM, or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1').</li>
          </ol>
        </p>
      </td>
    <tr align="center">
      <td>10</td>
      <td>XTCCO</td>
      <td>R/W</td>
      <td align="left">
        <p>Transfer Until Cycle Count Register Overflow</p>
        <p>When this bit is asserted, the UBE performs NPR operations until
          the UBECC register increments to zero or overflow.
        </p>
        <p><em>Note:</em> I could be completely wrong about the meaning of
          this bit. DSUBA mentions a "XFER TIL CCOVF" bit but doesn't
          describe it's location. This looks like where it belongs.
        </p>
        <p>XTCCO is cleared by issuing an
          <em>IO Bridge Clear</em> (UBACSR[INI] = '1').
        </p>
        <p>The XTCCO register is asserted by writing a '1' to XTCCO.</p>
        <p>The XTCCO register is negated by:
          <ol>
            <li>Writing a '0' to XTCCO, or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1').</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>9</td>
      <td>NPRO</td>
      <td>R/W</td>
      <td align="left">
        <p>NPR Out</p>
        <p>When asserted, NPR operations are output from the UBE to KS10 memory.
          Otherwise, NPR operations are from KS10 memory to the UBE.
        </p>
        <p>The NPRO register is asserted by writing a '1' to NPRO.</p>
        <p>The NPRO register is negated by:
          <ol>
            <li>Writing a '0' to NPRO, or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1').</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>8</td>
      <td>BYTE</td>
      <td>R/W</td>
      <td align="left">
        <p>Byte Operation</p>
        <p>When BYTE is asserted, NPR operations are byte operations.
          Otherwise, NPR operations are either 16-bit or 18-bit word
          operations.
        </p>
        <p>The BYTE register is asserted by writing a '1' to BYTE.</p>
        <p>The BYTE register is negated by:
          <ol>
            <li>Writing a '0' to BYTE, or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1').</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>7</td>
      <td>UNK2</td>
      <td>R</td>
      <td align="left">
        <p>Unknown</p>
        <p>The purpose of this bit is unknown.</p>
        <p>UNK2 is always read as zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>6</td>
      <td>UNK1</td>
      <td>R/W</td>
      <td align="left">
        <p>Unknown</p>
        <p>The purpose of this bit is unknown.</p>
        <p>The UNK1 register is asserted by writing a '1' to UNK1.</p>
        <p>The UNK1 register is negated by:
          <ol>
            <li>Writing a '0' to UNK1, or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1').</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>5</td>
      <td>NPRS</td>
      <td>R/W</td>
      <td align="left">
        <p>Simulate NPR Cycles</p>
        <p>When NPRS is asserted and GO is asserted (UBECSR1[GO] = '1'),
          the UBE will start an NPR operation.
        <p>The NPRS register is asserted by writing a '1' to NPRS.</p>
        <p>The NPRS register is negated by:
          <ol>
            <li>Writing a '0' to NPRS, or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1').</li>
          </ol>
        </p>
        <p><em>Note:</em> I could be completely wrong about the meaning of
          this bit.
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>4</td>
      <td>BR7</td>
      <td>R/W</td>
      <td align="left">
        <p>Interrupt Request 7</p>
        <p>When BR7 is asserted and GO is asserted (UBECSR1[GO] = '1'),
          the UBE genterate a BR7 interrupt.
        </p>
        <p>The BR7 register is asserted by writing a '1' to BR7.</p>
        <p>The BR7 register is negated by:
          <ol>
            <li>Writing a '0' to BR7, or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1').</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>3</td>
      <td>BR6</td>
      <td>R/W</td>
      <td align="left">
        <p>Interrupt Request 6</p>
        <p>When BR6 is asserted and GO is asserted (UBECSR1[GO] = '1'),
          the UBE genterate a BR6 interrupt.
        </p>
        <p>The BR6 register is asserted by writing a '1' to BR6.</p>
        <p>The BR6 register is negated by:
          <ol>
            <li>Writing a '0' to BR6, or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1').</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>2</td>
      <td>BR5</td>
      <td>R/W</td>
      <td align="left">
        <p>Interrupt Request 5</p>
        <p>When BR5 is asserted and GO is asserted (UBECSR1[GO] = '1'),
          the UBE genterate a BR5 interrupt.
        </p>
        <p>The BR5 register is asserted by writing a '1' to BR5.</p>
        <p>The BR5 register is negated by:
          <ol>
            <li>Writing a '0' to BR5, or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1').</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>1</td>
      <td>BR4</td>
      <td>R/W</td>
      <td align="left">
        <p>Interrupt Request 4</p>
        <p>When BR4 is asserted and GO is asserted (UBECSR1[GO] = '1'),
          the UBE genterate a BR4 interrupt.
        </p>
        <p>The BR4 register is asserted by writing a '1' to BR4.</p>
        <p>The BR4 register is negated by:
          <ol>
            <li>Writing a '0' to BR4, or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1').</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>0</td>
      <td>GO</td>
      <td>R/W</td>
      <td align="left">
        <p>GO</p>
        <p>When GO is asserted and depending on the other bits in UBECSR1,
          the state machine will generate an interrupt or an NPR operation.
        </p>
        <p>GO is always read as zero.
      </td>
    </tr>
  </tbody>
</table>

<h3>19.1.5 UBE: Clear Error Register (UBECLR)</h3>

<p>The UBECLR register is used to clear error status in UBECSR2 and to
  clear the state machine that generates NPR operations and interrupts.
</p>

<p>This register may be accessed as a byte or a word.</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/ube/ubeclr.png">
  <figcaption><b>Figure 141 - UBE: Clear Error Register (UBECLR)</b></figcaption>
</figure>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 118 - UBE: Clear Error Register (UBECLR) – IO Offset o10</b></th></tr>
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="450">
    <tr>
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>15-1</td>
      <td>-</td>
      <td>W</td>
      <td align="left">
        <p>Reserved</p>
        <p>Writes ignored.<p>
        <p>Always read as zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>0</td>
      <td>CLR</td>
      <td>W</td>
      <td align="left">
        <p>Clear Error</p>
        <p>Asserting CLR resets the state machine that generates Interrupts
          and NPR operations.
        </p>
        <p>Negating CLR has no effect.</p>
        <p>CLR is always read as zero.</p>
      </td>
    </tr>
  </tbody>
</table>

<h3>19.1.6 UBE: Control/Status Register #2 (UBECSR2)</h3>

<p>The UBE Control/Status Register #2 is used to report the error status
  of the UBE.
</p>

<p>Some bits in the UBECSR2 are unknown: they either have no function or
  they are not tested by the DZUBA diagnostic. This is the best that
  can be done at this time. In some cases, I've made up names for the
  register bits in the register definition.
</p>

<p>This register may be accessed as a byte or a word.</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/ube/ubecsr2.png">
  <figcaption><b>Figure 142 - UBE: Control/Status Register #2 (UBECSR2)</b></figcaption>
</figure>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 119 - UBE: Control/Status Register #2 (UBECSR2) – IO Offset o16</b></th></tr>
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="450">
    <tr>
      <th>Bit(s)/th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>15</td>
      <td>TIMEOUT</td>
      <td>R</td>
      <td align="left">
        <p>Timeout</p>
        <p>The purpose of this bit is unknown and is not implemented.</p>
        <p>Writes ignored.</p>
        <p>Always read as zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>14</td>
      <td>BMD</td>
      <td>R</td>
      <td align="left">
        <p>Bad Memory Data</p>
        <p>The purpose of this bit is unknown and is not implemented.</p>
        <p>Writes ignored.</p>
        <p>Always read as zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>13</td>
      <td>BPE</td>
      <td>R</td>
      <td align="left">
        <p>Bus Parity Error</p>
        <p>The purpose of this bit is unknown and is not implemented.</p>
        <p>Writes ignored.</p>
        <p>Always read as zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>12</td>
      <td>NXD</td>
      <td>R</td>
      <td align="left">
        <p>Non Existent Device</p>
        <p>The purpose of this bit is unknown and is not implemented.</p>
        <p>Writes ignored.</p>
        <p>Always read as zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>11</td>
      <td>USSE</td>
      <td>R</td>
      <td align="left">
        <p>Unibus No Interrupt Slave SSYNC Error</p>
        <p>The purpose of this bit is unknown and is not implemented.</p>
        <p>Writes ignored.</p>
        <p>Always read as zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>10</td>
      <td>UNGG</td>
      <td>R</td>
      <td align="left">
        <p>Unibus Not Grant or Not One Grant</p>
        <p>The purpose of this bit is unknown and is not implemented.</p>
        <p>Writes ignored.</p>
        <p>Always read as zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>9</td>
      <td>UWAL</td>
      <td>R</td>
      <td align="left">
        <p>Unibus Wrong A Lines</p>
        <p>The purpose of this bit is unknown and is not implemented.</p>
        <p>Writes ignored.</p>
        <p>Always read as zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>8</td>
      <td>UNSE</td>
      <td>R</td>
      <td align="left">
        <p>Unibus No SSYN Error</p>
        <p>The purpose of this bit is unknown and is not implemented.</p>
        <p>Writes ignored.</p>
        <p>Always read as zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>7</td>
      <td>UNST</td>
      <td>R</td>
      <td align="left">
        <p>Unibus No No SACK Timeout</p>
        <p>The purpose of this bit is unknown and is not implemented.</p>
        <p>Writes ignored.</p>
        <p>Always read as zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>6</td>
      <td>UMLE</td>
      <td>R</td>
      <td align="left">
        <p>Unibus Max Late Error</p>
        <p>The purpose of this bit is unknown and is not implemented.</p>
        <p>Writes ignored.</p>
        <p>Always read as zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>5</td>
      <td>UWGB</td>
      <td>R</td>
      <td align="left">
        <p>Unibus Wrong Grant Back</p>
        <p>The purpose of this bit is unknown and is not implemented.</p>
        <p>Writes ignored.</p>
        <p>Always read as zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>4</td>
      <td>ACLO</td>
      <td>R/W</td>
      <td align="left">
        <p>AC Low</p>
        <p>This bit indicates to the UBA that the power is off for this
          device. This is used to test UBASR[PWR].
        </p>
        <p>The ACLO register is asserted by writing a '1' to ACLO.</p>
        <p>The ACLO register is negated by:
          <ol>
            <li>Writing a '0' to ACLO, or</li>
            <li>Asserting<em>IO Bridge Clear</em> (UBACSR[INI] = '1').</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>3</td>
      <td>UNK3</td>
      <td>R/W</td>
      <td align="left">
        <p>UNK3</p>
        <p>The purpose of this bit is unknown and is not implemented.</p>
        <p>The UNK3 register is asserted by writing a '1' to UNK3.</p>
        <p>The UNK3 register is negated by:
          <ol>
            <li>Writing a '0' to UNK3, or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1').</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>2</td>
      <td>UNK2</td>
      <td>R/W</td>
      <td align="left">
        <p>UNK2</p>
        <p>The purpose of this bit is unknown and is not implemented.</p>
        <p>The UNK2 register is asserted by writing a '1' to UNK2.</p>
        <p>The UNK2 register is negated by:
          <ol>
            <li>Writing a '0' to UNK2, or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1').</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>1</td>
      <td>UNK1</td>
      <td>R/W</td>
      <td align="left">
        <p>UNK1</p>
        <p>The purpose of this bit is unknown and is not implemented.</p>
        <p>The UNK1 register is asserted by writing a '1' to UNK1.</p>
        <p>The UNK1 register is negated by:
          <ol>
            <li>Writing a '0' to UNK1, or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1').</li>
          </ol>
        </p>
      </td>
    </tr>
    <tr align="center">
      <td>0</td>
      <td>UNK0</td>
      <td>R/W</td>
      <td align="left">
        <p>UNK0</p>
        <p>The purpose of this bit is unknown and is not implemented.</p>
        <p>The UNK0 register is asserted by writing a '1' to UNK0.</p>
        <p>The UNK0 register is negated by:
          <ol>
            <li>Writing a '0' to UNK0, or</li>
            <li>Asserting <em>IO Bridge Clear</em> (UBACSR[INI] = '1').</li>
          </ol>
        </p>
      </td>
    </tr>
  </tbody>
</table>

<h3>19.1.7 UBE: Simultaneous GO Register (SIMGO)</h3>

<p>This register is very different than all of the other UBE registers
  as it is affects every UBE simultaneously.
  In other words, every UBE device decodes this address and has an
  identical copy of this register.
</p>

<p>Writes to this register has the same effect as if ever UBECSR1[GO]
  on every UBE was asserted simultaneously.
</p>

<p>The software uses this feature for several tests:
  <ul>
    <li>The DSUBA software configures several UBE devices with different
      interrupt priorities, then asserts SIMGO to simultaneously cause each
      of the UBEs to generate an interrupt. The software verifies that the
      interrupts were handled in the proper order according to priority.
    </li>
    <li>The DSUBA software configures a UBE to generate an NPR operation and
      configures another UBE to generate an interrupt operation. The software
      verifies that the NPR operation is handled before the interrupt
      operation.
    </li>
  </ul>
</p>

<p>This register may be accessed as a byte or a word.</p>

<figure align="center">
  <img src="https://github.com/KS10FPGA/KS10FPGA/wiki/images/ube/ubesimgo.png">
  <figcaption><b>Figure 143 - UBE: Simultaneous GO Register (SIMGO)</b></figcaption>
</figure>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 120 - UBE: Simultaneous GO Register (SIMGO) – IO Address 770014</b></th></tr>
  <thead>
    <col width="100">
    <col width="100">
    <col width="100">
    <col width="450">
    <tr>
      <th>Bit(s)</th>
      <th>Mnemonic</th>
      <th>R/W</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr align="center">
      <td>15-1</td>
      <td>-</td>
      <td>W</td>
      <td align="left">
        <p>Reserved</p>
        <p>Writes ignored.</p>
        <p>Always read as zero.</p>
      </td>
    </tr>
    <tr align="center">
      <td>0</td>
      <td>SIMGO</td>
      <td>W</td>
      <td align="left">
        <p>Simultaneous GO</p>
        <p>Asserting SIMGO has the same effect as if UBECSR1[GO] on every
          UBE was asserted simultaneously.
        </p>
        <p>Negating SIMGO has no effect.</p>
        <p>SIMGO is always read as zero.</p>
      </td>
    </tr>
  </tbody>
</table>

<h2>19.2 UBE: DSUBA Transcript</h1>

<pre>
SMMON CMD - <b>DSUBA</b>

DECSYSTEM 2020 UNIBUS ADAPTER EXERCISER  [ DSUBA ]
VERSION 0.4, SV=0.3, CPU#=2020, MCV=130, MCO=470, HO=0, KASW=003740 000000

TTY SWITCH CONTROL ? - 0,S OR Y &lt;CR&gt; - <b>0&lt;CR&gt;</b>
SWITCHES = 000000 000000

MEMORY MAP =
FROM     TO          SIZE/K
00000000 03777777       1024


WHICH UNIBUS ADAPTER? (1,3,4):<b>4&lt;CR&gt;</b>

UBE     BASE ADDRESS    VECTOR
______________________________
01      4770000         0510
02      4770020         0520
03      4770040         0530
04      4770060         0540

END PASS 1.
</pre>

<h2>19.3 UBE: Status</h1>

<p>The UBE is fully debugged and stable.</p>

<p>The diagnostic status is summarized below:</p>

<pre>
                           DIAGNOSTIC                            Result
---------------------------------------------------------------- ------
DSUBAC0 DECSYSTEM 2020 UNIBUS ADAPTER EXERCISER  . . . . . . . . <span style="color: #00b050">Pass</span>
</pre>
<!--
Copyright 2023 Rob Doyle
SPDX-License-Identifier: GPL-2.0
-->

<h1>20 DSKFAA0 Benchmark Summary</h1>

<p>The following table is the result of executing the
  "DSKFAA0 DECSYSTEM 2020 INSTRUCTION TIMING DIAGNOSTIC"
  on the KS10 FPGA and on a DEC KS10.
</p>

<p>Thanks to Michael Thompson for providing benchmark timing
  for the DEC KS10.
</p>

<table border="1" align="center">
  <tr><th colspan=20><b>Table 121 - DSKFAA0 Benchmark Timing</b></th></tr>
  <thead>
    <col width="50">
    <col width="400">
    <col width="50">
    <col width="400">
    <col width="50">
    <col width="50">
    <tr>
      <th>#</th>
      <th>DEC KS10 Timing</th>
      <th>(uS )</th>
      <th>KS10 FPGA Timing</th>
      <th>(uS)</th>
      <th>Speedup</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center">1</td>
      <td align="left">BASIC CLOCK CYCLE IS 151 NSEC.</td>
      <td align="right">0.151</td>
      <td align="left">BASIC CLOCK CYCLE IS 32 NSEC.</td>
      <td align="right">0.032</td>
      <td align="right">4.72</td>
    </tr>
    <tr>
      <td align="center">2</td>
      <td align="left">INDEXING TAKES 303 NSEC.</td>
      <td align="right">0.303</td>
      <td align="left">INDEXING TAKES 80 NSEC.</td>
      <td align="right">0.080</td>
      <td align="right">3.79</td>
    </tr>
    <tr>
      <td align="center">3</td>
      <td align="left">INDIRECT TAKES 910 NSEC.</td>
      <td align="right">0.910</td>
      <td align="left">INDIRECT TAKES 240 NSEC.</td>
      <td align="right">0.240</td>
      <td align="right">3.79</td>
    </tr>
    <tr>
      <td align="center">4</td>
      <td align="left">INDEXING AND INDIRECT TAKES 910 NSEC.</td>
      <td align="right">0.910</td>
      <td align="left">INDEXING AND INDIRECT TAKES 240 NSEC.</td>
      <td align="right">0.240</td>
      <td align="right">3.79</td>
    </tr>
    <tr>
      <td align="center">5</td>
      <td align="left">MOVEI TAKES 1.22 USEC.</td>
      <td align="right">1.220</td>
      <td align="left">MOVEI TAKES 402 NSEC.</td>
      <td align="right">0.402</td>
      <td align="right">3.03</td>
    </tr>
    <tr>
      <td align="center">6</td>
      <td align="left">MOVSI TAKES 1.52 USEC.</td>
      <td align="right">1.520</td>
      <td align="left">MOVSI TAKES 482 NSEC.</td>
      <td align="right">0.482</td>
      <td align="right">3.15</td>
    </tr>
    <tr>
      <td align="center">7</td>
      <td align="left">MOVE FROM AC TAKES 1.52 USEC.</td>
      <td align="right">1.520</td>
      <td align="left">MOVE FROM AC TAKES 482 NSEC.</td>
      <td align="right">0.482</td>
      <td align="right">3.15</td>
    </tr>
    <tr>
      <td align="center">8</td>
      <td align="left">MOVE FROM MEMORY TAKES 1.52 USEC.</td>
      <td align="right">1.520</td>
      <td align="left">MOVE FROM MEMORY TAKES 482 NSEC.</td>
      <td align="right">0.562</td>
      <td align="right">2.70</td>
    </tr>
    <tr>
      <td align="center">9</td>
      <td align="left">MOVE TO MEMORY TAKES 2.28 USEC.</td>
      <td align="right">2.280</td>
      <td align="left">MOVE TO MEMORY TAKES 562 NSEC.</td>
      <td align="right">0.562</td>
      <td align="right">4.06</td>
    </tr>
    <tr>
      <td align="center">10</td>
      <td align="left">HRR FROM MEMORY TAKES 1.82 USEC.</td>
      <td align="right">1.820</td>
      <td align="left">HRR FROM MEMORY TAKES 562 NSEC.</td>
      <td align="right">0.562</td>
      <td align="right">3.24</td>
    </tr>
    <tr>
      <td align="center">11</td>
      <td align="left">HRRZ FROM MEMORY TAKES 1.82 USEC.</td>
      <td align="right">1.820</td>
      <td align="left">HRRZ FROM MEMORY TAKES 562 NSEC.</td>
      <td align="right">0.562</td>
      <td align="right">3.24</td>
    </tr>
    <tr>
      <td align="center">12</td>
      <td align="left">HLRZ FROM MEMORY TAKES 2.13 USEC.</td>
      <td align="right">2.130</td>
      <td align="left">HLRZ FROM MEMORY TAKES 642 NSEC.</td>
      <td align="right">0.642</td>
      <td align="right">3.32</td>
    </tr>
    <tr>
      <td align="center">13</td>
      <td align="left">SETZ TAKES 1.52 USEC.</td>
      <td align="right">1.520</td>
      <td align="left">SETZ TAKES 482 NSEC.</td>
      <td align="right">0.482</td>
      <td align="right">3.15</td>
    </tr>
    <tr>
      <td align="center">14</td>
      <td align="left">SETZM TAKES 1.97 USEC.</td>
      <td align="right">1.970</td>
      <td align="left">SETZM TAKES 482 NSEC.</td>
      <td align="right">0.482</td>
      <td align="right">4.09</td>
    </tr>
    <tr>
      <td align="center">15</td>
      <td align="left">SETZB TAKES 2.28 USEC.</td>
      <td align="right">2.280</td>
      <td align="left">SETZB TAKES 562 NSEC.</td>
      <td align="right">0.562</td>
      <td align="right">4.06</td>
    </tr>
    <tr>
      <td align="center">16</td>
      <td align="left">SETO TAKES 1.52 USEC.</td>
      <td align="right">1.520</td>
      <td align="left">SETO TAKES 482 NSEC.</td>
      <td align="right">0.482</td>
      <td align="right">3.15</td>
    </tr>
    <tr>
      <td align="center">17</td>
      <td align="left">SETOM TAKES 1.97 USEC.</td>
      <td align="right">1.970</td>
      <td align="left">SETOM TAKES 482 NSEC.</td>
      <td align="right">0.482</td>
      <td align="right">4.09</td>
    </tr>
    <tr>
      <td align="center">18</td>
      <td align="left">SETOB TAKES 2.28 USEC.</td>
      <td align="right">2.280</td>
      <td align="left">SETOB TAKES 562 NSEC.</td>
      <td align="right">0.562</td>
      <td align="right">4.06</td>
    </tr>
    <tr>
      <td align="center">19</td>
      <td align="left">JRST TAKES 914 NSEC.</td>
      <td align="right">0.914</td>
      <td align="left">JRST TAKES 241 NSEC.</td>
      <td align="right">0.241</td>
      <td align="right">3.79</td>
    </tr>
    <tr>
      <td align="center">20</td>
      <td align="left">JRSTF @MEM TAKES 4.25 USEC.</td>
      <td align="right">4.250</td>
      <td align="left">JRSTF @MEM TAKES 1.13 USEC.</td>
      <td align="right">1.130</td>
      <td align="right">3.76</td>
    </tr>
    <tr>
      <td align="center">21</td>
      <td align="left">JUMPA TAKES 1.22 USEC.</td>
      <td align="right">1.220</td>
      <td align="left">JUMPA TAKES 322 NSEC.</td>
      <td align="right">0.322</td>
      <td align="right">3.79</td>
    </tr>
    <tr>
      <td align="center">22</td>
      <td align="left">JUMP THAT DOESN'T TAKES 1.97 USEC.</td>
      <td align="right">1.970</td>
      <td align="left">JUMP THAT DOESN'T TAKES 482 NSEC.</td>
      <td align="right">0.482</td>
      <td align="right">4.09</td>
    </tr>
    <tr>
      <td align="center">23</td>
      <td align="left">JUMP THAT DOES TAKES 1.97 USEC.</td>
      <td align="right">1.970</td>
      <td align="left">JUMP THAT DOES TAKES 482 NSEC.</td>
      <td align="right">0.482</td>
      <td align="right">4.09</td>
    </tr>
    <tr>
      <td align="center">24</td>
      <td align="left">JSR TAKES 2.74 USEC.</td>
      <td align="right">2.740</td>
      <td align="left">JSR TAKES 644 NSEC.</td>
      <td align="right">0.644</td>
      <td align="right">4.25</td>
    </tr>
    <tr>
      <td align="center">25</td>
      <td align="left">JSP TAKES 1.82 USEC.</td>
      <td align="right">1.820</td>
      <td align="left">JSP TAKES 482 NSEC.</td>
      <td align="right">0.482</td>
      <td align="right">3.78</td>
    </tr>
    <tr>
      <td align="center">26</td>
      <td align="left">AOBJN TAKES 1.97 USEC.</td>
      <td align="right">1.970</td>
      <td align="left">AOBJN TAKES 482 NSEC.</td>
      <td align="right">0.482</td>
      <td align="right">4.09</td>
    </tr>
    <tr>
      <td align="center">27</td>
      <td align="left">SOJ TAKES 1.82 USEC.</td>
      <td align="right">1.820</td>
      <td align="left">SOJ TAKES 482 NSEC.</td>
      <td align="right">0.482</td>
      <td align="right">3.78</td>
    </tr>
    <tr>
      <td align="center">28</td>
      <td align="left">SOS TAKES 3.34 USEC.</td>
      <td align="right">3.340</td>
      <td align="left">SOS TAKES 803 NSEC.</td>
      <td align="right">0.803</td>
      <td align="right">4.16</td>
    </tr>
    <tr>
      <td align="center">29</td>
      <td align="left">AOJ TAKES 1.82 USEC.</td>
      <td align="right">1.820</td>
      <td align="left">AOJ TAKES 482 NSEC.</td>
      <td align="right">0.482</td>
      <td align="right">3.78</td>
    </tr>
    <tr>
      <td align="center">30</td>
      <td align="left">AOS TAKES 3.34 USEC.</td>
      <td align="right">3.340</td>
      <td align="left">AOS TAKES 803 NSEC.</td>
      <td align="right">0.803</td>
      <td align="right">4.16</td>
    </tr>
    <tr>
      <td align="center">31</td>
      <td align="left">JFFO (1B0) TAKES 3.95 USEC.</td>
      <td align="right">3.950</td>
      <td align="left">JFFO (1B0) TAKES 1.04 USEC.</td>
      <td align="right">1.040</td>
      <td align="right">3.80</td>
    </tr>
    <tr>
      <td align="center">32</td>
      <td align="left">JFFO (1B35) TAKES 14.55 USEC.</td>
      <td align="right">14.550</td>
      <td align="left">JFFO (1B35) TAKES 3.85 USEC.</td>
      <td align="right">3.850</td>
      <td align="right">3.78</td>
    </tr>
    <tr>
      <td align="center">33</td>
      <td align="left">PUSH TAKES 2.73 USEC.</td>
      <td align="right">2.730</td>
      <td align="left">PUSH TAKES 643 NSEC.</td>
      <td align="right">0.643</td>
      <td align="right">4.25</td>
    </tr>
    <tr>
      <td align="center">34</td>
      <td align="left">POP TAKES 3.79 USEC.</td>
      <td align="right">3.790</td>
      <td align="left">POP TAKES 883 NSEC.</td>
      <td align="right">0.883</td>
      <td align="right">4.29</td>
    </tr>
    <tr>
      <td align="center">35</td>
      <td align="left">MUUO TAKES 15.34 USEC.</td>
      <td align="right">15.340</td>
      <td align="left">MUUO TAKES 3.05 USEC.</td>
      <td align="right">3.050</td>
      <td align="right">5.03</td>
    </tr>
    <tr>
      <td align="center">36</td>
      <td align="left">LUUO TAKES 4.07 USEC.</td>
      <td align="right">4.070</td>
      <td align="left">LUUO TAKES 722 NSEC.</td>
      <td align="right">0.722</td>
      <td align="right">5.64</td>
    </tr>
    <tr>
      <td align="center">37</td>
      <td align="left">PUSHJ TAKES 2.73 USEC.</td>
      <td align="right">2.730</td>
      <td align="left">PUSHJ TAKES 723 NSEC.</td>
      <td align="right">0.723</td>
      <td align="right">3.78</td>
    </tr>
    <tr>
      <td align="center">38</td>
      <td align="left">ADD IMMEDIATE TAKES 1.67 USEC.</td>
      <td align="right">1.670</td>
      <td align="left">ADD IMMEDIATE TAKES 482 NSEC.</td>
      <td align="right">0.482</td>
      <td align="right">3.46</td>
    </tr>
    <tr>
      <td align="center">39</td>
      <td align="left">ADD FROM MEMORY TAKES 1.97 USEC.</td>
      <td align="right">1.970</td>
      <td align="left">ADD FROM MEMORY TAKES 562 NSEC.</td>
      <td align="right">0.562</td>
      <td align="right">3.51</td>
    </tr>
    <tr>
      <td align="center">40</td>
      <td align="left">ADD TO MEMORY TAKES 4.15 USEC.</td>
      <td align="right">4.150</td>
      <td align="left">ADD TO MEMORY TAKES 903 NSEC.</td>
      <td align="right">0.903</td>
      <td align="right">4.60</td>
    </tr>
    <tr>
      <td align="center">41</td>
      <td align="left">MUL (9 ADD/SUB|18 SHIFTS) TAKES 15.76 USEC.</td>
      <td align="right">15.760</td>
      <td align="left">MUL (9 ADD/SUB|18 SHIFTS) TAKES 4.10 USEC.</td>
      <td align="right">4.100</td>
      <td align="right">3.84</td>
    </tr>
    <tr>
      <td align="center">42</td>
      <td align="left">IMULI TAKES 14.70 USEC.</td>
      <td align="right">14.700</td>
      <td align="left">IMULI TAKES 3.93 USEC.</td>
      <td align="right">3.930</td>
      <td align="right">3.74</td>
    </tr>
    <tr>
      <td align="center">43</td>
      <td align="left">DIV TAKES 22.81 USEC.</td>
      <td align="right">22.810</td>
      <td align="left">DIV TAKES 4.02 USEC.</td>
      <td align="right">4.020</td>
      <td align="right">5.67</td>
    </tr>
    <tr>
      <td align="center">44</td>
      <td align="left">IDIVI TAKES 19.40 USEC.</td>
      <td align="right">19.400</td>
      <td align="left">IDIVI TAKES 4.10 USEC.</td>
      <td align="right">4.100</td>
      <td align="right">4.73</td>
    </tr>
    <tr>
      <td align="center">45</td>
      <td align="left">FIX A FLOATING POINT ONE TAKES 13.04 USEC.</td>
      <td align="right">13.040</td>
      <td align="left">FIX A FLOATING POINT ONE TAKES 3.37 USEC.</td>
      <td align="right">3.370</td>
      <td align="right">3.87</td>
    </tr>
    <tr>
      <td align="center">46</td>
      <td align="left">FLTR AN INTERGER ONE TAKES 17.74 USEC.</td>
      <td align="right">17.740</td>
      <td align="left">FLTR AN INTERGER ONE TAKES 3.45 USEC.</td>
      <td align="right">3.450</td>
      <td align="right">5.14</td>
    </tr>
    <tr>
      <td align="center">47</td>
      <td align="left">FAD (1 RIGHT SHIFT) TAKES 6.83 USEC.</td>
      <td align="right">6.830</td>
      <td align="left">FAD (1 RIGHT SHIFT) TAKES 1.68 USEC.</td>
      <td align="right">1.680</td>
      <td align="right">4.07</td>
    </tr>
    <tr>
      <td align="center">48</td>
      <td align="left">FAD (8 SHIFT RIGHT|3 LEFT) TAKES 11.07 USEC.</td>
      <td align="right">11.070</td>
      <td align="left">FAD (8 SHIFT RIGHT|3 LEFT) TAKES 2.65 USEC.</td>
      <td align="right">2.650</td>
      <td align="right">4.18</td>
    </tr>
    <tr>
      <td align="center">49</td>
      <td align="left">FMP (7 ADD/SUB|14 SHIFTS) TAKES 18.34 USEC.</td>
      <td align="right">18.340</td>
      <td align="left">FMP (7 ADD/SUB|14 SHIFTS) TAKES 4.02 USEC.</td>
      <td align="right">4.020</td>
      <td align="right">4.56</td>
    </tr>
    <tr>
      <td align="center">50</td>
      <td align="left">FDV TAKES 22.74 USEC.</td>
      <td align="right">22.740</td>
      <td align="left">FDV TAKES 4.02 USEC.</td>
      <td align="right">4.020</td>
      <td align="right">5.66</td>
    </tr>
    <tr>
      <td align="center">51</td>
      <td align="left">DMOVE FROM MEMORY TAKES 2.73 USEC.</td>
      <td align="right">2.730</td>
      <td align="left">DMOVE FROM MEMORY TAKES 722 NSEC.</td>
      <td align="right">0.722</td>
      <td align="right">3.78</td>
    </tr>
    <tr>
      <td align="center">52</td>
      <td align="left">DMOVEM TO MEMORY TAKES 3.50 USEC.</td>
      <td align="right">3.500</td>
      <td align="left">DMOVEM TO MEMORY TAKES 803 NSEC.</td>
      <td align="right">0.803</td>
      <td align="right">4.36</td>
    </tr>
    <tr>
      <td align="center">53</td>
      <td align="left">DFAD (1 RIGHT SHIFT) TAKES 12.73 USEC.</td>
      <td align="right">12.730</td>
      <td align="left">DFAD (1 RIGHT SHIFT) TAKES 3.21 USEC.</td>
      <td align="right">3.210</td>
      <td align="right">3.97</td>
    </tr>
    <tr>
      <td align="center">54</td>
      <td align="left">DFAD (8 SHIFT RIGHT|1 LEFT) TAKES 14.86 USEC.</td>
      <td align="right">14.860</td>
      <td align="left">DFAD (8 SHIFT RIGHT|1 LEFT) TAKES 3.76 USEC.</td>
      <td align="right">3.760</td>
      <td align="right">3.95</td>
    </tr>
    <tr>
      <td align="center">55</td>
      <td align="left">DFMP (7 ADD/SUB|32 SHIFTS) TAKES 63.35 USEC.</td>
      <td align="right">65.350</td>
      <td align="left">DFMP (7 ADD/SUB|32 SHIFTS) TAKES 3.78 USEC.</td>
      <td align="right">3.780</td>
      <td align="right">17.29</td>
    </tr>
    <tr>
      <td align="center">56</td>
      <td align="left">DFDV TAKES 52.74 USEC.</td>
      <td align="right">52.740</td>
      <td align="left">DFDV TAKES 3.78 USEC.</td>
      <td align="right">3.780</td>
      <td align="right">13.95</td>
    </tr>
    <tr>
      <td align="center">57</td>
      <td align="left">CONO PI TAKES 7.28 USEC.</td>
      <td align="right">7.280</td>
      <td align="left">CONO PI TAKES 1.61 USEC.</td>
      <td align="right">1.610</td>
      <td align="right">4.52</td>
    </tr>
    <tr>
      <td align="center">58</td>
      <td align="left">CONI PI TAKES 2.88 USEC.</td>
      <td align="right">2.880</td>
      <td align="left">CONI PI TAKES 723 NSEC.</td>
      <td align="right">0.723</td>
      <td align="right">3.98</td>
    </tr>
    <tr>
      <td align="center">59</td>
      <td align="left">CONO PAG TAKES 109.13 USEC.</td>
      <td align="right">109.130</td>
      <td align="left">CONO PAG TAKES 27.45 USEC.</td>
      <td align="right">27.450</td>
      <td align="right">3.98</td>
    </tr>
    <tr>
      <td align="center">60</td>
      <td align="left">DATAO PAG LOAD UBR TAKES 109.94 USEC.</td>
      <td align="right">109.940</td>
      <td align="left">DATAO PAG LOAD UBR TAKES 27.45 USEC.</td>
      <td align="right">27.450</td>
      <td align="right">4.01</td>
    </tr>
    <tr>
      <td align="center">61</td>
      <td align="left">DATAO PAG LOAD AC BLK TAKES 3.65 USEC.</td>
      <td align="right">3.650</td>
      <td align="left">DATAO PAG LOAD AC BLK TAKES 963 NSEC.</td>
      <td align="right">0.963</td>
      <td align="right">3.79</td>
    </tr>
    <tr>
      <td align="center">62</td>
      <td align="left">WRIO TAKES 14.25 USEC.</td>
      <td align="right">14.250</td>
      <td align="left">WRIO TAKES 2.45 USEC.</td>
      <td align="right">2.450</td>
      <td align="right">5.82</td>
    </tr>
    <tr>
      <td align="center">63</td>
      <td align="left">RDIO TAKES 15.46 USEC.</td>
      <td align="right">15.460</td>
      <td align="left">RDIO TAKES 2.78 USEC.</td>
      <td align="right">2.780</td>
      <td align="right">5.56</td>
    </tr>
    <tr>
      <td align="center">64</td>
      <td align="left">LOGICAL SHIFT (35 PLACES LEFT) TAKES 7.43 USEC.</td>
      <td align="right">7.430</td>
      <td align="left">LOGICAL SHIFT (35 PLACES LEFT) TAKES 2.19 USEC.</td>
      <td align="right">2.190</td>
      <td align="right">3.39</td>
    </tr>
    <tr>
      <td align="center">65</td>
      <td align="left">LOGICAL SHIFT (35 PLACES RIGHT) TAKES 7.43 USEC.</td>
      <td align="right">7.430</td>
      <td align="left">LOGICAL SHIFT (35 PLACES RIGHT) TAKES 2.19 USEC.</td>
      <td align="right">2.190</td>
      <td align="right">3.39</td>
    </tr>
    <tr>
      <td align="center">66</td>
      <td align="left">LOGICAL SHIFT COMBINED (71 PLACES LEFT) TAKES 25.46 USEC.</td>
      <td align="right">25.460</td>
      <td align="left">LOGICAL SHIFT COMBINED (71 PLACES LEFT) TAKES 2.25 USEC.</td>
      <td align="right">2.250</td>
      <td align="right">11.32</td>
    </tr>
    <tr>
      <td align="center">67</td>
      <td align="left">LOGICAL SHIFT COMBINED (71 PLACES RIGHT) TAKES 25.76 USEC.</td>
      <td align="right">25.760</td>
      <td align="left">LOGICAL SHIFT COMBINED (71 PLACES RIGHT) TAKES 2.25 USEC.</td>
      <td align="right">2.250</td>
      <td align="right">11.45</td>
    </tr>
    <tr>
      <td align="center">68</td>
      <td align="left">INCREMENT BYTE POINTER TAKES 3.04 USEC.</td>
      <td align="right">3.040</td>
      <td align="left">INCREMENT BYTE POINTER TAKES 724 NSEC.</td>
      <td align="right">0.724</td>
      <td align="right">4.20</td>
    </tr>
    <tr>
      <td align="center">69</td>
      <td align="left">ILDB (7 BITS) TAKES 5.92 USEC.</td>
      <td align="right">5.920</td>
      <td align="left">ILDB (7 BITS) TAKES 1.45 USEC.</td>
      <td align="right">1.450</td>
      <td align="right">4.08</td>
    </tr>
    <tr>
      <td align="center">70</td>
      <td align="left">IDPB (7 BITS) TAKES 6.98 USEC.</td>
      <td align="right">6.980</td>
      <td align="left">IDPB (7 BITS) TAKES 1.61 USEC.</td>
      <td align="right">1.610</td>
      <td align="right">4.34</td>
    </tr>
    <tr>
      <td align="center">71</td>
      <td align="left">ILDB (6 BITS) TAKES 9.86 USEC.</td>
      <td align="right">9.860</td>
      <td align="left">ILDB (6 BITS) TAKES 2.77 USEC.</td>
      <td align="right">2.770</td>
      <td align="right">3.56</td>
    </tr>
    <tr>
      <td align="center">72</td>
      <td align="left">IDPB (6 BITS) TAKES 15.01 USEC.</td>
      <td align="right">15.010</td>
      <td align="left">IDPB (6 BITS) TAKES 4.71 USEC.</td>
      <td align="right">4.710</td>
      <td align="right">3.19</td>
    </tr>
    <tr>
      <td align="center">73</td>
      <td align="left">LDB (7 BITS|POS 6) TAKES 4.70 USEC.</td>
      <td align="right">4.700</td>
      <td align="left">LDB (7 BITS|POS 6) TAKES 1.20 USEC.</td>
      <td align="right">1.200</td>
      <td align="right">3.92</td>
    </tr>
    <tr>
      <td align="center">74</td>
      <td align="left">LDB (7 BITS|POS 13) TAKES 4.70 USEC.</td>
      <td align="right">4.700</td>
      <td align="left">LDB (7 BITS|POS 13) TAKES 1.20 USEC.</td>
      <td align="right">1.200</td>
      <td align="right">3.92</td>
    </tr>
    <tr>
      <td align="center">75</td>
      <td align="left">LDB (7 BITS|POS 20) TAKES 4.70 USEC.</td>
      <td align="right">4.700</td>
      <td align="left">LDB (7 BITS|POS 20) TAKES 1.20 USEC.</td>
      <td align="right">1.200</td>
      <td align="right">3.92</td>
    </tr>
    <tr>
      <td align="center">76</td>
      <td align="left">LDB (7 BITS|POS 27) TAKES 4.70 USEC.</td>
      <td align="right">4.700</td>
      <td align="left">LDB (7 BITS|POS 27) TAKES 1.20 USEC.</td>
      <td align="right">1.200</td>
      <td align="right">3.92</td>
    </tr>
    <tr>
      <td align="center">77</td>
      <td align="left">LDB (7 BITS|POS 34) TAKES 4.70 USEC.</td>
      <td align="right">4.700</td>
      <td align="left">LDB (7 BITS|POS 34) TAKES 1.20 USEC.</td>
      <td align="right">1.200</td>
      <td align="right">3.92</td>
    </tr>
    <tr>
      <td align="center">78</td>
      <td align="left">DPB (7 BITS|POS 6) TAKES 5.76 USEC.</td>
      <td align="right">5.760</td>
      <td align="left">DPB (7 BITS|POS 6) TAKES 1.37 USEC.</td>
      <td align="right">1.370</td>
      <td align="right">4.20</td>
    </tr>
    <tr>
      <td align="center">79</td>
      <td align="left">DPB (7 BITS|POS 13) TAKES 5.76 USEC.</td>
      <td align="right">5.760</td>
      <td align="left">DPB (7 BITS|POS 13) TAKES 1.37 USEC.</td>
      <td align="right">1.370</td>
      <td align="right">4.20</td>
    </tr>
    <tr>
      <td align="center">80</td>
      <td align="left">DPB (7 BITS|POS 20) TAKES 5.76 USEC.</td>
      <td align="right">5.760</td>
      <td align="left">DPB (7 BITS|POS 20) TAKES 1.37 USEC.</td>
      <td align="right">1.370</td>
      <td align="right">4.20</td>
    </tr>
    <tr>
      <td align="center">81</td>
      <td align="left">DPB (7 BITS|POS 27) TAKES 5.76 USEC.</td>
      <td align="right">5.760</td>
      <td align="left">DPB (7 BITS|POS 27) TAKES 1.37 USEC.</td>
      <td align="right">1.370</td>
      <td align="right">4.20</td>
    </tr>
    <tr>
      <td align="center">82</td>
      <td align="left">DPB (7 BITS|POS 34) TAKES 5.76 USEC.</td>
      <td align="right">5.760</td>
      <td align="left">DPB (7 BITS|POS 34) TAKES 1.37 USEC.</td>
      <td align="right">1.370</td>
      <td align="right">4.20</td>
    </tr>
    <tr>
      <td align="center">83</td>
      <td align="left">LDB (6 BITS|POS 5) TAKES 9.70 USEC.</td>
      <td align="right">9.700</td>
      <td align="left">LDB (6 BITS|POS 5) TAKES 2.23 USEC.</td>
      <td align="right">2.230</td>
      <td align="right">4.35</td>
    </tr>
    <tr>
      <td align="center">84</td>
      <td align="left">LDB (6 BITS|POS 11) TAKES 8.79 USEC.</td>
      <td align="right">8.790</td>
      <td align="left">LDB (6 BITS|POS 11) TAKES 2.02 USEC.</td>
      <td align="right">2.020</td>
      <td align="right">4.35</td>
    </tr>
    <tr>
      <td align="center">85</td>
      <td align="left">LDB (6 BITS|POS 17) TAKES 7.88 USEC.</td>
      <td align="right">7.880</td>
      <td align="left">LDB (6 BITS|POS 17) TAKES 2.01 USEC.</td>
      <td align="right">2.010</td>
      <td align="right">3.92</td>
    </tr>
    <tr>
      <td align="center">86</td>
      <td align="left">LDB (6 BITS|POS 23) TAKES 9.40 USEC.</td>
      <td align="right">9.400</td>
      <td align="left">LDB (6 BITS|POS 23) TAKES 2.11 USEC.</td>
      <td align="right">2.110</td>
      <td align="right">4.45</td>
    </tr>
    <tr>
      <td align="center">87</td>
      <td align="left">LDB (6 BITS|POS 29) TAKES 8.49 USEC.</td>
      <td align="right">8.490</td>
      <td align="left">LDB (6 BITS|POS 29) TAKES 2.13 USEC.</td>
      <td align="right">2.130</td>
      <td align="right">3.99</td>
    </tr>
    <tr>
      <td align="center">88</td>
      <td align="left">LDB (6 BITS|POS 35) TAKES 7.58 USEC.</td>
      <td align="right">7.580</td>
      <td align="left">LDB (6 BITS|POS 35) TAKES 1.96 USEC.</td>
      <td align="right">1.960</td>
      <td align="right">3.87</td>
    </tr>
    <tr>
      <td align="center">89</td>
      <td align="left">DPB (6 BITS|POS 5) TAKES 14.86 USEC.</td>
      <td align="right">14.860</td>
      <td align="left">DPB (6 BITS|POS 5) TAKES 5.02 USEC.</td>
      <td align="right">5.020</td>
      <td align="right">2.96</td>
    </tr>
    <tr>
      <td align="center">90</td>
      <td align="left">DPB (6 BITS|POS 11) TAKES 13.95 USEC.</td>
      <td align="right">13.950</td>
      <td align="left">DPB (6 BITS|POS 11) TAKES 4.66 USEC.</td>
      <td align="right">4.660</td>
      <td align="right">2.99</td>
    </tr>
    <tr>
      <td align="center">91</td>
      <td align="left">DPB (6 BITS|POS 17) TAKES 13.04 USEC.</td>
      <td align="right">13.040</td>
      <td align="left">DPB (6 BITS|POS 17) TAKES 4.10 USEC.</td>
      <td align="right">4.100</td>
      <td align="right">3.18</td>
    </tr>
    <tr>
      <td align="center">92</td>
      <td align="left">DPB (6 BITS|POS 23) TAKES 12.13 USEC.</td>
      <td align="right">12.130</td>
      <td align="left">DPB (6 BITS|POS 23) TAKES 3.42 USEC.</td>
      <td align="right">3.420</td>
      <td align="right">3.55</td>
    </tr>
    <tr>
      <td align="center">93</td>
      <td align="left">DPB (6 BITS|POS 29) TAKES 11.22 USEC.</td>
      <td align="right">11.220</td>
      <td align="left">DPB (6 BITS|POS 29) TAKES 3.13 USEC.</td>
      <td align="right">3.130</td>
      <td align="right">3.58</td>
    </tr>
    <tr>
      <td align="center">94</td>
      <td align="left">DPB (6 BITS|POS 35) TAKES 10.31 USEC.</td>
      <td align="right">10.310</td>
      <td align="left">DPB (6 BITS|POS 35) TAKES 2.75 USEC.</td>
      <td align="right">2.750</td>
      <td align="right">3.75</td>
    </tr>
    <tr>
      <td align="center">95</td>
      <td align="left">JFCL TAKES 1.67 USEC.</td>
      <td align="right">1.670</td>
      <td align="left">JFCL TAKES 402 NSEC.</td>
      <td align="right">0.402</td>
      <td align="right">4.15</td>
    </tr>
    <tr>
      <td align="center">96</td>
      <td align="left">CAI NO-OP TAKES 1.22 USEC.</td>
      <td align="right">1.220</td>
      <td align="left">CAI NO-OP TAKES 322 NSEC.</td>
      <td align="right">0.322</td>
      <td align="right">3.79</td>
    </tr>
    <tr>
      <td align="center">97</td>
      <td align="left">CAI THAT DOESN'T SKIP TAKES 2.13 USEC.</td>
      <td align="right">2.130</td>
      <td align="left">CAI THAT DOESN'T SKIP TAKES 482 NSEC.</td>
      <td align="right">0.482</td>
      <td align="right">4.42</td>
    </tr>
    <tr>
      <td align="center">98</td>
      <td align="left">CAI THAT SKIPS TAKES 2.13 USEC.</td>
      <td align="right">2.130</td>
      <td align="left">CAI THAT SKIPS TAKES 483 NSEC.</td>
      <td align="right">0.483</td>
      <td align="right">4.41</td>
    </tr>
    <tr>
      <td align="center">99</td>
      <td align="left">CAM NO-OP TO AC TAKES 1.97 USEC.</td>
      <td align="right">1.970</td>
      <td align="left">CAM NO-OP TO AC TAKES 482 NSEC.</td>
      <td align="right">0.482</td>
      <td align="right">4.09</td>
    </tr>
    <tr>
      <td align="center">100</td>
      <td align="left">CAM TO AC THAT DOESN'T SKIP TAKES 2.43 USEC.</td>
      <td align="right">2.430</td>
      <td align="left">CAM TO AC THAT DOESN'T SKIP TAKES 562 NSEC.</td>
      <td align="right">0.562</td>
      <td align="right">4.32</td>
    </tr>
    <tr>
      <td align="center">101</td>
      <td align="left">CAM TO AC THAT SKIPS TAKES 2.43 USEC.</td>
      <td align="right">2.430</td>
      <td align="left">CAM TO AC THAT SKIPS TAKES 563 NSEC.</td>
      <td align="right">0.563</td>
      <td align="right">4.32</td>
    </tr>
    <tr>
      <td align="center">102</td>
      <td align="left">CAM NO-OP TO MEMORY TAKES 1.97 USEC.</td>
      <td align="right">1.970</td>
      <td align="left">CAM NO-OP TO MEMORY TAKES 482 NSEC.</td>
      <td align="right">0.482</td>
      <td align="right">4.09</td>
    </tr>
    <tr>
      <td align="center">103</td>
      <td align="left">CAM TO MEMORY THAT DOESN'T SKIP TAKES 2.43 USEC.</td>
      <td align="right">2.430</td>
      <td align="left">CAM TO MEMORY THAT DOESN'T SKIP TAKES 562 NSEC.</td>
      <td align="right">0.562</td>
      <td align="right">4.32</td>
    </tr>
    <tr>
      <td align="center">104</td>
      <td align="left">CAM TO MEMORY THAT SKIPS TAKES 2.43 USEC.</td>
      <td align="right">2.430</td>
      <td align="left">CAM TO MEMORY THAT SKIPS TAKES 563 NSEC.</td>
      <td align="right">0.563</td>
      <td align="right">4.32</td>
    </tr>
    <tr>
      <td align="center">105</td>
      <td align="left">TLN NO SKIP TAKES 2.28 USEC.</td>
      <td align="right">2.280</td>
      <td align="left">TLN NO SKIP TAKES 562 NSEC.</td>
      <td align="right">0.562</td>
      <td align="right">4.06</td>
    </tr>
    <tr>
      <td align="center">106</td>
      <td align="left">TLN SKIP TAKES 2.28 USEC.</td>
      <td align="right">2.280</td>
      <td align="left">TLN SKIP TAKES 563 NSEC.</td>
      <td align="right">0.563</td>
      <td align="right">4.05</td>
    </tr>
    <tr>
      <td align="center">107</td>
      <td align="left">TRN NO SKIP TAKES 1.97 USEC.</td>
      <td align="right">1.970</td>
      <td align="left">TRN NO SKIP TAKES 482 NSEC.</td>
      <td align="right">0.482</td>
      <td align="right">4.09</td>
    </tr>
    <tr>
      <td align="center">108</td>
      <td align="left">TRN SKIP TAKES 1.98 USEC.</td>
      <td align="right">1.980</td>
      <td align="left">TRN SKIP TAKES 483 NSEC.</td>
      <td align="right">0.483</td>
      <td align="right">4.10</td>
    </tr>
    <tr>
      <td align="center">109</td>
      <td align="left">TDN NO SKIP TAKES 2.28 USEC.</td>
      <td align="right">2.280</td>
      <td align="left">TDN NO SKIP TAKES 562 NSEC.</td>
      <td align="right">0.562</td>
      <td align="right">4.06</td>
    </tr>
    <tr>
      <td align="center">110</td>
      <td align="left">TDN SKIP TAKES 2.28 USEC.</td>
      <td align="right">2.280</td>
      <td align="left">TDN SKIP TAKES 563 NSEC.</td>
      <td align="right">0.563</td>
      <td align="right">4.05</td>
    </tr>
    <tr>
      <td align="center">111</td>
      <td align="left">TSN NO SKIP TAKES 2.58 USEC.</td>
      <td align="right">2.580</td>
      <td align="left">TSN NO SKIP TAKES 642 NSEC.</td>
      <td align="right">0.642</td>
      <td align="right">4.02</td>
    </tr>
    <tr>
      <td align="center">112</td>
      <td align="left">TSN SKIP TAKES 2.59 USEC.</td>
      <td align="right">2.590</td>
      <td align="left">TSN SKIP TAKES 644 NSEC.</td>
      <td align="right">0.644</td>
      <td align="right">4.02</td>
    </tr>
    <tr>
      <td align="center">113</td>
      <td align="left">SKIP TO AC THAT DOESN'T TAKES 2.58 USEC.</td>
      <td align="right">2.580</td>
      <td align="left">SKIP TO AC THAT DOESN'T TAKES 642 NSEC.</td>
      <td align="right">0.642</td>
      <td align="right">4.02</td>
    </tr>
    <tr>
      <td align="center">114</td>
      <td align="left">SKIP TO AC THAT DOES TAKES 2.59 USEC.</td>
      <td align="right">2.590</td>
      <td align="left">SKIP TO AC THAT DOES TAKES 644 NSEC.</td>
      <td align="right">0.644</td>
      <td align="right">4.02</td>
    </tr>
    <tr>
      <td align="center">115</td>
      <td align="left">SKIP TO MEMORY THAT DOESN'T TAKES 2.58 USEC.</td>
      <td align="right">2.580</td>
      <td align="left">SKIP TO MEMORY THAT DOESN'T TAKES 642 NSEC.</td>
      <td align="right">0.642</td>
      <td align="right">4.02</td>
    </tr>
    <tr>
      <td align="center">116</td>
      <td align="left">SKIP TO MEMORY THAT DOES TAKES 2.59 USEC.</td>
      <td align="right">2.590</td>
      <td align="left">SKIP TO MEMORY THAT DOES TAKES 644 NSEC.</td>
      <td align="right">0.644</td>
      <td align="right">4.02</td>
    </tr>
    <tr>
      <td align="center">117</td>
      <td align="left">EQV AC TO AC TAKES 1.82 USEC.</td>
      <td align="right">1.820</td>
      <td align="left">EQV AC TO AC TAKES 562 NSEC.</td>
      <td align="right">0.562</td>
      <td align="right">3.24</td>
    </tr>
    <tr>
      <td align="center">118</td>
      <td align="left">EQV MEMORY TO AC TAKES 1.82 USEC.</td>
      <td align="right">1.820</td>
      <td align="left">EQV MEMORY TO AC TAKES 562 NSEC.</td>
      <td align="right">0.562</td>
      <td align="right">3.24</td>
    </tr>
    <tr>
      <td align="center">119</td>
      <td align="left">EXCHANGE AN AC WITH AN AC TAKES 2.58 USEC.</td>
      <td align="right">2.580</td>
      <td align="left">EXCHANGE AN AC WITH AN AC TAKES 642 NSEC.</td>
      <td align="right">0.642</td>
      <td align="right">4.02</td>
    </tr>
    <tr>
      <td align="center">120</td>
      <td align="left">EXCHANGE AN AC WITH MEMORY TAKES 2.58 USEC.</td>
      <td align="right">2.580</td>
      <td align="left">EXCHANGE AN AC WITH MEMORY TAKES 642 NSEC.</td>
      <td align="right">0.642</td>
      <td align="right">4.02</td>
    </tr>
    <tr>
      <td align="center">121</td>
      <td align="left">EXECUTE TAKES 2.12 USEC.</td>
      <td align="right">2.120</td>
      <td align="left">EXECUTE TAKES 561 NSEC.</td>
      <td align="right">0.561</td>
      <td align="right">3.78</td>
    </tr>
    <tr>
      <td align="center">122</td>
      <td align="left">BLT MEMORY TO MEMORY TAKES 7.43 USEC.</td>
      <td align="right">7.430</td>
      <td align="left">BLT MEMORY TO MEMORY TAKES 1.77 USEC.</td>
      <td align="right">1.770</td>
      <td align="right">4.20</td>
    </tr>
    <tr>
      <td align="center">123</td>
      <td align="left">BLT AC TO MEMORY TAKES 7.43 USEC.</td>
      <td align="right">7.430</td>
      <td align="left">BLT AC TO MEMORY TAKES 1.77 USEC.</td>
      <td align="right">1.770</td>
      <td align="right">4.20</td>
    </tr>
  </tbody>
</table>

<h1>21 Creating the REDPACK</h1>

The Reliability Exerciser and Diagnostic Pack (RED PACK) is a very useful
diagnostic tool that DEC provided to its Field Service Engineers to help
maintain and repair the KS10.

The procedure for creating the RED PACK is described in the RED PACK help
file which is available from:
[http://pdp-10.trailing-edge.com/red405a2/11/red/red20.hlp](http://pdp-10.trailing-edge.com/red405a2/11/red/red20.hlp)

Some work-arounds for the SIMH simulator was provided by Peter Hettkamp
as a response to my query on the alt.sys.pdp10 newsgroup. Thanks Peter.

Download and unzip the RED PACK tape image and help file from
pdp-10.trailing-edge.com as follows:

<pre><b>
$ wget http://pdp-10.trailing-edge.com/tapes/red405a2.tap.bz2 red405a2.tap.bz2
$ wget http://pdp-10.trailing-edge.com/red405a2/11/red/red20.hlp red20.hlp
$ bunzip2 red405a2.tap.bz2
</b></pre>

Use your favorite editor to create a command script for SIMH.
I use the following script:

<pre><b>
$ cat red405a2.cmd
set rpa0 rp06
att rpa0 red405a2.rp06
set tua0 format=e11
set tua0 locked
att tua0 ./red405a2.tap
</b></pre>

In the transcript below, responses that must by provided by the users are shown
in <b><u>bold and are underscored</u></b>.

Start SIMH as follows:

<pre>
$ <b><u>./pdp10 red405a2.cmd</u></b>
</pre>

PDP-10 simulator V4.0-0 Beta        git commit id: 8204a203<br>
sim> <b><u>boot tua0</u></b><br>

The RED405A2 tape is a KS10 boot tape. The first file on a bootable tape is the
microcode for the KS10 console processor. SIMH does not understand the microcode file.
Interrupt SIMH by typing ^E.  Then boot again from tua0. This time, the tape is
positioned at the second file on the tape, which is MTBOOT:

<b><u>^E</u></b><br>
Simulation stopped, PC: 775451<br>
sim> <b><u>boot tua0</u></b><br>
<br>
MTBOOT ><b><u>/L</u></b>

The /G143 is used to load the initial monitor.  Note: the parameters are
set per the instructions in “red20.hlp” file that was downloaded.

MTBOOT ><b><u>/G143</u></b>
<br>
[FOR ADDITIONAL INFORMATION TYPE "?" TO ANY OF THE FOLLOWING QUESTIONS.]<br>
<br>
DO YOU WANT TO REPLACE THE FILE SYSTEM ON THE PUBLIC STRUCTURE? <b><u>Y</u></b><br>
<br>
DO YOU WANT TO DEFINE THE PUBLIC STRUCTURE? <b><u>Y</u></b><br>
<br>
HOW MANY PACKS ARE IN THIS STRUCTURE: <b><u>1</u></b><br>
<br>
ON WHICH "CHANNEL,UNIT" IS LOGICAL PACK # 0 MOUNTED: <b><u>?</u></b><br>
[ENTER A PAIR OF NUMBERS SEPARATED BY A COMMA THAT SPECIFY THE<br>
 CHANNEL AND UNIT UPON WHICH THE APPROPRIATE PACK IS MOUNTED.<br>
 THE FOLLOWING IS A LIST OF VALID CHANNEL,UNIT PAIRS:<br>
0,0 ;TYPE=RP06<br>
0,1 ;TYPE=RP06,OFFLINE<br>
0,2 ;TYPE=RP06,OFFLINE<br>
0,3 ;TYPE=RP06,OFFLINE<br>
0,4 ;TYPE=RP06,OFFLINE<br>
0,5 ;TYPE=RP06,OFFLINE<br>
0,6 ;TYPE=RP06,OFFLINE<br>
0,7 ;TYPE=RP06,OFFLINE<br>
]<br>
<br>
ON WHICH "CHANNEL,UNIT" IS LOGICAL PACK # 0 MOUNTED: <b><u>0,0</u></b><br>
<br>
DO YOU WANT THE DEFAULT SWAPPING SPACE? <b><u>N</u></b><br>
<br>
HOW MANY PAGES FOR SWAPPING? <b><u>5000</u></b><br>
<br>
DO YOU WANT THE DEFAULT SIZE FRONT END FILE SYSTEM? <b><u>N</u></b><br>
<br>
HOW MANY PAGES FOR THE FRONT END FILE SYSTEM? <b><u>0</u></b><br>
<br>
DO YOU WANT THE DEFAULT SIZE BOOTSTRAP AREA? <b><u>N</u></b><br>
<br>
HOW MANY PAGES FOR THE BOOTSTRAP FILE? <b><u>100</u></b><br>
<br>
[STRUCTURE "PS" SUCCESSFULLY DEFINED]<br>
<br>
[PS MOUNTED]<br>
?PS UNIT 0 HAS NO BAT BLOCKS.<br>
DO YOU WANT TO WRITE A SET OF PROTOTYPE BAT BLOCKS? <b><u>Y</u></b><br>
<br>
%%NO SETSPD<br>
<br>
System restarting, wait...<br>
ENTER CURRENT DATE AND TIME: <b><u>23-NOV-2015 21:24</u></b><br>
<br>
YOU HAVE ENTERED MONDAY, 23-NOVEMBER-2015 9:24PM,<br>
 IS THIS CORRECT (Y,N) <b><u>Y</u></b><br>
WHY RELOAD? <b><u>RED 405 BUILD</u></b>
<br>
<SYSTEM>ACCOUNTS-TABLE.BIN NOT FOUND - ACCOUNT VALIDATION IS DISABLED
<br>
RUNNING DDMP<br>
<br>
<br>
NO SYSJOB<br>
NO EXEC<br>

At this point, press ^C to grab the computer's attention. The monitor
responds with a mini-exec prompt. We use this mini-exec to load the exec
from the tape.  Please note that you only type G, the mini-exec fills in
the "ET FILE "... The error message at this point is expected, the tape
drive needs to space past the current file mark. We repeat the GET FILE
command.

<b><u>^C</u></b><br>
MX><b><u>G</u></b>ET FILE <b><u>MTA0:</u></b><br>
<br>
INTERRUPT AT 0<br>
MX><b><u>G</u></b>ET FILE <b><u>MTA0:</u></b><br>
<br>
This loaded the TOPS-20 EXEC. To start TOPS-20, enter an "S", the mini-exec
completes the START command.

MX><b><u>S</u></b>TART

 TOPS-20 Command processor 4(560)<br>
<br>
Enable capabilities.<br>
<br>
<b><u>@ENABLE</u></b>

At this point, we have an empty public structure file system on the RP06,
and a running TOP-20 EXEC. Up to this point, this followed the usual
procedure to install TOPS-20.

Create a file named SERIAL which contains the serial number of this KS10.
The script below edits the microcode to embed the serial number from this
file into the microcode. At boot time on a real KS10, the console process
would load the microcode into the KS10 microcode CRAM.

The serial number used by SIMH is hardwired to be 4097. We'll just set
the serial number to 4097 in the procedure below.

Since the KS10 FPGA microcode is stored in ROM and is created when the
FPGA is synthesized, this doesn't do anything for the KS10 FPGA either.

<b><u>$COPY TTY: SERIAL</u></b><br>
 TTY: => SERIAL..1<br>

<b><u>4097</u></b><br>
<b><u>^Z</u></b>

Copy the installer command script from MTA0:

$<b><u>COPY MTA0: INSTALL.CMD</b></u><br>
 MTA0: => INSTALL.CMD.1 [OK]<br>

Execute the installer command script.  Everything runs automatically.
You'll see a $ prompt.  Don't type at the $ prompt. The script is running
in the background.  Please be patient.  This will take about 10 minutes.

$<b><u>TAKE INSTALL.CMD</u></b><br>
 <SUBSYS>MIC.EXE.1 SAVED<br>
 MTA0: => RESTORE.MIC.1 [OK]<br>
 END OF INSTALL.CMD.1<br>
$;<UETP.LIB>RESTORE.MIC.1,  7-JUN-79 14:43:12, EDIT BY EIBEN<br>
;USES THE ORIGINAL RED-TAPE 1 TO BUILD RED-PACK<br>
DAYTIME<br>
 MONDAY, NOVEMBER 23, 2015 21:28:52<br>
$TERMINAL NO PAGE<br>
$ENA<br>
$RU MTA0:<br>
DLUSER>STR PS:<br>
DLUSER>LOA MTA0:<br>
<br>
DONE.<br>
DLUSER>EXIT<br>
$RU MTA0:<br>
DUMPER>TAPE MTA0:<br>
DUMPER>REST <\*>\*.\*<br>
<br>
<br>
DUMPER TAPE # 1, RED405-ORIGINAL :<DIAGNOSTICS>, FRIDAY,  7-AUG-81 2139<br>
LOADING FILE(S) INTO PS:<DIAGNOSTICS><br>
<br>
END OF SAVESET<br>
DUMPER>REST <\*>\*.\*<br>
<br>
<br>
DUMPER TAPE # 1, RED405-ORIGINAL :<F-S>, FRIDAY,  7-AUG-81 2142<br>
LOADING FILE(S) INTO PS:<F-S><br>
<br>
END OF SAVESET<br>
DUMPER>REST <\*>\*.\*<br>
<br>
<br>
DUMPER TAPE # 1, RED405-ORIGINAL :<RED>, FRIDAY,  7-AUG-81 2142<br>
LOADING FILE(S) INTO PS:<RED><br>
<br>
END OF SAVESET<br>
DUMPER>REST <\*>\*.\*<br>
<br>
<br>
DUMPER TAPE # 1, RED405-ORIGINAL :<SUBSYS>, FRIDAY,  7-AUG-81 2143<br>
LOADING FILE(S) INTO PS:<SUBSYS><br>
<br>
END OF SAVESET<br>
DUMPER>REST <\*>\*.\*<br>
<br>
<br>
DUMPER TAPE # 1, RED405-ORIGINAL :<SYSTEM>, FRIDAY,  7-AUG-81 2148<br>
LOADING FILE(S) INTO PS:<SYSTEM><br>
<br>
END OF SAVESET<br>
DUMPER>REST <\*>\*.\*<br>
<br>
<br>
DUMPER TAPE # 1, RED405-ORIGINAL :<UETP.LIB>, FRIDAY,  7-AUG-81 2149<br>
LOADING FILE(S) INTO PS:<UETP.LIB><br>
<br>
END OF SAVESET<br>
DUMPER>REST <\*>\*.\*<br>
<br>
<br>
DUMPER TAPE # 1, RED405-ORIGINAL :<UETP.LIB>, FRIDAY,  7-AUG-81 2153<br>
LOADING FILE(S) INTO PS:<REL><br>
<br>
END OF SAVESET<br>
DUMPER>REST <\*>\*.\*<br>
<br>
<br>
DUMPER TAPE # 1, RED405-ORIGINAL :<UETP.MIC>, FRIDAY,  7-AUG-81 2153<br>
LOADING FILE(S) INTO PS:<UETP.MIC><br>
<br>
END OF SAVESET<br>
DUMPER>REST <\*>\*.\*<br>
<br>
<br>
DUMPER TAPE # 1, RED405-ORIGINAL :<UNSUPPORTED>, FRIDAY,  7-AUG-81 2153<br>
LOADING FILE(S) INTO PS:<UNSUPPORTED><br>
<br>
END OF SAVESET<br>
DUMPER>REW<br>
DUMPER>EXIT<br>
$TV<br>
<br>
\*;Y$$<br>
INPUT FILE: <OPERATOR>SERIAL<br>
6 CHARS<br>
\*BJ$1XZ$$<br>
\*<br>
;Y$$<br>
INPUT FILE: <UETP.LIB>PS-MICRO.MIC<br>
1315 CHARS<br>
\*SSERIAL $K$GZ$$<br>
\*<br>
;U$$<br>
OUTPUT FILE: <UETP.LIB>PS-MICRO.MIC<br>
\*;Y$$<br>
INPUT FILE: <UETP.LIB>RED-MICRO.MIC<br>
1362 CHARS<br>
\*SSERIAL $K$GZ$$<br>
\*<br>
;X$$<br>
OUTPUT FILE: <UETP.LIB>RED-MICRO.MIC<br>
<br>
$RU <SYSTEM>MAKDMP<br>
<br>
MAX SIZE OF MEMORY IN K (512): 512<br>
$DO PS-MICRO<br>
$;<UETP.LIB>PS-MICRO.MIC.1,  7-JUN-79 14:15:50, EDIT BY EIBEN<br>
;WRITES 8080-FILE AREA<br>
DAYTIME<br>
 MONDAY, NOVEMBER 23, 2015 21:29:30<br>
$TERMINAL NO PAGE<br>
$ENA<br>
$CONN <DIAGNOSTICS><br>
$RUN <DIAGNOSTICS>SMFILE.EXE<br>
<br>
DECSYSTEM 2020 DIAGNOSTICS FE-FILE PROGRAM<br>
VERSION 0.3, TOPS-20, KS10, CPU#=4097<br>
[FOR HELP TYPE "HELP"]<br>
SMFILE>;        WE WANT TO UPDATE THE BOOTSTRAP AREA ON PS:<br>
WRI SET PS:<ROOT-DIRECTORY>BOOTSTRAP.BIN<br>
SMFILE>;        WE WANT TO START CLEAN<br>
WRITE RESET<br>
SMFILE>;        WE HAVE TO READ M-CODE IN FIRST<br>
READ KS10.ULD<br>
SMFILE>;        WHAT VERSION OF M-CODE ARE WE HANDLING?<br>
EXA CRAM 137<br>
SHOULD BE:      000137/35770707000001170000377760454102<br>
<br>
C    J   #  ALU S/D  A/B RBM SPEC DISP SKIP T C SC FE FM MC DV MP C/LR M<br>
0 3577 000117 3 771 0005 437   00   70   70 0 0  0  0  0  0  0  0  4 0 0<br>
<br>
SMFILE>;        WE HAVE TO SPECIFY A DEC-CERTIFIED SERIAL-NUMBER<br>
SERIAL 4097<br>
SMFILE>WRITE CRAM<br>
SMFILE>;        AND THE BOOT FOR THE MONITOR<br>
WRITE BOOT <SYSTEM>SMBOOT.EXE<br>
SMFILE>;        AND OUR DIAGNOSTIC BOOT<br>
WRITE DIAGBT SMMON.EXE<br>
SMFILE>;        AND BOOT-CHECK 2<br>
WRITE BC2 SMBC2.EXE<br>
SMFILE>;        AT LAST WE HAVE TO UPDATE THE HOME-BLOCKS<br>
WRITE DONE<br>
<br>
[HOME BLOCKS SET]<br>
SMFILE>;        NOW WE WRITE OUT THE SAME M-CODE FOR LATER USE ON MAGTAPE<br>
OUTPUT CRAM PS:<SYSTEM>KS10.RAM<br>
SMFILE>;        WE WANT A NEW M-CODE FOR DIAGNOSTICS<br>
OUTPUT CRAM PS:<DIAGNOSTICS>SMTAPE.RAM<br>
SMFILE>;        WE ALSO NEED THE MONITOR-MAGTAPE BOOT<br>
OUTPUT MTBOOT <SYSTEM>SMMTBT.EXE PS:<SYSTEM>MTBOOT.RDI<br>
SMFILE>;LETS CHECK A LITTLE BIT , WHAT WE HAVE DONE<br>
WRI SET PS:<ROOT-DIRECTORY>BOOTSTRAP.BIN<br>
SMFILE>;        WHAT DISK WERE WE USING?<br>
INF DISK<br>
<br>
USING PS        RP06<br>
<br>
SMFILE>;        DID WE APPROACH BOUNDARIES?<br>
INF FREE<br>
<br>
FRONT-END FREE PAGES = 28<br>
<br>
SMFILE>;        WHERE ARE WE LOCATED?<br>
INF FEFILE<br>
<br>
DISK ADDRESS IN HOME BLOCK = 100000 000574<br>
LENGTH IN HOME BLOCK =       000000 000620<br>
8080 POINTER IN HOME BLOCK = 000100 000000<br>
<br>
SMFILE>;        DID WE GO INTO "FUTURE" STUFF?<br>
INF IND<br>
<br>
THE FOLLOWING FRONT-END INDIRECT FILES EXIST:<br>
<br>
FRONT-END FREE PAGES = 28<br>
<br>
SMFILE>;        ..AND FINALLY GO BACK TO MONITOR-MODE<br>
EXIT<br>
$DISABLE<br>
@DAYTIME<br>
 MONDAY, NOVEMBER 23, 2015 21:29:53<br>
@TERMINAL PAGE<br>
@UNL MTA0:<br>
@CONN<br>
@DAYTIME<br>
 MONDAY, NOVEMBER 23, 2015 21:29:57<br>
@TERMINAL PAGE<br>
@<br>
[MICEMF - END OF MIC FILE: RESTORE.MIC.1 ]<br>
@KMIC<br>
@<br>

At this point, the RED PACK RP06 disk has been created. Type ^E to get back to SIMH.

<b><u>^E</u></b><br>
Simulation stopped, PC: 000003 (SOJG 2,3)<br>

Ask TOPS-20 to shut down.

sim> <b><u>set cty stop</u></b><br>
sim> <b><u>c</u></b><br>
\*\*HALTED\*\*

HALT instruction, PC: 010612 (JSR 0,5210)

Exit SIMH.

sim> <b><u>quit</u></b><br>
Goodbye

<!--
Copyright 2023 Rob Doyle
SPDX-License-Identifier: GPL-2.0
-->

<h1>22 Exploring the REDPACK</h1>

<pre>
    KS10: Console started.
    KS10: Copyright 2012-2021 (c) Rob Doyle.  All rights reserved.
    KS10: FPGA Firmware is REV 00.36
    KS10: Console Interface Register test completed successfully.
    KS10: Halt Status thread started.
    KS10: Tape thread started.
    KS10: CTY thread started.
    TAPE: Successfully opened tape file: "red405a2.tap" (28589419 bytes).
    KS10: Booting KS10.
    KS10: Running.
    KS10: Halted.
    TAPE: Tape file is valid.
    KS10: RP06 successfully initialized SDHC media.
    KS10: Halt Cause: Microcode Startup. (PC=000000)
    KS10> rp boot
    KS10: Reading Home Block.
    KS10: Reading FE File Page.
    KS10: Reading Monitor Pre-Boot Page.
    KS10: Booting from address 0001000.
    KS10: Running.

    * SMMON [DSQDC] - DECSYSTEM 2020 DIAGNOSTIC MONITOR - VER 0.3 *

    SMMON CMD - <b><u>R&lt;CR&gt</u></b>

    UBA # - <b>0&lt;CR&gt</b>
    DISK:<DIRECTORY> OR DISK:[P,PN] - <b><u>?&lt;CR&gt</u></b>

    DSKB    RP06    TOPS10
    DSKC    RP06    TOPS10
    PS      1,0     RP06    TOPS20

    DISK:<DIRECTORY> OR DISK:[P,PN] - <b><u>PS:?&lt;CR&gt</u></b>

    ACCOUNTS.DIRECTORY
    BACKUP-COPY-OF-ROOT-DIRECTORY.IMAGE
    BOOTSTRAP.BIN
    DIAGNOSTICS.DIRECTORY
    DSKBTTBL.
    F-S.DIRECTORY
    INDEX-TABLE.BIN
    MFG.DIRECTORY
    NEW-SUBSYS.DIRECTORY
    NEW-SYSTEM.DIRECTORY
    OPERATOR.DIRECTORY
    RED.DIRECTORY
    REL.DIRECTORY
    ROOT-DIRECTORY.DIRECTORY
    SPOOL.DIRECTORY
    SUBSYS.DIRECTORY
    SYSTEM.DIRECTORY
    UETP.DIRECTORY
    UNSUPPORTED.DIRECTORY

    DISK:<DIRECTORY> OR DISK:[P,PN] - <b><u>PS:&lt;CR&gt</b></u>

    SMMON CMD - <b><u>H&lt;CR&gt</b></u>

    NORMAL START = 20000
    RESTART/ABORT = 20001
    PRINT TEST TITLE = 20002
    RESTART CURR TEST = 20003

    COMMANDS;
    STD=START DIAGNOSTIC
    STM=REINITIALIZE START
    STL=START LOADER
    START=START DIAGNOSTIC
    SFSTRT=SPECIAL FEATURE START
    PFSTRT=POWER FAIL START
    REE=REENTER
    DDT=DDT
    START1=SPECIAL START 1
    START2=SPECIAL START 2
    START3=SPECIAL START 3
    START4=SPECIAL START 4
    START5=SPECIAL START 5
    SMMON=LOAD SMMON
    SMMAG=LOAD SMMAG
    SMAPT=LOAD SMAPT

    R=RESELECT, X=XPN, I=INTERNAL, T=TTY, D=DEVICE,
    S=SINGLE, F=DIR, L=LIST, G=GO

    DEVICES;
    UBA #
      0 = UBA 1, RH ADR 776700
      1 = UBA 1, RH ADR 776700
      2 = UBA 2, RH ADR 776700
      3 = UBA 3, RH ADR 776700
      # = UBA ADDRESS
    ?= IDENTIFY DISKS, DSK:?= MASTER DIRECTORY

    SMMON CMD - <b><u>F&lt;CR&gt</b></u>

    BEWARE.TXT      2       CONVRT.SAV      32
    CZDLDD.BIN      26      CZDLDG.BIN      27
    CZDMCC.BIN      32      CZDMEC.BIN      28
    CZDMED.BIN      28      CZDMFB.BIN      31
    CZDMHB.BIN      19      CZDMHC.BIN      19
    CZDPBC.BIN      26      CZDPCD.BIN      22
    CZDPDD.BIN      21      CZDPEB.BIN      11
    CZM9BA.BIN      8       CZM9BD.BIN      12
    CZQMCF.BIN      27      CZQMCG.BIN      27
    DECX11.BIN      62      DECX11.CNF      1
    DECX11.MAP      2       DIAG.DN22       1
    DMPBOT.BIN      1       DS65B.BIN       63
    DSANA.SAV       137     DSANAL.KMC      7
    DSANAM.KMC      6       DSANB.SAV       35
    DSCDA.SAV       51      DSDUA.SAV       74
    DSDZA.SAV       51      DSKAA.SAV       19
    DSKAB.SAV       21      DSKAC.SAV       15
    DSKAD.SAV       17      DSKAE.SAV       13
    DSKAF.SAV       16      DSKAG.SAV       8
    DSKAH.SAV       33      DSKAI.SAV       38
    DSKAJ.SAV       26      DSKAK.SAV       48
    DSKAL.SAV       52      DSKAM.SAV       33
    DSKBA.SAV       98      DSKCA.SAV       26
    DSKCB.SAV       13      DSKCC.SAV       27
    DSKCD.SAV       49      DSKCE.SAV       39
    DSKCF.SAV       72      DSKCG.SAV       48
    DSKDA.SAV       110     DSKEA.SAV       40
    DSKEB.SAV       29      DSKEC.SAV       25
    DSKFA.SAV       14      DSKMA.SAV       77
    DSLPA.SAV       119     DSLTA.SAV       8
    DSMMA.SAV       34      DSMMB.SAV       6
    DSMMC.SAV       16      DSMMD.SAV       11
    DSPCA.SAV       90      DSPCB.SAV       71
    DSRHA.SAV       46      DSRMA.SAV       190
    DSRMB.SAV       191     DSRPA.SAV       200
    DSTUA.SAV       181     DSTUB.SAV       97
    DSUBA.SAV       50      DSXLA.INP       9
    DUMP0.DMP       112     DZDMCB.BIN      32
    DZDMEB.BIN      27      DZDMFB.BIN      31
    DZDMHB.BIN      19      GKAAA0.BIC      15
    GKABC0.BIC      16      KS10.MCL        442
    KS10.MCR        1777    KS10.RAM        48
    KS10.RSQ        8       KS10.ULD        165
    SMAPT.HLP       1       SMAPT.SAV       12
    SMBC2.EXE       136     SMBC2.SAV       125
    SMCPU.CMD       1       SMDDT.HLP       8
    SMDDT.SAV       27      SMFILE.EXE      168
    SMFILE.HLP      2       SMFILE.TXT      15
    SMFLT.CMD       1       SMMAG.EXE       36
    SMMAG.SAV       18      SMMON.EXE       36
    SMMON.SAV       25      SMTAPE.DIR      14
    SMTAPE.MTA      3       SMTAPE.RAM      48
    SMTAPE.RDI      4       SMTAPE.SAV      30
    SMUSR.CMD       1       SUBSM.SAV       23
    SUBUSR.SAV      18      ZDLDB0.BIN      20
    ZDPBBX.BIN      26      ZDPCBX.BIN      22
    ZDPDBX.BIN      22      ZDPEA0.BIN      12
    ZDPFB0.BIN      4
    SMMON CMD - <b><u>L&lt;CR&gt</b></u>

    FILE.EXT - <b><u>BEWARE.TXT&lt;CR&gt</b></u>

                    JULY 1981 KS10 DIAGNOSTIC UPDATE
                    ---------------------------------
    THE MASTER DIAGNOSTIC MAGTAPE DSXLA HAS BEEN REVISED
    FROM    REVISION         0.4    FROM REVISION   0.5

    THE FOLLOWING CHANGES HAVE BEEN MADE TO DSXLA

    DIAGNOSTIC NAME         OLD REV LEVEL           NEW REV LEVEL
    ---------------         -------------           -------------
    DSANA.SAV               NEW                     0.2
    DSANB.SAV               NEW                     0.2
    DSLPA.SAV               0.5                     0.7
    DSPCA.SAV               NEW                     0.1
    DSPCB.SAV               NEW                     0.1
    DSTUA.SAV               0.2                     0.3

    THE FOLLOWING 11 DIAGNOSTICS WERE ADDED TO THE DSXLA DIAGNOSTIC
    MAGTAPE. THEY ARE ALSO ADDED TO THE KS10 FICHE LIBRARY.

    CZDLDG.BIN              NEW                     0.7
    CZQMCG.BIN              NEW                     0.7
    CZDPBC.BIN              NEW                     0.3
    CZDPCD.BIN              NEW                     0.4
    CZDPDD.BIN              NEW                     0.4
    CZDPEB.BIN              NEW                     0.2
    ZDPFB0.BIN              NEW                     0.2
    CZDMCC.BIN              NEW                     0.3
    CZDMED.BIN              NEW                     0.4
    CZDMFC.BIN              NEW                     0.3
    CZDMGD.BIN              NEW                     0.4
    CZDMHC.BIN              NEW                     0.3
    CZM9BD.BIN              NEW                     0.4
    DECX11.BIN              NEW
    DMPBOT.BIN              NEW
    GKAAA0.BIC              NEW                     0.1
    GKABC0.BIC              NEW                     0.3

    ***************************************************
    DSTUA.SAV 0.3 FAILS TEST 132 IF STOP HITCH GAP ECO
    IS INSTALLED.
    SMMON CMD - <b><u>T&lt;CR&gt</b></u>

    NAME    PASSES  RH SWS  ITERATIONS
    DSKAA   10      0       1
    <b><u>^Z</b></u>

    DSKAA.

    SMMON PASS 1
    DSKAA.

    SMMON PASS 2
    DSKAA.

    SMMON PASS 3
    DSKAA.

    SMMON PASS 4
    DSKAA.

    SMMON PASS 5
    DSKAA.

    SMMON PASS 6
    DSKAA.

    SMMON PASS 7
    DSKAA.

    SMMON PASS 8

    CMD'S REQUIRED
    SMMON CMD - <b><u>T&lt;CR&gt</b></u>

    NAME    PASSES  RH SWS  ITERATIONS
    DSKAB   10      0       1
    <b><u>^Z</b></u>

    DSKAB.

    SMMON PASS 1
    DSKAB.

    SMMON PASS 2
    DSKAB.

    SMMON PASS 3
    DSKAB.

    SMMON PASS 4
    DSKAB.

    SMMON PASS 5
    DSKAB.

    SMMON PASS 6
    DSKAB.

    SMMON PASS 7
    DSKAB.

    SMMON PASS 8

    CMD'S REQUIRED
    SMMON CMD -

</pre>
<!--
Copyright 2023 Rob Doyle
SPDX-License-Identifier: GPL-2.0
-->

<h1>23 Building the Microcode</h1>

<p>This wiki page documents the process to build the KS10 FPGA microcode.
  It assumes that the changes to the microcode source have already been
  made and is ready to be built.
</p>

<p>This document is under construction.</p>



