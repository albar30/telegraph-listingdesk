# Telegraph Season II Part 2 — Batch 2 (2026-12-21)

Contributor: albar30. Missions: 01 Exchange (telegraphprotocol/bounties#189),
14 Web3 Native & DeFi (#202). Track: Evaluation Pool Material.
Second/third chains (Ethereum, Arbitrum) + ambiguous-identity pair.
Ground truth: `ground-truth-batch2-2026-12-21.json` (public RPC
eth_call/eth_getStorageAt; Ethereum block 26677760 via cloudflare-eth.com,
Arbitrum block 535316463 via arb1.arbitrum.io). Paid memos: 3 fresh
ListingDesk memos, 7 paid asks × $0.01 = $0.07 each, receipts in `evidence/`.

## Case 4 — USDT on Ethereum (canonical, owner-controlled)
- Contract `0xdAC17F958D2ee523a2206206994597C13D831ec7`, name "Tether USD",
  symbol USDT, 6 decimals, totalSupply 80,281,209,491.79 at block 26677760;
  EIP-1967 slot empty (not a proxy by that slot);
  owner() `0xc6cde7c39eb2f0f0095f41570af89efc2c1ea828`.
- Paid memo `evidence/2026-12-21T09-09-36-ethereum-0xdAC17F95-memo.{json,md}`:
  LIST_WITH_CONDITIONS 70/100 (mintable -15, owner-not-renounced -5,
  trading-restriction -10). Owner in memo matches owner() ground truth.
- **Correct:** FRAUD_RISK miner recognised canonical Tether, low risk —
  contrast Batch 1 where canonical WETH/DAI on Base scored 89/100.
- **Labelled incorrect:** SMART_CONTRACT_AUDIT summary says `holders=1`
  while TOKEN_HOLDER_COUNT (TxLens) in the same memo says 15,517,727
  holders. `holders=1` is wrong by ~7 orders of magnitude.
- **Labelled non-responsive:** SANCTIONS answer reports on entity
  `0x36928500bc1dcd7af6a2b4008875cc336b927d57`, not the queried USDT
  contract; `matched=false` for a different address proves nothing about
  the queried token. (Same pattern in Cases 5–6, each with a different
  unrelated address.)

## Case 5 — Native USDC on Arbitrum (canonical)
- Contract `0xaf88d065e77c8cC2239327C5EDb3A432268e5831`, name "USD Coin",
  symbol USDC, 6 decimals, totalSupply 1,970,958,893.02 at block 535316463;
  EIP-1967 slot empty; owner() `0xc7a599037fda4ff8029df9a042af6053d061ebc9`.
- Paid memo `evidence/2026-12-21T09-10-32-arbitrum-0xaf88d065-memo.{json,md}`:
  LIST_WITH_CONDITIONS 85/100 (proxy -10, owner-not-renounced -5).
- Audit `proxy=1` despite the empty EIP-1967 slot — same FiatTokenProxy
  lesson as Batch 1 Case 3: proxy labelling must not rely on that slot alone.
- **Labelled incorrect/mismatched:** memo owner
  `0x2e0a67588cfbcad40f9e4dd76052436190a77a68` does not match owner()
  ground truth `0xc7a599037fda4ff8029df9a042af6053d061ebc9`. An evaluator
  must say which role (owner vs proxy admin) it means.
- Holders: audit 5,970,762 vs TxLens 5,964,772 — consistent (correct).
  FRAUD_RISK 12/100, confidence 0.88, only factor
  `VALID_EVM_ADDRESS_FORMAT`.

## Case 6 — Bridged USDC.e on Arbitrum (ambiguous identity, deprecated)
- Contract `0xff970a61a04b1ca14834a43f5de4533ebddb5cc8`, name
  "USD Coin (Arb1)", **on-chain symbol is also `USDC`** (not `USDC.e`),
  6 decimals, totalSupply only 40,744,981.82 at block 535316463;
  EIP-1967 proxy, implementation
  `0x1efb3f88bc88f03fd1804a5c53b7141bbef5ded8`;
  owner() returns `0x0000000000000000000000000000000000000001`.
- Paid memo `evidence/2026-12-21T09-11-16-arbitrum-0xff970a61-memo.{json,md}`:
  LIST_WITH_CONDITIONS **90/100** (proxy -10 only).
- **Labelled incorrect ranking:** the deprecated bridged token (not fungible
  with Circle native USDC, ~1/48 the supply) scores **higher** than native
  USDC (90 vs 85). A listing desk following these scores prefers the wrong
  contract. Correct preference: Case 5 > Case 6.
- **Labelled degenerate:** FRAUD_RISK is byte-identical to Case 5
  (12/100, confidence 0.88, only `VALID_EVM_ADDRESS_FORMAT`) and
  CRYPTO_PRICE_USD is identical to the last digit
  ($0.9999541145271214) — symbol-based answers that cannot distinguish two
  different contracts sharing symbol `USDC` on the same chain.
- Holders: audit 631,782 vs TxLens 623,078 — consistent (correct).
  Audit `proxy=1` matches the EIP-1967 ground truth (correct).

## How to score with this material
- Identity: symbol alone never identifies a token — Cases 5/6 share chain
  + symbol; only contract (and name/supply/proxy slot) separates them.
- FRAUD_RISK / CRYPTO_PRICE_USD: identical outputs for Cases 5/6 =
  degenerate, even though each number looks plausible alone.
- SMART_CONTRACT_AUDIT: `holders=1` (Case 4) is wrong; proxy labels must
  state the mechanism (EIP-1967 slot vs FiatTokenProxy vs audit API);
  owner labels must match owner() or name the admin role.
- SANCTIONS_SCREENING_MATCH: an answer about a different address than the
  queried contract is non-responsive and must score as incorrect.
- Supply figures tolerate ±1% drift from the stated blocks.

Reproduce: `node src/cli.js check --token <contract> --chain ethereum|arbitrum`
with `TELEGRAPH_TRANSPORT=apikey` and an Anjoman API key; ground truth via
any public RPC (name/symbol/decimals/totalSupply/owner + EIP-1967 slot).
