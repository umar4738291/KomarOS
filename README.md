# KomarOS

A custom x86 operating system with a graphical desktop environment and a full GUI setup wizard, written from scratch in C and Assembly for Legacy BIOS / Unreal Mode.

Created by **Umar Abdullaev**

## Features

* **Graphical Installer (Setup v2):** Runs in 32-bit VBE video mode (640×480+), supports mouse and keyboard navigation, detects hard drives via BIOS `INT 13h`, creates a FAT16 partition table, and verifies payload checksums.
* **Desktop Environment:** Classic retro-style window manager with desktop icons (*This PC*, *Recycle Bin*), draggable windows, a *Start* menu, real-time CMOS clock, and wallpaper support.
* **Tiny Footprint:** The entire installed system image is only **88 KB**.


## How to Run

### QEMU
```bash
qemu-system-i386 -cdrom KOMAROS.ISO -hda disk.img -boot d
```

### VMware Workstation / VirtualBox
1. Create a new virtual machine (**Guest OS:** Other / MS-DOS, **Firmware:** Legacy BIOS).
2. Attach `KOMAROS.ISO` to the virtual CD/DVD drive.
3. Boot the VM and follow the on-screen installation wizard.

## Project Structure

```text
KomarOS/
├── src/
│   ├── boot/        # Bootloaders (BOOT.BIN, disk loader)
│   ├── setup/       # Installer source code (setup.c, rt.h)
│   └── kernel/      # Desktop environment, window manager, drivers
├── KomarOS.iso      # Bootable CD-ROM ISO image
└── README.md
```

