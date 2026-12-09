<!-- Edited AI Models.md to adhere to Cox's 2026 Data Governance Protocols, Security, Compliance and Governance -->
## 📑 Table of Contents

Use the links below to navigate directly to the section you are interested in.

* **[2026 Model Selection Context](#-2026-model-selection-context)**
  *What changed in 2026: routing, judges and graders, and why model choice is now a routing decision.*

* **[Latest AI Model Comparison (2026)](#-latest-ai-model-comparison-2026)**
  *Explore a full comparison table with context, cost, and strengths of all major AI models.*

* **[Quick Recommendation (2026)](#-quick-recommendation-2026)**
  *Guidance on choosing the best AI model based on your specific business use-case.*

* **[Prompt Engineering vs Fine-Tuning](#-prompt-engineering-vs-fine-tuning)**
  *Prompt engineering is fast & cost-effective, while fine-tuning is resource-intensive.*

---

## 🧭 2026 Model Selection Context

<details>
<summary style="font-size:16px; cursor:pointer;">Click to expand 2026 Model Selection Context</summary>

### What changed

* **Model choice became routing, not procurement.** Production systems route per task: cheap model for classification and extraction, frontier model for planning and long-horizon reasoning.
* **Secondary models are now part of the system.** Graders, judges, embedding models and router classifiers do as much work as the answering model — and are usually 10–50× cheaper per token.
* **Open weights closed the gap for routine work.** DeepSeek and Llama-class models handle most high-volume tasks; the frontier models are kept for the hard 10%.
* **Context is budgeted, not maximised.** Long-context models are fine for retrieval windows, but agents pay for every token on every turn of a loop.
* **Infrastructure costs matter.** Priority tiers, cached prompts, batch endpoints and reserved throughput are now as decisive as sticker price per million tokens.

### Selection rules of thumb (2026)

| Need | Route to |
|---|---|
| Multi-step planning, agent supervisor | Frontier reasoning model (GPT-5.2 / Claude Opus 4.5 / Gemini 3 Pro) |
| Coding inside a tool loop | Coding-strong model with a stable tool schema (Claude Sonnet 4.5 / Opus 4.5) |
| High-volume extraction & classification | Small routed model or open-weight (DeepSeek-V3.2, Llama 4) |
| Long documents, screenshots, video | Gemini 3 Pro (1M context, multimodal) |
| Evaluation judges and graders | Mid-tier model with a fixed rubric; never the same model as the generator |
| On-prem / regulated data | Self-hosted open weights (Llama 4, DeepSeek-V3.2) behind an OpenAI-compatible gateway |

</details>

---

## 🧠 New Since 2025

<details>
<summary style="font-size:16px; cursor:pointer;">Click to expand New Since 2025</summary>

### 🌟 Frontier Proprietary Models

* GPT-5.2 (OpenAI) – Flagship reasoning and multimodal generation, the default route for planning steps.
* Google Gemini 3 Series – Gemini 3 Pro (1M-token context, multimodal, top benchmarks) and Gemini 3 Flash (fast, cheap).
* Claude Opus 4.5 & Sonnet 4.5 (Anthropic) – Strong coding and long-horizon agent work; Sonnet as the cost-balanced default.

### 🔓 Open-Source & Emerging Models

* DeepSeek-V3.2 – Open-weight family competitive with proprietary models at a fraction of the cost.
* Llama 4 Family – Meta’s open MoE models with large context, the standard self-hosted route.
* Lightweight community variants – Fast, small models for classification, routing and grading.

### 🔄 What Not to Assume

* Announced-but-unreleased models are not part of any routing decision. Route on measured behaviour on your own golden set, not on leaderboard position.

</details>

---

## 🧩 Quick Recommendation (2026)

<details>
<summary style="font-size:16px; cursor:pointer;">Click to expand Quick Recommendation (2026)</summary>

### 🛠 Coding & Development Models

* Top: Claude Opus 4.5, GPT-5.2
* Best Cost-Performance: DeepSeek-V3.2, Claude Sonnet 4.5
* Massive Projects: Gemini 3 Pro

### 📚 General Purpose / Reasoning Models

* Top: GPT-5.2, Gemini 3 Pro
* Balanced: Claude Sonnet 4.5, DeepSeek-V3.2
* Budget/Free: Llama 4 variants

### 🏎️ Fast & Cheap Models

* Best: Gemini 3 Flash (low cost), DeepSeek-V3.2
* Lightweight: Claude Haiku 4.5

### 🤖 Agent Runtime Roles

* Supervisor / planner: frontier reasoning model
* Worker nodes: Sonnet 4.5 or an open-weight model with tight tool schemas
* Judge / grader for evals: a different mid-tier model than the generator
* Router classifier: smallest model that clears the golden set

</details>

---

## 🤖 AI Model Matrix (2026)

<details>
<summary style="font-size:16px; cursor:pointer;">Click to expand Latest AI Model Comparison (2026)</summary>

| Model Name        | Company                                | Context Window | Cost per 1M Tokens (Input/Output) | Best for Coding | Best for General Questions | Key Strengths                                  |
| ----------------- | -------------------------------------- | -------------- | --------------------------------- | --------------- | -------------------------- | ---------------------------------------------- |
| GPT-5.2           | OpenAI                                 | ~400K+         | Proprietary tier                  | ✅ Excellent     | ✅ Excellent                | Top reasoning & multimodal generation          |
| Gemini 3 Pro      | Google DeepMind                        | 1M tokens      | Mid-to-high                       | ✅ Excellent     | ✅ Excellent                | Massive context + multimodal + video reasoning |
| Gemini 3 Flash    | Google DeepMind                        | ~128K          | Low-cost variant                  | ⚠️ Good         | ✅ Very Good                | Fast & cost-effective                          |
| Claude Opus 4.5   | Anthropic                              | ~200K tokens   | Moderate-high                     | ✅ Excellent     | ❌ Moderate                 | Strong coding & reasoning                      |
| Claude Sonnet 4.5 | Anthropic                              | ~200K tokens   | Moderate                          | ✅ Very Good     | ✅ Very Good                | Balanced performance/cost                      |
| Claude Haiku 4.5  | Anthropic                              | ~200K tokens   | Budget-friendly                   | ⚠️ Good         | ✅ Good                     | Lightweight, efficient variant                 |
| DeepSeek-V3.2     | DeepSeek                               | ~128K tokens   | Very low-cost                     | ✅ Excellent     | ✅ Very Good                | Strong open-source performer                   |
| Llama 4 Maverick  | Meta                                   | 128K           | Free (self-hosted)                | ✅ Good          | ✅ Very Good                | Open-source, customizable                      |
| Lightweight open variants | Community / Gemini flash family | Varies         | N/A                               | ⚠️ Good         | ⚠️ Good                    | Routing, grading, high-volume classification   |
| xAI Grok 4.1 Fast | xAI                                    | ~128K tokens   | Lower cost                        | ⚠️ Good         | Good                       | Real-time X data integration                   |

</details>

---

## ⚙️ Deployment 

<details>
<summary style="font-size:16px; cursor:pointer;">Click to expand Deployment Strategies</summary>

* **Containerized Inference** – Deploy models in Docker/Kubernetes for portability and scalability.
* **Batching** – Group inference requests to optimize GPU/CPU usage.
* **Quantization** – Reduce model precision for lower memory footprint and faster inference.
* **Autoscaling** – Dynamically scale resources based on traffic demand.
* **OpenAI-compatible gateway** – One internal endpoint that fronts every provider, so routing, quotas and failover live in one place.
* **Prompt caching / reserved throughput** – Cut per-turn cost on looping agents by reusing stable prefixes and pre-bought capacity.

</details>

---

## 📊 Monitoring 

<details>
<summary style="font-size:16px; cursor:pointer;">Click to expand Monitoring Signals</summary>

* **Latency & Throughput** – Track response time and processing capacity.
* **Drift Detection** – Monitor data and model drift over time.
* **Error & Hallucination Rates** – Log incorrect outputs and anomalies for model reliability.
* **Token Spend per Task** – Cost per completed unit of work, split input / output / tool-call tokens.
* **Route Distribution** – Which model served which task, and how often fallbacks fired.
* **Agent Traces** – Per-node tool calls, retrieved chunks and approval events, joined by trace context.

</details>

---

## ✅ Evaluation 

<details>
<summary style="font-size:16px; cursor:pointer;">Click to expand Evaluation Metrics</summary>

* **Benchmarks** – Measure model performance against standard datasets, then discard the ones your workload does not resemble.
* **Golden Set** – A versioned set of real tasks with expected outcomes, re-run on every model, prompt or tool change.
* **LLM-as-Judge with Rubrics** – Fixed rubric, separate judge model, spot-checked by humans; never the generator grading itself.
* **HITL Validation** – Incorporate human-in-the-loop to verify critical outputs and approve write actions.
* **Safety Guardrails** – Implement checks to prevent unsafe or biased outputs; treat retrieved text as untrusted input.
* **Regression Gates** – A release is blocked when the golden-set delta crosses the agreed threshold.

</details>

---

## 📝 Prompt Engineering vs Fine-Tuning

<details>
<summary style="font-size:16px; cursor:pointer;">Click to expand Prompt Engineering vs Fine-Tuning</summary>

* **Prompt Engineering** – Crafting precise prompts, context windows, and input structures to guide pre-trained models. Works well across multi-cloud platforms because it doesn’t require model retraining, enabling fast deployment across AWS, Azure and GCP with minimal resource overhead. Supports dynamic workflows, RAG systems, and agent orchestration with lower latency and cost. Ideal for exploratory tasks, low-volume production workloads, and applications that frequently change requirements.

* **Fine-Tuning** – Retraining model weights on domain-specific or proprietary datasets to improve performance on specialized tasks. Fine-tuned models excel at high-stakes, repeatable, and structured workloads (e.g., medical documents, legal contracts, enterprise analytics). It can leverage GPU/TPU clusters for optimized training pipelines, but incurs higher compute costs, longer deployment cycles, and additional monitoring for drift or model degradation.

* **A Third Option in 2026: Context and Memory Engineering** – Instead of changing weights, most agent quality gains now come from what the harness puts in the context window: retrieval, compaction, summarisation, and typed memory. It is cheaper to iterate than fine-tuning and far more flexible than prompt wording alone.

* **Tradeoffs & Recommendations**

  * **Prompt Engineering:** Fast iteration, lower cost, flexible across clouds, good for dynamic workflows, supports multi-agent orchestration. Limitations include occasional inconsistencies, hallucinations, and weaker performance on highly specialized tasks.
  * **Fine-Tuning:** High accuracy, consistent domain-specific outputs, and better performance on structured or regulated data. Best for high-volume production pipelines where reliability and repeatability outweigh cost and latency. Less flexible for frequent changes.
  * **Hybrid Approach:** Use prompt and context engineering for initial MVPs and exploratory AI, add retrieval and memory as quality needs grow, then fine-tune when the data volume or domain specialisation justifies the compute — for example a smaller tuned model replacing a frontier model in a hot path.
  * **Evaluation First:** Whichever route is taken, the golden set decides. A prompt change that improves world knowledge but regresses the task set is a regression.

* **Multi-Cloud Notes:**

  * Prompt and context work benefits from serverless AI endpoints (AWS Bedrock, Azure OpenAI/Foundry, Vertex AI) for near-zero setup time.
  * Fine-tuning benefits from managed GPU/TPU clusters (SageMaker, Vertex AI Workbench, Azure ML) for distributed training and automated deployment.
  * An OpenAI-compatible gateway keeps model swaps, routing and failover identical across all three clouds.

</details>

---

### Notes

* Pricing is indicative based on typical API tiers, market trends & US region.
* Context window estimates are based on public specs and LLM benchmarks.
* Self-hosted/open-source options do not charge token fees but require infrastructure.
* Model behaviour changes with versions: re-run the golden set after every model upgrade rather than trusting release notes.
