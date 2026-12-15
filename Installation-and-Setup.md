# Installation & Setup

## Requirements

| Dependency | Role | Required? |
|---|---|---|
| [Paper](https://papermc.io) 26.4 | Server software (needs Java 25) | Yes |
| [Vault](https://www.spigotmc.org/resources/vault.34315/) | Economy abstraction layer | Yes |
| [EssentialsX](https://essentialsx.net) | Economy provider | Yes (or another Vault economy plugin) |
| [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) | `%lofishop_*%` placeholders | No |
| [LuckPerms](https://luckperms.net) | Fine-grained permissions | No (any permissions plugin works) |
| [LofiBox](https://github.com/Lord-Lofi/LofiBox) 1.7.0+ | Integration with LofiBox | No |

> **Upgrading:** LofiShop 1.2.0 requires Paper 26.4. Older Minecraft versions are no longer supported; stay on 1.1.0 for Paper 26.3, or 1.0.5 for Paper 1.21.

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
