Currently, line numbers for links to p2p_c.m are incorrect, so ignore.

## `Function Index`

| Category                  | Key Functions                                                                                   |
|---------------------------|--------------------------------------------------------------------------------------------------|
| **Trial Definition - temporal properties** | [`define_trial`](#define_trial), [`generate_pt`](#generate_pt), [`define_temporalparameters`](#define_temporalparameters) |
| **Cortical and Visual Space** | [`define_cortex`](#define_cortex), [`define_visualmap`](#define_visualmap),[`generate_corticalmap`](#generate_corticalmap), [`generate_ef`](#generate_ef), [`define_electrodes`](#define_electrodes),[`c2v_define_electrodes`](#c2v_define_electrodes)|
| **Cortical Response Simulation**  | [`generate_corticalelectricalresponse`](#generate_corticalelectricalresponse), [`generate_corticalcell`](#generate_corticalcell)                                               |
| **Phosphene Simulation**  | [`generate_phosphene`](#generate_phosphene), [`fit_ellipse_to_phosphene`](#fit_ellipse_to_phosphene), [`convolve_model`](#convolve_model) |
| **Plotting Utilities**    | [`plotretgrid`](#plotretgrid), [`plotcortgrid`](#plotcortgrid)                                  |
| **Transform Utlities**   | [`v2c_real`](#v2c_real), [`c2v_real`](#c2v_real), [`v2c_cplx`](#v2c_cplx), [`c2v_cplx`](#c2v_cplx), [`isValidCortex`](#isvalidcortex)|

---

## `define_trial`

**Description**  
creates a pulse train for a given trial. Takes as input: tp - the temporal parameters of the model (at a minimum needs tp.dt, the temporal sampling) and [trl] if you want to preset some trial values. If you don't want to use a temporal model, set the freq to NaN.

```matlab
function trl = define_trial(tp, varargin)
```
**Where to Find Definition**  
[`p2p_c.m: line 16`](https://github.com/ionefine/p2p-cortical/blob/main/p2p_c.m#L16)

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
[`p2p_c.m: line 60`](https://github.com/ionefine/p2p-cortical/blob/main/p2p_c.m#L60)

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

## `define_visualmap`

**Description**  
defines the height, width, resolution etc of the visual field that is being simulated

```matlab
function v = define_visualmap(v)
```

**Where to Find Definition**  
[`p2p_c.m: line 317`](https://github.com/ionefine/p2p-cortical/blob/main/p2p_c.m#L317)

**Where to Find Example**  
[`Simulate_IndividualRFs.m`](https://github.com/ionefine/p2p-cortical/blob/main/Simulate_IndividualRFs.m#LXX)


---

## `generate_corticalmap`

**Description**  
creates cortical maps for: ocular dominance (c.ODmap), orientation (c.ORmap), rf size (c.RFsizemap), on vs. off (c.ONOFFmap), distance between on and off subunits, small values represent complex cells, larger represent simple (c.DISTmap)

```matlab
function [c, v] = generate_corticalmap(c, v)
```

**Where to Find Definition**  
[`p2p_c.m: line 228`](https://github.com/ionefine/p2p-cortical/blob/main/p2p_c.m#L24)

**Where to Find Example**  
[`Simulate_IndividualRFs.m`](https://github.com/ionefine/p2p-cortical/blob/main/Simulate_IndividualRFs.m#LXX)


---

## `generate_ef`

**Description**  
generates an electric field for each electrode on the, cortical surface (can take multiple at a time as input), max electric field is normalized to 1 at this point

```matlab
function [c] = generate_ef(c)
```

**Where to Find Definition**  
[`p2p_c.m: line 191`](https://github.com/ionefine/p2p-cortical/blob/main/p2p_c.m#L191)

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
[`p2p_c.m: line 343`](https://github.com/ionefine/p2p-cortical/blob/main/p2p_c.m#L343)

**Where to Find Example**  
[`Simulate_IndividualRFs.m`](https://github.com/ionefine/p2p-cortical/blob/main/Simulate_IndividualRFs.m#LXX)


---

## `c2v_define_electrodes`

**Description**  
If you've defined electrodes on cortex, this projects them into visual space. Note that there is a 'sister function' define_electrodes that takes electrodes in visual space and pops them onto the cortical surface.
```matlab
function v = c2v_define_electrodes(c,v)
```

**Where to Find Definition**  
[`p2p_c.m: line 387`](https://github.com/ionefine/p2p-cortical/blob/main/p2p_c.m#L387)

**Where to Find Example**  
[`Simulate_IndividualRFs.m`](https://github.com/ionefine/p2p-cortical/blob/main/Simulate_IndividualRFs.m#LXX)



---

## `generate_corticalelectricalresponse`

**Description**  
generates a percept by taking the sum of receptive fields activated by an electrode (weighed by the current at that point on the cortical surface).The percept is normalized so the max is 1.
```matlab

function [v, c] = generate_corticalelectricalresponse(c, v)
```

**Where to Find Definition**  
[`p2p_c.m: line 416`](https://github.com/ionefine/p2p-cortical/blob/main/p2p_c.m#L416)

**Where to Find Example**  
[`Simulate_IndividualRFs.m`](https://github.com/ionefine/p2p-cortical/blob/main/Simulate_IndividualRFs.m#LXX)



---

## `generate_corticalcell`

**Description**  
generate RF response at pixel level

```matlab
function RF = generate_corticalcell(ef, pix_idx, c, v)
```

**Where to Find Definition**  
[`p2p_c.m: line 552`](https://github.com/ionefine/p2p-cortical/blob/main/p2p_c.m#L552)

**Where to Find Example**  
[`Used in the generate_corticalelectricalresponse function in p2p_c.m`](https://github.com/ionefine/p2p-cortical/blob/main/p2p_c.m#L565)



---

## `generate_phosphene`

**Description**  
 finds the phosphene trl.max_phosphene corresponding to the brightest moment in time and estimates trl.ellipse which represents the patient drawings.

```matlab
function [trl_array, v] = generate_phosphene(v, tp, trl)
```

**Where to Find Definition**  
[`p2p_c.m: line 632`](https://github.com/ionefine/p2p-cortical/blob/main/p2p_c.m#L632)

**Where to Find Example**  
[`Simulate_IndividualRFs.m`](https://github.com/ionefine/p2p-cortical/blob/main/Simulate_IndividualRFs.m#LXX)



---

## `fit_ellipse_to_phosphene`

**Description**  

```matlab
function p = fit_ellipse_to_phosphene(img,v)
```

**Where to Find Definition**  
[`p2p_c.m: line 1954`](https://github.com/ionefine/p2p-cortical/blob/main/p2p_c.m#L1954)

**Where to Find Example**  
[`Used in the generate_phosphene function in p2p_c.m`](https://github.com/ionefine/p2p-cortical/blob/main/p2p_c.m#L687)


---

## `convolve_model`

**Description**  
Implements 'finite_element' using the closed-form solution to the response to a pulse   Can be faster than 'finite_element'. Assumes square pulse trains.
```matlab
function trl = convolve_model(tp, trl)
```

**Where to Find Definition**  
[`p2p_c.m: line 1171`](https://github.com/ionefine/p2p-cortical/blob/main/p2p_c.m#L1171)

**Where to Find Example**  
[`Used in the generate_phosphene function in p2p_c.m`](https://github.com/ionefine/p2p-cortical/blob/main/p2p_c.m#L678)


---

## `plotcortgrid`

**Description**  
Plot images onto cortocal surface

```matlab
function plotcortgrid(img, c,  varargin)
```

**Where to Find Definition**  
[`p2p_c.m: line 1875`](https://github.com/ionefine/p2p-cortical/blob/main/p2p_c.m#L1875)

**Where to Find Example**  



---

## `plotretgrid`

**Description**  
Plot image onto retinal surface

```matlab
function plotretgrid(img, v, varargin)
```

**Where to Find Definition**  
[`p2p_c.m: line 1922`](https://github.com/ionefine/p2p-cortical/blob/main/p2p_c.m#L1922)

**Where to Find Example**  


---

## `v2c_real`

**Description**  
 takes in real x, y numbers in visual space and returns real x, y positions on the cortical grid
```matlab
function [cx, cy] = v2c_real(c, vx, vy)
```

**Where to Find Definition**  
[`p2p_c.m: line 1735`](https://github.com/ionefine/p2p-cortical/blob/main/p2p_c.m#L1735)

**Where to Find Example**  



---

## `c2v_real`

**Description**  
takes in real x, y numbers on the cortical grid and returns real x, y numbers in visual space

```matlab
function [vx, vy, ok] = c2v_real(c, cx, cy)
```

**Where to Find Definition**  
[`p2p_c.m: line 1714`](https://github.com/ionefine/p2p-cortical/blob/main/p2p_c.m#L1714)

**Where to Find Example**  



---

## `v2c_cplx`


**Description**  
takes in imaginary numbers in visual space and returns imaginary positions in the cortical grid

```matlab
function  w = v2c_cplx(c, z)
```

**Where to Find Definition**  
[`p2p_c.m: line 1722`](https://github.com/ionefine/p2p-cortical/blob/main/p2p_c.m#L1722)

**Where to Find Example**  


---

## `c2v_cplx`

**Description**  
 takes in imaginary numbers in cortical space and returns imaginary positions in visual space. Not all points in cortical space are valid, so invalid cortical points are returned as NaNs in visual space.  'ok' is a logical where 0 is invalid and 1 is valid.

```matlab
function w,ok] = c2v_cplx(c, z)
```

**Where to Find Definition**  
[`p2p_c.m: line 1743`](https://github.com/ionefine/p2p-cortical/blob/main/p2p_c.m#L1743)

**Where to Find Example**  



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

