### Hi, I'm Pedro Sobreiro

Professor at **IPSantarém** (ESDRM) and **ISLA Santarém**, and researcher at CIEQV. I work at the intersection of **data science, machine learning and business process management**, looking for ways to improve how organisations work. Most of my recent work is on quantitative research for algorithmic trading, AI agents for organisations, local LLMs, and teaching materials.

[![ORCID](https://img.shields.io/badge/ORCID-0000--0003--3971--3545-A6CE39?logo=orcid&logoColor=white)](https://orcid.org/0000-0003-3971-3545)
[![CIÊNCIAVITAE](https://img.shields.io/badge/CI%C3%8ANCIAVITAE-BB1F--BE0D--7909-005F9E)](https://www.cienciavitae.pt/portal/BB1F-BE0D-7909)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-sobreiro-0A66C2)](https://www.linkedin.com/in/sobreiro)

#### Background

- **Two PhDs**: Computer Science (Universidad de Extremadura, 2023, AI for customer dropout prediction) and Sport Sciences (UTAD, 2016, organisational processes in sport organisations).
- **30+ years writing software**: from Quick BASIC and COBOL management applications for local companies and associations in the early 1990s, through FoxPro, Access, C#, Java and web automation, to Python, machine learning and AI agents today.
- **Process improvement**: business process analysis and modelling with BPMN, BPMS and ARIS; trained for BPM certification (ABPMP, 2013); external auditor of quality assurance systems in vocational schools (EQAVET).
- **Data science training**: Coursera *Data Science: Foundations using R* specialisation, the Microsoft Data Science series on edX, and HKUST *Python and Statistics for Financial Analysis* (2025); see [Education and training](#education-and-training).
- **Academic leadership**: head of the Organisational Dynamics research area at CIEQV (2020–2024), deputy coordinator of the Sport Organisations Management degree, coordinator of the Sport Management scientific sub-area and of a professional higher technical course in sport sales at ESDRM.

---

#### Currently building: [PhiWeaver](https://phiweaver.com)

**[PhiWeaver](https://phiweaver.com)** (*automation crafted in golden proportion*) is an agentic consulting portal that builds administrative workflows tailored to each organisation, instead of generic templates. It brings BPMN processes, AI agents, RAG-assisted workflow design and ERP integration into one product, without stitching together separate workflow, automation and ERP tools.

- **Odoo 18 integration**: Odoo is the ERP backbone and PhiWeaver adds custom modules on top of it, such as field service with hands-free video tele-assistance (`phiweaver_field_service`) and Portuguese certified invoicing (`phiweaver_at_invoicing`).
- **Agent teams per organisation**: each client gets a pre-configured team of agents, coordinated and approved by a person from that organisation, with per-entity budgets.
- **Multi-client framework**: entity isolation, approval lanes and Microsoft Entra ID sign-in.

Website: [phiweaver.com](https://phiweaver.com). The code is private for now.

**Developed using**: a TypeScript monorepo with a React + Vite back office (Tailwind, Radix UI, TanStack Query), a Hono + tRPC API, PostgreSQL with Drizzle ORM, a BPMN 2.0 engine and editor (bpmn-js, bpmn-engine), visual flow editing with React Flow, an Expo / React Native mobile app and Remotion for marketing videos. Production runs on a **Hetzner** VPS with Docker Compose behind Caddy (automatic TLS): the portal, Odoo 18 instances with custom addons, n8n for automations and a LiteLLM gateway that gives each organisation and user virtual keys with budgets over EU-hosted model providers. Provisioning, Odoo addon deployment and backups (with freshness alerts) are numbered, reviewable shell scripts.

#### Research areas

- **Algorithmic trading in production**: research happens locally; a staging repository is pushed to a **DigitalOcean** droplet, where a git bare repository with a post-receive hook deploys the bots. The bots (XGBoost and JEPA-based models) run in tmux sessions with conda environments, trade across Binance, Bybit, Bitget, Gate.io and MEXC, use circuit breakers, and report through Telegram and an HTML monitoring dashboard.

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

#### Education and training

**Degrees**

- 2023 · PhD in Computer Science (Tecnologías Informáticas), Universidad de Extremadura. Thesis on artificial intelligence for customer dropout prediction ([TESEO record](https://www.educacion.gob.es/teseo/mostrarRef.do?ref=2393757))
- 2016 · PhD in Sport Sciences, Universidade de Trás-os-Montes e Alto Douro (UTAD). Thesis on organisational processes in sport organisations
- 2006 · MSc in Informatics, Universidade Portucalense. Thesis: a system for e-marketplaces in tourism
- 2001 · Postgraduate degree in Informatics, Universidade Portucalense
- 1994 · BSc in Management Informatics, ISLA

**Courses and certificates**

<details>
<summary>Show 20 courses with certificate links</summary>

| Year | Course | Provider | Certificate |
|---|---|---|---|
| 2025 | Python and Statistics for Financial Analysis | HKUST (Coursera) | [verify](https://www.coursera.org/account/accomplishments/verify/MZ9QJMJRW78K) |
| 2025 | Google Prompting Essentials: Start Writing Prompts like a Pro | Google (Coursera) | [verify](https://www.coursera.org/account/accomplishments/verify/WCPH970B2SV0) |
| 2020 | Data Science: Foundations using R (specialisation) | Johns Hopkins University (Coursera) | [certificate](https://www.coursera.org/account/accomplishments/specialization/certificate/2YZU2S4VWD4V) |
| 2020 | Reproducible Research | Johns Hopkins University (Coursera) | [certificate](https://www.coursera.org/account/accomplishments/certificate/KEWVCQBXVPA2) |
| 2020 | Exploratory Data Analysis | Johns Hopkins University (Coursera) | [verify](https://www.coursera.org/account/accomplishments/verify/6W6B4SB9MURR) |
| 2020 | Statistical Inference | Johns Hopkins University (Coursera) | [certificate](https://www.coursera.org/account/accomplishments/certificate/7E7V6LXYY2MD) |
| 2020 | Getting and Cleaning Data | Johns Hopkins University (Coursera) | [record](https://www.coursera.org/account/accomplishments/records/SVTWGXYG67A8) |
| 2020 | R Programming | Johns Hopkins University (Coursera) | [certificate](https://coursera.org/share/b44d7c96bae30189c015df4a7c4beda2) |
| 2020 | The Data Scientist's Toolbox | Johns Hopkins University (Coursera) | [certificate](https://www.coursera.org/account/accomplishments/certificate/5Q8MU5K389TU) |
| 2020 | Survival Analysis in R | Udemy | [certificate](https://udemy-certificate.s3.amazonaws.com/pdf/UC-1487d87f-a5a0-4482-971b-eab85783bb17.pdf) |
| 2017 | DAT210x: Programming with Python for Data Science | Microsoft (edX) | [certificate](https://courses.edx.org/certificates/41b55cfbaa0e4c879337f176dd0362cb) |
| 2017 | DAT203.2x: Principles of Machine Learning | Microsoft (edX) | [certificate](https://courses.edx.org/certificates/5c36ea23046449b281733aa21a3b6b47) |
| 2017 | DS101X: Statistical Thinking for Data Science and Analytics | Columbia University (edX) | [certificate](https://courses.edx.org/certificates/95339a5c23f1481085ad7b03e94f83e3) |
| 2016 | DAT203.1x: Data Science Essentials | Microsoft (edX) | [certificate](https://courses.edx.org/certificates/57cffb30ae7449d7b279ad7f35e1630f) |
| 2016 | DAT208x: Introduction to Python for Data Science | Microsoft (edX) | [certificate](https://courses.edx.org/certificates/a6a46cbb095248238b2d792a84981fc0) |
| 2016 | DAT206x: Analyzing and Visualizing Data with Excel | Microsoft (edX) | [certificate](https://courses.edx.org/certificates/9194f7122e174b1898954bdf1a64ffcc) |
| 2016 | DAT201x: Querying with Transact-SQL | Microsoft (edX) | [certificate](https://courses.edx.org/certificates/e0f74277d0384219b835ad19dc9eb11d) |
| 2016 | DAT101x: Data Science Orientation | Microsoft (edX) | [certificate](https://courses.edx.org/certificates/ab51621404aa48b48f212a18e3eb060b) |
| 2016 | FP101x: Introduction to Functional Programming | Delft University of Technology (edX) | [certificate](https://courses.edx.org/certificates/684c03f9e0414ee7985d02e440eac716) |
| 2013 | Stat2.1x: Introduction to Statistics: Descriptive Statistics | UC Berkeley (edX) | [verify](https://verify.edx.org/cert/7035a09e94c04b40b52357fd1115c0f4) |

Other training without an online certificate: qualitative data analysis with NVivo (2021), ARIS Business Process Analysis Platform (2017), BPM certification training (ABPMP Portugal, 2013) and introduction to econometric models (2013).

</details>

#### Toolstack

**Data & ML**
[![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)](https://www.python.org)
[![R](https://img.shields.io/badge/R-276DC3?logo=r&logoColor=white)](https://www.r-project.org)
[![SQL](https://img.shields.io/badge/SQL-4479A1?logo=databricks&logoColor=white)](https://en.wikipedia.org/wiki/SQL)
[![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)](https://pandas.pydata.org)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)](https://scikit-learn.org)
[![XGBoost](https://img.shields.io/badge/XGBoost-189FDD)](https://xgboost.ai)
[![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)](https://pytorch.org)
[![Optuna](https://img.shields.io/badge/Optuna-2C5BB4)](https://optuna.org)
[![Apache Spark](https://img.shields.io/badge/Spark-E25A1C?logo=apachespark&logoColor=white)](https://spark.apache.org)
[![DuckDB](https://img.shields.io/badge/DuckDB-FFF000?logo=duckdb&logoColor=black)](https://duckdb.org)
[![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)](https://jupyter.org)
[![Quarto](https://img.shields.io/badge/Quarto-39729E?logo=quarto&logoColor=white)](https://quarto.org)
[![JASP](https://img.shields.io/badge/JASP-0077B5)](https://jasp-stats.org)

**AI agents & LLMs**
[![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?logo=claude&logoColor=white)](https://claude.com/claude-code)
[![Kimi](https://img.shields.io/badge/Kimi-000000)](https://www.kimi.com)
[![DeepSeek](https://img.shields.io/badge/DeepSeek-4D6BFE)](https://www.deepseek.com)
[![Gemini](https://img.shields.io/badge/Gemini-8E75B2?logo=googlegemini&logoColor=white)](https://gemini.google.com)
[![llama.cpp](https://img.shields.io/badge/llama.cpp-000000)](https://github.com/ggml-org/llama.cpp)
[![LiteLLM](https://img.shields.io/badge/LiteLLM-1E293B)](https://www.litellm.ai)
[![MCP](https://img.shields.io/badge/MCP-000000?logo=modelcontextprotocol&logoColor=white)](https://modelcontextprotocol.io)
[![n8n](https://img.shields.io/badge/n8n-EA4B71?logo=n8n&logoColor=white)](https://n8n.io)
[![Mistral AI](https://img.shields.io/badge/Mistral_AI-FA520F?logo=mistralai&logoColor=white)](https://mistral.ai)

**Product & processes (PhiWeaver)**
[![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB)](https://react.dev)
[![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white)](https://vite.dev)
[![Hono](https://img.shields.io/badge/Hono-E36002?logo=hono&logoColor=white)](https://hono.dev)
[![tRPC](https://img.shields.io/badge/tRPC-2596BE?logo=trpc&logoColor=white)](https://trpc.io)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)](https://www.postgresql.org)
[![Expo](https://img.shields.io/badge/Expo-000020?logo=expo&logoColor=white)](https://expo.dev)
[![Odoo](https://img.shields.io/badge/Odoo-714B67?logo=odoo&logoColor=white)](https://www.odoo.com)
[![BPMN 2.0](https://img.shields.io/badge/BPMN_2.0-FF6F00)](https://www.omg.org/spec/BPMN/2.0/)
[![ARIS](https://img.shields.io/badge/ARIS-00A3E0)](https://www.ariscommunity.com)
[![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)](https://www.docker.com)

**Writing & teaching**
[![LaTeX](https://img.shields.io/badge/LaTeX-008080?logo=latex&logoColor=white)](https://www.latex-project.org)
[![Pandoc](https://img.shields.io/badge/Pandoc-5A5A5A)](https://pandoc.org)
[![Slidev](https://img.shields.io/badge/Slidev-2B90B6)](https://sli.dev)
[![MkDocs](https://img.shields.io/badge/MkDocs-526CFE?logo=materialformkdocs&logoColor=white)](https://www.mkdocs.org)
[![Zotero](https://img.shields.io/badge/Zotero-CC2936?logo=zotero&logoColor=white)](https://www.zotero.org)
[![Notion](https://img.shields.io/badge/Notion-000000?logo=notion&logoColor=white)](https://www.notion.com)

**Infrastructure & environment**
[![Hetzner](https://img.shields.io/badge/Hetzner-D50C2D?logo=hetzner&logoColor=white)](https://www.hetzner.com)
[![DigitalOcean](https://img.shields.io/badge/DigitalOcean-0080FF?logo=digitalocean&logoColor=white)](https://www.digitalocean.com)
[![Docker Compose](https://img.shields.io/badge/Docker_Compose-2496ED?logo=docker&logoColor=white)](https://docs.docker.com/compose/)
[![Caddy](https://img.shields.io/badge/Caddy-1F88C0?logo=caddy&logoColor=white)](https://caddyserver.com)
[![Let's Encrypt](https://img.shields.io/badge/Let's_Encrypt-003A70?logo=letsencrypt&logoColor=white)](https://letsencrypt.org)
[![Tailscale](https://img.shields.io/badge/Tailscale-242424?logo=tailscale&logoColor=white)](https://tailscale.com)
[![Telegram](https://img.shields.io/badge/Telegram_bots-26A5E4?logo=telegram&logoColor=white)](https://core.telegram.org/bots)
[![Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?logo=ubuntu&logoColor=white)](https://ubuntu.com)
[![Neovim](https://img.shields.io/badge/Neovim-57A143?logo=neovim&logoColor=white)](https://neovim.io)
[![tmux](https://img.shields.io/badge/tmux-1BB91F?logo=tmux&logoColor=white)](https://github.com/tmux/tmux)
[![uv](https://img.shields.io/badge/uv-DE5FE9?logo=uv&logoColor=white)](https://docs.astral.sh/uv/)
[![conda](https://img.shields.io/badge/conda-44A833?logo=anaconda&logoColor=white)](https://docs.conda.io)
[![Git](https://img.shields.io/badge/Git-F05032?logo=git&logoColor=white)](https://git-scm.com)
[![GitHub](https://img.shields.io/badge/GitHub-181717?logo=github&logoColor=white)](https://github.com)

---

Many of my research repositories are private while work is under review. Feel free to get in touch about collaboration.
