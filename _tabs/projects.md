---
# the default layout is 'page'
icon: fas fa-file
order: 4
---

This page shows my main research projects and earlier work in **control systems**, **machine learning** and **energy and vehicle applications**.
The first two projects are from my PhD and have their own pages with more detail.

## PhD Research

<div class="row g-4 mb-4">

<div class="col-12 col-lg-6">
  <div class="project-card">
    <h3>Machine Learning-Based MPC on a Real Hydrogen/Diesel Engine</h3>
    <p class="project-meta">PhD research · Experimental · Real-time control</p>
    <p>
      Learned engine models inside a model predictive controller that solves an optimization problem in every engine cycle.
      The controller runs in real time with acados on low-cost embedded hardware and is tested on a running multi-cylinder engine.
    </p>
    <ul>
      <li>Deep learning models tuned with Bayesian optimization</li>
      <li>Safety and emission limits as constraints</li>
      <li>Combustion balancing between cylinders</li>
    </ul>
    <a href="/projects/nmpc-hydrogen-engine/" class="project-link">View project →</a>
  </div>
</div>

<div class="col-12 col-lg-6">
  <div class="project-card">
    <h3>Physics-Informed Neural Networks and Kolmogorov-Arnold Networks</h3>
    <p class="project-meta">PhD research · Machine learning · Modeling</p>
    <p>
      Control-oriented engine models that combine data with physics.
      A heat-release model in the training loss makes the networks more accurate on operating conditions they have not seen.
    </p>
    <ul>
      <li>Six models (DNN, KAN and hybrids) from three base architectures</li>
      <li>15 to 50% lower error on unseen data than networks without physics</li>
      <li>Temporal KANs for control-oriented modeling</li>
    </ul>
    <a href="/projects/physics-informed-modeling/" class="project-link">View project →</a>
  </div>
</div>

</div>

---

## Industry and Earlier Projects

### Engine Control and Fault Diagnosis at JETCO

At JETCO, I led the engine control and diagnostics group for four-stroke engines.
We wrote C++ ECU software on ARM-based processors and calibrated it across several engine variants.
We developed fault detection logic for oxygen, pressure, temperature, camshaft position and speed sensors.
The speed controller held engine speed within ±50 RPM, and the software went into production at IKCO.

*Engine control · ECU software · C++ on ARM · sensor fault detection · CAN*

---

### Fault Diagnosis of Internal Combustion Engines

This project studied functional analysis and fault diagnosis of engines during hot testing.
Some faults are internal and cannot be seen from outside, such as changes in the spark plug gap.
Others show up at the system level, such as a power imbalance between cylinders.
Both kinds were studied from sensor data by comparing the cylinders with each other.

*Engine diagnostics · sensor-based fault detection · cylinder balancing*

---

### Brain Tumor Classification from MRI Images

We designed a deep residual learning framework that classifies brain tumors from MRI images.
This was my first biomedical machine learning project.
It was published in *Expert Systems with Applications* (2023).

*Deep learning · image classification · medical imaging*

---

### Anomaly Detection in HTTP Logs

During my data science internship at Rahnema College, we used unsupervised learning to detect anomalies in HTTP log data.
We built the preprocessing and evaluation pipelines that help security analysts find unusual activity.

*Unsupervised learning · anomaly detection · cybersecurity*

---

### Water Detection in a Transparent Fuel Cell Using Deep Neural Networks

Measuring water coverage inside a fuel cell is hard, because there is no direct sensor for it.
Standard physical models also do not describe the water dynamics well.
In my M.Sc. thesis, we trained deep neural networks to estimate water coverage in a transparent PEM fuel cell.
Better water estimates can help improve efficiency and extend service life.
This work was published in the *IEEE Sensors Journal* (2020).

*Deep learning · fuel cell diagnostics · data-driven modeling*

---

### Parallel Parking Training in a Driving Simulator

My B.Sc. thesis used the Nasir driving simulator to train novice drivers for parallel parking.
We designed PID and fuzzy steering controllers in C# for a 14-degree-of-freedom vehicle model.
The controllers applied an assist torque to the steering wheel, and the assistance was reduced step by step over time.
This pushed drivers to take more control and build their own skill.
We also used EMG signals from an 8-channel MYO armband to monitor driver stress across the training days.

*Haptics · driver assistance · PID and fuzzy control · human-machine interaction*

---

### Control of PEM Fuel Cells Using Nonlinear and Fuzzy Controllers

We developed and compared several control methods for PEM fuel cells.
These included sliding mode control, feedback linearization, gain scheduling and PID control.
We also explored fuzzy PID, fuzzy sliding mode control and heuristic and metaheuristic optimization.
The goal was better performance and longer service life.

*Nonlinear control · fuzzy control · fuel cell systems*

---

### Design, Control and Analysis of an Inverted Pendulum

We designed a single-degree-of-freedom inverted pendulum and controlled it with a PID controller.
An IMU sensor measured the state.
We evaluated the controller through stabilization and disturbance rejection experiments.

*Classical control · inverted pendulum · embedded sensing*

---

### Modeling and Control of a Quadcopter Using MATLAB and Arduino

We modeled a quadcopter and designed its controller in MATLAB.
We then implemented and tested the controller in real time on an Arduino.

*Multivariable systems · MATLAB-based control design · embedded control*

---

### Simulation and Modeling of Nonlinear Dynamical Systems

As part of an advanced course in analytical dynamics, we modeled and simulated nonlinear dynamical systems.
We used Lagrange, modified Lagrange, augmented, elimination, embedding and Greenwood methods.

*Nonlinear dynamics · analytical modeling · simulation*
