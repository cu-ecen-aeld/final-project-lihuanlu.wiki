# Overview
## Project Overview - Household Temperature Control System

## Hardware Components
* I2C LCD Module - LCD1602
* SPI Temperature Sensor - DS1722U+ (A breakout board I created when taking ECEN5613)
* Joystick Module - HW-504

## High-Level Block Diagram
![alt](url)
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
Schedule Page
