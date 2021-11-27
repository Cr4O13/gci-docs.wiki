This is a sample configuration for the Saitek/Logitech Flight Rudder Pedals for MSFS2020.

~~~~
{ "defaults": {
    "simulator": "fs2020"
  },
  "controllers": [ 
    { "name": "Flight Rudder Pedals",
      "axis": [
        { "id": { "index": 0,  "label": "Left Toe Brake" },
          "send": { "on_change": { "event": "AXIS_LEFT_BRAKE_SET", "output": { "scale": 16383 } } }
        },
        { "id": { "index": 1, "label": "Right Toe Brake" }, 
          "send": { "on_change": { "event": "AXIS_RIGHT_BRAKE_SET", "output": { "scale": 16383 } } }
        },
        { "id": { "index": 2, "label": "Pedal Rotation" }, 
          "write": { 
            "on_change": { 
              "variable": "RUDDER POSITION", 
              "unit": "Position", 
              "output": { 
                "comment": "Sensitivities 0.75 / 0.30 / 0.75 - Intensities all 0.3",
                "response": [
                  [ -1.000  , -1.000  ], 
                  [ -0.935  , -0.883  ], 
                  [ -0.833  , -0.746  ], 
                  [ -0.704  , -0.598  ], 
                  [ -0.557  , -0.447  ], 
                  [ -0.404  , -0.303  ], 
                  [ -0.253  , -0.175  ], 
                  [ -0.115  , -0.071  ], 
                  [  0.000  ,  0.000  ], 
                  [  0.115  ,  0.071  ], 
                  [  0.253  ,  0.175  ], 
                  [  0.404  ,  0.303  ], 
                  [  0.557  ,  0.447  ], 
                  [  0.704  ,  0.598  ], 
                  [  0.833  ,  0.746  ], 
                  [  0.935  ,  0.883  ], 
                  [  1.000  ,  1.000  ]
                ] 
              }
            }
          }
        }
      ]
    }
  ]
}
~~~~
