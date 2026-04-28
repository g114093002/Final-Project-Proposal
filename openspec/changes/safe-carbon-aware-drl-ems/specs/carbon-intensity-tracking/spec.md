## ADDED Requirements

### Requirement: Real-time carbon intensity data fetching
The system SHALL provide a mechanism to fetch real-time carbon intensity data for the local energy grid.

#### Scenario: Successful data retrieval
- **WHEN** the system requests real-time carbon intensity data
- **THEN** it receives a numeric value representing gCO2eq/kWh for the current time window

### Requirement: Carbon intensity forecasting
The system SHALL support fetching forecasted carbon intensity data for a 24-hour look-ahead window.

#### Scenario: Successful forecast retrieval
- **WHEN** the system requests a 24-hour carbon intensity forecast
- **THEN** it receives a time-series of predicted carbon intensity values
