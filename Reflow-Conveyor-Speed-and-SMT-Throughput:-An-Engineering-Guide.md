
# Reflow Conveyor Speed and SMT Throughput: An Engineering Guide

A practical guide to understanding how reflow oven conveyor speed affects PCB residence time, thermal profiles, solder joint quality, and SMT production line throughput.

**Technical Reference:** [I.C.T Guide to Reflow Conveyor Speed and Throughput](https://smt44.com/reflow-conveyor-speed-throughput/)

**Published by:** [I.C.T](https://smt44.com/)  
**Industry:** SMT | PCBA | Electronics Manufacturing  
**Topics:** Reflow Soldering, Conveyor Speed, SMT Line Balancing, Thermal Profiling

---

## 1. Why Conveyor Speed Matters

In an SMT production line, the reflow oven is responsible for forming solder joints between surface-mount components and PCB pads.

Conveyor speed determines how long each PCB remains inside the oven.

Increasing the speed can improve theoretical throughput, but it also reduces the time available for heating, solder melting, and cooling.

This creates an important engineering trade-off:

**Higher conveyor speed does not always mean higher production efficiency.**

A suitable speed must satisfy three conditions:

- The PCB reaches the required thermal profile.
- Solder joints meet applicable quality requirements.
- The oven supports the production rate of the complete SMT line.

For electronics manufacturers, the objective should be consistent output of acceptable assemblies rather than maximum conveyor movement.

## 2. Calculating PCB Residence Time

PCB residence time is related to conveyor speed and oven process length.

### Basic Formula

```text
Residence Time (min) = Process Length (mm) / Conveyor Speed (mm/min)
```

### Example

Assume:

```text
Effective oven process length = 5,000 mm
Conveyor speed = 1,000 mm/min
```

Calculation:

```text
Residence Time = 5,000 / 1,000
Residence Time = 5 minutes
```

If conveyor speed increases to 1,250 mm/min:

```text
Residence Time = 5,000 / 1,250
Residence Time = 4 minutes
```

The PCB now spends one minute less inside the defined oven process length.

**Engineering Note:** This calculation estimates total residence time. It does not determine the actual time above liquidus or peak component temperature.

Those parameters must be measured using a temperature profiling system.

## 3. Estimating Theoretical Reflow Throughput

Production throughput also depends on PCB length and spacing between consecutive boards.

### Formula

```text
Boards per Hour =
(Conveyor Speed / Board Pitch) × 60
```

Where:

```text
Board Pitch = PCB Length + Board Gap
```

All length values must use consistent units.

### Example Calculation

Assume the following production conditions:

| Parameter | Value |
|---|---|
| Conveyor speed | 900 mm/min |
| PCB length | 250 mm |
| Board gap | 50 mm |
| Board pitch | 300 mm |

Calculation:

```text
Boards per Hour = (900 / 300) × 60
Boards per Hour = 180
```

The theoretical throughput is **180 boards per hour**.

This assumes continuous loading with constant spacing.

It does not include:

- Equipment downtime
- Product changeovers
- Upstream production bottlenecks
- Inspection and rework
- Thermal profile limitations

The calculation should therefore be used as a planning estimate rather than a guaranteed production capacity.

## 4. How Conveyor Speed Affects Thermal Profiles

A reflow soldering profile normally includes four important stages.

### Preheating

The PCB and components gradually increase in temperature.

An unsuitable heating rate can create thermal stress or uneven heating.

### Thermal Equalization

The assembly continues heating while temperature differences between components are managed.

Large copper areas and high-mass components may require additional consideration.

### Reflow

The solder reaches temperatures above its liquidus point.

Time above liquidus and peak temperature must remain within the applicable process requirements.

### Cooling

The solder solidifies as the assembly cools.

Cooling behavior influences solder joint formation and must be considered during process development.

### What Happens When Speed Changes?

| Conveyor Adjustment | Potential Effect |
|---|---|
| Increase speed | Shorter residence time |
| Decrease speed | Longer residence time |
| Excessively high speed | Insufficient thermal exposure |
| Excessively low speed | Excessive thermal exposure |
| Properly validated speed | Balanced thermal processing and output |

These effects are general tendencies, not automatic defect predictions.

Actual results depend on oven settings, PCB design, solder paste, component characteristics, and loading conditions.

## 5. A Practical Conveyor Speed Validation Procedure

Process engineers can use the following workflow when establishing or revising reflow conveyor speed.

### Step 1: Review Product Requirements

Collect:

- PCB dimensions and thickness
- Component information
- Solder paste technical data sheet
- Temperature-sensitive component limitations
- Target production requirements

### Step 2: Establish Initial Oven Settings

Select an appropriate initial conveyor speed and heating configuration based on machine capability and process requirements.

### Step 3: Measure the Temperature Profile

Use a suitable profiling system to record actual PCB temperatures.

Thermocouples should be placed at representative locations, including thermally demanding components or PCB areas.

### Step 4: Evaluate the Profile

Review:

- Heating rate
- Temperature distribution
- Peak temperature
- Time above liquidus
- Cooling rate

Compare the measurements with the applicable material and component requirements.

### Step 5: Make Controlled Adjustments

Adjust conveyor speed or heating settings as necessary.

Avoid changing multiple parameters without documenting their effects.

### Step 6: Verify Production Conditions

Confirm that the qualified thermal process remains stable under representative loading conditions.

Review inspection results and record the approved production recipe.

## 6. Reflow Oven Capacity vs. SMT Line Capacity

A reflow oven operates as part of a complete SMT manufacturing system.

A typical production sequence includes:

```text
PCB Loader
    |
    v
Stencil Printer
    |
    v
Solder Paste Inspection (SPI)
    |
    v
Pick and Place Machines
    |
    v
Reflow Oven
    |
    v
Automated Optical Inspection (AOI)
    |
    v
PCB Unloader
```

Each process has its own capacity.

Consider the following hypothetical example:

| Equipment | Capacity |
|---|---:|
| Stencil printer | 150 panels/hour |
| SPI | 140 panels/hour |
| Pick and place | 110 panels/hour |
| Reflow oven | 160 panels/hour |
| AOI | 130 panels/hour |

The placement process has the lowest listed capacity.

Under these simplified assumptions, the theoretical line capacity cannot exceed 110 panels per hour.

Increasing the reflow oven's capacity alone would not eliminate the placement bottleneck.

Real production planning must also consider downtime, transfer constraints, product mix, and inspection results.

This is why SMT line balancing is essential.

## 7. Common Mistakes to Avoid

### Mistake 1: Selecting Speed Only From Machine Specifications

Maximum conveyor speed does not represent the maximum qualified soldering speed for every product.

### Mistake 2: Increasing Speed Without Profiling

Changes in conveyor speed affect PCB thermal exposure.

A revised profile should be evaluated before approving the new process.

### Mistake 3: Ignoring Board Spacing

Board pitch directly influences theoretical throughput.

Inconsistent loading can also change oven thermal demand.

### Mistake 4: Using One Recipe for Every PCB

Different PCB designs may require different thermal profiles.

Manufacturers should maintain suitable, validated recipes.

### Mistake 5: Focusing Only on Boards per Hour

Higher output provides limited value if additional assemblies require inspection, repair, or rework.

A more useful metric is:

**Good Boards per Hour**

This represents accepted output rather than gross machine throughput.

## 8. Reflow Oven Selection and SMT Line Planning

When selecting a reflow oven, electronics manufacturers should evaluate more than conveyor speed.

Important considerations include:

- PCB dimensions and product mix
- Heating length
- Temperature zone configuration
- Thermal uniformity
- Conveyor system capability
- Production throughput requirements
- Compatibility with upstream and downstream equipment
- Maintenance and operator training

[I.C.T](https://smt44.com/) provides SMT production equipment and complete manufacturing line solutions, including reflow soldering systems.

Its engineering services cover production line planning, equipment selection, installation support, and operator training.

For a more detailed explanation of conveyor calculations and thermal process considerations, refer to the [technical analysis of reflow oven throughput](https://smt44.com/reflow-conveyor-speed-throughput/).

## 9. Engineering Conclusions

Reflow conveyor speed influences manufacturing capacity, but it should never be optimized independently of soldering quality.

Three engineering principles are particularly important:

1. Validate the thermal profile before increasing production speed.
2. Calculate theoretical throughput using PCB pitch and conveyor speed.
3. Evaluate the reflow oven as part of the complete SMT production line.

The most appropriate operating speed is the one that maintains qualified thermal conditions while supporting the required manufacturing output.

---

## About I.C.T

**I.C.T** provides SMT, DIP, and conformal coating production equipment and manufacturing solutions for electronics factories.

Its services include:

- SMT production line planning
- Reflow oven and equipment selection
- Manufacturing line integration
- Installation and commissioning support
- Operator training
- Long-term technical assistance

**Technical Article:**  
[How Reflow Conveyor Speed Affects Throughput](https://smt44.com/reflow-conveyor-speed-throughput/)

**Website:** https://smt44.com/

**Contact:** [market@smt11.com](mailto:market@smt11.com)

---

**Keywords:** `SMT` `Reflow Oven` `Reflow Soldering` `Conveyor Speed` `SMT Throughput` `Thermal Profiling` `PCB Assembly` `SMT Line Balancing` `PCBA Manufacturing`
