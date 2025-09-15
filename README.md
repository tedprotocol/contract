# TEDP

TEDP's smartcontract v3

## Contract

- File: 
- Name: 
- Symbol: 
- Decimals: 18
- Version: 3.0.0
- Total supply: 1,000,000,000 TEDP (1e9)

## Key Features

- Trading enabled at launch
- 0% initial fees (burn, liquidity, staking, treasury)
- Blacklist and permanent blacklist with reason
- Emergency pause, bot protection (optional), cooldown controls
- Exemptions for fees/limits, exchange and LP registration
- Auto-liquidity hooks (placeholder)
- Liquidity lock, TRX and token recovery helpers

## Admin Controls

- Update fees with sanity caps (max total 5%)
- Set max/min transfer amounts and wallet limits
- Enable/disable fees, anti-bot, auto-liquidity
- Create DEX pair and set router (SunSwap V2 compatible)

## Build & Verify



## Security Notes

- Production-intended version as of 2025-01-14
- Keep owner keys secure; consider multisig before enabling sensitive functions
- Always test on testnet prior to mainnet deployment

## License

MIT
