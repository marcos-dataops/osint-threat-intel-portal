# 🛡️ OSINT Threat Intel Pipeline — System Architecture & Design Showcase

[![Python 3.11+](https://img.shields.io/badge/Python-3.11+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Gemini AI](https://img.shields.io/badge/Gemini_AI-2.5_Flash-8E75C2?style=for-the-badge&logo=googlegemini&logoColor=white)](https://deepmind.google/technologies/gemini/)
[![SQLite](https://img.shields.io/badge/SQLite-Database-003B57?style=for-the-badge&logo=sqlite&logoColor=white)](https://sqlite.org/)
[![Streamlit](https://img.shields.io/badge/Streamlit-Web_UI-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)](https://streamlit.io/)

Welcome to the **OSINT Threat Intel Pipeline** architecture showcase repository. This repository acts as an executive **System Architecture and DataOps Blueprint Showcase** for a modern corporate cyber threat intelligence ingestion pipeline.

The pipeline is designed to automate the extraction of actionable intelligence from chaotic, unstructured sources—such as underground ransomware leak networks, forums, and real-time security feeds—transforming raw text into high-fidelity structured threat records.

---

## 📌 Architectural Blueprint (The Problem & The Solution)

* **The Problem**: Monitoring subterranean cybercriminal leak sites, forums, and security news feeds generates a massive, noisy stream of unstructured data. Traditional pattern matching (such as regular expressions) is brittle, unable to parse semantic context, and highly prone to false positives when filtering discussions, questions, or non-leak events.
* **The Solution**: An enterprise-grade **ETL (Extract, Transform, Load) DataOps architecture** leveraging a **Generative AI Semantic Transformation Layer**. Using **Gemini 2.5 Flash** as a real-time semantic processing engine, the system ingests raw messages, parses complex structures, validates entities under a strict English JSON schema, filters out noisy false positives, and loads clean threat metadata into an analytical database.

---

## 🏗️ Ingestion & Transformation Architecture

The system pipeline processes threat intelligence across four distinct engineering phases:

```mermaid
graph TD
    A[Raw Feeds: Ransomwatch JSON + Security RSS] -->|Extract| B(pipeline_runner.py)
    B -->|Transform: Semantic Extraction| C(processor.py - Gemini 2.5 Flash)
    C -->|False Positives / Noise| D[pipeline.log]
    C -->|Strict JSON Structuring| E[threats.db - SQLite]
    E -->|Interactive Portal UI| F[dashboard_web.py - Streamlit]
    E -->|Fast Console Monitor| G[dashboard_cli.py - CLI]
```

1. **Extract (Multi-Source Ingestion)**: Pulls real-time entries from ransomware group sites (Ransomwatch API) and leading InfoSec intelligence channels (RSS feeds from BleepingComputer & The Hacker News).
2. **Transform (LLM Semantic Engine)**: Connects directly with the **Gemini 2.5 Flash** API via a lightweight REST HTTP layer. It uses strict system instructions to map unstructured text into structured JSON. If an entry does not contain a valid security breach, it is automatically cataloged in `pipeline.log` as noise.
3. **Load (SQLite Persistence)**: Writes operational threat fields (Target Company, Exposed Data, Estimated Volume, Severity, Encryption Status, Authenticity Confidence, Ingestion Timestamp) into a persistent local SQLite repository (`threats.db`) with historical deduplication (Delta Load).
4. **View (Visual Dashboards)**:
   * **Executive Dashboard**: An interactive, full-width Streamlit portal styled with futuristic glassmorphism and modern Dark Cyber aesthetics.
   * **CLI Monitor**: A lightweight terminal utility designed with ANSI escape codes for quick console monitoring.

Note: The core source code for this pipeline is maintained in a private repository for security reasons. The deployment workflow below illustrates the internal execution process.
---

## 🖥️ Visual Ingest Demonstrations

### Executive Web Portal Interface (Streamlit)
*A premium Web UI designed with Dark Mode and glowing highlights, compiling global operational metrics, risk KPIs, and interactive threat records in English.*

![Executive Web Dashboard](web_panel_en.png)

### Terminal Monitor Dashboard (CLI)
*A high-contrast command-line utility styled with ANSI color codes (Cyan/Blue) for real-time local monitoring.*

![Terminal CLI Monitor](cli_monitor.png)

---

## 🔒 Ethical Disclaimer & Compliance

> [!IMPORTANT]
> **This architecture blueprint is published strictly for educational, defensive security research, and corporate Threat Intelligence showcase purposes.**
> The system operates solely on the ingestion of *publicly accessible metadata* related to security breaches. **It does not collect, process, or store Personally Identifiable Information (PII)** or exfiltrated private database records, limiting its analytical scope to cataloging incident occurrences. The use of this system design must comply with data protection regulations (such as LGPD, GDPR, and CCPA) and ethical security guidelines.

---

## ⚙️ Ingestion & Deployment Workflow

### 1. Ingestion Setup
Install the necessary pipeline dependencies in your python environment:
```bash
pip install streamlit pandas python-dotenv feedparser pillow
```

### 2. Environment Ingest (OpSec)
Create a local `.env` file containing your AI Studio credentials (secured by a pre-configured `.gitignore` file to prevent accidental publication of process credentials):
```env
GEMINI_API_KEY="YOUR_API_KEY_HERE"
```

### 3. Running the ETL Pipeline
Trigger the pipeline orchestrator to pull live data feeds, run semantic entity extraction, and populate the structured SQLite database:
```bash
python pipeline_runner.py
```
*This command runs a Delta Load process (skipping historical entries already registered in threats.db) and logs all noise/rate-limit events directly to `pipeline.log`.*

### 4. Booting the Dashboards
You can inspect the extracted threat intelligence using either interface:

* **To launch the Executive Web Portal (Streamlit)**:
  ```bash
  streamlit run dashboard_web.py
  ```
  *The portal will be hosted locally at [http://localhost:8501](http://localhost:8501).*

* **To launch the fast local Terminal Console (CLI)**:
  ```bash
  python dashboard_cli.py
  ```

---

## 🗂️ Architectural Showcase Components

```text
├── .env                # Local API credentials (Ignored by Git)
├── .gitignore          # Version control protection patterns (.env, threats.db, logs)
├── processor.py        # REST HTTP client for Gemini 2.5 Flash semantic extraction
├── pipeline_runner.py  # ETL Orchestrator (Multi-feed extraction, SQLite load, delta check)
├── dashboard_web.py    # Streamlit analytical portal in Cyber Dark theme (English UI)
├── dashboard_cli.py    # Lightweight Terminal dashboard styled with ANSI escape codes
├── threats.db          # SQLite Database populated by the ETL pipeline (Ignored by Git)
├── pipeline.log        # Text logs containing filtered noise & rate-limit events (Ignored by Git)
├── web_panel_en.png    # Executive web UI screenshot asset
├── cli_monitor.jpg     # CLI terminal dashboard screenshot asset
└── README.md           # Master documentation in English
```
