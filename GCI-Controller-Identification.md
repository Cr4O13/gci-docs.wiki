## How controllers are identified by Air Manager

Each controller specified must have a unique identification. The identification is a name string. The parser provides that name to Air Manager. Air Manager searches for a recognized controller with that name.

## Notation

GCI uses a `name` field to specify the identification. This field is required for each controlller to be integrated.

~~~
 “name”: <controller-name>
~~~

The `controller-name` must corrspond to one of the names in the list of recognized controllers. 
### Example

~~~~
 “name”: "Flight Rudder Pedals"
~~~~

### Recognized Controller Names are in the Log

On startup GCI logs the names of all recognized controller. Check your logs if you dont know the exact name.

Example from the log:

~~~
GCI: Game Controller 'Saitek X52 Pro Flight Control System' recognized.
~~~

HINT: The `controller-name` normally corresponds to the names displayed in the Windows 'Game Controller' control panel (Run: joy.cpl).

BEWARE: The name may change if you install new drivers or it may be different on other platforms.

