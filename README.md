<div align="center">

# Pivot Arena: One Network, Four Robots

**One small network tips a box up against a wall with four different robot arms, and nobody tells it which arm it has.**

![MuJoCo](https://img.shields.io/badge/MuJoCo-simulation-0B5C97?style=flat-square)
![PyTorch](https://img.shields.io/badge/PyTorch-PPO_+_DAgger-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![Robots](https://img.shields.io/badge/robots-UR5e_·_Panda_·_Gen3_·_SO--101-6B6B6B?style=flat-square)

<br>

<img src="assets/four_robots.gif" alt="UR5e, Franka Panda, Kinova Gen3 and SO-101 each tipping a box up until it stands, all with the same policy" width="900">

<sub>Our final policy in real time: the first three evaluation rounds of each robot, with none left out. The box, its weight and its friction change every round.</sub>

</div>

## In Short

| ✅ Rounds finished | ⏱️ Average time | 🤖 Policy |
|:---:|:---:|:---:|
| **96.3%** | **2.04 s** | **1 network** |
| Average of four robots over 1,200 random rounds | A failed round counts as 6 s | 73,730 parameters, no robot name given |

## Results

<div align="center">
<img src="assets/results.png" alt="Finish rates of the course policy and ours, and of the final policy by robot" width="860">
</div>

**The biggest gain is on the SO-101, the robot least like the others: from 11% to 96%.** Left: both policies played the same 1,600 rounds. K is the arm's stiffness in N/m, and "delay" means commands arrive one step late. Right: the final version, from a later training run, measured on new random rounds. Lines show 95% confidence intervals.

## Teaching Without Loopholes

<div align="center">
<img src="assets/reward_hacking.gif" alt="Four rewards from the same start: three fail, ours succeeds" width="600">

<sub>Same start, four rewards, tested on a simple floating finger.</sub>
</div>

If the robot is paid for tilt at every step, it learns to hold the box up and never finish, because finishing ends the payments. A heavy cost per step stops that, but then learning often fails.

Our reward pays only for **progress**, charges small costs for time and excess force, and gives its largest payment for **success**. It learned with all three random seeds. Its benefit is reliable training, not a higher peak: in a direct test on the large arms, it did about as well as the course reward (both near 77%).

## How It Works

```mermaid
flowchart LR
    A["Teacher 1<br/>UR5e, Panda, Gen3"] --> C["One student<br/>copies both teachers"]
    B["Teacher 2<br/>SO-101"] --> C
    C --> D["Final tuning<br/>with our reward"]
    D --> E["One policy<br/>for all four robots"]
```

1. **Two teachers** learn with PPO, each on the robots it knows.
2. **One student** learns to copy both of them (DAgger). It is not told which robot it controls.
3. **The student feels the difference.** It reads the wrist force during its first three steps. When we hid that input, success on the SO-101 fell from 93.6% to 64.5%.
4. **A short final round of PPO** uses our own reward.

## Limitations

- **The SO-101 is still the weakest robot.** It caused 29 of the 46 failures in the 1,200 rounds.
- **These are our own simulation tests.** Official tournament results are not included.
- **The two result panels are not directly comparable.** They use different versions and different rounds.

## Files

| File | Contents |
|:---|:---|
| [`Team5_PivotArena.pptx`](Team5_PivotArena.pptx) | Final presentation (31 slides, in Korean) |
| [`Team5_DL_Assignment03_final.zip`](Team5_DL_Assignment03_final.zip) | Final policy, our reward, training and evaluation code, logs |
| [`L02_PivotPlace_colab.ipynb`](L02_PivotPlace_colab.ipynb) | Executed tutorial notebook behind Part 1 of the slides |
| [`archive/`](archive) | Earlier versions |

<details>
<summary><b>How to run the final policy</b></summary>

<br>

You need the course's `DL_assignment03` folder, which is not included here. Unzip the final submission, then run this from the course folder:

```bash
python eval_arena.py --policy <path>/team_full_pipeline/out/my_team_single/single_policy.py:act --seeds 40
```

To train from scratch, follow `team_full_pipeline/README.md` inside the zip.

</details>

<sub>Team 5, Deep Learning Assignment 03</sub>
