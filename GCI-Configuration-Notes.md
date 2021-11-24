GCI requires a configuration file, named `gci.json`, in the `resources` folder of a Air Manager panel, that wants to use game controller integration. 

The [[ configuration file | GCI Configuration File ]] specifies which of all the connected game controllers and controls should be integrated, and what the behaviour of the controls should be.

This WIKI describes how to configure the game controllers and controls.

## JSON Syntax

The configuration file `gci.json` uses the JSON syntax. You need to get familiar with this syntax. JSON is quite finnicky about missing or wrong delimiting characters like brackets, commas etc.

You may see some error and warnings in the [Air Manager log files](https://github.com/Cr4O13/gci-docs/wiki/GCI-Log-Attribute#log-files) if the configuration file is not found or contains invalid syntax:

`WARN  SiRunner - Cessna - Skyhawk Classic: =?:-1: Static data file 'gci.json' not found in resource folder`

`ERROR SiRunner - Cessna - Skyhawk Classic: =?:-1: Failed to load static data from gci.json: Error before: …`

`ERROR SiRunner - Cessna - Skyhawk Classic: Syntax error in configuration file 'gci.json' or file not found!`


GCI won't be active if you see such errors and warnings. You need to fix the cause indicated by the message to successfully use GCI.

## Notation Styles

For specification of the parts in the configuration file, you can use different notation styles, either
- the JSON object form, or
- the JSON array form, or
- in certain cases a simple field.

NOTE: All three forms are available in the HOME version. The LITE version only supports the object form.

### JSON Object Form

The object form uses curly braces and named fields with values. You can place the specification on a single line or use multiple lines:

~~~~
"id": { "index": 14, "label": "T1" }

"id": { 
  "index": 14,
  "label": "T1"
}
~~~~

The field names are identifiers that must be enclosed in quotes. The colon `:` separates the field name from the field value. 

The fields value must be either 
- a literal value or
- another object.

Literal values could be numbers, booleans, strings or the JSON `null` keyword (correspondes to the `nil` value in Lua). Strings must be enclosed in quotes.

All fields in a object must be separated by a comma `,`. After the last field no comma is allowed.

The order of the fields in the object is irrelevant, any order is possible. 

A optional field can be omitted any time. If you want to keep it for later use replace the value with the `null` keyword.

~~~~
"id": { "index": 14 }

"id": { 
  "index": 14,
  "label": null
}
~~~~

### JSON Array Form

The array form uses brackets `[]`. No field names are used, just the values:

~~~~
"id": [ 14, "T1" ]
~~~~

The rules for the field values are the same as in the object form.

All values in an array must be separated by a comma `,`. After the last value no comma is allowed.

The order of the fields in the object is relevant. You must adhere to the order given in this specification guide. 

An optional value can be omitted if it appears as the last value in the order. Optional values inbetween other values must be replaced with the `null` keyword.

~~~~
"id": [ 14 ]

"id": [ 14, null ]
~~~~

### Simple Form

For some specifications, when there is just one required value for an array form, a simple notation is available. Just ommit the brackets:

~~~~
"id": 14
~~~~


