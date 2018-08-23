

**These are the functions that can be used in the RUN section of Flyinglights_Receiver.ino. This is where you put together the light routine and is in the last section of the code.**

# Using Hue and Colour

Some functions use Hue and others use Colour.

## Hue

Hue is a number from 0-255 which represents the full colours of the rainbow. 

0=red, 32=orange, 64=yellow, 96=green, 128=aqua, 160=blue, 192=purple, 224=pink

It is quick and easy but doesn't include white, black or any darker shades. You can also use predefined hues such as HUE_RED, HUE_ORANGE, HUE_YELLOW, HUE_GREEN, HUE_AQUA, HUE_BLUE, HUE_PURPLE & HUE_PINK.

![FastLED rainbow](https://raw.githubusercontent.com/FastLED/FastLED/gh-pages/images/HSV-rainbow-with-desc.jpg)

## Colour

Colour is a 24-bit number that can represent any mixture of red, green and blue. It can be represented by hexadecimal numbers such as 0xFF0000 (red) but it is usually better to use the following colours which are referenced in the Flyinglights_Receiver code§:

BLUE, RED, GREEN, MAGENTA, CYAN, YELLOW, ORANGE, PINK, DULLYELLOW, DULLRED, DULLGREEN, DULLCYAN, DULLMAGENTA,DULLBLUE, DULLORANGE, DULLPINK, BLACK, WHITE, LIGHTGREY, GREY & DULLGREY.

# Special Functions:

### WaitUntil(TIME_IN_MILLISECONDS);

This function waits until TIME_IN_MILLISECONDS is reached.

### Finish();

This must always placed at the end of the routine. The code waits here until another mode is selected. Without it the run routine will repeat again.

# Static Colours & Hues:

### ColourAll (COLOUR);
### ColourCanopy (COLOUR);
### ColourTail (COLOUR);
### ColourSkids (COLOUR);
### ColourTailBoom (COLOUR);
### ColourTailFin (COLOUR);
### ColourSkidsUnder (COLOUR);
### ColourSkidsSide (COLOUR);

### HueAll (COLOUR);
### HueCanopy (COLOUR);
### HueTail (COLOUR);
### HueSkids (COLOUR);
### HueTailBoom (COLOUR);
### HueTailFin (COLOUR);
### HueSkidsUnder (COLOUR);
### HueSkidsSide (COLOUR);

# Merging Colours and Hues:

The following functions will fade one colour or hue into another, finishing at the end time.

### ColourMergeAllUntil(TIME_IN_MILLISECONDS, COLOUR_1, COLOUR_2);

This fills the heli with COLOUR_1 which merges to COLOUR_2.
Runs until TIME_IN_MILLIDECONDS is reached.

### HueMergeAllUntil(TIME_IN_MILLISECONDS, HUE_1, HUE_2);

This fills the heli with HUE_1 which merges to HUE_2.
Runs until TIME_IN_MILLISECONDS is reached.

# Sparkling Effects:

### ColourSparkleAllUntil(TIME_IN_MILLISECONDS, PERCENT_OF_PIXELS_ON, COLOUR, FADE_SPEED)

This sparkles the whole heli with one colour (COLOUR).
PERCENT_OF_PIXELS_ON can be from 0.01 to 100
FADE_SPEED determines how fast the pixels fade to black (0= instant, 255= v.slow)
Runs until TIME_IN_MILLISECONDS is reached

### HueSparkleAllUntil(TIME_IN_MILLISECONDS, PERCENT_OF_PIXELS_ON, HUE, FADE_SPEED)

This sparkles the whole heli with one hue (HUE).
PERCENT_OF_PIXELS_ON can be from 0.01 to 100
FADE_SPEED determines how fast the pixels fade to black (0= instant, 255= v.slow)
Runs until TIME_IN_MILLISECONDS is reached

### HueTwoSparkleAllUntil(TIME_IN_MILLISECONDS, PERCENT_OF_PIXELS_ON, HUE_1, HUE_2, FADE_SPEED)

This sparkles the whole heli with two hues (HUE_1 and HUE_2).
PERCENT_OF_PIXELS_ON can be from 0.01 to 100
FADE_SPEED determines how fast the pixels fade to black (0= instant, 255= v.slow)
Runs until TIME_IN_MILLISECONDS is reached

### HueTwoSparkleCanopyUntil(TIME_IN_MILLISECONDS, PERCENT_OF_PIXELS_ON, HUE_1, HUE_2, FADE_SPEED)

This sparkles the canopy with two hues (HUE_1 and HUE_2).
PERCENT_OF_PIXELS_ON can be from 0.01 to 100
FADE_SPEED determines how fast the pixels fade to black (0= instant, 255= v.slow)
Runs until TIME_IN_MILLISECONDS is reached
Tail and skids do not change from previously set colours

### ColourSparkleCanopyTailBoomUntil(TIME_IN_MILLISECONDS, PERCENT_OF_PIXELS_ON, COLOUR_1, FADE_SPEED)

This sparkles the canopy and tail boom with one colour (COLOUR_1).
ALSO KEEPS THE TAIL FIN THAT SOLID COLOUR TO STOP IT FADING
PERCENT_OF_PIXELS_ON can be from 0.01 to 100
FADE_SPEED determines how fast the pixels fade to black (0= instant, 255= v.slow)
Runs until TIME_IN_MILLISECONDS is reached

# Merging/Sparkling Effects:

### ColourMergeAllSparklingCanopyTailBoomUntil (TIME_IN_MILLISECONDS, PERCENT_OF_PIXELS_ON, START_COLOUR, END_COLOUR, FADE_SPEED)

This sparkles the canopy and tail boom with the rest of the heli solid colour.
The colour merges from COLOUR_1 to COLOUR_2 until TIME_IN_MILLISECONDS is reached.
PERCENT_OF_PIXELS_ON can be from 0.01 to 100 and is just for canopy and tail boom.
FADE_SPEED determines how fast the pixels fade to black (0= instant, 255= v.slow)

# Spectrum Analyser Effects:

These effects produce a horizontal spectrum analyser function to match music. 7 horizontal bars with bass at the top and treble at the bottom. They require the Ultimate ground control system to work. 

### Spectrum(TIME_IN_MILLISECONDS, COLOUR, FADE_SPEED)

COLOUR is the 24-bit colour of the bars with black background and it runs until TIME_IN_MILLISECONDS.
FADE_SPEED determines how fast the pixels fade to black (0= instant, 255= v.slow).

### SpectrumTop(TIME_IN_MILLISECONDS, COLOUR_BARS, COLOUR_TOPS, FADE_SPEED)

COLOUR_BARS is the 24-bit colour of the bars with black background and it runs until TIME_IN_MILLISECONDS.
COLOUR_TOPS is a one pixel top on the bars which drops more slowly. 
FADE_SPEED determines how fast the pixels fade to black (0= instant, 255= v.slow).

# "Starlights" Effects:

These effects produce horizontal "shooting stars" that travel along the canopy and are randomly triggered. 

### Starlights(TIME_IN_MILLISECONDS, COLOUR, FADE_SPEED, WAIT)

Stars travel from front to back.
COLOUR is the 24-bit colour of the stars and it runs until TIME_IN_MILLISECONDS.
FADE_SPEED determines how fast the pixels fade to black (0= instant, 255= v.slow).
WAIT slows the function down by that number of milliseconds on each cycle. 

### ReverseStarlights(TIME_IN_MILLISECONDS, COLOUR, FADE_SPEED, WAIT)

Stars travel from back to front.
COLOUR is the 24-bit colour of the stars and it runs until TIME_IN_MILLISECONDS.
FADE_SPEED determines how fast the pixels fade to black (0= instant, 255= v.slow).
WAIT slows the function down by that number of milliseconds on each cycle. 
