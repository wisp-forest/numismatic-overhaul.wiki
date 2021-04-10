# Basic Information

All trade definition files belong in `data/numismatic-overhaul/villager_trades`

**Currently there can only be one file per profession**

### How trades are picked
The first trade in a given level is always guaranteed to be the first trade in that level's array. The second trade is picked at random from the remaining ones.

At least that's my current understanding

***

### File Format
Each trade definition file needs two elements in the root object: 

`profession`: The profession the following trades are for, without namespace (eg. `"profession": "farmer"`)

`trades`: The trades for this profession, wrapped in JsonArrays prefixed by the level they're for

**Example:**
```
{
  "profession": "farmer"
  "trades":{
    "novice": [
      {
        "type": ...
        ..options...
      },
      {
        "type": ...
        ..options...
      }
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

# Trade Types
All trade types have the optional parameters:

`price_multiplier`: the multiplier to apply when a player has negative gossip

`max_uses`: the max uses of this trade before restocking

`villager_experience`: the experience awarded to the villager when using this trade

### Sell Map
ID: `numismatic-overhaul:sell_map`
Sells a map to a structure

**Parameters:**

`price`: price in bronze coins *int*

`structure`: the structure id, you can find these out using `/locate` *string*




