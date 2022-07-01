This page is meant to guide you through the usage instructions for the script.

# Before starting the macro
- Make sure your Minecraft instances (all of them) are open and are in **windowed** mode (Press `F11` if you are on fullscreen mode to bring it to windowed mode).
- Make sure to launch them in order of instance number. That is, the instance with the name `Instance1` must be launched first. Then `Instance2` and so on.

# Starting the macro
- You can launch the macro by executing the command below.
- If you are worried about giving the script elevated privileges, I can understand. But there is no workaround for it (as of now) because the keyboard module **requires** the user to have elevated privileges in order to execute.
```
sudo multiinstancelinux
```
- The **first launch** of the macro will result in it erroring out. This is necessary. This means that the macro executed the setup script and created a default config file in `/home/<username>/.config/MultiInstanceLinux/config`.
- This config file can be edited to change some functionality. This will be discussed later.

# Launch the macro post-configuration
- Make sure to follow the instructions in the `Configuration` wiki page.
- Make sure to follow the instructions listed in the `Before starting the macro` section of this same wiki page.
## If using OBS
### If using OBS on fullscreen projector
- Launch OBS and the fullscreen projector scene by right-clicking on the scene and selecting `Fullscreen Projector` and the suitable display that you want it on and start the macro as before.
### If not using fullscreen projector
- Launch OBS and start the macro as before.
## If not using OBS
- Start the macro as before.

# Will this macro auto-launch whenever I startup my instances?
- Simple answer is, **No**.
- But, you can set it up to launch when the instances are started up. This is not discussed here, but will be added later on if need be.

# Why does my terminal application remain stun-locked when I perform the launch command?
- This is supposed to happen. This says that the macro didn't error out at any point and is working now.
- Note: **Do not close the terminal application after executing the command. It needs to be open in order for the macro to work. You can minimize it if you want**

You may now proceed to the [configuration] instructions.