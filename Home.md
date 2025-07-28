# Welcome to the p2p-cortical wiki

This wiki contains descriptions of important functions and a number of usage examples and case studies to help you get going. Go to the functions page for more in depth information on functions. 

## Function Index

| Category                          | Key Functions                                                                                                                                       |
|-----------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------|
| **Trial Definition - temporal properties** | [`define_trial`](https://github.com/ionefine/p2p-cortical/wiki/Functions#generate_pt), [`generate_pt`](https://github.com/ionefine/p2p-cortical/wiki/Functions#generate_pt), [`define_temporalparameters`](https://github.com/ionefine/p2p-cortical/wiki/Functions#define_temporalparameters)                                |
| **Cortical and Visual Space**     | [`define_cortex`](Functions/define_cortex), [`define_visualmap`](Functions/define_visualmap), [`generate_corticalmap`](Functions/generate_corticalmap), [`generate_ef`](Functions/generate_ef), [`define_electrodes`](Functions/define_electrodes), [`c2v_define_electrodes`](Functions/c2v_define_electrodes) |
| **Cortical Response Simulation**  | [`generate_corticalelectricalresponse`](Functions/generate_corticalelectricalresponse), [`generate_corticalcell`](Functions/generate_corticalcell)                                    |
| **Phosphene Simulation**          | [`generate_phosphene`](Functions/generate_phosphene), [`fit_ellipse_to_phosphene`](Functions/fit_ellipse_to_phosphene), [`convolve_model`](Functions/convolve_model)                 |
| **Plotting Utilities**            | [`plotretgrid`](Functions/plotretgrid), [`plotcortgrid`](Functions/plotcortgrid)                                                                 |
| **Transform Utilities**           | [`v2c_real`](Functions/v2c_real), [`c2v_real`](Functions/c2v_real), [`v2c_cplx`](Functions/v2c_cplx), [`c2v_cplx`](Functions/c2v_cplx), [`isValidCortex`](Functions/isValidCortex)     



## Simulate_Array.m
This code simulates the predicted phosphene for a simple array. The example case simulates an array implanted by Troyk et al. that contain very small electrodes separated by a max of ~1.8 mm. Our model predicts that even when separated by ~1.8 mm, percepts produced by 2 electrodes merge into a single phosphene.
![Even when separated by 1.8 mm the percepts produced by tiny electrodes merge.](https://github.com/ionefine/p2p-cortical/blob/main/wiki_pictures/Simulate_Array.jpg)

## Simulate_Individual_RFs.m
Simple program to define a trial and electrode array and then simulate phosphenes produced for each electrode. 

