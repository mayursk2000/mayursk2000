# Mayur Kulkarni

**AI Engineer · Columbia MS / DAPLab · ex-Adobe AI · ex-Cisco SWE II**

<p>
  <a href="https://mayursk2000.github.io/"><strong>Portfolio</strong></a> ·
  <a href="https://github.com/mayursk2000?tab=repositories"><strong>GitHub projects</strong></a> ·
  <a href="https://mayursk2000.github.io/Mayur_Kulkarni_Resume.pdf"><strong>Resume</strong></a> ·
  <a href="https://www.linkedin.com/in/kulkarni-mayur"><strong>LinkedIn</strong></a> ·
  <a href="mailto:mayur.kulkarni@columbia.edu"><strong>Email</strong></a>
</p>

I build **LLM agents, reliable Text-to-SQL, and runtime policy enforcement**. Explore the code, experiments, and papers below.

[Projects](#projects) · [Research & papers](#research) · [Skills](#skills) · [Coding lab](#coding)

<a id="projects"></a>
## 🚀 Projects

| Project | What it demonstrates | Explore |
| --- | --- | --- |
| **SafeCoarsen** | Privacy-aware SQL rewriting with contributor-count and seniority-diversity policies, a disclosure ledger, and a visitor-key Streamlit demo. Reported evaluation: **537/537 violations repaired**, **47 ms median rewrite latency**. | [Live demo](https://privacy-sql-demo.streamlit.app/) · [Code](https://github.com/mayursk2000/Access_Control_Text2SQL) · [Report](https://github.com/mayursk2000/Access_Control_Text2SQL/blob/main/docs/reports/SafeCoarsen_Research_Report.pdf) |
| **Stop Guessing Joins** | Deterministic schema linking, foreign-key graph resolution, SQL repair, and execution validation for Text-to-SQL agents. Presented at Northeast AI Agents Day, Jane Street NYC. | [Code & benchmarks](https://github.com/mayursk2000/Stop-Guessing-Joins-Deterministic-Schema-Linking-for-Text-to-SQL-Agents) · [Project](https://www.linkedin.com/in/kulkarni-mayur/overlay/Project/995848006/treasury/?profileId=ACoAACgGRRkBLuyeQvr8HUDaJLidkkbW9K9m_5A) |
| **Release Intelligence** | Python, Streamlit, and AWS Bedrock for breaking-change detection, semantic version suggestions, release notes, and migration guides. **90% less manual release work** in the project evaluation. | [Live demo](https://release-intelligence.streamlit.app/) · [Code](https://github.com/mayursk2000/release-intelligence) |
| **TinyGPT** | A **60M-parameter GPT-2-style model** built in PyTorch, then aligned with SFT, reward modeling, and REINFORCE on **50K+ preference pairs**. | [Report](https://drive.google.com/file/d/1vMvYtgOMPxFTMJ2iMu1K7h6Hjr1jj3Yk/view?usp=sharing) · [Related training notebooks](https://github.com/mayursk2000/Applied-Machine-Learning) |
| **Aletheia** | Fund-prospectus extraction with Django, Celery, Redis, Claude, FAISS, and Sentence Transformers: asynchronous document processing and semantic retrieval. | [Code](https://github.com/mayursk2000/Aletheia-Findoc) |
| **Dexter research workspace** | Extensions to the [upstream Dexter agent](https://github.com/virattt/dexter), including Vertex AI support and state-management research experiments. | [Workspace](https://github.com/mayursk2000/dexter) · [Experiments](https://github.com/mayursk2000/dexter/tree/main/StateManagement) |

```mermaid
flowchart LR
    Q[Text-to-SQL] --> J[Stop Guessing Joins]
    Q --> S[SafeCoarsen]
    A[LLM systems] --> R[Release Intelligence]
    A --> F[Aletheia]
    M[Training & alignment] --> T[TinyGPT]
    P[Agent policy enforcement] --> D[Data Flow Control]
    style Q fill:#dbeafe,stroke:#2563eb,color:#172554
    style A fill:#ccfbf1,stroke:#0d9488,color:#134e4a
    style M fill:#ede9fe,stroke:#7c3aed,color:#2e1065
    style P fill:#fef3c7,stroke:#d97706,color:#451a03
```

<a id="research"></a>
## 🔬 Research & papers

My focus is [**Data Flow Control**](https://dataflowcontrol.github.io/index.html): enforcing policies on agent actions at runtime and helping agents recover after violations. [Project & documentation](https://dataflowcontrol.github.io/index.html) · [Research code](https://github.com/dataflowcontrol/data-flow-control)

- **[Deterministic Data Flow Control Improves Agent Utility and Reduces Safety Violations](https://www.novasworkshop.org/accepted-papers)** — co-author, **VLDB 2026**. Up to **67% lower attack success** across four safety benchmarks, compared with nine defenses.
- **[Environment Steering: Using Data Flow Control to Improve Agent Utility and Safety](https://openreview.net/forum?id=zr97LmuI1t)** — co-author, **EMNLP 2026**. Provenance-aware runtime enforcement and constraint-aware retries; **0% attack success on AgentDyn** while improving task success.

<a id="skills"></a>
## 🧰 Skills

Click a category to explore its toolkit; technology badges link to documentation.

<details open>
<summary><strong>🤖 Agents, retrieval & evaluation</strong> — expand toolkit</summary>

[![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langgraph&logoColor=white)](https://www.langchain.com/langgraph) [![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/) [![Ollama](https://img.shields.io/badge/Ollama-222222?style=flat-square&logo=ollama&logoColor=white)](https://ollama.com/)

Text to SQL agents, agent evaluation and observability ([DeepEval](https://github.com/confident-ai/deepeval), tracing, latency and token tracking), LLM guardrails, RAG, tool calling, [MCP](https://modelcontextprotocol.io/), context engineering, multi agent orchestration ([LangGraph](https://www.langchain.com/langgraph), [AutoGen](https://microsoft.github.io/autogen/)), streaming agent UIs, local LLM serving ([Ollama](https://ollama.com/)), [Claude API](https://www.anthropic.com/api), [AWS Bedrock](https://aws.amazon.com/bedrock/)

</details>

<details>
<summary><strong>🧠 Model training & alignment</strong> — expand toolkit</summary>

[![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)](https://pytorch.org/) [![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black)](https://huggingface.co/) [![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)](https://scikit-learn.org/)

[PyTorch](https://pytorch.org/), [HuggingFace](https://huggingface.co/), transformer pretraining, SFT, RLHF, LoRA, [Qwen](https://qwenlm.github.io/), [Sentence Transformers](https://sbert.net/), [scikit-learn](https://scikit-learn.org/), [XGBoost](https://xgboost.ai/), [pandas](https://pandas.pydata.org/), [NumPy](https://numpy.org/)

</details>

<details>
<summary><strong>🗃️ SQL, databases & data pipelines</strong> — expand toolkit</summary>

[![DuckDB](https://img.shields.io/badge/DuckDB-FFF000?style=flat-square&logo=duckdb&logoColor=black)](https://duckdb.org/) [![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)](https://www.postgresql.org/) [![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)](https://redis.io/)

SQL, query rewriting ([sqlglot](https://github.com/tobymao/sqlglot)), schema linking, [DuckDB](https://duckdb.org/) internals, [PostgreSQL](https://www.postgresql.org/) internals, [pgvector](https://github.com/pgvector/pgvector), vector databases, [Databricks](https://www.databricks.com/), [MongoDB](https://www.mongodb.com/), [Redis](https://redis.io/), [Kafka](https://kafka.apache.org/), [Airflow](https://airflow.apache.org/), async stream processing

</details>

<details>
<summary><strong>⚙️ Languages, APIs & systems</strong> — expand toolkit</summary>

[![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/) [![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square)](https://dev.java/) [![Django](https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white)](https://www.djangoproject.com/)

[Python](https://www.python.org/), [Java](https://dev.java/), C++, C, [FastAPI](https://fastapi.tiangolo.com/), [Spring Boot](https://spring.io/projects/spring-boot), [Django](https://www.djangoproject.com/), [Celery](https://docs.celeryq.dev/), REST APIs, distributed systems, multithreading, low level design, design patterns, fault tolerant systems

</details>

<details>
<summary><strong>☁️ Cloud, infrastructure & testing</strong> — expand toolkit</summary>

[![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)](https://www.docker.com/) [![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)](https://kubernetes.io/) [![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)](https://github.com/features/actions)

[Docker](https://www.docker.com/), [Kubernetes](https://kubernetes.io/) (AKS), [AWS](https://aws.amazon.com/), [Azure](https://azure.microsoft.com/), [GCP](https://cloud.google.com/), [Jenkins](https://www.jenkins.io/), [GitHub Actions](https://github.com/features/actions), [Ansible](https://www.ansible.com/), Linux, shell scripting, [AppDynamics](https://www.appdynamics.com/), [Splunk](https://www.splunk.com/), test automation ([JUnit](https://junit.org/), [Mockito](https://site.mockito.org/))

</details>

<a id="coding"></a>
## 💻 Coding lab

| Track | Explore the code |
| --- | --- |
| 🤖 Agents & RAG | [Agentic AI projects](https://github.com/mayursk2000/AI_agents) · [Multilingual RAG, fine-tuning, quantization & ReAct](https://github.com/mayursk2000/LLM_based_Gen_AI) |
| 🧪 ML & visualization | [Applied ML notebooks](https://github.com/mayursk2000/Applied-Machine-Learning) · [Exploratory data analysis](https://github.com/mayursk2000/STAT-GR-5702_Columbia-Exploratory-Data-Analysis-and-Visualization) |
| 🛠️ Backend builds | [Java URL shortener](https://github.com/mayursk2000/URL_SHORTENER) · [QEats](https://github.com/mayursk2000/mayursk2000-ME_QEATS_V2-) · [File storage & explorer](https://github.com/mayursk2000/File-Storage-and-Explorer) |
| 🧩 Coding practice | [DSA notebooks](https://github.com/mayursk2000/DSA-practice) · [LeetCode practice](https://github.com/mayursk2000/Leetcode-Questions) · [Competitive programming templates](https://github.com/mayursk2000/CPTemplates) · [AI engineering patterns](https://github.com/mayursk2000/coding-practice-in-the-AI-era) |
