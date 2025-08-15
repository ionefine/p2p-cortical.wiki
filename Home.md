# Welcome to the p2p-cortical wiki

This wiki contains descriptions of important functions and a number of usage examples and case studies to help you get going. Many of the files recreate figures in the paper. You may get slightly different figures due to the inherent randomness in the modeling or also possibly slight tweaks made to the model. Go to the functions page for more in depth information on functions. 

## Function Index

| Category                          | Key Functions                                                                                                                                       |
|-----------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------|
| **Trial Definition - temporal properties** | [`define_trial`](https://github.com/ionefine/p2p-cortical/wiki/Functions#define_trial), [`generate_pt`](https://github.com/ionefine/p2p-cortical/wiki/Functions#generate_pt), [`define_temporalparameters`](https://github.com/ionefine/p2p-cortical/wiki/Functions#define_temporalparameters) |
| **Cortical and Visual Space**     | [`define_cortex`](https://github.com/ionefine/p2p-cortical/wiki/Functions#define_cortex), [`define_visualmap`](https://github.com/ionefine/p2p-cortical/wiki/Functions#define_visualmap), [`generate_corticalmap`](https://github.com/ionefine/p2p-cortical/wiki/Functions#generate_corticalmap), [`generate_ef`](https://github.com/ionefine/p2p-cortical/wiki/Functions#generate_ef), [`define_electrodes`](https://github.com/ionefine/p2p-cortical/wiki/Functions#define_electrodes), [`c2v_define_electrodes`](https://github.com/ionefine/p2p-cortical/wiki/Functions#c2v_define_electrodes) |
| **Cortical Response Simulation**  | [`generate_corticalelectricalresponse`](https://github.com/ionefine/p2p-cortical/wiki/Functions#generate_corticalelectricalresponse), [`generate_corticalcell`](https://github.com/ionefine/p2p-cortical/wiki/Functions#generate_corticalcell) |
| **Phosphene Simulation**          | [`generate_phosphene`](https://github.com/ionefine/p2p-cortical/wiki/Functions#generate_phosphene), [`fit_ellipse_to_phosphene`](https://github.com/ionefine/p2p-cortical/wiki/Functions#fit_ellipse_to_phosphene), [`convolve_model`](https://github.com/ionefine/p2p-cortical/wiki/Functions#convolve_model) |
| **Plotting Utilities**            | [`plotretgrid`](https://github.com/ionefine/p2p-cortical/wiki/Functions#plotretgrid), [`plotcortgrid`](https://github.com/ionefine/p2p-cortical/wiki/Functions#plotcortgrid) |
| **Transform Utilities**           | [`v2c_real`](https://github.com/ionefine/p2p-cortical/wiki/Functions#v2c_real), [`c2v_real`](https://github.com/ionefine/p2p-cortical/wiki/Functions#c2v_real), [`v2c_cplx`](https://github.com/ionefine/p2p-cortical/wiki/Functions#v2c_cplx), [`c2v_cplx`](https://github.com/ionefine/p2p-cortical/wiki/Functions#c2v_cplx), [`isValidCortex`](https://github.com/ionefine/p2p-cortical/wiki/Functions#isvalidcortex) |

## p2p_c.m
Contain all p2p_c functions.

## Simulate_Array.m
This code simulates the predicted phosphene for a simple array. The example case simulates an array implanted by Troyk et al. that contain very small electrodes separated by a max of ~1.8 mm. Our model predicts that even when separated by ~1.8 mm, percepts produced by 2 electrodes merge into a single phosphene.
![Even when separated by 1.8 mm the percepts produced by tiny electrodes merge.](https://github.com/ionefine/p2p-cortical/blob/main/wiki_pictures/Simulate_Array.jpg)

## Simulate_Individual_RFs.m
Simple program to define a trial and electrode array and then simulate phosphenes produced for each electrode. 

![phosphenes produced by the different electrodes](https://github.com/ionefine/p2p-cortical/blob/main/wiki_pictures/fig4.jpg)

## Simulate_IndividualRFs_Multiple_Trials.m 
 Simple program to define a trial and electrode array and then simulate  phosphenes produced for each electrode. This version uses genetate_phosphene_multiple and generates phosphenesfrom multiple trials to compare for each electrode

## Phosphene_Sz_vs_Ecc_Simulate
Simulates phosphene size as a function of eccentricity and electrode size.

## Bosking_SizeAmplitude_JNeuro2017.m 
Simulates phosphene size as a function of electrode amplitude

## Bosking_SizeEccentricity_JNeuro2017.m 
Simulates phosphene brightness as a function of electrode location and pulse train

##Fit_Freq_and_Pulse_Width.m 
Fits a variety of frequency and pulse width data, examining how threshold varies with pulse width

## Winawer_Brightness_Neuron2016.m 
Simulates phosphene brightness as a function of electrode location and pulse
train

## Winawer_Size_Neuron2016.m
Simulates phosphene size as a function of electrode location and pulse train

## optUW.m
Holds all support functions for UW optimization functions project.

## fitfunc.m
Holds fitfunc() functions required for optUW fitting functions.


