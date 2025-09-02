# Welcome to the p2p-cortical wiki

This wiki contains descriptions of important functions and a number of usage examples and case studies to help you get going. Many of the files recreate figures in the paper. You may get slightly different figures due to the inherent randomness in the modeling or also possibly slight tweaks made to the model. Go to the functions page for more in depth information on functions. 

## Function Index

# Function Index

| **Category**                         | **Functions** |
|--------------------------------------|---------------|
| **Trial Definition & Temporal Props** | [define_trial](Functions#define_trial), [generate_pt](Functions#generate_pt), [define_temporalparameters](Functions#define_temporalparameters) |
| **Cortical & Visual Space**          | [define_cortex](Functions#define_cortex), [define_electrodes](Functions#define_electrodes), [define_visualmap](Functions#define_visualmap), [c2v_define_electrodes](Functions#c2v_define_electrodes), [generate_corticalmap](Functions#generate_corticalmap), [generate_ef](Functions#generate_ef) |
| **Cortical Response Simulation**     | [generate_corticalelectricalresponse](Functions#generate_corticalelectricalresponse), [generate_corticalcell](Functions#generate_corticalcell) |
| **Phosphene Simulation**             | [generate_phosphene](Functions#generate_phosphene), [generate_phosphene_multiple](Functions#generate_phosphene_multiple) |
| **Fitting Functions**                | [loop_find_threshold](Functions#loop_find_threshold), [fit_brightness](Functions#fit_brightness), [loop_model](Functions#loop_model), [find_threshold](Functions#find_threshold), [fit_ellipse_to_phosphene](Functions#fit_ellipse_to_phosphene), [fit_phosphene](Functions#fit_phosphene), [fitElectrodeGrid](Functions#fitelectrodegrid) |
| **Spiking Models**                   | [spike_model](Functions#spike_model), [integratefire_model](Functions#integratefire_model), [convolve_model](Functions#convolve_model), [Na_adapt](Functions#na_adapt), [define_integratefirecells](Functions#define_integratefirecells), [slowgamma](Functions#slowgamma) |
| **Plotting**                         | [plotcortgrid](Functions#plotcortgrid), [plotretgrid](Functions#plotretgrid), [logx2raw](Functions#logx2raw), [logy2raw](Functions#logy2raw), [draw_ellipse](Functions#draw_ellipse) |
| **Hypothetical Array Simulation**    | [Array_Sim_Location](Functions#array_sim_location), [Array_Sim_Plot](Functions#array_sim_plot), [Array_Sim_GenerateRFmaps](Functions#array_sim_generaterfmaps), [Array_Sim_Movie](Functions#array_sim_movie) |
| **Utilities**                        | [gamma](Functions#gamma), [nonlinearity](Functions#nonlinearity), [v2c_real](Functions#v2c_real), [c2v_real](Functions#c2v_real), [v2c_cplx](Functions#v2c_cplx), [c2v_cplx](Functions#c2v_cplx), [isValidCortex](Functions#isvalidcortex) |


# Files to look at to get started
Take a look at some of the files below to help get you started with using the p2p_c library. You can also look at the figures in the paper and their associated files if you want to simulate something similar.

## [p2p_c.m ](https://github.com/ionefine/p2p-cortical/blob/main/p2p_c.m)
This is the main file with pretty much all the important p2p_c functions.

## [Simulate_Array.m](https://github.com/ionefine/p2p-cortical/blob/main/Simulate_Array.m)
This code simulates the predicted phosphene for a simple array. The example case simulates an array implanted by Troyk et al. that contains very small electrodes separated by a max of ~1.8 mm. Our model predicts that even when separated by ~1.8 mm, percepts produced by 2 electrodes merge into a single phosphene.

<img src="https://github.com/ionefine/p2p-cortical/blob/main/wiki_pictures/Simulate_Array.jpg" width="600">

## [Simulate_Individual_RFs.m](https://github.com/ionefine/p2p-cortical/blob/main/Simulate_Individual_RFs.m)
This is a simple program to define a trial and electrode array and then simulate phosphenes produced for each electrode. This is a good one to start with to get a feel for how to use the basic functions

<img src="https://github.com/ionefine/p2p-cortical/blob/main/wiki_pictures/fig4.jpg" width="600">

## [Simulate_IndividualRFs_Multiple_Trials.m](https://github.com/ionefine/p2p-cortical/blob/main/Simulate_IndividualRFs_Multiple_Trials.m)
This is a simple program to define a trial and electrode array and then simulate phosphenes produced for each electrode. It is very similar to  Simulate_Individual_RFs.m, but differes in that this version uses generate_phosphene_multiple and generates phosphenes from multiple trials to compare for each electrode. 

## [SimulateMaps.m](https://github.com/ionefine/p2p-cortical/blob/main/SimulateMaps.m)
This file can show you how to simulate and plot maps (ex. simulation of ocular dominance, orientation, & on-off organization, etc.) + some simple example individual RFs in V1. It was used for Figure 2 in the paper. 

<img src="https://github.com/ionefine/p2p-cortical/blob/main/wiki_pictures/41598_2024_65337_Fig2_HTML.jpg" width="400">


## [Array_Sim_call.m](https://github.com/ionefine/p2p-cortical/blob/main/Array_Sim_call.m), [Array_Sim_main.m](https://github.com/ionefine/p2p-cortical/blob/main/Array_Sim_main.m), and [Array_Sim_movie.m](https://github.com/ionefine/p2p-cortical/blob/main/Array_Sim_movie.m).
These files can show you how to simulate various electrode arrays and examine what the perceptual experience would be from a video. They were used for Figure 8 in the paper. 

<img src="https://github.com/ionefine/p2p-cortical/blob/main/wiki_pictures/41598_2024_65337_Fig8_HTML.jpg" width="400">

## [Fit_Freq_and_Pulse_Width.m](https://github.com/ionefine/p2p-cortical/blob/main/Fit_Freq_and_Pulse_Width.m) and [Winawer_Brightness_Neuron2016.m](https://github.com/ionefine/p2p-cortical/blob/main/Winawer_Brightness_Neuron2016.m)
Fit_Freq_and_Pulse_Width.m fits a variety of frequency and pulse width data, examining how threshold varies with pulse width. Winawer_Brightness_Neuron2016.m simulates phosphene brightness as a function of electrode location and pulse
train and compares simulations to patient reported data.

<img src="https://github.com/ionefine/p2p-cortical/blob/main/wiki_pictures/41598_2024_65337_Fig3_HTML.jpg" width="400">

## [Phosphene_Sz_vs_Ecc_Simulate](https://github.com/ionefine/p2p-cortical/blob/main/Array_Sim_call.m) 
Simulates phosphene size as a function of eccentricity and electrode size. There are also other files that simulate phosphene size as a function of a variety of parameters like Bosking_SizeAmplitude_JNeuro2017.m, Winawer_Size_Neuron2016.m, and Bosking_SizeEccentricity_JNeuro2017.m.

## [optUW.m](https://github.com/ionefine/p2p-cortical/blob/main/optUW.m) 
Holds all support functions for UW optimization functions project. This contains a very helpful interface to MATLAB's 'fminsearch' function. The file also fitfunc.m contains functions required for optUW fitting functions. 

## There are good ones to get you started, but there are others that produce some of the other figures in the paper or simulate other interesting things. 



