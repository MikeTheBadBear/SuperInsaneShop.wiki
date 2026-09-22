# Using the Plugin

Super Insane Shop uses commands to select the target shop and inventory GUIs for most editing and trading actions.

## Create a normal chest shop

1. Place a chest or trapped chest.
2. Hold the item you want as the first listing.
3. Look directly at the chest.
4. Run `/sis create`.
5. Confirm creation in the GUI.
6. Add matching stock to the linked chest.

The real chest inventory is the shop's stock. Breaking or removing the shop container removes the associated shop.

## Create an ender chest shop

1. Place an ender chest.
2. Hold the item you want to list.
3. Look directly at the ender chest and run `/sis create`.
4. Confirm creation.
5. Run `/sis manage` and select the listing.
6. Open the virtual-stock controls.
7. Use **Deposit Matching Items** to move matching items from your inventory into shop stock.

Ender chest shops do not use a player's vanilla ender chest inventory. Their stock is stored virtually by Super Insane Shop.

## Create an unlimited admin shop

You need `superinsaneshop.create` and `superinsaneshop.adminshop`.

1. Place or select a supported container.
2. Look at it and run `/sis create admin`.
3. Confirm creation in the GUI.
4. Run `/sis manage` to edit its listings and display.

Admin shops have unlimited stock and unlimited funds when buying from customers. They are intended for spawn markets, economy sinks, permanent server shops, and similar staff-controlled stores.

You can also look at an existing shop and run `/sis adminshop` to toggle its admin-shop state, provided you have permission to manage that shop.

## Open and manage a shop

- Look at a shop and run `/sis manage`.
- Owners and administrators can also sneak and right-click/interact with a registered shop to open its management GUI.
- Customers can interact normally to open the customer GUI.

The management GUI allows an authorized user to:

- Add and remove listings
- Set exact buy and sell prices
- Enable or disable customer buying
- Enable or disable the shop buying from customers
- Open normal or virtual stock controls
- Review transaction history
- Change title, buy-price, sell-price, and stock-line colors
- Change hologram size and background
- Change floating-icon size, height, and rotation
- Select player-facing or fixed hologram text
- Enter custom hologram scale and offset values
- Toggle admin-shop mode when permitted
- Delete the shop

## Add another listing

1. Run `/sis manage` while looking at the shop.
2. Put the new item on your cursor.
3. Click an empty listing slot with that item.
4. Click the new listing to configure it.
5. Set its buy price, sell price, and trade toggles.
6. Add stock to the linked chest or virtual-stock inventory.

## Configure a listing

Each listing has two independent directions:

- **Customer Buying:** the customer buys an item from the shop at the buy price.
- **Shop Buys From Customers:** the customer sells an item to the shop at the sell price.

Use the fixed price buttons for quick changes, or choose **Custom Buy Price** or **Custom Sell Price** and type an exact non-negative value in chat. Type `cancel` to leave the current value unchanged.

## Stock behavior

### Normal shops

- Stock comes from the linked chest or trapped chest.
- Add matching items directly to the container or use **Open Stock Chest**.
- Items sold by customers are placed into the linked inventory when space is available.

### Ender chest shops

- Stock is stored virtually.
- Use the listing's virtual-stock controls to deposit or withdraw matching items.

### Admin shops

- Stock is unlimited.
- The shop also has unlimited funds when purchasing items from customers.

## Browse shops

Run `/sis list` to open the server-wide browser. Use `/sis list 2` for page two. This feature must be enabled in `config.yml` and requires `superinsaneshop.use`.

## Customize a hologram

1. Open `/sis manage`.
2. Select a listing.
3. Use the title, buy-price, sell-price, or stock color button.
4. Choose a preset or **Custom HEX / Gradient**.
5. Enter the requested style in chat.
6. Open **Custom Hologram Editor** for text size, height, view mode, icon size, icon height, pressure-plate height, and rotation.

See [Colors and Formatting](Colors-and-Formatting) for accepted color formats and examples.

## Delete a shop

Look at the shop and run `/sis delete`, or use the management GUI. Only the owner with `superinsaneshop.manage.own` or a user with `superinsaneshop.admin` can remove it.
