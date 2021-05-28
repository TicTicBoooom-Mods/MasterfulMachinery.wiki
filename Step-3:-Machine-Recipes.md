Now that your multiblock is done, it's cool but how do i make it actually doing something?
This section is about Machine Processing and use datapacks. It will help you making your machine having custom recipes.

For it to actually works you will need to make a .json file in `data/mm/data/recipes/structure_processing.json`. "structure_processing" can be replaced with the name you want. 

## 1) Recipe Type
Make a first line that will set the type of the recipe.
```json
{
    "type": "masterfulmachinery:machine_process"
}
```
It will tell the datapack that the json is for the processing recipes of the machine. You can't change it to something else or it won't work.

## 2) Structure Id
Now set the structure Id of the structure that you want this recipe to be implemented.
```json
{
    "type": "masterfulmachinery:machine_process",
    "structureId": "example_structure"
}
```
In this example, we named the structure "example_structure". Set the name that you choose [here](https://github.com/TicTicBoooom-Mods/MasterfulMachinery/wiki/Step-2:-Machine-Structure#3-structure-id).

## 3) Controller Id
After that, set the controller Id of the structure that you want this recipe to be implemented.
```json
{
    "type": "masterfulmachinery:machine_process",
    "structureId": "example_structure",
    "controllerId": "basic"
}
```
In this example, we named the controller "basic". Set the name that you choose [here](https://github.com/TicTicBoooom-Mods/MasterfulMachinery/wiki/Step-2:-Machine-Structure#2-controller-id)

## 3) Recipe Time
Now set the time in ticks that you want this recipe to be done.
```json
{
    "type": "masterfulmachinery:machine_process",
    "structureId": "example_structure",
    "controllerId": "basic",
    "ticks": 100
}
```
In this example, the recipe will take 100 ticks to finish. Since 20 ticks = 1 second, it will takes 5 seconds for this recipe to be done.

## 4) Input type
Now set the type of the material that will be input in the machine. "items" is for items, "fluids" is for fluids etc..
```json
{
    "type": "masterfulmachinery:machine_process",
    "structureId": "example_structure",
    "controllerId": "basic",
    "ticks": 100,
    "inputs": [
        {
            "type": "masterfulmachinery:items"
        }
    ]
}
```
## 5) Input Content
Now set the item that will need to be input.

"perTick" make's the port run perTick, this can be true or false

"consumeInstantly" makes the port consume the input items instantly (only for input not output).

"data" will contains all data for the input.

"tag" or "item" will contains the items/tags that will need to be input. If you have a tagged item and a item that is in the same tag group as the first item it will only accept 1 of the item input's due to the way shapeless recipes work in vanilla minecraft, (possibly to change at a later stage as for now this is the case), there for making your recipe 1 item cheaper and incorrect.

"count" is how many of the input content you need to give to the machine for it to process.
```json
{
    "type": "masterfulmachinery:machine_process",
    "structureId": "example_structure",
    "controllerId": "basic",
    "ticks": 100,
    "inputs": [
        {
            "type": "masterfulmachinery:items",
            "perTick": true,
            "consumeInstantly": true,
            "data":{
                "tag": "minecraft:wool",
                "count": 2
            }
        }
    ]
}
```

## 6) Output Type
Now set the type of the material that will be output from the machine. "items" is for items, "fluids" is for fluids etc..
```json
{
    "type": "masterfulmachinery:machine_process",
    "structureId": "example_structure",
    "controllerId": "basic",
    "ticks": 100,
    "inputs": [
        {
            "type": "masterfulmachinery:items",
            "perTick": true,
            "consumeInstantly": true,
            "data":{
                "tag": "minecraft:wool",
                "count": 2
            }
        }
    ],
    "outputs":[
        {
            "type": "masterfulmachinery:items"
        }
    ]
}
```

## 7) Output Content
Can be the same as [Input Content](https://github.com/TicTicBoooom-Mods/MasterfulMachinery/wiki/Step-3:-Machine-Recipes#5-input-content) but can't be tag. You need to set a item.
```json
{
    "type": "masterfulmachinery:machine_process",
    "structureId": "example_structure",
    "controllerId": "basic",
    "ticks": 100,
    "inputs": [
        {
            "type": "masterfulmachinery:items",
            "perTick": true,
            "consumeInstantly": true,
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