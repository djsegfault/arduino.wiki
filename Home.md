# LightBright Arduino-based lighting controller
## Introduction
This project is developed by David Kramer (djsegfault on github) to use an Arduino Mega 2650 as a lighting controller, with enough functionality to use it for DJ shows, small concerts, theatre, etc.

## Feature Goals
* Digital light control (on/off)
   * I use an 8-channel solid state relay board
* Analog light control (PWM output)
   * I use NPN Power MOSFETs to control a strip of RGB LEDs
* Sequencing (sequential light patterns)
   * Program a series of patterns to turn channels to different pannels
* Color organ (lights responding to music using an MSGEQ7 board
* PS/2 keyboard control
   * In order to cheaply add the dozens of switches needed, I added a PS/2 keyboard, which connects right to the Arduino board
   * The keyboard map is configurable
   * The keyboard code can be disabled
* Bluetooth control 
   *Still in design stages, but you should be able to control it from a phone or tablet
* Professionally written software
   * Unit tests for low level functionality
   * Objects created for encapsulation and reuse
   * Clear documentation
   * Hosted on GitHub

