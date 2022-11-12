to add create integration to the `machine_process` recipes:

```json
{
    "type": "masterfulmachinery:machine_process",
    "structureId": "example_structure",
    "controllerId": "basic",
    "ticks": 100,
    "inputs": [
        {
            "type": "masterfulmachinery:pncr_pressure",
            "data":{
                "air": 100,
                "minAir": 2000
            }
        }
    ],
    "outputs":[
        {
            "type": "masterfulmachinery:pncr_pressure",
            "data":{
                "air": 100,
                "minAir": 2000
            }
        }
    ]
}
```


to add port blocks: [CLICK HERE](https://github.com/TicTicBoooom-Mods/MasterfulMachinery/wiki/Step-1:-%5BWIP%5D-Block-Config)