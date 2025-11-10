# Matt-Wang
Research Infrastructure Builder
### Hi, I'm Matt 👋

I build **physics-grounded AI systems for optoelectronic and energy devices** —  
from quantum dot LEDs to micro/nanostructured architectures, from DFT descriptors to RL-driven design loops.

- 🎯 Research focus: AI-assisted device architecture search, 3D carrier transport, defect & interface engineering
- 🧠 Tools over slides: I like turning ideas into **reusable frameworks** (workflows, surrogates, tutorials) others can plug into.
- ⚡ Current direction: bridging **first-principles simulation (DFT/TCAD)** with **RL & foundation models** for materials and devices.

Pinned below are some of the projects I’m developing as open, rigorous infrastructure that could naturally integrate into groups like
the **Simulation of Advanced Materials (SAM)** lab.

---

### 🔹 QLED-RLopt – RL for Microstructured QLED Architectures

Reinforcement learning + physics-informed rewards to optimize **layered & micro/nano-structured QLED stacks**  
(e.g. lateral ZnO–QD patterns, multi-EML designs), targeting EQE, charge balance, and 3D recombination profiles.

- Pluggable backends: mock physics, COMSOL/Lumerical CSVs, or learned surrogate models
- Bilingual documentation (EN/简中) for collaboration & onboarding
- Designed as a **clean, modular framework** rather than a one-off script

---

### 🔹 QDLED-3DSim – 3D Carrier Simulation & Surrogate Toolkit

Toolkit for analyzing **3D carrier transport** in patterned QLEDs:
- Parses TCAD/COMSOL outputs into structured metrics (carrier maps, recombination, EQE proxies)
- Featurizes complex geometries and trains **3D CNN / GNN surrogates**
- Pairs naturally with QLED-RLopt as the “high-fidelity oracle” behind RL design

---

If you’re interested in physics-aware AI for real devices, or want to co-design smarter workflows for materials discovery,  
I’d be very happy to connect. 🙂
