# Hi there, I'm Sergei Aleshkin 👋

### Optimization & ML Engineer · Production ML & Operations Research

`Vehicle Routing` · `Forecasting` · `Recommendation` · `GenAI / LLM` · `MLOps`

[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:nordictechjobs@gmail.com) [![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/hallaai) ![Finland](https://img.shields.io/badge/Finland-EU_Citizen-005BBB?style=for-the-badge)

---

## 👨‍💻 About Me

Engineer. Problem-solver. Builder.

I turn vague, messy, real-world problems in operations, logistics and finance into mathematical formulations — and ship them to production with monitoring. I pick the method that actually earns its place (exact solver, heuristic, ML, or a hybrid), build the data pipeline it needs, then explain the result and its trade-offs to people who aren't data scientists.

Ten-plus years across routing, scheduling, forecasting, recommendation and GenAI.

---

## 🛠 Skills

**Languages:** Python · R · C# / .NET · PySpark

**Optimization & OR:** LP · MILP/MIP · Constraint Programming (OR-Tools CP-SAT) · Metaheuristics (Simulated Annealing, Local Search) · Column Generation · Benders · Lagrangian · Gurobi / CPLEX / SCIP · PuLP

**Routing Engines:** OSRM (custom Lua profiles) · Graphhopper · Valhalla · VROOM · OpenTripPlanner · TomTom · GeoPandas

**ML / Forecasting:** PyTorch · scikit-learn · LightGBM · XGBoost · CatBoost · ARIMA · Prophet · Causal Inference (A/B, uplift, DiD, synthetic control, CUPED)

**GenAI / LLM:** RAG · LLM Agents (MCP, tool use, A2A) · Fine-tuning (LoRA/QLoRA) · OpenAI · Azure AI Foundry

**Data / MLOps:** Spark/PySpark · Airflow · dbt · Databricks · Snowflake · MLflow · Docker · Kubernetes · FastAPI · AWS · Azure · GCP

---

## 🚀 Selected Projects

### 🔍 [Ranking Claims Audit](https://hallaai.github.io/ranking-claims-audit/)

Three published claims from Meta and Booking.com about ranking systems, checked on public data with placebos and planted effects. Runs on two CPU cores. [Code](https://github.com/hallaai/ranking-claims-audit)

**Result:** the feature group with the best offline gain added 0.2% clicks; one that looked useless offline added 9.7%.

### 🛡️ [Fraud Arena](https://hallaai.github.io/fraud-arena/)

Attacker agents design money-laundering schemes in a simulated bank, a detector learns to catch them, and an investigator explains each alert with claims that plain code verifies. Synthetic data. [Code](https://github.com/hallaai/fraud-arena)

**Result:** training against adaptive attackers raised detection from 47–60% to 78–89% at the same 1% alert budget (one run).

### 🧾 [The Exploration Tax: When Shopping Agents Explore, Who Pays?](https://github.com/hallaai/exploration-tax)

Working paper on the economics of AI shopping agents. When agents visit stores at random to learn, stores raise prices, so buyers pay for the learning twice. Simulated markets. [Paper (PDF)](https://github.com/hallaai/exploration-tax/blob/main/paper/paper.pdf) · [Plain-language article](https://github.com/hallaai/exploration-tax/blob/main/docs/article.md)

**Result:** exploring costs buyers 3.4%, and 56% of that is higher prices.

### 📈 [Demand Forecasting MLOps (Databricks)](https://hallaai.github.io/demand-forecast-mlops/)
A weekly forecasting job: medallion pipeline, MLflow registry with a champion alias, retraining on schedule and on drift, one-move rollback, dev/prod from one asset bundle, access by role in Unity Catalog. Forecast vs actual compared each week. [Code](https://github.com/hallaai/demand-forecast-mlops)

### ⚡ [GPU Performance Lab (AMD ROCm)](https://github.com/hallaai/amd-gpu-perf-lab)
HIP kernels, BLAS choices, Triton tuning and rocprofv3 profiling on a Radeon PRO V710. Embedding classifier 22.5 to 3.25 ms; MiniGPT 238 to 70 ms.

### 🎯 [Recommendation & Ranking System](https://github.com/hallaai/rest-recommender)

Multi-stage recommender (two-tower retrieval + hybrid vector/BM25 with RRF, reranked with LambdaMART / DCNv2 / cross-encoders), engineered for single-GPU throughput with kernel-level PyTorch optimisation (Triton, torch.compile, AMP, fused Adam).

**Impact:** 6.9x faster embedding classifier · 3.3x faster DCNv2 ranker · MiniGPT MFU 9% to 30%.

### 🤖 Document RAG & LLM Agents *(available on request)*

Agentic RAG over large news/document corpora: the LLM reformulates queries, searches several streams (vector, BM25, tags, entities), fuses with RRF, re-ranks, and verifies its own citations. Vision-LLM chart extraction, LLM-agnostic, governance built in.

**Impact:** 88% vs 70% correct answers over classic RAG.

---

## 🔒 Available on request

Some work is private for now. I can walk you through it in a call or share the repository.

- **Weekly demand forecasting on the Walmart M5 data.** 30,490 item-store series, 12 weeks ahead, nine methods on a rolling-origin backtest.
  - Best single model: global LightGBM, 41.1% WAPE on the test window (AutoETS 43.3%, seasonal naive 62.2%); best in all five windows.
  - Best range quality: LightGBM + Chronos-Bolt ensemble, pinball loss 27.0%, 80% coverage as targeted.
  - Sparse items: recent zero-weeks items sell 30–68% more afterwards, so all methods look low there. Decide on calibrated quantiles and bias, not WAPE alone.
  - Data files stay out of the repository because of the competition terms. Access on request.

---

## 🎓 Education

**MSc Applied Physics & Mathematics** — MIPT (Moscow Institute of Physics and Technology), 2010

**MSc Economics** (econometrics, time series) — University of Trento, 2013

---

## 🌍 Languages

English · Spanish · Italian · Russian · Finnish

*Domains: logistics & supply chain · retail / e-commerce · travel · banking & fintech · manufacturing*
