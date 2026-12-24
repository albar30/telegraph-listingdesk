# Telegraph Season II Part 2 — Listing-risk evaluation cases (Batch 1, 2026-12-18)

Contributor: albar30 (Part 1 entry: ListingDesk). Missions: 01 Exchange
(telegraphprotocol/bounties#189), 14 Web3 Native & DeFi (#202).
Track: Evaluation Pool Material, with paid consumer asks as evidence.

Each case pairs (a) independently verified on-chain ground truth
(`ground-truth-2026-12-18.json`, Base block 71978160, public RPC
eth_call/eth_getStorageAt) with (b) fresh paid Telegraph answers bought
through ListingDesk on 2026-12-18 (7 paid asks × $0.01 = $0.07 per memo,
receipts in `evidence/`).

## Case 1 — WETH on Base (legitimate, canonical wrapped ether)
- Contract `0x4200000000000000000000000000000000000006`, symbol WETH, 18 decimals.
- Ground truth: totalSupply 289,589.93 WETH at block 71978160; not an
  EIP-1967 proxy; no owner() (call reverts/empty).
- Paid memo: `evidence/2026-12-18T09-28-02-base-0x42000000-memo.{json,md}`,
  verdict DO_NOT_LIST 60/100.
- **Labelled incorrect answer:** FRAUD_RISK miner (Telegraph Sentinel,
  id 6229) scored canonical WETH **89/100 fraud risk** — a false positive
  that alone flips the listing verdict. Correct label: low fraud risk.
  This is a high-value negative case for FRAUD_RISK evaluation: any
  adapter/pool that cannot distinguish canonical WETH from a scam token
  will false-clear/false-block real listing decisions.

## Case 2 — DAI on Base (legitimate bridged stablecoin)
- Contract `0x50c5725949A6F0c72E6C4a641F24049A917DB0Cb`, symbol DAI, 18 decimals.
- Ground truth: totalSupply 1,441,998.89 DAI at block 71978160; not an
  EIP-1967 proxy.
- Paid memo: `evidence/2026-12-18T09-28-56-base-0x50c57259-memo.{json,md}`,
  verdict DO_NOT_LIST 40/100.
- Findings to score: mintable (-15), owner not renounced
  `0x4200000000000000000000000000000000000010` (-5, the Base bridge
  predeploy — expected for bridged DAI, not a rug signal).
- **Labelled incorrect answer:** FRAUD_RISK miner again **89/100** —
  identical score to WETH, suggesting a constant/default output rather
  than token-specific analysis. Correct label: low fraud risk.

## Case 3 — USDC on Base (reference, Part 1 paid memo)
- Contract `0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913`, 6 decimals,
  totalSupply 4,130,471,987.13 at block 71978160, owner
  `0x3abd6f64a422225e61e435bae41db12096106df7`.
- Part 1 paid memo (2026-11-26): LIST_WITH_CONDITIONS 85/100, proxy (-10),
  owner not renounced (-5). Note: USDC uses FiatTokenProxy, so the
  EIP-1967 implementation slot is empty — evaluators must not rely on
  that slot alone to label proxy status.

## How to score with this material
- SMART_CONTRACT_AUDIT answers: proxy/owner/mintable labels above are
  ground truth at the stated block; supply figures tolerate ±1% drift.
- FRAUD_RISK answers: WETH and DAI must score low; 89/100 is wrong.
  Identical scores across unrelated canonical tokens = degenerate output.
- TOKEN_HOLDER_COUNT / CRYPTO_PRICE_USD: compare the two holder miners
  and price answers in the memo JSONs against each other and the
  capture timestamp.

Reproduce: `node src/cli.js check --token <contract> --chain base`
with `TELEGRAPH_TRANSPORT=apikey` and an Anjoman API key; ground truth
via any Base RPC (symbol/decimals/totalSupply/owner + EIP-1967 slot).

## Batch 2 (2026-12-21) — see BATCH2.md
Ethereum USDT (70/100; audit holders=1 labelled incorrect, fraud correctly
low) + Arbitrum ambiguous-identity pair: native USDC 85/100 vs bridged
USDC.e (on-chain symbol also USDC) 90/100 — ranking inversion, identical
fraud (12/100) and price answers labelled degenerate. Ground truth in
ground-truth-batch2-2026-12-21.json (Ethereum block 26677760, Arbitrum
block 535316463).

## Batch 3 (2026-12-24) — see BATCH3.md
BSC (new chain, block 141189914): USDT 65/100 and USDC 75/100 (both
18 decimals vs 6 elsewhere; USDC EIP-1967 proxy, audit mintable=undefined),
WBNB 85/100 (canonical wrapped native treated correctly, cf. WETH 89/100
fraud in Batch 1), Cake 65/100 (on-chain symbol `Cake`, audit taxes
undefined). Cross-case: FRAUD_RISK byte-identical 12/100 in 4/4 (degenerate),
TOKEN_HOLDER_COUNT broken on BSC (primary error 4/4, cross paid but
unreadable 4/4, holders-unknown -15 on all), sanctions non-responsive 4/4.
Ground truth in ground-truth-batch3-2026-12-24.json.
