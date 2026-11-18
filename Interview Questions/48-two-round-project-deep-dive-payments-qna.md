# Two-Round Project Deep Dive, DevSecOps Tooling & Payment Deployments — Interview Questions & Answers

> Part of the [Interview Questions](./README.md) hub. This file collects one more real question list: a two-round technical deep dive (project, VPC, CI/CD, Kubernetes, Terraform, Ansible), a short Docker/EKS/DevSecOps screening set, a broad Linux → Kubernetes → CI/CD → Terraform → monitoring → security set, an AWS rapid round, and a payments-company round on deploying safely. Most of the list is already answered elsewhere in this hub, so the table below points to those answers. The new answers below cover what was missing: the "in your project" questions, the scripts you're asked to write, TFLint and Checkov, and the payments-specific deployment questions.

**How to answer "in your project" questions:** describe a real setup with real numbers (how many services, environments, AZs, clusters), say *why* it was built that way, and name one thing you would change. The answers below give a realistic example setup you can adapt to your own; don't recite them as if they were yours.

## Already answered elsewhere

### Round 1 & 2 — technical deep dive
| Question | Where |
|---|---|
| Your day-to-day activities as a DevOps engineer | [37 D-1](./37-devops-fundamentals-screening-round-qna.md) |
| What is a NAT gateway? | [36 Q12–Q13](./36-aws-networking-deep-dive-qna.md), [07 Q18](./07-aws-cloud-qna.md) |
| What is a Pod Disruption Budget (PDB)? | [20 Q4](./20-devops-roadmap-gap-fill-qna.md) |
| Write a shell script for the factorial of a number | [39 LX-5](./39-ansible-aws-fintech-production-scenarios-qna.md) |
| What is a multi-stage Docker build? | [03 Q17–Q20](./03-docker-qna.md) |
| What are manifest files? | [39 K8-1](./39-ansible-aws-fintech-production-scenarios-qna.md) |
| What is Ansible Vault? | [09 Q16](./09-ansible-and-config-management-qna.md), [39 AN-18](./39-ansible-aws-fintech-production-scenarios-qna.md) |
| How do you make a K8s cluster highly available? | [39 K8-2](./39-ansible-aws-fintech-production-scenarios-qna.md), [27 Q12](./27-cloud-architecture-scenarios-qna.md) |
| How many objects can an S3 bucket store? | [39 S3-2](./39-ansible-aws-fintech-production-scenarios-qna.md) (unlimited; 5 TB max per object) |
| What are IAM roles and policies? | [31 Q14](./31-core-devops-scenarios-gap-fill-qna.md) |
| What are artifacts? | [05 Q4, Q21](./05-cicd-jenkins-github-actions-qna.md) |
| What are "SATS and DATS"? (SAST and DAST) | [12 Q8, Q11](./12-security-devsecops-qna.md) |
| What are Ansible roles? | [39 AN-16–AN-17](./39-ansible-aws-fintech-production-scenarios-qna.md) |

### Docker / EKS / DevSecOps screening set
| Question | Where |
|---|---|
| Multi-stage Dockerfile, and why | [03 Q17–Q20](./03-docker-qna.md) |
| Types of Docker volumes (named, anonymous, bind mount, tmpfs) | [03 Q10–Q11, Q29](./03-docker-qna.md) |
| Types of Docker networks (bridge, host, none, overlay, macvlan) | [03 Q24](./03-docker-qna.md) |
| Probes in Kubernetes | [04 Q15](./04-kubernetes-qna.md), [43 Q09](./43-k8s-health-checks-mid-level-sre-qna.md) |
| IRSA (IAM Roles for Service Accounts) | [33 Q52](./33-platform-engineering-deep-dive-qna.md) (IRSA vs EKS Pod Identity) |
| Taints and tolerations | [04 Q31](./04-kubernetes-qna.md) |
| Terraform drift | [06 Q20](./06-terraform-and-iac-qna.md), [28 Q14](./28-production-scenarios-rapid-round-qna.md) |

### Linux & networking
| Question | Where |
|---|---|
| Request flow from a browser to a Kubernetes pod | [31 Q01](./31-core-devops-scenarios-gap-fill-qna.md) |
| TCP vs UDP, and where you've used each | [08 Q2](./08-networking-and-security-fundamentals-qna.md) (TCP: HTTP/S, SSH, DB connections; UDP: DNS, syslog, StatsD, VoIP media) |
| How DNS resolution works internally | [23 Q14](./23-how-it-works-internals-qna.md), [01 Q68](./01-linux-and-scripting-qna.md) |
| Debugging high CPU, memory or disk on Linux | [28 Q01](./28-production-scenarios-rapid-round-qna.md) |
| Load balancer vs reverse proxy vs Ingress | [08 Q16](./08-networking-and-security-fundamentals-qna.md), [04 Q24–Q25](./04-kubernetes-qna.md) |

### Docker & Kubernetes
| Question | Where |
|---|---|
| What happens internally on `docker run` | [23 Q6](./23-how-it-works-internals-qna.md) |
| CMD vs ENTRYPOINT | [03 Q5](./03-docker-qna.md) |
| Pod stuck in CrashLoopBackOff | [04 Q37](./04-kubernetes-qna.md) |
| Deployment vs StatefulSet vs DaemonSet vs Job | [04 Q18–Q20](./04-kubernetes-qna.md) |
| Readiness vs liveness probe | [04 Q15](./04-kubernetes-qna.md), [23 Q4](./23-how-it-works-internals-qna.md) |
| Pods are Running but users get 503s | [13 Q24](./13-sre-incident-loadbalancing-servicemesh-qna.md), [44 Q02](./44-senior-platform-design-scenarios-qna.md), [40 Q03](./40-aws-eks-linux-troubleshooting-scenarios-qna.md) |
| Kubernetes service discovery | [23 Q3](./23-how-it-works-internals-qna.md) |
| ConfigMaps and Secrets across environments | [04 Q9](./04-kubernetes-qna.md), [20 Q11](./20-devops-roadmap-gap-fill-qna.md); per-environment layout in [G-11](#g-11-explain-your-terraform-module-structure-for-dev-staging-and-prod) |

### CI/CD
| Question | Where |
|---|---|
| Your pipeline from commit to production | [23 Q10](./23-how-it-works-internals-qna.md), [G-3](#g-3-how-is-cicd-set-up-in-your-project-which-security-tools-are-integrated-and-how-do-you-manage-them) below |
| Zero-downtime deployments | [28 Q10](./28-production-scenarios-rapid-round-qna.md) |
| Optimising a 25-minute pipeline | [05 Q24](./05-cicd-jenkins-github-actions-qna.md) (same answer as the 40-minute version) |
| Rollback if a deployment fails | [05 Q31](./05-cicd-jenkins-github-actions-qna.md), [30 Q12](./30-azure-production-scenarios-qna.md) |
| Secrets in CI/CD pipelines | [28 Q18](./28-production-scenarios-rapid-round-qna.md) |

### Terraform & cloud
| Question | Where |
|---|---|
| How state locking works | [23 Q9](./23-how-it-works-internals-qna.md), [33 Q6](./33-platform-engineering-deep-dive-qna.md) (S3 native lockfile vs DynamoDB) |
| count vs for_each | [06 Q18](./06-terraform-and-iac-qna.md) |
| Migrating state without recreating resources | [39 TF-2](./39-ansible-aws-fintech-production-scenarios-qna.md) |
| Drift, and how to detect it | [06 Q20](./06-terraform-and-iac-qna.md), [28 Q14](./28-production-scenarios-rapid-round-qna.md) |
| IAM roles vs IAM policies | [31 Q14](./31-core-devops-scenarios-gap-fill-qna.md) |
| VPC, subnets, NAT gateway, internet gateway | [24 Q11](./24-aws-deep-dive-qna.md) |

### Monitoring, troubleshooting, security & production
| Question | Where |
|---|---|
| Logs vs metrics vs traces | [23 Q18](./23-how-it-works-internals-qna.md), [28 Q16](./28-production-scenarios-rapid-round-qna.md) |
| Investigating a sudden latency spike | [28 Q15](./28-production-scenarios-rapid-round-qna.md), [38 R-4](./38-vpc-terraform-grafana-linux-scenarios-qna.md) |
| Monitoring and alerting strategy | [11 Q23](./11-monitoring-logging-observability-qna.md), [G-5](#g-5-which-monitoring-tools-are-set-up-did-you-set-alerts-and-what-pod-errors-have-you-faced) below |
| Securing container images before deployment | [12 Q14](./12-security-devsecops-qna.md), [28 Q19](./28-production-scenarios-rapid-round-qna.md) |
| RBAC in Kubernetes | [04 Q33](./04-kubernetes-qna.md) |
| Secrets in production | [24 Q32](./24-aws-deep-dive-qna.md), [20 Q24](./20-devops-roadmap-gap-fill-qna.md) |
| Disaster recovery strategy | [07 Q28](./07-aws-cloud-qna.md), [20 Q21](./20-devops-roadmap-gap-fill-qna.md) |

### AWS rapid round (the list came with short answers; full ones are here)
| Question | Where |
|---|---|
| Core components of a VPC | [24 Q11](./24-aws-deep-dive-qna.md), [38 V-1](./38-vpc-terraform-grafana-linux-scenarios-qna.md) |
| Security group vs NACL | [07 Q8](./07-aws-cloud-qna.md), [36 Q19](./36-aws-networking-deep-dive-qna.md) |
| Designing a highly available setup on AWS | [28 Q12](./28-production-scenarios-rapid-round-qna.md), [23 Q32](./23-cloud-fundamentals-cross-cloud-qna.md) |
| ALB vs NLB | [07 Q12, Q35](./07-aws-cloud-qna.md), [36 Q38](./36-aws-networking-deep-dive-qna.md) |
| EC2 accessing S3 without access keys (instance profile + IMDS) | [28 Q12](./28-production-scenarios-rapid-round-qna.md), [07](./07-aws-cloud-qna.md) |
| Why Terraform needs state locking | [06 Q12–Q13](./06-terraform-and-iac-qna.md) |
| Managing dev, staging and prod in Terraform | [G-11](#g-11-explain-your-terraform-module-structure-for-dev-staging-and-prod) below |

### Payments round
| Question | Where |
|---|---|
| Secrets in the pipeline | [28 Q18](./28-production-scenarios-rapid-round-qna.md) |
| Why PCI-DSS matters to a DevOps engineer | [34 Q34](./34-onprem-banking-infrastructure-qna.md) |
| Scanning images for vulnerabilities | [12 Q5, Q14](./12-security-devsecops-qna.md) |
| Secret rotation | [30 Q07](./30-azure-production-scenarios-qna.md), [18 Q17](./18-practical-scripting-challenges-qna.md) (script) |
| Shift-left security | [19 Q17](./19-company-specific-and-behavioral-plus-qna.md) |
| Safe database migration | [30 Q14](./30-azure-production-scenarios-qna.md) (expand/contract) |
| Rollback strategy | [05 Q31](./05-cicd-jenkins-github-actions-qna.md), [39 CI-6](./39-ansible-aws-fintech-production-scenarios-qna.md) |
| Setting up health checks | [13 Q5](./13-sre-incident-loadbalancing-servicemesh-qna.md), [07 Q22](./07-aws-cloud-qna.md), [43](./43-k8s-health-checks-mid-level-sre-qna.md) |

---

## Table of Contents
**Part 1 — Project deep dive and scripts**

- [G-1. What are the prerequisites before upgrading a Kubernetes cluster?](#g-1-what-are-the-prerequisites-before-upgrading-a-kubernetes-cluster)
- [G-2. Tell me about the VPC structure in your project.](#g-2-tell-me-about-the-vpc-structure-in-your-project)
- [G-3. How is CI/CD set up in your project? Which security tools are integrated, and how do you manage them?](#g-3-how-is-cicd-set-up-in-your-project-which-security-tools-are-integrated-and-how-do-you-manage-them)
- [G-4. Write a rough pipeline script for a microservices architecture.](#g-4-write-a-rough-pipeline-script-for-a-microservices-architecture)
- [G-5. Which monitoring tools are set up? Did you set alerts, and what pod errors have you faced?](#g-5-which-monitoring-tools-are-set-up-did-you-set-alerts-and-what-pod-errors-have-you-faced)
- [G-6. Write a Terraform script for a production VPC.](#g-6-write-a-terraform-script-for-a-production-vpc)
- [G-7. How do you find errors in a pipeline?](#g-7-how-do-you-find-errors-in-a-pipeline)

**Part 2 — Terraform tooling**

- [G-8. What is TFLint, and why is it used?](#g-8-what-is-tflint-and-why-is-it-used)
- [G-9. What is Checkov, and how does it help?](#g-9-what-is-checkov-and-how-does-it-help)
- [G-10. How many Terraform modules have you created or used?](#g-10-how-many-terraform-modules-have-you-created-or-used)
- [G-11. Explain your Terraform module structure for dev, staging and prod.](#g-11-explain-your-terraform-module-structure-for-dev-staging-and-prod)

**Part 3 — Payments: deploying safely**

- [P-1. How do you keep a payment deployment safe?](#p-1-how-do-you-keep-a-payment-deployment-safe)
- [P-2. Blue-green or canary for a payment gateway?](#p-2-blue-green-or-canary-for-a-payment-gateway)
- [P-3. How do you deploy with zero data loss?](#p-3-how-do-you-deploy-with-zero-data-loss)
- [P-4. What is a feature flag, and why use one?](#p-4-what-is-a-feature-flag-and-why-use-one)
- [P-5. What is immutable infrastructure?](#p-5-what-is-immutable-infrastructure)
- [P-6. How do you audit who deployed what?](#p-6-how-do-you-audit-who-deployed-what)

---

## Part 1 — Project deep dive and scripts

### G-1. What are the prerequisites before upgrading a Kubernetes cluster?
Kubernetes upgrades go **one minor version at a time** (1.30 → 1.31 → 1.32), control plane first, then nodes. Before starting:

1. **Read the release notes and changelog** for each version you pass through: removed APIs, changed defaults, deprecated flags.
2. **Find deprecated or removed APIs** your manifests and Helm charts still use. Tools: `kubent` (kube-no-trouble), `pluto`, and on EKS the **Upgrade Insights** tab. Fix them *before* the upgrade, because objects using a removed API stop being served.
3. **Check version skew:** kubelets can be up to three minor versions behind the API server (two before 1.28), but never ahead. `kubectl` should be within one minor version.
4. **Check add-on compatibility:** CNI (VPC CNI, Calico, Cilium), CoreDNS, kube-proxy, CSI drivers, ingress controller, cert-manager, metrics-server, cluster-autoscaler / Karpenter, service mesh. Each has a supported Kubernetes version range.
5. **Back up:** etcd snapshot on self-managed clusters (`etcdctl snapshot save`); on managed clusters, back up resources and volumes with Velero, and keep all manifests in Git.
6. **Protect workloads during node drains:** every important Deployment has **PodDisruptionBudgets** that allow at least one disruption (a PDB with `maxUnavailable: 0` blocks the drain forever), more than one replica, readiness probes, and spare capacity so evicted pods can reschedule.
7. **Test in a lower environment first** with the same add-on versions, and run smoke tests.
8. **Plan the node strategy:** in-place rolling (cordon → drain → upgrade) or **blue-green node groups** (create a new node group on the new version, move workloads, delete the old one), which gives an easy rollback for nodes.
9. **Change window and communication:** a maintenance window, on-call ready, dashboards open, a rollback plan written down. Note that the **control plane cannot be downgraded**, which is why steps 2–7 matter.

After the upgrade: upgrade add-ons, check `kubectl get nodes` versions, pod health, error rates and latency. Fleet-scale version of this question: [04 Q47](./04-kubernetes-qna.md); an upgrade that broke CoreDNS: [39 K8-5](./39-ansible-aws-fintech-production-scenarios-qna.md).

### G-2. Tell me about the VPC structure in your project.
A typical, defensible answer for a production EKS workload:

- **One VPC per environment** (dev, staging, prod), often in **separate AWS accounts**, with **non-overlapping CIDRs** (for example prod `10.20.0.0/16`, staging `10.30.0.0/16`) so they can be peered or connected to a Transit Gateway later.
- **Three Availability Zones**, and in each AZ three subnet tiers:
  - **Public subnets** (small, e.g. `/24`): only the ALB/NLB and NAT gateways. Route `0.0.0.0/0 → Internet Gateway`.
  - **Private application subnets** (large, e.g. `/20`, because EKS gives every pod a VPC IP): EKS nodes and pods. Route `0.0.0.0/0 → NAT gateway in the same AZ`.
  - **Isolated database subnets** (`/24`): RDS, ElastiCache. No route to the internet at all.
- **One NAT gateway per AZ** in prod (one AZ failing doesn't take out egress for the others); a single NAT in dev to save cost.
- **VPC endpoints:** an S3 gateway endpoint (free) and interface endpoints for ECR, STS, CloudWatch Logs and Secrets Manager, so image pulls and AWS API calls don't go through the NAT (cheaper and more private).
- **Security groups** chained by reference: ALB SG → node SG on the app port → DB SG on 5432 only from the app SG. NACLs left at defaults or used only for coarse subnet-level deny rules.
- **Access:** no bastion with open SSH; SSM Session Manager for node access, a private EKS API endpoint (or public with an IP allow-list), and VPN or Transit Gateway to the office or other VPCs.
- **Visibility:** VPC Flow Logs to S3 or CloudWatch.

Then say what you'd improve, for example "we sized the pod subnets too small at first and hit IP exhaustion, so we added a secondary CIDR" ([33 Q53](./33-platform-engineering-deep-dive-qna.md)). Best practices in general: [38 V-1](./38-vpc-terraform-grafana-linux-scenarios-qna.md). The Terraform for this layout is in [G-6](#g-6-write-a-terraform-script-for-a-production-vpc).

### G-3. How is CI/CD set up in your project? Which security tools are integrated, and how do you manage them?
**The flow (an example GitHub Actions + Argo CD setup; Jenkins or GitLab works the same way):**

1. **Pull request:** lint, unit tests, **SAST** (Semgrep or SonarQube), **secret scanning** (Gitleaks), **dependency/SCA** scan (Trivy fs, Snyk or Dependabot), and for infra changes `terraform fmt/validate`, **TFLint**, **Checkov** and a `terraform plan` posted on the PR. Branch protection requires these checks plus one review.
2. **Merge to main:** build the image once, tagged with the Git SHA, **scan it with Trivy** (fail on fixable CRITICAL/HIGH), generate an **SBOM** (Syft), **sign it** (Cosign), and push it to ECR.
3. **Deploy to dev/staging:** the pipeline updates the image tag in the GitOps repo; Argo CD syncs it. Integration tests and a **DAST** baseline scan (OWASP ZAP) run against staging.
4. **Production:** a manual approval (GitHub Environments), then a canary rollout with Argo Rollouts that checks error rate and latency and rolls back automatically.
5. **In the cluster:** an admission policy (Kyverno) only allows signed images from our ECR, non-root, with resource limits.

The pipeline authenticates to AWS with **OIDC** (no stored access keys) and reads secrets from Secrets Manager at runtime.

**How you manage the security tools** (the follow-up question):
- **Central, versioned configuration:** a shared reusable workflow or Jenkins shared library holds the scanner steps and their versions, so all services get updates in one change, and teams can't quietly remove a scan.
- **Clear gating rules:** block only on what's actionable (fixable CRITICAL/HIGH, leaked secrets, policy failures); report everything else to a dashboard (SonarQube, DefectDojo or GitHub code scanning) instead of failing builds on noise.
- **Exceptions with an owner and an expiry:** `.trivyignore` or Checkov skip comments must include a reason and ticket, are reviewed in the PR, and expire.
- **Rescan what's already deployed:** a nightly scan of images in the registry and running in the cluster, because new CVEs appear after you build.
- **Keep the tools and vulnerability databases updated** (Renovate/Dependabot also update the scanner versions), and track metrics: number of open findings, time to fix, false-positive rate.

Related: [28 Q19](./28-production-scenarios-rapid-round-qna.md), [12 Q11](./12-security-devsecops-qna.md).

### G-4. Write a rough pipeline script for a microservices architecture.
The key ideas: **only build services that changed**, build them **in parallel** with a matrix, build an image **once** and promote the same tag through environments, and deploy through GitOps.

```yaml
# .github/workflows/ci.yml  (monorepo: services/<name>/ each with a Dockerfile)
name: ci
on:
  pull_request:
  push:
    branches: [main]

permissions:
  contents: read
  id-token: write          # OIDC to AWS, no stored keys

jobs:
  changes:
    runs-on: ubuntu-latest
    outputs:
      services: ${{ steps.filter.outputs.changes }}
    steps:
      - uses: actions/checkout@v4
      - uses: dorny/paths-filter@v3
        id: filter
        with:
          filters: |
            orders:   services/orders/**
            payments: services/payments/**
            users:    services/users/**

  build:
    needs: changes
    if: needs.changes.outputs.services != '[]'
    runs-on: ubuntu-latest
    strategy:
      fail-fast: false
      matrix:
        service: ${{ fromJSON(needs.changes.outputs.services) }}
    env:
      IMAGE: ${{ vars.ECR_REGISTRY }}/${{ matrix.service }}:${{ github.sha }}
    steps:
      - uses: actions/checkout@v4
      - name: Unit tests
        run: make -C services/${{ matrix.service }} test
      - name: Secret scan
        uses: gitleaks/gitleaks-action@v2
      - uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ vars.CI_ROLE_ARN }}
          aws-region: ap-south-1
      - uses: aws-actions/amazon-ecr-login@v2
      - name: Build
        run: docker build -t "$IMAGE" services/${{ matrix.service }}
      - name: Scan image
        uses: aquasecurity/trivy-action@0.28.0
        with:
          image-ref: ${{ env.IMAGE }}
          severity: CRITICAL,HIGH
          ignore-unfixed: true
          exit-code: "1"
      - name: Push
        if: github.ref == 'refs/heads/main'
        run: docker push "$IMAGE"

  deploy-staging:
    needs: [changes, build]
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    strategy:
      matrix:
        service: ${{ fromJSON(needs.changes.outputs.services) }}
    steps:
      - uses: actions/checkout@v4
        with:
          repository: my-org/gitops
          token: ${{ secrets.GITOPS_TOKEN }}
      - name: Bump image tag (Argo CD syncs it)
        run: |
          yq -i '.image.tag = "${{ github.sha }}"' apps/${{ matrix.service }}/values-staging.yaml
          git config user.name ci && git config user.email ci@example.com
          git commit -am "staging: ${{ matrix.service }} -> ${{ github.sha }}"
          git pull --rebase && git push
```

Production is a separate workflow (or a GitHub Environment with required reviewers) that copies the **same tag** into `values-prod.yaml`, and Argo Rollouts does the canary. Points to mention: `fail-fast: false` so one broken service doesn't cancel the others; Docker layer caching (`cache-from: type=gha`) to speed it up; with one repo per service, each repo has a short pipeline that calls a **shared reusable workflow** instead. A Jenkins equivalent: [37 J-2](./37-devops-fundamentals-screening-round-qna.md); the design question: [05 Q28](./05-cicd-jenkins-github-actions-qna.md).

### G-5. Which monitoring tools are set up? Did you set alerts, and what pod errors have you faced?
**Stack (example):** `kube-prometheus-stack` (Prometheus, Alertmanager, Grafana, node-exporter, kube-state-metrics) for metrics; Loki + Fluent Bit (or CloudWatch Container Insights / ELK) for logs; OpenTelemetry + Tempo or Jaeger for traces; CloudWatch for AWS-managed services (RDS, ALB); a synthetic uptime check from outside. Alerts go through Alertmanager to **PagerDuty** (critical, pages someone) and **Slack** (warnings).

**Alerts I set (and why each one is actionable):**
- **Symptom/SLO alerts first:** 5xx rate and p99 latency per service, as **burn-rate** alerts on the SLO, so we page on user impact rather than on every CPU spike.
- **Pod health:** `KubePodCrashLooping`, `KubePodNotReady` for more than 10 minutes, `KubeDeploymentReplicasMismatch`, container restarts increasing, OOMKilled.
- **Capacity:** node CPU/memory pressure, PVC more than 80% full, disk filling within 4 hours (`predict_linear`), HPA at max replicas, pending pods.
- **Platform:** certificate expiry under 14 days, failed CronJobs, target down.
Every alert has a **runbook link** and an owner, and we review noisy alerts monthly ([11 Q21](./11-monitoring-logging-observability-qna.md)).

**Common pod errors and what fixed them:**
| Error | Usual cause | How we found and fixed it |
|---|---|---|
| `CrashLoopBackOff` | Missing env var or secret, bad config, app can't reach the DB at startup | `kubectl logs --previous`, `kubectl describe pod`; fixed the config, added a startup probe |
| `OOMKilled` (exit 137) | Memory limit below the real need, JVM heap not container-aware | Raised limit from real usage; `-XX:MaxRAMPercentage=75` |
| `ImagePullBackOff` | Wrong tag, missing ECR permissions on the node role, private registry secret missing | `describe pod` events; fixed tag or IAM |
| `Pending` | Not enough CPU/memory, nodeSelector/taint mismatch, PVC in a different AZ, subnet out of IPs | `describe pod` → `FailedScheduling` message; adjusted requests, added nodes or IPs |
| Liveness restarts under load | Liveness probe calling a slow dependency, timeout too low | Made liveness check only the process itself; moved dependency checks to readiness ([43 Q10](./43-k8s-health-checks-mid-level-sre-qna.md)) |
| `CreateContainerConfigError` | ConfigMap or Secret referenced but not created | Created it; ordered it before the Deployment in the Helm chart |
| Evicted | Node disk pressure from logs or ephemeral storage | Log rotation, `ephemeral-storage` limits |

Full CrashLoopBackOff walkthrough: [04 Q37](./04-kubernetes-qna.md).

### G-6. Write a Terraform script for a production VPC.
In real projects you'd use the well-tested community module rather than write 30 resources by hand, and you should say that in the interview. This builds the layout from [G-2](#g-2-tell-me-about-the-vpc-structure-in-your-project):

```hcl
terraform {
  required_version = ">= 1.10"
  required_providers {
    aws = { source = "hashicorp/aws", version = "~> 5.0" }
  }
  backend "s3" {
    bucket       = "acme-tf-state-prod"
    key          = "network/vpc.tfstate"
    region       = "ap-south-1"
    encrypt      = true
    use_lockfile = true   # S3 native locking (Terraform 1.10+); older setups use dynamodb_table
  }
}

provider "aws" {
  region = var.region
  default_tags {
    tags = { Environment = "prod", ManagedBy = "terraform", Team = "platform" }
  }
}

variable "region" { default = "ap-south-1" }
variable "cidr"   { default = "10.20.0.0/16" }

data "aws_availability_zones" "available" { state = "available" }

locals {
  azs = slice(data.aws_availability_zones.available.names, 0, 3)
}

module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "~> 5.0"

  name = "prod"
  cidr = var.cidr
  azs  = local.azs

  public_subnets   = [for i in range(3) : cidrsubnet(var.cidr, 8, i)]       # 10.20.0-2.0/24
  private_subnets  = [for i in range(3) : cidrsubnet(var.cidr, 4, i + 1)]   # 10.20.16/32/48.0/20
  database_subnets = [for i in range(3) : cidrsubnet(var.cidr, 8, i + 200)] # 10.20.200-202.0/24

  enable_nat_gateway     = true
  single_nat_gateway     = false   # one NAT per AZ in prod
  one_nat_gateway_per_az = true

  enable_dns_hostnames = true
  enable_dns_support   = true

  create_database_subnet_group           = true
  create_database_internet_gateway_route = false   # DB subnets stay isolated

  enable_flow_log                      = true
  create_flow_log_cloudwatch_log_group = true
  create_flow_log_cloudwatch_iam_role  = true

  # Let EKS and the AWS Load Balancer Controller find the right subnets
  public_subnet_tags  = { "kubernetes.io/role/elb" = 1 }
  private_subnet_tags = { "kubernetes.io/role/internal-elb" = 1 }
}

module "endpoints" {
  source  = "terraform-aws-modules/vpc/aws//modules/vpc-endpoints"
  version = "~> 5.0"

  vpc_id = module.vpc.vpc_id
  endpoints = {
    s3 = {
      service         = "s3"
      service_type    = "Gateway"
      route_table_ids = module.vpc.private_route_table_ids
    }
    ecr_api = { service = "ecr.api", private_dns_enabled = true, subnet_ids = module.vpc.private_subnets }
    ecr_dkr = { service = "ecr.dkr", private_dns_enabled = true, subnet_ids = module.vpc.private_subnets }
    sts     = { service = "sts",     private_dns_enabled = true, subnet_ids = module.vpc.private_subnets }
  }
  create_security_group = true
  security_group_rules = {
    ingress_https = { description = "HTTPS from the VPC", cidr_blocks = [var.cidr] }
  }
}

output "vpc_id"             { value = module.vpc.vpc_id }
output "private_subnet_ids" { value = module.vpc.private_subnets }
output "database_subnet_ids" { value = module.vpc.database_subnets }
```

If they ask you to write it **without** the module, the pieces are: `aws_vpc`, `aws_internet_gateway`, `aws_subnet` with `for_each` over AZs (public with `map_public_ip_on_launch = true`), `aws_eip` + `aws_nat_gateway` per AZ in the public subnets, one public `aws_route_table` with `0.0.0.0/0 → igw`, one private route table **per AZ** with `0.0.0.0/0 → that AZ's NAT`, and `aws_route_table_association` for each subnet. Production points to mention: remote state with locking, pinned provider and module versions, default tags, flow logs, one NAT per AZ, and `prevent_destroy` on anything critical.

### G-7. How do you find errors in a pipeline?
Work from the failure outward:

1. **Read the failing step's log from the first error, not the last line.** The real error is usually above the "exit code 1" summary. Turn on debug output if needed (`ACTIONS_STEP_DEBUG=true` in GitHub Actions, `set -x` in shell steps, `TF_LOG=DEBUG`, `--verbose` on build tools).
2. **Classify the failure:**
   - **Code** (compile error, failing test): reproduce locally with the same command and versions.
   - **Environment** (works locally, fails in CI): different tool or runtime version, missing env var or secret, different OS/architecture, a stale cache. Pin versions; clear the cache and re-run.
   - **Infrastructure** (runner out of disk or memory, network timeouts, registry rate limits, an expired token or certificate): look at runner health and the external service's status.
   - **Flaky** (passes on re-run): order-dependent tests, timing, shared state; quarantine and fix rather than re-running forever ([05 Q10](./05-cicd-jenkins-github-actions-qna.md)).
3. **Ask "what changed?"** Compare with the last green run: the commit diff, a new base image, a dependency released upstream (unpinned version), a changed shared library, a rotated secret, a runner image update.
4. **Reproduce in isolation:** run the same container image as the CI step locally, `act` for GitHub Actions, or a Jenkins replay with extra logging.
5. **Fix it so it stays fixed:** pin versions, add a retry only around genuinely flaky network calls, improve the error message, and add a test or check for that failure.

For **deploy-stage** failures, also check the target: `kubectl rollout status`, pod events, Argo CD sync errors, `helm status`, and the app's own logs. Intermittent Jenkins failures specifically: [29 Q5](./29-jenkins-k8s-helm-interview-rounds-qna.md).

---

## Part 2 — Terraform tooling

### G-8. What is TFLint, and why is it used?
**TFLint** is a **linter for Terraform code**. `terraform validate` only checks that the syntax and types are valid; TFLint catches problems that are valid HCL but wrong or sloppy:

- **Provider-specific mistakes** (with the AWS/Azure/GCP rule plugins): an instance type that doesn't exist (`t2.mircro`), an invalid AMI format, a wrong region name. These would otherwise only fail at `apply`.
- **Deprecated syntax** and unused declarations (variables, locals, data sources that nothing uses).
- **Conventions:** naming rules, variables without types or descriptions, modules without pinned versions, missing `required_providers` version constraints.

```hcl
# .tflint.hcl
plugin "aws" {
  enabled = true
  version = "0.38.0"
  source  = "github.com/terraform-linters/tflint-ruleset-aws"
}
rule "terraform_naming_convention" { enabled = true }
rule "terraform_unused_declarations" { enabled = true }
```
```bash
tflint --init && tflint --recursive
```

It runs in **pre-commit** and in the **PR pipeline** after `terraform fmt -check` and `terraform validate`, before `plan`. TFLint is about **correctness and code quality**; it is **not** a security scanner. That's Checkov's job ([G-9](#g-9-what-is-checkov-and-how-does-it-help)).

### G-9. What is Checkov, and how does it help?
**Checkov** (by Bridgecrew / Prisma Cloud) is an open-source **static security and compliance scanner for infrastructure as code**: Terraform, CloudFormation, Kubernetes manifests, Helm charts, Dockerfiles, ARM/Bicep and GitHub Actions workflows. It has over 1,000 built-in policies, for example:

- an S3 bucket without encryption, versioning, or with public access allowed (`CKV_AWS_18`, `CKV_AWS_21`…)
- a security group open to `0.0.0.0/0` on port 22
- an RDS instance that's publicly accessible or unencrypted
- containers running as root or without resource limits; a Dockerfile without a `USER`

**How it helps:** it finds misconfigurations **before** they're deployed (shift-left), when fixing them is a one-line change in a PR instead of an incident. It maps findings to frameworks (CIS, PCI-DSS, SOC 2), which helps with audits. Scanning the **plan JSON** (`terraform show -json plan.out > plan.json && checkov -f plan.json`) also catches values that only exist after variables and modules are resolved.

```bash
checkov -d . --framework terraform --compact --soft-fail-on LOW
```

**Managing it:** fail the build on HIGH/CRITICAL, allow justified skips inline with a reason (`#checkov:skip=CKV_AWS_144:replication not needed for logs bucket`), and write **custom policies** in YAML or Python for company rules (such as required tags). Alternatives: tfsec (now part of **Trivy** as `trivy config`), Terrascan, KICS; for policies written as code, OPA/Conftest or Sentinel ([06 Q25](./06-terraform-and-iac-qna.md)).

### G-10. How many Terraform modules have you created or used?
This is checking that you've actually worked with modules, so answer with a concrete, believable number and **name them**, then talk about one in detail. For example:

> "We used about 8–10 modules. Three are community modules we pinned and wrapped: `terraform-aws-modules/vpc`, `eks` and `rds`. We wrote about five of our own: a **service module** (ECR repo, IAM role for IRSA, Secrets Manager secret, CloudWatch alarms) that every microservice uses; an **S3 bucket module** with encryption, versioning and public-access-block enforced by default; an **ALB/WAF module**; an **IAM baseline** module for new accounts; and a **monitoring** module for SNS topics and alarms. They live in a separate repo, are versioned with Git tags, and environments pin a version, so we upgrade prod only after dev and staging."

Then be ready for follow-ups: how you version them, how you test them (`terraform test`, Terratest, examples folder), when you *wouldn't* make a module (one-off resources; wrapping a single resource adds nothing), and how you handle a breaking change (a major version bump, `moved` blocks so resources aren't recreated). Module design in depth: [31 Q10](./31-core-devops-scenarios-gap-fill-qna.md), [06 Q21, Q27](./06-terraform-and-iac-qna.md).

### G-11. Explain your Terraform module structure for dev, staging and prod.
The most common production layout is **reusable modules + one thin root configuration per environment**, each with **its own state**:

```
infra/
├── modules/                     # reusable, versioned, no backend, no provider config
│   ├── network/                 # VPC, subnets, NAT, endpoints
│   ├── eks/
│   ├── rds/
│   └── service/                 # per-microservice: ECR, IRSA role, secrets, alarms
└── envs/
    ├── dev/
    │   ├── backend.tf           # key = "dev/terraform.tfstate"
    │   ├── main.tf              # calls ../../modules/* (or git tags)
    │   └── terraform.tfvars     # small instances, single NAT
    ├── staging/
    │   └── ...
    └── prod/
        ├── backend.tf           # key = "prod/terraform.tfstate", ideally a different bucket/account
        ├── main.tf
        └── terraform.tfvars     # multi-AZ, larger instances, deletion protection
```

Why this way:
- **Separate state per environment** limits the blast radius: a bad `apply` in dev can't touch prod, and each state has its own lock.
- **Differences live in `tfvars`** (sizes, counts, CIDRs, feature toggles), not in copied code, so environments stay alike.
- **Separate AWS accounts per environment** and a separate CI role per environment; only the prod pipeline can assume the prod role.
- Often each environment is also **split by layer** (`network/`, `eks/`, `apps/`) with separate states, so a change to an app doesn't plan the whole VPC, and the layers read each other's outputs through `terraform_remote_state` or SSM parameters.

**Workspaces vs directories:** workspaces share the same code and backend config and only switch state, which is fine for identical short-lived copies (feature environments) but easy to apply to the wrong workspace and hard to give different permissions, so most teams use directories (or Terragrunt to remove the repeated backend/provider code) for long-lived environments. Kubernetes config per environment follows the same idea with Helm `values-<env>.yaml` or Kustomize overlays, and secrets come from each environment's own secret store ([20 Q11](./20-devops-roadmap-gap-fill-qna.md)).

---

## Part 3 — Payments: deploying safely

### P-1. How do you keep a payment deployment safe?
Treat every change as something that can lose or double-charge money, and make every step reversible:

- **Before deploy:** required reviews (including from someone who owns the payment flow), full automated tests including **idempotency** and refund/reversal paths, contract tests against payment-provider sandboxes, security scans, and a change record for PCI. No deploys during peak hours or settlement windows (a **change freeze calendar**).
- **Separate deploy from release:** ship new code **dark behind a feature flag** ([P-4](#p-4-what-is-a-feature-flag-and-why-use-one)), then turn it on for internal users, then a small percentage of merchants.
- **Progressive rollout:** canary with **business metrics as the gate**: payment success rate, authorisation rate per bank or card network, latency to providers, error codes, and not just HTTP 5xx ([P-2](#p-2-blue-green-or-canary-for-a-payment-gateway)). Automatic rollback when they move.
- **Data safety:** backward-compatible schema changes only (expand/contract), idempotency keys on every payment API, graceful shutdown so in-flight transactions finish ([P-3](#p-3-how-do-you-deploy-with-zero-data-loss)).
- **Fast, tested rollback:** the previous image is one click away, and the rollback is practised.
- **After deploy:** watch the dashboards for a set time, run **reconciliation** (your records vs the provider's settlement report) to catch silent errors, and keep an audit trail of who deployed what ([P-6](#p-6-how-do-you-audit-who-deployed-what)).

A full payments CI/CD design: [14 Q15](./14-deployment-systemdesign-behavioral-qna.md); payment-incident handling: [39 FT-1–FT-14](./39-ansible-aws-fintech-production-scenarios-qna.md).

### P-2. Blue-green or canary for a payment gateway?
| | Blue-green | Canary |
|---|---|---|
| How | Two full environments; switch all traffic at once | Send 1% → 5% → 25% → 100% to the new version |
| Blast radius if it's bad | Everyone, until you switch back | Only the canary percentage |
| Rollback | Instant: switch traffic back | Instant: set the canary weight to 0 |
| Finds | Problems you can test before switching | Problems that only show with real traffic (a specific bank, card type, currency) |
| Cost | Double capacity during the switch | Little extra |

**For a payment gateway, prefer canary**, usually combined with blue-green infrastructure underneath:
- Payment failures are often **partial**: one issuer, one card network, one currency. Real traffic at a small percentage finds these while only affecting a few transactions; blue-green exposes everyone at the moment of the switch.
- Gate each step on **payment success rate and latency compared with the stable version**, and roll back automatically (Argo Rollouts / Flagger analysis).
- Route canary traffic **consistently** (by merchant or customer ID) so one user's payment, its retries and callbacks all hit the same version.
- **Blue-green still fits** for things that can't be split: a major infrastructure change, a database version upgrade, or moving regions, where you keep blue ready for an instant switch back.
- Either way, both versions must work with the **same database schema** at the same time, and webhooks/callbacks from providers must be handled by both.

General comparison: [13 Q18](./13-sre-incident-loadbalancing-servicemesh-qna.md).

### P-3. How do you deploy with zero data loss?
Data is lost during deploys in three places: **requests in flight** when a pod is stopped, **messages being processed**, and **schema changes**. Handle each:

1. **Graceful shutdown of requests:**
   - Readiness probe fails first so the pod is removed from the Service/load balancer; a `preStop` hook (`sleep 10`) gives the endpoints and the ALB time to stop sending traffic.
   - The app handles **SIGTERM**: stops accepting new work, finishes what's in flight, commits or rolls back DB transactions, then exits. `terminationGracePeriodSeconds` is longer than the longest request.
   - ALB deregistration delay set to match.
   - Rolling update with `maxUnavailable: 0`, plus a PDB.
2. **Messages and background jobs:**
   - Consumers commit offsets / delete SQS messages **only after** processing succeeds (at-least-once), and processing is **idempotent** so a redelivered message after a restart doesn't double-charge.
   - Use the **transactional outbox** pattern: write the business change and the event to the same database transaction, then publish, so a crash between the two can't lose the event.
3. **Database schema:** **expand → migrate → contract** ([30 Q14](./30-azure-production-scenarios-qna.md)). Add columns and tables first (old code ignores them), deploy code that writes both and reads new, backfill in batches, and only drop old columns in a later release. Never rename or drop in the same deploy that changes the code.
4. **Safety net:** a backup or snapshot right before risky migrations, point-in-time recovery enabled, and **idempotency keys** on payment APIs so client retries after a failed request don't create duplicates.

Verify it: run a load test during a rolling deploy and check for zero errors and that the record counts match.

### P-4. What is a feature flag, and why use one?
A **feature flag** (feature toggle) is a runtime switch in the code: `if flags.enabled("new-3ds-flow", merchant) { ... } else { ... }`. Its value comes from a flag service (LaunchDarkly, Unleash, Flagsmith, AWS AppConfig, or a simple config table), so you change behaviour **without deploying**.

**Why use them:**
- **Separate deploy from release:** code goes to production turned off; you turn it on when the business is ready.
- **Gradual rollout:** internal users → 1% → specific merchants or regions → everyone.
- **Kill switch:** turn off a misbehaving feature or a failing payment provider in seconds, which is much faster than a rollback.
- **Trunk-based development:** unfinished work can be merged to main safely.
- **A/B tests and per-customer features** (premium features, beta programmes).

**Costs to manage:** every flag doubles a code path to test; old flags become technical debt, so give each flag an owner and an expiry date and remove it after full rollout. Flag changes in production should be **audited** like deploys, and the code needs a safe default if the flag service is unavailable. How flags differ from deployment strategies: [14 Q5](./14-deployment-systemdesign-behavioral-qna.md).

### P-5. What is immutable infrastructure?
**Immutable infrastructure** means you **never change a running server or container in place**. To change anything (a patch, config, a new app version), you **build a new image and replace** the old instances with new ones; the old ones are destroyed.

- **Mutable (the old way):** SSH in, `apt upgrade`, edit config, restart. Over time each server becomes different (**configuration drift**, "snowflake servers"), and you can't be sure what's running or reproduce it.
- **Immutable:** Packer builds an AMI, or Docker builds an image, with the app and config baked in and a version tag. Terraform/ASG instance refresh or a Kubernetes rolling update replaces the old instances.

**Benefits:** every environment runs exactly the same tested artifact; rollback means redeploying the previous image; no drift; easier security (patch the image and redeploy everything, and you can lock down or remove SSH); it suits autoscaling, because every new instance is identical. **Costs:** you need a fast image pipeline, state must live outside the instance (databases, S3, EBS), and small fixes still need a rebuild. Containers on Kubernetes are immutable infrastructure by default: you don't `kubectl exec` in to fix things, you ship a new image. Related: [46](./46-ecs-pods-cloud-senior-scenarios-gap-fill-qna.md) (mutable vs immutable), [09 Q21](./09-ansible-and-config-management-qna.md).

### P-6. How do you audit who deployed what?
You need to answer, for any change in production, **who, what, when, approved by whom, and how**, from records nobody can edit:

- **Git is the source of truth:** every change is a commit and a PR with reviewers. Branch protection and required reviews mean the PR shows who wrote it and who approved it. With **GitOps** (Argo CD/Flux), production state is exactly the GitOps repo, so `git log` of that repo *is* the deploy history.
- **Pipeline records:** the CI/CD run links commit → image digest → environment → the person who approved the production step (GitHub Environments / Jenkins input step). Keep run logs for the retention period your compliance needs.
- **Signed and traceable artifacts:** images are tagged with the Git SHA, signed with Cosign, and have provenance/SBOM attached, so you can prove what's running was built by your pipeline from that commit.
- **Platform audit logs:** **AWS CloudTrail** (who called which API, which role), **Kubernetes API audit logs** (EKS control-plane logging: who changed which Deployment), Argo CD's history and events, and Terraform runs through the pipeline only. Ship them to a separate, **write-once** store (S3 with Object Lock in a log-archive account) so nobody can delete the trail.
- **No shared accounts:** people log in through SSO with their own identity, and humans only get read access in production; changes go through the pipeline. Break-glass access is logged and reviewed.
- **Make it easy to see:** post each deploy to a Slack channel and as annotations on Grafana dashboards, so during an incident you can see "what changed at 14:02".

For an auditor's version of this question: [34 Q42](./34-onprem-banking-infrastructure-qna.md), [34 Q37](./34-onprem-banking-infrastructure-qna.md).

---

*Part of the [DevOps & Cloud Preparation Hub](../README.md). See [`../Index.md`](../Index.md) for the full repository index.*
