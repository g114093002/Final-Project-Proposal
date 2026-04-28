## ADDED Requirements

### Requirement: Rule-Based TOU Baseline
The evaluation framework SHALL include a Time-Of-Use (TOU) rule-based baseline that charges during off-peak and discharges during peak price hours.

#### Scenario: TOU baseline action
- **Given** the current hour is an off-peak hour and battery is not full
- **When** the TOU baseline is queried for an action
- **Then** it outputs a maximum charge action.

### Requirement: Price-Greedy Baseline
The evaluation framework SHALL include a Price-Greedy baseline that solely minimizes current hour electricity cost without considering carbon.

#### Scenario: Price-greedy action
- **Given** the current electricity price is very high but carbon intensity is low
- **When** the Price-Greedy baseline acts
- **Then** it fully discharges the battery to avoid buying expensive grid power.

### Requirement: Carbon-Greedy Baseline
The evaluation framework SHALL include a Carbon-Greedy baseline that solely minimizes current hour carbon emissions without considering price.

#### Scenario: Carbon-greedy action
- **Given** the current carbon intensity is very high but electricity price is low
- **When** the Carbon-Greedy baseline acts
- **Then** it fully discharges the battery to avoid importing dirty grid power.

### Requirement: Renewable-First Baseline
The evaluation framework SHALL include a Renewable-First baseline that attempts to absorb all excess PV and supply all load from PV/Battery before using the grid.

#### Scenario: Renewable-first action
- **Given** there is 50 kW of excess PV generation
- **When** the Renewable-First baseline acts
- **Then** it charges the battery with exactly 50 kW to prevent grid export.

### Requirement: Standard PPO Baseline
The evaluation framework SHALL include a Standard PPO baseline trained solely on the primary reward without explicit safety constraints.

#### Scenario: Evaluating Standard PPO
- **Given** a testing dataset
- **When** the Standard PPO baseline is evaluated
- **Then** its total cost, carbon, and number of SoC violations are recorded for comparison.

### Requirement: Testing on Unseen Data
The evaluation MUST be conducted on a test dataset (e.g., a specific month or year) that was not used during the training phase.

#### Scenario: Evaluating generalization
- **Given** the agent was trained on 2022 data
- **When** the final evaluation is run
- **Then** it uses 2023 data to simulate the environment and calculate metrics.
