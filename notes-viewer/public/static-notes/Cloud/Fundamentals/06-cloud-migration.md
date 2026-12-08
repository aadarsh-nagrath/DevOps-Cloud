# Cloud Migration — Complete Notes

> Part of the [Cloud hub](../README.md).

---

## 1. Migration strategies — the "7 Rs"

```mermaid
flowchart TB
    APP{Each application} -->|unused| RET[Retire]
    APP -->|not ready / compliance| RTN[Retain]
    APP -->|move as-is, fast| RH[Rehost]
    APP -->|VMware estate| RL[Relocate]
    APP -->|small tweaks, managed DB| RP[Replatform]
    APP -->|SaaS exists| RPU[Repurchase]
    APP -->|needs cloud-native scale| RF[Refactor]
```

| R | What | Effort | Example |
|---|---|---|---|
| **Retire** | Decommission unused apps | None | Old reporting tool nobody uses |
| **Retain** | Keep on-prem (for now) | None | Mainframe, recently upgraded hardware, compliance blockers |
| **Rehost** ("lift & shift") | Move VMs as-is to IaaS | Low | VM → EC2 with AWS MGN / Azure Migrate / Migrate to Virtual Machines |
| **Relocate** | Move hypervisor-level (VMware) without changes | Low | VMware → VMware Cloud on AWS / Azure VMware Solution / Google Cloud VMware Engine |
| **Replatform** ("lift, tinker & shift") | Small optimizations, same architecture | Medium | Self-managed MySQL → RDS/Cloud SQL; app → containers on ECS |
| **Repurchase** ("drop & shop") | Move to SaaS | Medium | On-prem CRM → Salesforce; Exchange → Microsoft 365 |
| **Refactor / re-architect** | Redesign cloud-native | High | Monolith → microservices + serverless + managed DBs |

Choose per application from discovery data: business value, technical fit, dependencies, licensing, compliance, team skills, timeline.

## 2. Migration phases

```mermaid
flowchart LR
    A[Assess<br/>discovery, TCO,<br/>dependency map] --> M[Mobilize<br/>landing zone, skills,<br/>pilot apps]
    M --> W[Migrate in waves<br/>replicate → test → cut over]
    W --> O[Optimize<br/>right-size, modernize,<br/>FinOps]
```

1. **Assess / discover** — inventory servers, apps, dependencies (AWS Application Discovery Service / Migration Evaluator, **Azure Migrate**, GCP Migration Center), utilization for rightsizing, TCO business case, readiness assessment.
2. **Mobilize / plan** — **landing zone** first (accounts/subscriptions/projects structure, identity/SSO, networking hub-spoke + hybrid connectivity, logging, security guardrails, tagging, budgets) — AWS Control Tower, Azure Landing Zones (Cloud Adoption Framework), GCP Cloud Foundation / Fabric FAST. Define migration waves (group tightly-coupled apps), pilot app, skills training.
3. **Migrate & modernize** — replicate servers (block-level replication), migrate DBs (DMS with CDC for minimal downtime), data transfer (online or appliance), test in cloud, **cutover** (freeze → final sync → DNS switch → validate), rollback plan.
4. **Operate & optimize** — monitoring, backups, cost optimization, then modernize (containers, managed services).

Frameworks: **AWS Cloud Adoption Framework (CAF) + MAP**, **Microsoft Cloud Adoption Framework** (Strategy, Plan, Ready, Adopt, Govern, Manage, Secure), **Google Cloud Adoption Framework**.

## 3. Key considerations
- **Dependencies & latency**: apps that talk constantly to on-prem DBs must move together (wave planning) or need low-latency hybrid links.
- **Data migration**: size vs bandwidth → online (DataSync, AzCopy, Storage Transfer) or offline (Snowball, Data Box, Transfer Appliance); DB **CDC** replication for near-zero downtime.
- **Licensing**: BYOL rules, Windows/SQL Server (Azure Hybrid Benefit), Oracle constraints.
- **Security & compliance**: data residency, encryption, IAM mapping from AD (Entra Connect / federation).
- **Networking**: IP addressing plan (no overlaps!), DNS (hybrid resolution), VPN → Direct Connect/ExpressRoute/Interconnect.
- **Operations**: monitoring, backup, patching, incident processes updated for cloud.
- **Cost**: dual-running costs during migration, egress, rightsizing after migration.
- **People**: training, cloud center of excellence (CCoE), change management.

## 4. Legacy app migration challenges & answers
| Challenge | Approach |
|---|---|
| Hard-coded IPs / hostnames | DNS aliases, config externalization before move |
| Unsupported OS (old Windows/RHEL) | Upgrade first, or extended support, or replatform |
| Licensing tied to hardware | Dedicated hosts / sole-tenant nodes, renegotiate |
| Stateful, session-sticky app | Sticky sessions temporarily, then externalize session state |
| Huge DB with low downtime tolerance | CDC-based replication (DMS), cutover in small window |
| Unknown dependencies | Dependency mapping tools, network flow analysis |
| Performance surprises | Load test in cloud before cutover, right instance family (storage IOPS!) |

## 5. Monolith → containers (modernization path)
1. Containerize the monolith as-is (Dockerfile, externalize config/secrets, logs to stdout, stateless).
2. Run on a managed platform (ECS/Fargate, Azure Container Apps/App Service, Cloud Run/GKE) with CI/CD + IaC.
3. **Strangler fig pattern**: route specific paths (via API gateway/LB) to new microservices one by one; extract bounded contexts with their own data.
4. Add observability (tracing), async messaging, and only then split further. Don't do a "big bang" rewrite.

---

## 6. Migrating a live production database to another cloud (full load + CDC)

**The question:** "We have a production DB on AWS RDS and want to move it to Google Cloud SQL. If we take a dump and restore it in GCP, new writes keep arriving on AWS during and after the dump, so the copy is already stale (drift). How do you migrate without losing data?"

**The answer in one line:** don't migrate a snapshot, migrate a **stream**. Do a **full load** once, then keep the target in sync with **Change Data Capture (CDC)** until a short, controlled **cutover**.

### 6.1 The problem: drift
| Time | AWS RDS (source) | Cloud SQL (target) | Gap |
|---|---|---|---|
| 10:00 dump taken | 100,000 rows | — | |
| 10:30 restore finished | 105,000 rows (+5,000 inserts, plus updates/deletes) | 100,000 rows | **5,000 rows + every update/delete since 10:00** |
| Switch app to GCP | | | **Those changes are lost** |

Dump and restore only works if you **stop writes for the whole dump + transfer + restore** (hours for a big DB). That's a long outage, and the reason CDC exists.

### 6.2 Full load + CDC
1. **Full load:** copy the existing data to the target once (bulk, parallel by table).
2. **CDC:** read the source's **transaction log** and replay every `INSERT`, `UPDATE`, `DELETE` on the target, continuously.

CDC **doesn't re-dump**. It tails the log the database already writes for crash recovery and replication:

| Engine | Log CDC reads | Prerequisite on the source |
|---|---|---|
| PostgreSQL | **WAL** via logical decoding / replication slots (`pgoutput`, `wal2json`) | `wal_level=logical` (RDS: `rds.logical_replication=1`), a replication slot, primary keys on tables |
| MySQL / MariaDB | **binlog** | `binlog_format=ROW`, `binlog_row_image=FULL`, binlog retention long enough (RDS: `call mysql.rds_set_configuration('binlog retention hours', 24)`), GTID recommended |
| SQL Server | Transaction log via **MS-CDC** or Change Tracking | CDC enabled on DB and tables |
| Oracle | Redo logs (LogMiner / Binary Reader) | Supplemental logging |
| MongoDB | **Oplog** / change streams | Replica set |

The key trick: the full load **starts from a known log position** (LSN, binlog file+offset or GTID). CDC replays everything **after** that position, so no change falls in the gap between "dump" and "stream".

```mermaid
flowchart LR
  subgraph AWS["Source cloud: AWS"]
    APP[Production app] -->|reads/writes| RDS[(RDS primary)]
    RDS -. WAL / binlog .-> CDC[CDC reader<br/>DMS / Debezium]
  end
  CDC -->|"1. full load<br/>2. INSERT / UPDATE / DELETE stream"| VPN{{VPN / Interconnect<br/>TLS}}
  subgraph GCP["Target cloud: GCP"]
    VPN --> CSQL[(Cloud SQL<br/>replica target)]
  end
```

### 6.3 Tools
| Scenario | Tool |
|---|---|
| Into GCP (from AWS/on-prem MySQL, PostgreSQL, SQL Server, Oracle→PG) | **Google Database Migration Service (DMS)**: continuous migration jobs using native replication |
| Into AWS (from GCP/Azure/on-prem) | **AWS DMS**: full load + ongoing replication task; Schema Conversion for heterogeneous moves |
| Into Azure | **Azure Database Migration Service** |
| Same engine, do it yourself | **PostgreSQL logical replication** (`CREATE PUBLICATION` / `CREATE SUBSCRIPTION`), **MySQL binlog replication** (target as replica) |
| Multi-cloud / custom / fan-out to several targets | **Debezium + Kafka** (Kafka Connect source → topics → JDBC sink), Striim, Fivetran/HVR, Oracle GoldenGate |

Rule of thumb: the **target cloud's** managed migration service is the least work. Use **native logical replication** for homogeneous moves you want full control over. Use **Debezium + Kafka** when you need the change stream for other things too, or several targets.

PostgreSQL native example:
```sql
-- source (RDS, rds.logical_replication=1)
CREATE PUBLICATION mig_pub FOR ALL TABLES;

-- target (Cloud SQL, schema created first with pg_dump --schema-only)
CREATE SUBSCRIPTION mig_sub
  CONNECTION 'host=rds.example port=5432 dbname=app user=repl password=… sslmode=require'
  PUBLICATION mig_pub;            -- copy_data=true: does the full load, then streams

-- watch lag on the source
SELECT slot_name, pg_size_pretty(pg_wal_lsn_diff(pg_current_wal_lsn(), confirmed_flush_lsn)) AS lag
FROM pg_replication_slots;
```
Logical replication **doesn't copy DDL or sequences**. Freeze schema changes during the migration and reset sequences (`setval`) at cutover, or new inserts on the target collide with existing IDs.

### 6.4 Step by step, as a DevOps/SRE would run it
1. **Assess.** Engine and version compatibility, DB size, peak write rate (this decides whether CDC can keep up), tables **without primary keys** (CDC can't apply updates/deletes cleanly; add PKs first), LOBs, triggers, stored procedures, extensions, collations, time zones.
2. **Provision the target.** Same engine and major version (or plan conversion), sized for **peak** write throughput plus the catch-up burst. Users, flags/parameters, backups, HA, and **private IP only**.
3. **Networking.** Private connectivity: HA VPN (AWS Site-to-Site VPN ↔ GCP HA VPN) or Interconnect/Direct Connect via a partner for big DBs. TLS on the replication connection. Open the source SG/firewall only to the migration service's IPs.
4. **Prepare the source.** Enable logical WAL/row binlog, extend log retention (if the CDC reader falls behind longer than retention, you **start over**), create a replication user with least privilege.
5. **Schema first.** Create the schema on the target (DMS can do it). Often you create **indexes and FKs after the full load** for speed and **disable triggers** on the target so they don't fire twice.
6. **Full load + CDC.** Start the migration job. It records the log position, bulk copies, then switches to streaming.
7. **Monitor replication lag.**

   | Metric | Healthy | Problem |
   |---|---|---|
   | Source writes | 10,000/s | |
   | Target apply rate | ≥ 10,000/s | 9,950/s → lag **grows forever** |
   | Replication lag | Flat near 0 s | Climbing |

   If apply can't keep up: scale the target (IOPS/CPU), increase apply parallelism, check network bandwidth/latency between clouds, find hot tables or huge transactions, drop unneeded target indexes until cutover. Also watch **source disk**: an unconsumed replication slot makes the WAL pile up and can fill the source's disk.
8. **Validate.** Row counts per table, **checksums / hash of chunks** (AWS DMS data validation, `pt-table-checksum`, Google's open-source `data-validation-tool`), spot-check recent rows, compare constraints, indexes, sequences, procedures, triggers. Point a **read-only copy of the app** (or a shadow/canary) at the target and run the test suite.
9. **Rehearse.** Do a full dry-run cutover in staging (or against a clone) and **time it**. That number becomes the maintenance window.
10. **Cutover** (§6.5).
11. **Hypercare.** Watch latency, errors, connection counts, slow queries, CPU/IOPS on the new primary. Keep the old DB **intact (and ideally receiving reverse replication)** for an agreed rollback window, then decommission (final snapshot, delete).

### 6.5 Cutover: the only moment of downtime
With lag at ~0 seconds:
1. Announce the window. Lower **DNS TTL** for the DB endpoint days in advance if apps connect via a CNAME.
2. **Stop writes on the source:** app in maintenance/read-only mode, scale writers to zero, or revoke write grants / `SET GLOBAL read_only=ON` (MySQL) / `ALTER DATABASE … SET default_transaction_read_only=on` (PG) as a backstop.
3. Wait for **in-flight transactions** to finish and **CDC lag to reach exactly 0** (compare the source's current LSN/GTID to the last applied).
4. **Final validation:** row counts/checksums on key tables, and **reset sequences** on the target.
5. **Promote** the target to primary (Google DMS: "promote"; native: drop the subscription / stop the replica).
6. **Switch the connection string:** update the secret (Secrets Manager / Secret Manager / Vault) or the DNS CNAME; roll the app so **connection pools reconnect**. Old pools still point at the old DB.
7. Resume traffic, smoke test, watch dashboards.

Typical downtime: **seconds to a few minutes** (steps 2–6) instead of hours.

> ⚠️ **Never let both databases take writes independently.** That's **split-brain**: conflicting updates to the same rows on two sides, with no correct way to merge them. Exactly one primary accepts writes at every moment.

### 6.6 Rollback: you can't just flip back
After cutover, GCP has writes AWS has never seen. Switching back blindly **loses them**. Options:
- **Reverse replication (best):** before resuming traffic, start CDC **GCP → AWS**. AWS stays a live, current standby, and rollback is just another short cutover in the other direction.
- **Pause and reconcile:** stop writes, copy the delta written to GCP back to AWS, then switch. Slow and error-prone; only for small deltas.
- **Dual-write / app-level sync:** the app writes to both through an outbox/event stream. Most flexible, most complex; only when the business demands instant rollback over a long period.
- Whatever you pick, **define a rollback deadline** ("go/no-go within 48 h"). Past it, the old DB is decommissioned.

### 6.7 Gotchas
- **Tables without primary keys:** updates/deletes can't be matched. Add PKs before you start.
- **DDL during migration:** most CDC doesn't replicate schema changes. Freeze migrations or apply DDL to both sides in lockstep.
- **Sequences/auto-increment** aren't replicated by logical replication. Reset them at cutover.
- **Log retention** shorter than the full-load duration means CDC can't resume, and the job restarts from scratch.
- **Large transactions / LOBs** cause lag spikes; DMS has special LOB modes (limited/full).
- **Engine/version differences** (e.g. MySQL 5.7 → 8.0, collation `utf8mb4_0900_ai_ci`): test the app, not just the data.
- **Egress cost:** the full load plus ongoing CDC is cross-cloud egress, billed by the **source** cloud.
- **Latency after cutover:** if the app stays in AWS while the DB moves to GCP, every query crosses clouds. Usually you move the **app and DB together**, or move the app right after.
- **Secrets, IAM auth, extensions** (e.g. `aws_s3` in RDS PG) don't exist on the other side. Inventory them.

### 6.8 Interview-ready answer
> "I'd use a **full load plus CDC** strategy. First I provision the target database in GCP with a compatible engine and version, and set up private, encrypted connectivity between the clouds with HA VPN or an interconnect. Then I enable logical replication on the source (WAL for PostgreSQL, row-based binlog for MySQL) and run the **initial full load**, which starts from a recorded log position. After that, **Change Data Capture** reads the source's transaction log and continuously applies every insert, update and delete to the target, using Google Database Migration Service, AWS DMS, native logical replication, or Debezium and Kafka. I monitor **replication lag** and validate the data with row counts and checksums, and I rehearse the cutover. At cutover I stop writes on the source, wait for lag to reach zero, verify, reset sequences, promote the target, and switch the app's connection string so pools reconnect. Downtime is seconds to minutes. Before resuming traffic I set up **reverse replication** so the old database stays a current rollback target, and I never let both sides accept writes at the same time."

**Remember:**
- **Dump + restore** = one-time copy. Fine only if you can stop writes for the whole duration.
- **Full load + CDC** = continuous sync while production keeps running.
- **Cutover** = the short, controlled moment you stop writes, drain the lag to 0 and switch the app.
- **Reverse replication** = what makes rollback safe.

Related: [AWS DMS notes](../AWS/aws-databases.md#7-database-migration--aws-dms) · [Database backup & restore](../../Backup%20and%20Disaster%20Recovery/database-backup-and-restore.md) · [Kafka/CDC in distributed systems Q&A](../../Interview%20Questions/17-messaging-caching-distributed-systems-qna.md)
