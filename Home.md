# amd-usb4-egpu-toolkit wiki

Use an **NVIDIA eGPU for CUDA** (Ollama, llama.cpp, ComfyUI, PyTorch) on a Linux
laptop with an **AMD USB4** port (Ryzen Phoenix / Hawk Point / Strix).
The eGPU does compute only; the laptop's own GPU keeps driving the screen.

This wiki is the short version. The full docs live in the repository:
[install](https://github.com/quazardous/amd-usb4-egpu-toolkit/blob/main/docs/install.md) ·
[procedure](https://github.com/quazardous/amd-usb4-egpu-toolkit/blob/main/docs/procedure.md) ·
[troubleshooting](https://github.com/quazardous/amd-usb4-egpu-toolkit/blob/main/docs/troubleshooting.md) ·
[why](https://github.com/quazardous/amd-usb4-egpu-toolkit/blob/main/docs/why.md).

## Status

**Working** on a ThinkPad P14s Gen 5 AMD + Razer Core X V2 + RTX 3090
(Fedora 44, October 2026): stable PCIe Gen4 x4 under sustained load,
3.57 GiB/s between laptop and GPU. See [[Case study: P14s Gen 5 + RTX 3090|Case-Study-P14s-Gen5-RTX3090]].

## The three rules that make it work

1. **Closed NVIDIA driver + GSP firmware off.** The GSP is the GPU's on-board
   firmware; over a USB4 tunnel its start-up times out. Only the *closed*
   driver can turn it off.
2. **Compute-only.** Never let the `nvidia-drm` module load, or GNOME tries
   to use the eGPU as a display and freezes.
3. **Keep the GPU awake** with `nvidia-persistenced`, started automatically
   when you plug in.

## Pages

- [[Quick start (Fedora)|Quick-Start-Fedora]]
- [[Plugging and unplugging|Plugging-and-Unplugging]]
- [[GNOME extension: status and one-click eject|GNOME-Extension]]
- [[Pitfalls and myths|Pitfalls-and-Myths]]
- [[Case study: P14s Gen 5 + RTX 3090|Case-Study-P14s-Gen5-RTX3090]]
