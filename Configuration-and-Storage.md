# Configuration and Storage

The main configuration file is:

```text
plugins/SuperInsaneShop/config.yml
```

Stop the server before making large configuration or storage changes, keep a backup, and restart after saving.

## Main configuration sections

| Section | Controls |
|---|---|
| `storage` | SQLite or MySQL and database connection settings |
| `economy` | Vault, item-currency, or free trading |
| `creation` | Maximum target distance for `/sis create` |
| `features` | Buying/selling, shop browser, transaction log, and default listing values |
| `gui.titles` | Inventory menu titles |
| `animations` | Holograms, provider mode, radius, refresh period, and lifetime |
| `worldguard` | Optional region hook and flag name |
| `messages` | Player-facing messages and prefix |

## SQLite

SQLite is recommended for a single server and requires no external database:

```yaml
storage:
  type: sqlite
```

The database is stored at:

```text
plugins/SuperInsaneShop/data.db
```

Include this file in server backups.

## MySQL

MySQL is useful for an external database or a larger network:

```yaml
storage:
  type: mysql
  mysql:
    host: localhost
    port: 3306
    database: super_insane_shop
    username: sis_user
    password: 'replace-with-a-secure-password'
    server-id: survival
    use-ssl: false
    connection-timeout-ms: 5000
```

Create the database and database user before starting the plugin. Do not publish your real database password in screenshots, logs, issue reports, or public configuration files.

### Server ID

`server-id` isolates shops belonging to different Minecraft servers that share one database.

Example network:

| Server | Server ID |
|---|---|
| Survival | `survival` |
| Skyblock | `skyblock` |
| Prison | `prison` |

A shop created under `survival` does not load under `skyblock`. Reusing the same server ID intentionally makes those servers address the same shop namespace.

## Migrate SQLite data to MySQL

1. Back up `plugins/SuperInsaneShop/data.db`.
2. Configure and verify the MySQL connection.
3. Run `/sis migratemysql confirm` from the console or as a user with `superinsaneshop.migrate`.
4. Keep the server online until completion is reported.
5. Run `/sis info` and verify the expected storage mode.
6. Test several shops and transaction histories.

Migration copies shops, listings, stock, item-currency balances, and transaction rows. It does not delete the original SQLite data, and the command reports the generated SQLite backup path.

## Economy modes

### Vault

```yaml
economy:
  mode: vault
  require-vault: true
```

Requires Vault or VaultUnlocked and a working economy provider.

### Item currency

```yaml
economy:
  mode: item
  item-currency:
    material: EMERALD
    unit-value: 1.0
```

### Free

```yaml
economy:
  mode: free
```

## Feature defaults

```yaml
features:
  buy-and-sell-shops: true
  shop-list: true
  transaction-log: true
  default-listing:
    buy-price: 100.0
    sell-price: 50.0
    customer-buying-enabled: true
    customer-selling-enabled: true
```

These values control newly created listings and whether the related interfaces are available.

## Holograms and animation

```yaml
animations:
  enabled: true
  hologram-provider: auto
  radius: 7
  scan-period-ticks: 10
  hologram-lifetime-ticks: 60
```

Valid provider modes are:

- `auto` - select the available supported provider automatically
- `native` - use Minecraft display entities
- `decentholograms` - use DecentHolograms

## WorldGuard

```yaml
worldguard:
  enabled: true
  flag-name: sis-shop-creation
```

When WorldGuard is installed, deny shop creation in a region with:

```text
/rg flag <region> sis-shop-creation deny
```

Players with `superinsaneshop.bypass.worldguard` ignore this shop-creation flag.

## GUI titles and messages

GUI titles are configured under `gui.titles`, and player messages are under `messages`. The placeholders documented beside each setting in the generated configuration must remain intact if you want the dynamic value to appear.

See [Colors and Formatting](Colors-and-Formatting) before editing colored values.
