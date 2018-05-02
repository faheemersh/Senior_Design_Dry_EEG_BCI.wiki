Welcome to our wiki!

This is a Capstone Project from the Department of Biomedical Engineering at the University of Houston. The members in this group were Faheem Ershad, Ethan Hart, Zhihe (Harrison) Zhao, and Kaitlyn Robinson.

The objective of this project is to create a working brain-computer interface (BCI) that combines
a dry-electrode EEG headset and online/offline classifier algorithms to control a computer cursor. The
classifier algorithms will extract relevant features from the EEG data using PSD (Power Spectral Density) and CSP (Common Spatial Patterns) and then classify with SVM (Support Vector Machines). An overview of the final BCI system protocol is
shown below.

<a href="https://drive.google.com/uc?export=view&id=17JgiN9Oklb_0ahZ4sjNe4YM8FT2ThyS7"><img src="https://drive.google.com/uc?export=view&id=17JgiN9Oklb_0ahZ4sjNe4YM8FT2ThyS7" style="width: 500px; max-width: 100%; height: auto" title="Click for the larger version." /></a>

The repository contains the following branches with their respective descriptions below. 
### Main branches
* Data: Recorded data using the Cyton 8-channel 32-bit board and Ultracortex Mark III Nova headset from OpenBCI. Used OpenBCI GUI and OpenViBE for data acquisition.
* Two Binary SVM Classifers (offline use only): 
* Online Training and Prediction
* Cursor Control: Has two versions, one for the Left/Right classifier and the other for the Two Binary Classifiers. 

### Supplementary branches
* Archives and Executables
* Streaming via LSL
* Validation
* Streaming to MATLAB directly from Serial Port