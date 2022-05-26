## Introduction

On this page, you will find all the necessary resources and information that will enable you to run the Island Rush frontend app and SMCE-gd emulator sketch to experience the mystery if an island adventure. This page would help you to solve all your questions regarding the installation of each and every software needed to start exploring and we will try to reference other relevant libraries and dependencies to expand the resources further.
## 1. Install SMCE-gd Emulator ([ItJustWorkTM](https://github.com/ItJustWorksTM/smce-gd/wiki/Windows-setup))

### Step 1.1: Get a package Manager

[Recommendation is to use Chocolatey as a package Manager](https://community.chocolatey.org/courses/installation/installing?method=installing-chocolatey)

For installing the package manager and dependencies start by opening Power Shell in Administrative Mode.

### Step 1.2: Install Dependencies

Use the following commands in Power Shell as Administrator

choco install cmake -y --installargs 'ADD_CMAKE_TO_PATH=System'

choco install arduino-cli openssl -y

choco install visualstudio2019buildtools -y --package-parameters "--add Microsoft.VisualStudio.Workload.VCTools --includeRecommended --passive --locale en-US"

### Step 1.3: Install SMCE-Godot

Once done, go to SMCE-gd emulator's [releases page](https://github.com/ItJustWorksTM/smce-gd/releases), and download the latest `.msi` installer. Run it, disregarding SmartScreen security warning (see [this picture](https://openmindsoftware.org/wp-content/uploads/smartscreen-1024x484.png) if you do not know how to ignore SmartScreen once).

### Step 1.4: Get terrain mod and cars models

[All the instructions on Modding](https://github.com/DIT113-V22/group-08/wiki/Modding-Instructions)

## 2. Install IslandRush Front End App

To install the latest version of the IslandRush app, go on our Releases page. From here click the latest release and then download the latest .exe installer file. Then to install, double click the file. Windows will then display the standard warning message, choose More Info and then click Run Anyway. The App is then installed in the User directory. Now to run the App, just double-click the IslandRush icon.

## 3. Get Arduino Sketch Folers

To get the latest version of the IslanRush sketch to run on the SMCE-gd, please visit our [Releases](https://github.com/DIT113-V22/group-08/releases) page. Arduino sketch will be listed as one of the release assets and named like "IslandRush_vx.x.x-sketch.zip" with reference to the current release version. After you download and save the zip file into your computer, please extract it so that you have the "IslandRush/IslandRush.ino" structure intact.

From the SMCE-gd emulator, you can navigate the above folder you have extracted and select ino sketch file to compile. That's it.

## 4. Install MQTT

MQTT protocol enables bi-directional communication between the IslandRush emulator and the Frontend app so that you can receive telemetry data and camera stream and send driving commands from the control pad or console terminal. For the best performance, it is recommended to install a local MQTT broker on your computer and configure both the emulator and the frontend to connect to "localhost". 

### Option 1. Install or choose an online MQTT broker

List of Servers and brokers at [https://mqtt.org/software/](https://mqtt.org/software/).

### Option 2. Install Mosquitto local broker

We have used and tested with a local installation of the open-source [Mosquitto Broker](https://www.mosquitto.org).

[Instructions to install Mosquitto Broker on Windows](https://github.com/DIT113-V22/group-08/wiki/MQTT-broker-instructions)

