<h1 align="center">D</h1>

<p align="center">
  <b>Quantitative research &middot; Derivatives pricing &middot; Market-data systems</b>
</p>

<p align="center">
  MSc Data Analytics, Queen Mary University of London &mdash; September 2026<br>
  London, UK &middot; Available full-time from September 2026
</p>

<p align="center">
  <img src="https://img.shields.io/badge/C%2B%2B17-00599C?style=flat-square&logo=cplusplus&logoColor=white" alt="C++17">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Bloomberg%20BLPAPI-000000?style=flat-square&logo=bloomberg&logoColor=white" alt="Bloomberg BLPAPI">
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch">
  <img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white" alt="NumPy">
  <img src="https://img.shields.io/badge/ONNX%20Runtime-005CED?style=flat-square&logo=onnx&logoColor=white" alt="ONNX Runtime">
  <img src="https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white" alt="SQLite">
  <img src="https://img.shields.io/badge/LaTeX-008080?style=flat-square&logo=latex&logoColor=white" alt="LaTeX">
</p>

---

### Focus

Forecasting realised volatility and pricing derivatives, with implementations written from first principles rather than assembled from libraries. Every model is benchmarked against a published baseline under walk-forward evaluation, and every numerical routine is verified against an independent reference before it is used.

---

### Selected work

| Repository | Summary | Result |
| :--- | :--- | :--- |
| **[chronos2-cpp](https://github.com/h3dk4ndi/chronos2-cpp)** | C++17 realised-volatility pipeline: Bloomberg BLPAPI &rarr; SQLite &rarr; feature engineering &rarr; Chronos-2 inference via ONNX Runtime | ADF implementation agrees with `statsmodels` to **12 decimal places**; benchmarked against HAR-RV and persistence with Diebold&ndash;Mariano tests |
| **[chronos-volatility-forecasting](https://github.com/h3dk4ndi/chronos-volatility-forecasting)** | Transformer foundation model applied to realised-volatility forecasting under strict walk-forward evaluation | **+55.7%** skill over persistence; outperforms HAR-RV at **p < 0.0001** across 30 years of data |
| **[temporal-neural-network](https://github.com/h3dk4ndi/temporal-neural-network)** | Temporal convolutional network built from scratch in NumPy &mdash; causal dilated convolutions, weight normalisation, GELU, AdamW, hand-derived backpropagation | **ROC-AUC 0.728** on five-day-forward volatility regimes, **+0.035** over HAR-RV across 20 years; gradients verified by finite differences |
| **[option-pricing-cpp](https://github.com/h3dk4ndi/option-pricing-cpp)** | European option pricing in C++ &mdash; Black&ndash;Scholes closed form and Cox&ndash;Ross&ndash;Rubinstein binomial with all five Greeks, on a live market-data feed | Binomial converges to within **0.04%** of closed form at 500 steps; put&ndash;call parity enforced by test |
| **[gaussian-process-classification-numpy](https://github.com/h3dk4ndi/gaussian-process-classification-numpy)** | Laplace-approximation Gaussian process classifier with a mixed-type additive kernel and Gauss&ndash;Hermite quadrature | **Test AUC 0.852** on 10,000 samples, with calibration and threshold-sensitivity analysis |

---

### Toolchain

**Languages** &mdash; C++17, Python, SQL, MQL5<br>
**Quantitative** &mdash; time-series forecasting, derivatives pricing, Bayesian inference, Gaussian processes, hypothesis testing, numerical methods<br>
**Libraries** &mdash; NumPy, pandas, PyTorch, scikit-learn, statsmodels, Eigen, ONNX Runtime<br>
**Data & infrastructure** &mdash; Bloomberg Terminal and BLPAPI (C++ and Python), Interactive Brokers TWS API, SQLite, Git, Linux<br>
**Practices** &mdash; walk-forward evaluation, leakage-controlled ingestion, test-driven development, reproducible research, RAII

---

### Also

Top **9.8% worldwide**, CME Trading Challenge.

---

<p align="center">
  <a href="mailto:job.contact772@passinbox.com"><img src="https://img.shields.io/badge/Email-D14836?style=flat-square&logo=gmail&logoColor=white" alt="Email"></a>
  </a>
</p>
