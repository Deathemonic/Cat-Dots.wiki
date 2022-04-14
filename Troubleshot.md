# Fixes

## Fonts not showing
Please install the necessary [fonts](https://github.com/Deathemonic/Cat-Dots/wiki/Pre-Installation#fonts)

## Icon Fonts not showing
Install the Nerd Fonts provided [here](https://github.com/Deathemonic/Cat-Dots/wiki/Pre-Installation#fonts), if it doesn't work install Font Awesome

## Icon Fonts are mess up
Uninstall any extra icon fonts like material or font awesome

## Icon Fonts are mess up in Rofi Powermenu
Edit ``$HOME/.config/rofi/bin/powermenu`` and follow the comments for a fix

## Resolution is mess up
The dotfiles are configured in 1080x800 so if you in counter miss placed stuff it's recommend to edit Dunst ``$HOME/.config/dunst/dunstrc``, Polybar ``$HOME/.config/polybar/config.ini``, Rofi (you need to individually edit the .rasi files in ``$HOME/.config/rofi/config``)