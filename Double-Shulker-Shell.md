# Le doublage des carapaces de Shulker
## Présentation
Lorsqu'un **Shulker** est tué, sa `loot_table` est déclenchée **2 fois**, de manière **indépendante**. Cela signifie que vous aurez **en moyenne** 2 fois plus de carapaces de Shulker qu'avant, et **non 2 carapaces par Shulker** au lieu d'une seule.

## La `loot_table`
Pour ceux qui voudraient **savoir avec précision** ce qui est modifié, voici la **nouvelle `loot_table`** du Shulker *(accessible également [ici](https://github.com/indyteo/EvolzPackV3/blob/master/data/minecraft/loot_tables/entities/shulker.json "Voir la loot table du Shulker"))* :
```json
{
  "type": "minecraft:entity",
  "pools": [
    {
      "rolls": 1,
      "entries": [
        {
          "type": "minecraft:item",
          "name": "minecraft:shulker_shell"
        }
      ],
      "conditions": [
        {
          "condition": "minecraft:random_chance_with_looting",
          "chance": 0.5,
          "looting_multiplier": 0.0625
        }
      ]
    },
    {
      "rolls": 1,
      "entries": [
        {
          "type": "minecraft:item",
          "name": "minecraft:shulker_shell"
        }
      ],
      "conditions": [
        {
          "condition": "minecraft:random_chance_with_looting",
          "chance": 0.5,
          "looting_multiplier": 0.0625
        }
      ]
    }
  ]
}
```
