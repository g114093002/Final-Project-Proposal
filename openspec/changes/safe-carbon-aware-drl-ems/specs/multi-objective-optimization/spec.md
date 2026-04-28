## ADDED Requirements

### Requirement: Carbon-aware reward integration
The reward function SHALL incorporate a carbon intensity component that penalizes energy consumption during high-intensity periods.

#### Scenario: Agent shifts load to low-carbon window
- **WHEN** carbon intensity is forecasted to be low in 4 hours and high now
- **THEN** the reward function SHALL incentivize the agent to defer non-critical energy consumption to that 4-hour mark

### Requirement: Weighted multi-objective balancing
The system SHALL allow for configurable weights between carbon reduction, operational cost, and safety margin.

#### Scenario: Prioritizing carbon over cost
- **WHEN** the user sets the 'carbon_weight' higher than the 'cost_weight'
- **THEN** the DRL agent SHALL prefer low-carbon energy sources even if they are slightly more expensive
