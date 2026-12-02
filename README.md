# Usage stats

Transfers that carry the public `stablehops` tag, counted from public chain data.
Generated 2026-12-02T00:00:16.444Z. Counting starts 2026-11-16; nothing earlier carries the tag.

|  |  |
| --- | --- |
| Transfers | 0 |
| Volume (USDC) | 0 |
| Unique wallets | 0 |
| Rescues | 0 (0 USDC) |

A rescue is a transfer finished here that was started somewhere else.
Unique wallets are distinct signing addresses; one person with wallets on two
chain families counts twice.

## Routes

| From | To | Transfers | Volume (USDC) |
| --- | --- | --- | --- |

## Coverage

Each chain is read through a public RPC. A chain that is behind or in error is
caught up by a later run; its transfers are missing from the totals until then.

| Chain | Status | Scanned through | Note |
| --- | --- | --- | --- |
| Base | ok | 2026-12-01T23:35:16.000Z |  |
| Ethereum | ok | 2026-12-01T23:35:11.000Z |  |
| Solana | ok | 2026-12-01T23:50:37.554Z |  |
| Arbitrum | error | never | HTTP 429 from arb1.arbitrum.io |
| Avalanche | ok | 2026-12-01T23:34:16.000Z |  |
| OP Mainnet | ok | 2026-12-01T23:35:15.000Z |  |
| Polygon PoS | ok | 2026-12-01T23:35:16.000Z |  |
| Unichain | ok | 2026-12-01T23:35:15.000Z |  |
| Linea | ok | 2026-12-01T23:29:59.000Z |  |
| World Chain | ok | 2026-12-01T23:35:15.000Z |  |
| Ink | ok | 2026-12-01T23:35:15.000Z |  |
| Sonic | ok | 2026-12-01T23:30:24.000Z |  |
| Monad | ok | 2026-12-01T23:35:16.000Z |  |
| Sei | ok | 2026-12-01T23:35:15.000Z |  |
| HyperEVM | ok | 2026-12-01T23:35:15.000Z |  |
| Injective | ok | 2026-12-01T23:35:14.000Z |  |
| Cronos | ok | 2026-12-01T23:35:18.000Z |  |
| Plasma | ok | 2026-12-01T23:35:16.000Z |  |
| Plume | ok | 2026-12-01T23:35:19.000Z |  |
| Codex | behind | 2026-12-01T04:52:49.000Z |  |
| Morph | ok | 2026-12-01T23:34:33.000Z |  |
| EDGE | ok | 2026-12-01T22:06:15.000Z |  |
| Pharos | ok | 2026-12-01T23:35:06.000Z |  |
| XDC | ok | 2026-12-01T23:35:39.000Z |  |
| X Layer | ok | 2026-12-01T23:35:16.000Z |  |
| Stellar | ok | 2026-12-01T23:51:29.011Z |  |

## Gaps

Stretches that could not be read at all and cannot be read later, because the
node no longer keeps them. Transfers inside them may be missing from the totals.

None recorded.

## Files

- `stats.json`: the totals above, as the stats page reads them.
- `transfers.jsonl`: every counted burn, one per line, with its transaction hash.
- `mints.jsonl`: every tagged mint on Stellar.
- `checkpoints.json`: where each chain was last read up to.

Everything here is produced by `scripts/stats/collect.ts` on the main branch, which
uses no keys. Running it yourself gives the same numbers.
