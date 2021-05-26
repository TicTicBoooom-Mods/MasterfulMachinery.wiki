Firstly you need a controller block, This block is used to control what a machine does and is required for a machine to form and function.

To create a controller block, you must add a JSON file to the `config/masterful_machinery/controllers`

The following file is a basic example of creating a single controller block with the id `basic_controller`.

```json
{
 "controllerId": "basic",
 "ports": []
}
```

to add different tiers of ports you can do the following:

```json
{
  "controllerId": "basic",
  "name": "Basic",
  "textureOverride": "minecraft:block/cactus_side",
  "ports": [
    {
      "type": "masterfulmachinery:items",
      "textureOverride": "minecraft:block/melon_side",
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
    },
    {
      "type": "masterfulmachinery:create_rotation",
      "name": "Spinny",
      "id": "spinny",
      "data": {
         "stress": 1
      }
    },
    {
      "type": "masterfulmachinery:pncr_pressure",
      "name": "Air",
      "id": "air",
      "data": {
        "volume": 5000,
        "dangerPressure": 15,
        "criticalPressure": 30
      }
    },
    {
      "type": "masterfulmachinery:astral_starlight",
      "name": "Astral",
      "id": "star",
      "data": {
        "capacity": 1000
      }
    }
  ]
}
```
The previous snippet will add 15 blocks (input and output for each type).
you must define each tier of port with a given type and it's required limits.

# For example 

The Machine controller named "Basic" - which can be any name you want this is shown in game when looking at the block

Each port type requires a `name` and `id` field to identify differences between tiers of the same type.

Each port and controller can have a texture override but this is optional, if you set the override in the controller section it will apply that texture to all ports, if you assign the override to the port it will use that one instead

`id` - has to be all lowercase, no special character's and it has to be unique.

`name` - can be anything you like

`textureOverride` - will apply the selected blocks texture to the controller block and port's.

To find the block texture open the jar file of the mod navigate to `assets/mod_name/textures/block/` find the texture you want, then to create the string you need `"mod_name:block/"(more folder names, depends on the mod separated by a /)"/file name" of image without the extension`

### `masterfulmachinery:items`

<details>
<summary>Item's</summary>

+ `type` - which will add a port for Item's, input and output
+ `textureOverride` - will override the texture of this port only if you've set it on the controller this will override that.
+ `name` - name that appears in game when you hover over the item.
+ `data`
    + `rows` - how many rows you want the item port to have
    + `columns` - how many columns you want the item port to have

</details>

### `masterfulmachinery:energy`

<details>
<summary>Forge Energy</summary>

+ `type` - which will add a port for Forge Energy, input and output
+ `textureOverride` - will override the texture of this port only if you've set it on the controller this will override that.
+ `name` - name that appears in game when you hover over the item.
+ `data`
    + `capacity` - the total amount of Forge Energy you want in the energy port, the max limit is 2,147,483,647

</details>

### `masterfulmachinery:fluids`

<details>
<summary>Fluid's</summary>

+ `type` - which will add a port for Fluid's, input and output
+ `textureOverride` - will override the texture of this port only if you've set it on the controller this will override that.
+ `name` - name that appears in game when you hover over the item.
+ `data`
    + `capacity` - the total amount of liquid you want in the fluid port, the max limit is 2,147,483,647

</details>

### `masterfulmachinery:mekanism_gas`

<details>
<summary>Mekanism Gas</summary>

+ `type` - which will add a port for Mekanism Gas, input and output
+ `textureOverride` - will override the texture of this port only if you've set it on the controller this will override that.
+ `name` - name that appears in game when you hover over the item.
+ `data`
    + `capacity` - the total amount of gas you want in the gas port, the max limit is 9,223,372,036,854,775,808

</details>

### `masterfulmachinery:mekanism_slurry`

<details>
<summary>Mekanism Slurry</summary>

+ `type` - which will add a port for Mekanism Slurry, input and output
+ `textureOverride` - will override the texture of this port only if you've set it on the controller this will override that.
+ `name` - name that appears in game when you hover over the item.
+ `data`
    + `capacity` - the total amount of slurry you want in the slurry port, the max limit is 9,223,372,036,854,775,808

</details>

### `masterfulmachinery:create_rotation`

<details>
<summary>Create Rotation</summary>

+ `type` - which will add a port for Create Rotation, input and output
+ `textureOverride` - will override the texture of this port only if you've set it on the controller this will override that.
+ `name` - name that appears in game when you hover over the item.
+ `data`
    + `stress` - the amount of stress the port will have on your contraptions

</details>

### `masterfulmachinery:pncr_pressure`

<details>
<summary>Pneumaticcraft Pressure</summary>

+ `type` - which will add a port for Pneumaticcraft Pressure, input and output
+ `textureOverride` - will override the texture of this port only if you've set it on the controller this will override that.
+ `name` - name that appears in game when you hover over the item.
+ `data`
    + `volume` - the total amount of air the port can hold. the max limit is 2,147,483,647
    + `dangerPressure` - the amount of pressure before things start to get dangerous (not really sure lol will update as i learn more)
    + `criticalPressure` - the point at which the port explodes

</details>

### `masterfulmachinery:astral_starlight`

<details>
<summary>Astral Sorcery Starlight</summary>

+ `type` - which will add a port for Astral Sorcery Starlight input and output
+ `textureOverride` - will override the texture of this port only if you've set it on the controller this will override that.
+ `name` - name that appears in game when you hover over the item.
+ `data`
    + `capacity` - the total amount of starlight the port can hold. the max limit is (tbc)
    
</details>