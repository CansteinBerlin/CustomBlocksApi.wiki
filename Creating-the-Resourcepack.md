Without a resource pack, only the base object you defined in your code will appear in the world. To fix this, you need to create/modify these files to give your block visuals. 
 * The reference to the model in the base model file.
 * A block/item model file
 * A texture

### Texture pack setup
These files should be located here in your texturepack:
```
assets/minecraft/models/item/<baseItem>.json
assets/tutorial/models/block/example_block.json
assets/tutorial/textures/block/example_block.png
```

### The baseItem json
The base model file maps the customModelData used in the code to the specific models that will be displayed in the game. In this example, the stick is defined as the display item, so we need to replace the `stick.json` file. This will assign the example_block model located in the folder mentioned above to the stick item's customModelData 1.\
**If your place item is different from your display item, you need to do this step for the json file of that item as well**.
```json
{
    "parent": "item/handheld",
    "textures": {
      "layer0": "item/stick"
    },
    "overrides": [
      {"predicate": { "custom_model_data": 1 }, "model": "tutorial:block/example_block"}      
    ]
  }
```

### The example_block.json
This file defines the shape and texture of your block. This file can also be created using third-party tools such as [Blockbench](https://www.blockbench.net).
For this tutorial, we want to create a simple block. Because of that model has `block/cube_all` as its parent, which applies the `all` texture to *all* sides of the block. To avoid Z-fighting with the base block, it is recommended to change the scale of the head display to about 1.01.
```json
{
  "parent": "block/cube_all",
  "textures": {
    "all": "tutorial:block/test_block"
  },
  "display":{
    "head":{
      "scale": [
        1.01,
        1.01,
        1.01
      ]
    }
  }
}
```

After those steps your block should have visuals. Congrats :)