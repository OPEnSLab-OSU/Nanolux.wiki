# Introduction

The Web App served by the AudioLux is not part of the firmware executable. Instead, the web files are stored in a 'filesystem' that resides in a different area of the flash in the ESP32 and acts in a way that loosely resembles a hard disk. Creating this storage area and loading the app is separate from the regular compile/upload flow of the Arduino build. The procedure below shows how to install the required tools and upload the Web app to flash.


## Assumptions

This procedure assumes that the user is running Windows and the [Arduino IDE Setting Guide](https://github.com/OPEnSLab-OSU/Nanolux/wiki/Arduino-IDE-Setting-Guide) has been completed. 


## File System

The AudioLux firmware uses a LittleFS ESP33 library to access external storage (really just a memory partition in the on-chip flash). The Arduino IDE needs a plugin to upload files to this storage area. To install the plugin:

1. Download the [latest release of the plugin](https://github.com/lorol/arduino-esp32fs-plugin/releases).

2. Unzip the file.

3. You must copy `esp32fs.jar` to the `tool` directory of your Sketchbook location. To find your Sketchbook location, in the Arduino Ide go to Preferences:

      ![image](https://user-images.githubusercontent.com/6352296/205776739-b2f816ea-aa77-4516-9357-be0eb2d76ebf.png)

4. Ensure that the Sketchbook location has the path: `tools/ESP32FS/tool/`. For example, if the Sketchbook location is `<homedir>/Documents/Arduino`, 
then the path `<homedir>/Documents/Arduino/tools/ESP32FS/tool/` must exist. If it doesn't create all the required folders to complete it.

5. Copy  `esp32fs.jar` to `tools/ESP32FS/tool/`

      ![image](https://user-images.githubusercontent.com/6352296/205777484-4032974c-a442-4b1b-bec6-88188c09ea9f.png)

6. The plugin depends on an external executable, `mklittlefs.exe`, that is not included with the Arduino IDE. To get that program, download the [latest release](https://github.com/earlephilhower/mklittlefs/releases) (for Windows, get the `x86_64-w64-mingw32` variant).

7. Unzip the file and copy the executable to `<homedir>\AppData\Local\Arduino15\packages\esp32\hardware\esp32\1.0.6\tools`.

      ![image](https://user-images.githubusercontent.com/6352296/205778749-b81a7182-218b-4396-a3c2-9ab9fd2d4863.png)

8 Restart the Arduino IDE.


## Uploading files to the ESP32

Once the plugin is installed, there should be a new item in the `Tools` menu:

![image](https://user-images.githubusercontent.com/6352296/205780242-603a1177-22f8-4060-b5f1-ca14a3561a28.png)

The plugin expects a Sketch to be open and that a folder called `data` exists in the Sketch's directory.

![image](https://user-images.githubusercontent.com/6352296/205780169-731dca01-5d00-4666-bcc5-2430188ae9ca.png)

Whatever is in the data directory will be copied to the flash area designed as external storage.

To send files to the ESP32:

1. Copy the files and/or folders to the `data` directory. Then select `Tools->ESP32 Sketch Data Upload`.

2. In the dialog box that appears, make sure `LittleFS` is selected, and click `OK`.
    
      ![image](https://user-images.githubusercontent.com/6352296/205781672-e4225080-89a3-4da3-bd23-742b55f78f8f.png)


The plugin will initialize the storage area and upload the files.

![image](https://user-images.githubusercontent.com/6352296/205781981-0bcc6f6d-ec09-4399-8fb0-f404f7d7e107.png)




