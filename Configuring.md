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
- To change menu location, you gonna edit the ``.rasi`` files located at ``~/.config/rofi/config``, You might need a little knowledge about rofi, Here's the [manpage](https://github.com/davatorium/rofi#manpage) but the only things you gonna change is the string: ``location:``.
- For polybar everthing is located at ``~/.config/polybar``, If you want to change the startup edit ``~/.config/polybar/launch.sh``, If you want to change the how update notify works edit ``~/.config/polybar/updates.sh``, For the modules edit ``~/.config/polybar/modules.ini`` but please read the [polybar wiki](https://github.com/polybar/polybar/wiki) if you don't know how polybar works same as the config ``~/.config/polybar/config.ini``. For the bluetooth go to this [Github repo](https://github.com/nickclyde/rofi-bluetooth) if you want to configuree it, And for the network edit ``~/.config/networkmanager-dmenu/config.ini`` and ``~/.config/networkmanager-dmenu/nmd.ini`` there's some comments in those files that helps you if you want to change something.

  Also there's some stuff you need to change and it's the brightness card, and network interface.

  For the network, You need to change with you own adapter interface:
  _line 146_ - For the wireless module

  _line 159_ - For the wired module

  To check your adapter interface type ``ip link`` in your terminal
  
  It should look like this:
  
  ```sh
  1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state   UNKNOWN mode DEFAULT group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
  2: enp9s0: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc mq state DOWN mode DEFAULT group default qlen 1000
    link/ether 00:21:70:9e:7e:0e brd ff:ff:ff:ff:ff:ff
  4: wlan0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP mode DORMANT group default qlen 1000
    link/ether 00:22:68:ae:5e:7d brd ff:ff:ff:ff:ff:ff
  ```

  For wireless it usually starts with ``wl``, For wired it usually starts with ``eno`` or ``eth``**

  _**Please refer to this [guide from polybar's wiki](https://github.com/polybar/polybar/wiki/Module:-network)**_

  For the backlight, You need to change this line with your card:
  
  _line 101_ - Change it with your card it's default to intel_backlight
  
  You can check your card by typing this on your terminal ``ls -1 /sys/class/backlight/``
  
  _**For setting your backlight refer to this [guide from archlinux wiki](https://wiki.archlinux.org/title/backlight), And for check this [guide from polybar too.](https://github.com/polybar/polybar/wiki/Module:-backlight)**_

- To change the keybinds if you don't like what is setup edit ``~/.config/sxhkd/sxhkdrc``, There some videos from YouTube on a guide on for to configure this. Also there some stuff you want to change:
  
  _line 6 - 7_ - If you want to change your terminal
  
  _line 30-31_ - If you want to change your browser or text editor
  
  _line 32-33_ - If you want to change your file manger
  
  _line 36-37_ - If you want to change your Terminal Apps