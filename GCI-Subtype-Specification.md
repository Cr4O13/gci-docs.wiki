Currently there are 5 subtypes of controls in GCI:
* the `axis` subtype for a true axis control,
* the `button` subtype for a true button control,
* the `switched` subtype for a axis control emulating a 3-state switch
* the `timed` subtype for a button control with timed actions
* the `modal` subtype for a button control with 2 action modes

## Notation

The subtype specification is given in a subtype-field:

~~~
  subtype-specification :: "subtype" : { "name" : subtype-name, "parameters" : [ parameter-list ] }
  subtype-name :: "axis" | "button" | "switched" | "timed" | "modal"
  parameter-list :: parameter-value ( , parameter-list ) 
~~~

## Axis and Button Subtypes
The `axis` and `button` subtypes do not need too be specified. For any control specified without a `subtype` specification, GCI assumes the base type as the subtype. If you prefer to have the subtype specification present in the configurations file, specif y as follows:

Both `axis` and `button` subtypes do not use parameters.

### Examples

~~~
  "subtype": { "name": "axis" }
  "subtype": { "name": "button" }

  "subtype": [ "axis" ]
  "subtype": [ "button" ]

  "subtype": "axis"
  "subtype": "button"
~~~

## Switched Axis
Some controller manufacturers use otherwise unused axes to provide inputs for 3-state switches. They usually come in the form of multiway hat/pov switches. When the switch is activated it produces an input with `type` = 0 (axis) and `value` = '-1.0' or '+1.0' depending on which direction the hat is moved. When the switch is released the input `value` is '0.0'.

GCI allows to specify different actions for each of the three input values. See the [[ action specification for a switched axis | GCI Switched Axis Specification ]].

The `switched` subtype does not use parameters.

### Examples

~~~
  "subtype": { "name": "switched" }
  "subtype": [ "switched" ]
  "subtype": "switched"
~~~

## Timed Button

With the `timed` subtype you can specify timed actions. This could be 
* a single delayed action or
* a repeating action or
* a combination of both

The `delay` and repeating `period` can be specified and the number of repetitions (`calls`) can be limited. 
The specified action is executed when you hold the button pressed. Additionally a action can be specified for releasing the button. See the [[ action specification for a timed button| GCI Timed Button Specification ]].

The `delay`, `period` and number of `calls` must be provided as parameters to the subtype. The numeric parameters `delay` and `period` must specify the time in milliseconds. The number of calls must be an integer value or `null` (unlimited).

The order of the parameters in the parameter-list is [ delay, period, calls ]. Variants are
* [ delay, period, calls ]
* [ delay, period ] 
* [ delay ] 
* [ ]

When `calls` is omitted the the number of calls is not limited. For omitted `period` and `delay` some [[ default values | GCI Default Values ]] are assumed

### Examples

~~~
  "subtype": { "name": "timed", "parameters": [ 0, 500, 3 ] }
  "subtype": { "name": "timed", "parameters": [ 0, 500 ] }
  "subtype": { "name": "timed", "parameters": [ 150 ] }
  "subtype": { "name": "timed", "parameters": [] }
  "subtype": { "name": "timed" }
  "subtype": [ "timed" ]
  "subtype": "timed"
~~~


## Modal Button

With the `modal` subtype you can specify different actions for 2 modes. The second mode is selected if the button is held pressed for a specified `delay` time. The action for the selecte mode is executed on release of the button. See the [[ action specification for a modal button | GCI Modal Button Specification ]].

The `delay`, must be provided as parameter to the subtype. The numeric parameter `delay` must specify the time in milliseconds the button needs to be hed pressed until mode 2 is selected.

The order of the parameters in the parameter-list is [ delay ]. Variants are
* [ delay ] 
* [ ]

When `delay` is omitted a [[ default value | GCI Default Values ]] is used.

### Examples

~~~
  "subtype": { "name": "timed", "parameters": [ 250 ] }
  "subtype": { "name": "timed", "parameters": [ ] }
  "subtype": { "name": "timed" }
  "subtype": "timed"
~~~

