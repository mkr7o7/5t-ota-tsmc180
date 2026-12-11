# Five-Transistor OTA — 0.18 µm CMOS

![Simulator](https://img.shields.io/badge/simulator-LTspice%2026.0.2-blue)
![Process](https://img.shields.io/badge/process-TSMC%200.18%20%C2%B5m%20BSIM3v3-green)
![Supply](https://img.shields.io/badge/VDD-1.8%20V-lightgrey)
![Load](https://img.shields.io/badge/C_L-2%20pF-lightgrey)
![Gain](https://img.shields.io/badge/A_v-41.6%20dB-lightgrey)

A single-stage, five-transistor operational transconductance amplifier, sized with the square law from the
PDK's own model cards and then verified against BSIM3 in five testbenches. The circuit is textbook; what is
worth reading is the gap between the two models, and the fact that two of the required specifications turn
out to be unreachable — not because the transistors are too small, but because the numbers they were derived
from are wrong.

The headline: **41.64 dB of gain, not 45 dB, and 45 dB is not available in this process at any device size.**
With the model card's own channel-length modulation the gain ceiling at this bias is **44.4 dB**, because λ
contains a drain-induced barrier-lowering floor that does not shrink as the channel is lengthened. The target
was reachable only with the handout's λ = 0.04/0.05, which the silicon does not have.

| Specification | Target | Hand calculation | Simulation | Verdict |
|---|---|---|---|---|
| Open-loop gain | > 45 dB | 46.0 dB (handout λ) / 41.6 dB (PDK λ) | **41.64 dB** | unreachable — process limit |
| Unity-gain bandwidth | 25 MHz | 25.0 MHz | **21.95 MHz** | −12 %, acceptable |
| Phase margin | > 60° | not derived | **68.6°** | pass |
| Slew rate | ≥ 5 V/µs | 19.75 V/µs | **20.62 V/µs** | pass, 4× margin |
| CMRR | > 80 dB | not derived | **83.6 dB** | pass |
| Input common-mode range | 0.45 – 1.60 V | 0.598 – 1.735 V | **0.60 – 1.78 V** | low end physically impossible |
| Power dissipation | — | 72 µW | **80 µW** | +11 % |

![Schematic of the five-transistor OTA](schematics/5t-ota-schematic.png)

---

## Results

Open-loop gain, measured on the swept AC curve and cross-checked against the operating point
(`Av = gm1 / (gds2 + gds4) = 322 µS / 2.66 µS = 121`):

![Open-loop AC response](results/ac-open-loop.png)

| Quantity | Value |
|---|---|
| DC gain | 41.64 dB |
| −3 dB frequency | 203.5 kHz |
| Unity-gain bandwidth | 21.95 MHz |
| Phase at unity gain | −111.4° |
| Phase margin | 68.6° |

Common-mode rejection, from a second AC run with both inputs driven in phase:

![Common-mode response](results/cmrr.png)

```text
Acm  = 7.985 mV/V   (−41.96 dB)
CMRR = 20*log10(120.8 / 0.007985) = 83.6 dB
```

Input common-mode range and slew rate:

![ICMR sweep](results/icmr-sweep.png)

![Slew-rate response](results/slew-rate.png)

| Quantity | Value |
|---|---|
| ICMR | 0.60 – 1.78 V |
| Slew rate | 20.62 V/µs (measured between 17 ns and 19 ns) |
| Overshoot | 0.9 % |
| Settled value | 1.1999 V |
| Full-power bandwidth | 2.74 MHz |
| Supply current | 44.5 µA |
| Power dissipation | 80 µW |

The DC operating point behind those numbers is in [`results/operating-point.png`](results/operating-point.png).
Every hand and simulated value, in order, with the derivation of each, is in
[`results/results_log.md`](results/results_log.md).

---

## The circuit

M1/M2 are the NMOS input pair, M3/M4 the PMOS mirror load with M3 diode-connected, M5 the tail source, and M6
the diode-connected reference that sets the bias line from a 5 µA source. Every device is 2 µm long — five
times the minimum — which is the single decision that sets the gain.

| Design name | Type | W (µm) | L (µm) | W/L | ID | Role |
|---|---|---|---|---|---|---|
| M1 / M2 | NMOS | 29.5 | 2.0 | 14.75 | 19.74 µA | input pair |
| M3 / M4 | PMOS | 32.0 | 2.0 | 16.00 | 19.70 µA | mirror load |
| M5 | NMOS | 85.0 | 2.0 | 42.50 | 39.50 µA | tail source |
| M6 | NMOS | 10.69 | 2.0 | 5.345 | 5.00 µA | bias reference |

Sizing starts from the two transconductance requirements — the load and bandwidth fix the input pair, and the
slew rate fixes the tail:

```text
gm1 = 2*pi*GBW*CL = 2*pi * 25 MHz * 2 pF = 314 uS
ISS >= SR*CL      = 5 V/us * 2 pF       = 10 uA
Vov1 = 2*ID/gm1   = 2 * 17.5 uA / 314 uS = 111 mV
```

Widths then follow from `ID = 0.5*µCox*(W/L)*Vov²`, with Vov3 = 150 mV on the load and Vov5 = 90 mV on the
tail to leave headroom at both ends of the input range. The bias branch is nominally a 7:1 mirror, but a 7:1
*width* ratio did not give a 7.0 *current* ratio: the reference device sits at 529 mV of drain-source against
403 mV on the tail, so short-channel effects make it carry more current per unit width. The ratio was trimmed
to 7.95 to get the intended 7.00 — a short-channel correction, not a sizing error.

Two asymmetries in the result follow from that, and neither was fought: the tail ends up at 39.5 µA rather
than the 35 µA design value (+13 %, and the reason the 80 µW is above the 72 µW estimate), and the bandwidth
lands 12 % below the single-pole estimate because the mirror node adds a pole-zero doublet below the crossing.

---

## Why the 45 dB target cannot be met

The gain separates cleanly into transconductance efficiency over output-conductance coefficient:

```text
Av = gm1 / (gds2 + gds4) = (gm/ID) / (lambda_n + lambda_p)
```

At gm/ID = 16.3 1/V, reaching 45 dB (a gain of 178) needs `lambda_n + lambda_p <= 0.092`. The handout's 0.04
and 0.05 sum to 0.090 — which is exactly why the hand calculation says 46.0 dB, and why the design looked
achievable on paper.

The model card disagrees. Extracting λ = gds/ID at two channel lengths:

| Channel length | λn (NMOS pair) | λp (PMOS mirror) | λn + λp | Gain at gm/ID = 16.3 |
|---|---|---|---|---|
| L = 0.36 µm | 0.170 | 0.134 | 0.304 | 34.9 dB |
| L = 2.0 µm | 0.074 | 0.061 | 0.135 | **41.6 dB** |
| handout values | 0.040 | 0.050 | 0.090 | 46.0 dB — never observed |

Fitting the two measured points to `lambda = a/L + b`:

```text
lambda_n = 0.042/L + 0.053
lambda_p = 0.032/L + 0.045
```

The constant term is the important one. It is a DIBL floor that does not shrink as the channel is lengthened,
so λ tends to 0.098 rather than to zero as L grows, and the gain saturates at about **44.4 dB** at this bias
point however long the devices are made. Going from L = 0.36 µm to L = 2 µm bought 6.7 dB; going further
would buy almost nothing.

The only remaining lever is gm/ID. Widening a device raises gm and gds together, so W changes nothing; the
pair would have to be biased into weak inversion. 45 dB needs gm/ID = 24 1/V, which at these widths means
W = 260 µm on the input pair — a five-fold increase in gate capacitance, a corresponding collapse of the
non-dominant poles, and a device far outside the intent of the exercise. That trade was rejected.

Two independent checks support the conclusion: the value is stable across a 5.5× change in channel length
(34.9 → 41.6 dB, against a predicted 34.8 → 44.4), and it is reproduced by both the operating-point
calculation and the swept AC curve to within 0.06 dB.

---

## The second unreachable specification: ICMR minimum

The lower end of the input common-mode range is set by the tail device, which needs
`Vds5 >= Vdsat5`, giving

```text
Vin,min = Vth1 + Vov1 + Vdsat5 = 0.370 + 0.108 + 0.091 = 0.569 V
```

plus about 30 mV of body effect on the input device — 0.60 V, which is what the sweep measures. The specified
0.45 V would require a *negative* overdrive budget on the tail transistor. It is not a shortfall in the
design; the specification is arithmetically impossible in this process.

The upper end is not a problem: 1.78 V measured, 1.60 V specified, 180 mV of margin.

---

## Handout errors found

Nine discrepancies between the supplied guide and either the model cards or the guide's own schematic. Two of
them caused the two specification failures above.

| # | Item | Guide says | What the PDK or the physics gives |
|---|---|---|---|
| 1 | Threshold voltage | Vth = 0.45 V (p.1), 0.35 V (p.6) | 0.366 V NMOS, 0.391 V PMOS — and the two pages contradict each other |
| 2 | Transconductance parameters | µnCox = 300, µpCox = 70 µA/V² | 230.5 and 97.4 µA/V² |
| 3 | Channel-length modulation | λ = 0.04 / 0.05 | 0.074 / 0.061 at L = 2 µm |
| 4 | ICMR minimum | 0.45 V | 0.60 V is the physical floor |
| 5 | CMRR formula | ratio of currents over gds products | dimensionally a siemens, not a ratio |
| 6 | Tail current | table says 35 µA, its own .asc gives 10 µA | 39.5 µA as simulated |
| 7 | Missing device | M6 absent from the sizing table | M6 sets the 5 µA reference |
| 8 | Bandwidth target | "≤ 25 MHz" on p.2, "= 25 MHz" in the text | the inequality is the achievable one |
| 9 | Channel length | L = 2 × Lmin = 0.36 µm | 0.36 µm delivers 34.9 dB |

Constants were taken from the model cards throughout: Vth = 0.366 / 0.391 V, µnCox = 230.5 µA/V²,
µpCox = 97.4 µA/V², TOX = 4.1 nm. The square-law *method* is unchanged; only the numbers fed into it are
the process's own.

---

## Repository layout

```text
.
├── README.md
├── report/
│   └── 5t-ota-tsmc180.pdf              full report, 13 pages
├── schematics/
│   ├── 5t-ota-schematic.png            AC test configuration, annotated with the DC operating point
│   ├── 5t-ota-slew-testbench.asc       LTspice deck — unity-gain buffer, .tran enabled
│   ├── 5t-ota-testbench-icmr.png       gates tied, single swept source
│   └── 5t-ota-testbench-slew.png       closed-loop buffer with the 400 mV step
└── results/
    ├── operating-point.png             .op listing
    ├── ac-open-loop.png                gain and phase
    ├── cmrr.png                        common-mode response
    ├── icmr-sweep.png                  ICMR with both limits annotated
    ├── slew-rate.png                   slew-limited transient
    └── results_log.md                  every hand and simulated number, with derivations
```

---

## Reproducing this

The deck carries all four analyses; exactly one is active at a time, the rest are commented.

| Run | Directive | Sweep | Test bench |
|---|---|---|---|
| Operating point | `.op` | single point | Vicm = 1.0 V, I1 = 5 µA, CL = 2 pF |
| Open-loop AC | `.ac dec 10 1 1g` | 1 Hz – 1 GHz | both sources AC 0.5 V, 180° apart |
| CMRR | `.ac dec 10 1 1g` | 1 Hz – 1 GHz | both sources AC 1 V, in phase |
| ICMR | `.dc Vin2 0 1.8 0.01` | 0 – 1.8 V | gates tied, differential input 0 V |
| Slew rate | `.tran 0 300n 0 0.05n` | 300 ns | unity-gain buffer, 400 mV step |

Slew rate is read from two `.meas` statements rather than by eye, both inside the straight segment:

```text
.meas tran v17 FIND V(vin-) AT=17n
.meas tran v19 FIND V(vin-) AT=19n
SR = (0.960398 - 0.919148) V / 2 ns = 20.62 V/us
```

Two things to know before re-running:

- **The TSMC 0.18 µm model cards are not in this repository** and are not redistributable. Drop
  `tsmc018.lib` beside the `.asc` and the deck will run.
- The unity-gain buffer and the ICMR bench are the same schematic with different sources; the `.asc` here is
  the buffer, and the other two test benches are shown as images because that is how they were documented
  during the work.

One measurement trap worth writing down, because it is easy to hit: if both AC sources are left at AC 1
instead of 0.5 V, the differential drive becomes 2 V and the plotted gain reads 6.02 dB high — 47.7 dB
instead of 41.6 dB. Every gain quoted here is referred to a true 1 V differential input.

---

## Report

[`report/5t-ota-tsmc180.pdf`](report/5t-ota-tsmc180.pdf) — 13 pages: sizing, all five testbenches, the λ
analysis, the compliance table, and the list of handout errors.

---

## Author

**Mohit Kumar** — Master of Engineering, Concordia University, Montreal.
[GitHub](https://github.com/mkr7o7) · [LinkedIn](https://www.linkedin.com/in/mohit-kumar7o7)

Coursework for an analog IC design course, December 2026. Simulated in LTspice 26.0.2 on macOS.
