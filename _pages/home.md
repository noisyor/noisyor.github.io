---
title: "Home"
layout: single
author_profile: false
page_navigation: false
---

![Profile]({{ "/assets/saion.jpg" | relative_url }}){: .align-left style="max-width: 150px; border-radius: 50%;" }

### Saion K. Roy
Postdoctoral Researcher, Northeastern University
📍 Boston, MA | ✉️ sai.roy@northeastern.edu

[CV (PDF)](/assets/Saion_K_Roy_CV.pdf) · [Google Scholar](https://scholar.google.com/citations?user=80pyo_4AAAAJ&hl=en) · [DBLP](https://dblp.org/pid/320/8027.html)

---

## About Me

I am a postdoctoral researcher in the [Department of Electrical and Computer Engineering](https://ece.northeastern.edu/) at Northeastern University, working with Prof. [Yunsi Fei](https://coe.northeastern.edu/people/fei-yunsi/). In 2024, I earned my Ph.D. in [Electrical and Computer Engineering](https://ece.illinois.edu/) from the University of Illinois Urbana-Champaign (UIUC), advised by Prof. [Naresh R. Shanbhag](https://shanbhag.ece.illinois.edu/). Before that, I received my bachelor's and master's in [Electronics and Electrical Communication Engineering](https://www.iitkgp.ac.in/department/EC) from IIT Kharagpur in 2018.

My research examines how the physical behavior of AI hardware shapes both compute accuracy and information leakage. In analog in-memory computing (IMC), the digitized readout is a noisy observation of an ideal dot product. Taking a communication-inspired view of this computation allows us to characterize energy-accuracy trade-offs and guide the design of an accuracy-boosted 22 nm MRAM IMC chip. The same noisy readout can expose stored weights to attackers. Thus, design choices that improve accuracy also shape the attack surface for information leakage.

Extending this analysis to commercial AI accelerators, my research also characterized how timing, memory access, and power activity can reveal protected data, while hardware faults can alter inference. My goal is to model accelerator accuracy, energy efficiency, information leakage, and fault sensitivity together, then use these models to guide circuit, architecture, and algorithm co-design toward secure, energy-efficient AI accelerators on the Pareto frontier of energy, accuracy, and security. My recent work includes:

**Energy-efficient eNVM in-memory computing accelerator design**

1. a compositional benchmarking framework that compares over 100 IMC and digital chips using bit-normalized throughput, energy efficiency, and compute density (OJ-SSCS 2022, CICC 2022).
2. statistical signal-and-noise models of MRAM, ReRAM, and FeFET IMCs that explain their compute-SNDR limits and energy-accuracy trade-offs (JxCDC 2024, ISCAS 2022).
3. an accuracy-boosted 22 nm MRAM IMC macro that raises compute SNDR through offset-compensating current sensing and statistical error compensation (JSSC 2024, ESSCIRC 2023).

**Security vulnerabilities of ML accelerators**

1. DNN backdoor attacks using Rowhammer-induced DRAM bit flips, and a defense that places model weights away from vulnerable memory pages (ICCAD 2026).
2. Side-channel attacks through the Apple M1’s shared CPU–GPU cache ([CCS 2026](/publications.html#slac)), and unsupervised transfer learning for cryptographic key recovery across devices and measurement types ([AsiaCCS 2026](/publications.html#attack-from-shadows)).
3. the energy-accuracy-security trade-offs in resistive IMCs, where the noisy readout affects compute accuracy yet retains enough information to expose stored weights (TCAD 2026, IEDM 2024, ICCAD 2024).
4. hardware-Trojan detection that repurposes existing on-chip differential temperature sensors in a 65 nm ASIC (TCAS-I 2026).

---

## News

- **April 2025:** Invited talk at NEHWS 2025, MIT
- **March 2025:** SRC JUMP 2.0 Review, Georgia Tech
- **Dec 2024:** New paper at IEDM
- **Oct 2024:** New paper at ICCAD
- **July 2024:** Ph.D. awarded from UIUC
