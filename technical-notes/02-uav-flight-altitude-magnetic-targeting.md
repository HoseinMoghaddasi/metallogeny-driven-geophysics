# UAV Altitude in Gold & Base Metal Exploration: How Flight Height Controls What You See—and What You Miss

**Author:** Hosein Moghaddasi — Principal Exploration Geophysicist | Co-Founder, JK Geoscience Partners  
**ORCID:** `0009-0008-0943-3407`  
**Series:** *Metallogeny-Driven Geophysics* — Technical Note #2  
**Concept DOI:** `10.5281/zenodo.25279638`  
**Original LinkedIn Article (with Figures):** [Read on LinkedIn](https://www.linkedin.com/pulse/uav-altitude-gold-base-metal-exploration-how-flight-what-moghaddasi-aay7e/)

---

![UAV Altitude in Gold Exploration — 20 m vs. 100 m Survey Clearance Comparison](../682bb1f7-00b5-4d9a-9e1f-f85d197f36e0.webp)

*Cover Figure: Conceptual comparison of UAV magnetic survey clearance in gold exploration—20 m high-resolution flight resolves two parallel negative linear anomalies over thin demagnetized quartz vein targets, whereas 100 m clearance blends them into a single broad anomaly masked by the regional background.*


## Introduction: A Recurring Question from Exploration Teams

Ever since drone (UAV) magnetics began transforming mineral exploration, project geologists, exploration managers, and mine owners have repeatedly asked one practical question:

> *“What is the optimal flight altitude for our drone survey to get the best geological resolution?”*

Drone magnetics is often treated as a plug-and-play solution: fly the drone, collect the data, and receive an ultra-high-resolution map. In reality, geophysical survey design is tightly governed by the physical behavior and **metallogeny** of your ore deposit.

A remote consulting project for an Intermediate-Sulfidation (IS) Epithermal gold exploration program in Southeast Asia brought this issue into sharp focus. Although terrain was relatively gentle beneath a dense tropical rainforest canopy, radar altimeter records showed a mean survey clearance of roughly **100 m**—even though modern terrain-following autopilots could safely achieve around **40 m**. Did 100 m ruin the survey? No: deep intrusive geometry and regional faults remained visible. However, a critical portion of the narrow magnetic signal associated with gold-bearing alteration corridors had already vanished before the data reached processing.

---

## Step 1: The Metallogenic Trap — Magnetite Addition vs. Destruction

When designing a magnetic survey, the first question must always be: **How do mineralizing fluids treat ferromagnetic minerals?**

For massive Iron Oxide-Apatite (IOA) bodies, magnetite skarns, or potassic porphyry cores, geology produces strong positive magnetic highs that—despite attenuation—remain broad and readable even at 100 m clearance.

In many gold and base-metal hydrothermal systems, however, nature works in reverse—**Magnetite Destruction**. Acidic, sulfur-rich fluids aggressively destroy primary igneous magnetite and replace it with non-magnetic minerals (pyrite, sericite, clay, silica), carving narrow demagnetized troughs:

- **Epithermal Gold (LS, IS, and some HS):** Narrow illite–sericite, argillic, and silicic alteration corridors stripping magnetic minerals.
- **Intrusion-Related Gold Systems (IRGS):** Gold-bearing fluids overprinting magnetic intrusive phases along structural veins and sheeted fractures.
- **Orogenic Gold:** In volcanic or mafic host packages, hydrothermal fluids destroying titanomagnetite along shear zones.
- **IOCG Systems:** Late acidic/hematitic fluids martitizing or stripping earlier magnetite precisely where high-grade Cu–Au ore precipitates.
- **VMS Systems:** Chlorite–sericite feeder pipes leaving demagnetized footprints in volcanic footwalls.

### 3D Forward Model Setup

To quantify how altitude affects narrow demagnetized corridors, a 3D block model (**18,000 active mesh cells**; `X: −1000 to +1000 m`, `Z: 0 to −400 m`) was constructed:

| Lithological Unit | Geometry | Magnetic Susceptibility (κ) |
| :--- | :--- | :--- |
| **Andesite Host (`v v v`)** | Background host rock | `0.020 SI` |
| **Granodiorite Stocks (`+ + +`)** | Two stocks, `200 m` wide each | `0.060 SI` (`+960 nT` RTP peak) |
| **Au (±Ag ±Cu) Alteration Corridors (`× × ×`)** | Four narrow `30 m` fault-margin corridors | `0.004 SI` (magnetite-destructive) |

In this system, economic gold does not sit inside the large magnetic intrusions (`+ + +`)—it resides in the narrow **30-meter-wide bleached alteration corridors (`× × ×`)**.

![Figure 1 — 3D Perspective Geological Block Model and 2D Cross-Section](../Untitled.jpg)

*Figure 1: (a) 3D perspective geological block model (18,000 active mesh cells; X: −1000 to +1000 m, Z: 0 to −400 m) and (b) extended 2D geological cross-section showing the andesite host rock (κ = 0.020 SI), two deep-rooted 200 m granodiorite intrusions (κ = 0.060 SI), and four narrow 30 m prospective Au–Cu hydrothermal demagnetization halos (κ = 0.004 SI).*


---

## Step 2: What Altitude Does to the Signal (3D Forward Modeling Results)

Increasing survey altitude acts like stepping away from a scene: broad regional intrusions stay visible, while narrow 30 m alteration corridors decay exponentially with height.

Forward magnetic responses (RTP `ΔT` and First Vertical Derivative `1VD`) were computed at three realistic operational clearances:

| Survey Mode | Terrain Clearance (`h`) | Minimum 1VD Signal (`∂T/∂z`) | Resolution of 30 m Alteration Corridors |
| :--- | :---: | :---: | :--- |
| **Ground Survey** | `3 m` | `-66.2 nT/m` | Ultra-sharp boundaries; exact contacts resolved (`−283` to `−326 nT` RTP drops) |
| **Low-Altitude UAV** | `20 m` | `-14.4 nT/m` | All four 30 m corridors remain clearly separated and drill-targetable |
| **High-Altitude UAV / Airborne** | `100 m` | `-1.14 nT/m` (`> 95%` attenuation) | Central corridors merge into one shallow depression; signal (`≈ ±1.5 nT/m`) falls into typical field noise floor |

At **100 m**, high-altitude upward smoothing merges the two closely spaced central alteration zones into a single indistinct trough, and the 1VD response collapses to roughly **±1.5 nT/m**—indistinguishable from flight noise, bird swing, or diurnal residuals in real operations.

![Figure 2 — Multi-Altitude RTP Magnetic and First Vertical Derivative (1VD) Profiles](../Picture1.png)

*Figure 2: Multi-altitude reduced-to-pole (RTP ΔT) and first vertical derivative (1VD, ∂T/∂z) forward magnetic profiles across the 2,000 m extended model for Ground (h = 3 m), Low-Altitude UAV (h = 20 m), and High-Altitude UAV / Airborne (h = 100 m) clearances, including a zoomed 1VD inset comparing the 20 m and 100 m responses against the typical ±1.5 nT/m survey noise floor.*


---

## Step 3: Map-View Reality — Where Do You Spot the Drill Collars?

Exploration teams plan drill collars on 2D plan-view maps, not isolated profiles:

- **At 3 m and 20 m Clearances:** All four demagnetized corridors (`× × ×`) stand out as sharply bounded structural breaks wrapping around the intrusions, allowing confident strike tracing and drill-rig positioning.
- **At 100 m Clearance:** The intrusive stocks remain recognizable, but the individual 30 m alteration tracks blur into diffuse anomalies—making it alarmingly easy to step out too far and drill barren wall rock.

![Figure 3 — Six-Panel Comparative Plan-View RTP TMI and 1VD Maps](../Picture3.png)

*Figure 3: Six-panel comparative plan-view RTP TMI (a–c) and 1VD (d–f) maps with structural contours over the 30 m Au (±Ag ±Cu) alteration halos at Ground (3 m), Low-Altitude UAV (20 m), and High-Altitude UAV / Airborne (100 m) clearances, illustrating how all four corridors remain resolved at 3 m and 20 m but merge into the noise floor at 100 m.*


---

## Step 4: Practical Takeaways & Modern Processing Solutions

1. **Tailor Survey Altitude to Alteration Width:** Never accept default regional clearances when targeting narrow magnetite-destructive corridors (Epithermal, IRGS, Orogenic, or hematitic IOCG stages). Push for the lowest safe terrain clearance.
2. **Inheriting High-Altitude Data (80–100 m)? Turn to Wavelets:** Traditional Downward Continuation usually amplifies high-frequency noise and generates false artifacts. Multi-scale **Continuous and Discrete Wavelet Transforms (CWT / DWT)** separate weak structural edges and alteration margins from regional trends and noise far more cleanly than standard derivative filters.
3. **Operational Parameters Protect Drilling Budgets:** Sensor clearance, sampling rate, and magnetometer sensitivity (optical pumping scalar vs. vector sensors) decide whether subtle alteration corridors are detected or smoothed away. Involve an experienced exploration geophysicist in survey design *before* mobilizing an aircraft.

---

## Author & B2B Consulting

**Hosein Moghaddasi** — Principal Exploration Geophysicist | Co-Founder, **JK Geoscience Partners** (Regional Hub: Muscat, Oman · Remote Worldwide).  
- **Email:** moghaddasihosein64@gmail.com  
- **LinkedIn:** [Hosein Moghaddasi](https://www.linkedin.com/in/hosein-moghaddasi/)  
- **ORCID:** `0009-0008-0943-3407`

## Citation

```bibtex
@misc{moghaddasi2026_uav_altitude_magnetics,
  author       = {Moghaddasi, Hosein},
  title        = {UAV Altitude in Gold & Base Metal Exploration: How Flight Height Controls What You See—and What You Miss},
  year         = {2026},
  howpublished = {Metallogeny-Driven Geophysics, Technical Note \#2, GitHub / Zenodo},
  doi          = {10.5281/zenodo.25279638},
  url          = {https://github.com/HoseinMoghaddasi/metallogeny-driven-geophysics}
}
```
