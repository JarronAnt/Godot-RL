# ReadMe Template

## Project Title: [Insert Project Name Here]

**Description:**

[Provide a brief and clear description of the project.  What does it do? What problem does it solve?]

## Table of Contents

1.  [Getting Started](#getting-started)
2.  [Features](#features)
3.  [Usage](#usage)
4.  [Contributing](#contributing)
5.  [License](#license)
6.  [Credits](#credits)

## Getting Started

### Prerequisites

[List any software, libraries, or dependencies required to run this project. Be specific, including versions if necessary.]

### Installation

[Provide detailed step-by-step instructions on how to install and set up the project.  Include commands, scripts, or specific actions needed.]

## Features

[List all the features of the project. Describe each feature briefly and explain its purpose.  Consider categorizing features if appropriate.]

## Usage

[Provide example usage scenarios. Show how to use the project with concrete examples.  This is important for users to quickly understand how to put the project to use.]

## Contributing

[Explain how others can contribute to the project.  Include guidelines for submitting code, bug reports, and feature requests.]

## License

[Specify the license under which this project is distributed.  This is important for determining how others can use and modify the code.]

## Credits

[Acknowledge any individuals or organizations who contributed to the project.  Include links to relevant resources.]

---

**Note:** Replace the bracketed placeholders with the appropriate content for your project.  Adapt this template to fit your specific needs# Reinforcement Learning Agents in Godot

This project explores **reinforcement learning (RL)** by training AI
agents to play a variety of custom-built environments inside the **Godot
Game Engine**. The goal is to design, simulate, and evaluate learning
agents that can operate in real-time interactive worlds, demonstrating
emergent behaviors across multiple game types.

------------------------------------------------------------------------

## 🎮 Overview

This repository contains:

-   A collection of **Godot-based game environments** built to support
    RL experimentation.
-   A modular **training pipeline** that allows agents to interact with
    Godot scenes through a Python API or internal GDScript wrappers.
-   Sample **RL algorithms** (DQN, PPO, A2C, etc.) implemented for easy
    integration.
-   Tools to log, analyze, and visualize agent performance.

------------------------------------------------------------------------

## 📦 Project Structure

    /GODOTRL/
        /stable_baselines3_example.py/
        /Box.zip/
        /Platformer_RL_DEMO.zip/
        /.gitignore/
        /README.md/
           

    README.md
    requirements.txt
    LICENSE

------------------------------------------------------------------------

## 🤖 Features

### ✔ Multiple Godot Environments

-   Fully interactive 2D/3D scenes.

### ✔ Bidirectional Communication

Supports communication through: - Godot TCP/UDP sockets\
- WebSocket server\
- Godot-Python interaction (if using Godot 4.x Python bindings)

Agents receive: - State observations\
- Reward signals\
- Terminal flags

Agents send: - Actions\
- Reset requests\
- Environment parameter updates

### ✔ Plug-and-Play RL Algorithms

Includes: - DQN - Double DQN - PPO - A2C

------------------------------------------------------------------------

## 🚀 Getting Started

### 1️⃣ Install Dependencies

    Create a python env in terminal run: python3 -m venv ENV_NAME
    activate env in terminal run: source/ENV_NAME/activate
    download dependacies in terminal run: pip install godot-rl

Install **Godot 4.x** as well.

### 2️⃣ Launch a Godot Scene

Unzip either Box.zip or Platformer_RL_DEMO.zip and launch the tscn file with Godot

### 3️⃣ Train an Agent

    run python3 stable_baselines3_example
    start game in godot 
    (only for exporting trained model) python3 stable_baselines3_example --onnx_export_path=YOUR_MODEL_NAME.onnx --timesteps= #_OF TIME STEPS DEFAULT 1,000,000

------------------------------------------------------------------------

### Future plans

    modify stable_baselines3_examples.py to use other training algorithims default is PPO
    Fine tune the rewards system for the agent (game dependent)
    Implement AI agent for other styles of games: shooters, racing, fighting etc. 

------------------------------------------------------------------------

## 📚 Research Goals

-   Navigation\
-   Pathfinding\
-   Platformer control\
-   Multi-agent learning\

------------------------------------------------------------------------

## 🛠 Technology Stack

-   Godot 4.x\
-   Python 3.9+\
-   PyTorch / TensorFlow\
-   WebSockets / TCP\
-   NumPy, Matplotlib, Pandas, Godot-RL

------------------------------------------------------------------------

## 📄 License

Do whatever you want with it License.

------------------------------------------------------------------------

## 📧 Contact

**Jarron Anthonipillai --- Project Lead**
