This guide describes how to set up a raspberry pi in kiosk mode by using only Raspbian Lite (latest at the time of writing is Stretch).
# Raspbian
1. Download [Raspbian Lite](https://www.raspberrypi.org/downloads/raspbian/)
2. Burn Raspbian-image onto sd-card with the program of your choice. I recommend [Etcher](https://etcher.io/).
## (Optional) [Set up Wifi and ssh ](https://github.com/Menturan/linux-help/wiki/Raspberry-Pi-headless-wifi-&-ssh-setup)
# xinit
Raspbian Lite dosent come with a display server installed so we have to install one. X is a superb and popular choice.
```sudo apt install xinit x11-xserver-utils```

# matchbox
Some programs doesn’t require a window manager but most do. There are a number to choose from. I choose _matchbox_ because it was described in another tutorial and it did the job for me. [Feel free to choose whatever you want](https://wiki.archlinux.org/index.php/Window_manager#List_of_window_managers). 
```sudo apt install matchbox```
## Start matchbox with xinit
~/.xinitrc
```
#!/bin/sh

# /etc/X11/xinit/xinitrc
#
# global xinitrc file, used by all X sessions started by xinit (startx)

# invoke global X session script
echo "Running pi .xinitrc..."
# . /etc/X11/Xsession
export DISPLAY=:0
xset -dpms # disable DPMS (Energy Star) features.
xset s off # disable screen saver
xset s noblank # don’t blank the video device
matchbox-window-manager -use_cursor no
```