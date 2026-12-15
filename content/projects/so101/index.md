---
# Date of the portfolio entry
date: 2026-12-15
title: "SO101 — Robotic Manipulator Modeling & Control"
weight: 30
featured: true
category: "Research & Robotics"
area: "Robotics"
status: "Team simulation study"
summary: "Our team studied a five-degree-of-freedom arm through a pick-and-place task. I worked on the kinematic and dynamic models and used Maple to study joint motion and torque."
alt: "Tool coordinates over 14.5 seconds of simulated motion"
caption: "Redrawn from the MuJoCo forward-kinematics CSV. Each line follows one coordinate of the tool center point. This is a computed path."
sources: [{"label":"Code","url":"https://github.com/LongPhamBa/SO101_Arm_Robotic_20252_Hust"},{"label":"Report","url":"https://github.com/LongPhamBa/SO101_Arm_Robotic_20252_Hust/blob/main/docs/B%C3%A1o%20c%C3%A1o%20BTL.pdf"},{"label":"CSV","url":"https://github.com/LongPhamBa/SO101_Arm_Robotic_20252_Hust/blob/main/Dieu_khien/outputs/figures/so101_pickplace_master_timeline_tcp_xyz_mujoco_fk.csv"}]
thumbnail: "scene.webp"
thumb_alt: "Yellow SO101 arm above a red block and a tray in MuJoCo"
credit: "MuJoCo · Initial pose in the team’s SO101 scene."
---

## Modeling the arm

I used forward kinematics to relate the joint angles to the gripper pose, then worked back from a desired pose to the joint configuration. I also studied forward and inverse dynamics, including the torque required to follow a prescribed motion.

My teammate worked on trajectory design, control and simulation in Simulink and MuJoCo. The MATLAB implementation joins waypoints with quintic segments. The controller combines position and velocity feedback with gravity compensation.

## Inspect the trajectory

{{< evidence >}}

The team’s CSV contains 7,251 samples across 13 phases. Move the slider to inspect the tool position at 0.05-second intervals.

{{< trace >}}

The tool returns to its starting position to the precision shown. The trace describes the computed motion. Assessing grasp retention or tracking accuracy on hardware would require separate measurements.
