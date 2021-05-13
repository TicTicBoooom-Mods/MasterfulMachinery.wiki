# Config
### These need to be placed on the Masterful Machinery config folder.

A script that register a basic controller and a basic item port for output and input.
```json
{
    "controllerId": "basic",
    "name": "Basic",
    "ports": [
        {
            "type": "masterfulmachinery:items",
            "name": "Item",
            "id": "item",
            "data": {
                "rows": 4,
                "columns": 9
            }

        }
    ]
}
```

A script that register's a basic controller, a item, fluid, energy, gas and slurry port for input and output.
```json
{
  "controllerId": "basic",
  "name": "Basic",
  "ports": [
    {
      "type": "masterfulmachinery:items",
      "name": "Basic Item",
      "id": "basic",
      "data": {
        "rows": 3,
        "columns": 3
      }
    },
    {
      "type": "masterfulmachinery:energy",
      "name": "Basic Energy",
      "id": "chungus",
      "data": {
        "capacity": 1000000000
      }
    },
    {
      "type": "masterfulmachinery:fluids",
      "name": "Small Fluid",
      "id": "small",
      "data": {
        "capacity": 10000
      }
    },
    {
      "type": "masterfulmachinery:mekanism_gas",
      "name": "Gassy",
      "id": "gassy",
      "data": {
        "capacity": 100000
      }
    },
    {
      "type": "masterfulmachinery:mekanism_slurry",
      "name": "MekSlurry",
      "id": "mekslurry",
      "data": {
        "capacity": 1000000
      }
    }
  ]
}
```

# Datapacks
### All of these files need to be placed on a custom datapack in a json file placed in "datapacks/(datapack name)/data/mm/recipes". If you use KubeJS you can just event.custom these.

A simple machine that will require a Item input on the left of the controller, a Item Output Port on the right and a cobblestone on the top.
```json
{
    "type": "masterfulmachinery:machine_structure",
    "controllerId": "basic",
    "id": "example_structure",
    "blocks": [
        {
            "pos":{
                "x": -1,
                "y": 0,
                "z": 0
            },
            "block": "masterfulmachinery:basic_basic_port_items_input"
        },
        {
            "pos":{
                "x": 0,
                "y": 1,
                "z": 0
            },
            "block": "minecraft:cobblestone"
        },
        {
            "pos":{
                "x": 1,
                "y": 0,
                "z": 0
            },
            "block": "masterfulmachinery:basic_basic_port_items_output"
        }
    ]
}
```

A recipe that will transform 2 "tag" minecraft:wool into 4 string after 5 seconds have passed.
```json
{
    "type": "masterfulmachinery:machine_process",
    "structureId": "example_structure",
    "controllerId": "basic",
    "ticks": 100,
    "inputs": [
        {
            "type": "masterfulmachinery:items",
            "data":{
                "tag": "minecraft:wool",
                "count": 2
            }
        }
    ],
    "outputs":[
        {
            "type": "masterfulmachinery:items",
            "data":{
                "item": "minecraft:string",
                "count": 4
            }
        }
    ]
}
```