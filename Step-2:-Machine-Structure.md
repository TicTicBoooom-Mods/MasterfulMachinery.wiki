Now, you need to make the structure itself that will be  required for the machine to works. This parts is made with datapacks, so make sure you know how to setup datapacks.

For it to actually works you will need to make a .json file in `data/mm/data/recipes/structures/structure.json`. "structure" can be replaced with the name you want.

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

## 4) Required Blocks
After setting up the id of the structure, you now need to setup the required block for the structure.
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
            "block": "masterfulmachinery:basic_port_items_input"
        },
        {
            "pos":{
                "x": 1,
                "y": 0,
                "z": 0
            },
            "block": "masterfulmachinery:basic_port_items_output"
        }
    ]
}
```
In this example we setup two relative coordinate for the Output and Input port. Note that the "x", "y" and "z" coordinates are relative to the controller position. 

Here a example.
```json
        {
            "pos":{
                "x": 0,
                "y": 1,
                "z": 0
            },
            "block": "minecraft:cobblestone"
        }
```
In this example, a cobblestone placed on top of the controller (aka 1 block on the y axis) will be required for the multiblock to form. 

Now you can make your multiblock correctly!