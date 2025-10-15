# OraclePool (RareSkills exercise)

A small on-chain Oracle-backed swap demo that lets an exchange (owner) offer to buy and sell WETH for a 6-decimal stablecoin. This repository contains a minimal implementation used for learning and tests — it is based on a RareSkills exercise.

Key files

- Contract: [`OraclePool`](src/OraclePool.sol)
- Tests: [test/OraclePool.t.sol](test/OraclePool.t.sol)

What this project implements

- Simple buy and sell swaps between WETH and a stablecoin.
- Fee taken as basis points from the amount out (configured at construction).
- Owner-controlled exchange rate with an event emitted on updates.
- Safety checks for reserves and slippage protection enforced by the caller.

Why this exists

- Educational exercise to demonstrate ERC-20 swaps, slippage checks, minimal accounting, and basic test coverage.
- Good starting point for exploring oracle integration, swap mechanics, and testing with Foundry.

Important warnings (do NOT use in production)

- This code is provided for learning and experimentation only.
- The current exchange-rate model is owner-set via [`OraclePool.setExchangeRate`](src/OraclePool.sol) and is therefore vulnerable to front-running and manipulation. A malicious or compromised owner (or a frontrunning actor observing a pending transaction that updates the rate) can change the rate between the user's transaction submission and execution.
- There is no timelock, oracle validation, or multi-signature protection applied to rate changes.
- No on-chain or off-chain price aggregation or anti-manipulation defenses are implemented.

Planned / in-development improvements

- A variant that reads the exchange rate from Chainlink oracles (on-chain price feeds) to remove manual owner updates and reduce manipulation risk.
- A generalized swap contract that supports arbitrary ERC-20 pairs (configurable decimals, routing and price normalization).
- Better governance / access control (timelocks, multisig) and slippage / MEV protections.

How to run locally

- This project uses Foundry. Common commands:
  - Install / build: `forge build`
  - Run tests: `forge test`
  - Format: `forge fmt`

Notes

- See the contract source for implementation details at [`src/OraclePool.sol`](src/OraclePool.sol).
- Tests live in [test/OraclePool.t.sol](test/OraclePool.t.sol) and demonstrate the current behavior and edge-cases (slippage, insufficient reserves, fee handling).

License & attribution

- This repository is an educational exercise inspired by RareSkills material. Do not use this code in production without proper audits and upgrades.
