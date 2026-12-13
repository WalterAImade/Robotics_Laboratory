# Robotics Laboratory – Politecnico di Milano

## Authors

- Riccardo Serraino — [GitHub](https://github.com/riccardoserraino) | [LinkedIn](https://www.linkedin.com/in/riccardoserraino/)
- Giuliano Livi — [GitHub](https://github.com/Giuliano-Livi) | [LinkedIn](https://www.linkedin.com/in/giuliano-livi-524a81335/)
- Enrico Castelli — [GitHub](https://github.com/chettante) | [LinkedIn](https://www.linkedin.com/in/enrico-castelli-4a3b16323/)
- Matteo Giovanelli — [GitHub](https://github.com/mattigiova22) | [LinkedIn](https://www.linkedin.com/in/matteo-giovanelli-4a0029230/)

---

## Introduction
This is the project of the **Robotics Laboratory** course at **Politecnico di Milano**, built around the
**ER4-550-MI** industrial robot by **Estun**, a **HIKrobot** industrial camera and a normal webcam for hand tracking.

For simplicity the work is split into **two repositories**:
- one uses the **Estun software environment** (Estun Editor, SCMVS vision) together with Python;
- the other one is **ROS based**.

Each repository is self-contained and has its own README with setup and run instructions.

---

## [Robotic Manipulator Control](https://github.com/WalterAImade/Robotic_Manipulator.git) – Estun software
The part of the project that runs on the Estun software stack:
- **Pick and Place**: the camera detects the cylinders and the angle of their groove; the robot picks them,
  rotates them and inserts them into the matching holes.
- **HandJog with coded gestures**: the robot is teleoperated through a set of predefined hand gestures,
  each one mapped to a jog command.
- **HandJog with palm displacement**: the robot tool follows the movement of the palm of the hand.

Both teleoperation modes track the hands from a webcam with **MediaPipe**.

## [ROS HandJog]([LINK_REPO_ROS](https://github.com/Giuliano-Livi/Estun_teleoperation_ros2)) – ROS based
The final step of the HandJog work, moved to **ROS**:
- **Lower delay**: reduces the communication and teleoperation latency between hand tracking and robot motion.
- **Teleoperated Pick and Place**: makes it possible to perform a pick and place task with the robot driven
  through ROS teleoperation.
