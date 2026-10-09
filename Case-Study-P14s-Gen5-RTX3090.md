# Case study: ThinkPad P14s Gen 5 AMD + Razer Core X V2 + RTX 3090

| | |
|---|---|
| Laptop | ThinkPad P14s Gen 5 AMD, Ryzen 7 PRO 8840HS (Hawk Point), BIOS 1.22 |
| Enclosure | Razer Core X V2 (USB4 / Thunderbolt 5) |
| GPU | EVGA RTX 3090 |
| OS | Fedora 44, kernel 7.2.9 |
| Driver | NVIDIA 615.71.09 **closed** (RPM Fusion), GSP off |

## Before

With **nouveau**: `gsp: init failed, -110` on the second plug, GPU left without
a driver. Reported as "the link drops to x1 under load".

## After (2026-10-09)

| Test | Result |
|---|---|
| `egpu-preflight.sh` | 25 OK, 0 warnings |
| `nvidia-smi` | GSP Firmware Version: N/A, PCIe Gen4 x4 |
| `deviceQuery` | PASS, 10 496 CUDA cores, 24 GiB |
| Bandwidth | host→GPU 3.57 GiB/s, GPU→host 3.58 GiB/s |
| `gpu-burn -d`, 120 s | GPU 0: OK, no Xid |
| GPU link, sampled every 0.5 s for 3 min of load | 351/351 at 16 GT/s x4 |

The link held under load. The problems came from nouveau + GSP, not from the
cable or the USB4 link.

## Also seen on this laptop

- A Razer Core X (**TB3**) with an RTX **3070** is stable too.
- With no eGPU plugged, the NVIDIA install changes nothing at runtime: no
  module loaded, the services skip themselves.
