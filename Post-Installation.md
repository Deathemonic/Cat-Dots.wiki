# Extra Setup
If your still not satisfied there's more configuration make it Catppuccin as ever, you might need Catppuccin official repo ``https://github.com/catppuccin/catppuccin`` for reference

## Spotify
Starting of spotify you need this dependencies
[**Spicetify**](https://spicetify.app/)

I recommend install a ad-block plugin first if you don't want ads

You can use this [guide](https://github.com/catppuccin/spicetify) on how to install catppuccin theme in spotify

![Dribblish Preview](https://github.com/Deathemonic/Cat-Dots/blob/main/Screenshots/Spotify/Spotify-2.png)
For Dribblish Catppuccin Theme first install [dribblish](https://github.com/spicetify/spicetify-themes/tree/master/Dribbblish) after that you can use this file and paste in into the directory ``$HOME/.config/spicetify/Themes/Dribbblish/`` it might promt you to replace the file, replace it

Note: This might replace the dark dribblish theme

After that type this command in your terminal
```sh
spicetify config color_scheme dark
spicetify apply
```

## Discord
For discord you can follow Catppuccin's [guide](https://github.com/catppuccin/discord)

## YouTube
For YouTube you can use Catppuccin's [guide](https://github.com/catppuccin/YouTube) or you can use [Enhancer for YouTube](https://www.mrfdev.com/enhancer-for-youtube) extension

### Enhancer for YouTube
![YT Preview](https://github.com/Deathemonic/Cat-Dots/blob/main/Screenshots/YT.png)
You need to install that extension it's available at [chrome](https://chrome.google.com/webstore/detail/enhancer-for-youtube/ponfpcnoihfmfllpaingbgckeeldkhle) and [firefox](https://addons.mozilla.org/en-US/firefox/addon/enhancer-for-youtube/)

Next Click the extension and then go to Themes and enable Dark Theme and then select YouTube-DeepDark (custom) and use this values
``
First Box Color: #89DCEB | Second Box Color: #1E1E2E | Third Box Color: #1A1826 | Fourth Box Color: #161320 | Fifth Box Color: #D9E0EE | Sixth Box Color: #988BA2 | Seventh Box Color: #302D41
``
It should look like this:
![Enhancer Preview](https://github.com/Deathemonic/Cat-Dots/blob/main/Screenshots/EnhancerYT.png)

## Firefox
For firefox you can use Catppuccin's [guide](https://github.com/catppuccin/firefox) or you can use [cascade](https://github.com/andreasgrafen/cascade)

### Cascade Method
![Cascade Preview](https://github.com/Deathemonic/Cat-Dots/blob/main/Screenshots/Cascade.png)
To install it follow this guide:
1. Type `about:config` into your URL bar. Click on the **I accept the risk** button if you're shown a warning.
2. Seach for **`toolkit.legacyUserProfileCustomizations.stylesheets`**, **`layers.acceleration.force-enabled`**, **`gfx.webrender.all`** and **`svg.context-properties.content.enabled`** and set them to **`true`**.
3. Go to your profile folder:
    `$HOME/.mozilla/firefox/######.default-release/`
4. If it doesn't exist already create a folder called `chrome`.
5. Copy this ``[userchrome.css]()`` into that folder

## GTK
For gtk theming follow this guides provided by Catppuccin:
[GTK](https://github.com/catppuccin/gtk), [Cursors](https://github.com/catppuccin/cursors), [paparius-folder](https://github.com/catppuccin/papirus-folders)

## NVChad
For [nvchad](https://nvchad.github.io/config/Custom%20config) / Neovim you need to install nvchad first the installation is in nvchad website ``https://nvchad.github.io/config/Custom%20config`` after that just set the theme to catppuccin

## Startpage
For startpage just link the index.html to your home page 

``$HOME/.startpage/index.html``

## ETC
For other stuff please go to Catppuccin's Repositories ``https://github.com/orgs/catppuccin/repositories`` for more catppuccin theming

# Optional Dependencies

| Dependencies    | Packages                                                                    |
| --------------- | --------------------------------------------------------------------------- |
| Vim             | [nvim](https://neovim.io/)                                                  |
| IDE             | [VSCodium](https://vscodium.com/)                                           |
| Display Manager | [sddm](https://github.com/sddm/sddm)                                        |
| Spotify         | [Spotify](https://spotify.com)                                              |
| Discord         | [Discord](https://discord.com/)                                             |
| Visualizer      | [Cava](https://github.com/karlstav/cava)                                    |
| Neofetch        | [Neofetch](https://github.com/dylanaraps/neofetch)                          |
| Boot Logo       | [Plymouth](https://wiki.archlinux.org/title/plymouth)                       |