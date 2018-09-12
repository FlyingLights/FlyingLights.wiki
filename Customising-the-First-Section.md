Flyinglights_Receiver.ino is the code that runs on the helicopter. The beginning of the code needs to be customised to match the arrangement of LEDs on the helicopter.

## Total Number of LEDs

    #define CTOTALPIXELS 342 //Number of LEDs on the canopy
    #define STOTALPIXELS 23 //Number of (individually referenced) LEDs on the skids
    #define TTOTALPIXELS 47 //Number of (individually referenced) LEDs on the tail boom and fin

We suggest you add one to the total number of pixels as it seems to make the last pixel more reliable. Note that on the skids or tail if you have some LEDs in parallel will each other you only need to count the number of skids that are individually referenced. If the data wire splits before the first LED (like on the skids) you can half the total number of LEDs.

## Referencing the Canopy LEDs

    uint16_t leftcanopy [][37] = {
    {999, 999, 999, 999, 999, 999, 999, 999, 999, 999, 999, 999, 999, 999, 336, 337, 338, 339, 340, 341, 999, 999, 999, 999, 999, 999, 999, 999, 999, 999, 999, 999, 999, 999, 999, 999, 999},
    {999, 999, 999, 999, 999, 999, 999, 999, 308, 307, 306, 305, 304, 303, 302, 301, 300, 299, 298, 297, 296, 295, 294, 293, 292, 291, 290, 289, 288, 999, 999, 999, 999, 999, 999, 999, 999},
    {999, 999, 999, 999, 260, 261, 262, 263, 264, 265, 266, 267, 268, 269, 270, 271, 272, 273, 274, 275, 276, 277, 278, 279, 280, 281, 282, 283, 284, 285, 286, 287, 999, 999, 999, 999, 999},
    {999, 199, 198, 197, 196, 195, 194, 193, 192, 191, 190, 189, 188, 187, 186, 185, 184, 183, 182, 181, 180, 179, 178, 177, 176, 175, 174, 173, 172, 171, 170, 169, 168, 167, 166, 999, 999},
    {129, 130, 131, 132, 133, 134, 135, 136, 137, 138, 139, 140, 141, 142, 143, 144, 145, 146, 147, 148, 149, 150, 151, 152, 153, 154, 155, 156, 157, 158, 159, 160, 161, 162, 163, 164, 165},
    {999, 70, 69, 68, 67, 66, 65, 64, 63, 62, 61, 60, 59, 58, 57, 56, 55, 54, 53, 52, 51, 50, 999, 999, 999, 999, 999, 999, 999, 999, 999, 999, 999, 999, 999, 999, 999},
    {999, 999, 999, 35, 36, 37, 38, 39, 40, 41, 42, 43, 44, 45, 46, 47, 48, 49, 999, 999, 999, 999, 999, 999, 999, 999, 999, 999, 999, 999, 999, 999, 999, 999, 999, 999, 999},
    {999, 999, 999, 999, 34, 33, 32, 999, 6, 5, 4, 3, 2, 1, 0, 999, 999, 999, 999, 999, 999, 999, 999, 999, 999, 999, 999, 999, 999, 999, 999, 999, 999, 999, 999, 999, 999},
    };

There is a section for referencing the location of all the LEDs on the canopy. Some of the basic functions in the code don't need this but the best effects rely on it. It takes a bit of effort to count the LEDs but we have made it much easier to write this section with two excel spreadsheets called [leftcanopy_array_maker.xlsx](https://github.com/FlyingLights/FlyingLights/blob/master/leftcanopy_array_maker.xlsx) and [rightcanopy_array_maker.xlsx](https://github.com/FlyingLights/FlyingLights/blob/master/rightcanopy_array_maker.xlsx). Follow the instructions in those spreadsheets and you should be able to paste the code in to match your canopy. The first LED is referenced as 0 then 1, 2, 3 etc.

## Unique Address

    #define UNIQUE_ADDRESS 43

You should select a unique address from 0-254 and use the same number in the transmitter and receiver code in your system. 

## Frequency Band

    #define FREQUENCY_BAND 7

We have defined nine widely-separated frequency bands. Pick one but if you might fly with someone else then use a different band from their system to avoid interference. 