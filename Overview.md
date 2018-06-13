# Brain computer interface (BCI) using dry electrode EEG
This is a 2017/2018 Capstone Project from the Department of Biomedical Engineering at the University of Houston. The members of this team were <a href="https://www.linkedin.com/in/faheem-ershad/">Faheem Ershad</a>, Ethan Hart, <a href="mailto:zhao.zhihe96@gmail.com">Zhihe (Harrison) Zhao</a>, and Kaitlyn Robinson. Our advisors were <a href="mailto:sridhar@indusinstruments.com">Dr. Sridhar Madala</a>, CEO of Indus Instruments (Webster, TX) and <a href="mailto:jtfranci@central.uh.edu">Dr. Joe Francis</a>, Associate Professor in the Department of Biomedical Engineering at the University of Houston (Houston, TX). <a href="mailto:mbadriah@central.uh.edu">Mohammad Badri</a>, <a href="mailto:tdnguyen30@uh.edu">Thinh Nguyen</a>, and Tom Potter (graduate students at the time of writing) provided unwavering support to the group throughout the duration of the project and we thank them and our advisors for their guidance.

The objective of this project was to create a working brain-computer interface (BCI) that combines
a dry-electrode EEG headset and online/offline classifier algorithms to control a computer cursor. The
classifier algorithms will extract relevant features from the EEG data using PSD (Power Spectral Density) and CSP (Common Spatial Patterns) and then classify with SVMs (Support Vector Machines). An overview of the final process is
shown below. 

<a href="https://drive.google.com/uc?export=view&id=17JgiN9Oklb_0ahZ4sjNe4YM8FT2ThyS7"><img src="https://drive.google.com/uc?export=view&id=17JgiN9Oklb_0ahZ4sjNe4YM8FT2ThyS7" style="width: 500px; max-width: 100%; height: auto" title="Click for the larger version." /></a>

## Hardware
* 3D printed headset connected to a Cyton Biosensing board (32 bit, 8 channel) with 5 reusable, spiky, dry electrodes over Fc1, Fc2, C3, C4, and Cz from the 10-20 system for EEG
* Cyton board connects to PC via USB RFDuino radio dongle

## Software
* OpenViBE for data acquisition and offline analysis
* MATLAB for feature extraction and classification
* MATLAB for robot cursor control and corresponding GUI

Two versions of classifiers were made for online prediction of left/right/non- hand movement. The first was a left/right classifier. The second had a not moving/moving classifier followed by a left/right classifier. The diagram for this is shown here.

<a href="https://drive.google.com/uc?export=view&id=1kDKubkP4cgarniRMK6AgXolWQsinDjSh"><img src="https://drive.google.com/uc?export=view&id=1kDKubkP4cgarniRMK6AgXolWQsinDjSh" style="width: 500px; max-width: 100%; height: auto" title="Click for the larger version." /></a>

Check out the <a href="https://github.com/faheemersh/Senior_Design_Dry_EEG_BCI/wiki/Branches">Branches</a> Wiki page next!