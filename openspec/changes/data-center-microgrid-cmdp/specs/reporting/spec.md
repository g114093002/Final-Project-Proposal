## ADDED Requirements

### Requirement: Total Electricity Cost Metric
The reporting module SHALL calculate and report the total electricity cost over the evaluation period for all agents.

#### Scenario: Aggregating costs
- **Given** an evaluation run completes 720 hourly steps
- **When** the reporting module processes the logs
- **Then** it calculates the sum of all hourly electricity costs.

### Requirement: Total Carbon Emission Metric
The reporting module SHALL calculate and report the total carbon emissions over the evaluation period for all agents.

#### Scenario: Aggregating emissions
- **Given** an evaluation run completes
- **When** the reporting module processes the logs
- **Then** it calculates the sum of all hourly carbon emissions.

### Requirement: SoC Violation Count Metric
The reporting module MUST calculate the total number of hours where the battery SoC violated the defined safety limits.

#### Scenario: Counting violations
- **Given** a log of hourly SoC values
- **When** the reporting module analyzes the data
- **Then** it counts how many times the SoC fell below 10% or exceeded 95%.

### Requirement: Visualizing System Dynamics
The report SHALL include time-series plots showing the 48-hour operational dynamics (Load, PV, Battery Power, Grid Power, SoC, Price, Carbon).

#### Scenario: Plotting dynamics
- **Given** a 48-hour segment of evaluation data for the proposed agent
- **When** the plotting function is called
- **Then** it generates a multi-subplot figure illustrating the agent's behavior relative to price and carbon signals.

### Requirement: Pareto Frontier Visualization
The report SHOULD include a scatter plot illustrating the trade-off (Pareto frontier) between cost and carbon emissions across all baselines and the proposed agent.

#### Scenario: Plotting trade-offs
- **Given** the total cost and total carbon metrics for all 6 controllers
- **When** the Pareto plotting function is called
- **Then** it generates a scatter plot with Cost on the x-axis and Carbon on the y-axis, highlighting the performance of the proposed safe PPO.

### Requirement: Reward Convergence Plot
The report SHALL include learning curves showing the convergence of the primary reward and the constraint penalty over training episodes.

#### Scenario: Plotting learning curves
- **Given** the TensorBoard log data from the training phase
- **When** the convergence plotting function is called
- **Then** it generates a plot showing episode reward increasing and constraint violations decreasing over time.
