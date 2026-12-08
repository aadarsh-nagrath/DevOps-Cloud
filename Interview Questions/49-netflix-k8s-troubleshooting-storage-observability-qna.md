# Netflix-Style Senior Loop, K8s Troubleshooting, Storage, Observability & OpenShift: Interview Questions & Answers

> Part of the [Interview Questions](./README.md) hub. This file collects one more batch of real question lists: a Netflix-style senior DevOps loop (design, RCA, judgement), a Kubernetes troubleshooting drill, Kubernetes storage, an observability design round, AWS/EKS rounds, a Red Hat/OpenShift/Ansible round, a client-facing AWS round, and several "how does it work internally" lists. Questions already answered elsewhere in the hub are indexed in the tables below. Everything else is answered in full further down.
>
> New notes added with this file: [ResourceQuota & LimitRange](../Kubernetes/resource-quota-and-limitrange.md) · [VPC Endpoints & IGW/NAT/Egress-only IGW](../Cloud/AWS/aws-networking.md#3-private-access-to-aws-services-vpc-endpoints) · [Live cross-cloud DB migration with CDC](../Cloud/Fundamentals/06-cloud-migration.md#6-migrating-a-live-production-database-to-another-cloud-full-load--cdc)

---

## How to answer scenario questions (the lesson behind this list)

Knowing the tools isn't enough. Interviewers score your **approach**: how you narrow down, what you check first, when you protect customers vs. keep investigating.

| Scenario | ❌ Weak answer | ✅ Strong answer |
|---|---|---|
| Deploy succeeds, users get 5xx | "I'll check the Pods and restart them." | "I check when errors started and correlate with the deploy, look at logs and metrics for the new version vs. the old, and **roll back if customer impact is growing**, then debug the bad version off the hot path." |
| Latency 200 ms → 3 s, CPU/memory normal | "I'll check CPU/memory and scale." | "I break latency down by service and endpoint, use traces to find which span grew, check downstream dependencies (DB, cache, third-party), compare with recent changes, and **find the bottleneck before scaling**. Scaling a DB-bound service makes it worse." |
| No drift shown, but someone changed prod by hand | "terraform plan and apply." | "First understand what changed and why, compare state with real infra, assess the impact of reverting, then bring it back under IaC by codifying or reverting it, and close the access gap that allowed it." |
| Thousands of alerts at once | "Go through them one by one." | "Find the **first meaningful signal** and the common dependency, correlate alerts with metrics and logs, restore customer impact first, then do RCA." |

The pattern every strong answer follows: **scope (who/what/when) → correlate with change → mitigate customer impact → find root cause → prevent recurrence.** Say the tool *after* the reasoning, not instead of it.

---

## Already answered elsewhere

### Kubernetes troubleshooting drill
| Question | Where |
|---|---|
| If a Pod is down, how do you debug it? | [04 Q60](./04-kubernetes-qna.md), [28 Q05](./28-production-scenarios-rapid-round-qna.md) |
| What happens when a container crashes in Kubernetes? | [23 Q16](./23-how-it-works-internals-qna.md) (restartPolicy, exponential backoff 10 s → 5 min, ReplicaSet replaces deleted Pods) |
| What is CrashLoopBackOff / common reasons / how to troubleshoot | [04 Q37, Q49–Q50](./04-kubernetes-qna.md), [28 Q05](./28-production-scenarios-rapid-round-qna.md) |
| A Pod is Pending: reasons and how to troubleshoot | [04 Q36](./04-kubernetes-qna.md), [04 Q52](./04-kubernetes-qna.md) (autoscaler not scaling) |
| Which command first for a Pending Pod? | `kubectl describe pod <pod>`: the **Events** section shows the scheduler's `FailedScheduling` reason. See [04 Q36](./04-kubernetes-qna.md) |
| What does `kubectl describe pod` show? | [04 Q12](./04-kubernetes-qna.md), [43 Q26](./43-k8s-health-checks-mid-level-sre-qna.md) |
| Node becomes NotReady: what do you check? | [04 Q56, Q64](./04-kubernetes-qna.md), [40 Q02](./40-aws-eks-linux-troubleshooting-scenarios-qna.md) |
| Accessible inside the cluster but not from outside | [04 Q62](./04-kubernetes-qna.md), [28 Q08](./28-production-scenarios-rapid-round-qna.md) |
| Exposed, but traffic doesn't reach backend Pods | [28 Q08](./28-production-scenarios-rapid-round-qna.md), [../Kubernetes/deep-dive/01](../Kubernetes/deep-dive/01-services-endpoints-ports.md) |
| 502 / 503 errors | [40 Q03](./40-aws-eks-linux-troubleshooting-scenarios-qna.md), [13 Q24](./13-sre-incident-loadbalancing-servicemesh-qna.md) |
| Intermittent 503s | [44 Q02](./44-senior-platform-design-scenarios-qna.md) |
| Deployment succeeded, all Pods Running, users get 503 | [13 Q24](./13-sre-incident-loadbalancing-servicemesh-qna.md), [44 Q02](./44-senior-platform-design-scenarios-qna.md) |
| Container keeps restarting, no errors in logs | [04 Q50](./04-kubernetes-qna.md), [46 Q24](./46-ecs-pods-cloud-senior-scenarios-gap-fill-qna.md) (OOMKilled vs Evicted) |
| Node goes down: what happens to its Pods? | [04 Q64](./04-kubernetes-qna.md) |
| Failed rollout | [43 Q18](./43-k8s-health-checks-mid-level-sre-qna.md) |
| Requests/limits tuning, autoscaling with fluctuating traffic | [28 Q06](./28-production-scenarios-rapid-round-qna.md), [04 Q28–Q30](./04-kubernetes-qna.md) |
| CPU throttling vs OOMKilled | [43 Q16](./43-k8s-health-checks-mid-level-sre-qna.md), [04 Q61](./04-kubernetes-qna.md), [35 Q15](./35-observability-rca-scripting-go-qna.md) |
| Secure secrets in Kubernetes | [20 Q3](./20-devops-roadmap-gap-fill-qna.md), [43 Q15](./43-k8s-health-checks-mid-level-sre-qna.md) |
| Backup and restore strategy for a cluster | [20 Q21](./20-devops-roadmap-gap-fill-qna.md) (Velero), [../Kubernetes/deep-dive/14 §8](../Kubernetes/deep-dive/14-advanced-workloads-and-multitenancy.md#8-backup-and-dr-with-velero) |
| CrashLoopBackOff or ImagePullBackOff: exact steps | [28 Q05](./28-production-scenarios-rapid-round-qna.md), [04 Q38](./04-kubernetes-qna.md) |

### "How it works internally" lists (both 20-question lists)
All 20 questions of the "internals" list (scheduler, `kubectl apply`, service discovery, probes, HPA, `docker run`, layer caching, Terraform DAG and locking, commit→deploy, parallel jobs, ALB routing, CloudFront, DNS, merge vs rebase, self-healing, rolling deployment, logs/metrics/traces, outage approach, common mistakes) are answered one-to-one in **[23 How It Works Internally](./23-how-it-works-internals-qna.md)**.

The "Bash and Python proficiency" list (really a fundamentals list):
| Question | Where |
|---|---|
| CI/CD pipeline end-to-end | [23 Q10](./23-how-it-works-internals-qna.md) |
| What happens on `docker run` | [23 Q6](./23-how-it-works-internals-qna.md) |
| How Kubernetes schedules Pods | [23 Q1](./23-how-it-works-internals-qna.md), [04 Q44](./04-kubernetes-qna.md) |
| CrashLoopBackOff | [04 Q37](./04-kubernetes-qna.md) |
| Readiness vs liveness | [04 Q15](./04-kubernetes-qna.md), [23 Q4](./23-how-it-works-internals-qna.md) |
| Kubernetes architecture | [04 Q3–Q4](./04-kubernetes-qna.md) |
| Service discovery | [23 Q3](./23-how-it-works-internals-qna.md) |
| `kubectl apply` internals | [23 Q2](./23-how-it-works-internals-qna.md), [04 Q21](./04-kubernetes-qna.md) |
| Deployment vs StatefulSet vs DaemonSet | [04 Q18–Q19](./04-kubernetes-qna.md) |
| Config management across environments | [48 G-11](./48-two-round-project-deep-dive-payments-qna.md), [20 Q12](./20-devops-roadmap-gap-fill-qna.md) |
| Terraform state and dependencies | [06 Q5, Q17](./06-terraform-and-iac-qna.md), [23 Q8–Q9](./23-how-it-works-internals-qna.md) |
| Terraform drift | [06 Q20](./06-terraform-and-iac-qna.md), [28 Q14](./28-production-scenarios-rapid-round-qna.md) |
| IaC for multiple environments | [06 Q22](./06-terraform-and-iac-qna.md) |
| DNS step by step | [23 Q14](./23-how-it-works-internals-qna.md) |
| L4 vs L7 load balancers | [08 Q16](./08-networking-and-security-fundamentals-qna.md), [24 Q25](./24-aws-deep-dive-qna.md) |
| App slow under load: find bottlenecks | [13 Q25](./13-sre-incident-loadbalancing-servicemesh-qna.md), [46](./46-ecs-pods-cloud-senior-scenarios-gap-fill-qna.md) (5→50 replica bottlenecks) |
| Monitoring and alerting design | [11 Q21, Q23](./11-monitoring-logging-observability-qna.md) |
| Secure service-to-service auth | [44 Q08](./44-senior-platform-design-scenarios-qna.md) |
| Zero-downtime deployments | [28 Q10](./28-production-scenarios-rapid-round-qna.md), [04 Q39, Q59](./04-kubernetes-qna.md) |
| Production down: step-by-step debugging | [23 Q19](./23-how-it-works-internals-qna.md), [13 Q12](./13-sre-incident-loadbalancing-servicemesh-qna.md) |

### Senior platform set (with hints)
| Question | Where |
|---|---|
| Zero-downtime deploys for stateful apps on K8s | [44 Q03](./44-senior-platform-design-scenarios-qna.md), plus [SR-1](#sr-1-how-do-you-design-zero-downtime-deployments-for-stateful-apps-on-kubernetes) below |
| Terraform state is 200 MB and plan takes 12 min | [44 Q05](./44-senior-platform-design-scenarios-qna.md) |
| Pods Running, users see 503 | [44 Q02](./44-senior-platform-design-scenarios-qna.md) |
| Secrets across 50+ services without exposing Vault | [20 Q24](./20-devops-roadmap-gap-fill-qna.md), [28 Q18](./28-production-scenarios-rapid-round-qna.md) |
| GitOps for multiple teams with independent releases | [44 Q04](./44-senior-platform-design-scenarios-qna.md) |
| Image passed scans but got exploited | [44 Q06](./44-senior-platform-design-scenarios-qna.md) |
| SLO-based alerting without fatigue | [20 Q17](./20-devops-roadmap-gap-fill-qna.md), [11 Q21](./11-monitoring-logging-observability-qna.md) |
| Upgrade a K8s cluster with zero downtime | [04 Q47](./04-kubernetes-qna.md), [33](./33-platform-engineering-deep-dive-qna.md) (EKS upgrades) |
| Cut cloud cost 20–40% without hurting performance | [42 Q08](./42-system-design-staff-sre-qna.md), [24 Q44](./24-aws-deep-dive-qna.md), [47 FinOps round](./47-retail-trading-policy-finops-rounds-qna.md) |

### Category list (Linux → architecture)
| Question | Where |
|---|---|
| High CPU or memory | [28 Q01](./28-production-scenarios-rapid-round-qna.md), [40 Q01](./40-aws-eks-linux-troubleshooting-scenarios-qna.md) |
| Linux server at 100% CPU: find why | [40 Q01](./40-aws-eks-linux-troubleshooting-scenarios-qna.md), [13 Q23](./13-sre-incident-loadbalancing-servicemesh-qna.md) |
| Disk and network issues | [28 Q01](./28-production-scenarios-rapid-round-qna.md), [41 Q02](./41-linux-programming-dsa-gap-fill-qna.md), [38 L-1](./38-vpc-terraform-grafana-linux-scenarios-qna.md) |
| Blue-green vs canary | [13 Q18](./13-sre-incident-loadbalancing-servicemesh-qna.md), [14 Q3–Q4](./14-deployment-systemdesign-behavioral-qna.md) |
| Safely roll back a failed release | [28 Q10](./28-production-scenarios-rapid-round-qna.md) |
| Works locally, fails in production | [39 CI-4](./39-ansible-aws-fintech-production-scenarios-qna.md) |
| Handle a NotReady node | [04 Q56, Q64](./04-kubernetes-qna.md) |
| Manage Terraform state safely | [28 Q13](./28-production-scenarios-rapid-round-qna.md), [06 Q11–Q13](./06-terraform-and-iac-qna.md) |
| EC2 healthy, app unreachable | [07 Q36](./07-aws-cloud-qna.md), and [AWS-3](#aws-3-a-service-listens-on-a-port-but-is-unreachable-from-outside-debug-it) below |
| Highly available infrastructure | [28 Q11](./28-production-scenarios-rapid-round-qna.md) |
| CPU/memory normal, latency 10x | [13 Q25](./13-sre-incident-loadbalancing-servicemesh-qna.md), [28 Q15](./28-production-scenarios-rapid-round-qna.md) |
| Thousands of alerts at once | [38 R-7](./38-vpc-terraform-grafana-linux-scenarios-qna.md) |
| Logs look normal, users report failures / dashboards green, customers slow | [39 OB-1](./39-ansible-aws-fintech-production-scenarios-qna.md) |
| Root Cause Analysis | [35](./35-observability-rca-scripting-go-qna.md) (RCA structure, 5 Whys) |
| Disaster recovery | [07 Q28](./07-aws-cloud-qna.md), [24 Q77](./24-aws-deep-dive-qna.md) |
| Centralized monitoring and logging | [11 Q23](./11-monitoring-logging-observability-qna.md) |

### AWS / EKS / Terraform list
| Question | Where |
|---|---|
| Avoid static IAM keys: IRSA / Pod Identity | [33 Q52](./33-platform-engineering-deep-dive-qna.md); CI side in [EK-2](#ek-2-how-do-you-avoid-static-iam-keys-in-cicd-and-eks) below |
| Production AWS cost reduction | [24 Q44](./24-aws-deep-dive-qna.md), [42 Q08](./42-system-design-staff-sre-qna.md) |
| Zero-downtime EKS cluster and node upgrades | [04 Q47](./04-kubernetes-qna.md), [33](./33-platform-engineering-deep-dive-qna.md) |
| Trace a request DNS → ALB/Ingress → Service → CNI → Pod | [04 Q26](./04-kubernetes-qna.md), [31 Q01](./31-core-devops-scenarios-gap-fill-qna.md), [../Kubernetes/networking deep dive](../Kubernetes/networking/kubernetes-networking-deep-dive.md) |
| Terraform repos and S3 state for DEV/QA/UAT/PROD | [06 Q22](./06-terraform-and-iac-qna.md), [48 G-11](./48-two-round-project-deep-dive-payments-qna.md) |
| Console change caused drift: detect and fix | [28 Q14](./28-production-scenarios-rapid-round-qna.md), [46 Q49](./46-ecs-pods-cloud-senior-scenarios-gap-fill-qna.md) |
| 35-minute pipeline → faster | [44](./44-senior-platform-design-scenarios-qna.md) index (30 → 5 min), [05 Q24](./05-cicd-jenkins-github-actions-qna.md) |
| Argo CD vs push pipelines, secrets in Git | [20 Q2, Q11](./20-devops-roadmap-gap-fill-qna.md) |
| High load average with low CPU (iowait, memory pressure) | [01 Q71](./01-linux-and-scripting-qna.md), [38 S-1](./38-vpc-terraform-grafana-linux-scenarios-qna.md) |
| Move from CPU/memory alerts to SLI/SLO alerting | [20 Q17](./20-devops-roadmap-gap-fill-qna.md), [11 Q25](./11-monitoring-logging-observability-qna.md) |

### Rounds: Linux/AWS/EKS ownership & Red Hat/OpenShift
| Question | Where |
|---|---|
| What happens when Linux runs out of memory | [41 Q01](./41-linux-programming-dsa-gap-fill-qna.md), [01 Q46](./01-linux-and-scripting-qna.md) |
| A process is eating disk I/O | [41 Q02](./41-linux-programming-dsa-gap-fill-qna.md) |
| ALB vs NLB | [24 Q25](./24-aws-deep-dive-qna.md), [07 Q35](./07-aws-cloud-qna.md) |
| Zero-downtime deploys on EKS / auto-rollback | [28 Q10](./28-production-scenarios-rapid-round-qna.md), [20 Q13](./20-devops-roadmap-gap-fill-qna.md) (Argo Rollouts analysis) |
| Tell me about a system you owned end to end / most challenging incident | [14 Q17](./14-deployment-systemdesign-behavioral-qna.md), [35](./35-observability-rca-scripting-go-qna.md) (STAR RCA story) |
| Boot process from power-on to login | [34 Q1](./34-onprem-banking-infrastructure-qna.md) |
| SELinux contexts | [34 Q3](./34-onprem-banking-infrastructure-qna.md) |
| Ansible idempotency | [09 Q6](./09-ansible-and-config-management-qna.md), [39 AN-9](./39-ansible-aws-fintech-production-scenarios-qna.md) |
| Ansible Vault | [09 Q16](./09-ansible-and-config-management-qna.md), [39 AN-18](./39-ansible-aws-fintech-production-scenarios-qna.md) |
| Roles vs playbooks | [39 AN-16–AN-17](./39-ansible-aws-fintech-production-scenarios-qna.md) |
| Patch 500 RHEL servers with no surprises | [34 Q5](./34-onprem-banking-infrastructure-qna.md), [39 AN-30](./39-ansible-aws-fintech-production-scenarios-qna.md) |

### Client-facing AWS round & scenario list
| Question | Where |
|---|---|
| A situation where you used AWS Lambda | [07 Q33](./07-aws-cloud-qna.md), [32 R2-07](./32-two-round-devops-aws-interview-qna.md) |
| Instance types you've used / how to change type | [39 EC-2, EC-3](./39-ansible-aws-fintech-production-scenarios-qna.md) |
| Daily responsibilities | [37 D-1](./37-devops-fundamentals-screening-round-qna.md) |
| Handling deployment failures | [28 Q10](./28-production-scenarios-rapid-round-qna.md) |
| Technical and business benefits of DevOps culture | [16](./16-agile-scrum-devops-culture-qna.md) (CALMS, Three Ways), [14 Q10](./14-deployment-systemdesign-behavioral-qna.md) |
| Branching strategy | [02 Q38, Q44](./02-git-version-control-qna.md), [29 Q10](./29-jenkins-k8s-helm-interview-rounds-qna.md) |
| Explain your project's pipeline | [48](./48-two-round-project-deep-dive-payments-qna.md) (CI/CD with security tools) |
| Intermittent timeouts: app, network, infra or LB? | [36 Q53](./36-aws-networking-deep-dive-qna.md), [46](./46-ecs-pods-cloud-senior-scenarios-gap-fill-qna.md) (connect vs read timeouts) |
| Deploy succeeded, response time 200 ms → 3 s | [28 Q21](./28-production-scenarios-rapid-round-qna.md) |
| Stable CI/CD suddenly fails with no pipeline changes | [28 Q09](./28-production-scenarios-rapid-round-qna.md) |
| Reduce infra cost 30% | [42 Q08](./42-system-design-staff-sre-qna.md) |

---

# New answers

## Round A: Netflix-style senior loop

### NF-1. Design a streaming backend that stays up when an entire AWS region goes down.
**Goal:** a region loss is a **traffic-steering event, not an outage**. That means **active-active across ≥3 regions**, each sized to absorb the others' load.

- **Stateless edge and API tier in every region.** API gateway + microservices on K8s/ASGs, identical in each region, deployed by the same pipeline region by region (never all at once).
- **Traffic steering:** DNS (Route 53 latency/geo records with health checks, low TTL) or a global anycast front door (Global Accelerator / own edge) sends users to the nearest healthy region. Failover = shift the weights. Netflix's real approach is "evacuate the region": push traffic out deliberately rather than waiting for health checks.
- **Capacity:** with 3 regions, each must run at **≤ ~66%** so that losing one region still fits. Pre-scale before evacuating, because cold scaling under a thundering herd is too slow.
- **Data:**
  - User/session/viewing-history state in a **multi-region, multi-master store** (Cassandra with `LOCAL_QUORUM` writes replicated async to other regions; DynamoDB Global Tables). Accept eventual consistency for things like "continue watching".
  - Strongly consistent data (billing, account) has a single writer region with fast promotion, or goes through a globally consistent store. Keep that set small.
  - Caches (EVCache/Redis) are **regional** and get warmed by cross-region replication of writes, so evacuating doesn't hit cold caches.
- **Video bytes don't depend on the region**: they come from the CDN (Open Connect appliances inside ISPs). A region outage affects the control plane (login, browse, license, play URLs), not segments already being streamed.
- **Prove it:** regular region-evacuation drills (Chaos Kong) in production, with dashboards on the "streams started per second" (SPS) metric during the drill.

### NF-2. How would you design video delivery so playback starts fast anywhere in the world?
Time-to-first-frame is the sum of: **control-plane calls** (auth, manifest, DRM license) + **first segment download** + **decode**. Attack each.
- **Push content close to users:** a CDN with caches inside ISPs / IXPs (Netflix Open Connect). **Pre-position** popular titles off-peak (predictive fill) rather than caching on first miss.
- **Steering:** the playback API returns a ranked list of nearby, healthy cache URLs for that client's network (by BGP/ASN and measured health), not just one.
- **Adaptive bitrate (ABR):** encode each title into a ladder of bitrates (per-title / per-shot encoding). The player **starts at a low bitrate** to fill the buffer fast, then ramps up. Short segments (2–4 s) for the start.
- **Cut control-plane round trips:** parallelize manifest + license requests, cache licenses, prefetch the manifest while the user hovers on a title, keep connections warm (HTTP/2, TLS session resumption, QUIC/HTTP3).
- **Codecs:** AV1/HEVC give the same quality at fewer bytes, which matters most on mobile.
- **Measure** play-start time p50/p95/p99 per country, ISP and device; that's the SLI.

### NF-3. Design a system that can lose 30% of its servers mid-stream and nobody notices.
- **N+30% headroom:** run so that 70% of the fleet can carry peak. Autoscaling replaces lost capacity, but headroom covers the gap until it does.
- **Stateless servers:** no session pinned to a box. State lives in replicated stores; any server can serve any request.
- **Spread failure domains:** instances evenly over ≥3 AZs (topology spread constraints / ASG AZ balancing), so 30% is never "all of one AZ plus some".
- **Fast detection and removal:** aggressive LB health checks and outlier detection (eject hosts with 5xx/latency spikes), client-side load balancing with retries to a **different** host.
- **Retries that don't amplify:** timeouts + idempotent retries with jitter + retry budgets; circuit breakers so the 70% left aren't buried in retry storms.
- **Client resilience:** the video player has a buffer (tens of seconds), and segment fetches fail over to the next CDN URL in the list. A dead server costs one retried segment request, invisible to the viewer.
- **Load shedding:** if headroom runs out, shed low-priority work (prefetch, logging, recommendations) before playback.
- **Prove it:** Chaos Monkey killing instances continuously in production makes this the normal state, not a special one.

### NF-4. How do you design autoscaling for an evening peak that is 5x the morning?
- **Predictive + reactive.** The peak is daily and predictable, so **scale ahead of it**: scheduled scaling or predictive scaling (AWS predictive scaling / Netflix Scryer-style forecasts from last weeks' same-hour traffic). Reactive target tracking handles the error around the forecast.
- **Scale on the right signal:** requests per second per instance or concurrency, not CPU alone (CPU lags and differs per service). Target ~50–60% of measured per-instance capacity.
- **Asymmetric policy:** scale **up fast** (big steps, short cooldown), scale **down slowly** (stabilization window). The cost of over-capacity for 20 min is tiny compared with an under-provisioned peak.
- **Startup time is the real limit:** pre-baked AMIs/images, warm pools, slim containers, readiness gated on warm caches. If it takes 8 minutes to be useful, the forecast has to lead by ~10.
- **Dependencies scale too:** DB connections, cache cluster, Kafka partitions and **cloud account limits** (instance quotas, IPs in subnets) must handle 5x. Load test at 1.5× the expected peak.
- **On K8s:** HPA (or KEDA on RPS) + Cluster Autoscaler/Karpenter for nodes, with **overprovisioning pause Pods** (low PriorityClass) to hold spare nodes, so new Pods get placed instantly.

### NF-5. Design a canary that catches a bad release before it reaches millions of streams.
- **Real traffic, small blast radius:** route ~1% of production to the canary, and run a **baseline** (the old version, freshly deployed at the same size) next to it. Compare canary vs baseline, not canary vs the long-running fleet, whose caches and uptime differ.
- **Automated statistical judgement** (Kayenta / Argo Rollouts AnalysisTemplates): compare error rate, latency p50/p99, CPU/memory, **and the business metric** (streams started per second, play failures, rebuffer rate) with statistical tests. Fail fast if any key metric is significantly worse.
- **Stages:** 1% → 5% → 25% → 100%, with a bake time at each stage long enough to see slow failures (leaks, cache expiry, cron jobs). **Region by region**, never all regions at once.
- **Automatic rollback** on failed analysis, with no human in the loop needed.
- **Watch the slow killers:** memory leaks, connection pool exhaustion and cert/token expiry show up after an hour. Keep the analysis running after full rollout, or keep a long-running canary.
- **Device diversity:** some bugs only hit specific TVs/apps. Segment the canary metrics by device type so a 100% failure on one device type isn't diluted to 0.1% overall.

### NF-6. How would you build graceful degradation so recommendations can fail but Play never does?
- **Classify dependencies:** *critical path* (auth, play URL, license, playback) vs *enhancements* (recommendations, artwork personalization, ratings, "because you watched").
- **Every non-critical call has a fallback:** timeout + circuit breaker (Hystrix/resilience4j-style), and on failure return a **static or cached default**: popular titles for the region, the last known personalized row from cache, generic artwork. The page renders; it's just less personal.
- **Isolate resources (bulkheads):** separate thread pools / connection pools / instances per dependency, so a slow recommendation service can't exhaust the threads that serve Play.
- **Tight timeouts on enhancements:** the homepage waits ~100 ms for recommendations, then uses the fallback. Don't let the slowest dependency set the page latency.
- **Play path is minimal and separate:** its own services, its own capacity, and no synchronous calls to non-critical systems. Even logging/analytics on the play path is async and fire-and-forget.
- **Priority-based load shedding:** under overload, shed by request priority. Prefetch and logging go first, browse next, Play last.
- **Test it:** chaos/failure-injection tests (FIT) that fail recommendations in production for a small cohort and verify play-start rate doesn't move.

### NF-7. Playback errors rise in one country only. Where do you start?
"Only one country" is the clue: **find what's local to that country.**
1. **Scope precisely:** all ISPs or one? all devices or one type/app version? all titles or some? since when? Slice play-failure metrics by country × ISP × device × CDN node × error code.
2. **Error codes say which layer:** DRM/license errors vs manifest/API errors vs segment download (HTTP 4xx/5xx/timeouts from CDN).
3. **Common local causes:**
   - **CDN/ISP:** an Open Connect appliance or edge PoP in that country unhealthy, full or misrouted; a BGP change at an ISP; a peering link saturated.
   - **DNS:** the steering service sending users to a far or dead node; a local resolver issue.
   - **Regulatory/geo:** licensing or geo-IP database update that now mis-classifies IP ranges; a government block on a domain.
   - **Recent change** scoped to that country: catalogue/licensing push, localized config, payment/auth partner.
   - **Device popular only there:** a regional TV brand with an app update.
4. **Mitigate first:** steer that ISP/country to healthy caches in neighbouring locations, roll back the localized change, and tell the ISP if their network is at fault.
5. Then RCA, plus an alert on **per-country** play-failure SLIs. A global average would have hidden this.

### NF-8. A region failover works, but streams started before it keep buffering. Why?
New streams pick the healthy region; **existing sessions still hold references to the old world**:
- **Pinned endpoints:** the player got a manifest/session with URLs or a session token tied to the failed region's services (license renewal, heartbeat, next-episode, bitrate-switch manifest calls). Those calls time out, then retry against the dead region.
- **DNS caching:** clients/OS/ISP resolvers keep the old IP past the TTL. Long-lived HTTP/2 or keep-alive connections never re-resolve at all.
- **Session state not replicated:** the surviving region doesn't recognize the session/license, so every renewal fails and the player retries, then buffers.
- **Thundering herd:** all moved sessions re-authenticate and re-fetch at once, and cold caches in the surviving region slow everything.
- **Fixes:** make sessions region-independent (replicated session store, tokens any region can validate), use globally routed endpoints (anycast / global hostname) instead of regional hostnames in manifests, client logic that re-resolves and fails over on errors, connection max-age so long connections recycle, jittered retries, and pre-warmed capacity and caches in the surviving region.

### NF-9. A deploy looks healthy, then error rate climbs for an hour. What do you suspect?
Things that **grow with time or traffic** rather than failing at startup:
- **Resource leaks:** memory (GC pauses → timeouts → OOMKill), file descriptors, threads, DB/HTTP **connection pool** exhaustion.
- **Caches expiring:** the old version's warm cache entries expire over their TTL (often ~1 h), and the new code path for misses is slow or broken, or the new key format means every request misses (a cache stampede on the backing DB).
- **Gradual rollout effects:** the bad version's share grows as the rollout progresses, or HPA adds new-version Pods.
- **Slow-burning dependencies:** a new query without an index gets slower as a table/queue grows; retries amplify load.
- **Time-based triggers:** tokens/credentials refreshed hourly with a new, broken code path; cron jobs; log rotation; certificate reload.
- **Downstream saturation:** a new extra call per request quietly doubles load on a shared service until it tips over.
- **Approach:** correlate errors with Pod age and version label, check memory/fd/connection-pool graphs per version, look at cache hit ratio and DB latency, then **roll back** once it's tied to the release. Lesson for the canary: bake time must exceed the TTL/leak horizon.

### NF-10. Your chaos experiment caused a real outage. What was different from staging?
Typical gaps between staging and production:
- **Scale and load:** staging had 5% of the traffic, so the remaining capacity after killing nodes was plenty. In production, the retry storm and lost capacity tipped it over. **Headroom** is a prod-only property.
- **Real dependencies and shared resources:** production shares a DB, cache or rate-limited third-party API with other services. Staging used mocks or a dedicated copy.
- **Configuration drift:** different timeouts, retry counts, replica counts, PDBs, autoscaling limits or failover settings.
- **Hidden coupling:** a "non-critical" service that is synchronously on the critical path only in production (a feature flag on, a partner integration).
- **Blast radius and abort:** the experiment wasn't scoped to a small cohort, had no automated **stop condition** tied to the steady-state metric (e.g. SPS dropping by more than X%), or the abort itself was slow.
- **Time:** run during peak instead of a quiet window.
- **What to do:** treat it as a real incident with a blameless postmortem. Next time: define the steady-state hypothesis, start with the smallest blast radius in production, add automated abort conditions, and run game days with the owning team present. The outage did find a real weakness, which is the point of chaos engineering, but it should have been found cheaper.

### NF-11. You can roll back or fix forward during peak hours. How do you decide?
**Default to rollback.** It's the fastest known-good path. Fix forward only when rollback is impossible or worse.

| Choose **rollback** when | Choose **fix forward** when |
|---|---|
| The release is clearly the cause and the previous version is known good | Rollback is **unsafe**: irreversible schema migration, data already written in a new format the old code can't read |
| Rollback is tested and fast (minutes) | The fix is tiny, understood, already tested, and ships faster than a rollback (e.g. a feature-flag flip, a config value) |
| Customer impact is significant and growing | Rollback would reintroduce a worse bug or security issue that this release fixed |
| You don't yet understand the cause | |

During peak, uncertainty is expensive. **Mitigate first, debug second.** A feature-flag kill switch is often the best of both: it disables the new code path instantly without a deploy. Pre-agree the rule ("if the canary fails or errors exceed X, roll back without debate") so nobody argues at 8 pm. Afterwards, ask why the change wasn't backward-compatible enough to roll back easily (expand/contract migrations, see [EK-4](#ek-4-how-do-you-handle-database-schema-rollbacks-when-a-bluegreen-or-canary-deployment-fails)).

### NF-12. Tell me about killing a feature for reliability reasons.
Behavioral (STAR). Shape of a strong answer:
- **Situation:** a feature that added risk out of proportion to its value. Example: a real-time "who else is watching" widget that made a synchronous call on the homepage path and caused two incidents in a month during peak.
- **Task:** you owned reliability for the service; the error budget was burning.
- **Action:** quantified it (X% of homepage errors, Y minutes of SLO burn traced to this dependency), proposed options (make it async with a fallback, cache it, or remove it), took the data to the product owner, agreed to put it behind a flag and turn it off, then removed the code.
- **Result:** error-budget burn dropped, incidents stopped. The product team later rebuilt it async with a fallback.
- **What it shows:** you use data (SLOs, error budgets) rather than opinion, you involve stakeholders, you offer alternatives rather than just saying no, and you follow through to code removal. Use a real example of your own.

### NF-13. How do you run a blameless postmortem that actually changes something?
Basics of blameless postmortems: [13 Q4](./13-sre-incident-loadbalancing-servicemesh-qna.md). What makes one *change* things:
- **Timeline from data** (alerts, deploy logs, chat), written soon while memory is fresh.
- **Ask "how did the system let this happen?"** not "who did it". Every "human error" finding is rewritten as a missing guardrail: why could one command delete prod? why didn't the canary catch it?
- **Multiple contributing factors**, not one root cause. Look at detection (why did it take 20 min to notice?), response (why 40 min to mitigate?), and the trigger.
- **Few, owned, time-boxed action items** with an owner, a due date and a ticket. Prefer **systemic fixes** (automation, guardrails, tests, alerts) over "be more careful" or "update the wiki".
- **Track to completion:** review open postmortem actions in a weekly ops review; reliability work gets real sprint capacity (error-budget policy helps).
- **Close the loop:** check whether similar incidents recur, share learnings beyond the team (postmortem reading club, searchable archive), and add a regression test or a chaos experiment that proves the fix.

---

## Round B: Kubernetes troubleshooting gap-fill

### KT-1. 6 Pods are Running and 4 aren't. How do you troubleshoot?
Some Pods working means the image and config are probably fine. **Look for what differs between the healthy and unhealthy ones.**
```bash
kubectl get pods -l app=web -o wide          # STATUS, NODE, restarts: are the 4 on the same node(s)?
kubectl describe pod <bad-pod>               # Events: FailedScheduling? Pull errors? Probe failures?
kubectl get rs -l app=web                    # two ReplicaSets? → a rollout is mid-way / stuck
kubectl logs <bad-pod> --previous
```
| Pattern | Likely cause |
|---|---|
| 4 are `Pending` | No capacity / quota / affinity / topology spread / PVC can't bind in that AZ |
| All 4 on the same node | That node is broken: NotReady, DiskPressure, CNI out of IPs, can't reach the registry |
| 4 belong to the **new** ReplicaSet | The new version is broken; the rollout stopped (`maxUnavailable`) and the old Pods keep serving |
| Different AZ/zone | Zone-specific: EBS volume in another AZ, subnet out of IPs, zonal outage |
| `CrashLoopBackOff` on some only | Per-Pod state: StatefulSet ordinal with corrupt data, a dependency only some Pods hit, race at startup, a node-specific kernel/sysctl |
| `0/1 Running` (not Ready) | Readiness probe fails: a dependency, a warm-up time longer than the probe allows |

### KT-2. Only 20 of 40 Pods were created after a deployment. How do you investigate?
"**Created**" is the key word: the missing Pods don't exist at all, so `kubectl get pods` shows nothing about them. The ReplicaSet failed to create them.
```bash
kubectl describe deploy web                # Conditions: ReplicaFailure? Progressing?
kubectl describe rs <new-rs>               # Events: FailedCreate ... ← the real reason
kubectl get events --field-selector reason=FailedCreate
kubectl describe quota -n <ns>             # Used vs Hard
```
Causes:
- **ResourceQuota exceeded** (pods count, `requests.cpu/memory`): `exceeded quota`. This is the #1 cause. See [ResourceQuota note](../Kubernetes/resource-quota-and-limitrange.md).
- **LimitRange violation:** a container above the max, or missing requests in a quota'd namespace.
- **Admission webhook / policy** (Kyverno, Gatekeeper, PSA) rejecting the Pod spec, or a webhook timing out.
- **Rollout pacing:** if the Pods exist but aren't ready, it's `maxSurge`/`maxUnavailable` holding the rollout, not a creation failure.
- If they were created but are `Pending`, it's scheduling instead: node capacity, Cluster Autoscaler max size, subnet IPs (EKS VPC CNI), PVCs.
- Also check the Deployment wasn't scaled by an **HPA** (`kubectl get hpa`), which can override `replicas: 40`.

### KT-3. Three nodes, one isn't receiving traffic. How do you identify, troubleshoot and fix it?
**Identify:**
```bash
kubectl get nodes -o wide                         # Ready? IPs?
kubectl get pods -o wide -l app=web               # any app Pods on node-3 at all?
kubectl get endpointslices -l kubernetes.io/service-name=web -o wide   # are node-3 Pod IPs in endpoints and ready?
```
In the cloud: check the **LB target group**. Is node-3 / its Pods `unhealthy` or `unused`?

**Common causes, in the order to check:**
1. **No Pods there:** affinity, taints, or the scheduler packed them elsewhere. Traffic never "goes to a node" in Kubernetes; it goes to Pods (with `externalTrafficPolicy: Local` the node only receives traffic if it hosts a Pod).
2. **Pods there but not Ready:** readiness probe failing only on that node (can't reach the DB from that subnet/AZ, DNS broken on that node).
3. **LB health check failing for that node:** security group / NACL on that node's subnet, `externalTrafficPolicy: Local` with no local Pod (health check port answers 503 by design), node in a different target group or AZ not enabled on the LB.
4. **kube-proxy / CNI broken on that node:** `kubectl -n kube-system get pods -o wide | grep node-3`; iptables/IPVS rules missing; CNI out of IPs. Test from that node: `curl <podIP>:<port>`, `curl <clusterIP>:<port>`.
5. **Node marked unschedulable or excluded:** cordoned, or carries the `node.kubernetes.io/exclude-from-external-load-balancers` label.

**Fix:** depends on the cause. Restart kube-proxy/CNI Pod, fix the SG, spread Pods with `topologySpreadConstraints`. If the node is just broken: `cordon` → `drain` → replace it (nodes are cattle).

### KT-4. A service becomes inaccessible after an Ingress update. What do you verify?
The change is the prime suspect, so **diff it**: `git diff`, `kubectl diff`, or Argo CD history. Then walk the chain:
1. **Ingress object:** `kubectl describe ingress`. Correct `ingressClassName`? Host and path right? `pathType` changed (`Prefix` vs `Exact`)? Backend **service name and port** still match? Any events with errors?
2. **Controller accepted it:** controller logs (`kubectl logs -n ingress-nginx deploy/ingress-nginx-controller`). Look for invalid annotations, snippet rejected, config reload failed. With NGINX, one bad Ingress can break the reload for **all** hosts.
3. **Annotations:** rewrite-target regex, backend protocol (HTTP vs HTTPS → 502), SSL redirect loops, auth annotations, ALB `group.name` merges.
4. **TLS:** `secretName` exists in the **same namespace** and holds a valid cert for the host; cert-manager Certificate is `Ready`.
5. **Service and endpoints:** `kubectl get endpointslices`, with Pods Ready behind the service.
6. **LB / DNS:** did the update change the class or group, creating a **new** load balancer with a new address while DNS still points at the old one? (Common with AWS Load Balancer Controller.)
7. **Rollback** the Ingress change to restore service, then fix it properly.

### KT-5. How do you tell whether the problem is the Pod, the Service, the Ingress or the Load Balancer?
**Test each hop from the inside out.** The first hop that fails is the culprit.
```bash
# 1. Pod: app itself
kubectl exec -it <pod> -- curl -s localhost:8080/health
kubectl port-forward pod/<pod> 8080:8080        # from your laptop
# 2. Pod IP from another pod (network / NetworkPolicy)
kubectl run tmp --rm -it --image=curlimages/curl -- curl -s <podIP>:8080/health
# 3. Service (selector, ports, endpoints)
kubectl get endpointslices -l kubernetes.io/service-name=web
kubectl run tmp --rm -it --image=curlimages/curl -- curl -s web.<ns>.svc.cluster.local:80/health
# 4. Ingress controller (host header routing)
kubectl -n ingress-nginx port-forward svc/ingress-nginx-controller 8443:443
curl -sk -H 'Host: app.example.com' https://localhost:8443/health
# 5. Load balancer / DNS
dig app.example.com ; curl -sv https://app.example.com/health
```
| Fails at | It's the |
|---|---|
| 1 | Application / container (crash, wrong port, binding to 127.0.0.1) |
| 2 but 1 works | Network: NetworkPolicy, CNI |
| 3 but 2 works | Service: selector mismatch, wrong `targetPort`, no ready endpoints |
| 4 but 3 works | Ingress: host/path rules, class, annotations, TLS |
| 5 but 4 works | LB/DNS: target health, SGs, listener/cert, DNS record |

### KT-6. What logs and metrics do you check during Kubernetes troubleshooting?
- **Events:** `kubectl get events -A --sort-by=.lastTimestamp`. Scheduling, pulls, probes, OOM, evictions, quota.
- **Container logs:** `kubectl logs <pod> [-c container] [--previous]`; centralized in Loki/ELK/CloudWatch for history.
- **Pod status:** restart count, last state and **exit code** (137 = SIGKILL/OOM, 143 = SIGTERM, 1 = app error), `reason: OOMKilled`.
- **Node:** `kubectl describe node` (conditions, allocatable vs allocated), kubelet/containerd logs via `journalctl -u kubelet`, `dmesg` for the OOM killer.
- **Control plane:** API server, scheduler and controller-manager logs (EKS: control-plane logging to CloudWatch), audit logs for "who changed what".
- **Metrics:** `kubectl top`, and in Prometheus: container CPU throttling (`container_cpu_cfs_throttled_periods_total`), memory working set vs limit, restarts (`kube_pod_container_status_restarts_total`), Pod phase, deployment replicas available vs desired, node pressure conditions, HPA current vs desired.
- **App golden signals:** request rate, error rate, latency (RED) per service and version, plus traces for where latency is spent.
- **Ingress/LB:** ingress controller access logs (status, upstream time), ALB `HTTPCode_ELB_5XX` vs `HTTPCode_Target_5XX`, target health.
- **CoreDNS** logs and metrics for resolution failures.

### KT-7. Why should Pod-related issues be investigated in Kubernetes rather than Jenkins?
Jenkins (or any CI/CD tool) only knows **"I submitted the manifest and the API said OK"**, plus maybe `kubectl rollout status` timing out. Everything after that happens in the cluster:
- `kubectl apply` succeeds as soon as the **desired state is stored**. Scheduling, image pulls, probes and crashes happen **asynchronously** afterwards. The pipeline log can't show them.
- The evidence lives in Kubernetes: **Events, Pod status and exit codes, container logs, node conditions, quota**. The pipeline only shows the symptom (`deployment exceeded its progress deadline`).
- Re-running the pipeline just redeploys the same broken thing and wastes time. It doesn't diagnose anything.
- Pods restart, reschedule and get evicted long after the pipeline finished. That's runtime behaviour owned by the cluster and its observability stack.
- **Good practice:** the pipeline should still **surface** the cluster evidence on failure. After a failed `rollout status`, dump `kubectl describe` and `kubectl get events` into the job log, and auto-rollback. But the investigation happens with cluster tools.

### KT-8. A Terraform apply failed after creating half the infrastructure. How do you recover without recreating everything?
Background on interrupted applies: [06 Q26](./06-terraform-and-iac-qna.md). The practical sequence:
1. **Don't panic and don't delete things by hand.** Terraform writes state **per resource as each one completes**, so everything created successfully is already in state.
2. If the run was killed, the **lock** may be stuck: `terraform force-unlock <id>` only after confirming no other run is active.
3. Read the **error**: quota, permissions, a name conflict, a dependency timing issue (e.g. IAM eventual consistency). Fix the cause.
4. `terraform plan`: Terraform compares state with reality and plans **only the missing resources**, plus anything marked **tainted** (a resource that was created but failed during provisioning will be replaced, so decide whether to `terraform untaint` it if it's actually fine).
5. **Orphans:** a resource created in the cloud but not recorded in state (the process died between API call and state write) shows up as "already exists". **Import** it (`import` block or `terraform import`) instead of deleting it.
6. `terraform apply` again. Terraform is designed to converge, so re-running is the recovery.
7. Prevent it: run applies in CI with remote state + locking, avoid giant root modules (smaller blast radius), add `create_before_destroy` where needed, and use explicit `depends_on`/retries for eventually consistent APIs.

### KT-9. CI/CD deploy failed, and the rollback pipeline failed too because it depends on the deploy stage. How do you redesign?
The flaw: **rollback is coupled to the thing that failed.** Redesign so rollback is an independent, simple, always-available path.
- **Separate rollback job/pipeline**, triggered manually or automatically, that doesn't depend on build/deploy stages succeeding. In GitHub Actions: `if: failure()` or `if: always()` jobs, or a separate `workflow_dispatch` workflow. In Jenkins: a `post { failure { … } }` block or a separate parameterized job.
- **Roll back by re-deploying a known-good artifact**, not by rebuilding. Store immutable, versioned images and record "last good version" (a tag, Helm release history, a Git commit). Rollback = point to that version: `helm rollback`, `kubectl rollout undo`, `argocd app rollback`, or revert the commit in the GitOps repo.
- **Let the platform roll back on its own:** `helm upgrade --atomic`, Argo Rollouts / Flagger analysis with automatic abort, or the deployment controller's progress deadline. That way rollback doesn't need the pipeline at all.
- **GitOps:** the cluster state is defined in Git. Rollback = `git revert`. Argo CD syncs it even if CI is completely broken.
- **Make rollback safe:** backward-compatible DB migrations (expand/contract) so the old version can run against the new schema.
- **Test rollback regularly** (in staging, and occasionally in production). An untested rollback path is a hope, not a plan.

### KT-10. CPU spikes to 95% in production after a new release. No errors, no infra changes. Step by step?
The release is the only change, so **assume it's the cause until proven otherwise.**
1. **Confirm the correlation:** CPU by version label / Pod age. Is it only the new Pods? Did it start exactly at rollout? Is traffic unchanged (RPS flat → it's per-request cost, not load)?
2. **Protect users:** if latency or saturation is building, **roll back** (or shift the canary weight back), then investigate the new version off the hot path. Scaling out buys time but hides the bug and costs money.
3. **Profile the new version:**
   - Diff the release: new libraries, a logging level set to DEBUG, a regex, JSON (de)serialization, a missing cache, an N+1 query moved into a loop, compression/encryption settings, a changed thread pool size, a busy-wait/retry loop.
   - CPU profiling in place: `top -H` / `pidstat -t` for hot threads; language profilers (async-profiler / JFR for Java, `py-spy`, `pprof` for Go), or eBPF-based continuous profiling (Parca/Pyroscope). Compare flame graphs old vs new.
   - **GC:** heap/allocation changes make CPU look high with no errors. Check GC time and frequency.
   - Throttling: if the new version has different CPU limits, you see throttling and latency rather than errors.
4. **Reproduce** with a load test against both versions in staging.
5. **Fix, canary, compare** CPU per request between versions before full rollout. Then add "CPU per request vs baseline" to canary analysis so it gets caught automatically next time.

---

## Round C: Kubernetes storage

### ST-1. A Pod is deleted and recreated, and all application data is lost. How do you prevent this?
The data was in the **container's writable layer** or an **`emptyDir`**, both of which live and die with the Pod. Fix:
- Put data on a **PersistentVolumeClaim** mounted at the data path. The PVC (and its PV) survive Pod deletion and re-attach to the replacement Pod.
- Use a **StatefulSet** with `volumeClaimTemplates` for databases, so each replica gets its **own** stable PVC (`data-db-0`, `data-db-1`).
- Set the StorageClass `reclaimPolicy: Retain` for important data, so deleting the PVC doesn't delete the disk. Add backups (volume snapshots / Velero) on top, because a PVC protects against Pod deletion, not against corruption or deletion of the PVC itself.
- Better still for many apps: keep them **stateless** and put state in a managed DB/object store.

### ST-2. A PVC is stuck in Pending. How do you troubleshoot it?
```bash
kubectl describe pvc <name>          # Events tell you which case it is
kubectl get sc                       # does the class exist? which one is (default)?
kubectl get pv                       # for static provisioning: any matching Available PV?
```
| Event / symptom | Cause | Fix |
|---|---|---|
| `waiting for first consumer to be created before binding` | StorageClass uses `volumeBindingMode: WaitForFirstConsumer` | **Normal.** It binds when a Pod using it is scheduled. Check the Pod instead |
| `storageclass "x" not found` / no default class | Typo or no default StorageClass | Fix `storageClassName` or mark a default |
| `no persistent volumes available` | Static provisioning: no PV matches size, access mode, class, selector | Create a matching PV or use dynamic provisioning |
| `failed to provision volume` / `ProvisioningFailed` | CSI driver error: IAM permissions, quota, invalid parameters, AZ | Check the CSI controller logs (`kubectl logs -n kube-system deploy/ebs-csi-controller -c csi-provisioner`) |
| Nothing happens at all | The CSI driver/provisioner isn't installed or isn't running | Install it (e.g. the EBS CSI add-on on EKS ≥1.23) |
| `exceeded quota` | ResourceQuota on `requests.storage` / PVC count | Raise the quota or clean up |
| Access mode unsupported | e.g. `ReadWriteMany` on EBS | Use EFS/NFS for RWX |

More: [46 PVC Pending](./46-ecs-pods-cloud-senior-scenarios-gap-fill-qna.md).

### ST-3. The PVC is Bound, but the application can't write data. What do you investigate?
Bound only means "a volume exists and is reserved". Writing is a **filesystem and permissions** question:
- **Permissions/ownership:** the container runs as a non-root UID (e.g. 1000) but the volume's filesystem root is owned by root. Fix with `securityContext.fsGroup: 1000` (kubelet chowns the volume; `fsGroupChangePolicy: OnRootMismatch` keeps it fast on big volumes), or an init container that runs `chown`. NFS/EFS often ignore fsGroup, so use EFS **access points** with a fixed UID/GID.
- **Mounted read-only:** `readOnly: true` in the `volumeMounts` or the PVC spec, or a `ReadOnlyMany` access mode.
- **Wrong mount path:** the app writes to `/data` but the volume is mounted at `/var/lib/data`, so it writes into the ephemeral layer (or into a read-only root filesystem and fails).
- **`readOnlyRootFilesystem: true`** and the app writes outside the mounted volume.
- **Disk full:** `kubectl exec <pod> -- df -h /data`, and inode exhaustion `df -i`.
- **Filesystem went read-only** after I/O errors (ext4 remounts `ro` on errors). Check `dmesg` on the node; a detached/degraded EBS volume causes this.
- **SELinux** labels (OpenShift/RHEL): `Permission denied` despite correct UIDs. Check `ausearch -m avc`.
- **Test:** `kubectl exec -it <pod> -- sh -c 'id; ls -ld /data; touch /data/t && echo ok'`.

### ST-4. The application needs persistent storage across Pod restarts. How do you configure it?
```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata: { name: gp3 }
provisioner: ebs.csi.aws.com
parameters: { type: gp3, encrypted: "true" }
reclaimPolicy: Retain
volumeBindingMode: WaitForFirstConsumer    # create the disk in the AZ where the Pod lands
allowVolumeExpansion: true
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata: { name: app-data }
spec:
  accessModes: [ReadWriteOnce]
  storageClassName: gp3
  resources: { requests: { storage: 20Gi } }
---
# in the Deployment (replicas: 1, strategy: Recreate — RWO can't attach to two nodes during a rolling update)
spec:
  strategy: { type: Recreate }
  template:
    spec:
      securityContext: { fsGroup: 1000 }
      containers:
        - name: app
          volumeMounts: [{ name: data, mountPath: /data }]
      volumes:
        - name: data
          persistentVolumeClaim: { claimName: app-data }
```
For more than one replica, or any database, use a **StatefulSet with `volumeClaimTemplates`** (ST-5).

### ST-5. You have multiple replicas of a database. How do you handle persistent storage?
- **StatefulSet + `volumeClaimTemplates`:** each replica gets its **own** PVC (`data-pg-0`, `data-pg-1`, `data-pg-2`) that follows it across restarts and reschedules. Plus stable network IDs via a headless Service (`pg-0.pg.ns.svc`).
- **Never share one RWO volume between DB replicas**, and never point several DB processes at one RWX volume. Databases don't coordinate writes through a shared filesystem; you get corruption.
- **Replication happens at the database layer** (PostgreSQL streaming replication, MySQL group replication, MongoDB replica sets), not the storage layer. Use an **operator** (CloudNativePG, Zalando/Crunchy for Postgres, Percona for MySQL/MongoDB) to handle primary election, failover, backups and replica rebuilding.
- **Spread replicas** over AZs (anti-affinity / topology spread). Remember EBS volumes are **zonal**, so a replica is tied to its AZ.
- Backups: PITR to object storage (WAL archiving) plus volume snapshots, and test restores.
- Honest senior answer: for many teams, a **managed database** (RDS/Aurora/Cloud SQL) beats running stateful DBs on K8s, unless there's a strong platform team and a reason.

### ST-6. An EBS volume is attached to one node, but the Pod gets scheduled on another node. What happens?
EBS is **ReadWriteOnce and zonal**: it attaches to **one node at a time** in **one AZ**.
- **Same AZ, other node:** the attach/detach controller must **detach from the old node first**. If the old node is healthy, it detaches and re-attaches (a minute or so). If the old node is dead or unreachable, the volume stays attached and the new Pod is stuck in `ContainerCreating` with `Multi-Attach error for volume … Volume is already exclusively attached to one node`. Kubernetes waits ~6 min before force-detaching (non-graceful node shutdown handling, or the `node.kubernetes.io/out-of-service` taint to speed it up).
- **Different AZ:** it **can never attach**. With `WaitForFirstConsumer` + a provisioned volume, the scheduler knows the PV's zone (node affinity on the PV) and only schedules the Pod in that AZ. If there's no capacity in that AZ, the Pod goes `Pending` with `volume node affinity conflict`.
- **Rolling updates with RWO:** the new Pod on another node waits for the old one to release the volume, so a deadlock is possible. Use `strategy: Recreate` or StatefulSets.
- **Prevention:** `WaitForFirstConsumer`, enough node capacity **in each AZ** (one node group per AZ for stateful workloads), and EFS when Pods really need to move freely across AZs.

### ST-7. The application needs shared storage across multiple Pods. Which access mode?
**`ReadWriteMany` (RWX)**: many Pods on many nodes read and write at once.

| Access mode | Meaning | Typical backends |
|---|---|---|
| `ReadWriteOnce` (RWO) | Read-write by **one node** (Pods on that node can share it) | EBS, Azure Disk, GCE PD |
| `ReadWriteOncePod` (RWOP) | Read-write by **one Pod** only | CSI drivers supporting it |
| `ReadOnlyMany` (ROX) | Read-only by many nodes | NFS, pre-populated disks |
| `ReadWriteMany` (RWX) | Read-write by many nodes | **EFS**, Azure Files, Filestore, NFS, CephFS |

On AWS use **EFS** with the EFS CSI driver (dynamic provisioning via access points). Be aware it's a network filesystem: higher latency, so don't put databases on it. If the app just needs shared *objects* (uploads, assets), **S3** is usually better than a shared filesystem.

### ST-8. You want storage dynamically provisioned whenever a PVC is created. How?
1. Install the **CSI driver** for the backend (EBS CSI as an EKS add-on, with an IAM role via IRSA/Pod Identity allowing `ec2:CreateVolume`, `AttachVolume`, etc.).
2. Create a **StorageClass** whose `provisioner` is that driver (example in ST-4), with parameters (type, IOPS, encryption, KMS key), `reclaimPolicy`, `volumeBindingMode: WaitForFirstConsumer`, `allowVolumeExpansion: true`.
3. Mark one class as **default** so PVCs without `storageClassName` use it:
   `kubectl annotate sc gp3 storageclass.kubernetes.io/is-default-class=true`
4. Create a PVC that references the class. The **external-provisioner** sidecar sees it, calls the CSI `CreateVolume`, creates a PV, and binds it to the PVC.

### ST-9. The StorageClass isn't provisioning volumes. How do you troubleshoot?
1. `kubectl describe pvc`: read the event from the provisioner. **No event at all** means no provisioner is watching that class name.
2. `kubectl get sc <name> -o yaml`: is the `provisioner` name exactly the driver's name (`ebs.csi.aws.com`, not the old in-tree `kubernetes.io/aws-ebs`)? Are the parameters valid for that driver?
3. **Driver healthy?** `kubectl get pods -n kube-system | grep csi`, `kubectl get csidrivers`, and controller logs (`-c csi-provisioner` and `-c ebs-plugin`).
4. **Cloud permissions:** an `UnauthorizedOperation` in the logs means the controller's IAM role is missing permissions or a **KMS key policy** blocks the encryption key.
5. **Cloud limits:** volume quota, IOPS limits, AZ capacity, an unsupported volume type in that region.
6. **Binding mode:** with `WaitForFirstConsumer`, nothing happens until a Pod uses the PVC. That's expected.
7. **Quota:** a ResourceQuota on storage in the namespace.

### ST-10. A database Pod is stuck in ContainerCreating because of a volume attachment issue. What do you check?
```bash
kubectl describe pod db-0                 # Events: FailedAttachVolume / FailedMount / Multi-Attach
kubectl get volumeattachment              # which node is the PV attached to? attached=true/false
kubectl get pv <pv> -o yaml               # nodeAffinity zone, volumeHandle (vol-xxxx)
aws ec2 describe-volumes --volume-ids vol-xxxx    # state: in-use by which instance? AZ?
```
| Event | Meaning | Fix |
|---|---|---|
| `Multi-Attach error … already exclusively attached` | Still attached to the **old node** (dead or slow to detach) | Wait for force-detach; if the old node is gone, delete its stale `VolumeAttachment` / apply the `out-of-service` taint; never force on a node still running the DB |
| `FailedAttachVolume … timed out` | Cloud API attach stuck / instance hit its volume-attachment limit | Check the instance's attached volume count (Nitro limits), EBS status, CSI controller logs |
| `FailedMount … MountVolume.SetUp failed` | Attached but mount failed: filesystem corrupt, wrong fsType, a `fsGroup` chown timing out on a huge volume | Node `dmesg`, `fsck`, `fsGroupChangePolicy: OnRootMismatch` |
| `volume node affinity conflict` (Pending, not ContainerCreating) | Pod scheduled outside the volume's AZ | Capacity in the right AZ |
| CSI node plugin not running on that node | DaemonSet Pod missing / crashing | Fix the `ebs-csi-node` DaemonSet |

### ST-11. How do you back up and restore Kubernetes persistent volumes?
- **CSI VolumeSnapshots:** install the snapshot controller and a `VolumeSnapshotClass`, then create `VolumeSnapshot` objects (point-in-time EBS snapshots). Restore = a new PVC with `dataSource: { kind: VolumeSnapshot, name: … }`.
- **Velero** for whole namespaces: it backs up the K8s objects (to S3) **plus** the volumes (CSI snapshots, or file-level copies with Kopia for backends without snapshots). Schedules, TTLs, restore into another cluster or region for DR. See [20 Q21](./20-devops-roadmap-gap-fill-qna.md).
- **Application-consistent backups for databases:** crash-consistent snapshots aren't enough for busy DBs. Use the DB's own tools: WAL archiving / PITR (pgBackRest, CloudNativePG barman to S3), `mysqldump`/XtraBackup, or freeze hooks (Velero pre/post hooks running `fsfreeze` or a DB flush).
- **Cloud-native:** AWS Backup for EBS/EFS with policies, cross-region and cross-account copies, vault lock against ransomware.
- **Restore drills:** restore regularly into a scratch namespace and verify the data. A backup you've never restored isn't a backup. Define RPO/RTO per workload.

### ST-12. The application needs high-performance storage. Block or shared file storage?
| | **Block** (EBS, Azure Disk, PD, local NVMe) | **Shared file** (EFS, Azure Files, Filestore, NFS) |
|---|---|---|
| Latency | Sub-millisecond (io2/local NVMe even lower) | Higher, network filesystem (ms) |
| IOPS/throughput | High and provisionable (gp3: set IOPS/throughput; io2 Block Express: up to 256k IOPS) | Scales with usage/mode; good aggregate throughput, poor small random I/O |
| Access | One node (RWO) | Many nodes (RWX) |
| Best for | **Databases**, queues, anything with random small I/O, fsync-heavy workloads | Shared content, CMS uploads, ML datasets read by many Pods, home directories |
| AZ | Zonal | Regional (multi-AZ) |

**Rule:** for performance, use **block**; use shared file storage only when many Pods must share the same files. For extreme performance, **local NVMe** (instance store, via the local static provisioner or `TopoLVM`) works if the app replicates its own data, because the data is lost when the node goes away. Measure with `fio` against the real access pattern before choosing.

---

## Round D: Observability design & "monitor the monitor"

### OB-1. Design a metrics pipeline that ingests billions of points a minute and still answers queries in seconds.
Billions/min ≈ tens of millions of samples/sec. Single-node Prometheus can't do it, so you need **horizontally sharded ingest + long-term object storage + query fan-out with caching.**
- **Collection:** Prometheus agents / OTel Collectors per cluster as **stateless forwarders**, using `remote_write` with batching and compression. Pre-aggregate at the edge (recording rules, dropping unused labels) so raw fan-out never leaves the cluster.
- **Buffer:** optionally **Kafka** between agents and storage, to absorb bursts and replay after outages.
- **Storage:** a horizontally scalable TSDB: **Grafana Mimir / Cortex, Thanos (receive), VictoriaMetrics cluster, M3**. **Distributors** hash series to **ingesters** (replication factor 3, shuffle-sharded per tenant). Ingesters keep recent data in memory/WAL and flush 2 h blocks to **S3/GCS**. **Compactors** merge blocks and **downsample** (5 m, 1 h resolutions).
- **Query path:** a **query frontend** splits long ranges into day-sized sub-queries, runs them in parallel across **queriers**, and **caches results** (memcached). **Store gateways** read block indexes from object storage. Recent data comes from ingesters, old data from blocks.
- **Seconds-fast queries:** **recording rules** pre-compute dashboard and alert aggregations, so dashboards never scan raw high-cardinality series. Use downsampled data for long ranges, and set **query limits** (max series, max samples) to protect the system.
- **Guardrails:** per-tenant ingestion rate and **series limits**, cardinality reports, and a separate alerting path that doesn't depend on the big query layer.

### OB-2. Cardinality exploded after a deploy and costs tripled overnight. How do you find the label and stop it?
**Find it:**
```promql
# which metric names have the most series
topk(10, count by (__name__)({__name__=~".+"}))
# for the suspect metric, which label has exploding values
count(count by (user_id) (http_requests_total))
```
- Prometheus UI → **Status → TSDB stats** (top series by metric and by label pair); `promtool tsdb analyze`; Mimir's cardinality API / Grafana Cloud cardinality dashboards; `prometheus_tsdb_head_series` jumping at deploy time.
- Diff the deploy: a new label with **unbounded values**, such as user ID, request ID, full URL path with IDs (`/orders/123456`), session, timestamp, error message text, Pod name on a metric that didn't need it.

**Stop it now:**
- Drop or rewrite at ingest with `metric_relabel_configs` (`action: labeldrop` for the label, or `drop` for the metric); in the OTel Collector, a `transform`/`attributes` processor.
- Per-tenant **series limits** in Mimir/Cortex so one service can't take down the cluster.

**Fix properly:**
- Fix the instrumentation: use the **route template** (`/orders/{id}`), not the raw path; bucket values; move per-request detail to **logs/traces** (where high cardinality is cheap) and use **exemplars** to link metrics to traces.
- CI check / lint on metric labels, and an alert on series growth per job.

### OB-3. When would you use tail-based sampling over head-based, and what does each lose?
(Mechanics: [35 Q4](./35-observability-rca-scripting-go-qna.md).)

| | **Head-based** | **Tail-based** |
|---|---|---|
| Decision | At the **start** of the trace (root span), propagated downstream | **After** the trace completes, in a collector that sees all its spans |
| Pros | Cheap, simple, stateless, consistent across services | Can keep **all errors, slow traces, rare endpoints**, and drop boring successes |
| Loses | Picks blindly: a 1% sample **drops 99% of errors and slow requests** | Needs **buffering** (memory, decision wait 10–30 s); all spans of a trace must reach the **same collector** (load-balancing exporter keyed by trace ID); more infra and cost; late spans get missed |

**Use tail-based** when the interesting traces are rare (errors, p99 outliers) and you can't afford to keep everything. Common setup: head-sample a reasonable % (or 100% at the SDK) → tail-sampling processor in a gateway Collector tier with policies "keep errors, keep latency > 2 s, keep 5% of the rest". Use **head-based** when simplicity and cost matter most and statistical views are enough.

### OB-4. How do you design alerting that pages on customer impact, not CPU?
- **Page on symptoms, not causes.** Page only on SLO-backed user-facing signals: availability (success ratio), latency (p99 below a threshold for the critical endpoints), correctness, freshness for pipelines. Measure as close to the user as possible (LB/edge, synthetic checks), not on hosts.
- **Burn-rate alerts** on the error budget, multi-window and multi-burn-rate (e.g. 14.4× over 1 h **and** 5 m → page; 6× over 6 h → page; 1× over 3 days → ticket). Fast pages for big fires, tickets for slow leaks. See [20 Q17](./20-devops-roadmap-gap-fill-qna.md).
- **Causes (CPU, memory, disk, queue depth) become dashboards or tickets**, except for **imminent-failure** ones that customers will feel soon and that need action (disk full in 4 h, cert expiring in 7 days).
- Every page must be **actionable, urgent and real**, with a runbook link. If the on-call response is "watch it", it's not a page.
- **Route and group:** Alertmanager grouping by service, inhibition (don't page 50 services when the DB alert is firing).

### OB-5. How would you use eBPF for visibility without instrumenting code, and what are its limits?
eBPF runs **sandboxed programs in the kernel** attached to kprobes/uprobes, tracepoints, network hooks and perf events. That gives you visibility into **any** process with no code changes or restarts.
- **What you get:**
  - **Network/service maps and RED metrics:** see every TCP connection and parse HTTP/gRPC/DNS/Kafka/SQL at the socket level: request rate, errors, latency per service pair (Cilium Hubble, Pixie, Grafana Beyla, Odigos, Coroot, Datadog USM).
  - **Continuous CPU profiling** across all processes (Parca, Pyroscope eBPF agent).
  - **Kernel-level latency:** run-queue delay, disk I/O latency, TCP retransmits, OOM events (bcc/bpftrace: `runqlat`, `biolatency`, `tcpretrans`).
  - **Security/runtime detection:** exec, file and network events (Falco, Tetragon).
- **Limits:**
  - **Encrypted traffic:** you see TLS ciphertext at the socket. You need uprobes on OpenSSL/BoringSSL/Go `crypto/tls`, which breaks with statically linked or unusual TLS stacks.
  - **No business context:** it can't know "order ID" or which customer, and **distributed trace context propagation** across services isn't reliable without in-app instrumentation (some tools inject headers, with caveats).
  - **Kernel requirements:** recent kernels with BTF/CO-RE (≈5.8+); restricted on some managed environments; **Fargate and most serverless don't allow it**.
  - **Privileges:** the agent needs `CAP_BPF`/`CAP_SYS_ADMIN`, which is a security review item.
  - Overhead is low but not zero on very high-throughput paths; protocol parsers lag new protocols; language runtimes (JIT, Go stacks) complicate uprobes.
- **Position it as:** a zero-effort baseline across the whole fleet, with OpenTelemetry SDK instrumentation for the critical services where you need deep, business-aware traces.

### OB-6. How do you design hot, warm and cold retention for cost vs usefulness?
Match retention and resolution to **how the data is actually used**:

| Tier | Age | Storage | Resolution | Used for |
|---|---|---|---|---|
| **Hot** | 0–7/15 days | SSD / memory (ingesters, Elasticsearch hot nodes, Loki recent chunks + cache) | Raw | Incidents, debugging, alerting |
| **Warm** | ~15–90 days | Object storage with cache / cheaper nodes | Metrics downsampled to 5 m | Trend analysis, postmortems, sprint reviews |
| **Cold** | 90 days – years | S3 IA / Glacier, compressed and indexed minimally | Metrics 1 h; logs raw but archived | Capacity planning, compliance/audit, rare forensics |

- **Per data type:** metrics are cheap to keep long once downsampled; **logs** are the main cost, so keep debug logs 3–7 days, app logs 30 days, **audit/security logs** for whatever compliance demands (1–7 years) in cold storage. **Traces:** sample, then keep 7–14 days.
- **Tools:** ILM policies (Elasticsearch/OpenSearch hot → warm → cold → frozen → delete), Loki/Mimir retention per tenant, S3 lifecycle rules, Thanos/Mimir compactor downsampling.
- **Reduce at the source** before tiering: drop debug in production, sample noisy logs, drop unused metrics (anything not queried in 90 days).
- Be explicit about the **rehydration cost and time** of cold data, so nobody expects to query 2-year-old logs in seconds.

### OB-7. The monitoring system is down during an outage. What was your fallback, and how do you design one?
**In the moment:** go to signals that don't depend on your stack. Cloud provider metrics (CloudWatch ALB 5xx, RDS metrics), the LB/CDN dashboards, `kubectl get/top/describe` and logs directly, status pages of dependencies, customer support tickets and social media, and synthetic checks from a third party.

**Design so it doesn't happen again:**
- **Monitoring must not share failure domains with what it monitors.** Run it in a separate cluster/account/region, or use a SaaS. Don't run your only Prometheus inside the cluster you're debugging.
- **Meta-monitoring:** a second, minimal, independent monitor watches the first (Prometheus instances scraping each other across regions; Alertmanager cluster in HA).
- **Dead man's switch:** an always-firing `Watchdog` alert sent to an external service (Healthchecks.io, PagerDuty's heartbeat/Dead Man's Snitch). If the heartbeat **stops**, you get paged. This catches "monitoring is silent" too.
- **External synthetic checks** (Pingdom, Checkly, CloudWatch Synthetics) from outside your infrastructure, hitting the user-facing endpoints.
- **Alert delivery redundancy:** the paging path doesn't go through the same network/SaaS that might be down; test it.
- **Runbook for "observability down"**, practiced in game days.

### OB-8. Alert volume doubled and on-call is ignoring pages. How do you fix it?
This is an incident in itself: an ignored pager is a pager that doesn't work.
1. **Measure:** export the last 30 days of alerts. For each: count, actionable %, time to ack, how many were auto-resolved without action. Usually a handful of alerts make most of the noise.
2. **Delete or demote:** alerts that never led to action → delete; informational → tickets or dashboards; flapping → add `for:` duration and hysteresis.
3. **Deduplicate:** Alertmanager **grouping** (one notification per service/incident), **inhibition** (DB down suppresses the 40 dependent-service alerts).
4. **Replace cause-based alerts with SLO burn-rate alerts** (OB-4).
5. **Fix the cause of the doubling:** a new service with copy-pasted alerts, a threshold change, a real recurring problem nobody fixed. Recurring real alerts need engineering work, not snoozing.
6. **Ownership:** every alert has an owning team and a runbook. Alerts without an owner get removed.
7. **Process:** a weekly alert review in the on-call handoff, a target (e.g. ≤2 pages per on-call shift), and track pages per shift as a team health metric.

### OB-9. Dashboards are green but customers report errors. What did you fail to measure?
(Investigation steps: [39 OB-1](./39-ansible-aws-fintech-production-scenarios-qna.md).) What's usually missing:
- **The user's view:** you measure server health (CPU, Pod up) instead of **success from the client side**. Errors happening before your servers (DNS, CDN, TLS, WAF blocks, mobile network) or in the **client** (JavaScript errors, app crashes) never reach your dashboards. Add RUM, client error reporting and external synthetics.
- **Averages hide tails and segments:** a 0.5% global error rate can be 100% for one region, ISP, browser, app version or big customer. Slice by those dimensions.
- **Wrong success definition:** HTTP 200 with an error body, empty results, stale data or a wrong price counts as "success". Measure **correctness** (business assertions, synthetic transactions that check content).
- **Partial flows:** each service is fine, but the **end-to-end journey** (login → cart → pay) breaks between them. Monitor the journey with synthetics and business KPIs (orders per minute vs. normal for this time).
- **Async paths:** queues, emails and webhooks that silently stall. Monitor **freshness and lag**.
- **Dependency errors swallowed** by retries/fallbacks that return degraded results without emitting metrics.

### OB-10. A Kafka-backed ingest pipeline lags by 20 minutes. What do you check, in order?
1. **Where's the lag?** Consumer group lag per partition (`kafka-consumer-groups.sh --describe --group …`, Burrow, or `kafka_consumergroup_lag` in Prometheus). **All partitions** lagging → consumers are too slow overall; **a few partitions** → skew or a stuck consumer.
2. **Input rate changed?** Producer rate vs normal. A traffic spike or a backfill job means consumers just need more capacity.
3. **Consumer health:** are all consumers alive? **Rebalance storms** (consumers repeatedly leaving the group because processing exceeds `max.poll.interval.ms`, frequent deploys, OOMKills) stop consumption entirely during each rebalance. Check consumer logs for rebalances.
4. **Consumer throughput:** what's each message's processing time? Usually the slow part is the **downstream sink** (DB, Elasticsearch, S3): check its latency, errors, throttling. Poison messages causing retries in a loop.
5. **Parallelism limit:** consumers ≤ partitions. If you have 12 partitions, a 13th consumer sits idle. Scale consumers up to the partition count; beyond that, add partitions (which changes key ordering) or process in parallel within a consumer.
6. **Partition skew:** a hot key sends most traffic to one partition. Fix the key or salt it.
7. **Broker side:** under-replicated partitions, disk/network saturation, a broker down causing leader movement, request latency.
8. **Fix and catch up:** scale consumers (KEDA on lag works well), batch writes to the sink, and make sure **retention > lag**, or you lose data before it's consumed. Alert on lag in **time** (seconds behind), not message count.

### OB-11. A noisy tenant sends 10x normal data. How do you contain it fairly?
- **Per-tenant limits at ingest:** ingestion rate (samples/s, bytes/s, logs lines/s), burst size, max active series, max label count. Mimir, Loki and Tempo all have per-tenant overrides. Requests over the limit get **429**s; other tenants are unaffected.
- **Isolation:** **shuffle sharding** so each tenant's data lands on a small random subset of ingesters, and a noisy tenant can only hurt the few tenants that share its shards. Separate queues/partitions per tenant or tier, and per-tenant query concurrency limits.
- **Fairness:** weighted fair queuing on the query path so one tenant's heavy query doesn't starve others.
- **Graceful options for the tenant:** sample or drop low-value data at their edge, aggregate before sending, or put overflow into a cheaper/slower tier instead of rejecting outright.
- **Make it visible and fair:** dashboards and alerts per tenant on usage vs limits, notify the tenant before enforcing, **showback/chargeback** so 10x volume costs them 10x. Limits are part of a contract, not a surprise.
- Find out **why** it's 10x. Often it's a bug (debug logging left on, a retry loop, a cardinality explosion) that the tenant will happily fix.

---

## Round E: AWS, EKS & ownership

### EK-1. How do you design a multi-AZ AWS VPC with isolated subnets and cross-account connectivity?
- **Per VPC:** 3 AZs × 3 tiers: **public** (ALB, NAT GW; `0.0.0.0/0 → IGW`), **private** (apps/EKS nodes; `0.0.0.0/0 → NAT GW in the same AZ`), **isolated** (databases; **no** internet route at all, only `local` + VPC endpoints). Large private subnets for EKS Pod IPs. One NAT per AZ so an AZ failure doesn't break egress for the others.
- **CIDR plan with IPAM:** non-overlapping ranges across all accounts and on-prem, so anything can be connected later.
- **Isolated subnets reach AWS services through VPC endpoints:** S3/DynamoDB gateway endpoints plus interface endpoints. See the [VPC endpoints note](../Cloud/AWS/aws-networking.md#3-private-access-to-aws-services-vpc-endpoints).
- **Cross-account:**
  - **Transit Gateway** in a central **network account**, shared to workload accounts with **RAM**. Each VPC attaches; TGW route tables segment environments (prod can't route to dev; everything can reach shared services). Inspection VPC with Network Firewall for east-west/egress if required.
  - Alternatively **shared VPCs** (RAM-shared subnets: the network team owns the VPC, app accounts launch into the subnets).
  - **PrivateLink** to expose single services across accounts without full network connectivity (it also tolerates overlapping CIDRs).
  - **Centralized egress** (one NAT/firewall VPC) and **centralized endpoints** to cut costs; Route 53 Resolver rules + private hosted zones shared across accounts for DNS.
- **Controls:** SGs referencing SGs, NACLs for coarse blocks, VPC Flow Logs to a central log archive account, SCPs preventing anyone from attaching an IGW to isolated VPCs.

### EK-2. How do you avoid static IAM keys in CI/CD and EKS?
- **CI/CD via OIDC federation:** GitHub Actions/GitLab/Jenkins (via plugin or OIDC provider) gets a short-lived **OIDC token** from the CI platform, then calls `sts:AssumeRoleWithWebIdentity` for **temporary credentials** (≤1 h). Register the CI's OIDC provider in IAM, and lock the role's trust policy to the **exact repo, branch/environment** with the `sub` claim:
  ```json
  "Condition": {
    "StringEquals": { "token.actions.githubusercontent.com:aud": "sts.amazonaws.com" },
    "StringLike":  { "token.actions.githubusercontent.com:sub": "repo:my-org/payments:environment:production" }
  }
  ```
  In the workflow: `permissions: id-token: write` + `aws-actions/configure-aws-credentials` with `role-to-assume`. No secrets stored anywhere.
- **EKS workloads:** **IRSA** (a ServiceAccount annotated with a role ARN; the Pod's projected SA token is exchanged via the cluster's OIDC provider) or the newer **EKS Pod Identity** (an association between namespace/SA and role; no OIDC provider per cluster; easier cross-cluster reuse). Details: [33 Q52](./33-platform-engineering-deep-dive-qna.md).
- **Nodes:** instance profiles only, **IMDSv2 with hop limit 1** so Pods can't borrow the node's role.
- **Humans:** IAM Identity Center (SSO) with short sessions, no IAM users.
- **Enforce:** an SCP / Config rule denying `iam:CreateAccessKey`, alerts on any new access key, and rotation/removal of existing ones.

### EK-3. How do you write reusable Terraform modules without overly complicated variable inputs?
- **Opinionated modules with sensible defaults.** A module encodes your org's standard (encryption on, logging on, tags), so callers set only what really varies: name, size, environment. Fewer than ~10 required inputs is a good smell test.
- **Typed object inputs** with `optional()` defaults instead of 40 flat variables:
  ```hcl
  variable "db" {
    type = object({
      instance_class = optional(string, "db.t4g.medium")
      storage_gb     = optional(number, 50)
      multi_az       = optional(bool, true)
    })
    default = {}
  }
  ```
- **`validation` blocks** to fail early with a clear message.
- **Don't wrap a single resource 1:1**, exposing every argument. That's just indirection. Modules should compose several resources into a meaningful unit (a "service", a "VPC", a "database with alarms").
- **Composition over flags:** two small modules beat one module with `enable_x`/`enable_y` toggles. Pass IDs between modules via outputs rather than building a mega-module.
- **Environment differences in tfvars**, not in module logic (`if env == "prod"` branches scattered inside modules get messy).
- **Version and test:** semantic version tags, a pinned `version`/`ref`, `terraform test` or Terratest, examples folder, and auto-generated docs (terraform-docs).

### EK-4. How do you handle database schema rollbacks when a blue/green or canary deployment fails?
**You mostly don't roll the schema back. You design so you never have to.** In blue/green or canary, **old and new code run against the same DB at the same time**, so every schema change must be compatible with both.
- **Expand/contract (parallel change):**
  1. **Expand:** add new columns/tables as **nullable/with defaults**. Old code ignores them. Deploy separately, before the app.
  2. **Migrate:** new code writes both old and new (dual-write), backfill in batches.
  3. **Switch reads** to the new structure (behind a feature flag).
  4. **Contract:** drop the old column **in a later release**, only after the old app version is gone and the rollback window has passed.
- So if the canary fails, you roll back the **app**; the expanded schema stays and is harmless to the old version.
- **Never in the same release:** rename a column, drop a column, change a type, add a `NOT NULL` without default. Each becomes add → copy → switch → drop.
- **Migration tooling:** Flyway/Liquibase/Alembic run as a separate pipeline step or job, versioned and reviewed; online schema change tools for big tables (gh-ost, pt-online-schema-change, PG `CREATE INDEX CONCURRENTLY`).
- **Last resort:** a destructive migration that went wrong is restored from PITR/backup. Which is why "contract" steps happen only after a backup and a waiting period.

### EK-5. A secret or API key got exposed in a Jenkins build log or a commit. How do you contain it, rotate, and prevent it?
**Contain (minutes, in this order):**
1. **Revoke or rotate the credential first.** Assume it's compromised the moment it was exposed; bots scrape public commits within minutes. Issue a new one, deploy it, then disable the old one.
2. **Check for abuse:** CloudTrail / provider audit logs for activity with that key since the exposure time; GuardDuty findings; billing spikes (crypto-mining). Treat any use as a security incident.
3. **Remove the exposure:** delete the build log/artifact in Jenkins (and any log shipping copies); for Git, the history rewrite (`git filter-repo`/BFG) plus force-push **is cleanup, not mitigation**: forks, clones and caches keep it. Contact GitHub to purge cached views if public.
4. Notify security, document the timeline.

**Prevent:**
- **Secret scanning:** pre-commit hooks (gitleaks, detect-secrets), CI scanning, GitHub push protection to block the push.
- **Masking in CI:** Jenkins Credentials binding (`withCredentials`) masks values in logs; avoid `set -x` around secrets; never `echo` them or pass them as CLI args (visible in `ps` and logs).
- **Short-lived credentials** so a leak expires quickly: OIDC to the cloud (EK-2), Vault dynamic secrets, IRSA/Pod Identity.
- **Least privilege** on every credential, so a leak has a small blast radius.
- **Rotation runbooks** automated, so rotating is a button rather than a fire drill.

### EK-6. How do you handle database credential rotation in Kubernetes?
- **Source of truth outside K8s:** AWS Secrets Manager (built-in RDS rotation via Lambda), Vault (**dynamic DB credentials** with a TTL: every Pod gets its own short-lived user).
- **Sync into the cluster:** **External Secrets Operator** (`refreshInterval: 1h`) or the **Secrets Store CSI driver** (mounts as files, optional sync to K8s Secrets), or the Vault Agent injector (renders and **renews** the credential file inside the Pod).
- **Get the app to pick it up** (the hard part):
  - Mounted files update in place (not with `subPath`!); env vars **never** update without a restart.
  - Either the app re-reads the file / reconnects on auth failure, or a controller (Reloader, or a hash annotation) triggers a **rolling restart** when the Secret changes.
- **Zero-downtime rotation pattern:** **two valid credentials overlap** (Secrets Manager's alternating-users strategy, or Vault's lease overlap). Create the new one, roll it out, wait for all Pods to switch, then revoke the old one. Never revoke first.
- **Better still:** **IAM database authentication** (RDS IAM auth tokens via IRSA/Pod Identity). Tokens last 15 minutes and there's no password to rotate.

### AWS-1. What information do you collect from a client to set up auto scaling?
- **Traffic profile:** normal and peak RPS/users, daily/weekly/seasonal patterns, known events (sales, launches), how fast spikes ramp up (minutes vs seconds).
- **Performance targets:** latency SLOs, acceptable error rate, the metric that best tracks load (CPU, RPS per target, queue depth, custom).
- **Application behaviour:** stateless or stateful (sessions, local files)? Startup/warm-up time? Graceful shutdown time (for deregistration delay and lifecycle hooks)? Per-instance capacity from load testing.
- **Limits:** min instances for HA (≥2 across AZs), max for budget, dependencies that can't scale (DB connections, licenses, third-party rate limits).
- **Infrastructure:** instance types allowed (and Spot tolerance), AMI/launch template, AZs/subnets, LB and health check path, account quotas.
- **Budget and cost model**, and who approves scaling limits.
- **Operations:** notifications on scaling events, logs and monitoring, how deployments interact with the ASG (instance refresh).

### AWS-2. We have 2 regions, and one region must be restricted for some users. What measures do you take?
Clarify first: "users" can mean **IAM principals** (staff/apps) or **end customers**.
- **IAM principals / accounts:**
  - **SCP** at the AWS Organization OU level with `aws:RequestedRegion`:
    ```json
    {
      "Effect": "Deny",
      "NotAction": ["iam:*", "sts:*", "organizations:*", "route53:*", "cloudfront:*", "support:*"],
      "Resource": "*",
      "Condition": { "StringEquals": { "aws:RequestedRegion": "ap-south-1" } }
    }
    ```
    `NotAction` exempts global services. Put the restricted users' accounts in that OU. For finer per-user control, use **IAM policies / permission sets** with the same condition, or deny based on a principal tag (`aws:PrincipalTag/team`).
  - Control Tower's **Region deny** control does the org-wide version.
- **End users (application traffic):**
  - **Route 53 geolocation/geoproximity routing** sends users from certain countries to the allowed region only.
  - **CloudFront geo restriction** or **AWS WAF geo match rules** block countries at the edge; app-level authorization by user attribute (data residency per customer account).
- **Data residency:** keep data from crossing regions (no cross-region replication for that data, S3 bucket policies, KMS keys per region), and audit with CloudTrail + Config.

### AWS-3. A service listens on a port but is unreachable from outside. Debug it.
Work **from the host outward**; each step rules out one layer:
1. **Listening on the right interface?** `ss -tlnp | grep 8080`. `127.0.0.1:8080` means localhost only → bind to `0.0.0.0`. Test locally: `curl localhost:8080`.
2. **Host firewall:** `iptables -L -n`, `nft list ruleset`, `firewall-cmd --list-all`, `ufw status`.
3. **From inside the VPC** (another instance): `curl <private-ip>:8080`. Works → the problem is the public path; fails → SG/NACL/host.
4. **Security group:** inbound rule for the port from the right source (your IP, or the LB's SG).
5. **NACL:** inbound port **and outbound ephemeral ports 1024–65535** (stateless).
6. **Routing / public IP:** the instance in a public subnet with `0.0.0.0/0 → IGW` and a public/Elastic IP; or, behind an LB, the target group health (wrong health check path or port → unhealthy → not routed).
7. **DNS:** does the name resolve to the right IP? (`dig`)
8. **Tools:** VPC **Reachability Analyzer** (tells you which component blocks it), VPC Flow Logs (`REJECT` entries), `tcpdump -i any port 8080` on the host to see whether packets even arrive.
- Signals: **connection refused** = reached the host but nothing listens (or a REJECT rule); **timeout** = dropped somewhere (SG/NACL/route/firewall).

### AWS-4. Design auto-scaling for a service with unpredictable spikes.
- **Absorb the first seconds:** headroom (run at ~50–60% target utilization), a **queue** in front of non-interactive work (SQS + workers scaled on queue depth), CDN/caching for read traffic.
- **React fast:** target tracking on a **leading** metric (RPS per target, concurrency, queue depth), high-resolution 1-minute metrics, **step scaling** with big steps for sharp jumps, short warm-up times; scale up aggressively, scale in slowly.
- **Start fast:** **warm pools** (pre-initialized stopped instances), pre-baked AMIs/slim images, or serverless (Lambda with provisioned concurrency, Fargate) for spiky parts.
- **K8s:** HPA with a short scale-up stabilization window, **KEDA** on queue/RPS, **Karpenter** for fast node provisioning, low-priority placeholder Pods as spare capacity.
- **Protect when scaling can't keep up:** rate limiting, load shedding of low-priority traffic, circuit breakers, graceful degradation.
- **Mixed capacity:** an on-demand baseline plus Spot for burst, across multiple instance types and AZs so capacity is available.
- **Verify:** load tests with spike shapes (0 → 10x in 60 s), and check that downstream (DB connections, third parties) survives the scaled-up fleet.

### AWS-5. How does an EC2 instance get its IAM permissions, and how do you scope them down?
- **How:** an **IAM role** is attached via an **instance profile**. The instance metadata service (IMDS, `169.254.169.254`) hands out **temporary credentials** for that role, rotated automatically. SDKs and the CLI pick them up through the default credential chain. No keys on disk.
- **Scope down:**
  - **Least privilege policies:** specific actions on specific ARNs (`s3:GetObject` on `arn:aws:s3:::app-bucket/config/*`), not `s3:*` on `*`. Start from **IAM Access Analyzer**'s generated policy based on CloudTrail activity, and use "last accessed" data to remove unused permissions.
  - **Conditions:** `aws:SourceVpce`, `aws:ResourceTag`, `aws:RequestedRegion`.
  - **Permission boundaries** so even role admins can't exceed a ceiling; **SCPs** for org-wide guardrails.
  - **One role per application**, not a shared "ec2-role" for everything.
  - **IMDSv2 required** (session tokens) with hop limit 1. This blocks SSRF-style credential theft and stops containers on the host from using the node role.
  - On EKS, give **Pods** their own roles (IRSA/Pod Identity) and keep the node role minimal.

### AWS-6. S3 starts returning 503 Slow Down. What's happening, and how do you fix it?
**503 Slow Down** = S3 is **throttling the request rate on a prefix**. S3 supports at least **3,500 PUT/COPY/POST/DELETE and 5,500 GET/HEAD requests per second per prefix**, and scales by partitioning as load grows. A sudden spike on one prefix gets throttled while S3 re-partitions.
- **Fix:**
  - **Retry with exponential backoff and jitter.** AWS SDKs do this already; make sure retries aren't disabled and increase max attempts (`retry_mode=adaptive`).
  - **Spread keys across prefixes:** instead of `logs/2026-12-08/…` for all writers, use multiple prefixes (`logs/shard-07/2026-12-08/…`, or a hash prefix). Request rate limits apply **per prefix**, so 10 prefixes ≈ 10× throughput.
  - **Ramp up gradually** rather than hitting a cold prefix at full rate.
  - **Reduce requests:** batch small objects into larger ones, cache hot GETs with **CloudFront**, avoid repeated LIST/HEAD calls (use S3 Inventory or keep your own index).
  - Check **KMS throttling** too: SSE-KMS calls KMS per request and KMS has its own quotas. Use **S3 Bucket Keys** to cut KMS requests.
- **Monitor:** S3 request metrics (`5xxErrors`), CloudTrail data events.

### AWS-7. A Pod can't pull its image from ECR. Walk through the causes.
`kubectl describe pod` → Events (`ErrImagePull` / `ImagePullBackOff`) show the message. Causes by message:
| Symptom | Cause |
|---|---|
| `not found` / `manifest unknown` | Wrong repo, tag or region in the image URI; the tag was overwritten/deleted (lifecycle policy); wrong architecture (arm64 node, amd64-only image → `no matching manifest`) |
| `401 Unauthorized` / `no basic auth credentials` | The **node role** lacks `ecr:GetAuthorizationToken`, `ecr:BatchGetImage`, `ecr:GetDownloadUrlForLayer` (`AmazonEC2ContainerRegistryReadOnly`); the kubelet credential provider isn't configured (self-managed nodes) |
| `403` / `AccessDenied` (cross-account) | The ECR **repository policy** doesn't allow the pulling account/role; KMS key policy for a KMS-encrypted repo |
| `i/o timeout` / `dial tcp … timeout` | **Network**: private nodes with no NAT and no VPC endpoints. You need `ecr.api` + `ecr.dkr` interface endpoints **and the S3 gateway endpoint** (layers come from S3); the endpoint SG must allow 443 from nodes; private DNS enabled |
| Hangs on a specific layer | S3 endpoint missing or its policy blocks the ECR layer bucket (`prod-<region>-starport-layer-bucket`) |
| `toomanyrequests` | Pull-through cache to Docker Hub hitting rate limits |
| Fargate | Task/Pod **execution role** missing ECR permissions |

Quick tests from a node: `aws ecr get-login-password | crictl pull --creds AWS:$(…) <image>`, or `nc -vz api.ecr.<region>.amazonaws.com 443`.

### AWS-8. A 2 AM deploy takes down checkout. Your first 10 minutes?
- **Minute 0–2: acknowledge and declare.** Ack the page, open an incident channel and bridge, declare severity (checkout down = SEV1). Name yourself incident commander until someone else takes it.
- **Minute 2–4: confirm and scope.** Is checkout really down (synthetics, error rate, orders per minute vs normal)? All users or a subset? Does the start time match the deploy? Check the deploy log: what changed, which services.
- **Minute 4–7: mitigate, don't debug.** The deploy is the obvious suspect, so **roll back now** (`helm rollback`, `kubectl rollout undo`, Argo revert, or flip the feature flag). Don't try to understand the bug at 2 AM while revenue is lost. If the change included a DB migration, check that rollback is safe first (expand/contract).
- **Minute 7–10: verify and communicate.** Watch the error rate recover and orders resume. Post a status update (internal stakeholders, status page if customers are affected): impact, action taken, next update time. Page extra people if rollback didn't fix it (the DB, the payment provider), since it may not be the deploy after all.
- **After:** keep the bad version's logs/metrics for RCA, freeze deploys until understood, and run a blameless postmortem: why did the canary or tests not catch it, and why are we deploying checkout at 2 AM without the owning team awake?

### AWS-9. How do you make sure the same outage never happens twice?
- **Postmortem with systemic actions** (NF-13): fix the trigger **and** the detection and response gaps.
- **Turn the failure into a test:** regression test, integration test, synthetic check, or **chaos experiment** that reproduces the failure mode and runs continuously, so a recurrence fails a pipeline instead of production.
- **Guardrails over guidelines:** policy-as-code (OPA/Kyverno, Sentinel), required canary analysis, automated rollback, deploy blocks when the error budget is exhausted. "Be careful" is not an action item.
- **Alert on the leading signal** you saw too late this time.
- **Look for the class, not just the instance:** if one service lacked a timeout, audit all services for timeouts.
- **Track actions to done** and review recurrence: tag incidents by cause and check quarterly whether a class keeps coming back.

---

## Round F: Red Hat / OpenShift / Ansible

### RH-1. How do you troubleshoot a service that won't start under systemd?
```bash
systemctl status myapp                 # state, last log lines, exit code, Main PID
journalctl -u myapp -b --no-pager -n 100   # full logs for this boot
journalctl -xe                         # recent system messages with explanations
systemctl cat myapp                    # the unit as systemd sees it (including drop-ins)
systemd-analyze verify /etc/systemd/system/myapp.service   # unit file syntax errors
```
Common causes:
- **Forgot `daemon-reload`** after editing the unit, so the old unit is still in use.
- **`ExecStart` problems:** relative path (must be absolute), binary not executable, wrong interpreter, missing environment (systemd doesn't load your shell profile; use `Environment=` / `EnvironmentFile=`).
- **Wrong `Type=`:** the process forks but the unit says `Type=simple` (or vice versa), so systemd thinks it died or times out waiting.
- **User/permissions:** `User=` can't read config or write to its directory; `PrivateTmp`/`ProtectSystem` hardening blocking writes.
- **SELinux:** a binary in a non-standard path has the wrong context, giving `Permission denied` even as root. Check `ausearch -m avc -ts recent`, fix with `restorecon`/`semanage fcontext`.
- **Port in use** (`ss -tlnp`), **dependency** not up (`After=`/`Requires=` network-online.target, DB).
- **Start limit hit:** after repeated crashes, `start request repeated too quickly`. Use `systemctl reset-failed myapp` after fixing.
- Run the `ExecStart` command manually as the service user to see the raw error.

### RH-2. What does OpenShift add on top of plain Kubernetes?
OpenShift (OCP) = Kubernetes + an opinionated, supported platform:
- **Security by default:** **Security Context Constraints (SCCs)**: Pods run as a random non-root UID by default; SELinux enforced on RHCOS nodes; restricted privileges out of the box.
- **Developer workflow:** **Routes** (ingress via HAProxy router, before Ingress existed), **BuildConfigs / Source-to-Image (S2I)** to build images in-cluster from source, **ImageStreams** (track images and trigger redeploys on tag change), the web console's developer perspective, `oc new-app`.
- **Integrated components:** internal image registry, monitoring (Prometheus/Alertmanager/Grafana-equivalent), logging, OAuth server with identity providers, **OperatorHub / OLM** for lifecycle-managed operators, OpenShift GitOps (Argo CD), Pipelines (Tekton), Service Mesh (Istio), Virtualization (KubeVirt).
- **Projects:** namespaces with extra annotations, self-service project requests, and default quotas/templates.
- **Cluster lifecycle:** immutable **RHCOS** nodes managed by the **Machine Config Operator**, over-the-air cluster upgrades through the Cluster Version Operator, installer for many platforms (IPI/UPI), and Red Hat support and certification.
- **CLI:** `oc` (a superset of `kubectl`).

### RH-3. What's the difference between a Deployment and a DeploymentConfig?
| | **Deployment** (Kubernetes) | **DeploymentConfig** (OpenShift, legacy) |
|---|---|---|
| Controller | Kubernetes controller manager (via ReplicaSets) | OpenShift deployer Pods (via ReplicationControllers) |
| Triggers | Rollout on Pod template change | Also **ImageStream triggers** (redeploy when an image tag updates) and config-change triggers |
| Lifecycle hooks | None (use init containers/Jobs) | Pre/mid/post hooks |
| Behaviour during failure | Controller-based, keeps going even if a node fails | A deployer Pod runs the rollout; if it dies, the rollout fails |
| Consistency | Favors availability (proportional scaling during rollouts) | Favors consistency (one rollout at a time) |
| Status | **Standard, recommended** | **Deprecated since OpenShift 4.14** |

Answer to give: "Use Deployments. DeploymentConfigs are deprecated. To get the image-trigger behaviour on a Deployment, add the `image.openshift.io/triggers` annotation."

### RH-4. How do Routes differ from Ingress?
- **Route** is OpenShift's own resource (from OpenShift 3, before Ingress matured), served by the built-in **HAProxy router**. It has richer first-class features: **TLS termination modes** (`edge`, `passthrough`, `reencrypt`) as fields, **weighted backends** for A/B and blue-green (`alternateBackends`), sticky sessions, per-route timeouts via annotations, and wildcard routes.
- **Ingress** is the portable Kubernetes standard. Features beyond host/path routing depend on controller-specific **annotations**.
- **On OpenShift, Ingress objects are converted into Routes** automatically by the ingress-to-route controller, so both work; Routes give more control.
- **Gateway API** is the modern successor to both and is supported in newer OpenShift releases.

### RH-5. Why can't a container run as root by default on OpenShift?
- The default SCC (`restricted-v2` in OCP 4.11+) **forces Pods to run with an arbitrary, non-root UID** from the project's assigned range (e.g. `1000680000`), drops all capabilities, disallows privilege escalation, and applies a project-specific SELinux label.
- **Why:** defense in depth. If a container escapes, it's a random unprivileged UID on the host, confined by SELinux, not root. Many container escapes need root in the container.
- **Consequences for images:** an image that writes to `/var/lib/app` owned by root, or binds to port 80, fails. **Make images OpenShift-friendly:** files and directories needed at runtime owned by **group 0 (root group) with group write** (`chgrp -R 0 /app && chmod -R g=u /app`), since the random UID always gets GID 0; listen on ports > 1024; don't depend on a specific UID existing in `/etc/passwd`.
- **If root is truly needed:** create a dedicated ServiceAccount and grant it a more permissive SCC (`oc adm policy add-scc-to-user anyuid -z my-sa`). This is a security exception to justify and review, not a default.

### RH-6. A Pod won't schedule because of a security context. Walk through it.
Strictly speaking, the scheduler doesn't check security contexts. **Admission** rejects the Pod before it exists, which looks like "won't schedule".
1. **Find where it fails:** `oc get pods` shows nothing new → check the controller: `oc describe rs/deploy` or `oc get events` → `FailedCreate … unable to validate against any security context constraint: [provider "restricted-v2": .spec.securityContext.runAsUser: Invalid value: 0: must be in the ranges: [1000680000, 1000689999] …]`. On plain Kubernetes the equivalent is a **Pod Security Admission** violation: `violates PodSecurity "restricted:latest": runAsNonRoot != true …`.
2. **Read which field violates:** `runAsUser: 0`, `privileged: true`, `hostNetwork`/`hostPath`, added capabilities (`NET_ADMIN`), `allowPrivilegeEscalation`, missing `seccompProfile`.
3. **Which SCC was chosen?** For running Pods, `oc get pod -o yaml | grep openshift.io/scc`. Which SCCs can the ServiceAccount use? `oc adm policy who-can use scc anyuid`, or `oc adm policy scc-subject-review -f pod.yaml`, which tells you which SCC would admit the Pod.
4. **Fix the right way, in order of preference:**
   - Change the **workload** to comply: remove `runAsUser: 0`, let OpenShift assign the UID, drop capabilities, make the image work as an arbitrary UID (RH-5).
   - If it genuinely needs more privilege (a node agent, a CNI plugin), create a **dedicated ServiceAccount** and bind the minimum SCC (or a custom SCC) to it, with review.
5. Also possible: a `nodeSelector`/taint combo for privileged workloads that need special nodes, which *is* a scheduling problem, visible as `FailedScheduling` in events.

### RH-7. How do you keep configuration drift from creeping in?
- **Everything as code, applied by machines:** Ansible playbooks/roles in Git for servers, Terraform for cloud, GitOps (Argo CD with **self-heal**) for Kubernetes. Humans change Git, not servers.
- **Detect drift continuously:**
  - Run Ansible in **check mode** (`--check --diff`) on a schedule from AWX/AAP and alert on any "changed".
  - Scheduled `terraform plan -detailed-exitcode` (exit code 2 = drift), or driftctl-style tools.
  - Argo CD `OutOfSync` alerts; AWS Config rules; file integrity monitoring (AIDE) on critical files.
- **Correct drift automatically** where safe: scheduled enforcement runs (Ansible pull/AAP schedules, Puppet/Chef agents, Argo self-heal), or flag it for review where the drift may be intentional.
- **Remove the ability to drift:** no SSH/console write access in production (break-glass only, audited), immutable infrastructure (replace servers from images instead of patching in place; OpenShift's MachineConfig works this way for nodes), SCPs and RBAC to block manual changes.
- **Culture/process:** emergency fixes are allowed, but must be back-ported to code within a fixed time (a ticket automatically opened from the drift alert).

---

## Round G: Client-facing AWS & project questions

### AWS-10. You have 10 to 20 AWS accounts. How do you optimize cost and billing control?
- **AWS Organizations with consolidated billing:** one bill, and **volume discounts plus Savings Plans/RI sharing** across all accounts.
- **Visibility:** Cost Explorer and **Cost and Usage Reports (CUR) / Data Exports** into Athena/QuickSight, split by account, OU, and **cost allocation tags** (`team`, `env`, `service`) enforced with **tag policies** + SCPs that deny creation without tags.
- **Guardrails:** **AWS Budgets** per account/team with alerts (and budget actions to restrict spending), **Cost Anomaly Detection** monitors per account/service, SCPs blocking expensive instance families or unused regions.
- **Commitments:** centrally managed **Compute Savings Plans** sized to the org's steady baseline (from the management/payer account), reviewed monthly.
- **Waste hunting:** Trusted Advisor / Compute Optimizer across accounts: idle instances, unattached EBS volumes, old snapshots, idle load balancers, unused Elastic IPs, over-provisioned RDS. Schedule non-prod to stop off-hours (Instance Scheduler).
- **Architecture-level:** Graviton, Spot for stateless/batch, S3 lifecycle/Intelligent-Tiering, NAT Gateway data reduction via VPC endpoints, right-size via metrics.
- **Accountability:** monthly showback/chargeback per team, with a FinOps review. See [47 FinOps round](./47-retail-trading-policy-finops-rounds-qna.md).

### AWS-11. Write and explain Terraform modules for 1 VPC, 2 subnets, a load balancer and auto scaling, with instances launched automatically.
Layout:
```
modules/
  network/   main.tf variables.tf outputs.tf
  alb/       main.tf variables.tf outputs.tf
  asg/       main.tf variables.tf outputs.tf
envs/prod/   main.tf terraform.tfvars backend.tf
```
`modules/network/main.tf`: VPC, 2 public subnets in 2 AZs, IGW, routes.
```hcl
data "aws_availability_zones" "az" { state = "available" }

resource "aws_vpc" "this" {
  cidr_block           = var.cidr
  enable_dns_hostnames = true
  tags                 = { Name = var.name }
}

resource "aws_subnet" "public" {
  count                   = 2
  vpc_id                  = aws_vpc.this.id
  cidr_block              = cidrsubnet(var.cidr, 8, count.index)     # 10.0.0.0/24, 10.0.1.0/24
  availability_zone       = data.aws_availability_zones.az.names[count.index]
  map_public_ip_on_launch = true
  tags                    = { Name = "${var.name}-public-${count.index}" }
}

resource "aws_internet_gateway" "this" { vpc_id = aws_vpc.this.id }

resource "aws_route_table" "public" {
  vpc_id = aws_vpc.this.id
  route {
    cidr_block = "0.0.0.0/0"
    gateway_id = aws_internet_gateway.this.id
  }
}

resource "aws_route_table_association" "public" {
  count          = 2
  subnet_id      = aws_subnet.public[count.index].id
  route_table_id = aws_route_table.public.id
}

# outputs.tf
output "vpc_id"     { value = aws_vpc.this.id }
output "subnet_ids" { value = aws_subnet.public[*].id }
```
`modules/alb/main.tf`: ALB, target group with health check, listener.
```hcl
resource "aws_security_group" "alb" {
  vpc_id = var.vpc_id
  ingress {
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }
  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}

resource "aws_lb" "this" {
  name               = "${var.name}-alb"
  load_balancer_type = "application"
  subnets            = var.subnet_ids
  security_groups    = [aws_security_group.alb.id]
}

resource "aws_lb_target_group" "this" {
  name     = "${var.name}-tg"
  port     = 80
  protocol = "HTTP"
  vpc_id   = var.vpc_id
  health_check {
    path    = "/"
    matcher = "200"
  }
}

resource "aws_lb_listener" "http" {
  load_balancer_arn = aws_lb.this.arn
  port              = 80
  protocol          = "HTTP"
  default_action {
    type             = "forward"
    target_group_arn = aws_lb_target_group.this.arn
  }
}

output "target_group_arn" { value = aws_lb_target_group.this.arn }
output "alb_sg_id"        { value = aws_security_group.alb.id }
output "dns_name"         { value = aws_lb.this.dns_name }
```
`modules/asg/main.tf`: launch template with user data, ASG attached to the target group, scaling policy.
```hcl
data "aws_ami" "al2023" {
  most_recent = true
  owners      = ["amazon"]
  filter {
    name   = "name"
    values = ["al2023-ami-*-x86_64"]
  }
}

resource "aws_security_group" "app" {
  vpc_id = var.vpc_id
  ingress {
    from_port       = 80
    to_port         = 80
    protocol        = "tcp"
    security_groups = [var.alb_sg_id]    # only the ALB can reach instances
  }
  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}

resource "aws_launch_template" "this" {
  name_prefix            = "${var.name}-"
  image_id               = data.aws_ami.al2023.id
  instance_type          = var.instance_type
  vpc_security_group_ids = [aws_security_group.app.id]
  metadata_options { http_tokens = "required" }      # IMDSv2
  user_data = base64encode(<<-EOT
    #!/bin/bash
    dnf install -y nginx
    echo "hello from $(hostname)" > /usr/share/nginx/html/index.html
    systemctl enable --now nginx
  EOT
  )
}

resource "aws_autoscaling_group" "this" {
  name                      = "${var.name}-asg"
  min_size                  = var.min
  max_size                  = var.max
  desired_capacity          = var.min
  vpc_zone_identifier       = var.subnet_ids
  target_group_arns         = [var.target_group_arn]   # instances auto-register with the ALB
  health_check_type         = "ELB"                    # replace instances the ALB marks unhealthy
  health_check_grace_period = 120
  launch_template {
    id      = aws_launch_template.this.id
    version = "$Latest"
  }
  instance_refresh {                                   # rolling replace when the template changes
    strategy = "Rolling"
    preferences { min_healthy_percentage = 50 }
  }
}

resource "aws_autoscaling_policy" "cpu" {
  name                   = "cpu-target"
  autoscaling_group_name = aws_autoscaling_group.this.name
  policy_type            = "TargetTrackingScaling"
  target_tracking_configuration {
    predefined_metric_specification { predefined_metric_type = "ASGAverageCPUUtilization" }
    target_value = 50
  }
}
```
`envs/prod/main.tf`: wire modules together via outputs.
```hcl
module "network" {
  source = "../../modules/network"
  name   = "prod"
  cidr   = "10.0.0.0/16"
}

module "alb" {
  source     = "../../modules/alb"
  name       = "prod"
  vpc_id     = module.network.vpc_id
  subnet_ids = module.network.subnet_ids
}

module "asg" {
  source           = "../../modules/asg"
  name             = "prod"
  vpc_id           = module.network.vpc_id
  subnet_ids       = module.network.subnet_ids
  alb_sg_id        = module.alb.alb_sg_id
  target_group_arn = module.alb.target_group_arn
  instance_type    = "t3.micro"
  min              = 2
  max              = 6
}

output "url" { value = "http://${module.alb.dns_name}" }
```
**How "instances are created automatically" works:** the ASG maintains `desired_capacity` by launching instances from the **launch template**; **user data** installs and starts the app on boot; `target_group_arns` **registers each new instance with the ALB**; `health_check_type = "ELB"` replaces instances that fail the ALB health check; the target-tracking policy adds or removes instances to hold CPU at 50%. Explain the **dependency graph**: the modules are connected through outputs, so Terraform builds network → ALB → ASG in the right order.
Production improvements to mention: private subnets for instances with NAT, HTTPS listener with an ACM certificate, remote S3 state with locking, variables `validation`, tags.

### AWS-12. "Project" questions: daily automation, environments, deployments, plugins, builds per day, questions for the interviewer
These are about **your** project. Answer with specifics and numbers; the examples below show the shape, so adapt them to your real setup.
- **What automation do you work on daily?** "Pipeline improvements (caching, test parallelization), Terraform modules for new services, Ansible roles for patching, scripts for operational toil (log cleanup, certificate checks, cost reports), alert tuning, and self-service tooling for developers."
- **How many environments do you maintain?** "Four: dev (auto-deploy on merge), QA, staging (prod-like, used for load tests), and prod. Plus ephemeral preview environments per PR. Each lives in its own AWS account, with promotion via the same artifact."
- **What kind of deployments do you follow?** "Rolling updates for internal services, canary with automated analysis (Argo Rollouts) for customer-facing APIs, blue-green for the payment service where we need an instant switch back, and feature flags to decouple deploy from release."
- **Which plugins have you used?** Jenkins: Pipeline, Git/GitHub Branch Source, Credentials Binding, Kubernetes (dynamic agents), Blue Ocean, SonarQube Scanner, Slack Notification, Role-based Authorization Strategy, Configuration as Code (JCasC), Docker Pipeline. GitHub Actions: `actions/checkout`, `setup-*`, `aws-actions/configure-aws-credentials`, `docker/build-push-action`, Trivy action.
- **How many builds per day?** Give a real, reasonable number with context: "About 80–120 CI builds a day across ~25 repos (every PR and merge), and 10–15 production deploys."
- **"Do you have any questions?"** Always say yes. Good ones: "What does a typical on-call week look like, and how many pages?", "How do you deploy to production today, and what would you most like to improve?", "What's the biggest reliability or platform problem the team will tackle in the next 6 months?", "How are infra and app ownership split between teams?", "What does success look like for this role after 6 months?"

---

## Round H: Senior platform & CI scenarios

### SR-1. How do you design zero-downtime deployments for stateful apps on Kubernetes?
(Migration-focused answer: [44 Q03](./44-senior-platform-design-scenarios-qna.md).) The building blocks:
- **StatefulSet `RollingUpdate`** updates Pods **one at a time in reverse ordinal order** (highest first), and waits for each to be Ready. Use `partition` for a **canary**: set `partition: 2` and only `pod-2` gets the new version; lower it step by step.
- **Readiness probes that mean "ready to serve"**, e.g. a replica has caught up with replication. Otherwise the rollout moves on while the cluster is degraded.
- **Operator-aware failover:** for databases, update **replicas first, then switch over** the primary (planned failover) before restarting it. Operators like CloudNativePG do this automatically. Restarting a primary blindly means downtime.
- **PodDisruptionBudgets** (`maxUnavailable: 1`) so node drains and upgrades never take out more than one member, which keeps quorum (3-node etcd/Kafka/ZooKeeper can lose only 1).
- **Graceful shutdown:** a `preStop` hook (deregister, step down as leader, flush to disk) plus enough `terminationGracePeriodSeconds`; the app handles SIGTERM. Connection draining at the client (retries, connection pools that reconnect).
- **Database migrations sequenced** with expand/contract (EK-4), run as a separate Job **before** the app rollout, backward-compatible with the running version.
- **Clients:** connect via a Service that points at the current primary (operator-managed), and retry on transient failover errors.

### SR-2. CI builds 40 Docker images and takes 18 minutes. How do you optimize?
1. **Measure first:** which stage dominates: build, push, tests, queueing for runners? Per-image timings.
2. **Build only what changed:** path filters / affected-service detection in a monorepo (`git diff --name-only` against the merge base, Nx/Turborepo/Bazel, or GitHub Actions `paths` filters). Most commits touch 1–3 services, not 40.
3. **Parallelize:** a matrix job building images concurrently on multiple runners, or `docker buildx bake` building many targets in one BuildKit invocation with shared layers.
4. **Layer caching with BuildKit:** order Dockerfiles from least to most frequently changing (deps before source), and use a **remote cache** that survives ephemeral runners: `--cache-from/--cache-to type=registry` (or `type=gha` on GitHub Actions), `mode=max` for multi-stage builds. **Cache mounts** for package managers (`RUN --mount=type=cache,target=/root/.m2`).
5. **Shared base images:** a common prebuilt base with OS packages and runtimes, rebuilt on its own schedule, so service builds only add their code.
6. **Smaller images and contexts:** `.dockerignore` (don't send `node_modules`/`.git` as context), multi-stage builds, slim/distroless bases.
7. **Faster infra:** bigger runners with fast disks, a registry close to the runners (same region), persistent BuildKit builders (remote buildkitd / Depot) holding warm caches.
8. **Don't rebuild across environments:** build once, promote the same image digest.
Typical result: 18 min → 3–5 min for a normal PR.

### SR-3. Pipeline succeeds but deployment fails. Why?
"Succeeded" usually means **the pipeline submitted the change**, not that the app is running:
- **No rollout verification:** `kubectl apply`/`helm upgrade` returns as soon as the API accepts the objects. Pods then fail with image pull, CrashLoopBackOff, failed probes or quota, after the pipeline is green. Fix: `kubectl rollout status --timeout`, `helm upgrade --wait --atomic`, or Argo CD health checks gating the pipeline.
- **Runtime-only problems:** missing secrets/config in that environment, wrong environment variables, network policies, IAM permissions, a DB migration not run, a downstream dependency unavailable.
- **Artifact mismatch:** the `latest` tag pointing to a different image, a stale cache, a wrong architecture image.
- **Environment drift** between staging (where tests passed) and production.
- **GitOps lag:** the pipeline updated Git, but Argo CD sync failed or is still `OutOfSync`/`Degraded`.
- **Post-deploy health:** smoke tests weren't part of the pipeline.
**Fix in the pipeline:** wait for rollout + run smoke tests + check error rate during a bake time + automatic rollback on failure. The pipeline is "green" only when the new version is healthy in production.

### SR-4. How would you design a highly available CI/CD platform?
- **Controller HA:** Jenkins is the hard case (a single active controller). Use a stateless-as-possible controller defined as code (**JCasC**, job DSL, shared libraries in Git), `JENKINS_HOME` on durable storage (EFS/PVC) with backups, run on Kubernetes so it restarts automatically, and plan for fast rebuild over clustering. CloudBees has HA active-active. Or use **SaaS** (GitHub Actions, GitLab.com) and push the HA problem to the vendor.
- **Ephemeral, autoscaled agents/runners:** Kubernetes agents / Actions Runner Controller / GitLab runners on K8s across **multiple AZs**, scaled on queue depth. No pet build servers.
- **Shared dependencies are the real SPOFs:** artifact registry (Artifactory/Nexus in HA, or ECR with replication), container registry, dependency proxies/caches, the secrets backend, Git hosting. Each needs HA or a replicated fallback.
- **Multi-region/DR:** config in Git means the platform can be recreated in another region from code; registries replicated cross-region; documented RTO.
- **Decouple deployment from CI:** **GitOps** controllers (Argo CD) in each cluster pull from Git, so a CI outage stops **builds**, not the ability to **deploy or roll back** (KT-9).
- **Observability of the platform:** queue time, build success rate, agent capacity, with alerts and an SLO for the CI platform itself.
- **Security:** isolated runners per trust level, OIDC to the cloud, no long-lived credentials on agents.

### SR-5. Terraform shows no drift, but infrastructure was changed manually. What now?
Why `plan` can say "no changes" while reality differs:
- The manual change is on an **attribute Terraform doesn't manage**: not set in config (and the provider doesn't track it), or listed in `lifecycle { ignore_changes = [...] }`.
- The change is on a **resource that isn't in state at all** (a new SG rule created by hand, an extra listener, an inline vs separate-resource conflict like `aws_security_group` inline rules vs `aws_security_group_rule`). Terraform only compares what it knows about.
- You ran `plan -refresh=false`, or against the **wrong workspace/state/account/region**.
- Provider limitations: some attributes aren't read back by the API.

**What to do:**
1. **Find what changed:** CloudTrail (who and what API call), AWS Config resource timeline; compare the console with the code.
2. **Assess:** is the change needed (a hotfix during an incident)? Is it risky?
3. **Bring it under IaC:** if it should stay, write it into the config and **import** unmanaged resources (`import` blocks + `terraform plan -generate-config-out=…`). If it shouldn't, revert it through Terraform (add the attribute to config so Terraform enforces it).
4. **Close the gap:** remove `ignore_changes` that hide real drift, manage rules as explicit resources, add AWS Config rules / drift detection for unmanaged resources (tagging `managed-by=terraform` helps find strays), and restrict console write access in production.

### SR-6. Migrate manually managed infrastructure to Terraform without disrupting production.
1. **Inventory:** list everything (AWS Config, Resource Explorer, tag reports). Decide boundaries: which state files/stacks (network, data, per service), and the target module structure.
2. **Generate config:** write `import` blocks and let Terraform draft the HCL: `terraform plan -generate-config-out=generated.tf` (Terraform ≥1.5), or tools like **Terraformer** / **former2**. Clean the generated code into modules.
3. **Import into state** without touching resources: `terraform apply` with only import blocks performs **no changes**, just records them.
4. **Iterate until `plan` shows zero changes.** This is the critical safety gate. Any diff means the code doesn't match reality; adjust the **code** to match reality, never the reverse at this stage. Watch for force-replacement attributes (names, AZs, subnet IDs). A plan containing `destroy`/`replace` must never be applied.
5. **Start with low-risk resources** (IAM, SGs, S3) before databases and networking. Use `prevent_destroy` on critical resources.
6. **Change process after the switch:** all changes via PR + plan review + CI apply; remove console write access; drift detection on a schedule.
7. **Only then** start refactoring (modules, naming), using `moved` blocks so refactors don't recreate resources.

### SR-7. A critical vulnerability is discovered in a production container image. Immediate actions and long-term prevention?
**Immediate (hours):**
1. **Assess exposure:** is the vulnerable package actually used and reachable (an internet-facing service? exploitable configuration)? Is there a known exploit in the wild (CISA KEV list, EPSS score)? Which images, services and clusters run it? An **SBOM** inventory answers "where is this library?" in minutes instead of days.
2. **Mitigate if a patch isn't ready:** WAF rules, disable the vulnerable feature, network-restrict the service, tighten runtime controls.
3. **Patch:** rebuild on the patched base image/dependency, run the pipeline (tests + scan), roll out through the normal canary process, but expedited. Track the remaining vulnerable workloads to zero.
4. **Check for compromise:** runtime alerts (Falco), unusual egress, new processes or files, then rotate credentials the service had access to if exploitation is plausible.

**Long-term:**
- **Scan continuously, not just at build time:** registry re-scanning (ECR enhanced scanning / Inspector, Trivy operator in-cluster), so newly disclosed CVEs in already-deployed images raise alerts.
- **SBOMs** generated and stored for every image (Syft); signed images (cosign) and admission policies allowing only scanned, signed images.
- **Minimal base images** (distroless, Chainguard/Wolfi) mean far fewer packages to patch; a **central base image** rebuilt automatically, with **Renovate/Dependabot** opening PRs.
- **Fast, boring rebuild-and-deploy path**, so patching is a routine change, not an emergency. SLAs by severity (critical: 48–72 h).
- **Runtime hardening** limits impact: non-root, read-only filesystem, dropped capabilities, seccomp, NetworkPolicies, least-privilege IAM.

### SR-8. A production deployment failed halfway, leaving different service versions running. How do you recover with minimal customer impact?
1. **Assess impact first:** are customers affected right now? Mixed versions are normal mid-rollout; it's only a problem if **v1 and v2 are incompatible** (API contract, message format, DB schema).
2. **Choose a direction quickly:** usually **roll back the services that were updated** to the last known-good set, since that set is tested together. Roll forward only if the remaining updates are safe and rollback isn't (e.g. a DB migration already ran).
3. **Freeze:** stop the pipeline, block further deploys, pause any auto-sync so the system doesn't keep changing under you.
4. **Know the actual state:** inventory what version each service is running (`kubectl get deploy -o wide`, Argo CD app versions, Helm history), since you can't recover what you can't see.
5. **Execute** in dependency order (consumers before producers when rolling back an API change, or as the compatibility matrix demands), verifying health at each step.
6. **Prevent:**
   - **Backward/forward-compatible changes** (versioned APIs, tolerant readers, expand/contract) so any mix of versions works; that's the real fix.
   - **Release units:** deploy services that must change together as one release (an umbrella chart / Argo CD app-of-apps with sync waves), or decouple them with feature flags (deploy everything dark, then enable).
   - Pipeline **transactional behaviour**: `--atomic`, automatic rollback of the whole release on failure, and a single source of truth (GitOps) recording which versions should run.

### SR-9. Your application is healthy, but users get intermittent timeouts. Is it the app, network, infrastructure or load balancer?
Use **timing and where errors are recorded** to separate layers:
1. **Where is the timeout recorded?** Client-side only (nothing in LB logs) → DNS, client network, CDN. **LB logs show it** (ALB `-1` target status, `504`, high `target_processing_time`) → the problem is behind the LB. **App logs show slow requests** → app or its dependencies.
2. **Compare the timings:** ALB fields `request_processing_time`, `target_processing_time`, `response_processing_time`. A large target time means the app is slow; 504 with a target time of ~60 s means **LB idle timeout vs app/keep-alive timeout mismatch** (the app must keep connections open **longer** than the LB's idle timeout, or it closes connections the LB tries to reuse → intermittent 502/504).
3. **Correlate with a dimension:** one AZ, one node, one Pod (a bad instance → outlier detection), one endpoint (a slow query), a time pattern (GC pauses, cron jobs, backups, autoscaling events, Pod restarts during rollouts without graceful shutdown).
4. **Traces:** for a timed-out request, which span ate the time (DB, external API, lock wait)?
5. **Network-level signs:** TCP retransmits, conntrack table full (`nf_conntrack: table full` in `dmesg`), **SNAT port exhaustion** on NAT Gateway (`ErrorPortAllocation`) for outbound calls, DNS timeouts (CoreDNS overload, `ndots:5` causing 5 lookups per name, conntrack races on UDP DNS).
6. **Resource limits:** CPU throttling, connection pool exhaustion, thread pool saturation, ephemeral port exhaustion.
More on connect vs read timeouts: [46](./46-ecs-pods-cloud-senior-scenarios-gap-fill-qna.md); timeouts only under load: [36 Q53](./36-aws-networking-deep-dive-qna.md).

---

## Round I: Two notes turned into interview answers

### DB-1. A production database is on one cloud. How do you migrate it to another, given that a dump and restore leaves drift?
Use **full load + Change Data Capture**: copy the existing data once from a known log position, then stream every insert/update/delete from the source's transaction log (WAL / binlog) to the target until a short cutover. At cutover: stop writes, wait for lag to reach 0, validate, reset sequences, promote the target, switch the connection string, and set up **reverse replication** for a safe rollback. Never let both databases accept writes at once (split-brain). Tools: Google Database Migration Service, AWS DMS, native logical replication, Debezium + Kafka.
**Full walkthrough, steps, gotchas and the interview-ready answer:** [Cloud Migration §6](../Cloud/Fundamentals/06-cloud-migration.md#6-migrating-a-live-production-database-to-another-cloud-full-load--cdc).

### VPC-1. EC2 in a private subnet needs ECR, S3 and Secrets Manager. How do you avoid NAT Gateway costs?
- **S3 → gateway endpoint** (free, route table entry).
- **ECR → interface endpoints for `ecr.api` and `ecr.dkr`, plus the S3 gateway endpoint**, because ECR stores image layers in S3.
- **Secrets Manager → interface endpoint.**
- Enable **private DNS**, give interface endpoints a **security group allowing 443** from the workloads, deploy them in every AZ, and attach **endpoint policies** to restrict which resources can be reached.
- Remember: **gateway = S3 + DynamoDB, route table, free; interface = most services, ENI + private IP, paid.** IPv6 egress uses an **Egress-only IGW**, not a NAT Gateway.
**Full notes with diagrams, Terraform and troubleshooting:** [AWS Networking §3](../Cloud/AWS/aws-networking.md#3-private-access-to-aws-services-vpc-endpoints) and [IGW vs NAT vs Egress-only IGW](../Cloud/AWS/aws-networking.md#igw-vs-nat-gateway-vs-egress-only-igw-ipv4-and-ipv6).

### RQ-1. What happens when a namespace exceeds its ResourceQuota?
New objects that would push usage over the quota are **rejected at admission** (`403 Forbidden: exceeded quota`). Existing Pods are **not** terminated. For Deployments, the error appears as `FailedCreate` on the **ReplicaSet**, not on the Deployment. ResourceQuota = budget for the whole namespace; LimitRange = per-container rules and defaults; always pair them, because once a quota covers CPU/memory, every Pod must declare requests.
**Full note:** [ResourceQuota & LimitRange](../Kubernetes/resource-quota-and-limitrange.md).

---

*Part of the [DevOps & Cloud Preparation Hub](../README.md). See [`../Index.md`](../Index.md) for the full repository index.*
