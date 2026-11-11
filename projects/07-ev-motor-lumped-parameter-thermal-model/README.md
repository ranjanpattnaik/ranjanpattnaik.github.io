# Lumped-parameter thermal model of a hybrid traction motor with ATF cooling

**ENGR7031 Electric Powertrain Systems (Thermal) · Oxford Brookes University · December 2024 · Individual**
**Tools:** OpenModelica · Toyota Prius motor test data (ORNL) · IEC 60034-6 / IEC 60085

---

## The problem

Motor temperature limits continuous power. Winding insulation has a hard limit, and magnet and copper losses rise with temperature. Lumped-parameter thermal networks (LPTN) predict component temperatures fast enough for design iteration and real-time derating, unlike CFD or FEA. The brief: review machine thermal modelling, choose a published cooling study, and implement it in open-source software.

## Literature review (summary)

- **Heat sources:** copper (Joule) losses dominate, with iron and mechanical losses on top
- **Modelling options:** CFD for detail, FEA for conduction, and LPTN as RC networks for speed. Hybrid CFD–LPTN and LPTN–2D-analytical methods balance accuracy and run time.
- **Emerging cooling:** phase-change materials (high latent heat, but low conductivity needs metal foams or nano-additives), 3D-printed windings with integrated heat sinks, and spray cooling
- **Regulation context:** I compared the electric-drive rules for Formula E (single rear motor, spec battery) and WEC LMDh (spec 50 kW hybrid system)

## Engineering rationale

**Why LPTN rather than 3D CFD or FEA thermal.** Winding temperature at 1,000 s is a duty-cycle question; CFD takes hours per transient run, LPTN takes seconds. For design iteration (does the cooling architecture give enough margin to the insulation limit?), LPTN is in the right speed band. CFD comes in to calibrate the LPTN's convection coefficients once, not every time.

**Why validate against the Oak Ridge National Laboratory (ORNL) Prius tests.** They're the only publicly available dataset with instrumented windings across coolant temperatures, which is exactly what I need to pin the baseline network. Validating against someone else's measurements on the same machine is always stronger than fitting to your own.

**Why ATF (automatic transmission fluid) cooling specifically.** The 4th-generation Prius (Matsumoto et al., SAE 2019-01-2312) uses ATF as the cooling medium and reports a >50 % drop in thermal resistance from the earlier water-jacket design. ATF is dielectric, so it can flow directly through the end windings — the shortest possible path from heat source to coolant.

**Why 2–5 % of rated power as the loss estimate.** For a well-designed PMSM the copper loss at continuous duty sits in this band, which is enough to work with at the architecture-trade stage. Loss maps from actual duty-cycle work would tighten the number for a specific drive cycle.

**Key assumptions and where they bite.**

| Assumption | Why it's OK | What would break it |
|---|---|---|
| Lumped nodes per thermally homogeneous region | Standard LPTN practice | Local hot spot at an inter-turn insulation defect |
| Temperature-independent properties | ±10 % error, acceptable at the architecture stage | Precise life predictions, cold-start |
| Fixed loss input (not coupled to a drive cycle) | Right for architecture trade | Duty-cycle-specific sizing |
| Steady 60 °C ATF inlet | Matches the Prius control reference | Hot-weather lap simulation |

## Physics in brief

**Node energy balance** (what every lumped thermal model reduces to):

> C_i · dT_i/dt = Q_gen,i − Σⱼ (T_i − T_j) / R_ij

where C_i is the node heat capacity, R_ij the thermal resistance to neighbouring node j.

**Convective film to the ATF** (the dominant path in the new architecture):

> R_conv = 1 / (h·A),    h = Nu·k_fluid/D_h,    Nu = 0.023·Re^0.8·Pr^0.4 (Dittus–Boelter)

**Class H insulation limit** (the design boundary this whole study targets):

> T_winding,max ≤ 180 °C (IEC 60085 Class H)

Life halves every 10 °C above the limit (Arrhenius rule of thumb), which is why 92 °C vs 169 °C isn't a cosmetic improvement — it's an order of magnitude on winding life.


## Approach

1. **Baseline LPTN.** I built a Prius traction-motor network in OpenModelica with 38 thermal resistances and 10 capacitances, calculated from motor geometry and material data, and simulated it for 1,000 s.
2. **Validated it** against ORNL Prius motor thermal tests (Marlino & Rogers, 2005). Measured winding temperatures were 156–168.5 °C across 35–105 °C coolant, against a ~170 °C winding limit. The model's end-winding temperature reached **≈ 169 °C**, in line with the measured range.
3. **Investigation:** Prius cooling across four generations (Matsumoto et al., SAE 2019-01-2312), from water jackets to direct ATF stator-coil cooling to an ATF heat exchanger with rotor-core cooling, which the paper reports cut thermal resistance by more than 50 %.
4. **Implemented 4th-gen ATF cooling** in the model:
   - ATF heat exchanger at **0.1 kg/s**, 60 °C inlet; IC71W indirect liquid cooling per IEC 60034-6
   - Stator copper loss estimated at 2–5 % of the 53 kW rating (1.06–2.65 kW), with a **1.5 kW** baseline heat flow

![OpenModelica lumped-parameter thermal network](images/openmodelica-lptn-model.png)

## Results

| Baseline end-winding temperature | End-winding temperature with ATF heat exchanger |
|---|---|
| ![Baseline](images/end-winding-temperature-baseline.png) | ![ATF cooling](images/end-winding-temperature-atf-cooling.png) |

- End-winding temperature after 1,000 s fell from **≈ 169 °C to ≈ 92 °C** with the ATF heat exchanger, leaving a large margin to the Class H (180 °C, IEC 60085) insulation limit.
- Stator-node heat-flow and thermal-resistance outputs confirm that heat now leaves through the ATF path.

![Stator temperature and heat flow](images/stator-temperature-heat-flow.png)

## Limitations & next steps

- Temperatures were still rising at 1,000 s, so a longer run is needed for steady state
- Average losses were used; coupling loss maps to a drive cycle (speed/torque → copper and iron loss) would give transient duty-cycle temperatures
- ATF properties were held constant; temperature-dependent viscosity and the convection coefficient should be added
- The next modelling target is a rare-earth-free machine with the same cooling architecture

## Reading the numbers in context

- **Winding 156–168.5 °C at baseline (ORNL measurement)** sits 10–25 °C below the 180 °C Class H limit at the Prius's continuous rating. That's a small margin for a production car with varying drive cycles — which is exactly the problem the 4th-generation redesign solved.
- **Winding 92 °C with ATF heat exchanger** is ~90 °C below the limit, which looks wasteful until you remember that insulation life doubles roughly every 10 °C below the limit. In practice the extra margin is spent on continuous-power uprating.
- **38 resistances, 10 capacitances** is mid-sized for an LPTN; models in the literature range from 10 nodes (concept stage) to 200+ (detailed thermal design). The number is a trade between calibration effort and local-temperature resolution.
- **1,000 s simulation** is representative of a continuous-rating steady state but not of lap-by-lap racing; the next step adds duty-cycle losses and a wider temperature range on the ATF inlet.

## Skills demonstrated

Lumped-parameter thermal networks · OpenModelica · model validation against test data · motor cooling design · thermal and insulation standards
