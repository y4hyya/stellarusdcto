# Usage stats

Transfers that carry the public `stablehops` tag, counted from public chain data.
Generated 2027-01-01T13:48:18.484Z. Counting starts 2026-11-16; nothing earlier carries the tag.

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
| Base | ok | 2027-01-01T13:23:18.000Z |  |
| Ethereum | ok | 2027-01-01T13:22:59.000Z |  |
| Solana | ok | 2027-01-01T13:38:26.575Z |  |
| Arbitrum | behind | 2026-12-16T23:10:41.000Z |  |
| Avalanche | ok | 2027-01-01T13:23:26.000Z |  |
| OP Mainnet | ok | 2027-01-01T13:23:17.000Z |  |
| Polygon PoS | ok | 2027-01-01T13:23:17.000Z |  |
| Unichain | ok | 2027-01-01T13:23:17.000Z |  |
| Linea | ok | 2027-01-01T13:26:39.000Z |  |
| World Chain | ok | 2027-01-01T13:23:17.000Z |  |
| Ink | ok | 2027-01-01T13:23:18.000Z |  |
| Sonic | ok | 2027-01-01T13:24:48.000Z |  |
| Monad | ok | 2027-01-01T13:23:19.000Z |  |
| Sei | ok | 2027-01-01T13:23:17.000Z |  |
| HyperEVM | ok | 2027-01-01T13:23:17.000Z |  |
| Injective | ok | 2027-01-01T13:23:16.000Z |  |
| Cronos | ok | 2027-01-01T13:23:15.000Z |  |
| Plasma | ok | 2027-01-01T13:23:18.000Z |  |
| Plume | ok | 2027-01-01T13:23:18.000Z |  |
| Codex | behind | 2027-01-01T07:49:21.000Z |  |
| Morph | ok | 2027-01-01T13:23:28.000Z |  |
| EDGE | ok | 2027-01-01T11:50:59.000Z |  |
| Pharos | ok | 2027-01-01T13:22:30.000Z |  |
| XDC | ok | 2027-01-01T13:21:24.000Z |  |
| X Layer | ok | 2027-01-01T13:23:18.000Z |  |
| Stellar | ok | 2027-01-01T13:38:48.803Z |  |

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
