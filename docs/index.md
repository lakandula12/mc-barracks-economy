# MC Barracks Economy Wiki

This wiki documents the current economy, claims, and shop setup on the **MC Barracks** Paper 26.3 server.

## Player Guide

- [Balance and payments](#balance-and-payments)
- [Land claims](#land-claims)
- [Shop](#shop)
- [Money board](#money-board)

## Balance and payments

New players start with **$1,000**.

| Command | Description |
|---|---|
| `/balance` | Check your balance |
| `/bal` | Shorter balance command |
| `/pay <player> <amount>` | Pay another player |
| `/baltop` | View the balance leaderboard |

## Land claims

Claims use **GriefPrevention**. Use a golden shovel to claim land:

1. Right-click the first claim corner.
2. Right-click the opposite corner.
3. `/abandonclaim` removes a claim you own.

Claim blocks cost **$100** to purchase and sell for **$50**.

## Shop

Open the server shop with `/shop`.

- Items may be bought or sold from the generated default shop.
- Spawners are disabled and do not appear in the shop.
- Shop prices use the server economy supplied by VaultUnlocked and EssentialsX.

## Money board

A hologram board near world spawn displays the five richest players and your own balance.

## Testing Checklist

- [ ] `/balance` shows the new-player starting balance.
- [ ] `/pay` transfers money successfully.
- [ ] `/baltop` shows ranked balances.
- [ ] `/shop` opens and Mob Spawners are unavailable.
- [ ] A claim can be purchased and created.
- [ ] A claim block purchase/sale updates the balance.
- [ ] The leaderboard hologram updates after balances change.

## Server Administration

The setup uses Paper 26.3 and these plugins:

| Plugin | Purpose |
|---|---|
| VaultUnlocked | Shared economy bridge |
| EssentialsX | Economy balances and player commands |
| PlaceholderAPI | Placeholder expansion |
| ajLeaderboards | Richest-player rankings |
| DecentHolograms | Floating leaderboard board |
| EconomyShopGUI | Buy and sell shop |
| GriefPrevention | Land claims |

## Important configuration

| Setting | Value |
|---|---:|
| New-player starting balance | `$1,000` |
| Claim block purchase cost | `$100` |
| Claim block sell value | `$50` |
| Starting claim blocks | Default: `100` |

