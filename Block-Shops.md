# Block Shops

Block shops attach a product to a physical block in the world. A floating animated item appears above it. Players right-click the block to interact.

## Modes

Every block shop has a mode set at creation time:

| Mode | Right-click behaviour | Best for |
|---|---|---|
| `FULL` | Opens the entire shop GUI — all products browsable | Category shops (ore shop, wood shop) where the block is the entrance |
| `SMALL` | Opens a compact 3-row panel: item in the centre, Buy button (left), Sell button (right) | Dedicated vending-machine-style blocks |
| `QUICK` | Instantly purchases the default amount — no GUI, feedback in chat | High-traffic impulse purchases |

## Creating a Block Shop

Look directly at a block and run:

```
/lofishop createblock <shopId> <productKey> [FULL|SMALL|QUICK]
```

Mode defaults to `FULL` if omitted.

**Examples:**
```
# Opens the full ore shop GUI
/lofishop createblock ore_shop d

# Single-product buy/sell panel for diamonds
/lofishop createblock ore_shop d SMALL

# Instantly buys 1 diamond on right-click
/lofishop createblock ore_shop d QUICK
```

The floating display item appears above the block within a second of creation.

## Removing a Block Shop

Look at the block and run:
```
/lofishop removeblock
```

Breaking the block also removes the block shop automatically if you have `lofishop.admin`.

## Notes

- Block shops persist across server restarts via `plugins/LofiShop/blockshops.yml`. Display entities are re-spawned automatically after the server starts.
- To change the mode, remove the block shop and recreate it.
- `SMALL` mode respects quantity tiers — if the product has `buy-amounts` configured, clicking Buy opens the quantity picker.
- If the display item is not appearing after a restart, run `/lofishop reload` to respawn all displays.

## Citizens NPC Integration

Any Citizens NPC can open a shop for the player who right-clicks it.

In Citizens, add a **server command** action to the NPC:
```
/shop open <shopId> %player_name%
```

Citizens resolves `%player_name%` to the interacting player before executing. The command runs as console, so no permission check applies.

**Example setup:**
1. Create an NPC: `/npc create ShopKeeper`
2. Add a command trigger: `/npc command add -p /shop open ore_shop %player_name%`
3. Players right-click the NPC → ore shop opens for them.

This works with any shop, in any mode. You can combine NPC command triggers with physical block shops nearby for different modes of access.
