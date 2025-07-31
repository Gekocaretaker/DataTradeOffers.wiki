# Mod Support
If you would like to add your own TradeOfferFactory (or multiple), this guide will help.

## Setup
First follow the [Modrinth Maven](https://support.modrinth.com/en/articles/8801191-modrinth-maven) article, use modImplementation for this mod, and add the DataTradeOffers version to your gradle.properties. Once this is done, you can set up the file structure however you want. Depending on this, you should put a required, recommended, or no dependency in your fabric.mod.json.

### TradeOfferFactory
You now will need a class or record that implements TradeOfferFactory. **Make sure this is not TradeOffers.Factory!** Records work better, since you won't have to manually implement the level() method. Make a MapCodec for your new class, this will be used later. The create(Entity, Random) method works like the TradeOffers.Factory create(Entity, Random) method, and can be implemented the same way. 

The last thing that needs implementing is the getType() method. This will return a TradeOfferFactoryType, which can be obtained by having a method like this in a registry class:

    private static <T extends TradeOfferFactory> TradeOfferFactoryType<T> register(String id, TradeOfferFactoryType<T> factoryType) {
        return Registry.register(ModRegistries.TRADE_OFFER_FACTORY_TYPE, Identifier.of(MOD_ID, id), factoryType);
    }

And calling it with this:

    public static final TradeOfferFactoryType<YourFactoryClass> NAME = register("type_name", new TradeOfferFactoryType<>(YourFactoryClass.CODEC);

Then make the getType() method return this. It will be used in the trade_offers file through the 'type' field, referring to the id made in the register method. The codec will be what is used in the file, this works like recipes.