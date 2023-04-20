# Globally Defined

**`NUM_LEDS`**   -   Defines the number of leds on the light strip being used.

**`LED_TYPE`**   -   Defines the type/brand of light strip being used.

**`COLOR_ORDER`**   -   Defines the order in which the light strip represents colors, FastLED functions still use RGB.

**`MAX_BRIGHTNESS`**   -   Defines the maximum brightness the strip can be (power of 2 - 1).

**`FRAMES_PER_SECOND`**   -   Defines how fast the light strip will update.

**`COOLING`**   -   Defines the cooling factor of the fire pattern.

**`SPARKING`**   -   Defines how stochastic the fire pattern will be on a range from 0-255.


# Global Variables

**`leds[NUM_LEDS]`**   -   Defines the light strip as an array of CRGB or CHSV values where each element in the array is some color.

**`hist[NUM_LEDS]`**   -   Defines the light strip buffer for parsing.

**`NUM_PATTERNS`**   -   Defines the number of patterns in the pattern list (make sure to update this manually)

**`gPatterns `**   -   A list defines as SimplePatternList containing the names of every pattern currently loaded. Update this list and boot onto the hardware to update what patterns are on the Nanolux.

**`vbrightness`**   -   An integer(`uint8_t`) that exists on a scale of 0-255 representing the volume rescaled to be used as a default brightness value based on volume.


# Global Functions



