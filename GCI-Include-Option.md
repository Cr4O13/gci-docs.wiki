A controller specification can be splitted into multiple parts and kept in separate files.

The `include` field allows to reference the file. GCI will include the content as if it was specified directly in the `gci.json` file.

## Notation

~~~
    "include": <file-list>
~~~

The `file-list` is an array of filenames of files to be included in the parsing process. 

The files must exist in the `resources` folder, and the filetype must be `.json` and conform to the GCI syntax rules.

### Example

The `include` field is only supported in the main configuration file `gci.json`.

~~~
    "include": [ "x52_base.json", "x52_engine_controls.json", "x52_flight_controls.json" ]
~~~

There is a simplified form if only one file is to be included.

~~~
    "include": "x52_engine_controls.json"
~~~

### File Structure for Included Files

The file structrue for a include file may contain
- a list of axis controls to be included
- a list of button controls to be included

It cannot contain attributes, a controller identification or further include options

~~~~
    { “axis”: <control-list>,
      “button”: <control-list>
    }
~~~~
