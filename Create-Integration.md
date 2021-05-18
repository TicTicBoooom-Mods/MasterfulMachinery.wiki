to add create integration to the `machine_process` recipes:

```json
{
    "type": "masterfulmachinery:machine_process",
    "structureId": "example_structure",
    "controllerId": "basic",
    "ticks": 100,
    "inputs": [
        {
            "type": "masterfulmachinery:create_rotation",
            "data":{
                "speed": 10
            }
        }
    ],
    "outputs":[
        {
            "type": "masterfulmachinery:create_rotation",
            "data":{
                "speed": 10
            }
        }
    ]
}
```

to add port blocks: [CLICK HERE](https://github.com/TicTicBoooom-Mods/MasterfulMachinery/wiki/Step-1:-%5BWIP%5D-Block-Config)