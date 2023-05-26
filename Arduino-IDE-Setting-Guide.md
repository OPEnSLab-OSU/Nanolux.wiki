# The Arduino setup guide
To program the Arduino, you need to install the Arduino Integrated Development Environment (IDE) on your computer.

To install the IDE on your computer, you must first download it from arduino.cc. Then, you will follow the installation process that depends on the operating system that is running on your computer.

The only requirement is that you have a Java runtime environment already installed. This is usually not a problem on Windows and Mac computers.

## Download the software
To download the IDE for your operating system, 
go to https://www.arduino.cc/en/Main/Software.

<img width="949" alt="Screen Shot 2022-05-09 at 15 56 21" src="https://user-images.githubusercontent.com/46466611/167511809-1b24648d-1f92-4a2d-988e-ba86803504f9.png">.

On the download page, scroll to find the latest available version, and click on the download file link that matches your operating system. For Windows, I prefer the ZIP file option. NOTE: Arduino 2.x does not seem to work well with some of the libraries used. So stick to the latest 1.x release. 

Allow some time for the download to complete. Then, look for the installation file in your download folder, “~/Downloads” for the Mac and “Downloads” on Windows. Or the specific location that you set on your computer.

## How to install the Arduino IDE on Mac OS X
To do the installation on the Mac, double-click on the installation archive file to have it extracted. The location of the Arduino file usually in the Downloads folder.

When the extraction completes, you will have a new file, which is the actual IDE. All you have to do then is to move it into your Applications folder.

<img width="264" alt="Screen Shot 2022-05-09 at 16 10 07" src="https://user-images.githubusercontent.com/46466611/167513020-d5c231b7-2c06-4868-9bc6-3f4f54f5a241.png">

To start the IDE, double-click on the Arduino icon inside the Applications folder. You can also add the icon in the docker bar.

## How to install the Arduino IDE on Windows
On Windows, start by double-clicking on the installation file. Be ready for a long series of confirmation dialogue boxes. In all of them, it is safe to accept the defaults.

Usually, a pop-up will ask you for permission to run the program and click on Yes to continue.

In general, no specific requirements during Arduino installation. So just click the next button for installation.

You may be asked to install device drivers a couple of times. Click on “Install” to accept the installation.

After the installation, you can start the Arduino IDE, just like any other Windows program. If you accepted the default installation options, then you should be able to find the Arduino shortcut on the desktop. If you cannot find the icon on the desktop, click the WINDOWS button on your keyboard, find the Arduino folder, and one-click the icon.

Otherwise, double-click on the shortcut on the desktop to start the IDE.


### Awesome. Now that you have installed the Arduino IDE, you can use it to upload your first sketch.

## Create and upload your first little program
Start the Arduino IDE. A few seconds later, you should see a new IDE window with a blank sketch. It will look like the example below (Mac OS and Windows are the same interfaces, but the status styles are different.):
<img width="503" alt="Screen Shot 2022-05-09 at 16 14 18" src="https://user-images.githubusercontent.com/46466611/167513371-e8a0e226-6bd3-44de-a496-be519414c89c.png">

Continue to connect your Arduino to your computer via the USB cable. When connected, the power LED on the Arduino should light up. (Tips: Your MicroUSB cable should be newer otherwise the port cannot recognize the cable and cannot upload via USB.)

### Should have a pic there

After plugging in the USB, go back to the Arduino IDE and load one of the examples. On both Windows 10 and Mac OS, you can do this by clicking on >File >Examples >01.Basics >Blink.

<img width="895" alt="Screen Shot 2022-05-09 at 16 21 13" src="https://user-images.githubusercontent.com/46466611/167513963-a6dabc96-cd2f-4642-992f-43053cef18af.png">

Blink's sketches will appear. Now, all you need to know is that this little program will make the LED on the Arduino Uno blink once every second. This LED is located right next to the MicroUSB port.

<img width="792" alt="Screen Shot 2022-05-09 at 16 22 01" src="https://user-images.githubusercontent.com/46466611/167514035-c435ce9c-1fac-4d2e-855c-04300e6070c2.png">

Before you upload this .ino to your board, you need to select the board model because the different boards will have different models, you have to change the LED pin name if needed.

In general, we use the ESP32 for Audiolux, so first, you should download the ESP32 board into your Arduino IDE.  

NOTE: when using the serial monitor, make sure to set it to 115200 baud.

## Installing ESP32 Add-on in Arduino IDE

To add ESP32 Board in your Arduino IDE, >Arduino >Preferences (Mac OS), >File >Preferences (WINDOWS):

Put these URL in the Additional Boards Manager URLs-
https://dl.espressif.com/dl/package_esp32_index.json
https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json

<img width="801" alt="Screen Shot 2022-05-09 at 16 30 03" src="https://user-images.githubusercontent.com/46466611/167514779-23a192a1-e816-4338-9661-7effe4d2d483.png">

Then click OK for the saved setting.

Then go to the Boards Manager. Go to >Tools >Board >Boards Manager

Go to the search bar and type ESP32 then install ESP32 by Espressif Systems

Wait a few seconds then you've installed it

Go back to the Boards Manager to find the Adafruit ESP32 Feather, then set other parts using this picture.

<img width="787" alt="Screen Shot 2022-05-31 at 14 39 14" src="https://user-images.githubusercontent.com/46466611/171288958-f85b1a62-44a0-4582-a21d-761c8b0a5184.png">

Select the port for your local environment to run the Arduino file.

<img width="549" alt="Screen Shot 2022-05-09 at 16 34 42" src="https://user-images.githubusercontent.com/46466611/167515081-65d23ac1-22db-473f-a868-bf6bbcb551ad.png">
 
Next, go to the Manage Libraries, search Arduinofft and then install the latest version.

<img width="802" alt="Screen Shot 2022-05-31 at 14 47 39" src="https://user-images.githubusercontent.com/46466611/171298855-75190269-ffd1-42ea-be91-da89a971037c.png">

## Installing The Web Server Requirements

The firmware runs an embedded Web Server. This server depends on the following two libraries:

 - [ESPAsyncWebServer](https://github.com/me-no-dev/ESPAsyncWebServer) ([Download Zip File](https://github.com/me-no-dev/ESPAsyncWebServer/archive/refs/heads/master.zip))
 - [ESPAsyncTCP](https://github.com/me-no-dev/AsyncTCP) ([Download Zip File](https://github.com/me-no-dev/AsyncTCP/archive/refs/heads/master.zip))

To install these libraries, download their zip files. For each of the files:
1. Decompress it.
2. Go inside the folder. There will be another folder with the same name.
3. Copy the internal folder to `libraries` folder of the Arduino IDE Sketchbook location. The location can be found in the IDE preferences.

![image](https://github.com/OPEnSLab-OSU/Nanolux/assets/6352296/8d5cc333-9fd8-4618-a8e5-38993d2a8c8c)

Two other libraries can be installed using the Library Manager (Tools->Manage Libraries):
 - ArduinoJson 6.20.1
 - LittleFS_ESP32 1.0.6

Check also the page on the Web App.


### After the setting is done, now you can upload your blink file to your board and see the board is blinking to you.
### Also, you can compile and upload the Nanolux.ino to your board for testing.