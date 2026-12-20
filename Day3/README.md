# Day 3 – CMOS Inverter: SPICE Deck, Static Behaviour & Dynamic Behaviour (SKY130)

Simulations and learnings from Day 3 of the *CMOS Circuit Design and SPICE Simulations using Sky130* workshop.
Today I learned how a SPICE deck is structured, then used **ngspice** with the **SKY130 (1.8 V)** models to study a CMOS inverter in two ways:

1. **Static behaviour** – DC sweep → Voltage Transfer Characteristic (VTC) and switching threshold `Vm`
2. **Dynamic behaviour** – Transient analysis → rise delay and fall delay

> **Two setups are used in this README.**
> - **Class reference example:** TSMC 0.25 µm models, `Vdd = 2.5 V`, `Cload = 10 fF`, `W/L = 0.375/0.25`. Used for the `Vm` comparison (Section 2.3) and the Wp/Wn sweep (Section 5).
> - **My own simulation:** SKY130, `Vdd = 1.8 V`, `Wp = 0.84 µm`, `Wn = 0.36 µm`, `L = 0.15 µm`, `Cload = 50 fF`. Used for Sections 2.1–2.2 and 4.

---

## Table of Contents

1. [SPICE deck basics](#1-spice-deck-basics)
2. [Static behaviour: VTC and switching threshold](#2-static-behaviour-vtc-and-switching-threshold)
3. [Sizing for a chosen switching threshold](#3-sizing-for-a-chosen-switching-threshold)
4. [Dynamic behaviour: transient simulation](#4-dynamic-behaviour-transient-simulation)
5. [Effect of the Wp/Lp : Wn/Ln ratio](#5-effect-of-the-wplp--wnln-ratio)
6. [Key takeaways](#6-key-takeaways)
7. [How to run](#7-how-to-run)

---

## 1. SPICE deck basics

A SPICE deck has to describe three things:

| Part | What it contains |
|---|---|
| **Component connectivity** | Which terminals connect to which nodes |
| **Component values** | W, L of the MOSFETs, Cload, supply and input sources |
| **Simulation commands & model files** | Analysis type (`.op`, `.dc`, `.tran`), and the `.lib` for the device models |

### Steps to write a deck

1. Fix the component values. For a CMOS inverter the PMOS should ideally be **2–3× wider** than the NMOS (holes are slower than electrons).
2. Identify the nodes – every connection point between components.
3. Name the nodes (`in`, `out`, `vdd`, `0`).
4. Write the netlist, source definitions, simulation commands and model include.

### Netlist syntax (MOSFET)

```
M<name>  <drain>  <gate>  <source>  <substrate>  <model>  W=<> L=<>
```

For the inverter: `XM1 out in vdd vdd ...` (PMOS: drain = out, gate = in, source = body = vdd) and `XM2 out in 0 0 ...` (NMOS: drain = out, gate = in, source = body = gnd).

### Circuit used in class (0.25 µm example)

![Inverter schematic](images/ref_schematic_025um.png)

Both M1 (PMOS) and M2 (NMOS) are 0.375 µ/0.25 µ, `Vdd = Vin = 2.5 V`, `Cload = 10 fF`, simulated with `.dc Vin 0 2.5 0.05`. The simulations below repeat the same circuit on **SKY130 at 1.8 V**.

---

## 2. Static behaviour: VTC and switching threshold

### 2.1 Netlist – `day3_inv_vtc_Wp084_Wn036.spice`

![VTC netlist](images/vtc_netlist_vim.png)

```spice
*Model Description
.param temp=27

*Including sky130 library files
.lib "sky130_fd_pr/models/sky130.lib.spice" tt

*Netlist Description
XM1 out in vdd vdd sky130_fd_pr__pfet_01v8 w=0.84 l=0.15
XM2 out in 0 0 sky130_fd_pr__nfet_01v8 w=0.36 l=0.15

Cload out 0 50fF

Vdd vdd 0 1.8V
Vin in 0 1.8V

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
| PMOS (Wp / Lp) | 0.84 µm / 0.15 µm |
| NMOS (Wn / Ln) | 0.36 µm / 0.15 µm |
| Wp/Wn | ≈ 2.33 |
| Cload | 50 fF |
| Vdd | 1.8 V |
| Corner / Temp | `tt` / 27 °C |

### 2.2 Run in ngspice

```
ngspice day3_inv_vtc_Wp084_Wn036.spice
ngspice> plot out vs in
```

![VTC](images/vtc_ngspice.png)

### 2.3 Switching threshold `Vm`

`Vm` is the point on the VTC where **Vin = Vout**. At this point both transistors are in **saturation**, so the NMOS current and the PMOS current are equal in magnitude and opposite in direction:

```
I_dsp = - I_dsn
```

Values of `Vm`:

| Setup | Sizing | Vm |
|---|---|---|
| 0.25 µm, Vdd = 2.5 V | Wn = Wp = 0.375 µm (equal widths) | **0.98 V** |
| 0.25 µm, Vdd = 2.5 V | Wn = 0.375 µm, Wp = 0.9375 µm | **≈ 1.2 V** |
| SKY130, Vdd = 1.8 V | Wp = 0.84 µm, Wn = 0.36 µm (this simulation, cursor on VTC) | **0.8769 V** |

Class example VTCs (0.25 µm, 2.5 V):

| Equal widths (Wn = Wp = 0.375) | Wp = 0.9375, Wn = 0.375 |
|---|---|
| ![VTC equal widths](images/vtc_025um_wn_eq_wp.png) | ![VTC wide PMOS](images/vtc_025um_wp09375.png) |

A wider PMOS pushes `Vm` up. For SKY130 the 0.84/0.36 sizing puts `Vm` close to `Vdd/2 = 0.9 V`.

### 2.4 Derivation of Vm (velocity-saturated model)

With `Vgsn = Vm`, `Vgsp = Vm − Vdd`, and ignoring channel-length modulation (λ = 0):

```
I_dsn = Kn · [ (Vm − Vtn) · Vdsatn − Vdsatn² / 2 ]
I_dsp = Kp · [ (Vm − Vdd − Vtp) · Vdsatp − Vdsatp² / 2 ]

Kn = (Wn/Ln) · kn'        Kp = (Wp/Lp) · kp'
```

Setting `I_dsn + I_dsp = 0` and solving for `Vm` gives (when Vdsat is small compared to the overdrive):

```
        R · Vdd                    (Wp/Lp) · kp' · Vdsatp
Vm = ───────────          R = ──────────────────────────
       1 + R                     (Wn/Ln) · kn' · Vdsatn
```

So `Vm` is set by `R`, the ratio of PMOS drive strength to NMOS drive strength. **Larger PMOS → larger R → Vm moves up towards Vdd.**

---

## 3. Sizing for a chosen switching threshold

**Question:** *If we want no split, i.e. `Vm` exactly at half the supply (Vm = Vdd/2; Vm = 1.25 V for the 2.5 V class example), what should the W/L of the PMOS and NMOS be?*

Equate the two saturation currents at `Vm = Vdd/2`:

```
Kn · [ (Vm − Vtn)·Vdsatn − Vdsatn²/2 ] = − Kp · [ (Vm − Vdd − Vtp)·Vdsatp − Vdsatp²/2 ]
```

Rearranging for the ratio:

```
 (Wp/Lp)        kn' · Vdsatn · [ (Vm − Vtn) − Vdsatn/2 ]
─────────  =  ─────────────────────────────────────────────────
 (Wn/Ln)       kp' · Vdsatp · [ Vdd − Vm + Vtp + Vdsatp/2 ]      (Vtp taken as negative)
```

This gives the required PMOS : NMOS size ratio for a desired `Vm`.

---

## 4. Dynamic behaviour: transient simulation

For dynamic behaviour the input is a **pulse** and the analysis is **transient** (`.tran`).

### 4.1 Netlist – `day3_inv_tran_Wp084_Wn036.spice`

![Transient netlist](images/tran_netlist_vim.png)

```spice
*Model Description
.param temp=27

*Including sky130 library files
.lib "sky130_fd_pr/models/sky130.lib.spice" tt

*Netlist Description
XM1 out in vdd vdd sky130_fd_pr__pfet_01v8 w=0.84 l=0.15
XM2 out in 0 0 sky130_fd_pr__nfet_01v8 w=0.36 l=0.15

Cload out 0 50fF

Vdd vdd 0 1.8V
Vin in 0 PULSE(0V 1.8V 0 0.1ns 0.1ns 2ns 4ns)

*simulation commands
.tran 1n 10n

.control
run
.endc

.end
```

`PULSE(V1 V2 Tdelay Trise Tfall Ton Period)` → 0 V to 1.8 V, no delay, 0.1 ns rise/fall, 2 ns on-time, 4 ns period.

### 4.2 Run in ngspice

```
ngspice day3_inv_tran_Wp084_Wn036.spice
ngspice> plot out vs time in
```

![Transient result](images/tran_ngspice.png)

### 4.3 Measuring the delays

Delays are measured between the **50 % points (0.9 V)** of input and output, using the cursor in the ngspice plot window (`x0`, `y0` printed in the terminal).

| Edge | Input crosses 0.9 V | Output crosses 0.9 V | Delay |
|---|---|---|---|
| **Rise delay** (output rises) | 2.145 ns (Vin falling) | 2.480 ns | 2.480 − 2.145 = **0.335 ns** |
| **Fall delay** (output falls) | 4.049 ns (Vin rising) | 4.333 ns | 4.333 − 4.049 = **0.284 ns** |

For `Wp/Wn ≈ 2.33` the two delays are close to each other (0.335 ns vs 0.284 ns), as expected when the PMOS is sized up to compensate for its lower mobility.

---

## 5. Effect of the Wp/Lp : Wn/Ln ratio

Class example (0.25 µm models, Vdd = 2.5 V, Cload = 10 fF). I swept the PMOS size relative to the NMOS and noted `Vm` and the two delays. Increasing the PMOS width shifts the transfer characteristic to the **right** (higher Vm) and gives the PMOS more current to charge the load, so the **rise delay drops** while the **fall delay rises slightly** (the PMOS adds more capacitance for the NMOS to discharge).

![Sweep table](images/sweep_table_slide.png)

| Wp/Lp relative to Wn/Ln | Rise delay (ps) | Fall delay (ps) | Vm (V) |
|---|---|---|---|
| 1× (equal) | 148 | 71 | 0.99 |
| 2× | 80 | 76 | 1.2 |
| 3× | 57 | 80 | 1.25 |
| 4× | 45 | 84 | 1.35 |
| 5× | 37 | 88 | 1.4 |

VTCs with the `Vin = Vout` line used to read `Vm`:

| 3× (Vm = 1.25 V) | 4× (Vm = 1.35 V) | 5× (Vm = 1.4 V) |
|---|---|---|
| ![3x](images/vtc_025um_3x.png) | ![4x](images/vtc_025um_4x.png) | ![5x](images/vtc_025um_5x.png) |

Trend to notice: rise delay falls and fall delay rises as the PMOS gets bigger. The two become approximately equal at **Wp/Lp = 2 · Wn/Ln**, while `Vm` reaches `Vdd/2 = 1.25 V` at **3×**.

### Which ratio to use where

- At **Wp/Lp = 2 · Wn/Ln**: rise delay ≈ fall delay (80 ps vs 76 ps). This balanced rise/fall behaviour is the typical characteristic wanted from a **clock inverter / buffer**.
- Ratios like **Wn/Ln, 3·Wn/Ln, 4·Wn/Ln** (regular inverters/buffers) are preferred in the **data path**, where the extra area of a balanced cell is not needed.

---

## 6. Key takeaways

- A SPICE deck = connectivity + component values + simulation commands + model library.
- `Vm` (Vin = Vout) is the point where both MOSFETs are in saturation; `Vm = R·Vdd / (1 + R)`.
- `R` depends on `(W/L)·k'·Vdsat` of each device, so **the PMOS : NMOS ratio sets `Vm`**.
- A bigger PMOS shifts the VTC right and speeds up the rising output, at the cost of a slower falling output.
- Rise ≈ fall delay is reached at Wp/Lp = 2 · Wn/Ln – ideal for clock buffers.

---

## 7. How to run

```bash
# Static: VTC
ngspice day3_inv_vtc_Wp084_Wn036.spice
ngspice 1 -> plot out vs in

# Dynamic: transient
ngspice day3_inv_tran_Wp084_Wn036.spice
ngspice 1 -> plot out vs time in
```

Tools: `ngspice-45.2`, SKY130 models (`sky130_fd_pr`), `vim` for editing.
