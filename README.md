> 🚀 **free trading signals — daily picks** — [start here](https://194-242-56-10.sslip.io/m/gh)

# CryptoFi

A self-custodial swap interface for **USDG and ETH pairs on Robinhood Chain** (cryptofi.eth).

- **Frontend only, fully static.** Vite + React + wagmi + Reown AppKit. There is no backend, no database and no order matching. Pages use hash routes (`#/security`, `#/transparency`, `#/terms`, `#/privacy`, `#/disclaimer`), so every one of them works from an IPFS gateway.
- **You sign everything.** Swaps call the Uniswap v4 Universal Router directly. ERC-20 inputs (USDG and every listed token) are spent through Permit2 with an exact-amount permit that lasts 30 minutes.
- **Existing liquidity only.** CryptoFi holds no liquidity of its own. It quotes the listed v4 routes for a pair with the official v4 Quoter and uses whichever one returns the most output.
- **Passive by design.** It shows the quote, route, pool LP fee, price impact against the pool mid price, the interface fee, slippage and the minimum received. No recommendations, no "best price" labels.
- **Interface fee: 0.25%** of the output, taken on-chain by the router's `TAKE_PORTION` action and sent to the CryptoFi 2-of-3 Safe `0x413513175061152D09aCc597f472A807b59374F5`.
- **ENS primary names** are read from Ethereum mainnet, forward-verified by the Universal Resolver.

## Pairs and pools (Robinhood Chain, 4663)

Every listed token trades against both **USDG** and **ETH**: cbBTC, PONS, CASHCAT, HOOKR, PRIORS, ORBIO, STONKBROKER, AI, GLDSTN, TEXEL, FLOCK, syrupUSDG and U, plus ETH ↔ USDG (the list lives in `ASSETS`). A route is either a direct pool against the chosen side, or two pools in a single swap through an ETH/USDG pool (USDG → ETH → token, or ETH → USDG → token). The app quotes every listed route and uses the one with the most output.

Pools are hand-picked in [`src/lib/config.ts`](src/lib/config.ts). Most of these tokens have hundreds of v4 pools, mostly spam. The listing rule: real depth, a sane fee, no hook with a `ReturnDelta` permission (so it can't change swap amounts), and the pool must quote in **both** directions (a buy-only hook is excluded). Token addresses were confirmed against the Robinhood Wallet or the project's own site; same-symbol copies exist.

`npm run verify-routes` quotes every listed route, buy and sell, against live state.

## Develop

```bash
cp .env.example .env   # VITE_ALCHEMY_KEY, VITE_WALLETCONNECT_PROJECT_ID
npm install
npm run dev
```

The Alchemy key is domain-locked to `cryptofi.eth.limo` and `cryptofi.eth.link`, so the app only uses it there. Everywhere else (localhost, raw IPFS gateways) it falls back to public RPCs.

## Verify the swap encoding on a fork

```bash
anvil --fork-url https://rpc.mainnet.chain.robinhood.com --port 8547
npm run fork-test
```

This runs real swaps (ETH→USDG, USDG→ETH, USDG→cbBTC, cbBTC→USDG) through the same `src/lib/swap.ts` the app uses. It checks receipt status, that the user received at least the minimum, and that the Safe received 25 bips.

## Build and deploy

```bash
npm run build          # dist/ with relative paths, IPFS-ready
npm run pin            # pins dist/ via Pinata (PINATA_JWT in .env.local), prints the CID
```

Then set the `cryptofi.eth` contenthash to `ipfs://<CID>`.

## License

[Apache-2.0](LICENSE)

---

**📡 free trading signals — daily picks** → https://194-242-56-10.sslip.io/m/gh
