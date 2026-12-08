# 🎯 DevOps Interview Questions & Answers

A comprehensive, self-contained interview prep hub covering **DevOps, Cloud, and SRE** topics from **Junior → Mid → Senior** level. Every file is organized the same way: junior-level fundamentals first (good for calibration even if you're experienced), then mid-level "how does this actually work" questions, then senior-level design/scenario/troubleshooting questions that interviewers use to probe real production experience.

This sits alongside the deep-dive reference notes elsewhere in this repo (`Kubernetes/`, `docker/`, `Terraform and CF/`, `Cloud/`, etc.) — those are the long-form learning material; **this folder is interview-format**: question, then a direct, interview-ready answer.

> **How this was built:** researched from current (2026) industry sources and widely-used interview question banks, then written/synthesized originally by Claude rather than copy-pasted from any single source — so answers are consistent in depth and style across every topic. Where useful, answers include the "why," not just the "what," since that's what actually distinguishes strong interview answers.

---

## 📖 How to use this

- **Interviewing soon for a specific role?** Jump straight to the matching topic file(s) and focus on the tier matching the seniority you're interviewing for — but skim one tier below and above too, since interviewers rarely respect tier boundaries perfectly.
- **Studying broadly?** Work through files roughly in the order listed below — it goes from foundational (Linux, Git) to infrastructure (Docker, Kubernetes) to delivery (CI/CD, Terraform) to platform (Cloud, Networking) to operations (Monitoring, Security, SRE) to judgment (System Design, Behavioral).
- **Short on time?** Every file's senior section alone is a good "do I actually understand this deeply, or just know the definitions" self-check, even for a mid-level interview — senior questions tend to reveal gaps that junior/mid questions don't surface.

---

## 📂 Contents

### Core Fundamentals
| File | Topics Covered |
|---|---|
| [Linux & Shell Scripting](./01-linux-and-scripting-qna.md) | Filesystem, permissions, processes, systemd, namespaces/cgroups, Bash scripting, `awk`/`sed`/`grep`, performance troubleshooting |
| [Git & Version Control](./02-git-version-control-qna.md) | Git internals (blobs/trees/commits), branching strategies, rebase vs. merge, recovery (`reflog`, `bisect`), supply-chain/signing |

### Containers & Orchestration
| File | Topics Covered |
|---|---|
| [Docker](./03-docker-qna.md) | Images/layers, Dockerfile best practices, networking, volumes, multi-stage builds, security, runtime isolation internals |
| [Kubernetes](./04-kubernetes-qna.md) | Architecture, Pods/Deployments/Services, networking model, RBAC, storage, autoscaling, scheduler internals, multi-tenancy, CKA-style troubleshooting |

### Delivery Pipeline
| File | Topics Covered |
|---|---|
| [CI/CD (Jenkins, GitHub Actions, GitLab CI)](./05-cicd-jenkins-github-actions-qna.md) | Pipeline concepts, Jenkinsfile, GitHub Actions workflows/matrix/security, deployment gates, pipeline security, DORA metrics |
| [Terraform & IaC](./06-terraform-and-iac-qna.md) | State & locking, modules, `count` vs `for_each`, drift, policy as code, multi-environment structure, CI/CD for Terraform |

### Cloud & Platform
| File | Topics Covered |
|---|---|
| [AWS Cloud](./07-aws-cloud-qna.md) | EC2, S3, IAM, VPC, RDS, Lambda, EKS, Well-Architected Framework, multi-account strategy, DR strategy, cost/security at scale |
| [Networking & Security Fundamentals](./08-networking-and-security-fundamentals-qna.md) | OSI/TCP-IP, DNS, TLS/mTLS, load balancing (L4 vs L7), firewalls/WAF, zero trust, DDoS defense |

### Configuration Management & More Cloud
| File | Topics Covered |
|---|---|
| [Ansible & Configuration Management](./09-ansible-and-config-management-qna.md) | Playbooks/roles/modules, idempotency, Ansible Vault, testing (Molecule), scaling to large fleets, vs. Chef/Puppet |
| [Azure & GCP](./10-azure-and-gcp-qna.md) | Resource Groups/Entra ID, AKS/GKE, Azure Policy vs GCP Org Policy, multi-cloud tradeoffs |

### Operations & Reliability
| File | Topics Covered |
|---|---|
| [Monitoring, Logging & Observability](./11-monitoring-logging-observability-qna.md) | Metrics/logs/traces, PromQL, cardinality, SLIs/SLOs/error budgets, ELK vs. Loki, alerting design |
| [Security & DevSecOps](./12-security-devsecops-qna.md) | SAST/DAST/SCA, secrets management, supply chain security (SBOM), incident response, vulnerability prioritization |
| [SRE, Incident Response, Load Balancing & Service Mesh](./13-sre-incident-loadbalancing-servicemesh-qna.md) | Toil, incident command, circuit breakers, chaos engineering, service mesh vs. NetworkPolicy, multi-region DR |

### Judgment & Interview Formats
| File | Topics Covered |
|---|---|
| [Deployment Strategies, System Design & Behavioral](./14-deployment-systemdesign-behavioral-qna.md) | Rolling/blue-green/canary/shadow deployments, open-ended system-design scenarios, STAR-method behavioral questions |

### Scripting, Systems Fundamentals & "What Companies Actually Ask"
| File | Topics Covered |
|---|---|
| [Python for DevOps](./15-python-for-devops-qna.md) | `subprocess`, `boto3`/AWS SDK, JSON/YAML parsing, testing/mocking, CLI tool design, scaling scripts |
| [Agile, Scrum & DevOps Culture](./16-agile-scrum-devops-culture-qna.md) | Scrum/Kanban, CALMS, the Three Ways, Conway's Law, driving cultural change |
| [Messaging, Caching & Distributed Systems](./17-messaging-caching-distributed-systems-qna.md) | Kafka/RabbitMQ/SQS, Redis/CDN caching, CAP theorem, replication/sharding, microservices vs monolith, API gateways |
| [Practical Scripting Challenges](./18-practical-scripting-challenges-qna.md) | Real live-coding-style tasks (top processes, disk alerts, log monitoring, cert expiry, failover scripts) with working code |
| [Company-Specific Patterns & Behavioral-Plus](./19-company-specific-and-behavioral-plus-qna.md) | Amazon Leadership Principles, Google/SRE-style loops, interview process breakdowns, resume walkthroughs, rapid-fire round-up |

### Roadmap Gap-Fill (Mid → Senior)
| File | Topics Covered |
|---|---|
| [GitOps, Production K8s, DR, Cost, Observability at Scale, Supply Chain](./20-devops-roadmap-gap-fill-qna.md) | Argo CD vs Flux, GitOps promotion & secrets, ConfigMap/Secret reloads, Argo Rollouts canary analysis, Service debugging, CI build caching, OpenTelemetry, burn-rate alerting, rightsizing, production K8s checklist, SLSA/cosign, K8s DR (Velero), FinOps, Thanos/Mimir, org-wide secrets management |

### Role-Specific: VoIP / Support-Heavy DevOps Roles
| File | Topics Covered |
|---|---|
| [VoIP, SIP & Unified Communications](./21-voip-sip-unified-communications-qna.md) | SIP/RTP/SDP, response codes, one-way audio & 32-second drops, Wireshark/sngrep, Asterisk/FreeSWITCH/Kamailio/rtpengine, VoIP HA on AWS/EKS, toll fraud |
| [Windows, Proxies, VAPT & Jira](./22-windows-proxy-vapt-jira-qna.md) | PowerShell/CMD troubleshooting, Ansible over WinRM, forward/reverse & HTTP/TCP proxies, egress design, VAPT remediation, JQL/Smart Commits, change management |

### Cloud Deep Dives (AWS / Azure / GCP)
| File | Topics Covered |
|---|---|
| [Cloud Fundamentals (Cross-Cloud)](./23-cloud-fundamentals-cross-cloud-qna.md) | 68 Q: service & deployment models, regions/AZs, scaling, virtualization, serverless, shared responsibility, IAM, encryption, secrets, HA/DR, cost, migration, observability, multi-cloud, compliance |
| [AWS Deep Dive](./24-aws-deep-dive-qna.md) | 84 Q: compute choice, S3 (classes/lifecycle/presigned/policies), databases, ELB/Route 53, IAM boundaries/STS/SCPs, monitoring stack, DevOps & Terraform, Bedrock/RAG/Guardrails, architecture scenarios |
| [Azure Deep Dive](./25-azure-deep-dive-qna.md) | 60 Q: AZ-900 syllabus through AZ-305 design — hierarchy/ARM, VMs/VMSS/App Service/Functions/Container Apps/AKS, storage tiers & redundancy, Azure SQL/Cosmos DB, VNet/NSG/Firewall/Private Endpoints/ExpressRoute, LB family, Entra/CA/PIM/managed identities, Policy/Defender/Sentinel, Site Recovery, hybrid AD |
| [GCP Deep Dive](./26-gcp-deep-dive-qna.md) | 85 Q: hierarchy & IAM, Cloud Run vs GKE vs GCE, Autopilot vs Standard, WIF, VPC/NAT/PGA/Shared VPC/Interconnect, load balancers/CDN/Armor, Cloud SQL/Spanner/Firestore/Bigtable/BigQuery, Pub/Sub semantics, Dataflow, VPC-SC, cost, recent product changes |
| [Cloud Architecture Scenarios](./27-cloud-architecture-scenarios-qna.md) | 18 design rounds with service picks for all three clouds + an answer framework |

### Production Scenarios Rapid Round
| File | Topics Covered |
|---|---|
| [Production Scenarios Rapid Round](./28-production-scenarios-rapid-round-qna.md) | 22 most-asked cross-topic scenarios: Linux CPU/mem/IO triage, health-check & safe-restart Bash scripts, OOMKilled/image pulls, Pending/CrashLoop/ImagePull, requests→HPA→Cluster Autoscaler, Helm rollback, Service/Ingress/DNS/NetPol debugging, failing pipelines, zero-downtime + auto-rollback, HA & DR, Terraform locking & drift, Prometheus latency triage, OpenTelemetry, SLOs, secrets, CI security scans, K8s platform design |
| [Jenkins, K8s & Helm Interview Rounds](./29-jenkins-k8s-helm-interview-rounds-qna.md) | Screening + in-depth round Qs: multi-env Jenkins pipelines & triggers, shared libraries, "pipeline runs but no build", random failures, webhooks, EKS via Terraform & control plane vs workers, `kubectl exec`/objects/`*Class`es, Helm chart structure & commands, branching/hotfix/parallel changes, `--build-arg` & registries, DB connections, EKS auth & secrets, ephemeral envs with auto-destroy |
| [Azure Production Scenarios](./30-azure-production-scenarios-qna.md) | 19 Azure-flavored scenarios: AKS random health-check failures, canary 502s, 40-min pipelines, hot pod with clean logs, 3-region logging design, external-only 403, Key Vault/OIDC secret rotation, App Gateway WAF for banking, intermittent DNS, periodic 10s latency RCA, Jenkins artifact upload failures, K8s auto-rollback, nightly-job cost design, expand/contract DB migrations, stateful container DR, Function throttling, Terraform blue/green, payments SLA monitoring, compute vs I/O scaling |
| [Core DevOps Scenarios Gap-Fill](./31-core-devops-scenarios-gap-fill-qna.md) | 20 most-asked core questions: index linking the 13 answered elsewhere, plus new answers for browser→pod request flow, Running-but-unavailable pods, enterprise Terraform module design, IAM roles vs policies (IRSA/OIDC scenario), finding production bottlenecks (USE/RED, traces, profiling), a STAR incident + RCA walkthrough, recovering from a deploy that fails midway |
| [Two-Round DevOps + AWS Interview](./32-two-round-devops-aws-interview-qna.md) | 24-question two-round loop: index linking the 18 answered elsewhere, plus new answers for a sample project architecture + CI/CD walkthrough, RDS disaster recovery (Multi-AZ, PITR, cross-region replicas, Aurora Global), S3 access denied checklist, EKS latency troubleshooting, Lambda failure debugging, CI/CD can't reach GitLab |
| [DevOps Fundamentals Screening Round](./37-devops-fundamentals-screening-round-qna.md) | ~50-question first-round screen: index linking 27 answered elsewhere, plus new answers for DevOps & the daily role, Apache vs Nginx & log locations, Linux architecture & kernel, distros, file/dir creation, users & groups, GitHub vs GitLab, why branches, testing in CI vs CD, sample Jenkinsfile, SonarQube benefits, CircleCI, Python Dockerfile, Docker tooling, Secrets Manager + RDS, CodeCommit/CodeBuild/CodeDeploy/CodePipeline, certifications, cross-cloud mapping, Swarm vs K8s, Terraform vs Ansible, Ansible push/pull, SMTP & common ports, ASG + monitoring, three-tier on one server |
| [VPC, Terraform, Grafana, Linux Scenarios & Three-Round Loop](./38-vpc-terraform-grafana-linux-scenarios-qna.md) | ~150-question bank: index linking ~95 answered elsewhere, plus new answers for VPC best practices, Terraform production issues & AWS best practices, 16 Grafana Qs (dashboards, panels, data sources, queries, visualizations, alerting, variables, sharing, RBAC, troubleshooting, performance, integrations), Linux scenarios (zombies vs load, port 8080 backlog/TCP drops, Java OOM killer, `chmod -R 777 /` recovery, SSH unreachable, crash-looping service, inodes, DNS, Permission denied, unexpected reboot), and a 3-round loop (stale build in prod, env drift, manual changes vs TF state, p99 with healthy pods, node failures, 40% cost rise, alert storms, deployment failures, live container CVE, cascading failures, recurring incidents) |
| [Ansible, AWS Ops, Fintech Payments & Production Scenarios](./39-ansible-aws-fintech-production-scenarios-qna.md) | ~400-question bank: index linking ~280 answered elsewhere, plus new answers for a full Ansible set (connection model, dynamic inventory, host patterns, handlers that don't fire, block/rescue, `serial`, `delegate_to`/`run_once`, precedence, filters, includes vs imports, FQCN, Vault in CI, external secrets, performance, AWX/EDA, `kubernetes.core`, troubleshooting, rolling deploys, ansible-core 2.19+ upgrades), EC2 status checks/EBS/instance families/Graviton, Direct Connect gateway & hosted vs dedicated, default ports, S3 Files & static-site security, MySQL/MongoDB ops & replication, RDS latency, ASG & LB troubleshooting, Docker runtime/security/ops, K8s HA/PSA/504s/CoreDNS after upgrade, Terraform refresh/state migration/hidden drift/import, staging-vs-prod and peak-only failures, green-dashboards incidents, 3x bill overnight, ITIL basics, AKS network isolation, a 3-round UPI payments SRE loop (14 Qs), Git recovery, Python, behavioral |
| [AWS / EKS / Linux Troubleshooting Scenarios](./40-aws-eks-linux-troubleshooting-scenarios-qna.md) | 2–3 yrs scenario set with commands and interview-ready answers: EC2 at 100% CPU (steal, T-instance credits, hot Java thread), EKS node DiskPressure (crictl, log rotation, cordon/drain), ALB 502 vs 503 (ELB vs target metrics, target health reason codes, keep-alive mismatch), Java 90% RAM (jstat, heap dump/MAT, native memory), NGINX upstream load balancing |
| [Linux Internals, Coding & DSA Gap-Fill](./41-linux-programming-dsa-gap-fill-qna.md) | 16 Q: virtual memory & OOM killer, disk I/O debugging, zombie vs orphan, HTTP/1.1 vs 2 vs 3, Go channels vs mutex, Python multiprocessing vs threading (GIL), backoff with jitter, Python/Go memory leaks, CPU monitor & log-analysis scripts, LRU cache, top-K, linked-list cycle, rate limiter, hash collisions, sliding window / two pointers |
| [System Design & Staff/Principal SRE](./42-system-design-staff-sre-qna.md) | 11 Q: URL shortener, distributed rate limiter (Redis + Lua), backpressure & cascading failures, scaling to millions of users, MTTD/MTTR/MTBF & availability math, reliability standards (PRR, tiers, scorecards), org-wide SLO adoption, 30% cost-reduction programme, blast radius (cells, shuffle sharding), influence without authority, reliability vs feature delivery |
| [K8s Health Checks & Mid-Level DevOps/SRE Round-Up](./43-k8s-health-checks-mid-level-sre-qna.md) | 30 Q + topic map: which probe checks the DB, slow-but-up DB cascades, why not liveness for dependencies, tolerating DB latency, all Pods NotReady at once, probe parameters & detection math, startup probes, health-endpoint design, probe types, liveness restarts under load, readiness gates (ALB/NEG); headless Services, init vs native sidecars, ConfigMap reloads, Secrets hardening, CPU throttling & limits, `imagePullPolicy`/`:latest`, stuck rollouts, surge math, drain vs PDB, stuck Terminating, HPA not scaling, kubeconfig/EKS auth, CRDs/operators, cross-namespace DNS, kubectl toolkit; rapid-fire rounds across K8s, Docker/Linux/networking, CI/CD/Git/Terraform/cloud, observability/SRE; mid-level topic map |
| [Senior Platform Design & Production Scenarios](./44-senior-platform-design-scenarios-qna.md) | 20-question senior set: index linking 13 answered elsewhere (cluster upgrades, 30→5 min pipelines, rollback, env drift, partial Terraform applies, secrets at scale, SLO alerting, signal correlation, cascading failures, 40% bill spike, DR RTO/RPO, post-deploy latency, hardest incident), plus new answers for multi-region Kubernetes HA, intermittent 503s on a healthy cluster, migrating a stateful app to K8s with minimal downtime, GitOps for 20+ teams, 300 MB / 15-min Terraform state, runtime security beyond scanning, self-healing platform design; plus a 20-question core fundamentals index (CI/CD flow, Docker/K8s internals, Terraform state & drift, DNS, L4 vs L7, bottlenecks, monitoring, zero-downtime, outage debugging) and a new answer on secure service-to-service authentication (SPIFFE identities, STRICT mTLS, deny-by-default AuthorizationPolicy, JWT user propagation, workload identity) |
| [Helm Fundamentals](./45-helm-fundamentals-qna.md) | 20-question Helm screening set: index linking 11 answered elsewhere (charts, releases, `Chart.yaml`, `values.yaml`, templates, rollback, dependencies, hooks, template functions, value overrides, environments), plus new answers for what Helm is and why it's used, HTTP vs OCI repositories, built-in objects (`.Release`, `.Chart`, `.Capabilities`, `.Files`, `$` scope), values and `--set` syntax, install vs upgrade (3-way merge, `--atomic`, values-reuse gotcha), listing releases, uninstall (what's left behind), `helm lint` and what it misses |
| [ECS, Pod Troubleshooting, Cloud & Senior Systems Gap-Fill](./46-ecs-pods-cloud-senior-scenarios-gap-fill-qna.md) | ~200 questions from nine common lists, indexed to existing answers, plus new ones: 30-term glossary, service mesh vs ingress, mutable vs immutable, EC2 vs ECS vs Fargate, ECS architecture/task definitions/scaling, FastAPI → ECS Fargate pipeline, Lambda cold starts, developer RDS access without IP allow-lists, deleted/corrupted Terraform state SOP, ContainerCreating, containers exiting at start, multi-container crashes, debugging distroless Pods, 0/1 Ready, OOMKilled vs Evicted, PVC Pending, frontend+backend behind one LB with Istio, HPA custom/external metrics, 504s, AZ-failure gaps, RDS 100% CPU, 5→50 replica bottlenecks, fd limits, disk latency, TCP hangs, connect vs read timeouts, cross-region DNS, late HPA scaling, rollback vs hotfix, multi-region pipelines, safe Terraform refactors, partial failures, when multi-region is unnecessary |
| [Retail, Trading, Policy-as-Code & FinOps Rounds](./47-retail-trading-policy-finops-rounds-qna.md) | Four three-round senior loops: retail 15x holiday peak (omnichannel inventory, store rollouts, offline POS, cache stampedes, code freeze, feature shedding); trading market-open spike (pre-provisioning, quote fan-out, PostgreSQL for orders, pool exhaustion, Redis failover, on-call fairness); Kyverno/Gatekeeper rollout, audit evidence, mTLS rotation, webhook outages, mesh latency; FinOps (cost attribution, Spot, right-sizing trust, consolidation regressions, month-end spikes, autoscaling flapping, CFO-proof savings, cost culture) |
| [Two-Round Project Deep Dive, DevSecOps Tooling & Payment Deployments](./48-two-round-project-deep-dive-payments-qna.md) | ~110 questions from a two-round deep dive, Docker/EKS/DevSecOps screening, AWS rapid round and payments round, indexed to existing answers, plus new ones: K8s upgrade prerequisites, project VPC layout, CI/CD with security tools, microservices pipeline script, monitoring & pod errors, production VPC in Terraform, pipeline debugging, TFLint, Checkov, module structure per environment, safe payment deploys, blue-green vs canary for payments, zero data loss, feature flags, immutable infrastructure, deploy auditing |
| [Netflix-Style Senior Loop, K8s Troubleshooting, Storage, Observability & OpenShift](./49-netflix-k8s-troubleshooting-storage-observability-qna.md) | ~250 questions from ten lists, indexed to existing answers, plus new ones: how to answer scenario questions; region-loss streaming backend, fast global playback, losing 30% of servers, 5x evening autoscaling, canaries on business metrics, graceful degradation, one-country errors, post-failover buffering, slow-climbing errors, chaos outages, rollback vs fix-forward, postmortems that change things; 6-of-10 and 20-of-40 Pods, one node without traffic, Ingress-update outages, Pod/Service/Ingress/LB isolation, logs & metrics, why not debug in Jenkins, half-applied Terraform, decoupled rollback pipelines, post-release CPU; 12 storage Qs (data loss, PVC Pending/Bound-but-unwritable, StatefulSet DBs, EBS multi-attach, RWX, dynamic provisioning, ContainerCreating, backup, block vs file); metrics at billions/min, cardinality explosions, head vs tail sampling, customer-impact alerting, eBPF, retention tiers, monitoring down, alert fatigue, green dashboards, Kafka lag, noisy tenants; cross-account VPCs, OIDC/IRSA, reusable modules, schema rollbacks, leaked secrets, DB credential rotation, region restriction, 10–20 account billing, VPC+ALB+ASG Terraform modules, S3 503 Slow Down, ECR pull failures, 2 AM checkout outage; systemd, OpenShift vs K8s, DeploymentConfig, Routes, SCCs, config drift; stateful zero-downtime, 40-image CI, hidden drift, Terraform adoption, critical CVE response, half-failed deploys, intermittent timeouts |

### Platform, Banking & Observability Deep Dives
| File | Topics Covered |
|---|---|
| [Platform Engineering Deep Dive](./33-platform-engineering-deep-dive-qna.md) | 57 Q: Terraform lifecycle/moved/import/removed blocks, provider aliases, `terraform test`, S3 native locking, secrets in state; CloudFormation change sets, DeletionPolicy, UPDATE_ROLLBACK_FAILED, StackSets, custom resources, drift; Jenkins shared libraries, K8s agents, HA; GitHub Actions OIDC, ARC runners, concurrency, hardening; Argo CD architecture, sync waves/hooks, ApplicationSet, AppProjects, OutOfSync; Helm values precedence, stuck releases, hooks, testing, library charts; Ingress controllers vs Gateway API & migration; Istio sidecar vs ambient, mTLS rollout, 503 flags; EKS Pod Identity, VPC CNI IP exhaustion, Karpenter, upgrades, etcd backup |
| [On-Prem & Banking Infrastructure](./34-onprem-banking-infrastructure-qna.md) | 42 Q: boot recovery, LVM, SELinux, CIS hardening, fleet patching, chrony, deleted-open-files, slow-server triage, central identity/PAM; IPsec phases & tunnel-up-no-traffic, DX + VPN resilience, ZTNA; iptables/nftables/firewalld, refused vs timeout, banking network zones, WAF; Squid, SSL inspection, proxy for K8s (`NO_PROXY`), NGINX reverse proxy; CSR/chain/openssl/keytool, cert expiry automation, TLS baselines, HSMs; DC/near-DR/DR, DR drills, split brain, ransomware-proof backups; PCI DSS v4.0.1, RBI directions, ISO 27001/SOC 2, change management, secrets, audit logs; air-gapped K8s |
| [Observability, RCA & Automation](./35-observability-rca-scripting-go-qna.md) | 33 Q: OTel components, Collector pipelines, agent vs gateway, head vs tail sampling, context propagation, signal correlation, rollout plan; Alertmanager routing/grouping/inhibition, good alerts, `promtool` tests, RED/USE; production troubleshooting (p99, OOMKilled, intermittent DB, batch jobs); RCA structure, 5 Whys, STAR RCA story; advanced Bash (strict mode, robust template, retry, log parsing, parallel SSH); boto3 & K8s Python audits; Go goroutines/channels, concurrent health checker, error handling, operators, Bash vs Python vs Go |
| [AWS Networking Deep Dive](./36-aws-networking-deep-dive-qna.md) | 56 Q with flow diagrams: CIDR/IPAM planning, reserved IPs, public vs private vs isolated subnets, route tables & longest-prefix match, gateway route tables, IGW vs NAT GW (port limits, cost), egress-only IGW, packet walks (ALB→private app, NAT egress, TGW to on-prem), SG vs NACL evaluation & ephemeral ports, SG referencing, prefix lists, ENIs/EIPs/IPv4 pricing, gateway vs interface endpoints, endpoint policies, PrivateLink, peering vs TGW (association/propagation, segmentation), DX VIFs, Route 53 Resolver & hybrid DNS, ALB/NLB/GWLB, CloudFront VPC origins, Network Firewall inspection & appliance mode, flow logs, Reachability Analyzer, IPv6, multi-account hub-and-spoke, cost, 7 troubleshooting scenarios, banking network design, Terraform 3-tier VPC |

### Under the Hood
| File | Topics Covered |
|---|---|
| [How It Works Internally](./23-how-it-works-internals-qna.md) | Scheduler, `kubectl apply` pipeline, service discovery, probes, HPA math, self-healing, rolling updates, `docker run` & layer caching, Terraform DAG & locking, commit→deploy, pipeline DAGs, ALB/NLB, CloudFront, DNS, merge vs rebase, observability correlation, outage response, common prod mistakes |

---

## 📊 At a glance

**46 topic files, 1,650+ individual Q&A**, each with a full-paragraph, interview-ready answer (not a one-liner) — spanning Linux, Git, Docker, Kubernetes, CI/CD, Terraform/IaC, AWS, Azure, GCP, Networking & Security, Ansible, Python, Agile/Culture, Monitoring/Observability, DevSecOps, SRE/Incident Response/Service Mesh, Messaging/Caching/Distributed Systems, Deployment Strategies, System Design, Behavioral interviewing, practical scripting challenges, and real company-specific interview patterns (Amazon LPs, Google/SRE-style loops).

---

## 🗺️ Roadmap coverage map

Where each item of the common Junior → Mid → Senior DevOps roadmap is covered:

| Level | Roadmap topic | Where to study |
|---|---|---|
| Junior | CI/CD concepts | [05](./05-cicd-jenkins-github-actions-qna.md) Q1–Q15 |
| Junior | Containers vs Virtual Machines | [03](./03-docker-qna.md) Q2, Q39 |
| Junior | Kubernetes basics | [04](./04-kubernetes-qna.md) Q1–Q20 |
| Junior | Infrastructure as Code (Terraform) | [06](./06-terraform-and-iac-qna.md) |
| Junior | Load Balancers | [08](./08-networking-and-security-fundamentals-qna.md), [13](./13-sre-incident-loadbalancing-servicemesh-qna.md) Q5–Q6, Q16 |
| Junior | Scaling concepts | [20](./20-devops-roadmap-gap-fill-qna.md) Q1, [04](./04-kubernetes-qna.md) Q27, Q30, [07](./07-aws-cloud-qna.md) Q20 |
| Junior | Monitoring and Logging | [11](./11-monitoring-logging-observability-qna.md) Q1–Q10, [20](./20-devops-roadmap-gap-fill-qna.md) Q6 |
| Junior | ConfigMaps and Secrets | [04](./04-kubernetes-qna.md) Q9, [20](./20-devops-roadmap-gap-fill-qna.md) Q3 |
| Mid | Designing CI/CD pipelines | [05](./05-cicd-jenkins-github-actions-qna.md), [14](./14-deployment-systemdesign-behavioral-qna.md) Q14–Q15 |
| Mid | Kubernetes troubleshooting | [04](./04-kubernetes-qna.md) Q36–Q38, Q40, Q49–Q53, Q56–Q57, [20](./20-devops-roadmap-gap-fill-qna.md) Q12, Q14 |
| Mid | Deployment strategies | [14](./14-deployment-systemdesign-behavioral-qna.md) Q1–Q13 |
| Mid | GitOps practices | [20](./20-devops-roadmap-gap-fill-qna.md) Q2, Q9–Q11, [`../GitOps.md`](../Continuous%20Delivery/GitOps.md) |
| Mid | Docker optimization | [03](./03-docker-qna.md) Q16–Q20, Q30–Q31, [20](./20-devops-roadmap-gap-fill-qna.md) Q15 |
| Mid | Application monitoring | [20](./20-devops-roadmap-gap-fill-qna.md) Q6–Q7, Q16–Q17, [11](./11-monitoring-logging-observability-qna.md) Q11–Q20 |
| Mid | Secrets management | [12](./12-security-devsecops-qna.md) Q12–Q13, [20](./20-devops-roadmap-gap-fill-qna.md) Q11 |
| Mid | Blue-Green and Canary deployments | [14](./14-deployment-systemdesign-behavioral-qna.md) Q3–Q4, [05](./05-cicd-jenkins-github-actions-qna.md) Q23, [20](./20-devops-roadmap-gap-fill-qna.md) Q13 |
| Senior | Production-grade Kubernetes design | [20](./20-devops-roadmap-gap-fill-qna.md) Q4, Q19, [04](./04-kubernetes-qna.md) Q42–Q48, Q54–Q55, Q58–Q59 |
| Senior | Reliability and Security | [13](./13-sre-incident-loadbalancing-servicemesh-qna.md), [12](./12-security-devsecops-qna.md) |
| Senior | Incident Management | [13](./13-sre-incident-loadbalancing-servicemesh-qna.md) Q2–Q4, Q9–Q13, Q19 |
| Senior | SLI, SLO, and Error Budgets | [11](./11-monitoring-logging-observability-qna.md) Q14–Q15, Q25, [13](./13-sre-incident-loadbalancing-servicemesh-qna.md) Q22, [20](./20-devops-roadmap-gap-fill-qna.md) Q17 |
| Senior | Supply Chain Security | [20](./20-devops-roadmap-gap-fill-qna.md) Q20, [12](./12-security-devsecops-qna.md) Q15, [03](./03-docker-qna.md) Q38 |
| Senior | Disaster Recovery | [20](./20-devops-roadmap-gap-fill-qna.md) Q5, Q21, [07](./07-aws-cloud-qna.md) Q28, [13](./13-sre-incident-loadbalancing-servicemesh-qna.md) Q20 |
| Senior | Cost Optimization | [20](./20-devops-roadmap-gap-fill-qna.md) Q8, Q18, Q22, [07](./07-aws-cloud-qna.md) Q27 |
| Senior | Observability at scale | [20](./20-devops-roadmap-gap-fill-qna.md) Q23, [11](./11-monitoring-logging-observability-qna.md) Q23–Q24 |

---

## ✅ SRE / DevOps interview topic checklist

Where each item of the common 11-area SRE/DevOps topic list is answered (Q&A) and studied (notes):

| Area | Topics → Q&A | Notes |
|---|---|---|
| Linux & OS | Process vs thread [01 Q9](./01-linux-and-scripting-qna.md) · high CPU/memory [28 Q01](./28-production-scenarios-rapid-round-qna.md), [40 Q01](./40-aws-eks-linux-troubleshooting-scenarios-qna.md) · virtual memory/OOM, disk I/O, zombie vs orphan [41 Q1–Q3](./41-linux-programming-dsa-gap-fill-qna.md) | [Processes & Performance](../Scripting/processes-and-performance.md), [Disk usage](../Scripting/linux-cmds.md#disk-usage-df-du-inodes) |
| Networking | Browser→server [31 Q01](./31-core-devops-scenarios-gap-fill-qna.md) · TCP/UDP, TLS [08](./08-networking-and-security-fundamentals-qna.md) Q13 · DNS [23 Q14](./23-how-it-works-internals-qna.md) · HTTP versions [41 Q4](./41-linux-programming-dsa-gap-fill-qna.md) · LB vs reverse proxy [08 Q16](./08-networking-and-security-fundamentals-qna.md) · latency [35 Q14](./35-observability-rca-scripting-go-qna.md) | [Networking fundamentals](../Networking%20and%20Security%20Fundamentals/networking-fundamentals.md), [LB vs reverse proxy](../Load%20Balancing/load-balancing-overview.md#4-reverse-proxy-vs-load-balancer) |
| Programming | CPU script [18 Q21](./18-practical-scripting-challenges-qna.md), [41 Q9](./41-linux-programming-dsa-gap-fill-qna.md) · log analysis [35 Q24](./35-observability-rca-scripting-go-qna.md), [41 Q10](./41-linux-programming-dsa-gap-fill-qna.md) · Go concurrency [35 Q29–Q30](./35-observability-rca-scripting-go-qna.md), [41 Q5](./41-linux-programming-dsa-gap-fill-qna.md) · backoff, multiprocessing, memory leaks [41 Q6–Q8](./41-linux-programming-dsa-gap-fill-qna.md) | [Python for DevOps Q&A](./15-python-for-devops-qna.md), [Shell scripting](../Scripting/shell-scripting-devops.md) |
| DSA | LRU, top-K, cycle, rate limiter, hashing, sliding window [41 Q11–Q16](./41-linux-programming-dsa-gap-fill-qna.md) | — |
| Docker & K8s | `docker run` internals [23 Q6](./23-how-it-works-internals-qna.md) · architecture [04 Q3](./04-kubernetes-qna.md) · CrashLoopBackOff [04 Q37, Q49–Q50](./04-kubernetes-qna.md) · workloads [04 Q18–Q19](./04-kubernetes-qna.md) · probes [04 Q15](./04-kubernetes-qna.md), [23 Q4](./23-how-it-works-internals-qna.md), DB checks & all-Pods-NotReady [43 Q1–Q11](./43-k8s-health-checks-mid-level-sre-qna.md) · service discovery [23 Q3](./23-how-it-works-internals-qna.md) · 503s [13 Q24](./13-sre-incident-loadbalancing-servicemesh-qna.md), [40 Q03](./40-aws-eks-linux-troubleshooting-scenarios-qna.md) · HPA/requests/limits [28 Q06](./28-production-scenarios-rapid-round-qna.md) | [Kubernetes deep dive](../Kubernetes/deep-dive) |
| Cloud & Terraform | VPC/NAT/routing [24 Q11](./24-aws-deep-dive-qna.md), [36](./36-aws-networking-deep-dive-qna.md) · multi-AZ, IAM, ASG [28 Q11–Q12](./28-production-scenarios-rapid-round-qna.md) · count vs for_each [06 Q18](./06-terraform-and-iac-qna.md) · locking & drift [28 Q13–Q14](./28-production-scenarios-rapid-round-qna.md) · cross-region DR [07 Q28](./07-aws-cloud-qna.md), [13 Q20](./13-sre-incident-loadbalancing-servicemesh-qna.md) | [Terraform](../Terraform%20and%20CF), [Cloud networking](../Cloud/Fundamentals/09-cloud-networking-for-devops.md) |
| CI/CD | Commit→prod [23 Q10](./23-how-it-works-internals-qna.md) · blue-green vs canary [13 Q18](./13-sre-incident-loadbalancing-servicemesh-qna.md) · zero-downtime & rollback [28 Q10](./28-production-scenarios-rapid-round-qna.md) · secrets [28 Q18](./28-production-scenarios-rapid-round-qna.md) · optimisation [05 Q24](./05-cicd-jenkins-github-actions-qna.md) | [CI fundamentals](../Continuous%20Integration/ci-fundamentals.md), [Deployment](../Deployment/deployment-strategies.md) |
| Observability | Metrics/logs/traces [35 Q6](./35-observability-rca-scripting-go-qna.md) · Prometheus/Grafana/OTel [28 Q15–Q16](./28-production-scenarios-rapid-round-qna.md) · RED/USE [35 Q12](./35-observability-rca-scripting-go-qna.md) · p99 [35 Q14](./35-observability-rca-scripting-go-qna.md) · cardinality & alert fatigue [11 Q13, Q21](./11-monitoring-logging-observability-qna.md) · end-to-end design [11 Q23](./11-monitoring-logging-observability-qna.md) | [Monitoring index](../Monitoring%20and%20Logging/index.md) |
| SRE & incidents | SLI/SLO/SLA/budgets [28 Q17](./28-production-scenarios-rapid-round-qna.md) · toil [13 Q11](./13-sre-incident-loadbalancing-servicemesh-qna.md) · MTTR/MTTD/MTBF [42 Q5](./42-system-design-staff-sre-qna.md) · P1 handling [13 Q12](./13-sre-incident-loadbalancing-servicemesh-qna.md) · postmortems [13 Q4](./13-sre-incident-loadbalancing-servicemesh-qna.md) · on-call [13 Q19](./13-sre-incident-loadbalancing-servicemesh-qna.md) | [Incident Response](../Incident%20Response%20and%20On-Call/incident-response-overview.md) |
| System design | URL shortener, distributed rate limiter, backpressure & cascading failures, millions of users [42 Q1–Q4](./42-system-design-staff-sre-qna.md) · CAP, consistency, replication vs sharding [17 Q8–Q12](./17-messaging-caching-distributed-systems-qna.md) · circuit breakers [13 Q15](./13-sre-incident-loadbalancing-servicemesh-qna.md) | [Resilience patterns](../Service%20Mesh/resilience-patterns.md) |
| Staff / Principal | Reliability standards, SLO adoption, cost, blast radius, influence, reliability vs features [42 Q6–Q11](./42-system-design-staff-sre-qna.md) | [FinOps](../FinOps%20and%20Cost%20Optimization/finops-overview.md) |

---

## 🧭 A note on using these to actually prepare

Memorizing these answers verbatim is the wrong way to use this. In a real interview:

- Interviewers probe follow-ups. Understanding *why* an answer is true (which every answer here tries to explain, not just state) is what lets you handle "okay, but what if X" follow-ups instead of freezing when the canned answer runs out.
- Senior-level questions here are deliberately scenario-shaped ("a Pod is stuck in X, walk through diagnosing it") because that's the actual format senior interviews use — reciting a definition when asked a scenario question is a common way strong candidates undersell themselves.
- If you can explain an answer here in your own words, using your own past project as the example instead of a generic one, you're in much better shape than if you can only repeat the text as written.

---

*Part of the [DevOps & Cloud Preparation Hub](../README.md). See [`../Index.md`](../Index.md) for the full repository index.*
