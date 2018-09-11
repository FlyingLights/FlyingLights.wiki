If you want to make a routine to music you need to build an Arduino controlled MP3 player so that the ground control system can trigger music at exactly the same time as the LED display begins. 

There are two versions of the MP3 player although both are best on Adafruit Music Maker boards. One on the [Featherwing](https://www.adafruit.com/product/3357) version and one on the [Arduino Uno](https://www.adafruit.com/product/1790) version. We suggest you build the feather version unless you already have the parts for the other. It is simple to assemble and very neat. 

## Feather MP3 Player

All you need to build this system is three boards and some header pins.

* 1x [Adafruit Feather M0 Basic Proto board](https://www.adafruit.com/product/2772)
* 1x [Adafruit Music Maker FeatherWing](https://www.adafruit.com/product/3357)
* 1x [Adafruit Feather M0 RFM96 LoRa Radio - 433MHz](https://www.adafruit.com/product/3179)

### Files to be uploaded

  * **Feather_MP3_Player.ino**

    This code runs on the [Adafruit Feather M0 Basic Proto board](https://www.adafruit.com/product/2772). It controls the Featherwing Music Maker board.

  * **Feather_MP3_Receiver.ino**

    This code runs on a Feather M0 LORA board. It receives signals from the ground control system and communicates with the other board using 4 pins. (We have tried to enable I2C communication between these boards but the I2C communication between Feather boards is not entirely reliable).

## Arduino Uno MP3 Player

### Files to be uploaded

  * **MP3_Player.ino**

    This code runs on the Arduino UNO with an Adafruit Music Maker board stacked on top of it. It controls the Music Maker board.

  * **I2C_Receiver.ino**

    This code runs on an Arduino UNO connected to a LORA radio module. It receives signals from the ground control system and communicates with the other board by I2C.

## SD Card Files

You need to place two mp3 files on a micro SD card in the Adafruit Music Maker board. 

* **music.mp3**

  File plays when **run** mode is selected.

* **demo.mp3**

  File plays when **demo** mode is selected.