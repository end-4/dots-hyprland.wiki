## Description
- Powered by [AGS](https://github.com/Aylur/ags/), which is configured using GJS, allowing us to create more complex widgets compared to EWW. Here are some features that utilize this flexibility:
  - Swipe to dismiss notifications
  - Non-hacky and more responsive keyboard controls in widgets
## Installation
- [New] There's now an `install.sh` script that does all the stuff below for you! Feedback on it is appreciated!
- Get packages and add user to `video` and `input` group
```
yay -S brightnessctl coreutils curl fish foot fuzzel gjs gnome-bluetooth-3.0 gnome-control-center gnome-keyring gobject-introspection grim gtk3 gtk-layer-shell libdbusmenu-gtk3 meson networkmanager nlohmann-json npm plasma-browser-integration playerctl polkit-gnome python-pywal ripgrep sassc slurp swayidle typescript upower xorg-xrandr webp-pixbuf-loader wget wireplumber tesseract yad ydotool adw-gtk3-git cava gojq gradience-git gtklock gtklock-playerctl-module gtklock-powerbar-module gtklock-userinfo-module hyprland-git lexend-fonts-git python-material-color-utilities python-pywal python-poetry python-build python-pillow swww ttf-material-symbols-variable-git ttf-space-mono-nerd ttf-jetbrains-mono-nerd wlogout
sudo usermod -aG video $(whoami)  # if this somehow doesn't work, just replace "$(whoami)" with your username
sudo usermod -aG input $(whoami)  # same for this
```
- Install AGS manually (i'm not sure whether the aur package works at all times)
```
cd Downloads   # Let's not trash your home folder
git clone --recursive https://github.com/Aylur/ags.git
cd ags
npm install
meson setup build
meson install -C build   # When asked to use sudo, make sure you say yes
```
- Copy these
    - `.config`, `.local` to your home folder
    - Stuff in `Import manually` folder if you need them

- Optional
  - If you want media thumbnail from your browser to be shown, get the "Plasma browser integration" extension
    - For [Chromium](https://chrome.google.com/webstore/detail/plasma-integration/cimiefiiaegbelhefglklhhakcgmhkai)
    - For [Firefox](https://addons.mozilla.org/en-US/firefox/addon/plasma-integration/)
  - Note: Recommended GTK font size: 11pt. All sizes should work, but this works best. I'll fix this later.

## Steps for troubleshooting
- Hit Super+T for terminal
- Restart AGS: `pkill ags; ags`
- Use some common sense. If you can't figure out, open an issue and I'll try to help.

## Usage
- For a (fancy) list of keybinds, hit `Super`+`/`
- Bar controls:
  - Media: 
    - Top-right corner
      - Middle-click to play/pause media, Right-click for next track
      - Scroll to change volume
    - Click the music pill for a controls window
  - Brightness: Scroll top-left corner
  - Launcher: Middle-click workspace widget
  - Virtual keyboard: Right-click workspace widget