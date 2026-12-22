# Nura Linux for Google Pixel 10a (Stallion)

This is a source snapshot of the Nura R11 kernel, based on [Linux Omamobile](https://github.com/magndotcc/linux-omamobile) commit `87ad65b9a1e7c243dec3bac897f4f55777aba230`. The snapshot adds the R11 panel, BCM4383 Wi-Fi and read-only MAX77779 battery telemetry changes, plus the exact arm64 build configuration. The original upstream source headers and license files are retained. The upstream repository's own PR workflow is not enabled here.

Build with LLVM 19 and standard Linux kernel build dependencies:

```sh
make O=out ARCH=arm64 LLVM=-19 stallion_nura_defconfig
make O=out ARCH=arm64 LLVM=-19 LOCALVERSION=-stallion-bms+ -j"$(nproc)" Image modules
```

This repository is source only. It contains no boot images, userdata image, or device installation procedure.
