If you want to make a routine to music you need to build an Arduino controlled MP3 player so that the ground control system can trigger music at exactly the same time as the LED display begins. 

There are two versions of the MP3 player although both are best on Adafruit Music Maker boards. One on the [Featherwing version](https://www.adafruit.com/product/3357) and one on the [Arduino Uno version](https://www.adafruit.com/product/1790). We suggest you build the feather version unless you already have the parts for the other. It is simple to assemble and very neat. 

## Feather MP3 Player

## Arduino Uno MP3 Player

### Files

  * **MP3_Player.ino**

    This code runs on an Arduino UNO with an Adafruit Music Maker board stacked on top of it. It is connected 
by I2C to another Arduino UNO that acts as a radio receiver. 

  * **I2C_Receiver.ino**

    This code runs on an Arduino UNO connected to a LORA radio module. It is connected by I2C to another Arduino UNO that plays mp3 files. 

## SD Card Files

You need to place two mp3 files on a micro SD card in the Adafruit Music Maker board. 

* **music.mp3**

  File plays when **run** mode is selected.

* **demo.mp3**

  File plays when **demo** mode is selected.