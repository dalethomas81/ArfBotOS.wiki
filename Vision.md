The vision system in ArfBotOS uses [OpenCV](https://opencv.org/) written in [Python](https://pypi.org/project/opencv-python/). The current implementation utilizes the idea of 'template matching'. The algorithms uses for this are a port of the [Fast Template Matching](https://github.com/DennisLiu1993/Fastest_Image_Pattern_Matching) C++ project by DennisLiu1993.

The way that ArfBotOS is able to run Python scripts from the Codesys runtime is via sockets. The basic architecture is a Python socket server running on the Pi that recieves commands from the client (Codesys runtime) like `sudo python /var/opt/codesys/PlcLogic/Application/Vision/TemplateMatch.py -s /var/opt/codesys/PlcLogic/visu/outputimage.jpg -t /var/opt/codesys/PlcLogic/Application/Vision/Template3.JPG -i 2 -j 0.0 -k 0.8 -l 90.0 -d true -w 2016 -h 2000`.  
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
