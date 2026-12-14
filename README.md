### Hi, I'm Jash Rana 👋

**Forward Deployed AI Engineer & Agentic Systems Builder**  
MSc in Computer Science – Artificial Intelligence (1:1 Honours, University of Galway) • B.E. IT (Mumbai University)

I architect **production multi-agent systems, deterministic verification pipelines, and forward-deployed AI platforms** that turn high-stakes enterprise data into auditable decisions.

---

### 🌟 Featured Projects

#### 1. [`agentic-truth-reconciler`](https://github.com/jashrana/agentic-truth-reconciler) — *Multi-Agent Financial Reconciliation & Divergence Engine* *(In Active Full-Run Benchmarking)*
An auditable multi-agent reconciliation engine evaluated on [`PatronusAI/financebench`](https://huggingface.co/datasets/PatronusAI/financebench) across SEC 10-K filings, designed to eliminate numerical hallucination and silent extraction errors in high-stakes document QA.
* **Parallel Subagent Orchestration:** Dispatches isolated worker subagents with strict scratch-file/merge state discipline to prevent race conditions and context pollution.
* **Deterministic Verification Guardrails:** Programmatic unit normalization (`kg`/`kgph` → `MWh`/`kWh`, scale multipliers) and deterministic formula/AST evaluation rather than relying on LLM arithmetic.
* **Divergence Classification & HITL:** Separates true factual conflicts from model-silence and schema mapping gaps, backed by a FastAPI service, embedded vector/hybrid retrieval index, SQLite HITL audit queue, and Streamlit + Plotly trace diagnostics.

#### 2. [`Radiology-Image-Classification-COVID-19`]([https://github.com/jashrana](https://github.com/jashrana/ChestXRayCovid19Detection_CNN_ViT_XAI)) — *Explainable Deep Learning for Chest X-Ray Triage (98% F1-Score)* 
Multi-class clinical decision-support system for early detection of COVID-19 pneumonia, viral/bacterial pneumonia, and healthy lungs from Chest X-ray imaging—built with model interpretability at the core so clinicians can audit every prediction.
* **Model Benchmarking & Optimization:** Evaluated and compared **CNN**, hybrid **CNN-SVM**, and **Vision Transformer (ViT)** architectures across PyTorch and TensorFlow/Keras, achieving a **98% F1-score** on pixel-based multi-class classification.
* **Explainable AI (XAI) & Auditability:** Integrated **Grad-CAM** and **LIME** pixel-attribution overlays to highlight pathological lung regions and validate that model decisions align with clinical markers rather than dataset artifacts.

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
| **Deep Learning & Explainability** | PyTorch, TensorFlow/Keras, Vision Transformers (ViT), CNNs, OpenCV, Grad-CAM, LIME, Scikit-learn |
| **Data, Retrieval & Observability** | Pandas, NumPy, SciPy, BM25 / Dense / Hybrid Retrieval, Streamlit, Plotly, Power BI, PLEXOS API |

---

### 📫 Connect

* **LinkedIn:** [linkedin.com/in/jashrana](https://www.linkedin.com/in/jashrana)
* **Email:** [jashrana4@gmail.com](mailto:jashrana4@gmail.com)
* **Open to:** Forward Deployed AI Engineer (FDE), Agentic AI Engineer, Applied GenAI / LLM Engineer, and Decision/Applied Data Scientist roles across **Bengaluru, Mumbai, Pune, Hyderabad, Dubai/UAE, Singapore, and Remote**.
