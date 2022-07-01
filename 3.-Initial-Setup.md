This page is meant to guide you through the steps to setup the installation of the script.

# How do I follow through the instructions?
- All the commands listed in the wiki must be executed in a terminal.
- Even though the Linux desktop has come really far, it is just much easier to write instructions in a command-line interface because they are universal across all distributions of GNU/Linux.
- If you are using a newly installed system, make sure to update your system once before following through the instructions below.
- The update commands are listed below
### For Debian/Debian-based distributions
```
sudo apt update && sudo apt upgrade
```
### For Arch/Arch-based distributions
```
sudo pacman -Syu
```
### For RHEL/RHEL-based distributions
```
sudo dnf upgrade
```
# I don't know what my distribution is based on, What do I do?
- Here are some of the common distributions that people use:
- Debian-based distributions: Ubuntu, Pop!_OS, Linux Mint, Zorin OS, All of Ubuntu's Flavours (like Xubuntu, Lubuntu, Kubuntu, etc.), etc.
- Arch-based distributions: Manjaro Linux, Arco Linux, Garuda Linux, etc.
- RHEL-based distributions: Fedora, Fedora Silverblue, etc.

# What launcher for Minecraft should I use?
- It is advised to use [MultiMC](https://github.com/MultiMC/Launcher) because it is much easier to setup instances and manage them.
- It containerizes each instance into a separate directory making it much easier to manage mods, configurations, etc. between all the instances.

# Setting up the instances
- Open MultiMC (or whatever launcher you use) and create your new instances.
- Name them `Instance1`, `Instance2`, etc. or whatever you want but, make sure that it doesn't contain any **spaces**. 
- You will need to know the absolute paths (the complete paths) to these instance directories. So just note them down somewhere.
- Make sure that each instance has the mods - [Atum](https://github.com/VoidXWalker/Atum) and [FastReset](https://github.com/jan-leila/FastReset/tree/1.16.1-1.4.1).
- An optional mod is the [World Preview](https://github.com/VoidXWalker/worldPreview/tree/1.16.1) but the script should run independent of that. Though, this has not been tested. Any issues can be reported [here](https://github.com/sathya-pramodh/MultiInstanceLinux/issues).

# Copying configurations
- If you already have configured an instance of Minecraft for speedrunning and you want to copy over the configs from them into your instances, copy over the `options.txt` file from the setup instance to the instances that you want to use.
- Also copy over the `mods` folder from the setup instance to the instances that you want to use.

# Installing the setup dependencies
## pip
- We install pip because the script is distributed through pip and hosted on https://pypi.org
### For Debian/Debian-based distributions
```
sudo apt install python-pip
```
### For Arch/Arch-based distributions
```
sudo pacman -S python-pip
```
### For RHEL/RHEL-based distributions
```
sudo dnf install python-pip
```

Congratulations! You are all done setting up! You can now proceed to [install the script].