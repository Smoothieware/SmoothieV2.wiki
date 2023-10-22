# Lathe Mode
_(This presumes the lathe has been fitted with a rotary encoder hooked up to the spindle, generally a 1024 to 2000 PPR resolution encoder is required)_

This module adds the G33 Knnn gcode which will move the lathe Z axis in sync with the spindle/chuck, the K parameter is the mm per revolution the Z axis should move.
An optional Znnn parameter can be used which will specify how far the Z axis should move in sync with the spindle.
If Z is not specified the Z axis will move until told to stop (issuing a control Y will do this).

If an index pin had been defined for the Encoder then the Z will start moving when the index pulse is received, this allows threading to be done without needing a thread dial.

There is an additional ELS module which can display RPM and other data to a TM1638 display, and can also setup some of the "Electronic Lead screw" type functions found on many Opensource projects like Clough42. (Work in Progress).


# Button Box
This module is a limited version of the Switch module, but can handle matrix style keypads in additional to buttons. Mainly used to define macros that are gcodes defined to be executed on the press of a button (or keypad). Press and release can be handled and examples show using a button being used to jog an axis while being held down and stopping when released.

# MPG
This module allows a rotary encoder to be hooked up to two spare pins and directly control a stepper motor, where each click of the encoder is one step. Multiple encoders can be configured to control different axis.
