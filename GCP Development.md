<!-- Edited GCP Development.md to adhere to Cox's 2026 public Agentic AI Governance -->
# GCP Orchestration Reference

Reference for orchestrating AI/ML workloads on Google Cloud Platform at Cox Media Group (CMG): the architecture and delivery model, hallucination monitoring, and the release gates that block promotion.

Contents  ·  Scope  ·  1. Architecture and Delivery  ·  2. Hallucination Monitoring  ·  3. Release Gates

## Contents

| § | Section | § | Section |
|---|---|---|---|
| 1 | [Architecture and Delivery](#1-architecture-and-delivery) | 2 | [Hallucination Monitoring](#2-hallucination-monitoring) |
| 3 | [Release Gates](#3-release-gates) | | |

## Scope

- Cox Media Group (CMG) - GCP
- Workflows, Pub/Sub, Cloud Run
- Architecture, Infrastructure, Development, Deployment, Monitoring

## 1. Architecture and Delivery

**Architecture**
- **Pub/Sub** is the event backbone. Producers (content and playlist changes, campaign events, ad-decision logs, audio/video pipeline stages) publish to topics, and subscriptions pull or push to consumers with dead-letter topics and a retry policy per subscription.
- **Workflows** handles stateful orchestration: a YAML or JSON definition calls HTTP endpoints and Google Cloud APIs, with retries, error branches and parallel steps. Use Cloud Composer (managed Airflow) instead when the flow is a scheduled DAG across many systems.
- **Cloud Scheduler** starts a run, and **Eventarc** turns Cloud Storage, Pub/Sub and audit-log events into Workflows or Cloud Run triggers without a poller.
- **Compute and AI:** Cloud Run for services and jobs, Cloud Run functions for glue, GKE for heavier or GPU workloads, Vertex AI (pipelines, training, endpoints) and Gemini on Vertex AI for LLM calls. Workflows calls the Vertex AI and Gemini APIs directly, so wrapper services stay thin.

**Infrastructure**
- Organization and folder layout: separate dev, stage, prod and shared-services projects, with folder-level Organization Policies and IAM deny policies as guardrails.
- Everything is defined as code with Terraform. Use Private Service Connect or VPC Service Controls, CMEK with Cloud KMS, and least-privilege service accounts, one per workload.
- Data layer: Cloud Storage (lake), Firestore or Bigtable (state and idempotency keys) and BigQuery for analytics.

**Development**
- Workflow definitions and Terraform live in Git. Test Workflows locally through the emulator or `workflows.executions.create` against a dev project, and contract-test Pub/Sub messages against their Avro or protobuf schemas.
- Make every step idempotent, and give messages a versioned schema and a correlation ID.

**Deployment**
- CI/CD with Cloud Build or GitHub Actions: lint, unit tests, then deploy to dev, stage, prod.
- Cloud Run revisions and traffic splitting (or GKE rollout strategies) allow canary or linear traffic shifting and instant rollback.
- For ML, add a Vertex AI Model Registry approval gate and shadow or A/B testing before promotion.

**Monitoring**
- **Metrics and alarms:** Cloud Monitoring (execution failures, step duration, Pub/Sub backlog and dead-letter count, submission and request latency) with alerting policies.
- **Tracing:** Cloud Trace across Workflows and Cloud Run, plus structured logs carrying the correlation ID.
- **Events:** a dead-letter topic with an alarmed backlog, and Pub/Sub message retention and seek for replay while debugging.
- **ML and LLM:** Vertex AI Model Monitoring for training-serving skew and drift, plus an eval or observability layer (e.g., Arize) for LLM quality.
- Define SLOs with Cloud Monitoring SLOs, route alerts through the notification channels to PagerDuty, and keep Cloud Audit Logs for audit.

## 2. Hallucination Monitoring

> **Asked:** LLM output is hallucinating - what do I do in monitoring?

**Detect hallucinations**
- **Groundedness checks:** score each answer against its retrieved context (RAG). Use Vertex AI grounding with Search or your own retrieval, or an LLM-as-judge on Vertex AI for faithfulness.
- **Citation validation:** require citations, then verify programmatically that each cited passage exists and supports the claim.
- **Structured-output validation:** validate against a response schema. Check that facts (program names, show and episode titles, ad campaign IDs, inventory IDs) match your system of record, not just the model's text.
- **Self-consistency:** sample multiple times for high-risk queries and flag divergence.
- **Retrieval quality:** log retrieval scores. Empty or low-score retrieval is the leading cause of fabricated answers.

**Monitor continuously**
- **Online evals:** run judges on a sampled share of production traffic (e.g., 5-10%), and on 100% of high-risk flows.
- **Metrics:** hallucination rate, groundedness score, citation accuracy, refusal/"I don't know" rate, and policy intervention rate. Track them by model version, prompt version and use case.
- **User signals:** thumbs-down, escalations and corrections.
- **Tooling:** Arize (traces, eval scores, drift), Cloud Monitoring custom metrics for alerting policies, and Vertex AI request-response logging to Cloud Storage.

**Respond**
- **Alarms:** alert on groundedness dropping below the SLO or the hallucination rate rising above baseline.
- **Runtime mitigation:** block or fall back (a safe response, a human handoff, or a retry with more context) when a grounding check fails.
- **Triage:** pull the trace, check retrieval first, then the prompt and model version, then the data source.
- **Fix loop:** add failures to a golden dataset, and run regression evals in CI/CD before promotion. Pair this with canary rollouts and rollback of the prompt or model version.

**In your Workflows design:** add an evaluation step after generation. A conditional step routes a pass to the response path and a fail to a fallback or human review (an approval via callback), and Eventarc or Pub/Sub publishes failed-eval events for alerting and dataset capture.

## 3. Release Gates

> **Asked:** When evaluating infrastructure, what are the concise metrics I gate releasing on - groundedness, tool calls, or anything Cox Media Group / GCP specific?

**Release gates (block promotion if any fail, evaluated on the golden set in CI/CD)**

**Quality**
- **Groundedness/faithfulness:** ≥ 0.90 average, with zero unsupported claims on high-risk flows (program schedules, ad campaign terms, audience numbers).
- **Hallucination rate:** ≤ 2% on the golden set, no regression versus the current prod baseline.
- **Citation accuracy:** ≥ 95% of citations exist and support the claim.
- **Answer relevance/task success:** ≥ baseline, no more than 2 points lower.

**Tool calls (agents)**
- **Tool selection accuracy:** ≥ 95% correct tool chosen.
- **Argument validity:** 100% schema-valid; ≥ 98% semantically correct (campaign ID, inventory ID, date range).
- **Task completion rate:** ≥ baseline, with loop/retry count under cap.
- **Unsafe action rate:** 0 campaign, spend, publish or delete actions without an approval gate.

**Retrieval**
- **Recall@k / context precision:** ≥ baseline. Add a pre-retrieval access control test with 0 leaks across tenant or brand data.

**Safety/compliance**
- **Policy pass rate:** 100% on red-team and prompt-injection suites.
- **PII leakage:** 0 on test set.
- **Advertising and broadcast-compliance checks:** no claim making it through that breaks ad-policy, contest or sponsorship disclosure rules.

**Performance and cost**
- **Latency:** p95 under your SLO (e.g., < 3s chat, < 500ms scoring), plus time to first token.
- **Error/timeout rate:** < 1%.
- **Cost per request/token budget:** within +10% of baseline (include Vertex AI and Gemini token pricing and Cloud Run or GKE compute).

**CMG-specific**
- **Schedule and catalog accuracy:** 100% agreement on program, episode, airtime and station with the system of record.
- **Campaign fact match:** 100% agreement on campaign, budget and flight dates with the ad platform's source.
- **Recommendation relevance:** NDCG/CTR proxy ≥ baseline.

**Rollout gates (post-deploy)**
- Canary at 5% → 25% → 100% through Cloud Run traffic splitting, with auto-rollback if groundedness, error rate or latency breach the thresholds for N minutes.

Treat the numbers as starting points and calibrate them to your baseline and risk tolerance.
