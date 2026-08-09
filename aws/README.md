# Track: AWS

Focus: core managed services, IAM discipline, and the cost/security posture questions an AWS account actually gets judged on. Stay in the free tier where possible — tear down after each project (add a teardown checklist to your write-up).

---

## Project 1 — The static site that's still on a $5/mo VPS with no TLS renewal automation

**Scenario:** A friend's small-business site is served from a single EC2 instance running nginx by hand. It's gone down twice from disk-full logs, and TLS lapsed once because nobody renewed it. You're asked to migrate it to "something that doesn't page you at 2am."

**Why it matters:** S3 + CloudFront is the textbook answer to "serve static content reliably and cheaply" — and doing it with a private bucket + Origin Access Control instead of a public bucket is the detail that separates a tutorial-follower from someone who understands the security model.

**Timeline (~10h):**
- 2h — S3 bucket, block all public access, upload a static build
- 3h — CloudFront distribution with Origin Access Control (not a public bucket policy)
- 2h — custom domain + ACM certificate + Route 53 (or your existing DNS)
- 2h — cache invalidation on deploy (manual first, then scripted)
- 1h — teardown checklist

**Approach:** Bucket stays fully private; CloudFront is the only thing allowed to read it via OAC. Force HTTPS at the distribution level.

**Deliverables to document:**
- Bucket policy showing it denies direct public access
- Before/after latency from a quick curl timing test
- Write-up: what OAC actually prevents vs. a public bucket + "just don't tell anyone the URL"

---

## Project 2 — The MVP backend that has to exist by Friday and can't have a server to patch

**Scenario:** A founder needs a working API (say, a waitlist signup or a simple CRUD app) shipped fast, with no ops overhead, and no idea yet if it'll get 10 users or 10,000.

**Why it matters:** API Gateway + Lambda + DynamoDB is the default serverless stack for exactly this shape of problem — and getting IAM roles scoped per-function (not one fat execution role) is the part people skip under time pressure and regret later.

**Timeline (~14h):**
- 3h — DynamoDB table design (single-table if you're comfortable, separate tables if not — document the choice)
- 5h — 2-3 Lambda functions behind API Gateway (create/read at minimum)
- 2h — per-function IAM roles scoped to only the actions/resources each function needs
- 2h — structured logging to CloudWatch + a basic alarm (error rate)
- 2h — load a small amount of synthetic traffic, watch it in CloudWatch

**Approach:** Resist one shared "LambdaExecutionRole" — write a distinct least-privilege role per function even though it's more YAML. That constraint is the actual lesson.

**Deliverables to document:**
- IAM policy diffs between functions
- A CloudWatch dashboard screenshot
- Write-up: what you'd change before letting this take real traffic

---

## Project 3 — The audit finding: "all instances are in a public subnet with SSH open to 0.0.0.0/0"

**Scenario:** A security review of an existing (simple, single-tier) AWS environment comes back with exactly this finding. You're asked to redesign the network without breaking access for the ops team.

**Why it matters:** Public/private subnet segmentation, NAT for egress, and SSM Session Manager instead of open SSH is the baseline network security posture every AWS environment is expected to have — and it's a favorite audit/interview question because it's cheap to get right and expensive to get wrong.

**Timeline (~16h):**
- 3h — VPC with public + private subnets across 2 AZs
- 3h — NAT gateway for private subnet egress, route tables wired correctly
- 4h — move the app instance to the private subnet
- 3h — replace SSH access with SSM Session Manager (IAM-based, no open port 22 anywhere)
- 3h — verify: security group has zero inbound rules from 0.0.0.0/0, confirm connectivity still works

**Approach:** Build the VPC by hand first (not a module) so the routing actually sinks in, then optionally recreate it in Terraform as a bonus (or save that for the IaC track).

**Deliverables to document:**
- Network diagram before/after
- Security group rules screenshot showing no public SSH
- Write-up: what SSM Session Manager buys you over a bastion host

---

## Project 4 — Black Friday took the site down because it never scaled past one instance

**Scenario:** Traffic spiked 8x during a sale and the single EC2 instance behind a load balancer (or no load balancer at all) fell over. You're asked to make it survive the next spike without needing a human to intervene.

**Why it matters:** ALB + Auto Scaling Group with real health checks is the standard horizontal-scaling answer, and getting the health check semantics right (what actually gets marked unhealthy, and how fast) is where most first attempts get it wrong.

**Timeline (~14h):**
- 3h — ALB + target group in front of an ASG (start with 1-2 instances)
- 3h — launch template with the app baked in (or user-data bootstrap)
- 3h — health check tuned to an actual app endpoint, not just TCP
- 3h — scaling policy driven by CPU or request count, with sane cooldowns
- 2h — load test it (a simple `hey`/`ab`/`k6` run) and watch it scale out live

**Approach:** Deliberately break one instance mid-load-test (kill the process) and confirm the ALB routes around it before the ASG even has to react — that's the health check doing its job.

**Deliverables to document:**
- Screen capture of the scaling event happening during the load test
- CloudWatch graph of instance count over the test window
- Write-up: what scaling policy you chose and why (target tracking vs. step)

---

## Project 5 — Finance asks why the bill tripled, security asks who deleted the bucket, and nobody can answer either

**Scenario:** An AWS account has been running for months with no logging, no budget alerts, and no config history. A bucket got deleted last week and nobody can prove who did it. The CFO also wants to know why costs jumped.

**Why it matters:** CloudTrail (who did what), AWS Config (what changed and when), and Budgets/Cost Explorer alerts (spend visibility) are the three things every real AWS account needs from day one — and their absence is the single most common finding in account audits.

**Timeline (~12h):**
- 3h — enable CloudTrail (org-wide trail, logs to a dedicated S3 bucket with restricted access)
- 3h — enable AWS Config with a couple of managed rules (e.g., no public S3, required tags)
- 3h — set up a Budget with an alert threshold + SNS notification
- 2h — deliberately make a change (delete something, open a security group) and trace it end-to-end through CloudTrail/Config
- 1h — teardown checklist (these services aren't free)

**Approach:** The point isn't the setup, it's the trace: cause a change, then prove you can answer "who did this and when" using only what you configured.

**Deliverables to document:**
- CloudTrail event showing the deliberate change, with actor and timestamp
- Config timeline showing the resource's compliance state flip
- Write-up: what this setup would and wouldn't have caught in a real incident
