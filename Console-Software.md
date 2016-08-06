The console software is an application built on top of the SafeRTOS Real Time Operating System (RTOS) for embedded processors. SafeRTOS provides rudimentary priority-based multitasking, queue-based intertask communications, semaphores, other simple OS features. More interestingly, the SafeRTOS executable is built-in to the Console Microcontroller’s ROM – so it doesn’t use any Flash Memory.

The console software uses a mix of off-the-shelf and custom software components. The off-the-shelf software components that are used by the console software are listed below:

<ul>
  <li>Revision 9107 of the Stellaris Peripheral Driver Library – Copyright (c) 2005-2012 Texas Instruments Incorporated. This library is located in the internal ROM of the LM3S9B96 microcontroller.</li>
  <li>SafeRTOS – Copyright (C) Wittenstein High Integrity Systems. The SafeRTOS object code is also located in the internal ROM of the LM3S9B96 microcontroller.</li>
  <li>FatFs R0.09b – FAT Filesystem – Copyright (C) 2013, ChaN, all right reserved.</li>
  <li>lwIP TCP/IP stack – Copyright (c) 2001-2004 Swedish Institute of Computer Science.</li>
</ul>

The Console Microcontroller is implemented using a mix of C and C++ software – most of the KS10 console software is implemented in C++ while the COTS FAT32 filesystem software and the lwIP TCP/IP stack is implemented in plain old C. All code is built using a GCC embedded ARM toolset.

The code can be loaded into the LM3S9B96 microcontroller using the openocd application via the USB hardware that is included on the board.