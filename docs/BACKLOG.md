# ci-harness backlog

This file tracks work that was open in GitHub Issues here and was closed as not planned on 2026-10-07, so the issue queue could reach zero.

Every issue open in this repository on 2026-10-07 is listed, newest first, with nothing added and nothing dropped. The issue bodies are not edited. The summaries below are ours, written from the bodies.

To restart an item, reopen the linked issue, or open a new one, and delete its section here.

## Issues closed on 2026-10-07

### #20 — research: see whether Dagger can shrink the CI harness

- Issue: https://github.com/rylee-bee-labs/ci-harness/issues/20
- Opened: 2026-10-06 · Labels: none
- Status on 2026-10-07: closed as not planned on 2026-10-07 — tracked here

The study that answered this recommends **rejecting** Dagger. It never merged, so it is not in this tree. Read it in the closed [PR #21](https://github.com/rylee-bee-labs/ci-harness/pull/21), as `docs/research/2026-10-06-dagger-vs-ci-harness.md`.

The issue asks whether Dagger could move repeatable pipeline execution out of GitHub workflow YAML while ci-harness keeps the estate-specific parts. It asks for a bake-off on one existing reusable workflow with meaningful logic, rather than a general comparison. Migrating estate CI is not part of the research.

- **Boundary to keep:** ci-harness owns shared CI and golden paths, plus the narrow Project Home reporting boundary. GitHub Actions may stay the trigger and orchestrator even if execution moves. Project Home stays the task and approval authority.
- **Maturity counts:** Dagger's own docs ship as 1.0-beta, and churn is expected.
- **Decision rule:** recommend adoption only if real ci-harness workflow or script logic can be deleted or substantially simplified. Reject it if the result is GitHub YAML calling Dagger calling the same scripts.

Next step, when this is picked up: re-read the study's conclusion in PR #21 before commissioning any fresh bake-off.

### #19 — observability: emit OpenTelemetry CI/CD traces and propagate estate context

- Issue: https://github.com/rylee-bee-labs/ci-harness/issues/19
- Opened: 2026-10-06 · Labels: none
- Status on 2026-10-07: closed as not planned on 2026-10-07 — tracked here
- Status on 2026-12-22: the main part is built, two smaller parts are not

The main part has been built since this was parked: every template now emits a pipeline span and a job span through `scripts/otel-span.sh`. See "Telemetry" in [agent-reference.md](agent-reference.md#telemetry). An early version was proven once, by hand, on 2026-10-06: one trace followed a task from a worker, through CI, to the task board.

Two smaller parts were never built: passing trace context to the scripts a workflow launches, and linking logs to traces. The trace receiver was switched off on 2026-11-18, so more telemetry would have nowhere to go.

The issue asks ci-harness to emit OpenTelemetry traces for CI/CD and to propagate estate context.

- **Vocabulary:** adopt the OpenTelemetry release-candidate CI/CD semantic conventions for pipeline runs, task runs, metrics and logs, rather than inventing a private one.
- **Prototype:** one reusable workflow instrumented end to end. It represents the pipeline run, the task or job run, repository, ref, revision, outcome, duration and runner class, plus Project Home task correlation when a caller supplies it.
- **Propagation:** pass W3C trace context into called reusable workflows and into any scripts the workflows launch.

Next step, when this is picked up: confirm the CI/CD semantic conventions have left release-candidate before adding any telemetry vocabulary. Decide whether to build or formally drop each of the two unfinished parts.

### #18 — Add reusable Grype vulnerability scanning beside SBOM generation

- Issue: https://github.com/rylee-bee-labs/ci-harness/issues/18
- Opened: 2026-10-05 · Labels: none
- Status on 2026-10-07: closed as not planned on 2026-10-07 — tracked here

The issue asks for a reusable Grype vulnerability-scanning workflow in ci-harness, rather than one reimplemented per repo. Three tools split the job:

- Renovate decides what can be updated.
- Syft reports what is present, as a software inventory (SBOM).
- Grype reports which known vulnerabilities affect that inventory.

The workflow should scan a Syft-generated SBOM, a caller-provided path, or optionally a built image. It prefers the SBOM when one already exists. It requires:

- a pinned Anchore/Grype implementation, with pins recorded in `pins/ACTIONS.md`
- a configurable severity cutoff, and support for only-fixed
- a portable machine-readable report, preferring SARIF for findings while keeping raw or JSON output available

The SBOM generation in #17 is the preferred input, so it comes first.

Next step, when this is picked up: land the SBOM generation it consumes first, then scan that artifact.

### #17 — Add reusable Syft SBOM generation to the estate golden path

- Issue: https://github.com/rylee-bee-labs/ci-harness/issues/17
- Opened: 2026-10-05 · Labels: none
- Status on 2026-10-07: closed as not planned on 2026-10-07 — tracked here

The issue asks for a reusable Syft-backed workflow that generates an SBOM (a software inventory), so that step is standard alongside Renovate and not duplicated across repositories. It generates the SBOM from a caller-provided path, a built image, or both.

- **Format:** CycloneDX JSON by default, unless there is a strong compatibility reason to prefer SPDX.
- **Pins:** a pinned Anchore/Syft implementation, with pins kept in `pins/ACTIONS.md`.
- **Permissions:** no write permissions for the common read-only case. Uploading the SBOM as a workflow artifact is optional.
- **Runners:** it must work on GitHub-hosted and on the existing self-hosted runners.
- **Proof:** it must ship a real self-smoke fixture in ci-harness.
- **Outputs:** expose useful ones, such as artifact path and status, without making callers depend on internal details.

Scanning the resulting SBOM for vulnerabilities is the follow-on work in #18.

Next step, when this is picked up: write the self-smoke fixture and the CycloneDX JSON default before wiring any caller.
