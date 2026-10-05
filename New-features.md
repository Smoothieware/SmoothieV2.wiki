# Lathe Mode
_(This presumes the lathe has been fitted with a rotary encoder hooked up to the spindle, generally a 1024 to 2000 PPR resolution encoder is required)_

This module adds the G33 Knnn gcode which will move the lathe Z axis in sync with the spindle/chuck, the K parameter is the mm per revolution the Z axis should move.
An optional Znnn parameter can be used which will specify how far the Z axis should move in sync with the spindle.
If Z is not specified the Z axis will move until told to stop (issuing a control Y will do this).

If an index pin had been defined for the Encoder then the Z will start moving when the index pulse is received, this means that the leadscrew can be resynchronized with the spindle even after they have moved independently.

There is an additional ELS module which can display RPM and other data to a TM1638 display, and can also setup some of the "Electronic Lead screw" type functions found on many Opensource projects like Clough42. (Work in Progress).

## Threading and/or turning modes
There are several ways to do threading with the Lathe module depending on how the lathe is setup. Note that all require that the lead screw is engaged at all times.

1. Fully automated. If the X axis is also controlled by a stepper motor and the encoder has an index pulse then a threading cycle can be used which is a stream of gcode that positions the X and Z to a start position, issues a synchronous G33 Knnn Znnn which will cut the initial thread of nnn length, then stop, issue a G0 Xnnn command to move the tool away, issue a G0 Znnn to move back to the start position (or slightly further then back to take up backlash), issue G0 Xnnn to move the cutter back in, then G33 again etc until the thread is cut. This requires an index pulse so that the spindle and leadscrew can be resynchronized between cuts.

2. Semi automated. If the X axis is manual but the encoder has an index pulse, then a similar cycle can be used as above, but the X axis needs to be manually set each cycle.

3. Manual. If the encoder has no index pulse then the lead screw needs to be moved via the spindle rotation otherwise it will get out of sync. In this case you would position the carriage at an initial known Z position. the X would be set to the required cutting depth, and G33 Knnn is issued, the user then needs to manually stop the spindle when the length of thread is cut, this will stop the Z as well, then the X is manually wound out, then spindle is started up in reverse to get the cross slide back to the starting position and the spindle is stopped, then X is wound in to the new depth, and the spindle started up in the forward direction. This method never disengages the lead screw and the spindle is used to move the carriage back and forward so never loses sync with the lead screw.


# Button Box
This module is a limited version of the Switch module, but can handle matrix style keypads in additional to buttons. Mainly used to define macros that are gcodes defined to be executed on the press of a button (or keypad). Press and release can be handled and examples show using a button being used to jog an axis while being held down and stopping when released.
There are some special commands that can be specified in a button box command...

1. KILL - will issue an immediate kill
2. SUSPEND - will suspend the current job, or resume if it is already suspended (toggles)
3. $J STOP - will stop a continuous jog issued with $J -c ...

# MPG
This module allows a rotary encoder to be hooked up to two spare pins and directly control a stepper motor, where each click of the encoder is one step. Multiple encoders can be configured to control different axis.

# Slaved axis
Support for axis that have dual actuators (usually Z on 3d printers and Y on CNC machines), has been added for the internal TMCxxx drivers only. For instance the 4th motor driver can be connected to the second stepper motor of a dual Y axis system and configured to be a slave of the primary Y axis stepper. This would mean that the A axis would not be usable and any gcodes telling the A axis to move would be ignored. Currently the motors would need to be identical and have the same microsteps and steps/mm and most other settings would also need to be the same. Whenever Y is moved both motors would step the exact same number of steps. (In V1 this would be done by running the motors in parallel off the same motor driver, and this is still encouraged if the driver can handle the current of two motors).
One advantage of running a slaved motor is that special commands can be used to move the slaved motor only, in order to align it. Once aligned an endstop can be added for the slaved actuator, and the offset between the two endstops can be determined. Then another special command can be issued to home just the slaved actuator, (after the Y axis itself has been homed) then apply the offset to make the two actuators synchronized and aligned. Generally this is only needed to be done when the two actuators get out of alignment, which does not usually happen once they have been initially aligned, however when the motors lose power they may slip out of synch by a few microsteps each time.

For example presume the Y axis has two actuators and the slaved actuator is on the A axis...
1. Manually align the X gantry to be square to the Y axis frame. (There are many ways to do this).
2. home the Y axis in the normal way (`$H`)
3. move the endstop on the slaved actuator so it just triggers then move back a tad (less than 10mm).
4. Issue `G28.7 Y0` this will move the slaved actuator until it triggers the endstop, and it will report how far it moved (say 1.3mm)
5. Set the trim for the Y axis to 1.3 by issuing `M666 Y1.3` then optionally save with `M500`
6. To test rehome all axis, then issue `G28.7 Y1` this will home the slaved axis then move it back the offset found in the y trim value saved above. Recheck for the X gantry perpendicularity to the Y frame.

**NOTE** that if using external drivers you simply wire the step/dir/en for both in parallel, there would be no need to slave the axis in firmware, even if it were supported.

# UARTS
There are two sets of pins available that can be used either as another UART console or as a target for an echo command.

* channel 0 is uart3 on pins PB11, PB8
* channel 1 is uart4 on pins PH14, PB9

To use as a console set this in the config.ini...

    [uart console]
    enable = true
    console = true
    channel = 1
    baudrate = 115200
    bits = 8
    stop_bits = 1
    parity = none

To use as a target for `echo -1` use this...

    [uart console]
    enable = true
    console = false
    channel = 1
    baudrate = 115200
    bits = 8
    stop_bits = 1
    parity = none

then the command `echo -1 hello world` will write hello world to the enabled auxiliary uart. This can be used in switch and button-box commands.

# G30 in GRBL mode

If in config.txt `[motion control] nist_G30 = true` and in grbl mode:

1. G30 does the NIST standard of moving to a predefined position which can be set with G30.1
2. Issuing G30 when G30.1 has not been called gives an error. 
3. G30.1 can only be called if all the axis have been homed, and only homable axis are saved.
4. **NOTE** G30 (and G28) differ from Linuxcnc in that any axis specified are relative moves, and all saved axis are moved afterwards.
5. $P will always do the simple probe even when not in grbl mode
6. G30 P1 ... will still do the simple zprobe with the other arguments allowed with G30 probe

# ed line editor

This implements the very old ecce line editor to allow simple editing of text files (like config.ini). This editor is really quirky
I'd prefer a better editor, but this was the only one that I could find that did not try to read the entire file into memory which
would be a problem. Type %h to get help, %c saves the file to the specified outfile. As you have to specify the input file and output file
you will need to delete the original file with rm and then rename the new file using mv (once you are happy the editing session was successful).

Once you go past a line you can not go back very far due to it only reading in lines that it needs in a small buffer.

A common sequence is to find a string then replace it with something else.

For instance to uncomment the line #default_power ...

    `f/#default_power/`
    `s/default_power/`

You can move forward lines with m and back with m-1 (but only so far)
The manual can be found here https://history.dcs.ed.ac.uk/archive/apps/ecce/hmd/ldsecce.html

# Network
The network is much more stable now than in V1 and uses a proper TCP stack.
* A full FTP server is included which works well with filezilla and most ftp clients. 
* The web server now supports websockets and uses them to talk to the smoothieboard.
* There is also an NTP client to set the realtime clock from a time server.
* A semi-telnet Shell is also enabled

# Recent updates

* Improved Lathe support and ELS (Electronic leadscrew)
* Subroutines support like Linuxcnc o commands
  * o xxx sub - to create a subroutine
  * o xxx call - to execute a subroutine
* Line editing mode, Readline editing capability with history
  * use the command **le** to enter line editing mode, most readline keys are implemented
  * Use control-D to exit line editing mode
  * Note that unlike in normal mode, when in line editing mode typed characters are echoed back
  * history is recalled with up and down arrow keys, but all history is lost on reboot
* DRO support for 7 segment LEDS using MAX7219 drivers, make a display that can show current XYZ (ABC) positions on nice big led displays. Two connection modes are supported. cascaded modules or a cs per module.
* Added Fault inputs to button box
* Added direct MPG control of axis
* Feed hold and cycle start, ! and ~ causes instant pause (with some deceleration to avoid step loss)
* Backlash compensation

