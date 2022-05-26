## Introduction

On this page, you will find all the necessary resources and information that will enable you to run the Island Rush frontend app and SMCE-gd emulator sketch to experience the mystery if an island adventure. This page would help you to solve all your questions regarding the installation of each and every software needed to start exploring and we will try to reference other relevant libraries and dependencies to expand the resources further.
## 1. Install SMCE-gd Emulator ([ItJustWorkTM](https://github.com/ItJustWorksTM/smce-gd/wiki/Windows-setup))

### Step 1.1: Get a package Manager

Recommendation is to use Homebrew as a package Manager

Homebrew can be installed by invoking the following command on the Terminal app

bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
Now you can install the dependencies.

### Step 1.2: Install Dependencies

Use the following commands in the Terminal app

brew install --cask cmake

brew install arduino-cli

brew install openssl # Uncomment this one if your Apple-provided LibreSSL fails to work with SMCE

### Step 1.3: Install a C++ compiler

If you have not any C++ compiler installed, we recomment you to install AppleClang as it is the default compiler by CMake. You can install AppleClang, by invoking the following command in a Terminal:

xcode-select --install
Note: The software is no longer available for macOS Catalina or earlier. So you should instead download the latest stable (non-beta) package from the Apple Developer Downloads page .

### Step 1.4: Install SMCE-Godot

Once done, go to SMCE-gd emulator's [releases page](https://github.com/ItJustWorksTM/smce-gd/releases), and download the latest .dmg installer. Run it, disregarding the security warning, and drag and drop the SMCE-Godot app into the Applications folder.

## 2. Get terrain mod and car model

[All the instructions on Modding](https://github.com/DIT113-V22/group-08/wiki/Modding-Instructions)

## 3. Install IslandRush Front End App

To install the latest version of the IslandRush app, go on our [Releases](https://github.com/DIT113-V22/group-08/releases) page, and download the latest .dmg. Then open it disregarding the Gatekeeper warning, finally, drag and drop the IslandRush app into the Applications folder. If your mac still does not allow you to open the app, check the guides to safely open apps on Mac .

## 4. Get Arduino Sketch File

To get the latest version of the IslanRush sketch to run on the SMCE-gd, please visit our Releases page. Arduino sketch will be listed as one of the release assets and named like "IslandRush_vx.x.x-sketch.zip" with reference to the current release version. After you download and save the zip file into your computer, please extract it so that you have the "IslandRush/IslandRush.ino" structure intact.

From the SMCE-gd emulator, you can navigate the above folder you have extracted and select ino sketch file to compile. That's it.

## 5. Install MQTT

MQTT protocol enables bi-directional communication between the SmartRover emulator and the Frontend app so that you can receive telemetry data and camera stream and send driving commands from the control pad or console terminal. For the best performance, it is recommended to install a local MQTT broker on your computer and configure both the emulator and the frontend to connect to "localhost". 

### Option 1. Install or choose an online MQTT broker

List of Servers and brokers at [https://mqtt.org/software/](https://mqtt.org/software/).

### Option 2. Install Mosquitto local broker

We have used and tested with a local installation of the open-source [Mosquitto Broker](https://www.mosquitto.org).

[Instructions to install Mosquitto Broker on MacOS](https://github.com/DIT113-V22/group-08/wiki/Instructions-to-install-Mosquitto-broker-in-macOS)

