### Hi, I'm Jash Rana 👋

**Forward Deployed AI Engineer & Agentic Systems Builder**  
MSc in Computer Science – Artificial Intelligence (1:1 Honours, University of Galway) • B.E. IT (Mumbai University)

I architect **production multi-agent systems, deterministic verification pipelines, and forward-deployed AI platforms** that turn high-stakes enterprise data into auditable decisions.

---

### 🔭 Featured Build: [`agentic-truth-reconciler`](https://github.com/jashrana/agentic-truth-reconciler)

An auditable **multi-agent financial reconciliation and divergence-classification engine** benchmarked on [`PatronusAI/financebench`](https://huggingface.co/datasets/PatronusAI/financebench) across SEC 10-K filings—engineered to eliminate numerical hallucination and silent extraction errors in complex document QA.

* **Parallel Subagent Orchestration:** Dispatches isolated worker subagents with strict scratch-file/merge state discipline to prevent race conditions and context pollution.
* **Deterministic Verification Guardrails:** Programmatic unit normalization (`kg`/`kgph` → `MWh`/`kWh`, scale multipliers) and deterministic formula/AST evaluation rather than relying on LLM arithmetic.
* **Divergence Classification Taxonomy:** Separates true factual conflicts from model-silence, retrieval misses, and schema mapping gaps.
* **Human-in-the-Loop (HITL) & Observability:** FastAPI backend, embedded vector/hybrid retrieval index, SQLite HITL audit review queue, and real-time Streamlit + Plotly trace diagnostics.

---

### 🏗️ Production Engineering Highlights

* **Autonomous Multi-Agent Sourcing (TeraJoule Energy):** Architected a parallel subagent extraction pipeline across **46+ institutional sources**, achieving **99.3% target-scope resolution** with collision-free concurrency isolation.
* **Enterprise Data Reconciliation:** Built a cross-source verification engine comparing verified ground-truth institutional documents against **3 external forecasting datasets** via reproducible divergence classification.
* **Simulation & HITL Automation:** Engineered a **Python + PLEXOS API** energy-modeling pipeline (**95% manual design time reduction**) orchestrated by distributed **n8n HITL workflows** (**90% oversight reduction**) and EC2-hosted geospatial dashboards.
* **Commercial ML & Low-Latency Data Platforms (CeADAR Ireland | UCD):** Led cohort-based pricing optimization for a Series A travel-tech client (**+7% average booking value**), revamped a 150+ user analytics platform (**95% maintenance reduction**), and cut BI warehouse query load times from **7s → 3s**.

---

### 🛠️ Technical Stack

| Layer | Technologies |
| :--- | :--- |
| **Agentic & LLM Systems** | Multi-Agent Orchestration, Parallel Subagent Dispatch, Tool Calling / MCP, Hybrid RAG, Vector Search, Deterministic Guardrails, LLM Evals, HITL Queues |
| **Backend & Infrastructure** | Python (`AsyncIO`, `Pydantic`), FastAPI, REST APIs, Docker, AWS (`EC2`, `S3`, `Redshift`, `Glue`, `SageMaker`), PostgreSQL, SQLite, n8n, Linux |
| **ML, Retrieval & Observability** | PyTorch, Scikit-learn, Pandas, NumPy, SciPy, BM25 / Dense / Hybrid Retrieval, Streamlit, Plotly, Power BI, PLEXOS API |

---

### 📫 Connect & Collaborate

* **LinkedIn:** [linkedin.com/in/jashrana](https://www.linkedin.com/in/jashrana)
* **Email:** [jashrana4@gmail.com](mailto:jashrana4@gmail.com)
* **Open to:** Forward Deployed AI Engineer (FDE), Agentic AI Engineer, Applied GenAI / LLM Engineer, and Decision/Applied Data Scientist roles across **Bengaluru, Mumbai, Pune, Hyderabad, Dubai/UAE, Singapore, and Remote**.
