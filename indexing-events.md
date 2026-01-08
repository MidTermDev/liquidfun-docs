# Indexing Events

Guide for indexing Liquid.fun events for data platforms.

## Event Types

Liquid.fun emits two main event types:

1. **TokenCreatedEvent** - When a new token is created
2. **TradeEvent** - On every buy/sell transaction

## Finding Events in Transaction Logs

Events are emitted as base64-encoded data in transaction logs:

```javascript
// Example transaction log
[
  "Program HkTL4iwjjcYi3Y8UTfTm9YsJL7imRQGneDDSQsvd27Ea invoke [1]",
  "Program log: Instruction: Buy",
  "Program data: vdt/006hYe4AAA...",  // <-- Event data here
  "Program HkTL4iwjjcYi3Y8UTfTm9YsJL7imRQGneDDSQsvd27Ea consumed 50000 of 200000 compute units",
  "Program HkTL4iwjjcYi3Y8UTfTm9YsJL7imRQGneDDSQsvd27Ea success"
]
```

## Parsing Events

### TradeEvent Parser (JavaScript)

```javascript
const TRADE_EVENT_DISCRIMINATOR = Buffer.from([189, 219, 127, 211, 78, 230, 97, 238]);

function parseTradeEvent(base64Data) {
  const data = Buffer.from(base64Data, 'base64');

  // Check discriminator
  if (!data.slice(0, 8).equals(TRADE_EVENT_DISCRIMINATOR)) {
    return null;
  }

  return {
    pool: new PublicKey(data.slice(8, 40)).toBase58(),
    mint: new PublicKey(data.slice(40, 72)).toBase58(),
    trader: new PublicKey(data.slice(72, 104)).toBase58(),
    isBuy: data[104] === 1,
    solAmount: data.readBigUInt64LE(105),
    tokenAmount: data.readBigUInt64LE(113),
    virtualSolReserves: data.readBigUInt64LE(121),
    virtualTokenReserves: data.readBigUInt64LE(129),
    timestamp: Number(data.readBigInt64LE(137)),
  };
}

// Usage
async function indexTransaction(connection, signature) {
  const tx = await connection.getParsedTransaction(signature, {
    maxSupportedTransactionVersion: 0,
  });

  for (const log of tx.meta.logMessages || []) {
    if (log.startsWith('Program data:')) {
      const base64 = log.replace('Program data: ', '');
      const trade = parseTradeEvent(base64);
      if (trade) {
        console.log('Found trade:', trade);
        // Index to your database
      }
    }
  }
}
```

### TokenCreatedEvent Parser

```javascript
const TOKEN_CREATED_DISCRIMINATOR = Buffer.from([96, 122, 113, 138, 50, 227, 149, 57]);

function parseTokenCreatedEvent(base64Data) {
  const data = Buffer.from(base64Data, 'base64');

  if (!data.slice(0, 8).equals(TOKEN_CREATED_DISCRIMINATOR)) {
    return null;
  }

  let offset = 8;

  const mint = new PublicKey(data.slice(offset, offset + 32)).toBase58();
  offset += 32;

  const creator = new PublicKey(data.slice(offset, offset + 32)).toBase58();
  offset += 32;

  // Read name string
  const nameLen = data.readUInt32LE(offset);
  offset += 4;
  const name = data.slice(offset, offset + nameLen).toString('utf8');
  offset += nameLen;

  // Read symbol string
  const symbolLen = data.readUInt32LE(offset);
  offset += 4;
  const symbol = data.slice(offset, offset + symbolLen).toString('utf8');
  offset += symbolLen;

  // Read optional transfer hook
  const hasHook = data[offset] === 1;
  offset += 1;
  let transferHookProgram = null;
  if (hasHook) {
    transferHookProgram = new PublicKey(data.slice(offset, offset + 32)).toBase58();
    offset += 32;
  }

  const timestamp = Number(data.readBigInt64LE(offset));

  return {
    mint,
    creator,
    name,
    symbol,
    transferHookProgram,
    timestamp,
  };
}
```

## Historical Indexing

### Get All Pool Transactions

```javascript
const PROGRAM_ID = new PublicKey('HkTL4iwjjcYi3Y8UTfTm9YsJL7imRQGneDDSQsvd27Ea');

async function getAllPoolTransactions(connection, mint) {
  const [pool] = PublicKey.findProgramAddressSync(
    [Buffer.from('pool'), new PublicKey(mint).toBuffer()],
    PROGRAM_ID
  );

  let allSignatures = [];
  let before = undefined;

  while (true) {
    const signatures = await connection.getSignaturesForAddress(pool, {
      limit: 1000,
      before,
    });

    if (signatures.length === 0) break;

    allSignatures.push(...signatures);
    before = signatures[signatures.length - 1].signature;

    // Rate limit protection
    await new Promise(r => setTimeout(r, 100));
  }

  return allSignatures;
}
```

### Batch Process Transactions

```javascript
async function indexAllTrades(connection, mint) {
  const signatures = await getAllPoolTransactions(connection, mint);
  const trades = [];

  // Process in batches
  const BATCH_SIZE = 20;

  for (let i = 0; i < signatures.length; i += BATCH_SIZE) {
    const batch = signatures.slice(i, i + BATCH_SIZE);

    const results = await Promise.all(
      batch.map(async (sig) => {
        try {
          const tx = await connection.getParsedTransaction(sig.signature, {
            maxSupportedTransactionVersion: 0,
          });

          for (const log of tx?.meta?.logMessages || []) {
            if (log.startsWith('Program data:')) {
              const trade = parseTradeEvent(log.replace('Program data: ', ''));
              if (trade && trade.mint === mint) {
                return {
                  ...trade,
                  signature: sig.signature,
                  blockTime: sig.blockTime,
                };
              }
            }
          }
        } catch (e) {
          console.error(`Error processing ${sig.signature}:`, e);
        }
        return null;
      })
    );

    trades.push(...results.filter(Boolean));

    // Rate limit
    await new Promise(r => setTimeout(r, 200));
  }

  return trades;
}
```

## Real-Time Indexing

### Subscribe to Program Logs

```javascript
function subscribeToTrades(connection, callback) {
  return connection.onLogs(
    PROGRAM_ID,
    (logInfo) => {
      for (const log of logInfo.logs) {
        if (log.startsWith('Program data:')) {
          const trade = parseTradeEvent(log.replace('Program data: ', ''));
          if (trade) {
            callback({
              ...trade,
              signature: logInfo.signature,
            });
          }
        }
      }
    },
    'confirmed'
  );
}

// Usage
const subscriptionId = subscribeToTrades(connection, (trade) => {
  console.log('New trade:', trade);
  // Insert into database
});

// Cleanup
// connection.removeOnLogsListener(subscriptionId);
```

### Subscribe to Specific Token

```javascript
function subscribeToTokenTrades(connection, mint, callback) {
  const [pool] = PublicKey.findProgramAddressSync(
    [Buffer.from('pool'), new PublicKey(mint).toBuffer()],
    PROGRAM_ID
  );

  return connection.onAccountChange(
    pool,
    async (accountInfo, context) => {
      // Pool state changed = trade happened
      // Fetch recent transaction to get trade details
      const signatures = await connection.getSignaturesForAddress(pool, { limit: 1 });
      if (signatures.length > 0) {
        const tx = await connection.getParsedTransaction(signatures[0].signature, {
          maxSupportedTransactionVersion: 0,
        });
        // Parse and callback with trade
      }
    },
    'confirmed'
  );
}
```

## Data Schema

### Recommended Trade Table

```sql
CREATE TABLE trades (
  id SERIAL PRIMARY KEY,
  signature VARCHAR(88) UNIQUE NOT NULL,
  mint VARCHAR(44) NOT NULL,
  pool VARCHAR(44) NOT NULL,
  trader VARCHAR(44) NOT NULL,
  is_buy BOOLEAN NOT NULL,
  sol_amount BIGINT NOT NULL,
  token_amount BIGINT NOT NULL,
  price DECIMAL(24, 12),
  virtual_sol_reserves BIGINT,
  virtual_token_reserves BIGINT,
  timestamp TIMESTAMP NOT NULL,
  block_time TIMESTAMP,
  created_at TIMESTAMP DEFAULT NOW(),

  INDEX idx_mint (mint),
  INDEX idx_trader (trader),
  INDEX idx_timestamp (timestamp)
);
```

### Recommended Token Table

```sql
CREATE TABLE tokens (
  mint VARCHAR(44) PRIMARY KEY,
  name VARCHAR(32) NOT NULL,
  symbol VARCHAR(10) NOT NULL,
  uri TEXT,
  image TEXT,
  creator VARCHAR(44) NOT NULL,
  creator_fee_bps INTEGER DEFAULT 0,
  transfer_hook_program VARCHAR(44),
  total_supply BIGINT,
  created_at TIMESTAMP NOT NULL,

  -- Calculated fields (update periodically)
  current_price DECIMAL(24, 12),
  market_cap DECIMAL(24, 12),
  volume_24h DECIMAL(24, 12),
  holders_count INTEGER,

  INDEX idx_created (created_at),
  INDEX idx_market_cap (market_cap)
);
```

## Performance Tips

1. **Use dedicated RPC** - Public RPCs rate limit aggressively
2. **Batch requests** - Process transactions in parallel batches
3. **Cache results** - Don't re-fetch already indexed transactions
4. **Use WebSocket** - For real-time updates instead of polling
5. **Index incrementally** - Only fetch new transactions since last indexed
