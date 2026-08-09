# Track: IaC (Terraform)

Focus: reusable modules, remote state discipline, multi-environment structure, and policy enforcement. Use S3 + DynamoDB (or Terraform Cloud) for remote state on every project here — local state is a teaching anti-pattern past project 1.

---

## Project 1 — Every engineer clicks out their own VPC and no two look the same

**Scenario:** New environments get their own hand-clicked VPC in the console. One's missing a NAT gateway, another has mismatched CIDR ranges that later collide during a VPC peering attempt. You're asked to make VPC creation boring and consistent.

**Why it matters:** A parameterized, reusable Terraform module is the fix for "every environment is a little different" — and this is usually the first real module anyone writes, so getting the input/output interface right matters more than the resources inside it.

**Timeline (~12h):**
- 3h — design the module interface first: what inputs (CIDR, AZ count, NAT yes/no), what outputs (subnet IDs, route table IDs)
- 5h — build the module: VPC, public/private subnets across AZs, IGW, NAT, route tables
- 2h — set up remote state (S3 backend + DynamoDB lock table) — do this for real, not local state
- 2h — instantiate the module twice with different inputs, prove both come up cleanly and `terraform destroy` cleanly

**Approach:** Write the `variables.tf` and `outputs.tf` before the resources — designing the interface first is what makes it actually reusable instead of just "the VPC code, parameterized after the fact."

**Deliverables to document:**
- The module's variables/outputs as the "API" you designed
- Two environments instantiated from the same module with a diff of just their `.tfvars`
- Write-up: what you chose to make configurable vs. fixed, and why

---

## Project 2 — Dev, staging, and prod all live in one Terraform state file

**Scenario:** All three environments are managed from a single `main.tf` with `count` and conditionals distinguishing them. Someone ran `terraform apply` intending to touch dev and it planned changes against prod too. Nobody got hurt this time.

**Why it matters:** Environment isolation (separate state per environment, whether via workspaces or directory-per-env) is what makes "I meant to apply to dev" structurally impossible instead of a discipline problem — and the CI plan/apply pipeline on top is what makes prod changes reviewable before they happen.

**Timeline (~14h):**
- 3h — restructure into isolated environments (pick directory-per-env or workspaces, document why)
- 3h — separate remote state per environment (separate S3 keys or workspaces with the same backend)
- 4h — CI pipeline: `terraform plan` posted as a PR comment on every change, `terraform apply` only on merge, and only for the environment that actually changed
- 2h — prove isolation: apply a change to dev, confirm prod's plan shows zero changes
- 2h — write up

**Approach:** If you pick workspaces, be honest in the write-up about their real limitation (shared backend config, easy to `terraform apply` in the wrong workspace by accident) versus directory-per-env's tradeoff (duplication). Both are defensible; show you understand the trade.

**Deliverables to document:**
- The CI plan-on-PR comment, real output
- Proof dev and prod are provably isolated (a dev-only change with an empty prod plan)
- Write-up: workspaces vs. directory-per-env, which you chose and the real reason

---

## Project 3 — The full stack, but someone always forgets to update one piece

**Scenario:** A 3-tier app (load balancer, compute, database) has its infra split across manually-run scripts and a couple of partial Terraform files. Deploys require remembering the right order to run four different things. It's slow and error-prone, and drift has crept in — the console shows settings Terraform doesn't know about.

**Why it matters:** A complete, single-source-of-truth stack (VPC + ALB + ASG/ECS + RDS) with a `terraform plan` drift check running in CI is what closes the gap between "infra as code" and "infra as code, except for the parts someone tweaked in the console."

**Timeline (~18h):**
- 3h — reuse/extend your VPC module from project 1 as the network layer
- 4h — ALB + ASG (or ECS service) for the compute tier
- 4h — RDS for the data tier, with secrets pulled from a secrets manager, never hardcoded
- 3h — CI job that runs `terraform plan` on a schedule and fails/alerts if it detects drift
- 2h — deliberately drift something via the console, prove the drift check catches it
- 2h — write up

**Approach:** The drift-detection job is the actual point of this project — build the full stack, but budget real time for proving the drift catch works, not just for standing the stack up.

**Deliverables to document:**
- Full architecture diagram
- The drift-detection CI run catching your deliberate console change
- Write-up: what "single source of truth" actually required giving up (i.e., no more emergency console fixes without a follow-up PR)

---

## Project 4 — The PR that would have created a public S3 bucket, and nobody caught it in review

**Scenario:** A Terraform PR quietly adds a public S3 bucket policy. It passes human review because reviewers are focused on the app logic in the same PR, not scrutinizing every resource block. It gets caught later by an external scanner — embarrassingly, not by your own process.

**Why it matters:** Policy as code (Checkov, tfsec, or OPA/Sentinel for guardrails like "no public S3," "mandatory tags," "no unencrypted RDS") moves these checks from "hope a human notices" to "the pipeline literally cannot merge this."

**Timeline (~10h):**
- 2h — write Terraform that deliberately violates 2-3 common policies (public bucket, missing tags, unencrypted volume)
- 3h — add Checkov or tfsec to CI, confirm it flags all three
- 3h — write one custom policy yourself (Checkov custom check or a simple OPA/Conftest rule) for something specific to your context (e.g., mandatory `owner` tag)
- 2h — fix the violations, prove the pipeline goes green, then re-introduce one to prove it still blocks

**Approach:** Writing at least one custom policy (not just using the defaults) is the part that proves understanding — anyone can install a scanner with default rules.

**Deliverables to document:**
- CI failing on the planted violations, then passing after the fix
- Your custom policy's source
- Write-up: which built-in checks you kept, which you disabled, and why (blindly enabling every default check is its own anti-pattern worth discussing)

---

## Project 5 — Taming an AWS account that was built entirely by hand

**Scenario:** You inherit an AWS account with two years of "ClickOps" history — nothing in Terraform, everything built manually through the console. Leadership wants it under IaC management, but a `terraform destroy` + rebuild isn't an option — it's running real (if small) production traffic.

**Why it matters:** Importing existing, unmanaged infrastructure into Terraform without downtime is a distinctly different (and harder) skill than greenfield IaC — it's also one of the most common real first assignments at a company that's "finally doing IaC properly."

**Timeline (~16h):**
- 2h — pick or build a small "legacy" set of resources by hand in the console (a VPC, an EC2 instance, an S3 bucket) to stand in for the inherited account
- 4h — write the Terraform resource blocks matching what already exists (by hand, or generate a first draft with `terraformer`/`terraform import`-assisted tooling)
- 4h — `terraform import` each resource, run `terraform plan`, and iterate until plan shows zero diff (the state now matches reality exactly)
- 3h — make one real change through Terraform afterward, prove it applies cleanly with no surprise diffs
- 3h — write up the process and the near-misses

**Approach:** The "zero diff" milestone is non-negotiable — if `terraform plan` shows changes right after import, Terraform doesn't actually understand the resource yet, and applying from there risks unintended changes to running infrastructure.

**Deliverables to document:**
- The `terraform plan` output at the "zero diff" milestone
- A real subsequent change applied cleanly
- Write-up: where the import was messy, what you'd tell a team about to do this for real
