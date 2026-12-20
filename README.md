# Automotive Model-Based Design and Software Testing

A MATLAB/Simulink/Stateflow practical project focused on modeling, simulation, and test-case validation of two embedded automotive functions:

1. **Centralized Door Locking System**
2. **Automatic Headlight Control System**

The project demonstrates how Model-Based Design (MBD) and state-machine-based logic can be used to describe and validate automotive embedded systems through simulation.

![MATLAB Simulink project preview](assets/figure_01.png)

## Table of Contents

- [Project Overview](#project-overview)
- [Objectives](#objectives)
- [Technologies](#technologies)
- [System 1: Centralized Door Locking](#system-1-centralized-door-locking)
- [System 2: Automatic Headlight Control](#system-2-automatic-headlight-control)
- [Test Results](#test-results)
- [Repository Structure](#repository-structure)
- [Requirements](#requirements)
- [How to Run](#how-to-run)
- [Authors](#authors)

## Project Overview

This practical assignment was carried out as part of the **Model-Based Design (MBD) and Software Testing** course at the Faculty of Sciences and Techniques of Fez (FST Fès), Sidi Mohamed Ben Abdellah University.

The work consists of designing two automotive controllers using MATLAB, Simulink, and Stateflow. Their behavior is represented with states, transitions, input signals, and output signals. Several test scenarios are then simulated to check whether the controllers meet their functional requirements.

## Objectives

- Model automotive embedded functions using Simulink and Stateflow.
- Define the inputs, outputs, operating states, and transition conditions.
- Implement manual and automatic control behavior.
- Include safety behavior and timing constraints.
- Design test cases from functional requirements.
- Validate the expected behavior through simulation results.

## Technologies

| Technology | Purpose |
|---|---|
| MATLAB | Simulation environment and model execution |
| Simulink | Block-diagram modeling and signal visualization |
| Stateflow | State-machine logic and transition conditions |

## System 1: Centralized Door Locking

### Description

The centralized locking controller manages vehicle door locking and unlocking based on driver commands and vehicle speed. A safety condition prevents locking while a door is open.

### Inputs and outputs

| Signal | Direction | Type | Description |
|---|---|---|---|
| `LOCK` | Input | Boolean | Manual locking command |
| `PORTES` | Input | Boolean | Door state: `0` closed, `1` open |
| `IGNITION` | Input | Boolean | Ignition state |
| `SPEED` | Input | Real | Vehicle speed in km/h |
| `UNLOCK` | Input | Boolean | Manual unlocking command |
| `DOORS_LOCKED` | Output | Boolean | Lock state: `0` unlocked, `1` locked |
| `TURN_SIGNALS` | Output | Integer | Indicator signal: `0` none, `1` one flash, `2` two flashes |

### Functional behavior

- **Manual locking:** doors lock when `LOCK = 1`, `IGNITION = 0`, and all doors are closed.
- **Automatic locking:** doors lock when vehicle speed reaches at least **20 km/h**, provided all doors are closed.
- **Manual unlocking:** `UNLOCK = 1` unlocks the doors and commands two indicator flashes.
- **Safety:** locking is inhibited whenever a door is open.

### Stateflow model

The controller uses two states:

- `UNLOCKED`: `DOORS_LOCKED = 0`
- `LOCKED`: `DOORS_LOCKED = 1`

![Central locking Stateflow diagram](assets/figure_02.png)

### Simulink model

The model uses a Stateflow Chart, Constant blocks, Step blocks, and Scope blocks to provide inputs and observe outputs.

![Central locking Simulink model](assets/figure_01.png)

### Central locking test cases

| Test ID | Scenario | Expected / validated result | Status |
|---|---|---|---|
| `TC_01` | `LOCK = 1`, doors closed, ignition off, speed zero | Doors lock; one flash is commanded | Passed |
| `TC_02` | Doors locked; `UNLOCK` becomes `1` at 5 s | Doors unlock; two flashes are commanded | Passed |
| `TC_03` | Doors closed; speed increases from 0 to 50 km/h at 10 s | Automatic locking is activated | Passed |
| `TC_04` | Door open; locking command and speed of 50 km/h | Locking is inhibited | Passed |

### Simulation evidence

**Manual locking — TC_01**

![Manual locking validation](assets/figure_03.png)

**Manual unlocking — TC_02**

![Manual unlocking validation](assets/figure_04.png)

**Automatic locking — TC_03**

![Automatic locking validation](assets/figure_05.png)

**Safety when a door is open — TC_04**

![Open-door safety validation](assets/figure_06.png)

## System 2: Automatic Headlight Control

### Description

The `Headlight_Controller` manages the vehicle's low-beam headlights according to ignition state, the driver's selected lighting mode, outside luminosity, and sensor status.

The controller supports manual OFF, manual ON, and AUTO modes. In AUTO mode, separate activation and deactivation thresholds, together with time delays, prevent frequent switching when luminosity fluctuates.

### Inputs and output

| Signal | Direction | Type | Description |
|---|---|---|---|
| `IGNITION` | Input | Boolean | Ignition: `0` OFF, `1` ON |
| `LIGHT_MODE` | Input | Integer | `0` OFF, `1` ON, `2` AUTO |
| `LUMINOSITY` | Input | Positive real | Outside luminosity in lux |
| `SENSOR_STATUS` | Input | Boolean | `0` sensor fault, `1` operational |
| `HEADLIGHT` | Output | Boolean | `0` headlights off, `1` headlights on |

### Functional requirements

| Requirement | Description |
|---|---|
| `REQ_LIGHT_01` | With ignition active and mode ON, headlights turn on. |
| `REQ_LIGHT_02` | In OFF mode, headlights remain off. |
| `REQ_LIGHT_03` | In AUTO mode, luminosity below 200 lux for 3 seconds turns headlights on. |
| `REQ_LIGHT_04` | In AUTO mode, luminosity above 300 lux for 5 seconds turns headlights off. |
| `REQ_LIGHT_05` | Between 200 and 300 lux, the previous headlight state is maintained. |
| `REQ_LIGHT_06` | When ignition is off, headlights turn off. |
| `REQ_LIGHT_07` | In AUTO mode, a sensor fault turns headlights on as a safety fallback when ignition is active. |
| `REQ_LIGHT_08` | When the sensor recovers, normal automatic operation resumes. |

### Control priorities

The controller applies the following priority order:

1. **Ignition OFF:** headlights are off regardless of the selected mode.
2. **Mode OFF:** headlights remain off.
3. **Manual ON:** headlights turn on immediately when ignition is active.
4. **Sensor fault in AUTO:** headlights turn on as a safety measure.
5. **Normal AUTO operation:** luminosity thresholds and delays control the headlights.

### Hysteresis and timing

- Turn **ON** when luminosity remains below **200 lux for 3 seconds**.
- Turn **OFF** when luminosity remains above **300 lux for 5 seconds**.
- Between **200 and 300 lux**, keep the previous state.

This 200–300 lux interval is the hysteresis band. It avoids unnecessary state changes around a single threshold.

### Simulink and Stateflow architecture

The main Simulink model, `phares_auto`, connects the ignition, lighting mode, sensor status, and luminosity profile to the `Headlight_Controller` block. Display and Lamp blocks are used to visualize the output.

![Automatic headlight Simulink model](assets/figure_07.png)

The Stateflow controller contains two states:

- `FEUX_ETEINTS`: `HEADLIGHT = 0`
- `FEUX_ALLUMES`: `HEADLIGHT = 1`

![Headlight Stateflow diagram](assets/figure_08.png)

### Validation scenarios

**Manual ON mode**

With `IGNITION = 1`, `LIGHT_MODE = 1`, and an operational sensor, the headlights turn on immediately, independently of luminosity.

![Manual headlight mode validation](assets/figure_09.png)

**Automatic mode with a stepped luminosity profile**

The simulation uses a 1-second sampling step and a 25-second duration. The luminosity profile contains three phases:

| Phase | Luminosity | Expected behavior |
|---|---:|---|
| Low light | 100 lux | Headlights turn on after 3 seconds |
| Intermediate light | 250 lux | Previous state is maintained |
| High light | 400 lux | Headlights turn off after 5 seconds |

**Low luminosity — 100 lux**

![Automatic activation at 100 lux](assets/figure_10.png)

**Hysteresis — 250 lux**

![State maintained at 250 lux](assets/figure_11.png)

**High luminosity — 400 lux**

![Automatic deactivation at 400 lux](assets/figure_12.png)

### Headlight test summary

| Test ID | Scenario | Input summary | Result | Status |
|---|---|---|---|---|
| `TC-01` | Ignition OFF | `IGNITION = 0` | Immediate OFF (`0`) | Passed |
| `TC-02` | Manual OFF | `IGNITION = 1`, `LIGHT_MODE = 0` | OFF (`0`) | Passed |
| `TC-03` | Manual ON | `1, 1, 1, 400` | ON (`1`) | Passed |
| `TC-04` | AUTO night | `1, 2, 1, 100` | `0 → 1` after 3 s | Passed |
| `TC-05` | Hysteresis | `1, 2, 1, 250` | Previous ON state maintained | Passed |
| `TC-06` | AUTO day | `1, 2, 1, 400` | `1 → 0` after 5 s | Passed |
| `TC-07` | Sensor fault | `1, 2, 0, 500` | ON (`1`) safety fallback | Passed |
| `TC-08` | Timer reset | `1, 2, 1`, varying luminosity | No premature switching | Passed |

*The input order in the summary is `IGNITION`, `LIGHT_MODE`, `SENSOR_STATUS`, `LUMINOSITY`. `X` means the input is not relevant to that test.*

## Test Results

All test scenarios documented in the practical report were marked as **validated**:

- **Centralized locking:** 4 test cases passed.
- **Automatic headlights:** 8 test cases passed.

The simulations verify manual commands, speed-based locking, open-door safety, automatic lighting thresholds, hysteresis, timing constraints, and sensor-fault fallback.



> The `models/` filenames above are suggested names. Add your actual `.slx` files and update the names if they differ. The PDF report documents the model `phares_auto`; it does not specify the exact filename of the centralized-locking model.

## Requirements

- MATLAB
- Simulink
- Stateflow

A MATLAB release compatible with the models is required. The practical report does not specify an exact MATLAB release.

## How to Run

1. Install MATLAB with Simulink and Stateflow.
2. Clone or download this repository.
3. Open MATLAB and set the repository folder as the current working directory.
4. Open the relevant `.slx` model from the `models/` folder.
5. Run the Simulink simulation.
6. Inspect the output signals using the Scope, Display, or Lamp blocks.
7. Reproduce the test scenarios described above by changing the input blocks and simulation parameters.

**Note:** The repository should contain the actual Simulink `.slx` model files to make the models directly executable. The screenshots in `assets/` are documentation images extracted from the practical report; they are not executable models.

## Authors
- Abdelaziz El-Fargaoui
- Hamza ECH-chariy
- Raho Soufiane



**Institution:** Faculty of Sciences and Techniques of Fez (FST Fès)  
**University:** Sidi Mohamed Ben Abdellah University  
**Academic year:** 2026–2027

---

*Academic practical work — Model-Based Design (MBD) and Software Testing (ST).*
