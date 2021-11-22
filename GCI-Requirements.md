Ther are a few requirements you need to be aware of, to successfully integrate game controllers into Air Manager.

## Air Manager / Air Player

GCI is a 'plugin' for Air Manager / Air Player (AM for short). It does not give you any features without AM.

GCI uses the `game_controller_add` function that was added to the Air Manager Instrument Logic API for AM/AP 4.0. 

The recognition of some controls (controller axes, buttons) had some minor issues in AM/AP 4.0. But those have been fixed recently in the AM/AP 4.1 BETAs.

GCI is currently under development in Air Manager BETA 10 and up. It will not work with previous versions, as it also relies on an updated version of the interpolate_linear function that was included in BETA 10 only.

**Therefore, it is required to use at least AM/AP 4.1 BETA 10.**

## Simulators

**GCI is currently available for MSFS2020, X-PLANE, P3D and FSX only.**

Integration testing was done with MSFS2020. But there is not much difference between the different simulators apart from a few additional arguments for X-Plane, which are fully supported.

Basically, the integration is through the Air Manager API (e.g., writing to variables/datarefs). So, I do not expect any issues with that.

## Game Controllers

The `game_controller_add` function has some restrictions. It supports only
- USB type HID game controllers
- game controllers on Windows and Linux,
- locally connected game controllers,
- multiple game controllers, but just one per make/model

If you are a “maker” of your own controllers using identical controller boards, just make sure to give each a different name/identification in the HID setup.

Integration testing was performed with the following game controllers:
- [[ Saitek X52 Pro Flight Control System | Configuration Sample for X52 Pro ]]
- [[ Saitek/Logitech Flight Yoke System | Configuration Sample for Logitech Flight Yoke System ]]
- [[ Saitek/Logitech Flight Rudder Pedals | Configuration Sample for Logitech Flight Rudder Pedals ]]
- [[ Saitek/Logitech Flight Throttle Quadrant | Configuration Sample for Logitech Flight Throttle Quadrant ]]
- [[ Honeycomb Alpha Flight Controls | Configuration Sample for Alpha Flight Controls ]]
- [[ Honeycomb Bravo Throttle Quadrant | Configuration Sample for Bravo Throttle Quadrant ]]
- [[ XBOX Controller compatible with XBOX X/S model | Configuration Sample for XBOX Controller ]]

## Platform (OS)

The `game_controller_add` function also has a restriction regarding platforms. 

**It supports only game controllers on Windows and Linux.**

So far integration testing was done with Windows 10 (version 21H1) only. Some issues must be expected with the LINUX type platforms. 

## Network 

You can run AM with GCI on additional computers in your network, to integrate the game controllers connected to those computers. 

This scenario would make it possible to have identical controllers in a dual cockpit setup.

