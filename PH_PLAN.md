# pH (acid-base) simulator plan

Status: draft, 2026-11-30. Lab titration rig, same repo as the glucose simulator. Anything marked PLACEHOLDER is awaiting bench testing.

## 1. Scope

| Item | Decision |
|---|---|
| System | Lab titration rig, magnetic stirrer, standard lab pH probe |
| Acid pump | Acetic acid (vinegar), 0.05 mol/L, peristaltic |
| Base pump | Sodium bicarbonate (NaHCO3), 0.05 mol/L, peristaltic |
| Volume | Fixed at first (profile constant); later a state that dilutes as reagent is added |
| Host / device | Laptop or phone is the host, Pico 2W is the device (protocol TBD) |
| Same folder | New package `acidbase/` beside `sim/`, reusing the env / controller / report pattern |

## 2. Mapping from the glucose simulator

| simglucose piece | pH equivalent |
|---|---|
| Patient (13-state ODE) | Vessel: moles of each species, volume, dissolved CO2 |
| Insulin and glucagon | Acid pump and base pump |
| Insulin sensitivity | Emerges from buffer capacity and volume (never set directly) |
| Virtual patient rows (`Name` column) | Profile rows: starting volume, starting buffer, mixing time |
| `glucagon_params.csv` with a `model` column | `profiles.csv`, `reagents.csv`, `devices.csv`, each with a `model` column |
| CGM sensor | pH probe: lag, noise, drift |
| Insulin pump | Peristaltic pump: flow limits, step size, tubing delay |
| Meals / exercise | Disturbances: CO2 uptake, sample addition, top-up |
| Controller | Deadband plus PI per pump, with lockout |

## 3. Model

State: total acetate `A_T`, sodium `Na`, total carbonate `C_T` (as dissolved CO2 + HCO3- + CO3 2-), volume `V`.

Charge balance, solved for [H+] every step (bracketed root find on pH):

    [H+] + [Na+] = [OH-] + [Ac-] + [HCO3-] + 2[CO3 2-]

with Ka(acetic) = 10^-4.76, Ka1(carbonic) = 10^-6.35, Ka2 = 10^-10.33, Kw = 10^-14 (25 C; PLACEHOLDER until temperature is known).

Dosing (per pump, flow q in L/s, reagent concentration c in mol/L):

    d(A_T)/dt  = q_acid * c_acid / V   (diluted by volume change)
    d(Na)/dt   = q_base * c_base / V
    d(C_T)/dt  = q_base * c_base / V - k_out * (CO2_aq - CO2_eq)

The last term is CO2 outgassing: acid reacting with bicarbonate releases CO2, which leaves the vessel at a rate set by stirring. It causes slow drift and hysteresis.

Sensitivity is not a parameter. It follows from the buffer capacity beta = d(base)/d(pH) and from V. Roughly: dpH/dt = (acid_in - base_in) / (V * beta).

Reachable window (weak reagents): acid side down to about pH 3, base side up to about pH 8.3. Beyond 8.3 would need carbonate. Targets and limits must sit inside this window.

Sensor and actuator layers:

| Layer | Model |
|---|---|
| Mixing | First-order lag from outlet to probe (`tau_mix`) |
| Probe | First-order lag (`tau_probe`), Gaussian noise (`sigma`), slow drift (`drift_per_h`), sample period |
| Pump | q = round(cmd / min_step) * min_step, clipped to [0, q_max], plus dead time `tubing_delay` |
| Safety | pH hard stop low/high, max dose per hour, never run both pumps together |

## 4. Placeholders (to be replaced by bench data)

| Parameter | PLACEHOLDER value | Needed from |
|---|---|---|
| Starting volume V0 | 0.250 L | Bench setup |
| Starting solution / buffer | Deionised water | Bench setup |
| Pump q_max | 5 mL/min | Pump datasheet / calibration |
| Pump min step | 0.01 mL | Pump datasheet |
| Tubing delay | 5 s | Tubing length and bore |
| Probe sample rate | 1 Hz | Probe / ADC |
| Probe tau | 5 s | Probe step test |
| Probe noise sigma | 0.02 pH | Probe logs |
| Probe drift | 0.01 pH/h | Probe logs |
| Mixing tau | 10 s | Stirrer test |
| CO2 outgassing k_out | 0.001 /s | Titration logs |
| Temperature | 25 C | Bench |
| Reagent concentration | 0.05 mol/L each | Confirmed |

## 5. Target and limits (recommendation)

| Setting | Recommended | Why |
|---|---|---|
| Default target | pH 5.0 +/- 0.3 | Mid-window (reachable range is about 3 to 8.3), next to acetic acid's pKa (4.76) where the acid is a strong buffer, so the controller is tested in both directions without extreme sensitivity |
| Second target profile | pH 7.0 +/- 0.3 | Neutral. In unbuffered water this region is very steep, so it works as the stress test |
| Hard stops | 3.5 and 8.0 | Inside the reachable window, with margin |
| Max dose per hour | PLACEHOLDER | Set from pump and vessel size |

Target is a profile / session field, not a constant. The values above are provisional until titration data shows how steep each region actually is.

## 6. UI and roles

The UI works only with abstracted fields. It never exposes buffer capacity, Ka or flow gain.

| Tier | Can change | Cannot change |
|---|---|---|
| User | Pick a profile, pick a target inside the allowed band, pick a scenario, start / stop | Profile contents, reagents, limits, gains |
| Professional (TBD list) | Edit profile, reagent and device rows, hard stops, max dose, controller gains | Nothing yet; the exact split is TBD |

Rules:
1. Changes apply at step boundaries, validated and clamped to the limits.
2. Every change is written to an audit log (who, what, old value, new value, time).
3. Reuse the portal's existing accounts and role handling.

## 7. Host / device protocol (design only)

Transport TBD (serial, BLE, or Wi-Fi). Keep the message schema independent of transport:

| Direction | Message | Fields |
|---|---|---|
| Pico to host | `sample` | t, pH, pump_acid_rate, pump_base_rate, flags |
| Host to Pico | `command` | t, pump_acid_rate, pump_base_rate |
| Host to Pico | `config` | target, limits, gains, profile id |
| Either | `ack` / `error` | id, code |

The Pico also streams continuously during pre-testing. Those logs are the input to replay mode.

## 8. Steps

| # | Step | Depends on |
|---|---|---|
| 1 | Collect titration curves (acid, base, both) and pump / probe step tests | Bench, in progress |
| 2 | Core equilibrium model plus tests (charge balance, known pH points, mass conservation) | None |
| 3 | `profiles.csv`, `reagents.csv`, `devices.csv` with placeholders | Step 2 |
| 4 | Probe, mixing and pump layers plus safety limits | Step 3 |
| 5 | Env and controller (deadband + PI, lockout) | Step 4 |
| 6 | Fit profile / device rows to the bench logs, hold out one run | Step 1 |
| 7 | Replay mode: run logged Pico data through the env | Step 1, 5 |
| 8 | Role-based settings and audit log in the portal | Step 5 |
| 9 | Report graphs: step response, overshoot, time in band, reagent totals, profile comparison | Step 5 |
| 10 | Protocol and Pico firmware hook-up | Protocol choice |
| 11 | Baseline run, tag, docs | Step 9 |

## 9. Open items

1. Starting volume and starting solution, from testing.
2. Pump, tubing and probe specifications, from testing.
3. Final target and tolerance, after the titration curves.
4. Which settings count as professional-only.
5. Transport for the host / device protocol.
