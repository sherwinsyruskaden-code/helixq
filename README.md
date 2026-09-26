# 🧬 HelixQ: Enterprise Biotech Platform for AI Drug Screening & Quantum Optimization

[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.115-009688?style=for-the-badge&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com)
[![React](https://img.shields.io/badge/React-18.3-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.5-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org)
[![PyTorch](https://img.shields.io/badge/PyTorch-2.4-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)](https://pytorch.org)
[![RDKit](https://img.shields.io/badge/RDKit-2024.03-blue?style=for-the-badge)](https://www.rdkit.org)
[![D-Wave Ocean](https://img.shields.io/badge/D--Wave-Ocean_SDK-000000?style=for-the-badge)](https://www.dwavesys.com)
[![Docker](https://img.shields.io/badge/Docker-Enabled-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com)

HelixQ is a next-generation biotech SaaS platform designed to accelerate early-stage drug discovery. By unifying deep learning transformer embeddings (**ESM-2**), cheminformatics (**RDKit**), and quantum-inspired Quadratic Unconstrained Binary Optimization (**QUBO** via D-Wave Ocean SDK), HelixQ drastically reduces the time and cost required to identify, score, and optimize small-molecule drug candidates.

---

## 🌟 Key Features

- **🧬 Target Protein Sequence Intelligence**:
  - Direct REST integration with **UniProt API** for target fetching (e.g., EGFR `P00533`).
  - Automated physicochemical profile analysis (molecular weight, isoelectric point $pI$, hydrophobic/polar/acidic/basic percentages).
  - FASTA sequence validation and length calculation.

- **🧪 Cheminformatics & Chemical Space Filtering**:
  - **RDKit** integration for SMILES structure canonicalization, 2D structure verification, and Tanimoto similarity distance calculation.
  - Automatic evaluation of **Lipinski's Rule of 5** (MW $\le$ 500 Da, LogP $\le$ 5, HBD $\le$ 5, HBA $\le$ 10).
  - Direct import from the **ChEMBL REST API** for target bioactivity datasets.

- **⚡ AI Binding Affinity ($pKd$) Prediction**:
  - Cross-attention deep neural network predicting drug-target binding affinity ($pKd$) and interaction probability.
  - Explainable AI (XAI) feature heatmaps highlighting structural contact points.

- **⚛️ Quantum Combinatorial Candidate Optimization**:
  - Solves multi-objective portfolio selection using **D-Wave Ocean SDK** Simulated Annealing.
  - Formulates a QUBO matrix balancing high binding affinity ($pKd$), Lipinski compliance, and structural diversity penalties (reducing chemical redundancy).
  - Real-time energy convergence metrics and score comparisons.

- **🔬 Human-in-the-Loop Scientist Validation**:
  - Interactive validation drawer allowing lead scientists to record expert sign-offs (`APPROVED`, `REJECTED`, `NEEDS_FURTHER_VALIDATION`).
  - Experimental validation notes and confidence scoring.

- **📊 3D Molecular Visualization & Multi-Format Reporting**:
  - Interactive **Three.js WebGL canvas** for real-time 3D rendering of molecular geometries.
  - Automated assembly of publication-grade **PDF manuscripts**, raw **CSV datasets**, and **JSON payloads**.

---

## 🏗️ Architecture Overview

```mermaid
graph TD
    User["Researcher / Bio-Lab User"] -->|HTTPS / WSS| Frontend["React 18 SPA (Vite + TS + Tailwind)"]
    Frontend -->|REST API + Bearer JWT| Gateway["FastAPI Microservice Gateway"]
    Gateway -->|Async ORM| DB[("PostgreSQL Database")]
    Gateway -->|Sequence Embeddings| ESM["ESM-2 Transformer ML Engine"]
    Gateway -->|Morgan Fingerprints| RDKit["RDKit Cheminformatics Engine"]
    Gateway -->|QUBO Annealing| DWave["D-Wave Ocean SDK Quantum Sampler"]
    Gateway -->|External REST| UniProt["UniProt REST API"]
    Gateway -->|External REST| ChEMBL["ChEMBL REST API"]
```

---

## 🛠️ Technology Stack

| Component | Technology | Version | Description |
| :--- | :--- | :--- | :--- |
| **Frontend Framework** | React | `18.3` | Single-Page Application with TypeScript |
| **Build Tool & Bundler** | Vite | `5.4` | Fast HMR dev server & production bundler |
| **Styling & UI** | Tailwind CSS / Framer Motion | `3.4` / `11.5` | Modern dark glassmorphism design system & micro-animations |
| **3D Molecular Rendering** | Three.js | `0.168` | WebGL canvas interactive molecule viewer |
| **Data Visualization** | Recharts | `2.12` | Telemetry plots, energy convergence charts & histograms |
| **Backend Framework** | FastAPI | `0.115` | High-performance Python async web framework |
| **Database & ORM** | PostgreSQL & SQLAlchemy | `15+` / `2.0` | Relational persistence with async I/O engine |
| **Cheminformatics** | RDKit | `2024.03+` | Chemical structure calculation, fingerprints & similarity |
| **Machine Learning** | PyTorch / ESM-2 | `2.4+` | Protein sequence embeddings & binding affinity regression |
| **Quantum Engine** | D-Wave Ocean SDK | `6.0+` | QUBO matrix formulation & Simulated Annealing sampler |
| **Containerization** | Docker & Docker Compose | `latest` | Multi-container orchestration for backend and frontend |

---

## 📁 Repository Structure

```
helixq/
├── backend/
│   ├── app/
│   │   ├── main.py                  # FastAPI app entry point & middleware setup
│   │   ├── bootstrap.py             # Initial database seed script
│   │   ├── database/                # SQLAlchemy async engine & Base class
│   │   ├── models/                  # 12 PostgreSQL database ORM schemas
│   │   ├── routers/                 # FastAPI REST endpoint routes
│   │   ├── schemas/                 # Pydantic validation schemas
│   │   └── services/                # Business, ML, Quantum & Cheminformatics services
│   │       ├── chemical_service.py  # RDKit SMILES & Tanimoto calculations
│   │       ├── ml_service.py        # PyTorch / ESM-2 binding predictions
│   │       ├── quantum_service.py   # D-Wave QUBO matrix formulation & sampler
│   │       ├── report_service.py    # Publication PDF & CSV report assembly
│   │       └── uniprot_service.py   # UniProt REST integration
│   ├── requirements.txt             # Python dependencies
│   └── test_helixq_end_to_end.py    # PyTest end-to-end integration test suite
├── frontend/
│   ├── src/
│   │   ├── api/                     # Axios API clients
│   │   ├── components/              # UI components (analytics, quantum, landing, 3D viewer)
│   │   ├── contexts/                # React Contexts (Auth, Theme, Session)
│   │   ├── pages/                   # Application views (Dashboard, Analytics, Quantum, Reports)
│   │   └── types/                   # TypeScript domain declarations
│   ├── package.json                 # Frontend dependencies & scripts
│   └── vite.config.ts               # Vite bundler configuration
├── docker/                          # Dockerfiles for frontend & backend
├── docker-compose.yml               # Production container orchestration
└── HELIXQ_ARCHITECTURE_AUDIT.md     # Detailed architecture specification
```

---

## ⚡ Quick Start Guide

### Prerequisites

- **Python**: 3.10 or higher
- **Node.js**: 18.0 or higher
- **PostgreSQL**: 15+ (or Docker)

---

### Option A: Running via Docker Compose (Recommended)

1. **Clone the repository**:
   ```bash
   git clone https://github.com/sriram-s-eec/HelixQ.git
   cd HelixQ
   ```

2. **Launch with Docker Compose**:
   ```bash
   docker-compose up --build
   ```

3. **Access the Application**:
   - **Frontend UI**: [http://localhost:5173](http://localhost:5173)
   - **Backend API Docs**: [http://localhost:8000/docs](http://localhost:8000/docs)

---

### Option B: Local Manual Setup

#### 1. Backend Setup

```bash
# Navigate to backend directory
cd backend

# Create virtual environment
python -m venv venv
# Activate virtual environment:
# On Windows:
venv\Scripts\activate
# On Linux/macOS:
# source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Run database migrations / initialization
python -m app.bootstrap

# Start FastAPI server
uvicorn app.main:app --reload --port 8000
```

#### 2. Frontend Setup

```bash
# Navigate to frontend directory
cd frontend

# Install dependencies
npm install

# Start development server
npm run dev
```

Open [http://localhost:5173](http://localhost:5173) in your browser.

---

## 🧪 Testing

HelixQ includes an end-to-end integration test suite covering all API endpoints, database operations, and service engines.

Run the test suite using `pytest`:

```bash
cd backend
pytest test_helixq_end_to_end.py -v
```

---

## 📡 API Surface Summary

| Endpoint | Method | Description |
| :--- | :--- | :--- |
| `/api/v1/auth/register` | `POST` | Register researcher account |
| `/api/v1/auth/login` | `POST` | Authenticate & issue JWT bearer token |
| `/api/v1/protein/search` | `POST` | Fetch sequence & properties from UniProt API |
| `/api/v1/dataset/import/chembl` | `POST` | Fetch target bioactivity dataset from ChEMBL API |
| `/api/v1/prediction/batch` | `POST` | Compute deep learning DTI binding predictions |
| `/api/v1/quantum/optimize` | `POST` | Run D-Wave QUBO simulated annealing optimization |
| `/api/v1/validation/submit` | `POST` | Record expert sign-off decision & notes |
| `/api/v1/report/generate` | `POST` | Assemble scientific report manuscript |
| `/api/v1/export/pdf/{id}` | `GET` | Stream generated PDF manuscript report |
| `/api/v1/export/csv/{id}` | `GET` | Stream candidate dataset as CSV export |

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
