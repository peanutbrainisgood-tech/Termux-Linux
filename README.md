# Termux Desktop Launcher
 
This project sets up multiple Linux distributions inside Termux, launches XFCE desktops, and allows switching between them using a menu.
 
## Files
 
- `setup.sh` — installs distros and sets up XFCE with apps like Firefox, VLC, and a volume manager.
- `boot` — main launcher script. Starts X11, PulseAudio, and lets you pick a distro.
- `README.md` — this file.
 
## Usage
 
1. Run `bash setup.sh` to install and configure distros.
2. Run `bash boot` to start the launcher.
3. Choose a distro to start XFCE. Press 0 to exit.


## Storage
 
Each Linux distribution installed with `proot-distro` takes up space on your device.
 
Approximate sizes after installing XFCE and basic apps:
 
| Distro | Size |
|------|------|
| Debian | ~1.5-2 GB |
| Ubuntu | ~2-2.5 GB |
| Alpine | ~700 MB |
| Arch Linux | ~1.5 GB |
| Void Linux | ~1.2 GB |
 
If you install all distros included in this project, you may need **8–10 GB of free storage**.
 
### Checking storage usage
 
To see how much space distros are using:
 
```bash
du -sh ~/../usr/var/lib/proot-distro/installed-rootfs/*
