# Troubleshooting and Support

## The plugin does not enable

Check that:

- The server is running Java 21.
- The server is compatible with the Minecraft `1.21.11` API.
- DecentHolograms is installed and enabled.
- NBT-API is installed and enabled.
- The Super Insane Shop JAR is directly inside the server's `plugins` directory.
- The console does not show an invalid YAML error for `config.yml`.

## Vault economy is unavailable

Vault mode requires both parts:

1. Vault or VaultUnlocked
2. A separate Vault-compatible economy provider

Installing Vault by itself does not create an economy. Confirm the provider is enabled before Super Insane Shop starts, or select `item` or `free` economy mode.

## `/sis create` says to look at a container

- Look directly at a chest, trapped chest, or ender chest.
- Move within `creation.max-target-distance` blocks. The default is `6`.
- Make sure another block is not obstructing the target.

## A player cannot create a shop

- Confirm the player has `superinsaneshop.create`.
- Normal players must be in Survival mode.
- Check whether the WorldGuard `sis-shop-creation` flag is denied in the region.
- Give trusted staff `superinsaneshop.bypass.worldguard` only when they should bypass that flag.

## A player cannot manage a shop

The player must either:

- Own the shop and have `superinsaneshop.manage.own`, or
- Have `superinsaneshop.admin`.

`superinsaneshop.adminshop` alone does not grant management access to other players' shops.

## Colors show incorrectly

- Put YAML values containing `#` or `:` inside single quotes.
- Use six-digit HEX values such as `#55ff55`.
- Use at least two colors in a gradient.
- Close gradients in configuration text with `</gradient>`.
- See [Colors and Formatting](Colors-and-Formatting) for exact examples.

## MySQL does not connect

- Confirm the database exists.
- Confirm the username has access to that database.
- Check host, port, username, password, SSL setting, and firewall rules.
- Use a unique, non-empty `server-id` for each isolated Minecraft server.
- Review the complete startup error in the console.

Do not post a real database password in a support request.

## Shops are missing on one network server

Check `storage.mysql.server-id`. Only shops matching the current server ID are loaded. Servers use the same shop namespace only when they intentionally use the same ID.

## Generate a proof report

Run:

```text
/sis proof
```

This requires `superinsaneshop.proof` and can be run by a player or the console. The completion message shows the saved report path.

## Information to include with a support request

- Server software and complete version
- Java version
- Super Insane Shop version from `/sis info`
- Storage mode
- Economy mode
- Whether DecentHolograms and NBT-API enabled successfully
- Relevant console errors and stack traces
- A `/sis proof` report when available
- Exact steps needed to reproduce the issue

Remove passwords, tokens, private database addresses, and other secrets before sharing files publicly.
