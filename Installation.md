## Quick Note
My dotfiles are configured at _**``1280x800 resolution 96x 96 dpi``**_, You might have to configure some stuff if you have a custom resolution but most case it just this doesn't effect if you see like fonts miss placed or some stuff miss place if you in counter those problems please summit a [issue](https://github.com/Deathemonic/Cat-Dots/issues)

# Quick and Easy Method
To install the dots you need to download the ``install.sh`` in the [release](https://github.com/deathemonic/cat-dots/releases), and after that open up your terminal and make sure you cd in the directory where the downloaded file is located and then copy and paste this command in your terminal
```sh
chmod +x install.sh
./install.sh
```
After that there should should text output if it says **done** the installation is done.

**The installer will automatically install some dependencies packages including fonts**

**I recommend going to [Post-Installation](https://github.com/Deathemonic/Cat-Dots/wiki/Post-Installation) for extra configurations**
# Manual Method
This useful if you want to install a specific config, First make a directory on where to put your files like ``~/.dotfiles`` or anything you can name it whatever you want and then go to that directory you just created and clone the repo by opening your terminal and cd to the directory you made, after copy and paste this command in your terminal
```sh
git clone https://github.com/deathemonic/cat-dots.git
``` 
And press enter it should download the repo after that you can cd to the repo and you can manually copy the config in your configuration folder
## Manual Copy
First you might need a backup this is in case you don't like the dotfiles and you want to change it back or if you made a mistake  and you want to revert back

The things you might want to backup are:
- ``~/.config/bspwm/bspwmrc``
- ``~/.config/sxhkd/sxhkdrc``
- ``~/.config/polybar/*``
- ``~/.config/rofi/*``
- ``~/.config/kitty/*``
- ``~/.config/dunst/*``
- ``~/.config/picom.conf``
- ``~/.zshrc``
- ``~/.Xresources``
- ``~/.vimrc``
- ``~/.local/bin/*``
- ``~/.ncmpcpp/config`` or ``~/.config/ncmpcpp/config``
- ``~/.mpd/mpd.conf`` or ``~/.config/mpd/mpd.conf``
Make sure put them into a backup folder

There's also some other configs need to be backup but they all depending that if they already exist in your computer
- ``~/.config/cava/*``
- ``~/.config/networkmanager-dmenu/*``
- ``~/.config/nvim/*``
- ``~/.config/spicetify/Themes/Dribbblish/color.ini``
- ``~/.config/zathura/*``
- ``~/.startpage/*``
- ``~/.Xresources.d/*``

After this manually copy the files to their location

There are folder names to the cloned repo this will guide you where to put the folder
```sh
$ ls
config  fonts  home  local
$
```
The ``config`` folder contains all of the configurations and all of those are put in ``~/.config``

The ``fonts`` folder contains fonts and all of those are put in ``~/.fonts``

The ``home`` folder contains other configuration and all of those are put in ``~``

The ``local`` folder contains scripts and all of those are put in ``~/.local`` (Note: The local folder has sub-directories)