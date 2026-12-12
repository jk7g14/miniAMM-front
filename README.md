# miniAMM-front

A Next.js web app for a minimal Uniswap V2 style automated market maker (AMM) with two test tokens, deployed on the Flare Coston2 testnet.

Status: Course project from September 2025, deployed on the Flare Coston2 testnet.

## What it does

- Connects a wallet through RainbowKit. Before a wallet is connected, the page shows pool information, a short explanation of how an AMM works, and a swap preview.
- Swaps between the two test tokens (TKA and TKB in the UI) by calling `swap` on the AMM contract.
- Adds and removes liquidity by calling `addLiquidity` and `removeLiquidity`.
- Mints test tokens (`freeMintToSender` on the mock ERC-20 contracts) and approves the AMM contract to spend them.
- Shows the wallet's token balances and the pool state (reserves and the constant product `k`).

## How it works

- `app/page.tsx` is the single page. It switches between the Swap, Liquidity and Mint & Approve views.
- `app/providers/Web3Provider.tsx` configures wagmi and RainbowKit with one chain, Coston2 (chain id 114).
- `lib/addresses.ts` holds the chain id and the three contract addresses.
- `abi/` holds the contract ABIs. `typechain-types/` holds the TypeChain types generated from them.
- `app/utils/contracts.ts` and `app/hooks/useContracts.ts` create ethers 6 contract objects. Transactions are sent from `app/components/swap/`, `app/components/liquidity/` and `app/components/tokens/`.
- `app/hooks/useBalances.ts` and `app/hooks/usePoolState.ts` read on-chain state into jotai atoms in `app/atoms/`.
- The swap, add-liquidity and remove-liquidity calls use fixed gas settings in the code. The swap component declares a 0.5% slippage value, but it is not passed to the contract call.

Stack (versions from `package.json` and `package-lock.json`): Next.js 15.5.3 (App Router), React 19.1.0, TypeScript 5.9.2, wagmi 2.17.0, viem 2.37.6, RainbowKit 2.2.8, TanStack Query 5.89.0, ethers 6.15.0, jotai 2.14.0, Tailwind CSS 4.1.13.

## Network and contracts

The app is configured for Coston2 only. The addresses are in `lib/addresses.ts`.

| Contract | Address |
| --- | --- |
| MiniAMM | `0x1CE3D5B5EBD3FC147b42DCe5C64b2036D24D7aEa` |
| MockERC20 token0 | `0xda84b7739C4C43E1F837e74Fa5D66F4a0EE82726` |
| MockERC20 token1 | `0xA6E809b6107f254Dcb9487270bE6C61FB41E57A8` |

The Solidity source is not in this repository. The contracts, with Foundry tests, are in [jk7g14/cohort-1-assignments-public](https://github.com/jk7g14/cohort-1-assignments-public) under `1a/`. Whether the deployed contracts match that source has not been checked.

## How to run

```
npm install
npm run dev         # http://localhost:3000
npm run build
npm run start
npm run lint
npm run typechain   # regenerate typechain-types/ from abi/*.json
```

The optional environment variable `NEXT_PUBLIC_WALLETCONNECT_PROJECT_ID` sets the WalletConnect project id. If it is not set, the code uses the placeholder `YOUR_PROJECT_ID`. To send transactions you need a wallet with Coston2 test funds (C2FLR) for gas.

`npm ci` and `npm run build` completed without errors in December 2026 (Node.js 26). Sending transactions was not re-tested for this README.

## Links

- Live demo: https://mini-amm-front.vercel.app/
- Contracts and tests: https://github.com/jk7g14/cohort-1-assignments-public (`1a/`)

## Background

Built in September 2025 as part of the Hell Month Cohort 1 course.

## License

MIT. See [LICENSE](LICENSE).
