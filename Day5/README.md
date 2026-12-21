# Day 5: CMOS Inverter Robustness – Power Supply and Device Variation

Day 5 checks whether a CMOS inverter still behaves well when (1) the supply voltage is scaled down and (2) fabrication makes the devices differ from their intended dimensions.

**Tools:** ngspice, SKY130 PDK (`tt` corner, 27 °C)

---

## 1. Power Supply Scaling

### 1.1 Lecture example (0.25 µm model)

The theory example keeps Wp = 0.9375 µm, Wn = 0.375 µm, L = 0.25 µm and Cload = 10 fF, and steps Vdd from 2.5 V down to 0.5 V in 0.5 V steps.

### 1.2 SKY130 simulation

File: `day5_inv_supplyvariation_Wp1_Wn036.spice`

```spice
*Model Description
.param temp=27


*Including sky130 library files
.lib "sky130_fd_pr/models/sky130.lib.spice" tt


*Netlist Description


XM1 out in vdd vdd sky130_fd_pr__pfet_01v8 w=1 l=0.15
XM2 out in 0 0 sky130_fd_pr__nfet_01v8 w=0.36 l=0.15


Cload out 0 50fF

Vdd vdd 0 1.8V
Vin in 0 1.8V

.control

let powersupply = 1.8
alter Vdd = powersupply
	let voltagesupplyvariation = 0
	dowhile voltagesupplyvariation < 6
	dc Vin 0 1.8 0.01
	let powersupply = powersupply - 0.2
	alter Vdd = powersupply
	let voltagesupplyvariation = voltagesupplyvariation + 1
      end
 
plot dc1.out vs in dc2.out vs in dc3.out vs in dc4.out vs in dc5.out vs in dc6.out vs in xlabel "input voltage(V)" ylabel "output voltage(V)" title "Inveter dc characteristics as a function of supply voltage"

.endc

.end
```

![Supply variation netlist](images/day5.png)

![VTC for supply voltages from 1.8 V to 0.8 V](images/ngspice_day5.png)

The six curves correspond to Vdd = 1.8, 1.6, 1.4, 1.2, 1.0 and 0.8 V. The inverter still switches correctly at every supply, and the switching point moves left as Vdd drops.

### 1.3 Gain

Gain = |ΔVout / ΔVin|, measured across the transition region.

At Vdd = 1.8 V:

| Point | Vin (V) | Vout (V) |
|---|---|---|
| 1 | 0.752688 | 1.73542 |
| 2 | 0.984946 | 0.1 |

**Gain = |(0.1 − 1.73542) / (0.984946 − 0.752688)| ≈ 7.04**

In the lecture's 0.25 µm example, gain rises from 7.38 at 2.5 V to 11.53 at 0.5 V, about a 56% improvement.

### 1.4 Advantages and disadvantages of a lower supply

**Advantages**
- Higher gain.
- Much lower switching energy, since E = ½CV². Going from 2.5 V to 0.5 V saves about 96% for the same load. In the SKY130 sweep, going from 1.8 V to 0.8 V saves about 80% (81 fJ to 16 fJ with 50 fF).

**Disadvantage**
- Slower switching. The transistors have less drive, so the load capacitor takes longer to charge and discharge. At very low supply it may not reach the full level in the available time.

| Vdd (lecture example) | Rise delay | Fall delay |
|---|---|---|
| 2.5 V | 66 ps | 78 ps |
| 1 V | 220 ps | 165 ps |

---

## 2. Device Variation

### 2.1 Sources of variation

**Etching process.** Etching defines the poly gate and diffusion shapes. The fabricated edges are not perfectly straight, so the actual W and L differ from the mask values. In an inverter chain, this affects each inverter's drain current and delay.

![Inverter symbol, schematic and layout](images/etching_layout.png)

**Oxide thickness.** Ideally the gate oxide has the same thickness across the channel. In a real oxidation process it varies, which changes Cox.

![Gate oxide thickness, ideal and real](images/oxide_thickness.png)

*The right-hand sketch shows the real (uneven) oxide, although the slide labels both as ideal.*

Both affect the drain current:

```
Id = µ · Cox · (W/L) · [(Vgs − Vt)·Vds − Vds²/2]
```

### 2.2 Extreme sizing cases (lecture)

| Case | Wp | Wn | Effect |
|---|---|---|---|
| Strong PMOS, weak NMOS | 1.875 µm | 0.375 µm | Low PMOS resistance, high NMOS resistance |
| Weak PMOS, strong NMOS | 0.375 µm | 1.875 µm | High PMOS resistance, low NMOS resistance |

![Strong and weak device sizing cases](images/strong_weak_sizing.png)

![Lecture VTC curves showing shift in Vm and noise margin variation](images/vtc_sizing_variation.png)

Even at these extremes, the switching threshold shifts but the variation in noise margins (NMH, NML) is small, and the gate still works as an inverter.

### 2.3 SKY130 simulation: strong PMOS, weak NMOS

File: `day5_inv_devicevariation_wp7_wn042.spice`

```spice
*Model Description
.param temp=27


*Including sky130 library files
.lib "sky130_fd_pr/models/sky130.lib.spice" tt


*Netlist Description


XM1 out in vdd vdd sky130_fd_pr__pfet_01v8 w=7 l=0.15
XM2 out in 0 0 sky130_fd_pr__nfet_01v8 w=0.42 l=0.15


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

![Device variation netlist](images/vimday5_2.png)

Run it and plot:

```
ngspice day5_inv_devicevariation_wp7_wn042.spice
plot out vs in
```

![VTC with Wp = 7, Wn = 0.42](images/ngspice_day5_2.png)

### 2.4 Switching threshold (Vm)

Vm is the point where Vin = Vout. Clicking on the curve there gives:

![Vm measurement in ngspice](images/vm_day5.png)

**Vm ≈ 0.988 V** (x0 = 0.987387, y0 = 0.9876)

The stronger PMOS pulls Vm above Vdd/2 (0.9 V). The shift is modest even though Wp is about 16.7 times Wn.

---

## Key Takeaways

- The inverter keeps working as Vdd is scaled from 1.8 V to 0.8 V.
- Lower supply saves energy and can raise gain, but costs speed.
- Etching and oxide thickness variations change drain current.
- Large sizing imbalance shifts Vm, but the inverter's logic behaviour stays intact, which shows the robustness of static CMOS.
