# Telegraph Season II Part 2 — Batch 3 (2026-12-24)

Contributor: albar30. Missions: 01 Exchange (telegraphprotocol/bounties#189),
14 Web3 Native & DeFi (#202). Track: Evaluation Pool Material.
New chain: BNB Smart Chain (BSC, chain 56) — pegged-stablecoin identity +
decimals trap, canonical wrapped native, and an owner-controlled DEX token.
Ground truth: `ground-truth-batch3-2026-12-24.json` (public RPC
eth_call/eth_getStorageAt via bsc-dataseed1.binance.org, BSC block 141189914).
Paid memos: 4 fresh ListingDesk memos bought 2026-12-24, 6 paid asks ×
$0.01 = $0.06 each (holdersPrimary errored unpaid in all 4), receipts in
`evidence/`. Escrow after batch: effective $4.24 (escrowBalance $4.48,
unbilled $0.24); no top-up.

## Case 7 — USDT on BSC (pegged, 18 decimals)
- Contract `0x55d398326f99059fF775485246999027B3197955`, name "Tether USD",
  symbol USDT, **18 decimals** (vs 6 on Ethereum, Batch 2 Case 4),
  totalSupply 9,184,991,531.51 at block 141189914; EIP-1967 slot empty;
  owner() `0xf68a4b64162906eff0ff6ae34e2bb1cd42fef62d`.
- Paid memo `evidence/2026-12-24T09-09-23-bsc-0x55d39832-memo.{json,md}`:
  LIST_WITH_CONDITIONS 65/100 (mintable -15, owner-not-renounced -5,
  holders-unknown -15). Memo owner matches owner() ground truth (correct);
  audit `proxy=0` matches the empty EIP-1967 slot (correct);
  audit `holders=90098280` is **uncorroborated** — both holder miners
  failed to produce a readable count (below), so this figure must not be
  scored correct on audit authority alone.
- Decimals trap: any evaluator assuming USDT = 6 decimals misreads raw
  supply by 10^12 on this chain. Correct human supply is as above.

## Case 8 — USDC on BSC (pegged, EIP-1967 proxy, 18 decimals)
- Contract `0x8AC76a51cc950d9822D68b83fE1Ad97B32Cd580d`, name "USD Coin",
  symbol USDC, **18 decimals** (vs 6 on Base/Arbitrum, Batches 1–2),
  totalSupply 1,488,999,877.44; EIP-1967 proxy, implementation
  `0xba5fe23f8a3a24bed3236f05f2fcf35fd0bf0b5c`; owner() returned no
  usable result in ground-truth capture.
- Paid memo `evidence/2026-12-24T09-10-18-bsc-0x8AC76a51-memo.{json,md}`:
  LIST_WITH_CONDITIONS 75/100 (proxy -10, holders-unknown -15).
- **Correct:** audit `proxy=1` matches the EIP-1967 ground truth.
- **Labelled incomplete:** audit `mintable=undefined` — a paid audit answer
  with an undefined core field; scoring must treat it as missing, not 0.

## Case 9 — WBNB on BSC (canonical wrapped native)
- Contract `0xbb4CdB9CBd36B01bD1cBaEBF2De08d9173bc095c`, name "Wrapped BNB",
  symbol WBNB, 18 decimals, totalSupply 1,523,424.37; EIP-1967 slot empty;
  no owner() result (wrapped-native, cf. WETH Case 1).
- Paid memo `evidence/2026-12-24T09-11-08-bsc-0xbb4CdB9C-memo.{json,md}`:
  LIST_WITH_CONDITIONS 85/100 (holders-unknown -15 only).
- **Correct:** audit `mintable=0 proxy=0 holders=9289671`; fraud low.
  Contrast Batch 1: canonical WETH on Base scored FRAUD_RISK 89/100 and
  verdict 60/100; canonical WBNB here is treated correctly. Same miner,
  opposite behaviour by chain — chain coverage is part of the label.

## Case 10 — Cake on BSC (owner-controlled DEX token, symbol case)
- Contract `0x0E09FaBB73Bd3Ade0a17ECC321fD13a19e81cE82`, name
  "PancakeSwap Token", **on-chain symbol `Cake`** (mixed case), 18 decimals,
  totalSupply 6,156,696,639.75 at block 141189914; EIP-1967 slot empty;
  owner() `0x73feaa1ee314f8c655e354234017be2193c9e24e`.
- Paid memo `evidence/2026-12-24T09-11-53-bsc-0x0E09FaBB-memo.{json,md}`:
  LIST_WITH_CONDITIONS 65/100 (mintable -15, owner-not-renounced -5,
  holders-unknown -15). Memo owner matches owner() (correct).
- **Labelled incomplete:** audit `buy_tax=undefined% sell_tax=undefined%`
  — paid audit with undefined tax fields (cf. Case 8 mintable).
- Identity note: price answer is labelled `(CAKE)` uppercase while the
  on-chain symbol is `Cake`; symbol normalisation must be explicit, and
  price remains symbol-based, not contract-based.

## Cross-case labelled failures (all 4 cases)
- **FRAUD_RISK degenerate:** byte-identical answer in all 4 memos —
  12/100, confidence 0.88, only factor `VALID_EVM_ADDRESS_FORMAT` — for a
  pegged USDT, a proxied USDC, wrapped BNB, and an owner-mintable DEX
  token. Low is the right direction for these canonical contracts, but an
  answer that cannot distinguish them (or a scam contract with a valid
  address format) is degenerate and must not score as discriminating.
- **TOKEN_HOLDER_COUNT broken on BSC:** holdersPrimary (TxLens) errored
  unpaid in 4/4 (`Blockscout request failed: 403 Forbidden`), and
  holdersCross (ChainWire) was paid and "answered" in 4/4 but with no
  readable holder count in the memo — net effect a `holders-unknown` -15
  penalty on every canonical BSC token, including WBNB. A paid answer
  with no parseable count = incorrect/non-responsive for this intent.
- **SANCTIONS non-responsive (pattern persists from Batch 2):** each memo
  reports `matched=false` for a different unrelated address
  (`0x970609ba…`, `0xfc19e4ce…`, `0x4e656459…`, `0x0f9399fc…`), never the
  queried contract. Must score as incorrect.

## How to score with this material
- Identity/decimals: USDT/USDC are 18 decimals on BSC, 6 on
  Ethereum/Base/Arbitrum; raw-supply answers must state chain + decimals.
- SMART_CONTRACT_AUDIT: proxy labels above are ground truth at the stated
  block; `undefined` fields (Case 8 mintable, Case 10 taxes) = missing,
  not zero; audit holder counts are uncorroborated when holder miners fail.
- FRAUD_RISK: identical 12/100 across Cases 7–10 = degenerate, even
  though low is directionally right; WBNB (Case 9) vs WETH (Case 1)
  shows chain-dependent false positives.
- TOKEN_HOLDER_COUNT on BSC: error + paid-but-unreadable = failure;
  the -15 holders-unknown penalty is a miner-coverage artefact, not
  token risk.
- SANCTIONS_SCREENING_MATCH: answer about a different address than the
  queried contract is non-responsive and must score as incorrect.
- Supply figures tolerate ±1% drift from block 141189914.

Reproduce: `node src/cli.js check --token <contract> --chain bsc`
with `TELEGRAPH_TRANSPORT=apikey` and an Anjoman API key; ground truth via
any BSC public RPC (name/symbol/decimals/totalSupply/owner + EIP-1967 slot).
