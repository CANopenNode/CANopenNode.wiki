# Welcome to the CANopenNode wiki!


## Implementations on different microcontrollers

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
* https://github.com/vestas-wind-systems/zephyr/tree/canopennode (for now)
* Feature request: https://github.com/zephyrproject-rtos/zephyr/issues/15278
* Status: Alpha
* Features: OD storage, LED indicators, SDO server demo for Zephyr RTOS
* Development tools: Zephyr SDK
* Demo hardware: Any development board with CAN interface and Zephyr support (see https://docs.zephyrproject.org/latest/boards/index.html)

### Mbed-os RTOS + STM32 F091RC
* CANopenNode integration with Mbed-os RTOS
* https://github.com/Alphatronics/mbed-os-example-canopen
* Status: Stable
* Features: OD storage, GPIO
* Development tools: Mbed CLI (, gcc 7)
* Demo hardware: STM32 Nucleo F091RC (or similar) development board with CAN interface (see https://os.mbed.com/platforms/ST-Nucleo-F091RC)
