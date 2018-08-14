## flyinglights_receiver.ino
This is the code on the Feather board on the heli that receives data from the LORA radio and drives the onboard RGB LEDs.

## MSGEQ7_Transmitter.ino
This code runs on an Arduino UNO that transmits LORA signal to the heli from the ground control box. It is also connected to an MSGEQ7 spectrum analyser board. 

## Music_Buttons_Display.ino
This code runs on a second Arduino UNO that forms part of the ground control box. It is connected to an Adafruit Music Maker, momentary buttons with LEDs, a foot pedal and 16x2 LCD display.

## leftcanopy_array_maker.xlsx and rightcanopy_array_maker.xlsx
The board needs to have a reference for where all the LEDs are on the canopy so that it can produce co-ordinated displays. I have written these two Excel spreadsheets to automatically write the code that references the pixels.