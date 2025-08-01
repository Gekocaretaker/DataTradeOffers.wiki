Profession managers are what put the trades into the villager's inventory. These can enable or disable the built-in trades, add in new trades, and can remove custom trades from other profession managers. These files are held in the "_data/\<namespace\>/datatrades/professions/_" folder as json files.

| Entry              | Type                | Default | Description                                                     |
|--------------------|---------------------|---------|-----------------------------------------------------------------|
| profession         | villager_profession |         | The profession this manager will modify.                        |
| allow              | list<trade_offer>   | empty   | Trade Offers in this list will be added to the trade pools.     |
| deny               | list<trade_offer>   | empty   | Trade Offers in this list will be removed from the trade pools. |
| use_builtin_trades | boolean             |         | If this is set to false, the built-in trades will be disabled.  |