In the distribution package, there is a Lua file ‘gci.lua’. 

The script file is intended to be placed in the ‘lib’ folder of the main panel for an aircraft you wish to have game controller integration. This ensures that it will be included in an export file when exporting the panel. This way you can transfer the panel to another Air Manager instance safely. It is also transferred to an Air Player instance when pushing the panel.

The script provides the necessary “plumbing” code to integrate the connected game controllers. It is provided as platform independent precompiled lua bytecode. Air Manager and Air Player can read this format. For the free Lite version full source code is published on this GitHub repository.

## What is the script doing?

When calling the API function gci(), the script parses the ‘gci.json’ configuration file and creates the internal model of the configured game controllers and controls (axes and buttons).

After the model is built, the model receives inputs from connected controllers and the configured action is executed. This continues for each input received until the panel is closed.

Low level communication with the controllers is done in AM. The Air Manager API provides the `game_controller_add` function to add a callback function which receives the controller inputs. For each configured and connected game controller a separate callback function is registered when the model is created.

This callback function behaves as a dispatcher. It dispatches the received input from AM to the controls handler function.

Each configured control maintains its responder function(s). The appropriate responder first calculates a response value and executes the configured action by either writing to a variable/dataref or sending a command/event to the simulator or by publishing the input for Inter Instrument Communication.
 
All actions are performed through Air Manager API calls.

The code uses the following API calls:
- `si_variable_create` and `si_variable_write` for publishing actions, or
- `fs2020_variable_write` or `fs2020_event` for MSFS2020 
- `fsx_variable_write` or `fsx_event` for FSX and P3D
- `xpl_dataref_write` or `xpl_command` for X-Plane
