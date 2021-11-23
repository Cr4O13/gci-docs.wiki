# About Controls

For a game controller to be useful, it must provide a set of controls, that can be activated / handled by the user. This activation or handling causes the controller to produce some input signals / events to the connected computer operating system.

Usually these inputs are forwarded by the operating system to running game applications. The game interprets the inputs in a default way or according to rules the user can configure in-game.

When using GCI the inputs are received by Air Manager (the running application) and forwarded to GCI. GCI then performs the action that the user configures in the configuration file. 

## Types of Controls

There are two basic types of controls commonly called `axis` and `button`. An `axis` usually is a control that can be moved continuously in a certain range. A `button` is usually a control that can be put into two different position (e.g. 'pressed' or 'released').

But there are some 'unusual' forms and behaviours of axis and buttons types as well. GCI introduces them as `subtypes`.

### Axis

An `axis` type control produces a variable numeric input value corresponding to the position in its range. 

For an `axis` type control GCI receives from Air Manager 
- a (integer) `type` value of '0',
- an (integer) `index` value in the range of [0 ... 7] and
- an (floating-point) `input` value in the range of [-1.0 ... +1.0].

### Button

A `button` type control produces a binary value representing the two states of the button (e.g. pressed or released).

For a `button` type control GCI receives from Air Manager 
- a (integer) `type` value of '1',
- an (integer) `index` value in the range of [0 ... 31] and
- an (boolean) `input` value of either `true` or `false`.

### Type and Index Values

GCI uses the `type` and the `index` value to identify the control that caused the input.

### Input Value

The input value received is forwarded to the control model for handling (e.g. perform the configured action).
