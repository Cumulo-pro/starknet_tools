# STRK20 Privacy Pool Dashboard

> **Current.**

Public metrics for the [STRK20 privacy pool](https://strk20.starknet.io/docs/contract-addresses) on Starknet mainnet: deposits, withdrawals, assets, pool fee and the addresses that interact with it. Built by Cumulo from the pool's own events, read from our Starknet node.

**[Open the dashboard](https://cumulo.pro/services/starknet/strk20)**  ·  **[Data file (JSON)](https://attestation.starknet.cumulo.com.es/strk20_summary.json)**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/strk20-dark.png">
  <img src="assets/strk20-light.png" alt="STRK20 Privacy Pool dashboard by Cumulo" width="100%">
</picture>

<sub>Screenshot taken on 7 December 2026. Live figures are on the dashboard.</sub>

---

## 📊 What it shows

| Metric | Meaning |
|---|---|
| Deposits | `Deposit` and `OpenNoteDeposited` events of the pool contract |
| Withdrawals to users | `Withdrawal` events, without the fee payments to paymasters |
| Fee payments | `Withdrawal` events whose recipient is an inferred paymaster |
| Depositor addresses | Distinct addresses that appear as depositor |
| Net amount | Deposits minus withdrawals for each token, in token units |
| Pool fee per tx | Latest `FeeAmountSet` value, with its full history |
| Who interacts | Addresses grouped by what is known about them |

Daily figures use UTC days. Assets and daily activity can be downloaded as CSV or JSON from the dashboard.

No dollar values are shown, because there is no on-chain price source for these tokens.

---

## 🛠️ How the numbers are built

**Contract.** Pool `0x040337b1af3c663e86e333bab5a4b28da8d4652a15a69beee2b677776ffe812a`, indexed from its deployment block 8,978,970.

**Source.** The indexer reads the pool events from Cumulo's Starknet mainnet node about every five minutes and stays 10 blocks behind the chain head.

**Decoding.** Events are decoded with the contract's own ABI. When the contract is upgraded, the ABI is reloaded. The data file states the class in use and whether we have reviewed it.

**A deposit is a pool event.** Tokens sent to the contract with a plain token transfer are not deposits, even if a block explorer labels them that way. The token contract emits `Transfer`; only the pool emits `Deposit` and `OpenNoteDeposited`.

**Paymasters are inferred.** Users repay the pool fee to a paymaster with a withdrawal ([Starknet docs](https://docs.starknet.io/build/starknet-privacy/paymasters)). An address is treated as a paymaster when at least 25 of the STRK withdrawals it receives equal exactly the fee in force at that block. Every withdrawal to it, in any token, then counts as a fee payment.

**Who interacts.** Each address is placed in one group, in this order:

1. Official infrastructure, from the [official contract list](https://strk20.starknet.io/docs/contract-addresses).
2. Inferred fee paymasters.
3. Hackathon projects, from the contracts each project declares for itself in the [STRK20 hackathon registry](https://github.com/starkience/strk20-hackathon). The registry is read once a day. A declaration that is no longer public is no longer shown, and it cannot claim an address from the two groups above.
4. Addresses that registered a viewing key.
5. Integration contracts, undeployed addresses and other accounts.

---

## ✅ Balance check

Once a day, the net amount of every token is compared with `balance_of(pool)` on the token contract at the same block. The dashboard shows the result above the assets table, and the data file lists each token with its status.

| Status | Meaning |
|---|---|
| `match` | The contract holds exactly what the pool events account for |
| `holds_more` | The contract holds more, for example after a plain token transfer to it |
| `holds_less` | The contract holds less. The dashboard shows a warning |
| `unreadable` | The token balance could not be read |

On 7 December 2026, 91 of 93 tokens matched exactly. The other two hold more, because of these plain transfers, none of which emits a pool event:

| Token | Extra amount | Block | Transaction |
|---|---|---|---|
| STRK | 1 | 14,524,820 | [`0xb6d83f1d…b62ec9`](https://starkscan.co/tx/0xb6d83f1d7eeb2d3f554960eb168600423ec80d59c21b37b2de3a6353b62ec9) |
| STRK | 0.1 | 14,526,725 | [`0x25d6e3e2…e3ee58`](https://starkscan.co/tx/0x25d6e3e251b8a306044c32bf5bfee4cf638bd259af0b9ff6ec6e93446e3ee58) |
| SLAY | 9,611.8527 | 9,086,015 | [`0x7eed2e10…745b2e`](https://starkscan.co/tx/0x7eed2e1088ac5eb49969efc9b31bc89d4c1337f3b7b8a4198657f6690745b2e) |

---

## 🧪 Cross-check with a node that is not ours

On 7 December 2026 we repeated the figures against a [public RPC node](https://starknet-rpc.publicnode.com). We ran this check ourselves: the data source is independent, the review is not.

| Compared | Result |
|---|---|
| Pool events up to block 19,123,002 | 168,423, identical to our index |
| Net amount and `balance_of` per token, same block | 93 of 93 identical to the values we publish (for the two tokens above, the two values differ from each other) |
| Daily activity, 21 April to 6 December 2026 | 224 days with activity, no differences |
| Pool fee and its five settings | Same values and blocks |
| Contract classes | Upgrades at blocks 11,632,886 and 15,337,340 |

Balances were read at block 19,123,002. The copy of our index used to compare events reached block 19,122,142, and neither node has a pool event from block 19,122,143 to 19,123,002, so the 168,423 events are all there are up to the block of the balances.

### Check a balance yourself

Take `block` and a token's `onchain` value from `balance_check` in the data file, then ask any Starknet RPC for the same balance. This example reads STRK at block 19,140,544:

```bash
curl -s https://starknet-rpc.publicnode.com -H 'content-type: application/json' -d '{"jsonrpc":"2.0","id":1,"method":"starknet_call","params":[{"contract_address":"0x04718f5a0fc34cc1af16a1cdee98ffb20c31f5cd61d6ab07201858f4287c938d","entry_point_selector":"0x35a73cd311a05d46deda634c5ee045db92f811b4e74bca4437fcb5302b7af33","calldata":["0x040337b1af3c663e86e333bab5a4b28da8d4652a15a69beee2b677776ffe812a"]},{"block_number":19140544}]}'
```

The result is `0xb1eed808975d9bb7f226b`, in base units with 18 decimals (about 13,444,236 STRK). The public node must keep state for the requested block.

---

## 📦 Data file

[`strk20_summary.json`](https://attestation.starknet.cumulo.com.es/strk20_summary.json) feeds the dashboard. Amounts are strings in base units: divide by `10^decimals`.

| Field | Content |
|---|---|
| `schema_version` | Currently `2` |
| `generated_at`, `chain_head`, `indexed_to_block` | Freshness of the data |
| `totals` | Counters, including pool transactions with and without a fee payment. `withdrawals_fee_reimbursement` counts the fee payments |
| `daily_activity` | Per day: `dep`, `open`, `wd_user`, `wd_fee`, `new_depositors` |
| `tokens` | Per token: `net` and event counts. The totals `deposited`, `open_note_deposited` and `withdrawn` are `null`, with `totals_withheld` set to `true`, for tokens with fewer than 5 deposits or fewer than 5 withdrawals to users, because with so few events they would be the exact amounts of single events |
| `balance_check` | Block, time and per token `accounted`, `onchain`, `difference`, `status` |
| `decoding` | Pool class hash, reviewed class and events that could not be decoded |
| `registry` | Last full read of the hackathon registry and its number of entries |
| `fee_history` | Fee amount and fee collector changes |
| `interaction_buckets`, `official_infra`, `projects` | Who interacts with the pool |

---

## ⚠️ What these numbers cannot tell you

- Transfers between users inside the pool, balances per user and the sender of each withdrawal are encrypted on-chain.
- An address is not a person. Shadow accounts and anonymizers group many users under one address.
- Paymasters are identified by behaviour. Their operator is not published.
- Not every pool transaction includes a fee payment to those addresses. The reason has not been established.
- Project names are self-declared and not verified by us. Most addresses stay unidentified, which is expected in a privacy pool.

---

<div align="center">

Built and operated by **[Cumulo](https://cumulo.pro)**

</div>
