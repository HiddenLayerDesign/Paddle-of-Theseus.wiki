# Overview
The Paddle of Theseus holds up to seven configurations, one for each color expressed on the RGB Illuminated Rotary Encoder. While the paddle is running in instrument mode, all enabled configurations can be toggled by pressing in the rotary encoder; only one configuration can be enabled at a time. Each configuration holds a different set of the options provided in the [Configuration Options](https://github.com/ChaseStewart/Paddle-of-Theseus/wiki) below.

This page is solely concerned with providing a model of the saved configuration system, the user guide for the [Configuration Tool](https://github.com/ChaseStewart/Paddle-of-Theseus/wiki) is on a separate page.

## Configuration Options
The totality of configuration options and their data types are listed below. Each configuration out of the total `["GREEN", "CYAN", "BLUE", "PURPLE", "RED", "YELLOW", WHITE]` holds a copy of the same fields enumerated in "GREEN" below.
```
[
   "GREEN":
   {
      "enable": boolean,
      "root": string,
      "mode": string,
      "offset1": integer,
      "offset2": integer,
      "offset3": integer,
      "control": integer
   },
   "CYAN":
   {
      ...
   },
   "BLUE":
   {
      "..."
   },
   "PURPLE":
   {
      "..."
   },
   "RED":
   {
      "..."
   },
   "YELLOW":
   {
      "..."
   },
   "WHITE":
   {
      "..."
   }
]
```
### More Information for each 
* **Enabled** - `True` == this configuration can be selected, else if `False`, this configuration cannot be selected during Instrument Mode, and will be skipped.
* **Scale** - the root of the scale for this configuration, only one can be selected. Allowable options are `{"A, "A#", "B", "C", "C#", "D", "D#", "E", "F", "F#", "G", "G#"}`. These these values correspond to MIDI notes in range `[24-36]`, where `"A"==24`, `"A#"==25`, `"B"==26`, etc.
* **Mode** - the musical Mode to go with the key, only one can be selected. Allowable options are `{"MAJOR", "MINOR", "MIXOLYTIAN", "DORIAN"}`. These control the half- and whole- steps taken to progress through the MIDI scale from the root note.
* **Offset1** - The number of steps *in the scale* between button0 and button1.
* **Offset2** - The number of steps *in the scale* between button0 and button2.
* **Offset3** - The number of steps *in the scale* between button0 and button3.
* **Control** - Value to be passed to a [usbMIDI.sendControlChange](https://www.pjrc.com/teensy/td_midi.html)'s "control" field. This is limited only by the capabilities/ interpretation of the MIDI sink. _WARNING: On the other hand, this feature will likely require some understanding and/or explicit configuration of your MIDI sync to work._

## Default Options
By default, the following configuration is applied. As noted below, this default configuration can be reapplied using the `default` command in the Configuration Menu.
```
BLUE: 
  enable: True
  root: C
  mode: MAJOR
  offset1: 3
  offset2: 5
  offset3: 7
  control: 20
CYAN:
  enable: True
  root: G
  mode: MAJOR
  offset1: 3
  offset2: 5
  offset3: 7
  control: 20
GREEN:
  enable: True
  root: C
  mode: MINOR
  offset1: 3
  offset2: 5
  offset3: 7
  control: 20
PURPLE:
  enable: True
  root: G
  mode: MINOR
  offset1: 4
  offset2: 5
  offset3: 7
  control: 20
RED:
  Enabled: True
  Scale: E
  Mode: MIXOLYTIAN
  Button1Offset: 4
  Button2Offset: 5
  Button3Offset: 7
  MIDI CC channel: 20
YELLOW:
  Enabled: True
  Scale: E
  Mode: DORIAN
  Button1Offset: 4
  Button2Offset: 5
  Button3Offset: 7
  MIDI CC channel: 20
WHITE:
  Enabled: True
  Scale: C#
  Mode: DORIAN
  Button1Offset: 4
  Button2Offset: 5
  Button3Offset: 7
  MIDI CC channel: 16
```

## Configuration Menu
The _Configuration Menu_ is a tool built into the program running on the Paddle that allows the user to change these settings. Configuration changes are saved in EEPROM and will persist across reboots and through connecting/disconnecting power.