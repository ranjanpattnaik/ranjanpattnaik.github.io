# Cylinder-pressure combustion analysis & in-cylinder pressure reconstruction

**ENGR7029 Racing Engine Systems – Thermal (Advanced Combustion Analysis) · Oxford Brookes University · November 2024 · Individual**
**Tools:** AVL IndiSet data · Excel · MATLAB

---

## The problem

Cylinder pressure is the most direct measurement of combustion, but it isn't combustion itself: volume change, heat transfer, crevice flow and blow-by all shape it too. The brief had two parts:

1. Turn measured pressure data from a fully instrumented **1.6 L GDI engine** (BMW Mini: 77 × 85.8 mm, 138.4 mm con-rod, CR 10.5) into mass fraction burned and heat release.
2. Critically review a recent paper that uses cylinder pressure, then test whether its method can be implemented.

## Engineering rationale

**Why Rassweiler–Withrow before the full first-law heat release.** R–W is a one-equation, no-property-data method that gives a good mass-fraction-burned trace from the pressure rise alone; it's the right first pass. The first law adds γ(T) and heat-loss modelling, which are worth the effort for calibration but not for diagnosing whether a cycle is even burning normally.

**Why the Moro pressure-reconstruction paper for Part 2.** It targets a real production problem (one transducer, four cylinders, need the pressure trace anyway for torque-based control) using signals that every modern ECU already has. That's the kind of method that ends up in shipped software, which is why it was worth implementing rather than just reviewing.

**Why a simplified four-cylinder MATLAB model rather than coupling to a 1D code.** The question is whether the inversion from crank-speed to combustion pressure is identifiable; adding a full engine model would obscure it. The simplified model lets me test the algorithm on signals where I know the ground truth.

**Key assumptions and where they bite.**

| Assumption | Why it's OK | What would break it |
|---|---|---|
| Polytropic compression and expansion with fixed n | Captures mean property variation | Heavy EGR, water injection |
| Rigid cranktrain (no torsional modes) | Below 4,000 rpm on this engine | Turbo lag, dual-mass flywheel resonances |
| No crevice losses in the first-law balance | First-order OK for MFB phasing | Absolute heat-release magnitude, emissions work |
| Ergodic, Gaussian speed noise in the inversion | Required for the frequency response function | Misfire bursts, strong transients |

## Physics in brief

**First-law apparent heat release** (derived from dU + dW = dQ with constant properties):

> dQ/dθ = (1/(γ−1))·V·dp/dθ + (γ/(γ−1))·p·dV/dθ

**Wiebe function fit** (a compact parameterisation of a typical SI burn shape):

> x_b(θ) = 1 − exp[−a·((θ − θ_s)/Δθ)^(m+1)]

where a ≈ 5 for 99 % burn, m ≈ 2 for typical SI combustion.

**Cranktrain torque balance** (how speed carries combustion information):

> J·θ̈ = T_gas(θ, p_cyl) − T_recip(θ, ω²) − T_load

Removing the reciprocating-inertia term T_recip, which grows with ω², gives a "synthetic speed" that correlates with the gas torque — the key insight Moro et al. exploited.


## Part 1 — Mass fraction burned and heat release

- Mean cycle pressure at several speed and load points, with volume from the slider-crank relation:
  `V(θ) = Vd/(r−1) + Vd/2 · [R + 1 − cos θ − (R² − sin²θ)^½]`
- Start and end of combustion identified from departure from polytropic compression and expansion (pVⁿ)
- **Rassweiler–Withrow** MFB: `mb = [(pVⁿ)θ − (pVⁿ)start] / [(pVⁿ)end − (pVⁿ)start]`
- **Wiebe** fit: `mb = 1 − exp[−a((θ − θs)/Δθ)^(m+1)]`
- **Single-zone first-law heat release**, derived from first principles:
  `dQ/dθ = 1/(k−1) · V dp/dθ + k/(k−1) · p dV/dθ`

## Part 2 — Reviewing and re-implementing pressure reconstruction from crankshaft speed

**Paper reviewed:** Moro et al., *In-cylinder pressure reconstruction based on instantaneous engine speed signal* (2002).

The idea is to avoid an expensive pressure transducer in every cylinder by working out combustion pressure from the crankshaft speed signal.

- Motored pressure is modelled as polytropic (n = 1.32 compression, 1.27 expansion) from the state at intake-valve closing and mapped across the operating range. Only the **combustion pressure** term is left unknown.
- The reciprocating-mass inertia torque grows with speed² and masks the gas torque at high rpm. Removing it gives a **"synthetic" engine speed** that correlates with indicated torque.
- A frequency response function links synthetic speed to combustion pressure. Comparing a firing cycle with a misfire, `Ar · p_comb(t) · f_crank = J · Δθ̈_s(t)`, isolates the combustion contribution.

**My implementation:** I built a simplified four-cylinder model in MATLAB using piston area, crank radius and operating conditions. It generates synthetic speed signals from crankshaft dynamics and reconstructs combustion pressure for steady and transient cases.

| Motored vs reconstructed pressure | Synthetic speed and pressure reconstruction |
|---|---|
| ![Pressure reconstruction](images/pressure-reconstruction-motored-vs-reconstructed.png) | ![Synthetic speed](images/synthetic-speed-and-pressure-reconstruction.png) |

## Evaluation

- **Strengths:** high sensitivity to misfire and abnormal combustion, and it reuses the crank sensor every ECU already has, so it suits torque-based drive-by-wire control in both PFI and GDI engines.
- **Limits:** on a 4-cylinder engine each cylinder can only be recovered over a 180° window. With more than four cylinders the expansion strokes overlap and full recovery is much harder, which matters for V6/V8 racing engines. Accuracy also depends on mapping the motored pressure over the whole operating range.
- **Next step:** feed reconstructed pressure into a misfire and combustion-phasing estimator, and validate it against measured transducer traces from the GDI dataset.

## Reading the numbers in context

- **Polytropic exponents 1.32 (compression) and 1.27 (expansion)** are below γ = 1.4 for ideal air because of heat transfer and (on the expansion side) product dissociation; the values match published GDI measurements at this load within ±0.03.
- **Pressure reconstruction on a 4-cylinder engine** gives one recoverable 180° window per cylinder per cycle. On a V6 or V8 the expansion strokes overlap and this inversion ceases to be well-posed cylinder-by-cylinder — a real constraint for racing engine applications.
- **Where this method is actually used.** Toyota and Ford have both patented production-intent variants of this class of reconstruction for misfire detection (CARB OBD-II requires ≥95 % misfire detection probability); the fundamental method dates to the 1990s and the engineering effort since has been in making it robust across speed/load/temperature.

## Skills demonstrated

Cylinder-pressure data reduction · MFB (Rassweiler–Withrow, Wiebe) · first-law heat release · critical review of research literature · MATLAB signal modelling
