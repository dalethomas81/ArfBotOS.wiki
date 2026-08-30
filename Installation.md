# Electrical Installation
Electrical installation will depend on which robot you are using. I will include detailed instructions for the AR4 from [Annin Robotics](https://www.anninrobotics.com/) as it is the robot that was used to develop ArfBotOS. Refer to the AR4 integration documentation located [here](https://github.com/dalethomas81/ArfBotOS/blob/main/Robots/AR4/README.MD). As other robots are integrated with ArfBotOS, instructions will be added for them as well. Do you have a suggestion for the next robot?  

## EtherCAT
To communicate with all devices (I/O and Robot) we are using EtherCAT communication. To facilitate this on the AR4, we are using the [EVB-LAN9252-SPI](https://www.microchip.com/en-us/development-tool/EVB-LAN9252-SPI) development board from Microchip. You can purchase this directly from Microchip for $79.00 USD.

This board using SPI to communicate to the Teensy microcontroller. For this, we will need to use SPI pins `10, 11, 12, and 13` on the Teensy and move some of the stock AR4 wiring to other GPIO.   

For digital input and output, there are two options. The first option is using industrial IO cards from Beckhoff. A EK1100 EtherCAT Coupler, a EL1809 16 Channel 24v Input, and a EL2809 16 Channel 24v Output.  

The second option is using a Teensy controller and EVB-LAN9252-SPI EtherCAT Slave. For this option, you will need to flash firmware on both the Teensy and the EVB-LAN9252-SPI.  

The PLC is programmed to recognize which IO is enabled in the device tree and automatically map that according to the table below.  

Before downloading the code to the PLC, Right-click on the IO and enable the one which you wish to use and disable the other one. _TODO: this will be automated in the future using Python_.  
<img src="https://github.com/dalethomas81/ArfBotOS/blob/main/Resources/images/readme/IoOption.png" alt="menu" width="600"/>

## I/O Mapping
There are 16 total digital inputs and 16 total digital outputs. These are mapped to the I/O devices according to which option is chosen (IoOption1 or IoOption2) as follows:  

| input | IoOption1 | IoOption2 |      | output | IoOption1 | IoOption2 |
| ----- | -------- | -------- | ---- | ------ | -------- | -------- |
| 0 | EL1809 0 | Teensy 0 | | 0 | EL2809 0 | Teensy 23 |
| 1 | EL1809 1 | Teensy 1 | | 1 | EL2809 1 | Teensy 22 |
| 2 | EL1809 2 | Teensy 2 | | 2 | EL2809 2 | Teensy 21 |
| 3 | EL1809 3 | Teensy 3 | | 3 | EL2809 3 | Teensy 20 |
| 4 | EL1809 4 | Teensy 4 | | 4 | EL2809 4 | Teensy 19 |
| 5 | EL1809 5 | Teensy 5 | | 5 | EL2809 5 | Teensy 18 |
| 6 | EL1809 6 | Teensy 6 | | 6 | EL2809 6 | Teensy 16 |
| 7 | EL1809 7 | Teensy 7 | | 7 | EL2809 7 | Teensy 15 |
| 8 | EL1809 8 | Teensy 8 | | 8 | EL2809 8 | Teensy 14 |
| 9 | EL1809 9 | Teensy 9 | | 9 | EL2809 9 | Teensy 41 |
| 10 | EL1809 10 | Teensy 24 | | 10 | EL2809 10 | Teensy 40 |
| 11 | EL1809 11 | Teensy 25 | | 11 | EL2809 11 | Teensy 39 |
| 12 | EL1809 12 | Teensy 26 | | 12 | EL2809 12 | Teensy 38 |
| 13 | EL1809 13 | Teensy 27 | | 13 | EL2809 13 | Teensy 37 |
| 14 | EL1809 14 | Teensy 28 | | 14 | EL2809 14 | Teensy 36 |
| 15 | EL1809 15 | Teensy 29 | | 15 | EL2809 15 | Teensy 35 |

## Camera
_note: ArfBot vision can run on a dedicated Raspberry Pi. This is recommended for performance reasons. If this option is chosen, this step can be performed on the Raspberry Pi dedicated for vision._  

For the vision system, we will use the Arducam and OpenCV Python libraries. 

For this, we will need the following components:  
- Arducam for Raspberry Pi HQ Camera 12.3MP IMX477
- Arducam CSI to HDMI Adapter Board
- Arducam CS-Mount Lens Kit
- HDMI cable long enough to reach from the Raspberry to the camera

# Software Installation

Use a **Raspberry Pi 4 (4 GB or greater)** or **Raspberry Pi 5** with **Raspberry Pi OS Lite (64-bit)**.

Do this in order:

1. [Image the Raspberry Pi](#1-image-the-raspberry-pi)
2. [Install the CODESYS runtime](#2-install-the-codesys-runtime)
3. [Download the CODESYS application](#3-download-the-codesys-application)
4. [Run the install script](#4-run-the-install-script)

If you are setting up a dedicated vision Pi (no CODESYS), only do step 1 and then run the installer with `--vision-only`.

## 1. Image the Raspberry Pi

#### Needed:
- development pc running Windows
- Raspberry Pi 4 (4 GB or greater) or Raspberry Pi 5
- 16gb micro sd card or larger (smaller makes backups easier)
- sd card to usb adapter (or other solution for connecting sd card to pc)

### Imaging the Disk:
1. install/open Raspberry Pi imager. https://www.Raspberrypi.com/software/
2. insert sd card into dev pc
3. choose Raspberry Pi device from dropdown
4. choose **Raspberry Pi OS Lite (64-bit)** from the operating system dropdown.
5. choose storage (sd card you inserted earlier)
6. press `ctrl + shift + x` to open advanced settings (depending on the version of Raspberry Pi imager you may get to this by choosing next and 'edit settings' from the prompt)
7. on the GENERAL tab set the hostname to 'ArfBot' (recommended but not required).
8. set username and password of the default user (recommend 'ArfBot' for username) _Note: remember this password as you will need it many times in the future!_.
9. set the SSID and password of your wifi network.
10. on the SERVICES tab select 'Enable SSH' and 'Use password authentication' (this will allow connecting remotely to ArfBotOS via command line).
11. click SAVE (then YES if you were prompted to apply OS customization settings).
12. follow the remaining prompts to start writing to the disk. this will take a bit of time.

### Booting Up and Connecting SSH
1. insert sd card into Raspberry Pi and power it up. if the settings entered in the Raspberry Pi imager are correct, the pi should connect to your wifi already. if not begin troubleshooting there.
2. open up a command prompt on your development pc and type `ssh ArfBot@ArfBot.local`. _Note: the format is `ssh user@host`. if there are issues here, you may need to use the ip address of your pi like `ssh user@192.168.1.1`._
3. after the security prompt and entering your password, you should be connected.

### Backing Up The SD Card
Optional. Easier to do after the Pi is fully working.

1. plug a new sd card into pi. (make sure card is identical size and brand or make it larger if different brand)
2. run this command: `sudo dd bs=4M if=/dev/mmcblk0 of=/dev/sda` to copy all contents from the source SD card to the target.
3. it will take a long time. just wait. will see activity lights on pi.
4. boot with new card to test if the copy was successful.

#### references:
- https://Raspberrystreet.com/learn/how-to-backup-Raspberrypi-sdcard

You can install CODESYS on Windows while the Pi is imaging. You will need it for the next step.

## 2. Install the CODESYS runtime

### CODESYS Development Environment
1. download CODESYS dev environment 64-bit 3.5.20.3 from the [CODESYS](https://us.store.codesys.com/codesys.html) store and install it.
2. from the Start menu of Windows open the CODESYS Installer and import the configuration located here `ArfBotOS/Codesys/ArfBot.installation-config` to install all of the required CODESYS software for ArfBot.

### Visualization Style
The HMI uses a custom dark style (`ArfBot Night`). It is not bundled inside `ArfBot.project` — each development PC needs it installed in the Visualization Style Repository before you open the project. WebVisu users do not need this step; the style is compiled into the download.

1. from the Tools menu choose Visualization Style Repository.
2. click Install and select `ArfBotOS/Codesys/VisualizationStyles/ArfBot Night/ArfBot Night.visustyle.xml`.
3. confirm `ArfBot Night, 1.0.0.0 (ArfBotOS)` appears in the list and close the dialog.

If the style is missing, the project still opens and the HMI still loads, but the editor falls back to the default Flat style and named colors (`Success`, `Danger`, `Accent`) will not resolve.

### CODESYS Libraries
1. open the Library Manager from the Devices tree.
2. click on Download Missing Libraries in the top of the window and follow the prompts until all libraries are installed. (note: if there is no button for downloading missing libraries, you may first need to download missing description files for devices in the device tree. do this by right-clicking the devices with question marks and selecting `download missing device description`)
3. open Device Repository from the Tools menu.
4. click on the Install button and choose all of the files located in `Resources/Device Description Files`.

### Update Raspberry Pi
Once SSH is working and CODESYS is installed on Windows:

1. open the CODESYS dev environment and from the Tools menu choose Update Raspberry Pi.
2. from the Raspberry Pi panel enter the username and password of the user you created when you imaged the Raspberry Pi.
3. enter the ip address of your Raspberry Pi.
4. select Install to install the CODESYS runtime onto the Raspberry Pi.
5. when prompted, choose **Raspberry Pi 64 SL** and click Close.
6. when prompted to install the gateway click Yes.

## 3. Download the CODESYS application

1. open ArfBot.project in CODESYS from `ArfBotOS/Codesys` (if prompted to update any libraries select 'Do Not Update' for each selection unless you know what you are doing)
2. from the Build menu select Generate Code to compile. (cross your fingers)
3. from the device tree, double-click on 'Device' and open the 'Communication Settings' tab.
4. type in the ip address of the Raspberry Pi and hit enter. this will establish a connection to the gateway on the controller. (note that if you are having connectivity issues here you may have a different version of the runtime installed vs the gateway. you can check this by using the 'Update Raspberry Pi' and 'Update Edge Gateway' from the Tools menu)
5. confirm the EtherCAT NIC (see the next section). the project default is select **eth0 by name**, which persists across Pis.
6. if the project built successfully and a connection to the gateway is established, open the Online menu and select 'Multiple Download...' to download the code to the controller. keep the default selections and press 'OK'

### Select the EtherCAT network adapter

Use the Pi's **wired Ethernet (`eth0`)** for the robot/EasyCAT cable. Use **Wi-Fi (`wlan0`)** for SSH and the CODESYS gateway so EtherCAT has exclusive use of `eth0`. Do not select `wlan0` as the EtherCAT NIC.

The default in `ArfBot.project` is **Select network by name** with Network name `eth0`. That name is the same on every Raspberry Pi, so you normally do **not** need to change it for a new install.

If EtherCAT Master diagnostics show **Networkadapter could not be opened**, select the adapter by MAC instead (that address is unique to each Pi, so this is per-board). That error is not a demo-license problem; the 2-hour CODESYS Control demo includes EtherCAT.

**Default (by name):**

1. Cable the EasyCAT **In** port to the Pi's Ethernet jack.
2. Double-click **EtherCAT_Master_SoftMotion** in the device tree.
3. On the **General** tab, under EtherCAT NIC Settings, select **Select network by name**.
4. Set Network name to **eth0** (uncheck Compare exact name unless you know you need it).
5. Generate Code if CODESYS asks, then continue with Multiple Download.

**If by name does not open the adapter:**

1. With communication to the Pi established, on the same General tab click **Select...**
2. Choose **eth0** (not wlan0). The MAC in the list must match this Pi (`ip link show eth0` on the Pi if you are unsure).
3. Click OK and leave **Select network by MAC** checked.
4. Download again. If it still will not open, restart the runtime (`sudo systemctl restart codesyscontrol`) and log in again.

<img src="https://github.com/dalethomas81/ArfBotOS/blob/main/Resources/images/readme/ethercat-select-network-adapter.jpg" alt="EtherCAT NIC Settings: Select network by name (eth0) or Select... by MAC" width="900"/>

If you only have one Ethernet port and you use it for both programming and EtherCAT, the adapter often cannot be opened. Keep programming on Wi-Fi, or add a USB Ethernet adapter dedicated to EtherCAT.

## 4. Run the install script

SSH into the Pi and run:

```bash
curl -sSL https://raw.githubusercontent.com/dalethomas81/ArfBotOS/main/scripts/install-pi.sh | bash
```

PLC Pi without vision:

```bash
curl -sSL https://raw.githubusercontent.com/dalethomas81/ArfBotOS/main/scripts/install-pi.sh | bash -s -- --plc-only
```

Dedicated vision Pi (no CODESYS):

```bash
curl -sSL https://raw.githubusercontent.com/dalethomas81/ArfBotOS/main/scripts/install-pi.sh | bash -s -- --vision-only
```

The script is safe to re-run. It will not overwrite an existing `cal.yaml` or `roi.yaml`. If it says the camera overlay changed, reboot before using the camera.

If you ran the script before the CODESYS runtime was installed, run it once more so it can set `SysProcess Command=AllowAll`.

## DualSense

USB works without pairing. For Bluetooth, open:

```text
http://<pi-ip>:5000/bluetooth
```

Put the DualSense in pairing mode (hold **Create + PS** until the light bar blinks), then **Scan** and **Pair device**. If the light goes solid and the pad sleeps, that is normal — press **PS** only to reconnect. Create + PS is only for pairing to a new host.

## CODESYS licensing
1. You will need these 4 licenses (total $958.00USD). Visualization S and Communication S are included with Control Standard L.

Easiest path: this link adds all four to the cart from the Standard L bundle:
https://us.store.codesys.com/codesys-control-standard-l-bundle.html?options=2305000010-B|2305000016-B|2302000056-B|2304000012-B

- [CODESYS Control Standard L](https://us.store.codesys.com/codesys-control-standard-l-bundle.html) $239.00USD (L version is required to assign tasks to cores)
- [CODESYS SoftMotion Axes (8)](https://us.store.codesys.com/codesys-softmotion-axes-8.html) $264.00USD
- [CODESYS SoftMotion Axis Groups/CNC Interpolators (2)](https://us.store.codesys.com/cds-softmotion-axis-groups-cnc-2.html) $360.00USD
- [CODESYS Visualization L](https://us.store.codesys.com/codesys-visualization-l.html) $95.00USD

2. CODESYS licenses are married to hardware and cannot be transferred. Meaning that if your Raspberry Pi dies, you will need to purchase licenses again. Optionally, you can purchase the CODESYS key that will allow you to assign the license to the key and move the license around to other controllers (highly recommended!). The key is $49.50USD plus shipping. [CODESYS Key](https://us.store.codesys.com/codesys-key.html)

##### notes: 
- CODESYS uses application specific licenses for very high granularity of features. While this has its advantages, it does make figuring out what license you need for your project difficult.

##### references: 
- https://www.codesys.com/the-system/licensing.html
- https://help.codesys.com/webapp/_rbp_license;product=CODESYS_Control_for_Raspberry_Pi_SL
- https://forge.codesys.com/forge/talk/Runtime/thread/1090ef8b0e/#8c32
- https://us.store.codesys.com/codesys-control-standard-l-bundle.html?options=2305000010-B|2305000016-B|2302000056-B|2304000012-B

## Installing Arduino
The pulsing of the stepper drives and the reading of the encoders is all handled with the Teensy board running Arduino compiled C++ code. This information is passed to and from the Raspberry Pi via EtherCAT where the information is processed in the the CODESYS motion control libraries.  

To compile and upload the Arduino code to the Teensy board, you will need to install 2 pieces of software on your development PC. The Arduino IDE found [here](https://www.arduino.cc/en/software) and the Teensyduino add-on using the instructions found [here](https://www.pjrc.com/teensy/td_download.html).  

You will also need to install the [digitalWriteFast](https://www.arduino.cc/reference/en/libraries/digitalwritefast/) library using the library manager of Arduino.
