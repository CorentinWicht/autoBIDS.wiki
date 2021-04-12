# autoBIDS

## Downloading the repository
When on the [autoBIDS startup page](https://github.com/CorentinWicht/autoBIDS), start by clicking on ⬇️` Code` on the top right of the screen and then `Download ZIP` to download the whole repository.

This is how the folder structure looks like:
```
📁 [Functions]
 ↳ 📁 [eeglab2021.0]
 ↳ 📃 natsort.m
📁 [ChanLocs]
 ↳ ⚙️  biosemi64.locs
 ↳ ⚙️  biosemi128.xyz
📃 BIDS.m
📃 LICENSE.md
📃 README.md
```
Be sure to run MATLAB with **administrator privileges** to avoid errors related to BIDS metadata generation (see example at the end of the page) and then open the `BIDS.m` script to start.


## Table of Contents

- [autoBIDS](#autobids)
  * [Downloading the repository](#downloading-the-repository)
  * [Table of Contents](#table-of-contents)
  * [Getting Started](#getting-started)
    + [Loading Raw EEG files](#loading-raw-eeg-files)
    + [Loading marker files (optional)](#loading-marker-files--optional-)
    + [Loading channels location file](#loading-channels-location-file)
    + [Preprocessing parameters](#preprocessing-parameters)
    + [BIDS design parameters](#bids-design-parameters)
    + [Participant information excel file](#participant-information-excel-file)
      - [DATA sheet](#data-sheet)
      - [DESC sheet](#desc-sheet)
    + [Loading existing EEGLAB study](#loading-existing-eeglab-study)
    + [EEGLAB GUIs](#eeglab-guis)
      - [Task information](#task-information)
      - [Participant information](#participant-information)
      - [Event information](#event-information)
    + [BIDS export error](#bids-export-error)
    + [BIDS export validation](#bids-export-validation)
  * [Outputs](#outputs)


## Getting Started


### Loading Raw EEG files

The first window that will pop-up will ask you to provide the most upper directory (i.e. the folder containing all subfolders) containing all your raw EEG files. 

[[https://github.com/CorentinWicht/autoBIDS/blob/main/Screenshots/LoadRaw.png]]


### Loading marker files (optional)

This second step enables you to load Biosemi specific marker files (.mrk files) containing triggers information.
This step is optional since they may already be embedded in the raw EEG files and further imported to the EEG.event EEGLAB structure. 

[[https://github.com/CorentinWicht/autoBIDS/blob/main/Screenshots/LoadMrk.png]]


### Loading channels location file

Here you need to provide the channel location file (already provided in the `ChanLocs` 📁 folder for BioSemi 64 and 128 electrodes caps). 

[[https://github.com/CorentinWicht/autoBIDS/blob/main/Screenshots/LoadChanLocs.png]]


### Preprocessing parameters

In this prompt you need to specify:
* How many electrodes were used for the recordings (all provided raw EEG files need to have been recorded with the same number of electrodes!).
* The number corresponding to the reference electrode (this will depend on the channels location file provided in the preceding step).
* The name you would like to give to the study that will be stored in the MATLAB's current folder.
* If you would like to add a delay to all triggers timings loaded from the .mrk files (optional). 

[[https://github.com/CorentinWicht/autoBIDS/blob/main/Screenshots/PreProcParam.png]]


### BIDS design parameters

**This is the most crucial and case-sensitive part of the script.**

This prompt will enable to automatically create the EEGLAB study and autopopulate some of the BIDS information based on the provided raw EEG files names. \
It is divided into 4 categories for which the same principles of matching patterns apply:
* **SUBJECTS**: the unique name of the subjects in your files/folders structure (mandatory)
* **TASKS**: the unique name of the task(s) in your files/folders structure (mandatory to specify at least ONE task)
* **FILES/RUN**: The unique name of the runs if you have divided your task in multiple recordings, e.g. for each block of trials (optional)
* **SESSIONS**: The unique name of the within-subject factor session in your files structure, if any (optional) 

The concept is for each of the category to specify:
* The unique identifier 
* Whether this identifier can be found in files [1], folders [2] or does not exist if not applicable [0] 

Finally, the last entry of the prompt enables you to either let the script autopopulate an excel file to give detailed task and participant information (see prompts below) [1] which is the recommended method, or use EEGLAB GUIs [2], which will be much slower. 

To better illustrate these explanations let's take an example of a raw EEG data structure: 
```
📁 [DATA]
 ↳ 📁 [GNG] 
    ↳ 🧠 Sub1_Ses1_B1.bdf
    ↳ 🧠 Sub1_Ses1_B2.bdf
    ↳ 🧠 Sub1_Ses2_B1.bdf
    ↳ 🧠 Sub1_Ses2_B2.bdf
    ↳ 🧠 Sub2_Ses1_B1.bdf
    ↳ 🧠 Sub2_Ses1_B2.bdf
    ↳ 🧠 Sub2_Ses2_B1.bdf
    ↳ 🧠 Sub2_Ses2_B2.bdf
 ↳ 📁 [NBACK]
    ↳ 🧠 Sub1_Ses1_B1.bdf
    ↳ 🧠 Sub1_Ses1_B2.bdf
    ↳ 🧠 Sub1_Ses2_B1.bdf
    ↳ 🧠 Sub1_Ses2_B2.bdf
    ↳ 🧠 Sub2_Ses1_B1.bdf
    ↳ 🧠 Sub2_Ses1_B2.bdf
    ↳ 🧠 Sub2_Ses2_B1.bdf
    ↳ 🧠 Sub2_Ses2_B2.bdf
```

The design related to this example is the following: 
| DESIGN | MATCHING PATTERN | LOCATION |
| ------ | ------ | ------ |
| 2 subjects (Sub1 and Sub2) | Sub* | 1 [files] | 
| 2 cognitive tasks | GNG;NBACK | 2 [folders] | 
| 2 runs (B1 and B2) | B* | 1 [files] | 
| 2 sessions (Ses1 and Ses2) | Ses* | 1 [files] | 

Hence, based on the example below, the prompt should have been filled accordingly: 

[[https://github.com/CorentinWicht/autoBIDS/blob/main/Screenshots/BIDSDesignParam.png]]


### Participant information excel file

Based on your reply to the last entry of the previous prompt, you may see an excel file pop-up. \
This relate to the participant information that will be exported as part of the BIDS metadata. \
You have the possibility to adjust the automatically filled information (based on previous prompt) and even add or rename columns. \
Importantly, there will be 2 sheets in the excel file:

#### DATA sheet
This sheet contains information specific to each provided file such as Task, session, headcircumference, etc. 
If you make changes to the DATA sheet columns (add and/or modify columns), **YOU NEED TO REPORT THESE CHANGES IN THE DESC SHEET BELOW !** 

[[https://github.com/CorentinWicht/autoBIDS/blob/main/Screenshots/PartExcelDATA.png]]

#### DESC sheet
This sheet contains in each column:
* The name of the variables corresponding to the column names in the `DATA` sheet (SAME ORDER)
* The description of each included variable
* The specification of the levels for each categorical variables. For e.g. if you have coded gender as F and M, you can here specify that it corresponds respectively to Female and Male. The levels should be specified in the alphabetic order (or natural oder if containing letters and numbers).  

[[https://github.com/CorentinWicht/autoBIDS/blob/main/Screenshots/PartExcelDESC.png]]


**Once you are satisfied with your results, press the `OK` button.**

[[https://github.com/CorentinWicht/autoBIDS/blob/main/Screenshots/Wait.png]]


### Loading existing EEGLAB study

Now we are switching to the creating of the EEGLAB study (_for more information see [the EEGLAB wiki](https://eeglab.org/tutorials/10_Group_analysis/study_creation.html)_) \
Here you just need to specify whether you would like to load an existing study or create a new one. 

[[https://github.com/CorentinWicht/autoBIDS/blob/main/Screenshots/LoadStudy.png]]


### EEGLAB GUIs

This part relates to the EEGLAB built-in GUIs for BIDS generation for which detailed information are provided in the BIDS plugin official [wiki page](https://github.com/sccn/bids-matlab-tools/wiki). 

#### Task information

This first GUI will be autopopulated with BioSemi specific information used in the LNS laboratory, feel free to adjust them. 

[[https://github.com/CorentinWicht/autoBIDS/blob/main/Screenshots/TaskInfo.png]]

#### Participant information

Optional: this second GUI will only pop-up if you decided to go with the EEGLAB GUI method [2] in the [BIDS design parameters](#bids-design-parameters) prompt. 

[[https://github.com/CorentinWicht/autoBIDS/blob/main/Screenshots/ParticipantInfo.png]]

#### Event information

This last GUI will always pop-up to help you specify information related to the EEG events. \
Please refer to the BIDS plugin official  [wiki page](https://github.com/sccn/bids-matlab-tools/wiki) for additional information. 

[[https://github.com/CorentinWicht/autoBIDS/blob/main/Screenshots/EventInfo.png]]


### BIDS export error

Finally, this error may pop-up on specific computer will trying to export the BIDS metadata. \
MATLAB cannot delete previous files contained in the `BIDS_EXPORT` folder due to administrator privileges issues. On way to fix this issue is to run MATLAB with administrator privileges or potentially to delete files manually in the `BIDS_EXPORT` folder. 

[[https://github.com/CorentinWicht/autoBIDS/blob/main/Screenshots/ExportBidsError.png]]


### BIDS export validation

👷 _Under construction since the output is currently very messy in MATLAB. An [issue](https://github.com/bids-standard/bids-validator/issues/1262) has recently been opened._ \
In the mean time, this step can be performed outside MATLAB using [BIDS-validator online validation system](https://bids-standard.github.io/bids-validator/).


## Outputs

Once the BIDS metadata generation is done, your folders structure will look as following (only files ending with an asterisk `*` are new):
```
📁 [Functions]
📁 [ChanLocs]
 ↳ ⚙️  biosemi64.locs
 ↳ ⚙️  biosemi128.xyz
📁 [TEMP]*
 ↳ 🧠  Sub1_Ses1_B1.set*
 ↳ 🧠  Sub1_Ses1_B2.set*
 ↳ 🧠  ...
📁 [BIDS_EXPORT]*
 ↳ 📁 [code]* 
 ↳ 📁 [stimuli]*
 ↳ 📁 [sub-001]*  
    ↳ 📁 [ses-01]*  
       ↳ 📁 [eeg]*  
    ↳ 📁 ...
 ↳ 📁 [sub-002]*  
    ↳ 📁 ... 
 ↳ 📃 dataset_description.json*
 ↳ 📃 participants.json* 
 ↳ 📃 participants.tsv*
📃 Study.study*
📃 BIDS.m
📃 LICENSE.md
📃 README.md
📃 ParticipantInfo_BIDS.xlsx*
```

The `BIDS_EXPORT` 📁 folder and its subfolders contain all the BIDS metadata. \
In the `code` 📁 subfolder you should now manually place your analyses code. \
In the `stimuli` 📁 subfolder you should now manually place anything related to stimuli (e.g. cognitive tasks, stimuli randomization sheets, etc). \

Finally, the `TEMP` 📁 folder is linked to the `Study.study` 📃 file and contains respectively the study data and information. Since the folder can be very heavy, it can be deleted after successfully running the script if you don't want to keep the study for another purpose (e.g. statistical analyses in EEGLAB).
