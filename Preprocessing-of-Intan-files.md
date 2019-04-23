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

