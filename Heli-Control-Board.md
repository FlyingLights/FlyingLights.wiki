After many different experiments, we believe the best board for driving LEDs on a night-flying heli is the Feather M0 LORA from Adafruit. Compared to other boards it is fast, with a large memory and is very well built. It has an onboard radio which can be used to trigger the lights in synch with music and in my tests it does not interfere with a 2.4GHz VBar Neo. We also use the onboard LORA radio for constantly updating the board with real time from the ground control station so that the LED display can be timed to music. This board can also run the FastLED library which is more function-rich than the Neopixel library we used previously. You could use the 433Mhz or 900MHz version.

All the information you need about using the Feather board can be found on [this page.](https://learn.adafruit.com/adafruit-feather-m0-radio-with-lora-radio-module?view=all)

It is particularly worth reading the section on [Arduino IDE Setup](https://learn.adafruit.com/adafruit-feather-m0-radio-with-lora-radio-module?view=all#setup) (which tells you how to upload code to this board) and the section on [Antenna Options.](https://learn.adafruit.com/adafruit-feather-m0-radio-with-lora-radio-module?view=all#antenna-options)

![Picture of board](https://cdn-learn.adafruit.com/assets/assets/000/032/894/large1024/feather_3178_top_ORIG.jpg?1465414028)

The Feather M0 LORA board is probably best mounted on the side of the airframe with thick 3M VHB double-sided tape.
Ensure that the board does not have direct contact with the carbon frame.

The canopy will be powered directly from a 1s lipo and this can also be used to power the Feather board
through a 2-pin JST PH connector that plugs straight into the Feather board (see diagram below).

Data cables to the skids and tail could run via the airframe but we prefer to have them go via the canopy. It allows the airframe to remain relatively free of electronics if you also want to use it as a day flyer. The best connector for connecting the data lines, GND and +ve is a JST SM connector which has a clip and never seems to come undone in flight (see diagram below).


![Feather M0 LORA connections](https://raw.githubusercontent.com/FlyingLights/FlyingLights/master/images/Heli%20Control%20Board.png)