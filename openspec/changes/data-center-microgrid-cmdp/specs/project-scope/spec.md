## ADDED Requirements

### Requirement: Hourly Time Resolution
The simulation environment SHALL operate on an hourly time step for a defined horizon (e.g., one year).

#### Scenario: Advancing simulation time
- **Given** the simulation is currently at hour $t$
- **When** the environment step function is called
- **Then** the simulation advances to hour $t+1$ and updates all time-dependent variables.

### Requirement: Deterministic and Stochastic Modes
The project SHALL support both deterministic (perfect foresight) and stochastic (uncertainty in PV/load) evaluation modes.

#### Scenario: Running stochastic evaluation
- **Given** the stochastic mode is enabled
- **When** the agent receives observations
- **Then** the observed PV generation and load include a modeled noise component.

### Requirement: Modularity of Components
The microgrid components (Battery, PV, Load) SHOULD be implemented as modular, interchangeable classes.

#### Scenario: Swapping battery models
- **Given** a baseline linear battery model is currently used
- **When** a user configures the system to use a non-linear proxy model
- **Then** the environment initializes and uses the new model without breaking the main simulation loop.

### Requirement: Gym/Gymnasium API Compatibility
The environment MUST conform to the OpenAI Gym / Farama Gymnasium API standard.

#### Scenario: Agent interaction with environment
- **Given** a standard RL agent (e.g., from stable-baselines3)
- **When** the agent calls `env.step(action)`
- **Then** it receives `(next_state, reward, terminated, truncated, info)`.

### Requirement: Integration of Real-world Traces
The project SHOULD allow loading real-world historical data traces for electricity prices, carbon intensity, and weather.

#### Scenario: Loading historical data
- **Given** a CSV file containing 2023 grid data
- **When** the environment is initialized with this file path
- **Then** the simulation uses the data traces for its hourly step updates.

### Requirement: Optional EV Charging Demand
The scope MAY include optional EV charging demands with specific energy requirements and deadlines.

#### Scenario: Processing EV demand
- **Given** EV charging is enabled in the configuration
- **When** an EV arrives at the microgrid
- **Then** its energy demand and departure deadline are added to the environment state.
