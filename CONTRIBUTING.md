# Contributing

المطور مرتضى / Developer Mortada welcomes issues and pull requests.

- Keep everything bilingual (Arabic RTL / English LTR) and in the single
  `index.html` with no external libraries/CDN.
- Every simplified/educational model must stay labelled in both
  languages; never present prices as real provider prices, the Raft
  module as an implementation, or synthetic keys/requests/CSV as real.
- CSV rows must never be silently normalised; bad rows are rejected with
  line and reason, header mismatch refuses the whole analysis, and
  synthetic data stays labelled SYNTHETIC wherever shown or exported.
- Validate inputs, never leak NaN/Infinity, KPIs show — on invalid
  input, export blocked with a reason (including stale Merkle root).
- Test formula changes headlessly (pure-logic extraction + independent
  calculation) and record them in `TEST_LOG.md`.
