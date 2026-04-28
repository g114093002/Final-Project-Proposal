## System Overview

The system is a hierarchical control architecture. At the top level, a **Safe Carbon-Aware DRL Agent** (Lagrangian-PPO) makes hourly dispatch decisions. These decisions pass through a **Safety Layer** (Hard Constraint Clipping) before being executed in the **Microgrid Simulation Environment**. The environment feeds back rewards and constraint costs to the agent for policy updates.

## Data Flow

1.  **Registry**: Loads CSV traces for Price, Carbon, PV, and DC Load.
2.  **Environment**: Maintains state $(SoC, SoH, t)$.
3.  **Agent**: Receives normalized observation $s_t \in [0,1]^n$.
4.  **Policy**: Outputs mean $\mu$ and std $\sigma$ for a Gaussian action distribution.
5.  **Safety Layer**: Clips sampled action $a_t$ to ensure physical feasibility.
6.  **Simulation**: Calculates power balance, reward, and constraint signals.
7.  **Update**: Lagrangian multiplier $\lambda$ and policy parameters $\theta$ are updated via dual gradient descent and PPO clipping respectively.

## Environment Model (Mathematical Details)

### 1. Battery Dynamics
$SoC_{t+1} = SoC_t + \left( \mathbb{I}_{a_t \ge 0} \cdot \eta_c \cdot a_t \cdot P_{max} + \mathbb{I}_{a_t < 0} \cdot \frac{1}{\eta_d} \cdot a_t \cdot P_{max} \right) \cdot \frac{\Delta t}{E_{cap}}$
Where:
-   $\eta_c = 0.95$ (Charging Efficiency)
-   $\eta_d = 0.95$ (Discharging Efficiency)
-   $a_t \in [-1, 1]$

### 2. Battery Health (Degradation)
$\Delta SoH_t = \gamma \cdot \frac{|P_{batt, t}| \cdot \Delta t}{E_{cap}}$
Cost of degradation: $C_{deg} = \Delta SoH_t \cdot Cost_{battery\_replacement}$

### 3. Grid Power Balance
$P_{grid, t} = L_{DC, t} + P_{EV, t} + P_{batt, t} - P_{PV, t}$
-   If $P_{grid, t} > 0$: Energy is imported from the grid.
-   If $P_{grid, t} < 0$: Surplus energy is exported (may receive export credit or 0).

## CMDP Formulation

### State Vector $s_t$ (n=12+)
-   $sin(2\pi t / 24), cos(2\pi t / 24)$ (Time)
-   $price_t, price_{t+1}, price_{t+2}$ (Price Lookahead)
-   $carbon_t, carbon_{t+1}$ (Carbon Lookahead)
-   $P_{PV, t}$ (Current PV)
-   $L_{DC, t}$ (Current DC Load)
-   $SoC_t$ (Current Battery SoC)
-   $SoH_t$ (Current Battery Health)
-   (Optional) $EV_{energy}, EV_{time}$

### Action $a_t$
Continuous value in $[-1, 1]$, mapped to $[-P_{max}, P_{max}]$.

### Reward $R_t$
$R_t = -(k_1 \cdot P_{grid, t}^+ \cdot price_t + k_2 \cdot P_{grid, t}^+ \cdot carbon_t + k_3 \cdot C_{deg} + k_4 \cdot C_{unmet})$
Where $P_{grid}^+ = \max(0, P_{grid})$.

## Safe DRL: Lagrangian-PPO

### Objective
$\max_{\theta} \mathbb{E}_{\pi_\theta} [ \sum \gamma^t R_t ] \text{ s.t. } \mathbb{E}_{\pi_\theta} [ \sum \gamma^t c_t ] \le D$
Where $c_t = 1$ if $SoC_t \notin [SoC_{min}, SoC_{max}]$, else 0.

### Lagrangian Function
$\mathcal{L}(\theta, \lambda) = J_R(\theta) - \lambda (J_c(\theta) - D)$

### Update Steps
1.  **Policy Update**: Use PPO's surrogate loss with an augmented advantage: $A_{aug} = A_R - \lambda A_c$.
2.  **Multiplier Update**: $\lambda_{k+1} = \max(0, \lambda_k + \alpha_\lambda (J_c(\theta) - D))$.

## Safety Layer (Heuristic Guardrail)
Before the action is executed:
$a_{safe} = \min( a_{agent}, \frac{(SoC_{max} - SoC_t) \cdot E_{cap}}{\eta_c \Delta t P_{max}} )$ (Charging clip)
$a_{safe} = \max( a_{agent}, -\frac{(SoC_t - SoC_{min}) \cdot E_{cap} \cdot \eta_d}{\Delta t P_{max}} )$ (Discharging clip)

## Baseline Design
-   **Rule-based TOU**: Charge if $hour \in [0,6]$, Discharge if $hour \in [18,22]$.
-   **Carbon-Greedy**: $a_t = -1$ if $carbon_t > \mu_{carbon}$, else $a_t = 1$.
-   **Price-Greedy**: $a_t = -1$ if $price_t > \mu_{price}$, else $a_t = 1$.

## Risks and Assumptions
-   **Assumption**: Data center load is non-shiftable (critical infrastructure).
-   **Risk**: Lagrangian $\lambda$ instability. *Mitigation*: Use a very small learning rate for $\lambda$ and Adam optimizer.
-   **Risk**: Overfitting to specific year's data. *Mitigation*: Use 5-fold cross-validation across multiple years of traces.
