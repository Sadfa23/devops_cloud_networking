# Track: DevOps

Focus: the glue work — containers, observability, config/secrets hygiene, and incident response. This track is where "it works on my machine" problems get systematically eliminated.

---

## Project 1 — "Works on my machine" is now a running joke on the team

**Scenario:** A legacy app runs differently for every developer depending on their local Node/Python/Ruby version, OS, and whatever they installed two years ago. Onboarding a new hire takes two days just to get the app running.

**Why it matters:** Containerizing an existing app (not a greenfield one) surfaces every hidden assumption the app made about its host — this is the actual skill, not just writing a Dockerfile from scratch for a hello-world app.

**Timeline (~12h):**
- 3h — pick a real (or realistic) app with actual dependencies, get it running locally the "old way" first so you feel the pain
- 4h — write a multi-stage Dockerfile, fix whatever breaks (file paths, env vars, missing system libs)
- 3h — docker-compose for local dev parity (app + its dependency, e.g. a database)
- 2h — document the exact list of hidden assumptions you found

**Approach:** Don't reach for a base-image tutorial — start from the app's actual failure output and work backward. The hidden-assumptions list is the deliverable that proves you understand containerization, not just Docker syntax.

**Deliverables to document:**
- The list of "hidden assumptions" the app made about its host, and how you fixed each
- Image size before/after multi-stage optimization
- Write-up: onboarding time old way vs. new way

---

## Project 2 — On-call is drowning in alerts and starting to ignore pages

**Scenario:** The existing "monitoring" is a handful of CPU/memory alerts that fire constantly and mean nothing. On-call has started muting the channel. Something will eventually break for real and nobody will notice.

**Why it matters:** This is the classic alert-fatigue failure mode. The fix isn't "more monitoring," it's fewer, better, SLO-based alerts tied to user-facing symptoms instead of infrastructure noise.

**Timeline (~16h):**
- 4h — stand up Prometheus + Grafana against a sample app (docker-compose is fine)
- 3h — instrument the app with basic metrics (request rate, error rate, latency)
- 4h — define 1-2 SLOs (e.g., "99% of requests succeed in under 300ms") and build alerts off SLO burn rate, not raw CPU
- 3h — Alertmanager routing (one noisy CPU alert silenced, one SLO alert wired to actually page)
- 2h — write the "why we alert on this and not that" doc

**Approach:** Build the noisy version first (alert on CPU > 80%) and prove it fires constantly and uselessly under normal load — then replace it. The contrast is the point.

**Deliverables to document:**
- Screenshot of the old noisy alert firing on normal traffic
- The SLO-based alert definition and its rationale
- Write-up: alert fatigue, why it happens, how SLO-based alerting fixes it

---

## Project 3 — Pods keep getting OOMKilled and nobody set resource limits

**Scenario:** A service on Kubernetes is randomly restarting in prod. Digging in, `kubectl describe pod` shows `OOMKilled`, and it turns out no one ever set resource requests/limits — the scheduler's been guessing.

**Why it matters:** Resource requests/limits, liveness/readiness probes, and HPA are the baseline production-readiness checklist for anything on k8s — and getting requests vs. limits wrong (or probes that don't reflect real health) is one of the most common causes of "mysterious" prod instability.

**Timeline (~14h):**
- 3h — deploy a sample app to a local cluster (kind/minikube) with no resource limits, deliberately reproduce OOMKill under load
- 3h — set correct requests/limits based on observed usage, not guesses
- 3h — add real liveness/readiness probes (not just "is the process alive")
- 3h — add an HPA and load test to prove it scales the pod count, not just survives
- 2h — write up the before/after

**Approach:** Reproduce the failure first (undersized limits + a load generator) so the fix has a before/after, not just a config change with no evidence it mattered.

**Deliverables to document:**
- `kubectl describe pod` output showing OOMKilled, then the fixed version staying healthy under the same load
- HPA scaling event captured during a load test
- Write-up: requests vs. limits, why probes matter, what "readiness" should actually check

---

## Project 4 — Practice the incident before you're in one

**Scenario:** Your team has never actually run an incident response — no runbook, no defined roles, no postmortem template. The first real outage is going to be chaos by default. You're asked to run a fire drill.

**Why it matters:** Incident response is a practiced skill, not a document that sits unread. A blameless postmortem process is what turns outages into organizational learning instead of finger-pointing.

**Timeline (~10h):**
- 2h — pick a target system (reuse one from an earlier project) and write a minimal runbook (how to check health, common failure modes, who/what to page)
- 2h — inject a real failure (kill a process, fill a disk, cut a dependency) without telling yourself in advance exactly what
- 3h — respond using only the runbook — diagnose, mitigate, restore, timestamp everything
- 3h — write a blameless postmortem: timeline, root cause, contributing factors, action items (no "human error" as a root cause)

**Approach:** The injected failure should be a surprise even to you — script a random one from a pool of 3-4 options so you're genuinely diagnosing, not performing a rehearsed script.

**Deliverables to document:**
- The runbook (before)
- The incident timeline with real timestamps
- The full postmortem, written to the standard you'd want from a teammate

---

## Project 5 — A secret leaked in git history and now everyone's rotating keys

**Scenario:** Someone finds an AWS access key hardcoded in a config file that's been in the repo for 8 months. It's already been rotated, but the question now is how to make sure this can't happen again — and how to clean the history.

**Why it matters:** Secrets-in-git is one of the most common real-world breach vectors (scanners troll public and even private repos constantly), and "we rotated it" without fixing the process guarantees a repeat.

**Timeline (~12h):**
- 2h — deliberately commit a fake secret to a scratch repo to see what a scanner catches
- 3h — set up pre-commit secret scanning (gitleaks or similar) so it's caught before commit, not after
- 3h — migrate any real hardcoded config to a secrets manager (AWS Secrets Manager, or Vault if you want the harder version) and load at runtime
- 2h — practice cleaning a secret from git history (`git filter-repo` or BFG) on the scratch repo
- 2h — write up prevention vs. remediation

**Approach:** Do the history-rewrite on a throwaway repo only — never practice destructive history rewriting on anything real. The point is understanding why rotation alone isn't enough (the secret is still in every clone/fork's history).

**Deliverables to document:**
- The pre-commit hook blocking a fake secret
- Before/after of the app loading config from a secrets manager instead of a file
- Write-up: why rotating the key isn't sufficient, what full remediation actually requires
