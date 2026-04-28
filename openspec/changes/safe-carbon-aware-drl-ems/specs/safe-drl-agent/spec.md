## ADDED Requirements

### Requirement: Safety-constrained policy optimization
The DRL agent SHALL optimize its policy while strictly adhering to safety constraints defined by the EMS safety monitor.

#### Scenario: Agent respects battery SOC limits
- **WHEN** the agent proposes a charging action that would exceed the battery State of Charge (SOC) upper limit
- **THEN** the policy optimization process or a safety layer SHALL modify or penalize the action to maintain SOC within limits

### Requirement: Lagrangian-based constrained learning
The system SHALL implement a Lagrangian multiplier method to dynamically balance reward maximization and constraint satisfaction.

#### Scenario: Dynamic adjustment of safety penalty
- **WHEN** safety violations occur during training
- **THEN** the Lagrangian multiplier SHALL increase to prioritize safety in subsequent policy updates
