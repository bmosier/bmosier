### Hi, I'm Benjamin Mosier

Systems & Identity Engineer building **event-driven IAM governance** and **self-hosted AI/ML infrastructure**.

I focus on deterministic control planes, zero-trust operational boundaries, and systems that degrade honestly rather than failing silently — whether routing identity audit evidence across enterprise cloud services or grounding RAG answers with automated citation verification.

---

#### Identity, Governance & Cloud Automation

| Project | What it does | Stack |
| :--- | :--- | :--- |
| **[juicer](https://github.com/bmosier/juicer)** | Event-driven Entra ID → Jira identity audit evidence router using Durable Actors for coalescing, deduplication, and out-of-order ticket reconciliation | Python · Azure Functions · Durable Functions · Event Hubs · Bicep |
| **[rbac-on-abac](https://github.com/bmosier/rbac-on-abac)** | Declarative RBAC-on-ABAC entitlement compiler, Entra ID dynamic membership rule generator, and unmanaged access drift auditor | Python · PowerShell 7 · Microsoft Graph · Bicep |
| **[okta-rbac-migration-toolkit](https://github.com/bmosier/okta-rbac-migration-toolkit)** | Okta Group Rule dependency graph mapper, coverage auditor, `TEST`-guarded shadow testing, and verified membership migration with exact-delta rollback | PowerShell 7 · Okta API · Pester |

#### Self-Hosted AI/ML & Autonomous Systems

| Project | What it does | Stack |
| :--- | :--- | :--- |
| **[hybrid-rag-wiki](https://github.com/bmosier/hybrid-rag-wiki)** | 4-way hybrid AI search (BM25 + `pgvector` + typed literals + knowledge graph), lifecycle-aware RRF, citation-verified grounded Q&A, and static wiki | Python · PostgreSQL 18 · `pgvector` · FastAPI · Hatchet · NATS |
| **[virtual-agent-rasa](https://github.com/bmosier/virtual-agent-rasa)** | Deterministic NLU virtual agent over live infrastructure telemetry with PostgreSQL tracker store and strict read-only / request-only safety boundaries | Rasa OSS · Python · PostgreSQL · Docker |
| **[agent-task-queue](https://github.com/bmosier/agent-task-queue)** | Headless `systemd`-supervised task queue and worker harness for autonomous coding agents with rate-limit classification, session resume, and live job observability | Bash · Python · `systemd` · Hatchet |

#### Systems & Low-Level Tooling

| Project | What it does | Stack |
| :--- | :--- | :--- |
| **[virt-probe](https://github.com/bmosier/virt-probe)** | Zero-dependency guest-side VM and container detector combining microarchitectural timing (`cpuid`/`mfence`/`rdtsc`), CPUID/ACPI/PCI introspection, and kernel namespace invariants | C11 · Linux · macOS · Windows |

---

#### How I Build

- **Deterministic gates over blind automation** — Shadow-test policies, dry-run migrations, and exact-delta rollback artifacts before touching production state.
- **Explicit safety boundaries** — Conversational agents can read telemetry and file structured requests, never execute mutations directly; webhooks verify HMAC signatures before parsing.
- **Verifiable AI outputs** — Hybrid retrieval with typed literal matching, lifecycle tiers separating live facts from retired history, and post-generation citation checking.
- **Reproducible everywhere** — Containerized local stacks, Infrastructure-as-Code, and automated CI pipelines across every repository.

---

**Core Stack:** Python · PowerShell 7 · Bash · C11 · Azure (Functions, Durable Functions, Event Hubs, Key Vault, Bicep) · Entra ID · Okta · PostgreSQL / `pgvector` · FastAPI · Rasa OSS · Hatchet · NATS · Docker · `systemd` · GitHub Actions
