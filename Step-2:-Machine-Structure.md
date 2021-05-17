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
      "block": "masterfulmachinery:mastermachine_tank_port_fluids_output"
    },
    "I":  {
      "block": "masterfulmachinery:mastermachine_masteritem_port_items_input"
    },
    "O": {
      "block": "masterfulmachinery:mastermachine_tank_port_fluids_input"
    }
  }
}
```


Now you can make your multiblock correctly!