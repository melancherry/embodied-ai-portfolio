# Embodied AI / Robot Learning Algorithm Portfolio

**GitHub:** [melancherry](https://github.com/melancherry)  
**Demo video:** [60-second demo]  
**Target roles:** Embodied AI Algorithm Engineer / Robot Learning Engineer

I work on robot learning: imitation learning and data efficiency for manipulation, plus RL and sim-to-sim for legged locomotion. This repository is a public interview portfolio. It summarizes project evidence, technical ownership, and boundaries. It does not include private datasets, model weights, internal project files, or raw materials that are not safe to share.

## Fast Entry for Interviewers

| Project | Keywords | What I Did | Evidence / Links | Boundary |
|---|---|---|---|---|
| [SO-101 Failure-Driven Data Loop](projects/so101-data-loop.md) | ACT, SmolVLA, DAgger, LeRobot, Wilson CI | Built a data-to-deployment loop; three data iterations; 34 targeted demonstrations; regression gate | [Code](https://github.com/melancherry/so101-data-loop) [Report](https://github.com/melancherry/so101-data-loop/blob/main/docs/SO101_test_report.pdf) [60s video] | Single task, fixed scene, n=20, non-SOTA |
| [GO2 Adaptive Locomotion](projects/go2-adaptive-control.md) | PPO, RSL-RL, teacher-student distillation, terrain curriculum, symmetry, Isaac Sim, MuJoCo sim2sim | Built GO2 rough-terrain environment, custom AER reward manager, energy / foot-slip / smoothness rewards, velocity curriculum, PPO and distillation configs | [Code](https://github.com/melancherry/go2-adaptive-locomotion) | Simulation prototype; training curves, videos, ONNX and sim2sim artifacts not yet published |

## Core Positioning

- **Low-cost manipulation data efficiency:** failure analysis -> targeted demonstration collection -> retraining -> regression.
- **Real-robot deployment:** SO-101 leader-follower, two cameras, LeRobot, ACT/SmolVLA, safe deployment, latency, scene baseline.
- **Failure-driven data selection:** use failure taxonomy to decide which demonstrations to collect next, rather than collecting more data blindly.
- **Legged locomotion RL:** privileged teacher -> proprioception-only student distillation, velocity curriculum, symmetry augmentation, and rough-terrain training.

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
- Email: [your-email]
