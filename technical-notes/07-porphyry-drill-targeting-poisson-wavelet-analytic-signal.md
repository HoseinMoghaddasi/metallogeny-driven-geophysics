# From Pure Geophysics to Geological Reality: Enhancing Drill Targeting in Porphyry Systems

**Author:** Hosein Moghaddasi — Principal Exploration Geophysicist | Co-Founder, JK Geoscience Partners  
**ORCID:** 0009-0008-0943-3407 | **Series DOI:** 10.5281/zenodo.25279638  
**Original LinkedIn Article:** [From Pure Geophysics to Geological Reality: Enhancing Drill Targeting in Porphyry Systems](https://www.linkedin.com/pulse/from-pure-geophysics-geological-reality-enhancing-drill-moghaddasi-zdxre/)

---

## Executive Summary

For exploration teams, achieving a tight spatial correlation between geophysical anomalies, lithogeochemical assays, and hydrothermal alteration zoning is the strongest pre-drilling validation of a target.

Potential-field data must be processed and interpreted through a strict geological lens. Applying physics-based filters without anchoring them to an ore-deposit model routinely produces mathematically valid anomalies that are geologically meaningless. In this porphyry case study, integrating a tuned **Poisson Wavelet** with the **Analytic Signal** (*AS on Poisson Base* in *Geo-Response Analyzer v4.0*) isolates the near-surface magnetic footprint of the central **potassic alteration core**, delineating its transition into **phyllic/argillic** magnetite-destructive halos and a peripheral **hornfelsic halo** in direct agreement with surface Cu and Au geochemistry.

![Figure 1: Alteration zone interpretation map generated using the Analytic Signal on Poisson Base (AS on Poisson Base) filter, delineating the central high-amplitude potassic core, the surrounding low-amplitude magnetite-destructive phyllic/argillic alteration annulus, and the outer hornfelsic halo.](1790068507058.jpg)

*Figure 1. Alteration zone interpretation on the AS on Poisson Base map. The high-amplitude central anomaly delineates the magnetite-bearing potassic core, surrounded by a low-amplitude magnetite-destructive phyllic/argillic alteration ring and an outer peripheral hornfelsic halo (color scale up to 1.77).*

---

## Processing Approach: Poisson Wavelet + Analytic Signal

Using an in-house wavelet workflow implemented in *Geo-Response Analyzer v4.0*, the magnetic dataset was processed by combining a tuned **Poisson Wavelet** with the **Analytic Signal** (`AS on Poisson Base`) to extract high-resolution shallow residual anomalies.

![Figure 2: Geo-Response Analyzer v4.0 software interface displaying the AS on Poisson Base filtered magnetic result derived from RTP.grd (cell size 4.457) with tuned Poisson Wavelet parameters (Sigma 1.00, continuation depth z 10.00 m, fractional order 0.50, order n 1, angle 45.00).](1790068466166.png)

*Figure 2. Processing workflow in Geo-Response Analyzer v4.0 showing the Filtered Results view for the AS on Poisson Base transform applied to `RTP.grd` (cell size: 4.457; Inc/Dec: 53.00 / 8.00; Wavelet Scale sigma = 1.00; depth z = 10.00 m; fractional order alpha = 0.50; order n = 1; angle theta = 45.00; Geosoft colormap, 1%-99% percentile stretch).*

Because surface lithogeochemical sampling responds directly to outcrop and near-surface mineralogy, isolating the shallowest magnetic sources allows a direct apples-to-apples comparison between geophysics and geochemistry:

- **Potassic Alteration Core:** The highest processed magnetic responses overlap directly with the central potassic core and the highest surface geochemical grades for both **Copper (Cu)** (up to 3,001–7,192 ppm) and **Gold (Au)** (up to 200–353 ppb).
- **Phyllic and Argillic Transition:** Moving outward from the potassic core into the surrounding phyllic and argillic alteration halos, the processed magnetic signal drops sharply toward zero alongside a clear drop in both Cu and Au grades.
- **Peripheral Hornfelsic Halo:** Beyond the demagnetized phyllic/argillic ring, the wavelet-processed response captures the outer hornfelsic margin.

![Figure 3: Surface copper (Cu) geochemical distribution map for Zone A (North-West) overlaid on the AS on Poisson Base magnetic map (UTM Zone 40N, WGS84), illustrating high Cu assays (up to 3,001-7,192 ppm) concentrated directly over the interpreted potassic core.](1790068421478.jpg)

*Figure 3. Spatial correlation between the AS on Poisson Base anomaly and surface Cu geochemistry (Zone A, North-West; UTM Zone 40N, WGS84). Elevated Cu grades (1,001-7,192 ppm, peaking at 3,001-7,192 ppm) cluster directly within the interpreted potassic core and decrease sharply across the surrounding phyllic/argillic zone.*

![Figure 4: Surface gold (Au) geochemical distribution map for Zone A overlaid on the AS on Poisson Base magnetic map (UTM Zone 40N, WGS84), showing peak Au concentrations (100-353 ppb) spatially aligned with the central potassic core anomaly.](1790068443525.jpg)

*Figure 4. Spatial correlation between the AS on Poisson Base anomaly and surface Au geochemistry (Zone A; UTM Zone 40N, WGS84). The highest Au assays (100-353 ppb, peaking at 200-353 ppb) coincide directly with the central potassic core and drop off outward into the demagnetized alteration halos.*

---

## Geological and Petrophysical Rationale

This concentric signature reflects the classic hydrothermal evolution of porphyry Cu-Au and related high-sulfidation epithermal systems:

| Alteration Zone | Dominant Hydrothermal Process | Petrophysical Effect | AS on Poisson Base Response | Surface Cu / Au Trend |
| :--- | :--- | :--- | :--- | :--- |
| **Potassic Core** | Secondary magnetite precipitation with K-silicate alteration | High magnetic susceptibility | Strong positive peak | Highest Cu and Au assays |
| **Phyllic / Argillic Halo** | Acidic hydrothermal fluids; magnetite destruction replaced by pyrite and clays | Collapse in magnetic susceptibility | Drops sharply to near zero | Distinct drop in Cu and Au grades |
| **Peripheral Hornfelsic Halo** | Thermal metamorphism along outer intrusive contact | Elevated background susceptibility | Moderate peripheral ring | Lower background grades |

Because the Analytic Signal derived from the Poisson Wavelet emphasizes local physical contrasts rather than deep regional gradients, it locks onto the sharp petrophysical boundary between the magnetite-bearing potassic core and the magnetite-destructive phyllic/argillic annulus.

---

## Why Wavelet Transforms Outperform Conventional FFT Filters

Wavelet transforms provide **Multi-Resolution Analysis (MRA)**, offering practical advantages over standard Fourier-domain (FFT) filtering in complex near-surface alteration environments:

- **Sharp Edge Resolution:** Accurately maps the boundaries of shallow intrusive and alteration structures without smoothing out narrow transitions.
- **Clean Regional-Residual Separation:** Isolates near-surface residual targets from deep regional magnetic backgrounds while minimizing Fourier ringing and edge-padding artifacts.

---

## Scale, Depth Geometry, and Legacy Data Value

Two practical considerations stand out from applying this workflow across more than 10 porphyry and porphyry-related (including high-sulfidation epithermal) projects:

1. **Surface Footprint vs. Depth Geometry:** The delineated near-surface potassic footprint (~300 m × 200 m in this dataset) captures only the shallowest level of the system. Because intrusion geometry and overprinting phyllic alteration vary with depth, 2D wavelet targeting should be paired with geologically constrained **3D inversion (e.g., SimPEG)** to track how the potassic core expands or shifts below surface before committing to deep drill collars.
2. **Unlocking Legacy Magnetic Surveys:** When re-processed with deposit-aware wavelet operators rather than generic default grids, legacy magnetic datasets remain one of the most cost-effective, high-leverage information layers for reducing blind drilling risk in porphyry exploration.
