When a modelled control receives some input to handle, it first selects the responder for the input received. The responder will then calculate the required output value and execute the action configured.

## Notation

~~~
  “<action-type>”: { 
    “<action-trigger1>”: { <action-arguments>, <output-spec> },
		... ,
    “<action-triggerN>”: { <action-arguments>, <output-spec> }
  }
~~~

### Action Types
There are three basic `action-type` keywords:
* `send` for [[ sending commands/events | GCI Send Action Specification ]] to the simulator
* `write` for [[ writing to variables  | GCI Write Action Specification ]] in the simulator
* `publish` for [[ publishing values through IIC  | GCI Publish Action Specification ]] (Inter Instrument Communication)

Be aware that you can specify only one `action-type` per control. You can’t mix different action types for one control.


### Triggers
The specified action Will be executed when the received input triggers the action. There are different `action-triggers` for each control subtype.

#### Trigger for the `axis` Subtype

A true axis has the single `on_change` trigger. The specified action is executed on every change of the input value. 

#### Trigger for the `button` Subtype

A true buttons has a `on_true` and a `on_false` trigger. The specified action is executed on the corresponding input.

#### Trigger for the `switched` Subtype

For a `switched` subtype there are the `on_plus`, the `on_minus` and the `on_zero` triggers. The specified action is executed on the corresponding input. Either on `+1.0`,  on `-1.0` or on `0.0`.

#### Trigger for the `modal` Subtype

For `modal` buttons there is the `on_mode1` and the `on_mode2` triggers. For both triggers the specified action is executed when the button is released (input value `false` is received). 

Mode 2 is selected when the button is held pressed for at least the time specified in the `delay` parameter.

#### Trigger for the `timed` Subtype

For `timed` buttons there is the `on_time` and the `on_stop` triggers. When a `timed` button is pressed a timer is started with the time specified in the `delay` parameter. The specified action for ‘on_time’ is executed the first time when the `delay` time expires, and every time thereafter when the time specified in the `period` parameterter expires.

The repetition stops when the button is released or after the specified number in the `calls` parameter is reached. 

The specified action for `on_stop` is executed when the button is released.
