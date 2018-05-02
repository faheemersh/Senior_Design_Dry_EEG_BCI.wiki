# Overview
This is a 2017/2018 Capstone Project from the Department of Biomedical Engineering at the University of Houston. The members of this team were Faheem Ershad, Ethan Hart, Zhihe (Harrison) Zhao, and Kaitlyn Robinson. Their advisors were Dr. Sridhar Madala, CEO of Indus Instruments (Webster, TX) and Dr. Joe Francis, Associate Professor in the Department of Biomedical Engineering at the University of Houston (Houston, TX).

The objective of this project was to create a working brain-computer interface (BCI) that combines
a dry-electrode EEG headset and online/offline classifier algorithms to control a computer cursor. The
classifier algorithms will extract relevant features from the EEG data using PSD (Power Spectral Density) and CSP (Common Spatial Patterns) and then classify with SVM (Support Vector Machines). An overview of the final BCI system protocol is
shown below. 

<a href="https://drive.google.com/uc?export=view&id=17JgiN9Oklb_0ahZ4sjNe4YM8FT2ThyS7"><img src="https://drive.google.com/uc?export=view&id=17JgiN9Oklb_0ahZ4sjNe4YM8FT2ThyS7" style="width: 500px; max-width: 100%; height: auto" title="Click for the larger version." /></a>

## Hardware
* 3D printed headset connected to a Cyton Biosensing board (32 bit, 8 channel) with 5 reusable, spiky, dry electrodes 
* Cyton board connects to PC via USB RFDuino radio dongle

## Software
* OpenViBE for data acquisition and offline analysis
* MATLAB for feature extraction and classification
* MATLAB for robot cursor control and corresponding GUI

Two versions of classifiers were made for online prediction of left/right/non- hand movement. The first was a left/right classifier. The second had a not moving/moving classifier followed by a left/right classifier. The diagram for this is shown here.

<a href="https://drive.google.com/uc?export=view&id=1kDKubkP4cgarniRMK6AgXolWQsinDjSh"><img src="https://drive.google.com/uc?export=view&id=1kDKubkP4cgarniRMK6AgXolWQsinDjSh" style="width: 500px; max-width: 100%; height: auto" title="Click for the larger version." /></a>

# Running Online Classifiers
Note: this is just for the Two Binary classifiers version, the Left/Right version follows a similar procedure.


# Running the Cursor Control
Note: this is just for the Two Binary classifiers version, the Left/Right version follows a similar procedure.
