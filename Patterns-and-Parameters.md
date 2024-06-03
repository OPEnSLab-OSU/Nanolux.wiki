## File Structure
Functions related to patterns in Nanolux is located in several files
- Patterns.cpp, patterns.h
- Globals.h
- Storage.h

Patterns.cpp, patterns.h hold each individual patterns and how they create patterns using different variables, also within this file are getFhue and getVbrightness which are variables used within those individual pattern functions.
Globals.h holds the global variables which are related to audio analysis and also patterns. Inside Globals.h is the struct Pattern for each pattern and where you are able to modify the pattern array.

Functions within these files are called in main.ino.  

## Loading Patterns

First it checks which mode is active in Pattern_Data (loaded_pattern.mode), there are two different modes to run patterns 
- Strip Splitting Mode : Mode to run up to 4 different patterns on the same strip, each pattern will get an equal size depending on the length of strip. By default, if there is only one pattern loaded, it will call run_strip_splitting(), and run strip splitting mode with 1 pattern, using the whole length of the strip.
- Z-layering : Mode to run up to two patterns on top of each other utilizing a variable (Alpha) to alter the transparency of between the pattern on top and bottom. Within run_pattern_layering(), there is a check if there is only 1 pattern loaded it will use run_strip_splitting with 1 pattern.

Both modes call process_patterns which then loads the patterns index in MainPattern Array.

Finally, post processing effects such as direction and smoothing are applied.

## Structures

### Pattern Struct
Describes a pattern by name, whether it will be presented to the user in the
web application and the function that implements the pattern.

`typedef struct Pattern{`
  `int index;`
  `const char *pattern_name;`
  `bool enabled;`
  `void (*pattern_handler)(Pattern_History *, int, Subpattern_Data *);`
`};`

Int index is the pattern index to be referenced
Boolean sets if its visible to the user to the WebApp
Pattern handler accesses the Pattern function, along with its Pattern_History and Subpattern_Data struct for that specific pattern

The array mainPattern holds the array of all Pattern structs of all available patterns.
`Pattern mainPatterns[]{`
    `{ 0, "None", true, blank},`
    `{ 1, "Pixel Frequency", true, pix_freq},`
    `{ 2, "Confetti", true, confetti},`
    `{ 3, "Hue Trail", true, hue_trail},`
    `….`
    `{ 11, "Rain Drop", true, random_raindrop}`
`}`

### Strip Data, Pattern Data and Pattern Histories
Strip_Data struct contains the Pattern_Data structs (up to 4, as 4 different patterns can be displayed on a single strip at one time). Holds variable strip configuration data..

typedef struct Strip_Data{

  uint8_t alpha = 0;
  uint8_t noise_thresh = 0;
  uint8_t mode = 0;
  uint8_t subpattern_count = 1;
  Subpattern_Data subpattern[PATTERN_LIMIT];

};

alpha = Transparency (for Z layering), how transparent the top pattern is in Z layering.
noise_thresh, minimum noise floor to consider as audio.          
mode determines between Z layering and strip splitting
subpattern_count  is the count of loaded patterns


typedef struct Pattern_Data{

  uint8_t idx = 0;
  uint8_t brightness = 255;
  uint8_t smoothing = 0;
  uint8_t minhue =0;
  uint8_t maxhue =255;
  uint8_t config = 0; // different configs
  bool reversed = false;
  bool mirrored = false;
};

Pattern_Data holds which mode between strip splitting and Z layering is active, and Subpattern_Data of each individual loaded pattern to be processed.

Within pattern_Data is where the different parameters values for individual patterns are set.  

Inside process_pattern(), reverse and mirrored flags are checked, fHue is mapped within the range of minHue-maxHue.

Brightness and smoothing are processed in post after process_pattern.

Pattern Histories struct
Holds the history of variables specific to patterns used in pattern processing and unprocessed LED buffer. 



## Globally Defined Variables

**`NUM_LEDS`** - Defines the number of LEDs on the light strip being used.

**`LED_TYPE`** -  A designation for the type of LED chipset (SK9822 in this case) been used. This parameter needs to be passed in addLeds () in FastLED library.

**`COLOR_ORDER`** - This parameter specifies the order in which the color components are sent to each LED. This parameter needs to be passed in addLeds () in FastLED library.

**`MAX_BRIGHTNESS`** - An integer (int) which defines the maximum brightness value that map your volume level to. 0 is minimum brightness value for the brightness level.

**`FRAMES_PER_SECOND`** - An integer (int) that represents the desired frame rate for the LED animation. Used in delay() in FastLED library.

**`COOLING`** - Defines the cooling factor of the fire pattern.

**`SPARKING`** - Defines how stochastic the fire pattern will be on a range from 0-255.


# Global Variables

**`leds[NUM_LEDS]`** - Defines the light strip as an array of CRGB or CHSV values where each element in the array is some color.

**`hist[NUM_LEDS]`** - Defines the light strip buffer for parsing.

**`NUM_PATTERNS`** - Defines the number of patterns in the pattern list (make sure to update this manually)

**`gPatterns`** - A list defines as SimplePatternList containing the names of every pattern currently loaded. Update this list and boot onto the hardware to update what patterns are on the Nanolux.

**`vbrightness`** - An integer(`uint8_t`) that exists on a scale of 0-255 representing the volume rescaled to be used as a default brightness value based on volume.

# Helper Functions

**`void uint16_t beatsin16(accum88 beats_per_minute, uint16_t lowest=0, uint16_t highest=65535, uint32_t timebase=0, uint16_t phase_offset=0)`** - beatsin16 generates a 16-bit sine wave at a given BPM, that oscillates within a given range. The first parameter is pretty self explanatory, it is the bpm of the sin wave moving back and forth on the strip. The higher the number means a faster sin wave. A glitch effect can be achieved by changing the bpm parameter based on some mapped value like Volume. The next two parameters control the bounds of the sin wave. The third parameter is set to 65535 because beatsin16 returns a 16 bit integer which has a max value of 65535. The last parameter changes where the sin beat starts. Can also have a glitch effect if it is set to change based on some mapped value like Volume.

**`void fill_noise16 (CRGB *leds, int num_leds, uint8_t octaves, uint16_t x, int scale, uint8_t hue_octaves, uint16_t hue_x, int hue_scale, uint16_t time, uint8_t hue_shift=0)`** Fills the light strip with colorful noise.

**`void blur1d (CRGB *leds, uint16_t numLeds, fract8 blur_amount)`** Adds blur effect to LEDS to smooth out the coloring. LED colors take into account nearby LED colors and blends them together so the lights don't look as blocky.  
# Global Functions

**`void nextPattern()`** - Increments the gCurrentPatternNumber variable. This value determines which pattern is selected from the pattern function list.

**`void layer_patterns()`** - Since each pattern is stored in an array of functions, this function uses a for loop to run all functions currently active by calling them from the array. Because of this, patterns later in the list will show up "on top" on the LED strip, and patterns near the start of the list will be in the background.

**`void setColorHSV(CRGB* leds, byte h, byte s, byte v)`** - A helper function that uses FastLED to set all LEDs in the strip to the same color. Arguments are leds, which should pass in the array representing the LED strip, h for Hue, s for Saturation, and v for Value (brightness).

**`void freq_hue_vol_brightness()`** - Sets the entire LED strip to a single color based on the current pitch. Relevant variables:
* int fHue - generated in audio analysis, will be a value from 0-255. Determined by peak frequency.
* int vbrightness - generated in audio analysis, will be a value from 0-100. Determined by volume.

**`void freq_confetti_vol_brightness()`** - Generates 'confetti' on the LED strip. The colors are based on the fHue value with slight random variance, where brightness and confetti density are both determined by volume via the vbrightness variable.
* int fHue - generated in audio analysis, will be a value from 0-255. Determined by peak frequency.
* int vbrightness - generated in audio analysis, will be a value from 0-100. Determined by volume.

**`void volume_level_middle_bar_freq_hue()`** - Generates stereo output on the LED strip. The colors are based on the fHue value, and the number of LEDs lit is determined by the volume from a given input source. The lights start in the middle and expand outwards.
* int fHue - generated in audio analysis, will be a value from 0-255. Determined by peak frequency.

**`void freq_hue_trail()`** - Outputs a steady moving stream of lights where each pixel correlates to a previous fHue value. Visually tracks pitch over time, with brightness determined by volume.
* int fHue - generated in audio analysis, will be a value from 0-255. Determined by peak frequency.
* int vbrightness - generated in audio analysis, will be a value from 0-100. Determined by volume.

**`void blank()`** - Sets the LED strip to blank.

**`void spring_mass_1()`** - Simulates a mass on an invisible spring. The color is determined by fHue, and the amplitude of the movement of the mass is determined by the volume. Uses a cosine wave to emulate the correct simple harmonic motion with physics principles. Oscillation rate is constant. Here are some relevant variables:
* int mass_radius - determines the size of the spring mass, in pixels.
* double friction - determines decay rate of amplitude. Set to 1 by default.
* int spring_constant - the amount of resistance the spring force applies. Default value of 5, but there's no limit.

**`void spring_mass_2()`** - Simulates a mass on an invisible spring. The color is determined by fHue, and the spring constant is determined by the pitch, so higher pitch input will cause faster oscillations. Uses a cosine wave to emulate the correct simple harmonic motion with physics principles. Here are some relevant variables:
* int mass_radius - determines the size of the spring mass, in pixels.
* double spring_constant - the amount of resistance the spring force applies. Value is determined by average fhue over the last 10 samples, always between 0 and 1, but this can be tweaked.

**`void spring_mass_3()`** - Simulates five masses on invisible springs. Each spring responds to a different range of pitches, much like a five-band split. The largest mass responds to the bassier end, and the smallest mass responds to high pitch notes. Each mass has a set color and set spring constant. Here are some relevant variables:
* int mass_radiuses[5] - determine the size of the spring mass, in pixels.
* double spring_constants[5] - the amount of resistance the spring force applies. Five values from 0.05 at 0.05 increments. Touchy, make small tweaks.
* double tempsum - used to gather the average 'loudness' of five bands. Remapped to a value from 0-5 in vRealSums[k], which is used to apply some "oomph" to each of the spring masses in addition to the acceleration generated by the spring force. Change this remap to increase 'sensitivity' of the springs.

**`void classical()`** - Generates an abstract ambient pattern that is designed to work well with classical music. Color is determined by formant analysis, which is mapped to a pre-selected color palette (myPal determined by hue_gp).

**`void pix_freq()`** - If a certain volume threshold is met, a pixel is generated on the strip at a position corresponding to the peak frequency. While the volume is below that threshold, the pixel slowly trails back to the start of the LED strip. 

**`void math()`** - Generates an abstract pattern that is designed to pair well with math rock music. Uses red green and blue variables to determine colors, where each is determined by the values from each third chunk of the vReal array.

**`void band_brightness()`** - Uses the band_split_bounce() function to generate a five band split, and maps that split to the light strip. The strip is broken into five chunks of different colors, where the volume of each band determines the brightness of each section of the LED strip.

**`void advanced_bands()`** - Uses the band_split_bounce() function to generate a five band split, and maps that split to the light strip. The strip is broken into five chunks of different colors, where the volume of each band determines how much of each section is lit, and that portion will diminish over time if a certain volume threshold is not met.

**`void basic_bands()`** - Uses the band_split_bounce() function to generate a five band split, and maps that split to the light strip. The strip is broken into five chunks of different colors, where the volume of each band determines how much of each section of the LED strip is lit.

**`void eq()`** - Short and sweet function. Each pixel corresponds to a value from vReal, where the volume at each pitch determines the brightness of each pixel. Hue is locked in to a rainbow. 

**`void show_drums()`** - Demonstrates the drum feature of the audio analysis code. If kick drums are detected, it adds red to the entire light strip. If a snare is detected, it adds green to two thirds of the LED strip. If a high hat is detected, it adds blue to a third of the strip. Then these colors are displayed.

**`void show_formants()`** - Demonstrates the formant feature of the audio analysis code. Each of the three formant values are remapped to the red, green, and blue values (respectively) of the entire LED strip.

**`void noisy()`** - Demonstrates the noisiness feature of the audio analysis code. When the sound is determined to be more noisy than periodic, the LED strip lights up red. When the sound is more periodic than noisy, the strip is blank.

**`void formant_bands()`** - Demonstrates the formant feature of the audio analysis code. Each of the three formant values correspond to a third of the entire LED strip, where the individual formant values determine the hue of each third.

**`void alt_drums()`** - Uses a much touchier analysis technique to perform drum analysis. Pulls some techniques directly from the Fast Fourier Transform (FFT) library.

**`void formant_test()`** - A quick and dirty function to show that formant analysis was working. Similar to freq_hue_trail in behavior, but alternating every other pixel between the first two formants.

**`void Fire2012WithPalette()`** - A pattern adapted from one of the FastLED demo files. Simulates a fire, where the brightness increases when there is more volume in the bassier end. SPARKING and COOLING values can be adjusted to achieve desired effect. SPARKING and COOLING definitions are in nanolux_types.h. At the moment, SPARKING is not being used and sparkVolume is serving as its substitute. sparkVolume gets remapped at the top of the Fire2012WithPalette with (int sparkVolume = remap(volume, MIN_VOLUME, MAX_VOLUME, 10,200). You can adjust the palette being used in this function by changing the first parameter(gpal) when defining color with ColorFromPalette (CRGB color = ColorFromPalette( gPal, colorindex).

**`void saturated_noise()`** - Fills the light strip with a nice ambient mess of colors that shift slowly over time. This function is similar to grovvy noise except the scale and hue_shift values are quiote different. Due to a change in scale and hue_shift, the light strip is more "saturated" than groovy_noise. Scale is set to 300 and hue_shift is 50. Uses fill_noise16() and blur.
  
**`void saturated_noise_hue_octaves()`** - Fills the light strip with a nice ambient mess of colors that shift slowly over time. Spikes in volume change the range of hues present on the strip. This function remaps the volume variable and uses it as the hue_octaves parameter in fill_noise16(). At the moment hue_octaves gets remapped to remap(volume, MIN_VOLUME, MAX_VOLUME, 1, 10). 1-10 is a pretty good range. Uses blur.

**`void saturated_noise_hue_shift()`** - Fills the light strip with a nice ambient mess of colors that shift slowly over time. Spikes in volume change the speed at which the colors shift. This function remaps the volume variable and uses it as the octaves and hue_shift parameters in fill_noise16(). The remap looks like this (int shiftFromVolume = remap(volume, MIN_VOLUME, MAX_VOLUME, 50, 100)). Uses blur.

**`void saturated_noise_compression()`** - Follows all the same principles as the previous pattern, but  remaps the volume variable and uses it as the hue_x parameter in fill_noise16(). The remap function looks like this (int shiftFromVolume = remap(volume, MIN_VOLUME, MAX_VOLUME, 1, 8)). 1-8 is a good range. Increasing the last parameter will change how much compression there is when spikes in volume occur. Uses blur.

**`void groovy_noise()`** - A cool fluctuating pattern that changes color in waves of greens, yellows, purples and blue. This function is similar to saturated_noise but the values of scale and hue_shift are 100 and 5 respectively. This is a moving pattern but it does not change based on and volume or frequency changes. Uses fill_noise16() and blur.

**`void groovy_noise_hue_shift_change()`** - Follows all the same principles as the groocy_noise, but it remaps the volume variable and uses it as the hue_shift and hue_x parameters in fill_noise16(). The remapped variables look like this: (int shiftFromVolume = remap(volume, MIN_VOLUME, MAX_VOLUME, 5, 220)) and (int xFromVolume = remap(volume, MIN_VOLUME, MAX_VOLUME, 1, 2)). A good value range for the last paremter in the shiftFromVolume remap is 210-230. Uses blur.

**`void sin_hue_trail()`** - Generates a point of light that moves along the strip with a sine wave motion. The current LED that the sin wave is on is colored by fHue, and the color fades out slowly. The speed of the sin wave is set to 12 and the fade is 80 which is a good pair because it allows LEDS to fade right before they get colored over again.

**`void freq_hue_trail_mid()`** - Adapts the freq_hue_trail pattern so that the trail starts from the middle of the light strip and travels out in both directions at once.

**`void freq_hue_trail_mid_blur()`** - Adapts the freq_hue_trail pattern so that the trail starts from the middle of the light strip and travels out in both directions at once. The added blur causes some nice color smoothing. 

**`void talking_hue()`** - Generates three clusters of lights, one in the middle, and two symmetric ones that travel out from the center and return. The distancethe two outer LEDS from the center is determined by the detected volume. All LED colors are determined by fHue, but the middle LEDs use fHue/2. Scalable to any light strip size. blur and fadeToBlackBy are important for this pattern to function.

**`void talking formants()`** - Similar to talking_hue(), but the cluster colors are determined by the three formant values as red, green, and blue intensities respectively. Uses blur and fadeToBlackBy. blur and fadeToBlackBy are important for this pattern to function.

**`void talking_moving()`** - Similar to talking_hue(), but the three LED clusters move up and down the light strip according to sine wave motion. This function remaps the volume variable: (int offsetFromVolume = remap(volume, MIN_VOLUME, MAX_VOLUME, 0, 12500)). The last parameter in this remap controls how far the trailing LED will stray from the middle LEDs when volume is detected. A good range is 7500-12500. blur and fadeToBlackBy are important for this pattern to function. Uses blur and fade.

**`void bounce_back()`** - Similar to talking_moving(), but with two clusters of light instead of three, and some of the variables are set to different values. Remaps the volume variable: (int offsetFromVolume = remap(volume, MIN_VOLUME, MAX_VOLUME, 0, 12500)). The last parameter in this remap controls how far the trailing LED will stray from the lead LED when volume is detected. A good range is 7500-12500. Uses blur and fade.

**`void glitch()`** - Creates two light clusters that move according to sine wave motion, but their speed is affected by the volume. One pulls its color from fHue, and the other pulls its color from the formant values. This pattern is called glitch because of the way that the beatsin16() function works when you dynamically change the speed variable based on volume. Rather than the sin wave smoothly changing speed, it gitters around as it jumps to its new speed. The speed parameter in beatsin16() looks like: (int speedFromVolume = remap(volume, MIN_VOLUME, MAX_VOLUME, 5, 25)). A good range for the last paramter is 15-30. If you want to be crazy, set the last parameter to the 100-1000. To go super crazy set the last parameter to 1000+. Uses fHue and formants to color the LEDS. Uses blur and fade.

**`void glitch_talk()`** - Combined glitch() and talking_moving(). Uses blur and fade.

**`void glitch_sections()`** - Four separate sin wave light clusters get their own 1/4 of the light strip. The sin waves speed up and glitch with spikes in volume. Color is determined by fHue. Uses blur and fade.

**`void volume_level_middle_bar_freq_hue_with_fade_and_blur()`** - The fHue value determines the color displayed, which starts from the middle of the LED strip and expands outwards based on the current volume detected. Includes a fade effect and a blur effect. 
