# Fall 2025 Master's Thesis Report

This repository contains the Master's Thesis report completed in Fall 2025 at Carnegie Mellon University Thailand (CMKL University).

The project was conducted under the **Artificial Intelligence & Computer Engineering (AiCE)** program as part of the course **41-910 Research and Development**.  
The work was also presented as a research showcase at the **AI Innovation Summit 2025, Bangkok**.

---

## Abstract

**Objective.**  
This study aimed to develop and evaluate a lightweight real-time motor imagery brain–computer interface (MI-BCI) that integrates a deep learning decoder within the BCI2000 framework for virtual drone control using electroencephalography (EEG).

**Approach.**  
An 8-channel Unicorn Hybrid Black headset was used to record left hand, right hand, and both hands motor imagery from a single participant. EEGNet 8,2 was trained in a subject-specific manner using offline data and then deployed for online inference through a Python-based BCPy2000 module. The decoded classes were transmitted via UDP at 125 ms intervals to an AirSim multirotor controller. Signal quality was evaluated using alpha-band event-related desynchronization (ERD), while system performance was assessed through inter-session classification accuracy and real-time decoding metrics. Latency was measured separately for the neural network model and for the full closed-loop system.

**Main Results.**  
Alpha ERD was observed but remained modest, with the both-hands condition showing the clearest bilateral modulation. Inter-session classification accuracy reached 68.2% for the two-class decoder and 49.9% for the three-class decoder. During continuous real-time control, accuracy decreased to 50.4% and 35.3%, respectively. Model-only inference latency was extremely low, measuring 0.87 ms for the two-class decoder and 0.88 ms for the three-class decoder. Full system latency remained stable, with mean values of 3.43 ms and 3.39 ms for the two-class and three-class pipelines.

**Significance.**  
The results demonstrate that a deep learning-based MI-BCI can be implemented within the BCI2000 framework with millisecond-level latency and stable closed-loop operation using low-channel, dry-electrode EEG hardware. Although performance is limited by signal quality and single-subject data, the proposed platform serves as a practical testbed for future research on improved data engineering, robust decoding strategies, and clinically oriented assistive applications.

---

## Keywords

brain–computer interface, motor imagery, EEG, deep learning, real-time systems, virtual drone control
