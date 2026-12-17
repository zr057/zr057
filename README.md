# Rong Zhang

**Battery intelligence · Vehicle energy management · Autonomous systems**

B.Eng. candidate in Intelligent Vehicle Engineering at Hefei University of Technology (expected Jun 2027). I study how data-driven models, physical experiments, and control methods can improve the reliability and intelligence of electrified vehicles.

**[Research Portfolio](https://zr057.github.io)** · **[Selected Projects](https://zr057.github.io/#projects)** · **[Industry Experience](https://zr057.github.io/#experience)**

## Research profile

My research connects experiments, data-driven modeling, and engineering validation. In a lithium-ion battery health study, I conducted high-rate aging experiments, built the target dataset, developed a transfer-learning model, evaluated it across batteries, and led the first-author manuscript and its revisions. My current interests include battery health and prognostics, machine learning for physical systems, vehicle energy and thermal management, and intelligent vehicle control.

### Current research at a glance

- **First-author article:** Accepted Manuscript available online from the *Journal of The Electrochemical Society* since 16 Dec 2026 · **[DOI: 10.1149/1945-7111/aecfb5](https://doi.org/10.1149/1945-7111/aecfb5)**
- **Experimental work:** full-life high-rate aging tests on 3 commercial LG NMC32 pouch cells
- **Modeling work:** GJO-TCN-Transformer with source-domain pre-training and target-domain fine-tuning
- **Evaluation:** 8 public source cells, 3 laboratory target cells, and 4 cross-battery transfer settings; reported MAPE of **0.319%–0.444%**

## Selected research and engineering work

### [Cross-Rate Lithium-Ion Battery SOH Prediction](https://zr057.github.io/projects/battery-soh.html)

**Role:** First author and lead researcher · **Implementation:** MATLAB

- Built a target-domain dataset from controlled high-rate pouch-cell aging experiments and integrated it with NASA, CALCE, and XJTU source datasets.
- Engineered degradation-sensitive health features and used Pearson correlation analysis for feature screening.
- Developed a TCN-Transformer framework for local and long-term degradation dynamics, then used Golden Jackal Optimization to tune key model parameters.
- Designed cross-rate pre-training and fine-tuning experiments and compared the proposed method with TCN-Transformer and Transformer baselines across four transfer directions.
- Led result organization, manuscript writing, and three rounds of revision.

> **Access and reproducibility:** The Accepted Manuscript has been available online since 16 Dec 2026 through subscription access (non-open access). Research code and experimental data are not publicly released. Reproducibility materials may be shared with faculty members for academic review upon reasonable request, subject to advisor approval and data-use restrictions.

### [FollowMe Autonomous Shopping Cart](https://zr057.github.io/projects/follow-me-shopping-robot.html)

**Role:** Team project and system integration · **Stack:** ROS, C++, UWB, A*, DWA, PID

- Developed an indoor following workflow that links target localization, global-local path planning, obstacle avoidance, and Ackermann motion control.
- Used two vehicle-mounted UWB base stations and one target-worn tag to obtain target bearing and range for navigation.
- Contributed to improved A* planning, A*/DWA integration, simulation validation, and physical-platform debugging.
- Achieved a mean following distance of **1.39 m** within the intended **1.0–1.5 m** operating interval.

**[View repository](https://github.com/zr057/follow-me-shopping-robot)**

### [PHEV Energy and Battery Thermal Management](https://zr057.github.io/projects/phev-energy-thermal.html)

**Role:** Independent course design · **Implementation:** Python

- Built an end-to-end simulation from CLTC-P road-load demand to power split, battery SOC, heat generation, cooling demand, and temperature evolution.
- Implemented and compared CD-CS, ECMS, Thermal ECMS, and dynamic programming.
- Examined the trade-off among fuel consumption, SOC sustainability, battery temperature, and cooling power.

**[View repository](https://github.com/zr057/PHEV-Energy-Thermal-Management)**

## Automotive industry experience

### FORVIA HELLA Electronics · Automotive Lighting R&D Intern

**Nanjing R&D Center · Jul–Aug 2025**

- Supported pre-production validation for an intelligent projection-headlamp program, including full-scenario testing of 8 projection patterns, defect recording, data tracking, and fix verification.
- Prepared test summaries and contributed validated procedures and parameters to user-operation and after-sales documentation.
- Benchmarked 12 newly released global new-energy vehicles across intelligent lighting, convenience functions, and battery-management capabilities.
- Participated in weekly English technical meetings between Chinese and German teams and prepared bilingual records of decisions and follow-up items.

### China Automotive Standardization Research Institute, CATARC · Intern

**Intelligent Connected Vehicle / Automotive Standards · Jul–Aug 2026**

- Studied China's intelligent-connected-vehicle standards framework across road-traffic compliance, functional safety, SOTIF, cybersecurity, and data security.
- Compared ISO 11452-1:2025 with earlier international and Chinese editions and reviewed revision materials for scope, terminology, parameters, test methods, figures, units, and normative wording.
- Participated in vehicle-level EMC test preparation, operating-condition setup, monitoring, record checking, and result organization in semi-anechoic and reverberation-chamber environments.
- Gained practical exposure to CANoe, CAN/CAN FD, LIN, and Ethernet for observing vehicle functions and communication status during validation.
- Supported industry-needs research, internal technical reviews, and standards-drafting meetings by organizing feedback, issue lists, meeting records, and revision documents.

## Technical toolkit

- **Programming and modeling:** MATLAB, Python, C++
- **Machine learning:** transfer learning, TCN, Transformer, time-series modeling, feature engineering, hyperparameter optimization
- **Vehicle and battery systems:** battery SOH prediction, energy management, thermal modeling, automotive EMC and standards analysis
- **Robotics and control:** ROS, Gazebo, A*, DWA, PID control, UWB localization, mobile-robot integration
- **Engineering practice:** experimental design, data acquisition, comparative validation, technical documentation, bilingual technical communication

## Publication

**Rong Zhang**, Xilong Li, and Hai Wang. “Health Prediction of Lithium-ion Batteries via Cross-Rate Transfer Learning Based on a TCN-Transformer Model.” *Journal of The Electrochemical Society*, Accepted Manuscript available online since 16 Dec 2026. Subscription access. **[https://doi.org/10.1149/1945-7111/aecfb5](https://doi.org/10.1149/1945-7111/aecfb5)**

## Contact

Project evidence, figures, and contact information are available on my **[research portfolio](https://zr057.github.io)**.
