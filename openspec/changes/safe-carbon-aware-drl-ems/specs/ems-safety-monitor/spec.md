## ADDED Requirements

### Requirement: Real-time safety boundary enforcement
The system SHALL monitor the state of the EMS (e.g., battery SOC, power flow) and enforce strict safety boundaries.

#### Scenario: Immediate action override for safety
- **WHEN** an action is about to violate a safety constraint (e.g., over-current)
- **THEN** the safety monitor SHALL override the action with a safe alternative (e.g., zero power flow)

### Requirement: Safety violation logging
The system SHALL log all instances where a safety constraint was approached or violated.

#### Scenario: Logging a near-violation
- **WHEN** the battery SOC reaches within 5% of its lower limit
- **THEN** the safety monitor SHALL record a warning event with the timestamp and current state
