Suppose you want to create a computer block. The block should be able to be turned on and off and when the block is turned on, it should display a blinking cursor. This can be done using [Ticked Blocks](https://github.com/CansteinBerlin/CustomBlocksApi/wiki/Ticked-Blocks) but it would be relatively complicated to do on your own. That is the reason why `SimpleAnimatedBlock`'s exist

## Creating the block. 
Normally, when you create the block class, you set the "CustomBlock" class as the parent class. Since we want to create an animated block, we now have to set the "SimpleAnimatedBlock" class as the parent.

```java
public class ComputerBlock extends SimpleAnimatedBlock {
}
```  

As it should be possible to turn the block on or of we also have to define a block property
```java
public class ComputerBlock extends SimpleAnimatedBlock {

    private static BooleanProperty ENABLED;

    static {
        ENABLED = Properties.ENABLED;
    }
}
```

When creating the constructor, we now need to pass different arguments than before. The first argument is the `BlockSettings` object that describes the block. This is followed by the place ItemStack. Then we have to pass the delay between two consecutive frames and finally the customModelData's of the frames.
```java
public class ComputerBlock extends SimpleAnimatedBlock {
    [...]
    public ComputerBlock(BlockSettings settings) {// Every ten ticks the model should change and the models to use are 1, 2 (looping)
        super(settings, new ItemBuilder(Material.DIAMOND).setCustomModelData(6).setDisplayName("§r§6" + settings.getName()).build(), 10, 1, 2); 
        setDefaultState(getDefaultState().with(ENABLED, false)); //The block is not enabled by default
    }

    //Register the blockproperty
    @Override
    public void appendProperties(PropertyListBuilder propertyListBuilder) {
        propertyListBuilder.add(ENABLED);
    }
}
```

Now the block should be able to be turned on using redstone
```java
public class ComputerBlock extends SimpleAnimatedBlock {
    [...]
    @Override
    public void onNeighborUpdate(CustomBlockState state, World world, Location location, CustomBlock block, Location fromPos) {
        state.with(ENABLED, location.getBlock().getBlockPower() > 0);
        state.update();
    }
}
```

At last the frams should only be playes when the block is enabled. For that we Override the `shouldPlayFrames(Tickstate)` method of the `SimpleAnimatedBlock` class

```java
public class ComputerBlock extends SimpleAnimatedBlock {
    [...]
    @Override
    protected boolean shouldPlayFrames(TickState state) {
        return state.getCustomBlockState().get(ENABLED);
    }
}
```


