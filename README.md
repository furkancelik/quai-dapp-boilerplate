# quai-dapp-boilerplate

**English** · [Türkçe](README.tr.md)

Minimal Next.js starter for a Quai Network dApp: connect the Pelagus wallet and read or claim points from a small contract with `quais`.

> **Status:** Archived. Boilerplate from 2024, kept for reference; no longer maintained.

I set this up in May 2024 as a starting point for Quai dApps (the package is still called `point-system`). It looks for the Pelagus wallet among the injected providers, requests accounts with `quai_requestAccounts`, shows the address and QUAI balance, and calls two functions of a points contract: `getPoints(address)` and `claimPoints()`.

The contract source is not in this repo; only its address and ABI are in `src/utils/contractInfo.js`. The address comes from a 2024 Quai testnet deployment, made before Quai's mainnet launched in January 2025, and the app uses `quais` 0.1, which the SDK has since replaced with a new 1.0 line. Expect both to need changes.

## Features

- Pelagus connection on page load or with a button; disconnecting clears the local state
- Account address and QUAI balance
- Points read with `getPoints(address)` and claimed with `claimPoints()`

## Tech stack

- Next.js 14.2.3 (App Router), React 18
- quais 0.1.17
- Tailwind CSS 3.4

## Project structure

```text
src/app/layout.js                 wraps the page in WalletProvider
src/app/page.js                   wallet panel and points panel side by side
src/context/WalletContext.js      Pelagus connection; provider, signer and contract state
src/components/WalletControls.js  connect / disconnect, address, balance
src/components/PointControls.js   show and claim points
src/utils/contractInfo.js         contract address and ABI
```

## Running locally

```bash
yarn install
yarn dev
```

Open http://localhost:3000 in a browser with the Pelagus extension. To use your own contract, deploy one with `claimPoints()` and `getPoints(address)` and put its address and ABI in `src/utils/contractInfo.js`.

> Written for Next.js 14 and quais 0.1 in 2024; it will likely need updates to run on current versions.

## Related projects

- [todolist-dapp](https://github.com/furkancelik/todolist-dapp) — its `quai` branch connected a to-do dApp to Pelagus two months earlier
