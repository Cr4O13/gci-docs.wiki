GCI currently provides the following features:
- Generic integration code in a [[ script file | GCI Script File ]].
- Easy all-in-one [[ configuration file | GCI Configuration File ]], separate from code.
  - but supports also splitting into different partial files for easier management
- Panel specific configurations
- Code and configuration is included in Air Manager panel export/import `.siff` files
- Code and configuration is `pushed` to Air Player together with panel
- Game controller axis and button controls 
- Additional control subtypes
  - Support for 3-state switching "axis" controls (e.g POV/Hat-Switches with 3 different values)
  - Repeating buttons with timing parameters
  - Modal buttons with two modes
- Dead zones and response curves for axis controls
  - Low and High end dead zone
  - Center dead zone
  - Linear response
  - User defined nonlinear responses (e.g. hyperbolic, cubic) 
- Output scaling for axis controls
- Inverted output for axis and button controls
- Three different actions
  - writing to sim variables/datarefs or
  - sending commands/events
  - publishing to SI bus for subscription and handling in instruments (IIC)
- Simulators suppported are 
  - X-Plane
  - MSFS2020
  - FSX
  - Prepar3D
- Game controllers supported are
  - All USB HID `game controller` class compliant controllers
  - with up to 8 axes and 32 buttons

NOTE: The free [[ LITE version | GCI Lite (free) ]] does not include all/full features.

Some of the features can be achieved through controller configurations in each simulator as well. But GCI provides more flexibility and usability to Air Manager users.

When using GCI, you are still able to configure all controls in you simulator. But you can split the controls configuration between GCI / Air Manager and the simulator. You just need to make sure you do not configure the same control in both applications.

