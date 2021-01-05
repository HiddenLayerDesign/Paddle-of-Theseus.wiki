# Configuration Mode
The `Configuration Mode` is a piece of software within the Paddle that allows the user to enable, disable, and edit any/all of the 7 stored configurations.

This page provides instructions for entering Configuration Mode, choosing settings in configuration Mode, reverting to default settings, and returning to Instrument mode. For more details about the configuration options and their meanings, please reference [Paddle Configuration Concepts](https://github.com/ChaseStewart/Paddle-of-Theseus/wiki/Paddle+Configuration+Concepts).

# Entering Configuration Mode
To enter Configuration Mode, hold all four touch buttons for more than seven seconds and then push in the rotary encoder. The encoder should change from the color for the current config to instead flash green and yellow about 4 times. The encoder color should briefly go off as the microcontroller reboots, and then again it should flash green and yellow repeatedly until the user starts a serial connection. 

**TODO ADD PICTURE**

## Starting a Serial Connection
Once the paddle is indicating that it is waiting for a serial connection (by flashing green and yellow endlessly), a user should be able to start up a serial connection to interact with the paddle. This connection will use the same USB-Micro cable that has been powering the board up to this point.

Depending on your operating system, there are several methods to connect to the paddle. 

### Windows
On Windows, the Paddle will connect via a COM port- you can see which one by hitting the `Windows button` and typing `Device Manager` to start the Device Manager Utility. Open the "Ports (COM & LPT)" dropdown, and you will see something like COM3. Note down the "COM#" value for the next step.

Once you have the COM port noted, you can use a program like the classic program [PuTTY](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html). Download the software, then find the `PuTTY` app (not any of the other similar programs like `PuTTYgen` or `Pageant`). Open PuTTY, then in the PuTTY window click `Connection Type -> Serial` (instead of its default `SSH`). The top input form changes to `Serial Line` with a value of `COM1`; change the `COM1` to the value you had noted. Then click `Open` at the bottom. If you see text including `Paddle of Theseus Config: Type 'help' to get help`, then proceed to `Interacting with the Menu`

### Linux/OSX
TODO 

## Interacting with the Menu
After connecting, the Configuration Mode Menu presents users with the following prompt.
```
*** Paddle of Theseus Configuration Mode, Version 0.10.0 ***
Usage: Type "help" and then `Enter` key to get help
For all commands that take values, type "command=VALUE" and then `Enter` key
Paddle>
```
You can now type into the PuTTY Window using your keyboard. The next thing you may wish to do is to type `"help"` followed by the `Enter` key. If you do this at any time, you can see the usage text below.

## Help text

The usage text displayed below tells you all the commands you can run in the Configuration Menu. Just like you did with `"help"`, you can enter a command by typing in the text on the left of the vertical bar, such as `"about", "all_config", "defaults", "exit", and "help"`, and then hitting `Enter` to send the command to the Paddle. The paddle should then tell you via text whether there was an error or whether it applied your command. For commands that need settings, such as `"enable", "color", "root", "mode", "offset1", "offset2", "offset3"`, enter `command=<value>`. If <value> is a number, enter a whole number directly after the equals sign, such as `offset1=3`. Otherwise, if <value> is text, enter one of the acceptable words for that command in ALLCAPS directly after the equals sign, such as `color=YELLOW`.

More information on all of the commands follows the listing of the commands starting just below. For more technical details about what the configuration options mean, as well as which options are available for each command, again please reference [Paddle Configuration Concepts](https://github.com/ChaseStewart/Paddle-of-Theseus/wiki/Paddle+Configuration+Concepts/#Detailed-Descriptions).
```
#Paddle User Commands:
#       about      | get information about the paddle, format is `about`
#       all_config | print all stored configuration, format is `all_config`
#       enable     | enable or disable this color, format is `enable=TRUE`
#       color      | select color, command format is `color=CYAN`
#       root       | set root note of scale, format is `root=A`
#       mode       | set mode, format is `mode=MAJOR`
#       offset1    | set button1 offset for this color, format is `offset1=3`
#       offset2    | set button2 offset for this color, format is `offset2=5`
#       offset3    | set button3 offset for this color, format is `offset3=7`
#       control    | set MIDI control change CC index for this color, format is `control=17`
#       defaults   | reset all MIDI configs to default, format is `defaults`
#       exit       | exit this menu and reboot, saving all settings. Format is `exit`
# Reload character: /
# Comment character: #
# Delimiters: = :,      \/|
# Internal Commands:
#       U
#       X
#       ?
#       help
#       echo (on/off)
#       echox (on/off)
#       errors (on/off)
Paddle>
```
* about - Display information including version #, author, and Git repository.
* all_config - Display current color, and whether each color configuration is enabled- if enabled, print all config settings for a given color.
* enable - Set enable to FALSE for current color using `enable=FALSE` to skip this color/configuration completely.
* color - Set the configuration to-be-edited using a command like `color=GREEN`. The following commands `["enable", "root", "mode", "offset1", "offset2", "offset3", "control"]` all apply to the current color. **The default for this value upon entering the Configuration Mode is `"BLUE"`.**  
* root - Set the root note for current color using `root=C#`. This sets the root of the scale for this configuration.
* mode - Set the mode for the current color using `mode=MAJOR`. This sets the mode of the scale for this configuration.
* offset1 - Set the number of steps **in the scale** between button_0 and button_1 for the current color using `offset1=3` 
* offset2 - Set the number of steps **in the scale** between button_0 and button_2 for the current color using `offset2=5`
* offset3 - Set the number of steps **in the scale** between button_0 and button_3 for the current color using `offset3=7`
* control - Set the MIDI CC command index to an integer value using `command=15`. This affects what setting is changed when one twists the light-up rotary encoder. Some understanding of MIDI protocol may be required to get the most of this configuration option. 
* defaults - Reset all configuration back to the defaults specified in [Paddle Configuration Concepts](https://github.com/ChaseStewart/Paddle-of-Theseus/wiki/Paddle+Configuration+Concepts).
* exit - Reboot the paddle back into Instrument Mode. All settings are saved right when they are entered.

# Exiting Configuration Mode
To exit Configuration Mode, you can type the `exit` command, or unplug the USB-Micro cable. As mentioned, configuration changes are saved right at the point that they are changed. **Do NOT do this right while submitting commands to the menu**.

# Quirks, Gotchas, and Observations
* The backspace key does NOT currently work with the Configuration Menu, despite appearing that it will. If you mis-type, you need to re-enter the full command, no matter what backspace seems to do.