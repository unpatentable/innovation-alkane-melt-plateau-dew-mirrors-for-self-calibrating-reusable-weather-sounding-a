# Alkane Melt-Plateau Dew Mirrors for Self-Calibrating Reusable Weather-Sounding Aircraft

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Space & Aerospace](https://unpatentable.org/innovation/?domain=space-aerospace)
**Subdomain:** [Aerial Mobility](https://unpatentable.org/innovation/?domain=space-aerospace&subdomain=aerial-mobility)

---

### Why We Invented This Technology
Where no one measures wind, moisture and temperature aloft, storm, flood, heat, crop and disease-risk forecasts all start from a weaker picture. The people exposed are farmers, fishers and flood-prone families across sub-Saharan Africa, home to over 1 billion people. Most feel this as unreliable forecasts, and a smaller number lose homes, harvests or lives when a storm comes with little warning. The Democratic Republic of Congo has no soundings against a requirement of 12 sites, and none of Mozambique's four targeted sites met the global standard in its 2023 plan. ECMWF experiments found Africa gains most from added observations, with forecast uncertainty falling by more than 30% (the excerpt I saw did not give the variable or lead time), and that soundings outperform other added data types in the tropics. Today's answer is the single-use weather balloon, backed by satellites and airliner reports. Balloons work well, but consumables are budgeted at about USD 165 per launch in Senegal and one review puts a launch at roughly USD 500. At two launches a day, that is about USD 120,000 to 365,000 per site per year, plus gas supply and trained staff. Satellites resolve the lowest few kilometres poorly, and airliner reports are sparse where few planes fly. The UN-backed fund's portfolio of 38 funding requests would close only about half of the land upper-air gap in small island and least developed countries. The problem is newly addressable because low-cost autopilots, small accurate sensors, better batteries and AI weather models that run on modest computers make reusable or far cheaper sounding plausible. If nothing changes, better forecast models will keep serving well-measured regions best. Better soundings alone will not save lives unless warnings also reach people and they can act on them.

### The Innovation
## Abstract

A small electric aircraft can fly the same sensors hundreds of times, but only if a station without a calibration laboratory can trust them. This disclosure gives the aircraft a passive, drift-resistant humidity and temperature reference. Four sealed cells of pure n-alkanes, each behind a polished mirror, freeze in the cold air near the top of the climb. On descent each cell melts at its known temperature and becomes a chilled mirror needing no cryogen, Peltier cooler or feedback loop. Dew onset gives an absolute dew point, while the melt plateau checks the mirror's own thermometer. The estimated cost is about $9 per sounding plus labour, from the ground to about 5 km.

## Background & Prior Work

The incumbent is the single-use balloon radiosonde. Chilled-mirror instruments already measure dew point absolutely, using cryogen with a feedback heater ([US5299867A](https://patents.google.com/patent/US5299867A/en)) or Peltier cooling ([SKYDEW](https://www.gruan.org/gruan/editor/documents/paper/Sugidachi2024_preprint_egusphere-2024-635.pdf)). Gallium melt cells have been developed for [recalibrating orbital thermometers](https://www.researchgate.net/publication/278123689_Phase_Change_References_for_In-Flight_Recalibration_of_Orbital_Thermometry). Sounding drones have reached [10 km](https://www.mdpi.com/2504-446X/6/12/404). None of these, as found, uses a melting cell as the dew mirror itself, recharged by the cold aloft.

**Margin:** within the lowest 5 km, this design should cost about one twenty-fifth as much per sounding as a balloon launch.

**Basis:** a US launch costs $325 including balloon and labour (Gonzalez et al. 2012, cited in [AMT 12, 1311](https://amt.copernicus.org/articles/12/1311/2019/amt-12-1311-2019.html)). This design is estimated at $8.66 plus $4 local labour, or $12.66; 325 ÷ 12.66 ≈ 26. Balloons reach far higher, so the comparison covers only the shared layer.

## Competitive Landscape & Strategic Edge

Radiosonde makers sell factory-calibrated disposables, so field recalibration has little place in their business. Drone-sounding developers have concentrated on altitude, icing and autonomy, and usually carry conventional capacitive humidity sensors. Reusable sondes expose the resulting gap: the [Windsond evaluation in Kumasi, Ghana](https://amt.copernicus.org/articles/12/1311/2019/amt-12-1311-2019.html) found contamination on one humidity sensor and advised ground checks before reflight. The blind spot is that a vehicle returning through its own profile carries free cold downwards. A balloon sonde discarded aloft cannot exploit this. Here, that cold operates a physical reference on every flight, using cells a local workshop can fill, seal and verify against an ice bath.

## Core Concept

**1. The melt-plateau dew cell.** Each cell is a 10 × 10 mm cup, 3 mm deep, closed by a polished, gold-plated copper mirror 0.3 mm thick. The cup holds open-cell aluminium foam (about 10% dense, effective conductivity 5–7 W/m·K) filled with about 0.2 g of n-alkane of at least 99% purity, leaving 10% void for expansion. The lid is sealed, and 10 mm of closed-cell foam insulates the back and sides. A bead thermistor is bonded behind the mirror. An infrared LED and phototransistor detect scattered light from dew. The baseline set is:

| Cell | Alkane | Nominal melting point |
|---|---|---|
| A | n-tetradecane | 5.9 °C |
| B | n-pentadecane | 9.9 °C |
| C | n-hexadecane | 18.2 °C |
| D | n-heptadecane | 21.9 °C |

Each filled batch is checked once against a reference thermometer because impurities shift the melting point; 1 mol% lowers tetradecane's by roughly 0.14 K. All four points lie above 0 °C, avoiding dew-versus-frost ambiguity on the plateau.

**2. Harvesting cold with asymmetric airflow.** The cells sit in a duct with a rear-facing inlet that rejects most cloud droplets and rain. One servo flap sets two flow states: open, about 15 m/s (heat-transfer coefficient h_f ≈ 120 W/m²K), and throttled, about 1 m/s (h_m ≈ 40 W/m²K). The flap stays open during the climb and upper descent, freezing the cells quickly. It throttles when descending air warms to 5.4 °C, so the stored cold is spent slowly. For lapse rate Γ, vertical speed w, height H flown above a cell's melting level and distance D below it:

- Freezing energy per area, both passes: E_f = h_f·Γ·H²/w
- Melting energy per area: E_m = h_m·Γ·D²/(2w)
- Ideal plateau reach, if not limited by cell capacity: D = H·√(2h_f/h_m) ≈ 2.45H

Consider a 30 °C surface, Γ = 6 K/km, w ≈ 4.25 m/s and a 5 km ceiling. Tetradecane's melting level is near 4.0 km, so H = 1.0 km and E_f ≈ 170 kJ/m². Ideal reach is 2.45 km. Allowing 40% energy loss to condensation, side leaks and sensible heating leaves about 1.9 km, enough to resolve dew-point depressions up to about 11 K. The other cells spend longer in cold air and can approach their full capacity of roughly 300–440 kJ/m².

**3. Reading the reference.** On the climb, each mirror lags warmer than the air and dries, giving a clean optical baseline. On descent it lags colder, by about 2–3 K before melting begins, then holds near its melting point while the air warms. Dew forms once the air's dew point exceeds mirror temperature. The onboard algorithm is:

1. Record mirror temperature T_c, air temperature T_a, scatter signal S, raw humidity RH_raw and pressure at 5 Hz.
2. Flag a plateau when |dT_c/dt| < 0.003 K/s for 30 s while T_a rises and T_c is within 0.5 K of the expected melting point T_m.
3. Set the thermistor offset δ = T_c(plateau start) − T_m, and apply it to that cell's whole descent, including any dew event before the plateau.
4. Detect dew when S exceeds baseline by five standard deviations. Because early film mass grows approximately as t², fit √S against time and extrapolate to zero for onset time t₀.
5. Calculate the anchor RH* = 100·e_s(T_c(t₀) − δ)/e_s(T_a(t₀)), where e_s is saturation vapour pressure over water.
6. Update RH_true = a + b·RH_raw with a slowly varying Kalman filter across flights, after correcting the polymer sensor's time lag. Reject anchors with irregular baselines or innovations above three standard deviations.

If the film grows evenly, it should become detectable (about 0.05 g/m²) roughly 13 s after onset, or about 50 m of descent. Uncorrected dew-point error would be about 0.3 K, equal to roughly 2% of vapour pressure. A cell that stays dry until its plateau ends still provides an upper limit on dew point.

**4. Transferring temperature to the air sensor.** A plateau calibrates its own thermistor, not the exposed air-temperature bead. After landing, the sensor head therefore spends 15 minutes in a shaded, fan-mixed box. Cells away from their melting points equilibrate with the air bead, and their corrected mean resets it. Any cell within 1 K of melting is excluded.

**5. The carrier aircraft.** The baseline is a 2.2 kg foam motor-glider with 2 m span, a folding pusher propeller, airbrakes and an open-source autopilot. Eight 21700 lithium-ion cells provide 144 Wh. It climbs at 4.5 m/s and descends at 4 m/s in circles of about 100 m radius, taking about 40 minutes. During each circle, satellite-navigation ground-velocity vectors trace a circle whose centre is the wind and whose radius is true airspeed. This known method gives wind about every 120–160 m of height. Damaged foam can be glued, and motor, servos, battery and sensor head are separate plug-in modules.

**6. Disclosed variants.** An optional 0 °C water cell with silver iodide nucleant adds a colder reference on clear-air flights above the freezing level, but raises icing exposure. n-Octadecane (about 28 °C) suits very humid coasts. The cell set may also be fitted to multirotors, return gliders or recovered balloon sondes.

## Physics & Logical Feasibility

Gravitational energy is 2.2 × 9.81 × 5,000 = 108 kJ, or 30 Wh. At a lift-to-drag ratio of 10 and 18 m/s, drag adds about 12 Wh. At 55% propulsion efficiency the climb needs about 76 Wh; avionics add 3 Wh. This uses about 55% of the battery.

Heat always flows from warm to cold: cells freeze only where air is below T_m and melt only where it is above. At a 5 K air–mirror difference and h_m = 40, flux is 200 W/m². Across 1 mm of filled foam this produces only about 0.04 K error, against about 1 K through plain liquid alkane.

Critical assumptions are little supercooling in the foam, a normal temperature decrease with height and a clean mirror. Hygroscopic dust can trigger early dew. These figures are design estimates, not test results.

## Implementation Readiness & Key Constraints

The aircraft uses available components; the dew cell is an untested concept. An estimated 30-month programme costs about $750,000:

1. **Months 0–8, $130,000:** build cells; test plateau repeatability, sealing and 500 freeze–thaw cycles.
2. **Months 6–14, $170,000:** test dew onset in a humidity chamber with controlled airflow and dust.
3. **Months 10–20, $200,000:** integrate aircraft; expand altitude in segregated airspace.
4. **Months 18–30, $250,000:** fly beside radiosondes at two African stations in wet and dry seasons.

Proceed only if anchors agree within 0.5 K dew point of a reference hygrometer. Beyond-visual-line-of-sight approval is the main dependency. Stations should seek a scheduled airspace reservation, coordinated with air traffic control and published by NOTAM, building on existing balloon-release procedures.

## Utility & Purpose

Forecasters need low-level moisture, inversions and wind shear to judge whether storms will form. This system would supply those measurements twice daily without lifting gas or disposable electronics. Direct beneficiaries are national weather services; farmers, flood agencies, airports and heat-health planners benefit through better forecasts. Two trained staff could launch by hand, land on grass, wipe the mirrors with distilled water and swap batteries. Immediate uses include reopening silent upper-air stations for lower-atmosphere observations, and filling days between balloon launches at stations with few sondes. A solar-charged battery bank can supply the roughly 0.1 kWh needed per flight.

## Potential Applications & Impact

Profiles can be encoded in BUFR and sent through the WMO Information System, fitting existing forecasting workflows. The first use would be data assimilation and local storm forecasting. The cells could also support air-quality studies, malaria-climate research, wildfire meteorology and validation of satellite humidity retrievals.

The wider contribution is a portable reference that travels with the instrument. Any sensor repeatedly crossing a phase-change temperature could use the same approach, including mountain cable cars, tethered balloons and cold-chain monitors. If proven, it could shift low-cost environmental sensing from "replace when uncertain" to "verify on every cycle". Long, traceable records from reused instruments would be especially valuable in regions where climate observations are sparse.

## Market/Adoption Feasibility (If Applicable)

Estimated costs per flight are:

| Item | Basis | Cost |
|---|---|---|
| Airframe, motor, servos | $350/150 flights | $2.33 |
| Battery | $70/300 | $0.23 |
| Avionics, radio | $300/600 | $0.50 |
| Sensor head | $60/300 | $0.20 |
| Ground kit | $1,500/3,000 | $0.50 |
| Repairs, electricity | Allowance | $1.00 |
| Aircraft loss | $780, one per 200 flights | $3.90 |
| **Total before labour** | | **$8.66** |

Loss rate dominates: one loss per 100 flights raises the total to $12.56. A station needs about three aircraft for continuity. Imported motors, batteries and alkanes remain necessary, but are reusable. Insurance, permits and training are excluded and could be significant.

## Risk & Counterarguments

The strongest objection is altitude: 5 km cannot replace a full balloon sounding, meet the recalled 30 hPa expectation for the Global Basic Observing Network, or directly measure total storm energy. Upper levels must come from models, satellites or occasional balloons. Flights stop for nearby lightning, or wind above 70% of true airspeed, creating gaps on important days. In cloud, the climb ends at +1 °C to avoid icing. Dry layers, inversions or a low ceiling may yield few valid anchors. Harmattan dust may bias dew onset. Collision and falling-aircraft risks require geofencing, traffic coordination and sparsely populated flight areas. Alkanes are combustible, though each aircraft carries under 1 g.

## Open Questions & Future Research Directions

Key questions are how repeatable the plateaus remain after hundreds of cycles, how dust chemistry shifts dew onset, and how many independent anchors each climate provides. Researchers should compare aluminium foam with expanded graphite, and optical detection with interdigitated electrodes. A sharp-melting material near 14 °C would fill the gap between cells B and C. Joint estimation could use plateau duration as an independent check on airflow and heat transfer. Forecast experiments should establish how much value 5 km profiles add. Later work could test routine flights to 6–7 km, given proven ice protection and regulatory approval.

## Novelty Threshold Justification

**Medium Novelty:** a cross-domain synthesis with a specific new mechanism. The closest architecture found, [US5299867A](https://patents.google.com/patent/US5299867A/en), throttles heat flow to a cryogenic sink and stabilises condensate with an active heater. The closest calibration art is the [gallium phase-change reference](https://www.researchgate.net/publication/278123689_Phase_Change_References_for_In-Flight_Recalibration_of_Orbital_Thermometry), which addresses thermometry, not humidity. New relative to both are: a melting cell serving simultaneously as dew mirror and thermometer reference; recharge from cold air in the vehicle's own profile; asymmetric duct flow extending the plateau; and retroactive correction of dew events. Aircraft soundings and circling-flight wind retrieval are not claimed as new. The review used search excerpts, not full documents, so it is not a legal novelty opinion.

## References & Prior Art Checks

- [US5299867A, cryogenic hygrometer](https://patents.google.com/patent/US5299867A/en)
- [Sugidachi et al., SKYDEW preprint, 2024](https://www.gruan.org/gruan/editor/documents/paper/Sugidachi2024_preprint_egusphere-2024-635.pdf)
- [Phase Change References for Orbital Thermometry](https://www.researchgate.net/publication/278123689_Phase_Change_References_for_In-Flight_Recalibration_of_Orbital_Thermometry)
- [Drone-Based Atmospheric Soundings, 2022](https://www.mdpi.com/2504-446X/6/12/404)
- [Windsond evaluation, Kumasi, 2019](https://amt.copernicus.org/articles/12/1311/2019/amt-12-1311-2019.html)

**Prior art searched:**

1. "passive chilled mirror dew point hygrometer phase change material melting plateau holds mirror temperature constant latent heat patent". Used: US5299867A, SKYDEW.
2. "in-flight calibration radiosonde or drone temperature humidity sensor melting point fixed-point cell n-alkane OR gallium OR ice reference descent dew onset". Used: orbital phase-change references.
3. "reusable uncrewed aircraft atmospheric sounding replace radiosonde Africa cost per sounding humidity sensor drift recalibration 5 km profile". Used: drone soundings, Windsond evaluation.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/alkane-melt-plateau-dew-mirrors-for-self-calibrating-reusable-weather-sounding-aircraft)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-alkane-melt-plateau-dew-mirrors-for-self-calibrating-reusable-weather-sounding-aircraft)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-alkane-melt-plateau-dew-mirrors-for-self-calibrating-reusable-weather-sounding-aircraft)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Alkane-Melt-Plateau-Dew-Mirrors-for-Self-Calibrating-Reusable-Weather-Sounding-Aircraft.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Alkane-Melt-Plateau-Dew-Mirrors-for-Self-Calibrating-Reusable-Weather-.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Alkane-Melt-Plateau-Dew-Mirrors-for-Self-Calibrating-Reusable-Weathe.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/stKYp04GcKOBq9x-78w3OtUjuG6IaVkQ6RC0cruuzvU)
- [View Implementation Guide on Arweave](https://arweave.net/MzdRYcZwkPGhBDhxrBJUdgav_N8e2re1A-21vbO_YIA)

**Suggested Citation:**
> Unpatentable.org (2026). *Alkane Melt-Plateau Dew Mirrors for Self-Calibrating Reusable Weather-Sounding Aircraft.* Defensive Publication Series.
> https://unpatentable.org/innovation/alkane-melt-plateau-dew-mirrors-for-self-calibrating-reusable-weather-sounding-aircraft

---

```json
{
  "domain": "Space & Aerospace",
  "subdomain": "Aerial Mobility",
  "published": "2026-12-31",
  "arweave_main_tx": "stKYp04GcKOBq9x-78w3OtUjuG6IaVkQ6RC0cruuzvU",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "MzdRYcZwkPGhBDhxrBJUdgav_N8e2re1A-21vbO_YIA",
  "value_unlocked": "$0.88B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
