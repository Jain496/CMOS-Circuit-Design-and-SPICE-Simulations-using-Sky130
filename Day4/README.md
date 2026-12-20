# Day 4 – Static Behaviour Evaluation: CMOS Inverter Noise Margin

Using **ngspice** and the **SkyWater SKY130** PDK to extract the noise-margin parameters (V<sub>IL</sub>, V<sub>IH</sub>, V<sub>OL</sub>, V<sub>OH</sub>, NM<sub>L</sub>, NM<sub>H</sub>) of a CMOS inverter from its DC transfer characteristic.

---

## Table of Contents
1. [Theory](#1-theory)
2. [Design Under Test](#2-design-under-test)
3. [Simulation Flow](#3-simulation-flow)
4. [Results](#4-results)
5. [Effect of PMOS/NMOS Sizing](#5-effect-of-pmosnmos-sizing)
6. [Key Takeaways](#6-key-takeaways)

---

## 1. Theory

### 1.1 Why noise margin?
A digital gate must keep interpreting logic levels correctly even when noise is added to its input. **Noise margin** measures how much noise a gate can tolerate before the output logic level becomes wrong.

### 1.2 The four voltage levels

| Symbol | Meaning | Interpretation |
|---|---|---|
| **V<sub>IL</sub>** | Input low voltage | Any input between 0 and V<sub>IL</sub> is treated as logic **0** |
| **V<sub>IH</sub>** | Input high voltage | Any input between V<sub>IH</sub> and V<sub>DD</sub> is treated as logic **1** |
| **V<sub>OL</sub>** | Output low voltage | Any output between 0 and V<sub>OL</sub> is treated as logic **0** |
| **V<sub>OH</sub>** | Output high voltage | Any output between V<sub>OH</sub> and V<sub>DD</sub> is treated as logic **1** |

Inputs between V<sub>IL</sub> and V<sub>IH</sub> fall in the **undefined region**, where the output logic level is not guaranteed.

### 1.3 Ideal vs. real inverter
- **Ideal:** the transfer curve is a step with infinite slope at V<sub>DD</sub>/2, so V<sub>IL</sub> = V<sub>IH</sub> and the noise margins are as large as possible.
- **Real:** the transition has a finite slope. V<sub>IL</sub> and V<sub>IH</sub> are the two points on the VTC where the **slope = −1**.

### 1.4 Noise margin equations

```
NM_H = V_OH − V_IH      (noise margin high)
NM_L = V_IL − V_OL      (noise margin low)
```

### 1.5 What the noise bumps mean
A noise bump on a logic level can end up in one of three regions:
1. **Height between V<sub>OL</sub> and V<sub>IL</sub>:** still read as logic 0.
2. **Height between V<sub>IL</sub> and V<sub>IH</sub>:** undefined, may be read as either level.
3. **Height between V<sub>IH</sub> and V<sub>OH</sub>:** read as logic 1.

![Noise margin summary](images/noise_margin_summary.png)

*Noise margin summary from the lecture: bump (a) is read as logic 0, (b) is undefined, (c) is read as logic 1.*

For a signal to be safely regarded as logic 0 or 1, any noise on it should stay within NM<sub>L</sub> and NM<sub>H</sub> respectively.

### 1.6 Digital vs. analog use of the VTC
- **Digital design:** the slope = −1 points are used to find noise margins.
- **Analog design:** the high-gain region of the VTC is used for amplification.

---

## 2. Design Under Test

Netlist file: `day4_inv_noisemargin_wp1_wn036.spice`

```spice
*Model Description
.param temp=27

*Including sky130 library files
.lib "sky130_fd_pr/models/sky130.lib.spice" tt

*Netlist Description
XM1 out in vdd vdd sky130_fd_pr__pfet_01v8 w=1    l=0.15
XM2 out in 0   0   sky130_fd_pr__nfet_01v8 w=0.36 l=0.15

Cload out 0 50fF

Vdd vdd 0 1.8V
Vin in  0 1.8V

*simulation commands
.op
.dc Vin 0 1.8 0.01

.control
run
setplot dc1
display
.endc
.end
```

| Parameter | Value |
|---|---|
| Technology | SKY130 (tt corner) |
| V<sub>DD</sub> | 1.8 V |
| Temperature | 27 °C |
| PMOS W / L | 1 µm / 0.15 µm |
| NMOS W / L | 0.36 µm / 0.15 µm |
| C<sub>load</sub> | 50 fF |
| DC sweep | V<sub>in</sub> from 0 to 1.8 V, step 10 mV (181 points) |

---

## 3. Simulation Flow

```bash
# 1. Open the netlist
vim day4_inv_noisemargin_wp1_wn036.spice

# 2. Run in ngspice
ngspice day4_inv_noisemargin_wp1_wn036.spice

# 3. Plot the VTC
ngspice 14 -> plot out vs in
```

Then place the cursor on the two points of the curve where the slope is −1 and read off the coordinates, and note the flat top and bottom of the curve for V<sub>OH</sub> and V<sub>OL</sub>.

**Netlist in vim:**

![Netlist](images/vimday4.png)

**ngspice VTC with cursor readings:**

![VTC](images/Noisemargin.png)

---

## 4. Results

Values read from the cursor on the `out` vs `in` plot:

| Parameter | Cursor reading | Value (V) |
|---|---|---|
| V<sub>IL</sub> | x0 | **0.762295** |
| V<sub>OH</sub> | y0 (at V<sub>IL</sub>) | **1.72727** |
| V<sub>IH</sub> | x0 | **0.963115** |
| V<sub>OL</sub> | y0 (at V<sub>IH</sub>) | **0.140909** |

### Noise margins

```
NM_H = V_OH − V_IH = 1.72727 − 0.963115 = 0.764155 V
NM_L = V_IL − V_OL = 0.762295 − 0.140909 = 0.621386 V
```

| Noise margin | Value (V) |
|---|---|
| NM<sub>H</sub> | **0.764155** |
| NM<sub>L</sub> | **0.621386** |

NM<sub>H</sub> is larger than NM<sub>L</sub> here because the PMOS (W = 1 µm) is stronger relative to the NMOS (W = 0.36 µm), which pushes the switching threshold above V<sub>DD</sub>/2 = 0.9 V. The VTC midpoint sits at about 0.9 V in the plot.

---

## 5. Effect of PMOS/NMOS Sizing

The PMOS holds logic 1 on the output capacitance and the NMOS holds logic 0. Sweeping W<sub>p</sub>/L<sub>p</sub> relative to W<sub>n</sub>/L<sub>n</sub> changes both the switching threshold V<sub>m</sub> and the noise margins.

The table below is taken from the instructor's recorded lecture (reference values, not from my own simulation), with W<sub>p</sub>/L<sub>p</sub> = x · W<sub>n</sub>/L<sub>n</sub>:

| W<sub>p</sub>/L<sub>p</sub> | NM<sub>H</sub> (V) | NM<sub>L</sub> (V) | V<sub>m</sub> (V) |
|---|---|---|---|
| 1 × W<sub>n</sub>/L<sub>n</sub> | 0.30 | 0.30 | 0.99 |
| 2 × W<sub>n</sub>/L<sub>n</sub> | 0.35 | 0.30 | 1.20 |
| 3 × W<sub>n</sub>/L<sub>n</sub> | 0.40 | 0.30 | 1.23 |
| 4 × W<sub>n</sub>/L<sub>n</sub> | 0.42 | 0.27 | 1.35 |
| 5 × W<sub>n</sub>/L<sub>n</sub> | 0.42 | 0.27 | 1.40 |

> My own lab run (W<sub>p</sub> = 1 µm, W<sub>n</sub> = 0.36 µm, ratio ≈ 2.8×) gave NM<sub>H</sub> = 0.76 V, NM<sub>L</sub> = 0.62 V and V<sub>m</sub> ≈ 0.9 V in Section 4. These differ from the lecture table, which was presented under the instructor's own setup.

**Trend:** as the PMOS gets wider relative to the NMOS, V<sub>m</sub> moves up, NM<sub>H</sub> improves, and NM<sub>L</sub> stays the same and then drops slightly.

---

## 6. Key Takeaways

- V<sub>IL</sub> and V<sub>IH</sub> are the **slope = −1** points on the VTC.
- NM<sub>H</sub> = V<sub>OH</sub> − V<sub>IH</sub> and NM<sub>L</sub> = V<sub>IL</sub> − V<sub>OL</sub>.
- For W<sub>p</sub> = 1 µm, W<sub>n</sub> = 0.36 µm, L = 0.15 µm: NM<sub>H</sub> ≈ 0.76 V and NM<sub>L</sub> ≈ 0.62 V.
- Inputs between V<sub>IL</sub> and V<sub>IH</sub> are in the undefined region.
- Transistor sizing shifts V<sub>m</sub> and trades NM<sub>H</sub> against NM<sub>L</sub>.

---

**Files:** `day4_inv_noisemargin_wp1_wn036.spice`, `images/vimday4.png`, `images/Noisemargin.png`
