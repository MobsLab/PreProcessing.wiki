_This chapter of the wiki explains how to run the tracking code and describes the variables it creates._

## Required matlab plugins

_For the webcam : Image Acquisition Toolbox Support Package for OS Generic Video Interface_  
![image](https://user-images.githubusercontent.com/41677251/54525813-56eec280-4975-11e9-94ad-827b3a66a0f2.png)  

## Launch the code in matlab
Run these lines of code  
```
addpath(genpath('C:\Users\MobsHP\Dropbox\Kteam\PrgMatlab'))  
rmpath(genpath('C:\Users\MobsHP\Dropbox\Kteam\PrgMatlab\ImageAcq'))  
cd (YourDirectory - don't save on the dropbox!)  
Gen_Track_ObjectOrientated_ForTwoCams  
```

## Step by step of tracking code
**Initlisation : Click on top button and answer questions  **
--> How many cameras  
--> IRCamera or webcam  
--> Frame rate : 10 is good for sleep, 15 is good for behaviour  
--> Save format : avi only or avi + matlab files. Matlab files will slow down tracking and make big folders but can allow for easier image manipulation in matlab. For long sessions save avi only or files become unmanageably big.  
![image](https://user-images.githubusercontent.com/41677251/54526413-fbbdcf80-4976-11e9-92f7-3017a15262ff.png)  
  
--> Check the camera position and focus then. These can be adjusted with logitech menu. Press save and close.
![image](https://user-images.githubusercontent.com/41677251/54526629-a0d8a800-4977-11e9-8834-bcd681694a25.png)  
  
--> Give the arduino number. If you have more than one arduino plugged in, check it is the one that is sending synchronisation ttls to intan. You can check the number of the arduino by opening the arduino software. In this example the arduino is the uno on port 16.
![image](https://user-images.githubusercontent.com/41677251/54526744-fe6cf480-4977-11e9-9cc8-6d16b36f30ac.png)  
  
--> Choose the stimulator type  

**Get the ref**   
![image](https://user-images.githubusercontent.com/41677251/54526835-4db32500-4978-11e9-98b3-7266b56e0b4d.png)  
The reference picture should be your environment with no mouse (IR camera can have mouse in picture).  
Make sure the ref is with exactly the same lighting as you will do your experiment.  
Make sure the whole environment is visible. 
After taking the picture, press save and then close.  
  
**Get the mask**   








**Step by step of tracking code**