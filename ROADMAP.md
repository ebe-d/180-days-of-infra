# 180 Days of Infrastructure Engineering

[Home](./README.md) · [Daily tracker](./PROGRESS.md) · [Resources](./resources/) · [Projects](./projects/) · [Weekly reviews](./weekly-reviews/)

My goal is to diagnose network and application failures, operate a Linux service and explain my work in interviews for cloud support, application support, infrastructure and network operations roles.

## How I will learn

Day 0 covers setup. Days 1–180 cover 25 full weeks and a five-day final week. This file describes the plan. I record completed work and actual dates in PROGRESS.md.

1. **Definition** — Explain what the concept means and when it helps.
2. **Worked example** — Trace one example and explain each option or decision.
3. **Independent exercise** — Solve a different problem before looking at a solution. Ask for a hint if stuck.
4. **Evaluation** — Compare the expected and actual result, correct errors and answer one interview question.

I use short written exercises for syntax and run labs when the outcome teaches me something new. Repository setup doesn't count as independent programming practice. Python starts in Phase 5.

## Phase 1 · Networking and Linux

| Week | Days | Focus | Independent work |
|---|---|---|---|
| [01](./01-networking-and-linux/week-01/) | 1–7 | Network devices, OSI, TCP/IP, Ethernet, MAC, ARP, IPv4, ports | Draw the path from my Ubuntu laptop to a website. Explain where the switch, gateway and DNS resolver fit. |
| [02](./01-networking-and-linux/week-02/) | 8–14 | Binary, CIDR, subnet masks, VLSM, DHCP, DNS and NAT | Solve 50 subnetting problems across the week. Plan three subnets and test addressing in Packet Tracer. Save test cases for the future calculator. |
| [03](./01-networking-and-linux/week-03/) | 15–21 | Linux users, permissions, processes, systemd, storage, SSH, logs and Bash | Serve a local page with Nginx, investigate a stopped service and document recovery. |
| [04](./01-networking-and-linux/week-04/) | 22–28 | Windows basics, support tickets, incident priority and troubleshooting | Build a [Linux health monitor](./projects/linux-health-monitor/) in Bash. Explain which measurements would justify opening a ticket. |

**Checkpoint** — Explain why a device might reach its gateway while a website fails to load. Identify the next check and justify it.

## Phase 2 · CCNA topics and enterprise IT

| Week | Days | Focus | Independent work |
|---|---|---|---|
| [05](./02-ccna-and-enterprise-it/week-05/) | 29–35 | Switching, VLANs, trunks, STP and inter-VLAN routing | Separate guest and reception devices. Predict which connections should work before testing. |
| [06](./02-ccna-and-enterprise-it/week-06/) | 36–42 | Static routes, default routes, OSPF and IPv6 basics | Connect three simulated routers and explain what changes after a link fails. |
| [07](./02-ccna-and-enterprise-it/week-07/) | 43–49 | DHCP relay, NAT, ACLs, Wi-Fi, NTP and syslog | Build the [hotel network](./projects/enterprise-hotel-network/). Verify guest isolation and staff access using a test matrix. |
| [08](./02-ccna-and-enterprise-it/week-08/) | 50–56 | Windows Server, Active Directory, groups, file permissions and policy | Design a staff access matrix. Test in an available lab or label it as a design exercise. Finish the hotel diagram, addressing table and five incident reports. |

**Checkpoint** — Explain how to distinguish a VLAN problem from an addressing or routing problem. Aim for 30 documented networking labs by this point.

## Phase 3 · AWS and SQL

| Week | Days | Focus | Independent work |
|---|---|---|---|
| [09](./03-aws-and-sql/week-09/) | 57–63 | Cloud models, regions, availability zones, IAM and costs | Diagram the services used by a booking application. Explain the permissions needed by each component. |
| [10](./03-aws-and-sql/week-10/) | 64–70 | VPC, subnets, routes, security groups, EC2 and S3 | Use an AWS Educate lab where available. Trace a request to a test web server and describe the network boundaries. |
| [11](./03-aws-and-sql/week-11/) | 71–77 | PostgreSQL, joins, grouping, transactions, indexes and backups | Practise 50 SQL questions with synthetic bookings. Restore a backup into a separate test database and compare row counts. |
| [12](./03-aws-and-sql/week-12/) | 78–84 | CloudWatch, CloudTrail, access issues and recovery | Start [application deployment](./projects/cloud-application-deployment/). Document configuration, a failure and a recovery procedure. Record which work ran locally and which ran on AWS. |

**Checkpoint** — Explain how a request reaches the database and where to look if the application cannot connect.

## Phase 4 · Application support, Docker and monitoring

| Week | Days | Focus | Independent work |
|---|---|---|---|
| [13](./04-devops-and-monitoring/week-13/) | 85–91 | HTTP, REST, JSON, authentication, reverse proxies and logs | Trace a test request. Explain how to distinguish a 401, 403, 500 and 502. |
| [14](./04-devops-and-monitoring/week-14/) | 92–98 | Images, containers, Dockerfiles, volumes, networking and Compose | Run a test application and database locally. Verify that data survives container recreation. |
| [15](./04-devops-and-monitoring/week-15/) | 99–105 | Prometheus, Grafana, availability, latency and alert thresholds | Create a dashboard and explain why each alert would be useful to an operator. |
| [16](./04-devops-and-monitoring/week-16/) | 106–112 | Incident response, root cause analysis and service recovery | Complete ten local troubleshooting cases and finish the deployment project's runbook. |

Practice cases include DNS failure, database connection failure, storage pressure, high CPU, an unavailable upstream, failed login, a restarting container, slow responses, a failed backup and certificate expiry. Use simulations or isolated test environments.

**Checkpoint** — Take a symptom, form a hypothesis, collect evidence, apply a reversible fix and verify the result.

## Phase 5 · Security and automation

| Week | Days | Focus | Independent work |
|---|---|---|---|
| [17](./05-security-and-automation/week-17/) | 113–119 | Least privilege, MFA, data handling, access reviews and incident response | Map who needs access to a sample application. Review how credentials and logs are handled without exposing them. |
| [18](./05-security-and-automation/week-18/) | 120–126 | SIEM, Wazuh, authentication events, alert triage and escalation | Classify sample events, explain a false positive and write a handover note. Use sample logs if a local SIEM is too heavy. |
| [19](./05-security-and-automation/week-19/) | 127–133 | Python fundamentals, pathlib, loops, functions, JSON, CSV and error handling | Explain the progress tracker generator. Build the [subnet calculator](./projects/subnet-calculator/) using Week 2 cases. Practise small scripts for health checks, log summaries and backup verification. |
| [20](./05-security-and-automation/week-20/) | 134–140 | Alert rules, redaction, AI-assisted summaries and human review | Build a small [InfraSentinel](./projects/infrasentinel/) demo. Start with a rule-based summary and compare optional AI output against synthetic events. |

**Checkpoint** — Demonstrate five useful automation scripts across Bash and Python. Explain a case where an automated summary could mislead an operator.

## Phase 6 · Placement preparation

| Week | Days | Focus | Independent work |
|---|---|---|---|
| [21](./06-placement-preparation/week-21/) | 141–147 | Networking and CCNA revision | Repeat the weakest labs without notes. Treat the certification exam as optional. |
| [22](./06-placement-preparation/week-22/) | 148–154 | Technical interviews | Review the 150-question bank built throughout the journey and explain missed answers aloud. |
| [23](./06-placement-preparation/week-23/) | 155–161 | Résumés, project stories and mock interviews | Tailor résumés for networking, application/cloud support and security operations. Separate AI-generated code from my own work. |
| [24](./06-placement-preparation/week-24/) | 162–168 | Project refinement | Test setup instructions, fix broken links and prepare a short demonstration for each major project. |
| [25](./06-placement-preparation/week-25/) | 169–175 | Interviews and applications | Review response rates by role, practise weak topics and follow up on relevant openings. |
| [26](./06-placement-preparation/week-26/) | 176–180 | Final review | Run a timed troubleshooting exercise, reconcile tracker totals and plan the next month. |

## Weekly habits

- Six study days when college permits. Use the seventh for a short review and rest. In Week 26, review on Day 180.
- Start applications in Week 2. Check graduation year, availability and location. Keep employer correspondence and application records private.
- Build towards 20 troubleshooting reports, 150 interview questions and 20 mock interviews. Count completed work once.
- Publish meaningful lab notes on GitHub. Share short observations on X and up to two LinkedIn posts per week under #180DaysOfInfra.
- Begin digital marketing on 1 January 2027, then reserve two hours on Saturdays. Study Google Business Profile, local SEO, Search Console, analytics and booking conversion using authorised data. Keep this separate from the infrastructure day count.

## Lab boundaries and cost

Use local Ubuntu labs, Packet Tracer and free training environments first. Paid exams, commercial AI APIs and public cloud spending are optional. If a free lab is unavailable, document a local substitute and state its limitations.

Use isolated copies and synthetic data. Never publish credentials, private keys, real guest information, payment records, phone numbers, voice samples or unredacted logs. Keep experiments away from the live booking site and real calls.
