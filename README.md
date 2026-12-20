# dotfiles

Most of the config I use on my personal desktop. I try to maintain
my setup very minimal and comfortable to use.

![rice](./.assets/2023-09-24_rice.png)

See also my [laptop's](https://github.com/paoloose/dotfiles/tree/laptop) branch.

![rice](https://raw.githubusercontent.com/paoloose/dotfiles/laptop/.assets/2023-21-09_rice.png)

---

| programs      | using             |
| ------------- | ----------------- |
| wm            | i3                |
| os            | debian trixie/sid |
| terminal      | kitty             |
| shell         | zsh + p10k        |
| compositor    | picom             |
| launcher      | rofi              |
| screen locker | betterlockscreen  |
| status bar    | i3status          |

## Setup

For Debian based systems, on a fresh install, choose no desktop environment and standard system utilities.

```sh
[ ] Debian desktop environment
[ ] ... GNOME
[ ] ... Xfce
...
[ ] SSH server
[*] standard system utilities
```

Install xorg and i3 (See [installing Xorg](https://wiki.debian.org/Xorg#Installing_Xorg))

```sh
sudo apt install xorg i3 -y
```

Now `x-session-manager` should be linked to `i3`, but just to be sure, run:

```sh
# See https://wiki.debian.org/Xsession#Configuration
echo "exec i3" > ~/.xsession
```

Before starting the X server, install some dependencies:

```sh
sudo apt install rofi picom dunst alsa-utils pulseaudio feh xclip lsd bat
libnotify-bin gnome-keyring gparted fonts-font-awesome unzip pqiv bc zsh
curl adwaita-qt flameshot wget mate-polkit-bin fonts-noto-color-emoji git
```

Clone the dots!

Install the dotfiles (see the [setup script](https://github.com/paoloose/dotfiles/blob/main/.scripts/setup.sh))

```sh
curl -s https://raw.githubusercontent.com/paoloose/dotfiles/main/.scripts/setup.sh | bash
```

Symbolic links for root:

```sh
sudo mkdir -p /root/.zsh /root/.config
sudo ln -s -f ~/.zsh /root/.zsh
sudo ln -s -f ~/.zshrc /root/.zshrc
sudo ln -s -f ~/.p10k.zsh /root/.p10k.zsh
sudo ln -s -f ~/.config/powerlevel10k /root/.config/powerlevel10k
sudo ln -s -f ~/.dotfiles/etc/keyd/default.conf /etc/keyd/default.conf
```

Install the GTK theme

```sh
mkdir ~/repos && cd ~/repos
git clone --depth=1 https://github.com/vinceliuice/Colloid-gtk-theme

# Replace Colloid by your preferred theme and variant
cd Colloid-gtk-theme
./install.sh --color dark --theme grey --tweaks normal black

cp -r ~/.config/local/share/themes/Colloid-Grey-Dark/gtk-3.0/* ~/.config/gtk-3.0
cp -r ~/.config/local/share/themes/Colloid-Grey-Dark/gtk-2.0/* ~/.config/gtk-2.0
cp -r ~/.config/local/share/themes/Colloid-Grey-Dark/gtk-4.0/* ~/.config/gtk-4.0
```

Other utilities:

```
curl https://getmic.ro | bash
mv ./micro ~/.local/bin

curl https://sh.rustup.rs | sh

git clone --depth 1 https://github.com/junegunn/fzf.git ~/.fzf
~/.fzf/install

mkdir ~/.config
git clone --depth=1 https://github.com/romkatv/powerlevel10k.git ~/.config/powerlevel10k

curl -fsSL https://fnm.vercel.app/install | bash -s -- --skip-shell

curl https://pyenv.run | bash

sudo apt install -y nautilus

sudo apt install gcc g++ make

cd ~/repos && git clone https://github.com/rvaiya/keyd && cd keyd
make && sudo make install
sudo mv ~/.etc/keyd/default.conf /etc/keyd
sudo systemctl enable keyd && sudo systemctl start keyd
sudo keyd reload

# https://github.com/Soft/xcolor
cargo install xcolor

# Tuxzoom (build from its source directory, see below)
sudo apt install build-essential libx11-dev libxrender-dev libxcomposite-dev libxfixes-dev libxdamage-dev libudev-dev
```

And choose a web browser.

```sh
# Firefox
sudo apt install firefox-esr
# Chromium
sudo apt install chromium
# Chrome
wget https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb
-O /tmp/chrome.deb
sudo apt install /tmp/chrome.deb
# etc
```

Start the X session with `startx` and you should be good to go.

Setup the kitty terminal

```sh
# Not sure why but the binary in the installer was faster on startup time than
# the distributed package for debian (can't confirm this)
# see https://sw.kovidgoyal.net/kitty/binary/#binary-install
# sudo apt install kitty

# see https://github.com/kovidgoyal/kitty/issues/1613
sudo apt install kitty-terminfo
```

Thinks you might want to configure:

- A session manager, I recommend [lightdm](https://wiki.debian.org/LightDM).
- A file manager like [thunar](https://wiki.debian.org/Thunar).
- A network manager like [nm-applet](https://wiki.debian.org/NetworkManager).
- The bluetooth, see [this](https://wiki.debian.org/BluetoothUser).
- Your mouse sensitivity, see [this](https://askubuntu.com/a/1051759).
- Your keyboard layout:

  ```sh
  localectl list-x11-keymap-layouts # to see available layouts
  localectl list-x11-keymap-variants <layout> # available variants
  localectl set-x11-keymap <layout>
  localectl set-x11-keymap <layout> <variant>
  ```

- A lock screen, I use [betterlockscreen](https://github.com/betterlockscreen/betterlockscreen#installation)
  as a *better* replacement for i3lock.

- The recommended packages (firmware) for your hardware.

  - For nvidia, see [Nvidia Drivers for Debian](https://wiki.debian.org/NvidiaGraphicsDrivers).
  - For other such as AMD see [Debian graphics card](https://wiki.debian.org/GraphicsCard).

## Tuxzoom

<img src=".assets/tuxzoom.svg" width="108" alt="Tux with a magnifying glass">

I built [Tuxzoom](https://github.com/paoloose/tuxzoom) to magnify the live X11 desktop without freezing it. Hold **$mod** and scroll up or down to zoom directly, even from 1×. **$mod+Z** toggles zoom. The view stays put until the pointer reaches an edge. For keyboard steps use **Super+Ctrl+=** and **Super+Ctrl+−**. Press **Super+Ctrl+Z** to reset zoom and spotlight.

Press **$mod+S** to light the spotlight immediately, even at 1×. Keep both keys down and scroll to resize only the circle. Tap again to turn it off. Turning zoom off fades the spotlight immediately. Use **$mod+Ctrl+S** to show the i3 scratchpad.

From the Tuxzoom source directory, run `make` and `install -Dm755 tuxzoom "$HOME/.local/bin/tuxzoom"`. My [i3 config](.config/i3/config) starts `tuxzoom run --keyboard` at login. For a manual start, run `TUXZOOM_WHEEL_MOD=Mod4 ~/.local/bin/tuxzoom run --keyboard`. To enable gestures, omit `--keyboard` and use the touchpad-only udev rule supplied with Tuxzoom if needed. Set `TUXZOOM_FOCUS_OPACITY=0.65` on the startup line for a lighter spotlight.

## How to create your own dotfiles repo

The following is a rough guide. See [this](https://news.ycombinator.com/item?id=11070797) for more info.

```bash
# In your home directory

# Create your dotfiles repo as a bare repo

mkdir .dotfiles
git init --bare ./.dotfiles

# Create an alias for working on it

alias dotfiles='/usr/bin/git --work-tree=$HOME --git-dir=$HOME/.dotfiles'

# or make a global alias
echo alias dotfiles='/usr/bin/git --work-tree=$HOME --git-dir=$HOME/.dotfiles' >> ~/.zshrc # or ~/.bashrc

# Use the alias whenever you want to interact with your new repo
dotfiles config --local status.showUntrackedFiles no
dotfiles branch -M main

# Link the repo to a remote git repository
dotfiles remote add origin <repo-url>
```

Usage

```bash
# In your home directory
dotfiles add .somefile
dotfiles status
dotfiles commit -m 'add .somefile'
dotfiles push origin main
```

## Inspiration

Awesome repos that I've used as inspiration:

- <https://github.com/addy-dclxvi/i3-starterpack>
- <https://github.com/adi1090x/rofi>
