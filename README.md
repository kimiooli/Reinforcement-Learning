# Reinforcement Learning

Implementation and experimental analysis of classical
reinforcement learning algorithms in discrete
decision-making environments.

This project explores how agents estimate value
functions, improve policies, and learn through
interaction with their environments.

Developed as part of the Artificial Intelligence
course at Sharif University of Technology.

## Objectives

- Understand sequential decision-making.
- Compare model-based and model-free methods.
- Study policy evaluation and improvement.
- Explore the exploration-exploitation trade-off.
- Compare on-policy and off-policy learning.

## Implemented Algorithms

| Category | Algorithms |
|---|---|
| Dynamic Programming | Value Iteration, Policy Iteration |
| Prediction | First-Visit Monte Carlo, TD(0) |
| Control | Q-Learning, SARSA |
| Exploration | Epsilon-Greedy |

## Environments

- FrozenLake
- Windy Gridworld
- Discrete value-prediction experiments

## Experiments

The notebook explores:

- Value-function estimation
- Policy convergence
- Prediction error
- Learning curves
- Policy visualization
- Agent performance and success rates

## Technologies

- Python
- NumPy
- Matplotlib
- Gymnasium
- Pillow
- Jupyter Notebook

## Installation

Install the required dependencies:

    python -m pip install -r requirements.txt

Launch Jupyter Notebook:

    jupyter notebook

Open `reinforcement_learning.ipynb`
and execute the cells sequentially.

## Project Files

- `reinforcement_learning.ipynb` —
  Implementations, experiments, and visualizations.
- `requirements.txt` —
  Python dependencies.

## Academic Context

Artificial Intelligence — CE417
Sharif University of Technology

This repository contains an academic implementation
of reinforcement learning methods.
