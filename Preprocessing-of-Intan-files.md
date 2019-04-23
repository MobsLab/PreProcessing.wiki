# General information

Preprocessing of electrophysiology data refers to two main operations that are performed with the raw data:
* Converting data from the formats of the recording software (Intan software in our case) to the convenient format (Matlab or Python);
* Perform basic conventional transformations of the signal. These transformations are well-established in the community, so you do them now, and do not bother in the future.

Before you start the preprocessing, check that you have two folders:
1. One comes from the Intan software and contains electrophysiology data with the files names such as
* **amplifier.dat**- this is the file with brain signals - the heaviest and the most important of all; (if the merging and ref substraction is already done, the name of this file has to be amplifier_MXXX.dat (XXX=mouse number))
*  **auxiliary.dat** - this file contain 3-axis accelerometer data. Accelerometer is present only on 32 channel headstages, so you will not have this file if you record with 16 channel headstage;
* **digitalin.dat** - this file contains information about your digital inputs. If you have not selected any digital inputs to be recorded, this file would not exist;
*  **supply.dat** - this file contains information about power supply to the recording board. Always exists.
* **time.dat** - this file contains timestamps of the recording. Always exists.
The name of this folder has to end by the date and time of the session : ‘_yymmdd_hhmmss’
2. Another folder comes from the Matlab and the tracking code that you used to control your experiment. It contains video recorded from the camera and **behavResources.mat** with the results of tracking.

If you have both folders and all necessary files, you can start preprocessing. All codes are stored in _Dropbox/PrgMatlab/Processing/_. With these codes you can either preprocess one session of data or concatenate several separate recording sessions.  
***!!! Please have a back-up of the raw data you will preprocess. Raw data will be modified in the preprocessing !!!***

# Enter general information about the experiment

Start preprocessing in the new folder and make it current directory in Matlab. File **ExpeInfo.mat** will be created in this folder: it will contain information about your experiment and preprocessing procedures performed with your data.

Type **GUI_StepOne_ExperimentInfo** in the command line.

![pasted image 0](https://user-images.githubusercontent.com/41677251/56567972-4f46bd00-65b6-11e9-8c1d-99abd349d258.png)
_Figure 1._ Window to enter information about your experiment to be preprocessed. Called by **GUI_StepOne_ExperimentInfo**

Availability of fields will change with completion of the previous ones. 

* **MouseNum** - number of the mouse recorded (what is written on its cage);
* **Mouse strain** - select mouse strain;
* **Experimenter** - select who recorded the mouse (initials indicated: f.e., SB=Sophie Bagur);
* **Date** - format: YYYY MM DD;
* **SessionName** - name of the experiment, it will be placed in the name of the file; Tick SleepSession, if the resulting file contains only sleep.
* **RecordingRoom** - select a room where you’ve recorded the experiment from the list;
* **RecordingEnvironment** - select a recording environment where you’ve recorded the experiment from the list (f.e., UMaze, or HomeCage);
* **CameraType** - select an option: either infrared FLIR camera or LogiTech WebCam;

Those are the the principal fields, without filling them out you will not be able to proceed in preprocessing. There are optional fields that you may fill out if they are relevant. Otherwise, press ‘**I’m done**’ button and ‘**Next Step**’ button.  
Optional fields include:
__________________________________________________
* **Optogenetics** - if you have injected the virus to do optogenetics experiment, please fill out the tab bellow:
* _Virus injected_ - select from the list below;
* _Injection location_ - select from the list below;
* _Fiber location_ - select from the list below;
* _Stimulation intensity_ - enter in the field the value you’ve measured with light-meter;  
Tick **OptoSession** if you perform stimulation in this session.
__________________________________________________
* **Drug Injection** - if your experiment include drug injection, please fill out the tab bellow (you have possibility to enter info about two drugs - if you have only one leave the other one untouched): 
* _Drug injected_ - select from the list below;
* _Dose_ - enter in the field in mg/kg;
* _Injection day_ - enter in the format YYYY MM DD;
* _Injection time_ - enter in the format HH MM;
__________________________________________________
* **Electrical Stimulation** - if your animal is implanted with electrical stimulation electrode, please fill out the tab below (you have possibility to enter info about two stimulation sites - if you have only one leave the other one untouched): 
* _Location_ - select location of stimulation electrode from the list below;
* _Intensity_ - enter in the field in V;  
Tick **StimSession**, if you stimulate during this session;  
__________________________________________________
* **Any general comments?** - here you can describe features and properties of this experiment that have not been described before. Notes, warnings and so forth. This field will be recorded in ‘_Notes_’ field of ‘_General Information_’ tab of XML file.

Press ‘**I’m done**’ button - this will record your answers to _ExpeInfo.mat_. Press ‘**Next Step**’ button, and it will open GUI to enter information about electrophysiology files. 

You also can call it with **GUI_StepTwo_RecordingInfo**.

![pasted image 0 (1)](https://user-images.githubusercontent.com/41677251/56569290-f62c5880-65b8-11e9-8c1c-31b4dc5f5e54.png)
_Figure 2._ Window to enter general information about the identity of the channels recorded. Called by **GUI_StepTwo_RecordingInfo**