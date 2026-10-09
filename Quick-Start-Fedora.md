# Quick start (Fedora)

With the eGPU **unplugged**:

```bash
git clone https://github.com/quazardous/amd-usb4-egpu-toolkit && ./amd-usb4-egpu-toolkit/install.sh
```

Then reboot, still unplugged.

Add `--with-cuda-toolkit` if you want `nvcc` and the stress tests,
`--yes` to skip the questions.

## What the installer does

1. Enables RPM Fusion if needed.
2. Forces the **closed** NVIDIA driver. RPM Fusion would otherwise build the
   open one for RTX 20xx and newer, and the open one can't turn the GSP off.
3. Installs the driver and the CUDA runtime, builds the module for every
   kernel and checks it really is the closed one.
4. Sets up compute-only mode, turns the GSP off, makes
   `nvidia-persistenced` start when you plug in.

**Do not** take the driver from NVIDIA's CUDA repository: since version 615
it only has the open driver.

Manual steps and the reasons behind each one: [install.md](https://github.com/quazardous/amd-usb4-egpu-toolkit/blob/main/docs/install.md#fedora-44).

Next: [[Plugging and unplugging|Plugging-and-Unplugging]].
