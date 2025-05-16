## Audio Processing Overview

The AudioLux device samples the audio input at a fixed rate and buffer size, applies a Hamming window, then performs a fast Fourier transform (FFT) to convert time‑domain samples into frequency‑domain magnitudes. These magnitudes feed AudioPrism modules and custom analysis functions that extract audio features (listed below). This pipeline runs every loop, giving patterns a real time stream of audio features that are easily accessed. The class handles running only the necessary modules a maximum of one time per loop. The purpose of this class is to make patterns easier to write and as efficient as possible, while providing an interface for a wide range of audio features. 

We recommend that you get familiar with fast Fourier transforms, audio sampling fundamentals, and the [AudioPrism](https://github.com/udellc/AudioPrism) Library before starting on this project.

## File Structure

```text
main/
├── audio_analysis.cpp   # Implements the AudioAnalysis class: sampling → FFT → AudioPrism modules → caching
├── audio_analysis.h     # Declares AudioAnalysis public API (runners, getters, resetCache)
├── nanolux_util.h       # Hardware constants & helpers:
│                         #   • ANALOG_PIN, SAMPLES, SAMPLING_FREQUENCY  
│                         #   • MIN_FREQUENCY, MAX_FREQUENCY  
│                         #   • map(), timing, etc.
└── nanolux_types.h      # Shared typedefs & structs (Pattern_Data, Strip_Buffer, …)
```

## Accessing Audio Features

Audio features are accessed through getters in the AudioAnalysis object. 

| Getter                         | Return Type | Description                                  |
| ------------------------------ | ----------- | -------------------------------------------- |
| `getVReal()`                   | `double*`   | Raw magnitude spectrum `[0…SAMPLES-1]`       |
| `getPeak()`                    | `double`    | Dominant frequency (Hz)                      |
| `getVolume()`                  | `double`    | Mean amplitude                               |
| `getMaxDelta()`                | `int`       | Largest spectral change between loops        |
| `getDeltas()`                  | `float*`    | Spectral deltas per bin `[0…SAMPLES/2-1]`    |
| `getSalientFreqs()`            | `int*`      | Top 3 salient frequency bin indices          |
| `getCentroid()`                | `float`     | Spectral centroid                            |
| `getPercussionPresence()`      | `bool`      | True if percussion is detected               |
| `getNoisiness()`               | `float`     | Noise metric                                 |
| `getFiveBandSplit(int len)`    | `double*`   | Five‑band energy split, scaled to LED length 


## Adding an Analysis Function

In audio_analysis.h, add your storage and flag:

    bool   myFeatureUpdated = false;
    MyType myFeature        = {};

In audio_analysis.cpp, add the analysis function implementation and getter:

    void AudioAnalysis::updateMyFeature() {
    	// compute myFeature
    }

    MyType AudioAnalysis::getMyFeature() {
    	if (!myFeatureUpdated) {
    		updateMyFeature();
        	myFeatureUpdated = true;
      	}
      	return myFeature;
    }

Remember to reset the flag in resetCache(). This is done to prevent pattern helper functions from running the module multiple times on the same data.

## Example Usage

	void loop() {
  
		// 1) sample and FFT to prepare for 
 		audioAnalysis.runSampleAudio();
 		audioAnalysis.runComputeFFT();

  		// 2) run the currently selected pattern, which may call any of the getters:
  		void pattern() {
  			double volume      = audioAnalysis.getVolume();
  			double peakFreq    = audioAnalysis.getPeak();
  			int    maxDelta    = audioAnalysis.getMaxDelta();
  			float* deltas      = audioAnalysis.getDeltas();
  			int*   salients    = audioAnalysis.getSalientFreqs();
			float  centroid    = audioAnalysis.getCentroid();
 	  		bool   percussion  = audioAnalysis.getPercussionPresence();
 	  		float  noisiness   = audioAnalysis.getNoisiness();
	  		double* fbs        = audioAnalysis.getFiveBandSplit(LED_COUNT);
	  	}

	  	// 3) clear the flags for next loop
	  	audioAnalysis.resetCache();
	}
