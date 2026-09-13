# Electrical Installation
Electrical installation will depend on which robot you are using. I will include detailed instructions for the AR4 from [Annin Robotics](https://www.anninrobotics.com/) as it is the robot that was used to develop ArfBotOS. Refer to the AR4 integration documentation located [here](https://github.com/dalethomas81/ArfBotOS/blob/main/Robots/AR4/README.MD). As other robots are integrated with ArfBotOS, instructions will be added for them as well. Do you have a suggestion for the next robot?  

## AR4 stepper drive DIP switches
ArfBotOS uses the Annin Robotics **software 6.1+** microstep settings (double the original Mk2 values). That is 800 steps/rev on J1–J4 and J6, and 1600 on J5. The DIP switches and `PersistentVars.PulsesPerRevolution` must match; if they do not, joints move at the wrong speed and the position loop will fault.

These are the DM332T / DM320T settings (current is unchanged from the Mk2 build):

| Joint | Drive | Microsteps | SW1 | SW2 | SW3 | SW4 | SW5 | SW6 |
| ----- | ----- | ---------- | --- | --- | --- | --- | --- | --- |
| J1 | DM332T | 800 | OFF | ON | OFF | OFF | ON | ON |
| J2 | DM332T | 800 | OFF | OFF | OFF | OFF | ON | ON |
| J3 | DM332T | 800 | OFF | ON | OFF | OFF | ON | ON |
| J4 | DM320T | 800 | ON | OFF | ON | OFF | ON | ON |
| J5 | DM320T | 1600 | OFF | OFF | OFF | ON | OFF | ON |
| J6 | DM320T | 800 | ON | ON | OFF | OFF | ON | ON |

`PulsesPerRevolution` (effective motor steps per joint revolution) becomes:

| Joint | PulsesPerRevolution |
| ----- | ------------------- |
| J1 | 32000 |
| J2 | 40000 |
| J3 | 40000 |
| J4 | 35840 |
| J5 | 15700 |
| J6 | 16162.5 |

Those values are derived in `Robots/AR4/Axis Calculations.xlsx`. Encoder scaling does not change. After flipping the DIPs, write the new pulse counts and re-tune the drives (see [Commissioning](Commissioning#tuning-the-drives)).

## EtherCAT
To communicate with all devices (I/O and Robot) we are using EtherCAT communication. To facilitate this on the AR4, we are using the [EVB-LAN9252-SPI](https://www.microchip.com/en-us/development-tool/EVB-LAN9252-SPI) development board from Microchip. You can purchase this directly from Microchip for $79.00 USD.

This board using SPI to communicate to the Teensy microcontroller. For this, we will need to use SPI pins `10, 11, 12, and 13` on the Teensy and move some of the stock AR4 wiring to other GPIO.   

The **AR4 robot** and **EasyCAT IO** (`IoOption2`) are the same hardware: a Teensy 4.1 plus an EVB-LAN9252-SPI. They are **not** interchangeable until you flash them. Each Teensy gets a different Arduino sketch (`ArfBot.ino` vs `RemoteIO.ino`). Both EasyCAT boards get the same 32+32 EEPROM image; station aliases (`1010` vs `1030`) are what tell them apart on the bus. Flash procedure: [Firmware Installation](https://github.com/dalethomas81/ArfBotOS/blob/main/Robots/AR4/Setup/Programming.md).

For digital input and output, there are two options. The first option (`IoOption1`) is industrial IO from Beckhoff: an EK1100 EtherCAT Coupler, an EL1809 16 Channel 24v Input, and an EL2809 16 Channel 24v Output.  

The second option (`IoOption2`) is another Teensy + EVB-LAN9252-SPI running the Remote IO firmware.  

Both options stay in the device tree and are marked **Optional**. The AR4 EasyCAT is required. You do **not** right-click Disable unused IO or recompile to pick an option. Assign unique station aliases once; the PLC maps `CmdIO` from whichever option is present.

### Station aliases

Do this once per robot, with CODESYS logged in and the application running. Connect AR4 plus the IO you are programming. You can program aliases in batches (for example AR4 + Beckhoff, then AR4 + EasyCAT IO).

1. Right-click **EtherCAT_Master_SoftMotion** and select **Scan for Devices...**.  
<img src="https://github.com/dalethomas81/ArfBotOS/blob/main/Resources/images/readme/ethercat-scan-for-devices.png" alt="Scan for Devices" width="600"/>

2. In the Scan Devices dialog, highlight **one device at a time**, click **Assign Address**, and set the station alias from the table below. Do not assign several rows at once. After each write, CODESYS asks you to power-cycle that slave.  
<img src="https://github.com/dalethomas81/ArfBotOS/blob/main/Resources/images/readme/ethercat-assign-addresses.png" alt="Assign station aliases" width="600"/>

| Device | Station alias |
| ----- | ------------- |
| AR4 | 1010 |
| EK1100 (`IoOption1`) | 1020 |
| EL1809 | 1021 |
| EL2809 | 1022 |
| EasyCAT IO (`IoOption2`) | 1030 |

3. When every alias is written, power-cycle **all EtherCAT slaves and the Raspberry Pi**. Aliases are read from EEPROM at boot.

4. Scan again and confirm each **Alias Address** matches the table. Close the scan when you are done — do **not** use **Copy to project** or **Copy All Devices to Project**.

### Using optional IO

You can hot-swap between `IoOption1` and `IoOption2`. Unplug one option, plug in the other, and power-cycle the IO (and the Pi if the bus does not recover). AR4 stays connected.

`IoOption1` present (Beckhoff remote IO):  
<img src="https://github.com/dalethomas81/ArfBotOS/blob/main/Resources/images/readme/ethercat-iooption1-working.png" alt="IoOption1 working" width="600"/>

`IoOption2` present (EasyCAT IO):  
<img src="https://github.com/dalethomas81/ArfBotOS/blob/main/Resources/images/readme/ethercat-iooption2-working.png" alt="IoOption2 working" width="600"/>

If both IO options are connected at the same time, they receive the **same** `CmdIO` mapping (duplicated). Independent use of both at once is not supported yet. If you need that, or more IO devices, you can extend `_20_Io` in the PLC project.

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

### HTML5 Control (Robot Animator)
The Main HMI Process View uses a custom HTML5 control (`RobotAnimator`). Like the style, it is not bundled inside `ArfBot.project` — each development PC needs it installed in the Visualization Element Repository **before** you generate code. Without it, **Build → Generate Code** fails.  

1. from the Tools menu choose Visualization Element Repository.
2. select the HTML5 Controls option.
3. click Install and select `ArfBotOS/Codesys/Html5Controls/RobotAnimator/RobotAnimator.html5control.xml`.
4. confirm `RobotAnimator` (company `ArfBotOS`) appears under Installed Elements and close the dialog.

On the first download to the Pi, Messages → Visualization may warn that the element is unsigned. Click the `...` on that warning and **trust** the element, then download again. After that, `http://<pi>:8080/elementwrapper1.js` should load. Updating the control later is the same Install (overwrite) plus application download — you do not need to delete it from Main.

### CODESYS Libraries
1. open the Library Manager from the Devices tree.
2. click on Download Missing Libraries in the top of the window and follow the prompts until all libraries are installed. (note: if there is no button for downloading missing libraries, you may first need to download missing description files for devices in the device tree. do this by right-clicking the devices with question marks and selecting `download missing device description`)
3. open Device Repository from the Tools menu.
4. click on the Install button and choose all of the files located in `Resources/Device Description Files`.

### Update Raspberry Pi
Once SSH is working and CODESYS is installed on Windows:

1. open the CODESYS dev environment and from the Tools menu choose Deploy Control SL.
2. in the login panel enter the username and password of the user you created when you imaged the Raspberry Pi.
3. enter the ip address of your Raspberry Pi and click on the Connect button.
4. once connected, navigate to the Deployment tab, choose the Product and Version, and select Install to install the CODESYS runtime onto the Raspberry Pi.
5. if prompted to install the gateway click Yes. otherwise, manually install the gateway using the same approach as the runtime.

## 3. Download the CODESYS application

1. open ArfBot.project in CODESYS from `ArfBotOS/Codesys` (if prompted to update any libraries select 'Do Not Update' for each selection unless you know what you are doing). The Visualization Style and HTML5 Control steps above must already be done or Generate Code will fail.
2. from the Build menu select Generate Code to compile. (cross your fingers)
3. from the device tree, double-click on 'Device' and open the 'Communication Settings' tab.
4. type in the ip address of the Raspberry Pi and hit enter. this will establish a connection to the gateway on the controller. (note that if you are having connectivity issues here you may have a different version of the runtime installed vs the gateway. you can check this by using the 'Update Raspberry Pi' and 'Update Edge Gateway' from the Tools menu)
5. if the project built successfully and a connection to the gateway is established, open the Online menu and select 'Multiple Download...' to download the code to the controller. keep the default selections and press 'OK'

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

The same web app also hosts the robot animator at `http://<pi-ip>:5000/animator` (tab next to Vision / Bluetooth). Joints and tool poses are local sliders on that page; live axis values stay on the CODESYS WebVisu Animator.

Put the DualSense in pairing mode (hold **Create + PS** until the light bar blinks), then **Scan** and **Pair device**. If the light goes solid and the pad sleeps, that is normal — press **PS** only to reconnect. Create + PS is only for pairing to a new host.  
<img src="https://github.com/dalethomas81/ArfBotOS/blob/main/Resources/images/readme/bluetooth-pairing.png" alt="menu" width="600"/>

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

AR4 and EasyCAT IO use the same Teensy 4.1 + EVB-LAN9252-SPI hardware, but **different firmware**. Do not upload `ArfBot.ino` to the IO Teensy, or `RemoteIO.ino` to the robot Teensy.

To compile and upload the Arduino code, you will need to install 2 pieces of software on your development PC. The Arduino IDE found [here](https://www.arduino.cc/en/software) and the Teensyduino add-on using the instructions found [here](https://www.pjrc.com/teensy/td_download.html).  

You will also need to install the [digitalWriteFast](https://www.arduino.cc/reference/en/libraries/digitalwritefast/) library using the library manager of Arduino.

After the IDE is installed, flash each Teensy and program each EasyCAT EEPROM using [Firmware Installation](https://github.com/dalethomas81/ArfBotOS/blob/main/Robots/AR4/Setup/Programming.md). Then assign EtherCAT station aliases as described in [Station aliases](#station-aliases).
