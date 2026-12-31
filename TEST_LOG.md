# LAB 74 — Test log

المطور مرتضى / Developer Mortada. Builder self-tests 2026-12-31 (local only,
not published). 20-agent test then run by parent: 1 PASS, 19 agents found
bugs; fixer applied all fixes locally (below) and re-tested. Still NOT
published by builder/fixer.

## Passed (builder self-tests)
- `node --check` on all 7 extracted scripts — OK.
- Pure-logic Node run of defaults (extracted `/*PURE-START*/…/*PURE-END*/`):
  no errors, one warning (burn rate 4.0× > 1, by design); all 14 KPIs
  match an independent Python calculation exactly (RTT 81.024 ms,
  BDP 10.128 MB, window throughput 103.532385 Mbps, series availability
  99.7002999%, error budget 21.6 min, burn 4.0×, quorum overlap 1,
  hash imbalance 1.0794×, Raft commit 115, Erlang-C wait 59.643247%,
  mean response 6.982162 ms, cache effective 24.8 ms, instances 10,
  CSV p95 132 ms) — exact values in PUBLISH_NOTES.md. Python also
  reproduced hash counts (1751·1638·1772·1682·1799·1358), moved keys
  1,467 and the synthetic CSV stats/regression (R² 0.917180).
- Headless DOM simulation (custom Node shim, 390px-class viewport,
  DPR capped 1.5): 42/42 assertions PASS — 14 KPI cards with default
  values, 10 module sections + results, SYNTHETIC tag, event-log entry,
  hero canvas sized at DPR≤1.5, language toggle AR RTL → EN LTR → AR
  with inputs and CSV preserved, saturated queue (ρ≥1) explicit error
  with KPIs — and export blocked then recovered, user CSV clears
  SYNTHETIC label with 4 rejected rows (lines 3–6, reasons), header
  mismatch refuses analysis, synthetic sample restores (24 rows),
  Sabouna local answers (greeting/name/quorum/KPIs with live values),
  general questions NOT hijacked locally and POSTed to the Sabouna
  assistant endpoint with {message, project, lang, history≤10} and no
  local project data in the payload (fetch stubbed), Merkle SHA-256
  root computed (64 hex, root in PUBLISH_NOTES.md), leaf proof
  verified, leaf edit → stale → export blocked → recompute unblocks,
  CSV+JSON export generated (synthetic flag, exact KPI values),
  reduced-motion run also renders KPIs.
- Pure edge cases (16/16 PASS): CSV Feb-30 rejected, timezone offset
  accepted, scientific notation and leading-zero latency rejected,
  blank line rejected, 10,001 rows → too_many, >2,000,000 chars →
  too_large, single-row throughput null, Erlang-C finite at a=150/c=200,
  k-of-n at a=1, quorum + write-majority warnings, Raft majority-down
  warning, 1-leaf Merkle proof length 0, SLO=100% invalid with all
  KPIs null, zero load → 0 instances and null cost-per-million,
  hit=100% → origin 0, hash determinism.
- Text checks: no API-key field/text (0 matches after removing a code
  comment phrase), no provider/model names (0 matches for
  Claude/Anthropic/OpenAI/Gemini/ChatGPT), footer contact @hd34 + both
  tel: links present, credit «المطور مرتضى / Developer Mortada» ×6,
  SYNTHETIC ×18 occurrences on 17 lines (count corrected by fixer), prefers-reduced-motion CSS+JS, visibilitychange pause,
  IntersectionObserver hero pause, 26 data-ar / 26 data-en static pairs,
  0 external scripts/CDN, simplified/educational/synthetic models
  labelled in both languages in every module + § model section.

## Not tested
- Real iPhone/browser rendering (DOM shim is not a browser; canvas draw
  calls stubbed, static data-ar/data-en text swap checked by counts and
  code path, not visually), live Sabouna endpoint reply (fetch stubbed),
  crypto.subtle in a real browser context (Node webcrypto used),
  GitHub Pages (not published by builder/fixer).

## Known limits (by design, labelled in UI)
- Fibre speed, sync/async commit, burn rate, TTL mean age, scale-out
  time: labelled simplified models. Raft module is educational only.
  Prices are user inputs only. Hash keys, load-balancing requests and
  CSV sample are labelled synthetic/deterministic.

## 20-agent test + fixer round (2026-12-31, local only, NOT published)
Result: 1 PASS, 19 agents found bugs. All reported bugs fixed locally:

- Freeze/math: k-of-n gated n,k∈[1,100] and Erlang-C gated integer
  c∈[1,200] (plus valid λ/μ) before any loop; series/parallel, hash,
  LC sim, Merkle leaves (256k-char cap before split) and CSV row cap
  (newline count before split) audited/gated. Huge invalid values
  error instantly (timed tests <500 ms) with null results.
- Throughput KPI capped: min(bandwidth, window/RTT), window-only bound
  + cap-applied shown separately, utilisation consistent; equations,
  model notes, Sabouna and export labels updated. Default unchanged
  103.532385 Mbps → 103.5.
- Exported `readYourWrites` renamed `quorumIntersectionOnly` (no
  freshness claim). Autoscaling epsilon-safe ceil (110/10=11;
  100 load/10% headroom/10 target → 11, 3000/10%/100 → 33).
- Availability adaptive precision + downtime complements (parallel/
  k-of-n min/30d): 99.999999% never displays 100.0000% in rows,
  charts (fmt) or Sabouna. Tiny non-zero values use adaptive
  decimals/scientific; −0 normalised; percentiles consistent 2dp.
- Invalid inputs: affected module's result rows, charts, warnings and
  Sabouna local answers show — / explicit invalid (per-module
  invalidation), never extrapolated numbers; duplicate error codes
  deduped; warnings from invalid modules suppressed.
- Labels: SLO burn states uniform-traffic/time-based assumption
  (AR+EN), relabelled projected consumption over 30d + time-to-
  exhaustion; RPO split into data-at-risk volume vs approx lag time;
  Merkle odd-node duplication ambiguity caveat AR+EN; least-
  connections defined on page as earliest-free/least-workload.
- Merkle state: leaf_index change clears proof+verified (root stays),
  export carries proofLeafIndex and never a mismatched/stale proof or
  verified; async races guarded by leavesKey capture (compute+verify),
  buttons disabled while busy, re-entry guarded; editing leaves back
  to the exact computed text clears stale; crypto/status messages
  stored as codes, persist across update/resize, re-translate on
  language toggle; proof side left/right localised in UI.
- CSV: non-finite/overflowing latency (>1e9 ms) and bytes (>2^53−1)
  rejected per row, −0 rejected, stats finiteness-guarded (export
  never Infinity/NaN), years 0000–0099 literal via setUTCFullYear,
  fractional seconds up to 6 digits truncated to ms and naive
  timestamp = UTC documented AR+EN, row-cap before full split,
  same-file re-upload (file input cleared), oversize/read-error
  feedback in Module 10 status + reader.onerror, rejected-rows note
  accurate when export is blocked.
- Sabouna: local Q&A separated from server-bound history (only general
  Q&A in POST history, verified by fetch stub); Arabic hamza
  normalisation fixes «كيف أستخدم المختبر؟»; anti-hijack tightening
  (oil export, DNA replication, politics consensus, car dashboard,
  الكاشير all go remote; lab-context required for export/replication/
  consensus/dashboard/الكاش); added latency/throughput/الزمن/الإنتاجية,
  scaling/cost/التوسع/الكلفة, التجزئة alone, الطابور/queue alone;
  HTTP non-OK shows generic unavailable (never raw server error);
  send disabled while a question is pending; message DOM capped at
  60, input maxlength 500; double-space in EN CSV answer fixed.
- Export: CSV formula injection neutralised (= + - @ tab CR prefixed
  with apostrophe); per-module synthetic/simplified/educational/
  user-price flags in CSV+JSON; CSV parity with JSON (warnings,
  Merkle proof+verified+proofLeafIndex, timestamp, credit); export
  success cleared on any input/CSV/leaves change; `lang` field +
  machine-format documented (README/model notes).
- UI/i18n/a11y/charts/perf: per-module bilingual error/warning slots,
  aria-invalid + aria-describedby, allowed-range hints in error text;
  chart labels bilingual, units localised, availability chart axis
  start disclosed with min/mid/max ticks, mean line on hash chart,
  series notes for M6/M4, label thinning for many bars, integer counts
  as integers, KPI bar caps disclosed + saturation marked + bars
  animate via rAF; long values wrap at 390px; CSV upload is a real
  keyboard-accessible button; Sabouna aria-expanded/controls/modal,
  focus returns to launcher, role=log live messages, visible
  «صابونة AI» launcher label; skip link; focus-visible styles; touch
  targets ≥44px (quick chips, close, nav, language); event log
  announces only the new entry via a visually-hidden live region;
  chart aria-labels include data summaries; rejected-rows table
  caption + scope; leaves textarea dir=auto; document title switches
  with language; memoised hash distribution + LC sim + CSV parse,
  rAF-throttled resize/scroll/touchmove, cached chart canvas sizes,
  off-screen section animations paused, reduced KPI pulse, cursor
  glow hidden until first pointermove and on coarse pointers,
  reduced-motion pupils static + media-query change listener, hero
  canvas 278px on mobile and scene fills width, noscript AR+EN,
  inline SVG module icons; Module 10 subtitle states automatic
  analysis on paste; leaf_index label states 1-based.

### Fixer re-tests (all local)
- `node --check` on all 7 extracted scripts — OK.
- Pure-logic suite 51/51 PASS: defaults vs independent Python
  (RTT 81.024, BDP 10.128, throughput 103.532385, series 99.7002999%,
  budget 21.6, burn 4.0, overlap 1, imbalance 1.0794, commit 115,
  Erlang-C 59.643247%, response 6.982162, cache 24.8, instances 10,
  CSV p95 132 — unchanged from PUBLISH_NOTES), freeze gates timed,
  throughput cap, ceil boundaries, invalid-module nulls/dedupe,
  CSV −0/overflow/years/fraction/row-cap/extreme-stats, leaves cap,
  memoisation identity.
- Headless DOM simulation 57/57 PASS: 14 KPI cards + bar-cap
  disclosure, k-of-n 99.999999 not 100.0000, invalid module — +
  per-module error/range + aria-invalid + chart aria, Merkle root
  c416f09a…19fd, proofLeafIndex, leaf-change clearing, stale/edit-back,
  status persistence, async-race stale, Sabouna routing/anti-hijack
  cases above, local-not-sent vs general history, HTTP-error generic,
  concurrent-question guard, CSV export parity + formula injection +
  no Infinity/NaN, export-success clearing, language/title toggle.
- Text checks: no API-key field/text, no provider/model names, footer
  contact @hd34 + both tel: links, credit ×9, SYNTHETIC ×18
  occurrences on 17 lines, 27 data-ar / 27 data-en pairs, 0 external
  scripts/CDN.
- Not tested: real iPhone/browser rendering, live Sabouna endpoint,
  GitHub Pages (not published). Defaults/KPIs unchanged except
  availability display precision formatting.
