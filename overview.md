# Platform Overview

Liquid.fun is a decentralized token launchpad built on Solana that enables instant token creation and trading through an automated bonding curve.

## How It Works

### 1. Token Creation

Anyone can create a token on Liquid.fun by providing:
- Token name and symbol
- Token image and description
- Optional: Transfer hook configuration (e.g., max wallet limit)
- Optional: Creator fee (0-5%)

When a token is created:
- The full supply (default 1 billion tokens) is minted to the bonding curve pool
- **Mint authority is automatically revoked** - no one can ever mint more tokens
- A bonding curve pool is initialized with virtual reserves

### 2. Bonding Curve Trading

Tokens are immediately tradable via an automated bonding curve:
- **Buy**: Send SOL, receive tokens at the current curve price
- **Sell**: Send tokens, receive SOL at the current curve price
- Price increases as more tokens are bought
- Price decreases as tokens are sold back

### 3. Graduation

When 70% of the bonding curve supply is sold (700M tokens for default supply):
- Token is marked as "graduated"
- Trading continues on the same bonding curve
- No migration to external DEX required

## Token Standards

All tokens on Liquid.fun use **Solana Token2022** with the following extensions:
- **Metadata Pointer**: On-chain metadata
- **Transfer Hook**: Optional custom transfer logic

### Transfer Hooks

Creators can enable transfer hooks to implement custom mechanics:
- **Max Wallet Limit**: Restrict maximum tokens per wallet (anti-whale)
- **Custom Hooks**: Any compliant transfer hook program

## Fees

| Fee Type | Amount | Recipient |
|----------|--------|-----------|
| Creator Fee | 0-5% | Token creator |
| Protocol Fee | 10% of creator fee | Protocol treasury |

## Security

- **No Mint Authority**: Automatically revoked at creation
- **No Freeze Authority**: Cannot freeze token accounts
- **Immutable**: Token configuration cannot be changed
- **Open Source**: All contracts are verified and open source
