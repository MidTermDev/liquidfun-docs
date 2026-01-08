# Token Standard & Transfer Hooks

All tokens on Liquid.fun use Solana's **Token2022** program with advanced extensions.

## Token2022 Program

Token Program ID: `TokenzQdBNbLqP5VEhdkAS6EPFLC1PHnBqCXEpPxuEb`

Token2022 is Solana's next-generation token program with built-in support for:
- Transfer hooks
- Metadata pointers
- Transfer fees
- Interest-bearing tokens
- And more

## Extensions Used

### Metadata Pointer

All Liquid.fun tokens include on-chain metadata:

```rust
ExtensionType::MetadataPointer
```

Metadata includes:
- Name
- Symbol
- URI (points to JSON with image, description, socials)

### Transfer Hook

All tokens are created with the transfer hook extension enabled:

```rust
ExtensionType::TransferHook
```

This allows custom logic to execute on every token transfer.

## Built-in Transfer Hook: Max Wallet

Liquid.fun provides a built-in **Max Wallet Hook** that limits the maximum tokens any wallet can hold.

### Max Wallet Hook Program

Program ID: `27dMDsx9vjjeeyzNS7BNXVqzaRxb3osrRtVAm7ABHFY7`

### Features

- Set maximum wallet balance as percentage of total supply (basis points)
- Prevents whale accumulation
- Creator can increase limit (never decrease)
- Creator wallet is exempt from limits

### Configuration

| Parameter | Description |
|-----------|-------------|
| `maxWalletBps` | Maximum wallet as basis points (100 = 1%) |
| `totalSupply` | Total token supply for calculation |

### Example

With `maxWalletBps = 100` (1%) and 1B token supply:
- Max tokens per wallet: 10,000,000 (10M)
- Any transfer exceeding this limit will fail

### Hook Accounts

The Max Wallet Hook requires these accounts for transfer resolution:

1. **HookConfig PDA**: `["hook_config", mint]`
2. **ExtraAccountMetaList PDA**: `["extra-account-metas", mint]`
3. **Destination Token Account**: The receiving token account

## Custom Transfer Hooks

Creators can specify any compliant transfer hook program. Requirements:

1. Implement the `spl_transfer_hook_interface`
2. Create ExtraAccountMetaList with required accounts
3. Handle the Execute instruction

### Transfer Hook Interface

```rust
// Execute instruction called on every transfer
pub fn execute(
    ctx: Context<Execute>,
    amount: u64,
) -> Result<()> {
    // Custom transfer logic here
    Ok(())
}
```

## Account Structure

### Token Account (Token2022)

Standard Token2022 account with extensions:

```
┌─────────────────────────────────────────┐
│ Base Token Account (165 bytes)          │
├─────────────────────────────────────────┤
│ Account Type (1 byte)                   │
├─────────────────────────────────────────┤
│ Extension: MetadataPointer              │
├─────────────────────────────────────────┤
│ Extension: TransferHook                 │
└─────────────────────────────────────────┘
```

### Mint Account (Token2022)

```
┌─────────────────────────────────────────┐
│ Base Mint Account (82 bytes)            │
├─────────────────────────────────────────┤
│ Account Type (1 byte)                   │
├─────────────────────────────────────────┤
│ Extension: MetadataPointer              │
│ - metadata_address: Pubkey              │
├─────────────────────────────────────────┤
│ Extension: TransferHook                 │
│ - authority: Pubkey                     │
│ - program_id: Pubkey                    │
└─────────────────────────────────────────┘
```

## Security Guarantees

### Mint Authority Revoked

All tokens have mint authority set to `None`:
- Verified at token registration
- Impossible to mint additional tokens
- Enforced by smart contract

### No Freeze Authority

Freeze authority is never set:
- Token accounts cannot be frozen
- Users always have access to their tokens

### Immutable Configuration

Once created, token configuration cannot be changed:
- Name, symbol, URI are permanent
- Transfer hook program cannot be changed
- Creator fee is permanent
