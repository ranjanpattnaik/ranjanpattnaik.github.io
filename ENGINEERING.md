# Engineering notes

A short guide to how I think about the projects in this portfolio. Each project README has its own rationale, physics and interpretation sections; this file explains the method that runs through all of them.

## How I pick a method

The right tool for an engineering question is the simplest one whose assumptions you can defend. I work out from the question, not the tool:

- **Can a scaling argument settle it?** If an order-of-magnitude estimate rules the answer in or out, the modelling stops there. Example: before the Mexico GP turbo study, standard-atmosphere density at 2,200 m is 20–22 % below sea level — that already told me the air mass flow deficit would be in that range.
- **1D before 3D.** Wave action, lumped thermal networks and quasi-steady vehicle models answer most powertrain design questions in seconds per case, so I use them for sweeps, trade studies and calibration search. 3D CFD and FEA come in when the loss mechanism is geometric (plenum flow separation, stress concentration at a fillet) and the 1D model can't carry it.
- **Model-based before purely empirical.** A physics model shows you which inputs matter and lets you extrapolate; a surrogate fitted on top of it learns the interactions quickly without losing the physics underneath. That's the pattern in the dissertation: a calibrated GT-Suite model, 900 Latin Hypercube cases on top, then a Gaussian Process surrogate for optimisation.
- **Test to validate, not to discover.** Rig and dyno time is expensive, so I use it to confirm or falsify a model prediction, not to fish for trends. Where tests exist (the Prius thermal data, the fatigue lab, published rocker-pad measurements), the project shows the comparison.

## Assumptions and where they bite

Every model in this portfolio is bounded by assumptions I've written down in the project's README. The common ones:

- **Steady state in a transient system.** The 2026 F1 cylinder and the Mexico turbo are both solved at a single operating point. The result is the right trend but not the lap-average; transients are the next step.
- **Single-cylinder standing in for a V6.** Cylinder-to-cylinder variation, cranktrain dynamics and header interference are left out. The dissertation surrogate only applies to one cylinder, so a six-cylinder calibration would need separate models or a cross-cylinder correction.
- **Fixed property boundaries.** Ambient pressure, inlet temperature and ATF properties are held constant. Each is a first-order driver; temperature-dependent corrections are flagged where they would change the answer.
- **Published maps and data as truth.** Turbo maps, cell datasheets and material properties come from third parties. The project states where the operating point sits inside the supplied range; extrapolation past it is called out.

## Reading results against context

An engineering number only means something next to a benchmark. Each project puts its headline next to published data or a physical limit:

- **IMEP 28.0 bar at 10,500 rpm** sits in the band reported for current and next-generation F1 PUs (≈25–30 bar); peak cylinder pressure ≈330 bar is at the upper range of PU bearing-design practice.
- **22 % density deficit at 2,200 m** is the ISA value for Mexico City's altitude; the turbo study shows how that shifts the operating point rather than describing it in isolation.
- **Volumetric efficiency 96.5 %** on the BMW-type intake is high but believable for a well-tuned NA engine with resonance ram effect; BMW's own measured data (Otto et al., 2000) shows the same trend.
- **End-winding temperature 169 → 92 °C** moves the motor from the edge of its Class H 180 °C insulation limit into a large margin, which is the whole point of the 4th-generation Prius cooling architecture.
- **S-N predicted load within 1.1 % and 8.6 % of the test loads** is consistent with the scatter that Marin-factor methods are expected to carry; the plain beam lasting 7× the target life shows the conservatism built into those factors.

## Sensitivities and what I don't know

Every project ends with a "limits & next steps" section. The themes:

- **Extrapolation past calibration.** Surrogates are only trusted inside the DoE range; turbo maps are only trusted inside the supplied grid.
- **Material and fluid properties at operating temperature.** Fatigue factors, ATF viscosity, cell internal resistance all move with temperature; the first-order result holds, the exact number drifts.
- **Transient vs steady state.** Lap simulations, driveability, warm-up and cold-start are the natural next step on every powertrain project here.
- **Sample size on the test side.** The fatigue lab used one specimen per condition, so model error and natural scatter aren't separated.

## Reproducibility

Where the result came out of a script or a spreadsheet, I've included the code or the data: the intake-manifold plots are regenerated from a CSV with a Python script, the pack sizing and the S-N prediction are small Python scripts that print the same numbers that go in the README. The full GT-Suite, Ansys and Multisim models aren't published because the coursework is assessed, but they're available on request.
