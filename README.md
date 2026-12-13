# Autonomous Lunar Landing — DQN vs PPO

## Overview
This project trains and compares Deep Reinforcement Learning agents to land a spacecraft safely in the Gymnasium **LunarLander** environment, balancing stability, precision, and fuel consumption (CentraleSupélec, March 2025).

<div align="center">
  <img src="figures/env.gif" alt="Lunar Lander RL Agent" height="200"/>
</div>div>

## Implemented Agents
We implemented and compared two RL algorithms on the LunarLander environment:
- **DQN (Deep Q-Network)**: Value-based discrete control with experience replay and target networks.
- **PPO (Proximal Policy Optimization)**: Policy-gradient optimization with clipped surrogate objective for stable training.

## Repository Structure
```text
LunarLander-RL-Project/
├── DQN Implementation.ipynb      # DQN training, evaluation, and curves
├── PPO implementation.ipynb      # PPO training and experiments
├── PPO solution Cyrielle.ipynb   # Alternative PPO implementation (co-author contribution)
├── Project Presentation.pdf      # Slide deck with results and analysis
├── RL_Lunar_Lander__Poster.pdf   # Summary poster
├── figures/                      # Training curves and environment GIF
├── models/                       # Saved model weights
├── requirements.txt
└── README.md
```

## Installation & Usage
```bash
git clone https://github.com/ClementLptr/LunarLander-RL-Project
cd LunarLander-RL-Project
pip install -r requirements.txt
jupyter notebook
```
Run `DQN Implementation.ipynb` or `PPO implementation.ipynb` to reproduce training and evaluation plots.

## Key Takeaways
- Compared **DQN** and **PPO** on learning speed, training stability, and final landing performance (see notebooks, `Project Presentation.pdf`, and `RL_Lunar_Lander__Poster.pdf`).
- Explored exploration–exploitation schedules, hyperparameter sensitivity, and reward dynamics in continuous-state / discrete-action control.

---
**Authors**: Clément Leprêtre ([LinkedIn](https://www.linkedin.com/in/clement-lepretre)), Cyrielle Théobald




































