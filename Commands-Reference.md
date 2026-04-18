# Commands Reference

All commands use the base `/lofishop`. Aliases: `/shop`, `/ls`.

## Player Commands

| Command | Permission | Description |
|---|---|---|
| `/lofishop open <shopId>` | `lofishop.open.command` | Open a shop by ID |
| `/lofishop list` | `lofishop.use` | List all available shops |
| `/lofishop quicksell` | `lofishop.quicksell` | Open the quick-sell menu |
| `/lofishop help` | `lofishop.use` | Show help |

> `/lofishop open` requires `lofishop.open.command`, which is `op`-only by default. Most servers restrict this so players must visit a physical block shop or NPC. See [Permissions](Permissions) for setup.

## Admin Commands

| Command | Permission | Description |
|---|---|---|
| `/lofishop open <shopId> <player>` | `lofishop.admin` or console | Open a shop for another player (Citizens NPC use) |
| `/lofishop reload` | `lofishop.reload` | Reload all configs and shops |
| `/lofishop give sellwand [player]` | `lofishop.give.sellwand` | Give a sell wand |
| `/lofishop givecreator [player]` | `lofishop.give.creator` | Give the shop creator wand |
| `/lofishop edit <shopId>` | `lofishop.admin` | Open the shop creator pre-filled with an existing shop |
| `/lofishop delete <shopId>` | `lofishop.admin` | Delete a shop and all its associated block shops |
| `/lofishop createblock <shopId> <productKey> [FULL\|SMALL\|QUICK]` | `lofishop.admin` | Attach a block shop to the block you're looking at |
| `/lofishop removeblock` | `lofishop.admin` | Remove the nearest block shop |
| `/lofishop serverbalance` | `lofishop.admin` | View server treasury balance and stats |

## Shorthand Commands

| Command | Equivalent |
|---|---|
| `/sellwand [player]` | `/lofishop give sellwand [player]` |

## Tab Completion

All commands support tab completion for shop IDs, player names, product keys, and modes where applicable.
