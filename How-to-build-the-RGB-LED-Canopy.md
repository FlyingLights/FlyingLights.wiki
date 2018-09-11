## Good News!
Here's a use for that really beaten up canopy - we've even made night flyer canopies out of things that have been in a big crash. Fix it up  and spray with it matt black aerosol paint. You're going to stick stuff all over it so it doesn't have to be perfect!

## WS2813 LEDs
We strongly recommend you use WS2813 RGB LEDs to light the canopy. They have an extra signal wire for redundancy so that if one LED dies it does not stop the function of all other LEDs "downstream". WS2812b LEDs only have one data wire and although they work well most of the time, if one fails they can stop much of the canopy working.
It is not necessary to use any form of waterproof LEDs - the lighter the better. The strips with 60LEDs/m work very well. 144LEDs/m are more difficult to work with and if one stops working it is much more difficult to replace just that one rather than the whole strip.

They should be arranged in horizontal rows on the canopy. There are direction arrows on the strip to show which way the signal travels. It is easiest to wire them up if alternate rows run in different directions (see pic below). The strips have double sided tape on the back which works well in flat areas although you will also have to use some CA glue in areas where the canopy is curved... otherwise they tend to lift off. Try to keep the LEDs vertically above each other in columns - it will make it much easier to create good effects later.


![Alternate rows running different ways with LEDs lined up in columns](https://raw.githubusercontent.com/FlyingLights/FlyingLights/master/images/IMG_2690.JPG)

## Signal wires
It is best to use very thin (35swg) enamelled copper wire to connect the strips up with signal wires. Connect DO to DI and BO to BI without letting the wires touch. Little blobs of CA are perfect for holding them down. If they need to cross then just put some thin heat shrink over them. The whole canopy should be connected up so that there is one chain of LEDs in series.

![signal wires](https://raw.githubusercontent.com/FlyingLights/FlyingLights/master/images/IMG_2688.JPG)


## Power
The best way to power the LEDs is to run them straight off a 1s Lipo. This can be harvested from a damaged 6s pack. Simply desolder the cells and solder a new connector onto one cell. Make sure you get the polarity right. If you plug it in the wrong way you could destroy all the LEDs on a canopy in an instant. 

## Power Connectors
The power connectors between the canopy (which vibrates a lot) and the battery (which is probably mounted on the airframe) should have clips on them. Although they are awkward to plug in, our experience is that Tamiya connectors are the most reliable for this job. Deans etc tend to come unplugged in flight and could instantly switch all the LEDs off!

![Tamiya Connectors](https://raw.githubusercontent.com/FlyingLights/FlyingLights/master/images/tamiya.jpg)

## Other Connectors
For connectors which connect the M0 Feather Board to the canopy and connect the tail and skid lights to the canopy we strongly suggest you use JST SM connectors. They have a clip and never seem to come unplugged. We have used 2,3,4 & 5 pin connectors as necessary. 

![JST SM connectors](https://raw.githubusercontent.com/FlyingLights/FlyingLights/master/images/jst_sm.jpg)

# Apply LED strips and stick them down
# Wire up power
# Wire up data