# <img src="../design_resources/sapling_logo_inverted.svg" alt="icon" style="height: 0.9em; vertical-align: center;"> Installation

## 1. Clone the installer:

```
git clone https://github.com/sapling-os/bootstrap.git
```

## 2. Write the USB drive:

```
cd bootstrap
chmod +x ./host/write_usb
./host/write_usb --include-kernel-blobs
```

The script will ask for your sudo password, then build and write the initial image to the USB drive you select, after asking for confirmation.

If WiFi isn't neccesary for your final installer USB, you can remove the `--include-kernel-blobs`, reducing the total reliance on precompiled software.

If your computer has a built-in UEFI shell, or you prefer a different shell from the default OVMF implementation, you can also use those. See `./host/write_usb --help` for more information.

> [!WARNING]
> **THE ENTIRE DRIVE WILL BE ERASED!!** Make sure there isn't any important data on the drive not backed up elsewhere.


> [!NOTE]
> Because the full bootstrap uses so many source files and compiles so much software along the way, it is highly reccomended to use a drive at least 16 GiB in size.

## 3. Setup boot order:

Reboot and enter your UEFI configuration menu. This is usually accomplished by pressing `DEL` or similar during the power on process. Turn off secure boot and move the USB drive to be first in the boot order. Save and reboot. 

The bootstrap should start running from the UEFI shell. Depending on the capabilities of the computer on which it is running, it should take between 100 and 300 minutes.

## 4. Install to Disk using the modern system:

Not yet completed using graft files. It should be possible to do using the Linux From Scratch Guide.
