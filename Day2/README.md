# Day 2 – Velocity Saturation & CMOS Voltage Transfer Characteristics (VTC)

**CMOS Circuit Design and SPICE Simulations using Sky130**

Day 2 has two parts:

- **2.1 – SPICE simulation of an NMOS** (`sky130_fd_pr__nfet_01v8`): Id–Vds and Id–Vgs curves, and why a short-channel device behaves differently from a long-channel one (**velocity saturation**).
- **2.2 – CMOS inverter VTC**: combining the NMOS and PMOS load curves to get Vout vs. Vin.

> **Note:** This README is written from my hands-on (handwritten) lab notes, [`CMOS_Day_2.pdf`](CMOS_Day_2.pdf), taken while following the workshop recordings and running the simulations myself. Section numbers follow the notes, and each screenshot is placed where the notes mark it with **SS**.

## Contents

- [Tools & Setup](#tools--setup)
- [Repository Structure](#repository-structure)
- [2.1 NMOS SPICE Characterisation](#21-nmos-spice-characterisation)
  - [2.1.1 Spice waveform: W = 1.8 µ, L = 1.2 µ](#211-spice-waveform-w--18-µ-l--12-µ)
  - [2.1.2 Spice waveform: W = 0.375 µ, L = 0.25 µ](#212-spice-waveform-w--0375-µ-l--025-µ)
  - [Velocity saturation effect](#velocity-saturation-effect)
  - [Drain-current model](#drain-current-model)
  - [Observation 2: peak current](#observation-2-peak-current)
  - [2.1.3 Creating the netlist (Id–Vds)](#213-creating-the-netlist-idvds)
  - [2.1.4 Running ngspice](#214-running-ngspice)
  - [2.1.5 Observing Id vs. Vgs](#215-observing-id-vs-vgs)
  - [2.1.6 Running the Id–Vgs netlist](#216-running-the-idvgs-netlist)
- [2.2 CMOS Voltage Transfer Characteristics](#22-cmos-voltage-transfer-characteristics)
  - [2.2.1 MOS device characteristics: the switch model](#221-mos-device-characteristics-the-switch-model)
  - [2.2.2 Inverter operation](#222-inverter-operation)
  - [2.2.3 Conventions and steps to obtain the VTC](#223-conventions-and-steps-to-obtain-the-vtc)
  - [2.2.4 Load curves](#224-load-curves)
  - [2.2.5–2.2.6 Merging the load curves → VTC](#225226-merging-the-load-curves--vtc)
- [Key Takeaways](#key-takeaways)

---

## Tools & Setup

| Item | Detail |
|---|---|
| Simulator | ngspice-45.2 |
| PDK / models | SkyWater Sky130 (`sky130_fd_pr/models/sky130.lib.spice`, `tt` corner) |
| Device | `sky130_fd_pr__nfet_01v8` |
| Editor | vim |
| Environment | WSL (Ubuntu) terminal |
| Working directory | `~/sky130CircuitDesignWorkshop/design` |
| Temperature | 27 °C |

## Repository Structure

```
.
├── README.md
├── CMOS_Day_2.pdf                    # handwritten notes
├── day2_nfet_idvds_L015_W039.spice   # Id–Vds netlist
├── day2_nfet_idvgs_L015_W039.spice   # Id–Vgs netlist
└── images/
    ├── spice_waveform.png
    ├── observation.png
    ├── day2vim.png
    ├── ngspice_day2.png
    ├── ngspice1_1_day2.png
    ├── day2vim_idvgs.png
    ├── inverter_operation.png
    ├── load_curves.png
    ├── load_curves_superimposed.png
    └── vtc.png
```

---

## 2.1 NMOS SPICE Characterisation

### 2.1.1 Spice waveform: W = 1.8 µ, L = 1.2 µ

W/L = 1.5. In this Id–Vds family the graph **increases linearly** in the first region and then flattens:

- **Linear region** – Vds < Vgs − Vt
- **Saturation region** – Vds > Vgs − Vt

The boundary between them is **Vds = Vgs − Vt**.

![SS: spice_waveform – Id–Vds for W=1.8u, L=1.2u with the Vds = Vgs − Vt boundary](images/spice_waveform.png)

**Linear region**

$$I_d = K_n\left[(V_{gs}-V_t)V_{ds} - \frac{V_{ds}^2}{2}\right]$$

**Saturation region**

$$I_d = \frac{K_n'}{2}\cdot\frac{W}{L}\,(V_{gs}-V_t)^2\,(1+\lambda V_{ds})$$

From the graph we expect that **whenever W/L is constant, Id is the same** at any node.

### 2.1.2 Spice waveform: W = 0.375 µ, L = 0.25 µ

W/L = 1.5 again, so we expect W/L and everything else to be the same.

![SS: observation – W=1.8u/L=1.2u (left) vs. W=0.375u/L=0.25u (right)](images/observation.png)

**Observation 1:** the quadratic dependence of drain current, seen for W = 1.8 µ, is not reproduced by the smaller device.

- W = 1.8 µ → **quadratic** in Vgs.
- W = 0.375 µ → **quadratic + linear**: quadratic at low gate voltage, linear at high gate voltage.

The reason is the **velocity saturation effect**. (Sweep used in the lecture: `.dc` over Vin 0 → 2.5 V and Vdd 0 → 2.5 V.)

### Velocity saturation effect

Carrier velocity:

$$v_n(x) = \mu_n E(x) = \mu_n \frac{dV}{dx}$$

At higher fields the velocity becomes constant (**v<sub>sat</sub>**) because of the **scattering effect**. The critical field is **E<sub>c</sub>** (≈ 1.5 V/µm in the notes).

$$v_n = \begin{cases} \dfrac{\mu_n E}{1 + E/E_c} & E \le E_c \\[2mm] v_{sat} & E \ge E_c \end{cases}$$

For continuity, put E = E<sub>c</sub>:

$$\frac{\mu_n E_c}{2} = v_{sat} \;\Rightarrow\; E_c = \frac{2 v_{sat}}{\mu_n}$$

**Re-deriving the drain current.** Inversion charge:

$$Q_i(x) = -C_{ox}\big[(V_{gs} - V(x)) - V_t\big]$$

$$I_d = -v_n(x)\,Q_i(x)\,W$$

which gives

$$I_d = \frac{\mu_n C_{ox}}{1 + \dfrac{V_{ds}}{E_c L}}\cdot\frac{W}{L}\left[(V_{gs}-V_t)V_{ds} - \frac{V_{ds}^2}{2}\right]$$

### Drain-current model

| | Long channel (> 250 nm) | Short channel (< 250 nm) |
|---|---|---|
| Modes | Cutoff, Resistive, Saturation | Cutoff, Resistive, **Velocity saturation**, Saturation |

Let **V<sub>gt</sub> = V<sub>gs</sub> − V<sub>t</sub>**.

- **Cutoff:** `Id = 0` for `Vgt < 0`.
- **All other modes** use one model:

$$I_d = K_n\left[V_{gt}V_{min} - \frac{V_{min}^2}{2}\right](1+\lambda V_{ds}), \qquad V_{min} = \min(V_{gt},\, V_{ds},\, V_{dsat})$$

`Vdsat` is a technology parameter: the saturation voltage at which the device's carrier velocity saturates, independent of Vgs and Vds.

| Smallest term | Mode | Drain current |
|---|---|---|
| V<sub>min</sub> = V<sub>gt</sub> | Saturation | $K_n \dfrac{V_{gt}^2}{2}(1+\lambda V_{ds})$ |
| V<sub>min</sub> = V<sub>ds</sub> | Resistive | $K_n\left[V_{gt}V_{ds} - \dfrac{V_{ds}^2}{2}\right](1+\lambda V_{ds})$ |
| V<sub>min</sub> = V<sub>dsat</sub> | Velocity saturation | $K_n\left[V_{gt}V_{dsat} - \dfrac{V_{dsat}^2}{2}\right](1+\lambda V_{ds})$ |

### Observation 2: peak current

- Long-channel device (W = 1.8 µ, L = 1.2 µ): peak current ≈ **410 µA**.
- At the lower W and L, the peak current **tends to reduce**.
- Velocity saturation makes the device **saturate early**, so for the same W/L the peak current is **different** in the two cases.

### 2.1.3 Creating the netlist (Id–Vds)

```bash
vim day2_nfet_idvds_L015_W039.spice
```

![SS: day2vim – netlist in vim](images/day2vim.png)

```spice
*Model Description
.param temp=27

*Including sky130 library files
.lib "sky130_fd_pr/models/sky130.lib.spice" tt

*Netlist Description
XM1 Vdd n1 0 0 sky130_fd_pr__nfet_01v8 w=0.39 l=0.15

R1 n1 in 55

Vdd vdd 0 1.8V
Vin in 0 1.8V

*simulation commands
.op
.dc Vdd 0 1.8 0.1 Vin 0 1.8 0.2

.control
run
display
setplot dc1
.endc

.end
```

| Line | Meaning |
|---|---|
| `XM1 Vdd n1 0 0 …` | NMOS: drain = Vdd, gate = n1, source = body = 0 |
| `R1 n1 in 55` | 55 Ω series resistor between Vin and the gate |
| `.dc Vdd 0 1.8 0.1 Vin 0 1.8 0.2` | Inner sweep Vds 0 → 1.8 V (0.1 V steps); outer sweep Vgs 0 → 1.8 V (0.2 V steps) |

### 2.1.4 Running ngspice

```bash
ngspice day2_nfet_idvds_L015_W039.spice
```

At the ngspice prompt:

```
plot -vdd#branch
```

For lower values of gate voltage the curves show a **quadratic** dependence, and for higher values it is **linear**. **Left-click on the top-most curve to find the peak current.** Leave with `exit`.

![SS: ngspice_day2 – ngspice run and Id–Vds plot](images/ngspice_day2.png)

The cursor reading in the terminal (`x0 = 1.30631, y0 = 0.000189`) is ≈ 189 µA at Vds ≈ 1.31 V; the top curve reaches ≈ 198 µA at Vds = 1.8 V.

### 2.1.5 Observing Id vs. Vgs

To observe Id vs. Vgs, create the second netlist:

```bash
vim day2_nfet_idvgs_L015_W039.spice
```

![day2_nfet_idvgs_L015_W039.spice in vim](images/day2vim_idvgs.png)

It is the same netlist as in 2.1.3 except for the sweep command:

```spice
.dc Vin 0 1.8 0.1
```

Only Vin (= Vgs) is swept, 0 → 1.8 V in 0.1 V steps, while Vdd stays fixed at 1.8 V, so Vds = 1.8 V throughout.

Then run it:

```bash
ngspice day2_nfet_idvgs_L015_W039.spice
```

```
plot -vdd#branch
```

![SS: ngspice1.1_day2 – Id vs. Vgs](images/ngspice1_1_day2.png)

- Id ≈ 0 until Vgs ≈ 0.6 V.
- Above ≈ 1 V the curve is close to a straight line (≈ 198 µA at 1.8 V) rather than a parabola, which is the velocity-saturation signature of a short-channel device.

### 2.1.6 Running the Id–Vgs netlist

```bash
ngspice day2_nfet_idvgs_L015_W039.spice
plot -vdd#branch
```

Same procedure and result as 2.1.5.

---

## 2.2 CMOS Voltage Transfer Characteristics

### 2.2.1 MOS device characteristics: the switch model

A transistor acts as a switch between source and drain:

- **OFF**, with infinite resistance, when |V<sub>gs</sub>| < |V<sub>t</sub>|
- **ON**, with finite resistance, when |V<sub>gs</sub>| > |V<sub>t</sub>|

For an NMOS V<sub>gs</sub> is positive when ON; for a PMOS it is negative.

- NMOS: V<sub>gs</sub> = V<sub>in</sub> − V<sub>ss</sub>. V<sub>ss</sub> is always 0, so V<sub>gs</sub> = V<sub>in</sub> (= 0 when V<sub>in</sub> = 0).
- PMOS: V<sub>gs</sub> = V<sub>in</sub> − V<sub>dd</sub> (= −V<sub>dd</sub> when V<sub>in</sub> = 0).

### 2.2.2 Inverter operation

PMOS (pull-up to V<sub>dd</sub>) in series with NMOS (pull-down to V<sub>ss</sub>); common gate V<sub>in</sub>, common drain V<sub>out</sub> driving C<sub>L</sub>. (The notes use V<sub>dd</sub> = 5 V here.)

![CMOS inverter and its two switch-model cases: V_in = V_dd and V_in = 0](images/inverter_operation.png)

| V<sub>in</sub> | NMOS | PMOS | Result |
|---|---|---|---|
| **High (= V<sub>dd</sub>)** | V<sub>gs</sub> = 5 − 0 = 5 V → **ON**, acts as resistor R<sub>n</sub> | V<sub>gs</sub> = 5 − 5 = 0 V → **OFF** | Direct path between V<sub>out</sub> and V<sub>ss</sub>; C<sub>L</sub> discharges through R<sub>n</sub>, so **V<sub>out</sub> = 0** |
| **Low (= 0)** | V<sub>gs</sub> = 0 − 0 = 0 V → **OFF** | V<sub>gs</sub> = 0 − 5 = −5 V → **ON**, acts as resistor R<sub>p</sub> | Direct path between V<sub>dd</sub> and V<sub>out</sub>; **V<sub>out</sub> = V<sub>dd</sub>** |

### 2.2.3 Conventions and steps to obtain the VTC

| Symbol | Meaning |
|---|---|
| G, S, D | Gate, Source, Drain |
| V<sub>gs</sub> | Gate-source voltage |
| V<sub>ds</sub> | Drain-source voltage |
| P, N | PMOS and NMOS |
| I<sub>dsn</sub> | Drain-source current through the NMOS |
| I<sub>dsp</sub> | Drain-source current through the PMOS |

$$V_{gsn} = V_{in}, \quad V_{gsp} = V_{in} - V_{dd}, \quad V_{dsn} = V_{out}, \quad V_{dsp} = V_{out} - V_{dd}, \quad I_{dsp} = -I_{dsn}$$

### 2.2.4 Load curves

1. Plot NMOS **I<sub>dsn</sub> vs. V<sub>dsn</sub>** for several V<sub>gsn</sub>.
2. Plot PMOS **I<sub>dsp</sub> vs. V<sub>dsp</sub>** for several V<sub>gsp</sub>. The PMOS is the **inversion of the NMOS**.
3. Re-plot both against the common V<sub>out</sub> with I<sub>dsn</sub> = −I<sub>dsp</sub> to get the **load curves**.

![Load curves for the NMOS and PMOS transistors](images/load_curves.png)

The reverse polarity needed to turn on the PMOS, and its V<sub>t</sub>, differ from the NMOS because of the **different mobility** of PMOS and NMOS.

**Example values** (V<sub>dd</sub> = 2 V, V<sub>in</sub> = V<sub>gsp</sub> + V<sub>dd</sub>):

| V<sub>gsp</sub> (V) | V<sub>in</sub> (V) | V<sub>gsn</sub> = V<sub>in</sub> (V) |
|---|---|---|
| 0 | 2 | 2 |
| −0.5 | 1.5 | 1.5 |
| −1 | 1 | 1 |
| −1.5 | 0.5 | 0.5 |
| −2 | 0 | 0 |

Only the PMOS curve with the matching V<sub>in</sub> is paired with the NMOS curve for that V<sub>in</sub>, giving a load curve for each transistor.

### 2.2.5–2.2.6 Merging the load curves → VTC

The NMOS load curves are **superimposed on the PMOS load curves**. V<sub>in</sub> and V<sub>out</sub> are common to both, so for each V<sub>in</sub> the **intersection point** gives V<sub>out</sub>. Plotting those points gives the **voltage transfer characteristic**.

![NMOS and PMOS load curves superimposed](images/load_curves_superimposed.png)

![Resulting VTC with the operating region of each transistor marked](images/vtc.png)

| V<sub>in</sub> | V<sub>out</sub> (V<sub>dd</sub> = 2 V) |
|---|---|
| 0 | 2 V |
| 0.5 | 1.5 V < V<sub>out</sub> < 2 V |
| 1 | 0.5 V < V<sub>out</sub> < 1.5 V |
| 1.5 | 0 < V<sub>out</sub> < 0.5 V |
| 2 | 0 V |

Regions along the VTC, from V<sub>in</sub> = 0 to V<sub>dd</sub>:

| Region | PMOS | NMOS |
|---|---|---|
| 1 | Linear | Off |
| 2 | Linear | Saturation |
| 3 | Saturation | Saturation |
| 4 | Saturation | Linear |
| 5 | Off | Linear |

---

## Key Takeaways

- Long-channel theory says **equal W/L ⇒ equal Id**; short-channel devices break this because of **velocity saturation**.
- Short-channel devices **saturate earlier** and give **lower peak current** for the same W/L.
- At high Vgs, **Id vs. Vgs turns linear** instead of quadratic.
- One model covers all modes via **V<sub>min</sub> = min(V<sub>gt</sub>, V<sub>ds</sub>, V<sub>dsat</sub>)**.
- The inverter VTC comes from **intersecting NMOS and PMOS load curves** and passes through five operating regions.
