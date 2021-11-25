The GCI version for HOME USE is the full version for licensed users of Air Manager.

## Unrestricted Use
- No time limit
- No limitation in numbers of controllers and controls
- No limitation in numbers of panels and Air Manager / Air Player instances
- All simulators listed are supported
- All game controllers recognized by Air Manager are supported
- Upgrade compatibility of configurations (GCI major release compatibility)

## Features in the HOME version
Generic integration code in a [[ script file | GCI Script File ]].
- Panel specific configurations
  - a single [[ configuration file | GCI Configuration File ]] for each panel
  - separate from code (in resources folder)
  - text only for editing in any text editor
  - different notation styles
  - optional specifications with default settings 
- Code and configuration 
  - will be included in Air Manager panel export/import `.siff` files
  - will be `pushed` to Air Player together with panel
- Controls supported are 
  - true `axis` and `button` controls
  - 3-state `switched` axis controls (e.g POV/Hat-Switches with 3 different values)
  - repeating `timed` buttons with timing parameters
  - `modal` buttons with two modes, mode changes by holding the button pressed
- Dead zones and response curves for axis controls
  - Low and high end dead zone
  - Center dead zone
  - Linear response
  - User defined nonlinear responses (e.g. hyperbolic, cubic) 
- Output scaling for axis controls
- Inverted output for axis and button controls
- Select rom three different actions per control
  - `write` to simulator variables/datarefs or
  - `send` commands/events to the simulator
  - `publish` output values to SI bus for subscription and handling in instruments (IIC)
- Simulators suppported are 
  - Laminar Research X-Plane
  - Microsoft Flight Simulator (MSFS2020)
  - Flight Simulator X (FSX)
  - Lockheed Martin Prepar3D (P3D)
- Game controllers supported are
  - All USB HID `game controller`-class compliant controllers
  - Up to 8 axes and 32 buttons

There will be a full HOME USE version available for download to licensed user of Air Manager. The distribution channel will be defined soon.

