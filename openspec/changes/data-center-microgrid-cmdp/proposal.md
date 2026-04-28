## Why

Data centers (DCs) currently account for approximately 1-2% of global electricity consumption, a figure rapidly rising due to AI and cloud computing demands. While integrating renewable energy sources (RES) like solar PV and Battery Energy Management Systems (BEMS) can reduce operational costs, standard BEMS controllers often suffer from two major flaws:
1. **Carbon Blindness**: They optimize for Time-of-Use (TOU) or real-time prices but ignore the carbon intensity of the grid, which fluctuates independently of price.
2. **Safety and Reliability Risks**: Standard Deep Reinforcement Learning (DRL) agents often explore unsafe battery states (e.g., deep discharge below 10% or high C-rates) during learning, leading to accelerated degradation or power outages.

This project implements a **Safe and Carbon-Aware DRL** framework using **Constrained Markov Decision Processes (CMDP)**. This approach ensures that the agent learns to minimize both costs and carbon emissions while strictly adhering to physical safety constraints, providing a reliable and sustainable energy management solution for modern data center microgrids.

## What Changes

- **CMDP Formulation**: Implementation of a mathematically rigorous CMDP where the objective is to maximize reward subject to cost constraints (safety violations).
- **Stochastic Environment Simulation**: A high-fidelity Gymnasium-based environment representing a DC microgrid with stochastic PV generation and data center workloads.
- **Lagrangian-PPO Agent**: Transition from standard PPO to a Lagrangian-based PPO that dynamically adjusts a penalty coefficient ($\lambda$) to enforce safety constraints.
- **Safety Layer/Guardrail**: Integration of an action-clipping safety layer that acts as a physical "failsafe" to ensure $SoC_{min}$ and $SoC_{max}$ are never breached, regardless of the DRL agent's output.
- **Multi-Objective Reward Engineering**: A structured reward function incorporating Electricity Cost, Carbon Emissions, Battery Degradation (Cycle & Throughput), and Load Satisfaction.

## Scope

- **Simulation**: Hourly resolution, 8760-hour horizon (1 year), Python-based.
- **Components**: Data Center Load (Critical), PV (Non-dispatchable), Battery (Dispatchable), Grid (Source/Sink), EV (Optional dispatchable load).
- **Optimization**: Multi-objective (Cost, Carbon, Health) under uncertainty.
- **Algorithms**: Safe PPO (Lagrangian) and 5+ baseline comparisons.
- **Metrics**: Comprehensive financial, environmental, and technical KPIs.

## Out of Scope

- Real-time hardware-in-the-loop (HIL) testing.
- Modeling of DC cooling systems (e.g., CRAC/chiller dynamics).
- Multi-agent DRL (single agent controlling the BEMS).
- Frequency regulation or ancillary grid services.

## Success Criteria

1. **Safety**: The agent must achieve a SoC violation rate of $<0.1\%$ in the test set.
2. **Sustainability**: At least 15% reduction in total carbon emissions compared to the "Price-Greedy" baseline.
3. **Efficiency**: Total electricity cost must be lower than the "Renewable-First" baseline.
4. **Reliability**: Zero "Unmet Load" instances during the test period.
5. **Convergence**: Reward and Lagrangian multiplier stability within 500k training steps.

## Capabilities

### New Capabilities
- `project-scope`: High-level goals and success definitions.
- `microgrid-environment`: Physical modeling of DC, PV, Battery, and Grid.
- `cmdp-formulation`: Mathematical states, actions, rewards, and constraints.
- `safe-drl-agent`: Lagrangian-PPO architecture and safety layers.
- `experiment-evaluation`: Baselines and test scenarios.
- `reporting`: KPIs and visualization requirements.

## Impact

- **Operational**: Demonstrates a path toward "Net Zero" data center operations.
- **Financial**: Optimizes the Return on Investment (ROI) for battery storage systems.
- **Technical**: Provides a robust, safe RL template for industrial energy control.
