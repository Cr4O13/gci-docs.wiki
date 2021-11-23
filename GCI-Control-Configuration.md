# GCI Control Configuration

A control configuration represents one single control of the game controller specified.

The configuration can specify:
- the control `identification`,
- the `subtype` of the control, 
- the `action` GCI has to perform on receiving an input and
- some attributes.

The [[ Identification | GCI Control Identification ]] and the [[ Action | GCI Action Configuration ]] must be specified for each control modelled.

The [[ Subtype | GCI Subtypes ]] is only required for some 'unusual' controls.

[[ Attributes | GCI Configuration Attributes ]] are optional.

## Notation

~~~~
  { <attributes>,
    “id”: <id-specification>,
    “subtype”: <subtype-specification>,
    “<action-type>”: <action-specification>,
  }
~~~~

## Example

~~~~
  { "ignore": true,
    "id": { "index": 4, "label": "Lever 2" ], 
    "write": { 
      "variable": "GENERAL ENG PROPELLER LEVER POSITION:1", 
      "unit": "Percent", 
      "output" { 
        "scale": 100,
        "response": [				
          [ -1.000,  1.000 ], 
          [  1.000,  0.000 ]
        ]
      }
    ]
  }
~~~~
