# Linux Namespaces & cgroups

Hands-on notes on the two kernel features that containers are built from. **Namespaces** control *what a process can see*. **cgroups** control *how much it can use*. The section ends with a lab that builds a container by hand with `unshare`, a cgroup and `chroot`. Process basics (PIDs, signals, zombies) are in [Processes, Threads & Performance](processes-and-performance.md).

> Everything here needs a Linux kernel. On macOS, use a Linux VM (`multipass`, `lima`, `orb`, or `docker run --privileged -it ubuntu`). Most commands need `sudo`.

---

## 1. The mental model

A container is not a kernel object. It is an ordinary process that the runtime (`runc`, `crun`) starts with:

| Ingredient | What it does | Kernel feature |
|---|---|---|
| Isolation | Own view of PIDs, network, mounts, hostname, users | **Namespaces** |
| Resource limits | Caps on CPU, memory, PIDs, I/O, plus usage accounting | **cgroups** |
| Root filesystem | Image layers become `/` | overlayfs + `pivot_root` |
| Reduced privilege | Root inside the container is not full root | Capabilities, seccomp, AppArmor/SELinux |

```bash
# Proof: a container is just a host process
docker run -d --name web nginx
docker inspect -f '{{.State.Pid}}' web      # e.g. 41237
ps -fp 41237                                # visible on the host like any other process
ls -l /proc/41237/ns                        # its namespaces
cat /proc/41237/cgroup                      # its cgroup
```

---

## 2. Namespaces

### Types

| Namespace | `unshare` flag | Isolates | Kernel |
|---|---|---|---|
| Mount (`mnt`) | `-m` / `--mount` | Mount table: what `/` and other mounts look like | 2.4.19 |
| UTS | `-u` / `--uts` | Hostname and NIS domain name | 2.6.19 |
| IPC | `-i` / `--ipc` | System V IPC and POSIX message queues | 2.6.19 |
| PID | `-p` / `--pid` | Process IDs: the first process becomes PID 1 | 2.6.24 |
| Network (`net`) | `-n` / `--net` | Interfaces, routes, iptables/nftables, sockets and ports | 2.6.29 |
| User | `-U` / `--user` | UID/GID mapping: root inside, unprivileged outside | 3.8 |
| Cgroup | `-C` / `--cgroup` | The process's view of `/proc/self/cgroup` and the cgroup tree | 4.6 |
| Time | `-T` / `--time` | `CLOCK_MONOTONIC` / `CLOCK_BOOTTIME` offsets | 5.6 |

Three system calls do the work. `clone(CLONE_NEW*)` creates a child in new namespaces. `unshare()` moves the calling process into new namespaces. `setns()` joins an existing namespace, and that is what `nsenter` and `docker exec` use.

### Inspecting namespaces

```bash
ls -l /proc/$$/ns                     # your shell's namespaces: net -> 'net:[4026531840]'
readlink /proc/1/ns/net /proc/$$/ns/net   # same inode number = same namespace

lsns                                  # every namespace on the host, with process count and owner
lsns -t net                           # network namespaces only
lsns -p 41237                         # the namespaces a given PID is in
```

A namespace lives as long as a process is in it or something holds a reference to it: a bind mount of `/proc/<pid>/ns/<type>` or an open file descriptor. `ip netns add` works this way. It bind-mounts a network namespace under `/run/netns/<name>`.

### `unshare`: start a process in new namespaces

```bash
# UTS: change the hostname without affecting the host
sudo unshare --uts bash
hostname demo && hostname        # demo
exit; hostname                   # host is unchanged

# PID: become PID 1. --fork is required (the unshare caller can't change its own PID),
# --mount-proc remounts /proc so ps shows only the new namespace
sudo unshare --pid --fork --mount-proc bash
ps aux                           # only bash (PID 1) and ps

# Network: a brand new stack containing only a downed loopback
sudo unshare --net bash
ip -br link                      # lo  DOWN
curl -m2 example.com             # fails: no interfaces, no routes

# User: root inside, still your normal UID outside (no sudo needed)
unshare --user --map-root-user bash
id                               # uid=0(root)
cat /proc/self/uid_map           # 0  1000  1   → inside-UID  outside-UID  count
touch /etc/x                     # Permission denied: still uid 1000 to the host kernel
```

### `nsenter`: join an existing process's namespaces

```bash
PID=$(docker inspect -f '{{.State.Pid}}' web)

sudo nsenter -t "$PID" -n ss -tlnp        # host's ss binary, the container's network
sudo nsenter -t "$PID" -n tcpdump -i eth0 # capture inside a container that has no tcpdump
sudo nsenter -t "$PID" -m -u -i -n -p sh  # roughly what `docker exec` does
sudo nsenter -t "$PID" -a sh              # -a = all namespaces
```

Use this to debug distroless or scratch images that ship no shell or tools. You run host binaries inside the container's namespaces.

### Network namespace lab: two "hosts" joined by a veth pair

```bash
sudo ip netns add red
sudo ip netns add blue
sudo ip link add veth-red type veth peer name veth-blue   # a veth pair works like a virtual cable
sudo ip link set veth-red netns red
sudo ip link set veth-blue netns blue

sudo ip -n red  addr add 10.10.0.1/24 dev veth-red
sudo ip -n blue addr add 10.10.0.2/24 dev veth-blue
sudo ip -n red  link set veth-red up;  sudo ip -n red  link set lo up
sudo ip -n blue link set veth-blue up; sudo ip -n blue link set lo up

sudo ip netns exec red ping -c2 10.10.0.2     # works
sudo ip netns exec red ip route               # its own routing table
ip -br link | grep veth                       # nothing: the host can't see them

sudo ip netns del red; sudo ip netns del blue # deleting a namespace destroys its veth end, and the peer goes with it
```

Docker's default bridge network is this same setup at scale. Each container gets a netns, with one veth end inside as `eth0` and the other end attached to the `docker0` bridge. Outbound traffic goes through iptables/nftables NAT. Kubernetes CNI plugins (bridge, Calico, Cilium) create a pod network namespace the same way.

### PID 1 semantics inside a PID namespace
- The first process becomes PID 1 and takes over `init`'s duties. It reaps orphaned processes in the namespace.
- If PID 1 exits, the kernel `SIGKILL`s every other process in the namespace. A container stops when its main process stops.
- Signals sent to PID 1 from inside the namespace are ignored unless it installs a handler. That's why `docker stop` sometimes waits 10s and then `SIGKILL`s. Fixes: `exec` form in the Dockerfile, `tini`, or `docker run --init`.
- A parent namespace sees every PID in its children, under different numbers. The host sees all container processes. Containers can't see the host's.

### What shares what
| Setup | Shared namespaces |
|---|---|
| Kubernetes Pod | All containers share **net, IPC, UTS** (held open by the `pause` container), which is why they reach each other on `localhost`. PID is shared only with `shareProcessNamespace: true`. Each container gets its own **mount** namespace. |
| `docker run --network host` / K8s `hostNetwork: true` | Host's network namespace (no isolation) |
| `docker run --pid host` / K8s `hostPID: true` | Host's PID namespace: the container can see and signal host processes |
| `docker run --network container:<id>` | Another container's network namespace (sidecar pattern) |

---

## 3. cgroups

A cgroup is a directory in a special filesystem. You put PIDs in it and write limits to its files. The kernel enforces the limits on every process in it, including future children.

### v1 vs v2

| | cgroup v1 | cgroup v2 |
|---|---|---|
| Hierarchy | One tree **per controller** (`/sys/fs/cgroup/memory/...`, `/sys/fs/cgroup/cpu/...`) | One **unified** tree, `/sys/fs/cgroup/...` |
| A process belongs to | One cgroup in each controller's tree, which may differ | Exactly one cgroup |
| Memory limit file | `memory.limit_in_bytes` | `memory.max` (hard) + `memory.high` (soft throttle) |
| CPU limit file | `cpu.cfs_quota_us` + `cpu.cfs_period_us` | `cpu.max` (`"quota period"`) |
| CPU share file | `cpu.shares` (default 1024) | `cpu.weight` (1–10000, default 100) |
| Pressure info | No | **PSI**: `cpu.pressure`, `memory.pressure`, `io.pressure` |
| Rootless delegation | Unsafe or partial | Safe to delegate a subtree to a user (rootless Podman/Docker) |
| Default on | Older distros (CentOS 7, Ubuntu ≤ 21.04) | Ubuntu 21.10+, Debian 11+, RHEL 9, Fedora 31+, Amazon Linux 2023 |

```bash
stat -fc %T /sys/fs/cgroup        # cgroup2fs = v2,  tmpfs = v1 (or hybrid)
cat /proc/self/cgroup             # v2: a single line, "0::/user.slice/user-1000.slice/session-3.scope"
```

Kubernetes support for cgroup v2 went GA in 1.25. Recent releases deprecate cgroup v1, so new nodes should run v2.

### v2 layout: the files that matter

```bash
ls /sys/fs/cgroup/
cat /sys/fs/cgroup/cgroup.controllers       # controllers available here: cpuset cpu io memory hugetlb pids rdma misc
cat /sys/fs/cgroup/cgroup.subtree_control   # controllers turned on for the children of this cgroup
```

| File | Meaning |
|---|---|
| `cgroup.procs` | PIDs in this cgroup. Write a PID to move it here |
| `cgroup.controllers` | Controllers the parent has made available to this cgroup |
| `cgroup.subtree_control` | Controllers this cgroup passes down to its children (`+memory`, `-io`) |
| `cgroup.events` | `populated 0/1`: whether any process is in this subtree |
| `cpu.max` | `"50000 100000"` = 50ms of CPU per 100ms period = 0.5 CPU. `"max 100000"` = no limit |
| `cpu.weight` | Relative share when CPU is contended (default 100). It does nothing on an idle machine |
| `cpu.stat` | `usage_usec`, **`nr_throttled`**, **`throttled_usec`**: how often the quota was hit |
| `cpuset.cpus` / `cpuset.mems` | Pin to specific CPUs and NUMA nodes |
| `memory.max` | Hard limit. Exceeding it triggers reclaim, then the **OOM killer inside this cgroup** |
| `memory.high` | Soft limit. The kernel throttles and reclaims hard but never OOM-kills |
| `memory.min` / `memory.low` | Memory protected from reclaim (hard / best-effort) |
| `memory.current` / `memory.peak` | Usage now / highest usage seen |
| `memory.events` | Counters: `high`, `max`, `oom`, **`oom_kill`** |
| `memory.stat` | Breakdown: `anon`, `file` (page cache), `kernel`, `sock`, ... |
| `memory.swap.max` | Swap allowance (`0` = no swap) |
| `pids.max` / `pids.current` | Cap on the number of processes plus threads. Stops fork bombs |
| `io.max` | `"8:0 rbps=10485760 wiops=100"`: per-device bandwidth and IOPS caps |
| `*.pressure` | PSI: the share of time tasks were stalled waiting for CPU, memory or I/O |

**Rules to remember:**
- A controller only works in a child if every ancestor has it in `cgroup.subtree_control`.
- **No internal processes:** a non-root cgroup that passes controllers down to children can't hold processes itself. Processes live in leaves.
- Children inherit their parent's cgroup when they fork. Moving a PID moves only that PID, not its existing children.
- A cgroup can be removed (`rmdir`) only when it's empty and has no child cgroups.

### Manual cgroup (raw filesystem)

```bash
sudo mkdir /sys/fs/cgroup/demo
echo "+cpu +memory +pids" | sudo tee /sys/fs/cgroup/cgroup.subtree_control   # usually already on

echo "50000 100000" | sudo tee /sys/fs/cgroup/demo/cpu.max     # 0.5 CPU
echo 100M          | sudo tee /sys/fs/cgroup/demo/memory.max
echo 0             | sudo tee /sys/fs/cgroup/demo/memory.swap.max
echo 50            | sudo tee /sys/fs/cgroup/demo/pids.max

echo $$ | sudo tee /sys/fs/cgroup/demo/cgroup.procs   # move this shell in. Everything you start from it is limited
yes > /dev/null &                                     # top shows ~50% CPU, not 100%
cat /sys/fs/cgroup/demo/cpu.stat                      # nr_throttled keeps climbing
kill %1

# cleanup: move the shell back to its original cgroup (or exit it), then remove the directory
echo $$ | sudo tee /sys/fs/cgroup/user.slice/cgroup.procs
sudo rmdir /sys/fs/cgroup/demo
```

### systemd's view (how you'd actually do it in production)

On a systemd host, systemd owns the cgroup tree. It maps units to cgroups:

| systemd unit | cgroup | Example |
|---|---|---|
| **slice** | Grouping node | `system.slice`, `user.slice`, `kubepods.slice` |
| **service** | A daemon started by systemd | `system.slice/nginx.service` |
| **scope** | Processes started *outside* systemd, then registered | `user.slice/.../session-3.scope`, `docker-<id>.scope` |

```bash
systemd-cgls                         # the cgroup tree with processes
systemd-cgls -u nginx.service
systemd-cgtop                        # live top, per cgroup (CPU, memory, I/O, tasks)

# Run a one-off command with limits (creates a transient scope)
sudo systemd-run --scope -p MemoryMax=200M -p CPUQuota=50% -p TasksMax=100 ./batch-job.sh

# Limit an existing service live (writes the cgroup files and persists to a drop-in)
sudo systemctl set-property nginx.service MemoryMax=1G CPUQuota=200%
sudo systemctl set-property --runtime nginx.service CPUWeight=50   # don't persist
systemctl show nginx.service -p MemoryMax -p MemoryCurrent -p CPUQuotaPerSecUSec

# Equivalent in a unit file:
# [Service]
# MemoryHigh=800M
# MemoryMax=1G
# CPUQuota=150%        → cpu.max "150000 100000"
# CPUWeight=200        → cpu.weight
# TasksMax=512         → pids.max
# IOReadBandwidthMax=/dev/sda 50M
```

When `kubelet` and the container runtime both use the **`systemd` cgroup driver**, they register cgroups through systemd and don't write to the tree directly. A mismatch (`cgroupfs` in one, `systemd` in the other) produces the classic error `kubelet cgroup driver: "systemd" is different from docker cgroup driver: "cgroupfs"`. See [Cluster Operations](../Kubernetes/deep-dive/11-cluster-operations.md).

### How Docker and Kubernetes settings map to cgroup files

| Setting | cgroup v2 file |
|---|---|
| `docker run --memory 512m` / K8s `limits.memory: 512Mi` | `memory.max` |
| `docker run --memory-reservation` | `memory.low` |
| `docker run --cpus 1.5` / K8s `limits.cpu: 1500m` | `cpu.max` = `150000 100000` |
| `docker run --cpu-shares` / K8s `requests.cpu` | `cpu.weight` (1 CPU request → shares 1024 → weight ≈ 39) |
| `docker run --cpuset-cpus 0-3` / K8s static CPU manager | `cpuset.cpus` |
| `docker run --pids-limit 200` / kubelet `podPidsLimit` | `pids.max` |
| `docker run --device-read-bps` | `io.max` |
| K8s `requests.memory` | Used for scheduling only. It sets `memory.min` only when the `MemoryQoS` feature gate is on |

```bash
# Find a container's cgroup and read its limits
PID=$(docker inspect -f '{{.State.Pid}}' web)
CG=/sys/fs/cgroup$(cut -d: -f3 /proc/$PID/cgroup)   # e.g. /sys/fs/cgroup/system.slice/docker-<id>.scope
cat $CG/memory.max $CG/memory.current $CG/cpu.max
grep oom_kill $CG/memory.events

# Kubernetes pod cgroups (systemd driver):
# /sys/fs/cgroup/kubepods.slice/kubepods-burstable.slice/kubepods-burstable-pod<uid>.slice/cri-containerd-<id>.scope
# Guaranteed pods sit directly under kubepods.slice. BestEffort pods go under kubepods-besteffort.slice

# From inside a container (cgroup namespace makes its own cgroup appear as "/")
cat /sys/fs/cgroup/memory.max
```

### Two production problems that are really cgroup problems

**CPU throttling with low average CPU.** `cpu.max` is enforced per 100ms period. A 16-thread app with `limits.cpu: 2` can use its whole 200ms quota in the first 12.5ms of a period and then stall for 87.5ms. Latency spikes even though dashboards show CPU at 40%.
```bash
cat $CG/cpu.stat    # nr_periods 9000, nr_throttled 4100 → throttled in 45% of periods
```
Fixes: raise or remove CPU limits and keep requests, size thread pools to the limit (`GOMAXPROCS`, JVM `-XX:ActiveProcessorCount`, which newer JVMs/Go detect automatically), or alert on `container_cpu_cfs_throttled_periods_total / container_cpu_cfs_periods_total`.

**OOMKilled while the host has free RAM.** Hitting `memory.max` runs the OOM killer *in that cgroup only*. Exit code 137 = 128 + SIGKILL(9). `memory.current` counts page cache too, but reclaimable cache is dropped before an OOM. A real OOM means anonymous memory (heap, `tmpfs` / `emptyDir: medium: Memory`) went over the limit. Check `memory.events` (`oom_kill`) and `memory.stat` (`anon`, `shmem`). Also see [OOM scenarios](processes-and-performance.md).

### PSI: measuring how starved a workload is
```bash
cat /proc/pressure/memory          # host-wide
cat $CG/memory.pressure            # one cgroup
# some avg10=4.20 avg60=1.10 avg300=0.30 total=...   → in the last 10s, some task was stalled on memory 4.2% of the time
# full avg10=...                                      → all tasks stalled at once (serious)
```
PSI shows saturation directly, which "% used" metrics can't. It drives `systemd-oomd` and Facebook's `oomd`, and it's useful for alerting.

---

## 4. Lab: build a container by hand

The goal is a shell with its own PID 1, hostname, network and filesystem, capped at 0.5 CPU, 64 MB RAM and 20 processes. This is roughly what `runc` does.

```bash
# 1. A root filesystem (any Linux userland works; Alpine is ~8 MB)
mkdir -p ~/mini/rootfs
docker export "$(docker create alpine)" | tar -C ~/mini/rootfs -xf -
#   (no Docker? curl -L https://dl-cdn.alpinelinux.org/alpine/v3.20/releases/x86_64/alpine-minirootfs-3.20.3-x86_64.tar.gz | tar -C ~/mini/rootfs -xzf -)

# 2. A cgroup with limits
sudo mkdir /sys/fs/cgroup/mini
echo "50000 100000" | sudo tee /sys/fs/cgroup/mini/cpu.max
echo 64M            | sudo tee /sys/fs/cgroup/mini/memory.max
echo 0              | sudo tee /sys/fs/cgroup/mini/memory.swap.max
echo 20             | sudo tee /sys/fs/cgroup/mini/pids.max

# 3. Join the cgroup, then exec into new namespaces + the new root
sudo sh -c 'echo $$ > /sys/fs/cgroup/mini/cgroup.procs &&
  exec unshare --pid --fork --mount --uts --ipc --net \
       chroot '"$HOME"'/mini/rootfs /bin/sh'
```

Inside the "container":
```sh
mount -t proc proc /proc       # private to this mount namespace, the host is unaffected
hostname mini
ps                             # PID 1 is /bin/sh: the host's processes are invisible
ip link                        # only lo
cat /etc/os-release            # Alpine, whatever the host runs

# CPU limit: watch from the host with top. It sits at ~50%
yes > /dev/null & sleep 5; kill $!

# PID limit
for i in $(seq 30); do sleep 60 & done   # fails after ~19 with "can't fork"
kill $(jobs -p)

# Memory limit: allocating a 200 MB buffer gets OOM-killed
dd if=/dev/zero of=/dev/null bs=200M count=1   # "Killed"
```

From a second host terminal:
```bash
grep oom_kill /sys/fs/cgroup/mini/memory.events     # oom_kill 1
cat /sys/fs/cgroup/mini/cgroup.procs                # host PIDs of the container's processes
lsns | grep -w sh                                   # the new namespaces

# Optional: give it networking with a veth pair
CPID=$(pgrep -P "$(pgrep -xo unshare)")             # the container's PID 1, as the host sees it
sudo ip link add veth-host type veth peer name veth-c
sudo ip link set veth-c netns "$CPID"
sudo ip addr add 10.200.0.1/24 dev veth-host && sudo ip link set veth-host up
#   inside:  ip link set lo up; ip addr add 10.200.0.2/24 dev veth-c; ip link set veth-c up; ping -c2 10.200.0.1
```

Cleanup: type `exit` in the container, then `sudo rmdir /sys/fs/cgroup/mini` (`veth-host` disappears with the namespace).

**What `runc` adds on top of this:**
- **`pivot_root` instead of `chroot`.** `chroot` only changes path lookup, and a root process can escape it. `pivot_root` swaps the root mount inside the mount namespace and unmounts the old root, so the host filesystem is no longer reachable.
- overlayfs layers instead of a plain directory.
- A **user namespace** (rootless mode, or `userns-remap`).
- Dropped **capabilities**, a **seccomp** syscall filter, an AppArmor/SELinux profile, `no_new_privs`, and masked or read-only `/proc` and `/sys` paths.
- A veth pair attached to a bridge with NAT, plus `/etc/hosts`, `/etc/resolv.conf` and `/dev` setup.

---

## 5. Security notes

- **All containers share the host kernel.** Namespaces are not a VM boundary. A kernel exploit inside a container gives control of the host. For hostile multi-tenant workloads, use gVisor, Kata Containers or Firecracker.
- **`--privileged`** gives every capability, all devices, and no seccomp or LSM confinement. It's effectively host root. Mounting the host disk or loading a kernel module escapes trivially.
- **`hostPID` / `hostNetwork` / `hostIPC`** turn off that namespace's isolation. `hostPID` + `CAP_SYS_PTRACE` can read other processes' memory and secrets.
- **User namespaces** remove "root in the container = root on the host". They also let unprivileged users create namespaces, which exposes more kernel code to attack. Some distros restrict that, for example with the `kernel.unprivileged_userns_clone` sysctl or AppArmor rules.
- **Writable cgroup v1 mounts** were behind container escapes (CVE-2022-0492 via `release_agent`). cgroup v2 and cgroup namespaces close this path.
- Always set **`pids.max`** (`--pids-limit`, `podPidsLimit`). Without it, a fork bomb in one container takes down the node.

---

## 6. Rapid-fire interview answers

| Question | Answer |
|---|---|
| Namespace vs cgroup? | Namespace = what a process can **see** (isolation). cgroup = how much it can **use** (limits + accounting) |
| How many namespace types? | 8: mount, UTS, IPC, PID, network, user, cgroup, time |
| What is a container, technically? | A normal process with its own namespaces, a cgroup, its own rootfs, and reduced capabilities and syscalls |
| Which syscalls create or join namespaces? | `clone` (new child), `unshare` (current process), `setns` (join existing) |
| How do you debug a distroless container's network? | `nsenter -t <pid> -n tcpdump/ss/ip` with host binaries |
| What do containers in a Pod share? | net, IPC, UTS (via `pause`). PID only with `shareProcessNamespace`. Mounts only through shared volumes |
| Why does a container stop when PID 1 exits? | The kernel kills every process in a PID namespace when its init exits |
| Why does `docker stop` wait 10s? | PID 1 ignores SIGTERM without a handler (or shell-form CMD swallows it) → SIGKILL after the timeout |
| cgroup v1 vs v2? | Per-controller trees vs one unified tree. v2 adds `memory.high`, PSI and safe delegation |
| v1 or v2 on this host? | `stat -fc %T /sys/fs/cgroup` → `cgroup2fs` means v2 |
| `memory.high` vs `memory.max`? | Soft: throttle and reclaim, no kill. Hard: OOM-kill inside the cgroup |
| `limits.cpu` becomes? | `cpu.max` quota per 100ms period → throttling. Check `cpu.stat nr_throttled` |
| `requests.cpu` becomes? | `cpu.weight`: a relative share under contention, not a cap |
| OOMKilled but the node has free memory? | The container hit its own `memory.max`. Exit 137, `memory.events oom_kill` |
| Latency spikes at 40% CPU? | CFS throttling: multi-threaded app exhausts its quota early in each period |
| What is a systemd slice/scope? | Slice = grouping node in the cgroup tree. Scope = externally started processes registered with systemd |
| Limit a running service without restarting it? | `systemctl set-property svc MemoryMax=1G CPUQuota=50%` |
| `kubelet` cgroup driver error? | kubelet and containerd disagree on `systemd` vs `cgroupfs`. Use `systemd` for both |
| chroot vs pivot_root? | chroot changes path lookup only and root can escape it. pivot_root swaps the root mount inside a mount namespace |
| Is a container a security boundary? | Weaker than a VM: shared kernel. Use gVisor/Kata/Firecracker for untrusted code |
