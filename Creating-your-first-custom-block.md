Creating a custom block is a simple process. You must first create the main class of the block and then register it. You should make sure that you only ever create and register one instance of your custom block. 

## Creating the main block class
Start by creating a new class that extends the `CustomBlock` class of the API. The `CustomBlock` constructor needs a `BlockSettings` instance, a default instance for custom model data that is used when something went wrong while working with custom block states, and an ItemStack that is used to place the block, i.e. the object that contains all the information about the block's properties. To create the `BlockSettings` instance, the API provides a `BlockSettingsBuilder` class. The API also provides an `ItemBuilder` class to create items with a builder pattern. It is strongly recommended to use an actual item for the place stack instead of a block. 

```java
public class ExampleBlock extends CustomBlock {

    public ExampleBlock(BlockSettings settings) {
        super(settings, 1, new ItemBuilder(Material.IRON_NUGGET).setCustomModelData(1).setDisplayName("§6Example Block").build());
    }
}
```

## Registering your Block
Blocks should be registered in the onEnable method of the main class of your plugin. If you register them at any other time, it may cause errors. 
You can register blocks by using the `register` method of the `CustomBlocksApi` class. You should also ensure that only one instance of the block is created and stored at any given time. When registering, you must also specify a `NamespacedKey`. This key is used to identify the block and should be unique for each block. When creating the block instance you now have to provide the `BlockSettings` that define the block. For a more in depth look on the properties you can set have a look at the [BlockSettings](https://github.com/CansteinBerlin/CustomBlocksApi/wiki/BlockSettings) page. 
```java
public final class CustomBlocksExample extends JavaPlugin {

    public static final ExampleBlock EXAMPLE_BLOCK; // Create an immutable instance of the new block

    static {
        //Here, an example block is created that has a stone block as its base block. The custom model is displayed with a stick and is named "Example Block".
        EXAMPLE_BLOCK = new ExampleBlock(BlockSettingsBuilder.empty()
                .baseBlock(Material.STONE)
                .displayMaterial(Material.STICK)
                .customName("Example Block")
                .build());
    }

    @Override
    public void onEnable() {
        // This registers the previously create block under the namespace "cbe:example_block"
        CustomBlocksApi.getInstance().register(new NamespacedKey("cbe", "example_block"), EXAMPLE_BLOCK);
    }
}
```

## Visuals
Every block needs some visuals. To add visuals to your block create a resource pack and add a custom model that overrides the Stick model with CustomModelData 1. For a more in depth tutorial go to the [Creating the resourcepack](https://github.com/CansteinBerlin/CustomBlocksApi/wiki/Creating-the-Resourcepack) page
