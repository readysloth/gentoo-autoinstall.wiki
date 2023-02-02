If you willing to install Gentoo on your machine or VM, you
should consider using [Gentoo Handbook](https://wiki.gentoo.org/wiki/Handbook:Main_Page/en)
or you can use scripted install from default branch of this repository.

If you prefer docker approach more, then :
1. pull `gentoo/stage3` with command `docker pull gentoo/stage3`
2. run it with command `docker run -it --rm gentoo/stage3:latest`
3. update repositories with command `emerge-webrsync`
4. install `sys-devel/crossdev` with command `emerge sys-devel/crossdev`
5. install `sys-kernel/genkernel` with command `emerge sys-kernel/genkernel`
6. install `app-emulation/qemu` with command
```bash
USE='
static-user
qemu_softmmu_targets_aarch64
qemu_user_targets_aarch64
' emerge app-emulation/qemu`
```

Now you should be good to go and proceed to cross-compile gentoo packages for
SBC *url*.