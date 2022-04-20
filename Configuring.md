## How to configure
The configs are located at ``~/.config/``.
- If you don't like the color palette you can change it to another one. Here's the configs you might want to edit if you want to change color palatte:
  
  ``~/.config/kitty/colors.conf`` - Terminal Colors
  
  ``~/.config/polybar/colors.ini`` - Top Bar Colors

  ``~/.config/rofi/config/colors.rasi`` - Menu Colors
  
  ``~/.config/cava/config`` - Visualizer Colors
  
  ``~/.config/zathura/colors`` - PDF / Book Viewer Colors
  
  ``~/.config/dunst/dunstrc`` - Nofication Colors (Colors located at _line 15 - 16_ and _line 43 -57_)
  
  ``~/.Xresources.d/colors`` - Xresource Colors
  
- To change how many workspaces you want, Change the ``~/.config/bspwm/bspwmrc`` at _line 45_.
- To change menu location, you gonna edit the ``.rasi`` files located at ``~/.config/rofi/config``, You might need a little knowledge about rofi, Here's the [manpage](https://github.com/davatorium/rofi/blob/next/doc/rofi-theme.5.markdown) but the only things you gonna change is the string: ``location:``.
- For polybar everthing is located at ``~/.config/polybar``, If you want to change the startup edit ``~/.config/polybar/launch.sh``, If you want to change the how update notify works edit ``~/.config/polybar/updates.sh``, For the modules edit ``~/.config/polybar/modules.ini`` but please read the [polybar wiki](https://github.com/polybar/polybar/wiki) if you don't know how polybar works same as the config ``~/.config/polybar/config.ini``. For the bluetooth edit this ``/usr/bin/rofi-bluetooth``, And for the network edit ``~/.config/networkmanager-dmenu/config.ini`` and ``~/.config/networkmanager-dmenu/nmd.ini`` there's some comments in those files that helps you if you want to change something.

  Also there's some stuff you need to change if the wifi, battery, or brightness doesn't show in your polybar
  
  Edit the ``system.ini`` from ``~/.config/polybar/system.ini`` there's some comments to guide you in the file 
  
  For Ethernet and Wifi are both activated, If you want to disable wifi and just want ethernet edit ``~/.config/polybar/config.ini`` in _line 17_ and remove the word ``network``, And if you want to disable ethernet and just want wifi edit the same file in the same line and remove the word ``ethernet``, If you want to disable both just remove both words.
 
  Same goes for other modules just remove some words in _line 15-17_

- To change the keybinds if you don't like what is setup edit ``~/.config/sxhkd/sxhkdrc``, There some videos from YouTube on a guide on for to configure this. Also there some stuff you want to change:
  
  _line 6 - 7_ - If you want to change your terminal
  
  _line 30-31_ - If you want to change your browser or text editor
  
  _line 32-33_ - If you want to change your file manger
  
  _line 36-37_ - If you want to change your Terminal Apps