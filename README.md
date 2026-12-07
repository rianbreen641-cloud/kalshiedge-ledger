# KalshiEdge alert ledger

Every alert the KalshiEdge Discord bots sent, written once a night and never edited.
Paper alerts only: nothing here is a trade, and none of it is advice.

- One file per day (`YYYY-MM-DD.jsonl`). The first line holds `previous_sha256`, the SHA-256 of the
  previous day's file, so changing or deleting any old alert breaks the chain.
- `price` is what the alerted side cost on Kalshi (the ask) when the alert went out, in dollars.
- Outcomes are not stored here on purpose: look up any `ticker` on kalshi.com.
- Only alerts sent after this repository's first commit can be checked this way.
