# ECS, Pod Troubleshooting, Cloud & Senior Systems Scenarios (Gap-Fill) — Interview Questions & Answers

> Part of the [Interview Questions](./README.md) hub. This file collects about 200 questions from several real question lists: a 30-term glossary, a 20-question core set, an ECS/FastAPI AWS round, a Pod troubleshooting set, a fundamentals set, a 25-question Kubernetes troubleshooting set, AWS/CI/Terraform scenarios, a production rapid round and a senior systems round. Most of them already have full answers elsewhere in the hub, so each set starts with a table linking them. The questions that weren't covered anywhere are answered below. The industry-specific rounds from the same lists (retail peak, trading, policy-as-code, FinOps) are in [47](./47-retail-trading-policy-finops-rounds-qna.md).

---

## Set A — 30-term rapid glossary

Interviewers use this as a warm-up: one sentence each, then they pick one and go deeper. Here is a tighter definition for each term, with a link to the full answer.

| # | Term | Interview-ready one-liner | Deeper |
|---|---|---|---|
| 1 | CI | Every change is merged to the main branch often and automatically built and tested, so integration problems show up within minutes | [05 Q1](./05-cicd-jenkins-github-actions-qna.md) |
| 2 | CD | Delivery: every green build *can* go to prod with one approval. Deployment: every green build *does* go to prod automatically | [05 Q2](./05-cicd-jenkins-github-actions-qna.md) |
| 3 | Pipeline | An automated, versioned sequence of stages (build → test → scan → package → deploy) triggered by a commit | [05 Q3](./05-cicd-jenkins-github-actions-qna.md), [23 Q10](./23-how-it-works-internals-qna.md) |
| 4 | Artifact | The immutable, versioned output of a build (JAR, wheel, container image by digest) that gets promoted unchanged through environments | [05 Q4](./05-cicd-jenkins-github-actions-qna.md) |
| 5 | Docker | A platform for building images and running them as isolated processes using kernel namespaces and cgroups | [03 Q1](./03-docker-qna.md) |
| 6 | Image | A read-only, layered filesystem plus metadata (entrypoint, env), identified by a content digest | [03 Q3, Q16](./03-docker-qna.md) |
| 7 | Container | A running process started from an image, with a writable layer and its own namespaces and resource limits | [03 Q3](./03-docker-qna.md), [23 Q6](./23-how-it-works-internals-qna.md) |
| 8 | Kubernetes | A declarative control plane that keeps the cluster's actual state matching the desired state you submit | [04 Q1, Q41](./04-kubernetes-qna.md) |
| 9 | Pod | The smallest schedulable unit: one or more containers sharing a network namespace (one IP) and volumes | [04 Q2](./04-kubernetes-qna.md) |
| 10 | Deployment | Manages ReplicaSets to keep N identical stateless Pods running and handles rolling updates and rollbacks | [04 Q5, Q13](./04-kubernetes-qna.md) |
| 11 | Service | A stable virtual IP and DNS name that load-balances to the Pods matching a label selector | [04 Q6–Q7](./04-kubernetes-qna.md) |
| 12 | Ingress | L7 HTTP(S) routing rules (host/path → Service), implemented by an ingress controller | [04 Q24–Q25](./04-kubernetes-qna.md), [33 Q43–Q45](./33-platform-engineering-deep-dive-qna.md) |
| 13 | Namespace | A scope for names, RBAC, quotas and policies inside one cluster. It is not a security boundary on its own | [04 Q8](./04-kubernetes-qna.md) |
| 14 | HPA | Adjusts a workload's replica count based on observed metrics (CPU, memory, custom, external) | [04 Q30](./04-kubernetes-qna.md), [Q31](#31-hpa-can-scale-on-cpu-and-memory-is-there-any-other-parameter-you-can-set) |
| 15 | Terraform | Declarative IaC tool: it diffs your code against state and the real APIs and applies the difference via providers | [06 Q2](./06-terraform-and-iac-qna.md) |
| 16 | State file | Terraform's mapping of resources in code to real-world object IDs, plus cached attributes. It is not a full infra snapshot | [06 Q5](./06-terraform-and-iac-qna.md) |
| 17 | Module | A reusable, parameterised group of Terraform resources with inputs and outputs | [06 Q9, Q21](./06-terraform-and-iac-qna.md) |
| 18 | Drift | Real infrastructure differs from what the code and state say, usually from console or CLI changes | [06 Q20](./06-terraform-and-iac-qna.md) |
| 19 | GitOps | Git holds the desired state, and an in-cluster agent pulls it and continuously reconciles toward it | [20 Q2](./20-devops-roadmap-gap-fill-qna.md) |
| 20 | Helm | Kubernetes package manager: templated manifests with values, plus release history for upgrade and rollback | [45 Q01–Q02](./45-helm-fundamentals-qna.md) |
| 21 | Chart | A Helm package: `Chart.yaml`, `values.yaml`, `templates/` | [29 Q9](./29-jenkins-k8s-helm-interview-rounds-qna.md) |
| 22 | Prometheus | A pull-based time-series database and alerting engine that scrapes metrics endpoints | [11 Q3](./11-monitoring-logging-observability-qna.md) |
| 23 | Grafana | A visualisation and alerting front end over many data sources (Prometheus, Loki, Tempo, CloudWatch) | [11 Q5](./11-monitoring-logging-observability-qna.md), [38 G-1](./38-vpc-terraform-grafana-linux-scenarios-qna.md) |
| 24 | ELK | Elasticsearch (store/search), Logstash (ingest/parse), Kibana (UI). Today usually Beats or Fluent Bit instead of Logstash at the edge | [11 Q6, Q17](./11-monitoring-logging-observability-qna.md) |
| 25 | Load balancer | Spreads traffic across healthy backends at L4 (TCP/UDP) or L7 (HTTP), and removes unhealthy ones | [08 Q12, Q14](./08-networking-and-security-fundamentals-qna.md) |
| 26 | VPC | Your logically isolated private network in a cloud region: CIDR, subnets, route tables, gateways | [36 Q1](./36-aws-networking-deep-dive-qna.md) |
| 27 | IAM | Who (principal) can do what (action) on which resource, under which conditions | [07 Q5, Q16](./07-aws-cloud-qna.md) |
| 28 | Secrets | Credentials and keys. Store them in a secrets manager, inject at runtime, rotate them, and never put them in Git or images | [12 Q3, Q12](./12-security-devsecops-qna.md) |
| 29 | Rollback | Return to the last known-good version, ideally by redeploying the previous immutable artifact | [31 Q20](./31-core-devops-scenarios-gap-fill-qna.md), [05 Q31](./05-cicd-jenkins-github-actions-qna.md) |
| 30 | RCA | A structured investigation of why an incident happened and which systemic fixes prevent it recurring | [35 Q18–Q19](./35-observability-rca-scripting-go-qna.md) |

---

## Set B — 20 core DevOps questions

| # | Question | Where |
|---|---|---|
| 1 | CI/CD end to end in production | [23 Q10](./23-how-it-works-internals-qna.md), [05 Q35](./05-cicd-jenkins-github-actions-qna.md) |
| 2 | Blue-green vs canary, and when to use each | [13 Q18](./13-sre-incident-loadbalancing-servicemesh-qna.md), [14 Q3–Q4](./14-deployment-systemdesign-behavioral-qna.md) |
| 3 | How Kubernetes schedules a Pod (control-plane walk-through) | [23 Q1](./23-how-it-works-internals-qna.md), [04 Q21, Q44](./04-kubernetes-qna.md) |
| 4 | Debugging CrashLoopBackOff or Pending | [04 Q36–Q37, Q50](./04-kubernetes-qna.md) |
| 5 | Terraform apply fails halfway | [06 Q26](./06-terraform-and-iac-qna.md) |
| 6 | Secrets in Kubernetes or Terraform | [43 Q15](./43-k8s-health-checks-mid-level-sre-qna.md), [33 Q7](./33-platform-engineering-deep-dive-qna.md), [06 Q19](./06-terraform-and-iac-qna.md), [20 Q11](./20-devops-roadmap-gap-fill-qna.md) |
| 7 | Terraform state locking | [06 Q12–Q13](./06-terraform-and-iac-qna.md), [23 Q9](./23-how-it-works-internals-qna.md), [33 Q6](./33-platform-engineering-deep-dive-qna.md) |
| 8 | Logging and monitoring for microservices | [11 Q23](./11-monitoring-logging-observability-qna.md), [30 Q05](./30-azure-production-scenarios-qna.md) |
| 9 | Reduce AWS costs without hurting performance | [24 Q44, Q80](./24-aws-deep-dive-qna.md), [07 Q31](./07-aws-cloud-qna.md) |
| 10 | Securing a CI/CD pipeline | [05 Q29](./05-cicd-jenkins-github-actions-qna.md), [33 Q27](./33-platform-engineering-deep-dive-qna.md) |
| 11 | GitOps vs traditional CI/CD | [20 Q2, Q9](./20-devops-roadmap-gap-fill-qna.md) |
| 12 | Recovering from a failed production deployment | [31 Q20](./31-core-devops-scenarios-gap-fill-qna.md), [05 Q27](./05-cicd-jenkins-github-actions-qna.md) |
| 14 | How containers communicate inside Kubernetes | [04 Q22–Q23, Q26](./04-kubernetes-qna.md) (same Pod: `localhost`; Pod-to-Pod: flat IP network via CNI; via Services: kube-proxy), [43 Q25](./43-k8s-health-checks-mid-level-sre-qna.md) |
| 15 | ReplicaSet vs Deployment vs StatefulSet | [04 Q5, Q13, Q18](./04-kubernetes-qna.md) |
| 16 | SQS vs Kafka | [17 Q15](./17-messaging-caching-distributed-systems-qna.md) |
| 17 | Horizontal vs vertical scaling in real infra | [20 Q1](./20-devops-roadmap-gap-fill-qna.md), [19 Q13](./19-company-specific-and-behavioral-plus-qna.md) |
| 18 | Setting up observability (logs, metrics, traces) | [11 Q23](./11-monitoring-logging-observability-qna.md), [35 Q7](./35-observability-rca-scripting-go-qna.md), [20 Q16](./20-devops-roadmap-gap-fill-qna.md) |
| 20 | Service down at 2 AM | [23 Q19](./23-how-it-works-internals-qna.md), [35 Q13](./35-observability-rca-scripting-go-qna.md), [13 Q12](./13-sre-incident-loadbalancing-servicemesh-qna.md) |

Answered below: **#13** service mesh vs ingress controller → [Q01](#01-whats-the-difference-between-a-service-mesh-istiolinkerd-and-an-ingress-controller), **#19** mutable vs immutable infrastructure → [Q02](#02-whats-the-difference-between-mutable-and-immutable-infrastructure).

---

## Set C — ECS / FastAPI / AWS round (23 questions)

| # | Question | Where |
|---|---|---|
| 1 | What is an error budget? | [11 Q15](./11-monitoring-logging-observability-qna.md), [28 Q17](./28-production-scenarios-rapid-round-qna.md) |
| 2 | AWS bill doubled month over month | [39 OB-4](./39-ansible-aws-fintech-production-scenarios-qna.md), [07 Q27](./07-aws-cloud-qna.md), [38 R-6](./38-vpc-terraform-grafana-linux-scenarios-qna.md) |
| 8 | Segregating Dev, Staging and Prod | [07 Q25](./07-aws-cloud-qna.md) (one account per environment), [24 Q59](./24-aws-deep-dive-qna.md), [38 R-2](./38-vpc-terraform-grafana-linux-scenarios-qna.md) |
| 11 | Private-subnet EC2 reaching external APIs; NAT Gateway configuration | [36 Q12, Q16](./36-aws-networking-deep-dive-qna.md), [07 Q18](./07-aws-cloud-qna.md) |
| 12 | What happens internally when the app calls an external API | [36 Q16](./36-aws-networking-deep-dive-qna.md) (packet walk through NAT), [23 Q14](./23-how-it-works-internals-qna.md) (DNS), [08 Q13](./08-networking-and-security-fundamentals-qna.md) (TLS) |
| 13 | Can a NAT Gateway let external users reach a private instance? | No. NAT only translates *outbound-initiated* flows, and return traffic matches the existing connection. Inbound needs an ALB/NLB in public subnets. [07 Q18](./07-aws-cloud-qna.md), [36 Q12](./36-aws-networking-deep-dive-qna.md) |
| 15 | Pod failures, rollback, control plane vs worker nodes | [23 Q16](./23-how-it-works-internals-qna.md), [43 Q18](./43-k8s-health-checks-mid-level-sre-qna.md), [04 Q3–Q4](./04-kubernetes-qna.md) |
| 16 | Basic kubectl commands for Pods | [43 Q26](./43-k8s-health-checks-mid-level-sre-qna.md), [04 Q12](./04-kubernetes-qna.md) |
| 17 | Pod vs Deployment vs Service | [04 Q2, Q5, Q6](./04-kubernetes-qna.md) |
| 18 | Implementing EKS instead of self-managed Kubernetes | [07 Q21](./07-aws-cloud-qna.md), [29 Q7](./29-jenkins-k8s-helm-interview-rounds-qna.md), [20 Q19](./20-devops-roadmap-gap-fill-qna.md), [33 Q52–Q55](./33-platform-engineering-deep-dive-qna.md) |
| 19 | Terraform, state file, secure storage | [06 Q2, Q5, Q11](./06-terraform-and-iac-qna.md), [24 Q58](./24-aws-deep-dive-qna.md). The *deleted state SOP* is answered in [Q10](#10-the-terraform-state-file-was-deleted-or-is-corrupted-whats-your-sop) |
| 20 | Terraform vs CloudFormation | [33 Q18](./33-platform-engineering-deep-dive-qna.md), [24 Q57](./24-aws-deep-dive-qna.md) |
| 21 | ALB vs NLB | [24 Q25](./24-aws-deep-dive-qna.md), [36 Q38](./36-aws-networking-deep-dive-qna.md) |
| 22 | Minimising rebuilds, image size and pipeline time when adding modules | [20 Q15](./20-devops-roadmap-gap-fill-qna.md), [03 Q16, Q30–Q31](./03-docker-qna.md), [05 Q24, Q32](./05-cicd-jenkins-github-actions-qna.md) |
| 23 | Lightweight base images, attack surface, cold-cache builds | [03 Q30, Q35](./03-docker-qna.md) (alpine/slim/distroless/chainguard, drop shells and package managers), [20 Q15](./20-devops-roadmap-gap-fill-qna.md) (registry cache `--cache-from`/`--cache-to`, BuildKit cache mounts) |

Answered below: **#3** EC2 vs ECS vs Fargate → [Q03](#03-ec2-vs-ecs-on-ec2-vs-fargate-how-do-you-choose), **#4** ECS architecture → [Q04](#04-explain-aws-ecs-architecture), **#5** FastAPI from GitHub to ECS Fargate → [Q05](#05-walk-through-deploying-a-fastapi-app-from-github-to-ecs-fargate), **#6–7** task definitions, env vars and secrets → [Q06](#06-how-do-you-define-ecs-task-definitions-and-manage-environment-variables-and-secrets), **#9** ECS scaling and failures → [Q07](#07-how-does-ecs-handle-scaling-and-failures), **#10** Lambda cold starts → [Q08](#08-how-do-you-manage-aws-lambda-cold-starts), **#14** shared RDS access for developers → [Q09](#09-multiple-developers-need-access-to-a-shared-rds-instance-how-do-you-manage-it-without-whitelisting-developer-ips), **#19** state file deleted → [Q10](#10-the-terraform-state-file-was-deleted-or-is-corrupted-whats-your-sop).

---

## Set D — Two-round DevOps + AWS interview (24 questions)

Every question in this set (round 1: architecture/CI-CD, Docker, Kubernetes, deployment strategies, Terraform, subnets, IAM, load balancers, branching, monitoring, DNS; round 2: scaling, image security, CloudFront, RDS DR, S3 access, EKS latency, Lambda failures, GitLab connectivity, exposing Pods, 503s, Terraform recovery, multi-environment secrets) is answered or indexed in **[32](./32-two-round-devops-aws-interview-qna.md)**.

---

## Set E — Pod troubleshooting (15 questions)

| # | Question | Where |
|---|---|---|
| 1 | Pod continuously restarting | [03 Q40](./03-docker-qna.md), [04 Q37](./04-kubernetes-qna.md), [35 Q27](./35-observability-rca-scripting-go-qna.md) |
| 2 | CrashLoopBackOff approach | [04 Q37, Q49–Q50](./04-kubernetes-qna.md) |
| 4–5 | ImagePullBackOff / ErrImagePull | [04 Q38](./04-kubernetes-qna.md), [28 Q05](./28-production-scenarios-rapid-round-qna.md) |
| 6 | Pod stuck in Terminating for 20 minutes | [43 Q21](./43-k8s-health-checks-mid-level-sre-qna.md) |
| 7 | Running, but the app doesn't respond | [31 Q05](./31-core-devops-scenarios-gap-fill-qna.md), [01 Q76](./01-linux-and-scripting-qna.md) |
| 9 | Works with Docker locally, fails in Kubernetes | [39 CI-4](./39-ansible-aws-fintech-production-scenarios-qna.md) |
| 10 | Restarting because of OOM | [35 Q15](./35-observability-rca-scripting-go-qna.md), [03 Q36](./03-docker-qna.md), [04 Q61](./04-kubernetes-qna.md) |
| 11 | Deleted a Pod and Kubernetes created another | [04 Q16](./04-kubernetes-qna.md) |
| 12 | Standalone Pod deleted and didn't come back | [04 Q5](./04-kubernetes-qna.md): no controller (ReplicaSet) owns it, so nothing reconciles it back. Only the kubelet restarts *containers* inside a living Pod |

Answered below: **#3** ContainerCreating → [Q11](#11-a-pod-is-stuck-in-containercreating-what-could-be-the-reasons), **#8** container exits immediately → [Q12](#12-a-container-exits-immediately-after-starting-how-do-you-debug-it), **#13** one container of several crashes → [Q13](#13-a-pod-has-multiple-containers-one-crashes-while-the-other-keeps-running-what-happens), **#14** no shell or debug tools → [Q14](#14-how-do-you-troubleshoot-a-pod-that-has-no-shell-or-debugging-utilities), **#15** Running but 0/1 Ready → [Q15](#15-a-pod-is-running-but-shows-01-ready-what-does-that-indicate).

---

## Set F — DevOps & cloud fundamentals (20 questions)

| # | Question | Where |
|---|---|---|
| 2 | Infrastructure as Code | [06 Q1](./06-terraform-and-iac-qna.md) |
| 3 | Immutable infrastructure | [Q02](#02-whats-the-difference-between-mutable-and-immutable-infrastructure) below |
| 4 | Configuration drift | [06 Q20](./06-terraform-and-iac-qna.md), [38 R-2](./38-vpc-terraform-grafana-linux-scenarios-qna.md) |
| 5 | Deployment artifact | [05 Q4](./05-cicd-jenkins-github-actions-qna.md) |
| 6 | Release pipeline | [05 Q3](./05-cicd-jenkins-github-actions-qna.md), [19 Q16](./19-company-specific-and-behavioral-plus-qna.md) (build vs release) |
| 7 | Continuous delivery vs continuous deployment | [05 Q2](./05-cicd-jenkins-github-actions-qna.md) |
| 9 | Canary release | [14 Q4](./14-deployment-systemdesign-behavioral-qna.md), [20 Q13](./20-devops-roadmap-gap-fill-qna.md) |
| 10 | Feature toggle | [14 Q5](./14-deployment-systemdesign-behavioral-qna.md) |
| 12 | Configuration management | [09 Q1](./09-ansible-and-config-management-qna.md), [19 Q18](./19-company-specific-and-behavioral-plus-qna.md) |
| 16 | Horizontal Pod autoscaling | [04 Q30](./04-kubernetes-qna.md), [23 Q5](./23-how-it-works-internals-qna.md) |
| 17 | Container registry | [03 Q15](./03-docker-qna.md), [26 Q66](./26-gcp-deep-dive-qna.md) |
| 18 | Cloud landing zone | [25 Q54](./25-azure-deep-dive-qna.md), [36 Q46](./36-aws-networking-deep-dive-qna.md), [07 Q25](./07-aws-cloud-qna.md) |

Answered below: **#1** DevOps vs Cloud Engineering → [Q16](#16-whats-the-difference-between-devops-and-cloud-engineering), **#8** deployment freeze → [Q17](#17-what-is-a-deployment-freeze), **#11** infrastructure provisioning → [Q18](#18-what-is-infrastructure-provisioning-and-how-is-it-different-from-configuration-management), **#13** orchestration vs automation → [Q19](#19-whats-the-difference-between-orchestration-and-automation), **#14–15** service dependency and distributed architecture → [Q20](#20-what-is-a-service-dependency-and-what-is-a-distributed-architecture), **#19** scalability vs fault tolerance → [Q21](#21-whats-the-difference-between-scalability-and-fault-tolerance), **#20** skills to master → [Q22](#22-what-technical-skills-should-an-aws-devops-engineer-master-before-an-interview).

---

## Set G — Kubernetes troubleshooting (25 questions)

| # | Question | Where |
|---|---|---|
| 1 | Pod Pending: first five checks | [04 Q36](./04-kubernetes-qna.md), [04 Q52](./04-kubernetes-qna.md) (autoscaler not scaling) |
| 2 | CrashLoopBackOff vs ImagePullBackOff | [04 Q37–Q38](./04-kubernetes-qna.md) |
| 3 | Pod keeps restarting | [03 Q40](./03-docker-qna.md), [43 Q10](./43-k8s-health-checks-mid-level-sre-qna.md) (liveness kills under load) |
| 5 | Container exceeds its memory limit | [04 Q61](./04-kubernetes-qna.md) |
| 6 | CPU requests and limits vs performance | [43 Q16](./43-k8s-health-checks-mid-level-sre-qna.md), [04 Q28–Q29](./04-kubernetes-qna.md) |
| 7 | Readiness vs liveness vs startup probes | [04 Q15](./04-kubernetes-qna.md), [43 Q06–Q09](./43-k8s-health-checks-mid-level-sre-qna.md) |
| 8 | Pod running but gets no traffic | [31 Q05](./31-core-devops-scenarios-gap-fill-qna.md), [20 Q14](./20-devops-roadmap-gap-fill-qna.md) |
| 9 | Service can't reach backend Pods | [20 Q14](./20-devops-roadmap-gap-fill-qna.md), [28 Q08](./28-production-scenarios-rapid-round-qna.md) |
| 10 | Node becomes NotReady | [04 Q64](./04-kubernetes-qna.md), [38 R-5](./38-vpc-terraform-grafana-linux-scenarios-qna.md) |
| 12 | `kubectl logs` vs `kubectl describe` | [04 Q12](./04-kubernetes-qna.md) |
| 13 | DNS resolution failures inside a Pod | [28 Q08](./28-production-scenarios-rapid-round-qna.md), [38 L-6](./38-vpc-terraform-grafana-linux-scenarios-qna.md), [30 Q09](./30-azure-production-scenarios-qna.md) |
| 15 | HTTP 503s | [13 Q24](./13-sre-incident-loadbalancing-servicemesh-qna.md), [44 Q02](./44-senior-platform-design-scenarios-qna.md) |
| 16 | Rollout vs rollback | [04 Q14](./04-kubernetes-qna.md), [43 Q18–Q19](./43-k8s-health-checks-mid-level-sre-qna.md) |
| 18 | Node runs out of disk | [40 Q02](./40-aws-eks-linux-troubleshooting-scenarios-qna.md) |
| 19 | PodDisruptionBudgets during maintenance | [20 Q4](./20-devops-roadmap-gap-fill-qna.md), [43 Q20](./43-k8s-health-checks-mid-level-sre-qna.md) |
| 21 | Failed rolling update | [43 Q18](./43-k8s-health-checks-mid-level-sre-qna.md), [04 Q59](./04-kubernetes-qna.md) |
| 22 | ConfigMap updated while Pods run | [20 Q12](./20-devops-roadmap-gap-fill-qna.md), [43 Q14](./43-k8s-health-checks-mid-level-sre-qna.md) |
| 24 | HPA not scaling | [43 Q22](./43-k8s-health-checks-mid-level-sre-qna.md) |

Answered below: **#4** 3 desired but 2 available → [Q23](#23-a-deployment-shows-3-desired-replicas-but-only-2-available-how-do-you-investigate), **#20** OOMKilled vs Evicted → [Q24](#24-whats-the-difference-between-oomkilled-and-evicted), **#14** PVC Pending → [Q25](#25-a-persistentvolumeclaim-stays-pending-why), **#23** intermittent Pod-to-Pod connectivity → [Q26](#26-how-do-you-investigate-intermittent-connectivity-between-two-pods), **#25** app vs Pod vs Service vs node → [Q27](#27-during-an-outage-how-do-you-tell-whether-the-problem-is-in-the-application-pod-service-or-node), **#11 & #17** which node runs a Pod, top resource consumer → [Q28](#28-quick-ones-which-node-runs-a-pod-and-which-container-uses-the-most-resources).

---

## Set H — Mixed follow-ups

| Question | Where |
|---|---|
| Logs vs metrics vs traces | [23 Q18](./23-how-it-works-internals-qna.md), [35 Q6](./35-observability-rca-scripting-go-qna.md) |

Answered below: why we upgrade nodes → [Q29](#29-why-do-we-upgrade-nodes-in-kubernetes), frontend + backend on AWS with one LB and Istio → [Q30](#30-deploy-a-frontend-and-backend-on-aws-walk-through-the-request-flow-from-load-balancer-to-istio-how-many-lbs-and-where-do-the-rules-go), HPA parameters beyond CPU and memory → [Q31](#31-hpa-can-scale-on-cpu-and-memory-is-there-any-other-parameter-you-can-set).

---

## Set I — AWS, CI/CD, Kubernetes & Terraform scenarios

| # | Question | Where |
|---|---|---|
| 2 | ASG not launching instances during a spike | [39 AW-1](./39-ansible-aws-fintech-production-scenarios-qna.md) |
| 5 | Private-subnet EC2 can't reach external services | [36 Q48](./36-aws-networking-deep-dive-qna.md) |
| 6 | Multi-region DR with minimum RTO and RPO | [24 Q77](./24-aws-deep-dive-qna.md), [07 Q28](./07-aws-cloud-qna.md), [44 Q01](./44-senior-platform-design-scenarios-qna.md) |
| 9 | Jenkins succeeds but prod doesn't show the new version | [38 R-1](./38-vpc-terraform-grafana-linux-scenarios-qna.md) |
| 10 | End-to-end pipeline with tests, scanning, approvals, rollback | [05 Q28, Q35](./05-cicd-jenkins-github-actions-qna.md), [28 Q10, Q19](./28-production-scenarios-rapid-round-qna.md) |
| 11 | GitHub Actions takes 45 minutes | [05 Q24](./05-cicd-jenkins-github-actions-qna.md), [30 Q03](./30-azure-production-scenarios-qna.md) |
| 12 | Same Docker image across Dev, QA, Prod | [05 Q4](./05-cicd-jenkins-github-actions-qna.md), [20 Q10](./20-devops-roadmap-gap-fill-qna.md) (promote by digest, inject config at runtime) |
| 17 | Pods Running and Ready, users can't reach the app | [33 Q47](./33-platform-engineering-deep-dive-qna.md), [31 Q01, Q05](./31-core-devops-scenarios-gap-fill-qna.md) |
| 18 | CrashLoopBackOff with no errors in the logs | [04 Q50](./04-kubernetes-qna.md) |
| 20 | HPA configured but not scaling at high CPU | [43 Q22](./43-k8s-health-checks-mid-level-sre-qna.md) |
| 21 | Nodes go NotReady at peak traffic | [04 Q64](./04-kubernetes-qna.md), [38 R-5](./38-vpc-terraform-grafana-linux-scenarios-qna.md) |
| 26 | Two engineers apply at the same time | [06 Q28](./06-terraform-and-iac-qna.md) |
| 27 | Plan shows the prod database will be replaced | [33 Q8](./33-platform-engineering-deep-dive-qna.md), [33 Q1](./33-platform-engineering-deep-dive-qna.md) (`prevent_destroy`) |
| 28 | Detecting and resolving drift from console changes | [06 Q20](./06-terraform-and-iac-qna.md), [28 Q14](./28-production-scenarios-rapid-round-qna.md) |
| 29 | Apply fails halfway | [06 Q26](./06-terraform-and-iac-qna.md) |

Answered below: **#1** 504 Gateway Timeout on EC2 → [Q32](#32-users-get-504-gateway-timeout-from-an-app-on-ec2-behind-an-alb-how-do-you-troubleshoot), **#3** multi-AZ but an AZ failure still caused downtime → [Q33](#33-the-app-is-multi-az-but-an-az-failure-still-caused-downtime-how-do-you-find-the-gaps-and-how-do-you-recover-during-peak), **#4** RDS at 100% CPU → [Q34](#34-rds-is-at-100-cpu-how-do-you-troubleshoot-without-hurting-production), **#19** fine at 5 replicas, fails at 50 → [Q35](#35-the-app-works-with-5-replicas-but-fails-at-50-how-do-you-find-the-bottleneck).

---

## Set J — Production rapid round by area

| Question | Where |
|---|---|
| High CPU or memory | [28 Q01](./28-production-scenarios-rapid-round-qna.md), [13 Q23](./13-sre-incident-loadbalancing-servicemesh-qna.md) |
| Server reachable but the app isn't | [01 Q69](./01-linux-and-scripting-qna.md) (refused vs timed out), [39 DK-4](./39-ansible-aws-fintech-production-scenarios-qna.md), [38 S-2](./38-vpc-terraform-grafana-linux-scenarios-qna.md) |
| Disk and network issues | [41 Q02](./41-linux-programming-dsa-gap-fill-qna.md), [01 Q40, Q58](./01-linux-and-scripting-qna.md), [13 Q26](./13-sre-incident-loadbalancing-servicemesh-qna.md) |
| Pipeline succeeds but deployment fails | [38 R-1](./38-vpc-terraform-grafana-linux-scenarios-qna.md), [39 CI-2](./39-ansible-aws-fintech-production-scenarios-qna.md) |
| Zero-downtime deployment; blue-green vs canary; safe rollback | [28 Q10](./28-production-scenarios-rapid-round-qna.md), [13 Q18](./13-sre-incident-loadbalancing-servicemesh-qna.md), [31 Q20](./31-core-devops-scenarios-gap-fill-qna.md) |
| Works locally, fails in prod; CrashLoopBackOff; Running but 5xx; NotReady node | [39 CI-4](./39-ansible-aws-fintech-production-scenarios-qna.md), [04 Q37](./04-kubernetes-qna.md), [31 Q05](./31-core-devops-scenarios-gap-fill-qna.md), [04 Q64](./04-kubernetes-qna.md) |
| Terraform shows no drift but infra was changed | [39 TF-3](./39-ansible-aws-fintech-production-scenarios-qna.md) |
| Managing Terraform state safely | [28 Q13](./28-production-scenarios-rapid-round-qna.md), [24 Q58](./24-aws-deep-dive-qna.md) |
| EC2 healthy but the app is unreachable | [07 Q36](./07-aws-cloud-qna.md), [36 Q49](./36-aws-networking-deep-dive-qna.md) |
| Designing HA infrastructure | [07 Q23](./07-aws-cloud-qna.md), [28 Q11](./28-production-scenarios-rapid-round-qna.md) |
| Thousands of alerts at once | [38 R-7](./38-vpc-terraform-grafana-linux-scenarios-qna.md) |
| Logs look normal but users report failures | [39 OB-1](./39-ansible-aws-fintech-production-scenarios-qna.md) |
| Performing RCA | [35 Q18–Q20](./35-observability-rca-scripting-go-qna.md) |
| Disaster recovery | [13 Q20](./13-sre-incident-loadbalancing-servicemesh-qna.md), [20 Q21](./20-devops-roadmap-gap-fill-qna.md) |
| Centralised monitoring and logging | [11 Q23](./11-monitoring-logging-observability-qna.md), [30 Q05](./30-azure-production-scenarios-qna.md), [27 Q16](./27-cloud-architecture-scenarios-qna.md) |

Answered below: CPU and memory normal but latency up 10x → [Q36](#36-cpu-and-memory-are-normal-but-latency-is-up-10x-what-do-you-check), highly available CI/CD platform → [Q37](#37-how-would-you-design-a-highly-available-cicd-platform).

---

## Set K — Senior systems round

| Area | Question | Where |
|---|---|---|
| Linux | Service killed without logs: was it the OOM killer? | [38 S-3](./38-vpc-terraform-grafana-linux-scenarios-qna.md), [41 Q01](./41-linux-programming-dsa-gap-fill-qna.md) |
| Linux | High load average, low CPU | [01 Q71](./01-linux-and-scripting-qna.md) |
| Linux | Tracing a memory leak in a long-running service | [01 Q73](./01-linux-and-scripting-qna.md), [41 Q08](./41-linux-programming-dsa-gap-fill-qna.md) |
| Networking | Intermittent packet loss | [08 Q24](./08-networking-and-security-fundamentals-qna.md) |
| Kubernetes | Pods Running, traffic intermittently fails | [44 Q02](./44-senior-platform-design-scenarios-qna.md) |
| Kubernetes | Node failure step by step | [04 Q64](./04-kubernetes-qna.md), [23 Q16](./23-how-it-works-internals-qna.md) |
| Kubernetes | Readiness probes causing partial outages | [43 Q02–Q05](./43-k8s-health-checks-mid-level-sre-qna.md) |
| Kubernetes | Reducing blast radius in a large cluster | [42 Q09](./42-system-design-staff-sre-qna.md), [04 Q48](./04-kubernetes-qna.md) |
| CI/CD | Deploy succeeds but users see errors | [28 Q21](./28-production-scenarios-rapid-round-qna.md), [39 CI-2, CI-3](./39-ansible-aws-fintech-production-scenarios-qna.md) |
| CI/CD | Flaky pipelines | [05 Q10](./05-cicd-jenkins-github-actions-qna.md), [29 Q5](./29-jenkins-k8s-helm-interview-rounds-qna.md) |
| IaC | Corrupted state | [Q10](#10-the-terraform-state-file-was-deleted-or-is-corrupted-whats-your-sop) below |
| IaC | Preventing accidental destruction | [33 Q1](./33-platform-engineering-deep-dive-qna.md) (`prevent_destroy`), [06 Q23](./06-terraform-and-iac-qna.md) (plan review gates), [33 Q12](./33-platform-engineering-deep-dive-qna.md) (DeletionPolicy) |
| Cloud | One AZ down at peak | [Q33](#33-the-app-is-multi-az-but-an-az-failure-still-caused-downtime-how-do-you-find-the-gaps-and-how-do-you-recover-during-peak) below |
| Cloud | Sudden cost spike | [39 OB-4](./39-ansible-aws-fintech-production-scenarios-qna.md) |

Answered below: [Q38](#38-what-happens-internally-when-a-process-exceeds-its-file-descriptor-limit)–[Q52](#52-how-do-you-balance-resilience-against-cost-and-when-is-multi-region-unnecessary).

---

## Table of Contents
- [01. What's the difference between a service mesh (Istio/Linkerd) and an ingress controller?](#01-whats-the-difference-between-a-service-mesh-istiolinkerd-and-an-ingress-controller)
- [02. What's the difference between mutable and immutable infrastructure?](#02-whats-the-difference-between-mutable-and-immutable-infrastructure)
- [03. EC2 vs ECS on EC2 vs Fargate: how do you choose?](#03-ec2-vs-ecs-on-ec2-vs-fargate-how-do-you-choose)
- [04. Explain AWS ECS architecture.](#04-explain-aws-ecs-architecture)
- [05. Walk through deploying a FastAPI app from GitHub to ECS Fargate.](#05-walk-through-deploying-a-fastapi-app-from-github-to-ecs-fargate)
- [06. How do you define ECS task definitions, and manage environment variables and secrets?](#06-how-do-you-define-ecs-task-definitions-and-manage-environment-variables-and-secrets)
- [07. How does ECS handle scaling and failures?](#07-how-does-ecs-handle-scaling-and-failures)
- [08. How do you manage AWS Lambda cold starts?](#08-how-do-you-manage-aws-lambda-cold-starts)
- [09. Multiple developers need access to a shared RDS instance. How do you manage it without whitelisting developer IPs?](#09-multiple-developers-need-access-to-a-shared-rds-instance-how-do-you-manage-it-without-whitelisting-developer-ips)
- [10. The Terraform state file was deleted or is corrupted. What's your SOP?](#10-the-terraform-state-file-was-deleted-or-is-corrupted-whats-your-sop)
- [11. A Pod is stuck in ContainerCreating. What could be the reasons?](#11-a-pod-is-stuck-in-containercreating-what-could-be-the-reasons)
- [12. A container exits immediately after starting. How do you debug it?](#12-a-container-exits-immediately-after-starting-how-do-you-debug-it)
- [13. A Pod has multiple containers. One crashes while the other keeps running. What happens?](#13-a-pod-has-multiple-containers-one-crashes-while-the-other-keeps-running-what-happens)
- [14. How do you troubleshoot a Pod that has no shell or debugging utilities?](#14-how-do-you-troubleshoot-a-pod-that-has-no-shell-or-debugging-utilities)
- [15. A Pod is Running but shows 0/1 Ready. What does that indicate?](#15-a-pod-is-running-but-shows-01-ready-what-does-that-indicate)
- [16. What's the difference between DevOps and Cloud Engineering?](#16-whats-the-difference-between-devops-and-cloud-engineering)
- [17. What is a deployment freeze?](#17-what-is-a-deployment-freeze)
- [18. What is infrastructure provisioning, and how is it different from configuration management?](#18-what-is-infrastructure-provisioning-and-how-is-it-different-from-configuration-management)
- [19. What's the difference between orchestration and automation?](#19-whats-the-difference-between-orchestration-and-automation)
- [20. What is a service dependency, and what is a distributed architecture?](#20-what-is-a-service-dependency-and-what-is-a-distributed-architecture)
- [21. What's the difference between scalability and fault tolerance?](#21-whats-the-difference-between-scalability-and-fault-tolerance)
- [22. What technical skills should an AWS DevOps engineer master before an interview?](#22-what-technical-skills-should-an-aws-devops-engineer-master-before-an-interview)
- [23. A Deployment shows 3 desired replicas but only 2 available. How do you investigate?](#23-a-deployment-shows-3-desired-replicas-but-only-2-available-how-do-you-investigate)
- [24. What's the difference between OOMKilled and Evicted?](#24-whats-the-difference-between-oomkilled-and-evicted)
- [25. A PersistentVolumeClaim stays Pending. Why?](#25-a-persistentvolumeclaim-stays-pending-why)
- [26. How do you investigate intermittent connectivity between two Pods?](#26-how-do-you-investigate-intermittent-connectivity-between-two-pods)
- [27. During an outage, how do you tell whether the problem is in the application, Pod, Service or node?](#27-during-an-outage-how-do-you-tell-whether-the-problem-is-in-the-application-pod-service-or-node)
- [28. Quick ones: which node runs a Pod, and which container uses the most resources?](#28-quick-ones-which-node-runs-a-pod-and-which-container-uses-the-most-resources)
- [29. Why do we upgrade nodes in Kubernetes?](#29-why-do-we-upgrade-nodes-in-kubernetes)
- [30. Deploy a frontend and backend on AWS: walk through the request flow from load balancer to Istio, how many LBs, and where do the rules go?](#30-deploy-a-frontend-and-backend-on-aws-walk-through-the-request-flow-from-load-balancer-to-istio-how-many-lbs-and-where-do-the-rules-go)
- [31. HPA can scale on CPU and memory. Is there any other parameter you can set?](#31-hpa-can-scale-on-cpu-and-memory-is-there-any-other-parameter-you-can-set)
- [32. Users get 504 Gateway Timeout from an app on EC2 behind an ALB. How do you troubleshoot?](#32-users-get-504-gateway-timeout-from-an-app-on-ec2-behind-an-alb-how-do-you-troubleshoot)
- [33. The app is multi-AZ, but an AZ failure still caused downtime. How do you find the gaps, and how do you recover during peak?](#33-the-app-is-multi-az-but-an-az-failure-still-caused-downtime-how-do-you-find-the-gaps-and-how-do-you-recover-during-peak)
- [34. RDS is at 100% CPU. How do you troubleshoot without hurting production?](#34-rds-is-at-100-cpu-how-do-you-troubleshoot-without-hurting-production)
- [35. The app works with 5 replicas but fails at 50. How do you find the bottleneck?](#35-the-app-works-with-5-replicas-but-fails-at-50-how-do-you-find-the-bottleneck)
- [36. CPU and memory are normal, but latency is up 10x. What do you check?](#36-cpu-and-memory-are-normal-but-latency-is-up-10x-what-do-you-check)
- [37. How would you design a highly available CI/CD platform?](#37-how-would-you-design-a-highly-available-cicd-platform)
- [38. What happens internally when a process exceeds its file descriptor limit?](#38-what-happens-internally-when-a-process-exceeds-its-file-descriptor-limit)
- [39. How do you debug disk latency when IOPS metrics look normal?](#39-how-do-you-debug-disk-latency-when-iops-metrics-look-normal)
- [40. A service works in one AZ but not another. How do you isolate the issue?](#40-a-service-works-in-one-az-but-not-another-how-do-you-isolate-the-issue)
- [41. A TCP connection is established, but requests hang. What could be wrong?](#41-a-tcp-connection-is-established-but-requests-hang-what-could-be-wrong)
- [42. What's the difference between a connection timeout and a read timeout, and how do they affect retries?](#42-whats-the-difference-between-a-connection-timeout-and-a-read-timeout-and-how-do-they-affect-retries)
- [43. How do you debug DNS issues that behave differently across regions?](#43-how-do-you-debug-dns-issues-that-behave-differently-across-regions)
- [44. Why does HPA scale too late during traffic spikes, and how do you fix it?](#44-why-does-hpa-scale-too-late-during-traffic-spikes-and-how-do-you-fix-it)
- [45. How do you decide between rollback and hotfix during peak traffic?](#45-how-do-you-decide-between-rollback-and-hotfix-during-peak-traffic)
- [46. How do you design CI/CD pipelines for multi-region deployments?](#46-how-do-you-design-cicd-pipelines-for-multi-region-deployments)
- [47. How do you test rollback paths before an incident needs them?](#47-how-do-you-test-rollback-paths-before-an-incident-needs-them)
- [48. A Terraform plan looks safe but causes an outage. How?](#48-a-terraform-plan-looks-safe-but-causes-an-outage-how)
- [49. Drift is detected in production. Roll back or adopt: how do you decide?](#49-drift-is-detected-in-production-roll-back-or-adopt-how-do-you-decide)
- [50. How do you refactor Terraform modules used by multiple teams safely?](#50-how-do-you-refactor-terraform-modules-used-by-multiple-teams-safely)
- [51. How do you design systems for partial cloud failures?](#51-how-do-you-design-systems-for-partial-cloud-failures)
- [52. How do you balance resilience against cost, and when is multi-region unnecessary?](#52-how-do-you-balance-resilience-against-cost-and-when-is-multi-region-unnecessary)

---

### 01. What's the difference between a service mesh (Istio/Linkerd) and an ingress controller?
They solve different traffic directions and sit at different points.

| | Ingress controller (NGINX, AWS LB Controller, Istio ingress gateway) | Service mesh (Istio, Linkerd) |
|---|---|---|
| Traffic | **North-south**: from outside the cluster into it | **East-west**: service to service inside the cluster (and its egress) |
| Where it runs | A few proxy Pods (or a cloud LB) at the edge | A proxy beside every workload (sidecar), or per node plus waypoints (Istio ambient) |
| Core job | TLS termination, host/path routing to Services | mTLS everywhere with workload identity, retries, timeouts, circuit breaking, traffic splitting between versions, per-call metrics and traces |
| Policy | Who can reach the edge (WAF, auth at the edge) | Which *service* may call which (AuthorizationPolicy on SPIFFE identity) |
| Cost | Small | Extra latency per hop, CPU/memory per Pod, more to operate and upgrade |

**How they combine:** in an Istio setup the edge *is* part of the mesh. The Istio ingress gateway (or a Gateway API `Gateway`) is the ingress controller, and from there traffic stays inside the mesh with mTLS. You can also run NGINX at the edge and a mesh inside, but then the hop from NGINX to the first service needs to be enrolled in the mesh too.

**When you need only an ingress:** few services, no zero-trust requirement, retries handled in client libraries. Add a mesh when you need mTLS between services, fine-grained service-to-service authorization, or canary traffic splitting below the edge. See [13 Q21](./13-sre-incident-loadbalancing-servicemesh-qna.md) for the "do we need a mesh" decision and [33 Q48–Q49](./33-platform-engineering-deep-dive-qna.md) for Istio internals.

---

### 02. What's the difference between mutable and immutable infrastructure?
- **Mutable:** servers are long-lived and changed in place (SSH, Ansible runs, `apt upgrade`, config edits). Every server's state depends on its history, so over time servers drift apart ("snowflakes"), and rollback means trying to undo changes.
- **Immutable:** a server or container is never modified after it's deployed. To change anything, you **build a new artifact** (AMI with Packer, container image) and **replace** the old instances. Rollback is redeploying the previous artifact.

| | Mutable | Immutable |
|---|---|---|
| Change | Patch in place | Build new image, replace |
| Drift | Accumulates | None: what was tested is what runs |
| Rollback | Undo changes (hard) | Redeploy old version (easy) |
| Speed of a small change | Fast | Slower: needs an image build |
| Needs | Config management | Image pipeline, automated deploys, externalised state |

**Real-world nuance:** most shops are hybrid. Containers, ASG launch templates with baked AMIs, and Kubernetes rollouts are immutable. Databases and stateful hosts are often still patched in place with configuration management ([09 Q21](./09-ansible-and-config-management-qna.md)). Immutable only works if **state lives outside** the instance (RDS, S3, EBS volumes re-attached, external sessions). Also ban `kubectl exec`/SSH fixes in prod, because those turn an immutable system back into a mutable one.

---

### 03. EC2 vs ECS on EC2 vs Fargate: how do you choose?
Start by noting these sit on two different axes: *ECS is the orchestrator*, and EC2 or Fargate is *where the containers run* (the launch type or capacity provider). The real choice is between raw EC2, ECS on EC2, and ECS on Fargate (EKS has the same EC2-vs-Fargate split).

| | Plain EC2 (ASG) | ECS on EC2 | ECS on Fargate |
|---|---|---|---|
| You manage | OS, runtime, app, scaling | The EC2 fleet (AMI, patching, capacity) | Only the task definition |
| Unit of scaling | Instance | Task, plus cluster capacity | Task |
| Cost profile | Cheapest at steady high use; RIs/Savings Plans | Cheap with good bin-packing; Spot via capacity providers | Premium per vCPU-hour, no idle capacity; Fargate Spot ~70% off |
| Good for | Non-containerised apps, special kernels/agents, licensed software | Large steady fleets, GPUs, daemon agents, custom AMIs, high density | Spiky or small services, small teams, minimal ops |
| Limits | Most ops work | You still patch and scale hosts | No privileged containers or host access, no GPU, limited per-task CPU/memory sizes, slower task start than a warm EC2 host |

**How I'd decide:**
1. Not containerised and not worth containerising → EC2 + ASG.
2. Containerised, small team, variable load → **Fargate**. You trade some cost for not running a fleet.
3. Large steady load, or needs GPUs/host access/daemons, or cost matters more than ops time → **ECS on EC2** with capacity providers (On-Demand base + Spot).
4. You can **mix** both in one ECS cluster via capacity provider strategies, e.g. critical services on Fargate, batch on EC2 Spot.

Interview line: *"Fargate trades higher unit cost for zero host management. Once utilisation is high and steady, ECS on EC2 with Savings Plans and Spot usually wins on cost."*

---

### 04. Explain AWS ECS architecture.
```
ECS Cluster (logical grouping)
├── Capacity providers: FARGATE, FARGATE_SPOT, or an ASG-backed EC2 provider
├── Service "api"  (desired count 4, ALB target group, deployment config)
│     └── Tasks (running copies of a task definition revision)
│           └── Containers (app + optional sidecars: log router, envoy, otel)
└── Standalone tasks (RunTask: batch jobs, migrations, scheduled via EventBridge)
```

- **Control plane (AWS-managed):** the ECS API and **service scheduler**. It keeps `desiredCount` tasks running, places them across AZs, replaces failed tasks, and runs deployments.
- **Task definition:** a versioned JSON blueprint: images, CPU/memory, ports, env, secrets, logging, health check, IAM roles, network mode ([Q06](#06-how-do-you-define-ecs-task-definitions-and-manage-environment-variables-and-secrets)).
- **Task:** a running instance of a task definition (like a Pod). **Service:** keeps N tasks alive behind a load balancer (like a Deployment + Service).
- **Data plane:** Fargate (AWS runs a micro-VM per task) or EC2 **container instances** running the **ECS agent**, which registers with the cluster and starts containers via containerd.
- **Networking:** `awsvpc` mode gives every task its own ENI and private IP in your subnets, with its own security group. ALB target groups use target type `ip`.
- **Service-to-service:** ECS **Service Connect** (Cloud Map + an Envoy sidecar managed by ECS) or Cloud Map DNS.
- **IAM:** the **task execution role** is used by ECS itself to pull from ECR, fetch secrets, and write logs. The **task role** is what your *application code* uses to call AWS APIs. Mixing these up is a classic interview trap.
- **Observability:** `awslogs` or FireLens (Fluent Bit) for logs, Container Insights for metrics, ADOT/X-Ray for traces.

Mapping to Kubernetes helps in interviews: task definition ≈ Pod spec, task ≈ Pod, service ≈ Deployment + Service, capacity provider ≈ node group/Karpenter.

---

### 05. Walk through deploying a FastAPI app from GitHub to ECS Fargate.
**Infrastructure (Terraform, created once):** VPC with public subnets (ALB) and private subnets (tasks) in 2–3 AZs, ECR repository (scan on push, immutable tags), ECS cluster, task execution role and task role, ALB + HTTPS listener (ACM cert) + target group (`ip`, health check `/healthz`), ECS service with the deployment circuit breaker, Secrets Manager entries, CloudWatch log group, and a GitHub OIDC IAM role for CI.

**App container:**
```dockerfile
FROM python:3.12-slim AS build
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir --prefix=/install -r requirements.txt

FROM python:3.12-slim
WORKDIR /app
COPY --from=build /install /usr/local
COPY app/ ./app
USER 10001
EXPOSE 8000
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000", "--workers", "2"]
```

**Pipeline stages (GitHub Actions):**
| Stage | What happens |
|---|---|
| 1. PR checks | `ruff`/lint, `pytest` with coverage, type check, SAST (Semgrep/Bandit), dependency scan (pip-audit), `hadolint` |
| 2. Build | On merge to `main`: `docker buildx build` with registry cache, tag with the **git SHA** |
| 3. Scan & sign | Trivy image scan (fail on fixable CRITICAL), SBOM, cosign sign |
| 4. Push | Auth to AWS via **OIDC** (`aws-actions/configure-aws-credentials` with `role-to-assume`, no stored keys), push to ECR |
| 5. Deploy to dev/staging | Render a new task definition revision with the new image (`aws-actions/amazon-ecs-render-task-definition`), then `amazon-ecs-deploy-task-definition` with `wait-for-service-stability: true` |
| 6. Smoke / integration tests | Hit `/healthz` and key endpoints on staging |
| 7. Prod approval | GitHub **environment** with required reviewers |
| 8. Prod deploy | Same image digest. Rolling update, or blue/green via CodeDeploy (or ECS native blue/green) with CloudWatch alarms for automatic rollback |
| 9. Post-deploy | Watch error rate and latency; the circuit breaker rolls back if tasks fail to stabilise |

```yaml
permissions: { id-token: write, contents: read }
steps:
  - uses: aws-actions/configure-aws-credentials@v4
    with: { role-to-assume: arn:aws:iam::123456789012:role/gha-deploy, aws-region: ap-south-1 }
  - uses: aws-actions/amazon-ecr-login@v2
  - run: docker build -t $ECR/api:${{ github.sha }} . && docker push $ECR/api:${{ github.sha }}
  - uses: aws-actions/amazon-ecs-render-task-definition@v1
    id: td
    with: { task-definition: taskdef.json, container-name: api, image: "${{ env.ECR }}/api:${{ github.sha }}" }
  - uses: aws-actions/amazon-ecs-deploy-task-definition@v2
    with: { task-definition: "${{ steps.td.outputs.task-definition }}", service: api, cluster: prod, wait-for-service-stability: true }
```

Points interviewers look for: **build once, promote the same digest**; OIDC instead of access keys; secrets injected by ECS rather than baked into the image; a health check endpoint that the ALB uses; and automatic rollback. Database migrations run as a separate one-off ECS task *before* the deploy and must be backward compatible ([30 Q14](./30-azure-production-scenarios-qna.md)).

---

### 06. How do you define ECS task definitions, and manage environment variables and secrets?
A task definition is a versioned document. Every change creates a new **revision**, and the service points at a specific revision, which makes rollback easy.

```json
{
  "family": "api",
  "requiresCompatibilities": ["FARGATE"],
  "networkMode": "awsvpc",
  "cpu": "512", "memory": "1024",
  "runtimePlatform": { "cpuArchitecture": "ARM64", "operatingSystemFamily": "LINUX" },
  "executionRoleArn": "arn:aws:iam::123:role/api-exec",
  "taskRoleArn": "arn:aws:iam::123:role/api-task",
  "containerDefinitions": [{
    "name": "api",
    "image": "123.dkr.ecr.ap-south-1.amazonaws.com/api:3f9c2e1",
    "portMappings": [{ "containerPort": 8000 }],
    "essential": true,
    "environment": [
      { "name": "APP_ENV", "value": "prod" },
      { "name": "LOG_LEVEL", "value": "info" }
    ],
    "secrets": [
      { "name": "DB_PASSWORD", "valueFrom": "arn:aws:secretsmanager:ap-south-1:123:secret:prod/api/db-AbCd:password::" },
      { "name": "API_KEY", "valueFrom": "arn:aws:ssm:ap-south-1:123:parameter/prod/api/api_key" }
    ],
    "healthCheck": { "command": ["CMD-SHELL", "curl -f http://localhost:8000/healthz || exit 1"], "interval": 15, "retries": 3, "startPeriod": 30 },
    "logConfiguration": { "logDriver": "awslogs", "options": { "awslogs-group": "/ecs/api", "awslogs-region": "ap-south-1", "awslogs-stream-prefix": "api" } }
  }]
}
```

**Environment variables vs secrets:**
- Non-sensitive config goes in `environment` (or `environmentFiles` from S3).
- Sensitive values go in `secrets` with `valueFrom` pointing to **Secrets Manager** (a JSON key can be selected with `:key::`) or **SSM Parameter Store SecureString**. ECS resolves them at task start using the **execution role**, which needs `secretsmanager:GetSecretValue`/`ssm:GetParameters` plus `kms:Decrypt`. They never appear in the task definition in plaintext.
- **Gotcha:** values are read only when the task starts. After rotating a secret, force a new deployment (`aws ecs update-service --force-new-deployment`), or have the app read the secret at runtime with the SDK and a cache.

**Per environment:** keep one task definition template in Git and render the image, ARNs and env values per environment (Terraform `templatefile`, or a JSON per env). Each environment lives in its own account, so the secret paths can even be identical.

In Terraform, set `lifecycle { ignore_changes = [task_definition] }` on the `aws_ecs_service` if CI registers new revisions, otherwise Terraform and CI fight over the revision.

---

### 07. How does ECS handle scaling and failures?
**Scaling has two layers:**
1. **Service auto scaling (tasks)** via Application Auto Scaling:
   - Target tracking on `ECSServiceAverageCPUUtilization`, `ECSServiceAverageMemoryUtilization`, or `ALBRequestCountPerTarget` (the best fit for web APIs).
   - Step scaling on any CloudWatch alarm (e.g. SQS queue depth for workers).
   - Scheduled scaling for known peaks.
2. **Cluster capacity (EC2 launch type only):** a capacity provider with **managed scaling** grows and shrinks the ASG to fit pending tasks, with managed termination protection so it doesn't kill instances that are running tasks. Fargate has no cluster layer to scale.

**Failure handling:**
| Failure | What ECS does |
|---|---|
| Container exits (essential container) | Task stops; the service scheduler starts a replacement |
| Container health check fails | Task marked unhealthy and replaced |
| ALB health check fails | ALB stops routing to it; ECS replaces the task after the health check grace period |
| AZ loss | Tasks are spread across AZs by default (`spread` on `attribute:ecs.availability-zone`); the scheduler launches replacements in healthy AZs |
| Bad deployment | **Deployment circuit breaker** with `rollback: true` stops the rollout after repeated task failures and rolls back to the last good revision; you can also attach CloudWatch alarms to trigger rollback |
| Fargate Spot interruption | 2-minute SIGTERM warning; the scheduler replaces the task (keep a FARGATE On-Demand `base` in the strategy) |

Rolling deployments are controlled by `minimumHealthyPercent` (e.g. 100) and `maximumPercent` (e.g. 200), the ECS equivalents of `maxUnavailable`/`maxSurge`. Set a sensible `deregistration_delay` on the target group and handle SIGTERM in the app so in-flight requests finish.

---

### 08. How do you manage AWS Lambda cold starts?
A cold start happens when Lambda must create a new execution environment: download the code, start the runtime, and run your **init code** (everything outside the handler). It hits the first request after idle, on scale-out bursts, and after deploys.

**Measure first:** the `Init Duration` in the REPORT log line, and X-Ray/CloudWatch Lambda Insights. Often the init is slow because of *your* code, not Lambda.

| Fix | Notes |
|---|---|
| **Provisioned concurrency** | Keeps N environments initialised. Removes cold starts up to N; costs money even when idle. Use Application Auto Scaling schedules for business hours. Must target an alias/version |
| **SnapStart** | Snapshots the initialised environment and restores it. Supported for Java, Python and .NET. Watch for uniqueness (random seeds, connections) restored from the snapshot; use runtime hooks |
| **Slim the package** | Fewer dependencies, tree-shaking/bundling (esbuild for Node), lazy-import heavy libraries only on the code path that needs them |
| **Do expensive work once, in init, efficiently** | Create SDK clients and DB pools outside the handler so warm invocations reuse them; but don't fetch 10 secrets synchronously at init (use the Parameters and Secrets extension with caching) |
| **More memory** | CPU scales with memory, so init runs faster; often costs about the same because duration drops |
| **Runtime choice** | Node.js/Python/Go start faster than JVM/.NET without SnapStart; arm64 (Graviton) is cheaper |
| **VPC** | Not the big cold-start cost it used to be (Hyperplane ENIs since 2019), so don't avoid VPCs for that reason alone |
| **Keep-warm pings** | A hack: EventBridge pings keep *one* environment warm, which does nothing for concurrent bursts. Prefer provisioned concurrency |

If the workload is latency-critical and steady, question whether it belongs on Lambda at all. A container on Fargate/ECS has no cold starts per request ([23 Q34](./23-cloud-fundamentals-cross-cloud-qna.md)).

---

### 09. Multiple developers need access to a shared RDS instance. How do you manage it without whitelisting developer IPs?
Adding home IPs to a security group doesn't scale and breaks whenever someone's IP changes. Move the trust from **network location** to **identity**:

**Option 1: SSM Session Manager port forwarding (most common, nothing exposed).**
- A small instance (or an existing one) in a private subnet with the SSM agent and an instance profile; no inbound ports, no public IP.
- The RDS security group allows the DB port **only from that instance's security group** (SG referencing).
- Developers authenticate via **IAM Identity Center (SSO)** and run:
```bash
aws ssm start-session --target i-0abc123 \
  --document-name AWS-StartPortForwardingSessionToRemoteHost \
  --parameters '{"host":["mydb.cluster-xyz.ap-south-1.rds.amazonaws.com"],"portNumber":["5432"],"localPortNumber":["5432"]}'
psql -h localhost -p 5432 -U dev_readonly appdb
```
- Access is controlled by IAM policy (who can start sessions to which target), and every session is logged in CloudTrail (optionally to S3/CloudWatch).

**Option 2: AWS Client VPN** with SSO/SAML authentication. The RDS SG allows the Client VPN endpoint's security group. Better if developers need many private resources, not just one database.

**Option 3: Identity-aware access products** (AWS Verified Access for TCP, Teleport, StrongDM, Boundary). They add per-user database sessions, approvals and session recording.

**Inside the database, also:**
- **IAM database authentication** (MySQL/PostgreSQL): developers get a 15-minute token via `aws rds generate-db-auth-token` instead of a shared password. Or issue per-user credentials from Vault's database secrets engine.
- **Per-person or per-role DB users** with least privilege (read-only by default), never the master user.
- Prefer giving developers a non-prod copy or a read replica rather than the primary.

---

### 10. The Terraform state file was deleted or is corrupted. What's your SOP?
**1. Stop all applies immediately.** Freeze the pipeline for that state, and tell the team. An apply without state would try to *create everything again* (duplicates or name conflicts), and could make things much worse.

**2. Restore from backup (the normal case).**
- **S3 backend with versioning (should always be on):** list versions and restore the last good one:
```bash
aws s3api list-object-versions --bucket tf-state --prefix prod/network/terraform.tfstate
aws s3api copy-object --bucket tf-state --key prod/network/terraform.tfstate \
  --copy-source "tf-state/prod/network/terraform.tfstate?versionId=<good-version-id>"
```
  If the object was deleted, deleting the **delete marker** restores it.
- If you used the DynamoDB lock table, `terraform init` may complain about a checksum mismatch. Update the `Digest` item to the new MD5 the error message shows. With S3 native locking (`use_lockfile = true`, Terraform 1.10+) there's no digest to fix.
- **Terraform Cloud/HCP:** every state version is kept; roll back in the UI or API.
- Also check: a local `terraform.tfstate.backup`, or a `terraform state pull` copy someone saved before a risky change.

**3. Verify.** Run `terraform plan`. A restored older version may be missing resources created since then: the plan shows them as "to create". **Import** those instead of creating them.

**4. If there is no backup at all: rebuild state by importing.**
```hcl
import {
  to = aws_vpc.main
  id = "vpc-0abc123"
}
```
`terraform plan -generate-config-out=generated.tf` can draft config for resources that aren't in code. Work module by module until `plan` shows **no changes**. Tools like Terraformer can bulk-generate, but review the output.

**5. Corrupted (not deleted) state:** `terraform state pull > s.json`, check it's valid JSON and that `serial`/`lineage` look sane. Fix with versioning restore rather than hand-editing. If you must push an edited state: `terraform state push` (it refuses a lower serial or different lineage unless forced; use `-force` only when you're sure).

**6. Prevent it next time:** versioning plus MFA delete or Object Lock on the state bucket, a bucket policy denying `s3:DeleteObject` to everyone but a break-glass role, cross-region replication, small per-component states (smaller blast radius), and only CI having write access.

---

### 11. A Pod is stuck in ContainerCreating. What could be the reasons?
The Pod is scheduled to a node, but the kubelet can't finish setting it up. `kubectl describe pod` **Events** almost always names the cause:

| Event / symptom | Cause | Fix |
|---|---|---|
| `MountVolume.SetUp failed ... configmap "x" not found` / `secret "x" not found` | Referenced ConfigMap/Secret doesn't exist (wrong name or namespace) | Create it, or mark it `optional: true` |
| `Multi-Attach error for volume` | RWO EBS volume still attached to the old node (e.g. after a node failure or StatefulSet move) | Wait for detach (~6 min force-detach), or fix the stuck VolumeAttachment; use RWX storage if multiple nodes need it |
| `AttachVolume.Attach failed` / timeout | CSI driver missing or lacks IAM permissions; volume in a different AZ than the node | Install/fix the EBS CSI driver and its IRSA role; `WaitForFirstConsumer` binding |
| `failed to setup network for sandbox` / `failed to assign an IP address` | CNI problem: subnet out of IPs, ENI limit, aws-node Pod unhealthy | [33 Q53](./33-platform-engineering-deep-dive-qna.md): prefix delegation, larger subnets, custom networking |
| `Pulling image` for a long time | Huge image or slow registry | Smaller images, pre-pulled or cached images, a registry in the same region |
| `failed to create containerd task` / runtime errors | containerd/runtime issue, wrong `runtimeClassName`, node disk full | Check `journalctl -u kubelet -u containerd` on the node |
| NFS/EFS mount hangs | Security group missing NFS (2049), mount target not in that AZ | Fix SG and mount targets |

Commands: `kubectl describe pod <p>`, `kubectl get events --field-selector involvedObject.name=<p>`, `kubectl get volumeattachment`, and on the node `journalctl -u kubelet`. If it's one node only, cordon it and look at that node's CNI or runtime.

---

### 12. A container exits immediately after starting. How do you debug it?
A container lives exactly as long as its **main process (PID 1)**. If it exits right away, either the process finished or it crashed during startup.

**1. Read the exit code and the last logs.**
```bash
kubectl get pod p -o jsonpath='{.status.containerStatuses[0].lastState.terminated}'
kubectl logs p --previous
docker ps -a; docker logs <id>        # outside Kubernetes
```
| Exit code | Meaning |
|---|---|
| 0 | The process completed normally, so there was nothing long-running (e.g. `CMD` runs a script that ends, or a service started in the background with `service nginx start` or `&`) |
| 1 / 2 | Application error: config missing, can't connect to something at boot, bad arguments |
| 126 | Command found but not executable (permissions, missing `chmod +x`) |
| 127 | Command not found (typo, wrong `PATH`, missing binary in a slim/distroless image) |
| 137 | SIGKILL: OOMKilled or killed by the kubelet |
| 139 | Segfault |
| `exec format error` in logs | Architecture mismatch, e.g. an arm64 image on amd64 nodes |

**2. Get inside the image without the failing command.**
```bash
docker run -it --entrypoint sh myimage:tag
kubectl debug p -it --copy-to=p-debug --container=app -- sh   # copy of the Pod with a shell as the command
```
Then run the real command by hand and watch it fail.

**3. Typical fixes:** run the process in the foreground (`nginx -g 'daemon off;'`), use exec form `CMD ["app"]` so signals work, provide the missing env/config/secret, build for the right platform (`docker buildx --platform linux/amd64,linux/arm64`), and make startup tolerate a dependency being briefly unavailable (retry instead of exit).

---

### 13. A Pod has multiple containers. One crashes while the other keeps running. What happens?
- The kubelet restarts **only the crashed container**, following the Pod's `restartPolicy` (`Always` for Deployments), with exponential backoff. The other container keeps running untouched, and the Pod is **not** rescheduled or recreated.
- The Pod phase stays `Running`. The `READY` column shows `1/2`, and the Pod is **not Ready**, so it's **removed from Service endpoints** until both containers are ready again. The healthy container is running but receives no Service traffic.
- `RESTARTS` increases for that container, and with repeated crashes it shows `CrashLoopBackOff` for that container.
- Shared resources survive the restart: the network namespace (same Pod IP) and `emptyDir` volumes.

Debug with `kubectl logs p -c <container> --previous` and `kubectl describe pod p` (per-container state and last termination reason).

**Sidecar nuance:** classic sidecars (log shippers, proxies) are just regular containers, so ordering isn't guaranteed and a Job never completes if the sidecar keeps running. **Native sidecars** (init containers with `restartPolicy: Always`, on by default since Kubernetes 1.29) start before the app, are restarted independently, don't block Job completion, and are stopped after the main containers.

---

### 14. How do you troubleshoot a Pod that has no shell or debugging utilities?
Distroless and scratch images have no `sh`, `curl` or `ps`, so `kubectl exec` fails. Bring the tools in from outside:

**1. Ephemeral debug container (best):**
```bash
kubectl debug -it mypod --image=nicolaka/netshoot --target=app
```
`--target` shares the target container's **process namespace**, so you can see its processes (`ps`), read its filesystem via `/proc/1/root/`, and you're in the same network namespace (`curl localhost:8080`, `ss -tlnp`, `dig`, `tcpdump`).

**2. Debug a copy of the Pod** (when the original is crashing):
```bash
kubectl debug mypod -it --copy-to=mypod-dbg --share-processes --image=busybox
kubectl debug mypod -it --copy-to=mypod-dbg --container=app -- sh   # if the image has a shell, change the command
```

**3. Debug the node:**
```bash
kubectl debug node/ip-10-0-1-23 -it --image=ubuntu   # host filesystem at /host
chroot /host; crictl ps; crictl inspect <id>; nsenter -t <pid> -n ss -tnp
```

**4. Without exec:** `kubectl logs`, `kubectl port-forward` and hit the endpoints from your laptop, `kubectl cp` (needs `tar`, so often fails on distroless), and metrics and traces.

**5. Build for debuggability:** many distroless bases ship a `:debug` tag with busybox. Use it in non-prod only.

Ephemeral containers need RBAC on `pods/ephemeralcontainers`. Restrict that in prod because it's effectively exec access.

---

### 15. A Pod is Running but shows 0/1 Ready. What does that indicate?
`Running` means the container process is up. `0/1 Ready` means the **readiness probe is failing** (or a readiness gate isn't satisfied), so the Pod is excluded from Service endpoints and gets no traffic. The kubelet **does not restart** it for that: only liveness failures cause restarts.

Check:
```bash
kubectl describe pod p          # Events: "Readiness probe failed: HTTP probe failed with statuscode: 503"
kubectl get endpointslices -l kubernetes.io/service-name=<svc>
kubectl logs p
```
Common causes: the app is still warming up (needs a startup probe or a longer `initialDelaySeconds`), the probe hits the wrong port or path, the probe checks a dependency (DB) that's slow ([43 Q02–Q04](./43-k8s-health-checks-mid-level-sre-qna.md)), the probe timeout is too tight under CPU throttling, or a readiness gate from the AWS Load Balancer Controller is waiting for the ALB target to become healthy ([43 Q11](./43-k8s-health-checks-mid-level-sre-qna.md)). If every replica is 0/1, the Service has no endpoints and users get 503 ([43 Q05](./43-k8s-health-checks-mid-level-sre-qna.md)).

---

### 16. What's the difference between DevOps and Cloud Engineering?
- **DevOps** is a way of working, plus the engineering that supports it: shortening the path from commit to production *safely*. Its focus is the **delivery lifecycle**: CI/CD, automation, release strategies, observability, incident feedback loops, developer experience. It applies just as well on-prem.
- **Cloud Engineering** is about **designing, building and operating cloud infrastructure**: accounts and landing zones, networking (VPCs, connectivity), IAM, compute/storage/database choices, cost, security posture, and cloud-specific reliability (multi-AZ/region).

| | DevOps engineer | Cloud engineer |
|---|---|---|
| Main question | "How does code get to prod quickly and reliably?" | "What does the platform look like, and is it secure, reliable and cost-effective?" |
| Typical work | Pipelines, GitOps, release automation, monitoring, on-call tooling | VPC design, IAM/SCPs, landing zone, migrations, DR architecture, FinOps |
| Tools | Jenkins/GitHub Actions, Argo CD, Docker/K8s, Prometheus | AWS/Azure/GCP services, Terraform, networking, security services |

In practice they overlap heavily: both use Terraform and Kubernetes, and many job titles mix them. A good answer: *"Cloud engineering builds the platform; DevOps builds the paved road that lets teams ship onto it. In my role I did both: for example ..."*

---

### 17. What is a deployment freeze?
A time window in which **production changes are restricted**: usually only emergency fixes, with extra approval. Typical windows: peak business events (Black Friday, festival sales, market open, quarter-end close), holidays when staffing is thin, and during major migrations or audits.

**Why:** most incidents come from changes, and an incident during peak costs the most. A freeze trades delivery speed for stability when the risk is highest.

**How to run one well:**
- Announce dates early so teams ship before it, not on the last day before it (that "pre-freeze rush" is itself risky; set a soft cut-off a few days before).
- Enforce it in tooling, not only by policy: a deploy gate in the pipeline or GitOps tool (e.g. Argo CD sync windows, a CI check against a freeze calendar) that requires an exception label/approval.
- Define what's allowed: security patches, incident fixes, config/feature-flag changes (often allowed because they're instantly reversible), scaling actions.
- Have a **fast, reviewed exception path** with a named approver and a second reviewer, the same pipeline and tests, and a rollback plan.
- Keep deploying to non-prod during the freeze so the backlog doesn't become a giant risky release afterwards; plan a staggered thaw.

Retail and trading variants of this (freeze plus urgent fixes) are covered in [47 RT-10](./47-retail-trading-policy-finops-rounds-qna.md).

---

### 18. What is infrastructure provisioning, and how is it different from configuration management?
- **Provisioning** creates the infrastructure resources themselves: VPCs, subnets, VMs, load balancers, databases, Kubernetes clusters, DNS records, IAM roles. Tools: Terraform/OpenTofu, CloudFormation/CDK, Bicep, Pulumi, Crossplane.
- **Configuration management** configures what runs *on* those resources: packages, users, files, services, OS hardening. Tools: Ansible, Chef, Puppet, Salt, cloud-init.

The typical handoff: Terraform creates the instance and outputs its IP or tags → Ansible configures it ([37 T-2](./37-devops-fundamentals-screening-round-qna.md)). In immutable setups configuration moves *into the image build* (Packer + Ansible), so there's no configuration step at runtime ([Q02](#02-whats-the-difference-between-mutable-and-immutable-infrastructure)). In Kubernetes, the "configuration" layer is manifests, Helm and GitOps.

---

### 19. What's the difference between orchestration and automation?
- **Automation** makes a **single task** run without a human: a script that rotates logs, a pipeline step that builds an image, an Ansible task that installs NGINX.
- **Orchestration** coordinates **many automated tasks and systems** into a workflow with ordering, dependencies, state and failure handling: e.g. "provision the DB, then run migrations, then deploy the app across 3 regions one at a time, and roll back if health checks fail".

Examples of orchestrators: Kubernetes (orchestrates containers: placement, scaling, healing), CI/CD pipelines with stages and gates, Step Functions, Airflow, Argo Workflows, Ansible playbooks across many hosts.

One-liner: *"Automation is doing one thing without a human. Orchestration is making many automated things happen in the right order and react correctly when one fails."*

---

### 20. What is a service dependency, and what is a distributed architecture?
**Service dependency:** anything a service needs to do its job: other microservices, databases, caches, queues, third-party APIs, DNS, identity providers. Dependencies matter operationally because:
- Your availability is capped by your **hard** (synchronous) dependencies: five dependencies at 99.9% each give at most ~99.5% if all are needed per request.
- Failures cascade through them ([42 Q03](./42-system-design-staff-sre-qna.md)).
- You manage them with timeouts, retries with backoff, circuit breakers, fallbacks, async messaging, and by mapping them (service catalog, tracing service maps) and alerting on them.
- Distinguish **hard** dependencies (request fails without it) from **soft** ones (degrade gracefully, e.g. recommendations off).

**Distributed architecture:** a system whose components run on multiple machines and communicate over a network (microservices, distributed databases, event-driven systems). You gain independent scaling, fault isolation and team autonomy. You pay with network failures, partial failures, latency, consistency trade-offs (CAP, [17 Q11](./17-messaging-caching-distributed-systems-qna.md)), harder debugging (needs distributed tracing), and more operational complexity. The classic "fallacies of distributed computing" (the network is reliable, latency is zero, ...) list what goes wrong.

---

### 21. What's the difference between scalability and fault tolerance?
- **Scalability:** the system can handle **more load** by adding resources while keeping performance acceptable (e.g. going from 1k to 50k RPS by adding replicas).
- **Fault tolerance:** the system **keeps working when components fail** (an instance, an AZ, a dependency), possibly in a degraded mode.

They're related but independent. A single huge vertically-scaled DB server can be scalable to a point yet have zero fault tolerance. Two servers in active-passive have fault tolerance but no extra capacity. Horizontal scaling across AZs often gives both, *if* you keep enough headroom: with 3 AZs, each must be able to absorb a third more load when one fails (N+1 / static stability). Also distinct: **high availability** (the uptime percentage you achieve) and **elasticity** (scaling up *and down* automatically with demand, [23 Q8](./23-cloud-fundamentals-cross-cloud-qna.md)).

---

### 22. What technical skills should an AWS DevOps engineer master before an interview?
A prioritised checklist, with where it's covered in this hub:

1. **Linux and networking basics:** processes, systemd, logs, disk/memory troubleshooting, TCP/IP, DNS, TLS, HTTP ([01](./01-linux-and-scripting-qna.md), [08](./08-networking-and-security-fundamentals-qna.md)).
2. **Scripting:** Bash plus Python (boto3) for automation ([15](./15-python-for-devops-qna.md), [18](./18-practical-scripting-challenges-qna.md)).
3. **Git** and branching/release strategies ([02](./02-git-version-control-qna.md)).
4. **AWS core:** IAM (roles, policies, OIDC, SCPs), VPC design (subnets, routing, NAT, endpoints, SGs), EC2/ASG/ALB, S3, RDS/Aurora, Route 53, CloudWatch, Lambda, ECS/EKS, KMS/Secrets Manager ([07](./07-aws-cloud-qna.md), [24](./24-aws-deep-dive-qna.md), [36](./36-aws-networking-deep-dive-qna.md)).
5. **Docker:** good Dockerfiles, multi-stage, image security ([03](./03-docker-qna.md)).
6. **Kubernetes/EKS:** workloads, Services/Ingress, probes, resources, HPA/Karpenter, RBAC, troubleshooting ([04](./04-kubernetes-qna.md), [43](./43-k8s-health-checks-mid-level-sre-qna.md)).
7. **Terraform:** state, modules, environments, CI for IaC ([06](./06-terraform-and-iac-qna.md), [33](./33-platform-engineering-deep-dive-qna.md)).
8. **CI/CD:** GitHub Actions/Jenkins/GitLab, artifact promotion, deployment strategies, GitOps with Argo CD ([05](./05-cicd-jenkins-github-actions-qna.md), [20](./20-devops-roadmap-gap-fill-qna.md)).
9. **Observability:** Prometheus/Grafana or CloudWatch, logs, tracing, SLOs and alerting ([11](./11-monitoring-logging-observability-qna.md), [35](./35-observability-rca-scripting-go-qna.md)).
10. **Security and cost:** least privilege, secrets, image scanning, cost levers ([12](./12-security-devsecops-qna.md), [47](./47-retail-trading-policy-finops-rounds-qna.md)).

Beyond the list: **one project you can explain end to end** (architecture diagram, pipeline, how you deploy, monitor and roll back) and **two or three incident stories** in STAR format. Certifications (AWS SAA, DevOps Professional, CKA) help with screening, but interviews are passed with scenario answers.

---

### 23. A Deployment shows 3 desired replicas but only 2 available. How do you investigate?
```bash
kubectl get deploy app -o wide
kubectl describe deploy app            # Conditions: Available, Progressing (reason, message)
kubectl get rs -l app=app              # is a new ReplicaSet mid-rollout?
kubectl get pods -l app=app -o wide    # which Pod isn't Ready, and on which node
kubectl describe rs <rs-name>          # FailedCreate events
```
Then follow the state of the missing Pod:

| What you see | Cause |
|---|---|
| Third Pod `Pending` | Not enough CPU/memory, taints, affinity/anti-affinity (e.g. required anti-affinity with only 2 eligible nodes), PVC not bound, topology spread constraint → [04 Q36](./04-kubernetes-qna.md) |
| Third Pod `CrashLoopBackOff` / `0/1 Ready` | App or probe failure → [Q15](#15-a-pod-is-running-but-shows-01-ready-what-does-that-indicate) |
| **No third Pod at all** | ReplicaSet can't create it: `FailedCreate` because of a **ResourceQuota** exceeded, LimitRange violation, admission webhook/policy rejection (Kyverno/Gatekeeper), PodSecurity violation |
| Two ReplicaSets with Pods | Rollout in progress or **stuck**: new Pods fail, `maxUnavailable` keeps old ones → [43 Q18](./43-k8s-health-checks-mid-level-sre-qna.md) |
| Pod Ready but not counted Available | `minReadySeconds` hasn't elapsed yet |

Check `kubectl get events --sort-by=.lastTimestamp` for the namespace too. The fix follows the cause: free capacity or relax affinity, raise the quota, fix the policy violation, or roll back the bad rollout (`kubectl rollout undo`).

---

### 24. What's the difference between OOMKilled and Evicted?
| | OOMKilled | Evicted |
|---|---|---|
| Who acts | The **kernel** OOM killer (cgroup limit enforcement) | The **kubelet** (node-pressure eviction), or the API (drain/preemption) |
| Trigger | The *container* exceeded its own **memory limit** (or the node ran out of memory before the kubelet reacted) | The *node* is under pressure: memory, disk (`nodefs`/`imagefs`), or PIDs, below eviction thresholds |
| Scope | One container is killed (exit code 137) | The **whole Pod** is terminated |
| Afterwards | Container restarted **in the same Pod** on the same node (RESTARTS +1, maybe CrashLoopBackOff) | Pod goes to `Failed` with reason `Evicted` and stays there as a record; its controller creates a **new Pod**, possibly on another node |
| Who's picked | The process exceeding the limit | Ranked by whether usage exceeds requests, then Pod priority, then usage over requests. BestEffort first, Guaranteed last ([04 Q29, Q57](./04-kubernetes-qna.md)) |
| Fix | Raise the limit to real peak usage, fix the leak, tune the runtime (JVM `-XX:MaxRAMPercentage`) ([35 Q15](./35-observability-rca-scripting-go-qna.md)) | Set requests to real usage, Guaranteed QoS for critical Pods, fix the disk filler (logs, emptyDir, images), add node capacity, PriorityClasses |

Clean up the leftover evicted Pod objects with `kubectl delete pod --field-selector=status.phase=Failed`.

---

### 25. A PersistentVolumeClaim stays Pending. Why?
```bash
kubectl describe pvc data-0     # Events explain it
kubectl get sc                  # is there a default StorageClass?
```
| Event / situation | Cause |
|---|---|
| `waiting for first consumer to be created before binding` | **Normal** with `volumeBindingMode: WaitForFirstConsumer`: the volume is created only when a Pod using it is scheduled. If the Pod itself is Pending for another reason, the PVC waits too |
| `no persistent volumes available for this claim and no storage class is set` | No default StorageClass, or `storageClassName` typo |
| `waiting for a volume to be created, either by external provisioner "ebs.csi.aws.com"` and nothing happens | CSI driver not installed (EKS needs the EBS CSI add-on), its controller Pods are failing, or its IAM role lacks `ec2:CreateVolume` |
| Static provisioning, no match | No PV matching size, `accessModes`, StorageClass, or label selector. A PV already `Released` (bound to an old claim) isn't reused until you clear its `claimRef` |
| `ReadWriteMany` requested on EBS | EBS only supports RWO; use EFS for RWX |
| Quota | `ResourceQuota` on `requests.storage` or PVC count |
| Zone | Topology constraints can't be met (e.g. existing PV in another AZ) |

---

### 26. How do you investigate intermittent connectivity between two Pods?
"Intermittent" means you need to find **what the failing attempts have in common**.

1. **Measure the pattern.** Run a loop from a debug Pod and record failures with timestamps:
   ```bash
   kubectl run t --rm -it --image=nicolaka/netshoot -- bash
   while true; do curl -s -o /dev/null -w "%{http_code} %{time_total}\n" --max-time 2 http://svc.ns:8080/health || echo FAIL; sleep 0.2; done
   ```
   Is the failure **connect**, **DNS**, or **slow response**? Does it fail every N-th request (one bad backend) or in bursts (an event)?
2. **Correlate by node and Pod.** Use the Pod IP directly vs the Service IP. If only some *destination* Pods fail → bad Pod or node. If only some *source* nodes fail → that node's CNI, kube-proxy or conntrack.
3. **Usual causes:**
| Cause | Signature |
|---|---|
| DNS | `curl` fails with "could not resolve" sporadically; 5-second delays from conntrack races on UDP or `ndots:5` lookups. Fix with NodeLocal DNSCache, lower `ndots`, scale CoreDNS |
| Conntrack table full | `dmesg`: `nf_conntrack: table full, dropping packet` on a node. Raise `nf_conntrack_max`, find what's opening so many connections |
| One unhealthy endpoint | Failures ≈ 1/N of requests; readiness probe doesn't catch the failure mode |
| Endpoints churn | Failures during rollouts/scale-down (termination race, missing `preStop`) |
| NetworkPolicy | Consistent between specific Pods; may look intermittent if only some replicas match a label |
| MTU | Small requests work, large responses hang (overlay or VPN encapsulation) |
| Node-level | CNI agent (aws-node/Cilium) restarting, IP reuse, ENI or security group per Pod issues |
| Source port exhaustion / SNAT | Many outbound connections to one destination; `ss -s` shows huge TIME_WAIT |
4. **Capture:** `tcpdump` in the debug container or on the node (`kubectl debug node/...`), Cilium Hubble or VPC flow logs for drops, CNI logs.

---

### 27. During an outage, how do you tell whether the problem is in the application, Pod, Service or node?
Work **from the edge inward**, testing each hop directly so you can cut the path in half:

| Step | Test | If it fails here |
|---|---|---|
| 1. Scope | Is it all services or one? All nodes/AZs or one? Did anything change (deploy, scaling, node rotation)? | Cluster-wide → node/network/DNS/control plane; single service → that service |
| 2. Node | `kubectl get nodes`; are the failing Pods all on the same node(s)? `kubectl top nodes`, node conditions (MemoryPressure, DiskPressure, NotReady) | Node problem: cordon/drain, check kubelet and runtime |
| 3. Pod | `kubectl get pods -o wide`: Running? Ready? Restarts? `describe` events; OOMKilled? | Pod/config problem: probes, resources, image, config |
| 4. App inside the Pod | `kubectl port-forward pod/x 8080` and curl; or `kubectl debug` + `curl localhost` | Works → app is fine, look outward. Fails → **application** (logs, traces, dependencies) |
| 5. Service | `kubectl get endpointslices`; curl the ClusterIP/DNS name from a debug Pod | No endpoints → selector/label/readiness mismatch; endpoints exist but fails → kube-proxy/CNI/NetworkPolicy |
| 6. Ingress/LB | curl through the ingress host; check LB target health and ingress controller logs | Routing, TLS, host/path rules, target registration |

Use metrics to make it fast: per-Pod and per-node error rates in Grafana show at a glance whether errors cluster on one Pod, one node, or everywhere. Mitigate first (roll back, cordon the bad node, scale up), then find the root cause.

---

### 28. Quick ones: which node runs a Pod, and which container uses the most resources?
```bash
# Which node runs a Pod
kubectl get pod mypod -o wide
kubectl get pod mypod -o jsonpath='{.spec.nodeName}'
kubectl get pods -A --field-selector spec.nodeName=ip-10-0-1-23.ec2.internal   # everything on a node

# Top resource consumers (needs metrics-server)
kubectl top pods -A --sort-by=memory | head
kubectl top pods -A --sort-by=cpu | head
kubectl top pod mypod --containers            # per container in a Pod
kubectl top nodes
```
In Prometheus for history rather than just "right now":
```promql
topk(10, sum by (namespace, pod, container) (rate(container_cpu_usage_seconds_total{container!=""}[5m])))
topk(10, sum by (namespace, pod, container) (container_memory_working_set_bytes{container!=""}))
```
Compare against **requests and limits** too: a container at 90% of its limit matters more than a large one with plenty of headroom.

---

### 29. Why do we upgrade nodes in Kubernetes?
1. **Version skew and support.** The kubelet can be at most three minor versions older than the API server, so nodes must follow control-plane upgrades. Managed services force this: EKS standard support lasts about 14 months per version, then **extended support** costs about 6x more per cluster-hour, and eventually versions are auto-upgraded.
2. **Security patches.** Node AMIs bundle the kernel, containerd, runc and the kubelet. CVEs in these (container escapes, kernel privilege escalation) are fixed only by replacing or patching nodes. Most teams roll new AMIs at least monthly.
3. **Bug fixes and features.** New kubelet features (in-place Pod resize, native sidecars, swap support), fixes in the CNI and CSI components, and new instance types or OS versions (e.g. moving to Bottlerocket or AL2023 as AL2 reaches end of life).
4. **Deprecations.** Removed APIs and kubelet flags, and runtime changes (dockershim removal, cgroup v2).
5. **Hygiene.** Long-lived nodes accumulate drift, disk fill-up and leaked resources. Regularly replacing them keeps nodes immutable and proves you *can* replace any node at any time.

**How:** replace rather than patch in place: managed node group rolling updates with surge, or Karpenter **drift** detection replacing nodes when the AMI changes, with PDBs, enough replicas, and `topologySpreadConstraints` so draining never takes a service down. Upgrade non-prod first and check deprecated APIs (`pluto`, `kubent`) before the control plane moves ([04 Q47](./04-kubernetes-qna.md), [33 Q55](./33-platform-engineering-deep-dive-qna.md)).

---

### 30. Deploy a frontend and backend on AWS: walk through the request flow from load balancer to Istio, how many LBs, and where do the rules go?
**Short answer: one load balancer is enough.** Use host-based or path-based routing behind it. The rules live in Istio (Gateway + VirtualService), not in the LB, and the LB just forwards everything to the Istio ingress gateway.

**Request flow:**
```
User → Route 53 (app.example.com, api.example.com → alias to the LB)
     → [optional CloudFront + WAF]
     → AWS NLB (or ALB) in public subnets, TLS terminated here (ACM) or passed through
     → istio-ingressgateway Pods (Service type LoadBalancer, in EKS)
     → Gateway (which hosts/ports/certs it accepts)
     → VirtualService (host + path → which Service)
     → frontend Service → frontend Pods   |   backend Service → backend Pods
       (sidecar or ambient mTLS from the gateway to every Pod)
```

**Where each thing is configured:**
| Item | Where |
|---|---|
| Domain → LB | Route 53 alias records (ExternalDNS can create them automatically from the Gateway/Service) |
| TLS certificate | Option A: ACM on the NLB/ALB (TLS terminates at AWS). Option B: cert-manager Secret on the Istio Gateway (TLS passthrough at an NLB, so Istio sees SNI and does everything at L7) |
| LB itself | Created by the AWS Load Balancer Controller from the `istio-ingressgateway` Service annotations (`service.beta.kubernetes.io/aws-load-balancer-type: external`, `nlb-target-type: ip`, `scheme: internet-facing`) |
| Host/path rules | Istio `Gateway` (hosts) and `VirtualService` (routes) |
| Internal-only backend | Don't add it to the public Gateway; only the frontend calls it via `backend.ns.svc.cluster.local`, protected by `AuthorizationPolicy` |

**NLB vs ALB in front of Istio:** an **NLB** is the usual choice. It's L4, so Istio does all the L7 routing, and you avoid two L7 layers fighting over timeouts and health checks. Choose an **ALB** if you need AWS WAF directly on it or Cognito/OIDC auth at the edge; then the ALB just forwards everything to the gateway.

**Istio config (one domain, path-based; the backend is exposed under `/api`):**
```yaml
apiVersion: networking.istio.io/v1
kind: Gateway
metadata: { name: public-gw, namespace: istio-ingress }
spec:
  selector: { istio: ingressgateway }
  servers:
  - port: { number: 443, name: https, protocol: HTTPS }
    hosts: ["app.example.com"]
    tls: { mode: SIMPLE, credentialName: app-example-com-tls }
---
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata: { name: app, namespace: shop }
spec:
  hosts: ["app.example.com"]
  gateways: ["istio-ingress/public-gw"]
  http:
  - match: [{ uri: { prefix: /api/ } }]
    rewrite: { uri: / }
    route: [{ destination: { host: backend.shop.svc.cluster.local, port: { number: 8080 } } }]
    timeout: 10s
    retries: { attempts: 2, perTryTimeout: 3s, retryOn: "connect-failure,refused-stream,503" }
  - route: [{ destination: { host: frontend.shop.svc.cluster.local, port: { number: 80 } } }]
```
For host-based routing instead, add `api.example.com` to the Gateway hosts and create a second VirtualService for it.

**Restrict who can call the backend:**
```yaml
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata: { name: backend-allow, namespace: shop }
spec:
  selector: { matchLabels: { app: backend } }
  rules:
  - from:
    - source: { principals: ["cluster.local/ns/istio-ingress/sa/istio-ingressgateway", "cluster.local/ns/shop/sa/frontend"] }
```
Plus `PeerAuthentication` with `mtls.mode: STRICT` in the namespace.

**When you'd use two LBs:** a separate **internal** NLB and gateway for admin or internal APIs (private subnets, reachable only via VPN or peering), or separate LBs per environment or tenant for blast-radius reasons. Nowadays you can model the same thing with the **Gateway API** (`Gateway` + `HTTPRoute`), which Istio supports natively ([33 Q45](./33-platform-engineering-deep-dive-qna.md)).

---

### 31. HPA can scale on CPU and memory. Is there any other parameter you can set?
Yes. `autoscaling/v2` supports five metric source types, plus tuning of the scaling behaviour.

| Type | Example | How it gets data |
|---|---|---|
| `Resource` | CPU or memory utilisation/average across the Pod | metrics-server |
| `ContainerResource` | CPU of just the `app` container, ignoring the sidecar | metrics-server |
| `Pods` | Requests per second **per Pod**, in-flight requests, queue per worker | Custom metrics API (Prometheus Adapter, Datadog, etc.) |
| `Object` | A metric of another Kubernetes object, e.g. requests/s on an Ingress | Custom metrics API |
| `External` | SQS queue depth, Kafka consumer lag, Pub/Sub backlog, CloudWatch metric | External metrics API (KEDA, Prometheus Adapter, cloud adapters) |

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata: { name: api }
spec:
  scaleTargetRef: { apiVersion: apps/v1, kind: Deployment, name: api }
  minReplicas: 4
  maxReplicas: 60
  metrics:
  - type: Resource
    resource: { name: cpu, target: { type: Utilization, averageUtilization: 65 } }
  - type: Pods
    pods:
      metric: { name: http_requests_per_second }
      target: { type: AverageValue, averageValue: "150" }
  - type: External
    external:
      metric: { name: sqs_messages_visible, selector: { matchLabels: { queue: orders } } }
      target: { type: AverageValue, averageValue: "30" }
  behavior:
    scaleUp:
      stabilizationWindowSeconds: 0
      policies: [{ type: Percent, value: 100, periodSeconds: 15 }, { type: Pods, value: 10, periodSeconds: 15 }]
      selectPolicy: Max
    scaleDown:
      stabilizationWindowSeconds: 300
      policies: [{ type: Percent, value: 10, periodSeconds: 60 }]
```
With several metrics, the HPA computes the desired replicas for each one and takes the **highest**.

**Other knobs:** `minReplicas`/`maxReplicas`; the `behavior` block (stabilization windows, rate-limit policies, `selectPolicy`, or `Disabled` to stop scale-down); target type `Utilization` vs `AverageValue` vs `Value`. For event-driven workloads, **KEDA** wraps the HPA with 60+ scalers (Kafka, SQS, cron schedules, Prometheus queries) and can scale to zero.

**Worth saying:** memory is usually a poor scaling metric, because most runtimes don't release memory when load drops, so it scales up and never down. RPS, latency or queue depth reflect load much better than CPU for I/O-bound services.

---

### 32. Users get 504 Gateway Timeout from an app on EC2 behind an ALB. How do you troubleshoot?
A **504 from the ALB** means the ALB *did* pick a target but didn't get a response in time: either it couldn't open a connection (about 10 s connect timeout) or the target didn't respond within the **idle timeout** (default 60 s). It's different from 502 (bad/closed response) and 503 (no healthy targets).

1. **Confirm where the 504 comes from.** ALB access logs: `elb_status_code=504` with `target_status_code=-` and `target_processing_time=-1` means the ALB gave up on the target. If the *target* returned 504, the app or an upstream proxy (NGINX in front of the app, or the app's own downstream call) timed out instead.
2. **Scope.** All targets or one? All paths or one slow endpoint? Since when? CloudWatch: `HTTPCode_ELB_5XX_Count`, `TargetResponseTime`, `TargetConnectionErrorCount`, `HealthyHostCount`.
3. **Can't connect (connect timeout):** security group on the instance doesn't allow the ALB's SG on the app port, NACL blocking the return path or ephemeral ports, the app isn't listening or its accept backlog is full, the instance is overloaded (CPU 100%, out of memory), or a new target is registered before the app is up.
4. **Slow response (idle timeout):**
   - Slow requests: check app latency metrics and slow logs. Usually the **database** (slow queries, locks, pool exhaustion) or a **downstream API** without a timeout.
   - Thread/worker pool exhausted: all workers stuck waiting, new requests queue.
   - Long-running endpoints legitimately take more than 60 s (reports, uploads): raise the ALB idle timeout *and* every hop's timeout, or better, make them async (return 202 + poll).
5. **Fix and verify:** fix the slow dependency, add timeouts shorter than the ALB's on every outbound call, scale out, and keep the app's keep-alive timeout *longer* than the ALB idle timeout (otherwise you get 502s). Watch `TargetResponseTime` p99 and 5xx return to baseline.

---

### 33. The app is multi-AZ, but an AZ failure still caused downtime. How do you find the gaps, and how do you recover during peak?
"Multi-AZ" on the diagram often hides **single-AZ dependencies**. Trace every component in the request path and ask "where does this live, and what happens if that AZ vanishes?"

**Common gaps:**
| Gap | Why it breaks |
|---|---|
| One NAT Gateway shared by all AZs | Private subnets in surviving AZs lose outbound access. Use one NAT GW per AZ, with per-AZ route tables |
| Not enough capacity left (no **static stability**) | 3 AZs at 80% each can't absorb a lost AZ. Size for N-1, or the ASG must launch fast, but during an AZ event everyone launches at once and capacity can be short |
| ASG/node group or Karpenter limited to some subnets | Replacements can't launch in the healthy AZs |
| Single-AZ RDS, ElastiCache primary without replica/failover, self-managed DB on one instance | The data tier is down even though the web tier is fine |
| Stateful Pods with EBS volumes | EBS is zonal; StatefulSet Pods can't move to another AZ, so they stay Pending |
| Cross-zone load balancing off with uneven targets | One AZ's LB node has no healthy targets |
| Zonal endpoints hardcoded | Config points at an AZ-specific endpoint or instance IP |
| Gray failure | The AZ wasn't fully down, just degraded: health checks still passed, so traffic kept going there |
| Quorum systems with 2 AZs | Losing one of two AZs loses quorum (etcd, Kafka, ZooKeeper). Use 3 |
| Third-party appliance or license server in one AZ | A hidden hard dependency |

**Recovery during peak (the first minutes):**
1. **Get traffic out of the AZ:** Route 53 ARC **zonal shift** (ALB/NLB) or remove the AZ's subnets from the LB; cordon/drain nodes in that AZ.
2. **Restore capacity in the healthy AZs:** raise ASG minimums and desired counts, prefer instance types with available capacity (flexible instance types in the launch template / Karpenter NodePool), and shed non-critical load.
3. **Data tier:** confirm RDS Multi-AZ failover completed (or trigger it), promote replicas where needed, and check that apps reconnected (DNS TTL, connection pools).
4. Communicate and watch the SLOs, then plan the move back.

**Prevent:** test it. AWS FIS has an **AZ power interruption** scenario; run it in staging and then in prod during a game day. Run zonal shift drills regularly, and audit each component with "what's the AZ story for this?"

---

### 34. RDS is at 100% CPU. How do you troubleshoot without hurting production?
All of the diagnosis is read-only.

1. **What changed?** Recent deploy, new query, traffic spike, batch job, index dropped, stats out of date, an upgrade, parameter change?
2. **Performance Insights:** *DB load* by **top SQL** and **wait events**. One query consuming most of the load is the usual finding. Also check `DatabaseConnections`, `ReadIOPS`, `ReplicaLag`, and `CPUCreditBalance` (on `t` classes, running out of credits *looks* like a CPU problem).
3. **Inside the DB:**
   - PostgreSQL: `pg_stat_activity` (what's running now, how long), `pg_stat_statements` (top by `total_exec_time`), `EXPLAIN (ANALYZE, BUFFERS)` on a replica for the suspect query, `pg_stat_user_tables` (seq scans, dead tuples, last autovacuum).
   - MySQL: `SHOW FULL PROCESSLIST`, `performance_schema` digests, slow query log.
4. **Typical causes:** missing index → full scans; plan regression after a stats change; N+1 queries from a new code path; a connection storm (each new connection costs CPU); a runaway report on the primary; lock contention with spinning retries.

**Mitigate safely, least risky first:**
- Kill the runaway query (`pg_cancel_backend`, then `pg_terminate_backend` if needed) if it's clearly the cause.
- Roll back or feature-flag off the code that introduced the query.
- Move reads/reports to a **read replica**; put **RDS Proxy** in front if connection churn is the problem.
- Add the missing index **online** (`CREATE INDEX CONCURRENTLY` in PostgreSQL; online DDL in MySQL) and `ANALYZE` the table.
- Cache hot reads in the app (Redis).
- **Scale up the instance class** as a last resort: with Multi-AZ it's a failover with a brief interruption (tens of seconds), so do it at low traffic if possible. Aurora: add a reader, or fail over to a larger reader.

Afterwards: alerts on DB load per vCPU, a query review step in CI, and slow-query budgets.

---

### 35. The app works with 5 replicas but fails at 50. How do you find the bottleneck?
Scaling the stateless tier only moves the load to whatever is **shared**. Go through the shared resources:

| Shared resource | Symptom at 50 replicas |
|---|---|
| **Database connections** | 50 Pods × pool of 20 = 1,000 connections > `max_connections`; "too many connections", latency up. Fix: smaller pools, PgBouncer/RDS Proxy |
| Downstream rate limits | 429s from a third-party API or an internal service that didn't scale |
| Cache hot key / Redis single thread | Redis CPU at 100% on one shard |
| Locks / leader election / cron | Every replica runs the same scheduled job or fights for the same row lock |
| Startup thundering herd | 45 new Pods all warm caches, fetch config or run migrations at the same moment |
| **Subnet IPs / ENIs** (EKS VPC CNI) | New Pods stuck in ContainerCreating ([33 Q53](./33-platform-engineering-deep-dive-qna.md)) |
| **NAT Gateway** | Port exhaustion: one NAT GW supports about 55k simultaneous connections per unique destination (`ErrorPortAllocation` metric) |
| CoreDNS | DNS query volume grows with replicas; timeouts. Fix: NodeLocal DNSCache, more CoreDNS replicas |
| Kafka partitions | More consumers than partitions → the extra consumers sit idle |
| Node capacity / quotas | Pods Pending; EC2 vCPU service quota reached |
| License or connection limits on any appliance | Hard caps |

**Method:** load-test with stepwise replica counts and watch where saturation appears (USE: utilisation, saturation, errors per resource). Traces show which span grows. Find the first resource that saturates, fix it, and repeat, because there's always a next one.

---

### 36. CPU and memory are normal, but latency is up 10x. What do you check?
Low CPU with high latency means requests are **waiting**, not working. Find what they wait on:

1. **Traces first:** which span grew? That points straight to the dependency or the code path.
2. **Downstream dependencies:** database (slow queries, **lock waits**, connection pool wait time), cache misses (cache flushed or evicting → every request hits the DB), third-party APIs, another microservice.
3. **Pools and queues inside the app:** DB connection pool, HTTP client pool, thread/worker pool saturated: requests queue while CPU idles. Check pool "wait time" metrics.
4. **CPU throttling:** average CPU looks low, but the container hits its CFS **limit** in bursts (`container_cpu_cfs_throttled_periods_total`) ([43 Q16](./43-k8s-health-checks-mid-level-sre-qna.md)).
5. **GC pauses:** long stop-the-world pauses in the JVM/.NET/Go; the GC logs and pause-time metrics show it.
6. **Network:** retransmits, packet loss, cross-AZ or cross-region calls added by a config change, DNS lookups slow or failing over to a secondary resolver, TLS handshakes per request (no keep-alive).
7. **Disk I/O wait:** `iowait`, `await` in `iostat`, EBS burst credits exhausted, a log volume full.
8. **Rate limiting / retries:** a dependency is returning 429/503 and the client retries with backoff, which shows up as latency.
9. **Traffic mix:** a new client sending heavier requests; one tenant dominating.

Compare p50 vs p99: if only p99 is up, it's a subset (one Pod, one shard, one AZ, GC). If p50 is up too, it's a shared dependency. See also [35 Q14](./35-observability-rca-scripting-go-qna.md).

---

### 37. How would you design a highly available CI/CD platform?
**Goal:** a CI outage should never stop you from deploying a fix or rolling back production.

1. **Control plane:**
   - SaaS (GitHub Actions, GitLab.com) removes most of the HA work; still plan for their outages.
   - Self-hosted Jenkins: the controller is a single point of failure by design. Keep it stateless as far as possible: **JCasC** for config, jobs as code, plugins pinned, `JENKINS_HOME` on durable storage (EFS or EBS with snapshots), a standby controller that can be started from backup in minutes ([33 Q21](./33-platform-engineering-deep-dive-qna.md)). GitLab self-managed has a reference HA architecture.
2. **Runners/agents:** ephemeral, autoscaled, in multiple AZs (Actions Runner Controller or Jenkins Kubernetes agents on EKS with Karpenter; spread across AZs). No snowflake build machines.
3. **Artifacts and dependencies:** container registry with replication (ECR cross-region replication), artifact repository (Artifactory/Nexus/CodeArtifact) in HA mode, and **dependency proxies/caches** so a public registry outage (Docker Hub, npm) doesn't stop builds.
4. **Decouple deploy from CI:** GitOps (Argo CD in each cluster) pulls the desired state from Git, so if CI is down you can still deploy or roll back by changing Git. Keep a documented break-glass deploy path.
5. **Secrets and identity:** OIDC to clouds; the secrets store in HA.
6. **Observability:** queue time, build duration, success rate, runner capacity; alert when queue time grows.
7. **DR:** back up configuration and pipeline definitions (they're in Git anyway); rebuild-from-scratch drills.

---

### 38. What happens internally when a process exceeds its file descriptor limit?
Every open file, socket, pipe, and epoll instance uses a file descriptor. When a process reaches its `RLIMIT_NOFILE` soft limit, any call that would create a new descriptor (`open`, `socket`, `accept`, `pipe`, `dup`) **fails with `EMFILE`** ("Too many open files"). If the *system-wide* limit (`fs.file-max`) is hit, the error is `ENFILE`.

**Effects in a server:**
- Existing connections keep working, but **new connections fail**. `accept()` returns EMFILE, so connections pile up in the kernel's listen backlog until it's full, then clients see timeouts or resets.
- Some event loops spin at 100% CPU because the listening socket stays "readable" but `accept` keeps failing.
- The process often can't open log files, config files, or DNS sockets either, so the logs may be missing exactly when you need them.
- Typical root cause: a **leak** (sockets or files never closed, connections not returned to a pool) or a real need (a busy proxy) with the default limit of 1024.

**Diagnose:**
```bash
cat /proc/<pid>/limits | grep "open files"
ls /proc/<pid>/fd | wc -l           # current count; watch it grow over time = leak
lsof -p <pid> | awk '{print $5}' | sort | uniq -c | sort -rn   # what kind: IPv4, REG, FIFO...
ss -tanp | grep <pid> | awk '{print $1}' | sort | uniq -c        # e.g. thousands of CLOSE_WAIT = app not closing sockets
cat /proc/sys/fs/file-nr            # system-wide usage
```
**Fix:** close the leak (thousands of `CLOSE_WAIT` sockets means the app never closes connections the peer closed). Raise limits properly: `LimitNOFILE=65536` in the systemd unit (`ulimit` in a shell doesn't apply to services), `/etc/security/limits.conf` for login sessions, and the container runtime's default ulimits for containers. Alert on fd usage as a percentage of the limit. See [01 Q61–Q62](./01-linux-and-scripting-qna.md) for limits.

---

### 39. How do you debug disk latency when IOPS metrics look normal?
IOPS tells you how many operations, not how long each one waits. Latency can be high at normal IOPS:

1. **Measure latency directly:** `iostat -xz 1`: `r_await`/`w_await` (ms per I/O), `aqu-sz` (queue depth), `%util`. `biolatency` (bcc/bpftrace) gives a latency histogram, and `biotop` shows which process.
2. **Throughput limit, not IOPS limit:** large I/O sizes hit the **MB/s** cap first. A gp3 volume at its default 125 MB/s with 1 MB writes saturates at only 125 IOPS.
3. **Instance-level EBS limits:** the *instance type* has its own EBS bandwidth and IOPS caps (and burst credits on smaller instances). The volume looks fine while the instance is throttled. Check `EBSIOBalance%` and `EBSByteBalance%`.
4. **Burst credits:** gp2 `BurstBalance` at 0 drops the volume to its baseline.
5. **Freshly restored volume from a snapshot:** blocks are lazily loaded from S3 on first read, so first reads are slow. Use Fast Snapshot Restore or pre-warm with `fio`/`dd`.
6. **Queue depth too low or too high:** a single-threaded sync writer (`fsync` after every write) is latency-bound; too many concurrent writers create queueing.
7. **Filesystem and kernel:** journaling, `fsync`-heavy workloads (databases, write-ahead logs), dirty page writeback storms (`vmstat`'s `bo` spikes; `dirty_ratio` tuning), a full or fragmented filesystem, swap activity.
8. **Noisy neighbour on the same volume/host:** another process (log shipping, backup, compaction) — use `iotop`/`pidstat -d`.
9. **Network storage:** EFS/NFS latency is network latency plus server time; check the throughput mode and burst credits there.

---

### 40. A service works in one AZ but not another. How do you isolate the issue?
Compare everything that's **per AZ** or per subnet, since security groups and most other settings are shared:

1. **Confirm it's the AZ:** run the same request from an instance or Pod in each AZ; check LB target health per AZ.
2. **Route tables:** each private subnet has its own route table. A missing or wrong route to the NAT Gateway or TGW (or a route pointing at a NAT GW that was deleted, so the route is a **blackhole**) affects only that AZ.
3. **NACLs:** associated per subnet. A different NACL on one subnet is a classic cause.
4. **Per-AZ resources:** NAT Gateway in that AZ, VPC interface endpoint ENIs (is there one in that AZ's subnet?), the DB replica or cache node that clients in that AZ prefer, an LB node in that AZ with cross-zone LB off and no healthy targets there.
5. **Instances themselves:** different launch template version, AMI, or configuration on the instances in that AZ (partial rollout), instance type only available in some AZs.
6. **Subnet IP exhaustion** in that AZ: new tasks or Pods can't start there.
7. **Dependency placement:** a downstream service whose endpoints exist only in some AZs with topology-aware routing enabled.
8. **The AZ itself is degraded:** AWS Health Dashboard; the same instance types in other accounts.

Tools: **Reachability Analyzer** (tells you exactly which route/NACL/SG blocks a path), **VPC Flow Logs** (REJECT records), `traceroute`/`mtr` from both AZs, and comparing `aws ec2 describe-route-tables` output for the two subnets.

---

### 41. A TCP connection is established, but requests hang. What could be wrong?
The handshake completing only proves the **kernel** accepted the connection. Many things can still stall afterwards:

| Cause | How to recognise it |
|---|---|
| **App not reading**: worker or thread pool exhausted, deadlock, blocked event loop | The server's `Recv-Q` on that socket grows (`ss -tn`); `jstack`/`py-spy dump` show all threads blocked |
| Server waiting on its own dependency (DB, downstream API) without a timeout | Thread dumps show threads waiting on I/O; traces show the long span |
| **MTU / PMTUD black hole** | Handshake and small requests work, large requests/responses hang. Common across VPN, tunnel, TGW or overlay networks when ICMP "fragmentation needed" is blocked. Test with `ping -M do -s 1472` and lower sizes |
| Firewall / NAT / LB idle timeout dropped the flow state | Works for new connections, hangs on reused keep-alive connections after idle. The middlebox silently drops packets |
| TLS handshake stalling | `openssl s_client -connect host:443 -servername host` hangs: wrong SNI, a TLS inspection proxy, cert chain fetches |
| Protocol mismatch | Client speaks HTTP to a TLS port (or HTTP/2 to an HTTP/1 server); both wait for the other |
| Request body not fully sent | Wrong `Content-Length`; the server waits for bytes that never come |
| Asymmetric routing | Return packets go through a different firewall that drops them |

**Tools:** `curl -v -w '%{time_connect} %{time_appconnect} %{time_starttransfer}\n'` to see *which phase* hangs; `ss -tni` on both sides (Recv-Q, Send-Q, retransmits); `tcpdump` on both ends (are packets leaving? arriving? retransmitted?); `strace -p` on the server to see if it ever calls `read`.

---

### 42. What's the difference between a connection timeout and a read timeout, and how do they affect retries?
- **Connection timeout:** the maximum time to *establish* the connection (TCP handshake, often plus TLS). If it fires, the server **never received the request**.
- **Read (socket/response) timeout:** the maximum time to wait for response data *after* the request was sent (often per read, sometimes for the whole response). If it fires, the server **may have received and even processed** the request.

**Retry implications:**
| | Connect timeout | Read timeout |
|---|---|---|
| Safe to retry? | Yes, for any request: nothing was sent | Only if the operation is **idempotent** (GET, PUT with full state, or a POST carrying an **idempotency key**). Otherwise you risk double charges or duplicate orders |
| Typical value | Short (100 ms–2 s within a region): a healthy host accepts quickly | Based on the dependency's p99 latency plus headroom, and less than the caller's own timeout |
| Retry where? | Preferably to a **different** host/endpoint | Carefully, with backoff and jitter |

**Design rules:**
- Always set both. Many HTTP clients default to *no* read timeout, so a hung dependency hangs your threads forever.
- Use an **overall deadline** per request and propagate it (gRPC deadlines), so retries don't exceed what the user is waiting for. Timeouts should shrink as you go deeper into the call chain.
- Limit retries with a **retry budget** (e.g. retries ≤ 10% of requests) and exponential backoff with jitter ([41 Q07](./41-linux-programming-dsa-gap-fill-qna.md)). Otherwise, retries multiply load on an already struggling dependency (retry storms, [39 FT-7](./39-ansible-aws-fintech-production-scenarios-qna.md)).
- Retry at **one layer** only: if the client, the mesh and the SDK each retry 3 times, one failure becomes 27 attempts.

---

### 43. How do you debug DNS issues that behave differently across regions?
DNS answers legitimately differ by *who asks and from where*, so first decide whether the difference is intended.

1. **Reproduce from each region** with the exact resolver the app uses:
   ```bash
   dig api.example.com                       # the VPC resolver (169.254.169.253 / VPC+2)
   dig @8.8.8.8 api.example.com              # public view
   dig +trace api.example.com                # delegation path
   dig api.example.com +short; dig SOA example.com
   ```
   Compare the answers, TTLs and `status` (NXDOMAIN vs SERVFAIL vs NOERROR).
2. **Routing policies working as designed:** latency-based, geolocation, geoproximity, or failover records return different targets per region. A **failing health check** in one region can switch that region's answers.
3. **Private hosted zones:** a PHZ is only visible to the VPCs **associated** with it. A VPC in region B that isn't associated gets the public answer or NXDOMAIN. Split-horizon (same name in public and private zones) makes this confusing.
4. **Route 53 Resolver rules:** forwarding rules (to on-prem DNS or another VPC) are regional and shared per VPC via RAM. A rule missing in one region sends queries to the wrong place.
5. **Caching and TTLs:** a recent change hasn't expired in one region's caches; **negative caching** of an NXDOMAIN from before the record existed (governed by the SOA minimum TTL).
6. **Kubernetes:** CoreDNS config, stub domains, `ndots`/search domains can differ per cluster.
7. **Client-side:** JVM DNS caching (`networkaddress.cache.ttl`), app-level caches, and `/etc/hosts` differences in the image.
8. **EDNS client subnet / CDN steering:** CDNs answer based on the resolver's location.

**Visibility:** turn on **Route 53 Resolver query logging** in each VPC to see exactly what was asked and answered, and check health check status per region.

---

### 44. Why does HPA scale too late during traffic spikes, and how do you fix it?
**Where the delay comes from** (they add up):
1. **Metrics lag:** metrics-server scrapes every ~15 s, and the HPA evaluates every 15 s (default). CPU averages lag real load.
2. **Default behaviour:** without tuning, scale-up is rate-limited and the algorithm reacts to the *current* average, which a sharp spike has only just started to move.
3. **Pod startup:** image pull, app initialisation, JVM warm-up, readiness probe delay. A new Pod can take 30–120 s to take traffic.
4. **Node provisioning:** if there's no spare capacity, Cluster Autoscaler or Karpenter must launch nodes (roughly 45–120 s or more), *then* Pods start.
5. **The metric itself:** CPU is a lagging indicator; by the time it's high, latency is already bad.

**Fixes:**
- **Lower the target** (e.g. 50–60% CPU instead of 80%) to keep headroom for the time it takes to scale.
- **Aggressive scale-up behaviour:** `stabilizationWindowSeconds: 0`, allow +100% or a large Pod count every 15 s; keep scale-down slow ([Q31](#31-hpa-can-scale-on-cpu-and-memory-is-there-any-other-parameter-you-can-set)).
- **Scale on leading indicators:** RPS per Pod, in-flight requests, queue depth (KEDA), rather than CPU.
- **Faster Pods:** smaller images, pre-pulled or cached images, lazy initialisation, a startup probe instead of a long `initialDelaySeconds`.
- **Faster or pre-provisioned nodes:** Karpenter (faster than ASG-based Cluster Autoscaler), and **overprovisioning**: low-priority "pause" Pods that reserve spare capacity and are preempted instantly when real Pods need room.
- **Predictable peaks:** scheduled scaling (KEDA cron scaler, or a CronJob raising `minReplicas`) before the event. For known spikes, don't rely on reactive autoscaling at all ([47 TR-1](./47-retail-trading-policy-finops-rounds-qna.md)).
- Protect the service while it scales: rate limiting and load shedding so it degrades instead of collapsing.

---

### 45. How do you decide between rollback and hotfix during peak traffic?
**Default to rollback** when the deploy is the likely cause. It's a known-good state, the path is tested, and it takes minutes. During peak, the goal is restoring service, not elegance.

**Choose a hotfix (roll forward) only when:**
- Rollback is impossible or riskier: the release ran an irreversible migration, wrote data in a new format the old version can't read, or changed an external contract (partners already depend on it).
- The cause is understood with high confidence, the fix is **small** (a one-line config or code change), and the pipeline can ship it quickly *with* its normal tests.
- The issue isn't caused by the deploy at all (a dependency, traffic pattern, data issue), so rolling back wouldn't help.

**Prefer a third option when you have it:** turn off the **feature flag** for the new code path. It's instant and leaves the rest of the release in place.

**Decision rules to agree on before the event:** "if error rate or latency SLO breaches within X minutes of a deploy, roll back first and investigate later"; the incident commander decides; no "let's just try one more fix" loops. Time-box it: if a hotfix isn't out in 15 minutes, roll back. Afterwards, the postmortem asks why the problem wasn't caught by canary analysis.

---

### 46. How do you design CI/CD pipelines for multi-region deployments?
1. **Build once.** One artifact (image digest), signed, **replicated** to every region's registry (ECR replication) so deploys don't depend on a cross-region pull.
2. **Deploy in waves, never everywhere at once.** For example: staging → one canary region (lowest traffic) → bake time with automated health checks → remaining regions in batches. Each wave has a **gate** based on SLO metrics (error rate, latency) of *that* region.
3. **Per-region configuration as code:** region-specific overlays (Kustomize/Helm values per region, Terraform per-region workspaces or stacks), so the only differences are explicit ones.
4. **GitOps fits naturally:** Argo CD ApplicationSets with a cluster generator; promotion is a Git change per region wave, and progressive rollout across clusters can be automated.
5. **Regional independence:** each region can deploy and roll back on its own; the pipeline must not have a single-region dependency (a CI system or registry only in region A is a problem when region A is down).
6. **Database changes:** global or replicated databases need **expand/contract** migrations that are compatible with both old and new code, since regions run different versions for a while.
7. **Rollback per region**, and an automatic halt of the remaining waves when one region fails.
8. **Infrastructure pipeline** separate from the application pipeline, same wave principle (one region's Terraform at a time).

---

### 47. How do you test rollback paths before an incident needs them?
A rollback that's never been exercised is a hope, not a plan.

- **Roll back in every pre-prod deploy:** the pipeline deploys N+1 to staging, runs smoke tests, rolls back to N, runs smoke tests again, then redeploys N+1. That proves the mechanism and the backward compatibility every time.
- **Compatibility tests:** run the N-1 version of the code against the new schema (expand/contract migrations, [30 Q14](./30-azure-production-scenarios-qna.md)); check that the old version can read data written by the new one (serialisation formats, enum values, cache entries).
- **Automated canary aborts:** let Argo Rollouts/Flagger actually abort a deliberately bad canary in staging, and in prod via synthetic bad releases occasionally.
- **Keep the artifacts:** previous images must still exist (watch registry lifecycle policies and immutable tags) and previous Helm revisions or task definition revisions must be retained.
- **Feature flag kill switches:** test that turning a flag off works and is fast.
- **Game days:** time a manual rollback of a real service end to end, including who has access and where the runbook is. Measure it so you know your real MTTR.
- **Infrastructure:** for Terraform, practise re-applying the previous version of a module in a sandbox; for databases, practise point-in-time restore.

---

### 48. A Terraform plan looks safe but causes an outage. How?
The plan shows *what Terraform will change*, not *what that change does* to a running system. Common ways it bites:

| Trap | Example |
|---|---|
| "Update in-place" that's actually disruptive | Changing an RDS instance class or parameter with `apply_immediately = true` triggers a reboot or failover; changing an ASG launch template with instance refresh replaces all instances; EKS node group version update drains nodes |
| Replace without `create_before_destroy` | The resource is destroyed first, then created: a gap in service (and with names that must be unique, the create can fail, leaving nothing) |
| Security group rule churn | Mixing inline `ingress` blocks with separate `aws_security_group_rule` resources makes Terraform remove and re-add rules, briefly blocking traffic |
| `(known after apply)` values | An innocent-looking change produces a new ID that forces replacement of dependent resources during apply |
| Effects outside the diff | Changing a NACL, route table or IAM policy affects everything using it, not only what's in the plan |
| Stale plan applied later | The world changed between plan and apply |
| `-target` applies | Partial applies leave dependents inconsistent |
| Provider behaviour | Provider upgrades changing defaults or API behaviour; eventual consistency (IAM propagation delays) |
| Ordering with no explicit dependency | Two resources updated in parallel that must be sequenced |

**Prevent it:** read plans with "what does this do to traffic?" in mind, not just the diff; policy checks that flag replacements and deletions of critical resources (OPA/Conftest on `terraform show -json`); `prevent_destroy` and `create_before_destroy` where it matters; separate states for critical resources; apply in non-prod first with the **same** change; and apply the saved plan file (`terraform apply plan.out`) from CI. Maintenance windows for disruptive changes.

---

### 49. Drift is detected in production. Roll back or adopt: how do you decide?
First find out **who changed it and why** (CloudTrail, the change ticket, the incident channel). Then:

| Situation | Decision |
|---|---|
| A deliberate fix made during an incident (e.g. someone scaled up, opened a port to restore service) and it's correct | **Adopt:** update the Terraform code to match, plan shows no changes, review it like any PR. Reverting it could re-break production |
| An accidental or unauthorised change | **Roll back** by applying the code, after checking nothing now depends on the change |
| A security-relevant change (public S3 bucket, open security group, broader IAM) | **Revert immediately** and treat it as a security incident |
| A value legitimately managed elsewhere (ASG desired count by autoscaling, ECS task definition revision by CI, tags added by a cost tool) | Not real drift: add `lifecycle { ignore_changes = [...] }` so Terraform stops fighting |
| Unclear | Don't apply blindly; check with the owner, and look at what a revert would do to live traffic |

Then fix the **process**: why was a console change possible or necessary? Tighten IAM (read-only console in prod, break-glass role with alerting), add scheduled drift detection (`terraform plan -detailed-exitcode` in CI, alerts on exit code 2), and make the IaC path fast enough that nobody needs the console.

---

### 50. How do you refactor Terraform modules used by multiple teams safely?
1. **Version the module.** It lives in its own repo or a registry with **semantic version tags**. Consumers pin a version (`?ref=v3.2.0` or `version = "~> 3.2"`), so your change reaches nobody until they upgrade.
2. **Keep changes backward compatible in minor versions:** new variables have defaults; outputs aren't removed; resource addresses don't change. Breaking changes go in a major version with an upgrade guide.
3. **Use `moved` blocks** inside the module for renames and restructures (`moved { from = aws_instance.this to = aws_instance.main }`). Consumers' state is updated on apply without destroying anything ([33 Q2](./33-platform-engineering-deep-dive-qna.md)).
4. **Deprecate before removing:** keep the old variable working, emit a `check`/validation warning, and remove it in the next major version.
5. **Test the module:** `terraform test` or Terratest against real example configurations; `tflint`, `checkov`.
6. **Prove "no changes" for consumers:** CI runs `terraform plan` for representative (or all) consumer stacks against the new version and fails if the plan shows any change, especially replacements.
7. **Roll out gradually:** non-prod consumers first, then prod; a changelog and a channel to announce releases; tooling (Renovate/Dependabot) to open upgrade PRs in consumer repos.

---

### 51. How do you design systems for partial cloud failures?
Clouds rarely fail completely. They **degrade**: one AZ is slow, one API has elevated errors, a control plane is down while the data plane runs. Design for that "gray" world:

- **Timeouts, retries with budgets, circuit breakers and bulkheads** on every dependency, so a slow dependency degrades one feature instead of exhausting all threads ([Q42](#42-whats-the-difference-between-a-connection-timeout-and-a-read-timeout-and-how-do-they-affect-retries), [13 Q15](./13-sre-incident-loadbalancing-servicemesh-qna.md)).
- **Graceful degradation:** define what the product does without each soft dependency (cached prices, recommendations hidden, queue writes for later).
- **Static stability:** the system keeps running *without* making changes during the failure. Pre-provisioned capacity in every AZ rather than depending on launching instances, and not depending on control-plane APIs (EC2 launch, IAM changes, DNS updates) for recovery.
- **Health checks that detect gray failure:** deep checks that test the real path, outlier detection that ejects slow hosts, and evacuating an AZ on *partial* degradation (zonal shift) rather than waiting for hard failure.
- **Cell-based architecture** to limit any single failure to a fraction of customers ([42 Q09](./42-system-design-staff-sre-qna.md)).
- **Load shedding and admission control** to protect the core when capacity drops.
- **Avoid hidden global dependencies:** a single-region IAM/STS endpoint, a global config service, a third-party SaaS on the critical path.
- **Test it:** inject latency and errors (AWS FIS, Chaos Mesh), not just kill instances. Brownouts reveal far more than outages.

---

### 52. How do you balance resilience against cost, and when is multi-region unnecessary?
**Balance by tying resilience to the cost of downtime, per service:**
1. Classify services into tiers by business impact (revenue per minute, regulatory exposure, user trust).
2. Give each tier an SLO and RTO/RPO, and a matching pattern: tier 1 multi-AZ with N+1 and maybe multi-region; tier 3 single-AZ or backup-and-restore.
3. Compare: (expected outage minutes avoided × cost per minute) vs the yearly cost of the extra architecture *and* its operational complexity. Complexity is a cost too, and it causes outages of its own.
4. Get cheaper resilience first: multi-AZ (small premium), good backups with tested restores, autoscaling, and fast deploy and rollback. These cover most real incidents.

**Multi-region is usually unnecessary when:**
- The SLO is 99.9–99.95%, which a well-built multi-AZ deployment can meet (regional outages that take down every AZ are rare).
- Downtime is tolerable for internal tools, batch, and analytics.
- There's no regulatory or contractual requirement for regional DR.
- The data model needs strong consistency, so multi-region active-active would mean a major redesign (and active-passive still needs failover drills).
- The team can't operate it: an untested multi-region setup gives false confidence and doubles the operational surface.
- Users are all in one geography, so there's no latency reason either.

A middle ground for most companies: **multi-AZ in one region, plus backups/snapshots and IaC to restore into a second region** (backup-and-restore or pilot light), with an RTO of hours, tested yearly ([07 Q28](./07-aws-cloud-qna.md)).

---

*Part of the [Interview Questions](./README.md) hub. See [`../Index.md`](../Index.md) for the full repository index.*
