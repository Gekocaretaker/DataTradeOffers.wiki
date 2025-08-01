Trade Offers are the things that manage what appears in a villager's trades. This could be simple and static, like selling bread for emeralds; to randomness contained to a tag, like selling enchanted tools. Here is the information needed for making new trade offers!

## General
To begin, trade offers are held in the  "_data/\<namespace\>/datatrades/trade_offers/_" folder as json files. The reason for the "datatrades" folder is a thing that came about to prevent multiple mods from having the same id for their resource, so it is important.

The only universally shared property is the "type" property, set to the identifier of the trade offer type.

### Traded Item
This is an item that is traded in. Here is the codec for any of the below offers that use it.

| Entry      | Type          | Default | Description                       |
|------------|---------------|---------|-----------------------------------|
| id         | item          |         | The item id.                      |
| count      | int           |         | The amount of the item.           |
| components | component_map | empty   | The components that the item has. |

## Sell Item
This trade offer gives item(s) for an amount of emeralds. Set with `"type": "datatrades:sell_item"`

| Entry                | Type                 | Default | Description                                                                           |
|----------------------|----------------------|---------|---------------------------------------------------------------------------------------|
| sell                 | item_stack           |         | The item stack that is sold to the player.                                            |
| price                | int                  | 1       | The price of the item sold.                                                           |
| max_uses             | int                  | 12      | The max amount of time the item is sold before the villager restocks.                 |
| experience           | int                  | 1       | The experience the villager will gain when the trade completes.                       |
| multiplier           | float                | 0.05    | This controls the amount the price is influenced.                                     |
| enchantment_provider | enchantment_provider | empty   | If this is present, the item will have enchantments based on the provider.            |
| level                | int                  | 1       | The level of the villager that the trade will appear in. Must be a value between 1-5. |

## Buy Item
This trade offer will give emeralds in trade for one or more of an item. Set with `"type": "datatrades:buy_item"`

| Entry                | Type                 | Default | Description                                                                           |
|----------------------|----------------------|---------|---------------------------------------------------------------------------------------|
| item                 | uncounted_item_stack |         | The item stack that the villager buys.                                                |
| count                | int                  | 1       | The amount the villager will buy.                                                     |
| price                | int                  | 1       | The price of the item sold.                                                           |
| max_uses             | int                  | 12      | The max amount of time the item is sold before the villager restocks.                 |
| experience           | int                  | 1       | The experience the villager will gain when the trade completes.                       |
| level                | int                  | 1       | The level of the villager that the trade will appear in. Must be a value between 1-5. |

## Enchant Book
Gives an enchanted book with a random enchantment from an enchantment tag. Set with `"type": "datatrades:enchant_book"`

| Entry             | Type                 | Default    | Description                                                                                                                          |
|-------------------|----------------------|------------|--------------------------------------------------------------------------------------------------------------------------------------|
| experience        | int                  | 1          | The experience the villager will gain when the trade completes.                                                                      |
| min_enchant_level | int                  | 0          | The minimum level the enchantment will have. If it is less than the enchantment's built-in minimum, the built-in value will be used. |
| max_enchant_level | int                  | 2147483647 | The maximum level the enchantment will have. If it is more than the enchantment's built-in maximum, the built-in value will be used. |
| enchantments      | tag_key<enchantment> |            | The enchantments the book will possibly have.                                                                                        |
| level             | int                  | 1          | The level of the villager that the trade will appear in. Must be a value between 1-5.                                                |

## Sell Suspicious Stew
This trade offer gives a suspicious stew with a certain effect. Set with `"type": "datatrades:sell_suspicious_stew"`

| Entry      | Type          | Default | Description                                                                           |
|------------|---------------|---------|---------------------------------------------------------------------------------------|
| effect     | status_effect |         | The id of the specific status effect that will be applied to the stew.                |
| duration   | int           |         | How long the effect will last when consumed.                                          |
| experience | int           | 1       | The experience the villager will gain when the trade completes.                       |
| multiplier | float         | 0.05    | This controls the amount the price is influenced.                                     |
| level      | int           | 1       | The level of the villager that the trade will appear in. Must be a value between 1-5. |

## Process Item
Takes emeralds and an item in trade for another item. Set with `"type": "datatrades:process_item"`

| Entry                | Type                 | Default | Description                                                                           |
|----------------------|----------------------|---------|---------------------------------------------------------------------------------------|
| to_be_processed      | traded_item          |         | The item that will be traded in.                                                      |
| price                | int                  | 1       | The amount of emeralds the villager will need.                                        |
| processed            | item_stack           |         | The item stack that will be given to the player.                                      |
| max_uses             | int                  | 12      | The max amount of time the item is sold before the villager restocks.                 |
| experience           | int                  | 1       | The experience the villager will gain when the trade completes.                       |
| multiplier           | float                | 0.05    | This controls the amount the price is influenced.                                     |
| enchantment_provider | enchantment_provider | empty   | If this is present, the item will have enchantments based on the provider.            |
| level                | int                  | 1       | The level of the villager that the trade will appear in. Must be a value between 1-5. |

## Sell Enchanted Tool
Takes a tool and emeralds and enchants said tool. Set with `"type": "datatrades:sell_enchanted_tool"`

| Entry      | Type                 | Default | Description                                                                             |
|------------|----------------------|---------|-----------------------------------------------------------------------------------------|
| tool       | uncounted_item_stack |         | The tool that will be enchanted.                                                        |
| base_price | int                  | 1       | The starting price that will be used for the amount of emeralds the villager will need. |
| max_uses   | int                  | 12      | The max amount of time the item is sold before the villager restocks.                   |
| experience | int                  | 1       | The experience the villager will gain when the trade completes.                         |
| multiplier | float                | 0.05    | This controls the amount the price is influenced.                                       |
| level      | int                  | 1       | The level of the villager that the trade will appear in. Must be a value between 1-5.   |

## Type Aware Buy for One Emerald
Buys different items for an emerald based on the villager type (biome). Set with `"type": "datatrades:type_aware_for_one_emerald"`

| Entry         | Type                     | Default | Description                                                                           |
|---------------|--------------------------|---------|---------------------------------------------------------------------------------------|
| items_by_type | map<villager_type, item> |         | The items that will be traded based on the villager type (biome).                     |
| count         | int                      | 1       | The amount of the item that will be bought.                                           |
| max_uses      | int                      | 12      | The max amount of time the item is sold before the villager restocks.                 |
| experience    | int                      | 1       | The experience the villager will gain when the trade completes.                       |
| level         | int                      | 1       | The level of the villager that the trade will appear in. Must be a value between 1-5. |

## Sell Potion Holding Item
Gives an item that can hold potion effects in trade of emeralds and an item. Set with `"type": "datatrades:sell_potion_holding_item"`

| Entry        | Type  | Default | Description                                                                           |
|--------------|-------|---------|---------------------------------------------------------------------------------------|
| sell         | item  |         | The item that will hold the potion contents.                                          |
| sell_count   | int   | 1       | The amount of the item that will be sold.                                             |
| price        | int   | 1       | How many emeralds the villager will take.                                             |
| max_uses     | int   | 12      | The max amount of time the item is sold before the villager restocks.                 |
| experience   | int   | 1       | The experience the villager will gain when the trade completes.                       |
| second_buy   | item  |         | The additional item the villager will buy.                                            |
| second_count | int   | 1       | The amount of the second item.                                                        |
| multiplier   | float | 0.05    | This controls the amount the price is influenced.                                     |
| level        | int   | 1       | The level of the villager that the trade will appear in. Must be a value between 1-5. |

## Sell Map
The trade will give a map that leads to a structure. Set with `"type": "datatrades:sell_map"`

| Entry      | Type           | Default | Description                                                                           |
|------------|----------------|---------|---------------------------------------------------------------------------------------|
| price      | int            | 1       | How many emeralds the villager will take.                                             |
| structure  | structure      |         | The structure type that the map will point to.                                        |
| name_key   | string         |         | The translation key for the name of the map.                                          |
| decoration | map_decoration |         | This is the icon that will appear on the map showing where the structure is.          |
| max_uses   | int            | 12      | The max amount of time the item is sold before the villager restocks.                 |
| experience | int            | 1       | The experience the villager will gain when the trade completes.                       |
| level      | int            | 1       | The level of the villager that the trade will appear in. Must be a value between 1-5. |

## Sell Dyed Armor
Sells a piece of armor that is dyeable with 1-3 random dyes. Set with `"type": "datatrades:sell_dyed_armor"`

| Entry      | Type | Default | Description                                                                           |
|------------|------|---------|---------------------------------------------------------------------------------------|
| sell       | item |         | The piece of armor that will be sold.                                                 |
| price      | int  | 1       | How many emeralds the villager will take.                                             |
| max_uses   | int  | 12      | The max amount of time the item is sold before the villager restocks.                 |
| experience | int  | 1       | The experience the villager will gain when the trade completes.                       |
| level      | int  | 1       | The level of the villager that the trade will appear in. Must be a value between 1-5. |

## Empty
An empty factory. Does not return a TradeOffer on create. Set with `"type": "datatrades:empty"`

| Entry | Type | Default | Description                                                                           |
|-------|------|---------|---------------------------------------------------------------------------------------|
| level | int  | 1       | The level of the villager that the trade will appear in. Must be a value between 1-5. |

## Typed Wrapper
This allows for trade offers to be chosen based off of the villager type (biome). Set with `"type": "datatrades:typed_wrapper"`

| Entry                         | Type                            | Default | Description                                                                           |
|-------------------------------|---------------------------------|---------|---------------------------------------------------------------------------------------|
| trade_offers_by_villager_type | map<villager_type, trade_offer> |         | The trade offers that will be used based on the villager type (biome).                |
| level                         | int                             | 1       | The level of the villager that the trade will appear in. Must be a value between 1-5. |