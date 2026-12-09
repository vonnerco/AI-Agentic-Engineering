<!-- Edited 0 Agentic AI Security.md to adhere to Cox's 2026 public Agentic AI Governance -->
# 🛡️ Agentic AI Security: DevSecOps Guardrails

[![DevSecOps](https://img.shields.io/badge/DevSecOps-Shift%20Left-4A90E2?style=for-the-badge&logo=githubactions&logoColor=white)](https://owasp.org/www-project-top-10-for-large-language-model-applications/)
[![OWASP Agentic](https://img.shields.io/badge/OWASP-Agentic%20Top%2010-FF6B6B?style=for-the-badge&logo=owasp&logoColor=white)](https://genai.owasp.org/agentic-applications-2026/)
[![Supply Chain](https://img.shields.io/badge/Supply%20Chain-Signed%20%26%20Pinned-2ECC71?style=for-the-badge&logo=letsencrypt&logoColor=white)](https://slsa.dev/)

> *"An agent is an untrusted client with credentials. Treat every tool call, retrieved document and model output as attacker-reachable input."*

## 🎯 Mission

Every agentic change ships through the same gates as application code: reviewed, scanned, signed, tested for regressions, and auditable in production. Security is a pipeline stage, not a review meeting.

---

## 🧱 Defense Layers

```
🛡️ Agentic DevSecOps Stack:
├── 🧑‍💻 Code & Supply Chain
│   ├── SAST (CodeQL, Semgrep) + secret scanning
│   ├── SCA + SBOM (Syft, Dependency-Track) + signed commits
│   └── SLSA provenance, cosign signatures, pinned MCP server versions
├── ⚙️ Runtime Guardrails
│   ├── Input/output validation, allow-listed tools & egress
│   ├── Sandboxed execution (Firecracker / gVisor / containers)
│   └── Per-run iteration, token and spend ceilings
├── 🤖 Agent-Specific Controls
│   ├── Indirect prompt-injection screening on retrieved text
│   ├── Non-human identity (NHI): per-agent creds, short-lived tokens, rotation
│   └── Approval interrupts before write/destructive actions
└── 📊 Observe & Respond
    ├── OpenTelemetry traces of every node and tool call
    ├── Anomaly alerts on tool misuse and cost spikes
    └── Immutable audit log, replayable from checkpoints
```

---

## 🚦 CI/CD Security Gates

| Gate | Tooling | Blocks merge when |
|---|---|---|
| Static analysis | CodeQL, Semgrep, Bandit, ESLint security rules | High-severity finding |
| Secrets | GitHub secret scanning, Gitleaks, TruffleHog | Any committed credential |
| Dependencies | Dependabot/Renovate, Trivy, Grype, OSV-Scanner | Known CVE in runtime path |
| Containers/IaC | Trivy, Checkov, tfsec, kube-bench | Privileged pod, open egress, unsigned base image |
| Prompt & policy | Promptfoo / Garak red-team suites, guardrails unit tests | Injection or jailbreak case passes |
| Evaluation | Golden set + LLM-as-judge rubric | Quality delta beyond threshold |
| Supply chain | SBOM diff, cosign verify, SLSA attestation | Unsigned or unpublished artifact |

---

## 🎯 Threat Model Cheat Sheet (OWASP Agentic Top 10)

| Risk | Control |
|---|---|
| Goal hijacking / indirect prompt injection | Untrusted-content tagging, instruction isolation, injection classifier |
| Memory poisoning | Provenance + TTL on stored memory, write review |
| Tool poisoning / shadow MCP servers | Registry-only tool install, pinned versions, reviewed descriptions |
| Supply-chain compromise | SBOM, signatures, allow-listed models and servers |
| Identity & privilege abuse (NHI) | Per-agent identities, least privilege, short-lived OIDC tokens |
| Excessive agency | Tool allow-lists, approval interrupt, iteration caps |
| Insecure output handling | Treat model output as untrusted: validate, encode, never `eval` |
| Data leakage / privacy | PII redaction, retrieval scoping by role, DLP on prompts and logs |

---

## 🧪 Regression Testing

* **Golden set:** versioned real tasks with expected outcomes, re-run on every prompt, model, or tool change.
* **Per-node assertions:** retrieval precision, groundedness, tool-call correctness — a failure points at the node, not the answer.
* **Adversarial suite:** injection, jailbreak, data-exfiltration and tool-misuse cases kept in CI alongside unit tests.
* **Contract tests:** MCP tool schemas, A2A Agent Cards, AG-UI event shapes — breaking changes fail before deployment.
* **Replay from checkpoint:** every incident is reproducible from the trace plus the checkpoint.
* **Release gate:** any regression beyond the agreed delta blocks promotion.

---

## 🔐 Standard Frameworks to Map Against

| Framework | Use |
|---|---|
| OWASP Top 10 for LLM Apps & OWASP Agentic Top 10 | Agentic threat catalogue |
| NIST AI RMF + Generative AI Profile | Risk management structure |
| ISO/IEC 42001, ISO 27001, SOC 2 | AI and information security management |
| MITRE ATLAS | Adversarial tactics mapped to test cases |
| SLSA / Sigstore (cosign) | Build provenance and artifact signing |
| EU AI Act, HIPAA, GDPR/CCPA | Regulatory obligations per use case |

---

## 📦 Tools

| Category | Options |
|---|---|
| SAST / secrets | CodeQL, Semgrep, Bandit, Gitleaks, TruffleHog |
| Dependencies / containers / IaC | Dependabot, Renovate, Trivy, Grype, OSV-Scanner, Checkov, tfsec |
| LLM red-teaming | Promptfoo, Garak, PyRIT |
| Agent tracing / evaluation | LangSmith, OpenTelemetry, Phoenix, Langfuse |
| Identity & secrets | OIDC federation, Vault, cloud KMS, short-lived tokens |
| Policy as code | Open Policy Agent (OPA), Cedar |
| Sandboxing | Firecracker, gVisor, E2B-style sandboxes, network egress proxies |

---

## ✅ Non-Negotiables

1. No tool in production that is not pinned, reviewed and registry-sourced.
2. No write action without an approval interrupt and an audit entry.
3. No agent credential that outlives its task or exceeds its scope.
4. No release without a green adversarial and regression suite.
5. No incident without a replayable trace.
