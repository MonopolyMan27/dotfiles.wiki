**Welcome to the dotfiles wiki!**

If there is an issue with my dotfiles, it's most likely a user error or a problem that's easily resolved in a quick web search and/or the Arch Linux Wiki. If that's not the case, refer to common issues here below.

**There's a huge horizontal line on my cursor in vim!**

Your terminal or color scheme is likely incompatible with a highlighted cursor, so comment out `set cursor line`.


**powerline-shell isn't working!**

Ensure you are using the right version of powerline-shell: https://github.com/b-ryan/powerline-shell

**I'm getting Xorg errors!**
I'm currently using an NVIDIA Optimus laptop, so if you do not have NVIDIA with Optimus enabled, delete `10-nvidia-drm-outputclass.conf`.