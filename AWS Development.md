<!-- Edited AWS Development.md to adhere to Cox's 2026 public Agentic AI Governance -->
# AWS Orchestration Reference

**Sections:** ● [Contents](#contents) · ▲ [Scope](#scope) · ■ [1. Architecture and Delivery](#1-architecture-and-delivery) · ◆ [2. Hallucination Monitoring](#2-hallucination-monitoring) · ★ [3. Release Gates](#3-release-gates)

Reference for orchestrating AI/ML workloads on AWS at Cox Automotive: the architecture and delivery model, hallucination monitoring, and the release gates that block promotion.

## [●](#contents "Contents")&nbsp;Contents&nbsp;[↑](#aws-orchestration-reference "Click to navigate to the top of the file")&nbsp;[↓](#scope "Jump to the next section")&nbsp;[▲](#scope "Scope")&nbsp;[■](#1-architecture-and-delivery "1. Architecture and Delivery")&nbsp;[◆](#2-hallucination-monitoring "2. Hallucination Monitoring")&nbsp;[★](#3-release-gates "3. Release Gates")

| § | Section | § | Section |
|---|---|---|---|
| 1 | [Architecture and Delivery](#1-architecture-and-delivery) | 2 | [Hallucination Monitoring](#2-hallucination-monitoring) |
| 3 | [Release Gates](#3-release-gates) | | |

## [▲](#scope "Scope")&nbsp;Scope&nbsp;[↑](#aws-orchestration-reference "Click to navigate to the top of the file")&nbsp;[↓](#1-architecture-and-delivery "Jump to the next section")&nbsp;[●](#contents "Contents")&nbsp;[■](#1-architecture-and-delivery "1. Architecture and Delivery")&nbsp;[◆](#2-hallucination-monitoring "2. Hallucination Monitoring")&nbsp;[★](#3-release-gates "3. Release Gates")

- Cox Automotive (CAI) - AWS
- Step Functions, EventBridge
- Architecture, Infrastructure, Development, Deployment, Monitoring

## [■](#1-architecture-and-delivery "1. Architecture and Delivery")&nbsp;1. Architecture and Delivery&nbsp;[↑](#aws-orchestration-reference "Click to navigate to the top of the file")&nbsp;[↓](#2-hallucination-monitoring "Jump to the next section")&nbsp;[●](#contents "Contents")&nbsp;[▲](#scope "Scope")&nbsp;[◆](#2-hallucination-monitoring "2. Hallucination Monitoring")&nbsp;[★](#3-release-gates "3. Release Gates")

**Architecture**
- **EventBridge** is the event backbone. Producers (listing updates, pricing events, S3 uploads, vehicle valuation requests) publish to custom buses. Rules route by event pattern, with schema registry and cross-account buses for multi-account isolation.
- **Step Functions** handles stateful workflows. Use Standard for long-running, auditable flows (retraining, batch inference, approvals) and Express for high-volume, short-lived work (request enrichment, real-time scoring).
- Common patterns are Map state for fan-out, `.waitForTaskToken` for human approval, Choice states for model-gating, and Retry/Catch with DLQs for failure handling.
- **Compute and AI:** Lambda for glue, ECS/Fargate for heavier tasks, SageMaker (training, pipelines, endpoints), and Bedrock for LLM calls. Step Functions integrates directly with all of these, so you can skip wrapper Lambdas.

**Infrastructure**
- Multi-account AWS Organizations layout: separate dev, stage, prod and shared-services accounts, with service control policies (SCPs) as guardrails.
- Everything is defined as code in Terraform or CDK. Use VPC endpoints/PrivateLink, KMS encryption, and least-privilege IAM roles scoped per state machine.
- Data layer: S3 (lake), DynamoDB (state and idempotency keys), and Glue/Athena for analytics.

**Development**
- Define state machines in ASL, versioned in Git. Test locally with Step Functions Local or TestState API, and use contract tests against EventBridge event schemas.
- Make every task idempotent, and design events with a versioned schema and correlation ID.

**Deployment**
- CI/CD with GitHub Actions or CodePipeline: lint, unit tests, then deploy to dev, stage, prod.
- State machine aliases and versions allow canary or linear traffic shifting and instant rollback.
- For ML, add model registry approval gates and shadow or A/B testing before promotion.

**Monitoring**
- **Metrics and alarms:** CloudWatch (ExecutionsFailed, ExecutionTime, throttles, DLQ depth) with composite alarms.
- **Tracing:** X-Ray on state machines, plus structured logs carrying the correlation ID.
- **Events:** EventBridge archive and replay for debugging, with the failed-event DLQ alarmed.
- **ML and LLM:** SageMaker Model Monitor for data and model drift, plus an eval or observability layer (e.g., Arize) for LLM quality.
- Define SLOs, route alerts via SNS to PagerDuty, and keep CloudTrail and Config for audit.

## [◆](#2-hallucination-monitoring "2. Hallucination Monitoring")&nbsp;2. Hallucination Monitoring&nbsp;[↑](#aws-orchestration-reference "Click to navigate to the top of the file")&nbsp;[↓](#3-release-gates "Jump to the next section")&nbsp;[●](#contents "Contents")&nbsp;[▲](#scope "Scope")&nbsp;[■](#1-architecture-and-delivery "1. Architecture and Delivery")&nbsp;[★](#3-release-gates "3. Release Gates")

> **Asked:** LLM output is hallucinating - what do I do in monitoring?

**Detect hallucinations**
- **Groundedness checks:** score each answer against its retrieved context (RAG). Use Bedrock Guardrails' contextual grounding check (grounding and relevance thresholds), or an LLM-as-judge for faithfulness.
- **Citation validation:** require citations, then verify programmatically that each cited passage exists and supports the claim.
- **Structured-output validation:** validate against a schema. Check that vehicle facts (VIN, make/model/year, price ranges) match your system of record, not just the model's text.
- **Self-consistency:** sample multiple times for high-risk queries and flag divergence.
- **Retrieval quality:** log retrieval scores. Empty or low-score retrieval is the leading cause of fabricated answers.

**Monitor continuously**
- **Online evals:** run judges on a sampled share of production traffic (e.g., 5-10%), and on 100% of high-risk flows.
- **Metrics:** hallucination rate, groundedness score, citation accuracy, refusal/"I don't know" rate, and guardrail intervention rate. Track them by model version, prompt version, and use case.
- **User signals:** thumbs-down, escalations, and corrections.
- **Tooling:** Arize (traces, eval scores, drift), CloudWatch custom metrics for alarms, and Bedrock model invocation logging to S3.

**Respond**
- **Alarms:** alert on groundedness dropping below the SLO or the hallucination rate rising above baseline.
- **Runtime mitigation:** block or fall back (a safe response, a human handoff, or a retry with more context) when a grounding check fails.
- **Triage:** pull the trace, check retrieval first, then the prompt and model version, then the data source.
- **Fix loop:** add failures to a golden dataset, and run regression evals in CI/CD before promotion. Pair this with canary rollouts and rollback of the prompt/model alias.

**In your Step Functions design:** add an evaluation state after generation. A Choice state routes pass → respond and fail → fallback or human review via `.waitForTaskToken`, and EventBridge publishes failed-eval events for alerting and dataset capture.

## [★](#3-release-gates "3. Release Gates")&nbsp;3. Release Gates&nbsp;[↑](#aws-orchestration-reference "Click to navigate to the top of the file")&nbsp;[●](#contents "Contents")&nbsp;[▲](#scope "Scope")&nbsp;[■](#1-architecture-and-delivery "1. Architecture and Delivery")&nbsp;[◆](#2-hallucination-monitoring "2. Hallucination Monitoring")

> **Asked:** When evaluating infrastructure, what are the concise metrics I gate releasing on - groundedness, tool calls, or anything Cox Automotive / AutoTrader specific?

**Release gates (block promotion if any fail, evaluated on the golden set in CI/CD)**

**Quality**
- **Groundedness/faithfulness:** ≥ 0.90 average, with zero unsupported claims on high-risk flows (price, financing, availability).
- **Hallucination rate:** ≤ 2% on the golden set, no regression versus the current prod baseline.
- **Citation accuracy:** ≥ 95% of citations exist and support the claim.
- **Answer relevance/task success:** ≥ baseline, no more than 2 points lower.

**Tool calls (agents)**
- **Tool selection accuracy:** ≥ 95% correct tool chosen.
- **Argument validity:** 100% schema-valid; ≥ 98% semantically correct (VIN, ZIP, price range).
- **Task completion rate:** ≥ baseline, with loop/retry count under cap.
- **Unsafe action rate:** 0 containment, write, or purchase actions without an approval gate.

**Retrieval**
- **Recall@k / context precision:** ≥ baseline. Add a pre-retrieval access control test with 0 leaks.

**Safety/compliance**
- **Guardrail pass rate:** 100% on red-team and prompt-injection suites.
- **PII leakage:** 0 on test set.
- **Fair-housing/lending-style bias checks:** no disparity above threshold (relevant for pricing and financing language).

**Performance and cost**
- **Latency:** p95 under your SLO (e.g., < 3s chat, < 500ms scoring), plus time to first token.
- **Error/timeout rate:** < 1%.
- **Cost per request/token budget:** within +10% of baseline.

**AutoTrader/KBB-specific**
- **Valuation accuracy:** MAPE or within-range rate versus the system of record, no regression.
- **Listing fact match:** 100% agreement on make/model/year/trim/mileage/price with the source.
- **Recommendation relevance:** NDCG/CTR proxy ≥ baseline.

**Rollout gates (post-deploy)**
- Canary at 5% → 25% → 100%, auto-rollback if groundedness, error rate, or latency breach the thresholds for N minutes.

Treat the numbers as starting points and calibrate them to your baseline and risk tolerance.
