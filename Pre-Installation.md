# Dependencies
First you need a Operating System, I recommend [Archcraft](https://archcraft.io) because it has pre installed packages so you won't go to the hassle of installing dependencies and installing [Arch Linux](https://archlinux.org) plus some configuration works best on that OS. Or you can use [Manjaro](https://manjaro.org), [Arco](https://arcolinux.com), [Pop OS](https://pop.system76.com/), [Gento](https://www.gento.org), or [Arch Linux](https://archlinux.org) it doesn't matter

You need to install this dependencies manually if your not in [Arch Linux](https://archlinux.org), If you are this will automatically install this for you in the [install script](https://github.com/Deathemonic/Cat-Dots)

**Needed Dependencies**

| Dependencies    | Packages                                                                    |
| --------------- | --------------------------------------------------------------------------- |
| WM              | [bspwm](https://github.com/baskerville/bspwm)                               |
| Keybinds        | [sxhkd](https://github.com/baskerville/sxhkd)                               |
| Terminal        | [kitty](https://github.com/kovidgoyal/kitty)                                |
| Shell           | [zsh](https://wiki.archlinux.org/title/zsh) and [omz](https://ohmyz.sh/)    |
| Compositor      | [Picom](https://github.com/ibhagwan/picom-ibhagwan-git)                     |
| Launcher        | [Rofi](https://github.com/davatorium/rofi)                                  |
| Notification    | [Dunst](https://dunst-project.org/)                                         |
| Bar             | [Polybar](https://github.com/polybar/polybar)                               |
| Lockscreen      | [i3lock-color](https://github.com/Raymo111/i3lock-color)                    |

**Other Dependencies**

| Dependencies        | Packages                                                                     |
| ------------------- | ---------------------------------------------------------------------------- |
| Display Server      | [Xorg](https://wiki.archlinux.org/title/xorg)                                |
| Theming (GTK)       | [GTK3](https://www.gtk.org/)                                                 |
| Audio (Pulse)       | [Pulseaudio](https://wiki.archlinux.org/title/PulseAudio)                    |
| Audio (Alsa)        | [Alsa](https://wiki.archlinux.org/title/Advanced_Linux_Sound_Architecture)   |
| Brightness          | [brightnessctl](https://github.com/Hummer12007/brightnessctl)                |
| Volume              | [volumectl](https://github.com/vially/volumectl)                             |
| Bluetooth           | [bluez](https://wiki.archlinux.org/title/bluetooth)                          |
| Bluetooth Rofi      | [rofi-bluetooth](https://github.com/nickclyde/rofi-bluetooth)                |
| Image Viewer        | [feh](https://feh.finalrewind.org/)                                          |
| Network Dmenu       | [networkmanager-dmenu](https://github.com/firecat53/networkmanager-dmenu)    |
| Password Promt      | [gnome-polkit](https://wiki.archlinux.org/title/Polkit#Installation)         |
| Music Daemon        | [MPD](https://wiki.archlinux.org/title/Music_Player_Daemon)                  |
| MPD Client          | [ncmpcpp](https://git.janouch.name/p/nncmpp/)                                |
| Super Key           | [ksuperkey](https://github.com/hanschen/ksuperkey)                           |

**Extra Dependencies**
+ **Extra GTK Dependencies** 
  * [gnome-themes-extra](https://gitlab.gnome.org/GNOME/gnome-themes-extra)
  or
  * [gnome-themes-standard](https://github.com/cosimoc/gnome-themes-standard)
  * [Murrine Engine](https://wiki.ubuntu.com/Artwork/Documentation/Murrine)
+ **Extra Pulseaudio Dependencies**
  * [pulseaudio-alsa](https://archlinux.org/packages/?name=pulseaudio-alsa)
  * [pulseaudio-bluetooth](https://archlinux.org/packages/?name=pulseaudio-bluetooth)
+ **Extra Alsa Dependencies**  
  * [alsa-utils](https://archlinux.org/packages/?name=alsa-utils)

### Full Dependencies from the installation script (AUR)
___bspwm-git sxhkd-git polybar-git rofi zsh kitty picom-ibhagwan-git dunst gtk3 gtk-engine-murrine gnome-themes-extra alsa alsa-utils feh volumectl brightnessctl bluetoothctl i3lock-color ksuperkey sddm rofi-bluetooth-git yad networkmanager-dmenu-git cava nerd-fonts-jetbrains-mono ttf-jetbrains-mono ttf-iosevka ttf-iosevka-nerd xclip pulseaudio pulseaudio-alsa pulseaudio-bluetooth xbrightness xcolor mpd ncmpcpp mpc zathura polkit-gnome xfce4-power-manager viewnior maim___

## Note
I won't provide specific installation of the packages of every distro, Also **Other Dependencies** are still needed, For missing dependencies in the list please summit a [issue](https://github.com/Deathemonic/Cat-Dots/issues), The **Optional Dependencies** is on the [Post-Installion](https://github.com/Deathemonic/Cat-Dots/wiki/Post-Installation) page

# Fonts
It important to install the required font for this installation or else it might look weird like Font Icons
## Installing Fonts
You need this following Fonts:
* Normal Fonts
  * [Jetbrains Mono](https://www.jetbrains.com/mono/)
  * [Iosevka](https://github.com/be5invis/Iosevka)
* Nerd Fonts
  * [Jetbrains Mono Nerd Font](https://www.nerdfonts.com/font-downloads)
  * [Iosevka Nerd Font](https://www.nerdfonts.com/font-downloads)
* Optional
  * [Font Awesome](https://fontawesome.com)
  * [Material Font](https://developers.google.com/fonts/docs/material_icons)

## Note
You must enable UTF-8 or else icon fonts won't work but most distros already enable it at default