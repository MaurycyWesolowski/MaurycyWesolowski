# Maurycy Wesołowski

M.Sc. student in Electronic Mechatronic Systems at Wrocław University of Science and Technology (PWr).  
Working with Python, applied ML/AI, automation, and embedded electronics.

- LinkedIn: [linkedin.com/in/maurycy-wesołowski](https://www.linkedin.com/in/maurycy-weso%C5%82owski-4922aa364/)
- Email: xmajeek@gmail.com

---

## Projects

Most of my main projects live in private repos (active personal tools / live pipelines). Short overview of what I actually build:

### Real-time ingestion & vision scoring pipeline (VPS)
Runs continuously on a 1 vCPU / 1 GB RAM Linux VPS. Pulls e-commerce catalog data asynchronously, filters noise, and scores multi-angle product images in real time.

```mermaid
flowchart LR
    A[Async API Ingestion] --> B[Proxy & Session State Machine]
    B --> C[INT8 ONNX Vision Scoring]
    C --> D[Discord Alerts & Feedback]
    D -->|SGD online update| C
```

- Quantized Vision Transformer running on **ONNX Runtime (INT8)**, trained on ~22k real-world images.
- Lightweight `scikit-learn` classifiers evaluated with **5-fold StratifiedGroupKFold** (grouped by listing to avoid leakage), negative-prototype OOD filtering, and cosine similarity matching.
- Online updates via **SGD** triggered directly from Discord feedback buttons.
- `asyncio` worker pool with an in-memory proxy state machine (sliding-window error tracking, session/OAuth refresh, backoff).

`Python` `asyncio` `ONNX Runtime` `scikit-learn` `NumPy` `REST API` `Discord.py` `Linux`

---

### Multi-platform e-commerce automation (Crosslister)
Local full-stack tool for syncing and managing listings across multiple marketplaces.

- **Backend:** FastAPI + SQLite (WAL mode) + APScheduler task queue with per-platform locks (parallel across platforms, strict FIFO within each).
- **Automation:** Replaced slow Playwright DOM clicking (10-15s) with direct session-authenticated API calls (~50-600 ms), keeping Playwright as fallback.
- **AI workflow:** `n8n` pipeline sending product photos to Vision LLMs to extract attributes and generate structured JSON.
- **Frontend:** React 18 + Tailwind dashboard for inventory and queue status.

`Python` `FastAPI` `SQLite` `React` `Playwright` `n8n` `Vision LLMs`

---

### Hardware & university work
- **SemiQA (Internship):** Mixed-signal schematics and PCB layouts in KiCad for a low-current measurement device, component selection, BOM.
- **Hack a Signal (Distinction):** STM32 assistive cane prototype built in C/C++ during a 24h hackathon.
- **NaMi Science Club (PWr):** Semiconductor device simulations in Ansys Lumerical CHARGE (HackerFAB collaboration).
