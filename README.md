# SolFX

**A non-custodial forex brokerage on Solana, with NOXFUNDS, an on-chain prop firm built on top of it.**

Lot-based sizing, pip-denominated P&L, transparent swap rates and a verifiable partner-rebate
ledger, including emerging-market FX pairs. Collateral stays in the trader's own on-chain
account, which only their wallet can withdraw from.

> **Status:** live on Solana **devnet** (test tokens only, no real funds). Three on-chain
> programs, an off-chain keeper, a browser trading terminal and NOXFUNDS. Not yet audited.

🏆 **Best Student Team, Pakistan Track — Colosseum Crypto World's Fair (2026)**

---

## Demo

<!--
  DEMO GIF GOES HERE
  1. Record a 20–40 second screen capture of the flow under "Try it on devnet" below:
     connect Phantom → Get test USDC → Deposit → open BTC/USD → add a stop loss → close.
  2. Export it as a GIF (keep it under ~10 MB so GitHub renders it inline).
  3. Save it as docs/media/solfx-demo.gif, then move the image line below out of this
     comment (it is kept in here so GitHub shows no broken image until the GIF exists).

![SolFX demo: connecting a Phantom wallet, depositing test USDC and opening, protecting and closing a BTC/USD trade](docs/media/solfx-demo.gif)
-->

**Live demo:** [solfx.cloud/trade](https://solfx.cloud/trade) (devnet)

### Try it on devnet

No CLI and no tokens to find. With a fresh [Phantom](https://phantom.app) wallet:

1. **Switch Phantom to Devnet** (Settings → Developer Settings).
2. Open [solfx.cloud/trade](https://solfx.cloud/trade), **Connect Wallet**, then click
   **Get test USDC**. You get 10,000 test USDC plus a little devnet SOL for fees, once per day.
3. **Create account**, then **Deposit** from the account panel.
4. **Trade BTC/USD:** open a position from the order ticket, add a **Stop loss**, then **Close**.
   BTC/USD trades around the clock; FX and metals trade Sunday 21:00 to Friday 21:00 UTC.

NOXFUNDS lives at `/nox` and uses the same wallet. Start an evaluation from `/nox/trader`.

---

## Features

**SolFX, the brokerage**

- Forex-native trading: lots, pips, leverage capped per market, fees shown in basis points
- Pyth pull-oracle prices with staleness gates; stale prices block orders on-chain and in the UI
- Risk engine with a liquidation waterfall and market regimes, replayed against real crises
  (2015 CHF depeg, 2016 sterling flash crash, COVID spreads)
- Public LP vault that acts as counterparty to trades
- Introducing-broker (IB) referral programme as a separate program with an auditable rebate ledger
- Permissionless keepers for liquidations, stop-loss and take-profit execution

**NOXFUNDS, the prop firm**

- Investors fund a **mandate**: capital plus a rule set that is fixed at funding and can't be changed
- Rules (market, size, stop distance, risk at the stop) are checked **before** a trade fills, so a
  trade that breaks the mandate fails as a transaction instead of being punished afterwards
- Every funded position carries a stop, placed in the same transaction as the trade
- Permissionless settlement (principal first, then the profit split), so investors never wait on
  the trader or the operator
- Evaluation with simulated phases, an on-chain marketplace, and `/nox/verify` to re-derive any
  trader's record from program events

## Tech stack

| Layer | Tools |
|---|---|
| On-chain programs | Rust, Anchor 1.1.2, Solana (devnet) |
| Oracle | Pyth pull oracle (Hermes) |
| Off-chain | Rust keeper and price poster; Node services for the API, RPC gateway, faucet and indexer |
| SDK | TypeScript, `@solana/kit`, client generated with Codama |
| Frontend | React 19, Vite, Tailwind CSS 4, `@solana/react-hooks`, lightweight-charts |
| Testing | LiteSVM integration tests, property tests, fuzzing, Vitest, GitHub Actions CI |

## Run it locally

**Prerequisites:** Node.js, Rust (version pinned in `rust-toolchain.toml`), Solana CLI and
Anchor 1.1.2, plus a free Pyth API key from [pythdata.app](https://pythdata.app).

```bash
git clone https://github.com/ahmedmustafakhan125-coder/SOLFX.git
cd SOLFX
cp .env.example .env            # add your PYTH_API_KEY
git config core.hooksPath .githooks   # turns on the secret scanner for commits
```

### Frontend against devnet

The terminal talks to the programs already deployed on devnet.

```bash
cd app
npm install
echo 'VITE_SOLFX_RPC_URL=https://your-devnet-rpc' > .env.local   # a provider endpoint
npm run dev                     # http://localhost:5173
```

The public devnet RPC rate-limits heavily, so a provider endpoint works much better.

### Programs and tests

```bash
anchor build                    # build the programs
cargo test --workspace          # Rust test suite
scripts/deploy-localnet.sh      # deploy to a local validator
scripts/run-keeper.sh --dry-run # start the keepers without sending transactions
```

## Project structure

```
programs/solfx-core/      The protocol: vault, markets, positions, risk engine, LP pool, triggers
programs/solfx-referral/  IB referral ledger
programs/noxfunds/        NOXFUNDS prop firm program
crates/solfx-math/        Fixed-point financial maths, no floats
crates/solfx-keeper/      Keeper, price poster and admin tools
clients/js/               TypeScript SDK
app/                      React trading terminal (SolFX and NOXFUNDS)
services/                 API, RPC gateway, devnet faucet, indexer
fuzz/                     Fuzz targets
docs/                     Architecture, per-phase guides, test catalogue
scripts/                  Deploy, keeper and devnet scripts
```

## Deployed program IDs (devnet)

| Program | Address |
|---|---|
| `solfx_core` | `2EQzy2Mzixi54tJkMbWWqJFoayUoGBNwZCEJCy44ZVKi` |
| `solfx_referral` | `J7dwkNcyPjHtRyqkpnqq3wgE6XmYCaENhYZozX2MHsyt` |
| `noxfunds` | `9B7qLbLk9PdRfiMEEK9Jzeen1nG8xzA7YvXsELS1DPUx` |

## Testing and verification

- **988 tests**, 0 failures (721 Rust, 224 SDK, 43 app; measured September 2026)
- **97.14 %** SBF line coverage of the core program's instructions
- **24-hour fuzz run** with 0 crashes, asserting protocol invariants
- **Broker parity:** the engine reproduces a live MT5 position's P&L to the cent
- Compute and transaction size are pinned per instruction in CI

## Honest limits

- Devnet only. Mainnet needs an audit and liquidity, and **there has been no external audit**.
- The LP vault is the counterparty to trades (a B-book, like most retail FX brokers). What is
  different is that the vault, the price source and the rules are public and on-chain.

## Documentation

- [`docs/FOREX-EXPLAINED.md`](docs/FOREX-EXPLAINED.md): plain-English intro, start here
- [`docs/NOXFUNDS.md`](docs/NOXFUNDS.md): NOXFUNDS in plain English
- [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md): full technical specification
- [`docs/CONTEXT.md`](docs/CONTEXT.md): current status and what's open
- [`docs/guides/`](docs/guides/README.md) and [`architecture/`](architecture/): per-phase guides and flowcharts

## Credits

- **Ahmed Mustafa Khalid**, founder and developer: designed and built the protocol, keeper,
  SDK and frontend ([LinkedIn](https://www.linkedin.com/in/ahmedmustafakhalid))
- **Muhammad Waleed Khalid**, co-founder
- Built for Edversity's Solana Developer Specialization, run with Solana Superteam
- Prices from [Pyth Network](https://pyth.network)

## License

GPL-3.0. See [LICENSE](LICENSE).
