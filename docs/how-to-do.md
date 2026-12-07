## how to setup screen 

### Blank screen after N seconds (1800 = 30 min, 0 = never)
gsettings set org.gnome.desktop.session idle-delay 1800

### Dim screen when inactive (true/false)
gsettings set org.gnome.settings-daemon.plugins.power idle-dim false

### Auto-suspend: 'suspend' or 'nothing'
gsettings set org.gnome.settings-daemon.plugins.power sleep-inactive-ac-type 'nothing'
gsettings set org.gnome.settings-daemon.plugins.power sleep-inactive-battery-type 'nothing'

### Lock the screen when it blanks (true/false)
gsettings set org.gnome.desktop.screensaver lock-enabled true

## fix cubemx2 error when running it for the first time

Why it was stuck

At startup, CubeMX2 runs a small helper program called cube. The helper sets up the folder where chip support packages are stored (CMSIS_PACK_ROOT) and checks for updates. Until it finishes, the app waits, and cube was failing in two ways:

1. Permission denied (spawn cube EACCES): CubeMX2 keeps its own copy of cube inside its plugin folder. The installer left that file without permission to run (-rw-rw-rw-, no x). Linux refused to run it, so the app kept waiting for a result that never came.
2. Not found (spawn cube ENOENT): some startup steps look up cube by name on your PATH. The working copy is in ~/.local/share/STMicroelectronics/STM32CubeMX2_1.2.0/.bin/, which isn't on your PATH.

What I changed (three things)

### 1. Let CubeMX2's own copy of cube run
chmod +x ~/.local/share/STMicroelectronics/STM32CubeMX2_1.2.0/resources/stm32cubemx-application/1.2.0/dist/resources/app/plugins/st-cube-core/extension/resources/linux/x86_64/cube

### 2. Link cube into ~/.local/bin, which is already on your PATH
ln -s ~/.local/share/STMicroelectronics/STM32CubeMX2_1.2.0/.bin/cube ~/.local/bin/cube

### 3. A convenience link so you can start the app by name
ln -s .../dist/stm32cubemx2 ~/.local/bin/stm32cubemx2

## things to set up to use STM MCU on linux

Status:
- ✅ Board: the Nucleo is plugged in (ST-LINK/V2.1 detected).
- ✅ Serial port: you're in the dialout group now, so you can read the board's serial output.
- ❌ USB access: the ST-LINK rule isn't installed, so the debugger is still accessible only by root (crw-rw-r-- root root). Flashing from VS Code will fail with a permission error until you run:
echo 'SUBSYSTEMS=="usb", ATTRS{idVendor}=="0483", MODE="0660", GROUP="plugdev", TAG+="uaccess"' | sudo tee /etc/udev/rules.d/49-stlink.rules
sudo udevadm control --reload-rules && sudo udevadm trigger

## how to send an email using curl

```
$ curl --ssl-reqd   --url 'smtps://smtp.gmail.com:465'   --user '<email>@gmail.com:<google app password>'   --mail-from '<email>@gmail.com'   --mail-rcpt '<email>@gmail.com'   --upload-file atoi.c
```
