# Overview
This project.

# Video Outline
Link to video: [Li‐Huan Lu Final Project Video](https://drive.google.com/file/d/1RmA_JkUZz0f9uckNfH7uFkIds9LFA_I4/view?usp=sharing)

The video demonstrates:
* Project Overview
* Hardware Setup
* Code Structure
* Working System Demonstration

## Challenges
My most difficult challenges when implementing this project were:
* At first, I am not getting the correct value from the SPI temperature sensor, and it takes a lot of time isolating the problems. I start modifying the device tree settings and making changes to the driver code, but still getting the wrong value. Then I use the logic analyzer to check if the SPI transmission is correct. To probe the signal while transferring, I plug the sensor board to breadboard instead of connecting wires between the board and RPi directly, and the sensor starts working. So, it turns out to be a hardware issue not software.
* Communicate with the LCD module through I2C. It is more complicated to use I2C than directly controlling the pins of the LCD.

## Lessons Learned
The most important topics I learned from this project were:
* Create custom Linux image for Raspberry Pi 4.
* Add device drivers to the image that use differenet protocols (GPIO, I2C, and SPI).
* Use oscilloscope or logic analyzer for debug, instead of keep modifying code when something is not working.