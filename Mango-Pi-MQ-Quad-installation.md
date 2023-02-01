As I bought my [Mango Pi MQ-Quad](https://mangopi.org/mqquad) SBC,
I realized that information about installing Linux distros on this hardware is scarce.

People and manufacturers built different Linuxes, but this approach contradicts with my way
of minimizing and tuning distro for particular needs.

I'm a Gentoo user, and this repository as a whole is a bundle of scripts that helps to install
Gentoo Linux unattended and tune packages in advance.

Installation of Gentoo Linux on Mango Pi MQ-Quad consists of:

0. Installing Gentoo on your PC/VM or downloading docker image (i didn't test it yet, but i think it should work as expected)
1. Cross-compiling packages for board
2. Cross-compiling kernel for board
3. Installing cross-compiled packages and kernel in chroot
4. Modifying GRUB configuration for correct booting