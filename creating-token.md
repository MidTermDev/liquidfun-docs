# Creating a Token

Step-by-step guide to launching a token on Liquid.fun.

## Prerequisites

- Solana wallet (Phantom, Solflare, etc.)
- Small amount of SOL for transaction fees
- Token image (recommended: square, 400x400+)

## Step 1: Connect Wallet

1. Visit [liquid.fun](https://www.liquid.fun)
2. Click "Connect Wallet" in the header
3. Select your wallet and approve the connection

## Step 2: Go to Create Page

1. Click "Create" in the navigation
2. Or visit [liquid.fun/create](https://www.liquid.fun/create) directly

## Step 3: Fill Token Details

### Required Fields

| Field | Description | Limits |
|-------|-------------|--------|
| Name | Your token's name | Max 32 characters |
| Symbol | Trading ticker | Max 10 characters |
| Image | Token logo | PNG/JPG, uploaded to IPFS |

### Optional Fields

| Field | Description | Default |
|-------|-------------|---------|
| Description | About your token | Empty |
| X/Twitter | Social link | None |
| Website | Project website | None |
| Telegram | Community link | None |

## Step 4: Configure Settings

### Creator Fee (0-5%)

Fee taken from every trade, sent to your wallet.

- 0% = No creator fee
- 5% = Maximum allowed
- Recommended: 1-2% for sustainable revenue

### Transfer Hook (Optional)

Enable advanced token mechanics:

**Max Wallet Limit**
- Restricts maximum tokens per wallet
- Prevents whale accumulation
- Set as percentage (e.g., 1% = max 10M tokens per wallet)

## Step 5: Review & Create

1. Review all settings (cannot be changed after creation)
2. Click "Create Token"
3. Approve the transaction in your wallet
4. Wait for confirmation (~20 seconds)

## What Happens On-Chain

When you create a token, these operations occur atomically:

1. **Mint Account Created** (Token2022)
   - Extensions: MetadataPointer, TransferHook
   - Decimals: 6

2. **Full Supply Minted**
   - 1,000,000,000 tokens (default)
   - All tokens go to bonding curve pool

3. **Mint Authority Revoked**
   - No one can ever mint more tokens
   - Verified by smart contract

4. **TokenConfig Created**
   - Stores name, symbol, URI
   - Records creator and fee settings

5. **Pool Initialized**
   - Bonding curve with virtual reserves
   - Trading immediately available

## After Creation

Your token is immediately:
- Tradable on Liquid.fun
- Visible on the homepage
- Searchable by name/symbol/address

Share your token page: `liquid.fun/token/[mint-address]`

## Costs

Token creation is **free**! You only pay standard Solana transaction fees.

## Tips for Success

1. **Use a memorable name** - Easy to search and share
2. **Quality image** - First impression matters
3. **Write a description** - Explain your token's purpose
4. **Add socials** - Build trust with community links
5. **Reasonable fee** - High fees (5%) may deter traders

## Troubleshooting

### "Insufficient balance"
Ensure you have enough SOL in your wallet for transaction fees.

### "Transaction failed"
- Check your internet connection
- Try again in a few seconds
- Ensure wallet is connected

### "Image upload failed"
- Use PNG or JPG format
- Keep file size under 5MB
- Try a different image

## After Launch

- Monitor trades on your token page
- Engage with your community
- Creator fees are sent to your wallet automatically
