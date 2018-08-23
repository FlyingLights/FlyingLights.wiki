The aim is to have a night flying system that can be triggered remotely and synchronised perfectly with music. 

This system uses 433MHz LORA radio for a ground system to communicate with the heli. It also communicates with an Arduino-driven MP3 player so that music and LEDs are in time. 

I will provide code and instructions to build three different ground control systems. 

### 1) Simple Control System
A simple run/stop system based on a Feather M0 LORA. It needs very few parts other than a 1s lipo and a momentary switch or foot pedal.

### 2) Advanced Control System
A more complex control system with four modes - run, ready, demo and stop - as well as an LCD display for showing the current mode. 

### 3) Ultimate Control System
This has all the above features but also sends a spectrum analyser signal over the radio for more effects. 

I suggest you build the simple control system first and then re-use the parts to build more complex one when you have got that working. 

### Ultimate Control System Build
Here's what I used to build this system
* 2x Arduino UNOs clones. (I particularly like the ones with a separate row of inner header pin holes. They are readily available on eBay. It is much easier to use these when there are a lot of connections to make with this system and you can use the inner headers too.
* 1x [Adafruit "Music Maker" MP3 Shield](https://www.adafruit.com/product/1790)
* 1x [Adafruit RFM96W LoRa Radio Transceiver Breakout](https://www.adafruit.com/product/3073)
* 1x MSGEQ7 board. You can make your own or find them ready made but there are good reference instructions [here](https://github.com/NicoHood/MSGEQ7). 
* 4x Adafruit 16mm momentary illuminated pushbuttons (red, orange, green, blue)
* 1x Adafruit 16mm latching on/off pushbutton (white) for the power switch
* 1x Momentary foot switch

The code needed is [MSGEQ7_Transmitter.ino](https://github.com/FlyingLights/FlyingLights/tree/master/MSGEQ7_Transmitter) and [Music_Buttons_Display.ino](https://github.com/FlyingLights/FlyingLights/tree/master/Music_Buttons_Display.ino).

The circuit diagram is below. Probably best downloaded in order to see it fullsize!
NB There is another Arduino Uno stacked under the Music Maker board on the left.

![circuit diagram for ultimate control board](https://raw.githubusercontent.com/FlyingLights/FlyingLights/master/images/ultimate%20control_bb.png)