## Description
- Powered by [AGS](https://github.com/Aylur/ags/), which is configured using GJS, allowing us to create more complex widgets compared to EWW. Here are some features that utilize this flexibility:
  - Swipe to dismiss notifications
  - Non-hacky and more responsive keyboard controls in widgets
## Installation
> [!IMPORTANT]
> - My config only provides user-level customization and is NOT a complete solution for a fresh install. You have to set up network, bluetooth, nvidia stuff, etc. and other stuff yourself! 
> - I personally use (and highly recommend) EndeavourOS GNOME to not have to deal with all that hassle.
#### [New] Automated installation 
- There's now an `install.sh` script that does all the stuff below for you (except optional, non-commandline stuff). Feedback on it is appreciated!
- Download the [illogical-impulse](https://github.com/end-4/dots-hyprland/tree/illogical-impulse) branch with the green button on GitHub
- Extract and enter the repo
- Run `install.sh`
#### Manual installation
- Get packages and add user to `video` and `input` group
```
yay -S brightnessctl coreutils curl fish foot fuzzel gjs gnome-bluetooth-3.0 gnome-control-center gnome-keyring gobject-introspection grim gtk3 gtk-layer-shell libdbusmenu-gtk3 meson networkmanager nlohmann-json npm plasma-browser-integration playerctl polkit-gnome python-pywal ripgrep sassc slurp swayidle typescript upower xorg-xrandr webp-pixbuf-loader wget wireplumber tesseract yad ydotool adw-gtk3-git cava gojq gradience-git gtklock gtklock-playerctl-module gtklock-powerbar-module gtklock-userinfo-module hyprland-git lexend-fonts-git python-material-color-utilities python-pywal python-poetry python-build python-pillow swww ttf-material-symbols-variable-git ttf-space-mono-nerd ttf-jetbrains-mono-nerd wlogout
sudo usermod -aG video $(whoami)  # if this somehow doesn't work, just replace "$(whoami)" with your username
sudo usermod -aG input $(whoami)  # same for this
```
- Install AGS **FROM SOURCE** (the AUR package is NOT up-to-date)
```
cd ~/Downloads   # Let's not trash your home folder
git clone --recursive https://github.com/Aylur/ags.git
cd ags
npm install
meson setup build
meson install -C build   # When asked to use sudo, make sure you say yes
```
- Download the [illogical-impulse](https://github.com/end-4/dots-hyprland/tree/illogical-impulse) branch with the green button on GitHub and copy these
    - `.config`, `.local` to your home folder

- Optional
  - If you want media thumbnail from your browser to be shown, get the "Plasma browser integration" extension
    - For [Chromium](https://chrome.google.com/webstore/detail/plasma-integration/cimiefiiaegbelhefglklhhakcgmhkai)
    - For [Firefox](https://addons.mozilla.org/en-US/firefox/addon/plasma-integration/)
  - Note: Recommended GTK font size: 11pt. All sizes should work, but this works best. I'll fix this later.
  - See if you're interested in anythin in the `Import manually` folder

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