# 👋 Hi, I'm Felipe Castro
**Senior Data Engineer** · Microsoft Fabric & Azure · Lakehouses, real-time streaming and data governance as code

I build medallion lakehouses and real-time streaming pipelines on Microsoft Fabric, deployed as code (Terraform + GitHub Actions, dev → test → prod) and governed with Microsoft Purview and Unity Catalog. 8+ years in data engineering, currently at EPAM Systems.

**Focus:** lakehouse architecture · streaming · CI/CD and IaC for data platforms · data governance and data mesh

[![LinkedIn](https://img.shields.io/badge/LinkedIn-felipecastro--data-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/felipecastro-data/) [![DP-700](https://img.shields.io/badge/DP--700-Fabric%20Data%20Engineer-0078D4?style=flat&logo=microsoft&logoColor=white)](https://learn.microsoft.com/api/credentials/share/en-us/FelipeCastro-8026/96572499DF943EBC?sharingId=13D660F56C1DFFA3) [![DP-600](https://img.shields.io/badge/DP--600-Fabric%20Analytics%20Engineer-0078D4?style=flat&logo=microsoft&logoColor=white)](https://learn.microsoft.com/api/credentials/share/en-us/FelipeCastro-8026/6C5A2F5A8A5864FC?sharingId=13D660F56C1DFFA3) [![PL-300](https://img.shields.io/badge/PL--300-Power%20BI%20Data%20Analyst-0078D4?style=flat&logo=microsoft&logoColor=white)](https://learn.microsoft.com/api/credentials/share/en-us/FelipeCastro-8026/F853AABE365874B3?sharingId=13D660F56C1DFFA3)

🛠️ **Top Tech:** Microsoft Fabric | Eventhouse (KQL) | Spark Structured Streaming | PySpark | Delta Lake | Databricks | Unity Catalog | Microsoft Purview | Terraform | GitHub Actions | Python | SQL

---

## 📌 Featured Projects
*Selected work showcasing end-to-end data engineering and AI-ready architectures.*

### 🧱 Microsoft Fabric & Data Engineering

* **[Fabric Real-Time Bike Availability](https://github.com/felipecastro-data/fabric-real-time-bike-availability)** **Tech:** Microsoft Fabric, Eventstream, Eventhouse (KQL), Activator, Spark Structured Streaming, Delta Lake, Terraform, GitHub Actions.
  **Impact:** Built a real-time platform that shows Chicago bike-share operations which of 2,079 stations are about to run empty, minutes ahead: a live feed streamed through Eventstream into Eventhouse (p95 2.2 s from poll to query) and Delta, with CDC/SCD2 station history and Activator email alerts. Ran 24/7 for 7 days in prod (19.2M events, 0 % dead-letter, about half of an F64 trial capacity), promoted dev → test → prod by GitHub Actions with OIDC and an approval gate, and guarded by 53 unit tests and a daily data-quality gate.

* **[Fabric Medallion CI/CD with Terraform](https://github.com/felipecastro-data/fabric-medallion-cicd-terraform)** **Tech:** Microsoft Fabric, Terraform, GitHub Actions, Deployment Pipelines, PySpark, Delta Lake.
  **Impact:** Built a production-grade Medallion lakehouse (12 months of Chicago bike trips + weather: 6.17M raw → 6.01M valid trips) provisioned with Terraform and promoted dev → test → prod by GitHub Actions with OIDC (no secrets) and an approval gate, guarded by 142 unit tests and a 58-check data-quality gate that blocks bad releases.

### 🏛️ Data Architecture & Data Governance

* **[Lakehouse Governance as Code](https://github.com/felipecastro-data/lakehouse-governance-as-code)** **Tech:** Databricks, Unity Catalog, Python, Databricks Asset Bundles, GitHub Actions, Delta Lake, AI/BI Dashboards.
  **Impact:** Declared Unity Catalog governance as code: YAML policy rendered by a Python engine into idempotent SQL and promoted dev → test → prod by GitHub Actions with a service principal and an approval gate, enforcing ABAC masking of PII, failing the pipeline on grant drift, honoring GDPR right-to-erasure, and publishing an auditor scorecard (100% owned, classified and PII-masked, 0 drift; all 11 tasks green at 1.03M customers / 10.05M orders in 11m 30s) guarded by 95 unit and consistency tests.

* **[Fabric Data Mesh with Purview Governance](https://github.com/felipecastro-data/fabric-domain-architecture-purview-governance)** **Tech:** Microsoft Fabric, Microsoft Purview, OneLake, Terraform, Microsoft Entra ID, GitHub Actions, Python.
  **Impact:** Designed a 3-domain data mesh on Fabric as code: producer and consumer domains publish data products through 12 OneLake shortcuts (485 MB served in place, 0 bytes copied), with least-privilege OneLake security roles enforced at every hop, plus Purview sensitivity labels, endorsement, tags and lineage. Two Terraform stacks deploy through GitHub Actions with OIDC and an approval gate, and a daily compliance check fails on any drift between the tenant and the code.

### 🤖 AI & Multi-Agent Systems

* **[Medallion Data Dictionary RAG](https://github.com/felipecastro-data/medallion-data-dictionary-rag-system)** **Tech:** Python, Databricks SQL, MCP, Anthropic API, Voyage AI, ChromaDB, Streamlit.
**Impact:** Built a RAG chatbot that auto-generates and answers questions about a data dictionary over a 38.2M-row Databricks Medallion lakehouse (public TPC-H), using a Claude-powered subagent to draft column descriptions behind human approval and Voyage AI/ChromaDB retrieval: the expected column ranks first for 22 of 26 evaluation questions (85%) and in the top 5 for all 26, with a median answer in 1.86 s at $0.0012 per question.

* **[Self-Healing Data Pipeline](https://github.com/felipecastro-data/self-healing-databricks-pipeline-multi-agent)** **Tech:** Claude Code, MCP, Databricks, PySpark, Python.
**Impact:** Built a diagnostic multi-agent system for failed Databricks PySpark jobs over 7.5M TPC-H orders, chaining log-parser → classifier → patch-proposer subagents to classify each failure and propose a templated fix, with every patch gated behind human approval: 5 of 6 injected failures fixed and verified by a re-run, median diagnosis 46 s, and the full evidence trail served as Delta tables and an AI/BI dashboard.

---

## 📜 Certifications

- 🏅 **[DP-700: Microsoft Certified: Fabric Data Engineer Associate](https://learn.microsoft.com/api/credentials/share/en-us/FelipeCastro-8026/96572499DF943EBC?sharingId=13D660F56C1DFFA3)**
- 🏅 **[DP-600: Microsoft Certified: Fabric Analytics Engineer Associate](https://learn.microsoft.com/api/credentials/share/en-us/FelipeCastro-8026/6C5A2F5A8A5864FC?sharingId=13D660F56C1DFFA3)**
- 🏅 **[PL-300: Microsoft Certified: Power BI Data Analyst Associate](https://learn.microsoft.com/api/credentials/share/en-us/FelipeCastro-8026/F853AABE365874B3?sharingId=13D660F56C1DFFA3)**
