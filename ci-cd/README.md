# Track: CI/CD

Focus: pipeline mechanics — gates, promotion, rollback, multi-repo reuse. Assume GitHub Actions unless you prefer GitLab CI/Jenkins; the concepts transfer, keep the same scenario.

---

## Project 1 — The pipeline that lets bad code ship on Fridays

**Scenario:** Your team merges to `main` and deploys manually via SSH + a shell script someone wrote two years ago. Last Friday a broken build went out at 5pm and nobody caught it until a customer did. Leadership wants "a real pipeline" by Monday.

**Why it matters:** This is the single most common CI/CD starting point in the wild — no gate between "merge" and "prod." Every senior engineer has inherited exactly this.

**Timeline (~14h):**
- 2h — pick a sample app (any small API or static site works), get it building locally
- 3h — CI stage: install, lint, unit test, build artifact on every PR
- 3h — branch protection: required status checks, no direct pushes to `main`
- 4h — CD stage: deploy on merge to `main`, gated behind the CI stage passing
- 2h — add a manual approval gate for prod (environment protection rules)

**Approach:** Build it as two workflows (or one with stages): `ci.yml` triggered on PR, `cd.yml` triggered on push to `main` with a `needs:` dependency on CI passing. Use GitHub Environments for the approval gate rather than hand-rolling one.

**Deliverables to document:**
- Screenshot of a PR blocked by a failing check
- Screenshot of the approval gate stopping an auto-deploy
- Write-up: what "shippable" meant before vs. after

**Stretch:** add a Slack/webhook notification on deploy success/failure.

---

## Project 2 — One workflow, six repos, six copy-pasted YAML files

**Scenario:** Your org has 6 microservices, each with a nearly identical 120-line workflow file. A security requirement changes (add a new scan step) and now you're editing 6 files, and two of them drift because someone forgot.

**Why it matters:** Copy-pasted CI config is a maintenance and consistency liability at any team past ~3 repos. Reusable workflows / composite actions are the standard fix, and interviewers ask about this pattern directly.

**Timeline (~10h):**
- 2h — stand up 2-3 toy repos with intentionally duplicated pipeline YAML
- 4h — extract a reusable workflow (`workflow_call`) or composite action for the shared steps
- 2h — parameterize the differences (language, test command, artifact name) via inputs
- 2h — roll it out to all repos, prove a single change propagates

**Approach:** Centralize the reusable workflow in one repo, call it with `uses: org/repo/.github/workflows/shared.yml@main` from the others. Version it with a tag so consumers can pin.

**Deliverables to document:**
- Before/after line count across repos
- The single-PR change that updated behavior everywhere
- Write-up: how you'd version/roll out breaking changes to the shared workflow

---

## Project 3 — Deploy went out, health checks never ran, users hit a 500 page for 20 minutes

**Scenario:** A deploy replaced the running app with a broken build. Nothing caught it because "deploy" meant "push and hope." You've been asked to make bad deploys self-heal instead of paging a human at 2am.

**Why it matters:** This is the case for progressive delivery (canary/blue-green) — decoupling "deploy" from "release" is a core CD maturity signal.

**Timeline (~18h):**
- 3h — containerize a sample app, get two versions running side-by-side locally (docker-compose is fine)
- 4h — build a pipeline stage that deploys the new version alongside the old (blue/green) without cutting traffic
- 5h — add an automated health-check gate (HTTP 200 + basic smoke test) before traffic switch
- 4h — automate rollback: if health check fails post-switch, revert traffic to the previous version
- 2h — document the promotion flow

**Approach:** You don't need Kubernetes for this — a reverse proxy (nginx/Traefik) with two upstreams and a script that flips the active upstream after health checks pass is enough to prove the pattern. If you already know k8s, use two Deployments + a Service selector flip instead.

**Deliverables to document:**
- A recorded (asciinema or screen capture) run where a bad build is auto-rolled-back
- Diagram of the promotion flow
- Write-up: canary vs. blue-green trade-offs, which you picked and why

---

## Project 4 — The image that "works" but nobody knows what's inside it

**Scenario:** Security asks "what's the provenance of the image running in prod?" and the honest answer is "someone's laptop, three months ago, tag `latest`." You need a pipeline that builds, tags, signs, and pushes verifiably.

**Why it matters:** Supply-chain integrity for container images (reproducible builds, immutable tags, signing) is now a baseline expectation, not a nice-to-have — this is the CI/CD side of the SLSA/supply-chain conversation.

**Timeline (~12h):**
- 3h — multi-stage Dockerfile for a sample app, build in CI (not locally)
- 2h — tag with git SHA (never `latest`) and push to a registry (GHCR/ECR/Docker Hub)
- 3h — sign the image with cosign (keyless via OIDC is easiest in GitHub Actions)
- 2h — add a verification step (deploy job refuses to pull an unsigned image)
- 2h — write up the chain of custody

**Approach:** Keep the app trivial — the point is the pipeline plumbing, not the app. Use `cosign sign` in the build job and `cosign verify` as a hard gate before the deploy job runs.

**Deliverables to document:**
- Output of `cosign verify` against your image
- A deliberately unsigned/tampered image failing the gate
- Write-up: what signing does and doesn't protect against

---

## Project 5 — GitOps: the pipeline should never touch prod directly

**Scenario:** Your CD pipeline currently has prod credentials baked into it and pushes directly to the cluster. An auditor flags this as a huge blast-radius risk — a compromised pipeline is a compromised prod.

**Why it matters:** GitOps (pipeline updates a manifest repo; a cluster-side agent pulls and applies) removes push credentials from CI entirely and gives you an auditable, revertible history of every prod change. This is the direction the industry has moved for k8s deployments.

**Timeline (~16h):**
- 3h — set up a local cluster (kind/minikube) and a manifests repo separate from app code
- 4h — install Argo CD or Flux, point it at the manifests repo
- 4h — build the CI pipeline: on app merge, build image, then open/merge a PR to the manifests repo bumping the image tag
- 3h — verify the cluster auto-syncs and prove a manual `kubectl apply` drift gets reverted automatically
- 2h — document the trust boundary change

**Approach:** Two repos minimum: app repo (build/test/push image) and manifests repo (desired state). CI never talks to the cluster — it only edits the manifests repo. The GitOps agent does the pulling.

**Deliverables to document:**
- Diagram showing credentials flow before vs. after (push model vs. pull model)
- A drift-and-auto-revert demo
- Write-up: what attack this actually closes off, and what it doesn't
