# Audio Analysis
##### Note: While all audio analysis functions are available to be called and referenced, there exists a corresponding global variable that is reliably being updated constantly.

# **Globally Defined**

`SAMPLES`   -   An integer(`int`) of samples captured by the microphone which corresponds to the amount of data points captured every iteration by the Nanolux hardware

`SAMPLING_FREQUENCY`   -   An integer(`int`) representing the rate at which the Nanolux hardware captures the data. It currently must be less than or equal to **10000** because of the current hardware's support for Analog-to-Digital conversion rate.

`ANALOG_PIN`   -   A specific definition of the IO pin which accepts input from the Nanolux hardware. 

`NOISE_GATE_THRESH`   -   An integer(`int`) which represents the volume threshold in decibels the unit must reach to accept values. The volume being captured must be louder than this value to be valid.

`MAX_FREQUENCY`   -   An integer(`int`) which defines the maximum frequency the hardware unit may capture.

`MIN_FREQUENCY`   -   An integer(`int`) which defines the minimum frequency the hardware unit may capture.

`MAX_VOLUME`   -   An integer(`int`) which defines the maximum volume the hardware unit may capture.

`MIN_VOLUME`   -   An integer(`int`) which defines the minimum volume the hardware unit may capture. This is in contrast with the NOISE_GATE_THRESH which defines at the software level the minimum volume.


`vReal[SAMPLES]`   -   An array of `double`s that is `SAMPLES` long containing every frequency and the amount of the frequency in each element of the array.