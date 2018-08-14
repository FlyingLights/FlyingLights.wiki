The aim is to have a night flying system that can be triggered remotely and synchronised perfectly with music. 

This system uses 433MHz LORA radio for a ground system to communicate with the heli. It also communicates with an Arduino-driven MP3 player so that music and LEDs are in time. 

I will provide code and instructions to build three different ground control systems. 

### 1) Simple Control System
A simple run/stop system based on a Feather M0 LORA. It needs very few parts other than a 1s lipo and a momentary switch or foot pedal.

### 2) Advanced Control System
2) A more complex control system with four modes - run, ready, demo and stop - as well as an LCD display for showing the current mode. 

### Ultimate Control System
3) This has all the above features but also sends a spectrum analyser signal over the radio for more effects. It needs an [Adafruit "Music Maker" MP3 Shield](https://www.adafruit.com/product/1790), an [Adafruit RFM96W LoRa Radio Transceiver Breakout](https://www.adafruit.com/product/3073) and [MSGEQ7 spectrum analyser chip](https://github.com/NicoHood/MSGEQ7). It requires two Arduino Unos running [MSGEQ7_Transmitter.ino](https://github.com/FlyingLights/FlyingLights/tree/master/MSGEQ7_Transmitter) and [Music_Buttons_Display.ino](https://github.com/FlyingLights/FlyingLights/tree/master/Music_Buttons_Display.ino).

I suggest you build the simple control system first and then re-use the parts to build more complex one when you have got that working. 


