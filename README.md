# 🧠 Intelligent Traffic Signal Control using SUMO + Neural Networks

Author: Sakibul Islam Sakib  
Field: Intelligent Transportation Systems (ITS)  
Tools: SUMO 1.26.0, Python, TraCI, Neural Networks  
OS: Windows  
GPU: NVIDIA (available)

---

## 1. Research Vision

This research aims to design a **fully decentralized, learning-based traffic signal control system** where:

- Each traffic signal acts as an **intelligent agent**
- Signals communicate with neighboring signals
- No rule-based logic is used
- Decisions are made purely via Neural Networks / Reinforcement Learning
- Emergency vehicles receive absolute priority
- The system adapts to peak/off-peak patterns automatically

---

## 2. Simulation Environment

- Simulator: **SUMO**
- Network built using: **NetEdit (GUI)**
- Control via: **Python + TraCI**
- Multi-intersection urban grid network

Files:
- `LaneGui.net.xml` → Road network
- `routes.rou.xml` → Vehicle routes
- `LaneGui.sumocfg` → SUMO configuration
- `day3_control.py` → Python TraCI control

---

## 3. Neural Network Concept (Core Idea)

### 3.1 Agent Definition

Each **traffic signal = one agent**

Agent responsibilities:
- Observe traffic state
- Decide next signal phase
- Communicate with neighboring agents

This forms a **Multi-Agent Learning System**.

---

## 4. State Space (Mathematical Definition)

For signal \( i \) at time \( t \):

\[
s_i(t) = [
q_1(t), q_2(t), ..., q_n(t),\;
w_1(t), w_2(t), ..., w_n(t),\;
p(t),\;
e(t)
]
\]

Where:
- \( q_k(t) \): queue length on lane \( k \)
- \( w_k(t) \): average waiting time on lane \( k \)
- \( p(t) \): current signal phase
- \( e(t) \): emergency vehicle indicator (binary)

State dimension depends on number of incoming lanes.

---

## 5. Action Space

\[
a_i(t) \in \{0,1,2,...,P-1\}
\]

Where:
- Each action corresponds to a **traffic light phase**
- \( P \) = total number of valid signal phases

Actions include:
- Switch phase
- Extend green time
- Hold current phase

---

## 6. Reward Function (Key Contribution)

The reward is designed to minimize congestion and delay:

\[
R_i(t) = -\alpha \sum_k q_k(t)
          -\beta \sum_k w_k(t)
          -\gamma \cdot \text{phase\_change\_penalty}
          +\delta \cdot \text{emergency\_priority}
\]

Where:
- \( \alpha, \beta, \gamma, \delta \) are tunable weights
- Emergency vehicles yield high positive reward

---

## 7. Neural Network Architecture

### 7.1 Base Model (Phase Selector)

- Input layer: State vector \( s_i(t) \)
- Hidden layers: Fully Connected (ReLU)
- Output layer: Q-values for each phase

\[
Q(s,a;\theta)
\]

### 7.2 Learning Method (Planned)

- Deep Q-Network (DQN)
- Later extension: Multi-Agent PPO / Graph Neural Network (GNN)

---

## 8. Multi-Agent Coordination (Future)

Signals exchange compressed state info:

\[
\hat{s}_i(t) = [s_i(t), s_{neighbors}(t)]
\]

This allows:
- Green wave formation
- Congestion anticipation
- Distributed intelligence

---

## 9. Emergency Vehicle Handling

- Vehicles marked with special type
- Detected via TraCI
- Override signal decision:

\[
a_i(t) = \arg\max \text{priority}(e(t))
\]

Ensures zero-stop corridor.

---

## 10. Current Progress (Day-wise)

### Day 1
- SUMO installation
- NetEdit basics
- Simple grid network

### Day 2
- Vehicle & route creation
- Debugged route-edge mismatch
- GUI-based demand modeling

### Day 3
- Multi-intersection network
- Traffic light creation
- TraCI connection successful
- Traffic lights detected:
  (J0, J1, J2, J3, J4, J5)

---

## 11. Current Issues

- Signals are static
- Vehicles follow predefined routes
- No learning-based control yet

---

## 12. Day 4 Plan (Next Step)

1. Disable static TLS programs
2. Control signal phases via Python
3. Read lane queue lengths
4. Implement first adaptive logic
5. Prepare RL-compatible state-action loop

---

## 13. Long-Term Roadmap

- Week 1: Adaptive signal control
- Week 2: RL (DQN)
- Week 3: Multi-agent coordination
- Week 4: Results + paper draft

---

## 14. Instruction for AI Assistants

Read this file fully before responding.
Assume continuation from Day 4.
Focus on research-grade solutions.
Avoid beginner explanations unless requested.

---

## Status: 🚧 Research in Progress
