# Track: DevSecOps

Focus: shifting security left into the pipeline and everyday workflow, instead of it being a gate bolted on at the end. Every project here should produce something that fails a build or flags a real finding — not just a tool installed and never wired to anything.

---

## Project 1 — The vulnerable dependency that shipped because nobody was looking

**Scenario:** A post-incident review discovers the app has been running with a dependency that had a known critical CVE for four months. Nobody was scanning for it — code review checks logic, not CVE databases.

**Why it matters:** SAST + dependency/SBOM scanning wired as a hard CI gate is the baseline shift-left control. The skill isn't running the scanner once — it's making the build actually fail and stay failed until it's fixed.

**Timeline (~12h):**
- 2h — pick a sample app, deliberately pin a dependency with a known CVE
- 3h — add Semgrep (SAST) to CI, tune out noise so it's actually actionable
- 3h — add Trivy or Grype for dependency/image scanning, generate an SBOM (CycloneDX or SPDX)
- 2h — wire both as hard gates — the build must fail on the planted CVE
- 2h — fix the dependency, prove the build goes green

**Approach:** Start permissive (report-only) to see real signal-to-noise, then flip to blocking once you've tuned thresholds — going straight to blocking on defaults usually just trains people to ignore the pipeline.

**Deliverables to document:**
- The build failing on the planted CVE, then passing after the fix
- The generated SBOM
- Write-up: how you tuned severity thresholds and why

---

## Project 2 — The API key that lived in git for eight months

**Scenario:** Same root cause as the DevOps track's secrets project, but here the assignment is prevention infrastructure, not incident remediation: nobody wants to be the person who has to explain a leaked key in a public repo again.

**Why it matters:** Pre-commit secret scanning + CI-side secret scanning is a two-layer control (developer machine and pipeline) — relying on just one leaves a gap either for people who skip hooks or for the interval before a hook is installed org-wide.

**Timeline (~10h):**
- 2h — install gitleaks (or trufflehog) as a pre-commit hook on a scratch repo
- 2h — prove it blocks a fake secret locally
- 3h — add the same scan as a required CI check (covers anyone who bypasses the local hook with `--no-verify`)
- 2h — practice full remediation on a planted secret: rotate + purge from history (`git filter-repo`)
- 1h — write up the two-layer model

**Approach:** Only ever do history-rewriting on a disposable scratch repo — this is destructive and irreversible on anything shared.

**Deliverables to document:**
- Pre-commit hook blocking a fake secret, and a second fake secret still getting caught by the CI-side check after bypassing the hook
- The history-purge before/after
- Write-up: why relying on one layer alone fails in practice

---

## Project 3 — The container that runs as root with every capability enabled

**Scenario:** A security review of your (or a sample) containerized app finds it runs as root, with a full OS base image, no seccomp restrictions, and no admission control stopping the next team from doing the same thing.

**Why it matters:** Container hardening (non-root, minimal base image, dropped capabilities) plus admission control (OPA Gatekeeper / Kyverno) that *enforces* it cluster-wide is the difference between "we wrote a best-practices doc" and "it's actually impossible to deploy an insecure pod."

**Timeline (~16h):**
- 3h — take an existing Dockerfile (yours from an earlier project, or a sample) running as root with a bloated base image
- 3h — harden it: distroless or minimal base, non-root user, dropped capabilities, read-only filesystem where possible
- 3h — sign the hardened image with cosign
- 4h — install Kyverno (or OPA Gatekeeper) on a local cluster with a policy that rejects root containers and unsigned images
- 3h — prove it: deploy the old insecure image, watch it get rejected; deploy the hardened one, watch it succeed

**Approach:** Do the "prove rejection" step for real — a policy you haven't watched actually block a bad deploy is a policy you don't know works.

**Deliverables to document:**
- Image size and attack surface before/after hardening
- The admission controller rejecting the insecure image, with the exact error
- Write-up: defense in depth here — hardening alone vs. hardening + enforcement

---

## Project 4 — The IAM policy nobody can explain anymore

**Scenario:** An AWS account audit turns up an IAM policy granting `"Action": "*", "Resource": "*"` to a service role that only ever needs to read from one S3 bucket. Nobody remembers why it was set that broad, and nobody's confident tightening it won't break something.

**Why it matters:** Least-privilege IAM auditing — finding over-permissioned roles and safely narrowing them — is one of the highest-leverage, most requested DevSecOps skills, because almost every real AWS account has this problem and almost nobody has time to fix it manually.

**Timeline (~14h):**
- 2h — set up a test AWS account/sandbox with 2-3 deliberately over-permissioned IAM roles used by real (small) workloads
- 3h — use IAM Access Analyzer / CloudTrail-based actual usage (`generate-service-last-accessed-details`) to see what the role *actually* uses
- 4h — write a script (boto3) that compares granted permissions vs. actually-used permissions and outputs an over-permission report
- 3h — narrow one policy based on the findings, redeploy, confirm the workload still functions
- 2h — write up the before/after risk

**Approach:** Use CloudTrail/Access Analyzer data, not guesswork — the whole point is deciding based on evidence of actual usage, which is also what you'd have to defend in a real review.

**Deliverables to document:**
- The over-permission report (granted vs. used)
- The narrowed policy JSON, before/after
- Write-up: how you validated nothing broke after tightening

---

## Project 5 — The leaked key that triggered a crypto-mining bill

**Scenario:** An AWS access key gets accidentally pushed to a public GitHub repo. Within minutes, automated scanners find it and start spinning up EC2 instances for crypto-mining. You're asked: how fast could this have been detected and stopped automatically, without a human needing to be awake?

**Why it matters:** This is one of the most common real breach patterns for small AWS accounts, and it's genuinely automatable — CloudTrail-driven detection + an automated Lambda response is the pattern security teams actually build for this exact scenario.

**Timeline (~14h):**
- 2h — set up CloudTrail + EventBridge in a sandbox account
- 4h — write a Lambda that triggers on suspicious IAM/EC2 activity patterns (e.g., a burst of `RunInstances` calls from a key that normally never does that, or any activity from a specific "leaked" test key)
- 3h — automated response: the Lambda disables the offending IAM key and optionally stops the instances
- 3h — simulate it: use a disposable test key, deliberately trigger the pattern, watch the automated response fire
- 2h — write up detection time and response time

**Approach:** Never use a real production key for this — use a disposable IAM user created solely for the simulation, and delete it afterward. This project is about detection/response speed, not about actually being vulnerable during the test.

**Deliverables to document:**
- Timeline: trigger → detection → automated remediation, with real timestamps
- The Lambda code and the EventBridge rule
- Write-up: what this catches, what it doesn't (e.g. a sophisticated attacker disabling logging first), and what layered defense would add
