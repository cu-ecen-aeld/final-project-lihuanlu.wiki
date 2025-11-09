# Overview
## Project Overview - Household Temperature Control System
This project is to emulate a thremostat using Raspberry Pi 4B along with push buttons, a temperature sensor, and a LCD for user interaction. The three components will be added as devices to the image. The user will use push buttons to send GPIO signals to the kernel for setting desired room temperature. The program will decide to turn on the AC or the heater based on the temperature set and the value read from the SPI temperature sensor. Information will be displayed on the LCD through I2C communication.

### Goals
* Create three device drivers that use GPIO, I2C, and SPI respectively to communicate with kernel.
* Create user space application for controlling the devices using ioctl.

## Hardware Components
* I2C LCD Module - LCD1602
* SPI Temperature Sensor - DS1722U+ (A breakout board I created when taking ECEN5613)
* Button Device - Three push buttons for select/up/down control signal

## High-Level Block Diagram
![](https://github.com/lihuanlu/wiki_image/blob/main/blockdiagram_1109.jpg)

# Target Build System
This project uses buildroot as the build system.

# Hardware Platform
This project uses Raspberry Pi 4 Model B as the hardware platform. The board is procured by myself.

# Open Source Projects Used
For now, I am not planning to use any Open Source Projects.

# Previously Discussed Content
The knowledge of building a system using buildroot and adding device driver to image from previous assignments.

# New Content
I2C, SPI, and GPIO communication between the kernel and the devices.

# Shared Material
I am planning to leverage the code structures of aesdsocket and aesdchar device from previous assignments.  

aesdsocket for main temperature control application  
aesdchar for the three devices

# Source Code Organization
[Buildroot Repository](https://github.com/cu-ecen-aeld/final-project-lihuanlu)  
[Device Code Repository](https://github.com/lihuanlu/final-project-devices-lihuanlu)  

# Schedule Page
[Schedule Page](https://github.com/users/lihuanlu/projects/2)
