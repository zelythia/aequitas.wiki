Aequtias calculates most item essence values via their crafting recipes, so only the core items need to have specific values assigned. 

Aequitas tries to natively support many third party mods. If you'd like your mod to be supported either include the files listed below inside your own mod or create a Pull request.\
Modpack developers can add custom values by including the files via a data pack.

The files need to be located inside: _**/resources/data/aequitas/essence/**_. The custom values will only be used if the mod with the id _(listed below as you_mod_id)_ is loaded.\
When adding custom data you should always prefer adding custom recipes that depend on vanilla items rather than adding custom values. E.g. instead of adding a custom value for a _Ruby_, you should add a custom recipe for _1 Diamond = 1 Ruby_. This makes it easier for mod developers to change item value and keep the game balanced.

For an examples see: [aequitas](https://github.com/zelythia/aequitas/tree/1.20.1/src/main/resources/data/aequitas/essence)

### Custom Item Values:
Custom item files also support item tags and are loaded by their priority (0 being the lowest). _[So if you want to override item values by other mods use a high value]_\
Inside the values entry, the first value for an item will be chosen and it won't be overridden. So you should first declare custom values for items and then for tags.\
To disable essence calculation for an item set to: -1

_**values.json**_:
```
{
  "your_mod_id": {
    "priority": 0
    "values": {
      "mod_id:item_id": value,
      "another_mod:another_item": value,
      "mod_id:disabled_item": -1

      "#mod_id:tag_id": value
    }
  },
  ...
}
```

### Custom Recipes:
Addind custom crafting recipes only used for essence value calculation by Aequitas

_**recipes.json**_:
```
{
  "your_mod_id": {
    "mod_id:item_id": {
      "count": 1
      "ingredients": {
        "mod_id:item_id": count,
        ...
      }
    },
    ...
  },
  ...
}
```
### Custom Crafting Cost
Add a cost to a recipe type. If you don't want a recipe type to be used by the essence value calculation use: **-1**

_**crafting_cost.json**_:
```
{
  "your_mod_id": {
    "recipe_type": cost,
    "disabled": -1
    ...
  },
  ...
}
```

### Custom Essence Bowl Loot
You can add [Entries](https://minecraft.wiki/w/Loot_table#Entry) to the default loot pool of the Collection Bowl loot tables for each biome and dimension.\
Note: When adding tag entries, they should always be expanded

_**collection_bowl.json**_:
```
{
  "your_mod_id": {
    "gameplay/loottable_id": [
      {
        "type": "minecraft:item"
        "name": "mod_id:item_id"
        "weight": weight
      },
      ...
    ],
    ...
  },
  ...
}
```
