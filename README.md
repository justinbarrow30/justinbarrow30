### Justin Barrow

I build autonomous AI systems that do real operational work, with a focus on security.

I like taking an LLM past the chatbot stage: giving it tools, memory, and a job to own end to end.
My main project, CerberusAI, is an agentic SOC that investigates alerts by itself and gets sharper
the longer it watches a network.

---

#### 🛡️ CerberusAI, an agentic SOC that investigates alerts on its own
**[github.com/justinbarrow30/cerberus-ai →](https://github.com/justinbarrow30/cerberus-ai)**

Most enterprises already own the tools for a strong SOC. What they lack is the people and expertise
to run them at full strength. CerberusAI closes that gap. It plugs into your SIEM, works with any
LLM you choose, and continuously reads your alert traffic to build a live baseline of how your
network actually behaves. On top of that, a machine-learning model learns what normal looks like
across many signals at once, so it catches unusual patterns a single metric would miss. The moment
your SIEM flags something, it investigates on its own: it checks the alert against that baseline,
pulls the device's history, decides whether the behavior is normal, and returns an auto-close or
escalate verdict with plain-English evidence in seconds.

[![CerberusAI console](https://raw.githubusercontent.com/justinbarrow30/cerberus-ai/main/docs/console.png)](https://github.com/justinbarrow30/cerberus-ai)

**For the more technical, here is how it actually works:**

Bottom line: CerberusAI runs three independent detection layers, a deterministic baseline of the
network, a machine-learning model of normal behavior, and an LLM agent that investigates each alert
and weighs the other two into one grounded verdict. Different layers catch different attacks, so no
single one has to be right on its own.

- **Read-only and one-way.** You connect it with a credential you control, and it only ever reads.
  There is no write path in the code, so it can never change your SIEM, hosts, or network gear, which
  makes the security sign-off easy.
- **It learns your environment (the deterministic core).** As it runs, it builds a picture of your
  network: what each machine is, which machines normally talk to each other, and what a normal day
  looks like for each one. Every new alert is checked against that picture. So when a machine opens a
  connection it has never made before, especially to a critical system, that break from its normal
  pattern surfaces right away. All of this is plain math and a map of the network, not a black box, so
  every decision can be traced.
- **Machine-learning anomaly layer.** The hard part of detection is behavior that looks normal on
  every individual signal but is anomalous in combination. To catch that, I trained unsupervised models
  (they learn from normal activity alone, with no labeled attacks) on normal behavior across all of
  these features at once, so they score how unusual the overall pattern is rather than any single
  number. This is the standard UEBA approach (user and entity behavior analytics). Under the hood:
  - An **Isolation Forest** (scikit-learn) isolates statistical outliers; a small **PyTorch
    autoencoder** flags behavior it cannot reconstruct. Each model's raw score becomes a percentile
    against normal, and the ensemble is their mean.
  - On a synthetic benchmark (normal traffic plus injected brute-force, lateral-spread and off-hours
    attacks) the ensemble reaches **0.996 ROC-AUC**, beating either model alone. That validates the
    method, not real-world performance; a harness to evaluate it on the Los Alamos auth + red-team
    dataset ships in the repo.
  - Every score ships with **feature attributions** (the behaviors that drove it), so it stays
    explainable, and it is **one signal the agent weighs, never the judge**. The deterministic core
    still makes the verdict. It trains on the behavior the tool accumulates, so it sharpens on your
    real traffic.
- **Built for real networks.** It keys its memory on a stable identity, so a host's history is not
  lost when its IP changes through DHCP, containers, or autoscaling.
- **Your stack.** Bring-your-own-LLM, and a small adapter per SIEM, so swapping either one never
  touches the core.
- **Roadmap.** Optional network-traffic ingestion via port mirroring (SPAN / ERSPAN), to enrich the
  baseline with live traffic instead of only what the SIEM already flags.

Python · FastAPI · Pydantic structured outputs · Model Context Protocol · scikit-learn · PyTorch ·
SQLite memory · Docker.

#### ⚽ MECA, a 7v7 football tournament app
**[github.com/justinbarrow30/meca-app →](https://github.com/justinbarrow30/meca-app)**

A full-stack mobile app: React Native / Expo front end, Node.js back end.

#### 🧠 Multi-LLM Startup Venture Council, an AI red team for startup ideas
**[github.com/justinbarrow30/venture-council →](https://github.com/justinbarrow30/venture-council)**

Seven AI agents, each with a fixed skeptical role (market, buyer, investor, security, technical realist, and so on), review a startup brief independently. A moderator then synthesizes their conclusions into a decision memo, rather than averaging them.

The technical approach is about cognitive diversity and cost control:

- **Provider-agnostic routing.** Eight real providers (Anthropic, OpenAI, Google, Mistral, xAI, DeepSeek, OpenRouter, Sakana) plus a mock. Each agent has an ordered preference list, so one agent can run on Grok while another runs on Claude. A missing key falls back to the next provider, and the report warns when a mock was used.
- **Quality tiers.** `mock` runs the full workflow offline. `standard` and `premium` pick the cheaper or stronger model per provider. `brutal` adds a second pass where each agent attacks the others' anonymized conclusions, so only the risks that survive debate make the final report.
- **Auditable runs.** Each run writes per-agent markdown, a `summary.json`, and a `model-usage.json` with the exact model, token counts, and estimated cost for every agent.

TypeScript · Node.js 20+ · multi-provider LLM adapters · JSON config for models and agent roles

#### 🔎 AgentRadar, log-first AI activity discovery
**[github.com/justinbarrow30/agent-radar →](https://github.com/justinbarrow30/agent-radar)**

Finds AI agents, LLM calls, and shadow-AI usage from logs a company already collects, with no inline proxy, no agents to install, and no TLS decryption. The report shows every AI provider an environment contacted, which workload called it, and what is unapproved.

The technical approach is detection from metadata:

- **Ingest.** Auto-detects Squid, DNS, CSV, and JSONL logs and normalizes them into one event shape.
- **Detect.** Matches destination hostnames against a signature database of AI providers, covering direct LLM APIs, gateways, MCP tool servers, observability backends, and consumer AI apps.
- **Apply policy.** Classifies each provider as approved, shadow, or blocked, flags sensitive sources, and flags outbound transfers above a size threshold as possible data egress. All of this lives in a JSON policy file the customer owns.
- **Report.** Writes a markdown assessment plus a machine-readable JSON, with a risk score for the environment.

The README is explicit about limits: destination-based detection can't see AI usage that never crosses the monitored network.

TypeScript · Node.js 20+ · log parsing · signature-based detection · policy-driven risk scoring

#### 🛡️ Sentris, a runtime control plane for AI agents
**Private repo for now.**

Every model call and tool call an agent makes passes through one guard function. The gateway enforces least privilege, monitors behavior, and writes a tamper-evident audit log, with each decision mapped to a framework requirement (NIST AI RMF, ISO/IEC 42001, EU AI Act).

The technical approach is enforcement that doubles as evidence:

- **Decision pipeline.** Every action is checked in order: kill-switch, least-privilege policy, injection and sensitive-data monitors, a behavioral baseline, then a fused risk score that returns allow, redact, require approval, or deny. A severe signal can't be averaged away by benign ones.
- **Containment.** Hard violations or high risk automatically halt the agent until a human resets it.
- **Real MCP interception.** A proxy sits between a real MCP client and the open-source filesystem server, over live JSON-RPC on stdio. Blocked writes never reach the server.
- **Tamper-evident audit.** Each decision is appended to a hash-chained log, and the evidence report is built from those real decisions.
- **Test coverage.** 78 automated tests.

TypeScript · MCP (Model Context Protocol) · hash-chained audit log · policy-as-code

#### 📈 Crypto Research, pre-registered hypothesis tests
**Local project. Not on GitHub yet.**

A reproducible research project on BTC and ETH history. Each hypothesis is hash-locked in a registration file before any data is downloaded or any result is seen, and every verdict is published with its uncertainty, including the ones that came back unsupported.

The technical approach is about avoiding self-deception:

- **Pre-registration.** Exact definitions, baselines, uncertainty method, and verdict rule are locked first. Study 2 tests two BTC hypotheses over hourly data from 2016 to 2025 (87,622 of 87,672 hours, with gaps documented). Both came back unsupported.
- **No look-ahead.** Signals only use data that had closed at the time, and a leakage test caught an edge case that was then fixed.
- **Honest uncertainty.** Week-block bootstrap for the spread of estimates.
- **Audited history.** Study 1 was closed after an audit found that timing errors had driven the candidate selection, and the audit report is kept alongside the original results.
- **Guardrails.** A registry enforces a budget of 12 candidate configurations, and tests cover accounting, leakage, optimizer constraints, and solver failures.

Python · pytest · reproducible pipelines · statistical testing

#### 🏘️ U.S. Housing Market Explorer, a public-data site with a verified pipeline
**Local project. Not on GitHub yet.**

A public site for searching a U.S. city, county, ZIP code, metro area, or state and seeing how its home prices have changed, built on FHFA House Price Index data.

The technical approach is about data integrity:

- **Reproducible data.** Every raw file is recorded with its source URL, download time, and SHA-256 checksum. The build refuses to run if a raw file has changed.
- **Validation before publishing.** The build stops on missing columns, impossible quarters, future dates, or non-positive index values. Missing values stay missing, with nothing interpolated.
- **Reconciliation tests.** Computed one-year changes are checked against FHFA's own published figures.
- **Static site.** All statistics are computed in one module, so the site only displays numbers the pipeline produced. Continuous integration runs the pipeline, tests, and site build on every push.

Python · Node.js 22+ · GitHub Actions · static site generation

#### 📊 Crypto Agent, a paper-trading and research app
**Local project. Not on GitHub yet.**

A local app with a deterministic demo mode, forward paper trading on live public market data, and a research engine that turns evidence into testable hypotheses. It has no live-trading code path and needs no credentials.

The technical approach is separating concerns and keeping experiments safe:

- **Three engines.** A demo loop for fills and equity, a paper engine that runs candle → decision → fresh quote → simulated fill, and a research engine that runs evidence → model → validation → gate.
- **Shadow mode by default.** The research engine's proposals record their output but have zero effect on any portfolio. A cost cap limits spending on the optional cloud model.
- **Matched cohorts.** Paper runs compare three portfolios started together on identical capital, timing, and costs: buy-and-hold, a rules-only trend strategy, and the same strategy with the research overlay.
- **Single-file state.** All state lives in one SQLite database, with migrations and a documented backup approach.
- **Tests.** 53 automated tests.

Python · SQLite · pytest · public REST market data

---

#### Tooling I reach for

Python · TypeScript / JavaScript · React Native · FastAPI / Node · LLM agent patterns (MCP,
structured outputs, tool use) · Docker · SQLite / Postgres

#### Connect

GitHub [@justinbarrow30](https://github.com/justinbarrow30) · LinkedIn, add your link here
