# Rescuing Legacy Magnetic Data: Uncovering Blind Targets Under Alluvial Cover Using Wavelet Transforms

**Author:** Hosein Moghaddasi — Principal Exploration Geophysicist | Co-Founder, JK Geoscience Partners  
**ORCID:** 0009-0008-0943-3407 | **Series DOI:** 10.5281/zenodo.25279638  
**Companion Repository:** `HoseinMoghaddasi/legacy-airborne-mag-processing`  
**Original LinkedIn Article:** [Rescuing Legacy Magnetic Data: Uncovering Blind Targets Under Alluvial Cover Using Wavelet Transforms](https://www.linkedin.com/pulse/rescuing-legacy-magnetic-data-uncovering-blind-under-cover-hosein-av1be/)  
**Video Walkthrough:** [YouTube Breakdown](https://www.youtube.com/watch?v=L1-aK1-iQcA&t=2s&pp=0gcJCf4LAYcqIYzv)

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

---

## Methodology: Continuous Mexican Hat Wavelet + Analytic Signal

To avoid over-smoothing critical high-frequency edges, we applied a custom spatial band-pass workflow combining:

1. **Continuous Mexican Hat Wavelet Transform:** Acts as a scale-selective spatial band-pass operator; tuning the wavelet scale manages spatial leakage and isolates shallow, high-frequency residual anomalies from overwhelming deep regional trends.
2. **Analytic Signal:** Centers the extracted residual energy directly over the magnetic source margins, independent of magnetization direction.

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
2. **Uncovering Untouched Blind Targets:** The retrospective blind test revealed two pristine, deposit-scale anomalies completely concealed beneath thick, flat alluvial cover—targets that had been overlooked in legacy regional interpretations and represent high-priority follow-up zones.

---

## Practical Notes on Working with Legacy Grids

- **Why Legacy Grids Remain Viable:** A legacy TMI map is a fixed, time-stamped product in which diurnal and survey-era corrections are already baked in. Because the underlying orebody has not physically changed in 50 years, applying a tailored wavelet transform (and, where needed, Variable Reduction to the Pole / VRTP before modeling) is often the most direct first-pass path to uncovering missed targets.
- **Capital Efficiency Before Reflying:** Before committing millions of dollars to new high-resolution airborne campaigns, exploration teams should re-process archived regional potential-field data with scale-selective wavelet filters and geologically constrained 3D inversion (such as SimPEG) to narrow the search footprint and prioritize high-value blocks.# Rescuing Legacy Magnetic Data: Uncovering Blind Targets Under Alluvial Cover Using Wavelet Transforms
