# LAB 74 — Distributed Systems & Cloud Engineering Lab
# مختبر هندسة الأنظمة الموزعة والسحابة

**المطور مرتضى / Developer Mortada** · Developer: MURTAZA ·
MURTAZA ENGINEERING & TECHNOLOGY LABS

- Preview / المعاينة (after publishing / بعد النشر):
  https://murtaza-omr.github.io/lab-distributed-systems-cloud/
- Repository / المستودع:
  https://github.com/Murtaza-omr/lab-distributed-systems-cloud
- Unified platform / المنصة الموحدة:
  https://murtaza-omr.github.io/murtaza-engineering-labs/
- Developer platform / منصة المطور مرتضى: https://murtaza-omr.github.io/

> **Educational calculation lab / مختبر حسابي تعليمي:** it does not
> measure your network, connect to any cloud, or replace real measurement
> or production design. Simplified/educational models are explicitly
> labelled in both languages; prices are user inputs only (never real
> provider prices); the built-in CSV sample and hash keys are SYNTHETIC.
> لا يقيس شبكتك ولا يتصل بأي سحابة ولا يعدّ بديلاً عن قياس حقيقي أو تصميم
> إنتاج. النماذج المبسّطة/التعليمية موسومة صراحة باللغتين، والأسعار
> مدخلات المستخدم فقط (ليست أسعار مزوّد حقيقية)، وعيّنة CSV ومفاتيح
> التجزئة اصطناعية SYNTHETIC.

## What it does / ماذا يفعل

Ten interactive modules with live calculations and a prominent 14-KPI
dashboard: (1) latency & throughput — fibre propagation at labelled
approx. 2×10⁸ m/s, transmission delay, bandwidth-delay product,
Little's law concurrency, throughput capped at min(link bandwidth, window/RTT) with the window-only bound shown separately; (2) availability &
SLO — exact series/parallel/k-of-n availability (independence assumed),
MTBF/MTTR, 30-day error budget, labelled simplified burn rate under a uniform-traffic/time-based assumption (projected 30-day consumption + time-to-exhaustion at that rate), availability shown with enough precision/downtime so near-100% never rounds to 100%;
(3) replication & quorum — W+R>N and write-majority checks, labelled
simplified sync vs async commit latency, data-at-risk volume and approximate RPO as lag time (quorum intersection only — no freshness claim),
staleness window; (4) consistent hashing — deterministic FNV-1a +
documented fmix32 avalanche ring with virtual nodes, labelled synthetic
keys, imbalance, keys moved on adding a node by real recount;
(5) Raft consensus, labelled educational (not an implementation) —
majority, 2f+1 tolerance, heartbeat vs election timeout, commit-index
rule from 5-node matchIndex; (6) load balancing & queueing — ρ, exact
Erlang-C M/M/c wait probability, mean wait/response, ρ≥1 explicit
unstable-queue error, round-robin vs least-connections (= earliest-free / least remaining workload in the deterministic simulation, ties by lowest index) on labelled deterministic synthetic requests; (7) caching & CDN — your entered
(measured) hit ratio, effective latency, origin offload, bandwidth
saved, TTL age under labelled uniform assumption, capacity coverage
(not a hit prediction); (8) Merkle tree — real SHA-256 via
crypto.subtle for your leaf texts, root, proof length, verification by recomputation, 1-based leaf proof (changing the leaf clears the old proof; export carries proofLeafIndex), stale-root export block (editing leaves back to the exact computed text clears stale), odd-node-duplication ambiguity caveat; (9) autoscaling & cost —
instances needed with headroom (epsilon-safe ceiling), labelled simplified scale-out time,
monthly and per-million-request cost from your entered prices only;
(10) strict CSV request-log analysis (exact header
`timestamp,latency_ms,status,bytes`, analysis automatic on paste/type/upload, strict validation, 10,000-row / 2,000,000-char caps, latency ≤1e9 ms and bytes ≤2^53−1, −0 rejected, years 0000–0099 literal, fractional seconds up to 6 digits truncated to ms, naive timestamps treated as UTC, header mismatch refuses analysis, rejected rows with line+reason, never silently normalised, SYNTHETIC sample labelled and restorable) with error rate, nearest-rank p50/p95/p99, throughput, bytes-vs-latency regression and CSV/JSON export (machine format: English keys, `lang` field, per-module synthetic/simplified/educational/user-price flags, warnings, Merkle proof+verified+proofLeafIndex, timestamp and credit in both formats; formula-injection cells neutralised). Invalid inputs show — in the affected module's results/charts (never extrapolated numbers), with per-module bilingual errors and allowed ranges. Bilingual Arabic RTL / English LTR, Sabouna AI assistant (local live-data answers — never sent to the server — plus general questions), event log, Animation System v2 living hero.

عشرة أقسام تفاعلية بحسابات حية ولوحة 14 مؤشراً بارزة: (1) الزمن
والإنتاجية — انتشار ألياف بسرعة تقريبية موسومة 2×10⁸ m/s، زمن إرسال،
BDP، قانون ليتل، إنتاجية محدودة بالأصغر من عرض النطاق وحد النافذة مع عرض حد النافذة منفصلاً؛ (2) التوفر وSLO — توالٍ/توازٍ/k-of-n
دقيق بافتراض استقلال، MTBF/MTTR، ميزانية أخطاء 30 يوماً، حرق مبسّط موسوم بافتراض حركة منتظمة/زمني (استهلاك متوقع 30 يوماً ووقت نفاد بهذا المعدل)، وتوفر بدقة/توقف كافيين فلا يُقرَّب قرب 100% إلى 100%؛ (3) النسخ والنصاب — فحص W+R>N وأغلبية كتابة، التزام متزامن/غير
متزامن مبسّط موسوم، حجم بيانات معرضة وRPO تقريبي بزمن التأخر (تقاطع نصاب فقط بلا ادعاء حداثة)، نافذة قدم؛
(4) التجزئة المتسقة — حلقة FNV-1a مع خلط fmix32 موثّق وعقد افتراضية
ومفاتيح اصطناعية موسومة وعدم توازن ومفاتيح تنتقل بعدّ حقيقي؛
(5) إجماع Raft تعليمي موسوم (ليس تنفيذاً) — أغلبية وتحمّل 2f+1 ونبض
قلب/مهلة انتخاب وقاعدة التزام من matchIndex لخمس عقد؛ (6) موازنة حمل
وطوابير — ρ وErlang-C دقيق M/M/c وانتظار/استجابة وخطأ صريح عند ρ≥1
ومقارنة round-robin/least-connections (= أبكر فراغاً/أقل عملاً متبقياً في المحاكاة الحتمية، تعادل بأدنى فهرس) على طلبات حتمية موسومة؛
(7) كاش وCDN — نسبة إصابة مدخلة منك وزمن فعّال وتخفيف أصل ونطاق موفّر
وعمر TTL بافتراض منتظم موسوم وتغطية سعة ليست تنبؤ إصابة؛ (8) شجرة
ميركل — SHA-256 حقيقي عبر crypto.subtle وجذر وطول برهان وتحقق بإعادة
حساب وبرهان ورقة يبدأ ترقيمها من 1 (تغيير الورقة يمسح البرهان القديم والتصدير يحمل proofLeafIndex) ومنع تصدير عند قدم الجذر (العودة بالنص الدقيق المحسوب تزيل القدم) وتحذير غموض ازدواج العقدة الفردية؛ (9) توسع وكلفة — نسخ مع هامش (سقف آمن من أخطاء الفاصلة) وزمن توسّع مبسّط موسوم وكلفة شهرية/لكل مليون من أسعارك فقط؛ (10) CSV صارم لسجل الطلبات (تحليل تلقائي عند اللصق/الكتابة/الرفع، ترويسة دقيقة، تحقق صارم، حدا 10,000 صف/2,000,000 حرف، زمن ≤1e9 ms وبايتات ≤2^53−1 ورفض −0، سنوات 0000–0099 حرفية، كسور ثانية حتى 6 أرقام تُقطع لمللي ثانية، طابع بلا منطقة يُعامل UTC، اختلاف الترويسة يرفض الكل، مرفوضات بسطر وسبب، بلا تطبيع صامت، عيّنة اصطناعية موسومة وقابلة للاستعادة) بنسبة خطأ ونسب nearest-rank وإنتاجية وانحدار وتصدير CSV/JSON (صيغة آلية: مفاتيح إنجليزية وحقل lang وأعلام لكل قسم وتحذيرات وبرهان ميركل وطابع زمني واعتماد في الصيغتين، وتحييد خلايا حقن الصيغ). المدخلات غير الصالحة تعرض — في نتائج/رسوم القسم المتأثر بلا أرقام مستقرأة، مع أخطاء ثنائية اللغة لكل قسم والنطاقات المسموحة. ثنائي اللغة عربي RTL/إنجليزي LTR، صابونة AI (إجابات محلية حية لا تُرسل للخادم أبداً + أسئلة عامة)، سجل أحداث، أنيميشن v2.

## How to use / طريقة الاستخدام

### English
1. Open the preview link above after publishing (works on phone and
   desktop, no install).
2. Read the 14 live KPIs at the top — computed from the defaults
   (8,000 km / 1 Gbps link, 99.95% SLO, N=5/W=3/R=3 quorum, and more).
3. Edit any input in Modules 1–10; KPIs, results and charts update
   immediately. Invalid inputs show an explicit error and KPIs display
   —, never NaN; export is blocked with a reason.
4. In Module 8, edit the leaf texts and press "Compute Merkle root",
   then verify the selected leaf proof. Editing leaves makes the root
   stale and blocks export until recomputed.
5. In Module 10, paste or upload CSV with the exact header
   `timestamp,latency_ms,status,bytes`, or analyse the labelled
   SYNTHETIC sample. Bad rows are listed with line and reason.
6. Export results as CSV or JSON from the dashboard. Ask Sabouna AI
   (red sphere) about live KPIs or any module, in Arabic or English.
7. Toggle language with the top-bar button — everything switches,
   inputs and CSV are preserved.

### العربية
1. افتح رابط المعاينة أعلاه بعد النشر (يعمل على الهاتف والحاسوب، بلا
   تثبيت).
2. اقرأ المؤشرات الأربعة عشر الحية في الأعلى — محسوبة من القيم
   الافتراضية (رابط 8,000 كم / 1 Gbps، SLO ‏99.95%، نصاب N=5/W=3/R=3).
3. عدّل أي مدخل في الأقسام 1–10 وستتحدث المؤشرات والنتائج والرسوم
   فوراً. المدخلات غير الصالحة تعرض خطأ صريحاً والمؤشرات —، أبداً لا
   NaN، والتصدير يُمنع مع ذكر السبب.
4. في القسم 8 عدّل نصوص الأوراق واضغط «احسب جذر ميركل» ثم تحقق من
   برهان الورقة المختارة. تعديل الأوراق يجعل الجذر قديماً ويمنع التصدير
   حتى إعادة الحساب.
5. في القسم 10 الصق أو ارفع CSV بالترويسة الدقيقة
   `timestamp,latency_ms,status,bytes` أو حلّل العيّنة الاصطناعية
   الموسومة SYNTHETIC. الصفوف السيئة تُعرض مع السطر والسبب.
6. صدّر النتائج CSV أو JSON من لوحة التحكم. اسأل صابونة AI (الكرة
   الحمراء) عن المؤشرات الحية أو أي قسم، بالعربية أو الإنجليزية.
7. بدّل اللغة من الزر في الشريط العلوي — كل شيء يتبدل والمدخلات وCSV
   محفوظة.

## Model notes / ملاحظات النموذج

Equations, references and limits: [`docs/MODEL_NOTES.md`](docs/MODEL_NOTES.md).
Test record: [`TEST_LOG.md`](TEST_LOG.md).

## Contact / التواصل

Instagram [@hd34](https://instagram.com/hd34) ·
[+17633422732](tel:+17633422732) · [+447576061496](tel:+447576061496)

المطور مرتضى / Developer Mortada · MIT License
