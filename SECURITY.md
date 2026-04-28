# Security Policy and Audit Scope

## Overview
Pumpr implements a permissionless perpetual launchpad. This architecture requires strict isolation, robust oracle validation, and aggressive anti-manipulation controls. This document outlines the security models, threat vectors, and mitigation strategies for the protocol.

## Threat Model and Attack Vectors

### 1. Oracle Manipulation
**Threat:** Malicious actors manipulate the underlying spot price (for TWAP) or imbalance the bonding curve to trigger artificial liquidations or extract value.
**Mitigation:**
- **TWAP Oracles:** Require a minimum external pool depth (e.g., $50k) to prevent cheap manipulation of the spot price. Use a rolling 60-second window.
- **Manipulation Circuit:** If the mark price diverges from the index price by more than 3% for 60 seconds, the specific market enters a cooldown phase. No new positions can be opened; only closures are permitted.
- **Bonding Curve:** The funding rate auto-adjusts aggressively based on the long/short skew to heavily penalize one-sided manipulation.

### 2. Contagion Risk (Shared Liquidity Failure)
**Threat:** A highly volatile or manipulated long-tail market creates toxic debt that drains the entire protocol's liquidity or insurance fund.
**Mitigation:**
- **Absolute Isolation:** Markets are isolated PDAs.
- **Capped Drawdowns:** The insurance fund backstops liquidations but is structurally protected from single-market total collapse.

### 3. Sybil and Wash Trading
**Threat:** Creators wash-trade their own markets to inflate volume, climb leaderboards, or farm protocol rewards.
**Mitigation:**
- **Self-Trade Prevention:** A single wallet cannot act as both maker and taker on the same market within a 60-second window.
- **Creator Restrictions:** The creator wallet address is excluded from leaderboard rankings for their own market.
- **Sybil Filters:** Leaderboard eligibility requires a 30-day wallet age and a minimum of 1 SOL on-chain transaction history.

### 4. Creator Rug Pulls
**Threat:** Creators hype a market, extract fees, and instantly dump their market-ownership NFT, collapsing confidence.
**Mitigation:**
- **Unstake Limits:** For bonding-curve markets, the maximum creator unstake/withdrawal rate is capped at 25% per epoch.

## Data Flow and Trust Boundaries
1. **Client -> API:** Read-only data. All transaction construction happens client-side and is signed by the user's wallet.
2. **API -> Database:** The PostgreSQL database acts purely as a read-replica/indexer for fast UI queries. It holds no authoritative state.
3. **Smart Contract -> Oracles:** The Anchor program relies strictly on Pyth CPI or validated on-chain Raydium/Orca TWAPs.
4. **Smart Contract -> Vaults:** The LP vault and Insurance funds are locked in PDAs, only accessible via explicit, validated program instructions. There are no admin withdraw functions for user funds.

## Secure Development Lifecycle
- All PRs affecting the Anchor program require two independent reviews.
- Continuous Integration runs a full test suite including edge-case liquidations and oracle failure simulations.
- Mandatory third-party audits before mainnet deployment.

## Incident Response
In the event of a critical vulnerability:
1. The emergency pause function (if governance-approved) can halt *new* market creation and *new* position openings.
2. Position closures and LP withdrawals remain active.
3. Communications will be routed exclusively through the official X handle and Telegram announcements channel.
