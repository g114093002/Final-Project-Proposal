## Context

The current EMS implementation is a traditional rule-based system or a standard DRL agent that lacks carbon awareness and rigorous safety guarantees. This design introduces a constrained reinforcement learning approach to handle multi-objective optimization (carbon, cost, safety) in a dynamic grid environment.

## Goals / Non-Goals

**Goals:**
- Implement a Safe DRL agent using Constrained Policy Optimization (CPO) or Lagrangian-PPO.
- Integrate a Carbon Intensity API client for real-time and forecasted data.
- Develop a modular Safety Monitor that can be used both during training and inference.
- Define a multi-objective reward function.

**Non-Goals:**
- Developing a new DRL algorithm from scratch (will use stable-baselines3 or Ray Rllib as a base).
- Real-time hardware integration (focus is on simulation and digital twin).
- Complex grid forecasting (will use external API data).

## Decisions

### 1. DRL Algorithm: Lagrangian-PPO
- **Decision**: Use Proximal Policy Optimization (PPO) with Lagrangian multipliers for constraint handling.
- **Rationale**: PPO is stable and well-documented. Lagrangian multipliers provide a flexible way to handle soft and hard constraints without the complexity of CPO's second-order optimization.
- **Alternatives**: CPO (too computationally expensive), Penalized Reward (hard to tune for strict safety).

### 2. Safety Mechanism: Safety Layer + Penalty
- **Decision**: Use a combination of a reward penalty for "soft" safety and an action-correction layer for "hard" safety (e.g., preventing battery overcharge).
- **Rationale**: Ensures the agent learns safe behavior while providing a failsafe for critical limits.
- **Alternatives**: Pure penalty (may still violate limits during exploration).

### 3. Carbon Data Source: Carbon Intensity API (e.g., National Grid ESO or similar)
- **Decision**: Implement a pluggable client interface for carbon data.
- **Rationale**: Allows switching between different regional data providers easily.

## Risks / Trade-offs

- **[Risk] Reward Sparsity** → **Mitigation**: Use reward shaping to provide incremental signals for carbon and safety improvements.
- **[Risk] Constraint Conflict** → **Mitigation**: Define a hierarchy of constraints where safety (hard limits) always overrides carbon/cost optimization.
- **[Risk] Forecast Uncertainty** → **Mitigation**: Include uncertainty margins in the safety monitor and agent observation space.
