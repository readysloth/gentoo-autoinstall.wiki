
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

In the your `menuentry` should look similar to this:

```
### BEGIN /etc/grub.d/10_linux ###
menuentry 'GNU/Linux' --class gnu-linux --class gnu --class os $menuentry_id_option 'gnulinux-simple-7133a901-388c-48ea-ad3e-0e0e94bed6ff' {
        load_video
        insmod gzio
        insmod part_msdos
        insmod fat
        search --no-floppy --fs-uuid --set=root E1E1-941A
        echo    'Loading Linux arm64-6.1.8-gentoo-arm64 ...'
        linux   /kernel-arm64-6.1.8-gentoo-arm64 root=/dev/mapper/lvg-rootfs ro dolvm root=UUID=7133a901-388c-48ea-ad3e-0e0e94bed6ff
        initrd  /initramfs-arm64-6.1.8-gentoo-arm64
        devicetree /u-boot.dtb
}
```

Now you should have a working Gentoo on your MangoPi MQ-Quad.

## /etc/inittab modification for UART

To correctly initialize your UART on boot, open `/etc/inittab` with an editor and change `ttyAMA0` to `ttyS0`