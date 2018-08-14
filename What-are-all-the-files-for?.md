## flyinglights_receiver.ino
This is the code on the heli that receives data from the LORA radio and drives the onboard RGB LEDs.

## MSGEQ7_Transmitter.ino
This code runs on the arduino that transmits LORA signal to the heli. It is also connected to an MSGEQ7 spectrum analyser board. 

## leftcanopy_array_maker.xlsx and rightcanopy_array_maker.xlsx
The board needs to have a reference for where all the LEDs are on the canopy so that it can produce co-ordinated displays. I have written these two Excel spreadsheets to automatically write the code that references the pixels.