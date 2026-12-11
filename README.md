<div align="center">

# 🛡️ Cloud-Based Cybersecurity RAG Assistant

**Evidence-grounded SOC incident investigation combining Hybrid RAG, rule-based log correlation, PII redaction, and cloud-native Docker/Kubernetes deployment.**

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0.110+-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-18.2-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-5.1-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-Manifests-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![License](https://img.shields.io/badge/License-Not%20Specified-lightgrey?style=for-the-badge)

[Overview](#project-overview) • [Features](#key-features) • [Architecture](#system-architecture) • [Installation](#installation-and-setup) • [API Docs](#api-documentation) • [Configuration](#configuration)

</div>

---

## Table of Contents

- [Project Overview](#project-overview)
- [Key Features](#key-features)
- [Screenshots and Demo](#screenshots-and-demo)
- [Technology Stack](#technology-stack)
- [System Architecture](#system-architecture)
- [How It Works](#how-it-works)
- [Installation and Setup](#installation-and-setup)
- [Usage Guide](#usage-guide)
- [Project Structure](#project-structure)
- [API Documentation](#api-documentation)
- [Configuration](#configuration)
- [Future Improvements](#future-improvements)
- [Contributing](#contributing)
- [License](#license)
- [Author](#author)

---

## Project Overview

Modern Security Operations Centers (SOCs) process thousands of alerts daily. Traditional SIEM rules can flag threshold violations (such as repeated failed SSH logins), but analysts still have to manually correlate logs, verify whether an intrusion succeeded, check for privilege escalation, and map findings to frameworks like **MITRE ATT&CK** and **NIST SP 800-61**. Meanwhile, generic LLMs cannot inspect internal logs and frequently hallucinate attacker details.

**Cloud-Based Cybersecurity RAG Assistant** solves this by pairing a **rule-based correlation engine** with a **Hybrid Retrieval-Augmented Generation (RAG) pipeline**. It ingests raw security logs and reference playbooks, redacts sensitive PII/credentials, retrieves exact log lines and framework guidance, and produces source-cited threat investigations alongside a side-by-side comparison against ungrounded LLM output. It is built for SOC analysts, cybersecurity students, and cloud-native/AIOps academic demonstrations.

---

## Key Features

### 🔍 Ingestion, Parsing & Privacy
- **Multi-Format Log & Document Ingestion**: Supports syslog/auth logs, `.csv`, `.json`, and `.pdf` files, as well as cybersecurity knowledge-base documents (`logs` and `knowledge_base` categories).
- **Automated PII & Credential Masking**: Redacts sensitive credentials and PII during parsing in `backend/app/log_parser.py`.
- **Overlapping Text Chunking**: Splits documents using configurable `CHUNK_SIZE` (`400`) and `CHUNK_OVERLAP` (`80`).

### 🚨 Threat Detection & Hybrid RAG
- **Rules-Based Correlation Engine**: Detects brute-force authentication (default threshold: `5` failures in `120s`, escalating severity when followed by a successful login), `sudo` privilege escalation, command injection, and port scanning (`8` probes in `60s`).
- **Hybrid Vector + Lexical Retrieval**: Combines dense embeddings (`all-MiniLM-L6-v2` via `sentence-transformers` / `chromadb`) with BM25 lexical matching (`backend/app/vector_store.py`).
- **Pluggable LLM Reasoning**: Supports a built-in `local` expert reasoning mode as well as `gemini`, `openai`, and `ollama` providers (`backend/app/llm_service.py`).
- **Side-by-Side Grounding Comparison**: Compares evidence-cited RAG investigations against ungrounded responses (`GroundingCompare.jsx`).

### 🔐 Security, Evaluation & Cloud-Native Ops
- **JWT Authentication & RBAC**: Role-based access control supporting `analyst` and `admin` roles, plus a 1-click demo token endpoint for rapid evaluation.
- **Empirical Benchmark Suite**: Measures detection Precision, Recall, F1-Score, Retrieval MRR, Hit Rate @ 3, and citation faithfulness (`backend/app/evaluation.py`).
- **Containerization & CI/CD**: Includes `docker-compose.yml`, backend/frontend `Dockerfile`s, Kubernetes manifests (`k8s/`), and a GitHub Actions workflow (`.github/workflows/ci-cd.yml`).
- **Unified Python Fallback**: FastAPI automatically serves `frontend/dist/` when built, allowing full-stack execution without running a separate Node.js dev server.

---

## Screenshots and Demo

> No screenshots are currently committed to the repository. Capture and place UI screenshots in a `docs/screenshots/` directory to populate this table.

| View | Description | Status |
|---|---|---|
| **Incident Feed** | Rule-correlated threat radar and severity badges | *Placeholder* |
| **Investigation Chat** | RAG investigation terminal with retrieved evidence citations | *Placeholder* |
| **Grounding Compare** | Side-by-side comparison of Normal LLM vs. Cyber RAG | *Placeholder* |
| **Evaluation View** | Detection & retrieval benchmark metrics dashboard | *Placeholder* |

---

## Technology Stack

| Category | Technologies |
|---|---|
| **Languages** | Python 3.10+, JavaScript (ES Modules) |
| **Frontend** | React 18.2, Vite 5.1, Lucide React |
| **Backend** | FastAPI, Uvicorn, Pydantic / Pydantic Settings |
| **AI / Retrieval** | SentenceTransformers (`all-MiniLM-L6-v2`), ChromaDB, NumPy, scikit-learn, PyPDF |
| **Security & Auth** | `python-jose` (HS256 JWT), `passlib` (`bcrypt`), OAuth2 Password Flow |
| **Testing** | Pytest, HTTPX |
| **Infrastructure & CI/CD** | Docker, Docker Compose, Kubernetes (`Deployment`, `Service`, `ConfigMap`, `Ingress`), GitHub Actions |

---

## System Architecture

```mermaid
flowchart TD
    UI["React + Vite SOC Dashboard"] -->|REST + JWT Bearer| API["FastAPI Backend (main.py)"]

    subgraph Ingestion["Ingestion & Privacy"]
        Parser["Log & PDF Parser + PII Masker"]
        Chunker["Overlapping Text Chunker"]
    end

    subgraph Detection["Correlation & Storage"]
        Rules["Rules Correlation Engine"]
        VDB["ChromaDB + Hybrid Vector/BM25 Store"]
    end

    subgraph Reasoning["RAG & Evaluation"]
        RAG["RAG Investigation Engine"]
        LLM["LLM Service (Local / Gemini / OpenAI / Ollama)"]
        Eval["Evaluation & Benchmark Suite"]
    end

    API --> Parser --> Chunker
    Parser --> Rules
    Chunker --> VDB
    API --> RAG
    VDB --> RAG
    Rules --> RAG
    RAG --> LLM
    API --> Eval
```

**Component Communication**: The React frontend communicates with the FastAPI backend over `/api/v1/*` using JWT Bearer tokens. Uploaded logs and preloaded benchmark datasets are parsed, masked for PII, and routed both to the in-memory rules correlation engine and the persistent hybrid vector store (`backend/data/vector_db/`). During an investigation, the RAG engine retrieves top-$k$ evidence chunks and combines them with correlated incident alerts to generate cited responses.

---

## How It Works

1. **Startup & Preloading**: On launch, `main.py` checks `vector_store.get_stats()`. If empty, it auto-generates benchmark attack logs (`auth_bruteforce_incident.log`, `port_scan_reconnaissance.log`, `web_exploitation_attacks.csv`) and MITRE/NIST knowledge-base documents.
2. **Parsing & Redaction**: Incoming logs/PDFs are normalized into structured entries while regex rules mask sensitive credentials/PII.
3. **Rule Correlation**: `rules_engine.analyze()` scans parsed logs for brute-force bursts, subsequent successful logins, `sudo` privilege escalation, command injection, and port scans.
4. **Hybrid Retrieval**: `vector_store.search()` retrieves relevant log chunks and MITRE ATT&CK / NIST SP 800-61 guidance.
5. **Grounded Investigation**: `rag_engine.investigate()` builds a grounded prompt, invokes the configured LLM provider, and returns the threat analysis, MITRE mapping, exact source citations, and an ungrounded comparison.

---

## Installation and Setup

### Prerequisites
- **Python 3.10+**
- **Node.js 18+** *(optional if using the pre-built `frontend/dist/` served by FastAPI)*
- **Docker & Docker Compose** *(optional, for containerized deployment)*

### 1. Clone the Repository
```bash
git clone https://github.com/prasannapbhurke/Cybersecurity_RAG_Assistant.git
cd Cybersecurity_RAG_Assistant
```

### 2. Environment Configuration
No `.env` file is required for local demo mode (defaults in `backend/app/config.py` use `LLM_PROVIDER=local`). To customize settings or use external LLM providers, create `backend/.env`:
```env
JWT_SECRET=change-this-to-a-strong-secret
LLM_PROVIDER=local
# Optional external providers:
# GEMINI_API_KEY=your-key
# OPENAI_API_KEY=your-key
# OLLAMA_BASE_URL=http://localhost:11434
# OLLAMA_MODEL=llama3
```

### 3. Local Development

**One-Click Launchers:**
- **Windows**: Run `requirements.bat` once, then `run_demo.bat`
- **macOS / Linux**:
  ```bash
  chmod +x run_demo.sh run_demo.command
  ./run_demo.sh
  ```

**Manual Backend & Frontend:**
```bash
# Backend
cd backend
python -m pip install -r requirements.txt
python -m pytest tests -v
uvicorn app.main:app --host 127.0.0.1 --port 8000 --reload

# Frontend (in a separate terminal)
cd frontend
npm install
npm run dev
```

### 4. Docker Compose
```bash
docker-compose up --build
```
- Frontend: `http://localhost:80`
- Backend API & Swagger Docs: `http://localhost:8000/docs`

### 5. Build & Test Commands
```bash
# Run backend test suite
cd backend && python -m pytest tests -v

# Build production frontend bundle
cd frontend && npm run build
```

---

## Usage Guide

1. **Start the Application**: Launch via `run_demo.bat`, `./run_demo.sh`, manual `uvicorn` + `vite`, or `docker-compose up --build`.
2. **Authenticate**: Sign in via the UI (or fetch a 1-click demo token from `GET /api/v1/auth/demo-token?role=analyst`).
   - Demo accounts configured in `backend/app/auth.py`: `analyst` / `CyberSoc2026!` and `admin` / `AdminMaster2026!`.
3. **Inspect Correlated Incidents**: Open the **Incident Feed** tab to view rule-flagged alerts (e.g., `192.0.2.10` brute-force + privilege escalation).
4. **Upload Custom Logs**: Use **Log Uploader** to index `.log`, `.txt`, `.csv`, `.json`, or `.pdf` files into either `logs` or `knowledge_base`.
5. **Run RAG Investigation**: Ask questions in **Investigation Chat** (e.g., *"Investigate brute-force attempts from 192.0.2.10"*), inspect source citations, and compare against ungrounded LLM output in **Grounding Compare**.
6. **Run Benchmarks**: Open **Evaluation View** to execute `GET /api/v1/evaluation/benchmark` and inspect Precision, Recall, F1, and MRR metrics.

---

## Project Structure

```text
Cybersecurity_RAG_Assistant/
├── .github/workflows/
│   └── ci-cd.yml                  # GitHub Actions CI/CD workflow
├── backend/
│   ├── app/
│   │   ├── auth.py                # JWT authentication & RBAC roles
│   │   ├── config.py              # Pydantic settings & thresholds
│   │   ├── data_generator.py      # Benchmark attack logs & MITRE KB generator
│   │   ├── evaluation.py          # Detection & retrieval benchmark suite
│   │   ├── llm_service.py         # Local / Gemini / OpenAI / Ollama abstraction
│   │   ├── log_parser.py          # Syslog/CSV/JSON/PDF parser & PII masker
│   │   ├── main.py                # FastAPI app, endpoints & SPA static serving
│   │   ├── rag_engine.py          # Grounded RAG investigation orchestrator
│   │   ├── rules_engine.py        # Brute-force, sudo, injection & scan rules
│   │   └── vector_store.py        # ChromaDB + hybrid vector/BM25 store
│   ├── data/
│   │   ├── knowledge_base/        # MITRE ATT&CK & NIST SP 800-61 reference docs
│   │   ├── raw_logs/              # Sample auth, port-scan & web attack logs
│   │   └── vector_db/             # Persisted vector index
│   ├── tests/
│   │   ├── test_api.py            # FastAPI integration tests
│   │   └── test_rules.py          # Detection rules unit tests
│   ├── Dockerfile
│   └── requirements.txt
├── frontend/
│   ├── src/
│   │   ├── components/            # Navbar, IncidentFeed, InvestigationChat, etc.
│   │   ├── App.jsx
│   │   ├── index.css
│   │   ├── main.jsx
│   │   └── mockData.js
│   ├── Dockerfile
│   ├── index.html
│   ├── package.json
│   └── vite.config.js
├── k8s/
│   ├── configmap.yaml
│   ├── deployment.yaml
│   ├── ingress.yaml
│   └── service.yaml
├── docker-compose.yml
├── requirements.bat
├── run_demo.bat
├── run_demo.command
└── run_demo.sh
```

---

## API Documentation

Interactive Swagger documentation is available at `http://localhost:8000/docs` when the backend is running.

| Method | Endpoint | Purpose | Auth Required |
|---|---|---|---|
| `POST` | `/api/v1/auth/login` | OAuth2 password login returning JWT token | No |
| `GET` | `/api/v1/auth/demo-token` | Generate 1-click demo JWT (`analyst` or `admin`) | No |
| `GET` | `/api/v1/auth/me` | Return current authenticated user profile | Yes |
| `POST` | `/api/v1/logs/upload` | Upload and index logs or knowledge-base files | Yes |
| `POST` | `/api/v1/logs/preload-benchmarks` | Preload benchmark attack logs & MITRE KB | Yes |
| `GET` | `/api/v1/logs/all` | List parsed logs with optional `severity` & `limit` | Yes |
| `GET` | `/api/v1/incidents/analyze` | Run correlation rules across ingested logs | Yes |
| `POST` | `/api/v1/investigate` | Run grounded RAG incident investigation | Yes |
| `GET` | `/api/v1/vector-store/stats` | Get indexed chunk/document statistics | Yes |
| `GET` | `/api/v1/vector-store/search` | Search vector store (`query`, `top_k`, `category`) | Yes |
| `GET` | `/api/v1/evaluation/benchmark` | Run Precision/Recall/F1/MRR evaluation suite | Yes |
| `GET` | `/health` | Service health check (used by Docker/K8s probes) | No |
| `GET` | `/api/v1/system/status` | System status, environment & cloud-readiness info | No |

---

## Configuration

Environment variables read by `backend/app/config.py` and `docker-compose.yml`:

| Variable | Default | Description |
|---|---|---|
| `JWT_SECRET` | *(dev fallback in `config.py`)* | Secret key for signing HS256 JWT tokens (override in production) |
| `EMBEDDING_MODEL` | `all-MiniLM-L6-v2` | SentenceTransformers model name for dense embeddings |
| `LLM_PROVIDER` | `local` | Reasoning backend: `local`, `gemini`, `openai`, or `ollama` |
| `GEMINI_API_KEY` | `""` | API key when `LLM_PROVIDER=gemini` |
| `OPENAI_API_KEY` | `""` | API key when `LLM_PROVIDER=openai` |
| `OLLAMA_BASE_URL` | `http://localhost:11434` | Ollama server URL when `LLM_PROVIDER=ollama` |
| `OLLAMA_MODEL` | `llama3` | Ollama model name |
| `ENVIRONMENT` | `cloud-docker` | Runtime environment label reported by `/api/v1/system/status` |

---

## Future Improvements

- Add persistent database storage (e.g., PostgreSQL) for user accounts and incident history instead of in-memory/file-based state.
- Add real-time log streaming connectors (Syslog UDP/TCP, CloudWatch, or Fluent Bit).
- Expand unit and end-to-end test coverage for `rag_engine.py`, `vector_store.py`, and frontend components.
- Add actual UI screenshots to `docs/screenshots/` and link them in [Screenshots and Demo](#screenshots-and-demo).

---

## Contributing

1. Fork the repository and create a feature branch:
   ```bash
   git checkout -b feature/your-feature-name
   ```
2. Make your changes and run the backend test suite (`cd backend && python -m pytest tests -v`).
3. Commit your changes with a clear message and open a Pull Request.

---

## License

No license file (`LICENSE`) is currently included in this repository. All rights reserved by the author unless a license is added.

---

## Author

**Prasanna Bhurke**  
- GitHub: [@prasannapbhurke](https://github.com/prasannapbhurke)  
- Email: prasannapbhurke@gmail.com
