# QA CI Platform (`ci-platform`)

A multi-team Playwright CI platform built on **GitHub Actions** and **Google Cloud Platform**, demonstrating the evolution from a single shared self-hosted runner VM (**v1**) to an event-driven, autoscaling, zero-static-credentials **JIT ephemeral runner platform (v2)**.

Three independent team repositories — [`team-create`](https://github.com/testingwithekki/team-create), [`team-filter`](https://github.com/testingwithekki/team-filter), and [`team-persistence`](https://github.com/testingwithekki/team-persistence) — call versioned reusable workflows in this repository instead of duplicating CI logic, running Playwright suites against [Playwright's TodoMVC demo](https://demo.playwright.dev/todomvc/).

---

## v2 Architecture

```mermaid
flowchart TB
    subgraph Callers["Team Repositories"]
        T1["team-create"]
        T2["team-filter"]
        T3["team-persistence"]
    end

    subgraph GHA["GitHub Actions"]
        WF["Reusable Workflow\nplaywright-v2.yml"]
        APP["GitHub App\nworkflow_job webhook"]
    end

    subgraph ControlPlane["GCP Control Plane (Terraform infra-v2/)"]
        CR["Cloud Run Controller\n(Node.js 24, min=0)"]
        CT["Cloud Tasks\n(Delivery-ID dedupe & retries)"]
        FS["Firestore\n(Transactional capacity & state)"]
        SCH["Cloud Scheduler\n(5-min stale-lease reconciler)"]
        SM["Secret Manager\n(Per-job one-use JIT secret)"]
    end

    subgraph Execution["Ephemeral Compute & Storage"]
        VM["One-Job GCE Runner VM\n(e2-standard-2, max 2 active, 45m TTL)"]
        LOG["Cloud Logging\n(qa-v2-runner diagnostics)"]
        GCS["3 Private Per-Team GCS Buckets\n(30-day lifecycle, no public access)"]
    end

    T1 & T2 & T3 -->|workflow_call| WF
    WF --> APP -->|POST /github\nHMAC-SHA256| CR
    CR -->|Enqueue by delivery ID| CT
    CT -->|POST /tasks\nGoogle OIDC| CR
    SCH -->|POST /reconcile\nGoogle OIDC| CR
    CR <-->|Reserve / release slot| FS
    CR -->|Create JIT config secret| SM
    CR -->|Provision VM| VM
    VM -->|Read single JIT secret| SM
    VM -->|Upload bootstrap & runner logs| LOG
    VM -->|GitHub OIDC -> GCP WIF| GCS
```

---

## Evolution: v1 vs. v2

| Dimension | v1 — Shared Persistent Runner | v2 — Ephemeral Autoscaling Platform |
| --- | --- | --- |
| **Reusable workflow** | [`.github/workflows/playwright.yml`](.github/workflows/playwright.yml) | [`.github/workflows/playwright-v2.yml`](.github/workflows/playwright-v2.yml) |
| **Runner lifecycle** | Single persistent GCE VM (`qa-ci-runner`), now disposed | One-job GCE JIT VMs (`qa-v2-*`), max 2 concurrent, self-shutdown + controller deletion + 45m hard TTL |
| **Concurrency & queueing** | Serialized 1 job at a time (measured `1s → 16s → 30s` queue across 3 teams) | Up to 2 parallel VMs; 3rd concurrent job queued in Firestore until a slot frees |
| **Authentication** | Restricted runner group (`qa-playwright`), container isolation | Signed GitHub App webhooks (raw-body HMAC), OIDC-authenticated Cloud Tasks & Scheduler, GitHub OIDC + GCP WIF (zero static keys) |
| **Report storage** | GitHub Actions artifacts (7-day retention) | GitHub Actions artifacts (7-day) **plus** per-team private GCS buckets (30-day lifecycle, repo-ID-scoped write IAM) |
| **Infrastructure as Code** | [`infra/`](infra/) (5 GCP resources, verified full `terraform destroy`) | [`infra-v2/`](infra-v2/) (Cloud Run, Firestore, Cloud Tasks, Scheduler, WIF, custom IAM role, private buckets, logging metrics) |
| **Live evidence** | [`EXPERIMENT.md`](EXPERIMENT.md) (`Rp161.33` GCP spend) | [`EXPERIMENT-V2.md`](EXPERIMENT-V2.md) (passing, failure, recovery, and 2-slot concurrent runs) |

---

## Repository Structure

```text
ci-platform/
├── .github/workflows/
│   ├── playwright.yml           # v1 reusable Playwright workflow (persistent org runner)
│   └── playwright-v2.yml        # v2 reusable workflow (JIT runner + GitHub OIDC GCS archive)
├── controller/                  # Cloud Run autoscaler (Node.js 24, zero-framework, 15 unit tests)
│   ├── src/                     # Webhook HMAC, policy allowlist, Cloud Tasks, Firestore state, GCE/SM client
│   └── test/                    # node --test suite covering security, policy, queueing, idempotency
├── infra/                       # v1 Terraform IaC (VPC, IAP-only SSH, single VM)
├── infra-v2/                    # v2 Terraform IaC (Cloud Run, Firestore, WIF, private GCS, custom IAM)
├── runner-v2/                   # Commit-pinned, SHA-256-verified JIT runner bootstrap + Cloud Logging upload
├── docs/
│   ├── qa-platform-v2.md        # Full v2 architecture, responsibilities, cost controls, and build plan
│   ├── threat-model.md          # Trust boundaries, threat-to-control matrix, and security invariants
│   ├── state-machine.md         # Firestore job lifecycle state machine (Mermaid) & recovery guarantees
│   ├── runbook.md               # Operator troubleshooting guide & key-compromise incident response
│   └── acceptance-test.md       # Automated gates and live publication checklist
├── EXPERIMENT.md                # v1 live run links, queue/run timings, cost, and disposal record
└── EXPERIMENT-V2.md             # v2 live run links, cold-start/run timings, failure & concurrency evidence
```

---

## Key Engineering Highlights

- **Event-Driven Capacity Control (`controller/`):** Accepts signed `workflow_job` webhooks, deduplicates deliveries via Cloud Tasks task names, enforces a strict `MAX_RUNNERS=2` cap inside Firestore transactions, correlates completion by `workflow_job.runner_id`, and reconciles stale leases every 5 minutes via Cloud Scheduler.
- **Zero Static Cloud Credentials (`infra-v2/main.tf`):** Team jobs archive HTML reports and traces to private Cloud Storage buckets using GitHub OIDC + Workload Identity Federation conditioned on numeric organization ID, numeric repository ID, `refs/heads/main`, and the central `playwright-v2.yml` workflow reference.
- **Supply-Chain & Runner Hardening (`runner-v2/jit-bootstrap.sh`):** Bootstrap script reference is validated as a 40-character immutable Git commit SHA; the GitHub Actions runner archive is SHA-256 verified before extraction; one-use JIT config is retrieved from a per-job Secret Manager secret readable only by the runner service account.
- **Automated Verification (`controller/test/`):** 15 unit tests (`node --test`) verifying raw-byte HMAC checks, repository/branch/installation allowlists, duplicate delivery handling, 2-slot queueing and drain behavior, and preservation mode.

```bash
# Run controller unit tests locally (requires Node.js >= 24)
cd controller && npm ci && npm test

# Validate v2 Terraform configuration
cd ../infra-v2 && terraform fmt -check -recursive && terraform validate
```

---

## Documentation & Evidence

| Document | Contents |
| --- | --- |
| [v1 Experiment Log](EXPERIMENT.md) | Live run links, 3-team queueing measurements, failure/recovery proof, GCP cost, and verified teardown |
| [v2 Experiment Log](EXPERIMENT-V2.md) | Live ephemeral JIT runs, cold-boot + execution timings, failure artifact/GCS verification, and 2-slot concurrency evidence |
| [QA Platform v2 Design](docs/qa-platform-v2.md) | Full architecture, run lifecycle, WIF/GCS design, cost controls, and build-in-public roadmap |
| [Threat Model](docs/threat-model.md) | Trust boundaries, threat matrix, accepted lab risks, and 7 security invariants |
| [Controller State Machine](docs/state-machine.md) | Mermaid state diagram, idempotency rules, and multi-layer orphan recovery |
| [Operator Runbook](docs/runbook.md) | Run tracing, stuck-capacity recovery, startup diagnostics, and secret rotation response |
| [Publication Acceptance Test](docs/acceptance-test.md) | Automated gates and live verification scenarios |

---

## Lab Status & Security Notes

- **Public lab guardrails:** Team workflows accept only manual dispatch (`workflow_dispatch`) on v2 (and trusted `main` pushes / manual dispatch on v1) with **no pull-request triggers** so public fork PRs cannot run on self-hosted runners.
- **v1 disposal:** The v1 lab VM and dedicated GCP project (`testingwithekki-qa-ci-lab`) were destroyed on `2026-09-17` (`terraform destroy` confirmed 5 resources removed; billing unlinked and project deleted).
- **v2 lifecycle:** V2 reuses the existing `testingwithekki` project with `min_instance_count = 0` on Cloud Run, no always-on test VMs, and caller workflows kept manual for this public portfolio lab.
