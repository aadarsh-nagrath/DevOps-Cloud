# Retail Peak, Trading Platform, Policy-as-Code & FinOps Rounds — Interview Questions & Answers

> Part of the [Interview Questions](./README.md) hub. Four senior three-round loops (system design → RCA and troubleshooting → leadership and judgement), each set in a specific industry: a retailer with thousands of stores, a trading/brokerage platform with a daily market-open spike, a platform-security team running policy as code, and a FinOps mandate to cut the cloud bill. They follow the same format as the fintech/UPI loop in [39 FT-1–FT-14](./39-ansible-aws-fintech-production-scenarios-qna.md), which covers many related ideas (peak capacity, retries amplifying load, incident command). The rest of the same question lists is in [46](./46-ecs-pods-cloud-senior-scenarios-gap-fill-qna.md).

**How to answer these loops:** design questions want *clarifying questions first*, then a layered design with explicit trade-offs. RCA questions want *mitigate first, then diagnose*, with the exact signals you'd check. Leadership questions want a *real example* (STAR) plus the principle you took away.

## Already answered elsewhere
| Set | Question | Where |
|---|---|---|
| Trading R2 | A deploy the night before causes trouble only under peak load | [39 CI-3](./39-ansible-aws-fintech-production-scenarios-qna.md), [28 Q21](./28-production-scenarios-rapid-round-qna.md) |
| Trading R2 | A partner's API slows down and requests queue | [39 FT-7](./39-ansible-aws-fintech-production-scenarios-qna.md) (retries amplifying load, circuit breakers, shedding) |
| Policy R2 | A leaked credential is found in a public repo: the first hour | [12 Q21](./12-security-devsecops-qna.md), [12 Q13](./12-security-devsecops-qna.md) |
| FinOps R1 | Cut the bill by 40% in a quarter: where to start | [27 Q7](./27-cloud-architecture-scenarios-qna.md), [42 Q08](./42-system-design-staff-sre-qna.md), [20 Q22](./20-devops-roadmap-gap-fill-qna.md) |
| FinOps R1 | Right-sizing requests and limits | [20 Q18](./20-devops-roadmap-gap-fill-qna.md) (VPA recommendations, percentile-based sizing); the trust problem is covered in [FO-3](#fo-3-how-do-you-right-size-requests-and-limits-when-nobody-trusts-the-numbers) below |
| FinOps R1 | What data transfer costs, and how to cut it | [36 Q47](./36-aws-networking-deep-dive-qna.md) (NAT, cross-AZ, endpoints, CloudFront) |

---

## Table of Contents
**Part 1 — Retail: holiday peak across thousands of stores**

- [RT-1. Design infrastructure for a holiday sale where traffic goes from 1x to 15x, across thousands of stores and online.](#rt-1-design-infrastructure-for-a-holiday-sale-where-traffic-goes-from-1x-to-15x-across-thousands-of-stores-and-online)
- [RT-2. How would you design an omnichannel inventory system that stays consistent between stores and the website?](#rt-2-how-would-you-design-an-omnichannel-inventory-system-that-stays-consistent-between-stores-and-the-website)
- [RT-3. How would you roll out a change to thousands of store systems without disrupting checkout?](#rt-3-how-would-you-roll-out-a-change-to-thousands-of-store-systems-without-disrupting-checkout)
- [RT-4. Design a capacity planning process for peak season that avoids both outages and wasteful overspend.](#rt-4-design-a-capacity-planning-process-for-peak-season-that-avoids-both-outages-and-wasteful-overspend)
- [RT-5. Checkout latency rises 20 minutes into a flash sale. What are your first moves?](#rt-5-checkout-latency-rises-20-minutes-into-a-flash-sale-what-are-your-first-moves)
- [RT-6. A store's point-of-sale systems lose connection to the central services. How do you keep them working?](#rt-6-a-stores-point-of-sale-systems-lose-connection-to-the-central-services-how-do-you-keep-them-working)
- [RT-7. Inventory shows items in stock that aren't. How do you trace where the data diverged?](#rt-7-inventory-shows-items-in-stock-that-arent-how-do-you-trace-where-the-data-diverged)
- [RT-8. A cache failure sends a traffic stampede to the database. How do you contain it and prevent it?](#rt-8-a-cache-failure-sends-a-traffic-stampede-to-the-database-how-do-you-contain-it-and-prevent-it)
- [RT-9. A change deployed to 100 stores works, but fails at 1,000. What differs at scale?](#rt-9-a-change-deployed-to-100-stores-works-but-fails-at-1000-what-differs-at-scale)
- [RT-10. How do you run a code freeze for peak season while still handling urgent fixes?](#rt-10-how-do-you-run-a-code-freeze-for-peak-season-while-still-handling-urgent-fixes)
- [RT-11. Tell me about an outage during a high-revenue event. What did the first 15 minutes look like?](#rt-11-tell-me-about-an-outage-during-a-high-revenue-event-what-did-the-first-15-minutes-look-like)
- [RT-12. How do you prepare teams so that nobody is learning the runbook on the day?](#rt-12-how-do-you-prepare-teams-so-that-nobody-is-learning-the-runbook-on-the-day)
- [RT-13. How do you decide which features to turn off to protect revenue paths?](#rt-13-how-do-you-decide-which-features-to-turn-off-to-protect-revenue-paths)

**Part 2 — Trading platform: the predictable market-open spike**

- [TR-1. Traffic goes from near zero to peak in 60 seconds every trading day. How do you design for a spike you can predict to the minute?](#tr-1-traffic-goes-from-near-zero-to-peak-in-60-seconds-every-trading-day-how-do-you-design-for-a-spike-you-can-predict-to-the-minute)
- [TR-2. You can't autoscale fast enough. What do you pre-provision, and how do you test it?](#tr-2-you-cant-autoscale-fast-enough-what-do-you-pre-provision-and-how-do-you-test-it)
- [TR-3. How would you serve millions of read-heavy quote requests without hammering the database?](#tr-3-how-would-you-serve-millions-of-read-heavy-quote-requests-without-hammering-the-database)
- [TR-4. Design a PostgreSQL setup for heavy reads and strict correctness on orders.](#tr-4-design-a-postgresql-setup-for-heavy-reads-and-strict-correctness-on-orders)
- [TR-5. How do you design status and incident communication when users are anxious about their money?](#tr-5-how-do-you-design-status-and-incident-communication-when-users-are-anxious-about-their-money)
- [TR-6. Order latency spikes at exactly 9:16 AM. How do you investigate afterwards?](#tr-6-order-latency-spikes-at-exactly-916-am-how-do-you-investigate-afterwards)
- [TR-7. The database connection pool is exhausted at market open. What do you change?](#tr-7-the-database-connection-pool-is-exhausted-at-market-open-what-do-you-change)
- [TR-8. A Redis node fails during market hours. What's the failover plan, and what data can you lose?](#tr-8-a-redis-node-fails-during-market-hours-whats-the-failover-plan-and-what-data-can-you-lose)
- [TR-9. You have a small team and a strict no-downtime window. How do you decide what to automate?](#tr-9-you-have-a-small-team-and-a-strict-no-downtime-window-how-do-you-decide-what-to-automate)
- [TR-10. How do you decide to delay a release because of market volatility?](#tr-10-how-do-you-decide-to-delay-a-release-because-of-market-volatility)
- [TR-11. Tell me about keeping a system simple when pressure says to add more.](#tr-11-tell-me-about-keeping-a-system-simple-when-pressure-says-to-add-more)
- [TR-12. How do you run on-call fairly when the critical window is the same every day?](#tr-12-how-do-you-run-on-call-fairly-when-the-critical-window-is-the-same-every-day)

**Part 3 — Policy-as-code and platform security**

- [PC-1. Describe a Kyverno or Gatekeeper policy that blocks pods running as root. How do you roll it out without breaking teams?](#pc-1-describe-a-kyverno-or-gatekeeper-policy-that-blocks-pods-running-as-root-how-do-you-roll-it-out-without-breaking-teams)
- [PC-2. A new admission policy blocks 30% of deployments on day one. What went wrong in the rollout?](#pc-2-a-new-admission-policy-blocks-30-of-deployments-on-day-one-what-went-wrong-in-the-rollout)
- [PC-3. How do you test policies before enforcing them: audit mode, dry runs, CI checks?](#pc-3-how-do-you-test-policies-before-enforcing-them-audit-mode-dry-runs-ci-checks)
- [PC-4. How do you prove to an auditor that every production workload follows the policy?](#pc-4-how-do-you-prove-to-an-auditor-that-every-production-workload-follows-the-policy)
- [PC-5. A pod can reach a database it shouldn't. How do you trace how?](#pc-5-a-pod-can-reach-a-database-it-shouldnt-how-do-you-trace-how)
- [PC-6. mTLS handshakes fail after a certificate rotation. What do you check?](#pc-6-mtls-handshakes-fail-after-a-certificate-rotation-what-do-you-check)
- [PC-7. A policy engine outage blocks every deployment. How was this avoidable?](#pc-7-a-policy-engine-outage-blocks-every-deployment-how-was-this-avoidable)
- [PC-8. Latency rises after enabling a service mesh. How do you find out why?](#pc-8-latency-rises-after-enabling-a-service-mesh-how-do-you-find-out-why)
- [PC-9. Security wants strict controls, and developers want speed. How do you mediate?](#pc-9-security-wants-strict-controls-and-developers-want-speed-how-do-you-mediate)
- [PC-10. Tell me about a policy you removed.](#pc-10-tell-me-about-a-policy-you-removed)
- [PC-11. How do you build trust with teams who see you as the blocker?](#pc-11-how-do-you-build-trust-with-teams-who-see-you-as-the-blocker)

**Part 4 — FinOps: cut the cloud bill without breaking things**

- [FO-1. How do you find which team or service is responsible for each rupee of spend?](#fo-1-how-do-you-find-which-team-or-service-is-responsible-for-each-rupee-of-spend)
- [FO-2. Which workloads can safely run on Spot, and how do you handle interruptions?](#fo-2-which-workloads-can-safely-run-on-spot-and-how-do-you-handle-interruptions)
- [FO-3. How do you right-size requests and limits when nobody trusts the numbers?](#fo-3-how-do-you-right-size-requests-and-limits-when-nobody-trusts-the-numbers)
- [FO-4. After consolidation, p99 latency doubled. How do you find the cause?](#fo-4-after-consolidation-p99-latency-doubled-how-do-you-find-the-cause)
- [FO-5. Spot interruptions took out a whole tier at once. How was this avoidable?](#fo-5-spot-interruptions-took-out-a-whole-tier-at-once-how-was-this-avoidable)
- [FO-6. Costs spike every month-end. How do you investigate?](#fo-6-costs-spike-every-month-end-how-do-you-investigate)
- [FO-7. Autoscaling oscillates, scaling up and down every 5 minutes. What do you tune?](#fo-7-autoscaling-oscillates-scaling-up-and-down-every-5-minutes-what-do-you-tune)
- [FO-8. Dev environments cost more than production. What's your plan?](#fo-8-dev-environments-cost-more-than-production-whats-your-plan)
- [FO-9. A team refuses to give up over-provisioned capacity. How do you handle it?](#fo-9-a-team-refuses-to-give-up-over-provisioned-capacity-how-do-you-handle-it)
- [FO-10. How do you show savings that the CFO believes?](#fo-10-how-do-you-show-savings-that-the-cfo-believes)
- [FO-11. Tell me about a saving you declined because of the risk.](#fo-11-tell-me-about-a-saving-you-declined-because-of-the-risk)
- [FO-12. How do you make cost part of engineering culture, not a quarterly panic?](#fo-12-how-do-you-make-cost-part-of-engineering-culture-not-a-quarterly-panic)

---

## Part 1 — Retail: holiday peak across thousands of stores

**Round 1: Systems & Design**

### RT-1. Design infrastructure for a holiday sale where traffic goes from 1x to 15x, across thousands of stores and online.
**Clarify first:** which paths must never fail (checkout, payments, store POS), what's the peak shape (a midnight launch vs a full-day rise), and how much is known in advance (it's a scheduled event, so most of it is predictable).

**Design:**
1. **Separate the critical path.** Browse, search and recommendations can degrade; cart, checkout, payments, inventory reservation and POS cannot. Give the critical path its own capacity, autoscaling, databases or pools, and rate limits (bulkheads), so a browse spike can't starve checkout.
2. **Absorb read traffic at the edge.** CDN for static assets, product pages and images (with long TTLs and stale-while-revalidate), and cached catalog/price APIs. Most of the 15x is reads, so the origin should only see a small fraction.
3. **Pre-scale, don't rely on reactive autoscaling.** Raise minimum capacity (ASG minimums, HPA `minReplicas`, node headroom) hours before the event, pre-warm load balancers if needed, check service quotas, and reserve capacity (On-Demand Capacity Reservations) for the critical tier. Autoscaling covers the error in the forecast, not the forecast itself.
4. **Data tier:** read replicas and caches for reads; the write path (orders, payments) sized for peak with connection pooling; inventory reservations designed for contention on hot SKUs ([RT-2](#rt-2-how-would-you-design-an-omnichannel-inventory-system-that-stays-consistent-between-stores-and-the-website)).
5. **Queue what doesn't need to be synchronous:** order confirmation emails, loyalty points, analytics events, ERP sync go through queues with consumers that can lag.
6. **Admission control:** a **virtual waiting room** for drops and launches, rate limits per client, and bot protection (WAF, bot control), since bots are a large part of sale-day traffic.
7. **Stores:** POS keeps working offline ([RT-6](#rt-6-a-stores-point-of-sale-systems-lose-connection-to-the-central-services-how-do-you-keep-them-working)), and stores don't all hit central services at once (stagger sync jobs, jitter).
8. **Degradation switches:** feature flags to turn off expensive non-critical features ([RT-13](#rt-13-how-do-you-decide-which-features-to-turn-off-to-protect-revenue-paths)).
9. **Prove it:** load test the full path at 15x plus margin (say 20x) weeks ahead, game days for failures during peak, and a change freeze around the event ([RT-10](#rt-10-how-do-you-run-a-code-freeze-for-peak-season-while-still-handling-urgent-fixes)). See also [27 Q17](./27-cloud-architecture-scenarios-qna.md) (flash sale) and [39 FT-1](./39-ansible-aws-fintech-production-scenarios-qna.md).

---

### RT-2. How would you design an omnichannel inventory system that stays consistent between stores and the website?
**The core tension:** stores sell physical stock offline in real time, the website sells the same stock, and the network between them is unreliable. Perfect global consistency would mean stores stop selling when the link is down, which is unacceptable. So: **eventually consistent availability, strongly consistent reservations, and a safety buffer.**

**Design:**
1. **One system of record per stock pool.** Each store's stock is owned by that store's system (it can sell without the center); warehouse/DC stock is owned centrally. The central inventory service keeps an aggregated, near-real-time view.
2. **Every change is an event:** sale, return, receipt, transfer, adjustment, online reservation. Stores publish events (store-and-forward when offline) to a central stream (Kafka/Kinesis) with an idempotency key and a per-SKU-per-location sequence number, so duplicates and reordering are handled.
3. **Available-to-promise (ATP)** = on hand − reserved − **safety stock**. The website sells from ATP, not raw on-hand. Safety stock per SKU/store covers sync lag and shrinkage; it's higher for fast movers and for stores with poor connectivity.
4. **Online orders reserve stock** with a strongly consistent, atomic decrement (conditional update in the DB, e.g. `UPDATE ... SET reserved = reserved + 1 WHERE available > 0`) and a TTL on unpaid reservations. For ship-from-store and click-and-collect, the store confirms the pick; if it can't, the order is re-routed.
5. **Hot SKUs on sale day:** shard counters or pre-allocate stock buckets so one row doesn't become a lock hotspot.
6. **Reconciliation:** periodic cycle counts and nightly full snapshots from stores are compared with the event-derived totals, and differences become adjustment events. This catches lost events and real shrinkage.
7. **Visibility:** freshness metrics per store ("last event received 14 min ago"), and lower ATP automatically when a store's data is stale.

The key line: *"Overselling risk is a business parameter (safety stock) rather than a pure technical guarantee. We make the reservation step strongly consistent and the availability view eventually consistent, and we measure how stale it is."*

---

### RT-3. How would you roll out a change to thousands of store systems without disrupting checkout?
1. **Pull, not push:** store devices run an agent that checks a central release service and downloads updates from a nearby cache or CDN, so the center doesn't have to reach every store and stores that are offline pick it up later.
2. **Rings/waves:** lab stores → a few pilot stores (staff aware) → ~1% → 10% → 50% → 100%, with a bake time and automated health gates between waves. Choose waves that cover hardware models, OS versions, regions and store formats early, because rare combinations are where it breaks ([RT-9](#rt-9-a-change-deployed-to-100-stores-works-but-fails-at-1000-what-differs-at-scale)).
3. **Install outside trading hours,** per store time zone, and never while a transaction is in progress. Lanes in one store update one at a time, so the store always has working tills.
4. **Health signals per store:** transactions per hour vs the same hour last week, payment success rate, app crash rate, sync lag. A wave stops automatically if any pilot store regresses.
5. **Instant rollback locally:** keep the previous version on the device (A/B partitions or side-by-side install), so rollback doesn't need a download. Feature flags for new behaviour, so code can ship dark and be enabled per store.
6. **Backward compatibility:** the central APIs must support at least N-1 and N store versions at the same time, since the rollout takes days or weeks.
7. **Throttle downloads** so thousands of stores don't saturate store links or the origin at the same moment.

---

### RT-4. Design a capacity planning process for peak season that avoids both outages and wasteful overspend.
1. **Forecast demand from business inputs,** not only last year's graphs: marketing calendar, expected orders per hour at peak, store count, new channels. Translate business metrics into technical ones per service (orders/s → API RPS → DB writes/s).
2. **Know each service's capacity per unit:** load test to find the throughput per Pod, instance and DB size at the latency SLO. Then capacity needed = forecast peak × safety margin (e.g. 1.3–1.5x) ÷ per-unit capacity.
3. **Find the non-elastic limits:** databases, third-party APIs (payment gateway TPS limits), licences, service quotas, NAT and network limits. These need action weeks ahead.
4. **Time-box the extra capacity:** scheduled scale-up a day before, scale-down after; On-Demand Capacity Reservations only for the event window; don't buy long-term commitments for a two-week peak.
5. **Validate with a full-scale load test** a few weeks out, and fix what breaks.
6. **During the event:** dashboards comparing forecast vs actual, with pre-agreed triggers to add capacity.
7. **After:** compare actual vs forecast and the cost per order, and feed it into next year.

Spend is controlled by keeping peak capacity temporary and targeted (critical path only), and by measuring utilisation during the event. See [39 FT-4](./39-ansible-aws-fintech-production-scenarios-qna.md) for predictable vs unpredictable peaks.

---

**Round 2: RCA & Troubleshooting**

### RT-5. Checkout latency rises 20 minutes into a flash sale. What are your first moves?
"20 minutes in" suggests something **accumulating**, not an instant capacity wall: pools filling, queues growing, caches expiring, a hot row, memory or disk filling.

**First 5 minutes (stabilise):**
- Declare the incident, put the waiting room or rate limits on if they aren't already, and turn off non-critical features to free capacity for checkout ([RT-13](#rt-13-how-do-you-decide-which-features-to-turn-off-to-protect-revenue-paths)).
- If anything was changed recently (a deploy, a config change, a pricing update), roll it back.

**Then find the bottleneck, following the request:**
1. **Traces** of slow checkouts: which span grew? Payment gateway, inventory reservation, DB, cart service?
2. **Saturation signals:** DB connection pool wait time, DB CPU and **lock waits** (hot SKU rows being decremented by everyone at once), thread pools, queue depth.
3. **Accumulation:** cache hit ratio dropping (TTLs set at the start of the sale all expiring together, [RT-8](#rt-8-a-cache-failure-sends-a-traffic-stampede-to-the-database-how-do-you-contain-it-and-prevent-it)), memory growth and GC, disk filling with logs, autoscaling at its max, Pods being OOMKilled.
4. **Downstream:** the payment provider's latency and error rate; retries from the app multiplying load.

**Mitigations by cause:** scale the saturated tier if it scales; for DB lock contention, move the hot SKU to a sharded counter or reserve in batches; for a slow payment provider, route to a secondary provider if you have one, and shorten timeouts with fewer retries.

---

### RT-6. A store's point-of-sale systems lose connection to the central services. How do you keep them working?
The answer is designed in advance: **offline-first POS.**

- **Local store server or each till holds what it needs to sell:** product catalog, prices and promotions (synced regularly), tax rules, a local transaction journal.
- **Sales continue locally** and are written to a durable local queue (**store-and-forward**). When the link returns, they're uploaded with idempotency keys, so a retry never double-counts.
- **Card payments:** many terminals talk to the payment processor directly over a separate path (e.g. LTE backup). If that's down too, **offline authorisation** within risk limits (floor limits per transaction and per store), accepted as a known business risk; or cash only.
- **What degrades:** loyalty lookups, gift card balance checks, online order pickups, and real-time stock checks are unavailable or work from cached data; staff have a clear fallback procedure.
- **Network resilience:** dual WAN (broadband plus LTE/5G failover), SD-WAN.
- **On reconnect:** throttle the upload backlog (with jitter across stores) so thousands of stores reconnecting after a regional outage don't overwhelm the center; reconcile totals per store and per day.
- **Monitoring:** central alerting on "store X hasn't synced for N minutes" and on offline-mode transactions.

---

### RT-7. Inventory shows items in stock that aren't. How do you trace where the data diverged?
1. **Pick specific examples:** SKU, store, the time it was noticed, the physical count vs the system count.
2. **Rebuild that SKU's history from the event log:** every sale, return, receipt, transfer and adjustment for that SKU at that store, with source timestamps and sequence numbers. Compare the computed balance with what each system shows at each step: store system → event stream → central inventory DB → cache → website.
3. **Find the first point of divergence.** Typical causes:
| Where | Cause |
|---|---|
| Store | Sales made offline not uploaded yet (store-and-forward backlog), till clock wrong, a sale voided incorrectly |
| Transport | Events lost (producer didn't retry, DLQ with unprocessed messages), duplicates processed twice (missing idempotency), out-of-order processing (a "set quantity" snapshot applied after a later sale) |
| Central | A consumer lagging, a failed batch job, a code bug in a specific event type (e.g. returns of bundled items) |
| Cache / website | Stale cache entry not invalidated, CDN caching an availability response |
| Physical | Shrinkage (theft, damage), mis-scans, items in the wrong location: the system was "right" about what it was told |
4. **Check how widespread it is:** run the same reconciliation for all SKUs at that store and a sample of stores. One store → that store's sync; one event type → a code path; everywhere since a date → a deploy.
5. **Fix:** correct the data with adjustment events (never edit totals silently), fix the cause, and add **continuous reconciliation** with alerts on divergence above a threshold plus freshness metrics.

---

### RT-8. A cache failure sends a traffic stampede to the database. How do you contain it and prevent it?
**Contain (minutes):**
- **Shed load at the edge:** rate limits, waiting room, serve stale content from the CDN (`stale-if-error`), turn off cache-dependent non-critical features.
- **Protect the database:** reduce app concurrency to the DB (smaller pools, or temporarily scale *down* the number of app replicas hitting it), kill runaway queries, route reads to replicas.
- **Bring the cache back carefully:** a cold cache plus full traffic just repeats the stampede. Warm the hottest keys first (from a list or a replica), then let traffic back gradually.

**Prevent:**
- **Request coalescing / single-flight:** only one request per key goes to the DB on a miss; the others wait for that result.
- **Stale-while-revalidate:** serve the old value while one background request refreshes it.
- **TTL jitter:** randomise expiry so keys don't all expire together; **probabilistic early refresh** for hot keys.
- **Cache HA:** replicas with automatic failover (ElastiCache Multi-AZ), cluster mode so losing one node loses only part of the keyspace, and a small in-process cache in front of Redis for the hottest keys.
- **Circuit breaker on the DB path** that returns degraded responses when the DB is saturated, instead of piling on.
- **Capacity planning that assumes a cold cache:** know how much traffic the DB can take without the cache, and make sure the load shedding kicks in before that.
- Test it: kill the cache in a game day under load. See [17 Q16–Q17](./17-messaging-caching-distributed-systems-qna.md).

---

### RT-9. A change deployed to 100 stores works, but fails at 1,000. What differs at scale?
| What changes at 10x | Example |
|---|---|
| **Load on shared central services** | 1,000 stores downloading the update, re-syncing catalogs or calling a new API at the same time: origin bandwidth, API rate limits, DB connections, license server |
| **Synchronisation** | Everything scheduled at the same time (midnight local, or worse, the same UTC minute): a thundering herd. Needs jitter |
| **Diversity** | The first 100 were mostly the same hardware/OS/store format. The next 900 include old till models, a different printer driver, a region with different tax rules, stores on satellite links, unusual configs |
| **Rare events become certain** | A 0.5% failure is invisible in 100 stores but hits 5 at 1,000, and at 5,000 it's 25 stores and a support queue |
| **Data volume** | Bigger catalogs in flagship stores, larger local databases, longer migrations |
| **Operations** | Manual steps that worked for 100 don't scale; the support team gets more calls than it can take |
| **Time zones** | "Outside trading hours" is a different time for each region |
| **Limits** | Hard limits reached: IP pools, certificate counts, connection limits, quotas, queue partitions |

**How to catch it earlier:** choose early waves to cover diversity, not just size; load-test central services at full-fleet scale (simulate 1,000+ clients); add jitter to every scheduled action; and use per-wave health gates that compare failure *rates*, not counts.

---

**Round 3: Leadership & Judgement**

### RT-10. How do you run a code freeze for peak season while still handling urgent fixes?
- **Define the freeze precisely:** dates (from a few days before peak until after the returns spike), scope (production changes to customer-facing and store systems), and what's exempt: security fixes, fixes for incidents, and pre-approved low-risk changes like feature flag flips and scaling actions.
- **Avoid the pre-freeze rush:** a soft cut-off a week before, so last-minute big releases don't go out the night before the freeze.
- **Enforce it in tooling:** the deploy pipeline or GitOps tool checks a freeze calendar and requires an exception approval.
- **Exception process that's fast but serious:** a short form (what breaks without this fix, blast radius, rollback plan, test evidence), approval by a named on-call engineering lead plus the business owner, deployed through the **normal pipeline with all tests**, by the owning team, during a quiet hour, with someone watching the metrics. Every exception is logged and reviewed after peak.
- **Keep shipping to non-prod** during the freeze so the post-freeze release isn't a giant risky batch; thaw gradually.
- **Use the time:** run game days, review runbooks, and do load tests.

---

### RT-11. Tell me about an outage during a high-revenue event. What did the first 15 minutes look like?
Use STAR, and make the first 15 minutes concrete. Example structure:

- **Situation:** "Black Friday morning, checkout error rate went from 0.3% to 12% at 09:05, ten minutes after traffic peaked."
- **0–3 min:** alert fired on the checkout SLO burn rate. I acknowledged, opened the incident channel and bridge, declared SEV1, and took the **incident commander** role. One engineer took ops investigation, one took communications (status updates to the business every 15 minutes).
- **3–8 min:** checked "what changed": a pricing config push at 08:55. Dashboards showed the payment service's DB connection pool saturated. Decision: roll back the config (fast, safe) rather than debug it live. Turned on the waiting room to cap traffic.
- **8–15 min:** error rate dropped to 1% after the rollback; remaining errors came from retries backed up in a queue, which drained. Confirmed recovery against the SLO before saying "mitigated".
- **Result:** ~14 minutes of degraded checkout, estimated lost revenue X.
- **Learning (the most important part):** the config change bypassed the freeze because config wasn't classed as "code"; we put config changes into the same pipeline and freeze rules, and added a canary for config pushes.

What interviewers listen for: you **mitigated before diagnosing**, roles were clear, communication was regular, and the follow-up changed the *system*, not just the people. See [13 Q12](./13-sre-incident-loadbalancing-servicemesh-qna.md) and [39 FT-11](./39-ansible-aws-fintech-production-scenarios-qna.md).

---

### RT-12. How do you prepare teams so that nobody is learning the runbook on the day?
- **Runbooks that are executable:** short, step-by-step, with the exact commands, dashboards and links; tested by someone *other than* the author; automated where possible (a button or script instead of 12 steps).
- **Game days before peak:** simulate the likely failures (payment provider slow, cache down, a store region offline, DB failover) under realistic load, with the people who will be on call. Rotate who leads.
- **Peak readiness review per service:** owner, dashboards, alerts, scaling limits, dependencies, degradation flags, and rollback steps, signed off weeks ahead.
- **Practise the decisions, not only the commands:** "at what error rate do we turn the waiting room on?" Agreed in advance, written down.
- **Staffing plan:** who is on call, who is the incident commander, escalation contacts at vendors (payment providers, CDN, cloud TAM), war room schedule, and enough rest between shifts.
- **Incident roles practised in normal incidents** throughout the year, so it's routine on the big day.
- **Afterwards:** every gap found in a game day becomes a tracked action item before the event.

---

### RT-13. How do you decide which features to turn off to protect revenue paths?
1. **Map features to revenue and cost:** for each feature, what it contributes to conversion vs what it costs in capacity and risk on the critical dependencies (DB, cache, payment path). Recommendations, personalised search, reviews, real-time stock badges, wishlists and heavy analytics often cost a lot and contribute little at peak.
2. **Classify in advance** (with product and business owners, not during the incident):
   - **Never off:** browse catalog, cart, checkout, payment, order confirmation, POS.
   - **Degrade:** search (fall back to simpler search), images (lower resolution), stock (show "in stock" from cached data).
   - **Off first:** recommendations, reviews, personalisation, non-essential third-party scripts, batch jobs, internal reporting during the peak hours.
3. **Build the switches beforehand:** feature flags or config that take effect in seconds, each tested in a game day.
4. **Define triggers:** e.g. "if checkout p99 > 2 s for 5 minutes or DB CPU > 80%, turn off tier-3 features". Who can decide: the incident commander, without a meeting.
5. **Measure the effect** after turning something off, and turn features back on gradually when the pressure is gone.

The fintech equivalent (disabling a payment method) is [39 FT-12](./39-ansible-aws-fintech-production-scenarios-qna.md).

---

## Part 2 — Trading platform: the predictable market-open spike

**Round 1: Technical Assessment & System Design**

### TR-1. Traffic goes from near zero to peak in 60 seconds every trading day. How do you design for a spike you can predict to the minute?
**Principle: don't autoscale into a known spike; be at peak capacity *before* it starts.** Reactive scaling takes minutes; the spike takes seconds.

1. **Scheduled scaling:** scale to peak capacity 20–30 minutes before market open (e.g. at 08:45 for a 09:15 open), and hold it until the opening volatility passes. Use ASG scheduled actions, KEDA cron scalers or a scheduled `minReplicas` change; Karpenter or a node group minimum ensures nodes exist.
2. **Warm everything, not just instances:** JIT/JVM warm-up with synthetic traffic, pre-filled caches (instrument lists, reference data, user portfolios for active users), DB connection pools opened, TLS sessions established, load balancers ready (pre-warming if needed).
3. **Absorb the login wave:** users log in just before open. Spread session work (token refresh, portfolio loading) with pre-market access, and cache session data.
4. **Separate order flow from everything else:** orders get dedicated capacity and priority; charts, news, analytics and reports degrade first.
5. **Admission control:** per-user rate limits, queuing for non-critical requests, and load shedding so overload produces slower charts, not lost orders.
6. **Test the exact shape:** load tests that replay "0 to peak in 60 s", not a gentle ramp ([TR-2](#tr-2-you-cant-autoscale-fast-enough-what-do-you-pre-provision-and-how-do-you-test-it)).
7. **Freeze and calm during the window:** no deploys, batch jobs or maintenance near open; deploys happen after market close.

---

### TR-2. You can't autoscale fast enough. What do you pre-provision, and how do you test it?
**Pre-provision:**
| Layer | What |
|---|---|
| Compute | Peak replica count plus headroom (e.g. 1.3x last month's highest open) for the order, auth and market-data services; spare nodes |
| Capacity guarantee | On-Demand Capacity Reservations (or reserved/committed instances) so instances exist even if the region is busy |
| Data | DB instance sized for peak (scaling a DB takes minutes and a failover); read replicas up; connection pools at full size; PgBouncer in front |
| Cache | Warm, with the day's reference data loaded before open |
| Network | NAT/LB capacity, pre-warmed if needed; service quotas checked |
| Third parties | Agreed TPS limits with exchanges/brokers; connections established before open |

**Test:**
- **Replay the real open:** record production traffic of a busy open (anonymised) and replay it at 1x, 1.5x and 2x against a production-like environment, with the same instantaneous ramp.
- **Measure per-dependency limits** and find what breaks first.
- **Daily verification:** before every open, an automated "readiness check" confirms the replica counts, cache warm-up, and synthetic order flow (end-to-end test orders in a test account) — and pages someone if something isn't ready by T-15 minutes.
- **Track cost:** pre-provisioned capacity only during the window; scale down after the opening period.

---

### TR-3. How would you serve millions of read-heavy quote requests without hammering the database?
Quotes are **streaming, fast-changing, and identical for everyone watching the same instrument**, so they don't belong in a request-response DB path at all.

1. **Ingest market data once:** a market-data feed handler consumes the exchange feed and publishes ticks to an in-memory stream (Kafka, or a low-latency bus).
2. **Hold the latest state in memory:** the latest quote per instrument in Redis or in the memory of the quote-service Pods. Millions of reads hit memory, never the DB. The DB only stores history (for charts) and is written asynchronously.
3. **Push, don't poll:** clients subscribe over **WebSockets/SSE**; a fan-out tier sends updates for the instruments each client watches. One update per instrument per interval is broadcast to all its subscribers, instead of millions of polls.
4. **Conflate:** a mobile client doesn't need every tick. Send the latest value every 250–500 ms per instrument; this bounds bandwidth regardless of market activity.
5. **Shard the fan-out tier** by instrument or by user, scale it horizontally, and use sticky connections with fast reconnect (clients resubscribe and get a snapshot).
6. **Cache snapshot endpoints** (for initial page load) with very short TTLs at the edge or in-process.
7. **Charts/history:** a time-series store (TimescaleDB, ClickHouse) with pre-aggregated candles, separate from the order database.

The order database (TR-4) never sees quote traffic.

---

### TR-4. Design a PostgreSQL setup for heavy reads and strict correctness on orders.
**Separate the two workloads:** orders need correctness and durability; reads need scale.

**Write path (orders):**
- One primary (e.g. Aurora PostgreSQL or RDS Multi-AZ) with **synchronous replication** to a standby in another AZ (`synchronous_commit = on` with a synchronous standby, or Aurora's quorum storage), so an acknowledged order is never lost on failover (RPO 0).
- Correctness in the schema: an **idempotency key** column with a unique constraint (a client retry can't create a duplicate order), foreign keys, check constraints, and state transitions enforced in the database (e.g. `UPDATE orders SET status='FILLED' WHERE id=$1 AND status='OPEN'`).
- Short transactions with row-level locks (`SELECT ... FOR UPDATE`) on the account balance when reserving funds; or `SERIALIZABLE` for the narrow critical section, with retry on serialization failure.
- **Transactional outbox:** write the order and an outbox event in the same transaction; a relay publishes the event to Kafka. No dual writes.
- **Connection pooling** (PgBouncer in transaction mode or RDS Proxy) so the market-open burst doesn't open thousands of connections ([TR-7](#tr-7-the-database-connection-pool-is-exhausted-at-market-open-what-do-you-change)).
- **Partition** the orders table by trading date, so today's hot data is small and old partitions are archived.

**Read path:**
- **Read replicas** for portfolio views, history and reports, with **lag awareness**: reads that must reflect the user's own just-placed order go to the primary (read-your-writes), or wait until the replica has replayed past that LSN; everything else tolerates a little lag.
- Caching for reference data; a separate analytics store for heavy reporting (never on the primary).

**Operations:** PITR backups, tested restores, monitoring of replication lag, locks, and slow queries, and failover drills.

---

### TR-5. How do you design status and incident communication when users are anxious about their money?
Users panic when they **don't know** whether their order or money is safe. Good communication is designed before the incident:

- **A status page separate from the main platform** (hosted elsewhere, so it works when the platform doesn't), with components that match what users care about: login, order placement, order status, funds/withdrawals, market data.
- **Speed over detail:** acknowledge within minutes ("we're aware of issues placing orders; investigating"), even before knowing the cause. Then updates at a fixed cadence (e.g. every 15 minutes) even if there's nothing new.
- **Answer the money question directly:** "Your funds and holdings are safe. Orders placed before 09:20 were processed normally. Orders that show 'pending' will either be executed or cancelled with funds returned; you don't need to place them again." This prevents duplicate orders and support floods.
- **In-app banners** and push notifications for logged-in users; consistent message across app, status page, social media and support scripts.
- **Pre-approved templates** for common incidents (order placement degraded, market data delayed, exchange-side issue), reviewed by legal and compliance, so nobody writes from scratch during the incident.
- **Regulatory obligations:** many regulators require reporting of trading outages within set time limits; build that into the incident process.
- **Afterwards:** a clear public summary, and making affected users whole where the platform was at fault.

---

**Round 2: Scenario Based Questions**

### TR-6. Order latency spikes at exactly 9:16 AM. How do you investigate afterwards?
"Exactly 9:16" points to something **time-triggered**, coinciding with or caused by market open at 9:15.

1. **Line up all timelines to the second:** order latency percentiles, request rate, error rate, per-service latency from traces, DB metrics (connections, locks, CPU, IO), GC logs, Pod and node events, autoscaling events, cron schedules, exchange/broker latency.
2. **Look at what starts at 9:15–9:16:**
   - The order surge itself (orders queued pre-open being released at 9:15).
   - **Scheduled jobs:** a cron at 9:15 or every N minutes, a cache TTL set at a fixed hour expiring, a token refresh, a report.
   - **Connection pool growth:** pools expanding from minimum to maximum, each new DB connection costing time ([TR-7](#tr-7-the-database-connection-pool-is-exhausted-at-market-open-what-do-you-change)).
   - **Autoscaling reacting late**, new Pods cold (JIT not warmed) taking traffic.
   - **GC pauses** under the sudden allocation spike.
   - **Exchange/broker side:** latency at their gateway at open.
   - **Lock contention:** many orders updating the same rows (popular instrument, or a shared counter).
3. **Use traces of the slow orders** from 9:16 to see which span grew, then compare with a normal day's 9:16 (is it new, or did it always happen and just get worse?).
4. **Reproduce** in a load test with the same open-shaped burst and the same scheduled jobs running.
5. **Fix and verify on the next open,** with a dashboard focused on 9:10–9:30.

---

### TR-7. The database connection pool is exhausted at market open. What do you change?
**Why it happens:** at open, every app instance tries to grow its pool at once; slow queries hold connections longer; more replicas (after scale-out) multiply the connection count; requests wait for a free connection and time out.

**Changes:**
1. **Right-size, don't just enlarge:** a DB has a sweet spot of active connections (roughly a small multiple of its CPU cores); beyond that, throughput drops. Raising `max_connections` and the pool size usually makes it *worse*.
2. **Put a pooler in front:** PgBouncer (transaction pooling) or RDS Proxy, so thousands of app-side connections share a few hundred DB connections.
3. **Pre-warm pools before open:** min pool size = expected peak, opened at 09:00, so there's no connection storm at 09:15.
4. **Hold connections for less time:** find the slow queries at open (indexes, avoid N+1), keep transactions short, never hold a connection while calling an external API.
5. **Separate pools per workload:** order placement gets its own pool (and DB user with a connection limit), so a slow portfolio query can't starve orders.
6. **Fail fast:** a short pool-acquire timeout plus backpressure (return "busy, retry" or queue the request) instead of piling up threads.
7. **Move reads off the primary** to replicas and caches.
8. Monitor pool wait time and active/idle connections per service, with alerts before exhaustion.

---

### TR-8. A Redis node fails during market hours. What's the failover plan, and what data can you lose?
**Failover plan (e.g. ElastiCache for Redis/Valkey, Multi-AZ with automatic failover, cluster mode):**
- Each shard has a primary and one or more replicas in other AZs. When the primary fails, a replica is promoted automatically, typically within tens of seconds; the cluster endpoint updates and clients reconnect.
- **Clients must cope:** short timeouts, reconnect with backoff, cluster-aware clients that refresh the slot map, and a fallback (DB or degraded mode) while Redis is unavailable.
- With cluster mode, losing one shard affects only that part of the keyspace.

**What you can lose:**
- Redis replication is **asynchronous**. Writes acknowledged by the old primary but not yet replicated are **lost** on failover, usually a few hundred milliseconds to seconds of writes. `WAIT` can reduce this for specific writes but doesn't make it a strongly consistent store.
- During a network partition, the old primary can accept writes that are later discarded.

**So the design rule:** Redis must **not be the source of truth** for anything you can't lose: orders, balances and positions live in PostgreSQL. Redis holds caches (rebuildable), sessions (users log in again in the worst case), rate-limit counters (brief inaccuracy is fine), and quote snapshots (refreshed by the next tick). If something in Redis *would* be costly to lose, move it, or make it recoverable from the DB or the event stream.

**Practise it:** trigger a failover (`TestFailover` API) in staging under load, and during a quiet production window, and measure the client error rate and recovery time.

---

**Round 3: Leadership & Judgement**

### TR-9. You have a small team and a strict no-downtime window. How do you decide what to automate?
Prioritise by **risk during the critical window × frequency × time saved**, not by what's interesting to build.

1. **First: anything a human must do under pressure during market hours.** Failover steps, scaling up, cache warm-up, rollback, the daily pre-open readiness check. Mistakes there are the most expensive, so automate them first and make them a single command or button.
2. **Second: daily repetitive work** (pre-open scaling, certificate checks, log cleanup, end-of-day jobs). Small savings every day add up, and humans forget.
3. **Third: deployments,** so they're safe and boring, outside the window, with automatic rollback.
4. **Don't automate (yet):** rare, complex, one-off tasks where a good runbook is cheaper than reliable automation; and anything you don't yet understand well enough to automate safely.
5. **Make automation safe:** dry-run modes, guards that refuse to run during market hours unless explicitly forced, logging, and testing in staging.

Answer with a concrete example: "we automated the 08:45 scale-up and readiness check first, because a missed manual step there had caused two incidents; it took a week and removed a whole class of incidents."

---

### TR-10. How do you decide to delay a release because of market volatility?
- **Policy in advance, not a gut call:** releases happen after market close by default. Define conditions that pause even after-hours releases: major scheduled events (budget day, central bank decisions, index rebalancing, F&O expiry), unusual volatility (e.g. a volatility index above a threshold, circuit breakers triggered), exchange announcements, or an ongoing incident.
- **Weigh the risk of the release, not just the market:** a small, flag-guarded, well-tested change can still go; a risky change (order routing, margin calculations, DB migrations) waits for a calm day.
- **Weigh the cost of delay:** a regulatory deadline or security fix may need to ship anyway, with extra safeguards (more reviewers, feature flag off by default, staffing on call).
- **Decide with the business:** product, risk/compliance and engineering agree; the release manager has the authority to postpone.
- **Communicate and record** the decision and the new date, so delays don't silently pile up into a big risky release.

---

### TR-11. Tell me about keeping a system simple when pressure says to add more.
STAR example structure:

- **Situation:** after a slow market open, leadership wanted to add a second caching layer, a service mesh, and a new message broker "to make it faster".
- **Task:** I owned the platform's reliability and had to respond with a plan.
- **Action:** I measured first: traces showed 80% of the latency was one unindexed query and a connection pool opening at 09:15. I proposed fixing those two things and pre-warming the pool, and showed that each proposed component would add failure modes, upgrades, and on-call burden for a 4-person team. We agreed criteria: if the fixes didn't bring p99 under target, we'd revisit.
- **Result:** p99 at open fell from 1.8 s to 220 ms with two small changes, and we didn't need the new components.
- **Principle:** every component must justify its operational cost; measure before adding; prefer removing load to adding infrastructure; and write down the conditions under which you *would* add complexity, so the decision isn't just "no".

---

### TR-12. How do you run on-call fairly when the critical window is the same every day?
The problem: the 09:00–10:00 window is high-stress every single day, and the same senior people end up carrying it.

- **Separate the "market-open shift" from the general on-call rotation,** and rotate it fairly across the team, with the load visible (who covered how many opens).
- **Primary and secondary** for the window, so nobody is alone, and pair newer engineers with experienced ones to spread knowledge (and reduce dependence on a few heroes).
- **Make the window less painful:** automate the pre-open checks and common fixes, so the shift is watching dashboards, not doing manual steps; fix the top recurring alerts.
- **Compensate:** time off in lieu or later starts after a hard open, on-call pay, and no meetings booked for whoever covered the open.
- **Respect time zones and personal constraints:** let people swap shifts; don't schedule the same person for consecutive weeks.
- **Measure and review:** pages per shift, time spent on incidents, and team feedback in retros; fix the causes of noisy alerts so the load drops over time ([13 Q19](./13-sre-incident-loadbalancing-servicemesh-qna.md)).

---

## Part 3 — Policy-as-code and platform security

**Round 1: Policy-as-Code Review**

### PC-1. Describe a Kyverno or Gatekeeper policy that blocks pods running as root. How do you roll it out without breaking teams?
**Kyverno policy:**
```yaml
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: require-run-as-non-root
  annotations:
    policies.kyverno.io/description: Containers must run as a non-root user.
spec:
  background: true                  # also report on existing resources
  rules:
  - name: run-as-non-root
    match:
      any:
      - resources: { kinds: [Pod] }
    exclude:
      any:
      - resources: { namespaces: [kube-system, kyverno] }
    validate:
      failureAction: Audit          # start in Audit; switch to Enforce later
      message: "Set securityContext.runAsNonRoot=true (pod or every container), and do not use runAsUser: 0."
      anyPattern:
      - spec:
          securityContext: { runAsNonRoot: true }
          =(initContainers):
          - =(securityContext): { =(runAsNonRoot): true }
          containers:
          - =(securityContext): { =(runAsNonRoot): true }
      - spec:
          =(initContainers):
          - securityContext: { runAsNonRoot: true }
          containers:
          - securityContext: { runAsNonRoot: true }
```
Kyverno validates Pods but also auto-generates matching rules for Deployments, StatefulSets, Jobs and CronJobs, so the error shows up when the team applies the Deployment, not later when the Pod fails to be created. (Older Kyverno versions set `validationFailureAction` at the policy level instead of `failureAction` per rule.) The equivalent in Gatekeeper is a `ConstraintTemplate` with Rego plus a `Constraint` with `enforcementAction: dryrun` → `warn` → `deny`. The built-in alternative is **Pod Security Admission** with the `restricted` profile on a namespace (`pod-security.kubernetes.io/enforce: restricted`), which includes `runAsNonRoot`.

**Rollout without breaking teams:**
1. **Audit first:** deploy in Audit mode; Kyverno's **PolicyReports** list every existing violation.
2. **Measure and share:** a dashboard of violations by namespace/team; contact the owners with a clear fix ("add `runAsNonRoot: true`, build your image with `USER 10001`") and examples.
3. **Make the fix easy:** base images that already run as non-root, a Helm library chart with secure defaults, and a mutation policy that adds `runAsNonRoot` where the image already supports it.
4. **Warn at deploy time** (Gatekeeper `warn`, Kyverno audit messages surfaced in CI) so developers see it before it blocks them.
5. **Enforce gradually:** new namespaces first, then team by team as their violations reach zero, with a published date.
6. **Exceptions with expiry:** Kyverno `PolicyException` resources, reviewed and time-limited, for the few workloads that genuinely need root (some agents, legacy software).

---

### PC-2. A new admission policy blocks 30% of deployments on day one. What went wrong in the rollout?
The policy went straight to enforce without knowing its impact. Typical mistakes:
- **No audit phase:** nobody measured how many existing workloads violated it before enforcing.
- **No communication:** teams found out from failed deploys, with no lead time or migration guide.
- **Scope too broad:** it matched system namespaces, operators, or Jobs and CronJobs created by controllers, including the platform's own add-ons.
- **Bad error messages:** the rejection said "validation failed" instead of explaining what to change.
- **Policy bug:** e.g. it didn't account for init containers or ephemeral containers, or treated "field not set" as a violation where the image already runs as non-root.
- **No escape hatch:** no exception process, so blocked teams couldn't ship urgent fixes.
- **Enforced on updates to existing workloads,** so even a config-only redeploy of a non-compliant app failed.

**Immediate fix:** switch the policy back to audit (or warn), unblock teams, then run the proper rollout from [PC-1](#pc-1-describe-a-kyverno-or-gatekeeper-policy-that-blocks-pods-running-as-root-how-do-you-roll-it-out-without-breaking-teams). In the postmortem, treat policy changes like code changes: tested, staged, with a canary (a few namespaces) before going cluster-wide.

---

### PC-3. How do you test policies before enforcing them: audit mode, dry runs, CI checks?
Use several layers, from earliest to latest:

1. **Unit tests for the policy itself:** the Kyverno CLI (`kyverno test` with resources that should pass and fail), Gatekeeper's `gator verify`, `opa test` for Rego, Conftest for plain YAML/Terraform. These run in the policy repo's CI on every change.
2. **Shift left into application CI:** run the same policies against the rendered manifests (`helm template | kyverno apply` or `conftest test`) in each team's pipeline, so violations show up in the PR, not at deploy time. For Terraform: OPA/Conftest or Checkov on `terraform show -json` plan output ([06 Q25](./06-terraform-and-iac-qna.md)).
3. **Server-side dry run:** `kubectl apply --dry-run=server` runs admission webhooks without persisting anything.
4. **Audit/warn mode in the real cluster:** Kyverno Audit with PolicyReports, Gatekeeper `dryrun`/`warn`. Shows impact against real workloads with no blocking.
5. **Background scans** of existing resources to find what would break on the next update.
6. **Staged enforcement:** dev clusters → staging → a few production namespaces → everything.
7. **Monitor the policy engine:** admission latency, rejections per policy, webhook errors.

---

### PC-4. How do you prove to an auditor that every production workload follows the policy?
Auditors want **evidence that the control exists, is enforced, and has been effective over the audit period**, not a screenshot from today.

- **Policy as code in Git:** the policies, their review history (PRs, approvals) and their deployment to clusters (GitOps sync history) show the control and how changes to it are governed.
- **Preventive evidence:** policies in `Enforce` mode on production clusters, plus **admission logs** (Kubernetes API audit logs showing rejected requests). Prove the policy engine can't be silently bypassed: webhook `failurePolicy: Fail` for production namespaces, and RBAC preventing teams from deleting policies or creating exceptions.
- **Detective evidence:** continuous background scans — **PolicyReports** (Kyverno) or Gatekeeper audit results — exported to a central store (S3/SIEM) over time, showing zero violations or each violation with its resolution.
- **Exceptions register:** every `PolicyException` with an owner, justification, approval and expiry date.
- **Coverage:** an inventory proving every production cluster runs the policy engine with the same policy set (fleet-wide reporting, e.g. a dashboard per cluster).
- **Map to the framework:** link each policy to the control ID it satisfies (PCI DSS, SOC 2 CC6/CC7, ISO 27001 Annex A), and generate the report automatically each period ([34 Q34–Q36](./34-onprem-banking-infrastructure-qna.md)).
- **Supply chain:** for "only approved images run", combine signed images (cosign) with an admission policy verifying signatures, and keep the verification logs.

---

**Round 2: Security RCA**

### PC-5. A pod can reach a database it shouldn't. How do you trace how?
1. **Confirm the path:** from the Pod (`kubectl debug` with netshoot), connect to the DB endpoint; record the source IP the DB sees.
2. **Kubernetes layer:**
   - Are there **NetworkPolicies** in that namespace at all? Without a default-deny policy, everything is allowed.
   - Does the CNI **enforce** NetworkPolicy? On EKS, the VPC CNI only enforces it if network policy support is enabled; otherwise policies exist but do nothing.
   - Is an egress policy too broad (`0.0.0.0/0`, or an `ipBlock` covering the DB subnet)? Is the Pod matched by a policy at all (labels)?
   - Hubble/Cilium or the CNI's flow logs show whether the flow was allowed and by which rule.
3. **Cloud layer:** the DB's **security group**. Often it allows the **worker node security group** or the whole VPC CIDR, so *every* Pod on those nodes can reach it, since Pods use the node's SG unless you use **security groups for Pods**. VPC Flow Logs show the accepted flow.
4. **Mesh layer:** if there's a mesh, is there an `AuthorizationPolicy` for the DB (often not, because DB traffic is TCP and may be excluded from the mesh)?
5. **Credentials:** network reachability is one control; could the Pod also *authenticate*? Check for shared DB credentials or a Secret mounted that it shouldn't have.

**Fix:** default-deny egress per namespace plus explicit allows; tighten the DB SG to specific SGs (security groups for Pods, or dedicated node groups), not node-wide or VPC-wide; per-service DB credentials (Vault dynamic secrets, IAM DB auth); and a continuous test ("this Pod must not reach that DB") in CI or a scheduled probe.

---

### PC-6. mTLS handshakes fail after a certificate rotation. What do you check?
1. **The error:** Envoy/app logs: `certificate verify failed`, `unknown CA`, `certificate expired`, `bad certificate`, SAN/SPIFFE mismatch. It tells you which side rejects which cert.
2. **Trust chain:** did the **root or intermediate CA** change? If the new certs are signed by a new CA and the peers' trust bundles don't contain it yet, everything fails. Rotation needs an **overlap period**: distribute a bundle with old+new roots first, then rotate leaf certs, then remove the old root.
3. **Incomplete chain:** the server sends the leaf but not the new intermediate.
4. **Not reloaded:** some workloads still have the old cert or old trust bundle in memory (apps that read certs only at startup; secrets mounted via `subPath` don't update). Rolling restart, or use hot reload.
5. **Identity/SAN:** the new cert has a different SAN or SPIFFE ID (trust domain change), so authorization policies or SAN checks reject it.
6. **Time:** `notBefore` in the future because of clock skew on some nodes; certs issued with a too-short validity.
7. **Key mismatch:** cert and private key from different issuances (a partial update of a Secret).

**Tools:** `openssl s_client -connect host:port -showcerts`, `openssl x509 -noout -text -dates`, `istioctl proxy-config secret <pod>` (the certs Envoy actually holds), `istioctl analyze`, cert-manager `Certificate` status. Prevent recurrence by rotating with overlap, automating it (cert-manager / mesh CA), alerting on expiry, and testing the rotation in staging.

---

### PC-7. A policy engine outage blocks every deployment. How was this avoidable?
Admission webhooks sit in the API server's write path. If the webhook is down and its `failurePolicy` is `Fail`, the API server rejects every matching request, including the Pods needed to bring the policy engine itself back.

**How to avoid it:**
- **High availability:** 3+ replicas across nodes and AZs, a PDB, resource requests that guarantee it gets scheduled, a high PriorityClass, and monitoring/alerting on webhook latency and errors.
- **Exclude what must always work:** `kube-system`, the policy engine's own namespace, and critical controllers via `namespaceSelector`/`objectSelector` on the webhook config, so the cluster can always heal itself.
- **Choose `failurePolicy` deliberately per policy:** `Fail` (fail closed) for policies that are true security controls in production; `Ignore` (fail open) for best-practice policies and for non-prod, with alerting when it happens. Background scans then catch anything admitted while the engine was down.
- **Short `timeoutSeconds`**, so a slow webhook doesn't make every API call slow.
- **Built-in alternatives:** `ValidatingAdmissionPolicy` (CEL, GA since Kubernetes 1.30) runs inside the API server, so there's no webhook to go down. Good for simple checks like non-root.
- **Break-glass runbook:** how to remove or patch the webhook configuration quickly (`kubectl delete validatingwebhookconfiguration ...`), who's allowed to, and how to restore it afterwards.
- **Upgrade the policy engine carefully,** through staging, like any other critical component.

---

### PC-8. Latency rises after enabling a service mesh. How do you find out why?
A sidecar mesh adds two proxies per call (client and server side). Expected overhead is around a millisecond or less per hop at p50; more than that means something is misconfigured.

1. **Quantify:** compare p50/p99 before and after per service and per hop; Envoy stats (`istio_request_duration_milliseconds`) vs the app's own latency show how much time is in the proxies.
2. **Common causes:**
| Cause | Check / fix |
|---|---|
| **Sidecar CPU starved or throttled** | Sidecar CPU limits too low; `container_cpu_cfs_throttled_periods_total` for `istio-proxy`. Raise requests, remove CPU limits |
| No connection reuse | Apps opening a new connection per request now pay for mTLS handshakes every time; enable keep-alive/HTTP/2 between proxies |
| **Protocol detection delay** | Unnamed ports make Istio sniff the protocol; for server-first protocols (MySQL, some DBs) this adds a delay. Name ports (`tcp-mysql`, `http-web`) or set `appProtocol` |
| Retries and timeouts | Mesh retries plus app retries multiply; default retries on 503 hide slow failures |
| Huge proxy config | Every sidecar receives config for every service in the mesh; memory and CPU grow, and config pushes slow down. Limit with the `Sidecar` resource (or ambient mode) |
| Telemetry and access logs | Verbose access logging or tracing at 100% sampling costs CPU |
| Extra hops | Traffic now goes through an egress gateway, or locality-aware routing is off and calls cross AZs |
3. **Consider ambient mode** (ztunnel per node for L4 mTLS, waypoints only where L7 features are needed) to cut per-Pod overhead.
4. Verify each change with the same latency comparison.

---

**Round 3: Leadership & Judgement**

### PC-9. Security wants strict controls, and developers want speed. How do you mediate?
- **Find the shared goal:** both want to ship safely; the disagreement is usually about *how* and *when* controls apply, not whether they should exist.
- **Ask for the risk behind each control:** "block root containers" protects against container escapes; once that's clear, you can look for the least disruptive way to get the same protection.
- **Make the secure path the easy path** (paved road): base images, templates and pipelines that are compliant by default, so most teams never meet the control as an obstacle.
- **Feedback early, enforcement later:** checks in the IDE and PR (fast and cheap to fix) rather than blocking at deploy time; audit → warn → enforce with dates.
- **Tier by risk:** stricter controls for production and internet-facing services, lighter ones for internal and non-prod.
- **Exception process that's fast and time-limited,** so a control never blocks an urgent business need without a path.
- **Measure both sides:** security findings over time, and developer friction (deploy lead time, number of policy-caused failures). Share the numbers so it's not opinion vs opinion.

Give a real example: "Security wanted all images scanned and blocked on any HIGH CVE; that blocked 40% of builds on CVEs with no fix available. We agreed to block on fixable CRITICALs and track the rest with SLAs, and build failures dropped while critical exposure went down."

---

### PC-10. Tell me about a policy you removed.
Interviewers want to see that you judge controls by their value, not by how many you have. Structure:

- **Situation:** "We had a policy requiring CPU limits on every container."
- **Why it was there:** to stop noisy neighbours.
- **What we observed:** it caused CPU throttling and latency spikes for latency-sensitive services even when nodes had spare CPU, and teams worked around it by setting huge limits, so it gave no real protection.
- **Action:** I gathered the throttling data, proposed replacing it with "require CPU *requests*" (which give fair sharing under contention) plus namespace ResourceQuotas, and got security and SRE to agree. We moved the old policy to audit for a month, confirmed no regressions, then removed it.
- **Result:** p99 latency improved for several services, fewer exceptions to manage.
- **Principle:** each policy should have a clear risk it addresses and a way to measure whether it works; review policies periodically, and remove or replace ones that cost more than they protect.

---

### PC-11. How do you build trust with teams who see you as the blocker?
- **Start by listening:** sit with the teams, see where controls actually hurt (slow scans, unclear errors, long exception approvals), and fix the top pain points first. Quick wins buy credibility.
- **Explain the why** behind every control, in their terms (the incident it prevents), and publish it with the policy.
- **Give before you take:** ship the tooling and templates that make compliance automatic *before* enforcing a new rule.
- **Be predictable:** announce changes with dates, use audit and warn phases, never surprise teams with a blocking change.
- **Be fast:** respond to exception requests and questions within hours, not weeks; staff a support channel.
- **Share credit and data:** show how controls caught real issues, and celebrate teams that improved.
- **Invite them in:** policy changes go through PRs that application teams can review and comment on; security champions in each team.
- **Own mistakes:** when a policy breaks something, roll it back quickly and say so publicly.

---

## Part 4 — FinOps: cut the cloud bill without breaking things

**Round 1: Cut the Cloud Bill by 40%**

### FO-1. How do you find which team or service is responsible for each rupee of spend?
1. **Account structure first:** one AWS account (or Azure subscription / GCP project) per team and environment gives clean attribution for most spend, with no tagging needed.
2. **Tagging for the rest:** a mandatory tag set (`team`, `service`, `env`, `cost-center`), **enforced** at creation (SCPs or tag policies, IaC module defaults, policy checks in CI), and activated as **cost allocation tags** in billing. Report tag coverage and fix untagged spend weekly.
3. **Shared Kubernetes clusters:** cost per namespace/workload with **Kubecost/OpenCost**, or AWS split cost allocation data for EKS in the Cost and Usage Report. Allocate by the larger of requests and usage, since requested-but-unused capacity is still paid for.
4. **Shared costs** (networking, support plans, security tooling, platform team, untaggable resources): split by an agreed rule (proportional to direct spend, or usage-based like GB of logs per team) using Cost Categories, and make the rule visible.
5. **Data pipeline:** CUR 2.0 / Data Exports into Athena or a BI tool (or a FinOps platform), with showback dashboards per team, refreshed daily.
6. **Showback, then chargeback:** first show teams their costs and trends; once the numbers are trusted, move to budgets and chargeback.
7. **Unit costs:** cost per order, per active user, per API call, so teams see efficiency, not just totals that grow with the business.

---

### FO-2. Which workloads can safely run on Spot, and how do you handle interruptions?
**Good fits:** stateless and horizontally scaled services with several replicas, CI runners and build agents, batch and data processing that checkpoints, dev/test environments, queue workers, rendering and ML training with checkpoints.

**Bad fits:** single-instance or stateful workloads (databases, Kafka brokers, ZooKeeper/etcd quorum), long jobs that can't checkpoint, latency-critical services at their minimum capacity, anything where losing capacity for a few minutes breaks an SLO.

**Handling interruptions:**
- **2-minute warning:** AWS sends an interruption notice (plus earlier **rebalance recommendations**). Karpenter (with its interruption SQS queue) or the AWS Node Termination Handler cordons and drains the node, so Pods get a graceful shutdown.
- **Diversify:** many instance types and sizes across all AZs, with the **price-capacity-optimized** allocation strategy, so one Spot pool's reclamation doesn't take out everything ([FO-5](#fo-5-spot-interruptions-took-out-a-whole-tier-at-once-how-was-this-avoidable)).
- **Mix capacity:** an On-Demand (or Savings-Plan-covered) base for the minimum the service needs, with Spot on top for the rest.
- **Apps handle SIGTERM:** finish in-flight work, checkpoint, `preStop` hooks, `terminationGracePeriodSeconds` under 2 minutes.
- **PDBs and topology spread,** so replicas don't all sit on the same instance type or AZ.
- **Fallback to On-Demand** when Spot capacity isn't available (Karpenter does this automatically when both capacity types are allowed).

---

### FO-3. How do you right-size requests and limits when nobody trusts the numbers?
"Nobody trusts the numbers" usually means past right-sizing caused an incident, or the data covers too short a window.

1. **Use enough history:** at least 2–4 weeks including peak days (month-end, sales), at fine resolution. Base requests on a high percentile (p95–p99 for CPU, near-max for memory), plus headroom, not on averages.
2. **Show the data per workload** to the owning team: usage percentiles vs requests, with the projected saving. VPA in recommendation mode, Kubecost, or Goldilocks produce the numbers; the team owns the decision.
3. **Change gradually and reversibly:** reduce in steps (e.g. 20–30% at a time), one service at a time, starting with the most over-provisioned and least critical; watch latency, throttling and OOM kills for a week; roll back immediately if any SLO moves.
4. **Memory carefully:** memory requests ≈ limits, and never below observed peak, since memory overcommit leads to OOM kills; CPU is more forgiving ([43 Q16](./43-k8s-health-checks-mid-level-sre-qna.md)).
5. **Build trust with results:** publish the before/after (cost saved, SLOs unchanged) for the first few services; that's what convinces the rest.
6. **Make it continuous:** monthly recommendations, automated PRs that adjust requests (with owners approving), and VPA auto mode for suitable workloads.

---

**Round 2: When Savings Break Things**

### FO-4. After consolidation, p99 latency doubled. How do you find the cause?
"Consolidation" (fewer, bigger or more-packed nodes, Karpenter consolidation, merging clusters or databases) changes the environment in specific ways. Check each:

| Cause | Check |
|---|---|
| **Noisy neighbours** | More Pods per node compete for CPU cache, memory bandwidth, disk and network. Compare latency per node; look at node-level CPU and network saturation |
| **CPU throttling** | Requests reduced as part of the savings; Pods hit CFS limits during bursts (`cpu_cfs_throttled`) |
| **Memory pressure** | Less headroom → page cache evicted → more disk I/O; GC runs more often with smaller heaps |
| **Constant disruption** | Karpenter consolidation keeps moving Pods; every move means cold caches, JIT warm-up and connection re-establishment. Look at Pod age and node churn; set `consolidateAfter`, `do-not-disrupt` annotations, disruption budgets |
| **Lost topology** | Pods packed into fewer AZs → cross-AZ calls added, or a dependency now far away; topology spread no longer met |
| **Instance type change** | Moved to burstable (`t`) instances out of CPU credits, smaller instances with lower network bandwidth or EBS throughput, or a different CPU architecture without tuning |
| **Shared database** | Two workloads now on one DB compete for buffer cache and IOPS |

Use traces to see *which part* of the request slowed, then correlate the timing with the consolidation steps. Fix the specific cause (anti-affinity for the latency-sensitive service, restore requests where throttling occurs, disruption budgets) rather than undoing the whole saving.

---

### FO-5. Spot interruptions took out a whole tier at once. How was this avoidable?
Spot capacity is reclaimed **per pool** (instance type × AZ). A tier fails all at once when all its capacity sits in one pool, or a few correlated ones.

**It was avoidable with:**
- **Diversification:** 10–15+ instance types across families, sizes and generations (e.g. m6i, m6a, m7i, c6i, r6i at several sizes), in every AZ, using **price-capacity-optimized** allocation rather than lowest-price (which concentrates you into the cheapest, most-reclaimed pool).
- **An On-Demand base** for each critical tier, so it can never drop below the minimum that keeps the SLO, with Spot only for the burst/extra capacity.
- **Spread constraints:** `topologySpreadConstraints` on zone *and* on `node.kubernetes.io/instance-type`/capacity type, so replicas don't all land on the same pool.
- **Interruption handling:** Karpenter interruption queue or Node Termination Handler acting on rebalance recommendations (earlier than the 2-minute notice), PDBs, graceful shutdown.
- **Automatic fallback to On-Demand** when Spot is unavailable.
- **Not putting stateful or quorum tiers on Spot** at all.
- **Testing:** FIS "send Spot interruption" experiments to see how the tier behaves.

---

### FO-6. Costs spike every month-end. How do you investigate?
1. **Find exactly what spikes:** Cost Explorer (or CUR in Athena) at **daily or hourly** granularity, grouped by service → usage type → resource/tag. "EC2" isn't an answer; "DataTransfer-Regional-Bytes in account X from Lambda Y" is.
2. **Separate billing artifacts from real usage:**
   - Real usage: month-end **batch jobs** (billing runs, reports, reconciliations, payroll), data exports, analytics queries scanning lots of data (Athena/BigQuery), backups or monthly snapshots, log volume from those jobs, autoscaling for month-end traffic.
   - Billing artifacts: monthly fees charged on a specific day (support plans, upfront Reserved Instance or Savings Plan payments, Marketplace subscriptions, domain renewals, some licence charges). Look at amortised cost views so upfront payments are spread across the month.
3. **Check whether the work is efficient:** jobs running on On-Demand instead of Spot, re-processing everything instead of increments, querying unpartitioned data, cross-region or internet data transfer for exports, NAT Gateway processing for large downloads.
4. **Fix:** Spot for batch, incremental processing, partitioned data, schedule jobs to avoid peak pricing or conflicts, VPC endpoints for S3, compress exports; and set **AWS Cost Anomaly Detection** plus budgets so the next spike alerts you on day one, not at the end of the month.

---

### FO-7. Autoscaling oscillates, scaling up and down every 5 minutes. What do you tune?
Oscillation ("flapping") happens when the scaling action itself changes the metric enough to trigger the opposite action.

| Tune | Why |
|---|---|
| **Scale-down stabilisation / cooldown** | HPA `behavior.scaleDown.stabilizationWindowSeconds` (default 300 s; raise to 600+), ASG scale-in cooldown. Scale up fast, scale down slowly |
| **Scale-down rate limits** | Remove at most e.g. 10% per minute, so one dip doesn't remove a large chunk |
| **Target with headroom** | A target of 50–65% instead of 80%; too close to the limit means small fluctuations trigger scaling |
| **A gap between up and down thresholds** | For step scaling: scale out at 70%, scale in at 40%, not both around 60% |
| **Better metric** | A noisy or bursty metric (instantaneous CPU) flaps; use a smoothed or leading metric (RPS per Pod, queue depth) |
| **Warm-up time** | New instances/Pods show high CPU during start-up (JIT, cache warm-up), which triggers more scale-out; set the ASG instance warm-up or a startup probe so they're excluded until ready |
| **Node-level churn** | Karpenter consolidation fighting with HPA: `consolidateAfter` and disruption budgets |
| **Minimum replicas** | A realistic `minReplicas` for normal traffic, so scaling only handles real changes |

Check in the HPA events (`kubectl describe hpa`) and graphs of desired vs current replicas alongside the metric, to see what drives each change.

---

### FO-8. Dev environments cost more than production. What's your plan?
**Why it happens:** dev runs 24/7 but is used ~50 hours a week; many environments (one per team, per branch, per feature) that are never deleted; copies of production sizing; no Spot or commitments; debug-level logging; each environment with its own NAT Gateways, load balancers and databases; full copies of production data.

**Plan:**
1. **Visibility:** cost per environment and per owner; tag everything with `env` and `owner`; find idle resources (low CPU, no traffic).
2. **Schedules:** stop non-prod outside working hours and weekends (Instance Scheduler, scale node groups and RDS to zero/stop, Karpenter NodePool limits on a schedule). This alone saves around 65% of always-on compute.
3. **Ephemeral environments with a TTL:** preview environments created per PR and deleted automatically on merge or after N days; clean up anything without an owner tag.
4. **Share infrastructure:** one shared dev cluster with namespaces per team instead of a cluster per team; shared NAT, ingress and observability; smaller DB instances or Aurora Serverless v2 that scales down.
5. **Right-size and use Spot:** dev doesn't need production sizing or HA; Spot for dev nodes and CI runners.
6. **Data:** small anonymised datasets instead of full production copies; shorter log and snapshot retention.
7. **Guardrails:** budgets and alerts per team, SCPs/policies limiting expensive instance types in dev accounts.

Measure the result as cost per developer or per environment, and review monthly.

---

**Round 3: Leadership & Judgement**

### FO-9. A team refuses to give up over-provisioned capacity. How do you handle it?
- **Understand why first:** usually fear: a past incident when capacity was cut, a coming peak, or not trusting the data. Their concern is often legitimate.
- **Use their data, their SLOs:** show their own utilisation over a long window including peaks, and propose a reduction that keeps clear headroom above their highest observed usage.
- **Lower the risk of trying:** a gradual reduction, on a non-critical day, with automatic scale-up (autoscaling floor and ceiling) and an agreed rollback trigger. They keep control.
- **Make cost visible to them:** showback of their spend and unit cost; when teams see their own number, behaviour changes more than when a central team asks.
- **Offer alternatives:** if they need burst capacity for a peak, schedule it instead of holding it year-round; or move to autoscaling.
- **Escalate only with data and as a last resort,** framed as a business trade-off (cost vs risk) for their management to decide, not as a fight.

---

### FO-10. How do you show savings that the CFO believes?
- **Reconcile with the invoice:** report savings in the same numbers finance sees (amortised, net of credits and discounts), and agree the method with finance in advance.
- **Separate rate from usage:** savings from paying less per unit (Savings Plans, RIs, Spot, negotiated discounts) vs from using less (right-sizing, deleting, architecture). Finance trusts rate savings easily; usage savings need a baseline.
- **Normalise for growth:** if traffic grew 30%, total cost going flat *is* a saving. Use **unit costs** (cost per order, per customer, per transaction) as the main measure, since it's what finance and the business understand.
- **Fixed baseline and counterfactual:** "this workload cost ₹X/month on its own before the change; it costs ₹Y now with the same traffic", per initiative, with the data behind it.
- **Don't count avoided costs loosely:** "we would have spent ₹10 Cr next year" without a commitment isn't believable; report it separately if at all.
- **Track that savings persist:** monthly reporting, because savings that regress quietly destroy credibility.
- **Show the trade-offs:** savings achieved *without* SLO regressions, with the SLO data alongside.

---

### FO-11. Tell me about a saving you declined because of the risk.
STAR structure, with the trade-off explicit:

- **Situation:** "We could save about 35% on our database tier by moving from Multi-AZ to a single-AZ instance with snapshots, or by moving the payments service's nodes to Spot."
- **Analysis:** I estimated the saving (₹X/month) against the risk: a single-AZ database would mean an RTO of an hour or more during an AZ failure, on a service where an hour of downtime costs far more than a year of the saving; Spot interruptions on the payment path would risk SLO breaches during peaks.
- **Decision:** declined both for the payment path; instead we took a lower-risk saving of the same kind elsewhere: Spot for the batch and CI tier, Graviton instances for the DB, and Savings Plans for the stable baseline, which delivered most of the target.
- **Principle:** cost decisions go through the same lens as reliability decisions: tie them to the cost of downtime and the SLO; the cheapest option isn't the best when its expected outage cost is higher than the saving.

---

### FO-12. How do you make cost part of engineering culture, not a quarterly panic?
- **Visibility where engineers work:** cost per service in their dashboards, cost estimates in PRs for infrastructure changes (Infracost on Terraform plans), and daily rather than quarterly data.
- **Ownership:** every resource has an owning team (tags, accounts), and teams see their own spend and unit cost (showback).
- **Unit economics as a metric:** cost per transaction or per customer in team reviews alongside latency and error rate, so efficiency improvements are recognised.
- **Guardrails, not gates:** budgets and anomaly alerts per team, defaults that are cheap (autoscaling on, Spot for non-prod, lifecycle policies on storage, log retention set), policies that block clearly wasteful choices.
- **Architecture reviews include cost:** new designs estimate run cost and how it scales with growth.
- **Regular, small rituals:** a monthly cost review per team (30 minutes: top changes, anomalies, one improvement), instead of a big quarterly exercise.
- **Celebrate wins:** share savings stories and give credit; make it engineering work that counts in performance reviews.
- **A small FinOps function** that handles commitments (Savings Plans/RIs), tooling and reporting, so teams focus on usage.

---

*Part of the [Interview Questions](./README.md) hub. See [`../Index.md`](../Index.md) for the full repository index.*
