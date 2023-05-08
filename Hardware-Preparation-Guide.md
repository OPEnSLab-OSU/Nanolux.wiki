# Software requirement

Eagle CAD

Click this link to download: https://www.autodesk.com/products/eagle/free-download

# Electronic Components Preparation

## AudioLux Schematic

Here is the schematic for the AudioLux Project design. J5 is one source of audio input, "microphone input". J1(in) is another source of audio input, "audio cable input". They combine together and connect to the potentiometer to form a switching circuit. When the audio cable does not plug in, the microphone works by "MICOUTPS" to potentiometer via passing Left and right channels. After the audio cable plugin, it will dominate the input and shield the microphone. Potentiometers are able to adjust the volume output for both modes. The output of the input source will go to the analog pin in ESP32 Feather regulated by a potentiometer, and the ESP32 Feather is the processor that we apply. The LM317 is the voltage regulator with an input of 5V and an output of 3.3V. Since we have both 3.3V and 5V devices, 74AHCT125 is a chip to balance them.

![sch](https://user-images.githubusercontent.com/45375517/168691549-a256bb45-1915-4e87-b1a1-149e5e9d9658.png)

## Version 1.2 PCB
Version 1.2 PCB is the official designed PCB for the AudioLux Project team. It is the key part of the circuit integration. Generally, PCB manufacturers need the compressed CAMOputs of the PCB layout to be uploaded onto their website. Below, there are some step-by-step stages to follow for ordering one set of Version 1.2 PCB from the PCB manufacturer online.

---
> **Note**
> Before soldering any components, make sure to [read the section](#modifications-to-the-12-PCB-to-use-the-WiFi-radio) about modifications required to this PCB to enable use of the WiFi radio.
---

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

# Modifications to the 1.2 PCB to use the WiFi radio
In this version of the PCS  the AudioLux board uses pins A0 and A1 as inputs for the audio to be processed. These inputs belong to the ADC2 module of the ESP32. However, [ADC2 is used by the Wi-Fi module](https://www.espressif.com/sites/default/files/documentation/esp32_hardware_design_guidelines_en.pdf), so it is not available when WiFi is on.

![bw1](https://user-images.githubusercontent.com/6352296/236751052-ae00a081-94d4-4929-9c34-6ba3a380d1cc.png)

This means the PCB needs to be modified if we want to add Wi-Fi capabilities.  Pins A2-A4 are mapped to channels in the ADcC1 module and are free to use.  The modification is simple, but make sure to modify the board before soldering the ESP32 module.  All it takes is a couple of cuts on the top side, and two wires soldered on the bottom side.

Using an X-Acto knife or similar, cut the traces indicated by the arrows. All it takes is a very small cut. Closest to the solder pad is easier. Check with a continuity meter to make sure the path is broken. About 1/64" wide is enough. Be gentle, it takes very little effort.

![image](https://user-images.githubusercontent.com/6352296/236751585-1d9a608c-01c8-4118-8e50-aaf41d3f7b3c.png)

On the bottom solder wires as indicated by the red lines. In this case, it is easier to do this after the components have been soldered.

![image](https://user-images.githubusercontent.com/6352296/236751728-f0ea78ab-b7b2-495f-b21a-659da4d76118.png)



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

![10](https://user-images.githubusercontent.com/45375517/170315713-b81298be-8dc6-4684-8602-ffaf954ea01c.jpg)


**You are done!**


**Start to test it!**

