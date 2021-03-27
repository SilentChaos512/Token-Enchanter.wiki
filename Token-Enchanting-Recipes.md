Token enchanting recipes are processed by the Token Enchanter block. Much like other types of recipes, they have ingredients and a result, but also a level cost. The ingredients are also divided into two sets, the token and the others.

There are also a couple of extra properties that can be applied to the result. This includes the enchantments given to enchanted tokens and the stored XP in certain items like XP bread.

**You can add new token enchanting recipes with a [data pack](https://minecraft.fandom.com/wiki/Data_Pack).**

## JSON Format

- `type` (string) - Recipe type, `tokenenchanter:token_enchanting`
- `level_cost` (int) - The number of levels to drain from the XP crystal
- `ingredients` (object)
  - `token` (object) - The token ingredient. Functions like ingredients in normal crafting recipes. This will typically be either a `tag` or an `item`. It can be anything, not just a gold/silver token. Only one token will be consumed per crafting operation.
  - `others` (array) - List of other ingredients, including a `count` property in addition to whatever the JSON object would normally contain.
    - (object) - Ingredient (`tag`, `item`, etc.)
      - `count` (int) - The number of the ingredient to consume per crafting operation.
- `result` (object)
  - `item` (string) - The ID of the item creating by the crafting operation.
  - `enchantments` (array, optional) - List of enchantments to add (enchanted tokens only)
    - (object)
      - `name` (string) - The enchantment ID
      - `level` (int) - The enchantment level
  - `infuse_levels` (int, optional) - The number of levels to give the resulting item. This works only for items with the XP-storing capability added by Token Enchanter, such as XP bread and XP crystals.

## Examples

### Enchanted Token

A typical enchanted token recipe looks like this. The built-in files can be found [here](https://github.com/SilentChaos512/Token-Enchanter/tree/1.16.x/src/generated/resources/data/tokenenchanter/recipes/enchanted_token) if you need further examples.

```json
{
  "type": "tokenenchanter:token_enchanting",
  "level_cost": 2,
  "ingredients": {
    "token": {
      "tag": "tokenenchanter:tokens/gold"
    },
    "others": [
      {
        "tag": "forge:storage_blocks/lapis",
        "count": 1
      },
      {
        "item": "minecraft:cod",
        "count": 5
      }
    ]
  },
  "result": {
    "item": "tokenenchanter:enchanted_token",
    "enchantments": [
      {
        "name": "minecraft:aqua_affinity",
        "level": 1
      }
    ]
  }
}
```

### XP Infusing

This is an example of infusing an XP-storing item with levels. This works only on items that have the XP storage capability, such as XP bread and XP crystals.

The number of infused levels does not need to match the level cost. It can be more or less, although less probably makes the most sense so player's cannot get free XP from some recipes.

```json
{
  "type": "tokenenchanter:token_enchanting",
  "level_cost": 10,
  "ingredients": {
    "token": {
      "item": "minecraft:bread"
    },
    "others": [
      {
        "item": "minecraft:honey_bottle",
        "count": 1
      }
    ]
  },
  "result": {
    "item": "tokenenchanter:xp_bread",
    "infuse_levels": 8
  }
}
```