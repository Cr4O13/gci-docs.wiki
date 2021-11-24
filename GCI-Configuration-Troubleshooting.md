To troubleshoot your configuration, it is recommended to do some checking before and testing while editing the configuration file.

## Check the Setup

Make sure that
- you open the right panel folder,
- the GCI script file `gci.lua` exists in the `lib` folder,
- a GCI configuration file with the name `gci.json` exists in the `resources` folder and
- the script `logic.lua` in the root folder contains the code to start GCI.

Also check that all [[ GCI requirements | GCI Requirements ]] are met, and
- the latest Air Manager plugin is installed on the simulator PC, plus
- the [[ specified simulator | GCI Defaults Specification ]] is started when you do integration tests.

After starting the panel, check the [log files](https://github.com/Cr4O13/gci-docs/wiki/GCI-Log-Attribute#log-files) for
- the start message `GCI: Using Game Controller Integration <version info>` and
- that no ERROR messages are present

## Test your Configurations

Good practices are:
- test each control configuration separately (unit tests)
- set the [[ Log Attribute | GCI Log Attribute ]] for the controller and the control under test
- check the log file that
  - the received input is logged
  - the input is dispatched to the control handler
  - the control is handling the input
  - the configured action is performed
- only then check if the action results in the expected behaviour in the simulator

The main cause of issues with GCI is improper configuration. Always check the configuration file first if you encounter unexpected behaviour of a single control or a single controller.

## Common Configuration Errors
Most issues stem from either JSON syntax errors or wrong notation of specifications.

### JSON Syntax Erros

Check for JSON syntax errors:
- missing commas at the end of a field
- a comma at the end of the last field in an object
- missing braces or brackets
- mismatched braces/brackets
- missing quotes for names/identifiers/strings
- a assignment operator `=` instead of the colon `:`
- the `nil` keyword instead of `null`

### Notation Errors

Check the notations used. There are different notation styles allowed in the HOME version
- [Object style Notation](https://github.com/Cr4O13/gci-docs/wiki/GCI-Configuration-Notes#json-object-form)
- [Array style Notation](https://github.com/Cr4O13/gci-docs/wiki/GCI-Configuration-Notes#json-array-form)
- [Simplified Notation](https://github.com/Cr4O13/gci-docs/wiki/GCI-Configuration-Notes#simple-form) for some cases

Common Errors are
- wrong spelling of field names in a object, 
- wrong order of values in a array and
- wrong value type.

The LITE version only allows for the object style notation. Check for notations that use arrays or simple forms.

### Interfacing to the Simulator

Common Errors are
- wrong dataref/variable/commandref/event identifiers used (currently some documented events/variables for MSFS2020 are not implemented.)
- wrong type/unit identifiers used
- wrong value types specified
- wrong output specification
- wrong action specified

If you use the LITE version, check the limitations for this version:
- subtypes other than `axis` and `button` are not available
- the nonlinear output `response` option is not available
- the `publish`action is not available





