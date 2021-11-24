## How controllers are identified by Air Manager

Each controller specified must have a unique identification. The identification is a name string. The parser provides that name to Air Manager. Air Manager searches for a recognized controller with that name.

## Notation

GCI uses a `name` field to specify the identification. This field is required for each controlller to be integrated.

~~~~
 “name”: <controller-name>
~~~~

The `controller-name` must corrspond to one of the names in the list of recognized controllers returned by the Air Manager API function `game_controller_list`.

## Example

~~~~
 “name”: "Flight Rudder Pedals"
~~~~

### TIP:

Run the following code in a logic.lua script to get the names of the recognized game controllers in the ‘Console’ window.

~~~~
local gc_list = game_controller_list()
if gc_list then
  for _, name in pairs(gc_list) do
    log(name)
  end
else
  log("No game controllers recognized!")
end
~~~~

HINT: The `controller-name` normally corresponds to the names displayed in the Windows 'Game Controller' control panel (Run: joy.cpl).

BEWARE: The name may change if you install new drivers or it may be different on other platforms.

