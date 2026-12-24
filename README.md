![Mayur Kulkarni — AI Engineer, LLM Agents and Data Systems](assets/profile-header.svg)

<p align="center">
  <a href="https://mayursk2000.github.io/"><strong>Portfolio</strong></a> ·
  <a href="https://mayursk2000.github.io/Mayur_Kulkarni_Resume.pdf"><strong>Resume</strong></a> ·
  <a href="https://www.linkedin.com/in/kulkarni-mayur"><strong>LinkedIn</strong></a> ·
  <a href="mailto:mayur.kulkarni@columbia.edu"><strong>Email</strong></a> ·
  <a href="https://privacy-sql-demo.streamlit.app/"><strong>Try SafeCoarsen</strong></a>
</p>

I build **production LLM agents, Text-to-SQL systems, and runtime policy enforcement**. I'm an MS student in Data Science and AI at [Columbia University](https://datascience.columbia.edu/), a researcher at [DAPLab](https://daplab.cs.columbia.edu/), and a former AI Engineer Intern at [Adobe](https://www.adobe.com/) and Software Engineer II at [Cisco](https://www.cisco.com/).

| Production agents | Analytics latency | Cloud infrastructure |
| :---: | :---: | :---: |
| **30+** supported at Adobe | **Hours → ~30 seconds** for market sizing | **48,000 nodes** supported at Cisco |

## Highlighted projects

| Project | What it demonstrates | Explore |
| --- | --- | --- |
| **SafeCoarsen** | Privacy-aware SQL rewriting with contributor-count and seniority-diversity policies, a disclosure ledger, and a visitor-key Streamlit demo. Reported evaluation: **537/537 violations repaired**, **47 ms median rewrite latency**. | [Live demo](https://privacy-sql-demo.streamlit.app/) · [Code](https://github.com/mayursk2000/Access_Control_Text2SQL) · [Report](https://github.com/mayursk2000/Access_Control_Text2SQL/blob/main/docs/reports/SafeCoarsen_Research_Report.pdf) |
| **Stop Guessing Joins** | Deterministic schema linking, foreign-key graph resolution, SQL repair, and execution validation for Text-to-SQL agents. Presented at Northeast AI Agents Day, Jane Street NYC. | [Code & benchmarks](https://github.com/mayursk2000/Stop-Guessing-Joins-Deterministic-Schema-Linking-for-Text-to-SQL-Agents) · [Project](https://www.linkedin.com/in/kulkarni-mayur/overlay/Project/995848006/treasury/?profileId=ACoAACgGRRkBLuyeQvr8HUDaJLidkkbW9K9m_5A) |
| **Release Intelligence** | Python, Streamlit, and AWS Bedrock for breaking-change detection, semantic version suggestions, release notes, and migration guides. **90% less manual release work** in the project evaluation. | [Live demo](https://release-intelligence.streamlit.app/) · [Code](https://github.com/mayursk2000/release-intelligence) |
| **TinyGPT** | A **60M-parameter GPT-2-style model** built in PyTorch, then aligned with SFT, reward modeling, and REINFORCE on **50K+ preference pairs**. | [Report](https://drive.google.com/file/d/1vMvYtgOMPxFTMJ2iMu1K7h6Hjr1jj3Yk/view?usp=sharing) · [Related training notebooks](https://github.com/mayursk2000/Applied-Machine-Learning) |
| **Aletheia** | Fund-prospectus extraction with Django, Celery, Redis, Claude, FAISS, and Sentence Transformers: asynchronous document processing and semantic retrieval. | [Code](https://github.com/mayursk2000/Aletheia-Findoc) |
| **Dexter research workspace** | Extensions to the [upstream Dexter agent](https://github.com/virattt/dexter), including Vertex AI support and state-management research experiments. | [Workspace](https://github.com/mayursk2000/dexter) · [Experiments](https://github.com/mayursk2000/dexter/tree/main/StateManagement) |

## Research · Columbia DAPLab

My focus is [**Data Flow Control**](https://dataflowcontrol.github.io/index.html): enforcing policies on agent actions at runtime and helping agents recover after violations. [Project & documentation](https://dataflowcontrol.github.io/index.html) · [Research code](https://github.com/dataflowcontrol/data-flow-control)

- **[Deterministic Data Flow Control Improves Agent Utility and Reduces Safety Violations](https://www.novasworkshop.org/accepted-papers)** — co-author, **VLDB 2026**. Up to **67% lower attack success** across four safety benchmarks, compared with nine defenses.
- **[Environment Steering: Using Data Flow Control to Improve Agent Utility and Safety](https://openreview.net/forum?id=zr97LmuI1t)** — co-author, **EMNLP 2026**. Provenance-aware runtime enforcement and constraint-aware retries; **0% attack success on AgentDyn** while improving task success.

## Work experience

| Organization | Role & dates | Selected impact |
| --- | --- | --- |
| [Columbia DAPLab](https://daplab.cs.columbia.edu/) | **Graduate Research Assistant** · Jan 2026–present | Agent safety, runtime policy enforcement, and database-inspired query rewriting. |
| [Adobe](https://www.adobe.com/) | **AI Engineer Intern, AI Strategy & Innovation** · Jun–Sep 2026 | FastAPI platform for **30+ production agents**, with memory, tool routing, authentication, pgvector, Databricks, AKS, and SSE streaming. Text-to-SQL market sizing across a **5B-person population**, reduced from hours to **~30 seconds**. Python release evaluations for retrieval, SQL, and citation quality. |
| [Cisco · Webex Cloud Platforms](https://www.webex.com/) | **Software Engineer I → II** · Aug 2022–Jul 2025 | Local-LLM log inference over **100K+ daily logs**, reducing incident resolution time **40%**. Orchestration for **48,000 nodes**. Led **5 engineers** on security automation, reducing analysis from **2 days to 15 minutes**; improved test validation quality from **62% to 95%**. |
| [Crio.Do](https://www.crio.do/) | **Backend Engineer Intern** · Feb–Jun 2022 | Java/Spring Boot reference systems, REST APIs, MongoDB, Redis, and automated assessment tests. |
| [IIT Guwahati](https://www.iitg.ac.in/) | **Research Intern, Applied ML** · Oct 2021–Apr 2022 | Sentinel-1 flood mapping on [Google Earth Engine](https://earthengine.google.com/); **92% classifier accuracy** across **150+ settlements**. |

## Education & teaching

- **[Columbia University](https://www.columbia.edu/)** — MS, Data Science and AI, **expected Jan 2027** · GPA **3.92/4**. Graduate TA for **COMS 6998: LLM Based Generative AI**, supporting coursework and evaluations for **100+ students**.
- **[IIT Guwahati](https://www.iitg.ac.in/)** — B.Tech, Engineering, minor in Mathematics · **2018–2022** · CGPA **8.63/10** · Institute Merit Scholar.

## Skills

**Core:** Python · Java · SQL · PyTorch · FastAPI · LangGraph · DuckDB · PostgreSQL · Kubernetes · AWS/Azure/GCP

<details>
<summary><strong>Full toolkit — AI, models, data, backend, and infrastructure</strong></summary>

| Area | Technologies & capabilities |
| --- | --- |
| Production AI | Text to SQL agents, agent evaluation and observability ([DeepEval](https://github.com/confident-ai/deepeval), tracing, latency and token tracking), LLM guardrails, RAG, tool calling, [MCP](https://modelcontextprotocol.io/), context engineering, multi agent orchestration ([LangGraph](https://www.langchain.com/langgraph), [AutoGen](https://microsoft.github.io/autogen/)), streaming agent UIs, local LLM serving ([Ollama](https://ollama.com/)), [Claude API](https://www.anthropic.com/api), [AWS Bedrock](https://aws.amazon.com/bedrock/) |
| Models and ML | [PyTorch](https://pytorch.org/), [HuggingFace](https://huggingface.co/), transformer pretraining, SFT, RLHF, LoRA, [Qwen](https://qwenlm.github.io/), [Sentence Transformers](https://sbert.net/), [scikit-learn](https://scikit-learn.org/), [XGBoost](https://xgboost.ai/), [pandas](https://pandas.pydata.org/), [NumPy](https://numpy.org/) |
| Data and DBs | SQL, query rewriting ([sqlglot](https://github.com/tobymao/sqlglot)), schema linking, [DuckDB](https://duckdb.org/) internals, [PostgreSQL](https://www.postgresql.org/) internals, [pgvector](https://github.com/pgvector/pgvector), vector databases, [Databricks](https://www.databricks.com/), [MongoDB](https://www.mongodb.com/), [Redis](https://redis.io/), [Kafka](https://kafka.apache.org/), [Airflow](https://airflow.apache.org/), async stream processing |
| Backend | [Python](https://www.python.org/), [Java](https://dev.java/), C++, C, [FastAPI](https://fastapi.tiangolo.com/), [Spring Boot](https://spring.io/projects/spring-boot), [Django](https://www.djangoproject.com/), [Celery](https://docs.celeryq.dev/), REST APIs, distributed systems, multithreading, low level design, design patterns, fault tolerant systems |
| Cloud and Ops | [Docker](https://www.docker.com/), [Kubernetes](https://kubernetes.io/) (AKS), [AWS](https://aws.amazon.com/), [Azure](https://azure.microsoft.com/), [GCP](https://cloud.google.com/), [Jenkins](https://www.jenkins.io/), [GitHub Actions](https://github.com/features/actions), [Ansible](https://www.ansible.com/), Linux, shell scripting, [AppDynamics](https://www.appdynamics.com/), [Splunk](https://www.splunk.com/), test automation ([JUnit](https://junit.org/), [Mockito](https://site.mockito.org/)) |

</details>

## More work

- **Agents & retrieval:** [Agentic AI projects](https://github.com/mayursk2000/AI_agents) · [Multilingual RAG, fine-tuning, quantization & ReAct notebooks](https://github.com/mayursk2000/LLM_based_Gen_AI)
- **ML & analysis:** [Applied Machine Learning](https://github.com/mayursk2000/Applied-Machine-Learning) · [Data analysis & visualization](https://github.com/mayursk2000/STAT-GR-5702_Columbia-Exploratory-Data-Analysis-and-Visualization)
- **Backend & engineering practice:** [Java URL shortener](https://github.com/mayursk2000/URL_SHORTENER) · [QEats](https://github.com/mayursk2000/mayursk2000-ME_QEATS_V2-) · [File storage & explorer](https://github.com/mayursk2000/File-Storage-and-Explorer) · [AI engineering patterns](https://github.com/mayursk2000/coding-practice-in-the-AI-era)

---

**For opportunities and collaborations:** [Email](mailto:mayur.kulkarni@columbia.edu) · [LinkedIn](https://www.linkedin.com/in/kulkarni-mayur) · [Full portfolio](https://mayursk2000.github.io/) · [All repositories](https://github.com/mayursk2000?tab=repositories)
