A controller specification contains the configuration for a single game controller that should be integrated into Air Manager on startup of GCI. 

The configuration specifies:
- the controller identification
- two lists of controls
  - one list of all axes to be used in Air Manager
  - one list of all buttons to be used in Air Manager
- some attributes
- a list of partial configurations files to be included

The [[ Controller identification | GCI Controller Identification ]] is required. It is used by Air Manager to identify the controller.

The [[ Axis Control List | GCI Axis Control List ]], the [[ Button Control List | GCI Button Control List ]] and the [[ Include Option | GCI Include Option ]] are all optional, but usually you have at least one of them.

[[ Attributes | GCI Configuration Attributes ]] are optional.

## Notation

NOTE: Only the object style notation is available for controller specifications.

~~~~
    { <attributes>,
      “name”: <controller-name>,
      “axis”: <control-list>,
      “button”: <control-list>,
      "include": <file-list>
    }
~~~~

## Example

~~~~
    { "log": true,
      "name": "Flight Rudder Pedals",
      "axis": [
        { "id": { "index": 0,  "label": "Left Toe Brake" },
          "send": { "on_change": { "event": "AXIS_LEFT_BRAKE_SET", "output": { "scale": 16383 } } }
        },
        { "id": { "index": 1, "label": "Right Toe Brake" }, 
          "send": { "on_change": { "event": "AXIS_RIGHT_BRAKE_SET", "output": { "scale": 16383 } } }
        },
        { "id": { "index": 2, "label": "Pedal Rotation" }, 
          "write": { "on_change": { "variable": "RUDDER POSITION", "unit": "Position" } }
        }
      ]
    }
~~~~
