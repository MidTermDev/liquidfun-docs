# Bonding Curve Mechanics

Liquid.fun uses a constant product bonding curve for instant token liquidity. This page explains the mathematical model and key parameters.

## Constant Product Formula

The bonding curve follows the constant product AMM formula:

```
k = virtualSolReserves × virtualTokenReserves
```

Where `k` remains constant throughout trading.

## Initial Parameters

| Parameter | Value | Description |
|-----------|-------|-------------|
| Initial Virtual SOL | 30 SOL | Starting virtual SOL reserves |
| Initial Virtual Tokens | 962.5M | Starting virtual token reserves |
| Total Supply | 1B tokens | Default total token supply |
| Bonding Curve Supply | 700M tokens | Tokens available for trading |
| Graduation Threshold | 70% | Tokens sold to mark graduation |

## Price Calculation

The current token price in SOL is:

```
price = virtualSolReserves / virtualTokenReserves
```

### Starting Price

With initial reserves of 30 SOL and 962.5M tokens:
```
startingPrice = 30 / 962,500,000 = 0.0000000312 SOL per token
```

### Starting Market Cap

```
startingMarketCap = price × totalSupply
                  = 0.0000000312 × 1,000,000,000
                  ≈ 30 SOL
```

## Buy Calculation

When buying tokens with SOL:

```javascript
// Calculate tokens received for SOL input
function calculateBuyAmount(pool, solAmount, feeBps) {
  // Deduct creator fee from input SOL
  const fee = (solAmount * feeBps) / 10000;
  const solForPool = solAmount - fee;

  // Constant product formula
  const k = pool.virtualSolReserves * pool.virtualTokenReserves;
  const newSolReserves = pool.virtualSolReserves + solForPool;
  const newTokenReserves = k / newSolReserves;

  return pool.virtualTokenReserves - newTokenReserves;
}
```

## Sell Calculation

When selling tokens for SOL:

```javascript
// Calculate SOL received for token input
function calculateSellAmount(pool, tokenAmount) {
  const k = pool.virtualSolReserves * pool.virtualTokenReserves;
  const newTokenReserves = pool.virtualTokenReserves + tokenAmount;
  const newSolReserves = k / newTokenReserves;

  let solOut = pool.virtualSolReserves - newSolReserves;

  // Cap to available real liquidity
  if (solOut > pool.realSolReserves) {
    solOut = pool.realSolReserves;
  }

  return solOut;
}
```

## Graduation

Graduation is a **visual milestone** indicating strong market interest:

- Occurs when 70% of bonding curve supply is sold (700M tokens)
- At graduation: ~80 SOL has been spent by buyers
- Graduation market cap: ~420 SOL
- **Trading continues** on the same bonding curve after graduation
- No liquidity migration to external DEX

## Price Curve Visualization

```
Price (SOL)
    │
    │                                    ╱
    │                                 ╱
    │                              ╱
    │                          ╱
    │                      ╱
    │                  ╱────── Graduation (70% sold)
    │              ╱
    │          ╱
    │      ╱
    │  ╱
    │╱
    └─────────────────────────────────────── Tokens Sold
    0                                      700M
```

## Real vs Virtual Reserves

The pool tracks both virtual and real reserves:

| Reserve Type | Description |
|--------------|-------------|
| `virtualSolReserves` | Used for price calculation, includes initial virtual liquidity |
| `virtualTokenReserves` | Used for price calculation |
| `realSolReserves` | Actual SOL in the pool (from purchases) |
| `realTokenReserves` | Actual tokens in the pool (for sale) |

**Important**: Sellers can only receive up to `realSolReserves` - you cannot extract more SOL than has been deposited.

## Slippage Protection

All trades include slippage protection:
- Default slippage: 5%
- Buy: `minTokensOut` ensures minimum tokens received
- Sell: `minSolOut` ensures minimum SOL received

Transactions revert if slippage tolerance is exceeded.
