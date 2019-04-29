# General rationale

Navigating in ever-expanding ocean of recordings could be hard. To overcome the issue, MOBS came up with the idea of maps that are called **`PathForExperiment`**. These are the lists of locations where all the files relevant for a particular project are stored.  
The lists are the functions that outputs you paths to all relevant folders. For example, this code will give you the locations of all folders containing _BaselineSleep_ recordings in the project _SoMuchScience_.

    Dir = PathForExperiment_SoMuchScience('BaselineSleep');  

To achieve relative comfort in manipulating the paths, several codes exist that treat the paths as sets of variables:
* **PathForExperiment** - the main list for the project in question;
* **RestrictPathForExperiment** leaves only the part of the output of **PathForExperiment** that satisfy to some condition;
* **MergePathForExperiment** merges (_creates a union of_) two outputs of **PathForExperiment**;
* **IntersectPathForExperiment** creates an intersection of two outputs of **PathForExperiment**;
* **RemoveFromPathForExperiment** removes the part of the output of **PathForExperiment** that satisfy to some condition;

Let's talk about each of them in details.

# PathForExperiment is the basis for your manipulations

**The rest should be finished on 06/05/2019**