\This page is dedicated to the configuration of **rc.sh(5)** and tips on how to use it.

The **rc.sh(5)** file shall be located at `$HOME/.glass/rc.sh` and has to have the execute permission bit set.\
→ _This is done with `chmod +x ~/.glass/rc.sh`_\

**rc.sh(5)** serves to set up the user's environment according to their needs, it is a simple shell script ran by `/bin/sh`.\
Glass runs rc.sh after reading [glass.conf(5)](https://github.com/vpabjan/glass/wiki/Configuring-with-glass.conf(5)) (if it is told so). 

Example usages of **rc.sh** include:
- Setting wallpapers
- Running bars/panels
- Running compositors
- Running a policy agent (important for proper experience!)
- Running notification daemons
- Setting keyboard layouts

## An example configuration
```sh
#!/bin/bash

# Kill what shouldn't be running
pkill dunst
pkill lxqt-policykit-agent
pkill picom
pkill polybar

# Flush log file
rm -rf ~/.glass/log
touch ~/.glass/log

# Set a nice wallpaper :)
feh --bg-scale ~/path/to/wallpaper

# Launch a polkit agent (this is important as for when GUI apps require higher permissions)
lxqt-policykit-agent &

# Launch our beautiful bar
polybar &

# Launch a compositor for the eye candy
picom &

# Launch a notification daemon so we don't miss anything
dunst &

# Set up keyboard map (US and CZ here, customize to your need, if you use the US xkbmap this isn't necessary)
setxkbmap -layout us,cz -variant ,qwerty -option grp:alt_shift_toggle

```