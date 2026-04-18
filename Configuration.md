# Configuration

## `config.yml`

```yaml
general:
  economy: vault          # Economy provider: "vault" or "essentials"
  currency-symbol: "$"    # Symbol shown in menus
  price-decimals: 2       # Decimal places for prices
  sell-enabled: true      # Toggle selling globally
  buy-enabled: true       # Toggle buying globally
  log-transactions: true  # Print buy/sell events to console

limits:
  storage: yaml                 # Limit data storage format
  daily-reset-time: "00:00"     # Server time for daily limit resets (24h)
  weekly-reset-day: MONDAY      # Day weekly limits reset

sell-wand:
  material: BLAZE_ROD
  name: "<gold><bold>Sell Wand"
  lore:
    - "<gray>Right-click a chest to sell its contents automatically."
  consume-on-use: false   # Whether the wand is destroyed after one use
  max-uses: -1            # Max uses before breaking (-1 = infinite)

menus:
  filler-material: GRAY_STAINED_GLASS_PANE
  filler-name: " "
  auto-price-lore: true   # Append buy/sell prices to item lore automatically
  auto-limit-lore: true   # Append limit info to item lore automatically

server-account:
  enabled: true
  name: "Server"
  vault-sync-name: ""     # EssentialsX offline account name to mirror balance (optional)
```

## `messages.yml`

All messages use [MiniMessage](https://docs.advntr.dev/minimessage) formatting. Edit them to match your server's style.

Available placeholders differ per message and are documented inline in the file. After editing, apply changes with `/lofishop reload`.

## Server Treasury

When `server-account.enabled: true`, LofiShop tracks money flowing through every admin shop.

| Event | Effect |
|---|---|
| Player buys from an admin shop | Amount spent is credited (money in) |
| Player sells to an admin shop | Amount earned is debited (money out) |

View stats with `/shop serverbalance`. Data is saved to `plugins/LofiShop/server-account.yml`.

### Vault Sync (Optional)

Set `server-account.vault-sync-name` to an EssentialsX offline account name to mirror the treasury balance there. Admins can then run `/eco see Server` to see the same balance. The internal tracker is always the source of truth.
