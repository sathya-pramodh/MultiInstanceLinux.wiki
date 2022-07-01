This page is meant to guide you through the installation of the script.

# Where will the script be downloaded?
- As the script is installed with `pip` it will default to install in `/usr/lib/python3.x/site-packages/MultiInstanceLinux` or `/home/<username>/.local/lib/python3.x/site-packages/MultiInstanceLinux`.
- The binary to launch the script will be located in `/usr/bin/multiinstancelinux` or `/home/<username>/.local/bin/multiinstancelinux`.

# Installation

## Install the required dependencies
- The required dependencies are [xdotool](https://github.com/jordansissel/xdotool) and [wmctrl](https://github.com/dancor/wmctrl).
### For Debian/Debian-based distributions
```
sudo apt install wmctrl xdotool
```
### For Arch/Arch-based distributions
```
sudo pacman -S wmctrl xdotool
```
### For RHEL/RHEL-based distributions
```
sudo dnf install wmctrl xdotool
```

## Install the optional dependency
- The optional dependency is [OBS websocket plugin](https://github.com/obsproject/obs-websocket)
- This should be installed if and only if you are planning to use the Wall feature of the macro.
- This is available for OBS versions > 28.0.0 by default, so you don't need to install this if you are using those versions of OBS.

### For Debian/Debian-based distributions
- Download the binary from the [releases](https://github.com/obsproject/obs-websocket/releases) tab of the websocket repository.
- The installation instructions are clearly mentioned in that repository.

### For Arch/Arch-based distributions
#### Download [yay](https://github.com/Jguer/yay)
- yay is an AUR helper program for Arch Linux based distributions.
- If you are starting out on a fresh installation do this command first to install git and other development tools
```
sudo pacman -S base-devel
```
- Install it with these commands.
```
git clone https://aur.archlinux.org/yay
cd yay/
mkpkg -si
```
- Now install obs websocket with this command
```
yay -S obs-websocket
```
## Install the script itself
- This is independent of distribution.
### Stable release
- Check the [releases](https://github.com/sathya-pramodh/MultiInstanceLinux/releases) tab.
- Look for the release that doesn't have the `Pre-release` next to it.
- This usually corresponds to the release version number displayed on the [home page](https://github.com/sathya-pramodh/MultiInstanceLinux) under the releases section on the right.
- Note this version number down without the 'v' in front of it. Example: `v1.2.7` would be noted down as `1.2.7`. 
- If you want a system-wide installation of the package, use the command below. This installs the script in `/usr/lib/python3.x/site-packages/MultiInstanceLinux` and the binary to `/usr/bin/multiinstancelinux`.
```
sudo pip install MultiInstanceLinux==<the version number you noted above>
```
- If you want a user installation of the package, use the command below. This installs the script in `/home/<username>/.local/lib/python3.x/site-packages/MultiInstanceLinux` and the binary to `/home/<username>/.local/bin/multiinstancelinux`.
```
pip install MultiInstanceLinux==<the version number you noted above>
```

### Testing release
- Check the [releases](https://github.com/sathya-pramodh/MultiInstanceLinux/releases) tab.
- Look for the release that has the `Pre-release` next to it.
- Note this version number down without the 'v' in front of it. Example: `v1.2.7` would be noted down as `1.2.7`. 
- If you want a system-wide installation of the package, use the command below. This installs the script in `/usr/lib/python3.x/site-packages/MultiInstanceLinux` and the binary to `/usr/bin/multiinstancelinux`.
```
sudo pip install MultiInstanceLinux==<the version number you noted above>
```
- If you want a user installation of the package, use the command below. This installs the script in `/home/<username>/.local/lib/python3.x/site-packages/MultiInstanceLinux` and the binary to `/home/<username>/.local/bin/multiinstancelinux`.
```
pip install MultiInstanceLinux==<the version number you noted above>
```

### Note
- The user installation of the package puts the binary in a location which is not usually in `$PATH`. So go into your `.bashrc` file (or the init file of whatever shell you use) and put this line at the very bottom.
```
export PATH=$PATH:$HOME/.local/bin
```

We are now done installing the script. You may now proceed to [using the script].