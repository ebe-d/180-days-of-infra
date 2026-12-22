# Free learning resources · 180 Days of Infrastructure

[Home](../README.md) · [Roadmap](../ROADMAP.md) · [Progress](../PROGRESS.md)

**Start with Week 1.** Use a single lesson, study one example and attempt the exercise independently. The remaining links are references for later. Record the lesson title, what you tried and one thing you can now explain in your daily notes.

## Cost and access

- **₹0 core path** using an existing Ubuntu computer and internet connection. Use the public readings, free videos, simulators and local labs. Skip paid courses, certificates, cloud subscriptions and advertising spend.
- **Account needed** for Cisco Packet Tracer enrolment, AWS Educate labs and the Google Analytics demo. For AWS, start with Educate's provided labs. Avoid launching anything in a personal billable AWS account for this plan.
- **Limited RAM or software unavailable?** Use a diagram, a supplied log sample or a written troubleshooting exercise. Label it as a simulation. Record hands-on work separately.
- **Privacy** — Use synthetic data. Keep credentials, private logs, guest information and screenshots of account dashboards out of this public repository.

## Phase 1 · Weeks 1–4 · Networking and Linux

| Week | Start here | Independent exercise |
|---|---|---|
| 01 | [Jeremy’s IT Lab on YouTube](https://www.youtube.com/@JeremysITLab) — search the channel for “CCNA Day 1 Network Devices”. Then read the introduction to [Packet Traveling](https://www.practicalnetworking.net/series/packet-traveling/packet-traveling/). | Draw a laptop, switch, router and web server. Explain which device forwards traffic between networks. |
| 02 | [Subnetting practice](https://subnetipv4.com/) and [How DNS works](https://www.cloudflare.com/learning/dns/what-is-dns/) | Solve five subnet questions at a time. Show how you found the network and broadcast addresses before comparing answers. |
| 03 | [Ubuntu command line for beginners](https://ubuntu.com/tutorials/command-line-for-beginners) and the free edition of [The Linux Command Line](https://linuxcommand.org/tlcl.php) | Plan a folder layout, write the command yourself, then predict how many paths Bash will generate. |
| 04 | [Google SRE — Effective Troubleshooting](https://sre.google/sre-book/effective-troubleshooting/) | Turn “website down” into a support ticket with impact, two possible causes and a check that distinguishes them. |

**For our earlier Linux lesson** — Look up `-empty` and `-exec` in the [find manual](https://man7.org/linux/man-pages/man1/find.1.html). On Ubuntu, use `man mkdir`, `man touch` and `man bash` for local reference. Search within a manual with `/` and exit with `q`.

## Phase 2 · Weeks 5–8 · Enterprise networks and Windows

[Get Cisco Packet Tracer](https://www.netacad.com/courses/getting-started-cisco-packet-tracer/1000) through Cisco's free course. For the video lessons, use the topic names below in Jeremy’s free YouTube course. Course day numbers differ from this roadmap.

| Week | Study | Independent exercise |
|---|---|---|
| 05 | [VLANs explained](https://www.practicalnetworking.net/stand-alone/vlans/), access ports, trunks and STP | Build separate reception and guest networks. Predict connectivity before testing. |
| 06 | Static routes, default routes and single-area OSPF | Draw the expected route across three simulated routers. Explain what happens when a link goes down. |
| 07 | NAT, DHCP relay, ACLs and wireless networking | Create a table of allowed and blocked connections for the simulated hotel. Compare it with lab results. |
| 08 | [Microsoft Learn — Introduction to Active Directory Domain Services](https://learn.microsoft.com/en-us/training/modules/introduction-to-ad-ds/) | Design staff groups and shared-folder permissions. Use a design exercise if no Windows lab is available. |

Use [Cisco's CCNA overview](https://www.cisco.com/site/us/en/learn/training-certifications/exams/ccna.html) as a revision checklist. Exam registration is optional and costs extra.

## Phase 3 · Weeks 9–12 · AWS and SQL

| Week | Start here | Independent exercise |
|---|---|---|
| 09 | [AWS Educate](https://aws.amazon.com/education/awseducate/) and [IAM best practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) | Choose an introductory cloud lab. Explain why a reporting service should have limited permissions. |
| 10 | [Amazon VPC overview](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html) | Sketch a subnet, route table and application server. Explain the path of an incoming request. |
| 11 | [SQLBolt interactive lessons](https://sqlbolt.com/) followed by the [PostgreSQL tutorial](https://www.postgresql.org/docs/current/tutorial.html) | Use fictitious reservations to write a join and calculate bookings by month. |
| 12 | [PostgreSQL backup and restore](https://www.postgresql.org/docs/current/backup-dump.html) and AWS Educate | Restore a small test database to a separate local database. Explain how to verify recovery. |

Use Eden as an architecture example. Keep the live site, real bookings and production database separate from the practice environment.

## Phase 4 · Weeks 13–16 · Application support and monitoring

| Week | Start here | Independent exercise |
|---|---|---|
| 13 | [MDN HTTP status codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status) and [NGINX beginner’s guide](https://nginx.org/en/docs/beginners_guide.html) | Explain how a missing page differs from an unavailable upstream service. |
| 14 | [Docker Engine for Ubuntu](https://docs.docker.com/engine/install/ubuntu/) and [Docker workshop](https://docs.docker.com/get-started/workshop/) | Use a local test app to explain the difference between an image, container and volume. Skip registry publishing. |
| 15 | [Prometheus getting started](https://prometheus.io/docs/prometheus/latest/getting_started/) and [Grafana fundamentals](https://grafana.com/tutorials/grafana-fundamentals/) | Use local tools to plot one useful metric. Explain when an operator should act. |
| 16 | [Google SRE workbook — Postmortem culture](https://sre.google/workbook/postmortem-culture/) | Document one simulated outage with impact, timeline, cause, recovery evidence and prevention. |

## Phase 5 · Weeks 17–20 · Security and Python automation

| Week | Start here | Independent exercise |
|---|---|---|
| 17 | Revisit the IAM reading from Week 9 and review [Wazuh architecture](https://documentation.wazuh.com/current/getting-started/architecture.html). | Draw a sample application's data flow and mark which roles need access to each service. |
| 18 | [Wazuh quickstart](https://documentation.wazuh.com/current/quickstart.html) — check hardware requirements first. | Explain how an event reaches the dashboard. Classify five fictional alerts and write one handover note. |
| 19 | [Harvard CS50P](https://cs50.harvard.edu/python/) — start with functions, conditions, loops and exceptions. Use [pathlib](https://docs.python.org/3/library/pathlib.html) and [ipaddress](https://docs.python.org/3/library/ipaddress.html) as references. | Explain the progress generator, then implement a subnet calculator against Week 2 examples. Work through the remaining lectures at your own pace. |
| 20 | Reuse the Week 15 monitoring guides and Week 16 incident format. | Build a rule-based summary of a synthetic alert. Compare it with an optional AI summary and highlight unsupported claims. No paid API is required. |

## Phase 6 · Weeks 21–26 · Interviews and job preparation

| Week | Resource | Independent exercise |
|---|---|---|
| 21 | Cisco exam topics and your Packet Tracer labs | Rebuild the weakest topology without a walkthrough. |
| 22 | [Interview bank](../interview-preparation/) and the references above | Answer one question per subject aloud. Verify technical details after answering. |
| 23 | [Projects](../projects/) | Explain your own deployment and integration work separately from generated code. |
| 24 | [Weekly reviews](../weekly-reviews/) | Select a failure you resolved and write a two-minute walkthrough. |
| 25 | [LinkedIn Jobs](https://www.linkedin.com/jobs/) and original employer careers pages | Compare eligibility, shift requirements and skills for five current openings. Keep application records private. |
| 26 | [Tracker](../PROGRESS.md) and [roadmap](../ROADMAP.md) | Review actual results, unresolved gaps and the next 30 days. |

## Parallel track · Digital marketing for Eden

Start 1 January 2027, then reserve up to two hours on Saturdays. Use public learning material and demo data. No advertising budget is needed.

1. **Weeks 1–3** — [Google Business Profile performance](https://support.google.com/business/answer/9918094). Explain the difference between a website click, a call and a completed booking.
2. **Weeks 4–6** — [SEO Starter Guide](https://developers.google.com/search/docs/fundamentals/seo-starter-guide) and [Search Console introduction](https://developers.google.com/search/docs/monitor-debug/search-console-start). Draft a page title and identify a relevant guest search query.
3. **Weeks 7–9** — [Google Analytics demo account](https://support.google.com/analytics/answer/6367342). Compare traffic sources and sketch the steps from the landing page to booking confirmation.
4. **Weeks 10–12** — Propose a measurement plan for direct bookings. Separate estimates from observed results. Get the owner's approval before making live changes or accessing business data.

## Daily note format

**Source and section** · **Definition in my words** · **Worked example** · **My independent attempt** · **Correction and takeaway** · **One interview question**

