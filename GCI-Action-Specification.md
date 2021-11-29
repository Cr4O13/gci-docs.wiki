When a modelled control receives some input to handle, it first selects the responder for the input received. The responder will then calculate the required output value and execute the action configured.

In the action specification you can specify for each control
- the type of action to perform,
- on which inputs the action should be triggered,
- what the action arguments are and
- the output value to be used.

## Notation

~~~
  “<action-type>”: { 
    “<action-trigger1>”: { <action-arguments>, <output-spec> },
		... ,
    “<action-triggerN>”: { <action-arguments>, <output-spec> }
  }
~~~

## Action Types

There are three basic `action-type` keywords:
* `send` for [[ sending commands/events | GCI Send Action Specification ]] to the simulator
* `write` for [[ writing to variables  | GCI Write Action Specification ]] in the simulator
* `publish` for [[ publishing values through IIC  | GCI Publish Action Specification ]] (Inter Instrument Communication)

Be aware that you can specify only one `action-type` per control. You can’t mix different action types for the same control.

## Action Triggers

The `action-triggers` depend on the [[ control subtype | GCI Control Subtypes ]].


## Action Arguments

The action arguments depend on the [[ action type | GCI Action Types ]]

