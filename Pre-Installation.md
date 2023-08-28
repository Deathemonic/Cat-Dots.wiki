# Dependencies

| Packages                                                                                      |  Use                    | 
| --------------------------------------------------------------------------------------------- |  ---------------------  | 
| [bspwm](https://github.com/baskerville/bspwm)                                                 |  Window Manager         | 
| [sxhkd](https://github.com/baskerville/sxhkd) or [swhkd](https://github.com/waycrate/swhkd)   |  Keybinds               | 
| [alacritty](https://github.com/alacritty/alacritty)                                           |  Terminal               | 
| [picom](https://github.com/fdev31/picom)                                                      |  Compositor             | 
| [rofi](https://github.com/davatorium/rofi)                                                    |  Menu                   | 
| [dunst](https://dunst-project.org/)                                                           |  Notification           |
| [libnotify](https://github.com/GNOME/libnotify)                                               
| [polybar](https://github.com/polybar/polybar)                                                 |  Panel                  |
| [zscroll](https://github.com/noctuid/zscroll)                                                 |  Text Scrolling         |
| [i3lock-color](https://github.com/Raymo111/i3lock-color)                                      |  Lockscreen             |
| [x11](https://wiki.archlinux.org/title/xorg)                                                  |  Display Server         |
| [feh](https://feh.finalrewind.org/)                                                           |  Wallpaper Manager      |
| [brightnessctl](https://github.com/Hummer12007/brightnessctl)                                 |  Brightness Controller  |
| [imagemagick](https://www.imagemagick.org)                                                    |  Image Processing       |
| [yad](https://github.com/v1cont/yad)                                                          |  Dialog                 |
| [xclip](https://github.com/astrand/xclip)                                                     |  Clipboard              |
| [maim](https://github.com/naelstrof/maim)                                                     |  Screenshot             |
| [ffmpeg](https://github.com/FFmpeg/FFmpeg)                                                    |  Screenrecord           |
| [gpick](https://github.com/thezbyg/gpick)                                                     |  Color Picker           |
| [gnome-polkit](https://wiki.archlinux.org/title/Polkit#Installation)                          |  Passwords              |
| [xdg-utils](https://www.freedesktop.org/wiki/Software/xdg-utils)                              |  XDG Tools              |
| [xdg-user-dir](https://wiki.archlinux.org/title/XDG_user_directories)                         |  User Directories       |
| [xsettingsd](https://codeberg.org/derat/xsettingsd)                                           |  Live Theming           | 
| [networkmanager](https://wiki.archlinux.org/title/NetworkManager)                             |  Networking             |
| [python3.10+](https://www.python.org)                                                         |  Scripts                |
| [gobject-introspection](https://gitlab.gnome.org/GNOME/gobject-introspection)                 |  Gobject                |
| [pygobject](https://pygobject.readthedocs.io)                                                 |  Python Gobject         |
| [playerctl](https://github.com/altdesktop/playerctl)                                          |  Media Controller       |
| [pamixer](https://github.com/cdemoulins/pamixer)                                              |  Audio Controller       |
| [pipewire](https://wiki.archlinux.org/title/PipeWire)                                         |  Audio                  |
| pipewire-pulse
| pipewire-alsa
| wireplumber
| [gtk3](https://www.gtk.org/)                                                                  |  Theming                |
| [gtk4](https://www.gtk.org/) 
| gtk-engine-murrine
| gnome-themes-extra 

**Optional Dependencies**

| Dependencies        | Packages                                                                     |
| ------------------- | ---------------------------------------------------------------------------- |
| Music Daemon        | [MPD](https://wiki.archlinux.org/title/Music_Player_Daemon)                  |
| MPD Client          | [ncmpcpp](https://git.janouch.name/p/nncmpp/)                                |
| Mpris Daemon        | [mpdris2](https://github.com/eonpatapon/mpDris2)                             |

### Full Dependencies from the installation script (AUR)
___bspwm sxhkd \
    polybar rofi zsh alacritty picom-ftlabs-git dunst \
    gtk3 gtk4 gtk-engine-murrine gnome-themes-extra \
    pipewire pipewire-alsa pipewire-pulse pipewire-jack wireplumber alsa-utils pamixer \
    feh brightnessctl bluez-utils i3lock-color \
    yad xclip stalonetray maim gpick imagemagick ffmpeg \
    nerd-fonts-jetbrains-mono ttf-jetbrains-mono ttf-sarasa-gothic ttf-roboto \
    mpd mpdris2 ncmpcpp playerctl zscroll-git \
    polkit-gnome xfce4-power-manager \
    libnotify notify-send-py \
    xdg-utils xdg-user-dirs xdo xsettingsd \
    python3 pypy3 python-gobject___


# Fonts
It important to install the required font for this installation or else it might look weird like Font Icons
## Installing Fonts
You need this following Fonts:
* Normal Fonts
  * [Roboto](https://fonts.google.com/specimen/Roboto)
* Mono Fonts
  * [Jetbrains Mono](https://www.jetbrains.com/mono/)
* Nerd Fonts
  * [Jetbrains Mono Nerd Font](https://www.nerdfonts.com/font-downloads)
* Gyphs Fonts
  * [Phosphor Icons](https://phosphoricons.com)
* CJK Fonts (Optional)
  * [Sarasa Gothic](https://github.com/be5invis/Sarasa-Gothic)

  or

  * [Noto CJK](https://github.com/notofonts/noto-cjk)


## Note
You must enable UTF-8 encoding or else icon fonts won't work but most distros already enable it at default