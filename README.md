![OpenDoor](./opendoorlogo.png)
# OpenDoor

**An Autonomous Penetration Testing Framework (Open Source)**

> ⚠️ **Status: Vision Stage.** OpenDoor is currently a vision and roadmap document, not a working tool yet. There is no code to run. This README describes where the project is headed and why — implementation will follow in stages as outlined in the Roadmap below. Contributors, feedback, and early collaborators are welcome.

## Project Vision

OpenDoor's mission is simple: to be a **free, open-source alternative to autonomous pentest platforms like XBow** and similar closed, paid offerings. Professional-grade, AI-driven penetration testing should not require a subscription or vendor lock-in — anyone should be able to self-host it, inspect how it makes decisions, and use it without paying for access.

OpenDoor is an open-source, agent-based framework that automates the penetration testing workflow on authorized systems. The goal is to provide an orchestration layer that interprets the output of proven security tools (nmap, nuclei, subfinder, ffuf, sqlmap, etc.) and plans the next step autonomously — turning the classic "run a script, read the output, decide manually" loop into a rule-bound, auditable form of autonomy.

OpenDoor is not an exploit generator. It is a **decision-maker and orchestrator**. It chains together tools that are already trusted by the community, accumulates findings in a knowledge graph, and adapts its testing strategy based on that graph.

## Why This Project?

- Most existing automation tools (Metasploit, Nuclei) follow a "run and report" model; they lack a layer that carries context between steps and learns from findings.
- LLM-based agent architectures have matured enough to manage decision chains (recon → analysis → targeted testing → reporting).
- As a community-driven open-source project, principles like transparency, auditability, and responsible use can be built into the architecture from day one, rather than bolted on later.

## Positioning: Why an Alternative to Paid Platforms?

Platforms like XBow, and other autonomous pentest platforms following the same model, offer this capability largely as closed-source, SaaS/subscription products — access gated behind an API key and a monthly fee. This creates a real barrier to entry, especially for independent security researchers, small teams, educational institutions, and resource-constrained organizations.

OpenDoor's goal is to offer the same value proposition — an autonomous, reasoning pentest assistant — **fully open source and free, for good**:

- **Self-hosted:** Anyone can run it on their own infrastructure; no data goes to a third-party server.
- **Not a black box:** The decision-making process is transparent, logged, and auditable — "why did it choose this test" should always be traceable.
- **Community-driven:** New modules, rules, and integrations are shaped by community needs, not a vendor's closed roadmap.
- **Education and accessibility:** A real alternative for independent researchers, students, and small businesses without a budget for commercial platforms.

| | Closed/Paid Platforms (e.g. XBow and similar) | OpenDoor |
|---|---|---|
| License model | SaaS, subscription | Open source, free |
| Hosting | Vendor's servers | Self-hosted |
| Transparency | Closed-source decision engine | Open, auditable decision process |
| Extensibility | Vendor-dependent | Plugin system, community contributions |
| Target audience | Enterprise, budgeted teams | Independent researchers, small teams, education |

## Core Design Principles

1. **Authorization comes first.** No active module runs without a signed scope/authorization definition. This is an architectural requirement, not a marketing claim.
2. **Orchestration, not invention.** Chain existing, trusted tools intelligently instead of writing exploit code.
3. **Auditability.** Every decision the agent makes is logged, justified, and can be reviewed or halted by a human.
4. **Extensibility.** A plugin architecture lets the community add its own modules (new recon tools, reporting formats, decision rules).
5. **Responsible use.** Licensing, documentation, and default settings are designed to make misuse harder, not easier.

## Planned Architecture (high level)

- **Scope Guard** — target validation and authorization enforcement layer
- **Orchestrator / Planner** — decision engine that selects the next step based on recon results
- **Knowledge Graph / Memory** — structure that accumulates findings about a target
- **Modules** — recon, vulnerability scanning, web testing, post-analysis (CVE/CVSS matching)
- **Reporting** — Markdown/HTML/JSON output generation
- **Plugin Interface** — open module system for community contributions

## Roadmap (draft)

| Stage | Goal |
|---|---|
| v0.1 | Scope Guard + basic CLI + recon module wrappers (nmap, subfinder) |
| v0.2 | Knowledge graph / memory layer, basic planner |
| v0.3 | Nuclei/web testing module integration |
| v0.4 | Reporting engine, first community plugins |
| v1.0 | Stable plugin API, documentation, security audit |

## License & Community Governance (proposed)

- **License:** Apache 2.0 (preferred in security tooling for its patent clause)
- **Required documents:** `SECURITY.md`, `RESPONSIBLE_USE.md`, `CODE_OF_CONDUCT.md`
- **Contribution process:** issue templates, "good first issue" labels, RFC-style discussion for major architectural changes

---

*OpenDoor is a long-term project currently in the planning stage. This README describes the vision and roadmap; implementation will follow in stages as outlined above.*
