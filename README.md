### Hi, I'm Pedro Sobreiro

Professor at **IPSantarém** (ESDRM) and **ISLA Santarém**, and researcher at CIEQV. I work at the intersection of **data science, machine learning and business process management**, looking for ways to improve how organisations work. Most of my recent work is on quantitative research for algorithmic trading, AI agents for organisations, local LLMs, and teaching materials.

[![ORCID](https://img.shields.io/badge/ORCID-0000--0003--3971--3545-A6CE39?logo=orcid&logoColor=white)](https://orcid.org/0000-0003-3971-3545)
[![CIÊNCIAVITAE](https://img.shields.io/badge/CI%C3%8ANCIAVITAE-BB1F--BE0D--7909-005F9E)](https://www.cienciavitae.pt/portal/BB1F-BE0D-7909)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-sobreiro-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/sobreiro)

---

#### Currently building: [PhiWeaver](https://phiweaver.com)

**[PhiWeaver](https://phiweaver.com)** (*automation crafted in golden proportion*) is an agentic consulting portal that builds administrative workflows tailored to each organisation, instead of generic templates. It brings BPMN processes, AI agents, RAG-assisted workflow design and ERP integration into one product, without stitching together separate workflow, automation and ERP tools.

- **Odoo 18 integration**: Odoo is the ERP backbone and PhiWeaver adds custom modules on top of it, such as field service with hands-free video tele-assistance (`phiweaver_field_service`) and Portuguese certified invoicing (`phiweaver_at_invoicing`).
- **Agent teams per organisation**: each client gets a pre-configured team of agents, coordinated and approved by a person from that organisation, with per-entity budgets.
- **Multi-client framework**: entity isolation, approval lanes and Microsoft Entra ID sign-in.

Website: [phiweaver.com](https://phiweaver.com). The code is private for now.

#### Research areas

- **Algorithmic trading research**: autonomous strategy generation with local LLMs, walk-forward validation, honest backtesting, market regime detection (GMM, JEPA), market-neutral crypto portfolios and time-series foundation models.
- **Local and privacy-preserving AI**: GDPR-compliant LLM deployment on-premises with `llama.cpp` for consulting and higher education.
- **AI agent orchestration**: tooling to coordinate several coding agents, track their state and costs, and keep per-project knowledge.
- **Customer dropout and retention**: predicting membership dropout in sport and fitness organisations (PhD topic), survival analysis.
- **Sport science and education**: applied statistics for sport, AI in sports training, teaching content production.

#### Selected publications

- Sobreiro, P., Martinho, D., Ramos, P., & Pratas, A. (2026). Season-Structured Validation and Governance Architecture for Autonomous Strategy-Proposal Generation in Algorithmic Trading. *Analytics*, 5(4), 52. [doi:10.3390/analytics5040052](https://doi.org/10.3390/analytics5040052) · code: [algo-autoresearch-paper](https://github.com/pesobreiro/algo-autoresearch-paper)
- Sobreiro, P., Martinho, D., Martins, R., & Vardasca, R. (2026). Multi-Timeframe Feature Engineering for Bitcoin Market Prediction: A Price-Level-Agnostic Machine Learning Approach. *Forecasting*, 8(3), 40. [doi:10.3390/forecast8030040](https://doi.org/10.3390/forecast8030040)
- Sobreiro, P., Martinho, D., Alonso, J. G., & Berrocal, J. (2022). A SLR on Customer Dropout Prediction. *IEEE Access*, 10, 14529–14547. [doi:10.1109/ACCESS.2022.3146397](https://doi.org/10.1109/ACCESS.2022.3146397) · materials: [SLRDropout](https://github.com/pesobreiro/SLRDropout)
- Sobreiro, P., Garcia-Alonso, J., Martinho, D., & Berrocal, J. (2022). Hybrid Random Forest Survival Model to Predict Customer Membership Dropout. *Electronics*, 11(20). [doi:10.3390/electronics11203328](https://doi.org/10.3390/electronics11203328)
- Sobreiro, P., Guedes-Carvalho, P., Santos, A., Pinheiro, P., & Gonçalves, C. (2021). Predicting Fitness Centre Dropout. *IJERPH*, 18(19). [doi:10.3390/ijerph181910465](https://doi.org/10.3390/ijerph181910465) · code: [dropoutPredFitness](https://github.com/pesobreiro/dropoutPredFitness)

Full list on [ORCID](https://orcid.org/0000-0003-3971-3545).

#### Featured projects

| Project | Description |
|---|---|
| [algo-autoresearch-paper](https://github.com/pesobreiro/algo-autoresearch-paper) | Code and reproducibility archive for the *Analytics* (2026) paper: season-structured validation and governance for autonomous strategy-proposal generation in algorithmic trading, with a local Qwen2.5 model, XGBoost and Optuna. [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.21160587.svg)](https://doi.org/10.5281/zenodo.21160587) |
| [anita-video](https://github.com/pesobreiro/anita-video) | Turns Slidev lectures into Full HD videos with PT-PT neural narration, a picture-in-picture avatar (static or SadTalker lip-sync), NVENC encoding and synced subtitles. |
| [AI in Sports Training](https://pesobreiro.github.io/ai_treino_desportivo/) | Interactive course manual (MkDocs, in Portuguese) for the *Artificial Intelligence in Sports Training* course at ESDRM. |
| [llm_local_rgpd](https://github.com/pesobreiro/llm_local_rgpd) | Local AI system compliant with GDPR: 100% on-premises LLM processing for consulting and teaching. |
| [local_llm](https://github.com/pesobreiro/local_llm) | Generic `llama.cpp` server setup with CUDA, tuned for consumer NVIDIA GPUs. |
| [big_data](https://github.com/pesobreiro/big_data) | PySpark teaching materials for Big Data Processing, with crypto market datasets. |
| [DropoutAlgorithms](https://github.com/pesobreiro/DropoutAlgorithms) | Common algorithms used to address the dropout problem in different business contexts. |
| [customer_dropout_membership](https://github.com/pesobreiro/customer_dropout_membership) | Dropout prediction for membership-based organisations with survival models. |
| [dropoutPredFitness](https://github.com/pesobreiro/dropoutPredFitness) | Dropout prediction in fitness centres, supporting the *IJERPH* (2021) paper. |
| [SLRDropout](https://github.com/pesobreiro/SLRDropout) | Materials for the systematic literature review on dropout prediction (*IEEE Access*, 2022). |
| [survival-analysis](https://github.com/pesobreiro/survival-analysis) | Survival analysis notebooks (non-parametric, semi-parametric and parametric models). |

#### Also working on (private repositories)

- **Agent ecosystem**: a large collection of skills, agents and hooks for AI coding agents, covering course planning, slide generation, assessment support, paper and thesis review, anti-lookahead audits of quantitative code, and multi-model orchestration with cost alerts.
- **Agent Hub**: a command centre for AI agents running in tmux or headless mode, with session state, costs, per-project knowledge and Notion integration.
- **Size & Volume ML**: an XGBoost model that predicts the amplitude, not the direction, of short-term moves in crypto markets, with pre-registered hypotheses and the Deflated Sharpe Ratio to control for multiple testing. Running in production.
- **Stock Picker**: point-in-time screening of US equities from SEC XBRL fundamentals, insider purchases (Form 4) and an empirical return estimator built on 20 years of events.

#### Tools I use

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-189FDD)
![Optuna](https://img.shields.io/badge/Optuna-2C5BB4)
![Apache Spark](https://img.shields.io/badge/Spark-E25A1C?logo=apachespark&logoColor=white)
![R](https://img.shields.io/badge/R-276DC3?logo=r&logoColor=white)
![LaTeX](https://img.shields.io/badge/LaTeX-008080?logo=latex&logoColor=white)
![llama.cpp](https://img.shields.io/badge/llama.cpp-000000)
![Odoo](https://img.shields.io/badge/Odoo-714B67?logo=odoo&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?logo=linux&logoColor=black)

---

Many of my research repositories are private while work is under review. Feel free to get in touch about collaboration.
