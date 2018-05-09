# Running the Online Classifiers
Note: this is just for the Two Binary classifiers version, the Left/Right version follows a similar procedure.

1. Setup OpenViBE if you have not already. Follow [this link](http://openvibe.inria.fr/drivers-openbci/) from OpenViBE's website or [this link](http://docs.openbci.com/3rd%20Party%20Software/03-OpenViBE) from OpenBCI's website. The instructions have also been copied to the README of the [Custom-OpenViBE-Scenarios branch](https://github.com/faheemersh/Senior_Design_Dry_EEG_BCI/tree/Custom-OpenViBE-Scenarios) should the link be removed/changed. We used version 2.0.1.

2. Turn on the Cyton Board and plug in the dongle to the computer.
<a href="https://drive.google.com/uc?export=view&id=1j67-qf7PX4X78ROHtoZyYRjv-Qr06ktU"><img src="https://drive.google.com/uc?export=view&id=1j67-qf7PX4X78ROHtoZyYRjv-Qr06ktU" style="width: 500px; max-width: 100%; height: auto" title="Click for the larger version." /></a>

3. Run the OpenViBE acquisition program. Click on connect, then play. There should be a red LED on the dongle beside the blue LED. <a href="https://drive.google.com/uc?export=view&id=1W15tFUlFO_pn1stFJ6xP6fyY_T0ZAkSM"><img src="https://drive.google.com/uc?export=view&id=1W15tFUlFO_pn1stFJ6xP6fyY_T0ZAkSM" style="width: 500px; max-width: 100%; height: auto" title="Click for the larger version." /></a>

4. Download [this scenario](https://github.com/faheemersh/Senior_Design_Dry_EEG_BCI/blob/Custom-OpenViBE-Scenarios/mi-csp-0-signal-monitoring-openbci.xml) which has been customized from the provided OpenViBE scenarios and save it in the directory shown in the screenshot below. Run the OpenViBE Designer. Click on File, then open. Navigate to the path shown below, select the scenario you downloaded, and then click open. 
<a href="https://drive.google.com/uc?export=view&id=1sVQe7BljVZlJva6f-jdW7eKV90dHGkOk"><img src="https://drive.google.com/uc?export=view&id=1sVQe7BljVZlJva6f-jdW7eKV90dHGkOk" style="width: 500px; max-width: 100%; height: auto" title="Click for the larger version." /></a>

5. This is what the customized scenario looks like. You'll notice that when comparing this to the original file, the channel selector, two temporal filters (Notch for 60 Hz, Bandpass between 8-30 Hz), and LSL Export (Gipsa) boxes have been added. 
<a href="https://drive.google.com/uc?export=view&id=1Zg7cNKB49mJbMSldHkS_g01OVfMIgJ9c"><img src="https://drive.google.com/uc?export=view&id=1Zg7cNKB49mJbMSldHkS_g01OVfMIgJ9c" style="width: 500px; max-width: 100%; height: auto" title="Click for the larger version." /></a>

6. Click on the play icon to run the scenario. Wait until the raw and filtered signals show up. Once the raw signals can be observed and appear to be stable, move on to the next step.
<a href="https://drive.google.com/uc?export=view&id=1bMHwVHArgAuFCJQ9NLxQiuZYAwmdUemy"><img src="https://drive.google.com/uc?export=view&id=1bMHwVHArgAuFCJQ9NLxQiuZYAwmdUemy" style="width: 500px; max-width: 100%; height: auto" title="Click for the larger version." /></a>

7. The Cursor Control GUI was made to work with 100% scaling. Different computers will have different recommended scaling, but change your scaling to 100% if it isn't already that. For Windows user (specifically Windows 10), go to the desktop screen, right-click, select Display Settings, and choose 100% under the Scale and layout section.
<a href="https://drive.google.com/uc?export=view&id=1njW3f6zLTjqzvl0cjqUHtIq6ln_NvncP"><img src="https://drive.google.com/uc?export=view&id=1njW3f6zLTjqzvl0cjqUHtIq6ln_NvncP" style="width: 500px; max-width: 100%; height: auto" title="Click for the larger version." /></a>

8. Download all the cursor control files from the Two Binary Classifiers folder in the [Cursor-control branch](https://github.com/faheemersh/Senior_Design_Dry_EEG_BCI/tree/Cursor-control). Open CursorMovement.m in MATLAB (using R2018a at the time of writing). Then run the script. 
<a href="https://drive.google.com/uc?export=view&id=1JsW5LvW8oK4aEnSem19Zlw-xVMEiEHD4"><img src="https://drive.google.com/uc?export=view&id=1JsW5LvW8oK4aEnSem19Zlw-xVMEiEHD4" style="width: 500px; max-width: 100%; height: auto" title="Click for the larger version." /></a>

9. Download all the files in the Two Binary Classifiers folder in the [Online-Training-and-Prediction branch](https://github.com/faheemersh/Senior_Design_Dry_EEG_BCI/tree/Online-Training-and-Prediction). Open another instance of MATLAB. Then open the file SynchronousNLRClassifierFinal.m, which was built using the ReceiveData.m example provided in the Lab Streaming Layer (LSL) MATLAB examples. This step assumes that you have LSL setup. If you do not have this setup, please see the [Streaming-via-LSL branch](https://github.com/faheemersh/Senior_Design_Dry_EEG_BCI/tree/Streaming-via-LSL). To change the training time, alter the variables trialtime, traintime (recommended to be a multiple of trialtime*numtrials plus 1), and startprediction (recommended to be a multiple of plus 8). These additions account for a one second delay of the training to start and allow enough time for the classifier to be trained between training and prediction.
<a href="https://drive.google.com/uc?export=view&id=15JEvcB-kZYV4KpnLQ-vULHJco9_DJGjB"><img src="https://drive.google.com/uc?export=view&id=15JEvcB-kZYV4KpnLQ-vULHJco9_DJGjB" style="width: 500px; max-width: 100%; height: auto" title="Click for the larger version." /></a>

During Training Session
<a href="https://drive.google.com/uc?export=view&id=1ERe0BNmEwhcMjj2zQIHVH5-bdNECD2v8"><img src="https://drive.google.com/uc?export=view&id=1ERe0BNmEwhcMjj2zQIHVH5-bdNECD2v8" style="width: 500px; max-width: 100%; height: auto" title="Click for the larger version." /></a>

During Online Prediction
<a href="https://drive.google.com/uc?export=view&id=1PbwbcnHfgSunVz8mba4mbDxbFr3yumsL"><img src="https://drive.google.com/uc?export=view&id=1PbwbcnHfgSunVz8mba4mbDxbFr3yumsL" style="width: 500px; max-width: 100%; height: auto" title="Click for the larger version." /></a>

Stopping the prediction
<a href="https://drive.google.com/uc?export=view&id=1xYegIUzcTx6RC5LyF18V1NoT5nrvob10"><img src="https://drive.google.com/uc?export=view&id=1xYegIUzcTx6RC5LyF18V1NoT5nrvob10" style="width: 500px; max-width: 100%; height: auto" title="Click for the larger version." /></a>