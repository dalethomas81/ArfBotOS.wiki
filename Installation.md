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

Recommended sequence for a **PLC Pi**:

1. Image Raspberry Pi OS (32-bit for CODESYS multicore), boot, and SSH in.
2. On Windows: install the CODESYS IDE and import `ArfBot.installation-config`.
3. In CODESYS: **Tools → Update Raspberry Pi** (install the runtime on the Pi).
4. On the Pi: run the Linux installer (`curl | bash` below).
5. Reboot if the installer says the camera overlay changed.
6. Open `ArfBot.project`, Generate Code, connect to the Pi, confirm the EtherCAT NIC is `eth0` **by name**, then **Multiple Download**. If the adapter will not open, select it by MAC instead.
7. Arduino / Teensy on Windows, and DualSense Bluetooth only if you are not using USB.

The Linux installer does **not** wait for the CODESYS runtime. If you already ran it before step 3, run it again afterward — it only needs to set `SysProcess Command=AllowAll`.

A **dedicated vision Pi** skips CODESYS: image 64-bit Lite, SSH, `curl | bash -s -- --vision-only`, reboot.

### Verified combinations

What we have actually run. **Every verified row is Raspberry Pi OS Lite** (no desktop). **Verified** means the Linux installer completed on that OS, and (where a runtime is listed) the application was downloaded and the listed functions worked.

| Raspberry Pi | Raspberry Pi OS | CODESYS runtime | Installer | Status | Notes |
| --- | --- | --- | --- | --- | --- |
| Pi 4 Model B (4 GB) | Trixie **32-bit Lite** (64-bit kernel, `armhf`) | not installed | `full` | Verified | Linux stack only; board was reimaged before a runtime pass |
| Pi 5 Model B | Trixie **32-bit Lite** (64-bit kernel, `armhf`) | **32-bit** multicore (ARMv7) | `full`, then re-run after the runtime | Verified | `SysProcess Command=AllowAll`; EtherCAT NIC **by name** (`eth0`) |
| Pi 5 Model B | Trixie **64-bit Lite** (`arm64`) | **64-bit** (Raspberry Pi 64 SL) | `full` | Verified | Update Device to **64 SL** (`0000 0012`); `ADR(Result)` for `CmpIecTask`; compile, download, home, **vision**, and **DualSense** all worked |
| Pi 4 Model B | Trixie **64-bit Lite** (`arm64`) | **64-bit** (Raspberry Pi 64 SL) | `full` | Verified | compile, download, **home**, **vision**, and **DualSense** (Bluetooth: `rfkill unblock bluetooth` then `power on` before `scan on`) |
| Pi 4 or 5 | Trixie 32-bit or 64-bit **Lite** | as required for a PLC Pi | `--plc-only` | Untested | DualSense + `SysProcess`; no vision |
| Pi 4 or 5 | Trixie **64-bit Lite** | none | `--vision-only` | Untested | recommended for a dedicated vision Pi |

CODESYS Control demo mode (2 hour) is enough for the EtherCAT master to start; a missing license is not the cause of **Networkadapter could not be opened**.

## Raspberry Pi OS Installation and Configuration

#### Needed:
- development pc running Windows
- Raspberry Pi 4 (4 GB or greater) or Raspberry Pi 5 — see [Verified combinations](#verified-combinations)
- 16gb micro sd card or larger (smaller makes backups easier)
- sd card to usb adapter (or other solution for connecting sd card to pc)

### Imaging the Disk:
1. install/open Raspberry Pi imager. https://www.Raspberrypi.com/software/
2. insert sd card into dev pc
3. choose Raspberry Pi device from dropdown
4. choose operating system from dropdown. For a **32-bit** PLC Pi, use Raspberry Pi OS 32-bit so CODESYS multicore (MC SL) can run. For a **64-bit** PLC Pi, use Raspberry Pi OS 64-bit and the **Raspberry Pi 64 SL** runtime (multicore is license-gated on that device, not a separate MC description). **Lite** (headless) is recommended and is what every verified combination used. Desktop has not been tested.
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

## CODESYS on Windows

Do this on the development PC. The IDE install can happen while the Pi is imaging. **Update Raspberry Pi** needs SSH working (the step above).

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

## Install CODESYS runtime on the Pi

After SSH is working, install the runtime **before** the Linux installer so `SysProcess` can be set in one pass.

1. open the CODESYS dev environment and from the Tools menu choose Update Raspberry Pi.
2. from the Raspberry Pi panel enter the username and password of the user you created when you imaged the Raspberry Pi.
3. enter the ip address of your Raspberry Pi.
4. select Install to install the CODESYS runtime onto the Raspberry Pi.
5. when prompted make sure Multicore 32-bit (ARMv7) is selected and click Close to configure the runtime. otherwise select Change.
6. when prompted to install the gateway click Yes.

## Automated Raspberry Pi Install

On the Pi, run the Linux-side installer from GitHub (same pattern as OpenKiln2). It clones ArfBotOS into `~/ArfBotOS` if needed, then installs packages, vision/controller services, and — if the runtime from the previous section is present — `SysProcess Command=AllowAll`.

PLC Pi with vision and DualSense:

```bash
curl -sSL https://raw.githubusercontent.com/dalethomas81/ArfBotOS/feature/pi-installer/scripts/install-pi.sh | bash
```

PLC Pi without vision (DualSense, Bluetooth pairing web UI, and CODESYS `SysProcess`):

```bash
curl -sSL https://raw.githubusercontent.com/dalethomas81/ArfBotOS/feature/pi-installer/scripts/install-pi.sh | bash -s -- --plc-only
```

Dedicated vision Raspberry Pi (camera, OpenCV, PyServer, vision web UI; skips DualSense, Bluetooth pairing, and CODESYS):

```bash
curl -sSL https://raw.githubusercontent.com/dalethomas81/ArfBotOS/feature/pi-installer/scripts/install-pi.sh | bash -s -- --vision-only
```

The script is safe to re-run. It will not overwrite an existing `cal.yaml` or `roi.yaml`. If the camera overlay in `config.txt` changes, reboot before using the camera. Pass extra flags after `bash -s --` (see `--help`).

This does **not** replace:
- imaging Raspberry Pi OS
- the CODESYS Windows IDE, `ArfBot.installation-config`, or **Tools → Update Raspberry Pi**
- downloading `ArfBot.project` onto the controller
- CODESYS licensing
- Arduino / Teensy firmware
- putting a DualSense into pairing mode (the installer deploys a Bluetooth web UI; USB already works without pairing)

If you ran this installer **before** Update Raspberry Pi, run the same `curl | bash` command once more so it can set `SysProcess Command=AllowAll`. That is the fallback, not the happy path.

The old nano/scp/systemd steps the script replaced are under [Manual Linux install (fallback)](#manual-linux-install-fallback).

## Download ArfBot.project

The Linux installer already copies vision scripts, `cal.yaml`, `roi.yaml`, the combined web app (`Application/Web`), and the DualSense scripts onto the Pi. You still need to download the PLC application.

1. open ArfBot.project in CODESYS from `ArfBotOS/Codesys` (if prompted to update any libraries select 'Do Not Update' for each selection unless you know what you are doing)
2. from the Build menu select Generate Code to compile. (cross your fingers)
3. from the device tree, double-click on 'Device' and open the 'Communication Settings' tab.
4. type in the ip address of the Raspberry Pi and hit enter. this will establish a connection to the gateway on the controller. (note that if you are having connectivity issues here you may have a different version of the runtime installed vs the gateway. you can check this by using the 'Update Raspberry Pi' and 'Update Edge Gateway' from the Tools menu)
5. confirm the EtherCAT NIC (see the next section). the project default is select **eth0 by name**, which persists across Pis.
6. if the project built successfully and a connection to the gateway is established, open the Online menu and select 'Multiple Download...' to download the code to the controller. keep the default selections and press 'OK'

### Select the EtherCAT network adapter

Use the Pi's **wired Ethernet (`eth0`)** for the robot/EasyCAT cable. Use **Wi-Fi (`wlan0`)** for SSH and the CODESYS gateway so EtherCAT has exclusive use of `eth0`. Do not select `wlan0` as the EtherCAT NIC.

The default in `ArfBot.project` is **Select network by name** with Network name `eth0`. That name is the same on every Raspberry Pi, so you normally do **not** need to change it for a new install.

If EtherCAT Master diagnostics show **Networkadapter could not be opened**, select the adapter by MAC instead (that address is unique to each Pi, so this fallback is per-board). That error is not a demo-license problem; the 2-hour CODESYS Control demo includes EtherCAT.

**Default (by name):**

1. Cable the EasyCAT **In** port to the Pi's Ethernet jack.
2. Double-click **EtherCAT_Master_SoftMotion** in the device tree.
3. On the **General** tab, under EtherCAT NIC Settings, select **Select network by name**.
4. Set Network name to **eth0** (uncheck Compare exact name unless you know you need it).
5. Generate Code if CODESYS asks, then continue with Multiple Download.

**Fallback (by MAC), if by name does not open the adapter:**

1. With communication to the Pi established, on the same General tab click **Select...**
2. Choose **eth0** (not wlan0). The MAC in the list must match this Pi (`ip link show eth0` on the Pi if you are unsure).
3. Click OK and leave **Select network by MAC** checked.
4. Download again. If it still will not open, restart the runtime (`sudo systemctl restart codesyscontrol`) and log in again.

<img src="https://github.com/dalethomas81/ArfBotOS/blob/feature/pi-installer/Resources/images/readme/ethercat-select-network-adapter.jpg" alt="EtherCAT NIC Settings: Select network by name (eth0) or Select... by MAC" width="900"/>

If you only have one Ethernet port and you use it for both programming and EtherCAT, the adapter often cannot be opened. Keep programming on Wi-Fi, or add a USB Ethernet adapter dedicated to EtherCAT.

CODESYS may also copy extra files into `/var/opt/codesys/PlcLogic/Application/Vision` during download. That is expected. The installer already created `Templates/` and the yaml/web files; do not overwrite a live `cal.yaml` unless you intend to reset calibration.

### Configuring CODESYS To Run Commands In Linux

The Linux installer sets this when `/etc/CODESYSControl.cfg` exists (that is why Update Raspberry Pi should happen first). Manual equivalent is in [Manual Linux install (fallback)](#manual-linux-install-fallback).

```
[SysProcess]
Command=AllowAll
```

## Connecting DualSense Playstation Controller

USB works without pairing. For Bluetooth, open the pairing page on the same Flask app as vision (ArfBot Night theme):

```text
http://<pi-ip>:5000/bluetooth
```

Put the DualSense in pairing mode (hold **Create + PS** until the light bar blinks), click **Power On Bluetooth** if the adapter badge is off, then **Scan for Controllers** and **Connect Controller**. On Raspberry Pi OS Lite the adapter is often **rfkill-blocked**; the web UI (and the installer) run `rfkill unblock bluetooth` before `power on`.

The `bluetoothctl` steps below remain as a fallback.

1. Unblock and power the adapter:

```bash
sudo apt-get install -y rfkill
sudo rfkill unblock bluetooth
bluetoothctl
```

2. at the `[bluetooth]#` prompt enter these commands:
	`power on`
	`pairable on`
	`agent on`
	`default-agent`
	`scan on`

	If `power on` says `Failed`, run `show`. `off-blocked` means rfkill is still on. If `Busy` / `off-enabling`, wait a second and `power on` again. If `scan on` says `NotReady`, confirm `Powered: yes`, then `sudo systemctl restart bluetooth`.
3. put the DualSense controller in paring mode by holding down the `PS` and `Share` buttons at the same time until the light around the trackpad starts flashing.
4. at the `[Bluetooth]#` prompt wait for a message that looks like this
	`[NEW] Device 12:23:34:45:56:67 devicename`
5. copy the mac address (from the above message) and enter this command to pair the controller (hint: it may be handy to type `scan off` to make the messages stop while you copy the mac address)
	`pair 12:23:34:45:56:67`
6. you will see a message asking to allow control. type `yes` to finish pairing.
7. enter the following command to allow the controller to connect automatically:
	`trust 12:23:34:45:56:67`
8. enter `exit` to leave bluetooth control.

#### notes:
- Browser UI is `http://<pi-ip>:5000/bluetooth`. A dedicated HMI page can call the same `/bluetooth/api/...` endpoints later.
- After a successful pair the DualSense light often goes solid, then the pad sleeps. That is normal. Press **PS only** (not Create+PS) to reconnect to the trusted Pi. Create+PS is pairing mode for a new host.

#### references:
- https://bluedot.readthedocs.io/en/latest/pairpipi.html#using-the-command-line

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

## Manual Linux install (fallback)

Use this only if you cannot run `scripts/install-pi.sh`. The installer already covers camera overlay, OpenCV, picamera2, Flask in a venv (not `pip --break-system-packages`), systemd units, DualSense, file copy, and `SysProcess` when the runtime is present.

### Configuring Arducam
_note: ArfBot vision can run on a dedicated Raspberry Pi 5. This is recommended for performance reasons. If this option is chosen, this step can be performed on the Raspberry Pi 5 dedicated for vision._  

1. from an SSH session open the boot config file `sudo nano /boot/firmware/config.txt`
2. add these lines to the config file `camera_auto_detect=0` and `dtoverlay=imx477` (under `[ALL]`)
3. type `ctrl + x` then `y` then `enter` to save and close the config file in nano.

#### references: 
- https://www.arducam.com/product/12-3mp-imx477-hq-camera-module-b024001/
- https://content.helpme-codesys.com/en/CODESYS%20Control/_rtsl_linux_rbp_examples_camera.html

### Installing OpenCV
_note: ArfBot vision can run on a dedicated Raspberry Pi 5. This is recommended for performance reasons. If this option is chosen, this step can be performed on the Raspberry Pi 5 dedicated for vision._  

1. from an SSH session run this command to install OpenCV `sudo apt-get install python3-opencv`
2. verify installation and version by typing the following commands. `python` `import cv2 as cv` `print(cv.__version__)`

Prefer `python3-picamera2` from apt over the legacy `picamera` package.

#### references:
- https://docs.opencv.org/2.4/doc/tutorials/imgproc/histograms/template_matching/template_matching.html
- https://docs.opencv.org/4.x/d4/dc6/tutorial_py_template_matching.html
- https://pyimagesearch.com/2015/03/30/accessing-the-Raspberry-pi-camera-with-opencv-and-python/
- https://github.com/cozheyuanzhangde/Invariant-TemplateMatching

### Install Vision Command Service
_note: ArfBot vision can run on a dedicated Raspberry Pi 5. This is recommended for performance reasons. If this option is chosen, this step can be performed on the Raspberry Pi 5 dedicated for vision._ 

1. run this command to make the service file and edit in nano `sudo nano /etc/systemd/system/PyServer.service`
2. copy and paste the following into the file:
```
[Unit]
Description=Runs Python Scripts Sent By Client
After=multi-user.target

[Service]
Type=simple
Restart=always
StandardOutput=append:/var/opt/codesys/PlcLogic/Application/Vision/VisionLog.txt
StandardError=append:/var/opt/codesys/PlcLogic/Application/Vision/VisionErrorLog.txt
ExecStart=/usr/bin/python /var/opt/codesys/PlcLogic/Application/Vision/PyServer.py

[Install]
WantedBy=multi-user.target
```
3. type `ctrl + x` then `y` then `enter` to save and close the config file in nano.
4. copy the following files to `/var/opt/codesys/PlcLogic/Application/Vision/`:
- `/ArfbotOS/OpenCV/SocketServer/PyServer.py`
- `/ArfbotOS/OpenCV/ImageCapture/CaptureImage.py`
- `/ArfbotOS/OpenCV/FastTemplateMatching/FastTemplateMatching.py`
- `/ArfbotOS/OpenCV/FastTemplateMatching/cal.yaml`
- `/ArfbotOS/OpenCV/FastTemplateMatching/roi.yaml`
- `/ArfbotOS/OpenCV/CameraCalibration/CalibrateCamera.py`

Create the destination with `sudo mkdir -p /var/opt/codesys/PlcLogic/Application/Vision/` (from Windows you can `scp -r <local directory> user@host.host:<remote>`). Prefer not to `chown` the entire `/var/opt/codesys` tree — that is the CODESYS runtime directory.

5. run the following commands to start the service.
- `sudo systemctl daemon-reload`
- `sudo systemctl enable PyServer.service`
- `sudo systemctl start PyServer.service` (optional)
- `sudo systemctl status PyServer.service` (optional - will see failed here if script not installed)

#### references:
- https://medium.com/codex/setup-a-python-script-as-a-service-through-systemctl-systemd-f0cc55a42267
- https://www.freedesktop.org/software/systemd/man/systemd.service.html
- https://stackoverflow.com/questions/37585758/how-to-redirect-output-of-systemd-service-to-a-file

### Install Vision Web Service
_note: ArfBot vision can run on a dedicated Raspberry Pi. This is recommended for performance reasons. If this option is chosen, this step can be performed on the Raspberry Pi dedicated for vision._  

Prefer a venv (the installer uses `/opt/arfbot/venv`) instead of `sudo pip ... --break-system-packages`.

1. install flask in a venv (`/opt/arfbot/venv`), or: `sudo apt-get install python3-flask`
2. run this command to make the service file and edit in nano `sudo nano /etc/systemd/system/VisionWeb.service`
3. copy and paste the following into the file:
```
[Unit]
Description=ArfBotOS web server (vision + bluetooth)
After=network-online.target bluetooth.service multi-user.target
Wants=network-online.target

[Service]
Type=simple
Restart=always
Environment=FLASK_APP=wsgi.py
Environment=ARFBOT_ENABLE_VISION=1
Environment=ARFBOT_ENABLE_BLUETOOTH=1
WorkingDirectory=/var/opt/codesys/PlcLogic/Application/Web
ExecStart=/opt/arfbot/venv/bin/flask run -h 0.0.0.0 -p 5000 --with-threads

[Install]
WantedBy=multi-user.target
```
4. type `ctrl + x` then `y` then `enter` to save and close the config file in nano.
5. copy the `ArfBotOS/Web` folder to `/var/opt/codesys/PlcLogic/Application/Web`.
6. run the following commands to start the service.
- `sudo systemctl daemon-reload`
- `sudo systemctl enable VisionWeb.service`
- `sudo systemctl start VisionWeb.service` (optional)
- `sudo systemctl status VisionWeb.service` (optional - will see failed here if script not installed)
7. restart using the following command `sudo reboot now`.
8. test the service is working by navigating to `http://arfbot.local:5000/vision` (templates), `http://arfbot.local:5000/vision/files` (saved templates), and `http://arfbot.local:5000/bluetooth` (controller pairing). The HMI uses `http://arfbot.local:5000/vision/output_sized`.

#### references:
- https://blog.miguelgrinberg.com/post/the-flask-mega-tutorial-part-i-hello-world
- https://blog.miguelgrinberg.com/post/running-a-flask-application-as-a-service-with-systemd

### Install Controller Service
1. run the following command to clone pydualsense to your Raspberry Pi: `git clone https://github.com/flok/pydualsense`
2. run the following commands to install pydualsense:
- `sudo cp pydualsense/70-ps5-controller.rules /etc/udev/rules.d`
- `sudo udevadm control --reload-rules`
- `sudo udevadm trigger`
- `sudo apt install libhidapi-dev`
- install pydualsense in a venv (the installer uses `/opt/arfbot/venv`) rather than `sudo pip --break-system-packages`
3. run this command to make the service file and edit in nano `sudo nano /etc/systemd/system/DualSenseController.service`
4. copy and paste the following into the file:
```
[Unit]
Description=Hosts a socket server for connecting to a Playstation DualSense controller
After=multi-user.target

[Service]
Type=simple
Restart=always
StandardOutput=append:/var/opt/codesys/PlcLogic/Application/Controller/ControllerLog.txt
StandardError=append:/var/opt/codesys/PlcLogic/Application/Controller/ControllerErrorLog.txt
ExecStart=/usr/bin/python /var/opt/codesys/PlcLogic/Application/Controller/DualSenseServer.py

[Install]
WantedBy=multi-user.target
```
5. type `ctrl + x` then `y` then `enter` to save and close the config file in nano.
6. copy `Controller/DualSenseServer.py` to `/var/opt/codesys/PlcLogic/Application/Controller/` and enable the service:
- `sudo systemctl daemon-reload`
- `sudo systemctl enable DualSenseController.service`
- `sudo systemctl start DualSenseController.service` (optional)
- `sudo systemctl status DualSenseController.service` (optional)

#### special instruction:
The installer installs pydualsense from `https://github.com/flok/pydualsense` (the DualSense fix lives on that repo). A local copy under `Controller/` is not required when using the venv.

#### references:
- https://github.com/flok/pydualsense
- https://github.com/dalethomas81/pydualsense

### SysProcess (manual)

1. run this command to open the CODESYS Control config file and edit in nano `sudo nano /etc/CODESYSControl.cfg`
2. copy and paste the following into the file:
```
[SysProcess]
Command=AllowAll
```
3. type `ctrl + x` then `y` then `enter` to save and close the config file in nano.
4. perform the same actions as above for the user file `sudo nano /etc/CODESYSControl_User.cfg` (note this file will already have an entry for `SysProcess`. You will need to overwrite it with this new entry)
