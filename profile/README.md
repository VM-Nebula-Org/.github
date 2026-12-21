# VM Nebula

**Dedicated 24/7 cloud computers for autonomous AI agents with enforced spend control.**

An autonomous agent runs in an isolated **Orbit** on VM Nebula and is structurally incapable of spending more than you allowed. The cap is enforced in the network request path by **Pulsar**: at **85%**, **Horizon** triggers a checkpoint interrupt so workspace state and files are committed cleanly to disk; at **100%**, **Stasis** locks outbound calls cold.

> *"A spending limit that the agent can route around is advice. A spending limit enforced by the runtime the agent lives in is a limit."*

---

## Core Architecture (The Four Primitives)

- **Orbit:** Isolated 24/7 cloud computer with persistent NVMe storage, bash, and browser tooling.
- **Pulsar:** Request-path spend guard gateway metering every outbound model call per run.
- **Horizon (85%):** Real-time checkpoint interrupt notifying the agent to commit its workspace and state before hitting the ceiling.
- **Stasis (100%):** Hard deterministic circuit breaker refusing further outbound model calls cold.

### Structural Honesty: Runtime Coverage

| Category | Supported Runtimes | Spend Enforcement |
| :--- | :--- | :--- |
| **Metered Runtimes** | OpenClaw, Agent Zero, OpenHands, Hermes Agent | Full request-path metering via env-injected gateway (`Pulsar` -> `Horizon` -> `Stasis`) |
| **Supported Hosting** | n8n, Flowise, Langflow, Open WebUI | Dedicated managed container hosting (UI-entered keys bypass gateway; zero metering claimed) |

---

## Products & Applied AI Systems

- **[VM Nebula](https://vmnebula.com):** Agent runtime with enforced spend control for solo developers, teams, and agencies.
- **[Sarkit](https://sarkit.pk):** WhatsApp-native Urdu/Pashto voice and handwritten invoice vision platform for informal retail and agri-supply chains (*1st Place, Technology Innovation, 13th Wafi Tameer Awards 2026*).

---

## Open-Source & Engineering

We build open-source AI FinOps, SEO automation, and developer tooling and contribute upstream to Python and cloud infrastructure ecosystems:

- **[Substacker](https://github.com/Vmnebula/substacker):** Open-source AI cost attribution and anomaly detection platform (`MIT`).
- **[NebulaSEO](https://github.com/Vmnebula/NebulaSeo):** Autonomous Core Web Vitals, Search Console, and schema engineering agent (`GPLv3`).
- **Upstream OSS:** Contributions merged into core Python async/cloud libraries including `aio-libs/aiohttp`.

---

## Connect

- **Website:** [vmnebula.com](https://vmnebula.com)
- **Founder:** [Muhammad Osama Amin (@Vmnebula)](https://github.com/Vmnebula) · [X (@AminBuildsAI)](https://x.com/AminBuildsAI) · [LinkedIn](https://www.linkedin.com/in/muhammad-osama-amin/)
- **Contact:** muhammad.osama@vmnebula.com · Islamabad, Pakistan (VM Nebula (Pvt.) Ltd.)
