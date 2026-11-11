# Time- and frequency-domain fatigue of a desmodromic rocker arm under random loading

**ENGR7012 Advanced Strength of Components, mini project · Oxford Brookes University · Spring 2024 · Group of three (equal contribution)**
**Tools:** Ansys Discovery / Mechanical (static and fatigue) · MATLAB (PSD)

---

## The problem

Valvetrain parts see random, variable-amplitude loads, so constant-amplitude S-N data alone doesn't predict their life. We picked the **opening rocker arm of a desmodromic valvetrain** from a high-revving Desmo V4 motorcycle engine (86 × 42.56 mm, CR 13.5, 197 hp at 13,800 rpm) and assessed its fatigue life with both time-domain and frequency-domain methods.

A desmodromic system closes the valve with a second cam and rocker instead of a spring. That removes valve float, but the rockers carry the full inertia and cam-contact loads in both directions.

## Engineering rationale

**Why study a desmodromic rocker specifically.** It's the component in a Desmo valvetrain that carries the full inertia load *both ways*: a conventional valvetrain lets the spring return the valve, but the desmodromic one has a second rocker and cam doing the return stroke. That doubles the load spectrum and makes fatigue the governing failure mode.

**Why both time-domain and frequency-domain fatigue analysis.** Time-domain methods (rainflow, Miner's rule) have the full material behaviour (S-N, ε-N, mean-stress corrections) but their result depends on the length of the sampled history. Frequency-domain methods (Dirlik, Lalanne) give statistically robust damage from spectral moments, but their stress-life model is simpler. Running both brackets the answer and shows where they agree.

**Why 1 mm mesh (refined from the 5 mm default).** Stress concentrations at the rocker-shaft bore and the neck were underestimated at coarse mesh; the 1 mm refinement brings peak stress up by ~40 % and stabilises the result on further refinement — the usual mesh-convergence signature.

**Key assumptions and where they bite.**

| Assumption | Why it's OK | What would break it |
|---|---|---|
| Structural steel properties | Reasonable baseline | Actual rocker material (chrome-moly, nitrided surface) |
| Fixed shaft bore (clamped) | Shaft is the main reaction path | Shaft flex, bore ovality |
| Random load history sampled over one representative event | First-order spectrum | Real transient duty cycle at race start |
| Kf = 1 (no notch sensitivity applied) | Conservative for a well-filleted part | Sharp features, stress raisers at machining marks |

## Physics in brief

**Rainflow cycle counting** (ASTM E1049) extracts closed stress-strain hysteresis loops from a random history; each loop contributes damage by Palmgren–Miner:

> D = Σ (n_i / N_f(S_a,i))   → failure at D = 1

**Basquin S-N relation** (the stress-life law behind every point on a Wöhler diagram):

> S_a = σ_f' · (2·N_f)^b

**Spectral moments and Dirlik damage formula** (frequency-domain equivalent of rainflow):

> m_k = ∫ f^k · G(f) df,    irregularity factor γ = m₂ / √(m₀·m₄)

Dirlik's closed-form combination of three distributions (one exponential, one Rayleigh, one modified Rayleigh) approximates the rainflow range distribution directly from m₀, m₁, m₂ and m₄.

**Mean-stress correction** (Goodman) for a non-zero mean cycle:

> S_a / S_a' + σ_m / S_u = 1


## Approach

1. **Loads and boundary conditions:** valvetrain inertia, cam contact force and dynamic response. The rocker-shaft bore was fixed, with two forces applied: cam force on opening, and closing force on the valve-side pad.
2. **CAD and FEA in Ansys.** Structural steel, with mesh refined from the 5 mm default to **1 mm**. Outputs: total deformation, von Mises stress, equivalent strain, safety factor.
3. **Time-domain fatigue:** non-constant-amplitude load history, strain-life analysis (Kf = 1) with mean-stress correction, a **rainflow matrix**, Palmgren–Miner damage summation and a hysteresis plot
4. **Frequency-domain fatigue:** power spectral density of the load in MATLAB, and statistical regeneration of an equivalent time history assuming an ergodic, stationary Gaussian process

| Rocker arm CAD | 1 mm mesh |
|---|---|
| ![CAD](images/rocker-arm-cad.png) | ![Mesh](images/mesh-1mm.png) |

## Results

| Equivalent (von Mises) stress | Safety factor |
|---|---|
| ![Stress](images/equivalent-stress.png) | ![Safety factor](images/safety-factor.png) |

- **Peak equivalent stress: 31.2 MPa**, located around the rocker-shaft bore and neck, where published rocker-arm failures start
- **Minimum static safety factor: 7.6**
- The peak stress is the same order as published rocker-pad measurements (≈ 21 MPa at idle; Spiegelberg & Andersson, *Wear*, 2006), which supports the load assumptions

| Rainflow matrix (time domain) | Load PSD (frequency domain) |
|---|---|
| ![Rainflow](images/rainflow-matrix.png) | ![PSD](images/psd-matlab.png) |

## Discussion

- **Time vs frequency domain:** time-domain methods have richer material models (S-N, ε-N, mean-stress corrections), but rainflow results depend on the time window recorded. Spectral methods give statistically robust cycle distributions from spectral moments, but only through Basquin-type stress models.
- The same random process can give different lives depending on the sampled history, its bandwidth, stress level and record length, so life estimates should be reported with scatter rather than as a single number.

## What I'd do differently

- Use a proper valve-lift-derived load spectrum at several engine speeds instead of a generic random history
- Report spectral moments (m0, m1, m2, m4) and Dirlik damage alongside the rainflow result, so the two methods can be compared directly
- Model the chrome-coated contact surfaces and the bore fillet radius explicitly, since both control crack initiation

## Reading the numbers in context

- **Peak equivalent stress 31.2 MPa** is consistent with published rocker-pad measurements (Spiegelberg & Andersson, *Wear*, 2006, report ≈21 MPa at idle on a conventional rocker); the slightly higher value here is expected for a desmodromic design with inertia loads on both strokes.
- **Minimum safety factor 7.6** is comfortable for a static load case but says nothing about fatigue life — which is why the random-loading analysis is the point of the project, not the static check.
- **Peak stress location (shaft bore and neck fillet)** matches where published rocker failures start; the methodology is identifying the real failure site, not an artefact of boundary conditions.
- **Time-domain vs frequency-domain damage** typically agree within a factor of 2 for broadband Gaussian processes; where they diverge (narrow-band, non-Gaussian, strong mean), the honest engineering move is to report both and understand the gap, not to pick the lower number.

## Skills demonstrated

Ansys static and fatigue FEA · mesh refinement · rainflow counting and Miner's rule · PSD / spectral fatigue · valvetrain loading · group engineering project
