# Electric powertrain design for a Formula E Gen3-class rear motor

**ENGR7031 Electric Powertrain, Coursework 1 · Oxford Brookes University · December 2024 · Individual**
**Tools:** NI Multisim · Python (sizing check)

---

## The problem

Design the three core blocks of a high-performance electric powertrain around a **350 kW** rear motor: the high-voltage battery pack, the three-phase inverter, and a regenerative braking circuit. Justify component choices analytically and check them in circuit simulation.

**Design targets:** 350 kW peak · 900 V nominal · 50 kWh storage.

## Engineering rationale

**Why size the pack analytically before modelling it.** The series count is set by voltage, the parallel count is set by energy (or by current if that's tighter). Working it out on paper first means Multisim is doing a check, not a search — and it anchors the design to the three numbers (power, voltage, energy) that the regulations actually set.

**Why IGBT first and then flag SiC as the upgrade.** IGBT modules are mature, rugged and well-understood in motorsport; SiC gives lower switching losses and faster slew rates at a higher cost and higher EMI risk. For a coursework that has to deliver a working design, IGBT is the responsible starting point; the write-up names SiC as the clear efficiency win for the next iteration.

**Why Multisim for an inverter design rather than PLECS or MATLAB Power Electronics.** Multisim handles the circuit topology and gives recognisable scope-like traces; it doesn't model switching losses as cleanly as PLECS, which is why the efficiency number from the test load is called out as RL-load-limited rather than real.

**Why the regen circuit carries a capacitor bank and a buck-boost stage.** Peak regen current is set by the brake event, not by the pack's continuous rating. A capacitor bank bridges the brake peak; a buck-boost keeps the pack inside its charging voltage window during the event. Without these, the regen energy either saturates the pack's charge current or clamps at the diode.

**Key assumptions and where they bite.**

| Assumption | Why it's OK | What would break it |
|---|---|---|
| 10 mΩ internal resistance per cell | Mid-range for 21700 NMC | Cold cells, aged cells, parallel-group imbalance |
| Infinite cell voltage source (pack as a battery) | Fine for sizing | Pack dynamics during regen peaks |
| RL motor-equivalent load | Simplest model that keeps PWM filtering | Back-EMF, saliency, field weakening |
| Stoichiometric scaling from 5×5 pack to 243s12p | Sizing arithmetic | Thermal gradient, busbar inductance |

## Physics in brief

**Series/parallel count** (voltage and energy targets fix the shape):

> n_s = ⌈V_sys / V_cell⌉,   n_p = ⌈E_target / (n_s · V_cell · Q_cell)⌉,   N_cells = n_s · n_p

**Pack IR drop at peak current** (what the motor actually sees):

> V_load = V_oc − I_pack · (R_cell · n_s / n_p)

**Inverter line-line voltage** (DC bus modulated by three-phase SVPWM):

> V_LL,peak ≈ 0.612 · V_DC (SVPWM),   V_LL,RMS = V_LL,peak / √2

**Regen current limit** (CC/CV charging onto a bus already near its upper voltage):

> I_regen,max = min(I_pack,charge_rating, (V_bus,limit − V_oc) / R_pack)


## 1 · Battery pack

| Parameter | Value |
|---|---|
| Cell | Li-ion NMC 21700, 3.7 V, 5 Ah (LG INR21700-M50T class) |
| Configuration | **243 s × 12 p**, 2,916 cells |
| Capacity / energy | 60 Ah / ≈ 54 kWh installed (≥ 50 kWh target) |
| Peak current | 389 A pack → 32.4 A per string |
| Pack resistance (10 mΩ/cell) | 0.20 Ω |
| Voltage sag at peak power | 78.8 V → **821 V under load** |

**Cell choice.** I compared the LG M50T (260 Wh/kg, 70 g) with the Tesla 4680 (≈ 300 Wh/kg, 15–20 Ah, 355 g). The 4680 would cut the number of parallel strings, but I chose the 21700 for its lighter, more flexible packaging.

`pack_sizing.py` reproduces the sizing and adds two checks the hand calculation didn't show: per-string current is within **8 %** of the cell's 35 A rating, and I²R loss at peak power is about **31 kW**. Both point towards lower-resistance cells or more parallel strings.

```bash
python pack_sizing.py
```

![Battery pack Multisim model](images/battery-pack-multisim.png)
*Scaled 5 × 5 Multisim pack model with 10 mΩ per cell and a 2.31 Ω equivalent load: ≈ 900 V and ≈ 369 A in transient analysis.*

## 2 · Three-phase inverter

- **Device choice:** compared Si IGBT, Si MOSFET and SiC MOSFET. MOSFETs switch faster with lower losses, but bring larger voltage overshoot from parasitics and more EMI from high dv/dt. I chose an **Infineon FF600R12KE3 IGBT module** (1,200 V / 600 A, up to 20 kHz) for robustness at 900 V.
- **Model:** six-switch bridge with PWM gate drive into an RL motor-equivalent load, run as a transient analysis at 10 kHz

| Inverter schematic | Inverter output (PWM switching) |
|---|---|
| ![Inverter](images/three-phase-igbt-inverter.png) | ![Inverter transient](images/inverter-transient-output.png) |

**What the simulation showed:** clean PWM switching with small ripple filtered by the load inductance. The RL test load (0.8 Ω, 62.4 µH) has a power factor of only about 0.2 at 10 kHz, so the real-power efficiency calculated from it was low. The next step is a proper PMSM load model and a loss model for the switches. SiC MOSFETs are the clear upgrade path for efficiency and lower current THD.

## 3 · Regenerative braking

- Reverse-torque PWM on the inverter, rectifier diodes to control energy flow, a capacitor bank in parallel with the pack, and a buck-boost stage
- The transient shows the expected sawtooth voltage: a sharp rise when braking starts, then steady charging

| Regen circuit | Regen transient |
|---|---|
| ![Regen circuit](images/regenerative-braking-circuit.png) | ![Regen transient](images/regenerative-braking-transient.png) |

**Safety margins I applied:** regen bus voltage ≤ 80 % of nominal (720 V), 20–30 % current headroom on power electronics and storage, and ripple current < 10 % of peak.

## Next steps

Replace ideal sources with an equivalent-circuit cell model (OCV–SOC, RC pairs), add a battery/ultracapacitor split for regen peaks, and move the inverter to SiC with a switching-loss model.

## Reading the numbers in context

- **900 V nominal bus** matches the trajectory the industry is on: Porsche Taycan 800 V production, F1 2026 PU 800 V on the ERS side, Formula E Gen3 (~800 V) and now 900 V-class for Gen3 Evo. The choice reduces current for a given power and shrinks cable cross-section, with EMI as the headline downside.
- **54 kWh installed vs 50 kWh target** is a 2,916-cell count; the Formula E Gen3 pack sits around 40 kWh usable, so this design is slightly over-energy and slightly under-power — a reasonable first pass that would be re-sized once duty-cycle energy is known.
- **I²R loss 31 kW at 350 kW peak power** is a ~9 % pack loss at the peak; the rest of the drive inefficiency is the inverter and the motor. SiC would move the inverter from ~96 % to ~98 %, which is the next-biggest lever.
- **Per-string current 32.4 A against 35 A cell limit** leaves only 8 % headroom — tight. The honest fix is lower-resistance cells (M50LT or similar) or more parallel strings.

## Skills demonstrated

HV battery pack sizing · power-semiconductor selection · inverter and regenerative braking circuit simulation · design margins and safety · Python engineering calculations
