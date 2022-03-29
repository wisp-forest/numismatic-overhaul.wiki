# Basic Information

All trade definition files belong in `data/numismatic-overhaul/villager_trades`

~~**Currently there can only be one file per profession**~~
Multiple files are now supported, although I would discourage having multiple per profession in a single mod for the sake of simplicity

### How trades are picked
~~The first trade in a given level is always guaranteed to be the first trade in that level's array. The second trade is picked at random from the remaining ones.~~

~~At least that's my current understanding~~

Nevermind, apparently all trades are picked at random and I just got fucking unlucky when testing this

### Wandering Trader
The Wandering Trader has `wandering_trader` as profession id and requires trades for `novice` and `apprentice` levels, otherwise they will not load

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
      ...
    ]
  }
}
```

### ItemStack format
`id`: The item id **string**

`count`: The item count **int** *optional*  

`tag`: An NBT tag **JsonObject** *optional*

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
All trade types have these optional parameters:

`price_multiplier`: The multiplier to apply when a player has gossip **float** *default: 0.05*

`max_uses`: The max uses of this trade before restocking **int** *default: 12*

`villager_experience`: The experience awarded to the villager when using this trade **int** *default: 5*

***

### Buy Item
ID: `numismatic-overhaul:buy_item`

Buys the given item for the given price

**Parameters:**

`price`: Price in bronze coins **int**

`buy`: The item to buy **ItemStack definition**

**Example:**
```
{
  "type": "numismatic-overhaul:buy_item",
  "buy": {
    "item": "minecraft:brown_wool",
    "count": 6
  },
  "price": 74000
}
```

***

### Sell Map
ID: `numismatic-overhaul:sell_map`

Sells a map to a structure

**Parameters:**

`price`: Price in bronze coins **int**

`structure`: The structure id, you can find these out using `/locate` **string**

**Example:**
```
{
  "type": "numismatic-overhaul:sell_map",
  "structure": "minecraft:endcity",
  "price": 5,
  "villager_experience": 20
}
```

***

### Sell ItemStack
ID: `numismatic-overhaul:sell_stack`

Sells the given stack for the given price

**Parameters:**

`price`: Price in bronze coins **int**

`sell`: The Item to sell **ItemStack definition**

**Example:**
```
{
  "type": "numismatic-overhaul:sell_stack",
  "sell": {
    "item": "minecraft:cookie",
    "count": 2
  },
  "price": 65,
  "max_uses": 2
}
```

***

### Sell ItemStack in dimension
ID: `numismatic-overhaul:dimension_sell_stack`

Sells the given stack for the given price, but only if the villager is in the given dimension

**Parameters:**

`price`: Price in bronze coins **int**

`sell`: The Item to sell **ItemStack definition**

`dimension`: The target dimension **String**

**Example:**
```
{
  "type": "numismatic-overhaul:dimension_sell_stack",
  "sell": {
    "item": "minecraft:cookie",
    "count": 2
  },
  "price": 65,
  "max_uses": 2,
  "dimension": "minecraft:the_end"
}
```

***

### Sell Single Enchantment
ID: `numismatic-overhaul:sell_single_enchantment`

Sells a random enchantment, prices are calculated

**No Parameters**

**Example:**
```
{
  "type": "numismatic-overhaul:sell_single_enchantment",
  "price_multiplier": 0.75
}
```


***

### Sell Enchanted Item
ID: `numismatic-overhaul:enchant_item`

Sells an item enchanted at the given level, prices are calculated based on the enchantments that were generated

**Parameters:**

`level`: The level to enchant with, can probably be higher than 30 **int**

`allow_treasure`: Whether to allow treasure enchantments **boolean** *optional*

`item`: The item to enchant, defaults to book **ItemStack definition** *optional*

**Example:**
```
{
  "type": "numismatic-overhaul:enchant_item",
  "level": 30,
  "allow_treasure": true,
  "item": {
    "item": "minecraft:diamond_sword"
  }
}
```

***

### Process Item
ID: `numismatic-overhaul:process_item`

Sells an item for another item and some money

**Parameters:**

`sell`: The item to sell **ItemStack definition**

`buy`: The item to process **ItemStack definition**

`price`: The price in bronze coins **int**

**Example:**
```
{
  "type": "numismatic-overhaul:process_item",
  "sell": {
    "item": "minecraft:diamond"
  },
  "buy": {
    "item": "minecraft:emerald"
  },
  "price": 2000
}
```

***

### Sell Dyed Armor
ID: `numismatic-overhaul:sell_dyed_armor`

Sells a piece of randomly dyed piece of leather armor

**Parameters:**

`item`: The id of the item do dye **string**

`price`: The price in bronze coins **int**

**Example:**
```
{
  "type": "numismatic-overhaul:sell_dyed_armor",
  "item": "minecraft:leather_boots",
  "price": 200730
}
```

*** 

### Sell Potion Container Item
ID: `numismatic-overhaul:sell_potion_container`

Sells an item that can have a potion effect applied(eg potions, tipped arrows) with a random potion effect

**Parameters:**

`container_item`: The item to apply the potion effect to **ItemStack definition**

`buy_item`: The item to buy **ItemStack definition**

`price`: The price in bronze coins **int**

**Example:**
```
{
  "type": "numismatic-overhaul:sell_potion_container",
  "container_item": {
    "item": "minecraft:potion"
  },
  "buy_item": {
    "item": "minecraft:potion",
    "tag": {
      "Potion": "minecraft:water"
    }
  },
  "price": 76
}
```