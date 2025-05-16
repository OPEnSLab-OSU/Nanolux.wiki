## What is SD Loader?

SD Loader is a feature that allows the Nanolux web application to be deployed via a micro SD card.
This is ideal for a few reasons:

* It removes the project's Arduino IDE 1.8 dependency
* It allows MacOS users to deploy the web application
* It removes size constraints on the application, allowing for higher-quality assets

## How do I wire an SD card adapter?

Most AudioLux devices should have an SD card slot attached to the PCB already; however, adding an SD card slot is relatively simple. You can go about it one of two ways:

* Solder an existing SD to Micro SD adapter to pins on the ESP32
* Purchase a MicroSD SPI breakout board ([like this one from Adafruit](https://learn.adafruit.com/adafruit-microsd-spi-sdio/pinouts)) and solder pins as needed

The image below shows a pinout of a standard SD card, which is identical for MicroSD to SD adapters:

![SD Pinout](https://www.cactus-tech.com/wp-content/uploads/2019/03/SD-Card-Pinout.fw-46c2160b.png)

[Image Source](https://www.cactus-tech.com/resources/blog/details/sd-card-interface-overview/)

These pins should be attached to the following pins on the ESP32:

* D0 -> MISO (pin 19)
* VSS2 -> Ground
* CLK -> SCK (pin 5)
* VCC -> 3.3v
* VSS1 -> Ground
* DI -> MOSI (pin 18)
* CS -> IO21 (pin 21)

If you choose to purchase a breakout board, identify pins through supplied vendor documentation.

![Adafruit HUZZAH32 ESP32 Feather Pinout](https://cdn-learn.adafruit.com/assets/assets/000/111/179/original/wireless_Adafruit_HUZZAH32_ESP32_Feather_Pinout.png?1651089809)

[Image Source](https://learn.adafruit.com/adafruit-huzzah32-esp32-feather/pinouts)

## How do I enable and use SD Loader?

In the ESP32 codebase, navigate to webserver.h and ensure the macro SD_LOADER is uncommented.

Once that's done, compile the web app and clean it using the following commands:

`npm run build`

`npm run clean`

Copy all files from the "build" folder to the SD card's root directory. Then, insert the SD card into the slot connected to the Audiolux.

For more detailed steps for using SD loader, go here: [Uploading the Web App to the SD Card](https://github.com/OPEnSLab-OSU/Nanolux/wiki/The-Web-App#uploading-the-web-app-to-the-sd-card)