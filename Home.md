Welcome to the Nanolux wiki!

Here, you can find our [User Guide](https://github.com/OPEnSLab-OSU/Nanolux/wiki#user-guide), our [Arduino Setup Guide](https://github.com/OPEnSLab-OSU/Nanolux/wiki/Arduino-IDE-Setting-Guide), and our [Hardware Setup Guide](https://github.com/OPEnSLab-OSU/Nanolux/wiki/Hardware-Preparation-Guide).

## User Guide
![Diagram of the device](https://i.imgur.com/7q9eSmr.jpg)

**1** The onboard microphone \
**2** Pattern cycling button \
**3** Signal attenuation \
**4A** Audio jack input \
**4B** Audio jack output \
**5** 5V power source

* The onboard microphone is used to pick up ambient noise in the room. It is only capable of mono analysis. \
* The pattern cycle button is pressed to go to the next pattern. Please note the first pattern is blank to avoid any unexpected current draw on start up; press the button to begin displaying the patterns. \
* The signal attenuation is a knob that can be rotated to adjust the perceived volume of the signal. It works for both the mic and audio jacks, and does not affect the audio jack output. \
* The audio jack input and output are 3.5mm jacks which can be used with phones, computers, etc. As long as both are plugged in, it doesn't matter which one is input and which one is output. When plugged in, the microphone will not be connected to the system. \
* Power for the system is supplied via a 5v regulated wall adapter. It is recommended to support a minimum of 3 amps, and the regulator must be 5 volts. 


## Team
[John Zontos](zontosj@oregonstate.edu) - Software Engineer \
[Evan Cochran](cochraev@oregonstate.edu) - Hardware Egineer \
[Longjie Guan](guanl@oregonstate.edu) - Hardware Engineer \
[Ming Wei](weimi@oregonstate.edu) - Software Engineer 


Requirements
1. Project Partner requirement: The device will display at least 4 patterns
2. The user will be able to select between 2 inputs.
* 3.5mm headphone jack
* MAX4466 microphone.
3. There will be throughput for the jack, enabling the audiolux to be hooked up in series with more equipment.
* Audio signal sampled by the ESP32 will still be present on the output side
4. The Audiolux will control patterns of brightness and color on the LEDs, corresponding to audio inputs.
* Enabled
* Pattern length
* Color setting
* Brightness
5. The system will be wirelessly configurable via wifi (or bluetooth, research pending) to select mode.
* Colors
* Brightnesses
* Patterns that the LEDs display
6. The system will be enclosed in a protective case.
* Micro-efficient PCB design inside
* Advanced enclosure material
* Easy to disassemble and reassemble
* Modern shock-proof and throw-proof
