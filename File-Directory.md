# On the helicopter

### Flyinglights_Receiver.ino
This code runs on a Feather M0 LORA board that receives radio data and drives the onboard RGB LEDs.

# The control box

### MSGEQ7_Transmitter.ino
This code runs on an Arduino UNO that transmits LORA signal to the heli from the ground control box. It is also connected to an MSGEQ7 spectrum analyser board. 

### Music_Buttons_Display.ino
This code runs on a second Arduino UNO that forms part of the ground control box. It is connected to an Adafruit Music Maker, momentary buttons with LEDs, a foot pedal and 16x2 LCD display.

# The MP3 player

### MP3_Player.ino
This code runs on an Arduino UNO with an Adafruit Music Maker board stacked on top of it. It is connected 
by I2C to another Arduino UNO that acts as a radio receiver. 

### I2C_Receiver.ino
This code runs on an Arduino UNO connected to a LORA radio module. It is connected by I2C to another Arduino UNO that plays mp3 files. 

# Excel files 

### leftcanopy_array_maker.xlsx and rightcanopy_array_maker.xlsx
The board needs to have a reference for where all the LEDs are on the canopy so that it can produce co-ordinated displays. I have written these two Excel spreadsheets to automatically write the code that references the pixels.

### sprites.xlsx
This file is for creating 5x5 letters, numbers and shapes that can be used on the canopy, especially for scrolling text