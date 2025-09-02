Currently, line numbers for links to p2p_c.m are incorrect, so ignore.

## `Function Index`

# Complete Function List

| **Category**                         | **Functions**                                                                                                                                                          |
|--------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Trial Definition & Temporal Props** | `define_trial`, `generate_pt`, `define_temporalparameters`                                                                                                             |
| **Cortical & Visual Space**          | `define_cortex`, `define_electrodes`, `define_visualmap`, `c2v_define_electrodes`, `generate_corticalmap`, `generate_ef`                                               |
| **Cortical Response Simulation**     | `generate_corticalelectricalresponse`, `generate_corticalcell`                                                                                                          |
| **Phosphene Simulation**             | `generate_phosphene`, `generate_phosphene_multiple`                                                                                                                     |
| **Fitting Functions**                | `loop_find_threshold`, `fit_brightness`, `loop_model`, `find_threshold`, `fit_ellipse_to_phosphene`, `fit_phosphene`, `fitElectrodeGrid`                                |
| **Spiking Models**                   | `spike_model`, `integratefire_model`, `convolve_model`, `Na_adapt`, `define_integratefirecells`, `slowgamma`                                                            |
| **Plotting**                         | `plotcortgrid`, `plotretgrid`, `logx2raw`, `logy2raw`, `draw_ellipse`                                                                                                  |
| **Hypothetical Array Simulation**    | `Array_Sim_Location`, `Array_Sim_Plot`, `Array_Sim_GenerateRFmaps`, `Array_Sim_Movie`                                                                                  |
| **Utilities**                        | `gamma`, `nonlinearity`, `v2c_real`, `c2v_real`, `v2c_cplx`, `c2v_cplx`, `isValidCortex`                                                                               |

---
# Trial Definition and Temporal properties

## `define_trial`

**Description**  
creates a pulse train for a given trial. Takes as input: tp - the temporal parameters of the model (at a minimum needs tp.dt, the temporal sampling) and [trl] if you want to preset some trial values. If you don't want to use a temporal model, set the freq to NaN.

```matlab
function trl = define_trial(tp, varargin)
```
**Where to Find Definition**  
[`p2p_c.m`](https://github.com/ionefine/p2p-cortical/blob/main/p2p_c.m)

**Where to Find Example**  
[`Simulate_IndividualRFs.m`](https://github.com/ionefine/p2p-cortical/blob/main/Simulate_IndividualRFs.m#LXX)

---

## `generate_pt`

**Description**  
generate pulse train given trial parameters and temporal model parameters

```matlab
function pt = generate_pt(trl, tp)
```

**Where to Find Definition**  
[`p2p_c.m`](https://github.com/ionefine/p2p-cortical/blob/main/p2p_c.m#L60)

**Where to Find Example**  
[`Simulate_IndividualRFs.m`](https://github.com/ionefine/p2p-cortical/blob/main/Simulate_IndividualRFs.m#LXX)

---

## `define_temporalparameters`

**Description**  


```matlab
function [tp, nc] = define_temporalparameters(varargin)
```

**Where to Find Definition**  
[`p2p_c.m: line 847`](https://github.com/ionefine/p2p-cortical/blob/main/p2p_c.m#L847)

**Where to Find Example**  
[`Simulate_IndividualRFs.m`](https://github.com/ionefine/p2p-cortical/blob/main/Simulate_IndividualRFs.m#LXX)

---

# Cortical and Visual Space

## `define_cortex`

**Description**  
defines the parameters of the cortical sheet and the models that define whatthe receptive fields will look like.

```matlab
function c = define_cortex(c)
```

**Where to Find Definition**  
[`p2p_c.m: line 102`](https://github.com/ionefine/p2p-cortical/blob/main/p2p_c.m#L102)

**Where to Find Example**  
[`Simulate_IndividualRFs.m`](https://github.com/ionefine/p2p-cortical/blob/main/Simulate_IndividualRFs.m#LXX)

---

## `define_electrodes`

**Description**  
Takes in the position of the electrode in visual co-ordinates and pops them onto the cortical surface. Note that there is a 'sister function' c2v_define_electrodes that takes electrodes on the cortical surface and pops them onto the visual space.
```matlab

function [c, v] = define_electrodes(c, v)
```

**Where to Find Definition**  
[`p2p_c.m`](https://github.com/ionefine/p2p-cortical/blob/main/p2p_c.m)

**Where to Find Example**  
[`Simulate_IndividualRFs.m`](https://github.com/ionefine/p2p-cortical/blob/main/Simulate_IndividualRFs.m)

---

## `define_visualmap`

**Description**  
defines the height, width, resolution etc of the visual field that is being simulated

```matlab
function v = define_visualmap(v)
```

**Where to Find Definition**  
[`p2p_c.m`](https://github.com/ionefine/p2p-cortical/blob/main/p2p_c.m)

**Where to Find Example**  
[`Simulate_IndividualRFs.m`](https://github.com/ionefine/p2p-cortical/blob/main/Simulate_IndividualRFs.m)

---

## `c2v_define_electrodes`

**Description**  
If you've defined electrodes on cortex, this projects them into visual space. Note that there is a 'sister function' define_electrodes that takes electrodes in visual space and pops them onto the cortical surface.
```matlab
function v = c2v_define_electrodes(c,v)
```

**Where to Find Definition**  
[`p2p_c.m`](https://github.com/ionefine/p2p-cortical/blob/main/p2p_c.m)

**Where to Find Example**  
[`Simulate_IndividualRFs.m`](https://github.com/ionefine/p2p-cortical/blob/main/Simulate_IndividualRFs.m)

---

## `generate_corticalmap`

**Description**  
creates cortical maps for: ocular dominance (c.ODmap), orientation (c.ORmap), rf size (c.RFsizemap), on vs. off (c.ONOFFmap), distance between on and off subunits, small values represent complex cells, larger represent simple (c.DISTmap)

```matlab
function [c, v] = generate_corticalmap(c, v)
```

**Where to Find Definition**  
[`p2p_c.m`](https://github.com/ionefine/p2p-cortical/blob/main/p2p_c.m)

**Where to Find Example**  
[`Simulate_IndividualRFs.m`](https://github.com/ionefine/p2p-cortical/blob/main/Simulate_IndividualRFs.m)

---

## `generate_ef`

**Description**  
generates an electric field for each electrode on the, cortical surface (can take multiple at a time as input), max electric field is normalized to 1 at this point

```matlab
function [c] = generate_ef(c)
```

**Where to Find Definition**  
[`p2p_c.m`](https://github.com/ionefine/p2p-cortical/blob/main/p2p_c.m)

**Where to Find Example**  
[`Simulate_IndividualRFs.m`](https://github.com/ionefine/p2p-cortical/blob/main/Simulate_IndividualRFs.m)


---

# Cortical Response Simulation

## `generate_corticalelectricalresponse`

**Description**  
generates a percept by taking the sum of receptive fields activated by an electrode (weighed by the current at that point on the cortical surface).The percept is normalized so the max is 1.
```matlab

function [v, c] = generate_corticalelectricalresponse(c, v)
```

**Where to Find Definition**  
[`p2p_c.m`](https://github.com/ionefine/p2p-cortical/blob/main/p2p_c.m)

**Where to Find Example**  
[`Simulate_IndividualRFs.m`](https://github.com/ionefine/p2p-cortical/blob/main/Simulate_IndividualRFs.m)


---

## `generate_corticalcell`

**Description**  
generate RF response at pixel level

```matlab
function RF = generate_corticalcell(ef, pix_idx, c, v)
```

**Where to Find Definition**  
[`p2p_c.m`](https://github.com/ionefine/p2p-cortical/blob/main/p2p_c.m)

**Where to Find Example**  
[`Used in the generate_corticalelectricalresponse function in p2p_c.m`](https://github.com/ionefine/p2p-cortical/blob/main/p2p_c.m)

---
# Phosphene Simulation

## `generate_phosphene`

**Description**  
finds the phosphene trl.max_phosphene corresponding to the brightest moment in time and estimates trl.ellipse which represents the patient drawings. This function will only produce phosphenes from a single trial. You can send in multiple electrodes and it will produce phosphenes all based on the same trial struct.

```matlab
function [trl_array, v] = generate_phosphene(v, tp, trl)
```

**Where to Find Definition**  
[`p2p_c.m`](https://github.com/ionefine/p2p-cortical/blob/main/p2p_c.m)

**Where to Find Example**  
[`Simulate_IndividualRFs.m`](https://github.com/ionefine/p2p-cortical/blob/main/Simulate_IndividualRFs.m)

---

## `generate_phosphene_multiple'

**Description**  
finds the phosphene trl.max_phosphene corresponding to the brightest moment in time and estimates trl.ellipse which represents the patient drawings. This version takes in an array of trial parameters struct and outputs an array of phosphenes for one electrode based on those different trials.

```matlab
function [trl_array,v] = generate_phosphene_multiple(v, tp, trl_array)
```

**Where to Find Definition**  
[`p2p_c.m`](https://github.com/ionefine/p2p-cortical/blob/main/p2p_c.m)

**Where to Find Example**  
[Simulate_IndividualRFs_Multiple_Trials.m](https://github.com/ionefine/p2p-cortical/blob/main/Simulate_IndividualRFs_Multiple_Trials.m#L126)


---

# Fitting Functions

## `loop_find_threshold'

**Description**  
Runs the 'convolve' model to get thresholds based on trials in the table 'T'. returns the SSE and thresholds.  Table must contain fields holding the following parameters for each trial: pw: pulse width (sec), dur: trial duration (sec), freq: pulse frequency (Hz), and amp: amplitude at detection threshold.

```matlab
function [err, thresh] = loop_find_threshold(tp,T, varargin)
```

**Where to Find Definition**  
[`p2p_c.m`](https://github.com/ionefine/p2p-cortical/blob/main/p2p_c.m)

**Where to Find Example**  
[Fit_Freq_and_Pulse_Width.m](https://github.com/ionefine/p2p-cortical/blob/a48a3b2112f4626bd69e0443d17b5b0ad9aed402/Fit_Freq_and_Pulse_Width.m#L93)

---

## `fit_brightness'

**Description**  
This is a cost (error) function used for fitting to brightness data.

```matlab
function err = fit_brightness(tp, T, varargin)
```

**Where to Find Definition**  
[`p2p_c.m`](https://github.com/ionefine/p2p-cortical/blob/main/p2p_c.m)

**Where to Find Example**  
[Winawer_Brightness_Neuron2016.m](https://github.com/ionefine/p2p-cortical/blob/a48a3b2112f4626bd69e0443d17b5b0ad9aed402/Winawer_Brightness_Neuron2016.m#L39)

---

## `loop_model'

**Description**  
 Runs the 'convolve' or 'integratefire' model to get thresholds based on trials in the table 'T'. returns the SSE and thresholds.

```matlab
function [loop_trl] = loop_model(tp,T, varargin)
```

**Where to Find Definition**  
[`p2p_c.m`](https://github.com/ionefine/p2p-cortical/blob/main/p2p_c.m)

**Where to Find Example**  
[Winawer_Size_Neuron2016.m](https://github.com/ionefine/p2p-cortical/blob/a48a3b2112f4626bd69e0443d17b5b0ad9aed402/Winawer_Size_Neuron2016.m#L88)
---
## `find_threshold'

**Description**  
Find amplitudes at threshold with the leaky integrate andfire model. Takes in trial, tp, and optional fitParams and finds and returns the trl.amp for which the max output of the  model for that trial, trial.resp, is equal to fitParams.thr.

```matlab
threshold = find_threshold(trl, tp, varargin)
```

**Where to Find Definition**  
[`p2p_c.m`](https://github.com/ionefine/p2p-cortical/blob/main/p2p_c.m)

**Where to Find Example**  
[`Used in the loop_find_threshhold function in p2p_c.m`](https://github.com/ionefine/p2p-cortical/blob/main/p2p_c.m)

---


## `fit_ellipse_to_phosphene`

**Description**  

```matlab
function p = fit_ellipse_to_phosphene(img,v)
```

**Where to Find Definition**  
[`p2p_c.m:`](https://github.com/ionefine/p2p-cortical/blob/main/p2p_c.m)

**Where to Find Example**  
[`Used in the generate_phosphene function in p2p_c.m`](https://github.com/ionefine/p2p-cortical/blob/main/p2p_c.m)

---


## `fit_phosphene`

**Description**  
finds the standard deviation and mean of the best fitting 2D Gaussian, assumes circularity.


```matlab
function p = fit_phosphene(img,v)
```

**Where to Find Definition**  
[`p2p_c.m:`](https://github.com/ionefine/p2p-cortical/blob/main/p2p_c.m)

**Where to Find Example**  
[Phosphene_Sz_vs_Ecc_Simulate.asv](https://github.com/ionefine/p2p-cortical/blob/a48a3b2112f4626bd69e0443d17b5b0ad9aed402/Phosphene_Sz_vs_Ecc_Simulate.asv#L99)

---

## `fitElectrodeGrid`

**Description**  
Gives a fit of a projected set of phosphenes onto a 6x4 electrode grid by first projecting the phosphenes using the v2c mapping function and then moving and rotating the grid.

```matlab
function [err,predcx,predcy,cx,cy] = fitElectrodeGrid(p,vx,vy)
```

**Where to Find Definition**  
[`p2p_c.m:`](https://github.com/ionefine/p2p-cortical/blob/main/p2p_c.m)

**Where to Find Example**  
[BeauchampFig4.m](https://github.com/ionefine/p2p-cortical/blob/a48a3b2112f4626bd69e0443d17b5b0ad9aed402/BeauchampFig4.m#L74)

---

# Spiking Models

## `spike_model`

**Description**  
There are two variations for predicting neural / perceptual responses to electrical stimulation: convolve and integrate fire. This function takes in tp, trl and variable argument nc if using an integrate and fire 

model
```matlab
   function [trl, nc] = spike_model(tp, trl, varargin)
```

**Where to Find Definition**  
[`p2p_c.m`](https://github.com/ionefine/p2p-cortical/blob/main/p2p_c.m)

**Where to Find Example**  
[Fit_Freq_and_Pulse_Width.m](https://github.com/ionefine/p2p-cortical/blob/a48a3b2112f4626bd69e0443d17b5b0ad9aed402/Fit_Freq_and_Pulse_Width.m#L26)

## `integratefire_model`

**Description**  
 Implements the 'Adaptive Exponential Integrate-and-fire' model (AdEx) which seems to be the gold standard for a flexible model for neural spiking. https://neuronaldynamics.epfl.ch/online/Ch6.S1.html

```matlab
function [trl, nc,v] = integratefire_model(tp, trl, nc)
```

**Where to Find Definition**  
[`p2p_c.m`](https://github.com/ionefine/p2p-cortical/blob/main/p2p_c.m)

**Where to Find Example**  
[`Used in the spike_model function in p2p_c.m`](https://github.com/ionefine/p2p-cortical/blob/main/p2p_c.m)

---

## `convolve_model`

**Description**  
Implements 'finite_element' using the closed-form solution to the response to a pulse   Can be faster than 'finite_element'. Assumes square pulse trains.

```matlab
function trl = convolve_model(tp, trl)
```

**Where to Find Definition**  
[`p2p_c.m`](https://github.com/ionefine/p2p-cortical/blob/main/p2p_c.m)

**Where to Find Example**  
[`Used in the spike_model function in p2p_c.m`](https://github.com/ionefine/p2p-cortical/blob/main/p2p_c.m)

---

## `Na_adapt`

**Description**  
takes the estimate of spiking (spiking strength for the convolve model, spikes across multiple neurons for the integrate fire model and passes through a slow filter that represents the brain

```matlab
   trl = Na_adapt(tp, trl)
```

**Where to Find Definition**  
[`p2p_c.m`](https://github.com/ionefine/p2p-cortical/blob/main/p2p_c.m)

**Where to Find Example**  
[`Used in the integratefire_model function in p2p_c.m`](https://github.com/ionefine/p2p-cortical/blob/main/p2p_c.m)

---

## `define_integratefirecells`

**Description**  
Define cells for the integratefire model.

```matlab
   function nc = define_integratefirecells(varargin)
```

**Where to Find Definition**  
[`p2p_c.m`](https://github.com/ionefine/p2p-cortical/blob/main/p2p_c.m)

**Where to Find Example**  
[`Used in the spike_model function in p2p_c.m`](https://github.com/ionefine/p2p-cortical/blob/main/p2p_c.m)

---

## `slowgamma`

**Description**  
takes the estimate of spiking (spiking strength for the convolve model, spikes across multiple neurons for the integrate fire model and passes through a slow filter that represents the brain

```matlab
   function trl = slowgamma(tp, trl)
```

**Where to Find Definition**  
[`p2p_c.m`](https://github.com/ionefine/p2p-cortical/blob/main/p2p_c.m)

**Where to Find Example**  
[`Used in the spike_model function in p2p_c.m`](https://github.com/ionefine/p2p-cortical/blob/main/p2p_c.m)

---
# Plotting

## `plotcortgrid`

**Description**  
Plot images onto cortocal surface

```matlab
function plotcortgrid(img, c,  varargin)
```

**Where to Find Definition**  
[`p2p_c.m`](https://github.com/ionefine/p2p-cortical/blob/main/p2p_c.m)

**Where to Find Example**  
[SimulateMaps.m](https://github.com/ionefine/p2p-cortical/blob/a48a3b2112f4626bd69e0443d17b5b0ad9aed402/SimulateMaps.m#L39)


---

## `plotretgrid`

**Description**  
Plot image onto retinal surface

```matlab
function plotretgrid(img, v, varargin)
```

**Where to Find Definition**  
[`p2p_c.m`](https://github.com/ionefine/p2p-cortical/blob/main/p2p_c.m)

**Where to Find Example**  
[Simulate_WFMA.m](https://github.com/ionefine/p2p-cortical/blob/a48a3b2112f4626bd69e0443d17b5b0ad9aed402/Simulate_WFMA.m#L89)

---

## `logx2raw`

**Description**  
Converts X-axis labels from log to raw values.

```matlab
function logx2raw(base, precision)
```

**Where to Find Definition**  
[`p2p_c.m`](https://github.com/ionefine/p2p-cortical/blob/main/p2p_c.m)

**Where to Find Example**  
[Winawer_Size_Neuron2016.m](https://github.com/ionefine/p2p-cortical/blob/a48a3b2112f4626bd69e0443d17b5b0ad9aed402/Winawer_Size_Neuron2016.m#L161)
---
## `logy2raw`

**Description**  
Converts Y-axis labels from log to raw values.

```matlab
function logy2raw(base, precision)
```

**Where to Find Definition**  
[`p2p_c.m`](https://github.com/ionefine/p2p-cortical/blob/main/p2p_c.m)

**Where to Find Example**  
[Winawer_Size_Neuron2016.m](https://github.com/ionefine/p2p-cortical/blob/a48a3b2112f4626bd69e0443d17b5b0ad9aed402/Winawer_Size_Neuron2016.m#L161)

---

## `draw_ellipse`

**Description**  
Draw Ellipse

```matlab
function draw_ellipse(trl, figNum, spstr, varargin)
```

**Where to Find Definition**  
[`p2p_c.m`](https://github.com/ionefine/p2p-cortical/blob/main/p2p_c.m)

**Where to Find Example**  
[Winawer_PhosphenePictures_Neuron2016.m](https://github.com/ionefine/p2p-cortical/blob/a48a3b2112f4626bd69e0443d17b5b0ad9aed402/Winawer_PhosphenePictures_Neuron2016.m#L76)

---
# Hypothetical Array Simulation

## `Array_Sim_Location`

**Description**  
Simulates the left visual field (vx should be negative) and right cortex (cx should be positive). Creates various arrays: regular_cortex  - electrodes even on visual cortex, regular_visual field - evenly spaced phosphenes in visual space, optimal - electrode spacing based on phosphene size

```matlab
     function a = Array_Sim_Location(c, a)
```

**Where to Find Definition**  
[`p2p_c.m`](https://github.com/ionefine/p2p-cortical/blob/main/p2p_c.m)

**Where to Find Example** 
[Array_Sim_main.m](https://github.com/ionefine/p2p-cortical/blob/a48a3b2112f4626bd69e0443d17b5b0ad9aed402/Array_Sim_main.m#L102)


---
## `Array_Sim_Plot`

**Description**  
Plots the array in visual space and cortical co-ordinates

```matlab 
    function Array_Sim_Plot(a, c, varargin)
```

**Where to Find Definition**  
[`p2p_c.m`](https://github.com/ionefine/p2p-cortical/blob/main/p2p_c.m)

**Where to Find Example** 
[Array_Sim_main.m](https://github.com/ionefine/p2p-cortical/blob/a48a3b2112f4626bd69e0443d17b5b0ad9aed402/Array_Sim_main.m#L112)

---
## `Array_Sim_GenerateRFmaps`

**Description**  
Creates rfmaps for hypothetical electrode array.

```matlab 
    function rfmaps = Array_Sim_GenerateRFmaps(a, v, c, params, range)
```

**Where to Find Definition**  
[`p2p_c.m`](https://github.com/ionefine/p2p-cortical/blob/main/p2p_c.m)

**Where to Find Example** 
[Array_Sim_main.m](https://github.com/ionefine/p2p-cortical/blob/a48a3b2112f4626bd69e0443d17b5b0ad9aed402/Array_Sim_main.m#L142)

---

## `Array_Sim_Movie`

**Description**  
Simulates what a movie would look like using a given array

```matlab 
    function frame = Array_Sim_Movie(a, params, m)
```

**Where to Find Definition**  
[`p2p_c.m`](https://github.com/ionefine/p2p-cortical/blob/main/p2p_c.m)

**Where to Find Example** 
[Array_Sim_movie.m](https://github.com/ionefine/p2p-cortical/blob/a48a3b2112f4626bd69e0443d17b5b0ad9aed402/Array_Sim_movie.m#L2)

---

# Utilities

## `gamma`

**Description**  
y=gamma(n,k,t), returns a gamma function on vector t, y=(t/k).^(n-1).*exp(-t/k)/(k*factorial(n-1)), which is the result of an n stage leaky integrator.

```matlab
    function y = gamma(n,k,t)
```

**Where to Find Definition**  
[`p2p_c.m`](https://github.com/ionefine/p2p-cortical/blob/main/p2p_c.m)

**Where to Find Example** 
[`Used in the slowgamma function in p2p_c.m`](https://github.com/ionefine/p2p-cortical/blob/main/p2p_c.m)

---

## `nonlinearity`

**Description**  
Adds a nonlinearity. There are many to choose from. 

```matlab
     function y = nonlinearity(tp,x)
```

**Where to Find Definition**  
[`p2p_c.m`](https://github.com/ionefine/p2p-cortical/blob/main/p2p_c.m)

**Where to Find Example** 
[`Used in the spike_model function in p2p_c.m`](https://github.com/ionefine/p2p-cortical/blob/main/p2p_c.m)


---
## `v2c_real`

**Description**  
 takes in real x, y numbers in visual space and returns real x, y positions on the cortical grid
```matlab
function [cx, cy] = v2c_real(c, vx, vy)
```

**Where to Find Definition**  
[`p2p_c.m`](https://github.com/ionefine/p2p-cortical/blob/main/p2p_c.m)

**Where to Find Example**  
[BeauchampFig4.m](https://github.com/ionefine/p2p-cortical/blob/a48a3b2112f4626bd69e0443d17b5b0ad9aed402/BeauchampFig4.m#L90)


---

## `c2v_real`

**Description**  
takes in real x, y numbers on the cortical grid and returns real x, y numbers in visual space

```matlab
function [vx, vy, ok] = c2v_real(c, cx, cy)
```

**Where to Find Definition**  
[`p2p_c.m`](https://github.com/ionefine/p2p-cortical/blob/main/p2p_c.m)

**Where to Find Example**  
[BeauchampFig4.m](https://github.com/ionefine/p2p-cortical/blob/a48a3b2112f4626bd69e0443d17b5b0ad9aed402/BeauchampFig4.m#L113)


---

## `v2c_cplx`


**Description**  
takes in imaginary numbers in visual space and returns imaginary positions in the cortical grid

```matlab
function  w = v2c_cplx(c, z)
```

**Where to Find Definition**  
[`p2p_c.m`](https://github.com/ionefine/p2p-cortical/blob/main/p2p_c.m)

**Where to Find Example**  
[`Used in the generate_corticalmap function in p2p_c.m`](https://github.com/ionefine/p2p-cortical/blob/main/p2p_c.m)

---

## `c2v_cplx`

**Description**  
takes in imaginary numbers in cortical space and returns imaginary positions in visual space. Not all points in cortical space are valid, so invalid cortical points are returned as NaNs in visual space.  'ok' is a logical where 0 is invalid and 1 is valid.

```matlab
function w,ok] = c2v_cplx(c, z)
```

**Where to Find Definition**  
[`p2p_c.m`](https://github.com/ionefine/p2p-cortical/blob/main/p2p_c.m)

**Where to Find Example**  
[`Used in the c2v_real function in p2p_c.m`](https://github.com/ionefine/p2p-cortical/blob/main/p2p_c.m)


---

## `isValidCortex`

**Description**  
Determines which points (cx,cy) are valid in cortical space. Points that fall outside the C-shaped map are invalid.

```matlab
function ok = isValidCortex(c,cx,cy)
```

**Where to Find Definition**  
[`p2p_c.m: line 1764`](https://github.com/ionefine/p2p-cortical/blob/main/p2p_c.m#L1764)

**Where to Find Example**  

