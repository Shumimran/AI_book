# Physical AI & Humanoid Robotics Course

This repository contains the coursework and implementation for the Physical AI & Humanoid Robotics course. It includes a ROS 2 control stack, Isaac Sim integration, and a Vision-Language-Action (VLA) pipeline.

## Structure

- `src/humanoid_sim`: Simulation assets and bridge nodes.
- `src/humanoid_control`: Control logic, Nav2, and MoveIt configs.
- `src/vla_core`: AI pipeline (Whisper, LLM, Action Server).

## Prerequisites

- Ubuntu 22.04
- Docker & Docker Compose
- NVIDIA GPU with Drivers

## Setup

1. Clone the repository:
   ```bash
   git clone <repo-url>
   cd physical-ai-robotics
   ```

2. Start the dev container:
   ```bash
   cd docker
   docker-compose up -d
   ```

3. Enter the container:
   ```bash
   docker exec -it humanoid_dev bash
   ```

4. Build the workspace:
   ```bash
   colcon build
   source install/setup.bash
   ```

## Jetson Deployment

To deploy to an NVIDIA Jetson device:

1. Ensure the device is reachable and has Docker installed.
2. Run the deployment script:
   ```bash
   ./scripts/deploy_jetson.sh <JETSON_IP>
   ```

