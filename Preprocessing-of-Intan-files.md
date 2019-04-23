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

* **NumWidebandChannels** - enter how many channels you have recorded. Usually, you record 16 or 32 channels, but the number could be any (if you supressed recording of some channels, f.e.);
* Tick **Are there spikes to process** if you have spikes to process. This box checked will allow you to describe spike groups later, which will not happen if this box is not checked;
* **NumAcceleroChannels** - choose how many accelerometer channels you have. 0 if you recorded with 16-channel headstage, or chose not to record accelerometer on other headstages. 3 if you recorded with 32-channel headstage, 6 if you recorded with 2 32-channel headstages, etc.
* **NumDigChannels** - enter number of digital channels - it is 0 (if you did not record them) or 1 (if you did). Real number of channels is encoded in **NumDigitalInputs** - enter there how many inputs you have opened in the Intan Software to record. If you press on ‘**? Digin ?**’ yellow button, you will see help. To close it, press on the button again.
* **NumAnalogChannels** - enter number of analog channels you recorded.

Press ‘**I’m done**’ button - this will record your answers to _ExpeInfo.mat_.

To assign real-world identity to each of your channels, press **Channel Identity**. 

![pasted image 0 (2)](https://user-images.githubusercontent.com/41677251/56569838-0c86e400-65ba-11e9-90f4-4fe8f77484af.png)
_Figure 3._ Window to enter identities of electrophysiological channels. Called by **Channel Identity**. Note small window in the upper right corner. It is called by pressing on **Apply Same Info to Multiple Channels**. See text for description

You will see the window with three rows of drop-down menus - each row corresponds to one channel you have. In the first column, you indicate which structure this channel corresponds to (for full list, see below). In the second column, you indicate whether the wire is in the right ot left hemisphere (or NaN - not applicable). In the third column, you indicate position of the electrode on the dorsal-ventral axis:
* **EEG (-1)** when you record from above the dura mater;
* **ECOG (0)** when you record from the surface of the skull;
* **Sup (1)** when you record from the superficial layer;
* **Mid (2)** when you record from the middle layer;
* **Deep (3)** when you record from the deep layer’
* **NaN** - not applicable.

Let’s go through possible options in the first column that describe structures:
* **Nthg** - when the hole on the EIB is empty, or the channel is lost. This option will paint the row black;
* **dHPC** - dorsal hippocampus. This option will paint the row light blue.
* **vHPC** - ventral hippocampus. This option will paint the row light blue.
* **CA2** - This option will paint the row light blue.
* **CA3** - This option will paint the row light blue.
* **DenG** - dentate gyrus. This option will paint the row light blue.
* **PFCx** - prefrontal cortex. This option will paint the row red.
* **PaCx** - parietal cortex. This option will paint the row orange.
* **MoCx** - motor cortex. This option will paint the row orange.
* **AuCx** - auditory cortex. This option will paint the row orange.
* **Bulb** - olfactory bulb. This option will paint the row dark blue.
* **PiCx** -  piriform cortex. This option will paint the row blue.
* **VLPO** of hypothalamus. This option will paint the row purple.
* **NRT** - nucleus reticularis of thalamus. This option will paint the row violet.
* **AuTh** - auditory thalamus. This option will paint the row orange.
* **TT** - tenium tecta. This option will paint the row blue.
* **Amyg** - amygdala. This option will paint the row green.
* **EKG** - electrocardiogram. This option will paint the row yellow.
* **EMG** - electromyogram. This option will paint the row yellow.
* **EOG** - electrooculogram. This option will paint the row yellow.
* **Ref** - reference. This option will paint the row transparent. 
* **Accelero** - accelerometer. This option will paint the row gray.
* **Stimulator** - stimulator channel from online place decoding software. This option will paint the row pink.
* **Respi** - respiration recorded in plethysmograph (or with thermocouple). This option will paint the row pink.
* **LaserInput** - channel of stimulation laser - optogenetics. This option will paint the row pink.
* **Digin** - digital input channel. This option will paint the row pink.
* **AnalogInput** - This option will paint the row pink.

In the second column, you have to define whether the wire in question is in the left or hemisphere. The third option is NaN.  
You can also press ‘Apply Same Info to Multiple Channels’ and define several channels with the same information.


After you have defined the identities of each electrophysiological channel, you will be asked to provide the identities digital inputs you have recorded. After pressing ‘**Digital Channel Identity**’ button, the window will open with drop-down menus (their number will be equal to the number you have indicated in **NumDigitalInputs** field). 

![pasted image 0 (3) (1)](https://user-images.githubusercontent.com/41677251/56571462-4ad1d280-65bd-11e9-8fb0-22aacf3c6e51.png) 
_Figure 4._ Window to enter identities of digital channels. Called by **Digital Channel Identity**.

Please select the identity if each digital input from the following list:
* **ONOFF** - input that records switching on and off the recording of the data during the experiment;
* **STIM** - input that records stimulation events;
* **CS+WN** - conditioned stimulus being white noise sound paired with an unconditioned stimulus;
* **CS+Tone** - conditioned stimulus being pure tone sound paired with an unconditioned stimulus;
* **CS-WN** - conditioned stimulus being white noise sound unpaired with an unconditioned stimulus;
* **CS-Tone** - conditioned stimulus being pure tone sound unpaired with an unconditioned stimulus;
* **DeltaTone** - input that records sound tones delivered in response to the detection of the delta wave;
* **CAMERASYNC** - input that records pulses that are meant to serve as a means of video-electrophy synchronization ;
* **Laser** - input that records laser activity (optogenetics experiment);
* **Shock** - input that records electrical shock events;
* **NaN** - nothing on this input;
* **OdorON** - input that records the onset of odor delivery;
* **OdorOFF** - input that records the offset of odor delivery. 

After you have recorded the identities, you can indicate the channels that will be used in the analysis later. The idea of this procedure is to select only the best channels which you are sure contain meaningful information for your analysis. For example, if your ECG wire is very noisy and often it’s not possible to see QRS-complexes, you would not want to include it in the analysis. Likewise, if you don’t see ripples on the channel that you thought you have inserted in the pyramidal layer of the hippocampus, there is no reason to mark it as a hippocampal channel with ripples (dHPC_rip).

To call this pop-up window, press ‘**ChannelsToAnalyze**’ button. You will see the following interface:

![pasted image 0 (4) (1)](https://user-images.githubusercontent.com/41677251/56571732-da778100-65bd-11e9-8031-f74a299ea071.png)
_Figure 5._ Window to enter channels that are good for analysis. Called by **ChannelsToAnalyze**

