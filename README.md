# Usage stats

Transfers that carry the public `stablehops` tag, counted from public chain data.
Generated 2027-01-02T12:14:31.597Z. Counting starts 2026-11-16; nothing earlier carries the tag.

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
| Base | ok | 2027-01-02T11:56:04.000Z |  |
| Ethereum | ok | 2027-01-02T11:55:47.000Z |  |
| Solana | ok | 2027-01-02T12:11:32.013Z |  |
| Arbitrum | error | never | HTTP 429 from arb1.arbitrum.io |
| Avalanche | ok | 2027-01-02T11:56:27.000Z |  |
| OP Mainnet | ok | 2027-01-02T11:56:03.000Z |  |
| Polygon PoS | ok | 2027-01-02T11:56:04.000Z |  |
| Unichain | ok | 2027-01-02T11:56:03.000Z |  |
| Linea | ok | 2027-01-02T12:00:15.000Z |  |
| World Chain | ok | 2027-01-02T11:56:03.000Z |  |
| Ink | ok | 2027-01-02T11:56:03.000Z |  |
| Sonic | ok | 2027-01-02T11:58:41.000Z |  |
| Monad | ok | 2027-01-02T11:56:05.000Z |  |
| Sei | ok | 2027-01-02T11:56:05.000Z |  |
| HyperEVM | ok | 2027-01-02T11:56:03.000Z |  |
| Injective | ok | 2027-01-02T11:56:02.000Z |  |
| Cronos | ok | 2027-01-02T11:56:03.000Z |  |
| Plasma | ok | 2027-01-02T11:56:04.000Z |  |
| Plume | ok | 2027-01-02T11:56:02.000Z |  |
| Codex | ok | 2027-01-02T11:56:03.000Z |  |
| Morph | ok | 2027-01-02T11:55:48.000Z |  |
| EDGE | ok | 2027-01-02T10:09:35.000Z |  |
| Pharos | ok | 2027-01-02T11:54:55.000Z |  |
| XDC | ok | 2027-01-02T11:53:30.000Z |  |
| X Layer | ok | 2027-01-02T11:56:04.000Z |  |
| Stellar | error | never | HTTP 429 from rpc.lightsail.network |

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
