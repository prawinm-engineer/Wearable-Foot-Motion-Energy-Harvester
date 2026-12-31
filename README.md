# Wearable Foot-Motion Energy Harvester

**Can walking supply enough energy to switch a wearable device off its backup battery?**

[Prototype results](#what-the-prototype-demonstrated) · [Energy calculator](#explore-the-energy-budget) · [KiCad files](hardware/) · [LTspice circuits](simulation/)

<p align="center">
<img src="assets/fabricated_pcb.jpg" width="620" alt="Fabricated energy harvesting board with the rectifier, capacitors and connectors">
<br><em>The fabricated board used in the team prototype.</em>
</p>

Walking charged a **2,200 µF capacitor to about 1.8–2.1 V** in 60–90 seconds. The power circuit switched sources at **2.4 V** in a separate bench test. Even at the upper end of the walking trial, the capacitor was 0.3 V short of that threshold.

That gap defines the next design challenge. Can the circuit recover more energy from each step while keeping the wearable load powered between steps?

## How it works

A piezoelectric strip mounted on a flexible cantilever bends with foot motion. Its alternating output passes through a bridge rectifier. The capacitor accumulates charge across repeated steps, and a MOSFET circuit selects between stored energy and a backup battery.

![Foot motion, piezoelectric conversion, rectification and storage](assets/workflow.png)

## What the prototype demonstrated

| Test | Team observation | Interpretation |
| --- | --- | --- |
| Piezoelectric strip | 0.7–1.2 V AC open circuit | Foot motion produced a measurable signal. |
| Bridge rectifier | About 0.5–0.9 V DC | The bridge converted the alternating input to a unidirectional output. |
| Walking trial | 1.8–2.1 V across the capacitor | The capacitor stored roughly 3.56–4.85 mJ. |
| Controlled supply sweep | Source transition near 2.4 V | Switching worked under bench excitation. |

The readings come from separate test conditions. The records do not establish continuous operation from walking alone. A useful follow-up would log input voltage, capacitor voltage and load current simultaneously during one walking trial.

| Piezoelectric sensor | Oscilloscope trace |
| :---: | :---: |
| ![Cantilever sensor](assets/piezoelectric_sensor.jpg) | ![Piezoelectric output trace](assets/oscilloscope_output.jpg) |
| **Capacitor charging** | **Source switching** |
| ![Charging measurement](assets/capacitor_charging.jpg) | ![Bench switching measurement](assets/switching_output.jpg) |

## Explore the energy budget

[Download the repository](https://github.com/prawinm-engineer/Wearable-Foot-Motion-Energy-Harvester/archive/refs/heads/main.zip), extract it and open **calculator.html** in a browser. Adjust voltage and charging time to see the stored energy, mean storage rate and distance from the switching threshold.

For a capacitor, stored energy is $E = \tfrac{1}{2}CV^2$. At 2.4 V the nominal capacitor holds **6.34 mJ**. Starting at 2.1 V, the remaining gap is about **1.49 mJ** before accounting for losses or a connected load.

## From schematic to board

| KiCad layout | 3D board preview |
| :---: | :---: |
| ![PCB routing](assets/pcb_layout.jpg) | ![KiCad board render](assets/pcb_3d_render.jpg) |

[Project](hardware/pcb/energy_harvester.kicad_pro) · [PCB](hardware/pcb/energy_harvester.kicad_pcb) · [Schematic](hardware/schematics/energy_harvester_schematic.kicad_sch) · [Bill of materials](hardware/bom/bill_of_materials.pdf)

> **Before fabrication** — The BOM lists DB107 while the KiCad schematic and board specify MDB10S. Verify the installed part, pinout and footprint. The design files also use uC for several capacitor values. Confirm capacitance in µF against the physical components before ordering.

<details>
<summary><strong>System architecture and circuit schematic</strong></summary>

![System architecture](assets/system_architecture.png)

![Circuit schematic](assets/pcb_schematic.jpg)

</details>

<details>
<summary><strong>LTspice simulations</strong></summary>

![Bridge rectifier simulation](assets/ltspice_rectifier_sim.png)

Start with the [half-wave](simulation/Half_wave_rect.asc) and [full-wave](simulation/Full_wave_rect.asc) circuits. Then inspect the [bridge model](simulation/db107.asc) and [source selector](simulation/switching_circuit.asc). The [simulation folder](simulation/) also contains exploratory designs. Their presence does not imply every circuit was fabricated.

</details>

## Project credits

Portfolio edition by **Prawin M** · Biomedical Engineering · PSG College of Technology

Hardware files, photographs, simulations and reported measurements come from [Raghul’s original project](https://github.com/Rahul-2-specs/Wearable-Foot-Motion-Energy-Harvester/tree/36e92d2e06e6916ab1c6ce55531e5ecd5bc961ed), shared under the [MIT License](LICENSE). This edition adds an offline energy calculator and a comparison of the walking and bench tests.
