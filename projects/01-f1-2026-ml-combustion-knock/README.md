# Machine-learning combustion control & knock prediction for an ethanol-fuelled 2026 F1 power unit

**MSc dissertation (ENGR7019) · Oxford Brookes University · June 2025 · Individual**
**Tools:** GT-Suite (GT-Power, Data Mining Toolkit) · Latin Hypercube DoE · Gaussian Process Regression / Kriging · neural networks

---

## The problem

The FIA 2026 F1 power-unit regulations keep the 1.6 L turbocharged V6 but move to 100 % sustainable fuel, remove the MGU-H and push towards a 50/50 ICE/electric power split. Ethanol-containing fuels burn faster and resist knock better than gasoline, but calibrating spark timing, mixture and valve timing for a new fuel at 10,000+ rpm is expensive if every point needs a full 1D simulation or a dyno test.

**Question:** can a physics-based engine model plus a machine-learning surrogate map combustion and knock behaviour quickly enough to find a safe, high-output calibration window?

## Engineering rationale

**Why 1D with a learned surrogate rather than 3D CFD.** A full 3D combustion CFD run would cost hours per case; the knock question is really a sweep across four inputs, so I need thousands of points, not one. GT-Suite's 1D wave action with a turbulent flame-speed combustion model keeps the physics that matters (pressure and burn rate vs crank angle) and runs in seconds. A Gaussian Process surrogate on top of that collapses the sweep to a sub-second query while preserving an uncertainty estimate — what I need for a design-of-experiments study, not for a single operating point.

**Why GPR rather than a neural network.** For this problem (four continuous inputs, five continuous outputs, ~900 training points) GPR fits cleanly without hyperparameter tuning, interpolates exactly through training points, and exposes posterior variance — useful at the DoE boundaries, where I most want to know "don't trust me here." A neural network is more flexible but needs more data to generalise.

**Why 900 Latin Hypercube samples rather than a 7⁴ = 2,401 full grid.** Latin Hypercube has space-filling properties that give you almost the full-grid information with 35–40 % of the runs, which matters when each case still takes seconds of solver time.

**Key assumptions and where they bite.**

| Assumption | Why it's OK here | What would break it |
|---|---|---|
| Single cylinder with a pressure boundary | Captures in-cylinder physics; the question is about combustion, not air-path transients | Turbo lag, cross-cylinder flow pulses, scavenging |
| Steady state at 10,500 rpm | Reference data is at steady state | Lap transients, gear shifts, part-load |
| E20 properties from the Kinetics-Fit library | Standard SI engine fuel data | Blend variation, aromatic content, high-pressure effects |
| GT's induction-time knock index | Standard for SI engine design | Low-temperature chemistry (ethanol has different pre-ignition behaviour than gasoline) |

## Physics in brief

**First-law heat release** (what the pressure trace is telling me about combustion):

> dQ/dθ = (1/(γ−1))·V·dp/dθ + (γ/(γ−1))·p·dV/dθ

**Mass fraction burned via Rassweiler–Withrow** (pressure rise minus the isentropic compression rise):

> mb(θ) = [(p·V^n)_θ − (p·V^n)_start] / [(p·V^n)_end − (p·V^n)_start]

**Knock onset** (induction-time integral exceeds unity before the flame finishes the burn):

> τ⁻¹ = A·p^a · exp(−B/T),     ∫ dt/τ ≥ 1 → knock

**GPR surrogate** (predicts an output y and its uncertainty σ at a new input x*):

> y(x*) = k*ᵀ (K + σ²I)⁻¹ y,   σ²(x*) = k(x*,x*) − k*ᵀ (K + σ²I)⁻¹ k*


## Approach

```
GT-Suite single-cylinder model  →  Latin Hypercube DoE (900 cases)  →  ML surrogates (Linear / NN / GPR)  →  Optimisation sweeps
   E20, 10,500 rpm                  AFR · spark · IVC · turbulence       80/20 train-test, RMSE & R²          knock-safe window
```

1. **Engine model.** I built a single-cylinder GT-Suite model representing one cylinder of the 2026 1.6 L V6, with a pressure boundary replacing the turbocharger (boost set to match reference trapped mass and IMEP). Combustion used GT's turbulent flame-speed model with E20 properties from the Kinetics-Fit gasoline–ethanol database. Output resolution was 0.1° CA to capture the fast pressure rise. No EGR, in line with the regulations.
2. **Calibration and validation.** I calibrated against published 2026 F1 E20 data (Fuss & Samuel, 2025) by tuning AFR, spark timing, intake temperature and the flame-speed multiplier.
3. **Design of experiments.** Four inputs at seven levels each (2,401 possible combinations), sampled with Latin Hypercube to give 900 simulated cases:

   | Input | Range |
   |---|---|
   | Air–fuel ratio | 19.5 – 21.0 |
   | Spark timing | −34 to −28° CA |
   | Intake valve closing | −379 to −364° CA |
   | Turbulent flame multiplier | 1.4 – 1.8 |

   Outputs: IMEP, peak cylinder pressure, combustion duration (10–90 % MFB), knock index, volumetric efficiency and thermal efficiency.
4. **Surrogates.** I trained linear regression, neural-network and Gaussian Process Regression models in GT's Data Mining Toolkit (80 % train / 20 % test, normalised inputs, grid-searched hyper-parameters) and compared them on RMSE and R².
5. **Heat release and knock.** First-law apparent heat release, dQ/dθ = γ/(γ−1)·p·dV/dθ + 1/(γ−1)·V·dp/dθ, plus GT's knock-index model (induction-time integral) to track knock onset and unburned mass fraction.

## Results

**Validated baseline:** IMEP 28.02 bar · peak pressure ≈ 335 bar at ≈ 11° ATDC · trapped mass 1.13 g/cycle · CA50 ≈ 10° ATDC.

| Predicted vs measured cylinder pressure | Predicted vs measured P–V diagram |
|---|---|
| ![Cylinder pressure validation](images/cylinder-pressure-validation.png) | ![PV diagram validation](images/pv-diagram-validation.png) |

**Surrogate performance:** GPR was the best model, with **R² > 0.95 on all five outputs**, strongest on IMEP and combustion duration. Linear regression could not capture the non-linear AFR response, and the neural network needed more tuning to match GPR. The GPR surrogate predicts a case in **under one second**, which made dense sweeps practical.

![IMEP response surface from the GPR/Kriging surrogate](images/imep-response-surface-gpr.png)
*IMEP response to spark timing and AFR from the Kriging surrogate.*

**What drives what** (main effects, scatter and Morris sensitivity):

| Input | Strongest effect |
|---|---|
| Spark timing | Knock index (advance ↑ IMEP but ↑ knock) |
| Turbulence multiplier | Burn duration (higher turbulence → shorter burn, peak pressure closer to TDC) |
| Intake valve closing | Volumetric efficiency (later IVC beyond ~370° CA → lower VE and trapped mass) |
| AFR | IMEP (non-linear; leaner than ~20.5 slows the burn but lowers knock tendency) |

![Volumetric efficiency vs cam timing and AFR](images/volumetric-efficiency-vs-cam-timing.png)

**Knock window:** knock onset sat between −15° and −12° CA with unburned mass fraction ≈ 0.998 at onset. Optimisation sweeps on the GPR surrogate showed that spark could be advanced to about **−30° CA without knock** when paired with a slightly richer AFR and higher turbulence, while holding IMEP near the 27 bar target.

![GT-Suite single-cylinder model](images/gt-suite-single-cylinder-model.png)

## Limitations

- Single cylinder, so no cylinder-to-cylinder variation or crank dynamics
- Fixed intake pressure boundary instead of a full turbo model, so no turbo lag or compressor-efficiency effects
- Steady state at 10,500 rpm only, with no transients, gear shifts or part load
- Default knock model, not re-tuned with new chemical-kinetics data
- Surrogates are only valid inside the DoE ranges

## Next steps

- Extend to transient and part-load operation, and add a full compressor–turbine model for boost-limited running
- Close the loop: use the surrogate in a real-time spark-advance controller driven by predicted knock
- Connect simulation outputs to a telemetry tool such as ATLAS for trackside calibration
- Add a chemistry-based knock model to test sensitivity to ethanol content and octane

## Reading the numbers in context

- **IMEP 28.0 bar** sits in the band reported for current and next-generation F1 PUs (≈25–30 bar). It's not a record; it's "matches the class", which is the right target for a design study.
- **Peak cylinder pressure ≈330 bar** is at the upper end of PU bearing-design practice. Design margin here is tight: a 10 % overshoot from a knock event takes you into territory that bearings and ring packs don't tolerate for long.
- **GPR R² > 0.95 on all five outputs** means the surrogate captures more than 95 % of the response variance; the remaining ~5 % is a combination of simulator numerical noise and the small bias that GPR adds inside the DoE boundaries. Away from the DoE box the posterior variance climbs quickly, which is the honest signal to stop trusting it.
- **Knock-safe spark advance to about −30° CA** is 2–4° beyond what gasoline-based calibrations typically allow at this pressure; it's believable because E20 has higher octane and faster laminar flame speed than reference gasoline, both of which push the knock limit further from TDC.

## Skills demonstrated

1D combustion modelling · model calibration and validation · DoE · Gaussian Process / Kriging surrogates · sensitivity analysis · heat-release and knock analysis · FIA 2026 PU regulations
