# Kubernetes ResourceQuota & LimitRange

> **One line:** a ResourceQuota is a **budget for a whole namespace**; a LimitRange is the **rules for each container/Pod** inside it.
> Real outputs from a live cluster are in [Advanced Workloads & Multi-tenancy §6](./deep-dive/14-advanced-workloads-and-multitenancy.md#resourcequota-and-limitrange-real-enforcement).

---

## 1. Why quotas exist

One cluster, several teams:

| Team | Namespace |
|---|---|
| Team A | `dev` |
| Team B | `staging` |
| Team C | `production` |

Without limits, one team's runaway Deployment (or a `replicas: 500` typo) eats all the CPU, memory, IPs or cloud load balancers, and everyone else's Pods go `Pending`. A ResourceQuota caps the **total** a namespace can consume, so one tenant can't starve the others.

---

## 2. How it works: the budget arithmetic

Quota on `dev`:

| Resource | Hard limit |
|---|---|
| `requests.cpu` | 4 cores |
| `requests.memory` | 8Gi |
| `limits.cpu` | 8 cores |
| `limits.memory` | 16Gi |
| `pods` | 10 |

Pods created in order:

| Pod | CPU request | Memory request | Running total (CPU) | Result |
|---|---|---|---|---|
| A | 1 | 2Gi | 1 / 4 | ✅ admitted |
| B | 2 | 4Gi | 3 / 4 | ✅ admitted |
| C | 2 | 4Gi | **5 / 4** | ❌ **rejected** |

Pod C fails because the namespace total of CPU requests would become 5 cores, above the 4-core quota. The check runs in the **ResourceQuota admission controller** on the API server, *before* the object is stored, so the Pod never exists and the scheduler never sees it.

```mermaid
flowchart LR
  U[kubectl apply / ReplicaSet controller] --> API[API server]
  API --> AUTH[AuthN / AuthZ]
  AUTH --> MUT["Mutating admission<br/>LimitRanger injects defaults"]
  MUT --> VAL["Validating admission<br/>ResourceQuota: used + new ≤ hard?"]
  VAL -- yes --> ETCD[(etcd)] --> SCH[Scheduler]
  VAL -- no --> REJ["403 Forbidden:<br/>exceeded quota"]
```

Note the order: **LimitRange runs first** (it fills in missing requests/limits), **then** ResourceQuota counts them. That's why they're used together.

---

## 3. Create a ResourceQuota

```bash
kubectl create namespace dev
```

`quota.yaml`:
```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: dev-quota
  namespace: dev
spec:
  hard:
    # compute
    requests.cpu: "4"
    requests.memory: 8Gi
    limits.cpu: "8"
    limits.memory: 16Gi
    # object counts
    pods: "10"
    services: "10"
    services.loadbalancers: "0"     # no cloud LBs from dev
    services.nodeports: "0"
    persistentvolumeclaims: "5"
    configmaps: "50"
    secrets: "50"
    count/deployments.apps: "20"    # count/<resource>.<group> works for any resource
    # storage
    requests.storage: 100Gi
    gp3.storageclass.storage.k8s.io/requests.storage: 50Gi   # per StorageClass
```
```bash
kubectl apply -f quota.yaml
```

### What can be quota'd
| Category | Keys |
|---|---|
| Compute | `requests.cpu`, `requests.memory`, `limits.cpu`, `limits.memory` (`cpu`/`memory` = same as `requests.*`), `requests.ephemeral-storage`, `limits.ephemeral-storage`, `requests.nvidia.com/gpu` |
| Storage | `requests.storage`, `persistentvolumeclaims`, `<class>.storageclass.storage.k8s.io/requests.storage` and `/persistentvolumeclaims` |
| Object count | `pods`, `services`, `services.loadbalancers`, `services.nodeports`, `configmaps`, `secrets`, `replicationcontrollers`, `resourcequotas`, `count/<resource>.<group>` |

### Scopes: quota only some Pods
```yaml
spec:
  hard:
    pods: "5"
    requests.cpu: "8"
  scopeSelector:
    matchExpressions:
      - { scopeName: PriorityClass, operator: In, values: ["critical"] }
```
Scopes: `Terminating` / `NotTerminating` (has `activeDeadlineSeconds` or not), `BestEffort` / `NotBestEffort`, `PriorityClass`, `CrossNamespacePodAffinity`. The classic use is capping how much **high-priority** capacity a team can claim, so nobody marks everything `critical` and preempts other teams.

---

## 4. Check usage

```bash
kubectl get resourcequota -n dev          # short: kubectl get quota -n dev
kubectl describe resourcequota dev-quota -n dev
```
```text
Name:            dev-quota
Namespace:       dev
Resource         Used   Hard
--------         ----   ----
limits.cpu       4      8
limits.memory    8Gi    16Gi
pods             3      10
requests.cpu     2      4
requests.memory  4Gi    8Gi
```
- **Used**: what the namespace currently consumes (sum over non-terminal Pods).
- **Hard**: the cap.

```bash
# machine-readable for alerting / scripts
kubectl get quota dev-quota -n dev -o jsonpath='{.status.used.requests\.cpu}/{.status.hard.requests\.cpu}{"\n"}'
```
kube-state-metrics exposes `kube_resourcequota{type="used|hard"}`, so you can alert at 80% of a quota before teams hit the wall.

---

## 5. LimitRange: per-container rules

```yaml
apiVersion: v1
kind: LimitRange
metadata:
  name: dev-limits
  namespace: dev
spec:
  limits:
    - type: Container
      defaultRequest: { cpu: 100m, memory: 128Mi }   # injected if request missing
      default:        { cpu: 500m, memory: 512Mi }   # injected if limit missing
      min:            { cpu: 50m,  memory: 64Mi }
      max:            { cpu: "2",  memory: 2Gi }
      maxLimitRequestRatio: { memory: "2" }          # limit ≤ 2 × request
    - type: Pod
      max: { cpu: "4", memory: 4Gi }                 # sum across the Pod's containers
    - type: PersistentVolumeClaim
      min: { storage: 1Gi }
      max: { storage: 50Gi }
```

### ResourceQuota vs LimitRange (very common interview question)
| | **ResourceQuota** | **LimitRange** |
|---|---|---|
| Scope | Namespace | Namespace |
| Purpose | Caps **total** consumption | Controls **each** container/Pod/PVC |
| Applies to | Aggregate of all objects | Individual objects |
| Example | "max 10 Pods, 4 CPU requested in total" | "each container max 2 CPU; default request 100m" |
| Admission phase | Validating (reject) | Mutating (inject defaults) + validating (min/max) |
| Can set defaults? | No | **Yes** |

Example: namespace has **ResourceQuota: 10 CPU total** and **LimitRange: max 2 CPU per container**. A 3-CPU container is rejected by the LimitRange even though quota has room; six 2-CPU containers fail on the sixth because of the quota.

---

## 6. Gotchas that bite in production

1. **Quota on CPU/memory ⇒ every Pod must declare them.** If the quota has `requests.cpu` and a Pod has no CPU request, it's rejected: `must specify requests.cpu`. Fix: add a LimitRange with `defaultRequest`. **Always pair them.**
2. **The error shows on the ReplicaSet, not the Deployment.** The Deployment says `0/3 ready` with no clue. The real reason is in:
   ```bash
   kubectl describe rs -n dev -l app=myapp     # Events: FailedCreate ... exceeded quota
   kubectl get events -n dev --field-selector reason=FailedCreate
   ```
   This is the classic "only 20 of 40 Pods were created" answer.
3. **Rolling updates need headroom.** With `maxSurge: 25%` the new ReplicaSet creates extra Pods *before* old ones die. A namespace at 100% quota gets a stuck rollout. Leave surge headroom, or use `maxSurge: 0` there.
4. **Quota is not retroactive.** Lowering `hard` below `used` doesn't kill anything. Existing Pods keep running; only **new** requests are refused until usage drops.
5. **It counts requests and limits, not real usage.** A Pod requesting 2 CPU and idling still consumes 2 from the quota. Right-size requests (VPA recommendations) or the quota fills with idle reservations.
6. **Terminal Pods (`Succeeded`/`Failed`) don't count** against `pods`, but completed Jobs left lying around still count for `count/jobs.batch`.
7. **Quota ≠ node capacity.** Quotas can add up to more than the cluster has (overcommit at the namespace level). A Pod can pass the quota and still be `Pending` with `Insufficient cpu`.

---

## 7. Commands to remember

```bash
kubectl get quota -n dev                       # list quotas
kubectl describe quota -n dev                  # used vs hard
kubectl get limitrange -n dev                  # list limit ranges
kubectl describe limitrange dev-limits -n dev  # defaults / min / max
kubectl delete quota dev-quota -n dev          # remove a quota
kubectl create quota q1 -n dev --hard=pods=10,requests.cpu=4   # imperative (CKA exam speed)
kubectl get quota -A                           # who has quotas, cluster-wide
```

---

## 8. Interview Q&A

**Q: What happens when a namespace exceeds its ResourceQuota?**
New requests that would push usage over the limit are **rejected at admission**:
```text
Error from server (Forbidden): error when creating "pod.yaml": pods "web-3" is forbidden:
exceeded quota: dev-quota, requested: requests.cpu=2, used: requests.cpu=3, limited: requests.cpu=4
```
Existing Pods are **not** terminated. The quota only blocks *additional* consumption. For Pods owned by a Deployment, the error appears as `FailedCreate` events on the ReplicaSet.

**Q: Pods without resource requests fail to create in one namespace only. Why?**
That namespace has a compute ResourceQuota and no LimitRange default, so Pods without requests are refused. Add a LimitRange with `defaultRequest`/`default`.

**Q: How do you stop teams from creating expensive cloud load balancers?**
`services.loadbalancers: "0"` (and `services.nodeports: "0"`) in their quota; force traffic through the shared Ingress/Gateway.

**Q: Quota vs requests vs limits in one breath?**
- **ResourceQuota** = budget for the whole namespace.
- **LimitRange** = rules and defaults for each container/Pod.
- **Requests** = guaranteed reservation, used by the scheduler and counted by quota.
- **Limits** = the maximum a container may use (CPU is throttled at the limit; memory over the limit is OOMKilled).

---

*Related: [Pod Lifecycle, Probes & Resources](./deep-dive/03-pod-lifecycle-probes-resources.md) · [Scheduling in Depth](./deep-dive/08-scheduling-in-depth.md) · [Advanced Workloads & Multi-tenancy](./deep-dive/14-advanced-workloads-and-multitenancy.md)*
