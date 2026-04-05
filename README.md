<p align="center">
  <img src="docs/architecture.png" alt="Orchestrix Platform Architecture" width="800"/>
</p>

<h1 align="center">Orchestrix Platform</h1>

<p align="center">
  <b>Distributed systems platform — execution, observability, AI analysis, and infrastructure</b>
</p>

<p align="center">
  <img src="https://img.shields.io/github/stars/Yogevso/Orchestrix-Platform?label=Platform&style=social" alt="Platform Stars"/>
  <img src="https://img.shields.io/github/stars/Yogevso/orchestrix-proxy?label=Proxy&style=social" alt="Proxy Stars"/>
  <img src="https://img.shields.io/github/stars/Yogevso/Orchestrix-Engine?label=Engine&style=social" alt="Engine Stars"/>
  <img src="https://img.shields.io/github/stars/Yogevso/orchestrix-ai?label=AI&style=social" alt="AI Stars"/>
  <img src="https://img.shields.io/github/stars/Yogevso/system-insights-api?label=Insights&style=social" alt="Insights Stars"/>
  <img src="https://img.shields.io/github/stars/Yogevso/orchestrix-console?label=Console&style=social" alt="Console Stars"/>
  <img src="https://img.shields.io/github/stars/Yogevso/identity-access-service?label=IAM&style=social" alt="IAM Stars"/>
</p>

---

## Why Orchestrix?

Modern systems are distributed, failure-prone, and hard to debug.

Orchestrix was built to understand how execution, observability, AI analysis, and infrastructure layers interact in real systems — from a low-level C reverse proxy, through workflow engines and telemetry backends, to a React operations console and AI-driven incident analysis.

This isn't a collection of demos. It's one platform, six services, built to work together.

---

## 🧩 Core Platform

| Layer | Service | What it does |
|-------|---------|-------------|
| **Edge** | [Orchestrix Proxy](https://github.com/Yogevso/orchestrix-proxy) | Layer 7 reverse proxy — routing, load balancing, circuit breaking, rate limiting (C) |
| **Execution** | [Orchestrix Engine](https://github.com/Yogevso/Orchestrix-Engine) | Async job & DAG workflow engine — scheduling, retries, worker coordination (Python, FastAPI) |
| **Observability** | [System Insights API](https://github.com/Yogevso/system-insights-api) | Telemetry backend — metrics collection, storage, real-time ingestion (FastAPI, PostgreSQL) |
| **Intelligence** | [Orchestrix AI](https://github.com/Yogevso/orchestrix-ai) | AI reasoning engine — incident classification, root cause analysis, anomaly detection (Python, LLM) |
| **Control** | [Orchestrix Console](https://github.com/Yogevso/orchestrix-console) | Operations dashboard — workflows, telemetry, incident debugging (React, TypeScript) |
| **Security** | [Identity Access Service](https://github.com/Yogevso/identity-access-service) | Shared IAM — JWT auth, RBAC, tenant isolation, audit logging (FastAPI) |

---

## 🔄 System Flow

Client traffic enters through the **Proxy** (edge layer), which routes requests to backend services.

- The **Engine** executes workflows and jobs
- **System Insights** collects metrics and system telemetry
- **Orchestrix AI** analyzes failures and anomalies
- The **Console** visualizes workflows, metrics, and incidents
- **IAM** secures all access via JWT and RBAC

This creates a feedback loop: **execution → telemetry → analysis → visualization → action**

---

## 🧪 Example Scenario

1. User logs in via **IAM**
2. Triggers a workflow from the **Console**
3. Request flows through the **Proxy**
4. **Engine** executes jobs across workers
5. One worker fails
6. Metrics spike in **System Insights**
7. **Orchestrix AI** detects the anomaly and classifies the incident
8. **Console** displays the incident with root cause analysis

This demonstrates how all six layers interact in a real distributed system.

---

## 🎥 Demo

<!-- TODO: Add demo video link -->
<!-- [Watch Demo](link) -->

> Demo video coming soon — will showcase workflow execution, failure injection, and real-time observability across the platform.

<p align="center">
  <img src="docs/console-screenshot.png" alt="Orchestrix Console" width="700"/>
  <br/>
  <i>Orchestrix Console — real-time workflow monitoring and incident analysis</i>
</p>

---

## 💡 Why This Matters

Most projects focus on a single layer.

Orchestrix demonstrates how systems behave **end-to-end**:
- How failures propagate across services
- How observability detects issues in real time
- How infrastructure adapts under load
- How AI can assist debugging at scale

This reflects real-world distributed system design.

---

## 🔧 Additional Projects & Experiments

Supporting tools, utilities, and standalone projects built alongside the platform:

| Project | Description |
|---------|-------------|
| [Orchestrix Backend](https://github.com/Yogevso/orchestrix) | Multi-tenant backend for job orchestration, telemetry ingestion, and analytics (Celery, Redis) |
| [Tenant Portal](https://github.com/Yogevso/tenant-portal-app) | Multi-tenant SaaS portal UI — auth, RBAC, user management (React, TypeScript) |
| [SysWatch](https://github.com/Yogevso/syswatch) | System-level observability — process monitoring, anomaly detection via Linux `/proc` (C, React) |
| [Packet Analyzer](https://github.com/Yogevso/packet-analyzer) | Low-level network packet analyzer — raw socket capture, protocol parsing, ARP spoof detection (C) |
| [Embedded System Tester](https://github.com/Yogevso/embedded-system-tester) | Embedded device testing — digital twin simulation, fault injection, scenario validation (C) |
| [API Contract Tester](https://github.com/Yogevso/api-contract-tester) | CLI for validating HTTP API contracts via declarative YAML/JSON definitions (Python) |
| [API Log Analyzer AI](https://github.com/Yogevso/api-log-analyzer-ai) | AI-powered debugging — analyzes API failures and logs to identify root causes (Python, LLM) |

---

## 🏗️ Tech Stack

| Category | Technologies |
|----------|-------------|
| **Languages** | C, Python, TypeScript |
| **Backend** | FastAPI, Celery, Redis, PostgreSQL, SQLAlchemy, Alembic |
| **Frontend** | React 18, TypeScript, Vite, TanStack Query, WebSocket |
| **Infrastructure** | Docker, Docker Compose, Nginx |
| **AI/ML** | LLM integration, rule-based fallback engines |
| **Systems** | Linux `/proc`, raw sockets (`AF_PACKET`), thread pools |
| **Auth** | JWT, RBAC, refresh token rotation, tenant isolation |
| **Testing** | Pytest, digital twin simulation, fault injection |

---

## 📁 Repositories

This platform is composed of multiple repositories:

**Core Platform**
- [orchestrix-proxy](https://github.com/Yogevso/orchestrix-proxy) — C reverse proxy (edge layer)
- [Orchestrix-Engine](https://github.com/Yogevso/Orchestrix-Engine) — Job & workflow engine
- [system-insights-api](https://github.com/Yogevso/system-insights-api) — Telemetry & metrics
- [orchestrix-ai](https://github.com/Yogevso/orchestrix-ai) — AI incident analysis
- [orchestrix-console](https://github.com/Yogevso/orchestrix-console) — Operations dashboard
- [identity-access-service](https://github.com/Yogevso/identity-access-service) — IAM service

**Extensions**
- [orchestrix](https://github.com/Yogevso/orchestrix) — Multi-tenant backend
- [tenant-portal-app](https://github.com/Yogevso/tenant-portal-app) — SaaS portal UI
- [syswatch](https://github.com/Yogevso/syswatch) — System monitoring (C)
- [packet-analyzer](https://github.com/Yogevso/packet-analyzer) — Network analysis (C)
- [embedded-system-tester](https://github.com/Yogevso/embedded-system-tester) — Embedded testing
- [api-contract-tester](https://github.com/Yogevso/api-contract-tester) — API contract validation
- [api-log-analyzer-ai](https://github.com/Yogevso/api-log-analyzer-ai) — AI log analysis

---

## 🚀 Getting Started

Each service runs independently. Pick any layer to explore:

```bash
# Clone the platform overview
git clone https://github.com/Yogevso/Orchestrix-Platform.git

# Clone a specific service (e.g., Engine)
git clone https://github.com/Yogevso/Orchestrix-Engine.git
cd Orchestrix-Engine
docker-compose up
```

Check each repo's README for specific setup instructions.

---

## 📄 License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.