---
description: Trade perpetual futures on Hyperliquid with mm perps commands.
keywords: [MetaMask, Agent Wallet, perps, Hyperliquid, mm]
---

# Trade perpetuals

<!-- vale off -->

Open, modify, and close perpetual positions on Hyperliquid through the `mm perps` commands.

## Ask your agent

```text
You (to your agent): "Open a 5x long on BTC with $100 on Hyperliquid"
```

```text
You (to your agent): "Close my BTC perp position on Hyperliquid"
```

Your agent deposits if needed, fetches a quote, confirms details with you, then executes.

## Prerequisites

- [Quickstart](../quickstart.md) completed
- USDC on a supported source chain for the initial deposit

## First-time setup

1. List venues:

   ```bash
   mm perps list-venues
   ```

2. Deposit USDC into the venue before your first trade:

   ```bash
   mm perps deposit --venue hyperliquid --amount <AMOUNT>
   ```

3. Confirm your perpetuals balance (defaults to the main Hyperliquid DEX):

   ```bash
   mm perps balance --venue hyperliquid
   ```

   To query a HIP-3 DEX or aggregate across DEXs:

   ```bash
   mm perps balance --venue hyperliquid --dex <DEX_NAME>
   mm perps balance --venue hyperliquid --all-dexes
   mm perps positions --venue hyperliquid --all-dexes
   ```

## Open a position

1. List markets:

   ```bash
   mm perps markets --venue hyperliquid
   ```

2. Get a quote:

   ```bash
   mm perps quote --venue hyperliquid --symbol <SYMBOL> --side long --size <SIZE> --leverage <N>
   ```

3. Open the position:

   ```bash
   mm perps open --venue hyperliquid --symbol <SYMBOL> --side long --size <SIZE> --leverage <N>
   ```

   Add `--dry-run` to preview without submitting. Add `--yes` to skip interactive confirmation in
   scripted flows.

### Order options

| Option        | Flag                       | Applies to                        | Default                                         | Notes                                                                                                                                          |
| ------------- | -------------------------- | --------------------------------- | ----------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| Margin mode   | `--margin cross\|isolated` | `mm perps open`                   | The market's default margin mode                | Isolated-only markets reject `--margin cross`. Find them with `mm perps markets --venue hyperliquid --margin isolated` (or `--margin cross`)   |
| Time in force | `--tif gtc\|ioc\|alo`      | `mm perps open`, `mm perps quote` | `gtc` for limit orders, `ioc` for market orders | `gtc` and `alo` require `--type limit` and `--limit-px`. Invalid combinations return `INVALID_TIF`                                             |
| Reduce-only   | `--reduce-only`            | `mm perps open`                   | Off                                             | The order can only reduce or close an existing position. If it would increase the position, Hyperliquid rejects it with `REDUCE_ONLY_REJECTED` |

For example, a post-only isolated limit order:

```bash
mm perps open --venue hyperliquid --symbol <SYMBOL> --side long --size <SIZE> --leverage <N> \
  --margin isolated --type limit --limit-px <PRICE> --tif alo
```

## Close or modify a position

```bash
mm perps close --venue hyperliquid --symbol <SYMBOL>
mm perps modify --venue hyperliquid --symbol <SYMBOL> --leverage <N>
```

`mm perps modify` accepts `--leverage`, `--tp`, `--sl`, and `--isolated-margin`.
Pass `--margin cross` or `--margin isolated` together with `--leverage` to change the margin mode.
Use `--isolated-margin` with a signed USDC amount to add or remove collateral on an isolated
position:

```bash
mm perps modify --venue hyperliquid --symbol <SYMBOL> --isolated-margin 100
mm perps modify --venue hyperliquid --symbol <SYMBOL> --isolated-margin -50
```

Each position in `mm perps positions` can include a `marginMode` field (`cross` or `isolated`).

## Place a TWAP order

A TWAP (time-weighted average price) order splits a large order into slices executed over a set
duration.
`--minutes` is a whole number from 5 to 1440 (24 hours).

```bash
mm perps twap --venue hyperliquid --symbol <SYMBOL> --side long --size <SIZE> --minutes 60
```

Add `--randomize` to randomize slice timing, or `--reduce-only` to only reduce an existing
position.
`--dry-run` returns the venue, symbol, size, notional, and minutes without submitting.

List and cancel active TWAP orders:

```bash
mm perps twap list --venue hyperliquid
mm perps twap cancel --venue hyperliquid --symbol <SYMBOL> --twap-id <ID>
```

## Use Hyperliquid vaults

Deposit into, withdraw from, and inspect existing Hyperliquid vaults.
The CLI does not support creating vaults.

```bash
mm perps vault info --venue hyperliquid --vault <VAULT_ADDRESS>
mm perps vault deposit --venue hyperliquid --vault <VAULT_ADDRESS> --amount <AMOUNT>
mm perps vault withdraw --venue hyperliquid --vault <VAULT_ADDRESS> --amount <AMOUNT>
mm perps vault list --venue hyperliquid
```

To trade or read on behalf of a vault, pass `--vault <VAULT_ADDRESS>` to `open`, `close`, `modify`, `cancel`, `twap`,
`positions`, `orders`, and `balance` to trade or read on behalf of the vault.

## Check funding

```bash
mm perps funding-rates --venue hyperliquid --symbol <SYMBOL> --window 8h
mm perps funding --venue hyperliquid --symbol <SYMBOL>
mm perps positions --venue hyperliquid --funding
```

`mm perps funding` lists funding payments for your account over the last 30 days by default.
Use `--start-time` and `--end-time` (Unix milliseconds) to change the window.

## Switch account mode

Hyperliquid accounts use either `standard` or `unified` account abstraction, which controls how
spot and perp balances are pooled.
The change applies to your entire Hyperliquid account.

```bash
mm perps account mode get --venue hyperliquid
mm perps account mode set --venue hyperliquid --mode unified
```

## Common pitfalls

:::caution Deposit before you trade
The Hyperliquid sub-account is empty on first use. Running `mm perps open` before depositing can
fail with `HYPERLIQUID_ERROR` or `ORDER_REJECTED`. `mm perps deposit` sources USDC from Arbitrum by
default. Deposit with `mm perps deposit --venue hyperliquid --amount <N>` before opening your first
position. If your perp account is short on collateral, run `mm perps deposit` or
`mm perps transfer --venue hyperliquid --amount <N> --direction spot-to-perp`.
:::

## Related commands

See [`mm perps`](../reference/commands.md#mm-perps) in the commands reference.

<!-- vale on -->
