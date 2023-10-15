## Description

## Installation
- Get packages and add user to `video` group
```
yay -S brightnessctl coreutils curl fish fuzzel gnome-control-center gnome-keyring grim nlohmann-json plasma-browser-integration playerctl polkit-gnome ripgrep slurp xorg-xrandr wget wireplumber yad tesseract aylurs-gtk-shell-git cava gtklock gtklock-playerctl-module gtklock-powerbar-module gtklock-userinfo-module hyprland-git lexend-fonts-git python-material-color-utilities python-pywal python-poetry python-build python-pillow swww ttf-material-symbols-git
sudo usermod -aG video $(whoami)
```
- Copy these
    - `.config`, `.local` to your home folder
    - Folders in `.local/share/icons` to your `/usr/share/icons`
    - Stuff in `Import manually` folder if you need them

- Optional
   - If you want media thumbnail from your browser to be shown, get the "Plasma browser integration" extension
     - For [Chromium](https://chrome.google.com/webstore/detail/plasma-integration/cimiefiiaegbelhefglklhhakcgmhkai)
     - For [Firefox](https://addons.mozilla.org/en-US/firefox/addon/plasma-integration/)