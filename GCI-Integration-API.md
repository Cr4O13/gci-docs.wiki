To activate the integration of game controllers, you need to call the GCI API function `gci()`.

## Edit the Panel Logic

If you select the panel from the ‘Panel’ list in the ‘Create/Edit’ tab, the editor window shows the `logic.lua` file for that panel. It is empty if you did not use panel scripting before.

Copy the content from the `logic.lua` file in the resources directory into the editor and save the change.

The ‘logic.lua’ should now show the following code:

~~~
-- This code adds the game controller integration
local controllers

function event_callback(event)
  if event == "STARTED" then
    controllers = gci()
  elseif event == "CLOSING" then
    controllers = nil
  end
end

event_subscribe(event_callback)
-- END –- 
~~~

#### NOTE
The editor window also shows the content of the ‘gci.lua’ file. It is precompiled bytecode, and as such not intended for editing. Therefore, the file in the distribution is write protected. You can edit the content in the editor window, but you cannot save the changes to the file. 
If you manage somehow to save a change; the script will be corrupted and stop working. You can always replace it with the original file from the distribution.

## Start Procedure

When you start up (using `Show` or `Run`) your panel, Air Manager / Air Player will now load the GCI code from the script file ‘gci.lua’ in the lib folder. Once this is done (system event is ‘STARTED’) the GCI API function gci() is executed, which 
- parses the configuration file,
- creates the model  and
- waits for inputs from the controllers

The function returns the model data structure, which is saved in the local variable ‘controllers’.
When you close (Hide or Stop) the panel (system event is ‘CLOSING’) the local variable ‘controllers’ is cleared (nil). Lua garbage collection can now recover the memory used by the data structure.
