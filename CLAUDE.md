# CLAUDE.md

For NIM error ownership, assert closure before test fallback cleanup. Cover both
OSError and RuntimeError cleanup failures; do not swallow BaseException. A clean
benchmark-module run does not establish combined-suite acceptance: inherited
ModelClient cleanup remains owned by #1140. See the NIM doctoring record.

Optimizer means must not replace ordered `score_observations`. Reuse the shared
scoring boundary and preserve existing selection semantics until the separate
applicable-evaluator contract is resolved; see the optimizer recovery runbook.

For optimizer batch validation and installed-test setup, read
`docs/doctoring/optimizer_score_recovery.md`. Match task/result counts before
scoring and preserve usage on failure; batch fixtures must select route mode.
Passing this boundary does not establish psychometric calibration eligibility.

Artifact pin changes must retain paths, retention, failure handling and trigger
locks. Run actionlint and the NIM workflow contracts; local success is not
artifact publication proof. See `docs/doctoring/artifact_runtime_migration.md`.

Read `docs/doctoring/kpi_stack_integration.md` before changing cache measurements.
One admission may contain cached and uncached items: finalize cache-only status
at request close, retain failures and isolate request context. The runbook owns
reproduction, native prerequisites and separate installed-package evidence.

Batch request lineage evidence and unresolved registry failure semantics live
in `docs/doctoring/batch_request_lineage.md`; HTTP 201 alone does not establish
durable lineage. Preserve job-scoped item IDs and original submission identity.

See `docs/doctoring/workflow_request_link.md` for request-to-workflow correlation
tests, cache semantics, and the distinction between in-memory and durable outcomes.

For trace HTTP regressions, distinguish the test client's HTTPError from the
server's serialized authorization failure. The test owns response/listener
cleanup. Exact-head RED/GREEN and remaining strict failures are recorded in
`docs/doctoring/http_test_resource_lifecycle.md` under the trace successor.

For HTTP test cleanup, reuse response context managers and explicit server
closure. Test-resource fixes do not prove production transport closure; follow
`docs/doctoring/http_test_resource_lifecycle.md` and preserve its unresolved
expanded-suite evidence boundary.

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Read AGENTS.md first

LaRT count-encoding work is owned by the [upstream patch and handoff](docs/doctoring/lart_measurement_review.md#upstream-patch-handoff).
Reuse its commands and distinguish scalar contract checks, real dataframe
loading and unverified estimator integration; do not reapply a pseudocount.

Decision receipt startup remains explicit opt-in; reuse builder validation and
do not infer complete KPI coverage from the bounded export. See the
[entrypoint runbook](docs/doctoring/decision_receipt_integration.md#supported-entrypoint-repair-2026-09-12)
for the exact-head ownership audit and warning-sensitive test results.

For title-only research citations, verify and register the persistent identifier
in the source document and paper inventory. Passing DOI discovery does not prove
full bibliography coverage; see the KPI runbook's citation reconciliation.

For autonomous experiments, also read and maintain
[the single KPI runbook](docs/doctoring/autonomous_kpi_runbook.md).
It records commands, environment limits, failed interpretations, and evidence
boundaries. Do not restart a live numerical test because polling is silent or
claim customer improvement from synthetic recovery. Use the independently
verifiable owner/consumer sequence recorded there instead of waiting for all
foundation releases before developing a port.

Equivalent model-group endpoints may race only through the normalized, explicit
endpoint-equivalence contract. Preserve modality validation, bounded concurrency,
deadline, cancellation/drain provenance, and honest duplicate-cost evidence.

`AGENTS.md` is the canonical, tool-agnostic agent operating guide for this repo. Read it fully and follow its guardrails before making changes. In particular:

- **Security gate**: every PR to `main` runs the required Security workflow. A failing Trivy or pip-audit job is a real finding — remediate by bumping the dependency and regenerating `requirements.lock`; never weaken, `continue-on-error`, or disable the gate.
- **KV, not env**: runtime config and provider secrets are resolved from the KV credential registry (`get_credential`), never `os.getenv` at request time. Env is only bootstrap transport into the KV (see `docs/kv-credentials.md`).
- **Org role**: this repo is the org's LLM gateway (cost optimizer + sync/batch routing + upstream load balancing, LiteLLM-plus scope), consumed by `gyeot` and `scopeweave`. As of 2026-08-18, OpenCode/Noema/Strix (the org's CI review pipeline in `ContextualWisdomLab/.github`) are being migrated onto this gateway as their shared backend — see AGENTS.md's "This repo: the org LLM gateway" section for the full policy and scope.
- **Research grounding**: substantive feature/process PRs should attach the relevant papers (PDF when redistribution is permissible, otherwise cite + link + summary) under `docs/papers/` with full citations.
- **Loop-goal execution control**: for all repo PRs and issues, follow AGENTS.md's "Loop-goal execution control" section (structure → Gap → baseline → KPI → experiment order, ledger + Todo discipline, scoped waits, separate branch/worktree for independent work).

This file complements AGENTS.md with commands and architecture; where they differ, AGENTS.md wins.

## Common commands

For missing provider/error correlation, run the focused telemetry and debug-log
tests in `docs/doctoring/provider_request_correlation.md`. A green local producer
test does not prove the central collector preserves the new field.

```bash
# Install (pinned, hash-locked — always this two-step form)
python -m pip install --require-hashes -r requirements.lock
python -m pip install --no-deps -e .

# Full check suite (each test file is a directly runnable script; the
# canonical list is in README.md "Check")
python tests/test_self_check.py
python tests/test_paper_contracts.py
python tests/test_api_contract.py
# ... see README.md for the full list

# Or via pytest (conftest.py excludes the Atheris fuzz/ dir from collection)
python -m pytest tests -q

# Single test
python tests/test_self_check.py
python -m pytest tests/test_self_check.py -q

# Hypothesis property tests (always-on fuzz seams)
python -m pytest tests/fuzz -q

# Atheris coverage-guided fuzzing (Python >= 3.12, needs Clang/libFuzzer)
python fuzz/fuzz_request_body.py -max_total_time=60 fuzz/corpus/request_body

# CLI one-shot completion (mock agents, fully offline)
python -m contextual_orchestrator "your prompt" --agents examples/agents.mock.json

# Serve the OpenAI-compatible API + /admin console
local_token="$(python -c 'import secrets; print(secrets.token_urlsafe(32))')"
python -m contextual_orchestrator --serve --agents examples/agents.mock.json --port 8000 \
  --auth-token "$local_token"

# Loopback-only local dev server (auth disabled; loopback only)
./.superset/run.sh

# Measure orchestration vs single-worker baseline
python -m contextual_orchestrator --eval "prompt one" "prompt two"

# Seed a provider credential into the KV at bootstrap
echo "$OPENAI_API_KEY" | python -m contextual_orchestrator register-credential --name OPENAI_API_KEY --value-stdin

# Reproduce the Trivy security gate locally (against the merge result)
trivy --download-db-only
trivy fs --severity CRITICAL,HIGH --ignore-unfixed .

# Regenerate the runtime lockfile after editing pyproject.toml (never hand-edit hashes)
pip-compile --extra=api --extra=db --generate-hashes --output-file=requirements.lock pyproject.toml
# CI/fuzz requirement .txt files: recompile with the exact `uv pip compile
# --generate-hashes ...` command in each file's header comment
```

CI gates: `.github/workflows/security.yml` (tests, Hypothesis, bounded Atheris, CodeQL, pip-audit on `requirements.lock`, and CycloneDX SBOM; dependency review, Trivy, OSV, and Scorecard run org-centrally) and the org-central OpenCode review pipeline (its pinned tools live in `requirements-opencode-review-ci.txt`: pytest, coverage, and `interrogate` docstring coverage with `fail-under = 80` from `pyproject.toml`).

## What this is

A stdlib-Python lab implementing a single OpenAI-compatible API that routes, delegates, verifies, and synthesizes work across a configurable pool of model agents — plus the org's cost-review and sync-vs-batch routing hub. The core runtime uses the Python standard library plus the selected `cryptography` dependency for field-level PII protection; Hypothesis is used for property tests, while FastAPI/SQLAlchemy/psycopg exist as *optional* extras for the hardened production target.

## Architecture

### Control flow

1. `server.py` (stdlib `BaseHTTPRequestHandler` delivery adapter) authenticates the Bearer token, validates the JSON body, message roles, mode, size, and rate before anything runs.
2. `TaskOrchestrator.complete()` in `orchestrator.py` picks one of two paths:
   - **Fast path (`route`)**: select a single worker for simple or latency-sensitive requests.
   - **Deep path (`conduct`)**: build a natural-language workflow of `thinker → worker → verifier → synthesizer` steps. Each `WorkflowStep` carries an **access list** so a worker sees only the prior outputs deliberately exposed to it.
3. `ModelClient` (infrastructure adapter) executes each step against `mock://` agents (offline, used by tests) or OpenAI-compatible HTTPS providers, with jittered retries for transient errors, failover to the next capability-matched agent, and a per-agent circuit breaker. Provider keys come from the KV via `get_credential`; egress to loopback/private/reserved addresses is blocked.
4. The answer is framed as an OpenAI `chat.completion` (or SSE `chat.completion.chunk` stream). Full orchestration traces are only returned to trusted callers.

### Modules (`contextual_orchestrator/`)

- `orchestrator.py` — the domain heart: `ModelAgent`, `WorkflowStep`, `OrchestrationPolicy`, `ModelClient`, `TaskOrchestrator`, secret/PII redaction, budget enforcement, spend analytics, and the commercial-readiness report generators behind `/api/v1/*`. Domain code stays here until a second implementation forces extraction (see `docs/code_conventions.md`).
- `reasoning_effort_profile.py` — issue #568 role compute catalog and equal-budget true-θ ablation that emits θ̂ and RMSE(θ̂, θ). Production route/conduct defaults stay locked until `production_default_change_allowed`. Buyer next action: `python tests/test_reasoning_effort_profile.py`.
- `server.py` — HTTP delivery adapter and `SecurityConfig`; all request validation lives here.
- `admin.py` — static HTML/CSS/JS for the `/admin` operator console (stays inline while the stdlib HTTP/admin surface remains sufficient).
- `credentials.py` / `kv_config.py` — the KV seam: `get_credential`/`register_credential` over pluggable backends (`InMemoryCredentialBackend` default; pgcrypto-encrypted `PostgresCredentialBackend`, selected via `CONTEXTUAL_ORCHESTRATOR_KV_BACKEND`).
- `cost_ledger.py` / `cost_router.py` / `batch_routing.py` / `token_counting.py` — the cost-review + routing hub: prompt-safe usage ledger with seven attribution dimensions, `RoutingPolicy` (sync vs batch from request hints + KV thresholds), and the [pg-llm-batch](https://github.com/ContextualWisdomLab/pg-llm-batch) batch/embeddings backends (a local in-process backend keeps the standalone path working with no external service).
- `model_discovery.py` — auto-discovers models per KV-registered provider credential (OpenAI, OpenRouter, OpenCode Zen and Go, NVIDIA NIM + its `_SUB` sibling, Bytez) via `discover_all_models`, then ranks discovered models by honest price (`select_top_n_cheapest_discovered_agents`, which `select_bootstrap_discovered_agents` layers provider-diverse selection on top of) for first-boot pool bootstrapping. `OPENCODE_ZEN_API_KEY` is one credential for two independently discovered OpenCode catalogs; review bootstrap must register it explicitly or use the accepted-provider default.
- Tool-bearing chat requests are rejected before dispatch when effective `RoutingPolicy` precedence resolves to batch. Generated planning and non-worker conduct roles suppress caller tools when the client supports that optional scope; structured virtual workers keep them while final synthesis strips them. Grouped and `free_only` structured synthesis records each attempted member once across failure and success. Streaming preserves every pre-byte failed attempt as a trace and usage row, marks unreported usage unavailable, and excludes HTTP 413 from member-health failures. Live Bytez catalog evidence from 2026-09-09 remains degraded: `task=chat` returned zero rows and the other tested list shapes returned HTTP 500.
- `api_contract.py` / `conventions.py` — API-shape and naming-rule enforcement helpers.
- `__main__.py` — the single entry point: CLI completion, `--serve`, `--eval`, and the `register-credential` bootstrap subcommand.

Agent pools are **data, not code**: `examples/agents.mock.json` and `examples/agents.openai.json`. State is in-memory by default; `--state-db PATH` persists runs/audit/analytics to sqlite.

### `conductor/` — context, not code

`conductor/` is the CDD (context-driven development) directory, not a Python package: `product.md` (intent and non-goals), `tech-stack.md` (stdlib HTTP/core rationale plus selected runtime dependencies), `workflow.md` (the TDD/DDD/CDD method and the Ponytail design gate), `tracks.md` (active tracks). Update it when scope, dependencies, workflow, or domain terms change.

## Key conventions

- **Failure attribution**: one Noema caller attempt is not one internal provider
  attempt. Verify deployed revision and request identity; do not mix preflight
  failures with the review request or automatically replay ambiguous timeout/502.
  See [the incident runbook](docs/doctoring/autonomous_kpi_runbook.md#noema-terminal-failure-attribution-2026-09-09).

- **Stacked quality checks**: zero check runs can result from the former
  `pull_request.branches: [main]` filter excluding the PR base. Keep the quality
  trigger unfiltered, run `tests/test_repository_security_metadata.py` and actionlint,
  and verify hosted execution after each new head. Earlier-head results are
  historical, not current approval. Reproduction and limits:
  [owner runbook](docs/doctoring/autonomous_kpi_runbook.md#stacked-quality-trigger-repair).

- **TDD from papers**: paper claims (Fugu, TRINITY, Conductor — see `docs/architecture.md`) become executable contracts in `tests/` *before* implementation changes. Many tests assert doc/API contracts, so behavior changes usually require updating the matching `docs/*.md` in the same PR.
- **Naming**: configurable, API, and DB object names must be lower snake_case with **two or more semantic words** (`agent_pool`, `workflow_run`; never `agent` or `agentPool`). Enforced by `conventions.require_object_name()` and `tests/test_conventions.py`. Paper role values (`thinker`, `worker`, `verifier`, `synthesizer`) are deliberate exceptions.
- **Ponytail design gate**: before adding a dependency or designing a subsystem, research existing libraries and record the decision in `docs/library_research.md`. No new dependency when the stdlib or an already selected library covers the need; no interface or factory until a second real implementation exists.
- **Request attribution**: preserve one effective policy and effort snapshot through execution, final synthesis, cache identity, and saved records. Direct single-role adapters remain compatible. See `docs/doctoring/reasoning-effort-profile.md`; its implementation evidence is Proposed, not a protected release.
- **Honest metrics**: spend/analytics surfaces label estimates (`usage_source`, `measurement_status`) and never fabricate prices — preserve this when touching analytics.
- **Quality boundary**: provider uptime is transport evidence, not answer correctness. Keep it out of quality priors; unchanged counters do not guarantee an unchanged posterior or member order. See the Proposed availability-boundary record in `docs/doctoring/measured-routing-evidence.md`.
- **Fuzz seams**: untrusted-input parsers (request body, agent config, redaction, orchestration) share invariant checks in `fuzz/targets.py`, driven by both Hypothesis (`tests/fuzz/`) and Atheris (`fuzz/`). New parsing seams should get a target there (see `docs/fuzzing.md`).
- **ADR location**: new product-planning decisions live in
  `docs/planning/adrs/NNNN-slug.md`; `docs/adr/` retains the earlier research
  and API decision series and is not renumbered into the planning series.
  Planning filenames use four digits and must be unique across current `main`
  and every open PR. A same-number collision is a rename, not a redesign; the
  executable uniqueness contract lands in PR #848.
- **Cross-session know-how**: see AGENTS.md's "Recurring bug class: hardcoded review-cadence dates" and "Central review sidecar/egress gap (tracked, not yet closed)" sections for lessons learned this cycle before touching `nim_benchmark.py`'s evidence gates or the org's central review sidecar.

## Export validation

For late telemetry logs, close test clients on every path and finish test-owned
handlers inside the log capture scope. Production daemon behavior is unchanged.
See the completion investigation in `docs/doctoring/provider_request_correlation.md`
for the event-controlled reproduction and remaining acceptance limits.

Export validation must distinguish transaction completion from connection
closure and test-body passes from process exit. Reproduction, inherited warning
owners, native build commands, and unverified acceptance boundaries are recorded
in [the export validation runbook](docs/doctoring/request_outcome_export_validation.md).

## Tool-call handoffs

Optimizer score validation is shared by both public optimizers: reject nonfinite
or out-of-range per-task values before aggregation, preserve valid predicates
and completed-call usage. See `docs/doctoring/optimizer_score_recovery.md` for
RED/GREEN, isolated-package evidence and remaining coverage boundaries.

Return worker tool calls before text-answer judging or later workflow roles;
a handoff does not establish completed tool execution or answer quality.
Preserve stream indices and request isolation. Reproduction and release-proof
boundaries are in [the tool fallback runbook](docs/doctoring/TOOL_EXECUTION_FALLBACKS.md#virtual-worker-handoff-regression-2026-09-08).

## HTTP response and test resource ownership

Python 3.14 may report an unclosed resource during a later test or final pytest
cleanup; test-body passes alone are not process success. Keep explicit response
handles in regression tests and assert closure before fallback/backoff. Close a
consumed HTTPError only after diagnostics/classification; preserve caller ownership
when returning the original error. Cleanup failures must not replace the primary
provider failure. Test servers need server_close after shutdown; SQLite fixtures
need transaction exit before close. Never mask production leaks with fake-client
cleanup, warning filters or forced GC. Use the existing project interpreter from
isolated worktrees, record exact head and process exit, and distinguish default
suite success from strict-warning acceptance. Reproduction, discarded experiments,
commands and bounded results: [HTTP resource runbook](docs/doctoring/http_test_resource_lifecycle.md).

## GitHub CLI check polling

- Do not run `gh run watch` or `gh pr checks --watch` concurrently across agents, shells, or repositories. If a long-running watcher is necessary, serialize it: only one active watcher for the shared GitHub account.
- Prefer spaced one-shot `gh pr checks` or `gh run view` calls. Coordinate polling ownership, avoid tight retry loops, and never report an in-progress check as passed.
- Concurrent watcher traffic can trigger GitHub HTTP 403/secondary rate limits. Stop duplicate watchers, respect `Retry-After` or rate-limit reset and back off before retrying; distinguish rate limiting from authorization failure. Do not log out, rotate credentials, or re-authenticate merely because a poll returned 403.
