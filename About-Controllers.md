There are many different types and models of game controllers available. From different manufacturers or even home-built ones.

## Supported Controllers

GCI will support any controllers that are recognized by the `game_controller_add` function in the Air Manager API. Air Manager currently has some limitations, what controllers are recognized. The controller must
- be connected to a PC via `USB`
- conform to the HID specification for the `game controller`-class (at least partially)

## Configure a Controller 

All recognizable controllers can be configured in GCI. 

It is not necessary that the controller is connected at the time of configuration. Your configuration file may even contain controller specifications for controllers that will not be connected at runtime. The parser will just log a warning in the log file and ignore it.

Also, it is not necessary that every connected controller must be specified in the configuration file. GCI will only use the ones that are specified and connected at runtime.








