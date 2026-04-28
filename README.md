# Safe and Carbon-Aware DRL for Data Center Microgrid Energy Management

## Overview

This project studies **safe and carbon-aware deep reinforcement learning (DRL)** for **data center microgrid energy management**. The goal is to design an intelligent energy management controller that can coordinate local energy resources in a data center, including photovoltaic (PV) generation, battery energy storage, grid electricity, and optional EV charging demand.

Instead of optimizing only for electricity cost, this project considers a more realistic multi-objective setting:

- Electricity cost
- Hourly grid carbon intensity
- Renewable energy uncertainty
- Battery degradation
- Battery State-of-Charge (SoC) safety constraints
- Peak grid import
- Optional EV charging demand

The proposed method formulates the problem as a **Constrained Markov Decision Process (CMDP)** and uses a **Safe Carbon-Aware DRL controller** based on **PPO-Lagrangian** with a deterministic safety layer.

---

## Motivation

The rapid growth of AI and cloud computing has significantly increased the electricity demand of data centers. According to the project background, global data centers consumed approximately **415 TWh** of electricity in 2024, accounting for about **1.5%** of global electricity consumption, with an annual growth rate of around **12%**. By 2030, U.S. data centers may consume up to **9%** of national electricity generation. :contentReference[oaicite:1]{index=1}

This trend creates new challenges for data center energy management:

1. **Cost-only optimization is insufficient**  
   The lowest electricity price hour is not always the lowest-carbon hour.

2. **Carbon-aware operation is becoming more important**  
   Data centers increasingly need to consider hourly carbon intensity instead of only annual carbon offsets.

3. **Renewable energy is uncertain**  
   PV generation depends on weather conditions and forecast errors.

4. **Battery operation must be safe**  
   The battery SoC must stay within a safe range, such as 20%–90%.

5. **Battery degradation matters**  
   Excessive charge/discharge cycling may reduce battery lifetime.

Therefore, data center energy management becomes a **multi-objective sequential decision-making problem** under uncertainty.

---

## Project Goal

The goal of this project is to develop a **Safe and Carbon-Aware DRL framework** that learns how to manage a data center microgrid while balancing cost, carbon emissions, battery health, and safety.

The proposed controller aims to answer the following decision-making question:

> Given the current data center load, PV forecast, electricity price, carbon intensity, battery SoC, and optional EV charging demand, how should the system charge or discharge the battery safely and efficiently?

---

## System Scenario

This project considers a **behind-the-meter data center microgrid**. The system includes:

- Data center IT and cooling load
- Solar PV generation
- Battery Energy Storage System (BESS)
- External grid connection
- Optional EV charging demand

At each time step, the controller decides:

- Battery charging power
- Battery discharging power
- Optional EV charging power

The overall objective is to minimize:

\[
\text{Electricity Cost} + \text{Carbon Emissions} + \text{Battery Degradation}
\]

while satisfying:

\[
\text{SoC Safety Constraints} + \text{Power Constraints}
\]

The slide deck defines this system as a behind-the-meter microgrid with data center load, PV generation, BESS, grid connection, and optional EV charging demand. :contentReference[oaicite:2]{index=2}

---

## Key Challenges

This project addresses several coupled challenges:

### 1. Dynamic Electricity Price

Electricity prices may vary hour by hour. A battery controller must decide whether to charge, discharge, or stay idle based on current and future prices.

### 2. Hourly Carbon Intensity

Grid carbon intensity changes over time depending on the generation mix. A low-price hour may still have high carbon emissions.

### 3. PV Uncertainty

PV output is affected by weather and forecast errors. This uncertainty makes simple rule-based scheduling less reliable.

### 4. Battery SoC Safety

Battery SoC must remain within a safe operating range. Unsafe overcharging or over-discharging can damage the battery or violate operational constraints.

### 5. Battery Degradation

Frequent cycling can accelerate battery aging. The controller should avoid unnecessary charge/discharge operations.

### 6. Optional EV Charging Demand

EV charging demand introduces additional uncertainty, including arrival times, required energy, and departure deadlines.

These factors form a **multi-objective control dilemma** where optimizing one objective may negatively affect another. :contentReference[oaicite:3]{index=3}

---

## Proposed Method

The proposed framework is a **Safe Carbon-Aware DRL controller**.

### System Architecture

The architecture contains three main stages:

1. **Observation and State Construction**
2. **Safe Carbon-Aware DRL Controller**
3. **Safety Layer and Environment Feedback**

The input features include:

- Data center load
- PV forecast
- Dynamic electricity price
- Hourly grid carbon intensity
- Battery SoC
- EV demand

These inputs are converted into the state \(s_t\), which is passed into the DRL controller. The controller proposes an action, and the safety layer checks whether the action violates physical constraints before execution. :contentReference[oaicite:4]{index=4}

---

## CMDP Formulation

The energy management problem is formulated as a **Constrained Markov Decision Process (CMDP)**.

### State Space

The state may include:

```text
s_t = [
    hour_of_day,
    data_center_load_t,
    pv_generation_t,
    pv_forecast_t,
    pv_forecast_error_t,
    electricity_price_t,
    grid_carbon_intensity_t,
    battery_soc_t,
    battery_health_proxy_t,
    ev_remaining_energy_t,
    ev_deadline_t
]
