# SRE L6/L7 Interview Prep
## Linux Internals, Kernel, Filesystems, Syscalls

---

## Linux Process & Kernel Internals

<details>
<summary><strong>Q1. A Linux host shows high load average but low CPU usage. Why?</strong></summary>

**Answer:**  
Load average includes runnable and uninterruptible (`D`) state processes.  
Common causes:
- I/O wait (disk, NFS, network storage)
- Hung kernel threads
- Driver issues  

Check: `vmstat`, `iostat`, `ps -eo state`, `/proc/pressure`.
</details>

<details>
<summary><strong>Q2. What does load average actually measure?</strong></summary>

**Answer:**  
Average number of processes:
- Running on CPU
- Waiting for CPU
- Stuck in uninterruptible sleep  

It is **not** a CPU metric.
</details>

<details>
<summary><strong>Q3. Why might a process be stuck in D state?</strong></summary>

**Answer:**  
Blocked on kernel I/O:
- Disk
- Network filesystem
- Driver bug  

Signals (even SIGKILL) cannot terminate it.
</details>

<details>
<summary><strong>Q4. What happens during a context switch?</strong></summary>

**Answer:**  
Kernel saves CPU registers, stack pointer, program counter, and loads another task’s state.  
Excessive switching causes cache thrashing and latency.
</details>

<details>
<summary><strong>Q5. How does Linux scheduling work at a high level?</strong></summary>

**Answer:**  
Completely Fair Scheduler (CFS):
- Virtual runtime
- Red-black tree
- Fair CPU sharing  

Misleading CPU metrics often hide throttling.
</details>

---

## Memory Management

<details>
<summary><strong>Q6. How does the Linux OOM killer choose a victim?</strong></summary>

**Answer:**  
Uses a badness score based on:
- RSS memory usage
- `oom_score_adj`
- Runtime and privileges  

Cgroups complicate this in containers.
</details>

<details>
<summary><strong>Q7. What is memory overcommit?</strong></summary>

**Answer:**  
Linux allows allocating more virtual memory than physical RAM.  
Improves utilization but risks OOM events.
</details>

<details>
<summary><strong>Q8. Why does swap cause latency spikes?</strong></summary>

**Answer:**  
Swapped pages require disk access.  
Under pressure, the system thrashes and collapses.
</details>

<details>
<summary><strong>Q9. Page cache vs anonymous memory?</strong></summary>

**Answer:**  
- Page cache: file-backed, reclaimable  
- Anonymous: heap/stack, harder to reclaim  

Databases fight the page cache.
</details>

<details>
<summary><strong>Q10. What is NUMA and why does it matter?</strong></summary>

**Answer:**  
Memory access latency differs per CPU socket.  
Wrong NUMA placement = unpredictable tail latency.
</details>

---

## Filesystems & Inodes

<details>
<summary><strong>Q11. What is an inode?</strong></summary>

**Answer:**  
Stores file metadata:
- Permissions
- Owner
- Size
- Block pointers  

Filenames live in directories, not inodes.
</details>

<details>
<summary><strong>Q12. Disk has free space but file creation fails. Why?</strong></summary>

**Answer:**  
Inode exhaustion.  
Common with small-file workloads.
</details>

<details>
<summary><strong>Q13. Why does `df` not match `du`?</strong></summary>

**Answer:**  
- Deleted but open files
- Reserved blocks
- Hard links
</details>

<details>
<summary><strong>Q14. ext4 vs XFS — when choose XFS?</strong></summary>

**Answer:**  
XFS:
- Better parallelism
- Large files
- Large disks  

Harder recovery, but scales better.
</details>

<details>
<summary><strong>Q15. What is journaling?</strong></summary>

**Answer:**  
Metadata (and sometimes data) is written to a log before commit.  
Reduces corruption after crashes.
</details>

---

## Disk & I/O

<details>
<summary><strong>Q16. What is fsync() and why is it expensive?</strong></summary>

**Answer:**  
Forces data to durable storage.  
Requires cache flush + disk barrier.
</details>

<details>
<summary><strong>Q17. Why do databases batch fsync?</strong></summary>

**Answer:**  
Amortize disk latency at cost of durability window.
</details>

<details>
<summary><strong>Q18. What is write amplification?</strong></summary>

**Answer:**  
One logical write → many physical writes.  
Common in SSDs, journaling FS, LSM trees.
</details>

<details>
<summary><strong>Q19. What metrics indicate disk saturation?</strong></summary>

**Answer:**  
- High await latency
- Queue depth
- Low throughput under load
</details>

<details>
<summary><strong>Q20. Why are small writes dangerous?</strong></summary>

**Answer:**  
- High syscall overhead
- Cache pressure
- Amplified disk I/O
</details>

---

## System Calls & Process Model

<details>
<summary><strong>Q21. fork() vs exec()?</strong></summary>

**Answer:**  
- fork(): create process (COW memory)
- exec(): replace process image  

PID stays the same after exec.
</details>

<details>
<summary><strong>Q22. Why is fork expensive at scale?</strong></summary>

**Answer:**  
Page table duplication + TLB invalidation.  
Fork storms trigger OOMs.
</details>

<details>
<summary><strong>Q23. What does epoll solve?</strong></summary>

**Answer:**  
Efficient I/O multiplexing:
- O(1) readiness
- No FD limit  

Critical for high-concurrency servers.
</details>

<details>
<summary><strong>Q24. Why are syscalls slow?</strong></summary>

**Answer:**  
- User → kernel mode switch
- Cache pollution
- Security checks
</details>

<details>
<summary><strong>Q25. What does mmap() buy you?</strong></summary>

**Answer:**  
- Zero-copy I/O
- Fewer syscalls
- OS-managed paging
</details>

---

## Production Debugging

<details>
<summary><strong>Q26. kill -9 doesn’t work. Why?</strong></summary>

**Answer:**  
Process stuck in uninterruptible kernel sleep.
</details>

<details>
<summary><strong>Q27. Server randomly reboots under load. Where do you look?</strong></summary>

**Answer:**  
- dmesg / kernel panic
- Power / thermal logs
- Firmware / hardware watchdogs
</details>

<details>
<summary><strong>Q28. How do you find FD leaks?</strong></summary>

**Answer:**  
- `/proc/<pid>/fd`
- `lsof`
- Time-series FD count
</details>

<details>
<summary><strong>Q29. What causes kernel deadlocks?</strong></summary>

**Answer:**  
- Lock ordering bugs
- Driver issues
- Rare race conditions
</details>

<details>
<summary><strong>Q30. Why pin kernel versions in prod?</strong></summary>

**Answer:**  
Kernel regressions cause fleet-wide outages.
</details>

---

## Data Structures & Algorithms (Infra-Oriented)

<details>
<summary><strong>Q31. Why use hash tables in routing?</strong></summary>

**Answer:**  
Predictable O(1) lookups and latency.
</details>

<details>
<summary><strong>Q32. Where are priority queues used?</strong></summary>

**Answer:**  
Schedulers, rate limiters, load balancers.
</details>

<details>
<summary><strong>Q33. Why are bloom filters useful?</strong></summary>

**Answer:**  
Avoid unnecessary disk reads with acceptable false positives.
</details>

<details>
<summary><strong>Q34. Why consistent hashing?</strong></summary>

**Answer:**  
Minimizes data movement during scaling events.
</details>

<details>
<summary><strong>Q35. Why do LSM trees prefer sequential writes?</strong></summary>

**Answer:**  
Sequential I/O is faster and SSD-friendly.
</details>

---

## Senior / Staff Judgment

<details>
<summary><strong>Q36. When trade durability for availability?</strong></summary>

**Answer:**  
During overload or partial outages to preserve system health.
</details>

<details>
<summary><strong>Q37. Kernel fix or user-space fix?</strong></summary>

**Answer:**  
Prefer user-space unless correctness or performance demands kernel changes.
</details>

<details>
<summary><strong>Q38. Infra bug or app bug — how tell?</strong></summary>

**Answer:**  
Cross-service symptoms, kernel logs, correlated node failures → infra.
</details>

<details>
<summary><strong>Q39. How do you prevent cascading failures?</strong></summary>

**Answer:**  
Backpressure, circuit breakers, load shedding.
</details>

<details>
<summary><strong>Q40. What makes a good L7 postmortem?</strong></summary>

**Answer:**  
Systemic causes and prevention, not blame.
</details>

---

## Final 10 (Pure Signal)

<details>
<summary><strong>Q41. Why reserve disk blocks for root?</strong></summary>

**Answer:**  
Prevent full-disk system death.
</details>

<details>
<summary><strong>Q42. Hard link vs soft link?</strong></summary>

**Answer:**  
Hard link shares inode; soft link references path.
</details>

<details>
<summary><strong>Q43. Why does clock skew break systems?</strong></summary>

**Answer:**  
TLS, leader election, timeouts depend on time.
</details>

<details>
<summary><strong>Q44. What metric do SREs trust least?</strong></summary>

**Answer:**  
CPU usage.
</details>

<details>
<summary><strong>Q45. Why test failures intentionally?</strong></summary>

**Answer:**  
Because prod will.
</details>

<details>
<summary><strong>Q46. What is the most common hidden bottleneck?</strong></summary>

**Answer:**  
I/O wait disguised as CPU or app latency.
</details>

<details>
<summary><strong>Q47. Why are thundering herds bad?</strong></summary>

**Answer:**  
They amplify load and cause collapse.
</details>

<details>
<summary><strong>Q48. Why batch work?</strong></summary>

**Answer:**  
Reduce overhead and improve cache locality.
</details>

<details>
<summary><strong>Q49. What separates L6 from L7 answers?</strong></summary>

**Answer:**  
L6 fixes incidents.  
L7 designs systems to prevent them.
</details>

<details>
<summary><strong>Q50. What’s the SRE job?</strong></summary>

**Answer:**  
Reduce surprise.
</details>


## Kubernetes Internals, Control Plane, Failure Modes

---

## Kubernetes Architecture

<details>
<summary><strong>Q1. What happens when you run `kubectl apply`?</strong></summary>

**Answer:**  
1. kubectl sends request to API Server  
2. AuthN/AuthZ + admission controllers  
3. Object stored in etcd  
4. Controllers observe desired vs actual state  
5. Scheduler assigns node  
6. Kubelet creates containers  

L7 depth: discuss **eventual consistency** and race conditions.
</details>

<details>
<summary><strong>Q2. Why is etcd the most critical Kubernetes component?</strong></summary>

**Answer:**  
etcd stores all cluster state. If etcd is slow or unavailable:
- API Server stalls
- Controllers stop reconciling
- Cluster becomes read-only or dead  

Latency matters more than throughput.
</details>

<details>
<summary><strong>Q3. How does Kubernetes ensure desired state?</strong></summary>

**Answer:**  
Through control loops:
- Observe current state
- Compare with desired
- Reconcile continuously  

This is why deleting pods doesn’t “fix” broken controllers.
</details>

---

## etcd (Very L6/L7)

<details>
<summary><strong>Q4. How does etcd achieve consistency?</strong></summary>

**Answer:**  
Uses **Raft consensus**:
- Leader handles writes
- Majority quorum required
- Followers replicate logs  

Tradeoff: consistency over availability.
</details>

<details>
<summary><strong>Q5. What causes etcd latency spikes?</strong></summary>

**Answer:**  
- Slow disks
- Large object sizes
- Excessive watches
- Compaction lag  

At scale, disk fsync latency dominates.
</details>

<details>
<summary><strong>Q6. Why should etcd use SSDs?</strong></summary>

**Answer:**  
Every write requires fsync. HDD latency causes cluster-wide slowness.
</details>

<details>
<summary><strong>Q7. What happens if etcd quorum is lost?</strong></summary>

**Answer:**  
- Writes fail
- Reads may serve stale data
- Cluster cannot progress  

This is a **full control-plane outage**.
</details>

<details>
<summary><strong>Q8. How do you safely back up etcd?</strong></summary>

**Answer:**  
- Snapshot from leader
- Minimal write load
- Regular restore tests  

Backups without restore testing are useless.
</details>

---

## Scheduler Deep Dive

<details>
<summary><strong>Q9. How does the Kubernetes scheduler pick a node?</strong></summary>

**Answer:**  
1. Filter phase (hard constraints)  
2. Score phase (soft preferences)  
3. Bind pod to node  

Understanding this is critical for debugging placement issues.
</details>

<details>
<summary><strong>Q10. Why do pods stay Pending?</strong></summary>

**Answer:**  
- Resource requests too high
- Node affinity mismatch
- Taints without tolerations  

Always check `kubectl describe pod`.
</details>

<details>
<summary><strong>Q11. How do resource requests differ from limits?</strong></summary>

**Answer:**  
Requests = scheduling  
Limits = enforcement  

Over-limiting CPU causes throttling, not eviction.
</details>

<details>
<summary><strong>Q12. Why is CPU throttling dangerous?</strong></summary>

**Answer:**  
Causes latency spikes and tail amplification, especially for JVMs and Go services.
</details>

---

## Networking & CNI

<details>
<summary><strong>Q13. How does pod networking work?</strong></summary>

**Answer:**  
- Each pod gets unique IP
- Flat network (no NAT)
- CNI plugin implements routing  

This simplifies service discovery.
</details>

<details>
<summary><strong>Q14. What breaks when CNI fails?</strong></summary>

**Answer:**  
- Pods start but can’t communicate
- Node isolation
- Service discovery failure  

Often misdiagnosed as app bugs.
</details>

<details>
<summary><strong>Q15. kube-proxy: iptables vs IPVS?</strong></summary>

**Answer:**  
- iptables: simple, slow at scale  
- IPVS: faster, scalable, more complex  

Large clusters should prefer IPVS.
</details>

---

## Node & Kubelet

<details>
<summary><strong>Q16. What does kubelet actually do?</strong></summary>

**Answer:**  
- Talks to container runtime
- Manages pod lifecycle
- Reports node status  

If kubelet dies, pods keep running — briefly.
</details>

<details>
<summary><strong>Q17. Why do nodes go NotReady?</strong></summary>

**Answer:**  
- Kubelet unresponsive
- Network partition
- Disk pressure  

NotReady does not mean pods are dead.
</details>

<details>
<summary><strong>Q18. How does Kubernetes detect node failure?</strong></summary>

**Answer:**  
Heartbeat timeouts via Node Controller. Default ~40s before eviction.
</details>

---

## Scaling & Reliability

<details>
<summary><strong>Q19. What happens during a rolling update?</strong></summary>

**Answer:**  
Pods are gradually replaced respecting:
- maxUnavailable
- maxSurge  

Misconfigurations cause brownouts.
</details>

<details>
<summary><strong>Q20. Why do large rollouts cause outages?</strong></summary>

**Answer:**  
- Thundering herd
- Cold caches
- DB connection storms  

L7 fix: progressive delivery.
</details>

---

## Debugging Production Issues

<details>
<summary><strong>Q21. Pods restart but show no logs. Why?</strong></summary>

**Answer:**  
- Crash before logging
- OOMKill
- SIGKILL  

Check `kubectl describe pod`.
</details>

<details>
<summary><strong>Q22. What does CrashLoopBackOff actually mean?</strong></summary>

**Answer:**  
Kubernetes is backing off restart attempts. Root cause is in container exit.
</details>

<details>
<summary><strong>Q23. How do you debug DNS failures in Kubernetes?</strong></summary>

**Answer:**  
- Check CoreDNS
- Pod `/etc/resolv.conf`
- Network policies  

DNS is a common silent killer.
</details>

<details>
<summary><strong>Q24. Why is kube-dns / CoreDNS critical?</strong></summary>

**Answer:**  
Service discovery depends on it. Without DNS, microservices collapse.
</details>

---

## Security & Isolation

<details>
<summary><strong>Q25. Why are privileged containers dangerous?</strong></summary>

**Answer:**  
They can escape container isolation and compromise the host.
</details>

<details>
<summary><strong>Q26. What does PodSecurityPolicy (or replacements) protect against?</strong></summary>

**Answer:**  
- Privilege escalation
- Unsafe mounts
- Host namespace abuse
</details>

---

## L7-Level System Thinking

<details>
<summary><strong>Q27. When does Kubernetes become the bottleneck?</strong></summary>

**Answer:**  
- Large clusters (>5k nodes)
- Heavy churn
- etcd saturation  

Past this, platform simplicity matters more than features.
</details>

<details>
<summary><strong>Q28. Why do big companies shard clusters?</strong></summary>

**Answer:**  
- Failure isolation
- Control-plane scaling
- Blast radius reduction
</details>

<details>
<summary><strong>Q29. What signals indicate control-plane distress?</strong></summary>

**Answer:**  
- API latency
- etcd fsync times
- Controller lag
</details>

<details>
<summary><strong>Q30. Why is “kubectl slow” a red flag?</strong></summary>

**Answer:**  
Usually means etcd or API Server issues.
</details>

---

## Edge Cases & Real Failures

<details>
<summary><strong>Q31. What happens if etcd disk fills up?</strong></summary>

**Answer:**  
Cluster becomes read-only. Recovery is painful.
</details>

<details>
<summary><strong>Q32. Why avoid huge ConfigMaps?</strong></summary>

**Answer:**  
Stored in etcd → latency and memory pressure.
</details>

<details>
<summary><strong>Q33. Why do liveness probes cause outages?</strong></summary>

**Answer:**  
Misconfigured probes kill healthy but slow services.
</details>

<details>
<summary><strong>Q34. What’s worse: false-positive or false-negative probes?</strong></summary>

**Answer:**  
False positives — they trigger cascading restarts.
</details>

<details>
<summary><strong>Q35. Why is readiness more important than liveness?</strong></summary>

**Answer:**  
Readiness controls traffic. Liveness controls survival.
</details>

---

## Final Stretch

<details>
<summary><strong>Q36. How does Kubernetes handle clock skew?</strong></summary>

**Answer:**  
Poorly. Skew breaks TLS, leader election, leases.
</details>

<details>
<summary><strong>Q37. Why pin container images by digest?</strong></summary>

**Answer:**  
Prevents supply-chain drift.
</details>

<details>
<summary><strong>Q38. Why are init containers useful?</strong></summary>

**Answer:**  
They serialize startup dependencies cleanly.
</details>

<details>
<summary><strong>Q39. What’s the biggest Kubernetes anti-pattern?</strong></summary>

**Answer:**  
Treating it like a VM scheduler instead of a control system.
</details>

<details>
<summary><strong>Q40. What does “Kubernetes is eventually consistent” mean?</strong></summary>

**Answer:**  
Desired state converges over time, not instantly.
</details>

---

## Last 10 (Pure Interview Signal)

<details>
<summary><strong>Q41. Why do SREs fear large clusters?</strong></summary>

**Answer:**  
Small bugs scale into global outages.
</details>

<details>
<summary><strong>Q42. What’s the most common Kubernetes outage cause?</strong></summary>

**Answer:**  
Human error + rollout.
</details>

<details>
<summary><strong>Q43. Why is automation dangerous?</strong></summary>

**Answer:**  
It fails faster than humans.
</details>

<details>
<summary><strong>Q44. When should you NOT use Kubernetes?</strong></summary>

**Answer:**  
When simplicity beats orchestration.
</details>

<details>
<summary><strong>Q45. What separates L6 from L7 answers?</strong></summary>

**Answer:**  
L6 debugs incidents.  
L7 redesigns systems to prevent them.
</details>

<details>
<summary><strong>Q46. What’s your Kubernetes horror story?</strong></summary>

**Answer:**  
Interviewers want real failure experience.
</details>

<details>
<summary><strong>Q47. Why test failure intentionally?</strong></summary>

**Answer:**  
Because prod will test it for you.
</details>

<details>
<summary><strong>Q48. What’s the role of chaos engineering?</strong></summary>

**Answer:**  
Expose hidden assumptions.
</details>

<details>
<summary><strong>Q49. What metric do you trust least?</strong></summary>

**Answer:**  
CPU.
</details>

<details>
<summary><strong>Q50. What’s the SRE job, really?</strong></summary>

**Answer:**  
Reduce surprise.
</details>

## Networking, TCP/IP, Load Balancing, SDN

---

## TCP Internals

<details>
<summary><strong>Q1. Explain the TCP 3-way handshake.</strong></summary>

**Answer:**  
SYN → SYN/ACK → ACK  
Establishes sequence numbers and window sizes.  
Failure here often indicates packet drops or firewall issues.
</details>

<details>
<summary><strong>Q2. What causes TCP retransmissions?</strong></summary>

**Answer:**  
- Packet loss
- Congestion
- Receiver window exhaustion  

Retransmissions increase tail latency.
</details>

<details>
<summary><strong>Q3. Difference between latency and throughput?</strong></summary>

**Answer:**  
Latency = time for one request  
Throughput = volume over time  

High throughput systems can still be slow.
</details>

<details>
<summary><strong>Q4. What is TCP congestion control?</strong></summary>

**Answer:**  
Algorithms (CUBIC, BBR) adjust send rate based on perceived congestion to avoid collapse.
</details>

<details>
<summary><strong>Q5. Why is tail latency worse than average latency?</strong></summary>

**Answer:**  
User experience depends on slowest requests, not average.
</details>

---

## Load Balancing

<details>
<summary><strong>Q6. L4 vs L7 load balancing?</strong></summary>

**Answer:**  
- L4: fast, protocol-agnostic (TCP/UDP)
- L7: content-aware, higher latency  

Large systems often use both.
</details>

<details>
<summary><strong>Q7. Why does round-robin fail at scale?</strong></summary>

**Answer:**  
Ignores:
- Load imbalance
- Slow backends
- Connection stickiness
</details>

<details>
<summary><strong>Q8. What is consistent hashing used for?</strong></summary>

**Answer:**  
Minimizes connection churn when backend set changes.
</details>

<details>
<summary><strong>Q9. What causes uneven traffic distribution?</strong></summary>

**Answer:**  
- Long-lived connections
- Cache affinity
- Hot keys
</details>

<details>
<summary><strong>Q10. How do you detect a bad load balancer?</strong></summary>

**Answer:**  
- Rising tail latency
- Uneven backend utilization
- Increased retries
</details>

---

## DNS

<details>
<summary><strong>Q11. Why is DNS caching dangerous?</strong></summary>

**Answer:**  
Stale records cause traffic to dead endpoints.
</details>

<details>
<summary><strong>Q12. TTL tradeoffs?</strong></summary>

**Answer:**  
Low TTL = faster failover, higher query load  
High TTL = stability, slow recovery
</details>

<details>
<summary><strong>Q13. Why do microservices die when DNS fails?</strong></summary>

**Answer:**  
Service discovery depends on DNS; failures cascade quickly.
</details>

---

## Network Failures

<details>
<summary><strong>Q14. What is packet loss vs packet corruption?</strong></summary>

**Answer:**  
Loss = dropped packets  
Corruption = bad checksum (rare but worse)
</details>

<details>
<summary><strong>Q15. Why is partial network failure hardest?</strong></summary>

**Answer:**  
Some packets get through → retries, timeouts, and cascading failures.
</details>

<details>
<summary><strong>Q16. What is head-of-line blocking?</strong></summary>

**Answer:**  
One slow packet delays all following packets in the same stream.
</details>

---

## BGP & Routing (Very L7)

<details>
<summary><strong>Q17. What is BGP used for?</strong></summary>

**Answer:**  
Exchange routing information between autonomous systems.
</details>

<details>
<summary><strong>Q18. Why does BGP converge slowly?</strong></summary>

**Answer:**  
Safety over speed. Prevents routing loops.
</details>

<details>
<summary><strong>Q19. What happens during a BGP misconfiguration?</strong></summary>

**Answer:**  
Traffic blackholes or global outages (seen many times).
</details>

<details>
<summary><strong>Q20. Why do hyperscalers build private backbones?</strong></summary>

**Answer:**  
Predictable latency, cost control, and reliability.
</details>

---

## SDN (Software-Defined Networking)

<details>
<summary><strong>Q21. What is SDN?</strong></summary>

**Answer:**  
Separates control plane from data plane.
</details>

<details>
<summary><strong>Q22. Why is SDN useful?</strong></summary>

**Answer:**  
Centralized policy, rapid reconfiguration, automation.
</details>

<details>
<summary><strong>Q23. SDN failure mode?</strong></summary>

**Answer:**  
Control-plane outage impacts entire network.
</details>

---

## Debugging Networking in Prod

<details>
<summary><strong>Q24. How do you debug packet loss?</strong></summary>

**Answer:**  
- tcpdump
- interface counters
- retransmission metrics
</details>

<details>
<summary><strong>Q25. Why is ping misleading?</strong></summary>

**Answer:**  
ICMP is treated differently than TCP traffic.
</details>

<details>
<summary><strong>Q26. SYN floods — impact?</strong></summary>

**Answer:**  
Exhausts connection tables, causes denial of service.
</details>

---

## L7-Level Thinking

<details>
<summary><strong>Q27. Why retries amplify outages?</strong></summary>

**Answer:**  
They multiply load during failure.
</details>

<details>
<summary><strong>Q28. How do you design safe retries?</strong></summary>

**Answer:**  
- Exponential backoff
- Jitter
- Bounded retries
</details>

<details>
<summary><strong>Q29. What metric beats bandwidth?</strong></summary>

**Answer:**  
Tail latency.
</details>

<details>
<summary><strong>Q30. Why do networks fail silently?</strong></summary>

**Answer:**  
Packets drop without explicit errors.
</details>

---

## Final 20 (Pure Signal)

<details>
<summary><strong>Q31. Why do load balancers lie?</strong></summary>

**Answer:**  
Health checks ≠ real traffic.
</details>

<details>
<summary><strong>Q32. Why isolate control traffic?</strong></summary>

**Answer:**  
Prevents data-plane overload from killing control-plane.
</details>

<details>
<summary><strong>Q33. What is ECMP?</strong></summary>

**Answer:**  
Equal-Cost Multi-Path routing for load distribution.
</details>

<details>
<summary><strong>Q34. Why hash 5-tuples?</strong></summary>

**Answer:**  
Ensure flow consistency.
</details>

<details>
<summary><strong>Q35. What breaks long-lived connections?</strong></summary>

**Answer:**  
LB rebalancing, NAT timeouts.
</details>

<details>
<summary><strong>Q36. Why do connections stall but not drop?</strong></summary>

**Answer:**  
Dead peer detection delay.
</details>

<details>
<summary><strong>Q37. Why is UDP dangerous?</strong></summary>

**Answer:**  
No congestion control.
</details>

<details>
<summary><strong>Q38. When is UDP better than TCP?</strong></summary>

**Answer:**  
Latency-sensitive, loss-tolerant workloads.
</details>

<details>
<summary><strong>Q39. Why do proxies become bottlenecks?</strong></summary>

**Answer:**  
Connection fan-in + state.
</details>

<details>
<summary><strong>Q40. What separates L6 from L7 networking answers?</strong></summary>

**Answer:**  
L6 debugs packets.  
L7 redesigns traffic patterns.
</details>

<details>
<summary><strong>Q41–Q50. Why does networking break careers?</strong></summary>

**Answer:**  
Invisible failures, global blast radius, human error.
</details>

## Large-Scale System Design (Bigtable, LSM, Storage)

---

## Foundations

<details>
<summary><strong>Q1. What problem does Bigtable solve?</strong></summary>

**Answer:**  
Scalable, sparse, distributed key-value storage with low latency.
</details>

<details>
<summary><strong>Q2. Why not use relational databases?</strong></summary>

**Answer:**  
Schema rigidity, poor horizontal scaling.
</details>

<details>
<summary><strong>Q3. What is an LSM tree?</strong></summary>

**Answer:**  
Write-optimized storage using memtables + immutable SSTables.
</details>

---

## Write Path

<details>
<summary><strong>Q4. Describe the write path.</strong></summary>

**Answer:**  
- Write-ahead log
- Memtable
- Periodic flush to SSTable  

Durability before visibility.
</details>

<details>
<summary><strong>Q5. Why sequential writes?</strong></summary>

**Answer:**  
Faster, SSD-friendly, lower write amplification.
</details>

<details>
<summary><strong>Q6. What happens if WAL is slow?</strong></summary>

**Answer:**  
Write latency spikes → backpressure.
</details>

---

## Read Path

<details>
<summary><strong>Q7. Describe the read path.</strong></summary>

**Answer:**  
- Memtable
- Bloom filter
- SSTables (multiple levels)
</details>

<details>
<summary><strong>Q8. Why bloom filters?</strong></summary>

**Answer:**  
Avoid unnecessary disk reads.
</details>

<details>
<summary><strong>Q9. What causes read amplification?</strong></summary>

**Answer:**  
Many SSTables per key lookup.
</details>

---

## Compaction (Very L6/L7)

<details>
<summary><strong>Q10. What is compaction?</strong></summary>

**Answer:**  
Merge SSTables to reduce read amplification.
</details>

<details>
<summary><strong>Q11. Why is compaction dangerous?</strong></summary>

**Answer:**  
Consumes massive CPU and I/O.
</details>

<details>
<summary><strong>Q12. What happens if compaction falls behind?</strong></summary>

**Answer:**  
Read latency explodes → outage.
</details>

---

## Sharding & Tablets

<details>
<summary><strong>Q13. What is a tablet?</strong></summary>

**Answer:**  
A contiguous key range.
</details>

<details>
<summary><strong>Q14. Why hot tablets are bad?</strong></summary>

**Answer:**  
Single shard bottleneck.
</details>

<details>
<summary><strong>Q15. How do you fix hot shards?</strong></summary>

**Answer:**  
- Key salting
- Adaptive splitting
</details>

---

## Replication & Consistency

<details>
<summary><strong>Q16. Strong vs eventual consistency?</strong></summary>

**Answer:**  
Strong = correctness  
Eventual = availability
</details>

<details>
<summary><strong>Q17. What is quorum?</strong></summary>

**Answer:**  
Majority agreement for reads/writes.
</details>

<details>
<summary><strong>Q18. Why replication hurts latency?</strong></summary>

**Answer:**  
Network + fsync on multiple nodes.
</details>

---

## Failure Modes

<details>
<summary><strong>Q19. What happens when a node dies?</strong></summary>

**Answer:**  
Tablets reassigned; cache cold starts.
</details>

<details>
<summary><strong>Q20. What causes cascading failures?</strong></summary>

**Answer:**  
Retries + overload + slow recovery.
</details>

---

## Capacity Planning

<details>
<summary><strong>Q21. How do you size storage?</strong></summary>

**Answer:**  
Data size × replication × compaction overhead.
</details>

<details>
<summary><strong>Q22. Why is headroom mandatory?</strong></summary>

**Answer:**  
Failure recovery needs spare capacity.
</details>

---

## L7 System Judgment

<details>
<summary><strong>Q23. When would you redesign instead of tuning?</strong></summary>

**Answer:**  
When scaling costs grow superlinearly.
</details>

<details>
<summary><strong>Q24. What metric matters most?</strong></summary>

**Answer:**  
Tail latency under failure.
</details>

<details>
<summary><strong>Q25. Why are benchmarks misleading?</strong></summary>

**Answer:**  
They don’t include failures.
</details>

---

## Final Signal Questions

<details>
<summary><strong>Q26. Why do distributed systems fail?</strong></summary>

**Answer:**  
Because networks and disks lie.
</details>

<details>
<summary><strong>Q27. What separates L6 from L7 design answers?</strong></summary>

**Answer:**  
L6 scales systems.  
L7 redesigns constraints.
</details>

<details>
<summary><strong>Q28–Q50. What kills large systems?</strong></summary>

**Answer:**  
Hotspots, retries, compaction debt, and humans.
</details>


# Senior / Staff Systems Interview — Deep Dive (50 Questions)
## Large-Scale Backend, Reliability, Infra, Hands-On Systems

---

## I. Large-Scale Distributed Systems (Experience-Driven)

<details>
<summary><strong>Q1. Describe the largest distributed system you built or operated. What broke first?</strong></summary>

**Answer:**  
Strong answers include:
- Concrete scale (QPS, nodes, data size)
- The *first bottleneck* (metadata, coordination, disk, network)
- What signals revealed it  
L7 candidates explain **why it was inevitable**.
</details>

<details>
<summary><strong>Q2. What design decision did you regret 6 months later?</strong></summary>

**Answer:**  
Great answers show:
- Tradeoff made under constraints
- Why it failed at scale
- What redesign replaced it  

Blame-free, system-focused.
</details>

<details>
<summary><strong>Q3. How do you design systems to survive partial failure?</strong></summary>

**Answer:**  
- Explicit failure budgets
- Timeouts everywhere
- Idempotency
- Load shedding  

L7: failure is a *first-class requirement*.
</details>

<details>
<summary><strong>Q4. When would you choose eventual consistency over strong consistency?</strong></summary>

**Answer:**  
When availability and latency matter more than correctness *temporarily*.  
Strong answers discuss **user impact**, not theory.
</details>

<details>
<summary><strong>Q5. What causes cascading failures in distributed systems?</strong></summary>

**Answer:**  
- Retries without backoff
- Shared dependencies
- Control-plane overload  

Bonus: real incident story.
</details>

---

## II. Programming (Python / Go / Rust — Systems Perspective)

<details>
<summary><strong>Q6. How does Go’s scheduler affect tail latency?</strong></summary>

**Answer:**  
- Goroutine scheduling
- GC pauses
- Blocking syscalls  

Senior answers mention **p99 behavior**, not averages.
</details>

<details>
<summary><strong>Q7. Python: where does the GIL actually hurt in production?</strong></summary>

**Answer:**  
- CPU-bound workloads
- Thread-heavy services  

Strong answer includes *how they worked around it* (multiprocessing, async, offloading).
</details>

<details>
<summary><strong>Q8. Rust: why is it attractive for infra systems?</strong></summary>

**Answer:**  
- Memory safety
- Predictable latency
- Zero-cost abstractions  

L7 mentions **operational safety**, not syntax.
</details>

<details>
<summary><strong>Q9. What’s your approach to handling backpressure in code?</strong></summary>

**Answer:**  
- Bounded queues
- Drop strategies
- Adaptive concurrency  

Backpressure must propagate.
</details>

<details>
<summary><strong>Q10. Show how you’d debug a memory leak in a live service.</strong></summary>

**Answer:**  
- Heap profiling
- Object growth over time
- Correlate with traffic  

Language-specific tools matter.
</details>

---

## III. Containers, Kubernetes, IaC

<details>
<summary><strong>Q11. Why do Kubernetes clusters fail under high churn?</strong></summary>

**Answer:**  
- etcd write amplification
- Controller overload
- API server saturation
</details>

<details>
<summary><strong>Q12. What’s your mental model of Kubernetes?</strong></summary>

**Answer:**  
A distributed control system with eventual consistency — not a scheduler.
</details>

<details>
<summary><strong>Q13. How do you prevent Terraform from becoming dangerous?</strong></summary>

**Answer:**  
- Small plans
- Review gates
- Environment isolation  

Terraform failures scale instantly.
</details>

<details>
<summary><strong>Q14. How do you manage secrets at scale?</strong></summary>

**Answer:**  
- Short-lived credentials
- Rotation
- Least privilege  

Avoid static secrets in configs.
</details>

<details>
<summary><strong>Q15. What’s the worst Kubernetes outage you’ve seen?</strong></summary>

**Answer:**  
Interviewers want:
- Root cause
- Blast radius
- Prevention strategy
</details>

---

## IV. Schedulers & Workload Management

<details>
<summary><strong>Q16. How does a scheduler decide fairness?</strong></summary>

**Answer:**  
- Resource requests
- Priority classes
- Preemption  

Fairness vs efficiency is a tradeoff.
</details>

<details>
<summary><strong>Q17. Why do schedulers struggle with bursty workloads?</strong></summary>

**Answer:**  
Static assumptions break under dynamic load.
</details>

<details>
<summary><strong>Q18. What’s harder: scheduling CPU or memory?</strong></summary>

**Answer:**  
Memory — fragmentation, eviction cost, and unpredictability.
</details>

<details>
<summary><strong>Q19. Describe a scheduler bug you debugged.</strong></summary>

**Answer:**  
Great answers involve:
- Starvation
- Priority inversion
- Unexpected preemption
</details>

<details>
<summary><strong>Q20. How do you prevent noisy neighbors?</strong></summary>

**Answer:**  
- Isolation
- Resource quotas
- Admission control
</details>

---

## V. Observability, SLOs, Reliability

<details>
<summary><strong>Q21. What metrics do you trust the least?</strong></summary>

**Answer:**  
CPU and average latency.
</details>

<details>
<summary><strong>Q22. How do you define a good SLO?</strong></summary>

**Answer:**  
User-visible, measurable, and tied to business impact.
</details>

<details>
<summary><strong>Q23. Why do alerts fail in practice?</strong></summary>

**Answer:**  
- Too many
- Not actionable
- No ownership
</details>

<details>
<summary><strong>Q24. Tracing vs metrics — when do you use which?</strong></summary>

**Answer:**  
Metrics for detection, tracing for diagnosis.
</details>

<details>
<summary><strong>Q25. What causes alert fatigue?</strong></summary>

**Answer:**  
Alerts without consequences or actions.
</details>

---

## VI. Improving Efficiency & Developer Velocity

<details>
<summary><strong>Q26. Describe a change that reduced infra cost significantly.</strong></summary>

**Answer:**  
Strong answers include:
- Measurement
- Hypothesis
- Sustained savings
</details>

<details>
<summary><strong>Q27. How do you measure developer velocity?</strong></summary>

**Answer:**  
- Lead time
- Failure recovery
- Deployment frequency
</details>

<details>
<summary><strong>Q28. Why do internal platforms fail?</strong></summary>

**Answer:**  
They optimize for infra teams, not users.
</details>

<details>
<summary><strong>Q29. How do you safely remove legacy systems?</strong></summary>

**Answer:**  
- Traffic shadowing
- Gradual decommission
- Strong rollback
</details>

<details>
<summary><strong>Q30. What’s your approach to reducing toil?</strong></summary>

**Answer:**  
Eliminate root causes, not automate bad processes.
</details>

---

## VII. Hands-On Systems Debugging

<details>
<summary><strong>Q31. A service is slow, CPU is low, memory is fine. What now?</strong></summary>

**Answer:**  
Check:
- I/O wait
- Lock contention
- Network latency
</details>

<details>
<summary><strong>Q32. A host is up but unreachable. Walk me through debugging.</strong></summary>

**Answer:**  
- Network path
- Firewall rules
- Kernel logs
</details>

<details>
<summary><strong>Q33. How do you debug DNS failures in Kubernetes?</strong></summary>

**Answer:**  
- Check CoreDNS
- Pod `/etc/resolv.conf`
- Network policies  

DNS is a common silent killer.
</details>

<details>
<summary><strong>Q24. Why is kube-dns / CoreDNS critical?</strong></summary>

**Answer:**  
Service discovery depends on it. Without DNS, microservices collapse.
</details>

---

## Security & Isolation

<details>
<summary><strong>Q25. Why are privileged containers dangerous?</strong></summary>

**Answer:**  
They can escape container isolation and compromise the host.
</details>

<details>
<summary><strong>Q26. What does PodSecurityPolicy (or replacements) protect against?</strong></summary>

**Answer:**  
- Privilege escalation
- Unsafe mounts
- Host namespace abuse
</details>

---

## L7-Level System Thinking

<details>
<summary><strong>Q27. When does Kubernetes become the bottleneck?</strong></summary>

**Answer:**  
- Large clusters (>5k nodes)
- Heavy churn
- etcd saturation  

Past this, platform simplicity matters more than features.
</details>

<details>
<summary><strong>Q28. Why do big companies shard clusters?</strong></summary>

**Answer:**  
- Failure isolation
- Control-plane scaling
- Blast radius reduction
</details>

<details>
<summary><strong>Q29. What signals indicate control-plane distress?</strong></summary>

**Answer:**  
- API latency
- etcd fsync times
- Controller lag
</details>

<details>
<summary><strong>Q30. Why is “kubectl slow” a red flag?</strong></summary>

**Answer:**  
Usually means etcd or API Server issues.
</details>

---

## Edge Cases & Real Failures

<details>
<summary><strong>Q31. What happens if etcd disk fills up?</strong></summary>

**Answer:**  
Cluster becomes read-only. Recovery is painful.
</details>

<details>
<summary><strong>Q32. Why avoid huge ConfigMaps?</strong></summary>

**Answer:**  
Stored in etcd → latency and memory pressure.
</details>

<details>
<summary><strong>Q33. Why do liveness probes cause outages?</strong></summary>

**Answer:**  
Misconfigured probes kill healthy but slow services.
</details>

<details>
<summary><strong>Q34. What’s worse: false-positive or false-negative probes?</strong></summary>

**Answer:**  
False positives — they trigger cascading restarts.
</details>

<details>
<summary><strong>Q35. Why is readiness more important than liveness?</strong></summary>

**Answer:**  
Readiness controls traffic. Liveness controls survival.
</details>

---

## Final Stretch

<details>
<summary><strong>Q36. How does Kubernetes handle clock skew?</strong></summary>

**Answer:**  
Poorly. Skew breaks TLS, leader election, leases.
</details>

<details>
<summary><strong>Q37. Why pin container images by digest?</strong></summary>

**Answer:**  
Prevents supply-chain drift.
</details>

<details>
<summary><strong>Q38. Why are init containers useful?</strong></summary>

**Answer:**  
They serialize startup dependencies cleanly.
</details>

<details>
<summary><strong>Q39. What’s the biggest Kubernetes anti-pattern?</strong></summary>

**Answer:**  
Treating it like a VM scheduler instead of a control system.
</details>

<details>
<summary><strong>Q40. What does “Kubernetes is eventually consistent” mean?</strong></summary>

**Answer:**  
Desired state converges over time, not instantly.
</details>

---

## Last 10 (Pure Interview Signal)

<details>
<summary><strong>Q41. Why do SREs fear large clusters?</strong></summary>

**Answer:**  
Small bugs scale into global outages.
</details>

<details>
<summary><strong>Q42. What’s the most common Kubernetes outage cause?</strong></summary>

**Answer:**  
Human error + rollout.
</details>

<details>
<summary><strong>Q43. Why is automation dangerous?</strong></summary>

**Answer:**  
It fails faster than humans.
</details>

<details>
<summary><strong>Q44. When should you NOT use Kubernetes?</strong></summary>

**Answer:**  
When simplicity beats orchestration.
</details>

<details>
<summary><strong>Q45. What separates L6 from L7 answers?</strong></summary>

**Answer:**  
L6 debugs incidents.  
L7 redesigns systems to prevent them.
</details>

<details>
<summary><strong>Q46. What’s your Kubernetes horror story?</strong></summary>

**Answer:**  
Interviewers want real failure experience.
</details>

<details>
<summary><strong>Q47. Why test failure intentionally?</strong></summary>

**Answer:**  
Because prod will test it for you.
</details>

<details>
<summary><strong>Q48. What’s the role of chaos engineering?</strong></summary>

**Answer:**  
Expose hidden assumptions.
</details>

<details>
<summary><strong>Q49. What metric do you trust least?</strong></summary>

**Answer:**  
CPU.
</details>

<details>
<summary><strong>Q50. What’s the SRE job, really?</strong></summary>

**Answer:**  
Reduce surprise.
</details>
