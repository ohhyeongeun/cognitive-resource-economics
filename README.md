# Cognitive Resource Economics (인지자원경제학)

**Cognitive Resource Economics** is an integrated research program led by **Hyeon-Geun Oh (`ohhyeongeun`, Department of Cadastre, Cheongju University)** investigating the quantitative relationships among **human intelligence, artificial intelligence compute, energy, land/spatial capital, and scientific knowledge production**.

Using **cadastral & geospatial science** as the empirical anchor for real-world space and resources, **econometrics & computer science** as analytical engines, and **Lean 4** for formal mathematical verification, this program connects 7 open-source research repositories into a single 4-layer architecture—from individual parcels and language tokens to national cognitive power and civilization-scale physical limits.

---

## 4-Layer Research Architecture

| Layer | Domain & Scale | Core Repositories | Key Verified Findings |
| :--- | :--- | :--- | :--- |
| **Layer 1: Spatial & Cadastral Foundation** | Parcel, municipal & subnational earth observation | [`cadastral-intelligence`](https://github.com/ohhyeongeun/cadastral-intelligence)<br>[`korea-extinction-land-value`](https://github.com/ohhyeongeun/korea-extinction-land-value)<br>[`nk-satellite-gdp`](https://github.com/ohhyeongeun/nk-satellite-gdp) | • Automated parcel-use discrepancy detection & spatial registration<br>• Korea SAR MLE $\hat{\rho}=0.3881$ ($1.6342\times$ spatial multiplier); extinction-risk 2050 land value: `25.26` (baseline) vs `169.53` (cognitive infra)<br>• North Korea 2025 real GDP: **\$48.41B** (Multi-Modal) vs **\$36.54B** (NTL-Only, **-24.51%** Darkness Bias); CV RMSE **-67.0%** |
| **Layer 2: Linguistic & Compute Interface** | Tokenization, inference & AI access equity | [`language-compute-inequality`](https://github.com/ohhyeongeun/language-compute-inequality) | • Quantifies Language Compute Ratio ($LCR_l = T_l / T_{\text{English}}$) across Korean, English, Japanese, Chinese & Arabic<br>• Separates token inflation, Unicode normalization (NFC/NFD), latency, memory & API cost inequality |
| **Layer 3: Macro-Cognitive & Knowledge Production** | National power & R&D production dynamics | [`cognitive-power-index`](https://github.com/ohhyeongeun/cognitive-power-index)<br>[`economics-of-scientific-discovery`](https://github.com/ohhyeongeun/economics-of-scientific-discovery) | • National Cognitive Power Index $CPI_i = H_i^\alpha A_i^\beta E_i^\gamma R_i^\delta$<br>• **Simulated data, not an empirical finding:** Scientific Discovery OLS HC1 ($N=255, R^2=0.9964$): $\hat{\alpha}=0.6336, \hat{\beta}=0.2866, \hat{\delta}=1.1992$; $\mathrm{MRTS}_{H,C}=2.21$; Korea severe aging critical $g_C^* = 16.97\%/\text{yr}$ |
| **Layer 4: Physical & Civilizational Frontier** | Energy, thermodynamics & space compute ceilings | [`advanced-civilization-energy-cognition`](https://github.com/ohhyeongeun/advanced-civilization-energy-cognition) | • Compares 7 infrastructure regimes from terrestrial datacenters to orbital/Dyson-swarm & cryogenic reversible computing<br>• Separates Landauer/thermodynamic physical ceilings from capital-accumulation economic ceilings |

---

## Repository Directory (7 Pillars)

### Core 5 Pillars
1. **① Cognitive Power Index** — [`ohhyeongeun/cognitive-power-index`](https://github.com/ohhyeongeun/cognitive-power-index)
2. **② Cadastral Intelligence (AI 지적 불일치 탐지)** — [`ohhyeongeun/cadastral-intelligence`](https://github.com/ohhyeongeun/cadastral-intelligence)
3. **③ Economics of Scientific Discovery (과학적 발견의 생산함수)** — [`ohhyeongeun/economics-of-scientific-discovery`](https://github.com/ohhyeongeun/economics-of-scientific-discovery)
4. **④ Language Compute Inequality (한국어 AI 연산비용 불평등)** — [`ohhyeongeun/language-compute-inequality`](https://github.com/ohhyeongeun/language-compute-inequality)
5. **⑤ Maximum Intelligence Capacity of Civilization (문명의 최대 지능 수용량)** — [`ohhyeongeun/advanced-civilization-energy-cognition`](https://github.com/ohhyeongeun/advanced-civilization-energy-cognition)

### Studies with Public Real-World Data
Newer, separate studies on the topics of pillars ②, ③ and ④. Each has code, results and a draft English paper that has not been peer reviewed.
- **② Cadastral mismatch, French open data** — [`ohhyeongeun/cadastral-mismatch-france`](https://github.com/ohhyeongeun/cadastral-mismatch-france)
- **③ Production function of scientific discovery, country data** — [`ohhyeongeun/scientific-discovery-production-function`](https://github.com/ohhyeongeun/scientific-discovery-production-function)
- **④ Token cost of Korean and of decomposed Hangul** — [`ohhyeongeun/hangul-normalization-llm-cost`](https://github.com/ohhyeongeun/hangul-normalization-llm-cost)

### Spatial-Economic Extensions
6. **⑥ Korea Extinction-Risk Land Value Forecasting (대한민국 소멸위험 지역 미래 토지 가치 예측)** — [`ohhyeongeun/korea-extinction-land-value`](https://github.com/ohhyeongeun/korea-extinction-land-value)
7. **⑦ North Korea Satellite GDP Estimation (위성영상 기반 북한 실질 경제규모 추정)** — [`ohhyeongeun/nk-satellite-gdp`](https://github.com/ohhyeongeun/nk-satellite-gdp)

---

## Reproducibility Standard

Every newly constructed repository in this program adheres to a unified open-science stack:
- **Python 3.10+ Reproducible Pipeline**: Self-contained panel generators, econometric estimators (`numpy`, `pandas`, `scipy`), 300-DPI publication figures (`matplotlib`), and `pytest` verification suites.
- **Lean 4 Formal Verification**: Zero-dependency formal proofs of core theoretical propositions (monotonicity, spatial spillover amplification, precision gain, darkness-floor underestimation, and saturation bounds).
- **LaTeX English Working Paper**: Complete `paper/main.tex` and `paper/references.bib` ready for arXiv / Zenodo DOI publication.

## License
MIT License — Copyright (c) 2026 Hyeon-Geun Oh (`ohhyeongeun`).
