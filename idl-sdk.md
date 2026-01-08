# IDL & SDK

Resources for building on Liquid.fun.

## IDL (Interface Definition Language)

The complete IDL for the HookDex program is included in this documentation.

**Download:** [hookdex-idl.json](hookdex-idl.json)

You can also fetch it programmatically from the deployed program using Anchor.

### IDL Summary

```json
{
  "address": "HkTL4iwjjcYi3Y8UTfTm9YsJL7imRQGneDDSQsvd27Ea",
  "metadata": {
    "name": "hookdex",
    "version": "0.1.0",
    "description": "HookDex - Token2022 DEX with Transfer Hooks"
  },
  "instructions": [
    "initialize_protocol",
    "create_token",
    "initialize_pool",
    "buy",
    "sell"
  ],
  "accounts": ["Pool", "ProtocolConfig", "TokenConfig"],
  "events": ["TokenCreatedEvent", "TradeEvent"],
  "errors": [...]
}
```

## JavaScript/TypeScript SDK

### Installation

```bash
npm install @solana/web3.js @solana/spl-token @coral-xyz/anchor
```

### Basic Setup

```typescript
import { Connection, PublicKey, Keypair } from '@solana/web3.js';
import { Program, AnchorProvider } from '@coral-xyz/anchor';
import idl from './hookdex.json';

const PROGRAM_ID = new PublicKey('HkTL4iwjjcYi3Y8UTfTm9YsJL7imRQGneDDSQsvd27Ea');

// Setup connection
const connection = new Connection('https://api.mainnet-beta.solana.com');

// Create program instance (with Anchor)
const provider = new AnchorProvider(connection, wallet, {});
const program = new Program(idl, PROGRAM_ID, provider);
```

### PDA Derivation

```typescript
function getTokenConfigPDA(mint: PublicKey): PublicKey {
  const [pda] = PublicKey.findProgramAddressSync(
    [Buffer.from('token_config'), mint.toBuffer()],
    PROGRAM_ID
  );
  return pda;
}

function getPoolPDA(mint: PublicKey): PublicKey {
  const [pda] = PublicKey.findProgramAddressSync(
    [Buffer.from('pool'), mint.toBuffer()],
    PROGRAM_ID
  );
  return pda;
}

function getPoolSolVaultPDA(mint: PublicKey): PublicKey {
  const [pda] = PublicKey.findProgramAddressSync(
    [Buffer.from('pool_sol_vault'), mint.toBuffer()],
    PROGRAM_ID
  );
  return pda;
}

function getProtocolConfigPDA(): PublicKey {
  const [pda] = PublicKey.findProgramAddressSync(
    [Buffer.from('protocol_config')],
    PROGRAM_ID
  );
  return pda;
}
```

### Fetch Pool Data

```typescript
interface PoolData {
  mint: PublicKey;
  virtualSolReserves: bigint;
  virtualTokenReserves: bigint;
  realSolReserves: bigint;
  realTokenReserves: bigint;
  tokensSold: bigint;
  totalSupply: bigint;
  isActive: boolean;
  totalVolume: bigint;
}

async function getPoolData(connection: Connection, mint: PublicKey): Promise<PoolData | null> {
  const pool = getPoolPDA(mint);
  const accountInfo = await connection.getAccountInfo(pool);

  if (!accountInfo) return null;

  const data = accountInfo.data.slice(8); // Skip discriminator

  return {
    mint: new PublicKey(data.subarray(0, 32)),
    virtualSolReserves: data.readBigUInt64LE(64),
    virtualTokenReserves: data.readBigUInt64LE(72),
    realSolReserves: data.readBigUInt64LE(80),
    realTokenReserves: data.readBigUInt64LE(88),
    tokensSold: data.readBigUInt64LE(96),
    totalSupply: data.readBigUInt64LE(104),
    isActive: data[120] === 1,
    totalVolume: data.readBigUInt64LE(121),
  };
}
```

### Calculate Price

```typescript
const TOKEN_DECIMALS = 6;

function calculatePrice(pool: PoolData): number {
  const virtualSol = Number(pool.virtualSolReserves) / 1e9;
  const virtualTokens = Number(pool.virtualTokenReserves) / 10 ** TOKEN_DECIMALS;
  return virtualSol / virtualTokens;
}

function calculateMarketCap(pool: PoolData): number {
  const price = calculatePrice(pool);
  const totalSupply = Number(pool.totalSupply) / 10 ** TOKEN_DECIMALS;
  return price * totalSupply;
}
```

### Execute Buy

```typescript
import {
  Transaction,
  TransactionInstruction,
  SystemProgram,
  LAMPORTS_PER_SOL,
} from '@solana/web3.js';
import {
  TOKEN_2022_PROGRAM_ID,
  getAssociatedTokenAddressSync,
  createAssociatedTokenAccountInstruction,
} from '@solana/spl-token';

const BUY_DISCRIMINATOR = Buffer.from([102, 6, 61, 18, 1, 218, 235, 234]);

async function buyTokens(
  connection: Connection,
  wallet: any,
  mint: PublicKey,
  solAmount: bigint,
  minTokensOut: bigint
): Promise<string> {
  const pool = getPoolPDA(mint);
  const tokenConfig = getTokenConfigPDA(mint);
  const protocolConfig = getProtocolConfigPDA();
  const poolSolVault = getPoolSolVaultPDA(mint);
  const poolTokenAccount = getAssociatedTokenAddressSync(mint, pool, true, TOKEN_2022_PROGRAM_ID);
  const buyerTokenAccount = getAssociatedTokenAddressSync(mint, wallet.publicKey, false, TOKEN_2022_PROGRAM_ID);

  // Fetch creator from token config
  const tokenConfigInfo = await connection.getAccountInfo(tokenConfig);
  const creator = new PublicKey(tokenConfigInfo!.data.subarray(8 + 32, 8 + 64));

  // Fetch fee recipient from protocol config
  const protocolConfigInfo = await connection.getAccountInfo(protocolConfig);
  const feeRecipient = new PublicKey(protocolConfigInfo!.data.subarray(40, 72));

  const tx = new Transaction();

  // Create buyer token account if needed
  try {
    await connection.getAccountInfo(buyerTokenAccount);
  } catch {
    tx.add(createAssociatedTokenAccountInstruction(
      wallet.publicKey,
      buyerTokenAccount,
      wallet.publicKey,
      mint,
      TOKEN_2022_PROGRAM_ID
    ));
  }

  // Build instruction data
  const data = Buffer.alloc(24);
  BUY_DISCRIMINATOR.copy(data, 0);
  data.writeBigUInt64LE(solAmount, 8);
  data.writeBigUInt64LE(minTokensOut, 16);

  // Buy instruction
  tx.add(new TransactionInstruction({
    programId: PROGRAM_ID,
    keys: [
      { pubkey: protocolConfig, isSigner: false, isWritable: true },
      { pubkey: tokenConfig, isSigner: false, isWritable: false },
      { pubkey: pool, isSigner: false, isWritable: true },
      { pubkey: poolSolVault, isSigner: false, isWritable: true },
      { pubkey: poolTokenAccount, isSigner: false, isWritable: true },
      { pubkey: mint, isSigner: false, isWritable: false },
      { pubkey: wallet.publicKey, isSigner: true, isWritable: true },
      { pubkey: buyerTokenAccount, isSigner: false, isWritable: true },
      { pubkey: creator, isSigner: false, isWritable: true },
      { pubkey: feeRecipient, isSigner: false, isWritable: true },
      { pubkey: TOKEN_2022_PROGRAM_ID, isSigner: false, isWritable: false },
      { pubkey: SystemProgram.programId, isSigner: false, isWritable: false },
    ],
    data,
  }));

  // Sign and send
  const { blockhash } = await connection.getLatestBlockhash();
  tx.recentBlockhash = blockhash;
  tx.feePayer = wallet.publicKey;

  const signed = await wallet.signTransaction(tx);
  const signature = await connection.sendRawTransaction(signed.serialize());

  await connection.confirmTransaction(signature);
  return signature;
}
```

## Python SDK

### Installation

```bash
pip install solana anchorpy
```

### Basic Usage

```python
from solana.rpc.api import Client
from solana.publickey import PublicKey
import struct

PROGRAM_ID = PublicKey("HkTL4iwjjcYi3Y8UTfTm9YsJL7imRQGneDDSQsvd27Ea")

def get_pool_pda(mint: PublicKey) -> PublicKey:
    seeds = [b"pool", bytes(mint)]
    pda, _ = PublicKey.find_program_address(seeds, PROGRAM_ID)
    return pda

def get_pool_data(client: Client, mint: PublicKey):
    pool = get_pool_pda(mint)
    account = client.get_account_info(pool)

    if not account.value:
        return None

    data = account.value.data[8:]  # Skip discriminator

    return {
        "virtual_sol_reserves": struct.unpack_from("<Q", data, 64)[0],
        "virtual_token_reserves": struct.unpack_from("<Q", data, 72)[0],
        "real_sol_reserves": struct.unpack_from("<Q", data, 80)[0],
        "real_token_reserves": struct.unpack_from("<Q", data, 88)[0],
        "tokens_sold": struct.unpack_from("<Q", data, 96)[0],
        "total_supply": struct.unpack_from("<Q", data, 104)[0],
        "total_volume": struct.unpack_from("<Q", data, 121)[0],
    }

# Usage
client = Client("https://api.mainnet-beta.solana.com")
mint = PublicKey("8qAmURnXkHm8Ty8XygZYenjDMB4vhTNNccQhJLXYCiWA")
pool = get_pool_data(client, mint)
print(pool)
```

## Rust SDK

### Cargo.toml

```toml
[dependencies]
anchor-lang = "0.31"
solana-sdk = "1.18"
```

### Usage

```rust
use anchor_lang::prelude::*;
use solana_sdk::pubkey::Pubkey;

pub const PROGRAM_ID: Pubkey = pubkey!("HkTL4iwjjcYi3Y8UTfTm9YsJL7imRQGneDDSQsvd27Ea");

pub fn get_pool_pda(mint: &Pubkey) -> Pubkey {
    let (pda, _) = Pubkey::find_program_address(
        &[b"pool", mint.as_ref()],
        &PROGRAM_ID,
    );
    pda
}

pub fn get_token_config_pda(mint: &Pubkey) -> Pubkey {
    let (pda, _) = Pubkey::find_program_address(
        &[b"token_config", mint.as_ref()],
        &PROGRAM_ID,
    );
    pda
}
```

## Resources

- **IDL:** `/target/idl/hookdex.json`
- **Program Source:** `/programs/hookdex/src/lib.rs`
- **TypeScript Examples:** `/app/src/lib/hookdex.ts`
- **Test Scripts:** `/scripts/`
