# Permissions

## Core Nodes

| Node | Default | Description |
|---|---|---|
| `lofishop.admin` | op | Full access — grants everything below |
| `lofishop.use` | true | Base player access (open shops, buy, sell, quicksell, sell wand) |
| `lofishop.reload` | op | Use `/lofishop reload` |
| `lofishop.creator` | op | Use the shop creator wand |
| `lofishop.give.creator` | op | Give the creator wand to players |
| `lofishop.give.sellwand` | op | Give sell wands to players |

## Shop Access

| Node | Description |
|---|---|
| `lofishop.open` | Open shops via block right-click or NPC interaction |
| `lofishop.open.command` | Open shops via `/shop open` command (op-only by default — see note below) |
| `lofishop.open.<shopId>` | Open one specific shop (e.g. `lofishop.open.vip-shop`) |
| `lofishop.buy` | Buy in any shop |
| `lofishop.buy.<shopId>` | Buy in a specific shop |
| `lofishop.buy.<shopId>.<productId>` | Buy one specific product |
| `lofishop.sell` | Sell in any shop |
| `lofishop.sell.<shopId>` | Sell in a specific shop |
| `lofishop.sell.<shopId>.<productId>` | Sell one specific product |

> **`lofishop.open.command`** — This node gates the `/shop open` chat command. It is intentionally `op`-only by default so that players must visit a physical block shop or NPC to browse shops. Grant it to staff or all players if you want open command access.

## Bypass Nodes

| Node | Default | Description |
|---|---|---|
| `lofishop.bypass.limits` | op | Ignore all buy/sell limits |
| `lofishop.bypass.conditions` | op | Ignore all product conditions |

## Quick Sell / Sell Wand

| Node | Default | Description |
|---|---|---|
| `lofishop.quicksell` | true | Use `/lofishop quicksell` |
| `lofishop.sellwand.use` | true | Use a sell wand on chests |

## Example LuckPerms Setup

```bash
# Basic player access (already true by default, but explicit)
lp group default permission set lofishop.use true

# Block command shortcut — force players to use physical shops
lp group default permission set lofishop.open.command false

# Staff can open any shop via command
lp group staff permission set lofishop.open.command true

# VIP group — exclusive shop access + bypass daily limits
lp group vip permission set lofishop.open.vip-shop true
lp group vip permission set lofishop.buy.vip-shop true
lp group vip permission set lofishop.bypass.limits true

# Restrict a single product to staff only
lp group staff permission set lofishop.buy.example.s true

# Give a moderator the sell wand give command
lp user SomeMod permission set lofishop.give.sellwand true
```
