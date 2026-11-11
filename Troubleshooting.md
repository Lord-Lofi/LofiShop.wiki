# Troubleshooting

## Shop doesn't load after reload

Check the console for errors. Common causes:

- **Malformed YAML** — wrong indentation or tabs instead of spaces. YAML requires spaces only.
- **Unknown material name** — material names must match the exact Bukkit `Material` enum (all-caps with underscores, e.g. `DIAMOND_SWORD`).
- **Missing required fields** — a product with neither `buy-price` nor `sell-price` will still display but won't be interactive.

## "Economy provider not found"

Vault cannot find an economy plugin. Ensure EssentialsX (or another Vault-compatible economy plugin) is in `plugins/` and loaded before LofiShop. Check startup logs for Vault registration messages.

## GUI buttons do nothing / clicking has no effect

This is a known issue caused by plugin load order or an inventory registration conflict. Run `/lofishop reload` to re-register all menus. If it persists, check for conflicting plugins that intercept `InventoryClickEvent`.

## The shop creator's input window doesn't appear

Input windows need Paper 26.3 and a matching game client. If a player connects with an older client through ViaVersion/ViaBackwards, the window may not display. Use a current client when editing shops.

If the window was left open for more than 15 minutes, its buttons stop responding. Close it by reconnecting, or reopen the editor with the creator wand.

## Custom item not matching when selling

- The item must be identical in plugin identity to the one captured in the shop. If the plugin updated and changed PDC keys, re-save the product via the creator wand.
- Ensure you are not selling a different tier, variant, or level of the item.

## Block shop floating item not appearing

Run `/lofishop reload` — block shops respawn their display entities on plugin enable. If the display still doesn't appear:

- Check that the world and chunk are loaded.
- Verify the block still exists at the stored location in `blockshops.yml`.
- Check console for errors during startup.

## Block shop display item doesn't update after editing a shop

After saving edits via `/lofishop edit`, the display entities automatically respawn to reflect the new item. If they do not update, run `/lofishop reload`.

## Players can't open a shop via command (`/shop open`)

Players need `lofishop.open.command`, which is `op`-only by default. Grant it if needed:

```bash
lp group default permission set lofishop.open.command true
```

## Players can't open a shop via block or NPC

1. Check the shop's `open-permission` field — if set, the player needs that node.
2. Verify the player has `lofishop.use`.
3. Check console for condition or limit failures printed during the attempted open.

## Limits not resetting

- Verify `daily-reset-time` and `weekly-reset-day` in `config.yml`.
- Limit data is stored in `plugins/LofiShop/limits/`. Deleting this folder resets all limits (use with caution on live servers).

## Sell wand sells nothing / wrong items

- Only items that appear in a shop's `sell-price` list are sold. Items without a sell price are left untouched.
- If a chest has custom plugin items, they must match a product that was captured via the creator.

## Server treasury balance is wrong

The internal tracker in `server-account.yml` is always the source of truth. If the Vault-synced balance diverges, it means a transaction failed to sync (network issue or provider limitation). The internal balance is unaffected. You can view the authoritative balance with `/shop serverbalance`.
