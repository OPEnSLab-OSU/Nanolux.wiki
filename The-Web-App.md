# AudioLux WebApp

The web app presents a graphical user interface allowing the configuration of the device. The application is served by a web server in the firmware. Once running, the application will communicate with the embedded server through an API.

The current state of the Web App looks like this:

![AudioLux Web App Settings Page](https://github.com/user-attachments/assets/e80e6f31-d3c0-472d-a1df-4e64f28f6444)

![AudioLux Web Advanced App Settings Page](https://github.com/user-attachments/assets/15b1fe2d-76bb-44d7-b4b3-88f0c9a8a8fe)

![AudioLux Web App Wifi Page](https://github.com/user-attachments/assets/524c063c-d2f2-4181-8f52-2f880f8bd67d)

Additionally, the Web App includes tooltips with brief descriptions tied to each label, and a pattern modal accessed through the "Help" button:

![AudioLux Web App Tooltip](https://github.com/user-attachments/assets/2407d57f-0ba5-487e-8c82-f58dad094e6b)

![AudioLux Web App Pattern Modal](https://github.com/user-attachments/assets/c1335ac6-ee42-4987-a60a-467967b7bfe2)


## Styling

The web app was stylized and formatted based on the following styling guide to ensure that the web app is accessible to a broad audience of users:

 
[Cymaspace Accessibility Style Guide 2025.pdf](https://github.com/user-attachments/files/20420837/Cymaspace.Accessibility.Style.Guide.2025.pdf)



## Architecture

The application is very simple and based on [Preact.js](https://preactjs.com/), a minified version of React. Even though it is very small, Preact.js provides all the main functionality of its big sibling. There is not enough complexity in the application to merit it being implemented in a MVVM or MVC pattern, so there is no model. Nonetheless, a modest effort is invested in providing some decoupling and modularization.

This is a high-level view of the current implementation:

![webapp breakdown](https://github.com/user-attachments/assets/0d963b15-a872-48d3-adab-40014a351759)

For a high-level view of the entire project, go here: [AudioLux High-Level View](https://lucid.app/lucidspark/6134d4ff-84e1-4902-91ae-1eaeac36381b/edit?viewport_loc=-3066%2C-1262%2C8788%2C4508%2C0_0&invitationId=inv_127be555-972b-43b0-a817-1c37f2240c82) (an account is needed to view the chart).

>Coloring Legend:
>
>BLUE: An end-user interactable component of the project.
>
>PURPLE: A web app subdirectory.
>
>GREEN: A specific file or related group of files (related .js and .css files in the frontend or .h and .cpp files in the backend).
>
>ORANGE: A labeled category showing the breakdown of a specific file.
>
>YELLOW: Groups of related functions (mostly API endpoints) with a description to connect the web app and device firmware.


## Deploying the Web App

To get started, you will need node and npm installed in your system. Currently, the deployment process is based on Node.js version 14.17.1 and npm version 6.14.13. If you don't have node in your system consult the [official installing guide](https://docs.npmjs.com/downloading-and-installing-node-js-and-npm). It is highly suggested that you use a node version manager like [nvm](https://github.com/creationix/nvm) (or [nvm-windows](https://github.com/coreybutler/nvm-windows)). Check the [install guide](https://www.freecodecamp.org/news/node-version-manager-nvm-install-guide/) for more information.

Once you have node and npm in your system, clone the repo, go to the `WebApp` folder and use the CLI commands below to install, build, run and test the application.


### CLI Commands

```bash
# install dependencies
npm install

# serve with hot reload at localhost:8080
npm run dev

# build for production with minification
npm run build

# WINDOWS ONLY: remove unnecessary files from the production build
npm run clean

# test the production build locally
npm run serve

# run tests with jest and enzyme
npm run test

# run static tests on source code with babel and jsx-a11y
npm run lint

# run tests on live app with lighthouse
npm run lhci:collect
npm run lhci:assert
```

For a detailed explanation of how CLI commands work, check out the [CLI Readme](https://github.com/developit/preact-cli/blob/master/README.md).

For more details on testing the web app check [Testing the Web App](#testing-the-web-app)

## Setting up the SD card

The Web App is separate from the firmware that runs on the AudioLux device. Instead, once the Web App is built, the files are stored on an SD card that the AudioLux device accesses to serve the Web App.

To set up the SD card, first connect your SD card to a computer using a USB card reader. The SD card should show up in your device's file management application (File Explorer if using Windows or Finder if using MacOS), as seen below:

![SD card audiolux](https://github.com/user-attachments/assets/88858d11-c0f7-458f-a33d-c7fb94c91ddd)

Ensure that the SD card is formatted as FAT32 by right-clicking on the SD card in your file system and selecting `format...`. If the dropdown below `File system` does not already show FAT32, select the dropdown, select FAT32, and then click on start to reformat the SD card. Your SD card format should look similar to the image below:

![SD formatting audiolux](https://github.com/user-attachments/assets/397063ac-668e-4448-ab09-fa135d810589)

>NOTE: SD cards with a capacity over 32GB are formatted as exFAT and may not have FAT32 listed for formatting, thus may be incompatible with the ESP32 microcontroller on the AudioLux device. Additionally, formatting the SD card will remove all files from the SD card, so upload the Web App files to the card after it has been formatted correctly.

Once the SD card is found in your file system and formatted correctly, the Web App files can be built and uploaded to the SD card by following the steps in [Uploading the Web App to the SD card](#uploading-the-web-app-to-the-sd-card).


## Uploading the Web App to the SD card

Before the Web App can be built for deployment, all of the dependencies related to the Web App have to first be installed. This is done by directing your CLI to the `WebApp` directory inside of the Nanolux repository (in other words `[path_to_your_cloned_repo]/Nanolux/WebApp`) and then using the `npm install` command mentioned above.

The Web App can then be built for deployment using the `npm run build` command. Once done, the app files will be in a `build` directory in the `WebApp` folder. The following files and folders must be copied from the `build` directory to the root directory of the SD card:

 - The `assets` folder and its contents.
 - All of the `.html`, `.js`, and `.json` files.
 - All of the `.css` files.

IMPORTANT: Building the Web App will also create `map` files and an `ssr-build` folder inside of the `build` directory. When copying the files to the SD card:

**Do _NOT_ copy the `map` files.**

**Do _NOT_ copy the `ssr-build` folder.**

If using Windows, these can be removed from the `build` directory with the `npm run clean` command, as mentioned above.

>NOTE: Replacing the contents of the SD card will delete any state saved to the card. In other words, all settings will revert to defaults and the device will lose any local network configuration it might have saved.

When done correctly, the SD card file system should look similar to this:

![SD card done](https://github.com/user-attachments/assets/b6a30496-6f3f-4ccb-b97a-e912fbf57230)

Once the Web App files have been properly uploaded, the SD card can be ejected from your computer and inserted into the SD card slot on your AudioLux device.

By following these steps, you can successfully setup the SD card, build the AudioLux Web App, upload the Web App's files to the SD card, and deploy it with the device. To connect to the Web App, follow the steps in [Using the AudioLux Device](https://github.com/OPEnSLab-OSU/Nanolux#using-the-audiolux-device).


## Testing the Web App

CLI scripts for testing the Web App should be used after any modifications are made within the `WebApp` directory of the AudioLux project. Here is a general breakdown of each testing script:

`npm run test`: Utilizes jest and enzyme in the `tests` suite to ensure:

 - The Header component is rendered with the correct 'AudioLux' text and appropriate number of nav items (2).
 - The NumericSlider component is rendered with the correct number of input items (2).

<br>

`npm run lint`: Utilizes Babel and jsx-a11y with the `.babelrc` and `.eslintrc.cjs` config files to statically test .js files and ensure that a11y best practices are implemented (e.g. form labels, ARIA attributes, keyboard and click handlers, valid roles, etc.).

>For more information on a11y compliance, please visit: [a11yproject](https://www.a11yproject.com/checklist/).

<br>

`npm run lhci:collect`: Utilizes Lighthouse with the `.lighthouserc.js` config file to build and serve the production bundle, then run headless Lighthouse audits against the Web App's URLs (/ and /wifi). Audit results are saved in a local `/WebApp/.lighthouseci/` directory. To view the results, double-click on an .html file inside the `.lighthouseci` directory to open it in your default browswer (or right-click -> Open with -> choose an app).

`npm run lhci:assert`: Lighthouse runs audits for performance, accessibility, best practices, and search engine optimization. This test is set up similarly to `npm run lhci:collect`; however, instead of storing all of the audit results in .html files, it simply asserts that the accessibility score is passing (≥90%) for each of the Web App's URLs.

<br>

>NOTE: As Lighthouse was developed by Google, it's required to have Google Chrome installed and open when using either `lhci:collect` or `lhci:assert`, otherwise the tests fail to execute properly.

<br>

>**NOTE: `npm run lint`, `npm run lhci:collect` and `npm run lhci:assert` are integrated into GitHub Actions. Whenever a commit or PR in the main repository modifies anything under the `WebApp/` directory, those tests automatically run to make sure the web app doesn’t break.**

<br>

>**NOTE: As of June 2025, `npm run lint` shows 10 warnings. These 10 issues are non-breaking, but should be fixed:**
>
>Nanolux\WebApp\src\components\config_drop_down\index.js\
>&nbsp;&nbsp;&nbsp;&nbsp;57:8  warning  React Hook useEffect has missing dependencies: 'configs', 'current', 'structureRef', and 'update'. Either include them or remove the dependency array. If 'update' changes too often, find the parent component that defines it and wrap that definition in useCallback  react-hooks/exhaustive-deps
>
>
>Nanolux\WebApp\src\components\numeric_slider\index.js\
>&nbsp;&nbsp;&nbsp;&nbsp;45:8  warning  React Hook useEffect has missing dependencies: 'current', 'max', 'min', 'structure_ref', and 'update'. Either include them or remove the dependency array. If 'update' changes too often, find the parent component that defines it and wrap that definition in useCallback  react-hooks/exhaustive-deps
>
>
>Nanolux\WebApp\src\components\pattern_settings\index.js\
>&nbsp;&nbsp;&nbsp;&nbsp;58:8  warning  React Hook useEffect has a missing dependency: 'num'. Either include it or remove the dependency array  react-hooks/exhaustive-deps
>
>
>Nanolux\WebApp\src\components\save_entry\index.js\
>&nbsp;&nbsp;&nbsp;&nbsp;23:3  warning  Unexpected var, use let or const instead  no-var
>
>
>Nanolux\WebApp\src\components\strip_settings\index.js\
>&nbsp;&nbsp;&nbsp;&nbsp;130:3   warning  Unexpected var, use let or const instead  no-var\
>&nbsp;&nbsp;&nbsp;&nbsp;131:7   warning  Unexpected var, use let or const instead  no-var\
>&nbsp;&nbsp;&nbsp;&nbsp;203:13  warning  Unnecessary 'else' after 'return'         no-else-return
>
>
>Nanolux\WebApp\src\components\wifi_selector\index.js\
>&nbsp;&nbsp;&nbsp;&nbsp;43:8  warning  React Hook useEffect has a missing dependency: 'getWifiInfo'. Either include it or remove the dependency array  react-hooks/exhaustive-deps
>
>
>Nanolux\WebApp\src\routes\wifi\index.js\
>&nbsp;&nbsp;&nbsp;&nbsp;81:8  warning  React Hook useEffect has a missing dependency: 'loadHostname'. Either include it or remove the dependency array  react-hooks/exhaustive-deps


>**Additionally, the results from `lhci:collect` are as follows:**
>
>**Settings page:**
>Performance=87, Accessibility=100, Best Practices=79, SEO=91.
>
>**WiFi page:**
>Performance=100, Accessibility=100, Best Practices=79, SEO=91.
>
>**Any currently failing audits are non-breaking; however, should also be fixed to ensure the highest quality performance, accessibility, best practices, and search engine optimization.**

