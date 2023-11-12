## Description
- Powered by [AGS](https://github.com/Aylur/ags/), which is configured using GJS, allowing us to create more complex widgets compared to EWW. Here are some features that utilize this flexibility:
  - Swipe to dismiss notifications
  - Non-hacky and more responsive keyboard controls in widgets
## Installation
- Get packages and add user to `video` group
```
yay -S brightnessctl coreutils curl fish foot fuzzel gnome-control-center gnome-keyring grim nlohmann-json plasma-browser-integration playerctl polkit-gnome ripgrep sassc slurp swayidle xorg-xrandr wget wireplumber tesseract yad ydotool adw-gtk3-git aylurs-gtk-shell-git cava gojq gradience-git gtklock gtklock-playerctl-module gtklock-powerbar-module gtklock-userinfo-module hyprland-git lexend-fonts-git python-material-color-utilities python-pywal python-poetry python-build python-pillow swww ttf-jetbrains-mono-nerd ttf-material-symbols-git wlogout
sudo usermod -aG video $(whoami)  # if this somehow doesn't work, just replace "$(whoami)" with your username
sudo usermod -aG input $(whoami)  # same for this
```
- Copy these
    - `.config`, `.local` to your home folder
    - Stuff in `Import manually` folder if you need them

- Optional
  - If you want media thumbnail from your browser to be shown, get the "Plasma browser integration" extension
    - For [Chromium](https://chrome.google.com/webstore/detail/plasma-integration/cimiefiiaegbelhefglklhhakcgmhkai)
    - For [Firefox](https://addons.mozilla.org/en-US/firefox/addon/plasma-integration/)
## Usage
- For a (fancy) list of keybinds, hit `Super`+`/`
- Bar controls:
  - Media: 
    - Top-right corner
      - Middle-click to play/pause media, Right-click for next track
      - Click the music pill for a freaking cool controls window
      - Scroll to change volume
  - Brightness: Scroll top-left corner
  - Launcher: Middle-click workspace widget
  - Virtual keyboard: Right-click workspace widget