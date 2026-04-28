## Why

Current Energy Management Systems (EMS) often prioritize cost or basic efficiency without adequately addressing carbon footprint or ensuring operational safety under complex, dynamic environments. This change introduces a Safe Carbon-Aware Deep Reinforcement Learning (DRL) framework to optimize energy management, specifically targeting the dual goals of minimizing carbon emissions and maintaining strict safety constraints (e.g., battery health, power limits).

## What Changes

- **Carbon-Aware Reward Function**: Integration of real-time carbon intensity data into the DRL agent's reward signal.
- **Safety-Constrained Policy Optimization**: Implementation of Lagrange multipliers or safety layers to ensure the agent adheres to predefined operational safety limits.
- **Dynamic EMS Environment**: Enhancing the simulation environment to include carbon intensity variability and safety-critical state monitoring.
- **DRL Agent Architecture**: Development of a robust DRL agent (e.g., PPO or SAC) optimized for multi-objective energy management.

## Capabilities

### New Capabilities
- `carbon-intensity-tracking`: Fetching and processing real-time or forecasted carbon intensity data.
- `safe-drl-agent`: A DRL agent capable of optimizing under safety constraints.
- `ems-safety-monitor`: Real-time monitoring and enforcement of safety boundaries within the EMS.
- `multi-objective-optimization`: Framework for balancing carbon reduction, cost, and safety.

### Modified Capabilities
<!-- No existing capabilities to modify -->

## Impact

- **Environment Simulation**: Updates to the energy environment to provide carbon and safety signals.
- **Training Pipeline**: Modification of the training loop to handle constrained optimization.
- **Inference/Deployment**: New modules for real-time safety checking during policy execution.
