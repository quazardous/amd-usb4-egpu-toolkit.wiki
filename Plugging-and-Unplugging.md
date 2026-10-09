# Plugging and unplugging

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

## Unplug

Unplugging while a program uses the GPU can freeze the whole system.

1. Close every program using CUDA
2. `sudo systemctl stop nvidia-persistenced`
3. Unplug, then switch the enclosure off

## Something went wrong

```bash
./scripts/egpu-recover.sh       # guided recovery
./scripts/egpu-postmortem.sh    # after a reboot: what happened per boot
```
