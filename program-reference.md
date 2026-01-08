# Program Reference

Complete reference for the Liquid.fun smart contracts.

## Program IDs

| Program | Address | Description |
|---------|---------|-------------|
| HookDex | `HkTL4iwjjcYi3Y8UTfTm9YsJL7imRQGneDDSQsvd27Ea` | Main trading program |
| Max Wallet Hook | `27dMDsx9vjjeeyzNS7BNXVqzaRxb3osrRtVAm7ABHFY7` | Transfer hook for wallet limits |

## PDA Seeds

### Protocol Config
```
Seeds: ["protocol_config"]
```

### Token Config
```
Seeds: ["token_config", mint]
```

### Pool
```
Seeds: ["pool", mint]
```

### Pool SOL Vault
```
Seeds: ["pool_sol_vault", mint]
```

### Hook Config (Max Wallet Hook)
```
Seeds: ["hook_config", mint]
Program: Max Wallet Hook
```

### Extra Account Meta List
```
Seeds: ["extra-account-metas", mint]
Program: Max Wallet Hook
```

---

## Account Structures

### ProtocolConfig

Global protocol configuration.

| Field | Type | Offset | Description |
|-------|------|--------|-------------|
| discriminator | [u8; 8] | 0 | `[207, 91, 250, 28, 152, 179, 215, 209]` |
| authority | Pubkey | 8 | Protocol admin |
| fee_recipient | Pubkey | 40 | Receives protocol fees |
| total_tokens_created | u64 | 72 | Counter |
| total_volume | u64 | 80 | Total trading volume (lamports) |
| bump | u8 | 88 | PDA bump |

### TokenConfig

Per-token configuration.

| Field | Type | Offset | Description |
|-------|------|--------|-------------|
| discriminator | [u8; 8] | 0 | `[92, 73, 255, 43, 107, 51, 117, 101]` |
| mint | Pubkey | 8 | Token mint address |
| creator | Pubkey | 40 | Token creator |
| transfer_hook_program | Option\<Pubkey\> | 72 | Hook program (1+32 bytes) |
| creator_fee_bps | u16 | 105 | Creator fee in basis points |
| total_supply | u64 | 107 | Total supply (with decimals) |
| name | String | 115 | Token name (4 + len bytes) |
| symbol | String | var | Token symbol |
| uri | String | var | Metadata URI |
| created_at | i64 | var | Unix timestamp |
| bump | u8 | var | PDA bump |

### Pool

Bonding curve pool state.

| Field | Type | Offset | Description |
|-------|------|--------|-------------|
| discriminator | [u8; 8] | 0 | `[241, 154, 109, 4, 17, 177, 109, 188]` |
| mint | Pubkey | 8 | Token mint |
| token_config | Pubkey | 40 | TokenConfig PDA |
| virtual_sol_reserves | u64 | 72 | Virtual SOL for pricing |
| virtual_token_reserves | u64 | 80 | Virtual tokens for pricing |
| real_sol_reserves | u64 | 88 | Actual SOL liquidity |
| real_token_reserves | u64 | 96 | Actual tokens for sale |
| tokens_sold | u64 | 104 | Cumulative tokens sold |
| total_supply | u64 | 112 | Total token supply |
| bonding_curve_supply | u64 | 120 | Tokens in bonding curve |
| is_active | bool | 128 | Pool active status |
| total_volume | u64 | 129 | Total trading volume |
| bump | u8 | 137 | PDA bump |

---

## Instructions

### initialize_protocol

Initialize the protocol (one-time setup).

**Discriminator:** `[188, 233, 252, 106, 134, 146, 202, 91]`

**Accounts:**
| Name | Writable | Signer | Description |
|------|----------|--------|-------------|
| protocol_config | Yes | No | ProtocolConfig PDA |
| authority | Yes | Yes | Protocol admin |
| system_program | No | No | System Program |

**Args:**
| Name | Type | Description |
|------|------|-------------|
| protocol_fee_recipient | Pubkey | Fee recipient address |

---

### create_token

Register a new Token2022 token.

**Discriminator:** `[84, 52, 204, 228, 24, 140, 234, 75]`

**Accounts:**
| Name | Writable | Signer | Description |
|------|----------|--------|-------------|
| protocol_config | Yes | No | ProtocolConfig PDA |
| token_config | Yes | No | TokenConfig PDA |
| mint | No | No | Token2022 mint (pre-created) |
| creator | Yes | Yes | Token creator |
| system_program | No | No | System Program |

**Args:**
| Name | Type | Description |
|------|------|-------------|
| name | String | Token name (max 32 chars) |
| symbol | String | Token symbol (max 10 chars) |
| uri | String | Metadata URI (max 200 chars) |
| transfer_hook_program | Option\<Pubkey\> | Optional hook program |
| creator_fee_bps | u16 | Creator fee (0-500, max 5%) |
| total_supply | u64 | Total supply with decimals |

---

### initialize_pool

Initialize bonding curve pool for a token.

**Discriminator:** `[95, 180, 10, 172, 84, 174, 232, 40]`

**Accounts:**
| Name | Writable | Signer | Description |
|------|----------|--------|-------------|
| token_config | No | No | TokenConfig PDA |
| pool | Yes | No | Pool PDA |
| pool_sol_vault | Yes | No | Pool SOL vault PDA |
| pool_token_account | Yes | No | Pool's token ATA |
| mint | No | No | Token mint |
| payer | Yes | Yes | Transaction payer |
| token_program | No | No | Token2022 Program |
| system_program | No | No | System Program |

---

### buy

Buy tokens from bonding curve.

**Discriminator:** `[102, 6, 61, 18, 1, 218, 235, 234]`

**Accounts:**
| Name | Writable | Signer | Description |
|------|----------|--------|-------------|
| protocol_config | Yes | No | ProtocolConfig PDA |
| token_config | No | No | TokenConfig PDA |
| pool | Yes | No | Pool PDA |
| pool_sol_vault | Yes | No | Pool SOL vault PDA |
| pool_token_account | Yes | No | Pool's token ATA |
| mint | No | No | Token mint |
| buyer | Yes | Yes | Buyer wallet |
| buyer_token_account | Yes | No | Buyer's token ATA |
| creator | Yes | No | Token creator (receives fee) |
| protocol_fee_recipient | Yes | No | Protocol fee recipient |
| token_program | No | No | Token2022 Program |
| system_program | No | No | System Program |
| *remaining* | | | Transfer hook accounts (if applicable) |

**Args:**
| Name | Type | Description |
|------|------|-------------|
| sol_amount | u64 | SOL to spend (lamports) |
| min_tokens_out | u64 | Minimum tokens to receive |

---

### sell

Sell tokens back to bonding curve.

**Discriminator:** `[51, 230, 133, 164, 1, 127, 131, 173]`

**Accounts:**
| Name | Writable | Signer | Description |
|------|----------|--------|-------------|
| protocol_config | Yes | No | ProtocolConfig PDA |
| token_config | No | No | TokenConfig PDA |
| pool | Yes | No | Pool PDA |
| pool_sol_vault | Yes | No | Pool SOL vault PDA |
| pool_token_account | Yes | No | Pool's token ATA |
| mint | No | No | Token mint |
| seller | Yes | Yes | Seller wallet |
| seller_token_account | Yes | No | Seller's token ATA |
| creator | Yes | No | Token creator (receives fee) |
| protocol_fee_recipient | Yes | No | Protocol fee recipient |
| token_program | No | No | Token2022 Program |
| system_program | No | No | System Program |
| *remaining* | | | Transfer hook accounts (if applicable) |

**Args:**
| Name | Type | Description |
|------|------|-------------|
| token_amount | u64 | Tokens to sell |
| min_sol_out | u64 | Minimum SOL to receive |

---

## Events

### TokenCreatedEvent

Emitted when a new token is registered.

**Discriminator:** `[96, 122, 113, 138, 50, 227, 149, 57]`

| Field | Type | Description |
|-------|------|-------------|
| mint | Pubkey | Token mint |
| creator | Pubkey | Creator address |
| name | String | Token name |
| symbol | String | Token symbol |
| transfer_hook_program | Option\<Pubkey\> | Hook program |
| timestamp | i64 | Unix timestamp |

### TradeEvent

Emitted on every buy/sell.

**Discriminator:** `[189, 219, 127, 211, 78, 230, 97, 238]`

| Field | Type | Description |
|-------|------|-------------|
| pool | Pubkey | Pool address |
| mint | Pubkey | Token mint |
| trader | Pubkey | Trader address |
| is_buy | bool | true=buy, false=sell |
| sol_amount | u64 | SOL amount (lamports) |
| token_amount | u64 | Token amount |
| virtual_sol_reserves | u64 | Post-trade reserves |
| virtual_token_reserves | u64 | Post-trade reserves |
| timestamp | i64 | Unix timestamp |

---

## Error Codes

| Code | Name | Message |
|------|------|---------|
| 6000 | NameTooLong | Name exceeds maximum length of 32 characters |
| 6001 | SymbolTooLong | Symbol exceeds maximum length of 10 characters |
| 6002 | UriTooLong | URI exceeds maximum length of 200 characters |
| 6003 | FeeTooHigh | Creator fee exceeds maximum of 5% |
| 6004 | PoolInactive | Pool is not active |
| 6005 | InvalidAmount | Invalid amount |
| 6006 | MathOverflow | Math overflow |
| 6007 | SlippageExceeded | Slippage exceeded |
| 6008 | InsufficientLiquidity | Insufficient liquidity |
| 6009 | Unauthorized | Unauthorized |
| 6010 | SupplyTooLow | Total supply too low (minimum 1M tokens) |
| 6011 | SupplyTooHigh | Total supply too high (maximum 1T tokens) |
| 6012 | MintAuthorityNotRevoked | Mint authority must be revoked before registering token |
