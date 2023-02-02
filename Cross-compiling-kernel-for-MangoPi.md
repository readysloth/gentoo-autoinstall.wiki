To cross-compile kernel I use generic arm64 config from `gentoo-kernel-bin`
package, which is copied to `scripts/configs/gentoo-kernel-VERSION.config` in
mango-pi branch of this repository.

My kernel build command is simple:
```bash
genkernel --lvm \
          --e2fsprogs \
          --mountboot \
          --busybox \
          --no-install \
          --all-ramdisk-modules \
          --cross-compile=ARCHITECTURE-VENDOR-OS-LIBC \
          --kernel-config=PATH_TO_CONFIG \
          all
```
You can add `--menuconfig` option, if you want to change supplied configuration.

Example:

```bash
genkernel --lvm \
          --e2fsprogs \
          --mountboot \
          --busybox \
          --no-install \
          --all-ramdisk-modules \
          --cross-compile=aarch64-unknown-linux-gnu
          --kernel-config=/gentoo-autoinstall/scripts/configs/gentoo-kernel-6.1.8.config \
          all
```

We will use created kernel and initrd after gentoo installation.