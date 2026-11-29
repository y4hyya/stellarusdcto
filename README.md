# Usage stats

Transfers that carry the public `stablehops` tag, counted from public chain data.
Generated 2026-11-29T14:23:38.645Z. Counting starts 2026-11-16; nothing earlier carries the tag.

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
| Base | ok | 2026-11-29T13:58:38.000Z |  |
| Ethereum | ok | 2026-11-29T13:58:35.000Z |  |
| Solana | ok | 2026-11-29T14:13:39.806Z |  |
| Arbitrum | behind | 2026-11-26T20:00:09.000Z |  |
| Avalanche | ok | 2026-11-29T13:58:07.000Z |  |
| OP Mainnet | ok | 2026-11-29T13:58:37.000Z |  |
| Polygon PoS | ok | 2026-11-29T13:58:37.000Z |  |
| Unichain | ok | 2026-11-29T13:58:37.000Z |  |
| Linea | ok | 2026-11-29T13:56:29.000Z |  |
| World Chain | ok | 2026-11-29T13:58:37.000Z |  |
| Ink | ok | 2026-11-29T13:58:37.000Z |  |
| Sonic | ok | 2026-11-29T13:53:30.000Z |  |
| Monad | ok | 2026-11-29T13:58:38.000Z |  |
| Sei | error | never | requested height 245841093 has been pruned; earliest available is 245999999 |
| HyperEVM | ok | 2026-11-29T13:58:37.000Z |  |
| Injective | ok | 2026-11-29T13:58:35.000Z |  |
| Cronos | error | never | block 108816456 was not returned |
| Plasma | ok | 2026-11-29T13:58:38.000Z |  |
| Plume | ok | 2026-11-29T13:58:39.000Z |  |
| Codex | ok | 2026-11-29T13:58:39.000Z |  |
| Morph | ok | 2026-11-29T13:56:16.000Z |  |
| EDGE | ok | 2026-11-29T13:07:22.000Z |  |
| Pharos | ok | 2026-11-29T13:59:05.000Z |  |
| XDC | ok | 2026-11-29T13:59:26.000Z |  |
| X Layer | ok | 2026-11-29T13:58:38.000Z |  |
| Stellar | ok | 2026-11-29T14:14:00.628Z |  |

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
