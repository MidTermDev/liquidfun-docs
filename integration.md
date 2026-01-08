# Integration Guide

This guide is for platforms looking to integrate Liquid.fun tokens and trading data (DEXScreener, Birdeye, GMGN, Axiom, etc.).

## Quick Start

### Program IDs

```
HookDex Program:     HkTL4iwjjcYi3Y8UTfTm9YsJL7imRQGneDDSQsvd27Ea
Max Wallet Hook:     27dMDsx9vjjeeyzNS7BNXVqzaRxb3osrRtVAm7ABHFY7
Token Program:       TokenzQdBNbLqP5VEhdkAS6EPFLC1PHnBqCXEpPxuEb (Token2022)
```

### Key Characteristics

- All tokens use **Token2022** (not legacy SPL Token)
- Bonding curve AMM (constant product)
- No external liquidity pools (Raydium, Orca, etc.)
- All liquidity is in the HookDex program pools

## Identifying Liquid.fun Tokens

### Method 1: Check TokenConfig PDA

```javascript
const PROGRAM_ID = new PublicKey("HkTL4iwjjcYi3Y8UTfTm9YsJL7imRQGneDDSQsvd27Ea");

function getTokenConfigPDA(mint) {
  const [pda] = PublicKey.findProgramAddressSync(
    [Buffer.from("token_config"), mint.toBuffer()],
    PROGRAM_ID
  );
  return pda;
}

// If this account exists, it's a Liquid.fun token
const tokenConfig = await connection.getAccountInfo(getTokenConfigPDA(mint));
const isLiquidFunToken = tokenConfig !== null;
```

### Method 2: Check Pool PDA

```javascript
function getPoolPDA(mint) {
  const [pda] = PublicKey.findProgramAddressSync(
    [Buffer.from("pool"), mint.toBuffer()],
    PROGRAM_ID
  );
  return pda;
}
```

## Fetching Token Data

### TokenConfig Account Structure

```
Offset  Size  Field
──────────────────────────────────────
0       8     Discriminator [92, 73, 255, 43, 107, 51, 117, 101]
8       32    mint (Pubkey)
40      32    creator (Pubkey)
72      1     transfer_hook_program Option discriminator (0=None, 1=Some)
73      32    transfer_hook_program (Pubkey, if Some)
105     2     creator_fee_bps (u16, little-endian)
107     8     total_supply (u64, little-endian)
115     4     name_len (u32)
119     var   name (UTF-8 string)
...     4     symbol_len (u32)
...     var   symbol (UTF-8 string)
...     4     uri_len (u32)
...     var   uri (UTF-8 string)
...     8     created_at (i64, Unix timestamp)
...     1     bump (u8)
```

### Pool Account Structure

```
Offset  Size  Field
──────────────────────────────────────
0       8     Discriminator [241, 154, 109, 4, 17, 177, 109, 188]
8       32    mint (Pubkey)
40      32    token_config (Pubkey)
72      8     virtual_sol_reserves (u64, lamports)
80      8     virtual_token_reserves (u64, raw tokens)
88      8     real_sol_reserves (u64, lamports)
96      8     real_token_reserves (u64, raw tokens)
104     8     tokens_sold (u64, raw tokens)
112     8     total_supply (u64, raw tokens)
120     8     bonding_curve_supply (u64, raw tokens)
128     1     is_active (bool)
129     8     total_volume (u64, lamports)
137     1     bump (u8)
```

## Price Calculation

### Current Price

```javascript
const TOKEN_DECIMALS = 6;

function calculatePrice(pool) {
  const virtualSol = Number(pool.virtual_sol_reserves) / 1e9; // lamports to SOL
  const virtualTokens = Number(pool.virtual_token_reserves) / 10**TOKEN_DECIMALS;
  return virtualSol / virtualTokens; // SOL per token
}
```

### Market Cap

```javascript
function calculateMarketCap(pool) {
  const price = calculatePrice(pool);
  const totalSupply = Number(pool.total_supply) / 10**TOKEN_DECIMALS;
  return price * totalSupply; // in SOL
}
```

### Liquidity (TVL)

```javascript
function calculateLiquidity(pool) {
  return Number(pool.real_sol_reserves) / 1e9; // SOL
}
```

## Indexing Trades

### TradeEvent Structure

All trades emit a `TradeEvent`:

```
Discriminator: [189, 219, 127, 211, 78, 230, 97, 238]

Offset  Size  Field
──────────────────────────────────────
0       8     Discriminator
8       32    pool (Pubkey)
40      32    mint (Pubkey)
72      32    trader (Pubkey)
104     1     is_buy (bool: 1=buy, 0=sell)
105     8     sol_amount (u64, lamports)
113     8     token_amount (u64, raw tokens)
121     8     virtual_sol_reserves (u64, post-trade)
129     8     virtual_token_reserves (u64, post-trade)
137     8     timestamp (i64, Unix timestamp)
```

### Parsing Trade Events

```javascript
const TRADE_EVENT_DISCRIMINATOR = [189, 219, 127, 211, 78, 230, 97, 238];

function parseTradeEvent(data) {
  // Check discriminator
  for (let i = 0; i < 8; i++) {
    if (data[i] !== TRADE_EVENT_DISCRIMINATOR[i]) return null;
  }

  return {
    pool: new PublicKey(data.slice(8, 40)),
    mint: new PublicKey(data.slice(40, 72)),
    trader: new PublicKey(data.slice(72, 104)),
    isBuy: data[104] === 1,
    solAmount: data.readBigUInt64LE(105),
    tokenAmount: data.readBigUInt64LE(113),
    virtualSolReserves: data.readBigUInt64LE(121),
    virtualTokenReserves: data.readBigUInt64LE(129),
    timestamp: Number(data.readBigInt64LE(137)),
  };
}
```

### Finding Trade Events in Transactions

```javascript
async function getTradesFromTransaction(connection, signature) {
  const tx = await connection.getParsedTransaction(signature, {
    maxSupportedTransactionVersion: 0,
  });

  if (!tx?.meta?.logMessages) return null;

  for (const log of tx.meta.logMessages) {
    if (log.includes('Program data:')) {
      const dataMatch = log.match(/Program data: (.+)/);
      if (dataMatch) {
        const data = Buffer.from(dataMatch[1], 'base64');
        const trade = parseTradeEvent(data);
        if (trade) return trade;
      }
    }
  }
  return null;
}
```

## WebSocket Subscription

### Subscribe to Pool Account Changes

```javascript
const poolPDA = getPoolPDA(mint);

const subscriptionId = connection.onAccountChange(
  poolPDA,
  (accountInfo) => {
    const pool = parsePoolAccount(accountInfo.data);
    const newPrice = calculatePrice(pool);
    // Handle price update
  },
  'confirmed'
);
```

### Subscribe to Program Logs (All Trades)

```javascript
connection.onLogs(
  PROGRAM_ID,
  (logs) => {
    // Parse TradeEvent from logs
    for (const log of logs.logs) {
      if (log.includes('Program data:')) {
        // Parse and handle trade event
      }
    }
  },
  'confirmed'
);
```

## Token Metadata

Token metadata follows the Metaplex standard:

```json
{
  "name": "Token Name",
  "symbol": "SYMBOL",
  "description": "Token description",
  "image": "https://ipfs.io/ipfs/...",
  "external_url": "https://...",
  "twitter": "https://x.com/...",
  "website": "https://..."
}
```

Metadata URI is stored in the TokenConfig account.

## Transfer Hook Considerations

When indexing transfers or building transactions, be aware:

1. **Check for transfer hooks**: `tokenConfig.transfer_hook_program`
2. **Resolve extra accounts**: Use `getExtraAccountMetas()` from `@solana/spl-token`
3. **Include hook accounts**: Required for successful transfers

```javascript
import {
  getExtraAccountMetaAddress,
  getExtraAccountMetas,
  resolveExtraAccountMeta
} from '@solana/spl-token';

// Get extra account meta list PDA
const extraMetasPDA = getExtraAccountMetaAddress(mint, hookProgram);

// Fetch and parse extra metas
const extraMetasInfo = await connection.getAccountInfo(extraMetasPDA);
const extraMetas = getExtraAccountMetas(extraMetasInfo);

// Resolve each meta for the specific transfer
for (const meta of extraMetas) {
  const resolved = await resolveExtraAccountMeta(
    connection, meta, previousMetas, instructionData, hookProgram
  );
  // Add to transaction accounts
}
```

## Example: Full Token Info Fetch

```javascript
async function getLiquidFunTokenInfo(connection, mintAddress) {
  const mint = new PublicKey(mintAddress);
  const PROGRAM_ID = new PublicKey("HkTL4iwjjcYi3Y8UTfTm9YsJL7imRQGneDDSQsvd27Ea");

  // Derive PDAs
  const [tokenConfig] = PublicKey.findProgramAddressSync(
    [Buffer.from("token_config"), mint.toBuffer()], PROGRAM_ID
  );
  const [pool] = PublicKey.findProgramAddressSync(
    [Buffer.from("pool"), mint.toBuffer()], PROGRAM_ID
  );

  // Fetch accounts
  const [tokenConfigInfo, poolInfo] = await Promise.all([
    connection.getAccountInfo(tokenConfig),
    connection.getAccountInfo(pool),
  ]);

  if (!tokenConfigInfo || !poolInfo) {
    return null; // Not a Liquid.fun token
  }

  // Parse pool data
  const poolData = poolInfo.data.slice(8);
  const virtualSolReserves = poolData.readBigUInt64LE(64);
  const virtualTokenReserves = poolData.readBigUInt64LE(72);
  const realSolReserves = poolData.readBigUInt64LE(80);
  const totalSupply = poolData.readBigUInt64LE(104);
  const totalVolume = poolData.readBigUInt64LE(129);

  // Calculate metrics
  const price = Number(virtualSolReserves) / Number(virtualTokenReserves);
  const marketCap = price * Number(totalSupply) / 1e6; // in lamports
  const liquidity = Number(realSolReserves);

  return {
    mint: mintAddress,
    price: price * 1e3, // Adjust for decimals
    marketCapLamports: marketCap,
    liquidityLamports: liquidity,
    volumeLamports: Number(totalVolume),
    totalSupply: Number(totalSupply),
  };
}
```

## Support

For integration support:
- Twitter/X: [@liquidPayouts](https://x.com/liquidpayouts)
- Telegram: [LiquidFlywheel](https://t.me/LiquidFlywheel)
