# GNOME extension: eGPU Indicator

A small icon in the top bar that shows the eGPU's state and ejects it in one
click. GNOME 50.

## What it shows

The icon appears **only while an eGPU is plugged in** (or was just ejected):

| Icon | Meaning |
|---|---|
| graphics card | everything is fine |
| warning (yellow) | something needs attention, the menu says what |
| eject (green) | ejected, safe to unplug |

The menu lists the GPU, the PCIe link (e.g. Gen4 x4), temperature, load,
VRAM, power, the persistence daemon and **the programs using the GPU**.

## Eject

**Eject eGPU** detaches the card cleanly, then a notification says
*"Safe to unplug"*: pull the cable, then switch the enclosure off.
**Undo eject** brings the card back without unplugging.

Eject refuses while a program uses the GPU and names it under "In use by".
Close it and try again.

## Install

**With everything else** (Fedora: driver, compute-only setup, extension):

```bash
git clone https://github.com/quazardous/amd-usb4-egpu-toolkit && ./amd-usb4-egpu-toolkit/install.sh --with-gnome-extension --passwordless-eject
```

Then log out and back in. `--passwordless-eject` lets administrators eject
without typing a password; without it, GNOME asks for it each time.

**The extension only**, from a clone of the repository:

```bash
ln -s "$PWD/gnome-extension/egpu-indicator@quazardous.github.io" ~/.local/share/gnome-shell/extensions/
# log out and back in, then:
gnome-extensions enable egpu-indicator@quazardous.github.io
```

Or build a zip and install it:

```bash
./gnome-extension/pack.sh
gnome-extensions install --force gnome-extension/dist/egpu-indicator@quazardous.github.io.shell-extension.zip
```

On Wayland, GNOME only discovers a new extension when you log in again, so
`gnome-extensions enable` fails before that.

The extension alone shows the eGPU's state. **Eject needs the toolkit's
setup** (`install.sh`, or `scripts/setup-compute.sh`), which installs the
eject helper; without it the menu tells you so.

## Is it safe?

- The icon only reads system files; it never talks to the NVIDIA driver.
- `nvidia-smi` runs only while the menu is open, and never when the driver
  looks stuck.
- Eject runs a root-owned script through `pkexec`, nothing from your home folder.

## Status

Installable from the repository (above). Not published on
extensions.gnome.org yet — see [PUBLISHING.md](https://github.com/quazardous/amd-usb4-egpu-toolkit/blob/main/gnome-extension/PUBLISHING.md).
Details: [extension README](https://github.com/quazardous/amd-usb4-egpu-toolkit/blob/main/gnome-extension/README.md).
