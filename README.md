# DevOps / Cloud / Network Automation — Mini-Project Track

35 project assignments, 7 tracks × 5 projects each. Every project is scoped to **under 20 hours of focused work** on purpose — the goal is breadth and reps, not one heroic build. Each one isolates a small set of production-relevant concepts, mirrors a scenario an engineer would actually get paged for, and produces something you can write up and post.

## Tracks

| Track | Focus | File |
|---|---|---|
| CI/CD | Pipeline mechanics, gates, promotion strategy | [ci-cd/README.md](ci-cd/README.md) |
| AWS | Core cloud services, IAM, cost/security posture | [aws/README.md](aws/README.md) |
| DevOps | Containers, observability, incident response, config mgmt | [devops/README.md](devops/README.md) |
| Network Automation | Config-as-code for network devices, drift, compliance | [network-automation/README.md](network-automation/README.md) |
| DevSecOps | Shift-left security, secrets, hardening, IAM audit | [devsecops/README.md](devsecops/README.md) |
| IaC (Terraform) | Reusable modules, state, multi-env, policy as code | [iac-terraform/README.md](iac-terraform/README.md) |
| Business Automations | Zero-cost business process automation with measured impact | [production-grade-automations/README.md](production-grade-automations/README.md) |

## How each project is structured

- **Scenario** — the real-world trigger (an incident, an audit finding, a growth problem) framed the way it'd show up in a standup or a postmortem.
- **Why it matters** — the underlying failure mode experienced engineers recognize on sight.
- **Timeline** — a hour-by-hour phase breakdown, always under 20h.
- **Approach** — the shape of the solution, not a step-by-step tutorial. You make the implementation calls; that's the point.
- **Deliverables to document** — what "done" looks like, and what to screenshot/capture *while building* so the blog post writes itself afterward.
- **Stretch (optional)** — not counted in the timeline, only if you're ahead of pace.

## Working strategy (why mini-projects)

Big end-to-end builds die to scope creep and rarely ship. Each project here deliberately isolates 2-4 concepts so you can finish, document, and move on — the portfolio value comes from volume and range, not any single project's size. Do them roughly in order within a track (later ones assume the muscle memory from earlier ones) but tracks themselves are independent — jump around by mood/energy.

## Documentation template (use for every project, keep it consistent for the blog)

1. **The problem** (1 paragraph, scenario framing)
2. **What I built** (architecture diagram or command-line walkthrough)
3. **Decisions & trade-offs** (what you chose and what you deliberately skipped, and why)
4. **What broke** (the real learning — keep the failed attempts, not just the clean final state)
5. **What I'd do differently at scale**

## Evaluation

When you finish a project, hand it back with: repo/branch link, the write-up, and any screenshots/output logs. Evaluation will cover: correctness against the scenario, security posture (least privilege, no hardcoded secrets, no wide-open ingress), whether the timeline held, and documentation clarity — i.e., could a stranger follow your write-up and understand *why*, not just *what*.
