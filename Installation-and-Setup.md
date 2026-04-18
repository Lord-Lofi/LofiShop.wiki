# Installation & Setup

## Requirements

| Dependency | Role | Required? |
|---|---|---|
| [Paper](https://papermc.io) 1.21.x | Server software | Yes |
| [Vault](https://www.spigotmc.org/resources/vault.34315/) | Economy abstraction layer | Yes |
| [EssentialsX](https://essentialsx.net) | Economy provider | Yes (or another Vault economy plugin) |
| [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) | `%lofishop_*%` placeholders | No |
| [LuckPerms](https://luckperms.net) | Fine-grained permissions | No (any permissions plugin works) |

## Installation Steps

1. Drop `LofiShop.jar` into your server's `plugins/` folder.
2. Ensure **Vault** and **EssentialsX** are also in `plugins/`.
3. Start the server. LofiShop generates:
   ```
   plugins/LofiShop/
   ├── config.yml
   ├── messages.yml
   └── shops/
       ├── example.yml
       └── admin.yml
   ```
4. Stop the server, configure `config.yml` to your liking (see [Configuration](Configuration)), then restart.
5. Use `/lofishop reload` to apply config changes without restarting.

> **Note:** LofiShop does not create its own economy. Vault must be configured with a provider — EssentialsX does this automatically on startup.
