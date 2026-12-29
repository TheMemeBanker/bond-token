# $BOND

Token page for **$BOND**, the token of [BOND Desks](https://bonddesks.cash): stake $BOND, collect a weekly $OTC coupon from a fixed 50M $OTC pool.

- `index.html` is a single static page, no build step.
- The contract address is set in one place: `const BOND_CA = ""` near the bottom of `index.html`. When it's set, the address, copy button and Pump.fun / DexScreener / Solscan links all go live.
- Brand assets (`logo-bd.*`, `favicon-bd*`, `apple-touch-bd.png`) match bonddesks.cash.
