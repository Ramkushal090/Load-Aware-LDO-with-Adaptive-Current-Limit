# Load-Aware LDO with Adaptive Current Limit

A 0.8 V low-dropout regulator (LDO) in Cadence's generic 45 nm process (gpdk045). Its short-circuit current limit follows the load instead of staying at one fixed value.

With a 100 µA load, the adaptive limit cuts pass-transistor power during an output short by **65%** compared with a fixed 30 mA limit (8.2 mW instead of 23.2 mW).

![Architecture](figures/arch_module.png)

## Contents

- [Motivation](#motivation)
- [How the adaptive limit works](#how-the-adaptive-limit-works)
- [Specifications and results](#specifications-and-results)
- [Circuit design](#circuit-design)
- [Repository structure](#repository-structure)
- [Running the simulations](#running-the-simulations)
- [Analysing the results](#analysing-the-results)
- [Limitations](#limitations)
- [Future work](#future-work)
- [Team](#team)
- [References](#references)

## Motivation

When an LDO's output is shorted, its feedback loop sees a low output and turns the pass transistor fully on. The resulting current can overheat the device and pull down the shared supply, so LDOs need a current limiter.

A conventional limiter has one fixed trip level, which must sit above the largest normal load. Here that means a 30 mA trip for a 20 mA maximum load. At light load, this allows far more current into a short than the circuit ever needs.

This design tracks the average load current and moves the limit to match.

## How the adaptive limit works

```
Trip level  = 1.2 × I_avg + 10 mA    (kept between 10 mA and 30 mA)
Clamp level = 0.7 × trip level
```

`I_avg` is the load current averaged with a 10 µs time constant.

| State | What happens |
|---|---|
| **Normal** | The error amplifier controls the output. The trip level follows the average load. |
| **Fault** | The current crosses the trip level. The limit drops to the clamp level, the limiter pulls the pass gate up, and `I_avg` is frozen. |
| **Recovery** | The output rises above 97% of 0.8 V. The fault clears and the limit ramps back over 20 µs. |

The trip, clamp and 97% recovery scheme is based on Hsieh et al. [1]. The load-following trip level is this project's addition.

The limiter has two parts:

- **Sensing (transistor level):** a 1 µm sense PMOS shares the gate and source of the 400 µm pass PMOS and carries about 1/410 of its current.
- **Decision logic (behavioural):** a Verilog-A block handles averaging, trip, clamp and recovery. A `MODE` variable selects the fixed or adaptive limit, so both are tested on the same circuit.

## Specifications and results

All results are simulated at the typical corner and 27 °C.

### Regulator

Simulated on `ldo_real`, without the limiter attached. VIN is 1.1 V unless noted.

| Parameter | Target | Result |
|---|---|---|
| Input voltage | 1.0–1.21 V | 1.0–1.21 V |
| Output voltage | 0.8 V | 0.8003–0.8014 V |
| Load current | 100 µA – 20 mA | 100 µA – 20 mA |
| Phase margin | ≥ 45° | 57.6° worst case (1 mA load) |
| Load regulation (100 µA → 20 mA) | ≤ 5 mV | 1.03 mV |
| Line regulation (20 mA) | ≤ 10 mV/V | 0.85 mV/V |
| Dropout (20 mA) | ≤ 150 mV | 88 mV |
| PSRR at 1 kHz / 100 kHz (20 mA) | ≥ 40 / 20 dB | 68.0 / 67.6 dB |
| Load step, 100 µA ↔ 10 mA | ≤ 40 mV | 2.0 mV dip, 1.1 mV rise |

![Loop gain and phase](figures/ldo_stb_loads.png)

### Current limiter: fixed vs adaptive

The output is shorted through 0.1 Ω from 100 µs to 300 µs.

| Load | Mode | Trip level | Current in short | Pass power | Recovery time |
|---|---|---|---|---|---|
| 100 µA | Fixed | 30 mA | 21.2 mA | 23.2 mW | 38 µs |
| 100 µA | **Adaptive** | 10.1 mA | **7.5 mA** | **8.2 mW** | 108 µs |
| 5 mA | Fixed | 30 mA | 21.2 mA | 23.2 mW | 49 µs |
| 5 mA | **Adaptive** | 15.9 mA | **11.5 mA** | **12.7 mW** | 123 µs |
| 20 mA | Fixed | 30 mA | 21.2 mA | 23.3 mW | 738 µs |
| 20 mA | Adaptive | 30 mA | 21.2 mA | 23.3 mW | 738 µs |

![Short-circuit test](figures/lim_short.png)

- **Power saving during a short:** 65% at 100 µA and 45% at 5 mA. There is no change at 20 mA, where the adaptive limit reaches its 30 mA ceiling.
- **Trip time:** about 0.2 µs.
- **Clamp error:** +0.8% to +5.8% (target ±10%).
- **DC limit in fixed mode:** 29.8 mA (target 30 mA).
- **False trips:** none in either mode for a 100 µA → 8.1 mA load step.

**Trade-off:** the adaptive limit recovers more slowly at light load, because less current is available to recharge the 1 µF output capacitor.

## Circuit design

| Block | Cell | Description |
|---|---|---|
| Pass transistor | – | PMOS, 400 µm / 45 nm (10 µm × 40) |
| Error amplifier | `error_amp` | Two-stage, PMOS input, 52–56 dB gain, 18–20 µA |
| Bias generator | `bias_gen` | 1 µA reference distributed by current mirrors |
| Gate buffer | `gate_buffer` | Current-mirror buffer, about 1:1000 to the pass device |
| Stability network | – | 47 kΩ + 3.3 pF from the amplifier output to ground |
| Feedback divider | – | 80 kΩ + 80 kΩ, compared with a 0.4 V reference |
| Output capacitor | – | 1 µF with 50 mΩ ESR |
| Sense transistor | – | PMOS, 1 µm / 45 nm |
| Limiter logic | `ldo_limiter` | Verilog-A |

### Main design decisions

- **PMOS input pair:** the NMOS threshold is about 0.61 V, too high for 0.4 V inputs.
- **Two long-channel gain stages:** a single stage cannot reach the required 50 dB in this process.
- **Current-mirror buffer:** a source follower shifts the gate voltage too far for a 1 V supply.
- **RC network at the amplifier output:** the first transistor-level version had 37.5° of phase margin at 20 mA. With the network, the worst case across all loads is 57.6°.

<details>
<summary><b>Transistor sizes</b></summary>

| Block | Device | Type | W / L | Multiplier |
|---|---|---|---|---|
| Pass | PM0 | pmos1v | 10 µm / 45 nm | 40 |
| Sense | MS | pmos1v | 1 µm / 45 nm | 1 |
| Error amp | M1, M2 | pmos1v | 2.5 µm / 720 nm | 1 |
| Error amp | M3, M4 | nmos1v | 430 nm / 720 nm | 2 |
| Error amp | M5 | pmos1v | 450 nm / 1 µm | 8 |
| Error amp | M6 | nmos1v | 430 nm / 720 nm | 5 |
| Error amp | M7 | pmos1v | 450 nm / 1 µm | 10 |
| Bias | MB1, MB2 | nmos1v | 600 nm / 1 µm | 1 |
| Bias | MB3 | pmos1v | 450 nm / 1 µm | 1 |
| Buffer | MD | pmos1v | 400 nm / 45 nm | 1 |
| Buffer | MN | nmos1v | 2 µm / 90 nm | 1 |

</details>

<details>
<summary><b>Schematics</b></summary>

**Error amplifier**
![Error amplifier](figures/rpt_error_amp.png)

**Bias generator**
![Bias generator](figures/rpt_bias_gen.png)

**Gate buffer**
![Gate buffer](figures/rpt_gate_buffer.png)

**Complete LDO**
![Complete LDO](figures/rpt_ldo_real.png)

**LDO with current limiter**
![LDO with limiter](figures/rpt_ldo_lim.png)

</details>

## Repository structure

```
.
├── ocn/                      OCEAN simulation scripts
│   ├── char_mos.ocn          Transistor characterisation
│   ├── char_long.ocn         Long-channel characterisation
│   ├── pass_pmos.ocn         Pass transistor width sweep
│   ├── ldo_behav.ocn         Behavioural LDO
│   ├── ldo_stb.ocn           Behavioural LDO stability
│   ├── ldo_stb2.ocn          Behavioural LDO stability
│   ├── ea_test.ocn           Error amplifier test
│   ├── buf_test.ocn          Gate buffer test
│   ├── ldo_real.ocn          Transistor-level LDO
│   └── ldo_lim.ocn           LDO with current limiter
├── veriloga/
│   ├── ldo_limiter.va        Limiter logic
│   └── sc_switch.va          Short-circuit test switch
├── results/                  Raw simulation output
├── figures/                  Plots, diagrams and schematics
├── docs/                     Result summaries and design notes
│   └── project_explained.md  Step-by-step walkthrough
├── analyze_*.py              Turn results into tables and plots
├── build_*.py                Generate the report, slides and web page
├── final_report.docx
└── final_presentation.pptx
```

## Running the simulations

### Requirements

- Cadence Virtuoso (IC23.1 used here) with Spectre and Verilog-A support
- The gpdk045 PDK, which is licensed by Cadence and **not included** in this repository

The Virtuoso library is not included as files. Recreate the cells from the schematics and sizes above.

### Steps

1. Create a library attached to gpdk045 and draw the cells.
2. Create two Verilog-A cells, `ldo_limiter` and `sc_switch`, from the files in `veriloga/`, and generate their symbols.
3. In `ldo_lim`, set the instance parameters to these design variables:

   | Instance | Parameters |
   |---|---|
   | `XLIM` | `mode = MODE` |
   | `XSC` | `ton = TON`, `toff = TOFF`, `ron = RSC` |

4. Edit `libName`, `modelPath` and `outDir` at the top of each OCEAN script to match your setup.
5. Load a script from the Virtuoso CIW:

   ```
   load("/path/to/ocn/ldo_real.ocn")
   load("/path/to/ocn/ldo_lim.ocn")
   ```

6. Wait for the `done` message, then copy the output folder into `results/`.

## Analysing the results

Requires Python 3 with NumPy and Matplotlib:

```bash
pip install numpy matplotlib
```

```bash
python analyze_ea.py
python analyze_buf.py
python analyze_ldo.py results/ldo_real_results/ldo_real_results
python analyze_limit.py results/ldo_lim_results/ldo_lim_results
```

Each script writes a summary to `docs/` and plots to `figures/`.

The `build_*.py` scripts also need `python-docx`, `python-pptx` and `markdown`. They overwrite their output files, including any manual edits.

## Limitations

- Simulated only at the typical corner and 27 °C, with no process corners, temperature sweep or mismatch analysis.
- The limiter's decision logic is behavioural, not transistor level.
- The voltage and current references are ideal sources.
- The 1/410 sense ratio was calibrated at nominal conditions.
- A sudden load increase of more than about 10 mA can trip the adaptive limit.
- Total quiescent current was not measured.
- No layout or post-layout simulation.

## Future work

- Simulate across process corners, temperature and mismatch.
- Replace the Verilog-A logic with a transistor-level comparator, averaging filter and latch.
- Add a bandgap reference.
- Complete the layout and post-layout verification.

## Team

- Siddhant Deore
- Ramkushal B
- Pratham Shetty

Course project for VLS502 Analog CMOS Design, International Institute of Information Technology Bangalore.

## References

1. C.-Y. Hsieh, C.-Y. Yang and K.-H. Chen, "A Low-Dropout Regulator With Smooth Peak Current Control Topology for Overcurrent Protection," *IEEE Transactions on Power Electronics*, vol. 25, no. 6, pp. 1386–1394, June 2010.
2. Cadence Design Systems, *gpdk045 Reference Manual*, rev. 6.0.
