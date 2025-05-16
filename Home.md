
Welcome to the Nanolux wiki!

Here, you can find our [User Guide](https://github.com/OPEnSLab-OSU/Nanolux/wiki#user-guide), our [Arduino Setup Guide](https://github.com/OPEnSLab-OSU/Nanolux/wiki/Arduino-IDE-Setting-Guide), and our [Hardware Setup Guide](https://github.com/OPEnSLab-OSU/Nanolux/wiki/Hardware-Preparation-Guide).


## Overview
The following Wiki is a complete accounting of the software stack involved with building software on top of the Nanolux hardware. Each topic will explain an available component involved with the hardware if using the library file system currently marked: [main](https://github.com/OPEnSLab-OSU/Nanolux/tree/main/main).

## Available Topics
### [Audio Analysis](https://github.com/OPEnSLab-OSU/Nanolux/wiki/Audio-Analysis)
### [Custom Utility Functions](https://github.com/OPEnSLab-OSU/Nanolux/wiki/Custom-Utility-Functions)
### [Pattern Library](https://github.com/OPEnSLab-OSU/Nanolux/wiki/Pattern-Library)
### [Web App](https://github.com/OPEnSLab-OSU/Nanolux/wiki/The-Web-App)


## User Guide
![Diagram of the device](https://i.imgur.com/nj0NKn4.jpg)

**1** The onboard microphone \
**2** Pattern cycling button \
**3** Signal attenuation \
**4A** Audio jack input \
**4B** Audio jack output \
**5** 5V power source \
**6** LED strip connection

* The onboard microphone is used to pick up ambient noise in the room. It is only capable of mono analysis. \
* The pattern cycle button is pressed to go to the next pattern. Please note the first pattern is blank to avoid any unexpected current draw on start up; press the button to begin displaying the patterns. \
* The signal attenuation is a knob that can be rotated to adjust the perceived volume of the signal. It works for both the mic and audio jacks, and does not affect the audio jack output. \
* The audio jack input and output are 3.5mm jacks which can be used with phones, computers, etc. As long as both are plugged in, it doesn't matter which one is input and which one is output. When plugged in, the microphone will not be connected to the system. \
* Power for the system is supplied via a 5v regulated wall adapter. It is recommended to support a minimum of 3 amps, and the regulator _must be 5 volts_. 
* The layout for the LED strip is power, clock, data, ground, running left to right in the above image.

After assembly of the PCB and programming of the board, the audiolux is ready to use. Plug in the LED strip, and plug in 5v power. A light on the ESP32 should light up, indicating it has power. Press the button to cycle through the patterns, which will be generated using ambient audio picked up by the mic. You can then plug in a 3.5mm (aux) cable, allowing you to use your phone or computer to supply the audio signal. The output of the 3.5mm jack can be directed to a speaker, another audiolux, or any other 3.5mm input that you desire. 



## Team
2021-2022 Team:

[John Zontos](zontosj@oregonstate.edu) - Software Engineer \
[Evan Cochran](cochraev@oregonstate.edu) - Hardware Engineer \
[Longjie Guan](guanl@oregonstate.edu) - Hardware Engineer \
[Ming Wei](weimi@oregonstate.edu) - Software Engineer 

2022-2023 Team:

[Andrew Gingerich](gingeria@oregonstate.edu) \
[Luke Goldsworthy](goldswol@oregonstate.edu) \
[Mac Handley](handlem@oregonstate.edu) \
[Vishnu Kalidas](kalidasv@oregonstate.edu) \
[Jorden Mortenson](mortejor@oregonstate.edu) \
[David Mora](morad@oregonstate.edu)

2023-2024 Team:

[Andrew Adisoemarta](adisoema@oregonstate.edu) \
[Anshul Batish](batisha@oregonstate.edu) \
[Caleb Shilling](shillinc@oregonstate.edu) \
[Can Yang](yangca@oregonstate.edu) \
[Scout Hawkey](hawkeys@oregonstate.edu)

2024-2025 Team:

[Andrew Craeton](craetona@oregonstate.edu) - Rotary Encoder, Web App Back-end \
[Theodore Ngo](ngoth@oregonstate.edu) - Web App Front-end\
[Matthew Manuguid](manuguim@oregonstate.edu) - Patterns\
[Nicholas Wooldridge](wooldrni@oregonstate.edu) - Audio Analysis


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
=======
# Welcome to the Nanolux Wiki!

## 3D Housing Models

### [Blender File](https://github.com/OPEnSLab-OSU/Nanolux/blob/main/Enclosure/nanolux.blend)

### [FBX File](https://github.com/OPEnSLab-OSU/Nanolux/blob/main/Enclosure/nanolux.fbx)

### [STL File](https://github.com/OPEnSLab-OSU/Nanolux/blob/main/Enclosure/nanolux.stl)

