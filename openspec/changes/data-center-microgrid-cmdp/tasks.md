## 1. Project Setup & Data Management

- [ ] 1.1 Initialize project repository with `.gitignore` and `requirements.txt`.
- [ ] 1.2 Setup Python virtual environment and install core libraries (Gymnasium, SB3, PyTorch).
- [ ] 1.3 Create the `data/` directory and download historical Price/Carbon traces.
- [ ] 1.4 Develop `data_loader.py` to parse CSVs and normalize time-series data.
- [ ] 1.5 Create scripts to generate synthetic DC load profiles with peak/off-peak logic.
- [ ] 1.6 Implement PV generation model based on solar irradiance equations.
- [ ] 1.7 Implement stochastic noise generators for PV and Load.
- [ ] 1.8 Create a `config.yaml` to manage all hyperparameters and simulation constants.

## 2. Microgrid Environment (Gymnasium)

- [ ] 2.1 Define the `MicrogridEnv(gym.Env)` skeleton in `env.py`.
- [ ] 2.2 Implement `observation_space` using `Box` with explicit min/max bounds.
- [ ] 2.3 Implement `action_space` using `Box` in the range $[-1, 1]$.
- [ ] 2.4 Implement the `reset()` function with random starting points for data traces.
- [ ] 2.5 Implement the `step()` function logic for advancing hourly time slots.
- [ ] 2.6 Develop the `Battery` class with SoC state and efficiency losses.
- [ ] 2.7 Implement Battery power limit enforcement (clipping logic).
- [ ] 2.8 Implement the Power Balance equation to compute Grid Import/Export.
- [ ] 2.9 Develop the `info` dictionary to return internal metrics ($P_{grid}, P_{batt}, SoC, \text{costs}$).
- [ ] 2.10 Add support for "Terminated" and "Truncated" flags based on 8760h horizon.

## 3. CMDP Formulation & Reward Engineering

- [ ] 3.1 Implement State Normalization wrappers for observations.
- [ ] 3.2 Add Cyclic Time Encoding (Sine/Cosine) for hour and month.
- [ ] 3.3 Implement Electricity Cost calculation ($P_{grid}^+ \times price_t$).
- [ ] 3.4 Implement Carbon Emission calculation ($P_{grid}^+ \times carbon_t$).
- [ ] 3.5 Implement Battery Throughput-based Degradation Cost.
- [ ] 3.6 Implement the Multi-Objective Reward function with configurable weights.
- [ ] 3.7 Add non-linear Unmet Load Penalty for power deficits.
- [ ] 3.8 Implement the Constraint Cost signal ($c_t$) for SoC boundary violations.

## 4. Lagrangian-PPO Agent Implementation

- [ ] 4.1 Create a `SafePPO` class that inherits or wraps `stable_baselines3.PPO`.
- [ ] 4.2 Implement the Lagrangian multiplier $\lambda$ as a trainable parameter.
- [ ] 4.3 Modify the PPO loss function to include the constraint term $\lambda \cdot (J_c - D)$.
- [ ] 4.4 Implement dual gradient descent logic for updating $\lambda$.
- [ ] 4.5 Implement the Heuristic Safety Layer (pre-execution clipping) as an Env Wrapper.
- [ ] 4.6 Set up the MLP Policy architecture (e.g., [256, 256] hidden layers).
- [ ] 4.7 Configure the training pipeline to support different reward/constraint weights.

## 5. Baselines Development

- [ ] 5.1 Implement `TOU_Baseline` using fixed charge/discharge schedules.
- [ ] 5.2 Implement `Price_Greedy_Baseline` (optimizing only for cost).
- [ ] 5.3 Implement `Carbon_Greedy_Baseline` (optimizing only for emissions).
- [ ] 5.4 Implement `Renewable_First_Baseline` (maximizing PV self-consumption).
- [ ] 5.5 Implement `Standard_PPO_Baseline` (no safety constraints).
- [ ] 5.6 Create a `BaselineEvaluator` class to run these non-RL policies on the env.

## 6. Training & Validation Pipeline

- [ ] 6.1 Create `train.py` for launching training runs with Tensorboard logging.
- [ ] 6.2 Implement Custom Callbacks to log specific reward components (Cost, Carbon, Health).
- [ ] 6.3 Implement a Validation Callback that evaluates the model on unseen data.
- [ ] 6.4 Set up Model Checkpointing to save the best-performing models.
- [ ] 6.5 Run hyperparameter sweeps for learning rates and $\lambda$ step sizes.

## 7. Experiments & Scenarios

- [ ] 7.1 Conduct Scenario A: Evaluation on typical summer and winter weeks.
- [ ] 7.2 Conduct Scenario B: Performance under varying carbon intensity volatility.
- [ ] 7.3 Conduct Scenario C: Robustness test with increased PV uncertainty.
- [ ] 7.4 Conduct Scenario D: Sensitivity analysis for different battery sizes ($E_{cap}$).
- [ ] 7.5 Run 5 random seeds for each RL experiment to ensure statistical significance.

## 8. Analysis & Plotting

- [ ] 8.1 Generate Pareto Frontier plots (Total Cost vs. Total Carbon).
- [ ] 8.2 Create Time-Series plots (48h) showing SoC and Grid Power dynamics.
- [ ] 8.3 Implement SoC Violation Heatmaps across different seasons.
- [ ] 8.4 Plot Reward and Lagrangian Multiplier convergence curves.
- [ ] 8.5 Generate summary bar charts comparing all Baselines vs. Safe PPO.

## 9. Final Report & Documentation

- [ ] 9.1 Write the "Introduction and Problem Definition" section.
- [ ] 9.2 Document the "Mathematical CMDP Formulation".
- [ ] 9.3 Detail the "Safe PPO and Lagrangian Update" algorithm.
- [ ] 9.4 Compile the "Experimental Results and Discussion" table.
- [ ] 9.5 Finalize the "Conclusion and Future Work" section.
- [ ] 9.6 Ensure all code is documented with docstrings and a clean README.
