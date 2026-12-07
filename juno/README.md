# 📡 Juno Node Monitoring: Prometheus and Grafana

> **Current.**

Resources to monitor a [Juno](https://github.com/NethermindEth/juno) node, the Starknet full node written in Go, and the attestation validator that runs on top of it: sync status, attestation activity, RPC traffic and system usage.

---

## 📁 Resources

| Resource | What it gives you |
|---|---|
| [Grafana dashboard: JUNO Node by Cumulo](JUNO%20Node%20by%20Cumulo-1752653324274.json) | Importable dashboard with sync, attestation, RPC load, CPU and memory |
| [Juno node metrics](metrics.md) | Metrics exported on `/metrics`: sync state, RPC counters, memory and timing histograms |
| [Attestation metrics](attestation_metrics.md) | Epochs, assigned blocks and confirmations, with suggested alert rules |
| [Public endpoints](starknet-endpoints.md) | Cumulo's mainnet RPC and WebSocket, and how to test them |

<img width="100%" alt="JUNO Node by Cumulo dashboard in Grafana" src="https://github.com/user-attachments/assets/f32ee4b9-d09f-4c1e-b5b1-69005e8cd83a" />

---

## 📚 Setup guides

Current step-by-step guides are on the web:

- [Starknet full node with Juno](https://cumulo.pro/services/starknet/install)
- [Starknet validator attestation](https://cumulo.pro/services/starknet/install_attest)

Earlier Sepolia testnet notes, kept as history:

- [Juno full node on Sepolia](starknet-juno.md)
- [Attestation with Juno on Sepolia](starknet-attestation-juno-testnet.md)

---

<div align="center">

Built and operated by **[Cumulo](https://cumulo.pro)**

</div>
