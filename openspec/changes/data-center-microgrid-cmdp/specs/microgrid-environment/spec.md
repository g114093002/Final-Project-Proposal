## ADDED Requirements

### Requirement: Hourly Time-Slot Logic
The simulation environment SHALL execute in discrete 1-hour time slots, updating all state variables (SoC, load, generation) simultaneously at each transition.

#### Scenario: Step transition consistency
- **Given** the environment is at hour $t=10$, SoC=0.5, and PV=20kW
- **When** `env.step(action)` is called
- **Then** the environment updates hour to $t=11$, calculates new SoC based on `action`, and retrieves PV/Load for $t=11$ from the data trace.

### Requirement: Data Center Load Variability
The Data Center load module SHALL support both a deterministic base-load trace and a stochastic variation model (e.g., Gaussian noise $\pm 5\%$).

#### Scenario: Stochastic load generation
- **Given** a base load of 100kW for hour $t$
- **When** stochastic mode is enabled
- **Then** the returned load $L_t$ is sampled from $\mathcal{N}(100, 5^2)$.

### Requirement: PV Generation Physics
PV generation SHALL be calculated as $P_{PV} = P_{max} \cdot \frac{I_{actual}}{I_{standard}} \cdot \eta_{panel}$, where $I$ is irradiance.

#### Scenario: Cloud coverage effect
- **Given** a solar irradiance trace with sudden drop from 800 $W/m^2$ to 200 $W/m^2$
- **When** the PV module calculates hourly generation
- **Then** the generated power $P_{PV}$ drops proportionally, affecting the net load.

### Requirement: Battery State-of-Charge (SoC) Dynamics
The battery module SHALL implement the equation $SoC_{t+1} = SoC_t + \frac{P_{batt, t} \cdot \Delta t \cdot \eta}{E_{capacity}}$, where $\eta$ is efficiency (charge/discharge specific).

#### Scenario: Efficiency loss during charging
- **Given** $SoC_t=0.5$, $E_{capacity}=100kWh$, $\eta_{charge}=0.9$
- **When** a charge action of 10kW is applied for 1 hour
- **Then** $SoC_{t+1} = 0.5 + (10 \cdot 1 \cdot 0.9 / 100) = 0.59$.

### Requirement: Battery Power Constraints
The environment SHALL enforce maximum charge rate ($P_{c,max}$) and discharge rate ($P_{d,max}$) boundaries.

#### Scenario: Action exceeding power limit
- **Given** $P_{c,max}=50kW$
- **When** the agent requests a charge action of 80kW
- **Then** the environment clips the actual battery power to 50kW and reports the clipped value in `info`.

### Requirement: Power Balance and Grid Interaction
The environment SHALL calculate Grid Import/Export as $P_{grid} = L_{DC} + P_{EV} + P_{batt} - P_{PV}$, where $P_{batt} > 0$ for charging.

#### Scenario: Net surplus to grid
- **Given** $L_{DC}=50$, $P_{PV}=100$, $P_{batt}=-20$ (discharging)
- **When** power balance is computed
- **Then** $P_{grid} = 50 + 0 - 20 - 100 = -70kW$ (exporting to grid).

### Requirement: Battery Health (SOH) Proxy
The environment SHALL track a State-of-Health (SoH) proxy using the Ampere-hour (Ah) throughput method: $\Delta SOH \propto \int |I_{batt}| dt$.

#### Scenario: Degradation increment
- **Given** a discharge action of 50kW for 1 hour
- **When** the step completes
- **Then** the total throughput is incremented by 50kWh, and SoH is reduced by a predefined factor $\alpha$.

### Requirement: EV Charging Session Management
If enabled, the EV module SHALL manage arrival/departure events and track `energy_to_go` and `time_to_go`.

#### Scenario: EV Arrival
- **Given** a Poisson arrival process for EVs
- **When** an EV arrives at hour $t$ with demand 20kWh and deadline $t+4$
- **Then** the state vector updates to include these two new variables for the next 4 hours.
