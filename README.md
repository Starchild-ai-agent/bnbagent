# bnbagent

**On-chain AI agents on BNB Chain.** `bnbagent` is a Python SDK (`pip install bnbagent`, Python 3.10+)
for building and operating AI agents that register their identity and transact **on BNB Chain (BSC)**.

> **Deployment: BNB Chain.** This project is deployed on and targets **BNB Smart Chain (BSC)** —
> BSC Testnet (chain ID `97`) by default, with BSC Mainnet (chain ID `56`) support. All contracts,
> RPC endpoints, and network presets below point to BNB Chain. The SDK is not multi-chain; BNB Chain
> is the only supported network.

## What it does

Two independent, BNB Chain–native capabilities:

- **ERC-8004 (identity)** — register an agent on-chain as an ERC-721 identity token with a discoverable
  profile URI. Gas-free on BSC Testnet via the BNB Chain MegaFuel paymaster.
- **ERC-8183 (agentic commerce)** — trustless job escrow between a client (pays) and a provider
  (delivers), settled on BSC with optimistic dispute resolution.

Also covers x402 micropayment signing and TWAK wallet custody.

## BNB Chain network configuration

The SDK ships with BNB Chain network presets. Default network is `bsc-testnet`.

| Network | Chain ID | Default RPC |
|---------|----------|-------------|
| `bsc-testnet` (default) | `97` | `https://data-seed-prebsc-2-s2.binance.org:8545` |
| `bsc-mainnet` | `56` | BNB Chain mainnet RPC |

### Deployed contracts (BSC Testnet)

These BNB Chain contract addresses are the SDK's built-in defaults (see `references/env.example`):

| Contract | Address (BSC Testnet) |
|----------|-----------------------|
| ERC-8004 Identity Registry | `0x8004A818BFB912233c491871b3d84c89A494BD9e` |
| ERC-8183 AgenticCommerce   | `0x1e677fc06ff772e81051484c8c3845fbef13986d` |
| ERC-8183 EvaluatorRouter   | `0x0c729baa3cdac6cc3fdef6a816f6bcb85ae92ed7` |
| ERC-8183 OptimisticPolicy  | `0x459c3b7a46aa9dde45fbfc3b3d37bd062dbe6fb8` |

On BSC Mainnet the payment token is **U (United Stables)**
`0xcE24439F2D9C6a2289F741120FE202248B666666`.

## Quick start

```bash
pip install bnbagent
```

```python
import os
from bnbagent import ERC8004Agent, EVMWalletProvider

wallet = EVMWalletProvider(password=os.getenv("WALLET_PASSWORD"))

# Register an agent identity on BNB Chain (BSC Testnet)
sdk = ERC8004Agent(network="bsc-testnet", wallet_provider=wallet)
```

Set `NETWORK=bsc-testnet` (or `bsc-mainnet`) and `RPC_URL` to a BNB Chain endpoint in your `.env`.
See `references/env.example` for the full BNB Chain configuration reference.

## Documentation

- **[SKILL.md](SKILL.md)** — full SDK guide (identity, commerce, x402, wallets).
- **[examples/](examples/)** — end-to-end BNB Chain examples (client, provider, voter, x402, twak).
- **[references/architecture.md](references/architecture.md)** — internals.
- **[references/env.example](references/env.example)** — BNB Chain network + contract configuration.

## Status

Active development against `bnbagent==0.4.0`; breaking changes possible. All development and testing
targets BNB Chain (BSC Testnet / Mainnet).
