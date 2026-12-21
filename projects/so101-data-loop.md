# SO-101 Failure-Driven Data Loop

**Role:** independent project owner  
**Theme:** teleoperation data -> failure analysis -> targeted DAgger -> retraining -> regression  
**Public repository:** [melancherry/so101-data-loop](https://github.com/melancherry/so101-data-loop)  
**Dataset:** [Triz1/so101_v5](https://huggingface.co/datasets/Triz1/so101_v5) — 121 full episodes + 61 short DAgger segments  
**Model:** [Triz1/act_so101_v5](https://huggingface.co/Triz1/act_so101_v5)  
**Report:** [SO-101 test report](https://github.com/melancherry/so101-data-loop/blob/main/docs/SO101_test_report.pdf)  
**Demo:** [v5 successful rollout](https://github.com/melancherry/so101-data-loop/blob/main/docs/media/v5_grasp_success_20261220.mp4)

![SO-101 v5 real-robot grasp and place](../assets/so101_grasp.gif)

## Project Goal

Build a low-cost real-robot learning loop on an SO-101 leader-follower platform. The target task is to grasp a yellow cube and place it into a paper box. The project is not only about training a policy; it is about making policy improvement measurable and data-efficient.

Core question: when demonstrations are expensive, how should we choose the next batch of data?

## System Loop

```text
teleoperation demonstrations
        -> dataset and quality checks
        -> ACT / SmolVLA training
        -> real-robot inference
        -> rollout evaluation
        -> failure taxonomy
        -> targeted DAgger
        -> retrain and regression
```

## My Contributions

- Built an SO-101 follower/leader teleoperation and real-robot deployment pipeline on LeRobot 0.7.0.
- Collected and organized **121 full episodes + 61 short DAgger correction segments** (182 records / 88,126 frames), 30 fps, with two camera views.
- Trained an **ACT** policy (51.6M parameters, chunk size 100) and kept a SmolVLA fine-tuned route as a comparison.
- Designed a three-step data iteration: v3 baseline -> v4 +28 random DAgger segments -> v5 +34 targeted corrections (1 full + 33 short segments).
- Built an evaluation protocol with n=20, 25 s per run, fixed scene baseline, recorded rollouts, Wilson 95% confidence interval, and failure taxonomy.
- Built `safe_deploy`: joint limits, 12-degree single-step limit, NaN checks, scene alignment check, and by-path camera mapping.
- Built a regression gate between policy versions: scene fingerprint comparison, success-rate change, and failure-distribution change.
- Identified **8 defects** (D1-D8), including scene drift, camera device swap, master-arm hold drift, chunk-boundary jump, and unreliable automatic success detection.
- Found that random DAgger did not improve success, while targeted DAgger moved success from 0% to 60%.

## Data and Training

| Item | Value |
|---|---|
| Dataset | 121 full episodes + 61 short DAgger segments; 182 records / 88,126 frames; 30 fps; two views |
| Policy | ACT, 51.6M parameters, chunk size 100, n_action_steps 100 |
| Framework | LeRobot 0.7.0 |
| Training | batch 4 x gradient accumulation 8, lr 1e-5, 12,000-step warm start |
| Hardware | SO-101 follower (6-DoF) + leader; two OV2720 cameras, 86-degree FOV, 640x480@30fps; local 4 GB GPU |
| Inference | 28 ms per ACT step |

## Results and Evidence

- **Task success:** 60% (12/20), Wilson 95% CI **39%-78%**.
- **Baseline:** 0% (0/10) in the v3 evaluation; v4 with random corrections also did not improve.
- **v5 improvement:** +60 percentage points after 34 targeted corrections focused on "descend -> close -> lift".
- **Failure modes:** grasp miss ~25%, drop during transport ~25%, placement offset ~30%, timeout ~20%.
- **Scene sensitivity:** moving the camera forward by about 30% changed success from 60% to 0% (n=20).
- **Model comparison:** ACT 51.6M / 28 ms; SmolVLA fine-tuned route 450M / 209 ms, used as a low-cost hardware comparison.
- **Evidence:** [report](https://github.com/melancherry/so101-data-loop/blob/main/docs/SO101_test_report.pdf), [regression report](https://github.com/melancherry/so101-data-loop/blob/main/docs/regression_v4_to_v5.md), [dataset composition](https://github.com/melancherry/so101-data-loop/blob/main/docs/dataset-composition.md), [dataset](https://huggingface.co/datasets/Triz1/so101_v5), [model](https://huggingface.co/Triz1/act_so101_v5), [rollout video](https://github.com/melancherry/so101-data-loop/blob/main/docs/media/v5_grasp_success_20261220.mp4), [code](https://github.com/melancherry/so101-data-loop).

## Boundary Statement

- This is a **single-task, fixed-scene** project with one object, two camera views, and low-cost hardware.
- The n=20 result is useful for version-to-version comparison, but it is not a high-precision absolute claim; n>=90 is needed for roughly +/-10% precision.
- No claim of open-world generalization, multi-object manipulation, language-conditioned control, sim-to-real transfer, or long-run stability.
- Success was judged by operator visual inspection; automatic success detection was unreliable in this scene (D8).
- The robot required manual object reset between trials.
- This is **not production deployment** and **not SOTA**. It does not claim imitation learning is universally better than traditional control.
- Raw datasets, model weights, and training outputs are not stored in this repository; they are hosted on Hugging Face as `Triz1/so101_v5` and `Triz1/act_so101_v5`. Internal project files are not included.

## Next Experiments

- Increase sample size to n>=90.
- Add object position, object shape, lighting, and camera-view variations.
- Compare random vs targeted data collection under the same demonstration budget.
- Add a third targeted round for grip stability and placement alignment.
- Build a more reliable automatic success detector with a fixed top-down or in-box camera.
- Test whether the failure-driven data loop transfers to a second manipulation task.

## Interview Talking Points

- Why random DAgger did not improve success while targeted DAgger did.
- Why training loss (l1) is not the same as task success rate.
- Why scene fingerprinting and a fixed baseline matter before comparing policy versions.
- How Wilson confidence intervals change the interpretation of a 12/20 result.
- What the remaining failure modes imply for the next data collection round.
- How this project differs from a demo: it measures failure, selects data, and verifies regression.
