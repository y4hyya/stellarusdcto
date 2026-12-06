# Usage stats

Transfers that carry the public `stablehops` tag, counted from public chain data.
Generated 2026-12-06T14:33:30.188Z. Counting starts 2026-11-16; nothing earlier carries the tag.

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
| Base | ok | 2026-12-06T14:08:30.000Z |  |
| Ethereum | ok | 2026-12-06T14:08:23.000Z |  |
| Solana | ok | 2026-12-06T14:23:32.528Z |  |
| Arbitrum | behind | 2026-12-02T02:55:40.000Z |  |
| Avalanche | ok | 2026-12-06T14:08:29.000Z |  |
| OP Mainnet | ok | 2026-12-06T14:08:29.000Z |  |
| Polygon PoS | ok | 2026-12-06T14:08:29.000Z |  |
| Unichain | ok | 2026-12-06T14:08:28.000Z |  |
| Linea | ok | 2026-12-06T14:08:56.000Z |  |
| World Chain | ok | 2026-12-06T14:08:29.000Z |  |
| Ink | ok | 2026-12-06T14:08:29.000Z |  |
| Sonic | ok | 2026-12-06T14:10:32.000Z |  |
| Monad | ok | 2026-12-06T14:08:28.000Z |  |
| Sei | error | never | requested height 247109695 has been pruned; earliest available is 247259999 |
| HyperEVM | ok | 2026-12-06T14:08:29.000Z |  |
| Injective | ok | 2026-12-06T14:08:29.000Z |  |
| Cronos | ok | 2026-12-06T14:08:24.000Z |  |
| Plasma | ok | 2026-12-06T14:08:30.000Z |  |
| Plume | ok | 2026-12-06T14:08:28.000Z |  |
| Codex | error | never | HTTP 429 from rpc.codex.xyz |
| Morph | ok | 2026-12-06T14:07:30.000Z |  |
| EDGE | ok | 2026-12-06T12:21:19.000Z |  |
| Pharos | ok | 2026-12-06T14:08:33.000Z |  |
| XDC | ok | 2026-12-06T14:05:01.000Z |  |
| X Layer | ok | 2026-12-06T14:08:30.000Z |  |
| Stellar | ok | 2026-12-06T14:23:56.498Z |  |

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
