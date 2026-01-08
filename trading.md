# Trading

How to buy and sell tokens on Liquid.fun.

## Connecting Your Wallet

1. Visit [liquid.fun](https://www.liquid.fun)
2. Click "Connect Wallet"
3. Select Phantom, Solflare, or another supported wallet
4. Approve the connection

## Finding Tokens

### Homepage
- **New Tokens**: Recently created tokens
- **Trending**: Highest volume tokens

### Search
- Search by name, symbol, or mint address
- Click a token to open its trading page

### Direct Link
Visit `liquid.fun/token/[mint-address]`

## Buying Tokens

### Step 1: Select Amount
- Enter SOL amount you want to spend
- Or use quick buttons: 0.1, 0.5, 1, 5 SOL

### Step 2: Review
- See estimated tokens you'll receive
- Price shown in USD equivalent
- Slippage: 5% default

### Step 3: Execute
1. Click "Buy [TOKEN]"
2. Approve transaction in wallet
3. Wait for confirmation

### Max Wallet Limit
Some tokens have max wallet limits:
- "Buy Max" button appears if limit applies
- Cannot exceed the maximum (e.g., 1% of supply)
- Creator wallet is exempt

## Selling Tokens

### Step 1: Switch to Sell
Click "Sell" tab in the trading panel.

### Step 2: Select Amount
- Enter token amount to sell
- Or use percentage buttons: 25%, 50%, 75%, 100%

### Step 3: Review
- See SOL you'll receive
- Fees deducted from output

### Step 4: Execute
1. Click "Sell [TOKEN]"
2. Approve transaction
3. Receive SOL in wallet

## Understanding Prices

### How Price Works
Liquid.fun uses a bonding curve:
- **Buying** increases price
- **Selling** decreases price
- Price is determined by reserves ratio

### Price Formula
```
price = virtualSolReserves / virtualTokenReserves
```

### Market Cap
```
marketCap = price × totalSupply
```

## Fees

### Creator Fee: 0-5%
- Set by token creator at creation
- Shown on trading interface
- Goes to creator wallet

### Protocol Fee
- 10% of the creator fee
- Goes to protocol treasury

### Total Fee Example
With 5% creator fee:
- Protocol takes 10% of that (0.5%)
- Creator receives 4.5%
- Total fee: 5%

## Slippage Protection

Default slippage: **5%**

- Protects against price movement during transaction
- Transaction fails if price moves more than 5%
- Prevents front-running losses

## Progress & Graduation

### Bonding Curve Progress
- Shows percentage of tokens sold
- 0% = Just launched
- 100% = Fully graduated

### Graduation (70%)
When 70% of bonding curve supply is sold:
- Token marked as "GRAD" (graduated)
- ~80 SOL total volume
- Trading continues normally

## Real-Time Updates

### Live Price
- Price updates in real-time via WebSocket
- Chart updates automatically

### Live Trades
- Trade feed shows recent buys/sells
- Updates instantly on new trades

## Trading Tips

### For Buyers
1. Check creator fee before buying
2. Look at bonding curve progress
3. Review transfer hooks (max wallet)
4. Start small to test

### For Sellers
1. Check available liquidity (real SOL reserves)
2. Large sells may have significant slippage
3. Split large orders if needed

### Risk Management
- Only invest what you can afford to lose
- New tokens are high risk
- Check creator history
- DYOR (Do Your Own Research)

## Troubleshooting

### "Insufficient balance"
Not enough SOL in wallet for purchase + fees.

### "Slippage exceeded"
Price moved too much. Try again or increase slippage.

### "Max wallet exceeded"
Token has wallet limit. Use "Buy Max" button.

### "Transaction failed"
- Wait a few seconds and retry
- Check wallet connection
- Ensure sufficient SOL for fees

### "Pool not found"
Token may not exist or pool not initialized.
