# Quick start (Fedora)

Unplug the eGPU during the whole install. Every step was needed on a real
machine; the reasons are in [install.md](https://github.com/quazardous/amd-usb4-egpu-toolkit/blob/main/docs/install.md#fedora-44).

```bash
# 1. Tell RPM Fusion to build the CLOSED driver.
#    Without this it builds the open one for RTX 20xx and newer,
#    and the GSP can't be turned off.
echo '%_without_kmod_nvidia_detect 1' | sudo tee /etc/rpm/macros.nvidia-kmod-closed

# 2. Install the driver and the CUDA runtime
sudo dnf install -y "kernel-devel-$(uname -r)" akmod-nvidia xorg-x11-drv-nvidia-cuda

# 3. Build and install the module for every kernel
for k in $(rpm -q kernel-core --qf '%{VERSION}-%{RELEASE}.%{ARCH}\n'); do
    sudo akmods --force --rebuild --akmod nvidia --kernels "$k"
    sudo dnf reinstall -y /var/cache/akmods/nvidia/kmod-nvidia-"$k"-*.rpm \
      || sudo dnf install -y /var/cache/akmods/nvidia/kmod-nvidia-"$k"-*.rpm
done

# 4. Check: must print NVIDIA (not "Dual MIT/GPL")
modinfo -F license /lib/modules/$(uname -r)/extra/nvidia/nvidia.ko*

# 5. Toolkit: compute-only config, then GSP off
git clone https://github.com/quazardous/amd-usb4-egpu-toolkit
cd amd-usb4-egpu-toolkit
./scripts/setup-compute.sh
./scripts/gsp-off.sh enable
sudo grubby --update-kernel=ALL --args="nvidia-drm.modeset=0"

# 6. Reboot (eGPU still unplugged)
sudo reboot
```

Optional, for the stress tests: `cuda-toolkit` from NVIDIA's repository with
its driver packages excluded, plus `cmake` — see [install.md](https://github.com/quazardous/amd-usb4-egpu-toolkit/blob/main/docs/install.md#fedora-44).

**Do not** install the driver from NVIDIA's CUDA repository: since version 615
it only has the open driver.

Next: [[Plugging and unplugging|Plugging-and-Unplugging]].
