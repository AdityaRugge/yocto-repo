# Homework 02 --- U-Boot Build from Source

## Raspberry Pi 4 Model B --- QEMU Validation

## 1. Objective

Build upstream U-Boot for the Raspberry Pi 4 Model B, prepare a FAT32
virtual SD-card image containing the required Raspberry Pi boot files,
and boot U-Boot under QEMU. Verify that U-Boot can detect the virtual SD
card, read its partition table, access its FAT32 filesystem, and load
files.

> **Scope note:** QEMU boots `u-boot.bin` directly. This validates
> U-Boot and virtual SD-card access, but does not execute the Raspberry
> Pi GPU firmware or prove a complete boot on physical Raspberry Pi
> hardware.

## 2. Test environment

  Item                    Value
  ----------------------- --------------------------
  Host environment        Ubuntu VM running in UTM
  Host architecture       AArch64
  Target board            Raspberry Pi 4 Model B
  U-Boot source version   `v2026.10`
  QEMU version            `10.2.1`
  Compiler                GCC 15.2.0
  U-Boot defconfig        `rpi_arm64_defconfig`
  Build directory         `build/`

## 3. Source repositories

U-Boot: - https://github.com/u-boot/u-boot.git - Checked-out version:
`v2026.10`

Raspberry Pi firmware: - https://github.com/raspberrypi/firmware.git -
Cloned with shallow history (`--depth 1`)

## 4. U-Boot configuration and build

The U-Boot repository was cloned at tag `v2026.10`. The build was
configured out-of-tree using:

``` bash
make O=build rpi_arm64_defconfig
```

The configuration was checked to confirm the ARM64 target and Raspberry
Pi 4 device tree:

``` text
CONFIG_ARM=y
CONFIG_ARM64=y
CONFIG_DEFAULT_DEVICE_TREE="bcm2711-rpi-4-b"
CONFIG_POSITION_INDEPENDENT=y
CONFIG_TEXT_BASE=0x0
```

U-Boot was built with:

``` bash
make O=build -j"$(nproc)"
```

The build completed successfully.

Important build outputs:

  ------------------------------------------------------------------------------
  Artifact                            Path
  ----------------------------------- ------------------------------------------
  U-Boot raw binary                   `build/u-boot.bin`

  U-Boot ELF                          `build/u-boot`

  Raspberry Pi 4 device tree          `build/arch/arm/dts/bcm2711-rpi-4-b.dtb`
  ------------------------------------------------------------------------------

The resulting `build/u-boot.bin` was approximately 913 KiB.

## 5. Virtual SD-card image

A 256 MiB image file was created:

``` bash
truncate -s 256M card.img
```

An MBR partition table and one FAT32 partition were created:

``` bash
parted card.img --script \
  mklabel msdos \
  mkpart primary fat32 1MiB 100%
```

The partition begins at 1 MiB, which corresponds to sector 2048 for
512-byte sectors. The FAT32 filesystem was created at that offset:

``` bash
mkfs.vfat -F 32 --offset=2048 card.img
```

The filesystem was inspected using:

``` bash
mdir -i card.img@@1M ::
```

The partition was accessible and initially empty.

## 6. Raspberry Pi 4 boot files

The following files were copied from the Raspberry Pi firmware
repository and the U-Boot build into the FAT32 partition:

-   `u-boot.bin`
-   `start4.elf`
-   `fixup4.dat`
-   `bcm2711-rpi-4-b.dtb`
-   `overlays/disable-bt.dtbo`

The `overlays` directory was created and the Bluetooth overlay was
copied into it.

The root-level `config.txt` contains:

``` ini
enable_uart=1
kernel=u-boot.bin
arm_64bit=1
dtoverlay=disable-bt
```

The configuration file was copied to the image and verified with:

``` bash
mtype -i card.img@@1M ::/config.txt
```

The complete directory contents were checked with:

``` bash
mdir -i card.img@@1M ::
mdir -i card.img@@1M ::/overlays
```

The expected files and overlay were present.

## 7. QEMU boot command

U-Boot was started under QEMU with the virtual SD-card image attached:

``` bash
qemu-system-aarch64 \
  -machine raspi4b \
  -kernel build/u-boot.bin \
  -cpu cortex-a72 \
  -smp 4 \
  -m 2G \
  -dtb build/arch/arm/dts/bcm2711-rpi-4-b.dtb \
  -drive if=sd,file=card.img,format=raw \
  -display none \
  -serial null \
  -serial mon:stdio
```

The serial console reached the interactive prompt:

``` text
U-Boot 2026.10
RPI 4 Model B
...
U-Boot>
```

The serial output was captured in `qemu-serial.log`.

## 8. U-Boot verification

The following commands were run at the U-Boot prompt.

### 8.1 Version and board information

``` bash
version
bdinfo
printenv
```

U-Boot reported version `2026.10`, identified the emulated board as
Raspberry Pi 4 Model B, and reported a 64-bit build.

### 8.2 MMC device and SD-card detection

``` bash
mmc list
mmc dev 0
mmc info
```

U-Boot detected the QEMU SD card on MMC device 0. The reported card
information included:

  Property          Reported value
  ----------------- ----------------
  Device            `mmc@7e300000`
  Manufacturer ID   `aa`
  OEM               `5859`
  Name              `QEMU!`
  Capacity          256 MiB
  SD version        3.0
  Bus speed         50 MHz
  Bus width         4-bit

### 8.3 Partition and FAT filesystem

The partition table was inspected:

``` bash
part list mmc 0
```

U-Boot detected one DOS/MBR partition:

  Property            Value
  ------------------- ------------------
  Partition number    1
  Start sector        2048
  Number of sectors   522240
  Partition type      `0c` (FAT32 LBA)

The FAT32 root directory and overlay directory were listed:

``` bash
fatls mmc 0:1
fatls mmc 0:1 /overlays
```

The root directory contained `u-boot.bin`, `start4.elf`, `fixup4.dat`,
`bcm2711-rpi-4-b.dtb`, `config.txt`, and the `overlays/` directory. The
overlay directory contained `disable-bt.dtbo`.

### 8.4 Loading files from the SD card

The configuration file was loaded:

``` bash
fatload mmc 0:1 ${loadaddr} config.txt
echo ${filesize}
```

U-Boot reported 65 bytes read. The `filesize` variable displayed `41`,
which is hexadecimal `0x41` (65 decimal).

The Raspberry Pi 4 device tree was loaded:

``` bash
fatload mmc 0:1 ${loadaddr} bcm2711-rpi-4-b.dtb
echo ${filesize}
```

U-Boot reported 56,431 bytes read. The `filesize` variable displayed
`dc6f`, which is hexadecimal `0xdc6f` (56,431 decimal).

These tests confirm that U-Boot can read the FAT32 partition and load
files from it.

## 9. QEMU messages and limitations

QEMU printed warnings that several Raspberry Pi 4 peripherals were
disabled, including PCIe, RNG200, thermal monitoring, and GENET
Ethernet. The emulated board also reported that no Ethernet device was
available.

During automatic boot, U-Boot attempted to find a bootable image and
printed EFI boot-manager messages, including a failed boot attempt. The
SD-card image contains the U-Boot binary and Raspberry Pi firmware
files, but no EFI application or operating-system image intended for
this test. The automatic EFI boot failure does not invalidate the
successful manual MMC, partition, FAT, and file-loading tests.

Some MMC voltage-selection errors were also printed during automatic
device probing. However, manual selection of MMC device 0 succeeded, and
`mmc info`, partition listing, FAT directory listing, and file loading
all worked.

**Important limitation:** QEMU's Raspberry Pi 4 machine model does not
execute the normal Raspberry Pi GPU firmware boot sequence. QEMU was
instructed to load `u-boot.bin` directly with `-kernel`. Therefore, this
exercise validates U-Boot execution and virtual SD-card access under
QEMU; it does not validate `start4.elf`, the physical board boot
sequence, or all Raspberry Pi 4 peripherals.

## 10. Results summary

  Test                                        Result
  ------------------------------------------- ------------
  Configure U-Boot for Raspberry Pi 4 ARM64   Passed
  Build U-Boot from source                    Passed
  Boot U-Boot in QEMU                         Passed
  Detect virtual SD card                      Passed
  Read SD-card information                    Passed
  Detect MBR partition                        Passed
  Access FAT32 filesystem                     Passed
  List firmware files                         Passed
  List Bluetooth overlay                      Passed
  Load `config.txt`                           Passed
  Load Raspberry Pi 4 DTB                     Passed
  Boot on physical Raspberry Pi 4             Not tested

## 11. Evidence and generated files

The following files were produced during the exercise:

  File                 Description
  -------------------- -------------------------------------
  `qemu-serial.log`    Captured QEMU/U-Boot serial session
  `card.img`           256 MiB virtual SD-card image
  `build/u-boot.bin`   Compiled U-Boot binary
  `notes.md`           This build and test report

## 12. Conclusion

U-Boot `v2026.10` was successfully configured and built for the
Raspberry Pi 4 Model B in an AArch64 Ubuntu environment. The resulting
binary booted under QEMU and reached the interactive U-Boot prompt. With
a virtual SD-card image attached, U-Boot detected the emulated SD card,
recognized its MBR partition and FAT32 filesystem, listed the expected
files, and successfully loaded both `config.txt` and the Raspberry Pi 4
device tree.

The QEMU peripheral warnings and automatic EFI boot failure are
documented limitations of this emulation and test setup. A physical
Raspberry Pi 4 boot was not performed.
