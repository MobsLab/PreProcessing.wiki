_This chapter of the wiki explains how to perform tracking on a video offline._

Go to your folder of interest and launch this line of code
```
OfflineTrackingFinal_CompNewTracking
```


## If you need to make a ref

_Sometimes there was a problem saving the data and you don't have the ref image or your camera moved and the ref image is not correct. In this cage we can build a ref from the video by using times at which the mouse was in different parts of the maze._  
![image](https://user-images.githubusercontent.com/41677251/54525813-56eec280-4975-11e9-94ad-827b3a66a0f2.png)  

## Launch the code in matlab
Run these lines of code  
```
addpath(genpath('C:\Users\MobsHP\Dropbox\Kteam\PrgMatlab'))  
rmpath(genpath('C:\Users\MobsHP\Dropbox\Kteam\PrgMatlab\ImageAcq'))  
cd (YourDirectory - don't save on the dropbox!)  
Gen_Track_ObjectOrientated_ForTwoCams  
```