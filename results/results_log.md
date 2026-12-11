# Results log — 5T OTA

Append-only. Every number used in the report appears here with its origin.
Hand values are square-law; sim values are BSIM3 from `tsmc018.lib`.

Tags: `HAND` = calculated, `SIM` = from LTspice, `DELTA` = sim vs hand.

---

## Task 1 — Hand sizing (square law, lib constants)

uCox values: `unCox = 230.5 uA/V^2`, `upCox = 97.4 uA/V^2`
Vth: `Vthn = 0.366 V`, `|Vthp| = 0.391 V`, `K1n = 0.5865 sqrt(V)`, `2phiF = 0.70 V`

| # | Quantity | Value | Derivation |
|---|---|---|---|
| 1 | `ISS,min` | 10.0 uA | `SR * CL = 5e6 * 2e-12` |
| 2 | `ISS` | 35.0 uA | CHOSEN, 3.5x margin |
| 3 | `ID1,2 = ID3,4` | 17.5 uA | `ISS/2` |
| 4 | `gm1,2` | 314.16 uS | `2*pi*25e6*2e-12` |
| 5 | `gm/ID` | 17.95 1/V | `gm1/ID` |
| 6 | `Vov1,2` | 111.4 mV | `2*ID/gm1` |
| 7 | `(W/L)1,2` | 12.23 | `gm1/(unCox*Vov1)` |
| 8 | `W1,2` | 4.40 um | `12.23*0.36` |
| 9 | `Vov3,4` limit | 180 mV | `VDD - |Vthp| - Vov3 + Vthn = 1.60` |
| 10 | `Vov3,4` | 150 mV | CHOSEN, 30 mV margin |
| 11 | `(W/L)3,4` | 15.97 | `2*ID/(upCox*Vov3^2)` |
| 12 | `W3,4` | 5.75 um | `15.97*0.36` |
| 13 | `Vth1` at `Vsb = 90 mV` | 396.7 mV | `Vth0 + K1*(sqrt(0.79)-sqrt(0.70))` |
| 14 | `Vov5` budget at ICMR-min 0.45 V | **-58 mV** | impossible; spec not met |
| 15 | `Vov5` | 90 mV | CHOSEN floor |
| 16 | `Vicm,min` achievable | 598 mV | `396.7 + 111.4 + 90` |
| 17 | `Vicm,max` | 1630 mV | `1.8 - 390.6 - 150 + 366.2` |
| 18 | `(W/L)5` | 37.49 | `2*ISS/(unCox*Vov5^2)` |
| 19 | `W5` | 13.50 um | `37.49*0.36` |
| 20 | `(W/L)6` | 5.36 | `37.49/7` (7:1 mirror) |
| 21 | `W6` | 1.93 um | `5.36*0.36` |
| 22 | `gm3,4` | 233.3 uS | `2*ID/Vov3` |
| 23 | `gm5` | 777.8 uS | `2*ISS/Vov5` |
| 24 | `gds2` | 700 nS | `ID*lambda_n`, lambda_n 0.04 |
| 25 | `gds4` | 875 nS | `ID*lambda_p`, lambda_p 0.05 |
| 26 | `Av` | 199.5 = 46.0 dB | `gm1/(gds2+gds4)` |
| 27 | `ro1` | 1.43 MOhm | `1/gds1` |
| 28 | `ro3` | 1.14 MOhm | `1/gds3` |
| 29 | `ro5` | 714 kOhm | `1/gds5` |
| 30 | `GBW` | 25.0 MHz | `gm1/(2*pi*CL)` |
| 31 | `SR` | 17.5 V/us | `ISS/CL` |
| 32 | `Pdiss` | 72 uW | `1.8*(35+5) uA` |

Predicted metrics added with Mangal Sir's six-testbench list:

| Quantity | Value | Derivation |
|---|---|---|
| `DIR` linear window | +/- 3.9 mV | `(Vout,max - Vout,min)/(2*Av)`, open loop |
| `DIR` steering limit | +/- 157 mV | `sqrt(2)*Vov1` |
| `OCR` | 111 mV to 1.65 V | `Vout,min = Vdsat2`, `Vout,max = VDD - Vdsat4` |
| `Av` | 46.0 dB | Task 5 target |
| `GBW` | 25.0 MHz | Task 6 target |
| `PM` | ~90 deg less mirror pole | Task 6, check `gm3/Cgs3` |
| `Vout` quiescent | ~1.26 V | mirror forces `Vds4 = Vds3 = Vgs3 = 541 mV` |
| mirror pole | ~1 GHz | `gm3/(2*pi*Cx)`, `Cx ~ 35 fF` |
| systematic offset | ~1.8 % of ID | `lambda_p*(Vds4-Vds3)` before the loop settles |

Final sizes at `L = 0.36 um`:

| Device | Type | W (um) | L (um) | W/L | ID |
|---|---|---|---|---|---|
| M1, M2 | NMOS | 4.40 | 0.36 | 12.23 | 17.5 uA |
| M3, M4 | PMOS | 5.75 | 0.36 | 15.97 | 17.5 uA |
| M5 | NMOS | 13.50 | 0.36 | 37.49 | 35.0 uA |
| M6 | NMOS | 1.93 | 0.36 | 5.36 | 5.0 uA |

---

## Task 2 — Bias branch and schematic

Built from `5T_single_stage_opamp.asc`, `L = 0.36 um` everywhere.

Label map: schematic `M7 M8 M9 M10 M11 M12` = design `M3 M4 M1 M2 M5 M6`.
Bias: `I1 = 5 uA` into diode `M12` (`W/L = 5.36`), tail `M11` (`W/L = 37.5`), ratio 7:1.

`M8`, `M10`, `M12` are drawn with drain and source swapped (symbols at `R0`/`R180`
against their twins). BSIM3 swaps internally and operates them in the normal
direction, so the terminal currents are unchanged; only the printed `Vgs`/`Vds`/`Vbs`
columns for those three are in the reversed frame.

## Task 3 — `.op` verification (SIM)

Source: `5T_single_stage_opamp.log`, 2026-12-10 14:17, `Vicm = 0.9 V`, `.op` only.

| Device | ID | Vgs | Vds | Vdsat | gm | gds | Vth |
|---|---|---|---|---|---|---|---|
| M7 (M3) | 15.09 uA | -0.611 | -0.611 | -0.137 | 173 uS | 2.10 uS | -0.454 |
| M8 (M4) | 15.09 uA | rev frame | 0.611 | 0.137 | 173 uS | 2.10 uS | -0.454 |
| M9 (M1) | 15.09 uA | 0.617 | 0.906 | 0.0853 | 261 uS | 2.59 uS | 0.540 |
| M10 (M2) | 15.09 uA | rev frame | 0.906 | 0.0853 | 261 uS | 2.59 uS | 0.540 |
| M11 (M5) | 30.18 uA | 0.529 | 0.283 | 0.0740 | 565 uS | 9.88 uS | 0.465 |
| M12 (M6) | 5.00 uA | rev frame | 0.529 | 0.0759 | 91.8 uS | 1.08 uS | 0.461 |

Saturation check, `|Vds| > |Vdsat|`:

| Device | `|Vds|` | `|Vdsat|` | Margin |
|---|---|---|---|
| M7 / M8 | 0.611 | 0.137 | 474 mV, PASS |
| M9 / M10 | 0.906 | 0.085 | 821 mV, PASS |
| M11 | 0.283 | 0.074 | 209 mV, PASS |
| M12 | 0.529 | 0.076 | 453 mV, PASS |

Nodes: `V(VX) = V(Vout1) = 1.1892 V`, `V(VP) = 0.2828 V`, `V(Vbias) = 0.5286 V`,
`I(VDD1) = 35.18 uA`.

### Derived from the sim

| # | Quantity | Value | Derivation |
|---|---|---|---|
| 33 | `gm1` (M9) | 261 uS | SIM; hand 314.16, -16.9 % |
| 34 | `gm/ID` | 17.3 1/V | `261/15.09` |
| 35 | `Vov9` | 77 mV | `0.617 - 0.540` |
| 36 | `lambda_n` | 0.1715 1/V | `gds/ID = 2.59/15.09`; handout 0.04 |
| 37 | `lambda_p` | 0.139 1/V | `2.10/15.09`; handout 0.05 |
| 38 | `Av` | 55.6 = 34.9 dB | `261u/(2.59u+2.10u)`; hand 46.0 dB |
| 39 | `GBW` | 20.8 MHz | `261u/(2*pi*2p)`; target 25 |
| 40 | `SR` | 15.1 V/us | `30.18u/2p`; spec 5, PASS |
| 41 | `tail ratio` | 6.04 | `30.18/5.00`; design 7.0 |
| 42 | `Pdiss` | 63.3 uW | `1.8*(30.18+5.00)u` |
| 43 | `Vth1` at `Vsb = 283 mV` | 540 mV | SIM; hand predicted 397 mV at 90 mV |
| 44 | `Vicm,min` from op | 691 mV | `Vgs9 + Vdsat11 = 0.617+0.074`; spec 450 |
| 45 | `Vicm,max` from op | 1729 mV | `VDD - |Vgs7| + Vth9 = 1.8-0.611+0.540` |

Gain gap explained: with `gm/ID = 17.3`, `Av = 45 dB` needs `lambda_n+lambda_p = 0.086`.
The sim gives 0.311, 3.6x the handout's 0.09. `L` is the only lever.

## Task 3 v2 — `.op` after the tail trim (SIM)

Source: `5T_single_stage_opamp.log`, 2026-12-10 14:56, `Vicm = 1.0 V`, `.op` only.
Change: `W11 = 13.5 -> 15.35 um`, `Vin DC 0.9 -> 1.0 V`, `Iref` still 5 uA, `M12` untouched.

| Device | ID | Vgs | Vds | Vdsat | gm | gds | Vth |
|---|---|---|---|---|---|---|---|
| M7 (M3) | 17.50 uA | -0.624 | -0.624 | -0.146 | 187 uS | 2.35 uS | -0.454 |
| M8 (M4) | 17.50 uA | rev frame | 0.624 | 0.146 | 187 uS | 2.35 uS | -0.454 |
| M9 (M1) | 17.50 uA | 0.644 | 0.820 | 0.0905 | 291 uS | 2.97 uS | 0.559 |
| M10 (M2) | 17.50 uA | rev frame | 0.820 | 0.0905 | 291 uS | 2.97 uS | 0.559 |
| M11 (M5) | 35.00 uA | 0.529 | 0.356 | 0.0742 | 655 uS | 9.38 uS | 0.465 |
| M12 (M6) | 5.00 uA | rev frame | 0.529 | 0.0759 | 91.8 uS | 1.08 uS | 0.461 |

Targets hit exactly: `ISS = 35.00 uA`, `ID1,2 = 17.50 uA`, mirror ratio `35.00/5.00 = 7.00`.

Saturation: margins 478 / 820 / 282 / 453 mV. All PASS.

Nodes: `V(VX) = V(Vout1) = 1.1760 V`, `V(VP) = 0.3560 V`, `V(Vbias) = 0.5286 V`.

| # | Quantity | Value | Derivation |
|---|---|---|---|
| 46 | `gm1` | 291 uS | SIM; 7.3 % below the 314 target |
| 47 | `gm/ID` | 16.63 1/V | `291/17.5` |
| 48 | `Vov9` | 85 mV | `0.644 - 0.559` |
| 49 | `lambda_n` | 0.1697 1/V | `2.97/17.5` |
| 50 | `lambda_p` | 0.1343 1/V | `2.35/17.5` |
| 51 | `Av` | 54.7 = 34.8 dB | `291u/(2.97u+2.35u)` |
| 52 | `GBW` | 23.2 MHz | `291u/(2*pi*2p)` |
| 53 | `SR` | 17.5 V/us | `35u/2p`; spec 5, PASS |
| 54 | `Pdiss` | 72 uW | `1.8*(35+5)u` |
| 55 | `Vicm,min` | 718 mV | `0.644 + 0.0742`; spec 450, unreachable |
| 56 | `Vicm,max` | 1735 mV | `1.8 - 0.624 + 0.559` |

Note on the mirror: `W11/W12 = 7.95` was needed for a current ratio of 7.00.
`M12` sits at `Vds = 529 mV` against `M11`'s 356 mV, and DIBL in the reference
device is worth ~12 % of extra current. Not a sizing error; a short-channel effect.

## Figures

Stored in `figures/`, named by Mohit, mapped here:

| File | Content | Task |
|---|---|---|
| `fig1.png` | Schematic, final `L = 2 um` geometry | Task 2 |
| `fig2.png` | Netlist, generated deck | Task 2 |
| `fig3.png` | Operating point node/current table, `Vicm = 1.0 V` | Task 2 |
| `fig4.png` | Open-loop AC sweep, 41.64 dB flat, unity at 21.95 MHz | Task 4b |
| `fig5.png` | Common-mode AC sweep, flat at -47.98 dB | Task 4c |
| `fig6.png` | ICMR DC sweep, `V(vout1)` and `Id(M11)` vs `Vin` | Task 4e |
| `fig7.png` | ICMR test bench schematic: `Vin1` removed, both gates on one net | Task 4e |
| `fig8.png` | Slew-rate transient, unity-gain buffer, 400 mV step | Task 4d |

## Task 4d — Slew rate (SIM)

Run: `.tran 0 300n 0 0.05n`, 6031 points, 2026-12-10 19:19. Unity-gain buffer,
`M10` gate tied to `Vout1`, `PULSE(0.8 1.2 10n 0.1n 0.1n 100n 200n)`, `Trise` 0.1 ns.
`.meas` read from the SPICE log directly.

| # | Quantity | Value | Derivation |
|---|---|---|---|
| 86 | `V(vin-)` at 17 ns | 0.919148 V | `.meas v17` |
| 87 | `V(vin-)` at 19 ns | 0.960398 V | `.meas v19` |
| 88 | `Delta V` over 2 ns | 41.250 mV | `0.960398 - 0.919148` |
| 89 | `SR` | **20.62 V/us** | `41.250 mV / 2 ns` |
| 90 | `SR` predicted | 19.75 V/us | `ISS/CL = 39.5 uA / 2 pF` |
| 91 | error vs prediction | **+4.4 %** | tail delivers ~44 uA during the ramp |
| 92 | implied charge current | 41.2 uA | `CL * SR` |
| 93 | peak `dV/dt` pointwise | 20.70 V/us at 18.5 ns | raw, consecutive samples |
| 94 | overshoot | 1.2035 V at 46.4 ns = 0.9 % | raw; consistent with `PM = 68.6 deg` |
| 95 | settled output | 1.1999 V | error -0.06 mV vs 1.2 V input |
| 96 | buffer error at 0.8 V | +3.1 mV | 0.8031 vs 0.8; loop-gain + CM feedthrough |
| 97 | `f_FP` at 1.2 V amplitude | 2.74 MHz | `SR / (2*pi*1.2)` |
| 98 | `f_FP` at 0.2 V amplitude | 16.4 MHz | `SR / (2*pi*0.2)`; below `GBW` 21.95 MHz ✓ |

Why +4.4 %: as `VP` slews 0.245 -> 0.563 V, the `Vbias` node is kicked up to 0.483 V
through `M11`'s `Cgs` (~1 pF), so `Vgs11` is ~9 mV above nominal during the ramp and the
tail sources ~44 uA instead of 39.5 uA. Second-order, not a sizing error.

Do NOT quote the 10-90 % rise time: `0.8 * 400 mV / 12.7 ns = 25.2 V/us`, 22 % high,
because the curve is S-shaped (soft slew entry, then linear settling).

## Task 4e — ICMR (SIM)

Source: `5T_single_stage_opamp.raw`, `DC transfer characteristic`, 181 points, 2026-12-10 16:44.
Deck: `Vin2 Vin- 0 SINE(0 1m 10e3) AC 0.5 0`, `M9` gate and `M10` gate both on net `Vin-`
(`Vin1` deleted), `.dc Vin2 0 1.8 0.01`.
Raw layout note: each point is an 8-byte double (the swept value) followed by 34 floats,
144 bytes per point — not the plain float array the header implies.

| # | Quantity | Value | Derivation |
|---|---|---|---|
| 78 | `Vout` at `Vin = 1.0 V` | 1.1881 V | balance point, matches Task 4a |
| 79 | `Vout` at `Vin = 0.75 / 1.80 V` | 1.1906 / 1.1824 V | -8 mV drift over 1.05 V of CM |
| 80 | `ICMR-` | **0.60 V** | `VP = Vds11 = 90.8 mV = Vdsat11`; hand calc #16 predicted 598 mV |
| 81 | `Id11` at `Vin = 0.60 V` | 35.75 uA | 90 % of nominal, `M11` leaving triode |
| 82 | `Id11` at `Vin = 1.00 V` | 39.49 uA | matches Task 4a exactly |
| 83 | `Vds9` at `Vin = 1.75 / 1.80 V` | 173 / 133 mV | input pair approaching triode |
| 84 | `ICMR+` | **1.78 V** | `Vds9 = Vdsat9 = 150 mV`, interpolated between 1.75 and 1.80; hand calc #18 gave 1735 mV |
| 84b | `Id11` at `Vin = 1.80 V` | 41.60 uA | +5 % from CLM as `Vds11` grows |
| 84c | `dVout/dVin` in the flat region | 7.6 mV/V = -42.4 dB | `8 mV / 1.05 V`; `CMRR = 120.8 / 0.0076 = 84 dB`, matches Task 4c |
| 85 | `Vout` at `Vin = 0` | 1.751 V | OTA fully off, output floated up through `M8` leakage |

`ICMR = 0.60 ... 1.80 V` against spec `0.45 ... 1.60 V`: low end misses by 150 mV, high
end covers the whole rail. Same conclusion as Task 1 #16, now measured.

The curve is not the textbook 45-degree follower. With both gates on one net the mirror
forces `VX = Vout` (Task 3), so the output pins itself at 1.188 V and only departs once
the tail starves. That pin is the ICMR test working, not a wiring error.

## Task 4c — CMRR (SIM)

Source: `5T_single_stage_opamp.raw`, common-mode drive `AC 0.5` / phase 0 on both sources
(`vcm = 0.5 V`, so `Acm = 2 x |Vout|`).

| # | Quantity | Value | Derivation |
|---|---|---|---|
| 73 | `|Vout|` at 1 Hz | 3.993 mV = -47.98 dB | raw |
| 74 | `Acm` per 1 V of CM | 7.985 mV = -41.96 dB | `2 x 3.993 mV` |
| 75 | `Adm` | 120.8 = 41.64 dB | Task 4b |
| 76 | `CMRR` | **83.6 dB** | `20*log10(120.8/0.007985)`; spec > 80, PASS |
| 77 | CM response peak | -36.03 dB at 19.95 MHz | tail impedance peak |

Perfectly matched devices only: `Delta gm = 0`, so this is the systematic limit set by
the tail's finite `ro` (`Acm ~ gds5 / (2*gm3)`), not a mismatch-limited CMRR.
Real silicon would sit lower. No mismatch run was requested.

## Task 4b — `.ac` open-loop response (SIM)

Source: `5T_single_stage_opamp.raw` (AC Analysis, 91 points, 2026-12-10 15:51), parsed directly.
Drive: `AC 1` + `AC 1 / 180` per source, i.e. `vd = 2 V`, so the plotted dB carries a
`+6.02 dB` offset. The amplitude edit went into `SINE(...)`, not into the `AC` attribute.

| # | Quantity | Value | Derivation |
|---|---|---|---|
| 66 | plotted DC gain | 47.66 dB | raw, at 1 Hz |
| 67 | `Av` (true) | **41.64 dB** | `47.66 - 6.02`; `.op` predicted 41.7 |
| 68 | `f-3dB` | 203.5 kHz | plotted curve, `-3 dB` from DC |
| 69 | `GBW` (unity gain) | **21.95 MHz** | where true gain = 0 dB |
| 70 | 0 dB crossing of the plotted curve | 37.8 MHz | where plotted gain = 0, i.e. true gain = 0.5 |
| 71 | phase at unity | -111.4 deg | raw |
| 72 | phase margin | **68.6 deg** | `180 - 111.4` |

`Av` from the `.op` table (41.7) and from the AC sweep (41.64) agree to 0.06 dB.
`GBW` is 12 % under the 25 MHz target: the `.op` prediction `gm/(2*pi*CL) = 25.6 MHz`
is the single-pole value, and the mirror doublet pulls the unity crossing down.

## Task 4a — `.op` at `L = 2 um` (SIM)

Sizes: `M7/M8 = 32/2`, `M9/M10 = 29.5/2`, `M11 = 85/2`, `M12 = 10.69/2`, `Iref = 5 uA`, `Vicm = 1.0 V`.

| Device | ID | Vgs | Vds | Vdsat | gm | gds | Vth |
|---|---|---|---|---|---|---|---|
| M7 (M3) | 19.70 uA | -0.612 | -0.612 | -0.167 | 181 uS | 1.20 uS | -0.404 |
| M8 (M4) | 19.70 uA | rev frame | 0.612 | 0.167 | 181 uS | 1.20 uS | -0.404 |
| M9 (M1) | 19.70 uA | 0.597 | 0.785 | 0.0962 | 322 uS | 1.46 uS | 0.502 |
| M11 (M5) | 39.50 uA | 0.471 | 0.403 | 0.0813 | 695 uS | 3.65 uS | 0.387 |
| M12 (M6) | 5.00 uA | rev frame | 0.471 | 0.0813 | 87.8 uS | 0.435 uS | 0.387 |

| # | Quantity | Value | Derivation |
|---|---|---|---|
| 57 | `gm1` | 322 uS | SIM, 2.5 % above target |
| 58 | `gds2 + gds4` | 2.66 uS | `1.46 + 1.20` |
| 59 | `Av` | 121 = **41.7 dB** | `322u/2.66u` |
| 60 | `GBW` | 25.6 MHz | `322u/(2*pi*2p)` |
| 61 | `lambda_n` | 0.0741 1/V | `1.46/19.70`; was 0.1697 at `L = 0.36` |
| 62 | `lambda_p` | 0.0609 1/V | `1.20/19.70`; was 0.1343 |
| 63 | `ISS` | 39.50 uA | overshoot 13 %; `W11` should be ~75 um |
| 64 | `SR` | 19.75 V/us | `39.5u/2p` |
| 65 | `Pdiss` | 80 uW | `1.8*(39.5+5)u` |

`L` 0.36 -> 2 um (5.56x) reduced `lambda` by only 2.29x. Fit `lambda = a/L + b`
on the two measured points: NMOS `0.042/L + 0.053`, PMOS `0.032/L + 0.045`.
The `b` term is a DIBL floor that no amount of length removes, so
`lambda_sum -> 0.098` as `L -> inf`, i.e. `Av,inf = gm/ID / 0.098`.
At `gm/ID = 16.3` that is 166 = 44.4 dB: 45 dB is unreachable by lengthening alone.

## Task 4 — `.ac` gain and bandwidth

(pending)

## Task 5 — `.dc` ICMR, `.tran` slew rate, Lmin comparison

(pending)
