# Theory of Operation
The vision system in ArfBotOS uses [OpenCV](https://opencv.org/) written in [Python](https://pypi.org/project/opencv-python/). The current implementation utilizes the idea of 'template matching'. The algorithms used for this are a port of the [Fast Template Matching](https://github.com/DennisLiu1993/Fastest_Image_Pattern_Matching) C++ project by DennisLiu1993.

The way that ArfBotOS is able to run Python scripts from the Codesys runtime is via sockets. The basic architecture is a Python socket server running on the Pi that receives commands from the client (Codesys runtime) like `sudo python /var/opt/codesys/PlcLogic/Application/Vision/TemplateMatch.py -s /var/opt/codesys/PlcLogic/visu/outputimage.jpg -t /var/opt/codesys/PlcLogic/Application/Vision/Template3.JPG -i 2 -j 0.0 -k 0.8 -l 90.0 -d true -w 2016 -h 2000`.  
<img src="https://github.com/dalethomas81/ArfBotOS/blob/main/Resources/images/readme/vision-locate-image-call.JPG" alt="menu" width="600"/>  

This tells the server to run the `TemplateMatch.py` vision program and output the result image to `outputimage.jpg` and search the captured image for the `Template3.JPG` template. Additionally, the below parameters:
- `-i 2` maximum parts to find
- `-j 0.0` maximum overlap of the parts
- `-k 0.8` minimum score to be counted as a found image
- `-l 90` search angle to be searched in both directions i.e. +90 degreed and -90 degrees
- `-d true` debug is on
- `-w 2016` image capture width
- `-h 2000` image capture height

The server will run the vision program and return results to the server in the form of `LOC obj:0 cx:123.45 cy:678.90 a:55.94 s:0.95` which the PLC program interpretes as:
- `obj:0` these are the results of the first part found (see the `-i` parameter above)
- `cx:123.45` this is the x coordinate of the found part
- `cy:678.90` this is the y coordinate of the found part
- `a:55.94` this is the rotation angle of the found part
- `s:0.95` this is the scaling of the found part  
<img src="https://github.com/dalethomas81/ArfBotOS/blob/main/Resources/images/readme/vision-locate-image-result-script.JPG" alt="menu" width="600"/>

The vision command processor parses the results and stores them in a vision register per your program commands designation.  
<img src="https://github.com/dalethomas81/ArfBotOS/blob/main/Resources/images/readme/vision-locate-image-result-plc.JPG" alt="menu" width="600"/>  
<img src="https://github.com/dalethomas81/ArfBotOS/blob/main/Resources/images/readme/vision-locate-image-result-cmd.JPG" alt="menu" width="600"/>  

**Note:** since the vision system utilizes sockets, it can easily be run on a different Raspberry Pi. It is recommended to run the vision on a separate Raspberry Pi 5 with 64-bit architecture.

# Remote Vision System
To get the best performance from the vision system, you will want to install it on a Raspberry Pi 5 with 64-bit architecture. Once this is done, you can change the Ip address of the vision system on the *Programming* HMI.  
<img src="https://github.com/dalethomas81/ArfBotOS/blob/main/Resources/images/readme/vision-settings.JPG" alt="menu" width="600"/>  

To install the vision system on a separate Raspberry Pi (no CODESYS on this box):

1. Image Raspberry Pi OS 64-bit Lite and enable SSH (Lite is optional as we won't use the desktop).
2. SSH in and run:

```bash
curl -sSL https://raw.githubusercontent.com/dalethomas81/ArfBotOS/main/scripts/install-pi.sh | bash -s -- --vision-only
sudo reboot
```

That script clones ArfBotOS, enables I2C, configures the Arducam IMX477 overlay, installs OpenCV/picamera2, copies the vision files, and enables the Vision Command and Vision Web services. It does not install or wait for a CODESYS runtime.

# Calibration
Create a program that will calibrate the vision. Here the first step will move the robot to the pose 2 position. Then it will move to the camera position (in this case the camera is attached to the robot). Finally, the program will run the calibration command.  
<img src="https://github.com/dalethomas81/ArfBotOS/blob/main/Resources/images/readme/vision-calibration-program.JPG" alt="menu" width="600"/>  

Place a calibration checkerboard in the region of interest (this will be where you will use the vision system to search for parts) then run the program from the *Main* HMI. Once the program is finished and if the calibration was successful, you will will the results in the vision window with the mapping of the checkerboard overlayed the resulting image.  
<img src="https://github.com/dalethomas81/ArfBotOS/blob/main/Resources/images/readme/vision-calibration-result.png" alt="menu" width="600"/>  

The origin and x/y directions are determined by the orientation of the checkerboard. This is very important to know when setting the offset for the part coordinate systems PC1 or PC2. For example, in this calibration the origin is at the top left of the image and the x+ direction traverses left to right across the top row of checkers. Additionally, the y+ direction traverses top to bottom across the left column of checkers. You will want to calibrate the part coordinated system such that this orientation matches.  
<img src="https://github.com/dalethomas81/ArfBotOS/blob/main/Resources/images/readme/vision-calibration-origin1.JPG" alt="menu" width="600"/>  


In this example, the checkboard is oriented much differently. As such, the origin is near the bottom right of the image with the x+ and y+ directions extending out away from the checkerboard.  
<img src="https://github.com/dalethomas81/ArfBotOS/blob/main/Resources/images/readme/vision-calibration-origin2.JPG" alt="menu" width="600"/>  

### Reference:
- https://docs.opencv.org/4.x/dc/dbb/tutorial_py_calibration.html  

## Calibration Files
The results of the calibration are stored here `/var/opt/codesys/PlcLogic/Application/Vision/cal.yaml`. Locate search uses `roi.yaml` in the same folder. The default is the full 640 x 400 capture (`top_left` 0,0 to `bot_right` 640,400). Set it from the Vision web utility (`http://arfbot.local:5000/vision`, ROI tab): capture an image, drag the search window, and save. The overlay shows the current ROI with the rest of the frame dimmed. Coordinates are in capture pixels, not millimetres; they must match the width/height used by the Locate command.  
<img src="https://github.com/dalethomas81/ArfBotOS/blob/main/Resources/images/readme/vision-calibration-roi.JPG" alt="menu" width="600"/> 

# Templates
In order to use template matching, you will first need a template. You can manually place template files here `/var/opt/codesys/PlcLogic/Application/Vision/Templates` or you can create a template using the Template Utility of ArfBotOS. (note: the method to do this is highly experimental and unrefined).

Navigate to this site in your browser to access the Template Utility: `http://arfbot.local:5000/vision`. Alternatively you can access the utility from the Vision HMI button. Under Vision the tabs are Capture, ROI, and Templates (`http://arfbot.local:5000/vision/templates`; `/vision/files` still redirects). Bluetooth pairing for DualSense is on the same app at `http://arfbot.local:5000/bluetooth`. The robot animator is at `http://arfbot.local:5000/animator`. All of those pages use the ArfBot Night theme.  

The Template Utility allows you to capture an image and crop it to create the image to search. Then you can give the template a name and it will save locally (see the file path mentioned above).

Once you have captured an image, you can left-click and drag to crop the image. Once you release the left-click, a new image will display in the bottom right. You can now name this image in the Template Name box at the bottom.  
<img src="https://github.com/dalethomas81/ArfBotOS/blob/main/Resources/images/readme/vision-template-utility.png" alt="menu" width="600"/>  

Note: the width and height of the captured image is important as this will also need to be the same size image you configure the Vision Processor to capture. This way, the dimensions of the template are proportional to the image you are searching in template matching.

The HQ camera (IMX477) also **changes field of view with size**. libcamera picks a sensor mode, then crops to the requested aspect. **640×400** uses the wide 2028×1080 mode (full sensor width). **640×640** uses the 1332×990 center-crop mode, so the scene looks zoomed in and the sides disappear. **2000×2000** uses 4056×2160 (16:9) then a square crop. Keep cal, ROI, templates, and Locate on the same width×height. The Vision page has this table under the capture controls.  

Once you have saved the template, you can navigate to the Files using the link at the top of the page. This will show each template saved in the Template folder and allow you to view them by clicking on them or delete them.
<img src="https://github.com/dalethomas81/ArfBotOS/blob/main/Resources/images/readme/vision-template-file.png" alt="menu" width="600"/>  

# Testing
Now that the vision system is calibrated and a template has been created, a Locate program can be created using the Vision Processor command.  

Click on a program step in your test program and press the Vision button. This will bring up the Vision Processor dialog and allow configuration. Fill in the template name that was saved earlier and choose a result index (this is the vision register where the vision results will be stored. This can be used to pick the object with the robot provided either the PC1 or PC2 coordinate spaces are configured for the calibrated vision coordinate space - more on how to test that later.)  
<img src="https://github.com/dalethomas81/ArfBotOS/blob/main/Resources/images/readme/vision-locate-test.JPG" alt="menu" width="600"/>  

When ready to test, select the Program from the *Main* HMI screen and press *START*. Once the vision program is complete, the resulting image will be displayed in the lower-right corner.  
<img src="https://github.com/dalethomas81/ArfBotOS/blob/main/Resources/images/readme/vision-locate-test-result-image.png" alt="menu" width="600"/>  

The vision register will contain the results of the position of the part (x, y, angle of rotation, and scale). The I/O register will contain the number of parts found (this number can be used to know of a part was found and if a pick should take place). If multiple parts are found, the results will increment through the vision register with the next found object being stored in the next register.  
<img src="https://github.com/dalethomas81/ArfBotOS/blob/main/Resources/images/readme/vision-locate-test-result-register.JPG" alt="menu" width="600"/> 
