# **Globally Defined**

### **-Library FastLED:** 

**`NUM_LEDS`** - An integer (`int`) of number of LEDs in the strip. 

**`DATA_PIN`** - A integer (`int`) of pin parameter that specifies on your microcontroller to which the data line of the LED strip is connected. This pin will be used to send data to the LEDs. This parameter needs to be passed in `addLeds ()` in `FastLED` library.

**`CLK_PIN`** - A integer (`int`) of pin parameter that specifies on your microcontroller to which the clock line of the LED strip is connected. This parameter needs to be passed in `addLeds ()` in `FastLED` library.

**`LED_TYPE`** - A designation for the type of LED chipset (SK9822 in this case) been used. This parameter needs to be passed in `addLeds ()` in `FastLED` library.

**`COLOR_ORDER`** - This parameter specifies the order in which the color components are sent to each LED. This parameter needs to be passed in `addLeds ()` in `FastLED` library.

**`MAX_BRIGHTNESS`** - An integer (`int`) which defines the maximum brightness value that map your volume level to. 0 is minimum brightness value  for the brightness level.

**`FRAMES_PER_SECOND`** - An integer (`int`) that represents the desired frame rate for the LED animation. Used in `delay()` in FastLED library.

### **-Library ArduinoFFT:**

**`SAMPLES`**   -   An integer(`int`) of samples captured by the microphone which corresponds to the amount of data points captured every iteration by the Nanolux hardware. Must be some power of 2 between 128-1024.

**`SAMPLING_FREQUENCY`**   -   An integer(`int`) representing the rate at which the Nanolux hardware captures the data. It currently must be less than or equal to **10000** because of the current hardware's support for Analog-to-Digital conversion rate.

**`ANALOG_PIN`**   -   A specific definition of the IO pin which accepts input from the Nanolux hardware. 

**`STRIP_SPLITTING`** - 

**`Z_LAYERING`** - 

**`BUTTON_PIN`** - 

**`NOISE_GATE_THRESH`**   -   An integer(`int`) which represents the volume threshold in decibels the unit must reach to accept values. The volume being captured must be louder than this value to be valid. Just a basic threshold to be used as a [NOISE GATE](https://en.wikipedia.org/wiki/Noise_gate)

**`MAX_FREQUENCY`**   -   An integer(`int`) which defines the maximum frequency the hardware unit may capture.

**`MIN_FREQUENCY`**   -   An integer(`int`) which defines the minimum frequency the hardware unit may capture.

**`MAX_VOLUME`**   -   An integer(`int`) which defines the maximum volume the hardware unit may capture.

**`MIN_VOLUME`**   -   An integer(`int`) which defines the minimum volume the hardware unit may capture. This is in contrast with the NOISE_GATE_THRESH which defines at the software level the minimum volume.

**`SER_DELTA`** - 

**`SER_NORMAL`** - 

**`COOLING`** - 

**`SPARKING`** - 

**`RESET_TIME`** - 

# **Basic Globally Available**

**`vReal[SAMPLES]`**   -   An array of `double`s that is `SAMPLES` long containing every frequency and the amount of the frequency in each element of the array.

**`vRealHist[SAMPLES]`**   -   An array of `double`s that is `SAMPLES` long containing every frequency and the amount of the frequency in each element of the array corresponding to **the previous frame**. It is the last captured array of frequencies.

**`vImag[SAMPLES]`**   -   An array of `double`s that is `SAMPLES` long containing a buffer for the vReal array.

**`delt[SAMPLES]`**   -   An array of `double`s that is `SAMPLES` long containing the difference between the current frame and the previous frame's frequency. It is the delta (change) in frequency per sample.

**`peak`**   -   A decimal `double` that is the peak frequency in the entire frequency array. Which frequency is the most dominant and has the highest value.

**`volume`**   -   A decimal `double` that is the amount of signal obtained by the Nanolux hardware.

**`maxDelt`**   -   A decimal `double` that is the biggest change in frequency between the last frame and the current frame.

**`button_pressed`** - 

**`sampling_period_us`**   -   An unsigned integer `int` that is used as a utility value to ensures the sampling rate samples on a consistent period.

**`microseconds`**   -   An unsigned decimal `long` that is the current time. This value overflows around 70 minutes.

**`F0arr[20]`** - 

**`F1arr[20]`** - 

**`F2arr[20]`** - 

**`formant_pose`** - 

**`myTime`**   -   An unsigned decimal `long` that is the current time. This value is more reliable than microseconds, but does not inherently correlate to the sampling frequency.

**`checkTime`**   -   An unsigned decimal `long` that counts every 2 seconds. 

**`checkVolume`**   -   A decimal `double` that is the volume every 2 seconds. 

# **Advanced Globally Available**

**`formants[3]`**   -   An array of decimals `double` that is the first 3 [formant frequencies](https://en.wikipedia.org/wiki/Formant) [F0, F1, F2].

**`noise`**   -   A true/false value `bool` that checks if there exists noise in the system or not. It is true when there is noise, false when the noise is periodic.

**`drums[3]`**   -   An array of true/false values `bool` that defines whether there exists a [KICK, SNARE, CYMBAL]. 

For example:
```c++
void func() {
 bool kick = drums[0]; 
 Serial.print(kick);  
}
// (Kick happens)
      -> true
// (Kick stops)
      -> false
```

**`fbs[5]`**   -   An array of decimals `double` that is the volume in a five band split. This means the volume in each 1/5 of the frequency array based on pure frequency.

**`fss[5]`**   -   An array of decimals `double` that is the volume in a five band split. This means the volume of in each 1/5 of the frequency array based on samples. 


# Audio Analysis Functions

**`void sample_audio()`**   -   Updates the frequency array and the frequency buffer.

**`void noise_gate(int threshold)`**   -   Applies a Noise Gate relative to the minimum value being passed in (currently defined by "NOISE_GATE_THRESH").

**`void update_volume()`**   -   Updates the volume value each frame.

**`void update_max_delta()`**   -   Updates the maxDelta value each frame.

**`void update_peak()`**   -   Updates the peak value each frame.

**`void update_noise()`**   -   Updates the noisiness versus periodicity boolean value each frame.

**`void update_drums()`**   -   Updates the drums boolean array each frame.

**`void update_formants()`**   -   Updates the formants array each frame.

**`void update_five_band_split()`**   -   Updates the five band split array each frame.

**`void update_five_samples_split()`**   -   Updates the five samples split array each frame.

**`double* density_formant()`**   -   Calculates and returns an array of the first 3 formants based on dense regions. If invoking this function, make sure to delete the array you create at the end.

For example:

```c++
void formant_call() {
  double* some_array = density_formant();
     ...
  delete[] some_array;    
}
```

How it works:

It iterates through all of the SAMPLES in chunks (currently chunksize=5) and calculates the first three biggest amounts of data per chunk indicating the largest densities. Formants are made from the more overall dominant frequencies so this works brilliantly, but could use some throttling whenever there is a sudden [attack](https://www.sweetwater.com/insync/attack/) in the signal. This is the ideal method as it will ensure fewer outliers and is efficient.


**`double* band_split_bounce()`**   -   Calculates and returns an array of five band split. If invoking this function, make sure to delete the array you create at the end.
For example:

```c++
void split_band_call() {
  double* some_array = band_split_bounce();
     ...
  delete[] some_array;    
}
```

**`double* band_sample_bounce()`**   -   Calculates and returns an array of five sample split. If invoking this function, make sure to delete the array you create at the end.
For example:

```c++
void sample_band_call() {
  double* some_array = band_sample_bounce();
     ...
  delete[] some_array;    
}
```

**`int nvp()`**   -   Returns an `int` where 1 correlates if there exists noise and 0 for when the noise is periodic.

**`int* drum_identify()`**   -   Calculates and returns an array of integers representing kick, snare, cymbal. For example:

```
KICK only
[1, 0, 0]

SNARE only
[0, 1, 0]

etc.
```

