The `log` attribute controls logging of events. The parser and the runtime model will log a message for some [predefined events](https://github.com/Cr4O13/gci-docs/wiki/GCI-Log-Attribute#log-events) to the Air Manager / Air Player [log file](https://github.com/Cr4O13/gci-docs/wiki/GCI-Log-Attribute#log-files).

## Notation

GCI uses a `log` field for the log attribute. This field is optional. 

~~~~
 “log”: <log-state>
~~~~

The `log-state` value must be a literal value that evaluates as either true or false in a lua condition (e.g. in a if-then-statement).

the JSON literal values `null` and `false` will evaluate to false. All other JSON literal values (e.g. `true` but also  a string value) will evaluate to true.

If the `log` field is omitted, the value defined in the [[ GCI Defaults ]] is used. This is `false` if not reconfigured by the user.

## Examples

~~~~
  “log”: true
  “log”: "yes"
  “log”: "remove after test"

  “log”: false
  “log”: null
~~~~

## Log Events

For the parser these events are:
- When a specified controller is added to the GCI model (Info)
- When a specified controller is not found or not connected (Warning)
- When a specified control is added to the GCI model (Info)

For the runtime model the events are:
- When an input value is received from Air Manager / Air Player (Info)
- When the input value is dispatched to a control in the GCI model (Info)
- When a control handles the input value (Info)
- When no action is specified for the input value (Info)

Logging should only be used during testing. Turn it off during regular use, at least for axis controls, as it might place some stress on logging, which could impact performance.

If all optional logging is disabled, the only message you will see in the log files is something like:

`INFO  SiRunner - Cessna - Skyhawk Classic: GCI: Using Game Controller Integration 4.1.0 (BETA 9)`

## Log Files

On Windows, the log file(s) for AM/AP are located at:
- C:\Users\\"your username"\Air Manager\log.txt
- C:\Users\\"your username"\Air Manager BETA\log.txt
- C:\Users\\"your username"\Air Player\log.txt
- C:\Users\\"your username"\Air Player BETA\log.txt

