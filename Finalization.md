After previous steps you should get working Gentoo system, but without wifi and ability to `modprobe` modules.

If you need this functions, you should copy `/lib/mod*` and `/lib64/mod*` from initramfs to your SD card and compile kernel with support of [this wifi driver](https://github.com/lwfinger/rtl8723ds).