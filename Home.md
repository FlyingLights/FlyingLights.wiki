# Files

## flyinglights_receiver
This is the code on the heli that receives data from the LORA radio and drives the onboard RGB LEDs.

# Electronic Hardware

## On the Heli
After many different experiments, I believe the best board for driving LEDs on a night flying heli is the Feather M0 LORA from Adafruit. Compared to other boards it is fast with a large memory and is very well built. It has an onboard radio which can be used to trigger the lights in synch with music and in my tests it does not interfere with a 2.4GHz VBar Neo. I also use the onboard LORA radio for constantly updating the board with real time from my ground control station so that the LED display can be timed to music. When running RGB LEDs most boards "lose time" and cannot update their onboard clocks properly. This board can also run the FastLED library which is more function-rich than the Neopixel library I used previously. I use the 433Mhz version.

[https://www.adafruit.com/product/3179](https://www.adafruit.com/product/3179)

# The Canopy



## LEDs
I strongly recommend you use WS2813 RGB LEDs to light the canopy. They have a degree of redundancy which means that if one LED dies it does not stop the function of all other LEDs "downstream" from it. WS2812b LEDs work well until they don't!

## Power
The best way to power the LEDs is to run them straight off a 1s Lipo. This can be harvested from a damaged 6s pack. Simply desolder the cells and solder a new connector onto one cell. Make sure you get the polarity right. If you plug it in the wrong way you could destroy all the LEDs on a canopy in an instant. 

## Power Connectors
Any power connectors between the canopy (which vibrates a lot) and the battery (which is probably mounted on the airframe) should have clips on them. Although they are awkward to plug in, my experience is that Tamiya connectors are the most reliable for this job. Deans etc tend to come unplugged in flight and could instantly switch all the LEDs off.

## Other Connectors
For connectors which connect the M0 Feather Board to the canopy and connect the tail and skid lights to the canopy I strongly suggest you use JST SM connectors. They have a clip and never seem to come unplugged. I have used 2,3,4 & 5 pin connectors as necessary. 

[Google Images of JST SM Connectors](https://www.google.com/search?q=jst+sm+connector&source=lnms&tbm=isch&sa=X&ved=0ahUKEwia0KDV7OHcAhWKDcAKHbbxCXsQ_AUICygC&biw=1920&bih=974)

