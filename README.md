# Embodied AI / Robot Learning Portfolio

**GitHub:** [melancherry](https://github.com/melancherry)  
**Demo video:** [60-second demo]  
**Target roles:** Embodied AI Algorithm Engineer / Robot Learning Engineer

I work on low-cost robot manipulation: imitation learning, failure-driven data selection, and real-robot deployment. This repository is a public interview portfolio. It summarizes project evidence, technical ownership, and boundaries. It does not include private datasets, model weights, internal project files, or raw materials that are not safe to share.

## Fast Entry for Interviewers

| Project | Keywords | What I Did | Evidence / Links | Boundary |
|---|---|---|---|---|
| [SO-101 Failure-Driven Data Loop](projects/so101-data-loop.md) | ACT, SmolVLA, DAgger, LeRobot, Wilson CI | Built a data-to-deployment loop; three data iterations; 34 targeted demonstrations; regression gate | [Code] [Report] [60s video] | Single task, fixed scene, n=20, non-SOTA |
| [PVC Pipe Cutter Structural Design](projects/pvc-cutter-structure.md) | VOC, working-condition material selection, test plan | Translated customer requirements into performance targets; selected materials; defined test plan | [Report] | Design verification, not mass production |

## Core Positioning

- **Low-cost manipulation data efficiency:** failure analysis -> targeted demonstration collection -> retraining -> regression.
- **Real-robot deployment:** SO-101 leader-follower, two cameras, LeRobot, ACT/SmolVLA, safe deployment, latency, scene baseline.
- **Mechanical design traceability:** customer VOC -> performance targets -> material selection under working conditions -> test plan.

## Main Technical Stack

**Embodied AI:** ACT, SmolVLA, DAgger, LeRobot, PyTorch, imitation learning, failure taxonomy.

**Robot systems:** SO-101 (6-DoF leader/follower), OV2720 cameras, Linux, Git, ROS2 (in progress).

**Evaluation:** success rate, Wilson 95% CI, failure taxonomy, latency, scene fingerprint, regression gate.

**Mechanical:** PVC pipe cutter structural design, customer VOC, working-condition material selection, test plan.

## What This Repository Is For

1. See the SO-101 real-robot project first.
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
