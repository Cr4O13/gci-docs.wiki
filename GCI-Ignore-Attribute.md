The `ignore` attribute allows the parser to ignore a controller or a control specification.

## Notation

GCI uses a `ignore` field for the ignore attribute. This field is optional. 

~~~~
 “ignore”: <ignore-state>
~~~~

The `ignore-state` value must be a literal value that evaluates as either true or false in a lua condition (e.g. in a if-then-statement).

the JSON literal values `null` and `false` will evaluate to false. All other JSON literal values (e.g. `true` but also  a string value) will evaluate to true.

If the `ignore` field is omitted the parser assumes `false`. This cannot be reconfigured by the user.

## Examples

~~~~
  “ignore”: true
  “ignore”: "yes"
  “ignore”: "until issue with USB is solved"

  “ignore”: false
  “ignore”: null
~~~~



