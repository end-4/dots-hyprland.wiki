## Description
- The latest Eww-powered setup that follows the style of [Material Design 3](https://m3.material.io/)
## Installation
- Compile [Eww with systray support](https://github.com/elkowar/eww/pull/743). Compiling instructions can be found on the [Eww wiki](https://elkowar.github.io/eww/eww.html#building)
  - If you just can't do that or don't need a tray, install eww normally then comment out line 5 of `.config/eww/modules/status.yuck` with a semicolon(;) in front of the line
- Install dependencies and add user to `video` group
```bash
# Normal packages
sudo pacman -S bc blueberry bluez boost boost-libs cliphist coreutils curl findutils fish fuzzel fzf gawk gnome-control-center gnome-keyring grim ibus imagemagick libqalculate light networkmanager network-manager-applet nlohmann-json pavucontrol plasma-browser-integration playerctl procps polkit-gnome ripgrep slurp socat sox starship udev upower util-linux xorg-xrandr wget wireplumber yad tesseract
# AUR packages - installation with yay
yay -S cava lexend-fonts-git geticons gojq gtklock gtklock-playerctl-module gtklock-powerbar-module gtklock-userinfo-module hyprland-git python-material-color-utilities python-pywal python-desktop-entry-lib python-poetry python-build python-pillow swww ttf-material-symbols-git wlogout
# Add user to `video` group
sudo usermod -aG video <USERNAME>
```
- Copy these
    - `.config`, `.local` to your home folder
    - Folders in `.local/share/icons` to your `/usr/share/icons`
    - Stuff in `Import manually` folder if you need them

- Optional
   - If you want media thumbnail from your browser to be shown, get the "Plasma browser integration" extension
     - For [Chromium](https://chrome.google.com/webstore/detail/plasma-integration/cimiefiiaegbelhefglklhhakcgmhkai)
     - For [Firefox](https://addons.mozilla.org/en-US/firefox/addon/plasma-integration/)
