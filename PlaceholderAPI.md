# PlaceholderAPI

LofiShop exposes economy and limit data as PlaceholderAPI placeholders. Install [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) to use them.

## Available Placeholders

| Placeholder | Returns |
|---|---|
| `%lofishop_balance%` | Player's economy balance (raw number) |
| `%lofishop_balance_formatted%` | Balance with currency symbol |
| `%lofishop_buy_limit_<shopId>_<productId>%` | Remaining personal buy limit for a product |
| `%lofishop_sell_limit_<shopId>_<productId>%` | Remaining personal sell limit for a product |
| `%lofishop_server_balance%` | Server treasury net balance (formatted) |
| `%lofishop_server_received%` | Total money received from admin shop purchases (formatted) |
| `%lofishop_server_paid%` | Total money paid out from admin shop sales (formatted) |

## Example Usage

**Scoreboard (CMI/FeatherBoard/etc.):**
```
Balance: %lofishop_balance_formatted%
Diamonds left today: %lofishop_buy_limit_example_d%
Server treasury: %lofishop_server_balance%
```

**HolographicDisplays / DecentHolograms above a shop:**
```
&6Example Shop
Buy limit remaining: %lofishop_buy_limit_example_d%
```

**Condition in another plugin:**
```
%lofishop_balance% >= 10000
```

## Notes

- Limit placeholders return `-1` when the product has no limit configured.
- Treasury placeholders return `$0.00` when the server account is disabled.
- Placeholders are parsed per-player — `buy_limit` and `sell_limit` reflect the individual player's remaining quota.
