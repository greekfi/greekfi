# CLAUDE.md

greekfi/greekfi publishes the Greek v1.3 interfaces for integrators. `main` holds only `contracts/interfaces/`
(`IFactory`, `IOption`, `IReceipt`), the audit reports and brand assets; source is in greekfi/contracts, addresses in
greekfi/sdk. Cross-repo context: `~/_greek/AGENTS.md`.

```bash
forge install && forge build      # solc 0.8.35, via_ir, osaka
forge test                        # router branches only; fork tests read $ETH_RPC_URL (Ethereum mainnet)
```

Set `ETH_RPC_URL` before `forge test`: the fork tests fall back to a public RPC when it is unset.

## PositionRouter PR chain

The PositionRouter (`contracts/periphery/PositionRouter.sol`) is a demo, not audited or deployed. It lets a Safe behind
a Zodiac Roles Modifier (kpk for the ENS endowment) write options and buy them back through Bebop limit orders. It
exists only on stacked PRs (state 2026-11-26):

| PR | Branch | Base | State |
|---|---|---|---|
| #6 | `position-router` | `v1.3-interfaces` (#5, merged) | open; holds #7 and #9 (squash-merged into it) |
| #10 | `router-premium-token` | `router-terms-only` | open; newest, stacks on #9 |
| #8 | `router-create-params` | `router-order-terms` | open; #9 was merged as its alternative |

Start router work from `origin/position-router`, or `origin/router-premium-token` when it touches #10. The local
checkout sits on `permission-bitmask` (#4, closed); don't build on it. The untracked `*.sol.nc` files at the root are
scratch snapshots; leave them.

## PositionRouter decisions (user, 2026-11-06; don't re-litigate)

- An order deadline may run to expiry + 2h (`EXPIRY_BUFFER`), which only buy-backs use. `_sell` reverts
  `MarketExpired` from expiry.
- Price bounds are checked when an order is created and again at fill.
- Sell floor: intrinsic at Chainlink spot. Buy cap: intrinsic at spot ±0.5% in the option's favour plus spot × tent,
  peak 3.8%. That fits about 1.1× the worst Deribit point; the user wants 1.1 to 1.2× headroom, no big buffer. From
  expiry until the exercise deadline a flat 0.5% of spot replaces the tent; after the deadline both bounds are 0.
- The ±50% strike band (`STRIKE_BAND_BPS`) applies to sells only.

Open: a spot-drift guard for resting orders; limiting buy-backs to the account's own Receipt balance.

The cap derivation is in `~/_greek/research/buyback-cap/` (its README leads with the final equation).
