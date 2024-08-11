# Summary
This Wiki page serves the purpose of describing how items are created in the mod. This is just a reference document so we don't have to go searching through videos when we don't remember how something works.

When in doubt: External Dependencies -> Gradle: net.minecraft:client:extra:1.20.6 -> Find similar file

## Creating New Things

### Adding to the Creative Tab
When an item, block, tool, etc. is created, make sure to add it to the ModCreativeModeTabs Class, otherwise it will not appear in one of the creative filter tabs. Follow the same pattern as the other items added. Refer to comments with any formatting questions.
```
pOutput.accept(ModItems.UNIQUE_IDENTIFIER.get());
pOutput.accept(ModBlocks.UNIQUE_IDENTIFIER.get());
```
UNIQUE_IDENTIFIER refers to the name of the item method as defined in the ModItems or ModBlocks Class.

### Adding to the lang File
All items and blocks must be referenced in the en_us.json file or they will not be named appropriately in game. Follow the example below:
```
"item.projectmistborn.item_name": "{Name to appear in game}"
```
"item_name" referrs to the name defined in the ModItems or ModBlocks Class method relating to that item.

### Creating Items
Items must first have a method defined for them with a unique identifier in the ModItems Class.

```
public static final RegistryObject<Item> UNIQUE_IDENTIFIER = ITEMS.register("item_name", () -> new Item(new Item.Properties()));
```

1. UNIQUE_IDENTIFIER will be the method name that is referenced in Classes as ModItems objects.
2. "item_name" is a string that will be used to reference the item in JSON files.

Items need a number of different files. It is advised to copy a similar file and change the fields to match the item being referenced. Items require the following files in the following directories:

1. A .json file named "item_name" in src/main/resources/assets/project_mistborn/models/item/.
2. A .png file named "item_name" in ../../../../../textures/item.
3. A .json file for the recipe (if applicable) in ../../../data/project_mistborn/recipes/. The name for this file may vary depending on what is being crafted (e.g. steel_block_from_steel_ingot.json or steel_pickaxe.json).

### Creating Blocks
Blocks must first have a method defined for them with a unique identifier in the ModBlocks Class.
```
public static final RegistryObject<Block> UNIQUE_IDENTIFIER = registerBlock("block_name", () -> new Block(BlockBehaviour.Properties.ofFullCopy(Blocks.{Block to Copy})));
```
Blocks that would drop experience, such as gemstone ores, need a method that uses DropExperienceBlock instead of Block when instantiated. 
```
... = new DropExperienceBlock(UniformInt.of(MinXPInclusive, MaxXPInclusive), BlockBehaviour(...));
```
1. UNIQUE_IDENTIFIER will be the method name that is referenced in Classes as ModBlocks objects.
2. "block_name" is a string that will be used to reference the item in JSON files.

**NOTE:**_The code snippets above are not complete for block objects. You should instead copy an exiting method that exists in the ModBlocks Class already._

Blocks need a number of different files. It is advised to copy a similar file and change the fields to match the block being referenced. Blockss require the following files in the following directories:

1. A .json file named "block_name" in src/main/resources/assets/project_mistborn/models/block/.
2. A .json file named "block_name" in src/main/resources/assets/project_mistborn/bockstates.
3. A .png file named "block_name" in src/main/resources/assets/project_mistborn/textures/block.
4. A .json file for the recipe (if applicable) in src/main/resources/data/project_mistborn/recipes/. The name for this file may vary depending on what is being crafted (e.g. steel_block_from_steel_ingot.json or steel_pickaxe.json).
5. A .json file named "block_name" in src/main/resources/data/project_mistborn/loot_tables/blocks/.

Blocks will need to be added to tool files which can be found in:
1. src/main/resources/data/minecraft/tags/blocks/ (Required Tool Level Stone-Diamond)
2. src/main/resources/data/forge/tags/blocks/ (Required Tool Level Netherite)
3. src/main/resources/data/minecraft/tags/blocks/mineable (Required Tools)
