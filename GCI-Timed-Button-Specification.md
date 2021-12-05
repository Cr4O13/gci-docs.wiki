A button control specified as `timed` in the [[ subtype field | GCI Subtype Specification ]] allows to have the following action timings
* a delay for the first execution 
* a interval period for action repetition
* a limit for the number of repetitions

The timing values must be provided in the parameters to the [subtype specification](https://github.com/Cr4O13/gci-docs/wiki/GCI-Subtype-Specification#timed-button).

The action specification for a `timed` button includes 2 options
* action arguments for the action executed on time (after the given delay / interval times expire)
* action arguments for the action on stop

To specify the action arguments for each option, the `timed` subtype provides the 2 triggers `on_time` and `on_stop`.

## Example

~~~
  "subtype": { "name": "timed", "parameters": [ 0, 100] },
  "send" : {
    "on_time": { "event": "ELEV_TRIM_UP" }
  }
~~~

This will send an elevator trim command every 100 [ms] as long as the button is held pressed. No command is sent on release of the button.

The following is a simplified form of the above example, using the default values for `delay` and `period`.

~~~
  "subtype": "timed",
  "send" : "ELEV_TRIM_UP"
~~~

## Timing
For timing the actions, the API function ‘start_timer’ is used. It requires a `delay`, a `period` and a `calls` argument value. The values can be given as the parameter-values in the [subtype specification](https://github.com/Cr4O13/gci-docs/wiki/GCI-Subtype-Specification#timed-button). 

The numeric parameters `delay` and `period` must specify the time in milliseconds. The number of `calls` must be an integer value or null (unlimited).

