All trade definition files belong in `data/numismatic-overhaul/villager_trades`

**Currently there can only be one file per profession**

******

### Basic File Format
Each trade definition file needs two keys in the root object: 

`profession`: The profession the following trades are for, without namespace (eg. `"profession": "farmer"`)

`trades`: The trades for this profession, wrapped in JsonArrays prefixed by the level they're for

**Example:**
```
{
  "profession": "farmer"
  "trades":{
    "novice": [
      ..trades..
    ]
  }
}
```

### ItemStack format
`id`: The item id

`count`: The item count *optional*

`tag`: An NBT tag *optional*

**Example:**
```
{
  "id": "minecraft:diamond_pickaxe",
  "count": 1
  "tag": {
    "Damage": 75
  }
}
```




