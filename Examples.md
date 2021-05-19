# Config
### These need to be placed in the config/Masterful_Machinery/controllers folder.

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
### All of these files need to be placed in a custom datapack as a json file that is placed in `"(datapackName)/data/mm/recipes/structures"` for structure files and `"(datapackName)/data/mm/recipes"` for recipe files. If you use KubeJS you can just event.custom these.

A simple machine that will require a Item input on the left of the controller, a Item Output Port on the right and a cobblestone on the top.
<details>
<summary>Normal Datapack</summary>
<br>

```json
{
    "type": "masterfulmachinery:machine_structure",
    "controllerId": "basic",
    "id": "example_structure",
  "layout": [
    [
      "AAA",
      "AAA",
      "AAA"
    ],
    [
      "BSB",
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
      "block": "masterfulmachinery:basic_basic_port_items_input"
    },
    "O": {
      "block": "masterfulmachinery:basic_basic_port_items_output"
    }
  }
}
```

</details>

<details>
<summary>KubeJS</summary>
<br>

```js
//StructureNameHere
event.custom({
    "type": "masterfulmachinery:machine_structure",
    "controllerId": "basic",
    "id": "example_structure",
  "layout": [
    [
      "AAA",
      "AAA",
      "AAA"
    ],
    [
      "BSB",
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
      "block": "masterfulmachinery:basic_basic_port_items_input"
    },
    "O": {
      "block": "masterfulmachinery:basic_basic_port_items_output"
    }
  }
})
```

</details>

A recipe that will transform 2 "tag" minecraft:wool into 4 string after 5 seconds have passed.

<details>
<summary>Normal Datapack</summary>
<br>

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
</details>

<details>
<summary>KubeJS</summary>
<br>

```js
//RecipeNameHere
event.custom({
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
})

```
</details>