<div align="center">

<img src="assets/banner.png" alt="Starknet tools by Cumulo: dashboards, monitoring and guides" width="100%">

![Network](https://img.shields.io/badge/network-Starknet%20mainnet-FFA500?labelColor=321A0C)
![Node](https://img.shields.io/badge/node-Juno-606C37?labelColor=321A0C)
![STRK20 data](https://img.shields.io/badge/STRK20%20data-every%205%20min-606C37?labelColor=321A0C)
![Endpoints](https://img.shields.io/badge/RPC%20and%20WebSocket-public-A86A24?labelColor=321A0C)

**[Starknet services](https://cumulo.pro/services/starknet)** &nbsp;·&nbsp; **[STRK20 dashboard](https://cumulo.pro/services/starknet/strk20)** &nbsp;·&nbsp; **[Public endpoints](#-public-endpoints)** &nbsp;·&nbsp; **[Revision history](#-revision-history)**

</div>

Cumulo runs Starknet infrastructure and publishes here what we build around it: a dashboard for the STRK20 privacy pool, monitoring for Juno nodes and attestation validators, public endpoints and the validator resources shown on our Starknet page.

---

## 🕓 Revision history

What changes in this repository, newest first.

| Date | In short |
|---|---|
| **December 2026** (current) | STRK20 privacy pool dashboard |
| **January 2026** | Juno full node and attestation guides on Sepolia |
| **July 2025** | Juno monitoring, public endpoints and validator resources |
| **April to June 2025** | First Juno metrics references |

<details open>
<summary><b>December 2026</b></summary>

**➕ Added**
- [STRK20 privacy pool dashboard](strk20/README.md): metrics, method, daily balance check and public data file.
- Repository front page with banner and documentation index.

**🔼 Improved**
- Every document states whether it is current, reference or historical.

</details>

<details>
<summary><b>January 2026</b></summary>

**➕ Added**
- Guide to run a Juno full node on Sepolia.
- Guide to run the attestation validator on Sepolia.

</details>

<details>
<summary><b>April to July 2025</b></summary>

**➕ Added**
- Juno node metrics and attestation metrics references.
- Grafana dashboard for Juno nodes.
- Public RPC and WebSocket endpoints.
- Validator resources list used by the Starknet services page.

</details>

---

## 📊 STRK20 privacy pool

Deposits, withdrawals, assets, pool fee and who interacts with the [STRK20](https://strk20.starknet.io/docs/contract-addresses) privacy pool, built from the pool's own events. Once a day the amounts are compared with the real token balances of the contract, and the result is published with the data.

<a href="https://cumulo.pro/services/starknet/strk20">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="strk20/assets/strk20-dark.png">
  <img src="strk20/assets/strk20-light.png" alt="STRK20 Privacy Pool dashboard by Cumulo" width="100%">
</picture>
</a>

<sub>Screenshot taken on 7 December 2026. Live figures are on the dashboard.</sub>

**[Open the dashboard](https://cumulo.pro/services/starknet/strk20)** &nbsp;·&nbsp; **[Method and limits](strk20/README.md)** &nbsp;·&nbsp; **[Data file (JSON)](https://attestation.starknet.cumulo.com.es/strk20_summary.json)**

---

## 📡 Juno monitoring

For operators of Juno nodes and attestation validators:

| Resource | What it gives you |
|---|---|
| [Grafana dashboard](juno/JUNO%20Node%20by%20Cumulo-1752653324274.json) | Sync, attestation, RPC load, CPU and memory |
| [Node metrics](juno/metrics.md) | What each Juno metric means |
| [Attestation metrics](juno/attestation_metrics.md) | Attestation activity and suggested alert rules |

Setup guides: [full node with Juno](https://cumulo.pro/services/starknet/install) and [validator attestation](https://cumulo.pro/services/starknet/install_attest).

---

## 🔌 Public endpoints

Starknet mainnet, no API key.

| Type | URL |
|---|---|
| JSON-RPC | `https://rpc.starknet.cumulo.com.es` |
| WebSocket | `wss://ws.starknet.cumulo.com.es` |

```bash
curl -s https://rpc.starknet.cumulo.com.es -H 'content-type: application/json' -d '{"jsonrpc":"2.0","id":1,"method":"starknet_blockHashAndNumber","params":[]}'
```

How to test both: [endpoints page](juno/starknet-endpoints.md).

---

## ➕ Add your validator resources

The [Starknet services page](https://cumulo.pro/services/starknet) lists tools and guides from validators of the ecosystem, read from [`data/validators.json`](data/validators.json). Open a pull request to add or update your entry: [how to do it](data/README.md).

---

## 📚 Documentation

| Status | Document |
|---|---|
| Current | [STRK20 privacy pool dashboard](strk20/README.md) |
| Current | [Juno monitoring](juno/README.md) |
| Current | [Public endpoints](juno/starknet-endpoints.md) |
| Current | [Validator resources](data/README.md) |
| Reference | [Juno node metrics](juno/metrics.md) |
| Reference | [Attestation metrics](juno/attestation_metrics.md) |
| Historical | [Juno full node on Sepolia](juno/starknet-juno.md) |
| Historical | [Attestation with Juno on Sepolia](juno/starknet-attestation-juno-testnet.md) |

---

## 🗂️ Repository layout

```text
assets/    banner and social preview
strk20/    STRK20 dashboard documentation and screenshots
juno/      monitoring references, Grafana dashboard and guides
data/      validator resources used by the Starknet services page
```

---

## 💬 Feedback

Feedback from validators, developers and other operators is welcome. Please open an issue in this repository.

<div align="center">

Built and operated by **[Cumulo](https://cumulo.pro)**

</div>
