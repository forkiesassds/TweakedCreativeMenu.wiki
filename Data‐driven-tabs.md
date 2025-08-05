Data-driven tabs are added in datapacks. They can add new items to existing tabs, replace their contents or remove them. In addition new tabs can be added.

# Data-driven tab structure
Data-driven tabs are to be put within `data/[namespace]/itemgroups`, and contain the following structure:

|Field      |Optional|Type                       |Usage                                                            |
|-----------|--------|---------------------------|-----------------------------------------------------------------|
|`id`       |`false` |Namespaced identifier      |The ID of the tab to target (example: `minecraft:colored_blocks`)|
|`name`     |`true`  |Translation key (or String)|The name of the tab to be displayed when hovered over            |
|`icon`     |`true`  |Item stack                 |The icon for the tab to be used                                  |
|`replace`  |`true`  |Boolean                    |Whether or not should the tab contents be replaced               |
|`insertion`|`true`  |Insertion object           |Dictates where should the item group be inserted                 |
|`entries`  |`true`  |Entry list                 |List of entries that should be added to the tab                  |

## Insertion object
The insertion object contains 2 fields, and they are as follows:
|Field   |Type                      |Usage                                                      |
|--------|--------------------------|-----------------------------------------------------------|
|`order` |Enum (`before` or `after`)|Where should the item group be inserted based on the target|
|`target`|Namespaced identifier     |The item group to anchor to                                |

# Entry types
There are 3 types of entry that can be added to the entry list.

## Item stack
An item stack entry is as simple as it is, the entry is an item stack. It's structure follows the standard item stack data structure.

## Tag
A tag entry consists of one field, that being a key of `tag` and the value being any valid tag value (example `#minecraft:wool`)

## Loot table
A loot table entry has two fields, and is used to add contents of loot tables into a tab.

Data structure:
|Field       |Type                         |Usage                                                 |
|------------|-----------------------------|------------------------------------------------------|
|`loot_table`|Resource key to a loot table |The loot table to generate upon providing tab contents|
|`seed`      |Long value (signed 64bit int)|The fixed seed to use when generating the loot table  |

# Examples
## Using various types of entries
```json
{
  "id": "tweaked_creative_menu:custom_tab",
  "name": "itemGroup.coloredBlocks",
  "icon": {
    "id": "minecraft:compass",
    "count": 1
  },
  "replace": false,
  "entries": [
    {
      "tag": "#minecraft:piglin_loved"
    },
    {
      "id": "minecraft:redstone",
      "count": 1,
      "components": {
        "custom_name": "{\"text\": \"Enchanted Redstone\"}",
        "enchantments": {
          "sharpness": 5,
          "mending": 1
        }
      }
    },
    {
      "loot_table": "minecraft:chests/ancient_city",
      "seed": 1234
    }
  ]
}
```
## Removing a tab from the list
```json
{
  "id": "minecraft:spawn_eggs",
  "replace": true,
  "entries": []
}
```
## Replacing a tab's contents, icon and name
```json
{
  "id": "minecraft:natural_blocks",
  "name": "Tweaked!",
  "icon": {
    "id": "minecraft:carrot",
    "count": 1
  },
  "replace": true,
  "entries": [
    {
      "id": "minecraft:potato",
      "count": 1
    }
  ]
}
```

## Moving a tab elsewhere
```json
{
  "id": "minecraft:natural_blocks",
  "replace": false,
  "insertion": {
    "order": "before",
    "target": "minecraft:combat"
  }
}
```

