Now, you need to make the structure itself that will be  required for the machine to works. This parts is made with datapacks, so make sure you know how to setup datapacks.

For it to actually works you will need to make a .json file in `(datapack name)/data/recipes/structures/structure.json`. "structure" can be replaced with the name you want.

## 1) Recipe Type
Make a first line that will set the type of the recipe.
```json
{
    "type": "masterfulmachinery:machine_structure"
}
```
It will tell the datapack that the json is for the structure of the machine. You can't change it to something else or it won't works.

## 2) Controller Id
After that, you need to setup the controller ID of the machine.
```json
{
    "type": "masterfulmachinery:machine_structure",
    "controllerId": "basic"
}
```
In this example, the controller Id is basic but it's not required. You can change it, you just need to make sure it is registered in the config.json of the mod.

## 3) Structure Id
Now, set a ID for the structure.
```json
{
    "type": "masterfulmachinery:machine_structure",
    "controllerId": "basic",
    "id": "example_structure"
}
```
In this example, we named the structure "example_structure" you can set it to whatever you want, just choose a good name that represents the machine.

## 4) Friendly Name
```json
{
    "type": "masterfulmachinery:machine_structure",
    "controllerId": "basic",
    "id": "example_structure",
    "name": "Master Machine"
}
```
Name can be anything you want its just a friendlier way of addressing the block

## 5) Layout
```json
{
    "type": "masterfulmachinery:machine_structure",
    "controllerId": "basic",
    "id": "example_structure",
    "name": "Master Machine",
    "layout": [
    [
      "AAA",
      "AAA",
      "AAA"
    ],
    [
      "BIB",
      "OFE",
      "BCB"
    ],
    [
      "SSS",
      "SSS",
      "SSS"
    ]
  ]
}
```
first section ("AAA") is the bottom layer of the multiblock

second section ("BIB") is the middle layer of the multiblock

third section ("SSS") is the top layer of the multiblock

Each section can be any length it just depends on what you want your structure to look like.

To have a air gap in your structure you just add a space to the layout where you want the air gap to be.

Please note that for a structure to be valid it NEEDS a capital "C" some where in the structure, also the capital "C" is reserved ONLY for the controller and cannot be used for other block's in your structure

To make a machine that is X7 x Z5 x Y1

```json
{
    "type": "masterfulmachinery:machine_structure",
    "controllerId": "basic",
    "id": "example_structure",
    "name": "Master Machine",
    "layout": [
    [
      "AAAAAAA",
      "A AAA A",
      "IAA AAO",
      "A AAA A",
      "AAACAAA"
    ]
  ]
}
```

## 6) Legend
```json
{
    "type": "masterfulmachinery:machine_structure",
    "controllerId": "basic",
    "id": "example_structure",
    "name": "Master Machine",
    "layout": [
    [
      "AAA",
      "AAA",
      "AAA"
    ],
    [
      "BIB",
      "OFE",
      "BCB"
    ],
    [
      "SSS",
      "SSS",
      "SSS"
    ]
  ],
  "legend": {
    "A": {
      "block": "minecraft:cobblestone"
    },
    "S": {
      "block": "minecraft:stone"
    },
    "B": {
      "block": "minecraft:oak_log"
    },
    "F": {
      "block": "minecraft:furnace"
    },
    "E": {
      "block": "masterfulmachinery:basic_small_port_fluids_output"
    },
    "I":  {
      "block": "masterfulmachinery:basic_basic_port_items_input"
    },
    "O": {
      "block": "masterfulmachinery:basic_small_port_fluids_input"
    }
  }
}
```
The Legend is where you define what blocks are used in the multi-block structure, in this instance we use `"A"` in the structure for the bottom layer and that point's to `"block": "minecraft:cobblestone"` in the legend.

Each legend requires a unique key, below is a Legend and the `"O"` is the key. Remember `"C"` is reserved for the controller but `"c"` is not (note the case of both C's)
```json
"O": {
      "block": "masterfulmachinery:basic_small_port_fluids_input"
    }
```

You can also reuse some letter's by making them lower case, whats cool about this format is that a capital "A" and a lowercase "a" are 2 different legend key's, you can also use number's and symbols, but remember only 1 character can be used per legend key's.

To add custom property requirements (e.g. facing direction for some blocks) to the blocks in the legend, you can amend the object to the following example like so:

```json
"O": {
      "block": "minecraft:oak_log",
      "props":{
            "axis": "x"
      }
    }
```

the above will require an oak log block lying on the x axis.


Now you can make your multi-block correctly!