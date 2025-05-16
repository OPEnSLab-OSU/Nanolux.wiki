# AudioLux Patterns
***

## Pattern Explanations
***

Patterns in AudioLux display different values to LED based on the buf->leds structure. The main goal of a pattern is to update the values to buf->leds based on the goal of that pattern, which usually amounts to transforming a variable read in from our audio analysis programs, and using that information to assign an HSV value to an index in the buf->leds array. Each index corresponds to an LED along the light strip that will be connected to the device. When the AudioLux device goes through its main routine, it will utilize the buf->leds structure in order to tell the LED strip how to utilize its lights.

Each pattern has its own index value, that can be found in the mainPatterns structure in the globals.h file. This value is used to determine which patterns are available to the user, and in what order they will go through for the external Rotary Encoder. 

## Pattern Library
***
The patterns that currently exist are as follows:
* Pixel Frequency
* Confetti
* Hue Trail
* Saturated
* Groovy
* Talking
* Glitch
* Bands
* Equalizer
* Tug of War
* Rain Drop
* Fire 2012
* Bar Fill
* Vowel Rain Drop
***
> For the purposes of the Landing Page Assignment, it's important to note that the following patterns are the work of the 2024-2025 team.
* Blend In
* Bleed Through
* Case Studies
    * Percussion Case
    * Centroid Case
    * Salient Frequencies Case
* Synesthesia Rolling
* Note EQ
* String Theory
* Splash Theory
* Delta Heat
* Gradient