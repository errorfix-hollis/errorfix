---
error: "Kernel panic - not syncing: VFS: Unable to mount root fs on unknown-block(0,0)"
error_full: |
  VFS: Cannot open root device "UUID=3f1c..." or unknown-block(0,0): error -6
  Please append a correct "root=" boot option; here are the available partitions:
  Kernel panic - not syncing: VFS: Unable to mount root fs on unknown-block(0,0)
cat: linux
description: "The kernel booted but could not mount the root file system. With unknown-block(0,0) this almost always means the initramfs for that kernel is missing or broken (often after an update failed because /boot was full)."
tldr: "Reboot, open GRUB's 'Advanced options' and boot an older kernel. Then free space in /boot if needed and regenerate the initramfs for the broken kernel: `sudo update-initramfs -c -k 6.8.0-50-generic` (Debian/Ubuntu) or `sudo dracut -f --kver <version>` (Fedora/RHEL), then `sudo update-grub`. If no kernel boots, chroot in from a live USB and do the same."
keywords: kernel panic not syncing vfs unable to mount root fs unknown-block(0,0) initramfs missing update-initramfs dracut grub advanced options older kernel boot full apt upgrade chroot live usb ubuntu debian fedora
related: [linux-dpkg-was-interrupted, linux-no-space-left-on-device, linux-dpkg-returned-an-error-code-1]
---
## What it means

Early in boot, the kernel has to mount the root (`/`) partition. Most distribution kernels don't have disk, filesystem, LVM or encryption drivers built in; those are loaded from the **initramfs**, a small archive GRUB loads next to the kernel. If the kernel can't find or use the root device, it panics.

The numbers in `unknown-block(X,Y)` tell you which case you're in:

- `unknown-block(0,0)`: the kernel saw **no** usable block device. Typically the initramfs is missing (no `initrd` line in GRUB), empty, or was built incompletely.
- Non-zero, e.g. `unknown-block(8,1)`: the device exists but couldn't be mounted, e.g. a wrong `root=` value, missing filesystem driver, or a damaged filesystem.

## Cause 1: missing initramfs after a kernel update (most common)

Classic sequence: `apt upgrade` installs a new kernel, but `/boot` is full, so building the initramfs fails. The kernel is still added to GRUB, and it becomes the default.

**Fix:**

1. Reboot. In the GRUB menu (hold `Shift` on BIOS or press `Esc` on UEFI during boot if it's hidden) choose **Advanced options** and pick the previous kernel version.
2. Check `/boot` space and the files present:

```bash
df -h /boot
ls -l /boot          # each vmlinuz-X should have a matching initrd.img-X
```

3. Free space by removing old kernels (never the running one, `uname -r`):

```bash
sudo apt autoremove --purge
```

4. Regenerate the initramfs for the broken kernel and update GRUB (Debian/Ubuntu):

```bash
sudo update-initramfs -c -k 6.8.0-50-generic   # -c creates; use -u to update an existing one
sudo update-grub
```

Use the exact version string from `ls /boot/vmlinuz-*`. If dpkg was interrupted, finish it first with `sudo dpkg --configure -a`.

On Fedora/RHEL/CentOS:

```bash
sudo dracut -f --kver 6.11.4-301.fc41.x86_64
sudo grub2-mkconfig -o /boot/grub2/grub.cfg    # path differs on some systems
```

Reboot into the new kernel.

## Cause 2: no working kernel at all, use a live USB

Boot an install/live USB of the same distribution, then mount the system and chroot:

```bash
sudo mount /dev/sda2 /mnt              # your root partition (check with lsblk)
sudo mount /dev/sda1 /mnt/boot/efi     # EFI partition, if UEFI
for d in dev proc sys run; do sudo mount --bind /$d /mnt/$d; done
sudo chroot /mnt
update-initramfs -c -k all
update-grub
exit
```

If `/boot` is a separate partition, mount it at `/mnt/boot` before chrooting. For LVM or LUKS, activate/unlock the volumes first (`vgchange -ay`, `cryptsetup open`).

## Cause 3: wrong root= device

If you cloned the disk, changed partitions, or moved from `/dev/sdX` names to NVMe, the `root=` parameter may point at something that no longer exists. Compare:

```bash
sudo blkid
grep -n "root=" /boot/grub/grub.cfg
cat /etc/fstab
```

Fix `/etc/fstab` to use the right UUIDs and run `update-grub` (from a working kernel or the chroot). To test once, press `e` in the GRUB menu, edit `root=` on the `linux` line, and boot with `Ctrl+X`.

## Cause 4: custom-compiled kernel

If you built the kernel yourself without an initramfs, the storage controller driver (e.g. NVMe, AHCI, virtio) and the root filesystem (ext4, xfs, btrfs) must be built in (`=y`), not modules (`=m`). Otherwise create an initramfs for it.
