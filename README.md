### Wenhao Wu (吴文豪)

**AI Automation & Deterministic Agent Harness Engineer** · Shenzhen, China  
*Probabilistic models for intent; deterministic harnesses for execution.*

---

I build production-grade **enterprise automation pipelines**, **MCP governance engines**, and **last-mile Agent runtimes** where probabilistic LLMs meet messy real-world systems (non-API web back-offices, ERPs, multi-carrier logistics, and collaborative spreadsheets) with **zero data-pollution tolerance**.

#### Engineering Principles

- **Anti-Self-Report Verification** — Inspired by physical closed-loop diagnostics (OBD-II sensor feedback over actuator self-reports): never trust an agent or script claiming `"done"`; verify via external read-back hashes, detached-worktree checks, and immutable release contracts.
- **Zero-Pollution Production Writes** — Pre-write freeze snapshots, human-edit preservation diffs, strict pre-delete guards, and **100% full-row SHA read-back reconciliation** across production tables.
- **Dual-Clock Lifecycle (`DEL ↔ RUN`)** — Separating finite delivery loops (*spec → isolated worktree → contract test gates*) from continuous runtime telemetry, circuit breakers, and structured fault-memory writeback.

#### Selected Open-Source Projects

| Project | Focus & Architecture |
| :--- | :--- |
| [**agentskm-toolkit**](https://github.com/redballoom/agentskm-toolkit) | Local-first multi-Agent knowledge governance engine (`MCP + CLI + Vault` transaction locks, optimistic SHA-256 concurrency, Git audit & hybrid search · **PyPI**) |
| [**rpa-dev-template**](https://github.com/redballoom/rpa-dev-template) | Contract-first **Python + ShadowBot RPA** deterministic runtime — strict venv isolation, structured fault triage, crash freeze-frames & sanitized SHA run-evidence summaries |
| [**RPA-workbench**](https://github.com/redballoom/RPA-workbench) | Full-stack automation fleet control plane (`React 18 + TypeScript + FastAPI + SQLite + SSE` real-time execution telemetry) |
| [**rpa-trellis-spec-templates**](https://github.com/redballoom/rpa-trellis-spec-templates) | Spec-first guardrails constraining AI coding agents on production Python & browser-automation workflows |
| [**feishu-workbench-ntfy**](https://github.com/redballoom/feishu-workbench-ntfy) | Event-driven Feishu Open Platform webhook relay for lightweight multi-node remote task orchestration |

#### Production Stack & Battlegrounds

- **Agent & Runtime Governance**: Model Context Protocol (`MCP`), Coding Agent Harnesses (`Orca` / `Claude Code` / `Codex`), Spec-Driven Gates, `pytest` contract suites (up to 169 assertions/repo), `SQLite WAL & FTS5` (`5.3s → <30ms` local fault retrieval)
- **Browser, Protocol & Document Surgery**: `Python 3.12` · `FastAPI` · `Playwright` · `curl_cffi` · `ShadowBot RPA` · `PyMuPDF` (low-level PDF content-stream manipulation & pixel barcode verification) · `Electron / Tauri`
- **Enterprise & Cross-Border Systems**: Feishu Open Platform (Card 2.0 WebSocket & Bitable bidirectional sync), Tencent Docs API, Lingxing ERP OpenAPI, Amazon / TikTok multi-store pipelines, `xyOps`, `Caddy`

---

📫 **Reach me**: [redballoom@163.com](mailto:redballoom@163.com) · **Blog**: [blog.redballoon.icu](https://blog.redballoon.icu) *(IDs: `@redballoom` / `redballoon`)*
