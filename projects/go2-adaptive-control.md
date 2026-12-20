# GO2 Adaptive Locomotion

**Role:** independent project owner  
**Theme:** PPO -> teacher-student distillation -> terrain curriculum -> sim-to-sim  
**Public repository:** [melancherry/go2-adaptive-locomotion](https://github.com/melancherry/go2-adaptive-locomotion)  
**Source (Gitee):** [cocoknow/yushugo2jiqigouaeradaptive](https://gitee.com/cocoknow/yushugo2jiqigouaeradaptive)  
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

## Code Map

| File | Purpose |
|---|---|
| [`go2_demo.py`](https://gitee.com/cocoknow/yushugo2jiqigouaeradaptive/blob/master/go2_demo.py) | GO2 rough-terrain environment, rewards, observations, commands, curriculum |
| [`aer_env.py`](https://gitee.com/cocoknow/yushugo2jiqigouaeradaptive/blob/master/aer_env.py) | Custom AER reward manager and environment class |
| [`mdp/rewards.py`](https://gitee.com/cocoknow/yushugo2jiqigouaeradaptive/blob/master/mdp/rewards.py) | Energy reward, foot-slip penalty, action smoothness penalty |
| [`mdp/curriculums.py`](https://gitee.com/cocoknow/yushugo2jiqigouaeradaptive/blob/master/mdp/curriculums.py) | Linear and angular velocity command curriculum |
| [`mdp/symmetry.py`](https://gitee.com/cocoknow/yushugo2jiqigouaeradaptive/blob/master/mdp/symmetry.py) | Left-right symmetric observation/action augmentation |
| [`agents/rsl_rl_ppo_cfg.py`](https://gitee.com/cocoknow/yushugo2jiqigouaeradaptive/blob/master/agents/rsl_rl_ppo_cfg.py) | PPO, distillation, and student fine-tuning runner configs |

## Environment and Training

| Item | Value |
|---|---|
| Robot | Unitree GO2 |
| Simulator | Isaac Lab / Isaac Sim |
| Terrain | Rough-terrain generator, max initial terrain level 5 |
| Parallel environments | 64 |
| Simulation step | 0.005 s, decimation 4, episode length 30 s |
| RL algorithm | PPO via RSL-RL |
| PPO budget | 50,000 iterations, 24 steps per environment |
| Policy network | Actor/critic MLP [512, 256, 128] |
| Distillation | Privileged teacher -> recurrent proprioception-only student, 3,000 iterations |
| Student fine-tuning | PPO fine-tuning, 1,000 iterations |
| Symmetry | Left-right mirrored observations and actions |
| Rewards | Velocity tracking, feet air time, energy efficiency, foot slip, action smoothness, collision, joint limits |
| Deployment path | ONNX export and MuJoCo sim-to-sim validation (described in the resume; artifacts not yet in the public repository) |

## Results and Evidence

This page currently documents **implementation evidence** rather than final performance numbers.

| Evidence | Status |
|---|---|
| GO2 environment configuration | In repository |
| AER reward manager | In repository |
| Energy, foot-slip, and action-smoothness rewards | In repository |
| Velocity curriculum | In repository |
| Symmetry augmentation | In repository |
| PPO, distillation, and student fine-tuning configs | In repository |
| Training curves and reward breakdown | Not in public repository |
| Checkpoints and ONNX export | Not in public repository |
| MuJoCo sim-to-sim scripts and results | Not in public repository |
| Terrain traversal video | Not in public repository |

The resume describes teacher-student distillation, terrain curriculum, ONNX export, and Stackforce MuJoCo sim-to-sim validation. The code above supports the environment, reward, curriculum, symmetry, and training-configuration parts. The experiment artifacts still need to be recovered or re-run before making quantitative claims.

## Boundary Statement

- This is a **simulation-only** project. There is no claim of real GO2 deployment.
- There are no published training curves, success rates, or sim-to-sim metrics in the public repository.
- The project is **not a benchmark submission** and does not claim SOTA.
- The current repository README is still the Gitee default template.
- The public code currently implements rough-terrain generation and a velocity-command curriculum; a separate terrain-level curriculum described in the resume is not clearly present in the repository.
- `unitree_go2_env_cfg.py` appears to be an unused Isaac Lab cartpole template; the active GO2 configuration is `go2_demo.py`.
- Code is based on Isaac Lab and is distributed under the Mulan PSL v2 license.

## Next Experiments

- Recover or re-run PPO training and publish reward curves.
- Export the distilled student to ONNX and publish the MuJoCo sim-to-sim scripts and metrics.
- Run ablations for the AER reward, energy reward, foot-slip penalty, symmetry augmentation, and velocity curriculum.
- Record a terrain-traversal video and a teacher/student comparison.
- Clean the README, remove the unused cartpole configuration, and document exact commands.
- If GO2 hardware is available, test the student policy on the real robot and report failures.

## Interview Talking Points

- Why use a privileged teacher and distill into a proprioception-only student.
- Why symmetry augmentation is used as a data augmentation rather than a fixed gait prior.
- How the velocity curriculum expands the command range only when tracking is reliable.
- How the AER reward manager balances positive task rewards and negative terms.
- Which parts have code evidence and which result artifacts are still missing.
- What would be required before claiming sim-to-real success on a real GO2.
