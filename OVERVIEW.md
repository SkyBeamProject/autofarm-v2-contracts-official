# Overview

Official smart contracts for Autofarm v2 — a decentralized yield aggregator DApp running on BNB Smart Chain, Huobi ECO Chain, and Polygon. Audited by CertiK and SlowMist.

Main components:

- **AUTOv2 Token** — upgraded AUTO token contract.
- **AutoFarmV2** — core contract handling AUTO emissions, deposits, and withdrawals.
- **Timelock** — 24h timelock on most function calls (12h for `set()` allocation changes).
- **Rewards Distributor** — distributes AUTOv2 on non-BSC chains that lack direct emissions.
- **AutoSwap** — DEX aggregator within the Autofarm ecosystem.

See `README.md` for the full function-level description.
