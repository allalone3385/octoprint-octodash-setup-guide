# OctoPrint and OctoDash Setup Guide

![Roberts Repair & 3D Printing Service](images/roberts-logo.png)

**Roberts Repair & 3D Printing Service**  
*"Where Creativity Never Ends"*  
[www.roberts-repair-service.net](https://www.roberts-repair-service.net)

---

## Table of Contents
1. [Introduction](#introduction)
2. [Prerequisites](#prerequisites)
3. [Installation Steps](#installation-steps)
4. [Configuration](#configuration)
5. [Troubleshooting](#troubleshooting)

## Introduction
This guide will walk you through the complete steps necessary to install and configure OctoPrint and OctoDash, on most machines.

### What is OctoPrint and why should you use it?

OctoPrint is free software for managing 3D printers remotely through a web browser.
OctoPrint is an open-source, web-based 3D printer management and control software.
It provides a user-friendly interface accessible through a web browser, allowing you to control and monitor your 3D printers remotely.
You can upload 3D models, start and pause prints, and view progress and status in real-time.
OctoPrint supports a wide range of 3D printers, making it compatible with various models and brands.
It offers a plugin system that allows you to extend its functionality and add new features to customize your printing experience.
It was developed with a focus on convenience and ease of use, OctoPrint has become a popular tool among 3D printing enthusiasts and professionals.

![OctoPrint and OctoDash](images/octoprint-octodash-logo.png)

## Prerequisites
- Raspberry Pi 3B (or above) or Orange Pi, as I have used both and they both work great.
- Good power supply to keep device from undervoltage or overvoltage which can cause failed prints 
- A wireless keyboard and mouse due to the first install and setup of the device
- Micro SD card (8GB or larger) ***This needs to be a good quality sd card***
- Basic knowledge of Linux commands, recommended but not required with this guide
- Another computer to access the system with stable internet and ssh connection status
- A printer compatible with OctoPrint

## Installation Steps

### 1. **Prepare & Download OctoPrint**  
   - Gather all the items listed above and place them on the workstation. 
   - Boot laptop or computer and make sure what wifi access you will be using for your connection to the printer and connect your device to it
   - Go online and download either Raspberry Pi Imager , BalenaEtcher , or Armbian Imager. So that you can install a OS onto your device
   - Alot of people just install octoprint and run it without a OS, but I've found it better to have a the OS in the background to make it easier for running and upgrading the device and running other programs with it. 
   - Insert your microsd card into the microsd card reader and place into a usb port on the laptop

### 2. **Prepare the SD Card**  

#### Raspberry Pi Imager Steps:

**Step 1 - Select Storage Device**
![Raspberry Pi Imager - Select Storage](images/rpi-imager-storage.png)
   - Choose your mass storage device (your microSD card reader) and click next

**Step 2 - Choose Operating System**
![Raspberry Pi Imager - Choose OS](images/rpi-imager-os.png)
   - Choose the most up to date Raspberry Pi OS (64-bit)

**Step 3 - Select Device**
![Raspberry Pi Imager - Select Device](images/rpi-imager-device.png)
   - Choose your Raspberry Pi device from the list

**Step 4 - Customization**
   - Enter your hostname - This is should be short and simple like make and model - ENDER3V2
   - Next will be your location, time zone, and keyboard layout
   - Next set your username and password, this is very important and needs to be remembered
   - Next choose and connect to the wifi you want your device on
   - Next enabled shh as this is needed and very important in setup and maintaining the device
   - Next setup raspberry pi connect, if using a raspberry pi
   - Make sure all information is correct and hit accept and/or next and wait. Let it verify that the information was written correctly

### 3. **Boot your Raspberry Pi**  
   - Now give it time to boot up and if able to place a screen on it via spi or hdmi
   - Download Angry IP Scanner and find your device via the hostname you made and get the IP Address for it
   - Now open a terminal window in windows by clicking start and typing "cmd" or by holding down windows icon button on keyboard and hitting R at the same time then typing "CMD"
   - Now in the terminal window type in `ssh username@ip address`  username is the username you created and ip address is what was found in the step above and hit enter
   - Now type in the password for the device that your created before wrinting the data to the microsd card
   - Now we are going to do some upgrades and system changes before we continue to prevent future issues.

#### System Updates and Preparation:
Continuing in the terminal window:

```bash
sudo apt-get update && sudo apt-get install git -y
```
This will update and upgrade all the directories and programs, it is necessary to have git installed. Enter your password and continue, this will take some time. Answer default answer to any questions and approve installs and space needed by Y.

Once it finishes type:
```bash
sudo reboot
```

Once it comes back up log back in with username and password. Then install Python dependencies:

```bash
sudo apt install python3-pip python3-dev python3-setuptools python3-venv git libyaml-dev build-essential
sudo apt-get install build-essential libjpeg62-turbo-dev imagemagick libv4l-dev cmake git -y libjpeg-dev
sudo apt install cmake
```

Now you can reboot if that is your thing or continue:
```bash
sudo reboot
```

Once all up and ready, create the OctoPrint directory:
```bash
cd ~
mkdir OctoPrint && cd OctoPrint
```

Now configure the virtual environment for octoprint:
```bash
python3 -m venv venv
source venv/bin/activate
sudo apt install python3-pip
```

Install python and setuptools:
```bash
sudo pip3 install --upgrade pip setuptools wheel
```

Finally, install OctoPrint. The '--no-cache-dir' makes sure your getting the most stable and up to date version of octoprint:
```bash
pip install --no-cache-dir octoprint
```

Now type:
```bash
octoprint serve
```

#### Configure Automatic Start of OctoPrint:
```bash
cd /etc/systemd/system/
sudo nano octoprint.service
```

Copy and paste the following into the new file (replace `USERNAME` with your actual username):

```
[Unit]
Description=The snappy web interface for your 3D printer
After=network-online.target
Wants=network-online.target

[Service]
Environment="LC_ALL=C.UTF-8"
Environment="LANG=C.UTF-8"
Type=exec
User=USERNAME
ExecStart=/home/USERNAME/OctoPrint/venv/bin/octoprint

[Install]
WantedBy=multi-user.target
```

Now enable everything:
```bash
sudo systemctl enable octoprint.service
```

### 4. **Access OctoPrint**  
   - Open a web browser and navigate to `http://octopi.local` or `https://ipaddress:5000`

### 5. **Follow the setup wizard**  
   - Complete the initial setup wizard to configure your instance.

### 6. **Install OctoDash**
   - This by far is the easiest because its been wrote into a script to allow you to just copy and paste the code and it does almost everything. 
   - Type the following command:
   ```bash
   bash <(wget -qO- https://github.com/UnchartedBull/OctoDash/raw/main/scripts/install.sh)
   ```
   - That is going to take awhile so go back to octoprint and make sure all plugins and everything is complete
   - Make sure in settings under API that only option there is check marked and saved so that octoprint can access the app
   - Now type and go into:
   ```bash
   sudo raspi-config
   ```
   - Find the option under user settings to enable pi console autologin

## Configuration
- Configure the connection to your 3D printer.
- Set up accounts and access permissions.
- Configure OctoDash to connect to your OctoPrint instance.

## Troubleshooting
- **Issue 1: The interface does not load**  
  Check your network connection and ensure the Raspberry Pi is powered on.
- **Issue 2: Printer not recognized**  
  Verify cable connections and check printer compatibility with OctoPrint.
- **Issue 3: OctoDash won't connect**  
  Verify your API key is correct in OctoPrint settings and that SSH is enabled.

## Conclusion
This document serves as a starting point for your OctoPrint and OctoDash installations. For more detailed information, refer to the official documentation.

---

## Support This Guide

If you found this guide helpful, consider supporting **Roberts Repair & 3D Printing Service**:

[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-FFDD00?style=for-the-badge&logo=buy-me-a-coffee&logoColor=black)](https://buymeacoffee.com/robertsrepairservice)

Visit us: [Roberts Repair & 3D Printing Service](https://www.roberts-repair-service.net)

*"Where Creativity Never Ends"*
