# CANopenNode Wiki
Please feel free to edit this wiki. Any topics on CANopen are welcome, but please keep quality.

## Implementation on different devices
With CANopenNode there are possible many different implementations on many different hardware, with many different development tools, by many different developers. It is not possible for single project maintainer to keep all the hardware interfaces updated. For that reason all hardware specific files are not part of the CANopenNode project.
Any developer, who wish to cooperate and share his device or microcontroller implementation, should follow the [Note for contributors](https://github.com/CANopenNode/CANopenNode#note-for-contributors)

### Linux
* _CANopenSocket_ - CANopen implementation for Linux SocketCAN with master command interface.
* https://github.com/CANopenNode/CANopenSocket
* Status: stable
* Features: OD storage, SDO client
* Systems: Linux PC, Raspberry PI, etc.
* Development tools: Linux

### PIC32, dsPIC30, dsPIC33
* _CANopenPIC_ - CANopen demo implementation for PIC microcontrollers from Microchip.
* https://github.com/CANopenNode/CANopenPIC
* Status: stable
* Features: OD storage, SDO client demo for PIC32, error counters
* Development tools: MPLAB X
* Demo hardware: Explorer 16 from Microchip

### Zephyr RTOS
* CANopenNode integration with Zephyr RTOS
* https://github.com/zephyrproject-rtos/zephyr/tree/master/subsys/canbus/canopen
* Example integration: https://docs.zephyrproject.org/latest/samples/subsys/canbus/canopen/README.html
* Status: stable
* Features: OD storage, LED indicators, SDO server demo for Zephyr RTOS
* Development tools: Zephyr SDK
* Demo hardware: Any development board with CAN interface and Zephyr support (see https://docs.zephyrproject.org/latest/boards/index.html)

### Mbed-os RTOS + STM32 (F091RC, L496ZG)
* CANopenNode integration with Mbed-os RTOS
* https://github.com/Alphatronics/mbed-os-example-canopen
* Status: Stable
* Features: OD storage, LED indicators, GPIO
* Development tools: Mbed CLI (gcc 7)
* Demo hardware: STM32 Nucleo F091RC (or similar) development board with CAN interface (see https://os.mbed.com/platforms/ST-Nucleo-F091RC)

### Kinetis K20 (ARM)
* CANopenNode driver for Teensy3 (Kinetis K20 ARM)
* https://github.com/c0d3runn3r/CANopenNode/tree/add-k20-driver, https://github.com/CANopenNode/CANopenNode/pull/28
* Status: outdated, still integrated into CANopenNode. Must be separated - start new project with driver and example, then include CANopenNode as a git submodule. 
* Features: ?
* Development tools: (see [readme](https://github.com/c0d3runn3r/CANopenNode/tree/add-k20-driver/stack/ARM_Kinetis_K20_teensy))
* Demo hardware: Teensyduino, [Teensy3](https://www.pjrc.com/store/teensy32.html)

### Retired
Here are listed old known implementations with unknown status and support.
* Driver files will be removed from CANopenNode, example project may be made for each device:
  * LPC1768 (MBED) (released in 2016) [known example from 2016](https://github.com/exmachina-dev/CANopenMbed)
  * RTOS eCos ([released in 2013, old repo](http://sourceforge.net/p/canopennode/code_complete/))
  * Atmel SAM3X ([released in old repo](http://sourceforge.net/p/canopennode/code_complete/))
  * ST STM32 ([released in old repo](http://sourceforge.net/p/canopennode/code_complete/))
  * NXP LPC177x_8x ([released in old repo](http://sourceforge.net/p/canopennode/code_complete/))
  * Freescale MCF5282 ([released in old repo](http://sourceforge.net/p/canopennode/code_complete/))
* BECK IPC Embedded Web-Controller SC243 ([last release 2015, old repo](http://sourceforge.net/p/canopennode/code_complete/))
* AD ADSP-CM408 mixed signal controller Contributed by Analog devices, Inc. ([released in 2014](http://sourceforge.net/projects/canopennode-for-adsp-cm408f/))
* Microchip PIC18F ([last release 2006](https://sourceforge.net/projects/canopennode/files/canopennode/))