# LightBright Arduino-based lighting controller
## Introduction
This project is developed by David Kramer (djsegfault on github) to use an Arduino Mega 2650 as a lighting controller, with enough functionality to use it for DJ shows, small concerts, theatre, etc.

## Feature Goals
* Digital light control (on/off)
   * I use an 8-channel solid state relay board
* Analog light control (PWM output)
   * I use NPN Power MOSFETs to control a strip of RGB LEDs
* Sequencing (sequential light patterns)
   * Program a series of patterns to turn channels to different patterns
* Lighting cues
   * Program in a series of lighting transitions and trigger (forward/next buttons, serial input, etc) as would be used in a theater
* Color organ (lights responding to music frequencies using an MSGEQ7 board
* PS/2 keyboard control
   * In order to cheaply add the dozens of switches needed, I added a PS/2 keyboard, which connects right to the Arduino board
   * The keyboard map is configurable
   * The keyboard code can be disabled at compile-time if you don't plan on using this functionality
* Bluetooth control 
   * **Still in design stages**, but you should be able to control it from a phone or tablet
* Multiple simultaneous control types: The same channel can be controlled by a sequencer, a color organ, the keyboard,...
* Professionally written software
   * Unit tests for low level functionality
   * Objects created for encapsulation and reuse
   * Clear documentation
   * Hosted on GitHub

## Hardware
* Arduino Meg 2650: Other Arduino boards should work, but the Mega has gobs of memory and IO ports.
* Omron-based 8 solid state relay board, with LEDs for each channel.  2A per channel.  Many companies rebrand these, like CJRSLRB.  
   * This is used to control house AC current digital lights (on/off)
* 6 NPN MOSFET power transistors 30V 60A (IRLB8721PBF)
   * These are connected to "analog" (PWM) ports for controlling 12V RGB LED strips, one transistor per color.  Not sure if I'll build out with 1 strip or 2.
* 12V 5A power supply as power input to the MOSFETS.
   * This came with one of the RGB LED strips, so I'm using it to power the strips
   * I would like to replace this with a higher amperage power supply. 5A isn't really enough.
*  JBtek HC-05 Wireless Bluetooth Host Serial Transceiver Module Slave and Master RS232 For Arduino 
   * I hope to write an Android app to control LightBright too
* MSGEQ7 Graphic Equalizer chip
   * This chip takes line level audio, samples it, and outputs the level at 7 different frequency bands  as serial data.  This is used for the color organ functionality
   * I bought a board on eBay that has two chips and an earphone jack, for processing both the left and right channel
   * I plan on implementing several selectable algorithms for combining the bands and channels into 0-255 range numbers for red, green, and blue controls of the RGB LED strip.
* MEGAshield kit: I use this so I can attach/detach all the connectors at once from the Arduino 
* Adafruit Perma-Proto 1/2 size breadboard: The MOSFETs are mounted on this, as well as the Bluetooth board.  Other boards, like the graphic equalizer, may connect to this for power
* Euro-style barrier strips (Philmore brand) for high voltage connections
   * I like these because everything is covered in plastic, unlike the typical ones with large exposed screws.

<blockquote class="imgur-embed-pub" lang="en" data-id="a/1HVED"><a href="//imgur.com/a/1HVED" target="_new">View photo album of the hardware</a></blockquote><script async src="//s.imgur.com/min/embed.js" charset="utf-8"></script>

## Software
All parts of the project software are tracked in !GitHub
* [https://github.com/djsegfault/arduino/tree/master/libraries/LightBrightLib](LightBrightLib): This is the main library that does most of the work
* [https://github.com/djsegfault/arduino/tree/master/lightbright/LightBrightLibTest](Library unit tests): This is a series of unit tests for LightBrightLib using arduinounit
* [https://github.com/djsegfault/arduino/tree/master/lightbright/LightBrightMain](Main Application): This is the application-specific code that glues everything together.  It also contains **LightBrightConfig.h** which is what makes the application so configurable.  You will most likely need to change this header file to match the pins you use, the number of digital and analog channels, etc.

## Third party libraries used
* [https://github.com/mmurdoch/arduinounit](ArduinoUnit): JUnit-style library for unit tests for LightBrightLib
* [PS2Keyboard](http://playground.arduino.cc/Main/PS2Keyboard): Reads keys from a PS/2 (NOT USB) keyboard so we have dozens of keys to work with, instead of using individual switches, which would be expensive and time-consuming to mount and wire.  Recognizing that everyone won't want to implement this solution, All of the keyboard code can be disabled in LightBrightConfig.h.
* [http://playground.arduino.cc/Code/Logging](Arduino-logging-library): Log4J-style logging, with logging levels.  The current level is defined in LightBrightConfig.h.  
   * *NOTE*: This library does not currently provide a mechanism for changing the current logging level, though the design makes that easy to do.   I plan on adding that functionality 

## Releases
* **1.0**: 06/30/2016 Controlling DigitalChannels relays using the PS/2 keyboard

## Future releases
* **2.0**: Controlling the RGB using the PS/2 keyboard
* **3.0**: Sequencers to run channels through a pattern at a configurable speed

