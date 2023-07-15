Every single block created with this plugin in represented by a singular `CustomBlock` instance. This makes it impossible to change a specific block's state by simply changing the `CustomBlock` instance's state, as every other block of that type will be affected! But, what if you _do_ want to give a singular block state, so it can change based on some condition?

This is what `CustomBlockStates` are for. Say we wanted a block that can be charged. 

First we define the boolean property of the block - whether or not it is turned. In fact, you can also use existing properties defined in vanilla, which can be found in `Properties`. If you intend to define other types of properties you may use `IntProperty`, `BooleanProperty` or `EnumProperty`

```java
public class ExampleBlock extends CustomBlock {

    public static BooleanProperty CHARGED = new BooleanProperty("charged");
}
```

Then we need to register the properties of the block overriding `appendProperties`, and then add the `CHARGED` property. 
```java
public class ExampleBlock extends CustomBlock {
    [...]
    @Override
    public void appendProperties(PropertyListBuilder propertyListBuilder) {
        propertyListBuilder.add(CHARGED);
    }
}
```

Then we need to set the default state of our property in the block constructor (To set multiple properties, chain `with()` calls).
```java
public class ExampleBlock extends CustomBlock {
    [...]
    public ExampleBlock(BlockSettings settings) {
        super(settings, 1, new ItemBuilder(Material.IRON_NUGGET).setCustomModelData(1).setDisplayName("§6Example Block").build());
        setDefaultState(getDefaultState().with(CHARGED, false));
    }
}

```

Now we need to charge the block, through the `onUse` method, with invoking the `state.with()` and `state.update()` method inside of it
```java
public class ExampleBlock extends CustomBlock {
    [...]
    @Override
    public ActionResult onUse(CustomBlockState state, World world, Location location, Player player, EquipmentSlot hand) {
        state.with(CHARGED, true); // Modify the state
        state.update(); // Update Textures and save to entity

        return ActionResult.SUCCESS;
    }
}
```

And finally, to use the `CHARGED` property, we call `onSteppedOn` with `state.get(CHARGED)` inside of it. When registering the block we have to assure the SteppedOn Event if enabled!
```java
public class ExampleBlock extends CustomBlock {
    [...]
    @Override
    public void onSteppedOn(CustomBlockState state, World world, Location location, Entity entity) {
        if(state.get(CHARGED)){
            //Summon Lightning Bolt
            world.strikeLightning(location);
            
            state.with(CHARGED, false);
            state.update();
        }
    }
}
```

