# Artix ZFS ISO

Unofficial Artix Linux live ISO with ZFS and an installer script
(`artix-zfs-install`) that sets up Artix on a ZFS root with ZFSBootMenu.

## Quick start

**Requirements:** UEFI boot (legacy BIOS is not supported), a working internet
connection (packages and the bootloader are downloaded during installation),
and a disk you are happy to erase completely.

1. Boot from the ISO in UEFI mode.
2. Log in as `root`, password `artix`.
3. Run `artix-zfs-install`.
4. Enter the target disk name (`sda`, `sdb`, `sdc`, ...), then type it again to
   confirm. **Everything on this disk will be erased.**
5. Enter a pool name. It must be unique: do not use `zroot` if another ZFS
   system (for example FreeBSD) is installed on the same machine. Default: `zint`.
6. Enter a hostname (default `artixzfs`) and a time zone (default `Europe/Kyiv`).
   Press Enter to accept the defaults.
7. Enter a username.
8. Enter a password. The same password is set for the user and for `root`.
9. When the installer reports it is done, power off, remove the USB stick and
   boot from the new disk. ZFSBootMenu will start and boot the system.

**Note:** the installer prompts are currently in Russian.

The live console may show square boxes instead of Cyrillic letters. This is
cosmetic and does not affect the installation.

## Repository contents

- `overlay/usr/local/bin/artix-zfs-install` - the installer script.
- `overlay/usr/local/bin/zbm-kcl` - helper from the ZFSBootMenu project, used to
  set the boot options embedded in the bootloader image.

To build your own ISO, copy `overlay/` into the `root-overlay` directory of the
Artix `base` profile (`iso-profiles`) and put ZFS packages (`zfs-utils`,
`zfs-dkms`, built from the AUR) into `root-overlay/usr/share/zfs-pkgs/`.
The ready ISO is attached to the Releases page, not stored in the repository.
