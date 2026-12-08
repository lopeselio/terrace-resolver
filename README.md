# Terrace Resolver

**Open-source outcome resolution for Solana prediction markets.** MIT licensed, live on devnet.

A market asks a question ("What was the score of fixture 1557424?", "Did Haaland score in the
first half?"). Independent reporters vote on the answer. When a quorum agrees, the answer is
*proposed* and a dispute window opens **on chain**. Anyone can dispute by posting a bond; a disputed
question goes to an escalation round whose quorum answer is final, and the bond goes to whoever was
right. If nobody disputes, anyone can finalize once the window closes.

```
Open ──quorum of reporters──▶ Proposed ──dispute window passes──▶ Final
                                 │
                       anyone disputes (bond)
                                 ▼
                             Disputed ──escalation quorum──▶ Final
```

Markets read the `Question` account directly: no CPI, no oracle fee, no off-chain trust in a
single resolver.

## Reporters

A reporter is any key in the resolver's reporter set. On devnet the set is 2 of 4:

| Reporter | How it answers |
| --- | --- |
| 3 × reporter node (`resolver-node`) | API-Football scores; take rules compiled to JSON and checked against match events; an AI judge (Claude) for plain-text questions |
| **Chainlink CRE** (`cre`) | A CRE workflow whose DON agrees on the result and writes it through Chainlink's Keystone Forwarder into `on_report`. The forwarder's per-receiver PDA is the registered reporter. |

Production runs one key per independent operator. The devnet node runs three keys to show the quorum.

## Any API can report

A reporter is just an ed25519 key, and there are three ways for it to vote:

| Path | Who it suits |
| --- | --- |
| `vote`: the reporter signs a transaction | a node that holds SOL |
| `on_report`: through Chainlink CRE's Keystone Forwarder | a CRE workflow and its DON |
| `submit_attestation`: the reporter signs a 92-byte message off chain, **anyone relays it** | any API, data vendor, exchange settlement feed, HSM, TEE or other oracle network |

The attestation is `"TERRACE_RESOLVER_V1" || program id || question || round (u8) || outcome (u64 LE)`.
The relayer puts a native Ed25519 verify instruction right before `submit_attestation`, and the
program checks that the proof covers exactly that message and that the key is a registered reporter.
Because the message names the program, the question and the voting round, a signature can't be
replayed on another question, after a dispute, or on another deployment. The signer needs no
wallet and no SOL.

```ts
import { attestationMessage, submitAttestationIxs } from "@terrace/resolver-sdk";
// on the API's side: sign with its own key, however it keeps it
const sig = ed25519.sign(attestationMessage(question, round, YES), apiSecretKey);
// anyone: relay it
await send(submitAttestationIxs({ signer: apiPubkey, signature: sig, question, round, outcome: YES, disputer, treasury }), [payer]);
```

**No code per provider.** `resolver-node/sources/*.json` describes a REST API as data: URL, auth
header (`"$ENV_NAME"`, read from the environment), JSON paths, which states mean "ready" or "void",
and how fields become an outcome (`score`, `yesno`, `compare`, `numeric`). The node reads every
source and only signs when at least two agree and none disagree, so one wrong or dead API can't
settle a market. Examples: `sources/football.json` (API-Football + football-data.org) and
`sources/price.json` (CoinGecko + Coinbase).

```bash
cd resolver-node
bun src/attest.ts check sources/football.json <question> fixture=1557424 match=537785
bun src/attest.ts sign  sources/football.json <question> fixture=1557424 match=537785   # ATTEST_KEY signs, RELAYER_KEY pays
bun src/attest.ts relay <question> <outcome> <signer> <signature>                     # a signature made elsewhere
```

**Liveness.** If no quorum ever forms, anyone can call `void_stale` a week after the question's
`not_before`: it settles VOID, every market refunds, and a pending dispute bond goes back to the
disputer. Nothing stays locked because a provider went away.

## Outcomes (u64)

| Question kind | Outcome |
| --- | --- |
| `0` fixture | `1<<32 \| home<<8 \| away` (90-minute score) |
| `1` yes/no | `1` YES, `2` NO |
| `2` numeric | `1<<32 + value` |
| any | `u64::MAX` VOID (postponed, abandoned, unresolvable): refund |

## Read an answer

```ts
import { Connection } from "@solana/web3.js";
import { fetchFixtureResult, fetchQuestion } from "@terrace/resolver-sdk";

const r = await fetchFixtureResult(new Connection("https://api.devnet.solana.com"), 1557424);
if (r.final) console.log(r.void ? "void: refund" : `${r.score!.home}-${r.score!.away}`);
```

From your own Anchor program, depend on `terrace_resolver` with the `cpi` feature and take
`Account<'info, terrace_resolver::Question>`; check `question.is_final()` and read `outcome`.
See `sdk/README.md` for the raw checks without Anchor.

## Devnet

| | |
| --- | --- |
| Program | `Fwtgo5pu1frt6Yac2NmQTD3BtQcJVZ3PSUFaxDXLM7ja` |
| Config | `AqLV4ALrknZWpEdKDQhVGvQBNz3gnFmawXWRUaaRMjX2` |
| Quorum | 2 of 4, 10-minute dispute window, 0.05 SOL bond |

## Layout

| Path | What |
| --- | --- |
| `programs/terrace_resolver` | the Anchor program |
| `sdk` | TypeScript SDK: PDAs, decoders, instructions, sealed-pick helpers |
| `resolver-node` | reporter node + matchday runner (also runs Terrace game jobs when pointed at it) |
| `cre` | Chainlink CRE workflow that votes results through the Keystone Forwarder |

## Run your own

```bash
tests/run-local.sh               # resolver-only loop on a local validator: votes, disputes, attestations, stale voids
anchor keys sync                 # your own program id
scripts/build.sh                 # SBPF v3 (devnet only accepts v3 for new deploys)
scripts/deploy-devnet.sh         # deploy, fund reporter keys, init config
cd resolver-node && bun run matchday
```

Built for the Solana Perps & Prediction Markets hackathon by the Terrace team. Terrace itself, the
social football game that settles on this resolver, lives at
[github.com/lopeselio/terrace-solana](https://github.com/lopeselio/terrace-solana).
