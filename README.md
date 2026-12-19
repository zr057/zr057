# Rong Zhang

Undergraduate student in Intelligent Vehicle Engineering at Hefei University of Technology (**B.Eng. expected June 2027**). I study intelligent and electrified vehicle systems through experiments, data-driven modeling, control algorithms, and physical-platform validation.

**[Academic Portfolio](https://zr057.github.io)** · **[Publication](https://doi.org/10.1149/1945-7111/aecfb5)** · **[Email](mailto:zhangrong200506@126.com)**

## Selected research and engineering work

### [Health Prediction of Lithium-ion Batteries via Cross-Rate Transfer Learning Based on a TCN-Transformer Model](https://zr057.github.io/projects/battery-soh.html)

- Conducted full-lifecycle high-rate charge-discharge experiments on LG pouch cells and extracted degradation-sensitive health features from laboratory data and the NASA, CALCE, and XJTU datasets using Pearson correlation analysis.
- Developed a cross-rate transfer-learning framework that combines TCN-based local temporal feature extraction, enhanced Transformer-based long-term dependency modeling, source-domain pre-training, and high-rate target-domain fine-tuning, with GJO used for hyperparameter optimization.
- Achieved **0.319%–0.444% MAPE** across four cross-battery transfer settings. The resulting first-author paper was accepted by the *Journal of The Electrochemical Society* and published online as an Accepted Manuscript on **16 Dec 2026**.

**Publication process.** The manuscript underwent two major revisions and one minor revision. The revisions strengthened the cross-battery transfer rationale, added ablation studies, clarified the experimental protocol, health features, methodological contribution, and implementation, and improved the figures and journal formatting. The final revision was submitted on 7 Dec 2026, and the manuscript was accepted by the *Journal of The Electrochemical Society* on **16 Dec 2026**.

**[Project page](https://zr057.github.io/projects/battery-soh.html)** · **[DOI](https://doi.org/10.1149/1945-7111/aecfb5)**

### [Multimodal Autonomous Following Shopping Cart](https://zr057.github.io/projects/follow-me-shopping-robot.html)

- Led a five-member team to develop and validate a multimodal target-following system on a Jetson-based Ackermann research platform, then applied the validated workflow to a differential-drive shopping-cart prototype.
- Integrated UWB AoA/PDOA localization, variable-step Kalman filtering, improved A* global planning, adaptive DWA local planning, and STM32 chassis control.
- Recorded a mean following distance of **1.39 m**; across three simulated map sizes, the improved A* reduced explored nodes by **51.98%** and cumulative turning angle by **53.09%** on average.
- The public Python repository reconstructs the planning logic for inspection and testing; it is not presented as the archived ROS source.

**[Project page](https://zr057.github.io/projects/follow-me-shopping-robot.html)** · **[Code repository](https://github.com/zr057/follow-me-shopping-robot)**

### [Coordinated Energy and Battery Thermal Management for a PHEV](https://zr057.github.io/projects/phev-energy-thermal.html)

- Independently built a Python simulation linking CLTC-P road load, component efficiency, battery SOC, heat generation, active cooling, and temperature evolution.
- Implemented CD-CS, ECMS, Thermal ECMS, and a separate offline dynamic-programming benchmark.
- Under the specified online-strategy comparison, Thermal ECMS held the lowest reported peak battery temperature (**35.0°C**) and ended at **0.612 SOC**; the dynamic-programming result is reported separately as an offline global reference.

**[Project page](https://zr057.github.io/projects/phev-energy-thermal.html)** · **[Code repository](https://github.com/zr057/PHEV-Energy-Thermal-Management)**

## Publication

**Rong Zhang**, Xilong Li, and Hai Wang. “Health Prediction of Lithium-ion Batteries via Cross-Rate Transfer Learning Based on a TCN-Transformer Model.” *Journal of The Electrochemical Society*. Accepted Manuscript published online on 16 Dec 2026. **[DOI: 10.1149/1945-7111/aecfb5](https://doi.org/10.1149/1945-7111/aecfb5)**

## Automotive industry experience

- **CATARC Standards Institute · Jul–Aug 2026:** intelligent-connected-vehicle standards, ISO 11452-1:2025 comparison, vehicle-level EMC validation, CANoe and in-vehicle networks, and standards-drafting group meetings.
- **FORVIA HELLA Electronics · Jul–Aug 2025:** intelligent projection-headlamp validation, defect tracking and fix verification, benchmarking of 12 new-energy vehicles, and bilingual technical communication.

## Technical toolkit

**MATLAB · Python · C++ · transfer learning · time-series modeling · ROS · A* · DWA · PID · UWB sensing · CANoe · CAN/CAN FD · LIN · Automotive Ethernet**

## Contact

**[zr057.github.io](https://zr057.github.io)** · **[zhangrong200506@126.com](mailto:zhangrong200506@126.com)**
