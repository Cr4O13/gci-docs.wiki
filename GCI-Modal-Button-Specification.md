A button control specified as `modal` in the [[ subtype field | GCI Subtype Specification ]] has 2 different modes. The initial state of the control is `mode1`. Mode switching to `mode2` occures when the button is held pressed for some time.

You can specify one action for each of the 2 modes. The action is executed when the button is released. After execution the mode is switched back to `mode1`.

To specify the action arguments for each mode, the `modal` subtype provides the 2 triggers `on_mode1` and `on_mode2`.

## Example

~~~
  "subtype": { "name": "modal", "parameters": [ 350 ] },
  "send" : {
    "on_mode1": { "event": "AP_PANEL_SPEED_HOLD_TOGGLE" }
    "on_mode2": { "event": "AP_PANEL_MACH_HOLD_TOGGLE" }
  }
~~~


## Mode Switch Timing
For timing the mode switch, the API function ‘start_timer’ is used. It requires a `delay` argument. The value for the `delay` can be given as a parameter-value in the [subtype specification](https://github.com/Cr4O13/gci-docs/wiki/GCI-Subtype-Specification#modal-button). 

The value must specify the delay in milliseconds. If the `delay` value is omitted a [[ default value | GCI Default Values ]] is used.

The example above specifies a `delay` of 350 [ms]. If the button is held pressed for more than 350 [ms] GCI will execute the action with the action arguments specified for the trigger `on_mode2`.
