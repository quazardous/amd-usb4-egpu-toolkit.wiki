# Plugging and unplugging

**Easiest:** the [eGPU Indicator GNOME extension](https://github.com/quazardous/amd-usb4-egpu-toolkit/tree/main/gnome-extension)
(`./install.sh --with-gnome-extension`) shows the eGPU state in the top bar
and ejects it in one click. Add `--passwordless-eject` to skip the password.
The commands below do the same from a terminal.

## Plug in

```bash
./scripts/egpu-preflight.sh     # must say READY TO PLUG
```

1. Enclosure **off**
2. Plug the USB4 cable into the laptop
3. Switch the enclosure **on**, wait ~10 s

```bash
./scripts/egpu-diag.sh          # Verdict OK-Gen4x4, Safe nvidia-smi: YES
nvidia-smi                      # GPU listed, "GSP Firmware Version: N/A"
```

If the verdict is **`BUG-Gen1x1-AMD-Phoenix`**, do **not** run `nvidia-smi`:
switch the enclosure off, unplug, and try again (other USB4 port if you have
one). The bug is random and usually gone on the next try.

## Check it under load

```bash
./scripts/egpu-stress.sh install     # once
./scripts/egpu-stress.sh bandwidth   # ~3.5 GiB/s each way on USB4
./scripts/egpu-stress.sh burn-mem 120
```

## Unplug: eject first

```bash
./scripts/egpu-eject.sh     # ends with "Safe to unplug"
```

Then pull the cable and switch the enclosure off.

The script checks that no program uses the GPU, stops `nvidia-persistenced`,
detaches the GPU from the driver while it is still there, and closes the
Thunderbolt tunnel. Pulling the cable without it gives
`GPU has fallen off the bus` + an Xid, and can freeze the system if a program
was using the GPU.

Changed your mind? `./scripts/egpu-eject.sh --undo`.

## Something went wrong

```bash
./scripts/egpu-recover.sh       # guided recovery
./scripts/egpu-postmortem.sh    # after a reboot: what happened per boot
```
