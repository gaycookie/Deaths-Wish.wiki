Here you will read and find examples on how to customize the recipes of the items in Death's Wish.  
I will try to list every item/recipe ID here so you can easy pick them from here and start customizing.  

## Recipe & Item ID's
This list can be outdated, if that is the case feel free to ask me to update it.  

| Recipe ID | Namespace | Item ID |
| --------- | --------- | ------- |
| potion_of_demise_recipe | deaths_wish | potion_of_demise |
| totem_of_dying_recipe | deaths_wish | totem_of_dying |
| scroll_of_demise_recipe | deaths_wish | scroll_of_demise |

*As of version 1.1.0*

## Overwrite using Datapacks
All the recipes can be overwritten using Minecraft's data pack system.  
> Data packs can be used to add or modify functions, loot tables, world structures, advancements, recipes, tags, dimensions and predicates.

**If you never done this before, I highly recommend you to visit [this](https://minecraft.gamepedia.com/Tutorials/Creating_a_data_pack) page before you continue.**  

***

#### Change a crafting recipe
```json
{
  "type": "minecraft:crafting_shaped",
  "pattern": [ "TTT", "#X#", "#R#" ],
  "key": {
    "R": {
      "item": "minecraft:redstone"
    },
    "#": {
      "item": "minecraft:cobblestone"
    },
    "T": {
      "tag": "minecraft:planks"
    },
    "X": {
      "item": "minecraft:iron_ingot"
    }
  },
  "result": {
    "item": "deaths_wish:potion_of_demise",
    "count": 1
  }
}
```
*This changes the recipe for **Potions of Demise***

#### Disable a recipe
```json
{
  "type": "minecraft:crafting_shaped",
  "pattern": [ "###", "#T#", "###" ],
  "key": {
    "#": {
      "item": "minecraft:fermented_spider_eye"
    },
    "T": {
      "tag": "minecraft:totem_of_undying"
    }
  },
  "result": {}
}
```
*This disables the recipe outcome for **Totem of Dying***

## Data pack example
A full and ready to use example can be downloaded from [Deaths-Wish-Datapack-Example](https://github.com/gaycookie/Deaths-Wish-Datapack-Example)  
In this repository I have placed the two examples from this page.  

Feel free to give it your own swirl and go nuts.  
It's all up to you how you use it.

***

**More information and examples will follow as soon as possible!**