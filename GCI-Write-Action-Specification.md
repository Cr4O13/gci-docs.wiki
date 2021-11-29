Whe a `write` action is triggered GCI will use some Air Manager API functions, depending on the configured simulator.

## X-Plane
For X-Plane it will use the `xpl_command` function. The action-arguments for this function are
- the required `dataref` string,
- the required `type` string,
- the required numeric `output` value,
- an optionally numeric `offset` value and 
- an optionally boolean `force` value.

The `dataref`, `type` and range of values can be found in the doumentation for [X-Plane](http://www.xsquawkbox.net/xpsdk/docs/DataRefs.html). 

### Notation Example (for a MAIN BAT Switch)

~~~
  "write": {
    "on_true":  { "dataref": "battery_on", "type": "INT", "output": { "value": 1 } }
    "on_false": { "dataref": "battery_on", "type": "INT", "output": { "value": 0 } }
  }
~~~

## MSFS2020, FSX, P3D
For MSFS2020 GCI will use the `fs2020_event` function. For FSX and P3D GCI will use the `fsx_event` function. The action-arguments for those functions are
- the required `event` string,
- the required `unit` string and
- a required `output` value matching the `unit`.

The `event`, `unit` and range of values can be found in the SDK doumentation for the simulator:
- [MSFS2020](https://docs.flightsimulator.com/html/Programming_Tools/SimVars/Simulation_Variables.htm)
- [FSX]
- [P3D]

### Notation Example (for a Generator Switch in FSX)

~~~
  "write": {
    "on_true":  { "variable": "GENERAL ENG GENERATOR ACTIVE:1", "unit": "Bool", "output": "input" }
    "on_false": { "variable": "GENERAL ENG GENERATOR ACTIVE:1", "unit": "Bool", "output": "input" }
  }
~~~

## Argument Field Names

There is no special meaning in the argument field names.

The field names `commandref`, `event`, `variable`, `dataref` and `command` are all interchangeable aliases for the common name `var_id`.

The field names `unit` and `type` are both interchangeable aliases for the common name `unit_id`. 

Choose the names that best suits your thinking. 
