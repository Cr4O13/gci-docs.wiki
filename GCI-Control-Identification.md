# How To Specify the Control Identification

## How controls are identified by GCI

When GCI receives an input event from Air Manager, it must identify the control that caused the event. The event message from Air Manager contains the `input` value, but also a `type` value and a `index` value.

GCI uses the `type` and the `index` value to identify the control that caused the input.

The `type` value indicates whether the control is of base type `axis` (0) or `button` (1).

The `index` value indentifies the control in the set of axes or buttons.

## Notation

GCI uses a `id` field to specify the identification. This field is required for each control to be modelled.

The `id` field contains the 2 subfields `index` and `label`.

~~~~
 “id”: { “index”: <index-number>, “label”: <label-string> }
~~~~

### Index

The `index` subfield is required. It must specify the integer index number of the control. The index number usually is the number displayed in the Windows 'Game Controller Settings' control panel _**minus**_ 1. Air Manager indexes the controls starting with 0, while the control panel indexes start with 1.

The index number must not be used more than once in the same axis or button sections for a single same controller. If the index number is used multiple times only the last control specification is modelled. All previous models with the same index numbers will be lost.

### Label

The `label` subfield is optional. If the `label` subfield is omitted GCI uses the index number as the label. The `label` value is used by GCI when logging event messages to the Air Manager log file. 

When used it should specify a meaningful name for the control. A good practice is to use the label that is printed on the controller surface near the control, or a short description of the control if no printed label is available on the controller. The name must be enclosed in matching quotes `""`.

## Examples

### Object-Style Specification

Full and minimal examples. The order of the subfields is irrelevant. Documentary subfields are allowed.
~~~~
  "id": { "index": 4, "label": "Lever 2" }
  "id": { "label": "Lever 2", "index": 4, "comment": "Lever produces some jittery inputs in upper positions!" }

  "id": { "index": 4 }
~~~~

### Array-Style Specification _(Home version only)_

Full and minimal examples. The order [ index, label ] must be followed.
~~~~
  "id": [ 4, "Lever 2" ]

  "id": [ 4 ]
~~~~

### Simplified Specification _(Home version only)_
~~~~
  "id": 4
~~~~


