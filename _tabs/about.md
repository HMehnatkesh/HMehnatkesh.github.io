---
# the default layout is 'page'
icon: fas fa-info-circle
order: 1
---

## Hi, I'm Hossein

I am a PhD candidate in Mechanical Engineering at the University of Alberta.
I work in the Mechanical Engineering Energy Control Lab (MEECL), supervised by Bob Koch and David Gordon.
I expect to graduate in September 2027.

My research brings **machine learning** and **control theory** together.
I build models of engine dynamics from experimental data.
Then I use these models inside **model predictive controllers** that solve an optimization problem in every engine cycle.
The controllers run in real time with acados on low-cost embedded hardware connected to a dSPACE MicroAutoBox III.
I test them on a running **hydrogen/diesel dual-fuel engine**.

Before my PhD, I spent two years in industry as a Senior Control Engineer at JETCO in Tehran.
I led the engine control and diagnostics group there.
Our C++ ECU software and fault detection logic went into production at IKCO.

I care most about methods that still work after they leave the simulator.
I test every controller in SIL/HIL before running it on real hardware.

---

## What I work on

- **Machine learning-based MPC.** Learned models predict the engine response, and the controller uses these predictions to set the fuel injection in each cycle. Safety and emission limits are handled as constraints.
- **Physics-informed and control-oriented modeling.** I build physics-informed neural networks (PINNs) and temporal Kolmogorov-Arnold networks (KANs). Physics-informed model had 15 to 50% lower error on unseen data than the same networks without physics.
- **Reinforcement learning and predictive control.** I study how reinforcement learning can improve MPC, and I compare RL-enhanced control methods under the same test conditions.
- **Small and fast models for embedded hardware.** I shrink models with quantization, pruning and knowledge distillation so they meet real-time limits. I have deployed models on NVIDIA Jetson through ONNX and TensorRT.
- **Experimental data and emissions.** I built the lab's engine platform and the Python pipelines that clean and time-align its multi-sensor data. I also use clustering to study dynamic emission behavior.

More details are on the [Projects](/projects/) page.

---

## Research interests

I am interested in **safe learning-based control for real systems**.
I want learned controllers that can keep improving after deployment without breaking safety limits.
I am also interested in physics-informed machine learning and in compact models for embedded hardware.
I follow AI safety research closely, because many of its questions also appear in learning-based control.

---

## Skills

| Area | Tools and methods |
|---|---|
| Programming | Python, C/C++, C#, SQL, Bash, MATLAB/Simulink, LabVIEW, Git, Linux, LaTeX |
| Machine learning | PyTorch, TensorFlow, Keras, scikit-learn, XGBoost, pandas, NumPy, Jupyter |
| Models | Deep sequence models, Transformers, CNNs, TCNs, autoencoders, PINNs, KANs, Gaussian processes |
| Methods | Optimization, Bayesian optimization, statistical inference, signal processing, wavelets, reinforcement learning, clustering |
| Computer vision | OpenCV, Keras-OCR, document parsing, image preprocessing, object detection and segmentation |
| Control | MPC and nonlinear MPC, real-time optimization with acados, PID and fuzzy control |
| Edge AI | Quantization, pruning, knowledge distillation, ONNX, TensorRT, TFLite, NVIDIA Jetson, CUDA training |
| LLM work | LLM APIs, retrieval-augmented generation (RAG), embeddings, LLM agents with tool use |
| Data | ETL pipelines, data curation, feature engineering, time-series alignment, data augmentation, PostgreSQL, experiment tracking |
| Deployment | Docker, Apptainer, AWS, FastAPI, pytest |
| Real-time and embedded | dSPACE MicroAutoBox II and III, ControlDesk, ConfigurationDesk, RapidPro, HIL/SIL testing, CAN bus, UDP, Modbus, STM32, Delta PLC, Raspberry Pi, Arduino |

---

## Professional membership

I am an Engineer-in-Training (E.I.T.) with APEGA.

---

## Get in touch

I am happy to talk about learning-based MPC, safe reinforcement learning for real systems, and control-oriented machine learning.
If you would like a copy of my CV, please send me an email.
My contact details are on the [Contact](/contact/) page.
