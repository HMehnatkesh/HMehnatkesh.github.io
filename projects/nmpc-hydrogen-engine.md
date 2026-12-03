---
layout: page
title: Machine Learning-Based MPC on a Real Hydrogen/Diesel Engine
permalink: /projects/nmpc-hydrogen-engine/
toc: true
---

## Overview

This is the main project of my PhD and the result I am most proud of.
We developed **machine learning-based model predictive control (MPC)** for a **hydrogen/diesel dual-fuel engine**.
The controller runs in real time and was tested on a running multi-cylinder engine in our lab.
The goals are stable combustion, lower emissions and more hydrogen use within safe operating limits.

---

## Why this problem is hard

Adding hydrogen to a diesel engine makes combustion strongly nonlinear.
Combustion also changes from one cycle to the next and from one cylinder to another.
Some operating points are unsafe, so the controller must respect hard limits.
Physics-based models that are accurate enough are often too slow for real-time control.
Fast models that are simple enough are often not accurate enough.

Our approach is to learn a fast model from experimental data and use it inside a constrained MPC.

---

## What we built

### The experimental platform

![The six-cylinder engine test cell with labeled sensors and the prototyping ECU rack](/assets/img/papers/cep2026-fig.jpg)
_The six-cylinder engine test cell. Figure from the Control Engineering Practice (2026) paper._

I built and maintain the lab's engine platform and its data infrastructure.
This includes sensors, actuators and synchronized multi-sensor data acquisition on a dSPACE MicroAutoBox III.
The lab has two engines, a 4.5 L four-cylinder and a 6.7 L six-cylinder Cummins diesel engine, both converted to hydrogen port injection.
We also wrote the Python pipelines that clean and time-align the raw data, so experiments and training can run directly from it.

### Learned engine models

We trained deep learning models that predict the engine outputs from the control inputs.
We compared model families on held-out experimental data, including deep networks, temporal Kolmogorov-Arnold networks and Gaussian processes.
Bayesian optimization searched the architecture and hyperparameters, where every evaluation is a costly training run.
This framework was published in *Control Engineering Practice* (2025).

### The controller

![Block diagram of the DNN-based nonlinear MPC with the acados solver and the engine](/assets/img/papers/cep2025-fig.png)
_The DNN-based nonlinear MPC. Recolored from the Control Engineering Practice (2025) paper._

The MPC uses the learned model to predict the engine response.
It solves a constrained optimization problem inside every engine cycle, with safety and emission limits as constraints.
We used acados to solve this problem in real time.
The controller runs on low-cost embedded hardware, which exchanges data with the MicroAutoBox every engine cycle.
A key part of the design is balancing model accuracy against the strict computation time in each cycle.

### Testing before the engine

Every controller is tested against simulated engine models in SIL and HIL before it runs on the engine.
This catches timing and safety problems on the bench instead of on the hardware.

---

## Results

<!-- FIGURE 3: closed-loop result plot from the CEP 2026 paper (result-balancing.png) -->

The first controller used a small DNN with two hidden layers on the 4.5 L engine.

- It needed 2 ms per cycle, ten times less than the 20 ms available at 1500 rpm.
- It tracked the load with a mean absolute error of 0.19 bar.
- The average hydrogen energy share was 68%.
- Particulate matter decreased by 87% compared to diesel operation.

The second controller used an LSTM model to balance combustion between the six cylinders of the 6.7 L engine.

- It needed 3 ms per step on average on low-cost hardware, well within the 20 ms available at 50 Hz.
- It tracked the IMEP reference with a mean absolute error of 0.2 bar.
- The IMEP difference between cylinders 4 and 1 decreased by 87%.
- The coefficient of variation of IMEP across the cylinders decreased by 64.4%.

The full results are in the *Control Engineering Practice* (2026) paper listed below.
This work was also presented at the IFAC World Congress (2026).
We also used clustering to study the dynamic emission behavior of the 4.5 L engine.

---

## Related publications

- **H. Mehnatkesh**, J. Kheyrollahi, D. Gordon, and C. R. Koch, "Machine Learning–Based Model Predictive Control for Balancing of Combustion in Hydrogen/Diesel Dual-Fuel Engine," *Control Engineering Practice*, 2026. [DOI](https://doi.org/10.1016/j.conengprac.2026.106869){:target="_blank" rel="noopener"}
- **H. Mehnatkesh**, J. Kheyrollahi, D. Gordon, and C. R. Koch, "Data-Driven Model Predictive Control for Real-Time Combustion Balancing in Hydrogen/Diesel Dual-Fuel Engines," *IFAC World Congress*, Busan, Republic of Korea, 2026. Published through the journal option as the *Control Engineering Practice* (2026) paper above.
- **H. Mehnatkesh**, A. Winkler, E. Sperling, J. Kheyrollahi, M. Shahbakhti, D. Gordon, and C. R. Koch, "Systematic Framework for Deep Learning-Based Predictive Injection Control with Bayesian Hyperparameter Optimization for a Hydrogen/Diesel Dual-Fuel Engine," *Control Engineering Practice*, 2025. [DOI](https://doi.org/10.1016/j.conengprac.2025.106513){:target="_blank" rel="noopener"}
- **H. Mehnatkesh**, D. Gordon, and C. R. Koch, "Dynamic Emission Analysis of a Hydrogen/Diesel Dual-Fuel Engine Using Clustering Method," *International Journal of Hydrogen Energy*, 2025. [DOI](https://doi.org/10.1016/j.ijhydene.2025.04.385){:target="_blank" rel="noopener"}
- **H. Mehnatkesh**, D. Gordon, and C. R. Koch, "Reinforcement Learning Model Predictive Control for Long-Term Regulation," *IEEE CCTA*, Vancouver, Canada, 2026. [DOI](https://doi.org/10.1109/CCTA62090.2026.11684018){:target="_blank" rel="noopener"}
- **H. Mehnatkesh**, E. Sperling, J. Kheyrollahi, M. Shahbakhti, D. Gordon, and C. R. Koch, "Emission Analysis in Data-Driven Model Predictive Control of Hydrogen/Diesel Dual-Fuel Engines," *Combustion Institute, Canadian Section*, 2024 (not peer-reviewed).

[← Back to all projects](/projects/)
