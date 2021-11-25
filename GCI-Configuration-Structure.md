The `gci.json` configuration file has a simple top level structure with 
- a `controllers` field holding an array of controller specifications, and
- a `defaults` fields for redefining some GCI default values.

## Notation

~~~
{ "defaults": <defaults-specification>,
  "controllers": <controller-list>
}
~~~

The `controllers` field is required. The `controller-list` is a JSON array (list) of [[ controller specifications | GCI Controller Specification ]]. The array may be empty, but it usually contains at least one controller specification.

The `defaults` field is optional. The `defaults-specification` is an JSON object intended for specifying user defaults, that will override the predefined [[ default values | GCI Default Values ]].

## Example

~~~
{ "defaults": {
    "simulator": "fs2020"
  },
  "controllers": [
    { "name": "Flight Rudder Pedals",
      ...
    },
    { "name": "Flight Yoke System",
      ...
    },
    { "name": "Throttle Quadrant",
      ...
    }
  ]
}
~~~




