# 02456 Deep Learning - Project 1: Physics-Informed Neural Networks (PINN)

Group: Muhammad Usman (s264232@dtu.dk), Antonio Brites (s264218@dtu.dk), Maciej Gawlowski (s264202@dtu.dk)

Code for the PINN project in Deep Learning (DTU). The derivations for Task 1 and Task 2.3 are visible in the report.

## Contents

task2 - Damped harmonic oscillator: data generation and data-only network (2.1–2.2), PINN loss and hand derived gradients (2.3), gradient check (2.4), training and choice of λ (2.5), comparison with autograd (2.6), hard initial conditions (2.7) 

task3 - 1D heat equation with initial conditions sin(nπx), n = 1–5: PINN training for each mode, comparison with the exact solution and one wide hidden layer vs. three narrow layers 

## How to run

To check the task, our group was working in google collab, however its also possible to check it locally.

**Colab:** open a notebook via File → Open notebook → GitHub, paste the repository URL, then choose Runtime → Run all.

**Locally:**
    pip install numpy matplotlib torch
    jupyter notebook

Each notebook should be done from top to bottom. The notebooks are independent and dont need external data.
Network was tested with numpy 2.0.2, matplotlib 3.9.4 and torch 2.8.0.

Results can still differ in the last digits across library versions and hardware.
