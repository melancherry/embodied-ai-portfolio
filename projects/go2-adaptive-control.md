# GO2 Adaptive Locomotion

**Role:** independent project owner  
**Theme:** PPO -> teacher-student distillation -> terrain curriculum -> sim-to-sim  
**Public repository:** [melancherry/go2-adaptive-locomotion](https://github.com/melancherry/go2-adaptive-locomotion)  
**Source (Gitee):** [cocoknow/yushugo2jiqigouaeradaptive](https://gitee.com/cocoknow/yushugo2jiqigouaeradaptive)  
**Report:** [results/README.md](https://github.com/melancherry/go2-adaptive-locomotion/blob/main/results/README.md)  
**Demo:** [go2_rough_demo.mp4](https://github.com/melancherry/go2-adaptive-locomotion/blob/main/results/go2_rough_demo.mp4) — final student policy video after 15 training runs  
**Roadmap:** [docs/roadmap.md](https://github.com/melancherry/go2-adaptive-locomotion/blob/main/docs/roadmap.md)  
**Training history:** [docs/training-history.md](https://github.com/melancherry/go2-adaptive-locomotion/blob/main/docs/training-history.md)  
**Project name:** Unitree GO2 - AERadaptive

## Project Goal

Train a robust quadruped locomotion policy for the Unitree GO2 in Isaac Lab / Isaac Sim, then reduce the sim-to-real gap by distilling a privileged teacher policy into a student policy that only uses proprioceptive observations.

Core question: how can a legged policy remain robust on rough terrain when the deployed student does not have access to privileged teacher observations?

## System Loop

```text
rough-terrain scenes
        -> PPO teacher with privileged observations
        -> teacher-student distillation
        -> proprioception-only student
        -> student PPO fine-tuning
        -> ONNX export
        -> MuJoCo sim-to-sim validation
```

## My Contributions

- Built the GO2 rough-terrain environment configuration in `go2_demo.py`: terrain, robot, observations, commands, events, rewards, curriculum, and terminations.
- Implemented a custom AER reward manager in `aer_env.py` that combines positive task rewards with an exponential penalty term.
- Implemented custom rewards in `mdp/rewards.py`: energy efficiency, foot-slip penalty, and second-order action smoothness.
- Implemented a velocity-command curriculum in `mdp/curriculums.py`, expanding the command range when tracking reward is high.
- Added left-right symmetry augmentation in `mdp/symmetry.py` for GO2 states and actions.
- Configured three RL routes in `agents/rsl_rl_ppo_cfg.py`: PPO, teacher-student distillation, and student PPO fine-tuning.
- Added randomized friction, mass, center-of-mass, reset pose, and push disturbances to the environment.

## Model Routes

| Route | Why It Matters | Current Status |
|---|---|---|
| PPO teacher | Learns rough-terrain locomotion with privileged observations | Project record: 15 independent PPO runs; early runs cover flat gait and curriculum |
| Teacher-student distillation | Transfers the teacher into a proprioception-only student | Project record: run in rounds 12–15; `go2_demo_velocity.py` is missing from the public snapshot |
| Student PPO fine-tuning | Adapts the distilled student with PPO rewards | Project record: final student policy is used for the demo |

## Code Map

## Code Map

| File | Purpose |
|---|---|
| [`go2_demo.py`](https://github.com/melancherry/go2-adaptive-locomotion/blob/main/go2_demo.py) | GO2 rough-terrain environment, rewards, observations, commands, curriculum |
| [`aer_env.py`](https://github.com/melancherry/go2-adaptive-locomotion/blob/main/aer_env.py) | Custom AER reward manager and environment class |
| [`mdp/rewards.py`](https://github.com/melancherry/go2-adaptive-locomotion/blob/main/mdp/rewards.py) | Energy reward, foot-slip penalty, action smoothness penalty |
| [`mdp/curriculums.py`](https://github.com/melancherry/go2-adaptive-locomotion/blob/main/mdp/curriculums.py) | Linear and angular velocity command curriculum |
| [`mdp/symmetry.py`](https://github.com/melancherry/go2-adaptive-locomotion/blob/main/mdp/symmetry.py) | Left-right symmetric observation/action augmentation |
| [`agents/rsl_rl_ppo_cfg.py`](https://github.com/melancherry/go2-adaptive-locomotion/blob/main/agents/rsl_rl_ppo_cfg.py) | PPO, distillation, and student fine-tuning runner configs |

## Environment and Training

| Item | Value |
|---|---|
| Robot | Unitree GO2 |
| Simulator | Isaac Lab / Isaac Sim |
| Terrain | Rough-terrain generator, max initial terrain level 5 |
| Parallel environments | 1,000 |
| Simulation step | 0.005 s, decimation 4, episode length 30 s |
| RL algorithm | PPO via RSL-RL |
| PPO budget | 15 independent runs, about 2,000 iterations each, 1,000 environments |
| Policy network | Actor/critic MLP [512, 256, 128] |
| Distillation | Privileged teacher -> recurrent proprioception-only student (rounds 12–15) |
| Student fine-tuning | PPO fine-tuning (rounds 12–15); final student is used for the demo |
| Symmetry | Left-right mirrored observations and actions |
| Rewards | Velocity tracking, feet air time, energy efficiency, foot slip, action smoothness, collision, joint limits |
| Deployment path | ONNX export and MuJoCo sim-to-sim validation (described in the resume; artifacts not yet in the public repository) |

## Evaluation and Evidence

The repository includes implementation evidence, a 15-run training record, a 10-second student-policy demo video, and an early 80-iteration PPO smoke test.

| Evidence | Status |
|---|---|
| GO2 environment configuration | In repository |
| AER reward manager | In repository |
| Energy, foot-slip, and action-smoothness rewards | In repository |
| Velocity curriculum | In repository |
| Symmetry augmentation | In repository |
| PPO, distillation, and student fine-tuning configs | In repository |
| 80-iteration PPO smoke test | In repository: `results/loss_curve.png`, `results/train_losses.csv` |
| 15-run training record | In repository: `docs/training-history.md`; per-run logs not public |
| Checkpoints trained in this repository | Not in public repository |
| ONNX export | Not in public repository |
| MuJoCo sim-to-sim scripts and results | Not in public repository |
| Terrain traversal video | In repository: 10 s final student-policy demo; 0 falls, 3.57 m forward |
| Trained policy video | In repository: `results/go2_rough_demo.mp4` |

The 80-iteration smoke test reduced value and surrogate loss but ended with `success_rate = 0`; episodes terminated through `base_contact`. The demo video is the final student policy after the 15-run training record. Per-run logs and the final checkpoint are not yet published.

Teacher-student distillation and the 15-run training history are documented in the project record. ONNX export, MuJoCo sim-to-sim validation, and per-run training artifacts remain to be recovered or reproduced.

## Boundary Statement

- This is a **simulation-only** project. There is no claim of real GO2 deployment.
- The published loss curve is an **80-iteration PPO smoke test**, not a completed training run; `success_rate = 0` in that run.
- The published video shows the **final student policy**; per-run training logs and the final checkpoint are not yet public.
- The 15-run record is documented, but per-run logs, final checkpoint, full training curves, success rates, and sim-to-sim metrics are not yet public.
- The project is **not a benchmark submission** and does not claim SOTA.
- The public code implements rough-terrain generation and a velocity-command curriculum; a separate terrain-level curriculum described in the resume is not clearly present in the repository.
- `unitree_go2_env_cfg.py` was an unused Isaac Lab cartpole template and was removed during migration; the active GO2 configuration is `go2_demo.py`.
- Code is based on Isaac Lab and is distributed under the Mulan PSL v2 license.

## Next Experiments

- Recover and publish per-run logs, final student checkpoint, and the 15-run reward/termination curves.
- Train a policy in this repository and record a video of that checkpoint.
- Recover or recreate `go2_demo_velocity.py`; run teacher-student distillation and student fine-tuning.
- Export the distilled student to ONNX and publish the MuJoCo sim-to-sim scripts and metrics.
- Run ablations for the AER reward, energy reward, foot-slip penalty, symmetry augmentation, and velocity curriculum.
- If GO2 hardware is available, test the student policy on the real robot and report failures.

## Interview Talking Points

- Why use a privileged teacher and distill into a proprioception-only student.
- Why symmetry augmentation is used as a data augmentation rather than a fixed gait prior.
- How the velocity curriculum expands the command range only when tracking is reliable.
- How the AER reward manager balances positive task rewards and negative terms.
- Which parts are environment code, which are smoke-test evidence, and which are trained-policy evidence.
- Why the final policy is the student, and what remains to make the 15-run training reproducible.
- What would be required before claiming sim-to-real success on a real GO2.
