## Background

To provide some context, vReal consists of 128 samples, with indices 0, 1, and 127 containing garbage data (extremely large values). The values in vReal don't begin at 0 and show fluctuations even when there's no audio input. Therefore, a threshold variable is used in vowel detection to set the garbage data to 0.

## Key Functions:

### vowels_raindrop()
**Parameters:** `Pattern_History *hist`, `int len`  
**Return Type:** `void`  
**Description:** This pattern will shoot a colored ‘raindrop’ down the strip that’s color is based off a vowel if detected.

### vowel_detection()
**Parameters:** N/A  
**Return Type:** `VowelSounds`  
**Description:** Normalizes the `vReal` array, then proceeds to analyze the `vReal` array for formants. Depending on the position of the peaks, vowels will be identified and returned as a `VowelSounds` enumeration.

## Enumerations/Types:

```c
enum VowelSounds {
    aVowel = 1,
    eVowel = 2,
    iVowel = 3,
    oVowel = 4,
    uVowel = 5,
    noVowel = 6
};
```

## Debugging:

To debug or test for formant peaks, insert the block of code below immediately after the vReal data normalization in the `vowels_raindrop()` function. This code will output peaks of 0.8 or greater. If you want to test for subpeaks, you can adjust the value on the third line to a lower threshold, such as 0.6.

```c
if (maxVal > noise_threshold) Serial.println("NEW SAMPLE ARRAY");
for (int i = 3; i < SAMPLES - 2; i++) {
    if (vReal[i] > .8) {
        Serial.print("Potential peak at index ");
        Serial.print(i);
        Serial.print(" with a value of ");
        Serial.println(vReal[i]);
    }
}
```

To test for peaks, input keywords into the text-to-speech AI below and then play the generated audio. For example, to test for vowels that contain an 'a' sound, such as in the word 'say,' type 'say' into the text-to-speech AI and play it with your Arduino connected and running the debugger code. Note that all tests have been conducted using the default female AI voice, Jane.

[Text to Speech Link](https://www.naturalreaders.com/online/)

Any peaks with a 1.0 peak/correlation should be posted or updated in green on the vowel spreadsheet below. Subpeaks, currently classified as peaks above 0.6, should be marked in yellow. However, note that subpeaks can sometimes be unreliable. Generally, you should focus on subpeaks only if there is overlap between vowel peaks, which unfortunately is often the case.

[Sheets Link](https://docs.google.com/spreadsheets/d/14N5ZIMQ0tQqihLd3d1X2WRrI4lgyS5eUrcWnu_BtHkE/edit?usp=sharing)

## Future Additions:

If you increase the size/samples of the vReal array, there might be less overlap in formant peaks, which would allow for more accurate vowel detection.