# Summary
This Wiki page serves the purpose of describing how items are created in the mod. This is just a reference document so we don't have to go searching through videos when we don't remember how something works.

When in doubt: External Dependencies -> Gradle: net.minecraft:client:extra:1.20.6 -> Find similar file

## Creating New Things

### Adding to the Creative Tab
***
When an item, block, tool, etc. is created, make sure to add it to the ModCreativeModeTabs Class, otherwise it will not appear in one of the creative filter tabs. Follow the same pattern as the other items added. Refer to comments with any formatting questions.
```
pOutput.accept(ModItems.UNIQUE_IDENTIFIER.get());
pOutput.accept(ModBlocks.UNIQUE_IDENTIFIER.get());
```
UNIQUE_IDENTIFIER refers to the name of the item method as defined in the ModItems or ModBlocks Class.

### Adding to the lang File
***
All items and blocks must be referenced in the en_us.json file or they will not be named appropriately in game. Follow the example below:
```
"item.projectmistborn.item_name": "{Name to appear in game}"
```
"item_name" referrs to the name defined in the ModItems or ModBlocks Class method relating to that item.

### Creating Items
***
Items must first have a method defined for them with a unique identifier in the ModItems Class.

```
public static final RegistryObject<Item> UNIQUE_IDENTIFIER = ITEMS.register("item_name", () -> new Item(new Item.Properties()));
```

1. UNIQUE_IDENTIFIER will be the method name that is referenced in Classes as ModItems objects.
2. "item_name" is a string that will be used to reference the item in JSON files.

Data Generation will handle creating the .json files required for each item added to the mod. See "Data Generation" section.

### Creating Blocks
***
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

**NOTE:** _The code snippets above are not complete for block objects. You should instead copy an exiting method that exists in the ModBlocks Class already._

Data Generation will handle creating the .json files required for each item added to the mod. See "Data Generation" section.

## Data Generation
.json files are generated using Data Generation Classes found in the src/main/java/net/stratosphere/projectmistborn/datagen package. This package contains:

1. DataGenerators (runs the runData Gradle function)
2. ModBlockStatesProvider
3. ModBlockTagGenerator
4. ModItemModelProvider
5. ModItemTagGenerator
6. ModLootTableProvider
7. ModRcipeProvider
8. ModBlockLootTables found in the ../loot package

To generate .json files for new items, **run the runData Gradle function after adding the items to the necessary Classes, otherwise they will not appear.** Running runData will regenerate all .json files for all items and may take an extended amount of time to complete the more items there are. This will also clutter your github stage with a bunch of "new" .json files each time you run it.

Generated .json files can be found in the src/generated directory.

**NOTE:** _Data Generation does not affect the lang file or .png files. Both will need to be edited manually but will be linked automatically to the items once the .json files are generated._

### ModBlockStatesProvider Class
***
The ModBlockStatesProvider includes a method that generates .json files for blockstates and blockmodels. To add a new block, simply add another line under the proper comment section:
```
blockWithItem(ModBlocks.UNIQUE_IDENTIFIER);
```
The blockWithItem method will generate a block where all sides will be the same texture. If this is not what you want, you will have to add and call another method to generate the block. You can find example methods by middle-mouse clicking on the "BlockStateProvider" extension in the Class declaration

### ModBlockTagGenerator Class
***
The ModBlockTagGenerator adds blocks and items to the applicable "tag" .json file. This will most commonly be used for adding blocks to the proper mining and tool tier.

If a tag does not exist in the class already, simply add it by declaring:
```
this.tag(BlockTags.TAG_IDENTIFIER);
```

A new block can be added to a tag by adding a parameter to the .add() method of each tag. Example:
```
this.tag(BlockTags.NEEDS_STONE_TOOL).add(ModBlocks.UNIQUE_IDENTIFIER.get(), ModBlocks.UNIQUE_IDENTIFIER.get(), ...);
```

### ModItemModelProvider Class
***
The ModItemModelProvider creates .json files in the ../models/item directory. All items that are _not blocks_ must be added to this file by calling the simpleItem method included.
```
simpleItem(ModItems.UNIQUE_IDENTIFIER);
```

### ModItemTagGenerator Class
***
The ModItemTagGenerator functions similar to the ModBlockTagGenerator Class, in that it assigns items to tags. This is currently not in use but likely will be in the future.

### ModLootTableProvider + ModBlockLootTables Classes
***
The ModLootTableProvider returns a new Loot Table by creating a new ModBlockLootTables object.

The ModBlockLootTables Class creates the loot table .json file for the added item. This Class uses pre-defined and custom methods to generate drop tables.

Blocks that drop themselves should be declared using the dropSelf() method as follows:
```
this.dropsSelf(ModBlocks.UNIQUE_IDENTIFIER.get());
```
Each item must be added to its own unique line.

Ores will need to call a different method. Currently, the class contains the createCopperLikeOreDrops() method that will generate ore block loot tables:
```
this.add(ModBlocks.UNIQUE_IDENTIFIER.get(), block -> createCopperLikeOreDrops(ModBlocks.UNIQUE_IDENTIFIER.get(), ModItems.UNIQUE_IDENTIFIER.get()));
```
The ModBlocks objects should be the block that is being broken, where the ModItems object should be the item that is dropped when the block is broken.

Blocks that require more unique item drops will likely involve the creation of new methods. You can find example methods by middle-mouse clicking on the BlockLootSubProvider extension in the class declaration.

### ModRecipeProvider Class
***
The ModRecipeProvider generates .json files for item recipes. This is by far the biggest and most cluttered class as crafting recipes vary wildly.

#### Smelting Recipes
Currently, the Class contains 2 custom methods named oreSmelting and oreBlasting, which utilize the oreCooking method to generate Furnace and Blast Furnace recipes. To create a new smelting recipe, there are a few steps:

1. Create a List above the ModRecipeProvider method and super. This list will contain all items that, when smelted, will yield the same result. For example, smelting Raw Iron and Iron Ore both yield an iron ingot, so both items would be included in the list.
```
private static final List<ItemLike> LIST_NAME = List.of(ModItems.UNIQUE_IDENTIFIER.get(), ModBlocks.UNIQUE_IDENTIFIER.get(), ...)
```
2. Call the oreSmelting and/or oreBlasting methods to create the recipe .json.
    1. LIST_NAME refers to the list you created in Step 1.
    2. ModItems.UNIQUE_IDENTIFIER refers to the item you want the smelting recipe to output (e.g. Items.IRON if you are smelting Raw Iron or Iron Ore).
    3. recipe_book_group refers to what group the item will appear in in the recipe book (e.g. "stone" for all stone items).
```
oreSmelting(recipeOutput, LIST_NAME, RecipeCategory.MISC, ModItems.UNIQUE_IDENTIFIER, 0.25f, 200, recipe_book_group)
oreBlasting(recipeOutput, LIST_NAME, RecipeCategory.MISC, ModItems.UNIQUE_IDENTIFIER, 0.25f, 100, recipe_book_group)
```

#### Shaped and Shapeless Recipes
The Class also handles the creation of Shaped and Shapeless recipes utilizing the Shaped and ShapelessRecipeBuilder methods provided by Minecraft.

Shapeless recipes are much simpler and can be declared as follows:
```
ShapelessRecipeBuilder.shapeless(RecipeCategory.MISC, [ModBlock or ModItems].UNIQUE_IDENTIFIER.get(), num_items_received)
    .requires([ModBlock or ModItem].UNIQUE_IDENTIFIER.get())
    .unlockedBy(getHasName([ModBlock or ModItem].UNIQUE_IDENTIFIER.get()), has([ModBlock or ModItem].UNIQUE_IDENTIFIER.get()))
    .save(recipeOutput);
```
1. Anywhere that says [ModBlock or ModItems] will be replaced with either value depending on if an item or block is required for the recipe.
2. The block or item declared in the .shapeless method is the item that will be recieved when the recipe is completed. (e.g. A block yields 9 ingots)
3. The num_items_received value should be an integer that represents the number of items yielded by the crafting recipe.
4. The block or item declared in the .requires method is the item that needs to be put in the crafting recipe to receive the desired output.
5. the .unlockedBy method declares what block or item is required to unlock the recipe in the recipe book (e.g. aquiring an Iron Ingot is required to craft an Iron Block).
    1. Additionally, the has() method parameter simply defines what is required for the crafting recipe (e.g. an Iron Block is required to yield 9 Iron Ingots).
6. The .save() method is required to take in recipeOutput.
    1. The .save() method can additionally take in a string literal parameter to uniquely identify crafting recipes that yield the same item. Failure to uniquely identify recipes this way will result in a "Duplicate Recipe" error when running the runData Gradle function.
    ```
    .save(recipeOutput, "project_mistborn:steel_from_block");
    ```

Shaped Recipes are declared similar to shapeless recipes, except they utilize the ShapedRecipeBuilder instead and require unique method calls to identify the crafting pattern.
```
ShapedRecipeBuilder.shaped(RecipeCategory.MISC, [ModBlock or ModItems].UNIQUE_IDENTIFIER.get())
    .pattern("***")
    .pattern("***")
    .pattern("***")
    .define('*', [ModBlock or ModItem].UNIQUE_IDENTIFIER.get())
    ...
```
1. The pattern methods intake 3-character string literals that define each row of the crafting grid (e.g. the top .pattern method defines the top row, etc.)
2. The define method translates the symbols used in the pattern method into items or blocks required in the recipe.
    1. '*' could be any symbol or character (e.g. ['$' , '#' , 'S']). Each unique symbol or character can be linked to a unique block or item required for the recipe by adding more define methods.
3. The .unlockedBy and .save methods as used in the Shapeless recipe example are also required for Shaped recipes. Their utilization is the same.

#### Other Recipes
This Class currently does not contain methods for other kinds of crafting recipes. Unique methods for crafting recipes can be added at any time.