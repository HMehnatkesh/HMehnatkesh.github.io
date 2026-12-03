---
layout: page
title: Physics-Informed Neural Networks and Kolmogorov-Arnold Networks
permalink: /projects/physics-informed-modeling/
toc: true
---

## Overview

A controller is only as good as the model it uses.
In this project, we build **control-oriented models** of a hydrogen/diesel dual-fuel engine that combine experimental data with physics.
The aim is models that are fast enough for real-time control and that still work on operating conditions they have not seen.

---

## Physics-informed neural networks (PINNs)

Purely data-driven networks can fit the training data well and still fail on new operating conditions.
To address this, we added a **single-zone heat-release model** to the training loss.
The network learns the unknown physical parameters of this model together with its own weights.
This way, the network is pushed toward predictions that also respect the physics.

We compared **six models** built from **three base architectures**, namely deep neural networks (DNN), Kolmogorov-Arnold networks (KAN) and hybrids.
Each base architecture was trained with and without the physics loss.
The inputs are crank angle data and injection timings.

![Diagrams of DNN, KAN and KAN-DNN networks with their physics-informed versions](/assets/img/papers/ifac2025-fig.png){: width="430" }
_The three base networks and their PINN versions. Recolored from the IFAC AAC (2025) paper._

### Results

<!-- FIGURE 2: predicted vs measured pressure on unseen data (pinn-result.png) -->

- Without physics, the models had high errors on unseen data. The physics loss improved generalization.
- The best model, a PINN-KAN-DNN hybrid, reached an RMSE of **15.1 bar** and **R² = 0.975** on unseen data.
- Its RMSE was **14.8%, 50.3% and 16.3%** lower than the DNN, KAN and KAN-DNN without physics.
- Such a model can act as a low-cost observer for IMEP, MPRR and peak pressure, instead of an expensive pressure sensor.

This work was published at the IFAC Symposium on Advances in Automotive Control (2025).

---

## Temporal Kolmogorov-Arnold networks

Kolmogorov-Arnold networks place learnable functions on the connections of the network instead of fixed activations.
We used **temporal KANs (T-KANs)** to predict IMEP and NOx from the hydrogen and diesel injection timings.
The T-KAN uses a window of past engine cycles, called the lookback.
We compared it with six other models, namely TCN, TCN + KAN, DNN, LSTM, GRU and RNN.
Mutual information analysis gave a physical basis for choosing the lookback.

![Diagram of the temporal Kolmogorov-Arnold network architecture](/assets/img/papers/csme2025-fig.png){: width="560" }
_The temporal KAN. Past cycles go in, and the next IMEP and NOx come out. Recolored from the CSME (2025) paper._

- With a lookback of 10 cycles, the T-KAN reached **R² = 0.956** on test data.
- A longer lookback improved accuracy, but the gain was small beyond 10 cycles.
- The T-KAN needed about half as many parameters as the DNN and was more accurate.
- It gave consistent results across different random seeds.

This work was first presented at CSME 2025.
An extended version was then invited for publication in the *Transactions of the Canadian Society for Mechanical Engineering* (2026).

---

## Related publications

- **H. Mehnatkesh**, D. Gordon, and C. R. Koch, "Physics-Informed Neural Networks for In-Cylinder Pressure Prediction in Hydrogen/Diesel Dual-Fuel Engines," *IFAC-PapersOnLine* 59(5), pp. 7–12, 2025 (IFAC AAC, Eindhoven, Netherlands). [DOI](https://doi.org/10.1016/j.ifacol.2025.07.073){:target="_blank" rel="noopener"}
- **H. Mehnatkesh**, D. Gordon, and C. R. Koch, "Hydrogen/Diesel Dual-Fuel Engines Modeling Using Temporal Kolmogorov-Arnold Networks," *Transactions of the Canadian Society for Mechanical Engineering*, 2026 (invited). [DOI](https://doi.org/10.1139/tcsme-2025-0225){:target="_blank" rel="noopener"}
- **H. Mehnatkesh**, D. Gordon, and C. R. Koch, "Temporal Kolmogorov–Arnold Networks for Control-Oriented Modeling of Hydrogen/Diesel Dual-Fuel Engines," *CSME*, Montréal, Canada, 2025. [DOI](https://doi.org/10.82417/0qf8-1z76){:target="_blank" rel="noopener"}

[← Back to all projects](/projects/)
