# AI Semiconductor Devices

A curated collection of research papers on AI semiconductor
devices, emerging memory technologies, neuromorphic computing,
and energy-efficient intelligent hardware.

This repository aims to provide a comprehensive academic
resource for researchers, engineers, and students interested
in emerging semiconductor devices for artificial intelligence.

Maintained by the Intelligent Semiconductor Device Laboratory
(ISDL) at Pukyong National University, Republic of Korea.

The publication entries below cover the [Danyoung Cha Google Scholar profile](https://scholar.google.co.kr/citations?hl=ko&user=RJwStKkAAAAJ): 17 journal articles, 10 conference papers, and one U.S. patent application publication. Journal and conference papers are listed once by primary topic. A proceedings link is provided when the record does not list a DOI.

The collection contains **100 papers**: 27 journal and conference papers listed below and 73 papers in the [external reading list](EXTERNAL-PAPERS.md). The U.S. patent application publication is listed separately and is not counted.

Visit the lab’s [Members page](https://www.cha-laboratory.com/members).

**[Browse publications](https://isdl-pknu.github.io/ai-semiconductor-devices/)** · [External reading list](EXTERNAL-PAPERS.md)

## Start Here

Follow this three-paper path if you are new to low-power oxide synaptic transistors:

1. **Choose an operating region.** [Cha et al. (2022)](https://doi.org/10.1038/s41598-022-26123-z) compares above-threshold and subthreshold operation in amorphous IGZO TFTs. Start here to see how the read operating region affects weight-update linearity and dynamic range.
2. **Balance programming and retention.** [Cha et al. (2025)](https://doi.org/10.1038/s41598-025-22958-4) varies pulse width in Hf-ZnO TFTs to connect programming speed to charge retention. The paper reports device measurements and separately evaluates crossbar classification in simulation.
3. **Vary pulse frequency.** [Cha et al. (2026)](https://doi.org/10.1109/ACCESS.2026.3665692) studies how programming-pulse frequency affects the synaptic response of amorphous IGZO TFTs with defective gate oxides.

For experimental conditions and the limits of cross-paper comparisons, see [Selected Synaptic TFT Comparisons](#selected-synaptic-tft-comparisons).

## Table of Contents

- [Start Here](#start-here)
- [Selected Synaptic TFT Comparisons](#selected-synaptic-tft-comparisons)
- [Research Keywords](#research-keywords)
- [Synaptic Devices](#1-synaptic-devices)
- [Emerging Memory Devices](#2-emerging-memory-devices)
- [Oxide Semiconductor Devices](#3-oxide-semiconductor-devices)
- [Low-Power Semiconductor Devices](#4-low-power-semiconductor-devices)
- [Neuromorphic Computing](#5-neuromorphic-computing)
- [In-Memory Computing](#6-in-memory-computing)
- [Intelligent Sensors](#7-intelligent-sensors)
- [3D Integration](#8-3d-integration)
- [AI Hardware](#9-ai-hardware)
- [Patent Application Publication](#patent-application-publication)
- [About ISDL](#about-isdl)

## Selected Synaptic TFT Comparisons

Selected conditions from five journal articles first published in 2025 or later, not a performance ranking. Pulse height is relative to the read bias unless an absolute gate voltage is given. Recovery time constants and effective retention times are different quantities and should not be ranked together. **NV** means no numerical value was verified for this table. Power entries distinguish read from burst/programming power, and device-level estimates should not be interpreted as peripheral-circuit or system power.

| Study | Journal | Device / variable | Selected programming conditions | Weight-update result | Retention or recovery | Power consumption |
| --- | --- | --- | --- | --- | --- | --- |
| [Cha et al. (2025): pulse width](https://doi.org/10.1038/s41598-025-22958-4) | Scientific Reports | Subthreshold Hf-ZnO TFT; pulse width | Depression: +6.1 V absolute gate voltage, 1.1 V read bias; widths 1.5, 3 and 6 s; 50% duty | Depression programming speed increased with pulse width; numerical nonlinearity NV | Reported effective depression retention: 33.1 s at 1.5 s width; 10⁶ s at 6 s width | ≈10 pW maximum static read power; 6 nW maximum programming-burst power (calculated at drain bias 0.1 V and pulse width 3 s) |
| [Ko et al. (2026): operating region](https://doi.org/10.1109/TED.2026.3714371) (Danyoung Cha, co-first author) | IEEE Transactions on Electron Devices | Charge-trapping ZnO synaptic TFT; above-threshold vs. subthreshold operation | Static and pulsed measurements in both operating regions; numerical pulse settings NV | Faster programming in the subthreshold region | Longer retention above threshold; numerical retention time NV | NV |
| [Cha et al. (2025): enhanced retention](https://doi.org/10.1021/acsami.5c05717) | ACS Applied Materials & Interfaces | Subthreshold Hf-ZnO synaptic pass-transistor (synaptic TFT + load TFT) | +4, +6 and +8 V relative to the 1.5 V read bias; width 2.5 s; 50% duty | Weight depressed from about 0.91 to 0.50; programming-speed metric 0.18 at +8 V | Fitted effective retention: 3.2 × 10² s at +8 V; 1.93 × 10⁴ s after four repeated depression–retention stages | 90 fW maximum static read power; 2 pW maximum burst power (reported estimates for the SPT) |
| [Ko et al. (2026): charge-trapping IGZO](https://doi.org/10.1038/s41598-026-44949-9) | Scientific Reports | Charge-trapping IGZO TFT; pulse width | ±5 V relative to 1.3 V read bias; widths 1.5, 3 and 6 s; 50% duty; 64, 32 and 16 pulses, respectively | Dynamic ratios 6.1, 18.5 and 3.6, respectively; these are not nonlinearity values | Fitted read-recovery time constants: 130, 440 and 60 s, respectively | NV |
| [Cha et al. (2026): pulse frequency](https://doi.org/10.1109/ACCESS.2026.3665692) | IEEE Access | Amorphous IGZO TFT with a defective gate oxide; pulse frequency | Frequency was varied; numerical settings NV | Numerical results NV | NV | NV |

## Research Keywords

### Ultra-Low-Power Semiconductor Devices
Ultra-low-power synaptic devices, low-power operation,
subthreshold operation, low-voltage operation,
sub-pW operation, and energy-efficient computing.

### Synaptic Devices and Transistors
Artificial synapses, synaptic thin-film transistors,
synaptic pass transistors (SPTs), inverted SPTs,
synaptic plasticity, and analog conductance modulation.

### Synaptic Weight-Update Characteristics
Potentiation, depression, weight-update linearity,
nonlinearity, dynamic range, conductance states,
and programming energy.

### Oxide Semiconductor Devices
Amorphous oxide semiconductors, IGZO, ZnO,
Hf-ZnO, Zr-ZnO, and oxide thin-film transistors.

### Charge-Trapping Mechanisms
Charge-trap layers, high-k dielectrics,
charge trapping and de-trapping, interface traps,
and defect engineering.

### Retention and Reliability
Charge retention, retention time, endurance,
device reliability, and threshold voltage stability.

### Pulse Engineering
Programming pulse width, programming pulse amplitude,
pulse frequency, read voltage, and pulse optimization.

### Semiconductor Device Physics and Modeling
Subthreshold swing, threshold voltage, carrier transport,
oxygen vacancies, compact modeling, and TCAD simulation.

### Neuromorphic Computing and AI Hardware
Hardware neural networks, synaptic arrays,
crossbar arrays, in-memory computing,
CrossSim, and energy-efficient AI hardware.

### Emerging Memory and Advanced Integration
Volatile and nonvolatile memory, ferroelectric devices,
memristors, low-temperature processing,
atomic layer deposition, and monolithic 3D integration.

### Intelligent Sensors
Bio-inspired sensors, artificial sensory systems,
sensory computing, and neuromorphic sensors.

## 1. Synaptic Devices

Research on artificial synaptic devices, synaptic transistors,
memristors, and weight-update characteristics.

### Programming pulse width dependent charge retention characteristics of low-power synaptic thin film transistors

Danyoung Cha, Jeongseok Pi, Sungsik Lee

*Scientific Reports* (2025), vol. 15 (1), article 39445 · Journal article

Studies how programming-pulse width affects charge retention in subthreshold Hf-ZnO synaptic TFTs. It reports a trade-off between programming speed and retention and evaluates analog crossbar classification in simulation.

**Keywords:** pulse width; charge retention; low-power synaptic TFTs.

[DOI](https://doi.org/10.1038/s41598-025-22958-4) · [Publisher](https://www.nature.com/articles/s41598-025-22958-4)

<details>
<summary>BibTeX</summary>

```bibtex
@article{Cha2025PulseWidthRetention,
  author = {Danyoung Cha and Jeongseok Pi and Sungsik Lee},
  title = {{Programming pulse width dependent charge retention characteristics of low-power synaptic thin film transistors}},
  journal = {Scientific Reports},
  year = {2025},
  volume = {15},
  number = {1},
  eid = {39445},
  doi = {10.1038/s41598-025-22958-4},
  url = {https://www.nature.com/articles/s41598-025-22958-4}
}
```

</details>

### Influence of programming-pulse properties on weight-update characteristics of charge-trapping IGZO synaptic transistors

Younggeon Ko, Jaeyeong Ryu, Jeongseok Pi, Danyoung Cha, Sungsik Lee

*Scientific Reports* (2026), vol. 16 (1), article 15031 · Journal article

Examines how programming-pulse properties affect weight updates in IGZO synaptic transistors that store charge in a trapping layer.

**Keywords:** IGZO; programming pulses; charge trapping.

[DOI](https://doi.org/10.1038/s41598-026-44949-9) · [Publisher](https://www.nature.com/articles/s41598-026-44949-9)

<details>
<summary>BibTeX</summary>

```bibtex
@article{Ko2026ChargeTrappingIGZO,
  author = {Younggeon Ko and Jaeyeong Ryu and Jeongseok Pi and Danyoung Cha and Sungsik Lee},
  title = {{Influence of programming-pulse properties on weight-update characteristics of charge-trapping IGZO synaptic transistors}},
  journal = {Scientific Reports},
  year = {2026},
  volume = {16},
  number = {1},
  eid = {15031},
  doi = {10.1038/s41598-026-44949-9},
  url = {https://www.nature.com/articles/s41598-026-44949-9}
}
```

</details>

### Effects of Programming-Pulse Frequency on Synaptic Characteristics of Amorphous IGZO Thin-Film Transistors With Defective Gate Oxides

Danyoung Cha, Jeongseok Pi, Sungsik Lee

*IEEE Access* (2026), vol. 14, pp. 27665–27674 · Journal article

Studies the effect of programming-pulse frequency on the synaptic response of amorphous IGZO TFTs with defective gate oxides.

**Keywords:** pulse frequency; amorphous IGZO; gate-oxide defects.

[DOI](https://doi.org/10.1109/access.2026.3665692) · [Publisher](https://ieeexplore.ieee.org/document/11397615/)

<details>
<summary>BibTeX</summary>

```bibtex
@article{Cha2026PulseFrequency,
  author = {Danyoung Cha and Jeongseok Pi and Sungsik Lee},
  title = {{Effects of Programming-Pulse Frequency on Synaptic Characteristics of Amorphous IGZO Thin-Film Transistors With Defective Gate Oxides}},
  journal = {IEEE Access},
  year = {2026},
  volume = {14},
  pages = {27665--27674},
  doi = {10.1109/access.2026.3665692},
  url = {https://ieeexplore.ieee.org/document/11397615/}
}
```

</details>

### Synaptic Characteristics Dependent on Programming-Pulse Properties of Low-Power Thin-Film Transistors with a Hf-ZnO Channel Layer

Danyoung Cha, Jeongseok Pi, Seokhyun Byun, Sungsik Lee

*ACS Applied Electronic Materials* (2025), vol. 7 (1), pp. 500–511 · Journal article

Investigates how programming-pulse settings influence synaptic characteristics of low-power Hf-ZnO TFTs.

**Keywords:** pulse engineering; Hf-ZnO; synaptic TFTs.

[DOI](https://doi.org/10.1021/acsaelm.4c01884) · [Publisher](https://pubs.acs.org/doi/10.1021/acsaelm.4c01884)

<details>
<summary>BibTeX</summary>

```bibtex
@article{Cha2025ProgrammingPulseProperties,
  author = {Danyoung Cha and Jeongseok Pi and Seokhyun Byun and Sungsik Lee},
  title = {{Synaptic Characteristics Dependent on Programming-Pulse Properties of Low-Power Thin-Film Transistors with a Hf-ZnO Channel Layer}},
  journal = {ACS Applied Electronic Materials},
  year = {2025},
  volume = {7},
  number = {1},
  pages = {500--511},
  doi = {10.1021/acsaelm.4c01884},
  url = {https://pubs.acs.org/doi/10.1021/acsaelm.4c01884}
}
```

</details>

### Weight-Update Characteristics Dependent on Carrier Densities of Hf-ZnO Charge-Trap Layers in Sub-Threshold Synaptic Transistors

Kunhee Tae, Danyoung Cha, Gyoungyeop Do, Nayeong Lee, Sungsik Lee

*IEEE Access* (2024), vol. 12, pp. 179813–179822 · Journal article

Examines how the carrier density of an Hf-ZnO charge-trap layer affects weight updates in subthreshold synaptic transistors.

**Keywords:** carrier density; charge trapping; weight updates.

[DOI](https://doi.org/10.1109/access.2024.3505925) · [Publisher](https://ieeexplore.ieee.org/document/10767843/)

<details>
<summary>BibTeX</summary>

```bibtex
@article{Tae2024CarrierDensities,
  author = {Kunhee Tae and Danyoung Cha and Gyoungyeop Do and Nayeong Lee and Sungsik Lee},
  title = {{Weight-Update Characteristics Dependent on Carrier Densities of Hf-ZnO Charge-Trap Layers in Sub-Threshold Synaptic Transistors}},
  journal = {IEEE Access},
  year = {2024},
  volume = {12},
  pages = {179813--179822},
  doi = {10.1109/access.2024.3505925},
  url = {https://ieeexplore.ieee.org/document/10767843/}
}
```

</details>

### 시냅틱 박막 트랜지스터의 동작영역에 따른 가중치 업데이트 특성에 관한 연구

차단영, 강연수, 이성식

*2023년도 대한전자공학회 하계학술대회 논문집* (2023), pp. 231–235 · Conference paper

Compares above-threshold and subthreshold IGZO TFT operation for weight-update linearity and dynamic range, and evaluates analog-accelerator behavior with crossbar simulation.

**Keywords:** operating regions; weight updates; synaptic TFTs.

[Proceedings record](https://www.dbpia.co.kr/journal/articleDetail?nodeId=NODE11522032) · DOI not listed

<details>
<summary>BibTeX</summary>

```bibtex
@inproceedings{Cha2023IEIEOperatingRegions,
  author = {{차단영} and {강연수} and {이성식}},
  title = {{시냅틱 박막 트랜지스터의 동작영역에 따른 가중치 업데이트 특성에 관한 연구}},
  booktitle = {2023년도 대한전자공학회 하계학술대회 논문집},
  year = {2023},
  pages = {231--235},
  url = {https://www.dbpia.co.kr/journal/articleDetail?nodeId=NODE11522032}
}
```

</details>

### Operating region-dependent characteristics of weight updates in synaptic In–Ga–Zn–O thin-film transistors

Danyoung Cha, Yeonsu Kang, Sungsik Lee

*Scientific Reports* (2022), vol. 12 (1), article 21441 · Journal article

Compares conductance-based weight updates in amorphous IGZO synaptic TFTs operated above and below threshold.

**Keywords:** IGZO; operating regions; conductance updates.

[DOI](https://doi.org/10.1038/s41598-022-26123-z) · [Publisher](https://www.nature.com/articles/s41598-022-26123-z)

<details>
<summary>BibTeX</summary>

```bibtex
@article{Cha2022OperatingRegion,
  author = {Danyoung Cha and Yeonsu Kang and Sungsik Lee},
  title = {{Operating region-dependent characteristics of weight updates in synaptic In-Ga-Zn-O thin-film transistors}},
  journal = {Scientific Reports},
  year = {2022},
  volume = {12},
  number = {1},
  eid = {21441},
  doi = {10.1038/s41598-022-26123-z},
  url = {https://www.nature.com/articles/s41598-022-26123-z}
}
```

</details>

### Synaptic Weight Evolution and Charge Trapping Mechanisms in a Synaptic Pass-Transistor Operation With a Direct Potential Output

Yeonsu Kang, Jiung Jang, Danyoung Cha, Sungsik Lee

*IEEE Transactions on Neural Networks and Learning Systems* (2021), vol. 32 (10), pp. 4728–4741 · Journal article

Examines synaptic weight evolution and charge trapping in a pass-transistor architecture that provides a direct voltage output.

**Keywords:** synaptic pass-transistors; charge trapping; voltage output.

[DOI](https://doi.org/10.1109/tnnls.2020.3047963) · [Publisher](https://ieeexplore.ieee.org/document/9328817/)

<details>
<summary>BibTeX</summary>

```bibtex
@article{Kang2021DirectPotentialOutput,
  author = {Yeonsu Kang and Jiung Jang and Danyoung Cha and Sungsik Lee},
  title = {{Synaptic Weight Evolution and Charge Trapping Mechanisms in a Synaptic Pass-Transistor Operation With a Direct Potential Output}},
  journal = {IEEE Transactions on Neural Networks and Learning Systems},
  year = {2021},
  volume = {32},
  number = {10},
  pages = {4728--4741},
  doi = {10.1109/tnnls.2020.3047963},
  url = {https://ieeexplore.ieee.org/document/9328817/}
}
```

</details>

### Synaptic Weight Coverage and Potential Output in Synaptic Pass-Transistors

Yeonsu Kang, Danyoung Cha, Sungsik Lee

*2020 International Conference on Electronics, Information, and Communication (ICEIC)* (2020), pp. 1–3 · Conference paper

Examines the accessible range of synaptic weights and voltage output in a pass-transistor architecture.

**Keywords:** weight range; voltage output; synaptic pass-transistors.

[DOI](https://doi.org/10.1109/iceic49074.2020.9051170) · [Publisher](https://ieeexplore.ieee.org/document/9051170/)

<details>
<summary>BibTeX</summary>

```bibtex
@inproceedings{Kang2020WeightCoverage,
  author = {Yeonsu Kang and Danyoung Cha and Sungsik Lee},
  title = {{Synaptic Weight Coverage and Potential Output in Synaptic Pass-Transistors}},
  booktitle = {2020 International Conference on Electronics, Information, and Communication (ICEIC)},
  year = {2020},
  pages = {1--3},
  doi = {10.1109/iceic49074.2020.9051170},
  url = {https://ieeexplore.ieee.org/document/9051170/}
}
```

</details>

## 2. Emerging Memory Devices

Research on emerging volatile and nonvolatile memory devices,
including RRAM, FeRAM, FeFET, PCM, and charge-trapping memory.

### Enhanced Retention Characteristics of Subthreshold Hf-ZnO Synaptic Pass-Transistors with Ultralow Power Consumption

Danyoung Cha, Jeongseok Pi, Sungsik Lee

*ACS Applied Materials & Interfaces* (2025), vol. 17 (22), pp. 32667–32679 · Journal article

Investigates improved charge retention in subthreshold Hf-ZnO synaptic pass-transistors designed for ultralow-power operation.

**Keywords:** charge retention; Hf-ZnO; ultralow power.

[DOI](https://doi.org/10.1021/acsami.5c05717) · [Publisher](https://pubs.acs.org/doi/10.1021/acsami.5c05717)

<details>
<summary>BibTeX</summary>

```bibtex
@article{Cha2025EnhancedRetention,
  author = {Danyoung Cha and Jeongseok Pi and Sungsik Lee},
  title = {{Enhanced Retention Characteristics of Subthreshold Hf-ZnO Synaptic Pass-Transistors with Ultralow Power Consumption}},
  journal = {ACS Applied Materials \& Interfaces},
  year = {2025},
  volume = {17},
  number = {22},
  pages = {32667--32679},
  doi = {10.1021/acsami.5c05717},
  url = {https://pubs.acs.org/doi/10.1021/acsami.5c05717}
}
```

</details>

### Hf-ZnO 시냅틱 트랜지스터의 프로그래밍 펄스 크기에 따른 리텐션 특성 변화에 관한 연구

박가영, 임헌주, 신지민, 양승리, 류재영, 고영건, 차단영, 이성식

*2025년도 대한전자공학회 하계학술대회 논문집* (2025), pp. 1515–1518 · Conference paper

Reports that larger positive programming pulses sped up programming but shortened retention in Hf-ZnO synaptic transistors, a trade-off attributed to shallow charge trapping.

**Keywords:** pulse amplitude; Hf-ZnO; retention.

[Proceedings record](https://www.dbpia.co.kr/journal/articleDetail?nodeId=NODE12331702) · DOI not listed

<details>
<summary>BibTeX</summary>

```bibtex
@inproceedings{Park2025PulseAmplitudeRetention,
  author = {{박가영} and {임헌주} and {신지민} and {양승리} and {류재영} and {고영건} and {차단영} and {이성식}},
  title = {{Hf-ZnO 시냅틱 트랜지스터의 프로그래밍 펄스 크기에 따른 리텐션 특성 변화에 관한 연구}},
  booktitle = {2025년도 대한전자공학회 하계학술대회 논문집},
  year = {2025},
  pages = {1515--1518},
  url = {https://www.dbpia.co.kr/journal/articleDetail?nodeId=NODE12331702}
}
```

</details>

### Hf-ZnO 시냅틱 트랜지스터 리텐션 특성의 프로그래밍 펄스 폭에 대한 의존성에 관한 연구

배정은, 한윤지, 이유진, 오규민, 피정석, 차단영, 이성식

*2025년도 대한전자공학회 하계학술대회 논문집* (2025), pp. 1511–1514 · Conference paper

Reports that shorter programming pulses slowed programming but improved retention in subthreshold Hf-ZnO synaptic transistors.

**Keywords:** pulse width; Hf-ZnO; charge retention.

[Proceedings record](https://www.dbpia.co.kr/journal/articleDetail?nodeId=NODE12331701) · DOI not listed

<details>
<summary>BibTeX</summary>

```bibtex
@inproceedings{Bae2025PulseWidthRetention,
  author = {{배정은} and {한윤지} and {이유진} and {오규민} and {피정석} and {차단영} and {이성식}},
  title = {{Hf-ZnO 시냅틱 트랜지스터 리텐션 특성의 프로그래밍 펄스 폭에 대한 의존성에 관한 연구}},
  booktitle = {2025년도 대한전자공학회 하계학술대회 논문집},
  year = {2025},
  pages = {1511--1514},
  url = {https://www.dbpia.co.kr/journal/articleDetail?nodeId=NODE12331701}
}
```

</details>

### Retention Characteristics Dependent on High-κ Gate-Insulator Stack in Hf-ZnO Synaptic Thin-Film Transistors

Gyoungyeop Do, Danyoung Cha, Kunhee Tae, Nayeong Lee, Seokhyun Byun, Jeongseok Pi, Sungsik Lee

*IEEE Access* (2024), vol. 12, pp. 170570–170580 · Journal article

Compares charge retention in Hf-ZnO synaptic TFTs with different high-κ gate-insulator stacks.

**Keywords:** charge retention; high-κ dielectrics; gate-insulator stacks.

[DOI](https://doi.org/10.1109/access.2024.3498903) · [Publisher](https://ieeexplore.ieee.org/document/10753578/)

<details>
<summary>BibTeX</summary>

```bibtex
@article{Do2024HighKGateInsulatorRetention,
  author = {Gyoungyeop Do and Danyoung Cha and Kunhee Tae and Nayeong Lee and Seokhyun Byun and Jeongseok Pi and Sungsik Lee},
  title = {{Retention Characteristics Dependent on High-{$\kappa$} Gate-Insulator Stack in Hf-ZnO Synaptic Thin-Film Transistors}},
  journal = {IEEE Access},
  year = {2024},
  volume = {12},
  pages = {170570--170580},
  doi = {10.1109/access.2024.3498903},
  url = {https://ieeexplore.ieee.org/document/10753578/}
}
```

</details>

## 3. Oxide Semiconductor Devices

Research on oxide semiconductor materials, thin-film
transistors, device physics, and electrical characteristics.

### Weight-Update Characteristics Dependent on Deposition Temperature of Defective Gate Oxides in Synaptic Thin-Film Transistors

Hyewon Nam, Younggeon Ko, Jeongseok Pi, Jaeyeong Ryu, Danyoung Cha, Sungsik Lee

*2026 International Conference on Electronics, Information, and Communication (ICEIC)* (2026), pp. 1–4 · Conference paper

Investigates how the deposition temperature of defective gate oxides affects weight updates in synaptic TFTs.

**Keywords:** deposition temperature; gate oxides; weight updates.

[DOI](https://doi.org/10.1109/iceic69189.2026.11386100) · [Publisher](https://ieeexplore.ieee.org/document/11386100/)

<details>
<summary>BibTeX</summary>

```bibtex
@inproceedings{Nam2026DepositionTemperature,
  author = {Hyewon Nam and Younggeon Ko and Jeongseok Pi and Jaeyeong Ryu and Danyoung Cha and Sungsik Lee},
  title = {{Weight-Update Characteristics Dependent on Deposition Temperature of Defective Gate Oxides in Synaptic Thin-Film Transistors}},
  booktitle = {2026 International Conference on Electronics, Information, and Communication (ICEIC)},
  year = {2026},
  pages = {1--4},
  doi = {10.1109/iceic69189.2026.11386100},
  url = {https://ieeexplore.ieee.org/document/11386100/}
}
```

</details>

### Synaptic Characteristics Dependent on Gate-Insulator Structural Properties of Low-Power Hf-ZnO Thin-Film Transistors

Seokhyun Byun, Jeongseok Pi, Younggeon Ko, Danyoung Cha, Sungsik Lee

*IEEE Transactions on Electron Devices* (2025), vol. 72 (8), pp. 4083–4089 · Journal article

Examines how gate-insulator structure affects the synaptic response of low-power Hf-ZnO TFTs.

**Keywords:** gate-insulator structure; oxide TFTs; Hf-ZnO.

[DOI](https://doi.org/10.1109/ted.2025.3581894) · [Publisher](https://ieeexplore.ieee.org/document/11051256/)

<details>
<summary>BibTeX</summary>

```bibtex
@article{Byun2025GateInsulatorStructure,
  author = {Seokhyun Byun and Jeongseok Pi and Younggeon Ko and Danyoung Cha and Sungsik Lee},
  title = {{Synaptic Characteristics Dependent on Gate-Insulator Structural Properties of Low-Power Hf-ZnO Thin-Film Transistors}},
  journal = {IEEE Transactions on Electron Devices},
  year = {2025},
  volume = {72},
  number = {8},
  pages = {4083--4089},
  doi = {10.1109/ted.2025.3581894},
  url = {https://ieeexplore.ieee.org/document/11051256/}
}
```

</details>

### Effects of Channel Layer Properties on Weight-Update Characteristics of Low-Power Hf-Doped ZnO Thin-Film Transistors

Younggeon Ko, Nayeong Lee, Jeongseok Pi, Danyoung Cha, Sungsik Lee

*IEEE Transactions on Electron Devices* (2025), vol. 72 (11), pp. 6041–6047 · Journal article

Examines how channel-layer properties affect weight updates in low-power Hf-doped ZnO TFTs.

**Keywords:** channel layer; Hf-doped ZnO; weight updates.

[DOI](https://doi.org/10.1109/ted.2025.3608745) · [Publisher](https://ieeexplore.ieee.org/document/11165464/)

<details>
<summary>BibTeX</summary>

```bibtex
@article{Ko2025ChannelLayer,
  author = {Younggeon Ko and Nayeong Lee and Jeongseok Pi and Danyoung Cha and Sungsik Lee},
  title = {{Effects of Channel Layer Properties on Weight-Update Characteristics of Low-Power Hf-Doped ZnO Thin-Film Transistors}},
  journal = {IEEE Transactions on Electron Devices},
  year = {2025},
  volume = {72},
  number = {11},
  pages = {6041--6047},
  doi = {10.1109/ted.2025.3608745},
  url = {https://ieeexplore.ieee.org/document/11165464/}
}
```

</details>

### Hf-doped ZnO 박막 트랜지스터의 Hf 도핑 농도에 따른 시냅틱 특성에 관한 연구

송동영, 송현우, 이인호, 피정석, 최지훈, 차단영, 이성식

*2024년도 대한전자공학회 하계학술대회 논문집* (2024), pp. 698–701 · Conference paper

Compares static and pulsed responses at different Hf doping concentrations and examines how the subthreshold slope relates to the weight-update dynamic range.

**Keywords:** Hf doping concentration; ZnO; synaptic TFTs.

[Proceedings record](https://www.dbpia.co.kr/journal/articleDetail?nodeId=NODE11890536) · DOI not listed

<details>
<summary>BibTeX</summary>

```bibtex
@inproceedings{Song2024HfDoping,
  author = {{송동영} and {송현우} and {이인호} and {피정석} and {최지훈} and {차단영} and {이성식}},
  title = {{Hf-doped ZnO 박막 트랜지스터의 Hf 도핑 농도에 따른 시냅틱 특성에 관한 연구}},
  booktitle = {2024년도 대한전자공학회 하계학술대회 논문집},
  year = {2024},
  pages = {698--701},
  url = {https://www.dbpia.co.kr/journal/articleDetail?nodeId=NODE11890536}
}
```

</details>

### Hf-ZnO 박막 트랜지스터의 High-κ 게이트 절연막 구조에 따른 시냅틱 특성에 관한 연구

한상진, 부서준, 변석현, 장준영, 송동영, 차단영, 이성식

*2024년도 대한전자공학회 하계학술대회 논문집* (2024), pp. 693–697 · Conference paper

Compares static and pulsed behavior across high-κ gate stacks and evaluates how one versus two charge-trap layers affects weight-update range and retention.

**Keywords:** high-κ dielectrics; Hf-ZnO; gate-insulator structure.

[Proceedings record](https://www.dbpia.co.kr/journal/articleDetail?nodeId=NODE11890535) · DOI not listed

<details>
<summary>BibTeX</summary>

```bibtex
@inproceedings{Han2024HighKGateInsulator,
  author = {{한상진} and {부서준} and {변석현} and {장준영} and {송동영} and {차단영} and {이성식}},
  title = {{Hf-ZnO 박막 트랜지스터의 High-{$\kappa$} 게이트 절연막 구조에 따른 시냅틱 특성에 관한 연구}},
  booktitle = {2024년도 대한전자공학회 하계학술대회 논문집},
  year = {2024},
  pages = {693--697},
  url = {https://www.dbpia.co.kr/journal/articleDetail?nodeId=NODE11890535}
}
```

</details>

### Thin-Film Optical Devices Based on Transparent Conducting Oxides: Physical Mechanisms and Applications

Jiung Jang, Yeonsu Kang, Danyoung Cha, Junyoung Bae, Sungsik Lee

*Crystals* (2019), vol. 9 (4), article 192 · Journal article

Reviews optical devices based on transparent conducting oxides, including how persistent photoconductivity can be used in optical memories, synaptic devices, and photosensors.

**Keywords:** transparent conducting oxides; persistent photoconductivity; optical devices.

[DOI](https://doi.org/10.3390/cryst9040192) · [Publisher](https://www.mdpi.com/2073-4352/9/4/192)

<details>
<summary>BibTeX</summary>

```bibtex
@article{Jang2019TransparentOxideOptics,
  author = {Jiung Jang and Yeonsu Kang and Danyoung Cha and Junyoung Bae and Sungsik Lee},
  title = {{Thin-Film Optical Devices Based on Transparent Conducting Oxides: Physical Mechanisms and Applications}},
  journal = {Crystals},
  year = {2019},
  volume = {9},
  number = {4},
  eid = {192},
  doi = {10.3390/cryst9040192},
  url = {https://www.mdpi.com/2073-4352/9/4/192}
}
```

</details>

## 4. Low-Power Semiconductor Devices

Research on subthreshold operation, energy-efficient devices,
low-voltage operation, and power consumption reduction.

### Influence of Operating Regions on Synaptic Characteristics of Charge-Trapping Thin-Film Transistors

Younggeon Ko, Danyoung Cha, Sungsik Lee

*IEEE Transactions on Electron Devices* (2026), vol. 73 (9), pp. 5810–5816 · Journal article

Compares the synaptic response of charge-trapping TFTs across operating regions.

**Keywords:** operating regions; charge trapping; synaptic TFTs.

[DOI](https://doi.org/10.1109/ted.2026.3714371) · [Publisher](https://ieeexplore.ieee.org/document/11623056/)

<details>
<summary>BibTeX</summary>

```bibtex
@article{Ko2026OperatingRegions,
  author = {Younggeon Ko and Danyoung Cha and Sungsik Lee},
  title = {{Influence of Operating Regions on Synaptic Characteristics of Charge-Trapping Thin-Film Transistors}},
  journal = {IEEE Transactions on Electron Devices},
  year = {2026},
  volume = {73},
  number = {9},
  pages = {5810--5816},
  doi = {10.1109/ted.2026.3714371},
  url = {https://ieeexplore.ieee.org/document/11623056/}
}
```

</details>

### A read voltage dependent synaptic characteristics of sub-threshold thin film transistors with a hf doped ZnO active layer

Jeongseok Pi, Danyoung Cha, Sungsik Lee

*Scientific Reports* (2025), vol. 15 (1), article 13257 · Journal article

Investigates how the read voltage affects the synaptic response of Hf-doped ZnO TFTs in the subthreshold regime.

**Keywords:** read voltage; subthreshold operation; Hf-doped ZnO.

[DOI](https://doi.org/10.1038/s41598-025-96187-0) · [Publisher](https://www.nature.com/articles/s41598-025-96187-0)

<details>
<summary>BibTeX</summary>

```bibtex
@article{Pi2025ReadVoltage,
  author = {Jeongseok Pi and Danyoung Cha and Sungsik Lee},
  title = {{A read voltage dependent synaptic characteristics of sub-threshold thin film transistors with a hf doped ZnO active layer}},
  journal = {Scientific Reports},
  year = {2025},
  volume = {15},
  number = {1},
  eid = {13257},
  doi = {10.1038/s41598-025-96187-0},
  url = {https://www.nature.com/articles/s41598-025-96187-0}
}
```

</details>

### A Bias‐Dependent Weight Update Characteristics of Low Power Synaptic Pass‐Transistors with a Hf‐Doped ZnO Channel Layer

Danyoung Cha, Jeongseok Pi, Gyoungyeop Do, Nayeong Lee, Kunhee Tae, Sungsik Lee

*Advanced Electronic Materials* (2024), vol. 10 (10), article 2400108 · Journal article

Studies how load-TFT bias affects the trade-off between weight-update range and power consumption in subthreshold Hf-doped ZnO synaptic pass-transistors.

**Keywords:** load bias; dynamic range; low-power operation.

[DOI](https://doi.org/10.1002/aelm.202400108) · [Publisher](https://advanced.onlinelibrary.wiley.com/doi/10.1002/aelm.202400108)

<details>
<summary>BibTeX</summary>

```bibtex
@article{Cha2024BiasDependentWeightUpdate,
  author = {Danyoung Cha and Jeongseok Pi and Gyoungyeop Do and Nayeong Lee and Kunhee Tae and Sungsik Lee},
  title = {{A Bias-Dependent Weight Update Characteristics of Low Power Synaptic Pass-Transistors with a Hf-Doped ZnO Channel Layer}},
  journal = {Advanced Electronic Materials},
  year = {2024},
  volume = {10},
  number = {10},
  eid = {2400108},
  doi = {10.1002/aelm.202400108},
  url = {https://advanced.onlinelibrary.wiley.com/doi/10.1002/aelm.202400108}
}
```

</details>

### 저전력 동작을 위한 구조적 최적화에 기반한 시냅틱 패스 트랜지스터에 관한 연구

차단영, 강연수, 이성식

*2022년도 대한전자공학회 하계종합학술대회 논문집* (2022), pp. 514–517 · Conference paper

Uses simulation to study how jointly scaling channel geometry and load resistance can reduce power while preserving weight range, with increased noise as a trade-off.

**Keywords:** structural optimization; low-power operation; synaptic pass-transistors.

[Proceedings record](https://www.dbpia.co.kr/journal/articleDetail?nodeId=NODE11132368) · DOI not listed

<details>
<summary>BibTeX</summary>

```bibtex
@inproceedings{Cha2022IEIEStructuralOptimization,
  author = {{차단영} and {강연수} and {이성식}},
  title = {{저전력 동작을 위한 구조적 최적화에 기반한 시냅틱 패스 트랜지스터에 관한 연구}},
  booktitle = {2022년도 대한전자공학회 하계종합학술대회 논문집},
  year = {2022},
  pages = {514--517},
  url = {https://www.dbpia.co.kr/journal/articleDetail?nodeId=NODE11132368}
}
```

</details>

### Low Power Operation Dependent on Channel Width in Synaptic Pass-Transistor

Danyoung Cha, Yeonsu Kang, Jiung Jang, Sungsik Lee

*2021 International Conference on Electronics, Information, and Communication (ICEIC)* (2021), pp. 1–3 · Conference paper

Examines how channel width affects low-power operation in a synaptic pass-transistor.

**Keywords:** channel width; low-power operation; synaptic pass-transistors.

[DOI](https://doi.org/10.1109/iceic51217.2021.9369813) · [Publisher](https://ieeexplore.ieee.org/document/9369813/)

<details>
<summary>BibTeX</summary>

```bibtex
@inproceedings{Cha2021ChannelWidth,
  author = {Danyoung Cha and Yeonsu Kang and Jiung Jang and Sungsik Lee},
  title = {{Low Power Operation Dependent on Channel Width in Synaptic Pass-Transistor}},
  booktitle = {2021 International Conference on Electronics, Information, and Communication (ICEIC)},
  year = {2021},
  pages = {1--3},
  doi = {10.1109/iceic51217.2021.9369813},
  url = {https://ieeexplore.ieee.org/document/9369813/}
}
```

</details>

## 5. Neuromorphic Computing

Research on brain-inspired computing, artificial neurons,
synaptic arrays, and neuromorphic systems.

### Compact Modeling for Sub-Threshold Synaptic Cells With a Contact Ideality Factor Based on a Pass-Transistor Concept

Younggeon Ko, Sungjae Park, Danyoung Cha, Sungsik Lee

*IEEE Journal of the Electron Devices Society* (2026), vol. 14, pp. 470–476 · Journal article

Presents a compact model of subthreshold synaptic pass-transistor cells that incorporates a contact ideality factor.

**Keywords:** compact modeling; contact ideality factor; subthreshold cells.

[DOI](https://doi.org/10.1109/jeds.2026.3713862) · [Publisher](https://ieeexplore.ieee.org/document/11611193/)

<details>
<summary>BibTeX</summary>

```bibtex
@article{Ko2026CompactModeling,
  author = {Younggeon Ko and Sungjae Park and Danyoung Cha and Sungsik Lee},
  title = {{Compact Modeling for Sub-Threshold Synaptic Cells With a Contact Ideality Factor Based on a Pass-Transistor Concept}},
  journal = {IEEE Journal of the Electron Devices Society},
  year = {2026},
  volume = {14},
  pages = {470--476},
  doi = {10.1109/jeds.2026.3713862},
  url = {https://ieeexplore.ieee.org/document/11611193/}
}
```

</details>

## 6. In-Memory Computing

Research on computing-in-memory architectures, crossbar arrays,
and hardware-based neural network acceleration.

Related reading: [Cha, Pi, and Lee (2025)](https://doi.org/10.1038/s41598-025-22958-4) includes an analog crossbar simulation using measured synaptic-device data. The full entry appears under Synaptic Devices.

## 7. Intelligent Sensors

Research on bio-inspired sensors, sensory computing,
artificial sensory systems, and intelligent perception.

### Gas-sensing Characteristics of (Hf, Zr)-codoped ZnO Thin Film Transistor

Jonghyun Yun, Dongjin Han, Sungmin Park, Sejin Park, Danyoung Cha, Jeongseok Pi, Sungsik Lee, Yoonki Hong

*2025년도 대한전자공학회 하계학술대회 논문집* (2025), pp. 1699–1703 · Conference paper

Evaluates an ALD-grown Hf/Zr-codoped ZnO TFT as a gas sensor. The strongest NO₂ response in the tested range occurred at 150 °C, with selectivity over CO₂ and H₂S.

**Keywords:** gas sensing; co-doped ZnO; oxide TFTs.

[Proceedings record](https://www.dbpia.co.kr/journal/articleDetail?nodeId=NODE12331759) · DOI not listed

<details>
<summary>BibTeX</summary>

```bibtex
@inproceedings{Yun2025GasSensing,
  author = {Jonghyun Yun and Dongjin Han and Sungmin Park and Sejin Park and Danyoung Cha and Jeongseok Pi and Sungsik Lee and Yoonki Hong},
  title = {{Gas-sensing Characteristics of (Hf, Zr)-codoped ZnO Thin Film Transistor}},
  booktitle = {2025년도 대한전자공학회 하계학술대회 논문집},
  year = {2025},
  pages = {1699--1703},
  url = {https://www.dbpia.co.kr/journal/articleDetail?nodeId=NODE12331759}
}
```

</details>

## 8. 3D Integration

Research on vertical integration, low-temperature processing,
monolithic 3D integration, and multilayer semiconductor devices.

## 9. AI Hardware

Research on AI accelerators, emerging computing architectures,
and device-circuit-system co-design.

### A Geometrical Optimization Rule of the Synaptic Pass-Transistor for a Low Power Analog Accelerator

Danyoung Cha, Yeonsu Kang, Soobin Lee, Sungsik Lee

*IEEE Access* (2022), vol. 10, pp. 35120–35130 · Journal article

Presents a geometrical optimization rule for using synaptic pass-transistors in a low-power analog accelerator.

**Keywords:** device geometry; analog accelerator; synaptic pass-transistors.

[DOI](https://doi.org/10.1109/access.2022.3162929) · [Publisher](https://ieeexplore.ieee.org/document/9743929/)

<details>
<summary>BibTeX</summary>

```bibtex
@article{Cha2022GeometricalOptimization,
  author = {Danyoung Cha and Yeonsu Kang and Soobin Lee and Sungsik Lee},
  title = {{A Geometrical Optimization Rule of the Synaptic Pass-Transistor for a Low Power Analog Accelerator}},
  journal = {IEEE Access},
  year = {2022},
  volume = {10},
  pages = {35120--35130},
  doi = {10.1109/access.2022.3162929},
  url = {https://ieeexplore.ieee.org/document/9743929/}
}
```

</details>

## Patent Application Publication

The patent record is listed separately from journal and conference papers.

### SNN Circuit Structure Based on Thin Film Transistor

Sungsik Lee, Yeonsu Kang, Jeongkyun Roh, Danyoung Cha, Moonsuk Yi

*U.S. Patent Application Publication* (2024), US20240143983A1 (application 18/384,149) · Patent application publication

Describes a thin-film-transistor spiking neural network circuit with a shared pass-transistor load and spike-triggered feedback.

**Keywords:** spiking neural networks; synaptic scaling; thin-film transistors.

[USPTO publication](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/20240143983) · DOI not applicable

<details>
<summary>BibTeX</summary>

```bibtex
@misc{Lee2024SNNPatentApplication,
  author = {Sungsik Lee and Yeonsu Kang and Jeongkyun Roh and Danyoung Cha and Moonsuk Yi},
  title = {{SNN Circuit Structure Based on Thin Film Transistor}},
  howpublished = {U.S. Patent Application Publication US20240143983A1},
  year = {2024},
  url = {https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/20240143983},
  note = {U.S. application 18/384,149; published 2024-05-02}
}
```

</details>

## About ISDL

**Intelligent Semiconductor Device Laboratory (ISDL)**

Department of Electrical Engineering  
Pukyong National University  
Busan, Republic of Korea

Principal Investigator: Prof. Danyoung Cha

- Website: https://cha-laboratory.com
- Contact: dycha@pknu.ac.kr

## Contributions

Suggestions for relevant research papers are welcome.

## Disclaimer

This repository provides curated references to published
research papers. Copyright remains with the respective
authors and publishers.
