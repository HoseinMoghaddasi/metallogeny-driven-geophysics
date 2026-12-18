# A Mathematically Convergent 3D Inversion Does Not Always Mean a Geological Success

**Author:** Hosein Moghaddasi — Principal Exploration Geophysicist | Co-Founder, JK Geoscience Partners  
**ORCID:** 0009-0008-0943-3407 | **Series DOI:** 10.5281/zenodo.25279638  
**Companion Open-Source Workflow:** [Detrending_simpeg-magnetic-inversion-workflow](https://github.com/HoseinMoghaddasi/Detrending_simpeg-magnetic-inversion-workflow)  
**Original LinkedIn Article:** [A mathematically convergent 3D inversion doesn’t always mean a geological success.](https://www.linkedin.com/pulse/mathematically-convergent-3d-inversion-doesnt-always-mean-moghaddasi-rcr5e/)

---

## Executive Summary

In potential-field inversions, numerical solvers will always converge to a mathematical minimum. However, convergence and geological validity are two different tests. Without rigorous regional-residual decoupling and interactive spatial misfit inspection, an unconstrained inversion can easily map regional gradients or high-frequency noise into artificial deep bodies.

This technical note documents an end-to-end, open-source 3D magnetic inversion workflow built in **Python** with **SimPEG (v0.25.2)**—coupling aeromagnetically anchored detrending, interactive Jupyter quality control, Tikhonov/IRLS regularization diagnostics, and active-topography 3D susceptibility targeting across more than 285,000 subsurface cells.

---

## Workflow Architecture

### 1. Regional-Residual Decoupling Constrained by Aeromagnetics

Rather than applying an arbitrary polynomial filter across a localized ground magnetic grid, the ground survey (with IGRF removed) was anchored into a broader **20 × 20 km aeromagnetic framework** upward-continued to **500 m** (low-pass filtered).

Fitting a regional trend plane derived from that external scale ensured that the residual magnetic anomaly entering the inversion mesh strictly reflects deposit-scale lithologies and hydrothermal alteration corridors rather than crustal gradients.

![Four-panel regional-residual decoupling workflow showing ground data minus IGRF, 20x20 km aeromagnetic grid with 500 m filter, fitted regional trend plane over the deposit outline, and final residual anomaly for inversion](../Detrending.jpg)

*Figure 1. Four-panel regional-residual magnetic decoupling workflow: (a) ground magnetic survey with IGRF removed over the survey area, (b) 20 x 20 km aeromagnetic grid with a 500 m filter and dashed deposit outline, (c) fitted regional trend plane over the deposit scale, and (d) resulting residual magnetic anomaly prepared for 3D inversion.*


### 2. Interactive Spatial Misfit and Quality Control

3D inversion should not operate as an opaque black box. Custom interactive Jupyter widgets were built to inspect observed data, predicted data, and normalized spatial misfit across every iteration:

- **L2-Norm Stage (through Iteration 15):** Reached the target data misfit with a smooth baseline susceptibility model.
- **IRLS Compact Stage (stopping at Iteration 18):** Transitioning into Iteratively Reweighted Least Squares (IRLS) sharpened structural boundaries. **Iteration 18** was selected as the structural sweet spot—sharpening the margins of the magnetic source without over-sparsifying continuous geological features.

![Interactive Jupyter inversion dashboard Data Comparison tab at Iteration 18 showing Observed Data, Predicted Data, and Normalized Misfit maps](../1789465194165.png)

*Figure 2. Interactive Jupyter inversion results dashboard (Data Comparison tab, Iteration 18) comparing observed residual magnetic data, predicted response from the IRLS compact model, and normalized spatial misfit (-3 to +3) across the survey area.*


### 3. Regularization Diagnostics and Model Statistics

- **Tikhonov Curve ($\phi_d$ vs. $\phi_m$):** Tracks the cooling schedule of the trade-off parameter ($\beta$) and monitors the shift from smooth L2 regularization (knee/target misfit near Iteration 15) into compact IRLS updates (through Iteration 22).
- **Susceptibility Distribution Histogram:** Inspecting cell frequency on a logarithmic scale confirms physically realistic magnetic susceptibility values (`0.0` to `~0.72 SI`, with background host rocks concentrated near `0.0–0.05 SI`), cleanly separating mineralized or magnetite-bearing cores from barren host rock.


![Interactive Jupyter inversion dashboard Tikhonov tab at Iteration 22 showing Tikhonov L-curve of data misfit versus model norm and convergence curve across iterations](../1789465250155.png)

*Figure 3. Interactive Jupyter inversion results dashboard (Tikhonov tab, Iteration 22, log scale) displaying the Tikhonov curve of data misfit ($\phi_d$) versus model misfit ($\phi_m$) alongside the convergence curve across iterations 1 to 22, highlighting the L-curve transition from smooth L2 regularization into compact IRLS updates.*

![Interactive Jupyter inversion dashboard Histogram tab at Iteration 18 showing logarithmic frequency distribution of recovered magnetic susceptibility in SI units](../1789465271294.png)

*Figure 4. Interactive Jupyter inversion results dashboard (Histogram tab, Iteration 18, logarithmic scale) showing the model magnetic susceptibility distribution (0.0 to ~0.73 SI). Background cells cluster near 0.0-0.05 SI while the sparse high-susceptibility tail captures compact magnetic source zones.*



### 4. Dynamic 3D Structural Targeting

Inverting over **285,000 active subsurface cells** with active surface topography and a distance-weighting penalty resolves an unaliased, dipping 3D magnetic body (visualized above a **0.08 SI** threshold) that aligns with the known tectonic and mineralization corridor.

![Interactive Jupyter inversion dashboard 3D Render tab at Iteration 18 with a 0.08 SI susceptibility threshold showing 3D magnetic bodies along the structural trend](../1789465312717.png)

*Figure 5. Interactive Jupyter inversion results dashboard (3D Render tab, Iteration 18, threshold 0.08 SI) illustrating the recovered 3D magnetic susceptibility distribution above 0.08 SI aligned along the dipping structural and mineralization trend.*


| Workflow Component | Key Parameter / Method | Geological Purpose |
| :--- | :--- | :--- |
| **Regional Decoupling** | 20 × 20 km aeromagnetic grid, 500 m upward continuation + fitted trend plane | Prevents deep regional gradients from leaking into deposit-scale targets |
| **Inversion Engine** | SimPEG v0.25.2, >285,000 active cells, active topography, distance weighting | Produces physically grounded 3D susceptibility geometry without depth bias |
| **Regularization Control** | L2 norm (target misfit at Iter 15) → IRLS compact norm (selected at Iter 18) | Sharpens intrusive/structural boundaries without over-sparsifying continuity |
| **QC & Diagnostics** | Interactive Jupyter dashboard (Normalized Misfit, Tikhonov Curve, Log Histogram, 3D Render) | Replaces black-box execution with auditable, iteration-level verification |

---

## Key Takeaway

A low data misfit proves that a solver fit the numbers—not that the resulting model honors the geology. Pairing aeromagnetically constrained regional decoupling with transparent, iteration-level diagnostics and geological context (structure, alteration patterns, and independent drilling evidence) turns 3D inversion into a reproducible decision tool that de-risks exploration before the drill rig mobilizes.

For the full Python implementation, see the companion repository: [Detrending_simpeg-magnetic-inversion-workflow](https://github.com/HoseinMoghaddasi/Detrending_simpeg-magnetic-inversion-workflow).
