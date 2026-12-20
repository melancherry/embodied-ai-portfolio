# Embodied AI / Robot Learning Algorithm Portfolio

**GitHub:** [melancherry](https://github.com/melancherry)  
**Demo video:** [SO-101 successful rollout](https://github.com/melancherry/so101-data-loop/blob/main/docs/media/v5_grasp_success_20261220.mp4)  
**Target roles:** Embodied AI Algorithm Engineer / Robot Learning Engineer  
**Background:** Mechanical engineering, with industry experience in structural design and simulation; focused on robot learning and real-robot deployment.

![SO-101 v5 real-robot grasp and place](assets/so101_grasp.gif)

*SO-101 v5: real-robot grasp and place. GIF excerpt from the successful rollout; full video linked below.*

I work on robot learning: imitation learning and data efficiency for manipulation, plus RL and sim-to-sim for legged locomotion. This repository is a public interview portfolio. It summarizes project evidence, technical ownership, and boundaries. It does not include private datasets, model weights, internal project files, or raw materials that are not safe to share.

## Fast Entry for Interviewers

| Project | Keywords | What I Did | Evidence / Links | Boundary |
|---|---|---|---|---|
| [SO-101 Failure-Driven Data Loop](projects/so101-data-loop.md) | ACT, SmolVLA, DAgger, LeRobot, Wilson CI | Built a data-to-deployment loop; three data iterations; 34 targeted demonstrations; regression gate | [Code](https://github.com/melancherry/so101-data-loop) [Report](https://github.com/melancherry/so101-data-loop/blob/main/docs/SO101_test_report.pdf) [Rollout video](https://github.com/melancherry/so101-data-loop/blob/main/docs/media/v5_grasp_success_20261220.mp4) | Single task, fixed scene, n=20, non-SOTA |
| [GO2 Adaptive Locomotion](projects/go2-adaptive-control.md) | PPO, RSL-RL, teacher-student distillation, terrain curriculum, symmetry, Isaac Sim, MuJoCo sim2sim | Built GO2 rough-terrain environment, custom AER reward manager, energy / foot-slip / smoothness rewards, velocity curriculum, PPO and distillation configs | [Code](https://github.com/melancherry/go2-adaptive-locomotion) | 80-iteration PPO smoke test and official-checkpoint demo only; no self-trained policy yet |

## Core Positioning

- **Low-cost manipulation data efficiency:** failure analysis -> targeted demonstration collection -> retraining -> regression.
- **Real-robot deployment:** SO-101 leader-follower, two cameras, LeRobot, ACT/SmolVLA, safe deployment, latency, scene baseline.
- **Failure-driven data selection:** use failure taxonomy to decide which demonstrations to collect next, rather than collecting more data blindly.
- **Legged locomotion RL:** privileged teacher -> proprioception-only student distillation, velocity curriculum, symmetry augmentation, and rough-terrain training.
- **Mechanical engineering edge:** structural design, simulation, and hardware constraints; used to reason about fixture geometry, gripper/box alignment, and failure modes.

## Main Technical Stack

**Embodied AI:** ACT, SmolVLA, DAgger, LeRobot, PyTorch, imitation learning, failure taxonomy.

**Legged RL:** PPO, RSL-RL, teacher-student distillation, terrain randomization, velocity curriculum, symmetry augmentation, Isaac Lab / Isaac Sim, MuJoCo sim2sim, ONNX.

**Robot systems:** SO-101 (6-DoF leader/follower), OV2720 cameras, Linux, Git, ROS2 (in progress).

**Evaluation:** success rate, Wilson 95% CI, failure taxonomy, latency, scene fingerprint, regression gate; RL reward breakdown and sim-to-sim validation.

## What This Repository Is For

1. See the SO-101 real-robot project and the GO2 legged locomotion project first.
2. Check what I personally contributed.
3. Check which claims are completed, prototype work, or future plans.
4. Follow public evidence only when it is safe to share.

## Venture Angle

- **Customer:** robot teams and labs with real robots but limited demonstration data.
- **Pain:** they do not know why a policy fails or which data to collect next.
- **Offer:** a two-week data sprint: failure analysis, targeted demonstrations, retraining, and before/after verification.
- **Ask:** three pilot teams.

## Contact

- GitHub: [melancherry](https://github.com/melancherry)
- Email: [1917523762@qq.com](mailto:1917523762@qq.com)
