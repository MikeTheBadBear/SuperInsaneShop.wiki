# Installation and Quick Start

## Before installing

Super Insane Shop requires:

- Java 21
- A Spigot, Paper, Purpur, or Folia server compatible with the Minecraft `1.21.11` API
- DecentHolograms
- NBT-API

Depending on your setup, you may also need:

- Vault or VaultUnlocked and an economy provider for Vault economy mode
- WorldGuard and WorldEdit for region-based creation restrictions
- A MySQL database if you do not want to use the default SQLite storage

## Installation

1. Stop the Minecraft server.
2. Install DecentHolograms and NBT-API in the server's `plugins` directory.
3. Place the Super Insane Shop JAR in the same `plugins` directory.
4. Install Vault or VaultUnlocked and an economy provider if you plan to use Vault mode.
5. Start the server once so `plugins/SuperInsaneShop/config.yml` is generated.
6. Stop the server before editing the configuration.
7. Choose an economy mode and storage mode.
8. Start the server and check the console for startup errors.
9. Run `/sis info` to confirm the plugin version, server version, and active storage mode.

## Choose an economy mode

### Vault

```yaml
economy:
  mode: vault
  require-vault: true
```

This uses Vault or VaultUnlocked plus the server's installed economy provider.

### Item currency

```yaml
economy:
  mode: item
  item-currency:
    material: EMERALD
    unit-value: 1.0
```

Trades use the configured Minecraft material as currency. Shop owners can collect item-currency earnings with `/sis withdrawcurrency`.

### Free trading

```yaml
economy:
  mode: free
```

Trades do not charge or pay currency.

## Choose a storage mode

SQLite is the default and is recommended for a single server:

```yaml
storage:
  type: sqlite
```

The database is stored at `plugins/SuperInsaneShop/data.db`.

For MySQL, see [Configuration and Storage](Configuration-and-Storage#mysql).

## Create a first shop

1. Join in Survival mode.
2. Place a chest or trapped chest.
3. Put the item you want to list in your hand.
4. Look at the chest from within the configured target distance.
5. Run `/sis create`.
6. Choose the shop settings and click **Create Shop**.
7. Put matching items in the linked chest.
8. Look at the shop and run `/sis manage` to edit the listing.

## Recommended first checks

- Confirm `/sis info` returns the expected storage mode.
- Confirm `/sis create` opens the creation GUI.
- Confirm a second player can open the customer GUI.
- Test both buying and selling before opening the server marketplace.
- If WorldGuard is installed, test the `sis-shop-creation` flag.
- Run `/sis proof` as an operator and keep the report for support requests.

## Next steps

- [Learn every shop workflow](Using-the-Plugin)
- [Configure commands and permissions](Commands-and-Permissions)
- [Customize colors and gradients](Colors-and-Formatting)
