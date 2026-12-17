# RB-A5D2X U-Boot SD1 development port

Based on Microchip U-Boot `dc7aff3a3e957a73d2dfdaf84b227a1ea66dd730`,
the revision selected by the local Scarthgap `meta-atmel` recipe. The new
`rba5d2x_sd1_defconfig` produces a U-Boot image linked at 0x22000000, as
expected by the custom board's SD1 AT91Bootstrap configuration.

The initial device tree uses the Microchip SOM1 EK pin definitions also
present in the legacy board tree. It describes 64 MiB RAM, based on the
legacy AT91Bootstrap DDR geometry. The old U-Boot device tree and header
instead specify 128 MiB: confirm the actual hardware before relying on this
setting. The boot command leaves a development prompt; environment saving is
disabled. This is not yet an automatic Linux boot configuration.

Run `migration-inputs/build-uboot.sh` in the supplied container workflow to
build. The Linux-native build workspace is populated from `git archive` and
the board changes; this preserves upstream symbolic links on Windows. Outputs
are copied to `rba5d2x-build/u-boot.bin` and `u-boot.dtb`.

The SD1 build cross-compiles and its U-Boot device tree is appended to the
binary. It has not been tested on hardware. Verify UART, RAM, SD1 and other
devices on the board. QSPI boot, flash layout, full peripheral behavior and
Yocto integration are not yet ported or validated.


to build

cd C:\Deva_Workspace\Training\RB-a5d2x

podman run --rm --user root `
  -v C:/Deva_Workspace/Training/RB-a5d2x/uboot-scarthgap:/src `
  -v C:/Deva_Workspace/Training/RB-a5d2x/migration-inputs/build-uboot.sh:/tmp/build-uboot.sh `
  localhost/rba5d2x-build:local `
  sh /tmp/build-uboot.sh