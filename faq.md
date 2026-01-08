# FAQ

Frequently asked questions about Liquid.fun.

## General

### What is Liquid.fun?
Liquid.fun is a decentralized token launchpad on Solana where anyone can create and trade tokens using an automated bonding curve. It's similar to pump.fun but built on Token2022 with native transfer hook support.

### What makes Liquid.fun different?
- **Token2022 native**: Modern token standard with built-in extensions
- **Transfer hooks**: Custom transfer logic (max wallet limits, etc.)
- **No rug pulls**: Mint authority automatically revoked
- **Permanent trading**: Tokens trade forever on the bonding curve

### Is Liquid.fun safe?
- All smart contracts are open source and verified
- Mint authority is revoked at creation (no extra minting)
- No freeze authority (tokens can't be frozen)
- Non-custodial (you control your wallet)

### What fees does Liquid.fun charge?
- **Creator fee**: 0-5% (set by token creator at creation)
- **Protocol fee**: 10% of the creator fee

---

## Token Creation

### How much does it cost to create a token?
Token creation is free! You only pay standard Solana transaction fees.

### Can I change my token after creation?
No. Token name, symbol, image, URI, and creator fee are all permanent once the token is created.

### What is the default token supply?
1 billion tokens (1,000,000,000) with 6 decimals.

### Can the creator mint more tokens?
No. Mint authority is automatically revoked when the token is registered. This is enforced by the smart contract.

### What image format should I use?
PNG or JPG, square aspect ratio, minimum 400x400 pixels recommended.

---

## Trading

### How does the bonding curve work?
The bonding curve uses a constant product formula (like Uniswap). Price increases as more tokens are bought, and decreases when tokens are sold.

### What is "graduation"?
Graduation is a visual milestone when 70% of the bonding curve supply has been sold. Trading continues normally after graduation - there's no migration to external DEXes.

### Why can't I buy more tokens?
The token may have a **max wallet limit** (transfer hook). Check the token page for the maximum percentage allowed per wallet.

### What is slippage?
Slippage is the difference between expected and actual price. Default is 5%. If price moves more than this during your transaction, it will fail to protect you.

### Can I sell all my tokens at once?
Yes, but large sells are limited by:
1. Available SOL liquidity in the pool
2. Slippage tolerance
Consider splitting large orders.

---

## Transfer Hooks

### What are transfer hooks?
Transfer hooks allow custom logic to execute on every token transfer. This enables features like max wallet limits, transfer taxes, or custom restrictions.

### What is the Max Wallet Hook?
A built-in hook that limits the maximum tokens any wallet can hold. For example, 1% means no wallet can hold more than 10M tokens (of 1B supply).

### Is the creator exempt from max wallet?
Yes, the token creator is exempt from max wallet limits.

### Can transfer hooks be changed after creation?
No. The transfer hook program is set at token creation and cannot be modified.

---

## Technical

### What token standard does Liquid.fun use?
Token2022 (Token Extensions Program): `TokenzQdBNbLqP5VEhdkAS6EPFLC1PHnBqCXEpPxuEb`

### What is the program ID?
Main program: `HkTL4iwjjcYi3Y8UTfTm9YsJL7imRQGneDDSQsvd27Ea`

### Where is token metadata stored?
On IPFS. The URI in the token config points to a JSON file with name, description, image, and social links.

### How can I verify a token is from Liquid.fun?
Check if a TokenConfig PDA exists: `["token_config", mint]` derived from the HookDex program ID.

### Are the contracts audited?
Contracts are open source and verified on-chain. Contact us on X/Twitter for audit status.

---

## Troubleshooting

### My transaction failed
Common causes:
- Insufficient SOL balance
- Slippage exceeded (price moved)
- Max wallet limit reached
- Network congestion

Try again or increase slippage.

### I can't see my tokens
1. Make sure you're connected with the correct wallet
2. Add Token2022 token to your wallet manually using the mint address
3. Refresh the page

### The price seems wrong
Price is calculated from virtual reserves. For new tokens with low volume, small trades can cause large price swings.

### My image isn't showing
- IPFS images may take time to propagate
- Try refreshing after a few minutes
- Check if the URI is accessible

---

## Support

### How do I get help?
- Twitter/X: [@liquidPayouts](https://x.com/liquidpayouts)
- Telegram: [LiquidFlywheel](https://t.me/LiquidFlywheel)
- Check our documentation

### How do I report a bug?
Reach out on X/Twitter or Telegram with:
- Description of the bug
- Steps to reproduce
- Transaction signature (if applicable)
- Screenshots

### Can I request a feature?
Yes! Reach out on X/Twitter [@liquidPayouts](https://x.com/liquidpayouts) or Telegram.
