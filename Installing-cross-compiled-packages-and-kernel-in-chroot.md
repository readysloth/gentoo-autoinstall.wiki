First of all you should create qemu image that would fit on your SD card.
I prefer to make it exact,
but you should be able to make it fairly small and resize later,
after booting from SD card.

```bash
qemu-img create mangopi.img 63864569856
```

Create loop device from it:

```bash
export LOOP_DEVICE="$(losetup -fP --show mangopi.img)"
```

Then, and I will say it again, **carefully** read `packages.py` file and add/delete
packages/use-flags you would (or would not) need.
Also, **carefully**, read description (and maybe explore implementation) of
command line arguments supplied to `install.py` script.

My installation command looks like this:
```bash
python3 install.py install -u bluetooth -f 10G -ambt "$LOOP_DEVICE"
```

**This process is slow**. Some packages needed on target system will build in `qemu-user`. I think it's bearable, considering that build-install process is not taken on every day basis.

On my Intel Core i5-8250U with 23 GB of RAM installation takes roughly 24h and package build takes around 10h.

## After install

### In future this process should be automated

When everything is installed, you should:
1. copy kernel and initramfs from `/var/tmp/genkernel/` to your `$MOUNTPOINT/boot` (default is `/mnt/gentoo`)
2. chroot to your `$MOUNTPOINT`
3. rerun command `grub-mkconfig -o /boot/grub/grub.cfg`
4. open `/boot/grub/grub.cfg` and add following lines to every `menuentry`

```
initrd  /your-initramfs-file
devicetree /u-boot.dtb
```

Example:
```
initrd  /initramfs-arm64-6.1.8-gentoo-arm64
devicetree /u-boot.dtb
```