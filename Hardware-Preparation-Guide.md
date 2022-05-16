# Software requirement

Eagle CAD

Click this link to download: https://www.autodesk.com/products/eagle/free-download

# Electronic Components Preparation

## AudioLux Schematic

Here is the schematic for the AudioLux Project design. J5 is one source of audio input, "microphone input". J1(in) is another source of audio input, "audio cable input". They combine together and connect to the potentiometer to form a switching circuit. When the audio cable does not plug in, the microphone works by "MICOUTPS" to potentiometer via passing Left and right channels. After the audio cable plugin, it will dominate the input and shield the microphone. Potentiometers are able to adjust the volume output for both modes. The output of the input source will go to the analog pin in ESP32 Feather regulated by a potentiometer, and the ESP32 Feather is the processor that we apply. The LM317 is the voltage regulator with an input of 5V and an output of 3.3V. Since we have both 3.3V and 5V devices, 74AHCT125 is a chip to balance them.

![sch](https://user-images.githubusercontent.com/45375517/168691549-a256bb45-1915-4e87-b1a1-149e5e9d9658.png)

## Version 1.2 PCB
Version 1.2 PCB is the official designed PCB for the AudioLux Project team. It is the key part of the circuit integration. Generally, PCB manufacturers need the compressed CAMOputs of the PCB layout to be uploaded onto their website. Below, there are some step-by-step stages to follow for ordering one set of Version 1.2 PCB from the PCB manufacturer online.

### Step 1: Open the "Vesrion1.2.brd" file from the downloaded Eagle CAD and click the "CAM Processor"

![d1](https://user-images.githubusercontent.com/45375517/168647243-0548a7ce-07d1-424b-ac78-7e62304d7b32.png)

### Step 2:  Open the CAM Process, and click the "Process Job" directly

![d2](https://user-images.githubusercontent.com/45375517/168676879-b924001a-e612-4378-9015-f17d00d04457.png)

### Step 3: Generate a folder for storing the CAMOutputs file

![d3](https://user-images.githubusercontent.com/45375517/168649347-7a68a9b7-b1eb-415a-a9d5-266445cfa3fc.png)

### Step 4: Compress the target folder and be ready to visit the PCB manufacturer's website

![d4](https://user-images.githubusercontent.com/45375517/168650486-0ecb65eb-8b97-4cbe-bbf6-d4ad1718dcec.png)

### Step 5: Visit the OSUPARK PCB manufacturer's website and click "Browse for files" to upload the zip file

![d5](https://user-images.githubusercontent.com/45375517/168688306-3c20ab56-cafa-41c9-b772-c48947489d54.png)

### Step 6: Check the design and order by clicking the continue

![d6](https://user-images.githubusercontent.com/45375517/168678973-0f817f41-e5de-4abd-b295-f76f79727222.png)


## Parts Necessary List For Assemble One Artifact 
1. ESP32 Feather --> MS1
2. MAX4466 --> J5
3. 74AHCT125 --> U1
4. STX-3120-5B(3.50mm Headphone Phone Jack Stereo) --> J1,J6 
5. PDB182-K430K-104A(100k Ohm Gang Logarithmic Panel Mount Potentiometer) --> R1
6. DC Barrel Power Jack/Connector --> J4
7. MakerSpot 6mm 2 Pin Panel PCB Momentary Tactile Tact Push Button Switch Through Hole Breadboard(Button) --> J3
8. LM317MABTG --> IC2
9. Four 10kohms Resistors
10. One 1kohms Resistor
11. One 220ohms Resistor
12. One 2.2kohms Resistor
13. Three 100nf Non-polarized Capacitors
14. One 0.1uf Polarized Capacitor
15. One 1uf Polarized Capacitor
16. One 1000uf Polarized Capacitor

**Annotation: J1 and J6 are the same parts**

# Soldering Tutorial

After you finish the electronic components preparation stage, we can move on and start to solder. This section shows you how to solder the PCB, the basis, and the completed artifact.


## Board Top

For Version 1.2, the PCB was added with more silkscreen onto it. The silkscreen includes labels and corresponding values, which is a great source to follow when you are soldering. For our design, the resistor does not have direction, so you don't need to care about that. Remember one thing is that C1, C2, and C4 are non-polarized capacitors, while C3, C5, and C6 are polarized. 

**Annotation: there is a dot shape silkscreen on the top-left corner of indicates the pin 1**

![dd1](https://user-images.githubusercontent.com/45375517/168684280-08c58fc5-ba00-44ca-bc0c-c45db6004b25.png)

## Board Bottom

Generally, the top layer is designed for placing the parts. For our design, we don't place parts on the bottom layer. The benefit of placing parts on a single layer will be convenient for the enclosure design. Here are some suggestions for utilizing the bottom layer. The bottom layer includes many coopers which can be used for soldering or strengthening the soldering. 

![dd2](https://user-images.githubusercontent.com/45375517/168684931-a7df8afb-7f2a-4a4c-bfea-97740d941b07.png)

## Artifact

The picture below shows the artifact. After you finish the soldering process, you are free to compare with the artifact. During the soldering, it is also a good macro reference that is able to verify the direction of interfaces.

![art](https://user-images.githubusercontent.com/45375517/168689416-59409c87-d02c-4a94-813b-52ef2a816b56.jpg)


**You are done!**


**Start to test it!**

