# LAB 74 — Publish notes (parent finalizes after live verification)

المطور مرتضى / Developer Mortada · MURTAZA ENGINEERING & TECHNOLOGY LABS
Repo: `lab-distributed-systems-cloud`
Preview: https://murtaza-omr.github.io/lab-distributed-systems-cloud/
Folder: `2026-12-31-1200-lab-distributed-systems-cloud` (built locally, NOT published by builder)

## Verified default KPIs (Node pure-logic run + independent Python calc — identical)
Defaults: 8,000 km, 1,000 Mbps, 1,500 B packet, 1,024 KiB window,
1 ms processing, λ=5,000 req/s, 20 ms service · component 99.9%,
series 3, parallel 2, k-of-n 3-of-5, MTBF 2,000 h / MTTR 2 h,
SLO 99.95%, observed error 0.2% · N=5/W=3/R=3, leader 2 ms,
replica 15 ms, lag 2.5 s, write 20 MB/s, read_ms 5 ms · 6 nodes × 150 vnodes,
10,000 synthetic keys · Raft 5 nodes, 1 down, election 150–300 ms,
heartbeat 50 ms, matchIndex 120/118/115/110/90 · λ=800, μ=250, c=4,
1,000 deterministic synthetic requests · hit 85%, edge 8 ms,
origin 120 ms, 2,000 req/s, 100 KB objects, TTL 3,600 s,
cache_gb 50 GB, working_set_gb 80 GB ·
8 example Merkle leaves, leaf_index 1 (1-based) · load 12,000 req/s,
target 1,500/instance, 25% headroom, 6 current,
price 80/instance/month (user input), boot_s 90 s, scale_parallel 2.

| # | KPI | Exact value | Displayed |
|---|---|---|---|
| 1 | RTT | 81.024 ms (prop 40 ms, trans 0.012 ms) | 81.02 |
| 2 | Bandwidth-delay product | 10.128 MB (9.658813 MiB, 6,752 packets) | 10.128 |
| 3 | Max throughput min(bandwidth, window/RTT) | 103.532385 Mbps (10.353% of link; window-only bound identical at defaults, cap not applied) | 103.5 |
| 4 | Series availability | 99.7002999 % (parallel 99.9999%, k-of-n 99.999999% displayed with adaptive precision, never 100.0000%) | 99.7003 |
| 5 | Error budget / 30 days | 21.6 min (SLO 99.95%) | 21.60 |
| 6 | Burn rate (labelled simplified, uniform-traffic) | 4.0 × (warning shown; projected 30d consumption 400%, exhaustion 7.5 days) | 4.00 |
| 7 | Quorum overlap W+R−N | 1 replica (sync 17 ms, at-risk 50 MB) | 1 |
| 8 | Hash imbalance max/mean | 1.0794 × (counts 1751·1638·1772·1682·1799·1358; moved 1,467 = 14.67%) | 1.079 |
| 9 | Raft commit index | 115 (majority 3, tolerated f=2) | 115 |
| 10 | Erlang-C wait probability | 59.643247 % (ρ=0.8) | 59.64 |
| 11 | Mean queue response M/M/c | 6.982162 ms (wait 2.982162 ms) | 6.982 |
| 12 | Cache effective latency | 24.8 ms (origin 300 req/s, saved 1,360 Mbps) | 24.80 |
| 13 | Instances needed | 10 (cost 800/month at entered price, 0.02572/million req) | 10 |
| 14 | CSV p95 latency (SYNTHETIC) | 132 ms | 132.0 |

SYNTHETIC CSV sample (24 rows, 2026-12-31 10:00→11:55, 5-min steps):
valid 24, rejected 0, 5xx errors 2, error rate 8.333333%,
mean latency 82.708333 ms, p50 73 ms, p95 132 ms, p99 210 ms,
min 42 / max 210 ms, span 6,900 s, throughput 0.003478 req/s,
total bytes 107,100, mean bytes 4,462.5, regression bytes~latency
slope 53.900023 bytes/ms, intercept 4.518917 bytes, R² 0.917180.

Merkle default example leaves (alpha…hotel, 8 leaves, proof length 3):
SHA-256 root verified in Node webcrypto sim =
`c416f09a2f2c1a9a49375c6d415f7a46c00b603b7b73419d800b7dfc0b1c19fd`
(leaf-1 proof verifies; editing leaves → stale → export blocked).

Load-balancing deterministic synthetic set: round-robin 250·250·250·250,
least-connections 252·249·251·248, LC mean wait 0.89875 ms, max 1.75 ms.

## X post (255 chars, ≤280)
LAB 74 🌐 مختبر هندسة الأنظمة الموزعة والسحابة: زمن وBDP، توفر وSLO، نصاب نسخ، تجزئة متسقة، Raft تعليمي، Erlang-C، كاش وCDN، ميركل SHA-256، توسع وكلفة، CSV صارم. نماذج مبسّطة موسومة. المطور مرتضى https://murtaza-omr.github.io/lab-distributed-systems-cloud/

## YouTube title
LAB 74 | Distributed Systems & Cloud Lab — مختبر الأنظمة الموزعة والسحابة | المطور مرتضى

## YouTube description draft
مختبر هندسة الأنظمة الموزعة والسحابة (LAB 74) — عشرة أقسام تفاعلية بحسابات حية: الزمن والإنتاجية وBDP وقانون ليتل، التوفر وSLO وميزانية الأخطاء، النسخ والنصاب، التجزئة المتسقة، إجماع Raft التعليمي، موازنة الحمل وطوابير Erlang-C، التخزين المؤقت وCDN، شجرة ميركل SHA-256 حقيقية، التوسع التلقائي والكلفة بأسعار يدخلها المستخدم، وCSV صارم لسجل الطلبات. نماذج مبسّطة/تعليمية موسومة، عيّنة CSV اصطناعية موسومة، الأسعار مدخلات المستخدم فقط.
المعاينة: https://murtaza-omr.github.io/lab-distributed-systems-cloud/
المستودع: https://github.com/Murtaza-omr/lab-distributed-systems-cloud
منصة المطور مرتضى: https://murtaza-omr.github.io/
تواصل: إنستغرام https://instagram.com/hd34 (@hd34) · +17633422732 · +447576061496
المطور مرتضى / Developer Mortada

Distributed Systems & Cloud Engineering Lab (LAB 74) — ten interactive modules with live calculations: latency/throughput/BDP/Little's law, availability/SLO/error budget, replication quorum, consistent hashing, educational Raft consensus, load balancing and Erlang-C queueing, caching/CDN, a real SHA-256 Merkle tree, autoscaling cost from user-entered prices, strict request-log CSV. Simplified/educational models labelled, synthetic CSV sample labelled, prices are user inputs only.
Preview: https://murtaza-omr.github.io/lab-distributed-systems-cloud/
Repository: https://github.com/Murtaza-omr/lab-distributed-systems-cloud
Mortada Platform: https://murtaza-omr.github.io/
Contact: Instagram https://instagram.com/hd34 (@hd34) · +17633422732 · +447576061496
المطور مرتضى / Developer Mortada
#أنظمة_موزعة #سحابة #هندسة #DistributedSystems #Cloud #Engineering #SRE

## Video generation (make_cartoon.py; field choices: drone/security/python/ai/computer → computer)
```bash
python3 ~/workspace/daily-projects/youtube/make_cartoon.py \
  --slug lab-distributed-systems-cloud \
  --name "LAB 74 Distributed Systems and Cloud Engineering Lab" \
  --what "Latency and bandwidth-delay product, availability SLO and error budget, replication quorum, consistent hashing, educational Raft consensus, Erlang-C queueing and load balancing, caching and CDN, SHA-256 Merkle tree, autoscaling cost, strict request-log CSV" \
  --how "Open the preview link, edit any input in the ten modules and watch the 14 live KPIs and charts update, compute the Merkle root, analyse the labelled synthetic CSV sample or your own file, then export CSV or JSON" \
  --field computer \
  --arabic "مختبر هندسة الأنظمة الموزعة والسحابة"
```

## GitHub profile card snippet
```html
<a href="https://murtaza-omr.github.io/lab-distributed-systems-cloud/">
  <strong>LAB 74 — Distributed Systems &amp; Cloud</strong><br>
  مختبر هندسة الأنظمة الموزعة والسحابة · المطور مرتضى / Developer Mortada
</a>
```

## Integration reminders for parent (not done by builder)
- Publish repo + Pages, verify live, update unified platform (74/74), Mortada
  Platform, GitHub profile card, LABS_SCHEDULE, LOG, X queue/post, YouTube queue/video.
- 20-agent test: DONE (1 PASS, 19 found bugs); fixer applied all fixes locally and re-tested — see TEST_LOG.md. Still NOT published by builder/fixer.
- README preview link is marked "after publishing" — remove that qualifier
  only after live verification if desired.
