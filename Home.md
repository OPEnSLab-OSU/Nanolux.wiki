
# Welcome to the Nanolux Wiki!

The following Wiki is a complete accounting of the software stack involved with building software on top of the Nanolux hardware. Each topic will explain an available component involved with the hardware if using the library file system currently marked: [main](https://github.com/OPEnSLab-OSU/Nanolux/tree/main/main).

## Available Topics
### [User Guide](https://github.com/OPEnSLab-OSU/Nanolux/wiki#user-guide)
### [Arduino Setup Guide](https://github.com/OPEnSLab-OSU/Nanolux/wiki/Arduino-IDE-Setting-Guide)
### [Audio Analysis](https://github.com/OPEnSLab-OSU/Nanolux/wiki/Audio-Analysis)
### [Pattern Library](https://github.com/OPEnSLab-OSU/Nanolux/wiki/Pattern-Library)
### [Web App](https://github.com/OPEnSLab-OSU/Nanolux/wiki/The-Web-App)



## User Guide
![User Guide Device](https://github.com/user-attachments/assets/4bd6904e-8410-4e35-b22b-5dab091da451)


**A** The ESP32 Microcontroller \
**B** SD card slot \
**C** Potentiometer \
**D** Audio jack input \
**E** Rotary encoder \
**F** LED strip pins \

* The ESP32 Feather board is powered through the micro USB connector and controls input and output signals from the rest of the device's hardware. \
* The SD card slot holds a single micro SD card to store and serve the AudioLux web application.
* The potentiometer is a knob that can be rotated to adjust the perceived volume of the signal. \
* The audio jack input is a 3.5mm jack which can be used with phones, computers, etc. \
* The rotary encoder can be rotated to switch between the device's patterns or pressed to cycle between pattern postprocessing modes. Please note the first pattern is blank to avoid any unexpected current draw on start up; cycle the rotary encoder once to begin displaying the patterns. \
* Power for the system is supplied via a 5v regulated wall adapter. It is recommended to support a minimum of 3 amps, and the regulator _must be 5 volts_. 
* The layout for the LED strip is power, clock, data, ground, running left to right in the above image.

After assembly of the PCB and programming of the board, the audiolux is ready to use. Plug in the LED strip, and plug in 5v power. A light on the ESP32 should light up, indicating it has power. Rotate the rotary encoder to cycle through the patterns, which will be generated using ambient audio picked up by the device. You can then plug in a 3.5mm (aux) cable, allowing you to use your phone or computer to supply the audio signal. 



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


