# EXPERIMENT NO. 6 – CHARACTERISTICS OF LVDT

| **Name:** | Daniel S | **Reg. No.:** | 26003789 |
|---|---|---|---|
| **Date:** | 01-12-2026 | **Batch / Section:** | 19EE305 |

---

## AIM

To measure the output voltage with respect to the displacement of the core of an LVDT (in both positive and negative directions) using the Virtual Lab, and to find the graphical relationship between the two.

## APPARATUS REQUIRED

| S. No. | Apparatus | Quantity |
|:---:|:---:|:---:|
| 1 | LVDT kit | 1 |
| 2 | Multimeter | 1 |
| 3 | Virtual Lab – LVDT experiment | 1 |

## THEORY

The Linear Variable Differential Transformer (LVDT) is a mutual-inductance type transformer with variable coupling between one primary coil and two secondary coils. Its operation is similar to that of an E-pick-off, except that the reluctance of the magnetic path is mostly due to the air path.

The primary coil is uniformly wound over a certain length of the transducer, and two identical secondary coils are wound symmetrically on either side of the primary. A soft-iron core (armature) is free to move inside the coils in either direction from the null (centre) position.

When the primary is excited by an AC supply, EMFs are induced in both secondaries. The secondaries are connected in series opposition, so that when the core is at the null position the induced EMFs are equal and the resultant output voltage is zero. When the core is displaced in either direction from the null position, the induced EMF of one secondary increases and that of the other decreases, giving an output voltage proportional to the displacement. The phase of the output tells the direction of movement (positive or negative).

In practice, a small residual voltage is observed at the null position due to capacitive coupling between the primary and secondary windings. The output-versus-displacement characteristic is linear only over a limited range of displacement.

## PROCEDURE (VIRTUAL LAB)

1. Open the LVDT experiment in the Virtual Lab.
2. Set the input (excitation) voltage and frequency to the given values and keep them fixed throughout the experiment.
3. Keep the core at the null (zero) position and note the output (residual) voltage.
4. Move the core in the positive direction in equal steps (e.g. 1 mm) up to the maximum displacement, and note the output voltage for each step.
5. Bring the core back to the null position.
6. Move the core in the negative direction in equal steps up to the maximum displacement, and note the output voltage for each step.
7. Tabulate the readings and plot the graph of displacement (x-axis) versus output voltage (y-axis) for both directions.

## PRECAUTIONS

1. The output voltage readings should be noted carefully.
2. The input voltage and frequency must be kept constant throughout the experiment.
3. The core displacement should not exceed the maximum range of the LVDT.
4. Always start each set of readings from the null position.

## CIRCUIT DIAGRAM

![LVDT – construction and circuit diagram](images/fig1_lvdt_circuit.png)

**Figure 1:** LVDT – construction and circuit diagram

## SIMULATION USING VIRTUAL LAB

Screenshots from the Virtual Lab showing the input voltage (`5 Vrms`) and frequency (`1000 Hz`) setting, the core position, the output voltage waveform (showing phase relationship), and the displacement–voltage response.

### A. Positive displacement of core

![Virtual Lab – positive displacement of core](images/fig2_vlab_positive.png)

**Figure 2:** Virtual Lab – positive displacement of core (`x = +5 mm`, output in phase with input)

### B. Negative displacement of core

![Virtual Lab – negative displacement of core](images/fig3_vlab_negative.png)

**Figure 3:** Virtual Lab – negative displacement of core (`x = -5 mm`, output 180° out of phase with input)

## OBSERVATION TABLE

**Input voltage Vin = 5 V      Frequency f = 1000 Hz      Null voltage = 0.0000 V**

### A. Positive displacement of core

| S. No. | Displacement x (mm) | Output voltage Vo (V) |
|:---:|:---:|:---:|
| 1 | +1 | 0.0087 |
| 2 | +2 | 0.0174 |
| 3 | +3 | 0.0259 |
| 4 | +4 | 0.0342 |
| 5 | +5 | 0.0423 |
| 6 | +6 | 0.0501 |
| 7 | +7 | 0.0574 |
| 8 | +8 | 0.0643 |
| 9 | +9 | 0.0707 |
| 10 | +10 | 0.0764 |

### B. Negative displacement of core

| S. No. | Displacement x (mm) | Output voltage Vo (V) |
|:---:|:---:|:---:|
| 1 | -1 | 0.0087 |
| 2 | -2 | 0.0174 |
| 3 | -3 | 0.0259 |
| 4 | -4 | 0.0342 |
| 5 | -5 | 0.0423 |
| 6 | -6 | 0.0501 |
| 7 | -7 | 0.0574 |
| 8 | -8 | 0.0643 |
| 9 | -9 | 0.0707 |
| 10 | -10 | 0.0764 |

*(Note: For negative displacement, the magnitude of Vo increases symmetrically while its phase shifts by 180° relative to the excitation voltage.)*

## FORMULA

- **Sensitivity S = ΔVo / Δx (V/mm)**

ΔVo – change in output voltage; Δx – corresponding change in core displacement.

**Sample Calculation (linear region, x = 1 mm to 5 mm):**

- ΔVo = 0.0423 − 0.0087 = 0.0336 V
- Δx = 5 − 1 = 4 mm
- **Sensitivity S = 0.0336 / 4 = 0.0084 V/mm (8.40 mV/mm)**

## MODEL GRAPH

### Displacement vs output voltage (positive and negative directions)

![LVDT characteristics – displacement vs output voltage](images/fig4_lvdt_characteristics.png)

**Figure 4:** LVDT characteristics

## RESULT

Thus, the characteristics of the LVDT were obtained using the Virtual Lab. The output voltage varies linearly with the displacement of the core in both positive and negative directions over a limited range (with a sensitivity of approximately 0.0084 V/mm in the linear region), with a zero/minimal residual voltage at the null position and a 180° phase reversal when the core crosses the null position.
