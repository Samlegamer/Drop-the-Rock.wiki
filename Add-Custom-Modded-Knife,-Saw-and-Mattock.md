For add Custom Modded Knife, Saw and Mattock use the new command in game `/dropthemat`

Before this, take Tiered Item like Sword or Pickaxe in your hand and execute `/dropthemat <YourNameInMC>`

![2025-10-16_21 59 13](https://github.com/user-attachments/assets/cfddb99e-ff02-4cdb-8557-ab08c3a4a6d5)

The mod create automatically a json file in `dropthemat/` folder with name of material repair, in my case it's `dropthemat/adamantium_ingot.json`

You can rename the file if the name is not in your favor like `dropthemat/adamantium.json`

Make Ressource Pack with Json and Texture for the new NTP Tools :

`assets/droptherock/models/item/adamantium_saw.json`
```
{
  "parent": "item/handheld",
  "textures": {
    "layer0": "droptherock:item/adamantium_saw"
  }
}
```

assets/droptherock/models/item/adamantium_knife.json
```
{
  "parent": "item/handheld",
  "textures": {
    "layer0": "droptherock:item/adamantium_knife"
  }
}
```

assets/droptherock/models/item/adamantium_mattock.json
```
{
  "parent": "item/handheld",
  "textures": {
    "layer0": "droptherock:item/adamantium_mattock"
  }
}
```

Textures :
<img width="16" height="16" alt="adamantium_saw" src="https://github.com/user-attachments/assets/c7a61e05-3e91-4211-a26d-00712bc72aa7" />
<img width="16" height="16" alt="adamantium_knife" src="https://github.com/user-attachments/assets/1dab5d2d-aaaf-450f-9399-43e4509870e7" />
<img width="16" height="16" alt="adamantium_mattock" src="https://github.com/user-attachments/assets/960f2c8d-eac1-4608-b2cb-3cf14a46e390" />


Make Datapack with tags items for NTP Tools :

`data/notreepunching/tags/items/knives.json`
```
{
	"replace": "false",
	"values": [
	"droptherock:adamantium_knife"]
}
```
`data/notreepunching/tags/items/saws.json`
```
{
	"replace": "false",
	"values": [
	"droptherock:adamantium_saw"]
}
```
`data/notreepunching/tags/items/mattocks.json`
```
{
	"replace": "false",
	"values": [
	"droptherock:adamantium_mattock"]
}
```
