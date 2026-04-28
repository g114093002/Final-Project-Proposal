## ADDED Requirements

### Requirement: Safe PPO Architecture
The agent SHALL be based on the Proximal Policy Optimization (PPO) algorithm, modified to handle constraints.

#### Scenario: Agent initialization
- **Given** a predefined state and action space
- **When** the agent is initialized
- **Then** it creates policy and value networks compatible with the continuous spaces.

### Requirement: Lagrangian Multiplier Integration
The agent SHALL incorporate a Lagrangian multiplier to dynamically penalize safety constraint violations during the policy update.

#### Scenario: Updating the multiplier
- **Given** the agent experiences multiple SoC violations in a batch
- **When** the policy update step occurs
- **Then** the Lagrangian multiplier increases, increasing the penalty for future violations.

### Requirement: Cost-Carbon Trade-off Parameter
The agent SHOULD accept a parameter to balance the trade-off between cost and carbon optimization.

#### Scenario: Configuring preference
- **Given** a user wants to prioritize carbon reduction over cost savings
- **When** configuring the agent
- **Then** the user can set a higher weight for the carbon penalty term in the reward function.

### Requirement: Action Masking/Clipping for Hard Safety
The agent MAY use an explicit safety layer (e.g., action clipping) to prevent catastrophic hard constraint violations before executing the action in the environment.

#### Scenario: Preventing over-discharge
- **Given** the agent outputs an action to discharge 100 kW, but the battery only has 10 kWh remaining
- **When** the action passes through the safety layer
- **Then** the action is clipped to a maximum of 10 kW (assuming 1-hour step) before being sent to the environment.

### Requirement: Custom Callback for Logging
The training pipeline SHALL implement custom callbacks to log multi-objective components and safety violations separately.

#### Scenario: Logging during training
- **Given** a training episode finishes
- **When** the custom callback is triggered
- **Then** it logs `ep_cost`, `ep_carbon`, and `ep_soc_violations` to TensorBoard.

### Requirement: Convergence Monitoring
The training pipeline SHALL monitor the convergence of both the primary reward and the constraint satisfaction.

#### Scenario: Early stopping
- **Given** the policy reward has plateaued and constraint violations have reached zero for 100 episodes
- **When** the evaluation callback checks the metrics
- **Then** the training process may early-stop to save computational resources.
