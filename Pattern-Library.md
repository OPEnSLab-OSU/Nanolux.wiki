# AudioLux Patterns
***

## Pattern Explanations
***

Patterns in AudioLux display different values to LED based on the buf->leds structure. The main goal of a pattern is to update the values to buf->leds based on the goal of that pattern, which usually amounts to transforming a variable read in from our audio analysis programs, and using that information to assign an HSV value to an index in the buf->leds array. Each index corresponds to an LED along the light strip that will be connected to the device. When the AudioLux device goes through its main routine, it will utilize the buf->leds structure in order to tell the LED strip how to utilize its lights.

Each pattern has its own index value, that can be found in the mainPatterns structure in the globals.h file. This value is used to determine which patterns are available to the user, and in what order they will go through for the external Rotary Encoder. Furthermore, patterns have the option of putting in configurations, options to the pattern that the user can change through the Web App.

## Pattern Library
***
The patterns that currently exist are as follows:
* Pixel Frequency - Based on a sufficient volume, a pixel will float to some position on the light strip and fall down

* Confetti - Creates confetti effects using frequency and brightness. Colored speckles that blink and fade smoothly are scattered across the strip

* Hue Trail - Outputs a steady moving stream of lights where each pixel correlates to a previous fHue volume. Visually tracks pitch over time, with brightness determined by volume

* Saturated - Fills the light strip with a nice ambient mess of colors that shift slowly over time

* Groovy - A cool fluctuating pattern that changes color in waves of greens, yellows, purples, and blue

* Talking - Generates three clusters of lights, one in the middle, and two symmetric ones that travel out from the center and return. The distance the two outer LEDS from the center is determined by the detected volume

* Glitch - Creates two light clusters that move according to sine wave motion, but their speed is affected by the volume. One pulls its color from fHue, and the other pulls its color from the formant values.

* Bands - Uses a helper function to generate a five band split, and maps that split to the light strip. The strip is broken into five chunks of different colors, where the volume of each band determines how much of each section of the LED strip is lit. 

* Equalizer - Short and sweet function. Each pixel corresponds to a value from the audio frequencies, where the volume at each pitch determines the brightness of each pixel. Hue is locked into a rainbow.

* Tug of War - Strip is split into two sides, red and blue showing push and pull motion based on either frequency or volume

* Rain Drop - A random spot is chosen along the length and does a ripple based on frequency

* Fire 2012 - A pattern that utilizes heating and cooling

* Bar Fill - Displays a pattern that occupies "lower" pixels at lower values, and "higher" pixels at higher values

* Vowel Rain Drop - 

***
> For the purposes of the Landing Page Assignment, it's important to note that the following patterns are the work of the 2024-2025 team.

* Blend In - Maps the LED strip to the different frequencies, and each LED blends between two different colors based on that frequency's amplitude

* Bleed Through - A color blended between a base and transitioning color is sent down the LED strip. The blending is based off of the cumulative volume of the audio. When the color is fully blended into the transitioning color, that color becomes the new base color and a new transitioning color is selected

> Case Studies are a set of patterns that are made for the benefit of future developers rather than users. They are configured to be simple showcases of how the different modules imported from the AudioPrism library work. 

* Case Studies
    * Percussion Case - Uses the "Detect Percussion" module. When the module detects percussion when it previously hadn't been, it will send a color down the LED strip

    * Centroid Case - Uses the "Centroid" module, which determines the average of all frequencies. Maps the LED strip to the different frequencies, and showcases a left and right from where the centroid frequency is located

    * Salient Frequencies Case - Uses the "Salient Frequencies" module, which determines the frequencies with the most change in amplitude from the last sampled audio. Maps the LED strip to frequencies, and wherever the salient frequencies are, it will create a splashing effect

* Synesthesia Rolling - Maps the current note to a color

* Note EQ - Maps the current note to a section on the led strip

* String Theory - Maps the LED strip to a string on a violin. The color changes based on which string of the violin is detected, and position is based on where on the string is pressed to create the detected frequency.

* Splash Theory - Maps the LED strip to volume. The starting position is based on the volume of the sampled audio. It then creates a random variance from that starting point, and creates a splashing effect at that final point. The hue is determined by the frequency of the audio. If two splashing effects overlap, the one with a higher brightness value (aka newer/closer splash) will proliferate as normal.

* Delta Heat - Maps the LED strip to frequencies. Creates a heatmap, where frequencies that have had drastic/continued changes to their amplitude are reflected as "hot" in the heatmap, while areas with lower activity are "cooler" or "cooling down"

* Gradient - A function similar to Equalizer except instead of brightness, uses hue value based on amplitude.