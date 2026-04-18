# Custom Plugin Items

LofiShop natively supports items created by other plugins. No manual key configuration is needed — the in-game creator captures everything automatically.

## Supported Plugins

| Plugin | Matched by |
|---|---|
| MMOItems | PDC identity keys |
| Oraxen | PDC identity keys |
| Nexo | PDC identity keys |
| ItemsAdder | PDC identity keys |
| MythicMobs / Crucible | PDC identity keys |
| ExecutableItems | PDC identity keys |
| MobHeads, HeadDatabase, decorative heads | Skull texture property |
| Vanilla with resource pack | Custom Model Data |
| Plain vanilla | Material |

Any other plugin that stores identity in Persistent Data Container keys is also supported automatically.

## Using the In-Game Creator

1. Get the exact custom item in your inventory (e.g. an MMOItems sword, an Oraxen block).
2. Open the product editor via the creator wand or `/lofishop edit <shopId>`.
3. With the editor open, **click the item in your bottom inventory**.
4. The centre slot updates and shows confirmation lore, e.g.:
   ```
   ── Item Data ──
   Plugin: MMOItems
   PDC: mmoitems:item_id, mmoitems:item_type (+1 more)
   Full data captured automatically.
   ```
5. Save the product. The shop YAML stores a base64 snapshot under `item-data:`.

The item stays in your inventory — only a copy is captured.

## How Matching Works

When a player tries to sell a custom item, LofiShop compares the item's PDC keys against the stored snapshot. Mutable fields (damage from use, runtime enchantments) are excluded so a "used" item still matches. The plugin identity keys must be present and equal.

## Manual YAML (Advanced)

If you are writing shop files by hand and need a custom item, use the `item-data` field:

```yaml
products:
  sword:
    item:
      material: DIAMOND_SWORD     # human-readable hint only — ignored when item-data is set
      item-data: "<base64 string here>"
    buy-price:
      - type: vault
        amount: 5000.0
    amount: 1
```

The easiest way to get a valid `item-data` value is to use the creator to generate the YAML once, then copy the `item-data` value to other shop files.

## Troubleshooting

**Item not matching when selling:**
- The item must be the exact same plugin variant as the one captured. If the plugin version changed the PDC keys, re-save the product via the creator.
- Different tiers, variants, or levels of the same plugin item are treated as different items.

**Creator shows no plugin detected:**
- The item has no recognized PDC keys and will be matched as a plain vanilla item by material. This is expected for purely visual resource-pack items — use `custom-model-data` in the YAML instead.
