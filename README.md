![NOSTALGIA1000 · Robot learning](./assets/robot-learning.svg)

I’m bringing **π-series vision-language-action (VLA) models** to the **AGIBOT A2** humanoid. I collect data in simulation, benchmark inference, and tune the models for deployment.

### Selected pull requests

**π₀.₅ inference · [LeRobot #5910](https://github.com/huggingface/lerobot/pull/5910)**\
I documented which checkpoints to use for LIBERO training and evaluation. I verified that the example configuration queues only the first 10 of 50 predicted actions.

<details>
<summary>What changes when you queue 10 actions?</summary>

![In 50 steps, queuing 10 actions at a time requires five chunks. Queuing 50 requires one.](./assets/action-queue.svg)

I fed synthetic 50-action chunks to `PI05Policy.select_action`. Over 50 control steps, `n_action_steps=10` triggered five requests for new chunks. With `n_action_steps=50`, one request covered all 50 steps.

</details>

**Episode boundaries · [LeRobot #5911](https://github.com/huggingface/lerobot/pull/5911)**\
A rounding error could move an episode’s first frame into the previous clip. I checked 199 frames at four frame rates. Before my patch, 6 of 21 clips had incorrect frame IDs. Afterward, all 21 matched.

**Task cancellation · [RAI #909](https://github.com/RobotecAI/rai/pull/909) and [DimOS #6124](https://github.com/dimensionalOS/dimos/pull/6124)**\
My RAI patch asks Nav2 to cancel the active goal when an agent is interrupted. My DimOS patch delays a routine cancellation until the matching start call returns.

### Grasp evaluation in MuJoCo

I measured finger contact and object lift in [OpenArm](https://github.com/NOSTALGIA1000/openarm-robust-physical-grasp). The motion routine finished in [all 36 test conditions](https://github.com/NOSTALGIA1000/openarm-robust-physical-grasp/blob/main/docs/results/2026-08-22-simulation-grasp-stability.md), yet the object rose at most **4.95 mm** against a **50 mm** threshold. [Follow-up tests](https://github.com/NOSTALGIA1000/openarm-robust-physical-grasp/blob/main/docs/results/2026-09-01-openarm-contact-formation-diagnostics.md) showed that the two fingers never maintained simultaneous contact with the object.
