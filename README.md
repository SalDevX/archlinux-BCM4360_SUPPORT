# BCM4360 Wi-Fi on Arch Linux (MacBook Pro)

<p align="center">
  <img src="images/bcm4360.webp" alt="Arch Linux with Broadcom BCM4360 support" width="500">
</p>

**The short answer:** the BCM4360 needs Broadcom's own driver, `wl`, which Arch packages as `broadcom-wl-dkms`. On an installed Arch system with any internet connection:

```bash
sudo pacman -Syu --needed broadcom-wl-dkms linux-headers networkmanager
sudo systemctl enable NetworkManager
sudo reboot
```

Install the headers for the kernel you run: `linux-lts-headers` for `linux-lts`, `linux-zen-headers` for `linux-zen`. DKMS then rebuilds the driver at each kernel update. If you already use another network manager, keep it and leave NetworkManager out.

No internet without the Wi-Fi? See [Getting online the first time](#getting-online-the-first-time).

> [!WARNING]
> This driver is closed source and no longer maintained. The kernel itself says it is "incompatible with Linux kernel security mitigations" and recommends replacing the hardware. For anything sensitive, a USB Wi-Fi adapter with a driver in the kernel, or Ethernet, is the safer choice.

## Last checked: 26 December 2026

| What | Result |
| --- | --- |
| `broadcom-wl-dkms` 6.30.223.271-50 on `linux-lts` 6.18.68 | In daily use on a 2013 MacBook Pro (MacBookPro11,2) |
| Release 51 on `linux` 7.3.11 and `linux-lts` 6.18.71 | Compiles; not run on a Mac |
| The ISO below, built with `archiso` 92 | Builds (2.8 GB with light compression), with the driver in it for both kernels. Starts in a virtual machine, where the driver loads; not tried on a Mac |

## Is this your card?

```bash
lspci -nn | grep -i network
```

| ID | Chip | Driver |
| --- | --- | --- |
| `14e4:43a0` | BCM4360 | `broadcom-wl-dkms`: this guide |
| `14e4:43ba` | BCM43602 | `brcmfmac`, already in the kernel. Don't install `wl` |
| `14e4:4331` | BCM4331 | `b43`, in the kernel, with firmware from the AUR (`b43-firmware`) |

Only the first was tested here. For any other ID, see the [ArchWiki's Broadcom page](https://wiki.archlinux.org/title/Broadcom_wireless).

## Getting online the first time

The driver has to be downloaded, and without it there is no Wi-Fi. Pick one:

1. **Phone by USB (simplest).** Boot the official Arch ISO, plug in an Android phone and turn on USB tethering. It appears as a wired connection.
2. **Ethernet**, through a Thunderbolt or USB adapter.
3. **An ISO with the driver in it**, built below. For when you have neither.

Whichever you use, **install the driver in the new system too**, or it will have no Wi-Fi after the restart. Inside `arch-chroot`:

```bash
pacman -S --needed linux-headers broadcom-wl-dkms networkmanager
systemctl enable NetworkManager
```

## Build an ISO with the driver in it

This needs a computer running Arch, with an internet connection.

```bash
sudo pacman -S --needed archiso git
git clone https://github.com/SalDevX/archlinux-BCM4360_SUPPORT.git
cd archlinux-BCM4360_SUPPORT
sudo mkarchiso -v -w ~/archiso-tmp -o ~/custom-archiso .
```

The ISO is `~/custom-archiso/archlinux-BCM4360_SUPPORT-<date>-x86_64.iso`. Afterwards `~/archiso-tmp` can be deleted (`sudo rm -r ~/archiso-tmp`).

### Write it to a USB drive

Find the drive with `lsblk`. **Everything on it is erased, so check the name twice.** Use the whole drive (`/dev/sdb`), not a partition (`/dev/sdb1`):

```bash
sudo dd if="$(ls -t ~/custom-archiso/*.iso | head -1)" of=/dev/sdX bs=4M conv=fsync oflag=direct status=progress
```

### Start the Mac from it

Hold **Option (⌥)** while it starts, and choose the USB drive (often shown as "EFI Boot").

### Connect to Wi-Fi in the live system

The ISO starts `iwd` and `systemd-networkd`. Turn them off until the next restart, so that they don't compete with NetworkManager for the card (a warning about "triggering units" is harmless). `reflector`, which picks the mirrors, waits until you're connected:

```bash
systemctl stop reflector
systemctl mask --runtime --now iwd systemd-networkd
systemctl start NetworkManager
nmcli device wifi list
nmcli device wifi connect "YOUR_NETWORK" --ask
ping -c 3 archlinux.org
systemctl start reflector
```

Then follow the [installation guide](https://wiki.archlinux.org/title/Installation_guide), and don't forget the driver in the new system (above).

## Troubleshooting

**Which driver is in use?** This should say `Kernel driver in use: wl`:

```bash
lspci -nnk | grep -iA3 network
```

**It isn't `wl`.** Load it by hand. "Module not found" from the first command is harmless:

```bash
for m in b43 brcmsmac brcmfmac bcma ssb; do sudo modprobe -r "$m"; done
sudo modprobe wl
```

**`modprobe: FATAL: Module wl not found`.** The driver wasn't built for the kernel you're running. `dkms status` should list `broadcom-wl` as `installed` for the version `uname -r` prints. If it doesn't, install that kernel's headers, restart if the kernel was just updated, and run:

```bash
sudo dkms autoinstall
```

**The build fails after a kernel update.** Start `linux-lts` instead, with `linux-lts-headers` installed. It changes less often, so keeping it as a second kernel is a good safety net.

**The network is listed but won't connect.** Check whether it is WPA3 only. This driver is from before WPA3, so set the router to WPA2 or mixed WPA2/WPA3.

## Prebuilt ISO (February 2025)

[Download from Google Drive](https://drive.google.com/uc?export=download&id=1T7eOPBnpQysCpjo_9NMvmkim7hK84Oin) (2.0 GB).

It is **old**: its packages and signing keys date from 13 February 2025, so installing from it may fail with signature errors until you run `pacman -Sy archlinux-keyring` in the live system. Building your own is better if you can. It was tested when it was made on MacBook Pros from 2009 to early 2015.

## Help

Open an [issue](https://github.com/SalDevX/archlinux-BCM4360_SUPPORT/issues) with your Mac's model and the output of `lspci -nnk | grep -iA3 network`, `uname -r` and `dkms status`.

<!-- DONATION LINK: put the address in and uncomment.
If this got your Wi-Fi working, you can [buy me a coffee](https://ko-fi.com/YOUR_NAME).
-->
