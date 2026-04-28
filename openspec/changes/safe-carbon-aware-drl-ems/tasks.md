## 1. Environment & Infrastructure

- [ ] 1.1 Set up project structure for the new EMS modules
- [ ] 1.2 Implement `CarbonIntensityClient` to fetch real-time and forecasted data
- [ ] 1.3 Update the EMS simulation environment to include carbon intensity in observations
- [ ] 1.4 Integrate safety limits (e.g., battery SOC, power) into the environment's configuration

## 2. Safety Monitor Implementation

- [ ] 2.1 Implement `EMSSafetyMonitor` to check for constraint violations
- [ ] 2.2 Add safety violation logging and warning mechanisms
- [ ] 2.3 Implement the action-correction layer (hard safety override) in the monitor

## 3. DRL Agent & Reward Engineering

- [ ] 3.1 Define the multi-objective reward function incorporating carbon intensity and safety penalties
- [ ] 3.2 Implement the Lagrangian multiplier logic for the PPO agent
- [ ] 3.3 Configure the PPO agent architecture with appropriate hyperparameters for constrained learning

## 4. Integration & Testing

- [ ] 4.1 Conduct initial training runs and monitor reward/constraint convergence
- [ ] 4.2 Verify that the safety monitor correctly overrides actions in edge cases
- [ ] 4.3 Validate the carbon-aware behavior by comparing load profiles with intensity data
- [ ] 4.4 Finalize metrics and evaluation scripts for carbon reduction and safety compliance
