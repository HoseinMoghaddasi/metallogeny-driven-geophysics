# Rescuing Legacy Magnetic Data: Uncovering Blind Targets Under Alluvial Cover Using Wavelet Transforms

**Author:** Hosein Moghaddasi — Principal Exploration Geophysicist | Co-Founder, JK Geoscience Partners  
**ORCID:** 0009-0008-0943-3407 | **Series DOI:** 10.5281/zenodo.25279638  
**Companion Repository:** `HoseinMoghaddasi/legacy-airborne-mag-processing`  
**Original LinkedIn Article:** [Rescuing Legacy Magnetic Data: Uncovering Blind Targets Under Alluvial Cover Using Wavelet Transforms](https://www.linkedin.com/pulse/rescuing-legacy-magnetic-data-uncovering-blind-under-cover-hosein-av1be/)  
**Video Walkthrough:** [YouTube Breakdown](https://www.youtube.com/watch?v=L1-aK1-iQcA&t=2s&pp=0gcJCf4LAYcqIYzv)

![Side-by-side comparison of Geo-Response Analyzer output overlaid on legacy airborne magnetic data showing active open pits and blind targets under alluvium versus the original 7.5 km line-spacing legacy data](../1789381183666.jpg)

*Cover Figure: Side-by-side comparison of the original legacy regional airborne magnetic dataset (right; 7.5 km line spacing, broad regional contours from -352 to +415) and the Geo-Response Analyzer output overlaid on the legacy grid (left), highlighting both active open-pit mine footprints and blind targets concealed beneath alluvial cover.*

---

## Executive Summary

Most outcropping, easily discoverable mineral deposits have already been found. The next generation of Copper Porphyry, IOCG, and VMS discoveries lies beneath thick alluvial cover or post-mineralization volcanics.

While modern high-resolution airborne and UAV surveys are highly effective, they require substantial capital. Meanwhile, junior explorers and major mining companies sit on decades of archived regional magnetic surveys that are routinely dismissed as too coarse for deposit-scale targeting. This technical note demonstrates how combining a **Continuous Mexican Hat Wavelet Transform** with the **Analytic Signal** in Python (*Geo-Response Analyzer*) extracts both active open-pit mine footprints and previously overlooked blind targets under thick alluvium from a 50-year-old survey flown at **500 m altitude** and **7.5 km line spacing**.

---

## The Challenge: 50-Year-Old Data and the Aliasing Problem

To stress-test our custom Python processing pipeline (*Geo-Response Analyzer*), we selected an archived regional airborne magnetic dataset acquired with extreme acquisition parameters:

- **Flight altitude:** 500 m
- **Line spacing:** 7.5 km
- **Grid resolution:** 200 m regional grid

Exploring at deposit scale with a 7.5 km line gap is inherently constrained by spatial aliasing. If a compact orebody sits squarely between flight lines, its direct peak can be missed or distorted. Standard commercial workflows generally treat such datasets as useful only for broad crustal structure. Our objective was to test whether the surrounding magnetic halos of major deposits could still be mathematically separated from the regional background.

---

## The Physics: Why 7.5 km Spacing Misses Giant Deposits

Forward modeling illustrates why standard processing fails on coarse legacy surveys. Simulating the Total Magnetic Intensity (TMI) response of a **50-million-ton blind magnetite-rich skarn** buried at **100 m depth** and measured by a sensor at **500 m altitude** shows:

- **Attenuated amplitude:** The peak dipole response drops to roughly **+22.5 nT** (with a flanking negative lobe near **-9.0 nT**).
- **Compact footprint:** The entire horizontal anomaly spans only **1.5 to 2.0 km**.

Superimposing a **7.5 km line-spacing grid** over a 2 km × 2 km anomaly exposes the aliasing reality: unless a flight line passes almost directly over the center, the target falls into the empty gap between lines. Even when a line clips the outer halo, the subtle shoulder registers as a minor inflection that is easily swamped by deep crustal gradients in standard commercial smoothing filters.

![Simulated Airborne TMI Anomaly contour map for a 50-million-ton blind magnetite skarn showing a compact dipole ranging from approximately -10 nT to +24 nT](../1789378293501.png)

*Figure 1: Forward-modeled airborne Total Magnetic Intensity (TMI) anomaly contour map simulating a 50-million-ton blind magnetite-rich skarn at 100 m depth measured at 500 m sensor altitude. The attenuated dipole spans roughly 1.5 to 2.0 km across a 2 km x 2 km window (-1000 m to +1000 m Easting/Northing), with amplitudes ranging from approximately -10 nT (northern low) to +24 nT (southern high).*

---

## Methodology: Continuous Mexican Hat Wavelet + Analytic Signal

To avoid over-smoothing critical high-frequency edges, we applied a custom spatial band-pass workflow combining:

1. **Continuous Mexican Hat Wavelet Transform:** Acts as a scale-selective spatial band-pass operator; tuning the wavelet scale manages spatial leakage and isolates shallow, high-frequency residual anomalies from overwhelming deep regional trends.
2. **Analytic Signal:** Centers the extracted residual energy directly over the magnetic source margins, independent of magnetization direction.

![Geo_Response Analyzer v3.6 software interface displaying the loaded legacy regional magnetic grid rtp_raw saghand_50km_200m.grd and wavelet processing options](../1789393060531.jpg)

*Figure 2: Geo_Response Analyzer v3.6 interface displaying the loaded archived regional magnetic grid (`rtp_raw saghand_50km_200m.grd`, 200 m cell size, displayed range -453 to +683) alongside selectable processing filters (Fractional Vertical Derivative, First-order Poisson Wavelet, Gaussian Low Pass, Mexican Hat Wavelet Response, DoG-X, and DoG-Y), tuning parameters (sigma = 2.00 cells, continuation/depth z = 1000.00 m, fractional order alpha = 0.50), and KMZ export for Google Earth validation.*

| Stage / Parameter | Details | Technical Role |
| :--- | :--- | :--- |
| **Input Dataset** | Archived 50-year-old regional airborne magnetic grid (500 m altitude, 7.5 km line spacing) | Fixed, time-stamped historical TMI/RTP baseline |
| **Forward Benchmark** | 50 Mt blind magnetite skarn at 100 m depth, 500 m sensor height (~22.5 nT peak, 1.5–2 km footprint) | Quantifies attenuation and inter-line aliasing risk |
| **Spatial Filter** | Continuous Mexican Hat Wavelet + Analytic Signal (*Geo-Response Analyzer*) | Isolates shallow high-frequency target halos without black-box over-smoothing |
| **Validation** | Blind overlay onto satellite imagery (Google Earth) | Verifies recovery of known mines and flags concealed alluvial targets |

---

## Blind Validation Results

Overlaying the extracted high-frequency targets directly onto satellite imagery—without inputting any prior geological or mine-location constraints—produced two decisive outcomes:

1. **Alignment with Active Open-Pit Mines:** The wavelet-derived anomalies coincided directly with several major active open-pit mines in the region. Even for a mine located between the 7.5 km flight lines, the algorithm captured the surrounding structural edges of its magnetic halo, demonstrating resilience against aliasing.

![Google Earth overlay showing anomalous zones of Geo-Response Analyzer output aligned with an active recently explored open-pit mine](../1789375969446.jpg)

*Figure 3: Google Earth validation overlay showing anomalous zones from the Geo-Response Analyzer output (semi-transparent contours draped over satellite imagery, scale reference 0.003) coinciding directly with an active, recently explored open-pit mine (circled in yellow).*

2. **Uncovering Untouched Blind Targets:** The retrospective blind test revealed two pristine, deposit-scale anomalies completely concealed beneath thick, flat alluvial cover—targets that had been overlooked in legacy regional interpretations and represent high-priority follow-up zones.

![Google Earth overlay showing untouched Geo-Response Analyzer magnetic anomalies completely hidden beneath thick alluvial cover](../1789375919536.jpg)

*Figure 4: Google Earth validation overlay highlighting untouched high-frequency anomalies extracted from the legacy airborne magnetic dataset that are completely hidden beneath thick, flat alluvial cover.*

---

## Practical Notes on Working with Legacy Grids

- **Why Legacy Grids Remain Viable:** A legacy TMI map is a fixed, time-stamped product in which diurnal and survey-era corrections are already baked in. Because the underlying orebody has not physically changed in 50 years, applying a tailored wavelet transform (and, where needed, Variable Reduction to the Pole / VRTP before modeling) is often the most direct first-pass path to uncovering missed targets.
- **Capital Efficiency Before Reflying:** Before committing millions of dollars to new high-resolution airborne campaigns, exploration teams should re-process archived regional potential-field data with scale-selective wavelet filters and geologically constrained 3D inversion (such as SimPEG) to narrow the search footprint and prioritize high-value blocks.
