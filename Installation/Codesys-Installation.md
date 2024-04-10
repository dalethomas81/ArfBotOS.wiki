## Installing Codesys

### Codesys Development and Runtime
1. download Codesys dev environment 32-bit 3.5.19.40 from the Codesys store and install. https://us.store.codesys.com/codesys.html
2. download Codesys Raspberry Pi Runtime 4.11.0 from the Codesys store and install. https://us.store.codesys.com/codesys-control-for-raspberry-pi-sl.html
3. download the Codesys Softmotion library 4.13.0 from the Codesys store and install. (will need to uninstall 4.15 first - details in lower section) https://us.store.codesys.com/codesys-softmotion-sl-bundle.html
4. download the OMAC PackML State Machine library 1.0.0.1 from the Codesys store and install. https://us.store.codesys.com/omac-packml-state-machine.html
5. open Codesys dev environment and from the Tools menu choose Update Raspberry Pi.
6. from the Raspberry Pi panel enter the username and password of the user you created when you imaged the Raspberry Pi.
7. enter the ip address of your Raspberry pi.
8. select install to install the Codesys runtime onto the Raspberry Pi.
9. when prompted make sure Multicore 32-bit (ARMv7) is selected and click Close to configure the runtime. otherwise select Change.
10. when prompted to install the gateway click Yes.

### Codesys Libraries
1. From the Start menu of Windows open the Codesys Installer (optionally you can find this in Tools menu of the Codesys IDE but you will need to close Codesys to uninstall/install anyway)
2. Find Codesys Softmotion in the Installed applications and uninstall it 4.15.0.0 (this comes prepacked in 3.5.19.40 of Codesys but gives compiler errors for the Adafruit PWM drives)
3. Browse for version 4.13.0.0 and install it.

### ArfBotOS Codesys Project On The Raspberry Pi
1. open ArfBot.project in Codesys from `ArfBot\Codesys` (if prompted to update any libraries select 'Do Not Update' for each selection unless you know what you are doing)
2. from the Build menu select Generate Code to compile. (cross your fingers)
3. from the device tree, double-click on 'Device' and open the 'Communication Settings' tab.
4. type in the ip address of the Raspberry Pi and hit enter. this will establish a connection to the gateway on the controller. (note that if you are having connectivity issues here you may have a different version of the runtime installed vs the gateway. you can check this by using the 'Update Raspberry Pi' and 'Update Edge Gateway' from the Tools menu)
4. if the project built successfully and a connection to the gateway is established, open the Online menu and select 'Multiple Download...' to download the code to the controller. keep the default selections and press 'OK'
5. during download, Codesys will install necessary script files in the `/var/opt/codesys/PlcLogic/Application/Vision` directory (this is why the services we installed earlier would fail). there are 2 files and 1 directory that you will have to manually copy over to get vision working.
6. from the Codesys development environment, double-click on Device and from the Files tab find the `cal.yaml` and `roi.yaml` files located in the ArfBot repository and copy them to the `PlcLogic/Application/Vision` directory. they can be found in the `ArfBot/OpenCV/CameraCalibration` and `ArfBot/OpenCV/FastTemplateMatching` folders, respectively. these files have initial values and will be dynamically generated later.
7. next, copy the `ArfBot/OpenCV/VisionWebServer` directory over to the `/var/opt/codesys/PlcLogic/Application/Vision` directory.
8. next, create a new directory in `PlcLogic/Application/Vision` called `Templates`.

### Configuring Codesys To Run Commands In Linux
1. run this command to open the Codesys Control config file and edit in nano `sudo nano /etc/CODESYSControl.cfg`
4. copy and paste the following into the file:
```
[SysProcess]
Command=AllowAll
```
5. type `ctrl + x` then `y` then `enter` to save and close the config file in nano.
6. perform the same actions as above for the user file `sudo nano /etc/CODESYSControl_User.cfg` (note this file will already have an entry for `SysProcess`. You will need to over write it with this new entry)

### Codesys licensing
1. You will need these 4 licenses (total $695.00USD):
- [CODESYS Control Standard L](https://us.store.codesys.com/codesys-control-standard-l-bundle.html) $239.00USD (L version gives ability to assign tasks to cores)
- [CODESYS SoftMotion Axes (8)](https://us.store.codesys.com/codesys-softmotion-axes-8.html) $264.00USD
- [SoftMotion Axis Groups/CNC Interpolators (1)](https://us.store.codesys.com/softmotion-axis-groups-cnc-1.html) $192.00USD
- [CODESYS Visualization S](https://us.store.codesys.com/codesys-visualization-m.html) $0.00USD (comes with Control Standard license)

2. Codesys licenses are married to hardware and cannot be transferred. Meaning that if your Raspberry Pi dies, you will need to purchase licenses again. Optionally, you can purchase the Codesys key that will allow you to assign the license to the key and move the license around to other controllers. Note that Codesys will charge $41.99USD for shipping the key to you. [Codesys Key](https://us.store.codesys.com/codesys-key.html)

##### notes: 
- Codesys uses application specific licenses for very high granularity of features. While this has its advantages, it does make figuring out what license you need for your project difficult.

##### references: 
- https://www.codesys.com/the-system/licensing.html
- https://help.codesys.com/webapp/_rbp_license;product=CODESYS_Control_for_Raspberry_Pi_SL
- https://forge.codesys.com/forge/talk/Runtime/thread/1090ef8b0e/#8c32