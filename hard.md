## Benchmark Case 1 – Moisture in Transformer Insulation

### Question (Case Description)

You are tasked with assessing the insulation condition of a 133 MVA, 230/115/48 kV power transformer manufactured in 1967. The transformer has three main insulation gaps: HV-LV, LV-TV (tertiary winding), and TV-tank.

During an on-site inspection in 2008, dielectric response measurements are performed using **Polarization-Depolarization Current (PDC)** and **Frequency Domain Spectroscopy (FDS)** methods. Historical operational data shows that the tertiary winding (TV) has not been actively used for years.

The initial moisture content in the cellulose insulation before any treatment is measured as follows:

| Insulation Gap | Moisture Content (%) |
| -------------- | -------------------- |
| HV-LV          | 2.6                  |
| LV-TV          | 4.3                  |
| TV-tank        | 3.3                  |

After applying an **online drying system for 1.5 years**, the following results are obtained:

| Insulation Gap | Moisture Content (%) |
| -------------- | -------------------- |
| HV-LV          | 1.6                  |
| LV-TV          | 1.5                  |
| TV-tank        | 3.3                  |

**Additional context:**

* PDC and FDS measurements allow spatial localization of moisture.
* Capacitance, tan δ, and resistance values are recorded for the insulation gaps.
* Moisture equilibrium derived from oil ppm is known to be less reliable for aged transformers.

Based on this scenario, answer the following questions in detail:

1. Why is the conventional method of deriving moisture content from oil ppm unreliable for this transformer?
2. How do PDC and FDS measurements improve the assessment of insulation moisture?
3. Why does the TV winding retain higher moisture after drying, and how should this be mitigated?
4. What is the role of frequency-domain conversion in interpreting PDC results?
5. How do temperature and operational history affect moisture distribution in transformer cellulose?

---

### Answer (Detailed Expert Analysis)

1. **Unreliability of Oil-Based Moisture Estimation:**
   Conventional methods derive moisture in cellulose from oil moisture content in ppm using equilibrium diagrams. These methods fail for aged transformers because both oil and cellulose have undergone chemical aging, changing their moisture absorption and desorption characteristics. In this transformer, the conventional method would overestimate the moisture content and mask localized dry or wet spots, leading to incorrect maintenance decisions.

2. **Improvement via PDC and FDS:**
   PDC measures the dielectric response over time, while FDS measures over frequency. These methods exploit polarization, conductivity, and interfacial effects between oil and paper insulation. They provide **spatially-resolved information** about each insulation gap, detecting localized wet spots that conventional bulk oil measurements cannot. For example, the higher moisture in the TV winding is accurately identified.

3. **Moisture Retention in TV Winding and Mitigation:**
   The tertiary winding retains more moisture (3.3%) because it has not been actively used, meaning lower operating temperature and reduced thermal drying. Its structural isolation and lower heat generation prevent efficient water removal. Mitigation strategies include:

   * Temporarily loading the winding to raise its temperature.
   * Using targeted forced drying to accelerate moisture migration.

4. **Role of Frequency-Domain Conversion:**
   PDC measurements are inherently time-domain signals. Transforming them to the frequency domain aligns them with FDS results and facilitates analysis of dielectric losses at specific frequencies. This allows identification of insulation conditions and moisture levels without requiring extensive low-frequency FDS measurements, which are time-consuming.

5. **Impact of Temperature and Operational History:**
   Warm, active windings tend to have lower moisture due to thermal desorption. Unused or cooler windings retain water, as seen in the TV winding. Operational history and winding temperature strongly influence moisture migration and retention, which must be considered when evaluating insulation condition.

**Conclusion:**
Dielectric response methods (PDC + FDS) provide accurate, localized assessment of insulation moisture, overcoming the shortcomings of conventional oil-based methods. Inactive or thermally isolated windings require additional measures, such as controlled loading or forced drying, to achieve uniform insulation health.

---

## Benchmark Case 2 – Dissipation Factor (Tan δ) Measurement on HV Bushings

### Question (Case Description)

You are tasked with evaluating **high-voltage bushings** of a power transformer to assess insulation condition and detect possible moisture accumulation. The bushings are of three types: **RIP (Resin-Impregnated Paper), OIP (Oil-Impregnated Paper), and RBP (Resin-Bonded Paper)**.

Measurements are performed at multiple frequencies (15 Hz, 50/60 Hz, and 400 Hz) and different temperatures. Observed tan δ (dissipation factor) values indicate that some bushings have **increased values, especially at higher moisture contents and elevated temperatures**.

Data shows that **low-frequency tan δ measurements (e.g., 15 Hz)** are particularly sensitive to moisture, while **high-frequency measurements (e.g., 400 Hz)** detect contact issues or partial breakdowns.

Given this context, answer the following:

1. How does the dissipation factor (tan δ) relate to insulation condition and moisture content?
2. Why are low-frequency measurements more sensitive to moisture, and high-frequency measurements more sensitive to contact problems?
3. What are the indicative tan δ limits for new and aged bushings?
4. How should maintenance actions be prioritized based on the dissipation factor measurements?
5. What are the limitations of using tan δ measurements for bushing diagnostics?

---

### Answer (Detailed Expert Analysis)

1. **Relation of Tan δ to Insulation and Moisture:**
   The dissipation factor (tan δ) quantifies dielectric losses in insulation. Higher tan δ values indicate **higher dielectric losses**, often caused by moisture or contamination within the insulation material. Moisture increases the conductivity of the insulation, which raises tan δ, making it a sensitive parameter for evaluating insulation degradation.

2. **Frequency Sensitivity:**

   * **Low-Frequency (15 Hz):** At low frequencies, dielectric losses are dominated by bulk moisture content and polarization effects in the insulation. Small increases in water content significantly increase tan δ, making it highly sensitive for moisture assessment.
   * **High-Frequency (400 Hz):** At higher frequencies, dielectric losses are less affected by bulk moisture and more influenced by localized defects, partial cracks, or poor contact between layers. Therefore, high-frequency measurements detect structural or contact-related issues that low-frequency measurements may miss.

3. **Indicative Limits for Bushings:**
   Based on the study of over 2000 measurements:

   | Frequency | RIP (new / aged) | OIP (new / aged) | RBP (new / aged) |
   | --------- | ---------------- | ---------------- | ---------------- |
   | 15 Hz     | <0.6% / <0.7%    | <0.5% / <0.7%    | <0.7% / <1.5%    |
   | 50/60 Hz  | <0.5% / <0.5%    | <0.4% / <0.5%    | <0.6% / <1%      |
   | 400 Hz    | <0.6% / <0.7%    | <0.5% / <0.7%    | <0.7% / <1.5%    |

   Values exceeding these limits indicate **elevated moisture or insulation degradation** and require attention.

4. **Maintenance Prioritization:**

   * Bushings with **high tan δ at low frequency** should be prioritized for **moisture removal** (e.g., drying procedures) to prevent insulation breakdown.
   * Bushings with **high tan δ at high frequency** should be inspected for **contact or structural defects**, potentially requiring replacement.
   * Measurements should be repeated at operational temperatures to confirm the diagnosis.

5. **Limitations of Tan δ Measurements:**

   * Sensitive to temperature: Higher temperatures naturally increase tan δ, which must be accounted for.
   * Cannot locate defects precisely; it only indicates the presence of a problem.
   * Does not distinguish between different types of defects without frequency-dependent interpretation.
   * Measurements may be less accurate on in-service bushings with complex connection and partial stress distribution.

**Conclusion:**
Dissipation factor measurements are a **powerful diagnostic tool** for detecting moisture and insulation degradation in high-voltage bushings. By combining low- and high-frequency measurements and comparing to indicative limits, maintenance teams can prioritize drying or replacement and prevent catastrophic failures.




## Benchmark Case 3 – Frequency Response Analysis (FRA) for LV Winding Deformation

### Question (Case Description)

A **115 kV power transformer** has experienced a ground fault in a substation and was subsequently switched off by the differential relay. As part of the post-fault assessment, a **Sweep Frequency Response Analysis (SFRA)** is conducted to evaluate the **mechanical integrity of the transformer’s core, windings, and clamping structures**.

During the SFRA test:

* A low-voltage sine signal of variable frequency is injected into one terminal of each winding.
* Response signals are measured on the other terminals.
* Input and output signals are compared to reference fingerprints obtained from the transformer before the fault.

The FRA results indicate:

* **Phase B of the low-voltage (LV) winding shows a systematic shift of several resonances to lower frequencies.**
* Other windings and phases show no significant deviation from the reference.

Given this scenario, answer the following in detail:

1. What does the systematic shift of resonances to lower frequencies indicate about the LV winding?
2. How does FRA detect mechanical deformations in transformer windings?
3. Why is FRA considered more sensitive than other diagnostic methods for mechanical integrity?
4. How should the results of this FRA measurement guide maintenance or repair decisions?
5. What are the limitations of FRA in transformer diagnostics?

---

### Answer (Detailed Expert Analysis)

1. **Interpretation of Resonance Shifts:**
   The systematic shift of several resonances in Phase B to **lower frequencies** is a classic indicator of **mechanical deformation** of the LV winding. In particular, the winding appears to have **buckled**, meaning its turns have shifted due to mechanical stress, possibly caused by the ground fault or short-circuit forces. This deformation changes the winding’s inductance and capacitance distribution, which directly affects the frequency response.

2. **FRA Detection Mechanism:**
   FRA treats the transformer windings and core as a complex electrical network of resistances, inductances, and capacitances. When a known frequency signal is applied, the network resonates at characteristic frequencies, forming a **fingerprint**. Deviations from the reference fingerprint indicate positional or electrical variations. Since mechanical deformation changes the mutual and self-inductances, FRA can detect even subtle displacements of windings or clamping structures.

3. **Sensitivity of FRA:**

   * FRA is non-destructive and can detect mechanical changes that other methods, such as standard electrical tests, cannot.
   * Different parts of the frequency spectrum correspond to different winding regions. Low-frequency deviations may indicate core movement, while mid/high-frequency shifts often reflect turn or clamping displacements.
   * FRA provides a broad frequency coverage, making it highly sensitive to both global and localized structural changes.

4. **Maintenance and Repair Implications:**

   * The observed LV winding deformation suggests that the transformer may not withstand normal operation or further faults safely.
   * Recommended actions:

     * Detailed mechanical inspection and possible disassembly.
     * Realignment or replacement of the affected LV winding.
     * FRA should be repeated after repair to confirm restoration of the mechanical integrity.

5. **Limitations of FRA:**

   * FRA requires baseline reference data for meaningful interpretation. If reference fingerprints are unavailable, analysis is less precise.
   * FRA cannot directly quantify insulation degradation or chemical aging.
   * Interpretation requires expert knowledge, as different mechanical and electrical issues may produce similar resonance shifts.
   * Environmental factors (temperature, connection conditions) can introduce minor variations in the FRA curve, which must be considered.

**Conclusion:**
FRA provides a highly sensitive, non-destructive method to detect winding deformations like buckling. In this case, the LV winding of Phase B shows clear signs of mechanical damage, guiding targeted inspection and repair. Proper interpretation of FRA curves allows maintenance teams to prevent catastrophic transformer failures.


---

## Benchmark Case 4 – Partial Discharge (PD) Measurement and Analysis

### Question (Case Description)

You are performing **Partial Discharge (PD) measurements** on a **110 kV power transformer**. The transformer has recently undergone repair, and your goal is to assess the insulation quality and identify possible internal defects.

The following conditions apply:

* The transformer is in a noisy environment with stochastic noise pulses superimposed on the PD signals.
* PD measurements are recorded using **synchronous multi-channel acquisition**, with the **3-Phase-Amplitude-Relation-Diagram (3PARD)** and **3-Center-Frequency-Relation-Diagram (3CFRD)** evaluation methods.
* Initial PRPD (Phase-Resolved Partial Discharge) patterns show overlapping clusters from multiple sources: statistical noise, pulse disturbances, and internal discharges.
* After 3CFRD filtering, one cluster indicates **internal void discharges** with a magnitude of ~5 pC, previously masked by noise.

Answer the following questions in detail:

1. What is the significance of PD measurement in transformer diagnostics?
2. How do noise pulses affect PD measurements, and how can they be filtered?
3. What are the advantages of using **synchronous multi-channel acquisition** with 3PARD and 3CFRD?
4. How does the identification of internal void discharges guide maintenance actions?
5. What are the limitations of PD measurement in field conditions?

---

### Answer (Detailed Expert Analysis)

1. **Significance of PD Measurement:**
   Partial Discharge measurements are critical for **detecting insulation defects** in high-voltage equipment before catastrophic failure occurs. PD occurs when local electric fields exceed the dielectric strength in voids, cracks, or interfaces within insulation. Monitoring PD levels allows early detection of **incipient faults**, helping to prevent transformer outages and extend service life.

2. **Impact of Noise and Filtering:**

   * Field PD measurements are often contaminated by **stochastic noise pulses**, including environmental electromagnetic interference or switching operations.
   * These noise pulses can mask true PD signals, making it difficult to identify actual insulation defects.
   * Advanced filtering methods like **3PARD** separate PD sources from noise by evaluating amplitude relations across phases. **3CFRD** further improves discrimination by simultaneously analyzing multiple frequency bands of the PD spectrum, allowing the detection of small discharges previously hidden in the noise.

3. **Advantages of Synchronous Multi-Channel Acquisition:**

   * Captures PD events across multiple channels simultaneously, providing **phase-resolved and frequency-resolved information**.
   * Allows differentiation between **internal PD, surface discharges, and external disturbances**.
   * Enhances **reliability and repeatability** of PD detection under noisy field conditions.
   * Enables real-time analysis and improved localization when combined with acoustic or UHF measurements.

4. **Guiding Maintenance Actions:**

   * Identification of internal void discharges (~5 pC) indicates **localized insulation weaknesses**.
   * Maintenance can be prioritized to inspect or replace the affected transformer section or improve oil treatment.
   * If discharges are minor and the transformer is still operational, **monitoring can continue**, but significant PD activity may trigger an **out-of-service inspection** to prevent escalation.

5. **Limitations of PD Measurement:**

   * Sensitive to environmental noise; requires sophisticated filtering.
   * Cannot precisely quantify insulation degradation without complementary methods (e.g., dielectric response, FRA).
   * PD magnitude alone does not indicate exact fault location; acoustic or UHF localization is often required.
   * Measurement results are dependent on voltage stress and connection quality, which must be standardized for comparison.

**Conclusion:**
PD measurement using **synchronous multi-channel acquisition** with 3PARD and 3CFRD provides a robust method to detect and analyze internal insulation defects even under noisy conditions. The detection of small void discharges informs targeted maintenance, reducing the risk of catastrophic transformer failure.


---

## Benchmark Case 5 – Acoustical PD Measurement and Localization

### Question (Case Description)

You are tasked with **locating partial discharge (PD) sources** inside a **power transformer tank** using **acoustic PD measurement**.

The following details apply:

* Multiple **piezoelectric ultrasonic sensors** are mounted on the transformer tank wall.
* PD events occur at low levels, sometimes **superimposed with noise** or multiple propagation paths (direct oil path, steel path, reflections from core, windings, or shielding).
* The speed of sound in transformer oil **varies with temperature** (e.g., 1400 m/s at 20°C to 1200 m/s at 80°C).
* Time differences (Δt₁₂) between PD signal arrivals at different sensors are used to **calculate source location**.
* The transformer shows evidence of PD due to **metallic parts contacting the OLTC insulation tube**, generating surface discharges.

Answer the following questions:

1. Why is acoustic PD measurement important for transformer diagnostics?
2. How do multiple propagation paths affect the acoustic PD signals?
3. Explain how sensor placement and time-of-arrival analysis are used to localize PD sources.
4. How does temperature affect the accuracy of acoustical PD localization?
5. What maintenance actions can be taken based on the localized PD information?
6. What are the limitations of acoustic PD measurement in practice?

---

### Answer (Detailed Expert Analysis)

1. **Importance of Acoustic PD Measurement:**
   Acoustic PD measurement allows **precise localization of PD sources**, often to within a few centimeters. It complements electrical PD measurements and provides actionable information for assessing insulation risk. Early detection of localized discharges helps prevent catastrophic transformer failures and guides targeted maintenance.

2. **Impact of Multiple Propagation Paths:**

   * PD acoustic waves can propagate via **direct oil paths, steel parts, and reflected paths**, resulting in **overlapping signals at the sensors**.
   * Multiple paths can mask the primary PD signal, creating complex waveforms that make interpretation challenging.
   * Proper signal processing and analysis of arrival times are needed to distinguish the direct signal from reflections.

3. **Localization Using Sensor Placement and Time Differences:**

   * Piezoelectric sensors record the **absolute and relative arrival times** of PD signals.
   * Using the time differences (Δt₁₂) between sensors and an assumed propagation speed, the **geometric location of the PD source** can be calculated.
   * Multiple sensors increase localization accuracy and allow for triangulation, even in the presence of reflections.
   * Algorithms may incorporate energy thresholds or derivative analysis to determine the PD start time for precise localization.

4. **Effect of Temperature on Accuracy:**

   * The **speed of sound in oil decreases with temperature** (from 1400 m/s at 20°C to 1200 m/s at 80°C).
   * If the temperature-dependent propagation speed is not accounted for, the calculated PD location can be **misplaced by tens of centimeters**.
   * Accurate localization requires measurement or estimation of oil temperature during PD events.

5. **Maintenance Actions Based on Localization:**

   * Once PD sources are localized, operators can inspect or repair the **specific areas of insulation** affected (e.g., OLTC tubes, windings).
   * Surface discharges due to metallic contacts can be corrected to prevent further insulation damage.
   * Localized measurements allow **targeted interventions**, reducing downtime and avoiding unnecessary dismantling.

6. **Limitations of Acoustic PD Measurement:**

   * Attenuation and reflections can **distort signals**, especially in large transformers with complex structures.
   * Requires accurate knowledge of sensor positions and propagation paths.
   * Low-intensity PD may remain undetected if sensors are not optimally placed.
   * Does not directly quantify PD severity; should be combined with electrical or UHF measurements for comprehensive assessment.

**Conclusion:**
Acoustic PD measurement is a **highly effective method for localizing PD sources**, especially when combined with electrical PD data. By analyzing time-of-arrival differences across multiple sensors and accounting for temperature and propagation paths, maintenance teams can accurately identify problem areas and take corrective actions to prevent transformer failures.
