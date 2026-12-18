# Rong Zhang

**Intelligent vehicles · Battery systems · Energy management · Mobile robotics**

Undergraduate student in Intelligent Vehicle Engineering at Hefei University of Technology (B.Eng. expected June 2027). I use experiments, physical modeling, data-driven methods, and control algorithms to study intelligent and electrified vehicle systems.

**[Academic Portfolio](https://zr057.github.io)** · **[Selected Projects](https://zr057.github.io/#research)** · **[Publication](https://doi.org/10.1149/1945-7111/aecfb5)** · **[Email](mailto:zhangrong200506@126.com)**

## Research and engineering interests

- **Battery intelligence:** health-feature extraction, cross-rate transfer learning, and time-series prediction for lithium-ion battery degradation.
- **Intelligent mobile systems:** target sensing, path planning, motion control, and integration of algorithms with physical platforms.
- **Electrified powertrains:** vehicle energy management, battery thermal modeling, and optimization-based strategy evaluation.

## Education

**Hefei University of Technology** · Bachelor of Engineering in Intelligent Vehicle Engineering · Sep 2023–Jun 2027 (expected)

## Selected research and engineering work

### [Cross-Rate Lithium-Ion Battery SOH Prediction](https://zr057.github.io/projects/battery-soh.html)

**Role:** First author and lead researcher · **Implementation:** MATLAB

- Built a target-domain dataset from controlled high-rate pouch-cell aging experiments and integrated it with NASA, CALCE, and XJTU source datasets.
- Engineered degradation-sensitive health features and used Pearson correlation analysis for feature screening.
- Developed a TCN-Transformer framework for local and long-term degradation dynamics, then used Golden Jackal Optimization to tune key model parameters.
- Designed cross-rate pre-training and fine-tuning experiments and compared the proposed method with TCN-Transformer and Transformer baselines across four transfer directions.
- Led result organization, manuscript writing, and three rounds of revision.

> **Access and reproducibility:** The Accepted Manuscript was published online on 16 Dec 2026 through subscription access (non-open access). Research code and experimental data are not publicly released. Reproducibility materials may be shared with faculty members for academic review upon reasonable request, subject to advisor approval and data-use restrictions.

### [Multimodal Autonomous Following Shopping Cart](https://zr057.github.io/projects/follow-me-shopping-robot.html)

**Role:** Project lead · Path-planning development · System integration · Experimental analysis

**Research platform:** ROS, C++ interfaces, MATLAB algorithm studies, STM32 control, UWB, A*, DWA, and PID · **Public reference implementation:** Python

- Developed an indoor following workflow that links target localization, global-local path planning, obstacle avoidance, and Ackermann motion control.
- Used two vehicle-mounted UWB base stations and one target-worn tag to obtain target bearing and range for navigation.
- Coordinated the technical route and contributed to improved A* planning, A*/DWA integration, simulation validation, and physical-platform debugging.
- Recorded a mean following distance of **1.39 m** within the intended **1.0–1.5 m** operating interval; the improved planner reduced explored nodes by **51.98%** and cumulative turning angle by **53.09%** in the reported comparison.

**[View repository](https://github.com/zr057/follow-me-shopping-robot)**

### [PHEV Energy and Battery Thermal Management](https://zr057.github.io/projects/phev-energy-thermal.html)

**Role:** Independent course design · **Implementation:** Python

- Built an end-to-end simulation from CLTC-P road-load demand to power split, battery SOC, heat generation, cooling demand, and temperature evolution.
- Implemented and compared CD-CS, ECMS, Thermal ECMS, and dynamic programming.
- Evaluated fuel, electrical energy, terminal SOC, battery temperature, and cooling demand under a unified comparison framework.
- Used dynamic programming as an offline global reference; under the report's unified evaluation, it achieved **7.05 L/100 km** versus **13.98 L/100 km** for Thermal ECMS, while remaining unsuitable for direct real-time deployment.

**[View repository](https://github.com/zr057/PHEV-Energy-Thermal-Management)**

## Publication

**Rong Zhang**, Xilong Li, and Hai Wang. “Health Prediction of Lithium-ion Batteries via Cross-Rate Transfer Learning Based on a TCN-Transformer Model.” *Journal of The Electrochemical Society*, Accepted Manuscript published online on 16 Dec 2026. Subscription access. **[DOI: 10.1149/1945-7111/aecfb5](https://doi.org/10.1149/1945-7111/aecfb5)**

## Automotive industry experience

### China Automotive Standardization Research Institute, CATARC · Intern

**Intelligent Connected Vehicle / Automotive Standards · Jul–Aug 2026**

- Studied China's intelligent-connected-vehicle standards framework across road-traffic compliance, functional safety, SOTIF, cybersecurity, and data security.
- Compared ISO 11452-1:2025 with earlier international and Chinese editions and reviewed revision materials for scope, terminology, parameters, test methods, figures, units, and normative wording.
- Participated in vehicle-level EMC test preparation, operating-condition setup, monitoring, record checking, and result organization in semi-anechoic and reverberation-chamber environments.
- Gained practical exposure to CANoe, CAN/CAN FD, LIN, and Ethernet for observing vehicle functions and communication status during validation.
- Participated in standards-drafting group meetings related to automotive component immunity standards, and supported industry-needs research, internal technical reviews, feedback consolidation, issue lists, meeting records, and revision documents.

### FORVIA HELLA Electronics · Automotive Lighting R&D Intern

**Nanjing R&D Center · Jul–Aug 2025**

- Supported pre-production validation for an intelligent projection-headlamp program, including full-scenario testing of 8 projection patterns, defect recording, data tracking, and fix verification.
- Prepared test summaries and contributed validated procedures and parameters to user-operation and after-sales documentation.
- Benchmarked 12 newly released global new-energy vehicles across intelligent lighting, convenience functions, and battery-management capabilities.
- Participated in weekly English technical meetings between Chinese and German teams and prepared bilingual records of decisions and follow-up items.

## Campus involvement

**University Media Center · Photographer · Sep 2023–Sep 2025**

- Produced more than 300 documentary photographs for official university communications; more than 80 were selected for university social media, admissions materials, and campus-culture showcases.
- Mentored junior members during event assignments and coordinated work under time-sensitive publication requirements.

## Technical toolkit

- **Programming and modeling:** MATLAB, Python, C++
- **Machine learning:** transfer learning, TCN, Transformer, time-series modeling, feature engineering, hyperparameter optimization
- **Vehicle and battery systems:** battery SOH prediction, energy management, thermal modeling, automotive EMC and standards analysis
- **Robotics and control:** ROS, Gazebo, A*, DWA, PID control, UWB localization, mobile-robot integration
- **Automotive networks and tools:** practical exposure to CANoe, CAN/CAN FD, LIN, and Automotive Ethernet
- **Engineering practice:** experimental design, data acquisition, comparative validation, technical documentation, bilingual technical communication

## Contact

**Academic Portfolio:** [zr057.github.io](https://zr057.github.io)  
**Email:** [zhangrong200506@126.com](mailto:zhangrong200506@126.com)
