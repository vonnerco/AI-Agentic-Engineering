<!-- Edited 0 Center of Excellence.md to adhere to Cox's 2026 public Agentic AI Governance -->
# 🏛️ Agentic AI Center of Excellence

[![Department](https://img.shields.io/badge/Cox-Department%20of%20Record-0A2540?style=for-the-badge&logo=microsoftacademic&logoColor=white)](https://pingeorgia.org/all_projects/informational-technology-cybersecurity-copy/)
[![CoE](https://img.shields.io/badge/Agentic%20AI-Center%20of%20Excellence-4A90E2?style=for-the-badge&logo=langgraph&logoColor=white)](https://github.com/vonnerco/AI-Agentic-Engineering)
[![Governance](https://img.shields.io/badge/Governance-Standards%20%26%20Evals-2ECC71?style=for-the-badge&logo=checkmarx&logoColor=white)](https://genai.owasp.org/agentic-applications-2026/)

> *"One set of standards, applied the same way in every Cox business unit."*

**Department:** [Cox Enterprises — Enterprise Architecture / IT & Cybersecurity (PIN Fellowship vertical)](https://pingeorgia.org/all_projects/informational-technology-cybersecurity-copy/) — the group this work sits in.

## 🎯 Mission

The Agentic AI Center of Excellence is Cox's single standards body for agentic AI. It does not build every agent; it defines how every business unit builds, evaluates, secures and runs one — so **Cox Automotive (CAI)**, **Cox Communications (CCI)** and **Cox Media Group (CMG)** ship the same governed patterns on three different clouds.

---

## 🧭 Business Units Served

| Business unit | Short | Primary AI services | Reference |
|---|---|---|---|
| [Cox Automotive](https://www.coxautoinc.com/) | **CAI** | AWS AI services | [AWS Development.md](https://github.com/vonnerco/AI-Agentic-Engineering/blob/main/AWS%20Development.md) |
| [Cox Communications](https://www.cox.com/) | **CCI** | Azure AI services | [Azure Development.md](https://github.com/vonnerco/AI-Agentic-Engineering/blob/main/Azure%20Development.md) |
| [Cox Media Group](https://www.coxmediagroup.com/) | **CMG** | Google Cloud (GCP) AI services | [GCP Development.md](https://github.com/vonnerco/AI-Agentic-Engineering/blob/main/GCP%20Development.md) |

The CoE standard is cloud-neutral; each unit consumes it through its own cloud-native service set (Bedrock/Nova, Azure AI Foundry, Vertex AI).

---

## 🏗️ What the CoE Centralizes

| Standard | Applies to | Owner |
|---|---|---|
| **Multi-agent architecture** | Graph/state design, supervisor vs. workers, hand-off contracts, bounded loops | CoE architecture board |
| **MCP governance** | Approved tool registry, pinned server versions, tool-description review, egress policy | CoE + Security CoE |
| **Evaluation** | Golden sets, per-node assertions, LLM-as-judge rubrics, regression gates in CI | CoE evaluation team |
| **Safe agent deployment** | Approval interrupts, kill switches, iteration/token ceilings, replayable traces | CoE + Platform |
| **Security & DevSecOps** | IAM, non-human identity, DLP, incident response, red-team suites | Security CoE |
| **Model & data governance** | Approved model routing, data classification, retention, audit logging | CoE + Data Governance |

---

## ☁️ One Standard, Three Clouds

| Capability | CAI (AWS) | CCI (Azure) | CMG (GCP) |
|---|---|---|---|
| Model gateway | Bedrock | Azure AI Foundry / OpenAI | Vertex AI |
| Agent runtime | Bedrock Agents | Foundry Agent Service | Vertex AI Agent Engine |
| Tool surface (MCP) | Approved MCP servers + Lambda tools | Foundry tools + MCP | Vertex extensions / MCP |
| Sandbox | Fargate / Firecracker | Container Apps sessions | Cloud Run |
| Guardrails | Bedrock Guardrails + NeMo/Llama Guard | Azure AI Content Safety + Prompt Shields | Vertex Model Armor + Safety filters |
| Tracing / evals | LangSmith + OTel → CloudWatch | LangSmith + OTel → Azure Monitor | LangSmith + OTel → Cloud Trace |

---

## ◆ IMPACT

* Built Cox’s **Agentic AI Center of Excellence** — standards for multi-agent architecture, MCP governance, evals and safe agent deployment
* Helped establish the **Cox Security Center of Excellence** — standards for DevSecOps, IAM, DLP and incident response
* Delivered the **automated SecOps platform** protecting **40K+ employees** and **1.8M+ daily security events**, driving **$12M+ in annual risk reduction**
* Ran agentic workloads at **millions of daily inference calls across eight models**, tuning latency and cost
* Led **agentic red teaming** (prompt injection, tool poisoning, jailbreak) with **NeMo Guardrails**, **LlamaGuard** and kill switches

---

## 🚦 How the CoE Operates

```
🏛️ CoE Operating Model:
├── Standards
│   ├── Architecture patterns & reference implementations
│   ├── MCP tool registry and pinning policy
│   └── Evaluation and release-gate definitions
├── Enablement
│   ├── Reference stacks per cloud (CAI / CCI / CMG)
│   ├── Templates: agent graph, tool wrapper, eval suite
│   └── Office hours and architecture review
├── Assurance
│   ├── CI gates: SAST, secrets, SBOM, adversarial suite, eval delta
│   ├── Red team: prompt injection, tool poisoning, jailbreak
│   └── Kill switches and rollback drills
└── Reporting
    ├── Fleet metrics: cost per task, quality, incident rate
    └── Governance dashboard for audit
```

---

## ✅ Non-Negotiables

1. No agent reaches production without a golden-set evaluation and a green adversarial suite.
2. No MCP server is installed outside the CoE registry, and every version is pinned and reviewed.
3. Every write action has an approval interrupt, an audit entry and a kill switch.
4. Every agent runs on a scoped, short-lived non-human identity.
5. Every latency or cost claim is reported against a measured baseline, per cloud and per unit.
