# Model-Based Reinforcement Learning for Autonomous Parking

Course: 24-784 Trustworthy AI Autonomy

Focus: Model-Based Reinforcement Learning (MBRL), PyTorch, GPyTorch

Environment: ```highway-env``` (Parking scenario)

This project builds that "mental model" for the computer:

**The Mental Simulator (MBRL):** We don't just let the AI crash a thousand times to learn. We teach it to predict what will happen if it takes an action. It asks itself, "If I steer left, where will I be in one second?"

**The Planning**: Once it can predict the future, it plans a sequence of moves to get into the parking spot without hitting obstacles.

**The Goal**: The AI controls the gas pedal and steering wheel to maneuver a vehicle into a specific spot with the correct angle (heading).

## 🚀 Project Description

This project explores Model-Based Reinforcement Learning (MBRL). Unlike model-free methods that learn policies directly from trial and error, MBRL explicitly learns the dynamics of the environment to plan actions.

**Key Objectives:**

1. Modeling Dynamics: Implement the missing code for probabilistic dynamics models using PyTorch (Deep Neural Networks) and GPyTorch (Gaussian Processes).

2. Control & Planning: Use these learned models to control a vehicle in the highway-env simulator.

3. Parking Task: Successfully navigate the parking-v0 environment to a goal location and heading.

## 🛠️ Installation & Requirements

This project relies on specific reinforcement learning and probabilistic modeling libraries.

Core Dependencies:
```
Python 3.x
PyTorch (Neural Network framework)
GPyTorch (Gaussian Processes for uncertainty estimation)
highway-env (The driving simulator)
```
### Installation:
```bash
pip install torch torchvision
pip install gpytorch
pip install highway-env
pip install gym
```
📂 Project Structure
Since this project centers around a Jupyter Notebook, the structure is streamlined:
```bash
├── notebooks/
│   └── P2.ipynb            # The main homework notebook (Code implementation here)
├── models/                 # (Optional) Saved PyTorch/GPyTorch model checkpoints
├── outputs/                # Videos or plots of the parking agent
└── README.md
```
## Tasks

1. Dynamics Modeling (The "Brain")

You will implement the code that allows the agent to predict the outcome of its actions.

- Task: Fill in the missing PyTorch/GPyTorch code to define how the state (car position, velocity) changes based on actions (steering, acceleration).
- Why: The agent needs to know the "laws of physics" of the simulator to plan effectively.

2. Parking Simulation (The "Test")

You will deploy your algorithms in the parking-v0 environment.

- Goal: The vehicle must reach the target coordinates with the correct orientation.

- Inputs: The agent controls: 1. Throttle (Acceleration/Braking) 2. Steering Angle

