Firstly you need a controller block, This block is used to control what a machine does and is required for a machine to form and function.

To create a controller block, you must add a JSON file to the `config/masterful_machinery/controller`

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
  "ports": [
    {
      "type": "masterfulmachinery:items",
      "id": "basic",
      "data": {
        "rows": 3,
        "columns": 3
      }
    },
    {
      "type": "masterfulmachinery:energy",
      "id": "chungus",
      "data": {
        "capacity": 1000000000
      }
    },
    {
      "type": "masterfulmachinery:fluids",
      "id": "small",
      "data": {
        "capacity": 10000
      }
    }
  ]
}
```
The previous snippet will add 6 blocks (input and output for each type).
you must define each tier of port with a given type and it's required limits.

For example the first port tier is of the `masterfulmachinery:items` type, which will add a block for items input and output.

The second `masterfulmachinery:energy` which adds a Forge Energy input and output.

The third and final `masterfulmachinery:fluids` which adds a fluid input and output.

The `data` limits for the item ports are 3 rows and 3 columns for a total of 9 inventory slots.

The limits for the energy is 30000 FE capacity for each.

The limits for the fluid ports is 10000 mB so 10 buckets.

Each port type requires an `id` field to identify differences between tiers of the same type.