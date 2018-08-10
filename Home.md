# Files

## flyinglights_receiver

# Hardware
After many different experiments, I believe the best board for driving LEDs on a night flying heli is the Feather M0 LORA from Adafruit. Compared to other boards it is fast with a large memory and is very well built. It has an onboard radio which can be used to trigger the lights in synch with music and in my tests does not interfere with 2.4GHz VBar Neo. I also use the radio for constantly updating it with real time so that a display can be timed to music. When running RGB LEDs most boards "lose time" and cannot update their onboard clocks. This board can also run the FastLED library which is more function-rich than the Neopixel library I used to use. I use the 433Mhz version 

<a href="https://www.adafruit.com/product/3179">https://www.adafruit.com/product/3179</a>

# The Canopy

## LEDs
I strongly recommend you use WS2813 RGB LEDs to light the canopy. They have a degree of redundancy which means that if one LED dies it does not stop the function of all other LEDs "downstream" from it. WS2812b LEDs work well until they don't!

## Power
The best way to power the LEDs is to run them straight off a 1s Lipo. This can be harvested from a damaged 6s pack. Simply desolder the cells and solder a new connector onto one cell. Make sure you get the polarity right. If you plug it in the wrong way you could destroy all the LEDs on a canopy in an instant. 

## Power Connectors
Any power connectors between the canopy (which vibrates a lot) and the battery (which is probably mounted on the airframe) should have clips on them. Although they are awkward to plug in, my experience is that Tamiya connectors are the most reliable for this job. Deans etc tend to come unplugged in flight and could instantly switch all the LEDs off.

## Other Connectors
For connectors which connect the Feather Board

