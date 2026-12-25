Double DQN on LunarLander-v3

Project Overview

This project implements the Double Deep Q-Network (Double DQN) algorithm using PyTorch and Gymnasium.

The goal is to train an agent to land a spacecraft safely in the LunarLander-v3 environment.

Algorithm

Double DQN uses two neural networks:

Online Network: Selects the best action.

Target Network: Evaluates the selected action.

This approach helps reduce overestimation of Q-values.

Environment

LunarLander-v3

Gymnasium

PyTorch

Training Parameters

Learning Rate: 0.0005

Gamma: 0.99

Batch Size: 64

Replay Buffer Capacity: 100000

Minimum Buffer Size: 2000

Maximum Episodes: 1200

Maximum Steps: 1000

Number of Seeds: 5

Experimental Results

Seed

Final Mean Reward

Solved Episode

42

200.64

443

123

200.45

424

2024

200.03

416

7

200.74

423

99

200.36

522

Overall Mean Reward: 200.44

Standard Deviation: 0.25

Successful Runs: 5 out of 5

The success criterion is an average reward of at least 200 over the last 100 training episodes.

Installation

Install the required libraries:

pip install torch gymnasium[box2d] numpy matplotlib

How to Run

Run the main Python file:

python main.py

Project Files

main.py: Main implementation of Double DQN.

README.md: Project description and experimental results.

Author

Double DQN LunarLander Project
