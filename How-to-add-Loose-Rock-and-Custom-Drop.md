In 2.0 version, Drop The Rock allows possibility to create custom loose rock and drop for modded stone.

This takes place in `config/droptherockadd.json` :
```
[
  {
    "base_block": "droptherock:example_stone",
    "loose_rock_block": "droptherock:droptherock_example_stone_loose_rock",
    "cobblestone_block": "droptherock:droptherock_example_cobblestone"
  }
]
```

For add new iteration, copy and paste like this :
```
[
  {
    "base_block": "droptherock:example_stone",
    "loose_rock_block": "droptherock:droptherock_example_stone_loose_rock",
    "cobblestone_block": "droptherock:droptherock_example_cobblestone"
  },
  {
    "base_block": "minecraft:end_stone",
    "loose_rock_block": "droptherock:vanilla_end_stone_loose_rock",
    "cobblestone_block": "minecraft:end_stone"
  }
]
```
In this json pattern :
`base_block` represent the block who will release loose rocks
`loose_rock_block` represent the loose rock block dropped for `base_block`
`cobblestone_block` represent the drop with Lithofusion enchantment, if you create new cobblestone, use the modid `droptherock:<modid>_rock_cobblestone`. In this example i handed over `minecraft:end_stone` for don't create cobblestone.

Launch the game