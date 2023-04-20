## Audio Analysis Variables
###### Note: While all audio analysis functions are available to be called and referenced, there exists a corresponding global variable that is reliably being updated constantly.

## **Globally Defined**

**`SAMPLES`**   -   An integer(`int`) of samples captured by the microphone which corresponds to the amount of data points captured every iteration by the Nanolux hardware. Must be some power of 2 between 128-1024.

**`SAMPLING_FREQUENCY`**   -   An integer(`int`) representing the rate at which the Nanolux hardware captures the data. It currently must be less than or equal to **10000** because of the current hardware's support for Analog-to-Digital conversion rate.

**`ANALOG_PIN`**   -   A specific definition of the IO pin which accepts input from the Nanolux hardware. 

**`NOISE_GATE_THRESH`**   -   An integer(`int`) which represents the volume threshold in decibels the unit must reach to accept values. The volume being captured must be louder than this value to be valid. Just a basic threshold to be used as a [NOISE GATE](https://en.wikipedia.org/wiki/Noise_gate)

**`MAX_FREQUENCY`**   -   An integer(`int`) which defines the maximum frequency the hardware unit may capture.

**`MIN_FREQUENCY`**   -   An integer(`int`) which defines the minimum frequency the hardware unit may capture.

**`MAX_VOLUME`**   -   An integer(`int`) which defines the maximum volume the hardware unit may capture.

**`MIN_VOLUME`**   -   An integer(`int`) which defines the minimum volume the hardware unit may capture. This is in contrast with the NOISE_GATE_THRESH which defines at the software level the minimum volume.

## **Basic Globally Available**

**`vReal[SAMPLES]`**   -   An array of `double`s that is `SAMPLES` long containing every frequency and the amount of the frequency in each element of the array.

**`vRealHist[SAMPLES]`**   -   An array of `double`s that is `SAMPLES` long containing every frequency and the amount of the frequency in each element of the array corresponding to **the previous frame**. It is the last captured array of frequencies.

**`vImag[SAMPLES]`**   -   An array of `double`s that is `SAMPLES` long containing a buffer for the vReal array.

**`delt[SAMPLES]`**   -   An array of `double`s that is `SAMPLES` long containing the difference between the current frame and the previous frame's frequency. It is the delta (change) in frequency per sample.

**`peak`**   -   A decimal `double` that is the peak frequency in the entire frequency array. Which frequency is the most dominant and has the highest value.

**`volume`**   -   A decimal `double` that is the amount of signal obtained by the Nanolux hardware.

**`maxDelt`**   -   A decimal `double` that is the biggest change in frequency between the last frame and the current frame.

**`sampling_period_us`**   -   An unsigned integer `int` that is used as a utility value to ensures the sampling rate samples on a consistent period.

**`microseconds`**   -   An unsigned decimal `long` that is the current time. This value overflows around 70 minutes.

**`myTime`**   -   An unsigned decimal `long` that is the current time. This value is more reliable than microseconds, but does not inherently correlate to the sampling frequency.

**`checkTime`**   -   An unsigned decimal `long` that counts every 2 seconds. 

**`checkVolume`**   -   A decimal `double` that is the volume every 2 seconds. 

## **Advanced Globally Available**

**`formants[3]`**   -   An array of decimals `double` that is the first 3 [formant frequencies](https://en.wikipedia.org/wiki/Formant) [F0, F1, F2].

**`noise`**   -   A true/false value `bool` that checks if there exists noise in the system or not. It is true when there is noise, false when the noise is periodic.

**`drums[3]`**   -   An array of true/false values `bool` that defines whether there exists a [KICK, SNARE, CYMBAL]. For example, if there is only a kick happening, one may observe [_true_, false, false].

**`fbs[5]`**   -   An array of decimals `double` that is the volume in a five band split. This means the volume in each 1/5 of the frequency array based on pure frequency.

**`fss[5]`**   -   An array of decimals `double` that is the volume in a five band split. This means the volume of in each 1/5 of the frequency array based on samples. 


## Audio Analysis Functions

**`sample_audio()`**   -   Updates the frequency array and the frequency buffer.

**`noise_gate(int threshold)`**   -   Applies a Noise Gate relative to the minimum value being passed in (currently defined by "NOISE_GATE_THRESH").

**`update_volume()`**   -   Updates the volume of each frame.









