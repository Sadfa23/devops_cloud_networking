# Track: Network Automation

Focus: treating network config as code — backup, drift detection, standardization, compliance. You don't need physical gear: use Containerlab, GNS3, EVE-NG, or vendor virtual labs (Cisco DevNet Sandbox is free and reliable) to get real device CLIs to automate against.

---

## Project 1 — Nobody knows what the switch config looked like before it broke

**Scenario:** A network engineer made a manual change to a core switch to fix an urgent issue, didn't note it anywhere, and three weeks later a different change collides with it and takes down a segment. There's no history to diff against.

**Why it matters:** Automated config backup + version control is the network-engineering equivalent of "commit your code" — the most basic form of change safety, and a huge fraction of networks still don't have it.

**Timeline (~10h):**
- 2h — stand up 2-3 virtual devices (Containerlab with vrnetlab, or GNS3/EVE-NG, or a cloud sandbox)
- 4h — Python (Netmiko/NAPALM) or Ansible script that pulls running-config from each device on a schedule
- 2h — commit each pull to a git repo, so history = diffable change log
- 2h — deliberately make a manual change on a device, run the backup again, show the diff

**Approach:** Use NAPALM if you want vendor-agnostic getters; Netmiko if you want raw CLI control and don't mind vendor-specific parsing. Either is a legitimate choice — document which and why.

**Deliverables to document:**
- A real `git diff` between two config backups showing a manual change
- The script/playbook itself
- Write-up: what this would have caught in the scenario above

---

## Project 2 — Every VLAN was typed in by hand and three switches disagree

**Scenario:** VLANs and interface configs were set up manually across a handful of switches over time by different people. An audit turns up inconsistencies — one switch has a VLAN the others don't, interface descriptions don't match a standard.

**Why it matters:** Idempotent, standardized config push (Ansible network modules) is what turns "tribal knowledge configured by hand" into a repeatable, auditable process — the same maturity jump that server configuration management made a decade ago.

**Timeline (~12h):**
- 2h — deliberately configure 2-3 virtual devices inconsistently (simulate the drift)
- 4h — write an Ansible playbook (or Python/Netmiko) defining the desired VLAN/interface state
- 3h — run it against all devices, verify convergence to the same state
- 2h — run it a second time and prove idempotency (no changes reported on a clean run)
- 1h — write up the standardization

**Approach:** Model the desired state as data (YAML vars: VLANs, interface-to-VLAN mapping) separate from the playbook logic — that separation is what makes it maintainable later.

**Deliverables to document:**
- Before/after config diff across all devices
- Proof of idempotency (second run output)
- Write-up: what "desired state" means for network config vs. imperative CLI changes

---

## Project 3 — Nobody finds out a link is down until a user complains

**Scenario:** There's no active health monitoring on the network segment you're responsible for — link failures and high latency are only discovered when someone calls in. You're asked to build basic visibility.

**Why it matters:** Lightweight active monitoring (ping/SNMP polling) feeding a dashboard with alerting is the minimum viable network observability — this is the network-side equivalent of the DevOps observability project, and the two pair well in a portfolio.

**Timeline (~14h):**
- 3h — Python polling script: ping sweep + SNMP query (interface status, utilization) against your virtual devices
- 3h — export metrics in Prometheus format (write a tiny exporter, or push to a pushgateway)
- 3h — Grafana dashboard showing link status and utilization over time
- 3h — Alertmanager rule for link-down, test it by shutting an interface
- 2h — write up

**Approach:** Reuse the Prometheus/Grafana stack from the DevOps observability project if you did it — same tools, different data source, which is itself worth noting in the write-up.

**Deliverables to document:**
- Dashboard screenshot with a live link-down event visible
- The alert firing when you shut the interface
- Write-up: SNMP polling vs. streaming telemetry, trade-offs at scale

---

## Project 4 — The firewall rule review nobody wants to do by hand

**Scenario:** A firewall (or a set of AWS security groups, if you don't have virtual firewall gear) has accumulated 200+ rules over two years. Someone needs to find the ones that are dangerously permissive (0.0.0.0/0 on sensitive ports) before the next audit, and nobody wants to eyeball 200 rules.

**Why it matters:** Automated rule auditing is a recurring real task in both network and cloud security — this project also bridges directly into the DevSecOps track (same pattern, different rule format).

**Timeline (~10h):**
- 2h — generate/collect a realistic rule set (export real AWS security group rules from a test account, or write synthetic firewall ACLs)
- 4h — script (Python) that parses the rules and flags: 0.0.0.0/0 combined with sensitive ports (22, 3389, databases), unused rules, overly broad port ranges
- 2h — output a readable report (markdown or HTML), not just a raw dump
- 2h — run it against your rule set, fix the flagged issues, re-run to confirm clean

**Approach:** boto3 if using AWS security groups (easiest realistic data source); otherwise parse a text/XML export from your virtual firewall.

**Deliverables to document:**
- The generated audit report, before and after remediation
- The script
- Write-up: which finding categories mattered most and why

---

## Project 5 — The VPN link was set up by hand once and nobody can reproduce it

**Scenario:** A site-to-site VPN connection between two networks was configured manually in the AWS console (or on physical gear) by someone who's since left. Nobody can confidently recreate it if it breaks, and there's no record of the exact parameters used.

**Why it matters:** Treating network infrastructure — not just compute — as code (Terraform-managed VPC, Transit Gateway or Site-to-Site VPN) is where network automation and IaC intersect, and it's the answer to "what if the person who set this up leaves."

**Timeline (~16h):**
- 3h — design the topology (two VPCs, or a VPC + simulated on-prem via a second VPC standing in for it)
- 5h — Terraform for the VPC(s), VPN Gateway, Customer Gateway, and VPN connection
- 4h — verify connectivity across the tunnel (ping/traceroute between instances in each side)
- 2h — deliberately `terraform destroy` and `apply` again, prove full reproducibility
- 2h — write up

**Approach:** This is a good pairing with the IaC track's VPC module project — reuse that module here as the base and layer the VPN on top instead of starting from scratch.

**Deliverables to document:**
- Successful cross-tunnel connectivity test output
- Full destroy/recreate cycle with a timestamp showing how long full reproduction takes
- Write-up: what "nobody can recreate this" costs an org in practice, and how IaC removes that single point of failure
