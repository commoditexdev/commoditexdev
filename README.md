# commoditexdev

![Commoditex](logo.png)


Building **Commoditex.io** an AI-powered multi-asset trading platform on Robinhood Chain.

Trade stocks, crypto, ETFs, commodities, RWAs, and perpetuals on-chain. Powered by AI.

---

## Repositories

| Repo | Description |
|------|-------------|
| [commoditex](https://github.com/commoditexdev/commoditex) | Frontend trading platform (React, TypeScript, Vite) |
| [commoditex-server](https://github.com/commoditexdev/commoditex-server) | REST API server (Node.js, Fastify, TypeScript) |
| [commoditex-contracts](https://github.com/commoditexdev/commoditex-contracts) | Solidity smart contracts on Robinhood Chain |

---

## Architecture

```
                        commoditex.io
                             |
              +--------------+--------------+
              |                             |
        [Frontend]                    [API Server]
        React + Vite                  Fastify + Node.js
        TypeScript                    TypeScript
        Tailwind CSS                  Pino logging
        Framer Motion                 SQLite / Drizzle ORM
        Wagmi + Viem                        |
              |                    +--------+--------+
              |                    |        |        |
              |              [Stocks]  [Crypto]  [Perps]
              |              Yahoo     CoinGecko  Hyperliquid
              |              Finance2  API        API (232 markets)
              |                    |
              |              [Anthropic]
              |              Claude AI
              |              (AI chat + trade execution)
              |
     +--------+--------+
     |                 |
[Robinhood Chain]  [Hyperliquid]
  EVM-compatible    Perp DEX
  Chain ID: 1996        |
     |            [EIP-712 signing]
     |            via Viem
     |
+----+----+----+----+
|         |         |
[CommoditexSynth]  [SpotRouter]  [PerpManager]
 Synthetic asset  44 tokens    NFT-based
 trading engine   factory      position tracking
```

---

## Tech Stack

### Frontend
- **React 19** with TypeScript
- **Vite** build tool
- **Tailwind CSS** + shadcn/ui components
- **Framer Motion** for animations
- **Wagmi + Viem** for wallet connection and on-chain transactions
- **TanStack Query** for data fetching
- **Wouter** for routing

### API Server
- **Node.js** with **Fastify** (migrated from Express)
- **TypeScript** with strict mode
- **Drizzle ORM** + SQLite for transaction history
- **Pino** structured logging
- **Yahoo Finance2** for real-time stock prices
- **Anthropic Claude** for AI trading assistant

### Smart Contracts
- **Solidity 0.8.24**
- **solc** (npm) for compilation - no Hardhat required
- **Viem** for deployment scripts
- Deployed on **Robinhood Chain** (EVM, Chain ID 1996)

---

## Execution Venues

Commoditex routes trades across three venues:

### 1. EquityRouter - Stocks
On-chain synthetic stock trading via oracle-priced assets. Prices sourced from Yahoo Finance, executed via `CommoditexSpotRouter`.

### 2. Hyperliquid - Perpetuals
232 perpetual markets accessed via raw HTTP API. EIP-712 signing with Viem. No SDK. Cache refreshes every 30 seconds.

### 3. CommoditexSynth - Synthetic Assets
Custom synthetic asset protocol. Supports stocks, commodities (Gold, Silver, Oil), ETFs, and RWAs (Ondo Finance, UST).

---

## Smart Contracts

| Contract | Purpose |
|----------|---------|
| `CommoditexSynth.sol` | Core synthetic asset engine |
| `CommoditexAssetFactory.sol` | Factory for 44 spot token contracts |
| `CommoditexToken.sol` | ERC-20 token for individual assets |
| `CommoditexSpotRouter.sol` | Buy/sell routing for spot assets |
| `CommoditexPerpRouter.sol` | Perpetual position opening/closing |
| `CommoditexPerpNFT.sol` | NFT representing open perp positions |
| `CommoditexPerpOracle.sol` | Price oracle for perp positions |

---

## Asset Categories

- **Stocks** - AAPL, NVDA, TSLA, MSFT, GOOGL, AMZN + 19 more
- **Crypto** - BTC, ETH, SOL, BNB, AVAX + 30 more
- **ETFs** - QQQ, SPY
- **Commodities** - Gold (XAU), Silver (XAG), Oil (WTI)
- **RWAs** - Ondo Finance (ONDO), UST (Tokenized Treasuries)
- **Perpetuals** - 232 markets via Hyperliquid

---
