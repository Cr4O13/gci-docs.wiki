There are some controls (mainly multiway hat/pov switches) that provide 3 different axis input values:
* a negative value, usually '-1.0' or
* a zero value of '0.0' or
* a positive value, usually '1.0' (no plus sign)

The negative and positive values depend on the direction the control is moved. There is no rule which direction produces what value. One has to find out for each control individually. The zero value usually is the value for releasing the control.

To be useful in Air Manager, such controls must be specified in the `axis` control-list with a [[ subtype field | GCI Subtype Specification ]] and the subtype-name `switched`.

In the action specification, you can specify action arguments for each of the 3 values. The action is executed with the given action arguments when the corresponding input value is received.

To specify the action arguments for each of the 3 input values, the `switched` subtype provides the 3 triggers `on_plus`, `on_zero` and `on_minus`.

The `switched` subtype does not require any parameters.

## Example

~~~
  "subtype": { "name": "switched" },
  "send" : {
    "on_plus":  { "event": "RUDDER_TRIM_RIGHT" },
    "on_minus": { "event": "RUDDER_TRIM_LEFT" }
  }
~~~

The simplified form of the above example is

~~~
  "subtype": "switched",
  "send" : {
    "on_plus":  "RUDDER_TRIM_RIGHT",
    "on_minus": "RUDDER_TRIM_LEFT"
  }
~~~

There is no default trigger for the `switched` subtype.
