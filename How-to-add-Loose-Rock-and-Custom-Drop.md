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

Make Ressource Pack with Json and Texture for the new Loose Rock :
Blockstates `blockstates/vanilla_end_stone_loose_rock.json`
```
{
  "variants": {
    "": {
      "model": "droptherock:block/vanilla_end_stone_loose_rock"
    }
  }
}
```

Model Block `models/block/vanilla_end_stone_loose_rock.json`
```
{
  "parent": "notreepunching:block/loose_rock",
  "textures": {
    "all": "minecraft:block/end_stone"
  }
}
```

Model Item `models/item/vanilla_end_stone_loose_rock.json`
```
{
  "parent": "minecraft:item/generated",
  "textures": {
    "layer0": "droptherock:item/vanilla_end_stone_loose_rock"
  }
}
```

Texture `textures/item/vanilla_end_stone_loose_rock.png`
<img width="200" height="200" alt="vanilla_end_stone_loose_rock" src="https://github.com/user-attachments/assets/d9f100cc-a59a-47fc-aeac-e16faebfb250" />

Launch the game and active ressource pack custom, and it's work with Normal, Silk Touch and Lithofusion enchanted pickaxe.
<img width="1920" height="1009" alt="2025-10-16_21 57 10" src="https://github.com/user-attachments/assets/6a1f9a28-179d-452b-9791-98187017bed8" />
<img width="1920" height="1009" alt="2025-10-16_21 57 24" src="https://github.com/user-attachments/assets/52268e85-13c7-4037-bdbc-e341890b5216" />
<img width="1920" height="1009" alt="2025-10-16_21 57 41" src="https://github.com/user-attachments/assets/62c9a4a7-10be-4fa3-a01c-f61e84df079f" />

For more customization, make lang file, loot_tables and recipes in datapack for fully addition, use [paxi](https://www.curseforge.com/minecraft/mc-mods/paxi) for automatic load datapack/ressource pack.
<img width="1920" height="1009" alt="2025-10-16_21 58 18" src="https://github.com/user-attachments/assets/e5ae3de3-e0b8-441a-b234-2354891551b8" />
