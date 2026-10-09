# Pitfalls and myths

## "The kernel says my link is limited to 2.5 GT/s x1"

```
2.000 Gb/s available PCIe bandwidth, limited by 2.5 GT/s PCIe x1 link at 0000:00:04.1
```

**Harmless.** On AMD USB4, the port on the laptop side is virtual and always
reports Gen1 x1, so this line shows up on every plug. Real throughput through
that very port was measured at 3.57 GiB/s. Look at the **GPU's own** link
instead, which is what `egpu-diag.sh` does:

```bash
G=$(lspci -D -d 10de::0300 | cut -d' ' -f1)
cat /sys/bus/pci/devices/$G/current_link_{speed,width}   # 16.0 GT/s, 4
```

The real AMD Phoenix bug is when **the GPU itself** is at 2.5 GT/s **x1**.
(2.5 GT/s with x4 is just power saving and goes up as soon as there is traffic.)

## "Change these BIOS settings"

On the ThinkPad P14s Gen 5 AMD the BIOS has **no** Thunderbolt / USB4 /
"PCIe tunneling" / "Kernel DMA Protection" option at all (all 95 settings are
readable from Linux via `think_lmi`). Keep `AmdVt` enabled.

## Advice found online that hurts

| Advice | Why not |
|---|---|
| `pcie_aspm=off` | breaks NVIDIA driver start-up on a TB/USB4 eGPU |
| `options amdgpu pcie_gen_cap=...` | `amdgpu` drives the laptop's AMD GPU, not the NVIDIA eGPU |
| `ivrs_ioapic[NN]=...` | copied from another machine; wrong values destabilise the system |
| driver from NVIDIA's CUDA repo (615+) | open driver only, the GSP can't be turned off |

## Fedora / RPM Fusion traps

- Installing `akmod-nvidia` builds the **open** driver for RTX 20xx and newer.
  Force the closed one (see [[Quick start (Fedora)|Quick-Start-Fedora]]).
  Quick check: a closed kmod RPM is ~88 MB, an open one ~10 MB.
- `akmods` can print "Successful" without installing what it built.
- The display package and `nvidia-settings` are mandatory dependencies.
  Compute-only comes from blocking `nvidia-drm`, not from skipping packages.

## nouveau

`nouveau ... gsp: init failed, -110` means nouveau's GSP start-up timed out
over the tunnel. nouveau can't run RTX 30xx and newer without the GSP, so use
the closed NVIDIA driver instead.

## "Eject refused: programs still using the GPU" (a terminal, a browser...)

GTK4 apps render with Vulkan and look at every GPU when they start. If the
eGPU is plugged in, the NVIDIA driver opens it and the app keeps it until it
closes, which blocks a clean eject. The installer hides the eGPU from desktop
apps (Vulkan and EGL) through `/etc/environment.d/`; log out and back in once
for it to apply. CUDA is not affected.
