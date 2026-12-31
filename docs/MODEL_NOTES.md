# LAB 74 — Model notes / ملاحظات النموذج

المطور مرتضى / Developer Mortada · Developer: MURTAZA

Educational calculation lab only — it does not measure a real network,
connect to a cloud, or replace measurement/production design.
Simplified/educational/synthetic items are labelled in both languages
in the UI, README and here. مختبر حسابي تعليمي فقط.

## Equations
1. Latency & throughput: propagation `t_prop = d / c_fibre` with
   **labelled approximate** fibre light speed `c_fibre ≈ 2×10⁸ m/s`
   (vacuum c≈3×10⁸, fibre refractive index ≈1.5). Transmission
   `t_trans = packet_bits / bandwidth`. `RTT = 2·t_prop + 2·t_trans +
   t_processing`. Bandwidth-delay product `BDP = bandwidth × RTT`
   (MB = 10⁶ bytes; MiB shown separately, window KiB = 1024 bytes).
   Window-only bound `T_window = window_bytes×8 / RTT`; displayed max
   throughput `T_max = min(bandwidth, T_window)` (link-capped), with
   `T_window` and whether the cap applied shown separately, and
   utilisation `T_max/bandwidth` (no silent cap).
   Little's law `L = λ·W` with `W = RTT + service time`. No queueing,
   retransmission, congestion control or protocol overhead model.
2. Availability & SLO: series `A = aⁿ`, parallel `A = 1−(1−a)ᵐ`,
   k-of-n exact `A = Σ_{j=k..n} C(n,j) aʲ (1−a)ⁿ⁻ʲ` computed by a
   stable DP over counts — all **assuming independent components**
   (correlated/common-cause failures break this). `A_MTBF =
   MTBF/(MTBF+MTTR)`. Error budget over 30 days `(1−SLO)×43200` min.
   Burn rate is a **labelled simplified** ratio
   `observed_error_ratio / allowed_error_ratio` under a
   **uniform-traffic / time-based assumption**, with no alerting time
   windows (real burn-rate alerting uses multi-window rates).
   Projected consumption over 30 days at this rate `= burn×100%` and
   time-to-exhaustion `= 30/burn` days assume the rate stays constant.
   Availability is displayed with adaptive precision plus downtime
   complements (series/parallel/k-of-n min/30d) so a value below 100%
   never displays as 100%. k-of-n/series/parallel computation is gated
   to n,k in 1–100 before any loop.
3. Replication & quorum: overlap `W+R−N`; `W+R>N` is the classic quorum
   intersection condition and `W>N/2` write majority. Commit latency is
   a **labelled simplified model**: sync `≈ t_leader + t_replica`
   (parallel equal-latency replicas, W>1), async `≈ t_leader`. Data at
   risk volume `= lag × write_rate`; RPO approx. lag (time) `= lag`;
   staleness window `= lag + read time`. Exported check is
   `quorumIntersectionOnly`: quorum intersection alone does not
   guarantee read-your-writes freshness without
   versioning/timestamps/ordering — no freshness claim is made.
4. Consistent hashing: hash `h(s) = fmix32(FNV-1a-32(s))` — FNV-1a
   offset 2166136261, prime 16777619, then MurmurHash3 fmix32
   avalanche (documented because raw FNV-1a clusters similar strings).
   Virtual node names `node-j#v`, keys `key-i` — **deterministic
   labelled synthetic keys**. Owner = first ring position ≥ h(key),
   wrapping. Imbalance `max/mean`. Keys moved when adding one node is a
   **real recount** of all key owners N→N+1, compared with the ideal
   `1/(N+1)`. Caps: nodes ≤32, vnodes ≤300, keys ≤20,000.
5. Raft consensus, **labelled educational — not a Raft implementation**
   (no election, log, RPC or persistence is executed): majority
   `⌊n/2⌋+1`, tolerated failures `f=⌊(n−1)/2⌋` (n=2f+1), heartbeat vs
   election-timeout ratio (heartbeat should be well below the minimum
   election timeout), and the commit-index rule illustrated on a
   **5-node example**: commit = majority-th (3rd) largest `matchIndex`
   among the five entered values, regardless of the Raft-nodes input
   used for majority/failure arithmetic. Real Raft also requires the
   leader's current-term entry rule for committing by counting replicas.
6. Load balancing & queueing: offered load `a=λ/μ` Erlangs,
   utilisation `ρ=λ/(cμ)`. Exact Erlang-C (M/M/c):
   `Pw = [a^c/c! · c/(c−a)] / [Σ_{k=0}^{c−1} a^k/k! + a^c/c! · c/(c−a)]`,
   computed by a scaled recurrence (no factorial overflow, tested
   a=150, c=200). Mean queue wait `Wq = Pw/(cμ−λ)`, response
   `W = Wq + 1/μ`, `Lq = λ·Wq`, `L = λ·W`. M/M/1 comparison shown only
   when stable. `ρ≥1` is an **explicit error** (unstable queue, mean
   wait unbounded), never a finite fake number. M/M/c assumes Poisson
   arrivals and exponential service. Round-robin vs least-connections
   counts are a **labelled deterministic synthetic request set**:
   arrivals every `1000/λ` ms, service duration `((i·37)%9)+1` ms,
   least-connections = earliest-free / least-remaining-workload
   server (ties by lowest index), stated on the page — not a live
   connection count. Erlang-C computation is gated to integer
   servers c in 1–200 (and valid λ/μ ranges) before any loop;
   counts and simulated waits are exact for that synthetic set only.
7. Caching & CDN: hit ratio is a **user-entered (measured) input** —
   there is deliberately no hit-ratio prediction model. Effective
   latency `h·t_edge + (1−h)·t_origin`; origin rate `λ(1−h)`;
   bandwidth `λ × object_KB × 8 / 1000` Mbps with **KB = 1000 bytes**
   in this module (documented), saved `= total × h`. TTL: max staleness
   = TTL; mean age = TTL/2 under a **labelled uniform-age assumption**.
   Cache/working-set coverage is capacity only, **not** a hit
   prediction.
8. Merkle tree: real SHA-256 via `crypto.subtle` (honest failure text
   if unavailable — no fake root). Leaf `SHA-256(UTF-8 text)` (lines
   trimmed, empty lines ignored, 1–1024 leaves), parent
   `SHA-256(left_bytes ‖ right_bytes)`, **odd last node duplicated**
   (labelled convention, with its known ambiguity: different leaf
   sets can share a root under odd-node duplication, so the root
   alone does not prove the leaf count). Proof length `⌈log₂n⌉`;
   verification recomputes the selected **1-based** leaf's proof
   against the root. Changing `leaf_index` clears the previous
   proof/verified (root stays); export carries `proofLeafIndex` and
   never a mismatched proof. Editing leaves after computing marks
   the root **stale and blocks export** until recomputed; editing
   back to the exact computed leaves text clears stale (leavesKey
   comparison, also used to detect async races). Leaves text is
   capped at 262,144 chars before splitting. Default leaves are a labelled example. The KPI
   uses proof/leaf counts only, never the async root.
9. Autoscaling & cost: `instances = ⌈load×(1+headroom)/target⌉`
   with an epsilon-safe ceiling (`ceil(x−1e-9)`, so 110/10 = 11).
   Prices are **user inputs only — never claimed real provider
   prices**. Monthly requests assume **labelled sustained load**
   `load × 30×24×3600`; cost per million from that. Scale-out time is
   **labelled simplified**: `⌈to_add/parallel_boots⌉ × boot_time`
   (parallel-boot batches; no image pull, health-check or LB warm-up).
   Headroom instances/cost are shown as the explicit over-provisioning
   price of the chosen headroom.
10. Strict CSV request log: header must be exactly
    `timestamp,latency_ms,status,bytes` — mismatch refuses the whole
    analysis. Caps 10,000 data rows / 2,000,000 characters. Per row:
    exactly 4 fields; timestamp ISO `YYYY-MM-DDTHH:MM:SS[.fff][Z|±HH:MM]`
    and a **real calendar date/time** (round-trip checked, e.g.
    2026-02-30 rejected; naive timestamps treated as UTC for spans);
    latency strict decimal regex `-?(0|[1-9]\d*)(\.\d+)?`, finite,
    ≥0 and **≤1e9 ms**, with **−0 rejected** (no spaces, no scientific
    notation, no leading zeros); status exactly 3 digits, integer
    100–599; bytes integer ≥0 and **≤2^53−1** (digit-capped).
    Fractional seconds up to 6 digits are truncated to milliseconds;
    naive timestamps (no offset) are treated as **UTC**; years
    0000–0099 are literal (`setUTCFullYear`). Row-cap is checked by
    counting newlines before splitting a huge paste; statistics are
    finiteness-guarded so export never contains Infinity/NaN. Rejected rows are
    listed with line number and reason; **no silent normalisation**.
    A single trailing newline is allowed; blank lines inside are
    rejected. Statistics: count, 5xx error rate, mean, **nearest-rank**
    percentiles `⌈p/100·n⌉`, min/max, timespan, throughput
    `n/span` (null when span is 0), total/mean bytes, OLS regression
    bytes~latency with slope/intercept/R² (null when undefined). The
    built-in 24-row sample is **SYNTHETIC**, labelled in UI and export
    (`synthetic` flag), restorable; user CSV clears the label only
    when the text differs from the sample.

## References
- Little, J.D.C. (1961). A proof for the queuing formula L = λW.
  *Operations Research* 9(3), 383–387.
- Brewer, E. (2000). Towards robust distributed systems. *PODC*
  keynote (CAP conjecture).
- Gilbert, S. & Lynch, N. (2002). Brewer's conjecture and the
  feasibility of consistent, available, partition-tolerant web
  services. *SIGACT News* 33(2), 51–59.
- Karger, D. et al. (1997). Consistent hashing and random trees.
  *STOC*, 654–663.
- DeCandia, G. et al. (2007). Dynamo: Amazon's highly available
  key-value store. *SOSP*, 205–220.
- Ongaro, D. & Ousterhout, J. (2014). In search of an understandable
  consensus algorithm. *USENIX ATC*, 305–319 (Raft).
- Lamport, L. (1998). The part-time parliament. *ACM TOCS* 16(2),
  133–169 (Paxos).
- Erlang, A.K. (1917). Solution of some problems in the theory of
  probabilities of significance in automatic telephone exchanges.
  *Elektroteknikeren* 13 (Erlang-B/C formulae).
- Merkle, R.C. (1988). A digital signature based on a conventional
  encryption function. *CRYPTO '87* proceedings (LNCS 293), 369–378.
- Dean, J. & Barroso, L.A. (2013). The tail at scale. *Communications
  of the ACM* 56(2), 74–80.
- Vogels, W. (2009). Eventually consistent. *ACM Queue* 6(6), 14–19.
- Beyer, B. et al. (2016). *Site Reliability Engineering* (Google SRE
  Book), O'Reilly — SLOs and error budgets.

## Limits summary
Educational arithmetic only: no live measurement, no cloud connection,
no production sizing advice. Independence, Poisson/exponential,
uniform-age, uniform-traffic, sustained-load and simplified
commit/scale-out models are labelled wherever used; synthetic
keys/requests/CSV are labelled SYNTHETIC. Invalid inputs produce
explicit bilingual per-module errors with allowed ranges, the
affected module's results/charts/Sabouna answers show — (never
extrapolated numbers), KPIs show —, and export is blocked with a
reason. Export (CSV+JSON) is a machine format: English keys, a
`lang` field for the UI language, per-module
synthetic/simplified/educational/user-price flags, warnings, Merkle
proof + verified + proofLeafIndex, timestamp and credit in both
formats; CSV cells starting with `= + - @` tab/CR are neutralised
against formula injection. Sabouna local lab answers are never sent
to the server (only general Q&A history is).
