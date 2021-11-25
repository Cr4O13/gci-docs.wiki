To reduce your configuration efforts, GCI defines some default values, that are used when optional specifications are omitted.

Ther are defaults values predefined that apply to
- global settings,
- all `controller`s,
- all `control`s, and
- the different control `subtypes` available

## Global Settings

Currently there is just one global setting:

GCI defines a default `simulator` API to use for `send` and `write` actions. 
- `defaults.simulator = "xpl"`

To use a different simulator API you need to specify an alternate value for `simulator` in the defaults specification.

Alternate values are:
- `xpl` for the [Laminar Research X-Plane](https://www.x-plane.com/) API _[Default]_
- `fs2020` for the [Microsoft Flight Simulator](https://www.flightsimulator.com/) (MSFS2020) API
- `fsx` for the [Microsoft Flight Simulator X](https://store.steampowered.com/app/314160/Microsoft_Flight_Simulator_X_Steam_Edition/) (FSX) API
- `p3d` for the [Lockheed Martin Prepar3d](https://www.prepar3d.com/) (P3D) API

~~~
  "defaults": {
    "simulator": "fs2020"
  }
~~~

## Controller and Control Defaults

Currently GCI defines just the default `log` attribute value for controllers and controls. 
- `defaults.controller.log = false`
- `defaults.control.log = false`

This disables all logging from the controller or control models. To enable logging for specify an alternate value for `controller.log` or `control.log` in the defaults specification.

Alternate values are:
- `false` to disable logging _[Default]_
- `true` to enable logging

~~~
  "defaults": {
    "controller": {
      "log": true
    },
    "control": {
      "log": true
    }
  }
~~~

## Subtype Defaults for `axis`

GCI defines the following default values for `axis` controls. 
- `defaults.axis.trigger = "on_change"`
- `defaults.axis.scale   = 1`
- `defaults.axis.invert  = false`
- `defaults.axis.unit = "DOUBLE"`
- `defaults.axis.initial = 0.0`

As a `axis` has only one trigger, the `axis.trigger` must not be changed by the user.

The `axis.scale` and `axis.invert` values are optional `output` field values. You can specify an alternate value, if the values are used by many axis output specifications.

~~~
  "defaults": {
    "axis": {
      "scale": 16383,
      "invert": true
    }
  }
~~~

The `axis.unit` and `axis.initial` values are optional field values for the `publish` action. You can specify alternate values, if required by the API.

~~~
  "defaults": {
    "axis": {
      "unit": "FLOAT",
      "initial": -1.0
    }
  }
~~~

## Subtype Defaults for `button`

GCI defines the following default values for `button` controls. 
- `defaults.button.trigger = "on_true"`
- `defaults.button.invert  = false`
- `defaults.button.unit = "BOOL"`
- `defaults.button.initial = false`

A `button` has two triggers, the `on_true` and the `on_false` trigger. You can set the `button.trigger` to the preferred default trigger.

The `button.invert` value is an optional `output` field value. You can specify an alternate value, if the value is used by many button output specifications.

The `button.unit` and `button.initial` values are optional field values for the `publish` action. You can specify alternate values, if required by the API.

~~~
  "defaults": {
    "button": {
      "trigger": "on_false",
      "initial": true
    }
  }
~~~

## Defaults for the `timed` Subtype 

GCI defines the following default values for `timed` controls. 
- `defaults.timed.trigger = "on_time"`
- `defaults.timed.delay   = 0`
- `defaults.timed.period  = 250`

A `timed` control has two triggers, the `on_time` and the `on_stop` trigger. You can set the `timed.trigger` to the preferred default trigger.

The `timed.delay` and the `timed.period` values are optional `parameter` field values. You can specify alternate values, if necessary. The values must be numbers and specify a time duration in milliseconds [ms].

~~~
  "defaults": {
    "timed": {
      "delay": 500,
      "period": 1000
    }
  }
~~~

## Defaults for the `modal` Subtype 

GCI defines the following default values for `modal` controls. 
- `defaults.modal.trigger = "on_mode1"`
- `defaults.modal.delay   = 500`

A `modal` control has two triggers, the `on_mode1` and the `on_mode2` trigger. You can set `modal.trigger` to the preferred default trigger.

The `modal.delay` value is an optional `parameter` field value. You can specify an alternate value, if necessary. The value must be a number and specifies the time duration in milliseconds [ms] until switching to mode 2.

~~~
  "defaults": {
    "modal": {
      "delay": 250
    }
  }
~~~
     
## Defaults for the `switched` Subtype 

GCI defines the following default value for `switched` (axis) controls. 
- `defaults.switched.trigger = "on_zero"`

A `switched` control has three triggers, the `on_plus`, the `on_minus` and the `on_zero` trigger. As you will usally have the two first triggers specified in the `action` specification, it is seldom required to chang the default trigger.

~~~
  "defaults": {
    "modal": {
      "trigger": "on_plus"
    }
  }
~~~