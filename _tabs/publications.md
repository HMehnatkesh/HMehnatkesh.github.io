---
# the default layout is 'page'
icon: fas fa-paperclip
order: 3
---

My papers focus on **machine learning-based control**, **data-driven and physics-informed modeling**, and **experimental validation** on hydrogen/diesel dual-fuel engines.
Earlier papers cover deep learning for medical imaging and fuel cells.
Click **Details** under a paper to see a short summary and the main results.
The small images on the left show one figure and the first page of each paper. Click an image to see it at full size.
Click **BibTeX** under a paper to cite it, or download [all entries as one .bib file](/assets/bib/mehnatkesh.bib).
The full list is also on [Google Scholar](https://scholar.google.com/citations?user=__MvtecAAAAJ&hl=en){:target="_blank" rel="noopener"}.

---

## Journal Papers

<div class="pub-entry has-thumbs">
<div class="pub-thumbs">
<div class="pub-thumb"><a href="/assets/img/papers/tcsme2026-fig.png" target="_blank" rel="noopener" title="Hydrogen port injection and the two diesel direct injections. Their timings are the model inputs. Recolored from the paper."><img src="/assets/img/papers/thumbs/tcsme2026-fig.jpg" alt="Timing diagram of the hydrogen port injection and the diesel pre and main injections" loading="lazy"></a><span>Figure</span></div>
<div class="pub-thumb"><a href="/assets/img/papers/tcsme2026-abstract.jpg" target="_blank" rel="noopener" title="First page and abstract of the paper"><img src="/assets/img/papers/thumbs/tcsme2026-abstract.jpg" alt="First page and abstract of the paper" loading="lazy"></a><span>First page</span></div>
</div>
<div class="pub-body">
<b>H. Mehnatkesh</b>, D. Gordon, and C. R. Koch<br>
<i>Hydrogen/Diesel Dual-Fuel Engines Modeling Using Temporal Kolmogorov-Arnold Networks</i><br>
Transactions of the Canadian Society for Mechanical Engineering, 2026 (invited paper).<br>
<div class="pub-links">
<a href="https://doi.org/10.1139/tcsme-2025-0225" target="_blank" rel="noopener">DOI</a>
<button type="button" class="pub-toggle" aria-expanded="false" aria-controls="pub1-d">Details</button>
<button type="button" class="pub-toggle" aria-expanded="false" aria-controls="pub1-b">BibTeX</button>
</div>
<div class="pub-panel" id="pub1-d" hidden>
<div class="pub-detail">
<p class="pub-summary">This invited journal paper extends our CSME 2025 work on temporal Kolmogorov-Arnold networks (T-KANs).</p>
<p class="pub-summary">Hydrogen/diesel engines are hard to model because the two fuels interact in complex ways. CFD models are often inaccurate across operating conditions. Common data-driven models are hard to interpret.</p>
<p class="pub-summary">The models predict IMEP and NOx from the hydrogen and diesel injection timings. We compared seven models, namely TCN, TCN + KAN, DNN, LSTM, GRU, RNN and the proposed T-KAN. Each model was trained with several lookback windows of past engine cycles. Mutual information analysis gave a physical basis for choosing the lookback.</p>
<p class="pub-points-title">Main results</p>
<ul class="pub-points">
<li>The T-KAN with a lookback of 10 cycles reached R² = 0.956 on test data.</li>
<li>A longer lookback improved accuracy, but the gain was small beyond 10 cycles.</li>
<li>The T-KAN needed about half as many parameters as the DNN and was more accurate.</li>
<li>The T-KAN gave consistent results across different random seeds.</li>
</ul>
</div>
</div>
<div class="pub-panel pub-bib" id="pub1-b" hidden><pre><code>@article{mehnatkesh2026tcsme,
  title     = {Hydrogen/Diesel Dual-Fuel Engines Modeling Using Temporal {Kolmogorov--Arnold} Networks},
  author    = {Mehnatkesh, Hossein and Gordon, David and Koch, Charles Robert},
  journal   = {Transactions of the Canadian Society for Mechanical Engineering},
  volume    = {50},
  pages     = {1--11},
  year      = {2026},
  publisher = {Canadian Science Publishing},
  doi       = {10.1139/tcsme-2025-0225}
}</code></pre></div>
</div>
</div>

<div class="pub-entry has-thumbs">
<div class="pub-thumbs">
<div class="pub-thumb"><a href="/assets/img/papers/cep2026-fig.jpg" target="_blank" rel="noopener" title="The engine test cell, with the dynamometer, emission sensors, hydrogen line and the prototyping ECU rack (dSPACE MicroAutoBox III, Raspberry Pi and NI data acquisition). Figure from the paper."><img src="/assets/img/papers/thumbs/cep2026-fig.jpg" alt="Photos of the six-cylinder engine test cell with labeled sensors and the prototyping ECU rack" loading="lazy"></a><span>Figure</span></div>
<div class="pub-thumb"><a href="/assets/img/papers/cep2026-abstract.jpg" target="_blank" rel="noopener" title="First page and abstract of the paper"><img src="/assets/img/papers/thumbs/cep2026-abstract.jpg" alt="First page and abstract of the paper" loading="lazy"></a><span>First page</span></div>
</div>
<div class="pub-body">
<b>H. Mehnatkesh</b>, J. Kheyrollahi, D. Gordon, and C. R. Koch<br>
<i>Machine Learning–Based Model Predictive Control for Balancing of Combustion in Hydrogen/Diesel Dual-Fuel Engine</i><br>
Control Engineering Practice, 2026.<br>
<div class="pub-links">
<a href="https://doi.org/10.1016/j.conengprac.2026.106869" target="_blank" rel="noopener">DOI</a>
<button type="button" class="pub-toggle" aria-expanded="false" aria-controls="pub2-d">Details</button>
<button type="button" class="pub-toggle" aria-expanded="false" aria-controls="pub2-b">BibTeX</button>
</div>
<div class="pub-panel" id="pub2-d" hidden>
<div class="pub-detail">
<p class="pub-summary">With hydrogen port injection, each cylinder of a multi-cylinder engine can receive a different amount of hydrogen. This causes combustion to differ from one cylinder to another. Too much hydrogen in one cylinder raises its pressure and temperature, which reduces engine durability.</p>
<p class="pub-summary">In this paper, we designed a nonlinear MPC that uses an optimized LSTM network as its engine model. The controller sets the accelerator pedal position, the hydrogen injection duration and five gains for cylinders 2 to 6. It was tested on a six-cylinder 6.7 L engine running on hydrogen and diesel.</p>
<p class="pub-points-title">Main results</p>
<ul class="pub-points">
<li>The controller needed 3 ms per step on average on low-cost hardware. This is well within the 20 ms available at 50 Hz.</li>
<li>It tracked the IMEP reference with a mean absolute error of 0.2 bar.</li>
<li>The IMEP difference between cylinders 4 and 1 decreased by 87%. Between cylinders 3 and 1, it decreased by 75%.</li>
<li>The coefficient of variation across cylinders decreased by 64.4% for IMEP, 29.6% for peak pressure and 5.5% for MPRR.</li>
<li>Cycle-to-cycle stability of IMEP stayed nearly unchanged.</li>
<li>The controller also compensated for an injector that delivered too little fuel.</li>
</ul>
</div>
</div>
<div class="pub-panel pub-bib" id="pub2-b" hidden><pre><code>@article{mehnatkesh2026cep,
  title     = {Machine Learning-Based Model Predictive Control for Balancing of Combustion in Hydrogen/Diesel Dual-Fuel Engine},
  author    = {Mehnatkesh, Hossein and Kheyrollahi, Javad and Gordon, David and Koch, Charles Robert},
  journal   = {Control Engineering Practice},
  volume    = {172},
  pages     = {106869},
  year      = {2026},
  publisher = {Elsevier},
  doi       = {10.1016/j.conengprac.2026.106869}
}</code></pre></div>
</div>
</div>

<div class="pub-entry has-thumbs">
<div class="pub-thumbs">
<div class="pub-thumb"><a href="/assets/img/papers/ijhe2025-fig.png" target="_blank" rel="noopener" title="The data-driven predictive controller. It tracks an IMEP reference and sets the injections of the engine. Recolored from the paper."><img src="/assets/img/papers/thumbs/ijhe2025-fig.jpg" alt="Block diagram of the data-driven predictive controller and the engine" loading="lazy"></a><span>Figure</span></div>
<div class="pub-thumb"><a href="/assets/img/papers/ijhe2025-abstract.jpg" target="_blank" rel="noopener" title="First page and abstract of the paper"><img src="/assets/img/papers/thumbs/ijhe2025-abstract.jpg" alt="First page and abstract of the paper" loading="lazy"></a><span>First page</span></div>
</div>
<div class="pub-body">
<b>H. Mehnatkesh</b>, D. Gordon, and C. R. Koch<br>
<i>Dynamic Emission Analysis of a Hydrogen/Diesel Dual-Fuel Engine Using Clustering Method</i><br>
International Journal of Hydrogen Energy, 2025.<br>
<div class="pub-links">
<a href="https://doi.org/10.1016/j.ijhydene.2025.04.385" target="_blank" rel="noopener">DOI</a>
<button type="button" class="pub-toggle" aria-expanded="false" aria-controls="pub3-d">Details</button>
<button type="button" class="pub-toggle" aria-expanded="false" aria-controls="pub3-b">BibTeX</button>
</div>
<div class="pub-panel" id="pub3-d" hidden>
<div class="pub-detail">
<p class="pub-summary">Converting existing diesel engines to run on hydrogen and diesel can reduce emissions with few changes to the engine. Most emission studies test such engines only at fixed operating points.</p>
<p class="pub-summary">In this paper, we analyzed the emissions under a transient load profile at constant speed. A data-driven predictive controller tracked the load and set the diesel and hydrogen injections within durability limits. The engine was a 4.5 L Cummins diesel engine with hydrogen port injection.</p>
<p class="pub-summary">We then used k-means clustering to group IMEP, NOx, PM and hydrogen energy share into low, medium and high levels.</p>
<p class="pub-points-title">Main results</p>
<ul class="pub-points">
<li>Compared to diesel-only operation, CO2, CO and non-methane hydrocarbons decreased by 57%, 75% and 37%.</li>
<li>Particulate matter was one seventh of the diesel level.</li>
<li>NOx increased at high load because of the hot hydrogen flame.</li>
<li>The clusters show how to keep NOx and PM steady as load rises. A longer main diesel injection and less hydrogen keep NOx steady. More hydrogen and an adjusted diesel pre-injection keep PM steady.</li>
</ul>
</div>
</div>
<div class="pub-panel pub-bib" id="pub3-b" hidden><pre><code>@article{mehnatkesh2025ijhe,
  title     = {Dynamic Emission Analysis of a Hydrogen/Diesel Dual-Fuel Engine Using Clustering Method},
  author    = {Mehnatkesh, Hossein and Gordon, David and Koch, Charles Robert},
  journal   = {International Journal of Hydrogen Energy},
  volume    = {136},
  pages     = {371--382},
  year      = {2025},
  publisher = {Elsevier},
  doi       = {10.1016/j.ijhydene.2025.04.385}
}</code></pre></div>
</div>
</div>

<div class="pub-entry has-thumbs">
<div class="pub-thumbs">
<div class="pub-thumb"><a href="/assets/img/papers/cep2025-fig.png" target="_blank" rel="noopener" title="The DNN-based nonlinear MPC. The acados solver uses the DNN model to compute the injection commands every engine cycle. Recolored from the paper."><img src="/assets/img/papers/thumbs/cep2025-fig.jpg" alt="Block diagram of the DNN-based nonlinear MPC with the acados solver and the engine" loading="lazy"></a><span>Figure</span></div>
<div class="pub-thumb"><a href="/assets/img/papers/cep2025-abstract.jpg" target="_blank" rel="noopener" title="First page and abstract of the paper"><img src="/assets/img/papers/thumbs/cep2025-abstract.jpg" alt="First page and abstract of the paper" loading="lazy"></a><span>First page</span></div>
</div>
<div class="pub-body">
<b>H. Mehnatkesh</b>, A. Winkler, E. Sperling, J. Kheyrollahi, M. Shahbakhti, D. Gordon, and C. R. Koch<br>
<i>Systematic Framework for Deep Learning-Based Predictive Injection Control with Bayesian Hyperparameter Optimization for a Hydrogen/Diesel Dual-Fuel Engine</i><br>
Control Engineering Practice, 2025.<br>
<div class="pub-links">
<a href="https://doi.org/10.1016/j.conengprac.2025.106513" target="_blank" rel="noopener">DOI</a>
<button type="button" class="pub-toggle" aria-expanded="false" aria-controls="pub4-d">Details</button>
<button type="button" class="pub-toggle" aria-expanded="false" aria-controls="pub4-b">BibTeX</button>
</div>
<div class="pub-panel" id="pub4-d" hidden>
<div class="pub-detail">
<p class="pub-summary">This paper gives a step-by-step framework for deep learning-based MPC of a hydrogen/diesel dual-fuel engine.</p>
<p class="pub-summary">The DNN engine model has eight inputs and four outputs, namely IMEP, NOx, particulate matter and MPRR. A two-stage Bayesian optimization searched its architecture and hyperparameters. The goal was high accuracy with a small model. The final network has two hidden layers with 31 and 23 neurons.</p>
<p class="pub-summary">The nonlinear MPC uses this DNN and is solved with acados on a low-cost ARM processor. The engine was tested in hydrogen/diesel mode and compared with standard diesel operation.</p>
<p class="pub-points-title">Main results</p>
<ul class="pub-points">
<li>The controller needed 2 ms per cycle on average. This is ten times shorter than the 20 ms available at 1500 rpm.</li>
<li>The DNN was faster than recurrent networks, which matters for real-time control.</li>
<li>The controller tracked the load with a mean absolute error of 0.19 bar.</li>
<li>The average hydrogen energy share was 68%.</li>
<li>Particulate matter decreased by 87% compared to diesel operation.</li>
</ul>
</div>
</div>
<div class="pub-panel pub-bib" id="pub4-b" hidden><pre><code>@article{mehnatkesh2025cep,
  title     = {Systematic Framework for Deep Learning-Based Predictive Injection Control with {Bayesian} Hyperparameter Optimization for a Hydrogen/Diesel Dual-Fuel Engine},
  author    = {Mehnatkesh, Hossein and Winkler, Alexander and Sperling, Edward and Kheyrollahi, Javad and Shahbakhti, Mahdi and Gordon, David and Koch, Charles Robert},
  journal   = {Control Engineering Practice},
  volume    = {164},
  pages     = {106513},
  year      = {2025},
  publisher = {Elsevier},
  doi       = {10.1016/j.conengprac.2025.106513}
}</code></pre></div>
</div>
</div>

<div class="pub-entry has-thumbs">
<div class="pub-thumbs">
<div class="pub-thumb"><a href="/assets/img/papers/eswa2023-fig.png" target="_blank" rel="noopener" title="The IACO-ResNet framework, from the MRI dataset to the optimized network. Recolored from the paper."><img src="/assets/img/papers/thumbs/eswa2023-fig.jpg" alt="Diagram of the IACO-ResNet framework from MRI dataset to optimized network" loading="lazy"></a><span>Figure</span></div>
<div class="pub-thumb"><a href="/assets/img/papers/eswa2023-abstract.jpg" target="_blank" rel="noopener" title="First page and abstract of the paper"><img src="/assets/img/papers/thumbs/eswa2023-abstract.jpg" alt="First page and abstract of the paper" loading="lazy"></a><span>First page</span></div>
</div>
<div class="pub-body">
<b>H. Mehnatkesh</b>, S. M. J. Jalali, A. Khosravi, and S. Nahavandi<br>
<i>An Intelligent Driven Deep Residual Learning Framework for Brain Tumor Classification Using MRI Images</i><br>
Expert Systems with Applications, 2023.<br>
<div class="pub-links">
<a href="https://doi.org/10.1016/j.eswa.2022.119087" target="_blank" rel="noopener">DOI</a>
<button type="button" class="pub-toggle" aria-expanded="false" aria-controls="pub5-d">Details</button>
<button type="button" class="pub-toggle" aria-expanded="false" aria-controls="pub5-b">BibTeX</button>
</div>
<div class="pub-panel" id="pub5-d" hidden>
<div class="pub-detail">
<p class="pub-summary">Designing the best deep network for medical images usually needs expert knowledge and many manual trials.</p>
<p class="pub-summary">In this paper, we proposed a framework that designs a deep ResNet automatically. The network classifies three types of brain tumors from MRI images, namely meningioma, glioma and pituitary tumors.</p>
<p class="pub-summary">An improved ant colony optimization (IACO) algorithm searches the architecture and hyperparameters. It adds differential evolution and multiple populations to balance search diversity and convergence speed. This helps the search avoid local optima.</p>
<p class="pub-summary">The framework was compared with ResNet models tuned by other evolutionary algorithms, such as ACO, PSO, GA and DE.</p>
<p class="pub-points-title">Main results</p>
<ul class="pub-points">
<li>IACO-ResNet reached an average accuracy of 0.98694.</li>
<li>The framework needs minimal preprocessing and no manual architecture design.</li>
</ul>
</div>
</div>
<div class="pub-panel pub-bib" id="pub5-b" hidden><pre><code>@article{mehnatkesh2023eswa,
  title     = {An Intelligent Driven Deep Residual Learning Framework for Brain Tumor Classification Using {MRI} Images},
  author    = {Mehnatkesh, Hossein and Jalali, Seyed Mohammad Jafar and Khosravi, Abbas and Nahavandi, Saeid},
  journal   = {Expert Systems with Applications},
  volume    = {213},
  pages     = {119087},
  year      = {2023},
  publisher = {Elsevier},
  doi       = {10.1016/j.eswa.2022.119087}
}</code></pre></div>
</div>
</div>

<div class="pub-entry has-thumbs">
<div class="pub-thumbs">
<div class="pub-thumb"><a href="/assets/img/papers/sensors2020-fig.png" target="_blank" rel="noopener" title="The DNN as a virtual sensor. It takes images of the transparent fuel cell and returns the water coverage ratio. Recolored from the paper."><img src="/assets/img/papers/thumbs/sensors2020-fig.jpg" alt="Diagram of fuel cell images going into a deep neural network that outputs water coverage ratio" loading="lazy"></a><span>Figure</span></div>
<div class="pub-thumb"><a href="/assets/img/papers/sensors2020-abstract.jpg" target="_blank" rel="noopener" title="First page and abstract of the paper"><img src="/assets/img/papers/thumbs/sensors2020-abstract.jpg" alt="First page and abstract of the paper" loading="lazy"></a><span>First page</span></div>
</div>
<div class="pub-body">
<b>H. Mehnatkesh</b>, A. Alasty, M. Boroushaki, M. H. Khodsiani, M. R. Hasheminasab, and M. J. Kermani<br>
<i>Estimation of Water Coverage Ratio in Low Temperature PEM-Fuel Cell Using Deep Neural Network</i><br>
IEEE Sensors Journal, 2020.<br>
<div class="pub-links">
<a href="https://doi.org/10.1109/JSEN.2020.2993181" target="_blank" rel="noopener">DOI</a>
<button type="button" class="pub-toggle" aria-expanded="false" aria-controls="pub6-d">Details</button>
<button type="button" class="pub-toggle" aria-expanded="false" aria-controls="pub6-b">BibTeX</button>
</div>
<div class="pub-panel" id="pub6-d" hidden>
<div class="pub-detail">
<p class="pub-summary">The amount of water inside a proton exchange membrane fuel cell (PEMFC) directly affects its performance. In a transparent PEMFC, the water in the gas channel can be seen with a camera. Image processing can measure it, but it is slow and sensitive to the camera position and lighting.</p>
<p class="pub-summary">In this paper, we trained a deep neural network that acts as a virtual sensor for the water coverage ratio. Images of the cathode channel are the input, and six water coverage classes are the output. Each image was divided into 34 parts. This increased the training data and shows where the water collects.</p>
<p class="pub-summary">A genetic algorithm optimized the number of nodes in each layer. Random oversampling and undersampling handled the class imbalance. This paper came from my M.Sc. thesis.</p>
<p class="pub-points-title">Main results</p>
<ul class="pub-points">
<li>The optimized network has the layer structure 4-41-64-120-99-6.</li>
<li>Accuracy was 96.77% on training data and 94.23% on test data.</li>
<li>The DNN processes the images up to 10 times faster than image processing.</li>
</ul>
</div>
</div>
<div class="pub-panel pub-bib" id="pub6-b" hidden><pre><code>@article{mehnatkesh2020sensors,
  title     = {Estimation of Water Coverage Ratio in Low Temperature {PEM}-Fuel Cell Using Deep Neural Network},
  author    = {Mehnatkesh, Hossein and Alasty, Aria and Boroushaki, Mehrdad and Khodsiani, Mohammad Hassan and Hasheminasab, Mohammad Reza and Kermani, Mohammad Jafar},
  journal   = {IEEE Sensors Journal},
  volume    = {20},
  number    = {18},
  pages     = {10679--10686},
  year      = {2020},
  publisher = {IEEE},
  doi       = {10.1109/JSEN.2020.2993181}
}</code></pre></div>
</div>
</div>

---

## Peer-Reviewed Conference Papers

<div class="pub-entry has-thumbs">
<div class="pub-thumbs">
<div class="pub-thumb"><a href="/assets/img/papers/ccta2026-fig.png" target="_blank" rel="noopener" title="The RL-MPC structure. The RL agent either shifts the MPC setpoint or adds to its control input. Recolored from the paper."><img src="/assets/img/papers/thumbs/ccta2026-fig.jpg" alt="Block diagram of reinforcement learning combined with model predictive control" loading="lazy"></a><span>Figure</span></div>
<div class="pub-thumb"><a href="/assets/img/papers/ccta2026-abstract.jpg" target="_blank" rel="noopener" title="First page and abstract of the paper"><img src="/assets/img/papers/thumbs/ccta2026-abstract.jpg" alt="First page and abstract of the paper" loading="lazy"></a><span>First page</span></div>
</div>
<div class="pub-body">
<b>H. Mehnatkesh</b>, D. Gordon, and C. R. Koch<br>
<i>Reinforcement Learning Model Predictive Control for Long-Term Regulation</i><br>
10th IEEE Conference on Control Technology and Applications (CCTA), Vancouver, Canada, 2026.<br>
<div class="pub-links">
<a href="https://doi.org/10.1109/CCTA62090.2026.11684018" target="_blank" rel="noopener">DOI</a>
<button type="button" class="pub-toggle" aria-expanded="false" aria-controls="pub7-d">Details</button>
<button type="button" class="pub-toggle" aria-expanded="false" aria-controls="pub7-b">BibTeX</button>
</div>
<div class="pub-panel" id="pub7-d" hidden>
<div class="pub-detail">
<p class="pub-summary">Many systems have fast and slow dynamics at the same time. MPC is good at short-horizon tracking. Reinforcement learning (RL) can handle long-term effects.</p>
<p class="pub-summary">In this paper, we combined the two on a coupled tank system, which has a fast first tank and a slow second tank. An LSTM model predicted the tank levels for the MPC. The same model served as the environment for training the RL agent.</p>
<p class="pub-summary">We tested two designs. In the first, the RL agent adjusts the MPC setpoint. In the second, the RL action is added to the MPC control input. Both were tested on the real coupled tank setup, with the control laws running on a Raspberry Pi 400.</p>
<p class="pub-summary">The coupled tanks are a safe test case for the engine, which also has fast load dynamics and slow emission dynamics.</p>
<p class="pub-points-title">Main results</p>
<ul class="pub-points">
<li>Adjusting the MPC setpoint reduced the long-term level of tank 2 by 10.4% compared to short-horizon MPC.</li>
<li>Adding the RL action to the MPC input reduced the steady-state error by 61.3%. This came with 3.5 times larger variation in control effort.</li>
<li>Both methods handled unmodeled dynamics and reduced the final steady-state error.</li>
</ul>
</div>
</div>
<div class="pub-panel pub-bib" id="pub7-b" hidden><pre><code>@inproceedings{mehnatkesh2026ccta,
  title     = {Reinforcement Learning Model Predictive Control for Long-Term Regulation},
  author    = {Mehnatkesh, Hossein and Gordon, David and Koch, Charles Robert},
  booktitle = {2026 IEEE Conference on Control Technology and Applications (CCTA)},
  pages     = {283--288},
  year      = {2026},
  publisher = {IEEE},
  doi       = {10.1109/CCTA62090.2026.11684018}
}</code></pre></div>
</div>
</div>

<div class="pub-entry has-thumbs">
<div class="pub-thumbs">
<div class="pub-thumb"><a href="/assets/img/papers/ifacwc2026-fig.png" target="_blank" rel="noopener" title="The LSTM-based nonlinear MPC used for combustion balancing"><img src="/assets/img/papers/thumbs/ifacwc2026-fig.jpg" alt="Block diagram of the LSTM-based nonlinear MPC with the acados solver and the engine" loading="lazy"></a><span>Figure</span></div>
<div class="pub-thumb"><a href="/assets/img/papers/ifacwc2026-abstract.jpg" target="_blank" rel="noopener" title="First page and abstract of the paper"><img src="/assets/img/papers/thumbs/ifacwc2026-abstract.jpg" alt="First page and abstract of the paper" loading="lazy"></a><span>First page</span></div>
</div>
<div class="pub-body">
<b>H. Mehnatkesh</b>, J. Kheyrollahi, D. Gordon, and C. R. Koch<br>
<i>Data-Driven Model Predictive Control for Real-Time Combustion Balancing in Hydrogen/Diesel Dual-Fuel Engines</i><br>
IFAC World Congress, Busan, Republic of Korea, 2026. Published through the congress journal option in <i>Control Engineering Practice</i>, Vol. 172, 106869, 2026.<br>
<div class="pub-links">
<a href="https://doi.org/10.1016/j.conengprac.2026.106869" target="_blank" rel="noopener">DOI</a>
<button type="button" class="pub-toggle" aria-expanded="false" aria-controls="pub8-d">Details</button>

<button type="button" class="pub-toggle" aria-expanded="false" aria-controls="pub8-b">BibTeX</button>
</div>
<div class="pub-panel pub-bib" id="pub8-b" hidden><pre><code>@inproceedings{mehnatkesh2026ifacwc,
  title     = {Data-Driven Model Predictive Control for Real-Time Combustion Balancing in Hydrogen/Diesel Dual-Fuel Engines},
  author    = {Mehnatkesh, Hossein and Kheyrollahi, Javad and Gordon, David and Koch, Charles Robert},
  booktitle = {IFAC World Congress},
  address   = {Busan, Republic of Korea},
  month     = aug,
  year      = {2026}
}</code></pre></div>
<div class="pub-panel" id="pub8-d" hidden>
<div class="pub-detail">
<p class="pub-summary">This paper was presented at the IFAC World Congress in Busan. Through the congress journal option, it was published as the <i>Control Engineering Practice</i> (2026) paper above. To cite this work, please use the BibTeX of that paper.</p>
<p class="pub-summary">The nonlinear MPC uses an optimized LSTM network as its engine model. The controller has 7 inputs and 10 outputs. It was tested on a six-cylinder 6.7 L Cummins engine running on hydrogen and diesel.</p>
<p class="pub-points-title">Main results</p>
<ul class="pub-points">
<li>The controller needed 3 ms per step on average on low-cost hardware. This is well within the 20 ms available at 50 Hz.</li>
<li>It tracked the IMEP reference with a mean absolute error of 0.2 bar.</li>
<li>IMEP differences between cylinders decreased by up to 87%.</li>
<li>The coefficient of variation across cylinders decreased by 29.6% for peak pressure and 5.5% for MPRR.</li>
</ul>
</div>
</div>
</div>
</div>

<div class="pub-entry has-thumbs">
<div class="pub-thumbs">
<div class="pub-thumb"><a href="/assets/img/papers/ifac2025-fig.png" target="_blank" rel="noopener" title="The three base networks (DNN, KAN and KAN-DNN) and their PINN versions with the physics loss. Recolored from the paper."><img src="/assets/img/papers/thumbs/ifac2025-fig.jpg" alt="Diagrams of DNN, KAN and KAN-DNN networks with their physics-informed versions" loading="lazy"></a><span>Figure</span></div>
<div class="pub-thumb"><a href="/assets/img/papers/ifac2025-abstract.jpg" target="_blank" rel="noopener" title="First page and abstract of the paper"><img src="/assets/img/papers/thumbs/ifac2025-abstract.jpg" alt="First page and abstract of the paper" loading="lazy"></a><span>First page</span></div>
</div>
<div class="pub-body">
<b>H. Mehnatkesh</b>, D. Gordon, and C. R. Koch<br>
<i>Physics-Informed Neural Networks for In-Cylinder Pressure Prediction in Hydrogen/Diesel Dual-Fuel Engines</i><br>
11th IFAC International Symposium on Advances in Automotive Control (AAC), Eindhoven, Netherlands, 2025. IFAC-PapersOnLine 59(5), pp. 7–12.<br>
<div class="pub-links">
<a href="https://doi.org/10.1016/j.ifacol.2025.07.073" target="_blank" rel="noopener">DOI</a>
<button type="button" class="pub-toggle" aria-expanded="false" aria-controls="pub9-d">Details</button>
<button type="button" class="pub-toggle" aria-expanded="false" aria-controls="pub9-b">BibTeX</button>
</div>
<div class="pub-panel" id="pub9-d" hidden>
<div class="pub-detail">
<p class="pub-summary">In-cylinder pressure is a key signal for checking combustion health in a hydrogen/diesel engine. It is usually measured with expensive piezoelectric sensors. Simple combustion models such as the Wiebe function often do not match the measured pressure at different operating points.</p>
<p class="pub-summary">In this paper, we compared machine learning models and physics-informed neural networks (PINNs) for predicting in-cylinder pressure. The inputs are crank angle data and injection timings. The PINNs add a single-zone heat-release model to the training loss and learn its unknown parameters at the same time. We tested DNN, KAN and KAN-DNN networks, each with and without the physics loss. See the <a href="/projects/physics-informed-modeling/">project page</a> for more.</p>
<p class="pub-points-title">Main results</p>
<ul class="pub-points">
<li>Without physics, the models had high errors on unseen data. The physics loss improved generalization.</li>
<li>The best model, PINN-KAN-DNN, reached an RMSE of 15.1 bar and R² = 0.975 on unseen data.</li>
<li>Its RMSE was 14.8%, 50.3% and 16.3% lower than the DNN, KAN and KAN-DNN without physics.</li>
<li>Such a model can act as a low-cost observer for IMEP, MPRR and peak pressure.</li>
</ul>
</div>
</div>
<div class="pub-panel pub-bib" id="pub9-b" hidden><pre><code>@article{mehnatkesh2025ifac,
  title     = {Physics-Informed Neural Networks for In-Cylinder Pressure Prediction in Hydrogen/Diesel Dual-Fuel Engines},
  author    = {Mehnatkesh, Hossein and Gordon, David and Koch, Charles Robert},
  journal   = {IFAC-PapersOnLine},
  volume    = {59},
  number    = {5},
  pages     = {7--12},
  year      = {2025},
  publisher = {Elsevier},
  doi       = {10.1016/j.ifacol.2025.07.073}
}</code></pre></div>
</div>
</div>

<div class="pub-entry has-thumbs">
<div class="pub-thumbs">
<div class="pub-thumb"><a href="/assets/img/papers/csme2025-fig.png" target="_blank" rel="noopener" title="The temporal KAN. Past cycles go in, and the next IMEP and NOx come out. Recolored from the paper."><img src="/assets/img/papers/thumbs/csme2025-fig.jpg" alt="Diagram of the temporal Kolmogorov-Arnold network architecture" loading="lazy"></a><span>Figure</span></div>
<div class="pub-thumb"><a href="/assets/img/papers/csme2025-abstract.jpg" target="_blank" rel="noopener" title="First page and abstract of the paper"><img src="/assets/img/papers/thumbs/csme2025-abstract.jpg" alt="First page and abstract of the paper" loading="lazy"></a><span>First page</span></div>
</div>
<div class="pub-body">
<b>H. Mehnatkesh</b>, D. Gordon, and C. R. Koch<br>
<i>Temporal Kolmogorov–Arnold Networks for Control-Oriented Modeling of Hydrogen/Diesel Dual-Fuel Engines</i><br>
Canadian Society for Mechanical Engineering (CSME), Montréal, Canada, 2025.<br>
<div class="pub-links">
<a href="https://doi.org/10.82417/0qf8-1z76" target="_blank" rel="noopener">DOI</a>
<button type="button" class="pub-toggle" aria-expanded="false" aria-controls="pub10-d">Details</button>
<button type="button" class="pub-toggle" aria-expanded="false" aria-controls="pub10-b">BibTeX</button>
</div>
<div class="pub-panel" id="pub10-d" hidden>
<div class="pub-detail">
<p class="pub-summary">This conference paper introduced temporal Kolmogorov-Arnold networks (T-KANs) for control-oriented modeling of a hydrogen/diesel engine.</p>
<p class="pub-summary">The T-KAN uses one hidden layer and a window of past cycles to predict IMEP and NOx. Seven deep learning models were trained with different lookback windows. Mutual information measured how strongly the inputs and outputs depend on each other over time.</p>
<p class="pub-summary">An extended version was invited to the <i>Transactions of the CSME</i> (2026).</p>
<p class="pub-points-title">Main results</p>
<ul class="pub-points">
<li>With a lookback of 10 cycles, the T-KAN reached R² = 0.956.</li>
<li>A longer lookback improved accuracy but needed more computation.</li>
</ul>
</div>
</div>
<div class="pub-panel pub-bib" id="pub10-b" hidden><pre><code>@inproceedings{mehnatkesh2025csme,
  title     = {Temporal {Kolmogorov--Arnold} Networks for Control-Oriented Modeling of Hydrogen/Diesel Dual-Fuel Engines},
  author    = {Mehnatkesh, Hossein and Gordon, David and Koch, Charles Robert},
  booktitle = {Canadian Society for Mechanical Engineering (CSME)},
  address   = {Montr{\&#x27;e}al, Canada},
  year      = {2025},
  publisher = &#123;{\&#x27;E}cole de Technologie Sup{\&#x27;e}rieure},
  doi       = {10.82417/0qf8-1z76}
}</code></pre></div>
</div>
</div>

<div class="pub-entry has-thumbs">
<div class="pub-thumbs">
<div class="pub-thumb"><a href="/assets/img/papers/isme2019-fig.jpg" target="_blank" rel="noopener" title="The driving simulator used in this study"><img src="/assets/img/papers/thumbs/isme2019-fig.jpg" alt="The driving simulator used for parallel park training" loading="lazy"></a><span>Figure</span></div>
</div>
<div class="pub-body">
<b>H. Mehnatkesh</b> and A. Nahvi<br>
<i>Parallel Park Training Using Haptic Assist Torque in Driving Simulator</i> (in Persian)<br>
ISME27 Conference, 2019.<br>
<div class="pub-links">
<a href="https://civilica.com/doc/906972/" target="_blank" rel="noopener">Link</a>
<button type="button" class="pub-toggle" aria-expanded="false" aria-controls="pub14-b">BibTeX</button>
</div>
<div class="pub-panel pub-bib" id="pub14-b" hidden><pre><code>@inproceedings{mehnatkesh2019isme,
  title     = {Parallel Park Training Using Haptic Assist Torque in Driving Simulator},
  author    = {Mehnatkesh, Hossein and Nahvi, Ali},
  booktitle = {Iranian Society of Mechanical Engineers Conference (ISME27)},
  address   = {Tehran, Iran},
  pages     = {1131--1136},
  year      = {2019},
  note      = {In Persian},
  url       = {https://civilica.com/doc/906972/}
}</code></pre></div>
<p class="pub-summary">This paper came from my B.Sc. thesis on driver training in a driving simulator.</p>
</div>
</div>

---

## Conference Papers (Not Peer-Reviewed)

<div class="pub-entry has-thumbs">
<div class="pub-thumbs">
<div class="pub-thumb"><a href="/assets/img/papers/cics2026-fig.png" target="_blank" rel="noopener" title="Hydrogen port injection and the diesel pre and main injections used in the tests. Recolored from the paper."><img src="/assets/img/papers/thumbs/cics2026-fig.jpg" alt="Timing diagram of hydrogen injection and diesel pre and main injections" loading="lazy"></a><span>Figure</span></div>
<div class="pub-thumb"><a href="/assets/img/papers/cics2026-abstract.jpg" target="_blank" rel="noopener" title="First page and abstract of the paper"><img src="/assets/img/papers/thumbs/cics2026-abstract.jpg" alt="First page and abstract of the paper" loading="lazy"></a><span>First page</span></div>
</div>
<div class="pub-body">
S. Leichsenring, <b>H. Mehnatkesh</b>, D. Gordon, and C. R. Koch<br>
<i>Performance and Emission Characteristics of a Hydrogen-Diesel Dual-Fuel Engine with Fixed Exhaust Gas Recirculation, Varying Hydrogen Energy Share and Intake Boost</i><br>
Combustion Institute, Canadian Section (CICS), Concordia University, Montréal, Canada, 2026.
<div class="pub-links">
<button type="button" class="pub-toggle" aria-expanded="false" aria-controls="pub11-d">Details</button>

<button type="button" class="pub-toggle" aria-expanded="false" aria-controls="pub11-b">BibTeX</button>
</div>
<div class="pub-panel pub-bib" id="pub11-b" hidden><pre><code>@inproceedings{leichsenring2026cics,
  title     = {Performance and Emission Characteristics of a Hydrogen-Diesel Dual-Fuel Engine with Fixed Exhaust Gas Recirculation, Varying Hydrogen Energy Share and Intake Boost},
  author    = {Leichsenring, Sarah and Mehnatkesh, Hossein and Gordon, David and Koch, Charles Robert},
  booktitle = {Combustion Institute, Canadian Section (CI/CS) Spring Technical Meeting},
  address   = {Montr{\&#x27;e}al, Canada},
  month     = may,
  year      = {2026}
}</code></pre></div>
<div class="pub-panel" id="pub11-d" hidden>
<div class="pub-detail">
<p class="pub-summary">This study measured the combustion and emissions of a 6.7 L six-cylinder Cummins engine in hydrogen/diesel mode. Tests ran at steady state at 1500 rpm and 8 bar IMEP, with a fixed 20% EGR valve opening.</p>
<p class="pub-summary">The hydrogen energy share was varied from 0% to 45%. The turbocharger (VGT) vane position was varied from 0% to 70%.</p>
<p class="pub-points-title">Main results</p>
<ul class="pub-points">
<li>Indicated efficiency increased from 38% for diesel without boost to 43.8% at 45% hydrogen and 70% VGT.</li>
<li>Soot decreased by up to 86%, while NOx increased from 8 to 11 g/kWh.</li>
<li>More boost kept MPRR below 12 bar/CAD as hydrogen increased.</li>
<li>Hydrogen slip increased with boost and decreased with more hydrogen.</li>
</ul>
</div>
</div>
</div>
</div>

<div class="pub-entry has-thumbs">
<div class="pub-thumbs">
<div class="pub-thumb"><a href="/assets/img/papers/cics2024-emission-fig.png" target="_blank" rel="noopener" title="The DNN engine model, with eight inputs and four outputs. Recolored from the paper."><img src="/assets/img/papers/thumbs/cics2024-emission-fig.jpg" alt="Diagram of the DNN with eight inputs and four outputs" loading="lazy"></a><span>Figure</span></div>
<div class="pub-thumb"><a href="/assets/img/papers/cics2024-emission-abstract.jpg" target="_blank" rel="noopener" title="First page and abstract of the paper"><img src="/assets/img/papers/thumbs/cics2024-emission-abstract.jpg" alt="First page and abstract of the paper" loading="lazy"></a><span>First page</span></div>
</div>
<div class="pub-body">
<b>H. Mehnatkesh</b>, E. Sperling, J. Kheyrollahi, M. Shahbakhti, D. Gordon, and C. R. Koch<br>
<i>Emission Analysis in Data-Driven Model Predictive Control of Hydrogen/Diesel Dual-Fuel Engines</i><br>
Combustion Institute, Canadian Section (CICS), Ontario, Canada, 2024.<br>
<div class="pub-links">
<a href="https://www.combustion-institute.ca/wp-content/uploads/2024/05/CICS_2024_Program_May10.pdf" target="_blank" rel="noopener">Program</a>
<button type="button" class="pub-toggle" aria-expanded="false" aria-controls="pub12-d">Details</button>

<button type="button" class="pub-toggle" aria-expanded="false" aria-controls="pub12-b">BibTeX</button>
</div>
<div class="pub-panel pub-bib" id="pub12-b" hidden><pre><code>@inproceedings{mehnatkesh2024cics,
  title     = {Emission Analysis in Data-Driven Model Predictive Control of Hydrogen/Diesel Dual-Fuel Engines},
  author    = {Mehnatkesh, Hossein and Sperling, Edward and Kheyrollahi, Javad and Shahbakhti, Mahdi and Gordon, David and Koch, Charles Robert},
  booktitle = {Combustion Institute, Canadian Section (CI/CS) Spring Technical Meeting},
  address   = {Ontario, Canada},
  year      = {2024}
}</code></pre></div>
<div class="pub-panel" id="pub12-d" hidden>
<div class="pub-detail">
<p class="pub-summary">This paper presented a nonlinear MPC that uses a DNN model of a modified 4.5 L Cummins engine running on hydrogen and diesel. The DNN has eight inputs and four outputs, namely IMEP, NOx, soot and MPRR. Bayesian optimization found a small network with 1,111 parameters.</p>
<p class="pub-summary">The controller ran in real time on a Raspberry Pi with the acados solver. It tracked an IMEP load trajectory while respecting emission and pressure rise limits.</p>
<p class="pub-points-title">Main results</p>
<ul class="pub-points">
<li>Mean computation time was 2 ms, ten times below the 20 ms available at 1500 rpm.</li>
<li>IMEP was tracked with a mean absolute error of 0.19 bar, with 68% average hydrogen use.</li>
<li>Soot decreased by up to 87% compared to the production controller. NOx increased by 78%.</li>
</ul>
</div>
</div>
</div>
</div>

<div class="pub-entry has-thumbs">
<div class="pub-thumbs">
<div class="pub-thumb"><a href="/assets/img/papers/cics2024-slip-fig.png" target="_blank" rel="noopener" title="In-cylinder pressure for four diesel injection timings, with 6% and 8% hydrogen in the intake air"><img src="/assets/img/papers/thumbs/cics2024-slip-fig.jpg" alt="In-cylinder pressure curves for four diesel injection timings" loading="lazy"></a><span>Figure</span></div>
<div class="pub-thumb"><a href="/assets/img/papers/cics2024-slip-abstract.jpg" target="_blank" rel="noopener" title="First page and abstract of the paper"><img src="/assets/img/papers/thumbs/cics2024-slip-abstract.jpg" alt="First page and abstract of the paper" loading="lazy"></a><span>First page</span></div>
</div>
<div class="pub-body">
E. Sperling, <b>H. Mehnatkesh</b>, J. Kheyrollahi, C. R. Koch, and D. Gordon<br>
<i>Hydrogen Slip Measurement in a Hydrogen Diesel Dual-Fuel Engine</i><br>
Combustion Institute, Canadian Section (CICS), Ontario, Canada, 2024.<br>
<div class="pub-links">
<a href="https://www.combustion-institute.ca/wp-content/uploads/2024/05/CICS_2024_Program_May10.pdf" target="_blank" rel="noopener">Program</a>
<button type="button" class="pub-toggle" aria-expanded="false" aria-controls="pub13-d">Details</button>

<button type="button" class="pub-toggle" aria-expanded="false" aria-controls="pub13-b">BibTeX</button>
</div>
<div class="pub-panel pub-bib" id="pub13-b" hidden><pre><code>@inproceedings{sperling2024cics,
  title     = {Hydrogen Slip Measurement in a Hydrogen Diesel Dual-Fuel Engine},
  author    = {Sperling, Edward and Mehnatkesh, Hossein and Kheyrollahi, Javad and Koch, Charles Robert and Gordon, David},
  booktitle = {Combustion Institute, Canadian Section (CI/CS) Spring Technical Meeting},
  address   = {Ontario, Canada},
  year      = {2024}
}</code></pre></div>
<div class="pub-panel" id="pub13-d" hidden>
<div class="pub-detail">
<p class="pub-summary">This study measured how much hydrogen leaves the engine unburned, which is called hydrogen slip. Earlier MPC tests on our engine showed up to 50% slip at low load.</p>
<p class="pub-summary">The tests used a 4.5 L Cummins engine at 1500 rpm with 2 to 9% hydrogen in the intake air. The hydrogen sensor was first checked for cross-sensitivity to CO on the engine and on a calibration rig.</p>
<p class="pub-points-title">Main results</p>
<ul class="pub-points">
<li>Slip reached 50% with 3.5% hydrogen in the intake air and diesel injection at TDC.</li>
<li>Slip decreased strongly above this low-load range.</li>
<li>Advancing the diesel injection to 10 to 20 degrees before TDC reduced slip.</li>
<li>The sensor was cross-sensitive to CO only above 800 ppm.</li>
</ul>
</div>
</div>
</div>
</div>

<script>
  /* Details and BibTeX buttons. Only one panel is open at a time on the page. */
  document.addEventListener('click', function (e) {
    var btn = e.target.closest('.pub-toggle');
    if (!btn) return;
    var panel = document.getElementById(btn.getAttribute('aria-controls'));
    var opening = panel.hidden;
    document.querySelectorAll('.pub-toggle[aria-expanded="true"]').forEach(function (b) {
      b.setAttribute('aria-expanded', 'false');
      document.getElementById(b.getAttribute('aria-controls')).hidden = true;
    });
    if (opening) {
      panel.hidden = false;
      btn.setAttribute('aria-expanded', 'true');
    }
  });
</script>
