# Glucagon model: plan to make it more physiological

Status: plan only, no code changed. Sources are the three papers in the references at the end.
Numbers marked "read off figure" are approximate readings from plots, not tabulated values.

## 1. Where we are

The glucagon action in `sim/simglucose/patient/t1dpatient.py` is a 3-state linear chain whose output is added to
endogenous glucose production (EGP). `_glucagon_discrete_system()` builds the chain; `model()` adds it to `EGPt`.

```
g0' = u/BW - kabs*g0                  subcutaneous depot        (ug/kg)
g1' = kabs*g0 - kcl*g1                plasma glucagon above basal (ug/kg)
g2' = -keff*(g2 - g1/Vgl)             delayed action on liver     (ug/L)

EGP = kp1 - kp2*Gp - kp3*Id + kgn*g2          (then clipped at >= 0)
```

Defaults (one row, `glucagon_params.csv`): kabs 0.1, kcl 0.12, Vgl 0.2, keff 0.1, kgn 1.1 (no cited source).

This is structurally the S2013 glucagon action (Dalla Man 2014, eq. 9):

```
EGP = kp1 - kp2*Gp - kp3*X_L + xi*X_H
X_H' = -kH*X_H + kH*max(H - Hb, 0)
```

so `keff` = kH and `kgn` = xi. S2013 does not publish its parameter values, so there is nothing to copy from it.

## 2. What is wrong or unsupported

| # | Gap | Evidence |
|---|---|---|
| 1 | Effect is linear in glucagon: no saturation | Wendt 2017 fits a Michaelis-Menten effect; Furió 2023 saturates on receptors |
| 2 | Effect is additive and independent of insulin | Wendt: insulin multiplies the effect and shuts it off at ~22-71 mU/l. In Furió's comparison the additive (OHSU) model had the highest error (8.99 vs 7.13 mg/dl overall) |
| 3 | Kinetic constants are outside fitted ranges | `kabs` 0.1 vs Wendt k1 0.022-0.058. Implied clearance `kcl*Vgl` = 0.12 x 200 = 24 ml/kg/min vs Wendt 91-200 (derived by me, check) |
| 4 | One parameter row for all patients | Wendt fits per patient: Emax 56-84, CE50 141-436 pg/ml, k1 0.022-0.058, k2 0.058-0.28 |
| 5 | No dose-response check against data | Furió Fig. 7 gives 100/200/300 ug mean curves |
| 6 | Validity range undocumented | Data: fasted, sedentary, 100-300 ug, insulin ~10-15 mU/l, n = 8 |

Consequence for this repo: mode 2 with `--bolus-mult 2` creates high insulin on board, which is exactly where
real glucagon works worst and the current model works best. Rescue results are optimistic until gap 2 is fixed.

## 3. Target equations

### 3.1 Pharmacokinetics (keep the structure, change the constants)

Wendt 2017 (two compartments, plasma glucagon in pg/ml):

```
Z1' = uC - k1*Z1
Z2' = k1*Z1 - k2*Z2
C   = k2*Z2/(W*Cl_FC) + Cb
```

Our g0/g1 already match Z1/Z2. Changes:
- Set kabs = k1 and kcl = k2 from Wendt Table 3 (mean or per patient).
- Replace the volume `Vgl` with apparent clearance `Cl_FC` (91-200 ml/kg/min) and add basal `Cb` (7.6-19 pg/ml).
- Concentration for the effect term:

```
C [pg/ml] = 1e6 * kcl * g1[ug/kg] / Cl_FC[ml/kg/min]  + Cb
```

Check: Wendt plasma tmax is 7.5-19 min, so the PK-only response should peak in that window.

### 3.2 Pharmacodynamics: saturating and insulin-gated (Wendt DTU form)

Wendt 2017, eq. 4:

```
G_gg = (1 - SE*x3)/(1 - SE*Ib) * (Emax - G_GNG) * C/(CE50 + C)
EGP  = G_gg + G_GNG                 (G_GNG fixed at 6 umol/kg/min)
```

Adapted to the UVA/Padova EGP (incremental, so it is exactly zero at basal glucagon):

```
phi_I   = max(0, (1 - SE*Id_mU) / (1 - SE*Ib_mU))      insulin gate; Id = x[8], Ib = params.Ib
dEGP_gl = (Emax - G_GNG) * phi_I * ( C/(CE50 + C) - Cb/(CE50 + Cb) )

EGP = max(0, kp1 - kp2*Gp - kp3*Id + dEGP_gl)
```

Unit conversions: 1 U = 6000 pmol in the code, so 1 mU/l = 6 pmol/l. Glucose: 1 umol = 0.18016 mg,
so Emax 56-84 umol/kg/min is about 10-15 mg/kg/min.

Wendt's constants come from the Hovorka glucose model, not UVA/Padova, so they will not transfer exactly. Plan: take the shape
parameters (k1, k2, Cl_FC, CE50, SE) from Wendt and fit one gain (replacing Emax) to the dose-response in section 5.

### 3.3 Optional later: receptor model (Furió 2023, eq. 7)

```
r'   = -kon*Vh*C*r + koff*rc + krec*(1 - r - rc)
rc'  =  kon*Vh*C*r - koff*rc - kin*rc
Fhgp = Vr*rc/(Kr + rc)
EGP  = Fhgp + EGP0*(1 - SI*x3)
```

Lowest RMSE of the four models compared (5.90 vs 6.64 DTU in the 0-240 min window), but overall it beats DTU only at
p = 0.066, and it needs 2 more states and 5 parameters per patient. Do 3.2 first.

## 4. Physiology: why each phenomenon exists

| Phenomenon | Mechanism | Model term |
|---|---|---|
| Glucose rises after a dose | Glucagon binds receptors on liver cells, raising cAMP and activating glycogen breakdown (glycogenolysis); gluconeogenesis is less responsive (Wendt treats it as constant, 6 umol/kg/min) | `dEGP_gl` added to EGP |
| Delay of 10-20 min to plasma peak | Subcutaneous depot must be absorbed into blood before it reaches the liver | `g0 -> g1` with k1, k2 |
| Further delay of glucose peak (~45-50 min, read off figure) | Liver output must raise plasma glucose, which also equilibrates into tissue | glucose compartments plus `keff` |
| Diminishing returns at higher dose | A finite number of receptors and a finite enzyme and glycogen capacity saturate | `C/(CE50 + C)`, or receptor binding |
| Possible transient attenuation | Bound receptors are internalized and temporarily unavailable | receptor model (3.3) |
| Weaker effect when insulin is high | Insulin opposes glucagon's signalling in the liver and promotes glycogen storage; effect is gone above about 40-60 mU/l (El Youssef 2014, Rizza 1981, cited in Wendt) | `phi_I` |
| Response does not depend on current glucose | Reported for low-dose glucagon (Blauw 2016, Hinshaw 2015, cited in Wendt) | no glucose term in the effect |
| Different size of response between people | Differences in liver glycogen, insulin sensitivity, body weight, and absorption from the injection site | per-patient parameters |
| Blunted response after low-carbohydrate diet | Less liver glycogen to release (Ranjan 2017, cited in Furió) | not modeled (out of scope) |
| Patient needs outside glucagon in T1D | The own alpha-cell response to low glucose is lost or reduced with disease duration (S2013 models this by duration). Wendt estimated it at most about 1-10 ug-equivalent, versus 100-300 ug doses | no endogenous term (acceptable here) |
| Pump hardware matters | Tubing and cannula add delay and lag; native glucagon is not stable in solution for long, which is why soluble analogs matter for pumps (Furió ref. 3) | `PumpConfig` delay, lag, reservoir |

Unsettled: whether repeated doses blunt the response. Wendt cites evidence that the response does not depend on prior
dosing; Furió lists repeated doses as untested. Do not model it.

## 5. Changes, in order

1. **Baseline.** Add a script that runs a fixed hypoglycemia scenario (start ~65 mg/dl, no meals, basal insulin only, doses 0/100/200/300 ug) and saves the curves, so every later change is comparable.
2. **PK constants.** `glucagon_params.csv` and `load_glucagon_params()`: add `Cl_FC`, `Cb`; set k1, k2 from Wendt Table 3. Adjust `_glucagon_discrete_system()` and the `kcl*g1/Cl_FC` concentration in `step()`/`model()`.
3. **PD term.** In `model()` replace `EGPt + kgn*glu_effect` with `dEGP_gl` (3.2). Keep the `keff` delay only if the fit needs it (Wendt has no effect delay; S2013 does).
4. **Per-patient rows.** One row per virtual patient. Only 8 real fitted sets exist (Wendt Tables 3 and 5), so map them with a documented rule (cycling or sampling) and say so; this is not a calibrated population.
5. **Fit one gain.** Fit it on the 200 ug curve; check 100 and 300 ug as holdout. Targets (read off Furió Fig. 7, +/- 10 mg/dl): from ~65 mg/dl, mean peak about 100 / 128 / 148 mg/dl for 100 / 200 / 300 ug, at about 45-50 min, then back near 55-65 mg/dl by 240 min.
6. **Tests** (`sim/tests/test_dual_env.py`): zero glucagon still matches the original model (exists); response is monotonic and saturating in dose; response at high insulin is smaller than at basal insulin; time to plasma peak is within 7.5-19 min.
7. **Re-run mode 2** with `--bolus-mult` 1, 2, 3 and report how many rescues are needed and how deep the lows are before and after the change.
8. **Docs.** README and `dual_env.py` docstring: validity range (section 2, gap 6), and that S2013 is FDA-accepted for single-meal scenarios only, so multi-meal 24-48 h runs are outside the validated use.

## 6. Out of scope

Endogenous glucagon secretion, glycogen depletion, exercise, alcohol, repeated-dose effects, mini-dose (< 100 ug) validation.

## References

- Furió-Novejarque et al., Comput Biol Med 154 (2023) 106605. Receptor-based EGP model and comparison of four EGP models.
- Dalla Man et al., J Diabetes Sci Technol 8(1) (2014) 26-34. UVA/Padova S2013 glucagon model.
- Wendt et al., J Diabetes Sci Technol 11(6) (2017) 1101-1111. DTU model with per-patient PK/PD parameters (Tables 3 and 5).

---

## 7. Implementation steps and status (as of 2026-11-27)

This list replaces the numbering in section 5.

| # | Step | Status |
|---|---|---|
| 1 | Record the legacy baseline | Done: `16d2818`, tag `baseline-glucagon-v0`, `baselines/glucagon_v0_linear/` |
| 2 | Model switch with `legacy_linear` | Done: `d3d1a2d`, tag `glucagon-legacy-switch` |
| 3 | Wendt pharmacokinetics as `linear_wendt_pk` | Done: `c1e1756`, tag `glucagon-wendt-pk` |
| 4 | Report graphs run either model and show pg/ml | Done: `18a7e2b` |
| 5 | Saturating, insulin-gated effect as `saturating_gated` | **Next** |
| 6 | Per-patient parameter rows | Pending |
| 7 | Fit one gain | Pending |
| 8 | New tests | Pending |
| 9 | Run and compare against the baseline | Pending |
| 10 | Read the comparison | Pending |
| 11 | Update the docs | Pending |
| 12 | Tag and push the result | Pending |
| 13 | Receptor model (optional) | Pending |

Also merged since step 4: the user interface and meal-reporting work (`abfcb5c`, testing of the web pages pending).

### Step details

1. **Baseline.** Run `report_graphs.py` on the unchanged model, copy the run into `baselines/`, commit and tag.
2. **Model switch.** `model` column in `glucagon_params.csv`; the original equation is `legacy_linear`; a test reproduces the baseline curves.
3. **Pharmacokinetics.** New model value with Wendt Table 3 means (`kgl_abs` 0.04225, `kgl_cl` 0.171, `Cl_FC` 128.125, `Cb` 10.625). Effect chain driven by plasma glucagon above basal. Effect still linear, `kgn` not refitted, so the response is much weaker than legacy.
4. **Reporting.** `snapshot()` reports pg/ml; `--glucagon-model` option in `report_graphs.py` and `run_sim.py`.
5. **Saturating, insulin-gated effect.** New model value `saturating_gated` using the step 3 pharmacokinetics. Existing models stay untouched.

   ```
   C       = Cb + 1000*g2                                 pg/ml (g2: delayed glucagon above basal, ug/L)
   phi_I   = max(0, (1 - SE*I) / (1 - SE*I_ref))          insulin gate, 1 at basal insulin
   dEGP_gl = (Emax - G_NG)*0.18016 * phi_I * ( C/(CE50 + C) - Cb/(CE50 + Cb) )     mg/kg/min
   EGP     = max(0, kp1 - kp2*Gp - kp3*Id + dEGP_gl)
   ```

   Wendt Table 5 means: `Emax` 68.05 umol/kg/min, `CE50` 342.25 pg/ml, `SE` 0.02971 l/mU. `G_NG` = 6 umol/kg/min.
   The insulin signal is the delayed hepatic insulin `x[8]` (pmol/l; divide by 6 for mU/l).

   **Open decision: how to express insulin in the gate.** With these values the gate is fully shut at 33.7 mU/l.
   The virtual patients' basal insulin is 13.8 to 23.0 mU/l (Wendt's patients averaged 9.7), and the hypoglycemia
   protocol doses at about 33 mU/l.
   - A. Absolute, as published: `I = x[8]/6`, `I_ref = Ib/6`. The effect is near zero already in the 1x protocol,
     and up to 1.7 to 3.2 times the basal-insulin value at zero insulin.
   - B. Relative to basal (our adaptation): `I = 9.7*x[8]/Ib`, `I_ref = 9.7`. Shut off at about 3.5 times each
     patient's basal insulin; about 0.64 remains at 1.9 times basal.

   Code changes: `GLUCAGON_MODELS`, a new row in `glucagon_params.csv` (`Emax`, `CE50`, `SE`, `G_NG`),
   `glucagon_egp()` (must also receive `x[8]` and `Ib`), and `snapshot()` in `report_graphs.py`.
   `kgn` is not used by this model.
6. **Per-patient rows.** Wendt's 8 fitted sets (Tables 3 and 5) mapped onto the 30 virtual patients by a documented rule. Not a calibrated population.
7. **Fit one gain** (a multiplier on `dEGP_gl`) on the 200 ug curve; hold out 100 and 300 ug. Targets, read off Furio Fig. 7: peaks about 100, 128, 148 mg/dl at 45-50 min. The protocol's insulin level is higher than the clinical data's, so record that alongside the fit.
8. **Tests.** Zero glucagon matches the original model; response monotonic and saturating in dose; smaller at high insulin; plasma peak within 7.5-19 min.
9. **Run and compare.** New tag, then `report_graphs.py compare --tags glucagon_v0_linear <new tag>`. Copy the kept run into `baselines/`.
10. **Read the comparison.** Figure 1 toward the reference markers, figure 3 flattening at high dose, figure 4 smaller effect at high insulin, figure 5 more time below 70 at 2x and 3x.
11. **Docs.** README validity range; correct the `dual_env.py` docstring; note that the portal runs `legacy_linear` unless changed.
12. **Tag and push** (for example `baseline-glucagon-v1`), pushing tags by name to `origin` only.
13. **Receptor model** (section 3.3), only if the step 7 fit is poor.
