Whe a `send` action is triggered GCI will use some Air Manager API functions, depending on the configured simulator.

## X-Plane
For X-Plane it will use the `xpl_command` function. The action-arguments for this function are
- the required `commandref` string and
- optionally an `output` value, either "BEGIN", "ONCE" or "END".

### Notation Example (for a Carb Heat Toggle Button)

~~~
  "send": {
    "on_true":  { "commandref": "sim/engines/carb_heat_toggle" }
  }
~~~

## MSFS2020, FSX, P3D
For MSFS2020 GCI will use the `fs2020_event` resp. 'fsx_event' function. The action-arguments for those functions are
- the required `event` string and
- optionally a numeric `output` value.

### Notation Example (for a Fuel Valve Toggle Button in MSFS2020)

~~~
  "send": {
    "on_true":  { "event": "FUELSYSTEM_VALVE_TOGGLE" }
  }
~~~

## Argument Field Names

The field names `commandref`, `event`, `variable`, `dataref` and `command` are all interchangeable aliases for the common name `var_id`. Choose the name that best suits your thinking. There is no special meaning in the names.

