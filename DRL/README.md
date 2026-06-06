# Deep Reinforcement Learning - Assignment 1

**Group 91**  
BITS Pilani - Work Integrated Learning Programmes (WILP)

---

## Overview

This repository contains solutions for Assignment 1 of the Deep Reinforcement Learning course. The assignment consists of two independent parts:

- **Part #1 - MAB**: Adaptive Treatment Recommendation System using Multi-Armed Bandit Learning
- **Part #2 - DP**: Autonomous Drone Rescue Using Dynamic Programming

Both solutions are implemented as Jupyter notebooks with comprehensive documentation, visualizations, and analysis.

---

## Project Structure

```
DRL/
├── MAB_Solution.ipynb    # Multi-Armed Bandit solution (5 marks)
├── DP_Solution.ipynb     # Dynamic Programming solution (5 marks)
├── requirements.txt       # Python dependencies
└── README.md             # This file
```

---

## Requirements

### Python Version
- Python 3.10+ (tested with Python 3.10.11)

### Dependencies
```bash
numpy>=1.24.0
pandas>=2.0.0
matplotlib>=3.7.0
```

Install dependencies:
```bash
pip install -r requirements.txt
```

---

## Group Configuration

All parameters are derived from **Group Number = 91**:

### MAB Parameters
- **Number of medicines (K)**: (91 mod 3) + 5 = 6
- **Hidden success probabilities**: P_i = 0.4 + ((91+i) mod 6) × 0.07
- **Number of patients**: 1000
- **Severity range**: 1-5 (mild to critical)

### DP Parameters
- **Grid size**: 5×5 (last digit 1 ∈ [0-4])
- **Max battery**: 15 (last digit is odd)
- **Wind probability**: 20% (last digit 1 ∈ [0-4])
- **Max steps**: 50
- **Rescue targets**: 2
- **Charging stations**: 1
- **Danger zones**: 3
- **Blocked cells**: 2

---

## Part #1 - MAB: Adaptive Treatment Recommendation System

### Problem Statement
A hospital evaluates multiple medicines for treating a chronic disease where patient responses vary due to hidden factors (age, immunity, genetics, severity). The goal is to develop an intelligent recommendation system that learns from patient outcomes and progressively identifies the optimal medicine.

### Tasks Implemented

#### Task 1 - Dataset Design (1 Mark)
- Synthetic patient dataset generation with reproducible seeds
- 1000 patients with severity scores (1-5)
- 6 medicines with hidden success probabilities
- Utility reward calculation based on clinical outcome and severity

#### Task 2 - Immediate Exploitation Strategy (1 Mark)
- Greedy strategy: test each medicine 10 times, then exploit best performer
- 1000 patient simulation
- Cumulative reward evaluation

#### Task 3 - Controlled Clinical Trial Strategy (1.5 Marks)
- Epsilon-Greedy strategy with 10% exploration
- Analysis of exploration rates: 1%, 10%, 50%
- Three-panel comparison visualization

#### Task 4 - Confidence-Based Strategy (1 Mark)
- UCB1 (Upper Confidence Bound) algorithm implementation
- Adaptive exploration-exploitation balance
- Cumulative reward evaluation

#### Task 5 - Comparative Analysis (0.5 Marks)
- Cumulative Reward vs Number of Patients graph
- Performance comparison across all strategies
- Answers to 4 comparative questions
- 3-5 sentence summary with recommendations

### Key Features
- Reproducible dataset with `random.seed(91)` and `np.random.seed(91)`
- Comprehensive strategy implementations with extensive documentation
- Visualizations: cumulative reward plots, epsilon comparison, arm selection analysis
- Detailed analysis and interpretation of results

---

## Part #2 - DP: Autonomous Drone Rescue

### Problem Statement
Design and implement a reinforcement learning agent using dynamic programming to compute an optimal policy for an autonomous rescue drone operating in a disaster zone. The drone must rescue civilians while managing battery, avoiding danger zones, and reaching charging stations.

### Tasks Implemented

#### Section 1 - Custom Environment (1 Mark)
- Custom grid-world MDP environment with `reset()`, `step()`, `render()`
- Battery management system
- Rescue target collection (targets disappear after rescue)
- Stochastic wind zones (20% probability of random direction change)
- Charging stations with battery refill
- Danger zones with penalty rewards
- Blocked cells (obstacles)
- State representation: 5-tuple (row, col, battery, rescue_mask, step)

#### Section 2 - Dynamic Programming Solution (2 Marks)
- Value Iteration algorithm implementation
- State space enumeration via BFS
- Optimal value function V*(s) and policy π*(s) computation
- Convergence threshold: θ = 10⁻³
- Convergence analysis: iterations, runtime, final delta
- Delta history tracking and visualization

#### Section 3 - Policy Visualisation (1 Mark)
- Optimal policy visualization with directional arrows
- Grid overlays showing rescue sequence
- Charging behavior analysis
- Danger zone avoidance patterns
- Greedy trajectory extraction and visualization

#### Section 4 - State-Value Analysis (1 Mark)
- Heatmap visualization of V*(s) for state space slices
- Analysis at multiple battery levels
- Pattern interpretation and explanation

#### Section 5 - DP Scalability Discussion (1 Mark)
- Curse of Dimensionality explanation
- State space growth analysis (10×10 grid, more targets, dynamic weather)
- Deep RL methods discussion
- Real-world autonomous drone system applications

### Key Features
- Fully custom MDP environment with all required dynamics
- Stochastic wind transitions correctly implemented
- Comprehensive visualizations: policy arrows, value heatmaps, trajectories
- Detailed scalability analysis and discussion

---

## Execution Instructions

### Running the Notebooks

1. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

2. **Open Jupyter Notebook**:
   ```bash
   jupyter notebook MAB_Solution.ipynb
   # or
   jupyter notebook DP_Solution.ipynb
   ```

3. **Execute cells sequentially**:
   - Each notebook is organized with clear section headers
   - All cells should be executed in order
   - Outputs will be generated automatically

### Virtual Lab Execution

As per assignment requirements:
- Both notebooks print execution timestamp and Virtual Machine ID at the top
- Screenshots with timestamps must be captured during virtual lab execution
- Both notebooks were executed on: `ANTA-GPU-Intel-01`

---

## Outputs and Results

### MAB Solution Outputs
- Dataset configuration (group number, medicines, probabilities)
- First 10 dataset rows
- Cumulative reward plots for each strategy
- Epsilon comparison plots (1%, 10%, 50%)
- Arm selection analysis
- Comparative analysis with answers to 4 questions
- Final summary table

### DP Solution Outputs
- Grid layout visualization
- State space description
- Environment demonstration (reset, step, render)
- Stochastic transition demonstration
- Convergence curve plot
- Policy visualizations at multiple battery levels
- Value heatmaps
- Trajectory visualization
- Scalability discussion with quantitative analysis

---

## Code Quality

- **Documentation**: Extensive docstrings for every function and class
- **Comments**: Detailed inline comments explaining logic and design decisions
- **Reproducibility**: Random seeds set for consistent results
- **Modularity**: Clean separation of concerns (environment, strategies, analysis, visualization)
- **Type Hints**: Function signatures include type annotations

---

## Assignment Compliance

✓ Two separate solution files (MAB and DP)  
✓ Comments and descriptions for every function/operation  
✓ Timestamp and Virtual Machine ID printed at notebook top  
✓ Group number (91) used for all parameter derivations  
✓ All tasks implemented as per assignment specification  
✓ Visualizations and analysis included  
✓ Comparative summaries provided  

---

## Team Contribution

### Team Members
| Name | Email | ID |
|------|-------|-----|
| Darshan L S | 2025aa05828@wilp.bits-pilani.ac.in | 2025aa05828 |
| RANJITA PATEL | 2025ab05117@wilp.bits-pilani.ac.in | 2025ab05117 |
| SAIKAT KUMAR MALLICK | 2025aa05556@wilp.bits-pilani.ac.in | 2025aa05556 |
| SPOORTHY N KUMAR | 2025ab05027@wilp.bits-pilani.ac.in | 2025ab05027 |
| SIHAAM S | 2025aa05354@wilp.bits-pilani.ac.in | 2025aa05354 |

### MAB Solution
| Member | Responsibility |
|--------|----------------|
| Darshan L S | Task 1 — Dataset Design and Environment Setup |
| RANJITA PATEL | Task 2 — Immediate Exploitation (Greedy) Strategy |
| SAIKAT KUMAR MALLICK | Task 3 — Epsilon-Greedy Controlled Clinical Trial |
| SPOORTHY N KUMAR | Task 4 — UCB1 Confidence-Based Strategy + Task 5 Comparative Analysis |

### DP Solution
| Member | Responsibility |
|--------|----------------|
| Darshan L S | Section 1 — Custom Environment Design and State/Action Representation |
| RANJITA PATEL | Section 2 — Value Iteration Implementation and Convergence Analysis |
| SAIKAT KUMAR MALLICK | Section 3 — Policy Visualisation and Trajectory Analysis |
| SPOORTHY N KUMAR | Section 4 — State-Value Analysis + Section 5 — DP Scalability Discussion |

