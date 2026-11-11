# Fatigue laboratory: S-N life prediction vs physical test

**ENGR7012 Advanced Strength of Components, fatigue laboratory · Oxford Brookes University · March 2024 · Individual report (lab tests run as a group)**
**Tools:** universal testing machine · multi-channel data logger · Python (calculation check)

---

## The problem

Predict the cyclic load at which two AA6082-T6 aluminium beams should fail in four-point bending after **10⁵ cycles**, then test them:

- a **plain beam**
- a **beam with a drilled hole** (stress concentration)

## Engineering rationale

**Why the Marin-factor S-N approach.** It's the classical design method taught in every mechanical engineering course for a reason: it combines a tensile test (half-day in the lab) with handbook factors to predict fatigue life without a fatigue test programme. It's the baseline every more sophisticated method is compared against, and it still governs most mechanical design code (DNV, ASME).

**Why Goodman mean-stress correction rather than Gerber or Soderberg.** Goodman is conservative at high mean stress, which is what you want for design; Gerber fits data better but under-predicts failure load for a safety-critical part; Soderberg is more conservative than Goodman but applies yield as the boundary, which is a fatigue overshoot. Goodman splits the difference.

**Why four-point bending.** It gives a uniform bending moment between the inner loading pins, so the maximum stress sees a known gauge length — larger than three-point bending's single-point maximum, which removes statistical scatter from stress concentration coincidence.

**Why a notch sensitivity of 0.9.** AA6082-T6 is a medium-strength aluminium; Peterson/Neuber-type data give q = 0.85–0.95 for this class. 0.9 is the middle of that band and matches what the Shigley text recommends.

**Key assumptions and where they bite.**

| Assumption | Why it's OK | What would break it |
|---|---|---|
| Handbook surface (C_s = 0.8 polished, 0.7 machined) | Standard for extruded AA6082 | Anodised, shot-peened or forged surfaces |
| Size factor from Shigley's d^−0.097 curve | Standard for bending | Very large sections, surface-dominated failure modes |
| Goodman line | Design conservative | Compressive mean stress, residual stress fields |
| One specimen per condition | Teaching lab constraint | Statistical scatter is not separated from model error |

## Physics in brief

**Basquin equation** (log S-N line between the two endurance anchors):

> S_a = a · N^b,    b = −(1/(e−3))·log(S_a(10³) / S_a(10⁸))

**Marin endurance factors** (how handbook endurance adjusts for the real geometry):

> S_e = C_load · C_size · C_surf · C_temp · C_rel · S_e'

**Goodman mean-stress correction** (solved for alternating stress given the applied mean):

> S_a = S_a' · (1 − σ_m/S_u) / (1 + S_a'/S_u)

**Notch factor** (Peterson's form of q, the notch sensitivity):

> K_f = 1 + q · (K_t − 1)


## Approach

1. **Tensile test** on a dog-bone specimen: peak load 25.87 kN → **UTS = 336 MPa**
2. **Section properties** from averaged measured width and depth (I = bd³/12), plus the mean stress from the 200 N machine pre-load
3. **Endurance-modified strengths** using Marin-type factors:
   - 10³ cycles: 0.9·Su
   - 10⁸ cycles: 0.4·Su · C_size · C_surface / K_f, with size factor 0.61·d^−0.097
   - **Goodman** mean-stress correction at both points, solved for the alternating stress
4. **Notch:** K_t = 2.12 from a polynomial fit in d/D; with notch sensitivity q = 0.9 this gives **K_f = 2.01**
5. **Basquin S-N line** `Sa = a·N^b` through the two points, evaluated at 10⁵ cycles, converted to bending moment and then to machine load (F = 4·F_a + 200 N)

`sn_prediction.py` reproduces the whole chain:

```bash
python sn_prediction.py
```

| | Plain beam | Beam with hole |
|---|---|---|
| Sa(10³) | 155.0 MPa | 155.2 MPa |
| Sa(10⁸) | 73.9 MPa | 36.9 MPa |
| S-N line | Sa = 241.8·N^−0.0644 | Sa = 367.5·N^−0.125 |
| **Predicted max load for 10⁵ cycles** | **5.5 kN** | **4.4 kN** |

## Results

| | Plain beam | Beam with hole |
|---|---|---|
| Max test load | 5.44 kN | 4.80 kN |
| Difference from predicted load | 1.1 % | 8.6 % |
| Cycles achieved | **724,992 — fractured** | **96,320 — no fracture** |

| Plain beam after test | Beam with hole after test |
|---|---|
| ![Plain beam](images/plain-beam-after-test.jpg) | ![Notched beam](images/notched-beam-after-test.jpg) |

**Interpretation**

- The plain beam ran close to the predicted load but lasted about **7× the predicted 10⁵ cycles**. The S-N approach with handbook Marin factors is conservative for this polished extrusion, which is normally what you want in design.
- The notched beam carried 8.6 % more than the predicted load for about 10⁵ cycles without breaking, so K_f = 2.01 (q = 0.9) probably overstates the notch effect for this hole and material.
- One specimen per condition can't separate model error from normal fatigue scatter. Several specimens at several stress levels are needed to fit a proper S-N curve.

## Reading the numbers in context

- **UTS 336 MPa for AA6082-T6** is at the top of the datasheet band (typical 310–340 MPa for extruded rod), which is consistent with a cold-worked and fully-aged material.
- **Plain beam prediction within 1.1 % of the test load** is well inside the natural scatter of an S-N construction; the lab result lasting 7× the target 10⁵ cycles is the Marin-factor conservatism showing through (combined C_s · C_size · K_f is typically a factor of 3–5 below the measured endurance strength on a polished laboratory specimen).
- **Notched beam prediction 8.6 % below test load with intact beam at 10⁵ cycles** suggests the applied K_f of 2.01 is overstating the notch effect here — likely because q is lower for a well-drilled hole in extruded AA6082 than for a sharper geometric feature.
- **Why industry still uses this method.** DNV-RP-C203 (offshore steel structures), ASME BPV Section VIII (pressure vessels) and Eurocode 3 (steel buildings) all use variants of the Basquin + Marin + mean-stress approach. Fatigue testing complements it; it doesn't replace it.

## Skills demonstrated

Tensile and fatigue testing · S-N curve construction · Marin factors, Goodman correction, notch sensitivity · comparing predictions with test results · Python engineering calculations
