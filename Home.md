# Super Insane Shop Wiki

Super Insane Shop is a GUI-first Minecraft shop plugin for Spigot, Paper, Purpur, and Folia servers. Players can create shops from chests, trapped chests, and ender chests, manage buy and sell listings, and show live shop information with in-world holograms.

## Start here

- [Installation and Quick Start](Installation-and-Quick-Start)
- [Using the Plugin](Using-the-Plugin)
- [Commands and Permissions](Commands-and-Permissions)
- [Colors and Formatting](Colors-and-Formatting)
- [Configuration and Storage](Configuration-and-Storage)
- [Troubleshooting and Support](Troubleshooting-and-Support)

## Main features

- GUI-based shop creation, editing, buying, and selling
- Normal chest and trapped-chest shops using real container stock
- Ender chest shops using plugin-managed virtual stock
- Unlimited admin shops for permanent server markets
- Separate customer buy and customer sell prices
- Server-wide shop browser with `/sis list`
- Transaction history
- SQLite and MySQL storage
- Vault, item-currency, and free economy modes
- Native or DecentHolograms displays with configurable text and floating items
- Legacy colors, six-digit HEX colors, and multi-color gradients
- Optional WorldGuard shop-creation protection
- Spigot, Paper, Purpur, and Folia support

## Requirements

- Java 21
- A Bukkit-compatible server built for the Minecraft `1.21.11` API
- [DecentHolograms](https://www.spigotmc.org/resources/decentholograms.96927/)
- [NBT-API](https://www.spigotmc.org/resources/nbt-api.7939/)
- Vault or VaultUnlocked plus an economy provider when using `economy.mode: vault`

WorldGuard and WorldEdit are optional.

## Create your first shop

1. Place a chest, trapped chest, or ender chest.
2. Hold the item you want as the first listing.
3. Look directly at the container.
4. Run `/sis create`.
5. Confirm the shop in the creation GUI.
6. Run `/sis manage` while looking at it to edit prices, stock, listings, and display settings.

Normal players must be in Survival mode to create shops. Players with `superinsaneshop.admin` can create them from any game mode.

## Shop types

| Type | Container | Stock behavior |
|---|---|---|
| Normal shop | Chest or trapped chest | Uses the real linked container |
| Ender chest shop | Ender chest | Uses virtual stock managed by the plugin |
| Admin shop | Any supported container | Unlimited stock and unlimited buying funds |

## Main command

The main aliases are `/superinsaneshop`, `/sis`, and `/sishop`. See [Commands and Permissions](Commands-and-Permissions) for the complete reference.

## Color example

```yaml
messages:
  prefix: '<gradient:#55ff55:#ffffff>Super Insane Shop</gradient> &8> &f'
```

See [Colors and Formatting](Colors-and-Formatting) for legacy codes, HEX formats, gradients, and in-game hologram color editing.
