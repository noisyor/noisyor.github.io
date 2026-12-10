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

I obtained my Ph.D. in [Electrical and Computer Engineering](https://ece.illinois.edu/) from the University of Illinois Urbana-Champaign (UIUC) in 2024, advised by Prof. [Naresh R. Shanbhag](https://shanbhag.ece.illinois.edu/). I am currently a postdoctoral researcher in the [Department of Electrical and Computer Engineering](https://ece.northeastern.edu/) at Northeastern University, working with Prof. [Yunsi Fei](https://coe.northeastern.edu/people/fei-yunsi/). I received my bachelor's and master's in [Electronics and Electrical Communication Engineering](https://www.iitkgp.ac.in/department/EC) from IIT Kharagpur in 2018.

AI accelerators compute through physical signals shaped by device variation, circuit noise, and data movement. In analog in-memory computing (IMC), I take a communication-inspired view: the digitized readout is a noisy observation of an ideal dot product. Modeling this signal has helped me identify accuracy and energy limits and design a 22 nm MRAM IMC chip that computes more efficiently.

The readout that carries a useful result can also reveal the stored weights that produced it. My work connects compute accuracy with information leakage by asking what the intended computation and an adversary can each infer from the same physical signal. I extend this approach to observable cache and power activity across hardware platforms, while examining how faults can change inference results. My goal is to guide circuit-architecture-algorithm co-design with predictive models of accuracy, leakage, energy, and fault propagation, then develop protections with low energy, latency, and area costs. Recent work includes:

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
