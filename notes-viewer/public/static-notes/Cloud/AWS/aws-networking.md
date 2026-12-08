# AWS Networking — VPC, ELB, Route 53, CloudFront, Hybrid — Complete Notes

> Part of [AWS hub](./aws.md). Long-form guide with Terraform: [Cloud Networking for DevOps](../Fundamentals/09-cloud-networking-for-devops.md).

---

## 1. VPC building blocks
| Component | What it does |
|---|---|
| **VPC** | Logically isolated network in a region; primary IPv4 CIDR /16–/28 (+ secondary CIDRs, IPv6) |
| **Subnet** | CIDR slice in **one AZ**. AWS reserves 5 IPs per subnet (network, router, DNS, future, broadcast) |
| **Route table** | Rules `destination → target`; each subnet associated with one; `local` route for VPC CIDR always present |
| **Internet Gateway (IGW)** | Horizontally scaled, HA gateway for IPv4/IPv6 internet; a subnet is **public** if its route table has `0.0.0.0/0 → igw` |
| **NAT Gateway** | Lets **private** subnets reach internet outbound only (no inbound); deploy one **per AZ** (AZ-scoped) in public subnets; charged per hour + per GB processed |
| **Egress-only IGW** | Outbound-only for IPv6 |
| **Elastic IP** | Static public IPv4 |
| **ENI** | Virtual network interface (private IP, SGs, MAC) |
| **DHCP options / DNS** | `enableDnsSupport`, `enableDnsHostnames`; Route 53 Resolver at VPC+2 |

**Why can't a private subnet just use the IGW?** Instances there have no public IPs; IGW does 1:1 NAT only for instances *with* public IPs. NAT gateway translates many private IPs to its EIP for outbound, keeping instances unreachable from the internet.

### Typical layout (per AZ ×3)
```
VPC 10.0.0.0/16
 ├─ public-a  10.0.0.0/24   → ALB, NAT GW-a       (rt: 0.0.0.0/0 → IGW)
 ├─ private-a 10.0.10.0/24  → app instances/pods  (rt: 0.0.0.0/0 → NAT GW-a)
 └─ db-a      10.0.20.0/24  → RDS                 (rt: local only)
```
Plan CIDRs to avoid overlap with on-prem and other VPCs (needed for peering/TGW). For EKS give large subnets (pods take VPC IPs) or use prefix delegation / secondary CIDRs.

### IGW vs NAT Gateway vs Egress-Only IGW: IPv4 and IPv6
| Component | IPv4 | IPv6 | Direction |
|---|---|---|---|
| **Internet Gateway (IGW)** | ✅ Yes | ✅ Yes | Inbound + outbound (for resources with public IPv4 / any IPv6 address) |
| **NAT Gateway** | ✅ Yes | ❌ No (plain IPv6 egress)* | Outbound only, for private IPv4 subnets |
| **Egress-Only IGW (EIGW)** | ❌ No | ✅ Yes | Outbound only, the IPv6 "NAT gateway" equivalent |

\* NAT Gateway does support **NAT64** (IPv6-only workloads reaching IPv4-only destinations, with DNS64 on the subnet). That's translation, not general IPv6 egress, so the interview answer stays "NAT GW is for IPv4".

**Why IPv6 needs a different gateway:** IPv6 addresses in AWS are **globally unique and public**. There's nothing to translate, so NAT doesn't apply. If you route `::/0 → IGW`, the instance is reachable from the internet (SGs permitting). The EIGW is **stateful**: it lets outbound IPv6 connections out and their replies back in, but drops connections **initiated from the internet**.

```
IPv4:  Private EC2 (10.0.10.5) → NAT Gateway (public subnet, EIP) → IGW → Internet
IPv6:  Private EC2 (2600:1f18::5) → Egress-Only IGW → Internet
```
Route table of a private, dual-stack subnet:

| Destination | Target |
|---|---|
| `10.0.0.0/16` | local |
| `2600:1f18:abcd::/56` | local |
| `0.0.0.0/0` | `nat-0abc…` (NAT Gateway) |
| `::/0` | `eigw-0def…` (Egress-Only IGW) |

Interview points:
- EIGW is **free** (you pay normal data transfer). NAT GW costs per hour + per GB processed, so dual-stack egress over IPv6 can cut NAT bills.
- EIGW is **VPC-level and HA** (like the IGW); NAT GW is **AZ-scoped** (one per AZ).
- Common trap: someone adds `::/0 → igw` to a "private" subnet and the instances become reachable over IPv6. Private + IPv6 must mean `::/0 → eigw`.
- Security groups still apply; the EIGW only controls *who can initiate*.

## 2. Security Groups vs NACLs

```mermaid
flowchart LR
    IN([Inbound packet]) --> NACL{"NACL - subnet level<br/>stateless, ordered rules,<br/>allow AND deny"}
    NACL -->|allowed| SG{"Security Group - ENI level<br/>stateful, allow only"}
    SG --> EC2[Instance]
    EC2 -->|reply auto-allowed by SG| SG2[SG]
    SG2 --> NACL2{"NACL outbound<br/>must allow ephemeral ports"}
```

| | **Security Group** | **Network ACL** |
|---|---|---|
| Level | ENI/instance | Subnet |
| State | **Stateful** (return traffic auto-allowed) | **Stateless** (allow return traffic explicitly — ephemeral ports 1024–65535) |
| Rules | **Allow only** | Allow **and Deny** |
| Evaluation | All rules evaluated | Numbered, lowest first, first match wins |
| Default | Deny inbound, allow outbound | Default NACL allows all; custom NACL denies all |
| References | Can reference other SGs (e.g. DB SG allows from app SG) | CIDRs only |
Use SGs as the main control; NACLs for coarse subnet-level blocks (e.g. deny a malicious CIDR).

## 3. Private access to AWS services: VPC endpoints

> **One-liner for interviews:** a VPC endpoint gives a VPC **private connectivity to AWS services** without traffic going through an IGW, a NAT Gateway or the public internet. Think of it as a private door from your VPC straight into the AWS service.

### 3.1 The problem: without an endpoint
An EC2 instance in a **private subnet** needs a file from S3:

```mermaid
flowchart LR
  subgraph VPC
    EC2[Private EC2<br/>10.0.10.5] -->|0.0.0.0/0| NAT[NAT Gateway<br/>public subnet]
    NAT --> IGW[Internet Gateway]
  end
  IGW -->|public S3 endpoint| S3[(Amazon S3)]
```
- Every byte goes through the **NAT Gateway**: you pay per hour **and per GB processed**. Pulling container images or backups from S3 through NAT is one of the most common surprise lines on an AWS bill.
- Traffic leaves via the internet path to a public service endpoint.
- No NAT (an isolated subnet) means **no access at all** to S3, ECR, SSM and the rest.

### 3.2 With an endpoint
```mermaid
flowchart LR
  subgraph VPC
    EC2[Private EC2] -->|S3 prefix list route| GWE[S3 Gateway Endpoint]
    EC2 -->|DNS → 10.0.10.37| ENI[Interface Endpoint ENI<br/>Secrets Manager]
  end
  GWE --> S3[(Amazon S3)]
  ENI -->|AWS PrivateLink| SM[(Secrets Manager)]
```
The EC2 instance reaches S3 and Secrets Manager privately. No NAT is involved for that traffic, and it stays on the AWS network.

### 3.3 Two types (the part to remember)

#### A. Gateway endpoint: route table entry, free
- Services: **only Amazon S3 and DynamoDB.**
- How: adds a route to the subnet route tables you choose. Destination is the service's **managed prefix list** (`pl-xxxx`, the service's public IP ranges in that region); target is the endpoint (`vpce-xxxx`).

| Destination | Target |
|---|---|
| `10.0.0.0/16` | local |
| `0.0.0.0/0` | NAT Gateway |
| `pl-63a5400a` (com.amazonaws.us-east-1.s3) | `vpce-0abc…` (Gateway Endpoint) |

The prefix-list route is **more specific** than `0.0.0.0/0`, so longest-prefix match sends S3 traffic to the endpoint and everything else still goes to the NAT.
- No ENI, no private IP, no DNS change. The instance still resolves the normal public S3 name; the **route table** does the redirect.
- **Same region only.** A gateway endpoint can't reach a bucket in another region, and it can't be used from on-prem over VPN/Direct Connect or from a peered VPC (routes to it aren't transitive).
- Cost: **free**.

> Remember: **Gateway endpoint = route table entry.**

#### B. Interface endpoint (AWS PrivateLink): ENI + private IP, paid
- Services: **most other AWS services**: ECR (`ecr.api`, `ecr.dkr`), STS, SSM (`ssm`, `ssmmessages`, `ec2messages`), Secrets Manager, KMS, CloudWatch Logs/Monitoring, SQS, SNS, EKS, Lambda, API Gateway (private APIs)… plus S3 also supports interface endpoints. It also works for **your own or SaaS services** exposed as endpoint services behind an NLB.
- How: creates an **ENI with a private IP in each subnet/AZ you pick**. With **private DNS enabled**, the service's normal hostname (`secretsmanager.us-east-1.amazonaws.com`) resolves inside the VPC to that private IP, so **SDKs and CLIs work unchanged**.

```bash
# from an instance in the VPC, after enabling private DNS
$ dig +short secretsmanager.us-east-1.amazonaws.com
10.0.10.37
10.0.11.52
```
- Steps: create the endpoint → pick subnets (one per AZ for HA) → attach a **security group** that allows **TCP 443 from your workloads' SG/CIDR** → enable private DNS (needs VPC `enableDnsSupport` + `enableDnsHostnames`).
- **Works from on-prem and peered/TGW-connected VPCs** because it's just an IP in your VPC. That's why central "shared endpoint" VPCs exist (hub VPC hosts the endpoints, spokes resolve to them via Route 53 Resolver rules / private hosted zones).
- Cost: **per hour per AZ + per GB processed** (cheaper per GB than NAT, but 10 services × 3 AZs adds up, so only create the ones you need).

> Remember: **Interface endpoint = ENI + private IP (+ private DNS).**

#### Comparison
| Feature | Gateway endpoint | Interface endpoint |
|---|---|---|
| Services | S3, DynamoDB | Most AWS services (+ S3), your own/SaaS via PrivateLink |
| Mechanism | Route table entry (prefix list) | ENI in your subnets |
| Private IP | No | Yes, one per AZ |
| DNS | Unchanged (public name, routed privately) | Private DNS resolves service name → ENI IP |
| Access control | Endpoint policy + route tables | Endpoint policy + **security groups** |
| Reachable from on-prem / peered VPC | ❌ No | ✅ Yes |
| Cross-region | ❌ No | ✅ Yes (cross-region PrivateLink for supported services) |
| Pricing | **Free** | Hourly per AZ + per GB |

**S3 has both. Which one?** Use the **gateway** endpoint for traffic from inside the VPC (free). Add an **interface** endpoint for S3 only when on-prem or other networks must reach S3 privately. With both present, in-VPC clients keep using the gateway path unless you point them at the interface endpoint's DNS name.

### 3.4 Endpoint policies
By default an endpoint allows **full access** to the service, limited only by the normal IAM, bucket and organization policies. An **endpoint policy** (a resource policy on the endpoint) narrows what may pass **through that endpoint**.

Allow only reads from one company bucket through this endpoint:
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": "*",
      "Action": ["s3:GetObject", "s3:ListBucket"],
      "Resource": [
        "arn:aws:s3:::my-company-bucket",
        "arn:aws:s3:::my-company-bucket/*"
      ]
    }
  ]
}
```
- **An endpoint policy doesn't grant permissions by itself.** A request must be allowed by the endpoint policy **and** IAM **and** the bucket policy (and not denied by an SCP). It's a filter, not a grant.
- This stops **data exfiltration**: a compromised instance with valid credentials can't copy data to an *attacker's* bucket through your endpoint.
- The other half of the **data perimeter** is the bucket side: lock the bucket to your endpoint/VPC:
```json
{
  "Effect": "Deny",
  "Principal": "*",
  "Action": "s3:*",
  "Resource": ["arn:aws:s3:::my-company-bucket", "arn:aws:s3:::my-company-bucket/*"],
  "Condition": { "StringNotEquals": { "aws:SourceVpce": "vpce-0abc123" } }
}
```
(Use `aws:SourceVpc` for "any endpoint in this VPC"; be careful, since this also locks out the console and CI unless you add exceptions.)

### 3.5 Terraform
```hcl
# Gateway endpoint for S3 (free) — attach to private route tables
resource "aws_vpc_endpoint" "s3" {
  vpc_id            = aws_vpc.main.id
  service_name      = "com.amazonaws.${var.region}.s3"
  vpc_endpoint_type = "Gateway"
  route_table_ids   = aws_route_table.private[*].id
  policy            = data.aws_iam_policy_document.s3_endpoint.json
}

# Interface endpoints for the rest
locals {
  interface_services = ["ecr.api", "ecr.dkr", "sts", "secretsmanager", "logs", "ssm", "ssmmessages", "ec2messages"]
}

resource "aws_security_group" "endpoints" {
  vpc_id = aws_vpc.main.id
  ingress {
    from_port   = 443
    to_port     = 443
    protocol    = "tcp"
    cidr_blocks = [aws_vpc.main.cidr_block]
  }
}

resource "aws_vpc_endpoint" "interface" {
  for_each            = toset(local.interface_services)
  vpc_id              = aws_vpc.main.id
  service_name        = "com.amazonaws.${var.region}.${each.key}"
  vpc_endpoint_type   = "Interface"
  subnet_ids          = aws_subnet.private[*].id   # one per AZ
  security_group_ids  = [aws_security_group.endpoints.id]
  private_dns_enabled = true
}
```

### 3.6 Interview scenario: ECR, S3 and Secrets Manager from a private subnet without NAT
**Q: EC2 (or EKS nodes) in a private subnet need ECR, S3 and Secrets Manager. How do you avoid NAT Gateway costs?**

| Need | Endpoint | Why |
|---|---|---|
| S3 | **Gateway** endpoint | Free; route-table based |
| ECR API calls (auth, manifests) | **Interface** `ecr.api` | `docker login` / `GetAuthorizationToken` |
| ECR image pulls | **Interface** `ecr.dkr` | Docker registry protocol |
| ECR image **layers** | **S3 gateway** endpoint | ECR stores layers in S3. Forget this and pulls hang on the first layer |
| Secrets Manager | **Interface** `secretsmanager` | |
| (often also) STS, CloudWatch Logs, SSM | Interface `sts`, `logs`, `ssm`/`ssmmessages`/`ec2messages` | IRSA/Pod Identity token exchange, log shipping, Session Manager without bastion/NAT |

Then: enable **private DNS**, give the interface endpoints a **SG allowing 443 from the workloads**, deploy them in **every AZ** you run in, and attach **endpoint policies** (e.g. only your account's ECR repos and buckets). Result: AWS-service traffic stays private and stops costing NAT data-processing fees. Keep NAT only if workloads still need the real internet (third-party APIs, OS package mirrors), or remove it entirely for truly isolated subnets.

**Troubleshooting checklist when "it still goes through NAT / times out":**
1. Interface endpoint: is private DNS on? Run `dig` on the service hostname. A public IP in the answer means private DNS isn't working (DNS settings off, or a custom DNS server not forwarding to the VPC resolver).
2. Endpoint SG: does it allow 443 **from the client**? (The client's SG egress must allow it too.)
3. Gateway endpoint: is it associated with **the route table of the client's subnet**?
4. Endpoint policy, bucket policy (`aws:SourceVpce`) or SCP denying the call?
5. Bucket in **another region**? The gateway endpoint won't help, so traffic falls back to NAT.
6. NACLs: the S3 prefix list ranges and ephemeral return ports must be allowed.

### 3.7 Memory trick
```
Gateway Endpoint   →  S3 + DynamoDB      →  Route table      →  Free
Interface Endpoint →  Most AWS services  →  ENI + Private IP →  Paid (per hour per AZ + per GB)
```
Related: **PrivateLink endpoint services** (expose *your* service to other VPCs) are in §4 below; deeper Q&A in [AWS Networking Deep Dive](../../Interview%20Questions/36-aws-networking-deep-dive-qna.md).

## 4. Connecting VPCs

```mermaid
flowchart TB
    subgraph PEER[VPC peering - 1:1, not transitive]
        A[VPC A] <--> B[VPC B]
        B <--> C[VPC C]
        A -.-x|no A↔C via B| C
    end
    subgraph TGWX[Transit Gateway - hub and spoke]
        TGW((TGW)) <--> V1[VPC 1]
        TGW <--> V2[VPC 2]
        TGW <--> V3[VPC 3]
        TGW <--> ONP[On-prem VPN / DX]
    end
```

| Option | What | Notes |
|---|---|---|
| **VPC Peering** | 1:1 private connection (same/cross account/region) | **Non-transitive**, no overlapping CIDRs, mesh gets messy past a few VPCs |
| **Transit Gateway** | Regional hub router for many VPCs + VPN + Direct Connect | Transitive, route tables for segmentation, inter-region peering, per-attachment + per-GB cost |
| **PrivateLink (endpoint services)** | Expose one service (behind NLB/GWLB) privately to consumer VPCs | One-way, overlapping CIDRs OK, great for SaaS/shared services |
| **VPC Lattice** | Application-layer service network (service-to-service with auth policies) | Cross-VPC/account service connectivity without managing routing |
| **Cloud WAN** | Global WAN with central policy | Large multi-region networks |

## 5. Hybrid connectivity
- **Site-to-Site VPN**: IPsec over internet, 2 tunnels per connection for HA, to VGW or TGW; quick to set up, ~1.25 Gbps per tunnel.
- **Direct Connect (DX)**: dedicated private fiber (1/10/100 Gbps dedicated, or hosted), consistent latency, lower egress cost; **not encrypted by default** (use MACsec or VPN over DX); HA = two DX connections at two locations; **DX Gateway** to reach VPCs in many regions.
- **Client VPN**: OpenVPN-based remote user access.
- Answer to "connect data center to AWS?": VPN for quick/backup, Direct Connect for production bandwidth/latency, with VPN as failover; BGP routing via TGW; hybrid DNS via **Route 53 Resolver inbound/outbound endpoints**.

## 6. Elastic Load Balancing
| | **ALB** | **NLB** | **GWLB** | CLB |
|---|---|---|---|---|
| Layer | 7 (HTTP/HTTPS/gRPC/WebSocket) | 4 (TCP/UDP/TLS) | 3 (IP packets, GENEVE 6081) | 4/7 legacy |
| Routing | Host/path/header/query/method rules, weighted target groups, redirects, fixed responses | Port-based, ultra-low latency, millions of req/s | Transparently inserts 3rd-party appliances (firewalls, IDS) | Basic |
| Targets | Instances, IPs, Lambda, (ALB→containers) | Instances, IPs, ALB | Appliance instances | Instances |
| Static IP | No (DNS name) — put Global Accelerator in front | **Yes, one per AZ / EIP** | — | No |
| TLS | Terminates, SNI multiple certs (ACM), auth (OIDC/Cognito) | TLS termination or passthrough | — | — |
| Client IP | `X-Forwarded-For` | Preserved | Preserved | XFF |
| WAF | **Yes** | No | — | No |

- **Target groups** with health checks (path, interval, thresholds, success codes).
- **Connection draining = deregistration delay** (default 300 s): LB stops sending new requests to a deregistering target but lets in-flight requests finish; tune lower for short requests.
- **Cross-zone load balancing**: ALB on by default; NLB off by default (cross-AZ data charges).
- **Sticky sessions** (cookies) on ALB — prefer stateless apps.
- **ALB vs NLB vs CloudFront**: ALB = regional L7 routing to app; NLB = L4, static IPs, extreme performance, non-HTTP (TCP/UDP like SIP, gaming, IoT); CloudFront = global CDN edge caching + TLS + WAF + Shield in front of ALB/S3.
- ASG health check vs ALB target health check can disagree: ASG uses EC2 status by default (instance alive) while ALB checks app path — enable ELB health checks on the ASG so unhealthy-but-running instances get replaced.

## 7. Route 53 (DNS + health checks)
- **Hosted zones**: public (internet) and private (associated VPCs). Records: A, AAAA, CNAME, MX, TXT, NS, SOA, SRV, CAA, **Alias** (AWS extension: points to AWS resources — ELB, CloudFront, S3 website, API GW — **works at zone apex**, free queries, auto-tracks IP changes; CNAME can't be at apex).
- **Routing policies**: simple, **weighted** (canary/AB), **latency-based**, **failover** (active-passive with health checks), **geolocation** (by user country/continent — compliance/localization), **geoproximity** (bias by distance, traffic flow), **multivalue answer** (up to 8 healthy records), **IP-based** (by client CIDR).
- **Health checks**: endpoint (HTTP/HTTPS/TCP, string match), calculated (combine), CloudWatch alarm-based (for private resources). Failover DNS TTL low (60 s).
- HA & low latency come from: global anycast network of authoritative DNS servers (100% SLA), latency routing to nearest region, health-checked failover.
- **Route 53 Resolver**: VPC DNS, inbound/outbound endpoints and forwarding rules for hybrid DNS; **DNS Firewall**. Domain registration; DNSSEC signing.
- Traffic to Kubernetes: ExternalDNS creates Route 53 records → points (Alias) to the ALB/NLB created by the AWS Load Balancer Controller.

## 8. CloudFront & Global Accelerator
- **CloudFront** CDN: origins (S3 with **Origin Access Control**, ALB, custom HTTP), cache behaviors per path, cache/origin request policies, TTLs, invalidations, signed URLs/cookies, field-level encryption, geo restriction, **CloudFront Functions** (lightweight JS at edge) / **Lambda@Edge**, origin failover groups, WAF + Shield integrated, HTTP/3, managed TLS via ACM (us-east-1).
- **Global Accelerator**: 2 static anycast IPs → AWS backbone → regional endpoints (ALB/NLB/EC2); fast failover (non-DNS), TCP/UDP, good for gaming/VoIP/IoT and static IP requirements; no caching.

## 9. Network security & monitoring
**AWS WAF** (managed rule groups, rate-based rules, bot control) on CloudFront/ALB/API GW/AppSync/Cognito; **Shield Standard** (free L3/4 DDoS) / **Shield Advanced** (DRT, cost protection, L7); **Network Firewall** (stateful, Suricata rules, domain filtering) in inspection VPC; **Firewall Manager** (org-wide policies); **VPC Flow Logs** (ACCEPT/REJECT records to CloudWatch/S3); **Reachability Analyzer** (path analysis — great for "why can't A reach B"); **Network Access Analyzer**; Traffic Mirroring.

### DDoS mitigation answer
Shield Standard automatically; Shield Advanced for critical apps; CloudFront + Route 53 (edge absorbs volumetric attacks); WAF rate-based rules for L7 floods; ALB/NLB scale; Auto Scaling; minimize attack surface (private subnets, SGs).
