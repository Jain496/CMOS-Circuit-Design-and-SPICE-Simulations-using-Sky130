# CMOS Circuit Design and SPICE Simulations using Sky130

Concepts and simulations from the **CMOS Circuit Design and SPICE Simulation** workshop, built on the open-source **SkyWater SKY130** PDK and **ngspice**.

## Day 1: Basics of NMOS and Intro to SPICE

**Focus:** why SPICE is needed, NMOS device physics, drain current equations, and the first ngspice simulation (Id vs Vds of an NFET).

### Contents
1. [Why do we need SPICE?](#1-why-do-we-need-spice)
2. [Inverter basics and VTC regions](#2-inverter-basics-and-vtc-regions)
3. [NMOS structure and threshold voltage](#3-nmos-structure-and-threshold-voltage)
4. [Drain current equations](#4-drain-current-equations)
5. [Introduction to SPICE](#5-introduction-to-spice)
6. [Lab: NFET Id vs Vds in ngspice](#6-lab-nfet-id-vs-vds-in-ngspice)
7. [Results and observations](#7-results-and-observations)
8. [Tools used](#8-tools-used)

---

### 1. Why do we need SPICE?

- Logic gates are built from NMOS and PMOS transistors in a particular fashion.
- In a buffer tree, every node at the same level drives the same load, with identical buffers at that level. With example values C1 = C2 = C3 = C4 = 25 fF and Cbuf1 = Cbuf2 = 30 fF, the total capacitance at node A is 60 fF and at nodes B and C is 50 fF each.
- Delay depends on the **input slew** and the **output load**, so each cell has a **delay table** (for example, input slew 40 ps with a 60 fF load maps to one specific table entry).
- The source of these delay tables is **SPICE simulation**, which involves characterising the NMOS and PMOS transistors.
- Questions this raises: where does delay actually come from, how accurate are delay models, and how can the results of static timing analysis be verified?

### 2. Inverter basics and VTC regions

- The gates of the NMOS and PMOS are connected together (Vin), and their drains are connected together (Vout), which drives a load capacitance C_L.

![CMOS inverter](images/inverter_cmos.png)

- Plotting the NMOS and PMOS Id-Vout curves for different Vin values (with Vdd = 2 V) shows where the two devices carry the same current, which is the operating point of the inverter:
  - Vin = 0: Vout = 2 V
  - Vin = 0.5: Vout is between 1.5 V and 2 V
  - Vin = 1: Vout is between 0.5 V and 1.5 V
  - Vin = 1.5 and Vin = 2: Vout moves close to 0 V

![NMOS and PMOS Id-Vout curves](images/nmos_pmos_idvds_curves.png)

- Joining these operating points gives the **voltage transfer characteristic (VTC)**. The region of operation of each transistor along the curve is what decides the **delay** of the gate.

![Inverter VTC with regions of operation](images/inverter_vtc.png)

| Vin | PMOS | NMOS |
|---|---|---|
| 0 | Linear | Off |
| about 0.45 | Linear | Saturation |
| about 1 (switching point) | Saturation | Saturation |
| about 1.5 | Saturation | Linear |
| 2 | Off | Linear |

### 3. NMOS structure and threshold voltage

**NMOS** is a 4-terminal device (G, S, D, B) made of a P-substrate, two n+ diffusion regions (source and drain), a gate oxide (SiO2), and a poly-Si gate.

![NMOS structure](images/nmos_structure.png)

**Channel formation (Vgs sweep):**
1. **Vgs = 0:** the source-substrate and substrate-drain junctions (p-n diodes) are off, so the S-D resistance is high.
2. **Small positive Vgs:** positive charge at the gate repels the holes (majority carriers) in the p-substrate, leaving behind negative charge, which forms a **depletion region**.
3. **Vgs = Vt:** the surface inverts to n-type, which is **strong inversion**. The Vgs at which this happens is the **threshold voltage (Vt)**, and a continuous n-channel now connects source and drain.

**Body effect:** with a reverse bias Vsb between source and body, the depletion layer is wider, so a higher Vgs is needed for strong inversion:

![Body effect: Vsb = 0 vs Vsb positive](images/body_effect.png)

$$V_T = V_{T0} + \gamma\left(\sqrt{\lvert -2\phi_F + V_{sb} \rvert} - \sqrt{\lvert -2\phi_F \rvert}\right)$$

| Symbol | Meaning |
|---|---|
| V_T0 | Threshold voltage at Vsb = 0 (a function of the manufacturing process) |
| γ | Body-effect coefficient, γ = √(2qN_Aε_si) / C_ox |
| φ_F | Fermi potential, φ_F = −φ_T · ln(N_A / n_i) |
| ε_si | Permittivity of silicon (relative ≈ 11.7) |
| N_A | Doping concentration of the substrate |
| C_ox | Gate oxide capacitance per unit area, C_ox = ε_ox / t_ox |

### 4. Drain current equations

Current in a MOSFET has two components, **drift** (due to potential difference) and **diffusion** (due to carrier concentration difference). In strong inversion the drift component dominates:

- Id = (velocity of charge carriers) × (available charge)
- Id = −Vn(x) · Qi(x) · W, with Vn(x) = μn · dV/dx
- Induced channel charge: Qi(x) = −Cox · [Vgs − V(x) − Vt]

Here V(x) is the voltage at a point x along the channel, and Vgs − V(x) is the gate-to-channel voltage at that point.

![NMOS channel with V(x) along the channel](images/nmos_channel_linear.png)

Integrating along the channel length L (x = 0 to L) and the channel voltage V (0 to Vds) gives the general result.

**Linear (resistive) region**, for Vds ≤ (Vgs − Vt):

$$I_d = k_n\left[(V_{gs}-V_t)V_{ds} - \frac{V_{ds}^2}{2}\right], \qquad k_n = k_n' \frac{W}{L} = \mu_n C_{ox}\frac{W}{L}$$

**Worked example** (Vgs = 1 V, Vds = 0.05 V, Vt = 0.45 V):

Id = kn [(1 − 0.45)(0.05) − 0.05²/2] = kn [0.0275 − 0.00125] = kn × 0.02625

**Saturation region** (pinch-off, no channel near the drain), when Vds ≥ (Vgs − Vt). Replace Vds with (Vgs − Vt):

![Pinch-off region near the drain](images/nmos_pinchoff.png)

$$I_d = \frac{k_n'}{2}\frac{W}{L}(V_{gs}-V_t)^2$$

With Vt = 0.45 V and Vgs = 1 V, the device moves from linear to saturation as Vds rises past Vgs − Vt:

| Vgs | Vds | Vgs − Vds | vs Vt (0.45 V) | Region |
|---|---|---|---|---|
| 1 | 0.05 | 0.95 | > | Linear |
| 1 | 0.25 | 0.75 | > | Linear |
| 1 | 0.45 | 0.55 | > | Linear |
| 1 | 0.55 | 0.45 | = | Edge of saturation |
| 1 | 0.65 | 0.35 | < | Saturation |
| 1 | 0.95 | 0.05 | < | Saturation |

**Channel length modulation:** the drain current is not perfectly constant in saturation. As Vds increases, the depletion region at the drain grows and the effective channel length shrinks:

$$I_d = \frac{k_n'}{2}\frac{W}{L}(V_{gs}-V_t)^2\,(1 + \lambda V_{ds})$$

where λ is the channel length modulation coefficient.

> V_T0, γ, k_n' and λ are **technology constants**. They are provided by the SPICE model parameters and do not need to be derived.

### 5. Introduction to SPICE

**Flow:** SPICE model parameters + SPICE netlist → SPICE software → simulated curves (Id vs Vds for different Vgs).

**Netlist syntax**

- MOSFET: `M<name> <drain> <gate> <source> <substrate> <model name> W=<width> L=<length>`
- The netlist describes the device connections, the resistor R1 (55 Ω) in series with the gate input, and the variable supplies Vin and Vdd.
- The model file holds the technology's `.MODEL` parameters (VTH0, U0, GAMMA, TOX, and so on), packaged in a file and pulled into the netlist with `.LIB`.

### 6. Lab: NFET Id vs Vds in ngspice

**Setup**

```bash
git clone https://github.com/kunalg123/sky130CircuitDesignWorkshop.git
cd sky130CircuitDesignWorkshop/design
ls                      # sky130_fd_pr/ library folder and netlists
ls sky130_fd_pr/models  # sky130.lib.spice, corner files, etc.
```

**Netlist** (NFET with W = 5, L = 2), saved in the `design` folder as a `.spice` file:

```spice
*Model Description
.param temp=27

*Including sky130 library files
.lib "sky130_fd_pr/models/sky130.lib.spice" tt

*Netlist Description
XM1 Vdd n1 0 0 sky130_fd_pr__nfet_01v8 w=5 l=2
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

![Netlist in vim](images/day1.png)

**Netlist walkthrough**

| Line | Meaning |
|---|---|
| `.lib ... tt` | Loads the SKY130 models at the **typical (tt)** process corner |
| `XM1 Vdd n1 0 0 ...nfet_01v8 w=5 l=2` | NFET with drain = Vdd, gate = n1, source = body = ground |
| `R1 n1 in 55` | 55 Ω resistor between the input source and the gate |
| `Vdd`, `Vin` | DC sources, 1.8 V by default |
| `.dc Vdd 0 1.8 0.1 Vin 0 1.8 0.2` | Sweeps Vdd (Vds) from 0 to 1.8 V in 0.1 V steps for each Vin (Vgs) from 0 to 1.8 V in 0.2 V steps |

**Process corners in the library**

`sky130.lib.spice` defines the corners **tt** (typical), **sf** (slow-fast), **ff** (fast-fast) and **ss** (slow-slow), among others. Changing `tt` in the `.lib` line switches the corner used for the simulation.

![SKY130 library corners](images/library.png)

**Model binning and corner parameters**

The device model for `nfet_01v8` is split into **bins** by geometry. Each bin covers a particular W and L (for example Bin 021 is W = 5.0, L = 4.0 and Bin 022 is W = 5.0, L = 8.0), and carries its own set of parameter offsets for that corner, such as `vth0_diff`, `u0_diff`, `nfactor_diff` and `a0_diff`. The simulator uses the bin whose W and L range matches the transistor in the netlist, so changing W or L in the netlist changes which parameter set is used.

![nfet_01v8 corner parameters by bin](images/corner.png)

**Run the simulation**

```bash
ngspice <your_netlist_file>.spice
```

Then, at the `ngspice` prompt:

```
ngspice 1 -> plot -vdd#branch
```

Left-click on the graph to read values at the cursor, which are printed in the terminal.

### 7. Results and observations

![ngspice Id vs Vds plot](images/ngspice.png)

- The plot shows **Id (in µA) vs Vds** for each Vgs step. The current is read as `-vdd#branch` because ngspice measures current flowing into the positive terminal of the source.
- Each curve has a **linear region** at low Vds, followed by a **saturation region** where the current flattens out.
- Higher Vgs gives higher Id: the top curve (Vgs = 1.8 V) saturates at roughly 380 µA. The lowest curves, at or below Vt, carry almost no current (cutoff).
- The saturation curves are **not perfectly flat**. A cursor reading in saturation (x0 = 0.9369 V, y0 = 194 µA; x1 = 0.9234 V, y1 = 192 µA) gives a slope of about 1.48e-4 A/V, which is the output conductance caused by **channel length modulation** (λ).
- Zooming into a narrow Vds window (1.63 V to 1.78 V) for Vin = 0.6 V, which is close to the threshold, shows only a very small, flat current of about 1.5 µA (the remaining low-Vin traces sit at about 0 µA). The device is essentially in the cutoff region, so almost no current flows.

![Id vs Vds zoomed in for Vin = 0.6 V](images/0_6.png)

### 8. Tools used

| Tool | Purpose |
|---|---|
| ngspice-45.2 | Circuit simulation |
| SkyWater SKY130 PDK (`sky130_fd_pr`) | Device models (`nfet_01v8`, `pfet_01v8`) |
| vim | Netlist editing |
| git | Cloning the workshop repository |
| WSL (Ubuntu on Windows) | Working environment |

---

### Reference

Workshop repository: <https://github.com/kunalg123/sky130CircuitDesignWorkshop>
