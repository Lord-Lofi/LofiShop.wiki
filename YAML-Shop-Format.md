# YAML Shop Format

Each `.yml` file inside `plugins/LofiShop/shops/` becomes one shop. The filename without `.yml` is the **shop ID** used in commands and block shop definitions.

## Minimal Shop File

```yaml
shop-name: "<gold>My Shop"
title: "<dark_gray>[ <gold>My Shop</gold> ]"
rows: 6
admin-shop: false
open-permission: ""

layout:
  - "F F F F F F F F F"
  - "F a F b F F F F F"
  - "F F F F F F F F F"
  - "F F F F F F F F F"
  - "F F F F F F F F F"
  - "F F F F F F F F F"

products:
  a:
    item:
      material: DIAMOND
      name: "<aqua>Diamond"
    buy-price:
      - type: vault
        amount: 250.0
    sell-price:
      - type: vault
        amount: 100.0
    amount: 1

  b:
    item:
      material: IRON_INGOT
      name: "<white>Iron Ingot"
    buy-price:
      - type: vault
        amount: 20.0
    amount: 1

filler:
  material: GRAY_STAINED_GLASS_PANE
  name: " "
```

## Top-Level Fields

| Field | Description | Default |
|---|---|---|
| `shop-name` | Internal shop name (MiniMessage) | required |
| `title` | GUI window title (MiniMessage) | same as `shop-name` |
| `rows` | GUI height in rows (1–6) | `6` |
| `admin-shop` | Infinite stock, no restocking | `false` |
| `open-permission` | Permission node required to open (empty = public) | `""` |

## Layout

The `layout` section is a grid of space-separated characters — one row per line, exactly 9 characters wide.

| Character | Meaning |
|---|---|
| `F` | Filler item (decorative background) |
| Any letter/symbol | Product key — must match a key under `products:` |

**Example** — two products at positions `d` and `i` with filler everywhere else:

```yaml
layout:
  - "F F F F F F F F F"
  - "F d F i F F F F F"
  - "F F F F F F F F F"
  - "F F F F F F F F F"
  - "F F F F F F F F F"
  - "F F F F F F F F F"
```

## Product Fields

```yaml
products:
  d:
    item:
      material: DIAMOND
      name: "<aqua>Diamond"
      lore:
        - "<gray>Rare crafting material"
      custom-model-data: 0
      item-data: "<base64>"      # overrides all above when present
    buy-price:
      - type: vault
        amount: 250.0
    sell-price:
      - type: vault
        amount: 100.0
    amount: 1
    buy-amounts: [1, 8, 16, 64]
    sell-amounts: [1, 8, 16, 64]
    limits:
      personal-buy: 64
      personal-sell: -1
      global-buy: -1
      global-sell: -1
      reset: DAILY
      cron: "0 0 * * MON"
    actions:
      buy:
        - "[sound] entity.experience_orb.pickup"
      sell:
        - "[message] <green>Thanks for selling!"
    conditions:
      buy:
        - "[permission] lofishop.vip"
      sell: []
```

### `item` Sub-Fields

| Field | Description |
|---|---|
| `material` | Bukkit `Material` enum name (all-caps, underscores) |
| `name` | MiniMessage display name |
| `lore` | List of MiniMessage lore lines |
| `custom-model-data` | Integer custom model data |
| `item-data` | Base64 serialized item — takes priority over all other `item` fields. Written automatically by the in-game creator for custom plugin items. |

### Price Fields

`buy-price` and `sell-price` are lists of cost entries. Currently `vault` is the only supported type:

```yaml
buy-price:
  - type: vault
    amount: 250.0
```

Omit the field entirely to make the product unbuyable or unsellable.

### Quantity Fields

| Field | Description |
|---|---|
| `amount` | Items per transaction when no tiers are set |
| `buy-amounts` | List of quantities offered in the buy tier picker (e.g. `[1, 8, 16, 64]`) |
| `sell-amounts` | List of quantities offered in the sell tier picker |

When tiers are configured, clicking the product opens a sub-menu to choose a quantity. Price scales proportionally (e.g. buying 64 at $250 each costs $16,000).

## Limits

```yaml
limits:
  personal-buy: 64       # Max one player can buy per period (-1 = unlimited)
  personal-sell: -1
  global-buy: 100        # Max all players combined can buy per period
  global-sell: -1
  reset: DAILY           # NEVER | DAILY | WEEKLY | CRON
  cron: "0 0 * * MON"   # Only used when reset: CRON
```

| Reset type | When limits clear |
|---|---|
| `NEVER` | Never — permanent cap |
| `DAILY` | Every day at `daily-reset-time` in `config.yml` |
| `WEEKLY` | Every week on `weekly-reset-day` in `config.yml` |
| `CRON` | On the cron expression in `limits.cron` |

## Actions

Actions run after a successful buy or sell. Multiple actions can be listed and all run in order.

| Format | Effect |
|---|---|
| `[message] <green>Hello!` | Sends a chat message to the buyer/seller |
| `[actionbar] <yellow>Sold!` | Displays an action bar |
| `[title] Title\|Subtitle` | Shows a title/subtitle screen |
| `[sound] entity.experience_orb.pickup` | Plays a sound at the player's location. Accepts sound keys (including custom resource-pack sounds like `myserver:shop.buy`) or old-style names like `ENTITY_EXPERIENCE_ORB_PICKUP` |
| `[command] fly {player}` | Runs a command as the player |
| `[console] give {player} diamond 1` | Runs a command from console |

Available placeholder in action strings: `{player}` (player name).

## Conditions

Conditions are checked before a transaction. If any condition fails the transaction is blocked.

| Format | Passes when… |
|---|---|
| `[permission] lofishop.vip` | Player has the node |
| `[money] >= 1000` | Player balance meets condition |
| `[level] >= 30` | Player XP level meets condition |
| `[placeholder] %some_placeholder% == value` | PlaceholderAPI value matches |

Operators: `==`, `!=`, `>=`, `<=`, `>`, `<`

## Admin Shops

Add `admin-shop: true` at the top level to give the shop infinite stock. Players can buy without the shop holding any physical inventory, and the shop itself is never depleted.

```yaml
shop-name: "<dark_purple>Server Shop"
admin-shop: true
rows: 6
```

Admin shops still enforce player balance checks and any configured `conditions`.

## Reloading

After editing any shop file:

```
/lofishop reload
```

All shops reload hot — no server restart needed.
