<!-- Edited Azure Development.md to adhere to Cox's 2026 public Agentic AI Governance -->
# Azure Orchestration Reference

Reference for orchestrating AI/ML workloads on Azure at Cox Communications (CCI): the architecture and delivery model, hallucination monitoring, and the release gates that block promotion.

## Contents

| § | Section | § | Section |
|---|---|---|---|
| 1 | [Architecture and Delivery](#1-architecture-and-delivery) | 2 | [Hallucination Monitoring](#2-hallucination-monitoring) |
| 3 | [Release Gates](#3-release-gates) | | |

## Scope

- Cox Communications (CCI) - Azure
- Service Bus, Event Grid
- Architecture, Infrastructure, Development, Deployment, Monitoring

## [↑](#contents "Back to contents")&nbsp;1. Architecture and Delivery&nbsp;[↓](#2-hallucination-monitoring "Next section")

**Architecture**
- **Event Grid** is the fan-out backbone: system topics for resource events (blob created, resource health) and custom topics for domain events (order changes, billing events, network alarms). Filters route by event type and subject. Event Grid notifies; it does not guarantee processing, so pair it with a queue for anything that must not be dropped.
- **Service Bus** handles the work that must survive: ordered sessions, duplicate detection, transactions, scheduled messages, and dead-lettering. Use queues for point-to-point work and topics with subscriptions for pub/sub per consumer.
- **Durable Functions** handles stateful workflows: function chaining, fan-out/fan-in, the monitor pattern, human interaction through external events, and durable timers. Orchestrator code replays, so keep it deterministic - no clock reads, no random, no I/O; every effect belongs in an activity function.
- Common patterns are `Task.WhenAll` for fan-out, `WaitForExternalEvent` for human approval (the counterpart of `.waitForTaskToken`), `CreateTimer` for deadlines, and retry policies with poison-queue handling.
- **Compute and AI:** Functions for glue, Container Apps or AKS for heavier services, Azure ML for training, pipelines and batch endpoints, and Azure OpenAI through Azure AI Foundry for LLM calls. Durable activities can call any of these directly, so no wrapper queue is needed.

**Infrastructure**
- Landing-zone subscription layout: separate dev, test, prod and shared-services subscriptions under management groups, with Azure Policy and PIM as guardrails.
- Everything is defined as code in Bicep or Terraform. Use private endpoints, Key Vault for secrets, managed identities instead of connection strings, and RBAC scoped per resource group.
- Data layer: ADLS Gen2 (lake), Cosmos DB or Azure SQL (state and idempotency keys), and Data Factory or Synapse for analytics.

**Development**
- Orchestrators versioned in Git. Test locally with the Durable Functions host and Azure Functions Core Tools, and lean on the replay-safe rules above to keep local and cloud behaviour identical.
- Make every activity idempotent, and design events with a versioned schema and a correlation ID.

**Deployment**
- CI/CD with GitHub Actions or Azure DevOps: lint, unit tests, then deploy to dev, test, prod with a what-if check.
- Deployment slots for Functions and App Service, revision-based traffic splitting for Container Apps, and blue/green for AKS. Rollback is a slot swap or a traffic shift, not a rebuild.
- For ML, add model-registry approval gates in Azure ML, plus shadow or A/B traffic before promotion.

**Monitoring**
- **Metrics and alarms:** Azure Monitor (activity failures, orchestration failures, Service Bus dead-letter count, Event Grid delivery failures) with action groups.
- **Tracing:** Application Insights distributed tracing across orchestrators and activities, plus structured logs carrying the correlation ID.
- **Events:** Event Grid dead-letter storage and the Service Bus DLQ alarmed; replay the dead letters after the fix rather than editing in place.
- **ML and LLM:** Azure ML model monitoring for data and model drift, plus Foundry evaluations or an observability layer (e.g., Arize) for LLM quality.
- Define SLOs, route alerts through action groups to PagerDuty, and keep the Activity Log and diagnostic settings for audit.

## [↑](#contents "Back to contents")&nbsp;2. Hallucination Monitoring&nbsp;[↓](#3-release-gates "Next section")

> **Asked:** LLM output is hallucinating - what do I do in monitoring?

**Detect hallucinations**
- **Groundedness checks:** score each answer against its retrieved context (RAG). Use Azure AI Content Safety's groundedness detection (grounding and reasoning), or an LLM-as-judge for faithfulness.
- **Citation validation:** require citations, then verify programmatically that each cited passage exists and supports the claim.
- **Structured-output validation:** validate against a schema. Check that customer facts (account number, service tier, price, install date) match your system of record, not just the model's text.
- **Self-consistency:** sample multiple times for high-risk queries and flag divergence.
- **Retrieval quality:** log retrieval scores (Azure AI Search score and reranker score). Empty or low-score retrieval is the leading cause of fabricated answers.

**Monitor continuously**
- **Online evals:** run judges on a sampled share of production traffic (e.g., 5-10%), and on 100% of high-risk flows.
- **Metrics:** hallucination rate, groundedness score, citation accuracy, refusal/"I don't know" rate, and content-safety intervention rate. Track them by model version, prompt version, and use case.
- **User signals:** thumbs-down, escalations, and corrections.
- **Tooling:** Foundry evaluations on a schedule, Application Insights custom metrics for alarms, and diagnostic logging of model invocations to storage.

**Respond**
- **Alarms:** alert on groundedness dropping below the SLO or the hallucination rate rising above baseline.
- **Runtime mitigation:** block or fall back (a safe response, a human handoff, or a retry with more context) when a grounding check fails.
- **Triage:** pull the trace, check retrieval first, then the prompt and model version, then the data source.
- **Fix loop:** add failures to a golden dataset, and run regression evals in CI/CD before promotion. Pair this with canary rollouts and rollback of the prompt or model alias.

**In your Durable Functions design:** add an evaluation activity after generation. A branch routes pass to the response and fail to a fallback or human review through `WaitForExternalEvent`, and Event Grid publishes failed-eval events for alerting and dataset capture.

## [↑](#contents "Back to contents")&nbsp;3. Release Gates

> **Asked:** When evaluating infrastructure, what are the concise metrics I gate releasing on - groundedness, tool calls, or anything Cox Communications / Azure specific?

**Release gates (block promotion if any fail, evaluated on the golden set in CI/CD)**

**Quality**
- **Groundedness/faithfulness:** ≥ 0.90 average, with zero unsupported claims on high-risk flows (billing, plan availability).
- **Hallucination rate:** ≤ 2% on the golden set, no regression versus the current prod baseline.
- **Citation accuracy:** ≥ 95% of citations exist and support the claim.
- **Answer relevance/task success:** ≥ baseline, no more than 2 points lower.

**Tool calls (agents)**
- **Tool selection accuracy:** ≥ 95% correct tool chosen.
- **Argument validity:** 100% schema-valid; ≥ 98% semantically correct (account ID, service address, plan code).
- **Task completion rate:** ≥ baseline, with loop/retry count under cap.
- **Unsafe action rate:** 0 account changes, plan changes, or purchases without an approval gate.

**Retrieval**
- **Recall@k / context precision:** ≥ baseline. Add a pre-retrieval access control test with 0 leaks across customer accounts.

**Safety/compliance**
- **Content-safety pass rate:** 100% on red-team and prompt-injection suites.
- **PII leakage:** 0 on test set.
- **Customer data isolation:** no answer may cite another account's record; verify with a cross-account retrieval test.

**Performance and cost**
- **Latency:** p95 under your SLO (e.g., < 3s chat, < 500ms scoring), plus time to first token.
- **Error/timeout rate:** < 1%.
- **Cost per request/token budget:** within +10% of baseline (watch PTU utilization and token spend).

**CCI-specific**
- **Account and plan fact match:** 100% agreement with the system of record on account status, service tier, and price.
- **Service availability answers:** no coverage, speed, or install promise that is not in the source.
- **Recommendation relevance:** ranking metric ≥ baseline.

**Rollout gates (post-deploy)**
- Canary at 5% → 25% → 100% through Container Apps revisions or a traffic-manager split, with auto-rollback if groundedness, error rate, or latency breach the thresholds for N minutes.

Treat the numbers as starting points and calibrate them to your baseline and risk tolerance.
