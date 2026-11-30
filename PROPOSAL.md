# Project Proposal

Name: [Rao Muhammad Urwah]   Student ID: [539365]   Track: A (research)

## 1. Benchmark paper

J. Eschmann, D. Albani and G. Loianno, "Learning to Fly in Seconds", IEEE Robotics
and Automation Letters, 2024 (accepted April 2024). arXiv: 2311.13081.

Venue: IEEE Robotics and Automation Letters is a Q1 journal in Scimago
(robotics category). It is also one of the venues named in the course guidelines.

I picked this paper because it is about quadrotor control, which is close to my
aerospace background, and because the paper reports training curves that I can
check against my own runs in simulation.

## 2. Result I will reproduce

Fig. 4 and the simulation part of Table II. In the "All Components" row, the
average episode length is about 444 steps out of a maximum of 500 after 300,000
training steps. I will also try two of the ablations from that table, one without
the reward curriculum and one without the action history.

I will not try the real flight results (Table III and the real-world columns of
Table II). They need a Crazyflie and a motion capture system, and I don't have
either.

## 3. Research question

When constant wind of 0 to 5 m/s is added to the simulation, by how much do the
episode length and the position error of the trained policy get worse, compared
with a simple controller?

The paper only mentions wind briefly (in the supplementary video) and lists it as
future work, so this seemed like a fair extension.

## 4. Data and compute

There is no outside dataset. The data comes from a quadrotor simulator that I am
writing in Python, using the values the paper gives (27 g mass, 0.15 s motor time
constant, 100 Hz). Training will use TD3 from Stable-Baselines3 on Google Colab.
I expect 300,000 steps to be possible on the free Colab tier, and I will report
the actual training time in my final report.

I will list all of these as differences from the paper in my final report, which
means my numbers may not match theirs exactly.

## 5. Plan

- By the checkpoint: simulator working, TD3 trained for 300,000 steps, and an
  episode-length curve that I can compare with Fig. 4.
- By the final hand-in: both ablations, the wind experiments with the baseline, the paper, and the README with my skills profile link.
- If the reproduction does not work: I will train on a simpler hover task, keep
  the wind experiment, and explain why my curve differs from the paper's.
- If the reproduction does not work: I will train on a simpler hover task, keep
  the wind experiment, and explain why my curve differs from the paper's.
