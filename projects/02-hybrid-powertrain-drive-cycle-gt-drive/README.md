# Real-world drive cycle development & hybrid powertrain modelling

**ENGR7005 Advanced Powertrain Engineering · Oxford Brookes University · Spring 2024 · Individual modelling (drive-cycle data collected as a group)**
**Tools:** GT-Drive / GT-Suite · GT-Post

---

## The problem

Legislative cycles such as NEDC are smooth and stylised, so they under-represent the fuel use and emissions of real driving. The brief had two parts:

1. Build a real-world drive cycle (≥ 12 km over A roads, B roads and motorway), run it through a vehicle model, compare it with legislative cycles, and find the parameter that most affects fuel use on the route.
2. Take over a "handed-over" power-split hybrid model as a new R&D engineer: check its integrity, document how it works, and compare its fuel economy on legislative cycles and the real-world UK cycle.

## Engineering rationale

**Why backward-kinematic rather than forward-dynamic.** In backward mode the target speed is given, the model works out the torque demand and the fuel cost; it's fast and deterministic, which is what I need for cycle comparisons. Forward mode is the right tool for driveability (where the driver can't follow the trace), but it isn't needed to answer "does the real cycle cost more fuel?"

**Why GT-Drive rather than a Simulink longitudinal model.** The handover model was already in GT-Drive, and the Prius-type map-based engine model lived there too. Building a parallel Simulink chain would cost a week and add no accuracy here.

**Why only one real-world route (and what that means).** A single trace shows the method and the trend. A statistically representative real-world cycle (the way WLTC was constructed) would need tens of hours of data across drivers, times of day and conditions; that's a programme, not a coursework.

**Key assumptions and where they bite.**

| Assumption | Why it's OK | What would break it |
|---|---|---|
| Rigid vehicle, point-mass longitudinal dynamics | Fuel economy is a longitudinal problem to first order | NVH, high-g cornering, trailering |
| Stoichiometric engine map | Reasonable for a port-injected SI engine in steady state | Lean cruise, DFCO, catalyst warm-up |
| Perfect driver tracking | Backward mode by construction | Driveability limits, torque-fill events |
| Fixed SOC window for HEV | Matches the Prius control reference | Winter running, battery ageing |

## Physics in brief

**Longitudinal force balance** (what the drive cycle actually costs):

> F_trac = m·a + ½ρ·Cd·A·v² + Cr·m·g·cos(α) + m·g·sin(α)

**Instantaneous fuel power** (engine map lookup, then integrate):

> ṁ_fuel(ω, T) = BSFC(ω, T) · T · ω

**HEV power split** (motor supplies demand below a threshold, otherwise the engine):

> P_ice = max(0, P_demand − P_motor_max),   η_tank-to-wheel = P_trac · dt / ∫ṁ_fuel·LHV·dt


## Approach

**Part 1 — conventional vehicle**
- Real-world speed–time data from a route around Oxford covering urban roads, A/B roads and the ring road
- GT-Drive backward-kinematic model (target speed drives the energy demand at each step) using VW Lupo engine maps: BMEP, fuel flow and emissions. I derived the air-flow map from fuel flow with a stoichiometric AFR of 14.7.
- Vehicle mass, drag coefficient and frontal area set for the Lupo, then run on the developed cycle, NEDC and WLTC

![Backward kinematic GT-Drive model](images/backward-kinematic-model.png)

**Part 2 — power-split hybrid**
- Toyota Prius-type series–parallel HEV template: ICE and generator joined by a planetary gear set, two motor-generators, battery and supervisory controller
- Engine maps benchmarked against published in-situ Prius engine mapping (Duoba et al., SAE 2000-01-3096)
- I mapped the control logic: tractive power demand, battery SOC window, vehicle and engine speed for mode selection, motor power limits, and regen vs friction braking split
- Ran NEDC and the Oxford cycle under two driver-aggressiveness settings

| GT-Drive power-split HEV model | My control-architecture sketch |
|---|---|
| ![Power-split hybrid model](images/power-split-hybrid-model.png) | ![Hybrid control architecture](images/hybrid-control-architecture-sketch.png) |

## Results

**Conventional vehicle (VW Lupo model)**

| Metric | Oxford real-world cycle | NEDC |
|---|---|---|
| Distance | 12.1 km | 11.0 km |
| Average / max speed | 36.9 / 93 km/h | 33.6 / 120 km/h |
| Max acceleration | 3.89 m/s² | 1.04 m/s² |
| Fuel consumption | **9.7 L/100 km** (72.4 g/km) | **9.0 L/100 km** (67.4 g/km) |
| Share of fuel used accelerating | 38.5 % | 35.3 % |

The real-world cycle used about **8 % more fuel** than NEDC despite a lower top speed, because it is far more transient: its peak acceleration is almost four times the NEDC value. Further runs showed that **earlier upshifts at lower engine speed** were the most effective way to cut fuel use and CO₂ on this route.

![Developed drive cycle speed trace](images/oxford-drive-cycle-speed-trace.png)

**Power-split hybrid**

| Cycle | Fuel consumption |
|---|---|
| Oxford cycle, two driver settings | 6.5 – 7.0 L/100 km |
| NEDC | 4.7 L/100 km |

The battery SOC trace shows the control strategy at work. The motor drives the car from rest, the engine starts above a preset speed and shuts off at stops, and regenerative braking recharges the battery. High-speed sections pull SOC down sharply, which is where the hybrid loses its advantage over NEDC.

| SOC: aggressive vs intermediate driving | Fuel rate: aggressive vs intermediate |
|---|---|
| ![Battery SOC](images/battery-soc-aggressive-vs-intermediate.png) | ![Fuel rate](images/hybrid-fuel-rate-aggressive-vs-intermediate.png) |

## Limitations & next steps

- Backward-kinematic modelling assumes the vehicle follows the trace exactly, so a forward (driver-model) run would capture drivability limits
- Only one real-world route and vehicle were tested; multiple drives would let the cycle be statistically representative
- Next: optimise the HEV SOC window and engine-on threshold for the UK cycle, and quantify start-stop and regen contributions separately

## Reading the numbers in context

- **Real-world cycle 8 % above NEDC** is at the quiet end of the 10–40 % gap that EU on-road testing reported for conventional vehicles in the 2015–2020 period. The gap would be larger on a colder winter route or a heavier car.
- **Peak acceleration 3.89 m/s² vs 1.04 m/s² on NEDC** is the reason the real cycle costs more: fuel is roughly proportional to the integral of positive tractive power, which scales with acceleration squared when drag is small.
- **HEV on NEDC 4.7 L/100 km** is in the right range for a small power-split hybrid; the Prius itself sits around 4.3–4.9 depending on year and drive cycle.
- **HEV on the real route 6.5–7.0 L/100 km** erodes most of the hybrid advantage because sustained high-speed motorway sections hold the battery at its lower limit and leave the ICE doing all the work — a well-known limitation of the power-split architecture.

## Skills demonstrated

Drive-cycle development · GT-Drive conventional and hybrid vehicle modelling · fuel-economy and CO₂ analysis · HEV control strategy · model integrity checking and documentation
