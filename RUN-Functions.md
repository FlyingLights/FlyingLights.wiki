

**These are the functions that can be used in the RUN section of Flyinglights_Receiver.ino. This is where you put together the light routine and is in the last section of the code.**

The colours that can be used are (all lowercase):

blue, red, green, magenta, cyan, yellow, orange, pink, dullyellow, dullred, dullgreen, dullcyan, dullmagenta, dullblue, dullorange, dullpink, black, white, lightgrey, grey & dullgrey

# Special Functions:

### WaitUntil(TIME_IN_MILLISECONDS);

This function waits until TIME_IN_MILLISECONDS is reached.

### Finish();

This must always placed at the end of the routine. The code waits here until another mode is selected. Without it the run routine will repeat again.

# Static Colours:

### All (COLOUR);
### Canopy (COLOUR);
### Tail (COLOUR);
### Skids (COLOUR);
### TailBoom (COLOUR);
### TailFin (COLOUR);
### SkidsUnder (COLOUR);
### SkidsSide (COLOUR);


# Merging Colours

The following functions will fade one colour into another, finishing at the end time.

### Merge1(TIME_IN_MILLISECONDS, COLOUR_1, COLOUR_2);

This fills the whole heli with COLOUR_1 which merges to COLOUR_2.
Runs until TIME_IN_MILLIDECONDS is reached.

# Sparkling Effects:

### SparkleAllUntil(TIME_IN_MILLISECONDS, PERCENT_OF_PIXELS_ON, COLOUR, FADE_SPEED)

This sparkles the whole heli with one colour (COLOUR).
PERCENT_OF_PIXELS_ON can be from 0.01 to 100
FADE_SPEED determines how fast the pixels fade to black (0= instant, 255= v.slow)
Runs until TIME_IN_MILLISECONDS is reached

### TwoSparkleAllUntil(TIME_IN_MILLISECONDS, PERCENT_OF_PIXELS_ON, COLOUR_1, COLOUR_2, FADE_SPEED)

This sparkles the whole heli with two colours (COLOUR_1 and COLOUR_2).
PERCENT_OF_PIXELS_ON can be from 0.01 to 100
FADE_SPEED determines how fast the pixels fade to black (0= instant, 255= v.slow)
Runs until TIME_IN_MILLISECONDS is reached

### TwoSparkleCanopyUntil(TIME_IN_MILLISECONDS, PERCENT_OF_PIXELS_ON, COLOUR_1, COLOUR_2, FADE_SPEED)

This sparkles the canopy with two colours (COLOUR_1 and COLOUR_2).
PERCENT_OF_PIXELS_ON can be from 0.01 to 100
FADE_SPEED determines how fast the pixels fade to black (0= instant, 255= v.slow)
Runs until TIME_IN_MILLISECONDS is reached
Tail and skids do not change from previously set colours

### SparkleCanopyTailBoomUntil(TIME_IN_MILLISECONDS, PERCENT_OF_PIXELS_ON, COLOUR_1, FADE_SPEED)

This sparkles the canopy and tail boom with one colour (COLOUR_1).
ALSO KEEPS THE TAIL FIN THAT SOLID COLOUR TO STOP IT FADING
PERCENT_OF_PIXELS_ON can be from 0.01 to 100
FADE_SPEED determines how fast the pixels fade to black (0= instant, 255= v.slow)
Runs until TIME_IN_MILLISECONDS is reached

# Merging/Sparkling Effects:

### SparkleMerge1 (TIME_IN_MILLISECONDS, PERCENT_OF_PIXELS_ON, START_COLOUR, END_COLOUR, FADE_SPEED)

This sparkles the canopy and tail boom with the rest of the heli solid colour which also merges.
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