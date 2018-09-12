**Flyinglights_Receiver.ino** is the code that should be uploaded onto the helicopter control board. 

You don't need to understand how it all works to make use of it. There are limited parts of the code that need to be changed although if you are a capable programmer you could do more.

## Custom Setup

At the beginning of the code is a section which sets out the arrangement of LEDs on your helicopter and the unique identifier and frequency used by the radio signal.


    ////////////////////////////////////////////////////////////////////////////
    ////////////////////////////////////////////////////////////////////////////
    // CUSTOMISE THE LINES BELOW TO MATCH YOUR SETUP ///////////////////////////
    ////////////////////////////////////////////////////////////////////////////
    ////////////////////////////////////////////////////////////////////////////


## Building the Light Show

At the end of the code is where you build the timed light show using preset [Run Functions](https://github.com/FlyingLights/FlyingLights/wiki/Run-Functions).
 

      ////////////////////////////////////////////////////////////////////////////
      ////////////////////////////////////////////////////////////////////////////
      // THIS IS WHERE THE CODE GOES THAT RUNS THE NIGHT FLYING ROUTINE //////////
      ////////////////////////////////////////////////////////////////////////////
      ////////////////////////////////////////////////////////////////////////////

      // Help on using this section is at https://github.com/FlyingLights/FlyingLights/wiki/Run-Functions

      All(black);
      WaitUntil(15279); // wait for "staring upwards at the gleaming stars in the obsidian sky"
      SparkleMerge1 (19279, 0.3, black, white, 200);
      Skids(white);
      TailFin(white);

## Demo and Ready Modes

It is also possible to customise the Demo and Ready modes in a section of code just before the night flying routine.

      ////////////////////////////////////////////////////////////////////////////
      // DEMO MODE IS USED TO MAKE SURE EVERYTHING IS WORKING WHEN SETTING UP ////
      // THE LIGHTING FUNCTIONS SHOULD TEST EVERY LED ////////////////////////////
      // IT WILL PLAY demo.mp3 ON THE MP3 PLAYER TO TEST THE MUSIC IS WORKING ////
      ////////////////////////////////////////////////////////////////////////////
      ScrollText("bOPTIPOWERED", 1);

      Show();

