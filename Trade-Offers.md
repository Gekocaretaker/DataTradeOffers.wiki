Trade Offers are the things that manage what appears in a villager's trades. This could be simple and static, like selling bread for emeralds; to randomness contained to a tag, like selling enchanted tools. Here is the information needed for making new trade offers!

## General
To begin, trade offers are held in the  "_data/\<namespace\>/datatrades/trade_offers/_" folder as json files. The reason for the "datatrades" folder is a thing that came about to prevent multiple mods from having the same id for their resource, so it is important.

The only universally shared property is the "type" property, set to the identifier of the trade offer type.

## Sell Item
This trade offer gives item(s) for an amount of emeralds. Set with `"type": "datatrades:sell_item"`

| Entry                | Type                 | Default | Description                                                                           |
|----------------------|----------------------|---------|---------------------------------------------------------------------------------------|
| sell                 | item_stack           |         | The item stack that is sold to the player.                                            |
| price                | int                  |         | The price of the item sold.                                                           |
| max_uses             | int                  | 12      | The max amount of time the item is sold before the villager restocks.                 |
| experience           | int                  |         | The experience the villager will gain when the trade completes.                       |
| multiplier           | float                | 0.05    | This controls the amount the price is influenced.                                     |
| enchantment_provider | enchantment_provider | empty   | If this is present, the item will have enchantments based on the provider.            |
| level                | int                  | 1       | The level of the villager that the trade will appear in. Must be a value between 1-5. |

## Buy Item
This trade offer will give emeralds in trade for one or more of an item. Set with `"type": "datatrades:buy_item"`

| Entry                | Type                 | Default | Description                                                                           |
|----------------------|----------------------|---------|---------------------------------------------------------------------------------------|
| item                 | uncounted_item_stack |         | The item stack that the villager buys.                                                |
| count                | int                  |         | The amount the villager will buy.                                                     |
| price                | int                  | 1       | The price of the item sold.                                                           |
| max_uses             | int                  |         | The max amount of time the item is sold before the villager restocks.                 |
| experience           | int                  |         | The experience the villager will gain when the trade completes.                       |
| level                | int                  | 1       | The level of the villager that the trade will appear in. Must be a value between 1-5. |

TODO: The rest of the trade offer factories.