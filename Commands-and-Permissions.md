# Commands and Permissions

## Main aliases

All three names run the same command:

```text
/superinsaneshop
/sis
/sishop
```

This guide uses `/sis` for the examples.

## Commands

| Command | Description | Permission | Sender |
|---|---|---|---|
| `/sis` or `/sis help` | Show command usage | None | Player or console |
| `/sis create` | Create a shop from the chest, trapped chest, or ender chest being targeted | `superinsaneshop.create` | Player |
| `/sis create admin` | Create an unlimited admin shop | `superinsaneshop.create` and `superinsaneshop.adminshop` | Player |
| `/sis manage` | Open the management GUI for the targeted shop | Owner with `superinsaneshop.manage.own`, or `superinsaneshop.admin` | Player |
| `/sis adminshop` | Toggle the targeted shop's unlimited admin-shop state | `superinsaneshop.adminshop`, plus permission to manage the shop | Player |
| `/sis list [page]` | Open the server-wide shop browser | `superinsaneshop.use` | Player |
| `/sis delete` | Delete the targeted shop | Owner with `superinsaneshop.manage.own`, or `superinsaneshop.admin` | Player |
| `/sis withdrawcurrency [amount]` | Withdraw item-currency earnings; omitting the amount withdraws everything available | Owner with `superinsaneshop.manage.own`, or `superinsaneshop.admin` | Player |
| `/sis migratemysql confirm` | Copy SQLite data into the configured MySQL database without deleting SQLite | `superinsaneshop.migrate` | Player or console |
| `/sis proof` | Generate a runtime proof/support report | `superinsaneshop.proof` | Player or console |
| `/sis info` | Show the plugin version, server version, and storage mode | None | Player or console |

## Subcommand aliases

| Alias | Equivalent command |
|---|---|
| `/sis shops [page]` | `/sis list [page]` |
| `/sis browse [page]` | `/sis list [page]` |
| `/sis remove` | `/sis delete` |
| `/sis withdraw-item-currency [amount]` | `/sis withdrawcurrency [amount]` |
| `/sis withdrawitems [amount]` | `/sis withdrawcurrency [amount]` |
| `/sis mysqlmigration confirm` | `/sis migratemysql confirm` |
| `/sis sqlite-to-mysql confirm` | `/sis migratemysql confirm` |
| `/sis liveproof` | `/sis proof` |
| `/sis runtimeproof` | `/sis proof` |

## Permission nodes

`true` means every player receives the permission by default. `op` means server operators receive it by default.

| Permission | Default | Description |
|---|---:|---|
| `superinsaneshop.player` | `true` | Parent node granting the normal player permissions |
| `superinsaneshop.use` | `true` | Use customer shop GUIs and `/sis list` |
| `superinsaneshop.create` | `true` | Create shops from supported containers |
| `superinsaneshop.manage.own` | `true` | Manage, delete, and withdraw earnings from owned shops |
| `superinsaneshop.admin` | `op` | Manage every shop, bypass the Survival-only creation rule, receive update alerts, and inherit the main admin permissions |
| `superinsaneshop.adminshop` | `op` | Create and toggle unlimited admin shops |
| `superinsaneshop.bypass.worldguard` | `op` | Create shops where the WorldGuard creation flag is denied |
| `superinsaneshop.migrate` | `op` | Copy SQLite shop data into configured MySQL storage |
| `superinsaneshop.proof` | `op` | Run runtime proof reports |

## Permission inheritance

```text
superinsaneshop.player
├── superinsaneshop.use
├── superinsaneshop.create
└── superinsaneshop.manage.own

superinsaneshop.admin
├── superinsaneshop.player
├── superinsaneshop.adminshop
├── superinsaneshop.bypass.worldguard
├── superinsaneshop.migrate
└── superinsaneshop.proof
```

Because `superinsaneshop.admin` inherits `superinsaneshop.player`, it also grants `use`, `create`, and `manage.own`.

## Important combinations

- `/sis create admin` checks both `superinsaneshop.create` and `superinsaneshop.adminshop`.
- `/sis adminshop` checks `superinsaneshop.adminshop` and then verifies that the player can manage the selected shop.
- Managing, deleting, or withdrawing from somebody else's shop requires `superinsaneshop.admin`.
- `superinsaneshop.bypass.worldguard` only bypasses the WorldGuard creation flag. It does not grant general shop administration.
- `superinsaneshop.adminshop` alone does not grant access to somebody else's existing shop.

## LuckPerms examples

Normal permissions are already enabled by default, but they can be assigned explicitly:

```text
/lp group default permission set superinsaneshop.player true
/lp group admin permission set superinsaneshop.admin true
/lp user PlayerName permission set superinsaneshop.adminshop true
```

To prevent a group from creating shops while still allowing it to use shops:

```text
/lp group GroupName permission set superinsaneshop.create false
/lp group GroupName permission set superinsaneshop.use true
```
