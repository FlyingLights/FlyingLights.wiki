## These are the functions that can be used in the RUN section of Flyinglights_Receiver.ino. It is the very last section of the code and where you put together the light routine.

# Using Hue and Colour

Some functions use Hue and others use Colour.

## Hue

Hue is a number from 0-255 which represents the full colours of the rainbow. It is quick and easy but doesn't include white, black or any darker shades. You can also use predefined hues such as HUE_RED, HUE_ORANGE, HUE_YELLOW, HUE_GREEN, HUE_AQUA, HUE_BLUE, HUE_PURPLE & HUE_PINK.

0=red, 32=orange, 64=yellow, 96=green, 128=aqua, 160=blue, 192=purple, 224=pink

![FastLED rainbow](https://raw.githubusercontent.com/FastLED/FastLED/gh-pages/images/HSV-rainbow-with-desc.jpg)

## Colour

Colour is a 24-bit number that can represent any mixture of red, green and blue. It can be represented by hexadecimal numbers such as 0xFF0000 (red) but mostly it is better just to use the following colours which are referenced in Flyinglights_Receiver:

BLUE, RED, GREEN, MAGENTA, CYAN, YELLOW, ORANGE, PINK, DULLYELLOW, DULLRED, DULLGREEN, DULLCYAN, DULLMAGENTA,DULLBLUE, DULLORANGE, DULLPINK, BLACK, WHITE, LIGHTGREY, GREY & DULLGREY.

# SPECIAL FUNCTIONS:

### WaitUntil(TIME_IN_MILLISECONDS);

This function waits until TIME_IN_MILLISECONDS is reached.

### Finish();

This must always placed at the end of the routine. The code waits here until another mode is selected. Without it the run routine will repeat again.

# STATIC COLOURS AND HUES

### ColourAll (COLOUR);
### ColourCanopy (COLOUR);
### ColourTail (COLOUR);
### ColourSkids (COLOUR);
### ColourTailBoom (COLOUR);
### ColourTailFin (COLOUR);
### ColourSkidsUnder (COLOUR);
### ColourSkidsSide (COLOUR);

COLOUR is a 24-bit colour and can be one of the pre-defined colours such as RED.

### HueAll (COLOUR);
### HueCanopy (COLOUR);
### HueTail (COLOUR);
### HueSkids (COLOUR);
### HueTailBoom (COLOUR);
### HueTailFin (COLOUR);
### HueSkidsUnder (COLOUR);
### HueSkidsSide (COLOUR);

HUE is an 8-bit (0-255) number that represents the colours of the rainbow. You can also use predefined hues such as HUE_AQUA.

# MERGING COLOURS AND HUES

The following functions will fade one colour or hue into another, finishing at the end time.

### ColourMergeAllUntil(TIME_IN_MILLISECONDS, COLOUR_1, COLOUR_2);

This fills the heli with COLOUR_1 which merges to COLOUR_2.
Runs until TIME_IN_MILLIDECONDS is reached.

### HueMergeAllUntil(TIME_IN_MILLISECONDS, HUE_1, HUE_2);

This fills the heli with HUE_1 which merges to HUE_2.
Runs until TIME_IN_MILLISECONDS is reached.

# SPARKLING EFFECTS

### ColourOneSparkleAllUntil(TIME_IN_MILLISECONDS, PERCENT_OF_PIXELS_ON, COLOUR_1, FADE_SPEED)

This sparkles the whole heli with one colour (COLOUR_1).
PERCENT_OF_PIXELS_ON can be from 0.01 to 100
FADE_SPEED determines how fast the pixels fade to black (0= instant, 255= v.slow)
Runs until TIME_IN_MILLISECONDS is reached

      // 3. ColourSparkleCanopyTailBoomUntil(TIME_IN_MILLISECONDS, PERCENT_OF_PIXELS_ON, COLOUR_1, FADE_SPEED)

      // This sparkles the canopy and tail boom with one colour (COLOUR_1).
      // ALSO KEEPS THE TAIL FIN THAT SOLID COLOUR TO STOP IT FADING
      // PERCENT_OF_PIXELS_ON can be from 0.01 to 100
      // FADE_SPEED determines how fast the pixels fade to black (0= instant, 255= v.slow)
      // Runs until TIME_IN_MILLISECONDS is reached

      // 4. ColourMergeAllSparklingCanopyTailBoomUntil (TIME_IN_MILLISECONDS, PERCENT_OF_PIXELS_ON, START_COLOUR, END_COLOUR, FADE_SPEED)
      // This sparkles the canopy and tail boom with the rest of the heli solid colour.
      // The colour merges from COLOUR_1 to COLOUR_2.
      // PERCENT_OF_PIXELS_ON can be from 0.01 to 100 and is just for canopy and tail boom.
      // FADE_SPEED determines how fast the pixels fade to black (0= instant, 255= v.slow)
      // Runs until TIME_IN_MILLISECONDS is reached


      // * HUE "UNTIL" FUNCTIONS

      // 1. HueTwoSparkleCanopyUntil(TIME_IN_MILLISECONDS, PERCENT_OF_PIXELS_ON, HUE_1, HUE_2, FADE_SPEED)

      // This sparkles the canopy with two hues (HUE_1 and HUE_2).
      // PERCENT_OF_PIXELS_ON can be from 0.01 to 100
      // FADE_SPEED determines how fast the pixels fade to black (0= instant, 255= v.slow)
      // Runs until TIME_IN_MILLISECONDS is reached
      // tail and skids do not change from previously set colours

      // 2. HueTwoSparkleAllUntil(TIME_IN_MILLISECONDS, PERCENT_OF_PIXELS_ON, HUE_1, HUE_2, FADE_SPEED)

      // This sparkles the whole heli with two hues (HUE_1 and HUE_2).
      // PERCENT_OF_PIXELS_ON can be from 0.01 to 100
      // FADE_SPEED determines how fast the pixels fade to black (0= instant, 255= v.slow)
      // Runs until TIME_IN_MILLISECONDS is reached

      // 3. HueOneSparkleAllUntil(TIME_IN_MILLISECONDS, PERCENT_OF_PIXELS_ON, HUE_1, FADE_SPEED)

      // This sparkles the whole heli with one hue (HUE_1).
      // PERCENT_OF_PIXELS_ON can be from 0.01 to 100
      // FADE_SPEED determines how fast the pixels fade to black (0= instant, 255= v.slow)
      // Runs until TIME_IN_MILLISECONDS is reached
