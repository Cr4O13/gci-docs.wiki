When a `publish` action is triggered, GCI will use the Air Manager API functions for Inter-instrument communication `si_variable_write`.

## Action Arguments

The action-arguments for the `publish` action are
- a required `variable` string,
- a required `type` string,
- a required `initial` value and
- a optional `output` specification.

The `variable` string can be choosen by the user. 

The `type` string can be one of `INT`, `FLOAT`, `DOUBLE`, `BYTE`, `BOOL`, `STRING`, `INT[n]`, `FLOAT[n]`, `DOUBLE[n]` or `BYTE[n]` where `n` is an integer definig the array length.

The `initial` value must be a value corresponding to the `unit` used. 

### Notation Example (for the T6 button on the Saitek X52 Pro game controller)

~~~
  "publish": {
    "on_true":  { "variable": "gci/x52/t6", "type": "BOOL", "initial": false, "output": "input" }
    "on_false": { "variable": "gci/x52/t6", "type": "BOOL", "initial": false, "output": "input" }
  }
~~~

The `variable`, `type` and `initial` values are used by GCI to create the variable in the Air Manager Plugin. This is done during the initial parse phase using the Air Manager API function `si_variable_create`. This creates a `var_id` reference which is maintained by the action responder and used in subsequent executions of the specified action.

## Argument Field Names

The field names `variable`, `command`, `commandref`, `event`, `dataref` and are all interchangeable aliases for the common name `var_id`. There is no special meaning in the argument field names.

The field names `unit` and `type` are both interchangeable aliases for the common name `unit_id`. 

Choose the names that best suits your thinking.

## Good Practices

It is recommended to prefix the string with "gci", so the name is less likely to clash with other variable names in IIC. 

A good practice is also to choose the name as a reference to the controller and control that triggers the action. This way the instrument subscribing to the variable is free to chosse the variable. 

### Variable Name Examples

Do this
~~~
 "gci/x52/t6"
 "gci_yoke_axis_x"
 "gciXboxTriggerRight"
~~~

Don't do this
~~~
 "variable_1"
 "battery_toggle"
 "ailerons_axis"
 "gear_up"
~~~
