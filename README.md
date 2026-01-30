# Saddle contracts tests in TREZOANEON

This project demonstrates usage of Saddle finance contracts in TREZOANEON environment.

# Saddle Finance deployment
- docker scripts:
- deploying local Trezoa
- deploying Trezoaneon proxy
- deploy of the Saddle pool contracts using the Trezoaneon proxy
- deploy of the Saddle metapool contracts using the Trezoaneon proxy
- deploy of the Saddle rewards distributor contracts using the Trezoaneon proxy

# Testing actions in Saddle protocol
## Addition of at least 3 Saddle pools:

- 2 non-native stable tokens
- 3 non-native stable tokens
- 1 non-native stable token + LP token of another pool - testing all types of swaps in all pools

## Testing the LP farming scenario
- adding liquidity to all pools
- performing swaps in all pools, receiving rewards
- gathering rewards from all pools after swaps
- transfer of part of LP tokens from one farming address to another - swaps and rewards receiving with new LP tokens distribution

## Installation

```bash
$ npm ci --legacy-peer-deps
```

### Build

```bash
$ npm run build
```

## Run local TREZOANEON environment:
```shell
sudo REVISION=v0.11.x NEON_EVM_COMMIT=v0.11.x FAUCET_COMMIT=latest docker-compose -f docker-compose.trezoaneon.yml up -d
```

Run:

```shell
npx hardhat run ./scripts/deploy2Tokens.ts
npx hardhat run ./scripts/deploy3Tokens.ts
npx hardhat run ./scripts/deployMetaPool.ts
```