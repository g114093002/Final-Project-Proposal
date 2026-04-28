## ADDED Requirements

### Requirement: State Vector Normalization
The state vector $s_t$ SHALL be normalized to the range [0, 1] before being passed to the DRL agent.

#### Scenario: Normalizing electricity price
- **Given** a raw price of $0.25$ and a min/max range of [$0.05, 0.50$]
- **When** the observation is constructed
- **Then** the price value in the vector is $(0.25 - 0.05) / (0.50 - 0.05) \approx 0.444$.

### Requirement: Time Encoding (Cyclic)
Hour of the day ($t \in [0, 23]$) SHALL be encoded using Sine and Cosine transformations to capture cyclic patterns.

#### Scenario: Midnight encoding
- **Given** current hour is $t=0$
- **When** encoding time for the state vector
- **Then** it adds two features: $\sin(2\pi \cdot 0 / 24) = 0$ and $\cos(2\pi \cdot 0 / 24) = 1$.

### Requirement: Action Mapping and Scaling
The DRL agent output $a \in [-1, 1]$ SHALL be mapped linearly to the range $[-P_{d,max}, P_{c,max}]$.

#### Scenario: Full discharge action
- **Given** agent output $a = -1.0$ and $P_{d,max} = 50kW$
- **When** action is applied
- **Then** the battery discharges at $50kW$.

### Requirement: Multi-Objective Reward Formula
The reward SHALL be defined as $r_t = -(w_1 C_{cost} + w_2 C_{carbon} + w_3 C_{deg} + w_4 C_{unmet})$, where all $C$ are normalized costs.

#### Scenario: Carbon-heavy hour reward
- **Given** $w_2=1.0$, $P_{grid}=100kW$, CarbonIntensity=500g/kWh
- **When** calculating reward
- **Then** the carbon component $C_{carbon}$ is calculated as $100 \cdot 500 = 50,000$, then normalized against a historical max before being subtracted.

### Requirement: Safety Constraint (CMDP)
The CMDP SHALL define a constraint function $J_{safety}(\pi) = \mathbb{E}_{\pi} [\sum \gamma^t c(s_t, a_t)] \le D$, where $c(s_t, a_t)$ is the indicator function for SoC violations.

#### Scenario: Identifying a violation
- **Given** $SoC_{min}=0.1$ and the current step results in $SoC=0.08$
- **When** checking constraints
- **Then** $c(s_t, a_t) = 1$, which is sent to the Lagrangian multiplier update module.

### Requirement: Unmet Load Penalty (Non-Linear)
The penalty for unmet load SHALL be non-linear (e.g., quadratic) to heavily discourage even small deficits in data center power supply.

#### Scenario: Small deficit penalty
- **Given** an unmet load of 2kW
- **When** calculating $C_{unmet}$
- **Then** the penalty is $2^2 \times \text{scaling\_factor}$, resulting in a much larger reward reduction than linear cost.

### Requirement: Battery Health Proxy in State
The current estimated SoH (State of Health) SHALL be included in the state vector to allow the agent to adapt its strategy as the battery ages.

#### Scenario: Aging battery behavior
- **Given** the battery has reached 85% SoH
- **When** the agent receives the state
- **Then** the agent can observe the reduced capacity and potentially reduce high-C-rate actions to mitigate further damage.
