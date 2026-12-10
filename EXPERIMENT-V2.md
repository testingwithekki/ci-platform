# QA platform v2 experiment log

On 2026-09-19 and 2026-09-20, the three public QA team repositories executed Playwright TodoMVC suites on **QA platform v2** using one-job, just-in-time (JIT) Compute Engine runners orchestrated by the Cloud Run controller (`controller/`) and provisioned via Terraform (`infra-v2/`). All timestamps below are UTC and sourced directly from GitHub Actions job records.

## Setup

- **Repositories:** [team-create](https://github.com/testingwithekki/team-create), [team-filter](https://github.com/testingwithekki/team-filter), and [team-persistence](https://github.com/testingwithekki/team-persistence).
- **Reusable workflow:** [`ci-platform/.github/workflows/playwright-v2.yml`](.github/workflows/playwright-v2.yml) (`mcr.microsoft.com/playwright:v1.63.0-noble`), triggered manually via `workflow_dispatch`.
- **Control plane:** Cloud Run controller (`qa-v2-runner-controller`, `min_instance_count = 0`), Cloud Tasks (`qa-v2-runner-events`), Firestore capacity state (`MAX_RUNNERS = 2`), Cloud Scheduler 5-minute reconciler, and per-job Secret Manager JIT secrets.
- **Runners:** Ephemeral `e2-standard-2` Compute Engine VMs in runner group `qa-platform-v2`, named per job (`qa-v2-<id>`), self-terminating after one job with a 45-minute hard VM lifetime.
- **Private report archives:** Three per-team private Cloud Storage buckets written via GitHub OIDC and GCP Workload Identity Federation (no static service-account keys).

## Live runs and timings

Queue time (`started_at - created_at`) on autoscaled v2 runs includes webhook delivery, Cloud Task dispatch, Firestore slot reservation, JIT secret creation, GCE VM cold boot, Docker install, and SHA-256-verified runner bootstrap. Run time (`completed_at - started_at`) includes pulling the Playwright container image on a fresh VM, `npm ci`, running tests, uploading GitHub artifacts, and archiving HTML reports + traces to GCS via GitHub OIDC.

| Scenario | Team and run | Runner name | Created | Started | Completed | Queue / Boot | Run | Total | Result |
| --- | --- | --- | --- | --- | --- | ---: | ---: | ---: | --- |
| Manual 1-job baseline (WIF + GCS check) | [Create #35456578218](https://github.com/testingwithekki/team-create/actions/runs/35456578218) | `qa-v2-manual-260919235615` | 16:57:45 | 16:57:47 | 16:58:54 | 2 s | 67 s | 69 s | Passed |
| 3-team burst (slot 1) | [Create #35475905027](https://github.com/testingwithekki/team-create/actions/runs/35475905027) | `qa-v2-105985002211` | 23:21:38 | 23:23:08 | 23:24:32 | 90 s | 84 s | 174 s | Passed |
| 3-team burst (slot 2) | [Persistence #35475905279](https://github.com/testingwithekki/team-persistence/actions/runs/35475905279) | `qa-v2-105985001633` | 23:21:36 | 23:23:13 | 23:24:44 | 97 s | 91 s | 188 s | Passed |
| 3-team burst (queued beyond cap) | [Filter #35475904800](https://github.com/testingwithekki/team-filter/actions/runs/35475904800) | *(unassigned)* | 23:21:37 | — | 23:27:42 | — | — | — | Cancelled |
| Parallel failure + archive (team 1) | [Create #35476205913](https://github.com/testingwithekki/team-create/actions/runs/35476205913) | `qa-v2-105985771336` | 23:28:13 | 23:29:57 | 23:31:32 | 104 s | 95 s | 199 s | Failed (test step) |
| Parallel failure + archive (team 2) | [Filter #35476206259](https://github.com/testingwithekki/team-filter/actions/runs/35476206259) | `qa-v2-105985772085` | 23:28:13 | 23:30:13 | 23:31:58 | 120 s | 105 s | 225 s | Failed (test step) |
| Post-failure recovery | [Filter #35476479106](https://github.com/testingwithekki/team-filter/actions/runs/35476479106) | `qa-v2-105986486435` | 23:34:14 | 23:35:42 | 23:37:09 | 88 s | 87 s | 175 s | Passed |
| Hardened controller check (2026-09-20) | [Filter #35488147751](https://github.com/testingwithekki/team-filter/actions/runs/35488147751) | `qa-v2-106018190528` | 04:03:14 | 04:04:44 | 04:06:11 | 90 s | 87 s | 177 s | Passed |
| Hardened controller check (2026-09-20) | [Filter #35488419630](https://github.com/testingwithekki/team-filter/actions/runs/35488419630) | `qa-v2-106018917150` | 04:09:25 | 04:10:48 | 04:12:07 | 83 s | 79 s | 162 s | Passed |

## Key observations

1. **Cold-start vs. warm-VM tradeoff (v1 vs. v2):**
   - In [v1 (`EXPERIMENT.md`)](EXPERIMENT.md), a warm persistent VM ran a single team suite in **14 s** once the container image was cached, but serialized all teams onto one host and shared filesystem/kernel state across repositories.
   - In **v2**, provisioning a clean VM from scratch, installing Docker, bootstrapping the SHA-256-verified JIT runner, and pulling the Playwright image takes **~83–97 s** boot + **~79–91 s** execution (~2.7–3.1 minutes end-to-end). Building a pre-baked golden VM image with Docker and the Playwright image cached is the clear next optimization to cut startup latency.
2. **Strict capacity cap & real-world bug discovery:**
   - During the 3-team burst at `23:21 UTC`, the controller provisioned **exactly two** VMs (`qa-v2-105985002211` and `qa-v2-105985001633`) and held the third job (`team-filter`) without exceeding `MAX_RUNNERS = 2`.
   - Testing this live exposed a subtle GitHub Actions scheduling nuance: GitHub can assign any matching runner to any eligible queued job, so correlating completion strictly by `workflow_job.id` can miss the lease if runner-to-job assignment swaps. That finding led directly to PR [#9](https://github.com/testingwithekki/ci-platform/pull/9) (*correlate completion by assigned `runner_id`*) and PR [#10](https://github.com/testingwithekki/ci-platform/pull/10)–[#12](https://github.com/testingwithekki/ci-platform/pull/12) (*Cloud Tasks dispatch, OIDC task auth, runner diagnostics chunking, and Cloud Run scaling drift fix*).
3. **Failure durability without a persistent host:**
   - On the deliberate failure run ([Create #35476205913](https://github.com/testingwithekki/team-create/actions/runs/35476205913)), `Run Playwright tests` failed as expected, while all four post-test steps (`Upload GitHub report and traces`, `Authenticate for private report archive`, `Archive HTML report in Cloud Storage`, and `Archive traces in Cloud Storage`) succeeded.
   - The subsequent recovery run ([Filter #35476479106](https://github.com/testingwithekki/team-filter/actions/runs/35476479106)) booted a brand-new JIT VM (`qa-v2-105986486435`) and passed cleanly with zero leftover state.

## Automated verification gates

- Controller unit tests (`controller/test/*.test.js`): **15/15 passing** via `npm test` (`node --test`), covering raw-body HMAC verification, RS256 GitHub App JWT generation, repo/branch/installation allowlists, delivery-ID Cloud Tasks deduplication, 2-slot queueing and drain behavior, preservation mode, and immutable 40-char bootstrap commit validation.
- Infrastructure validation: `terraform fmt -check -recursive` and `terraform validate` in `infra-v2/`.
