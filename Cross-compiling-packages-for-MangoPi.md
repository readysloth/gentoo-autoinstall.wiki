You can read about details of cross-compilation in corresponding Gentoo wiki articles:
["Cross build environment"](https://wiki.gentoo.org/wiki/Cross_build_environment) and
["crossdev"](https://wiki.gentoo.org/wiki/Crossdev).

For cross-compilation of packages is recommended to use `binhost` branch of current repository, but first of all I recommend you to **carefully** read `packages.py` file and add/delete packages/use-flags you would (or would not) need.

Also, **carefully**, read description (and maybe explore implementation) of
command line arguments supplied to `build.py` script.

Example command for package building could look like this:

```bash
python3 build.py build -u ' -pulseaudio -su' aarch64-unknown-linux-gnu
```

Where `aarch64-unknown-linux-gnu` is a tuple `ARCHITECTURE-VENDOR-OS-LIBC`.

## After compilation

After compilation, you should cd to
`/usr/aarch64-unknown-linux-gnu/var/cache/binpkgs/`,
folder, where your cross-compiled packages reside.

You should start here some web-server, I prefer simple python server:

```bash
sudo python3 -m http.server 80 --bind 127.1
```

## If you are experienced gentoo user
You know that there are
[more than one way](https://wiki.gentoo.org/wiki/Binary_package_guide\#Setting_up_a_binary_package_host)
to set up binary package host, so if you really want to use different approach,
edit creation of binhost config in `system_install.py` on `mango-pi` branch
before installation

## If there are errors in package compilation

Don't worry, there would be some packages that fail to build. If pou running merged build, you should check `@world.stderr`, `@world.stdout`, `@system.stderr`, `@system.stdout` to see, if enough packages are built, or build process failed early on.

Another method is to see, how much packages generated in `binpkgs` folder:
```bash
find /usr/aarch64-unknown-linux-gnu/var/cache/binpkgs/ -name '*.xpak' | wc -l
```

My build have 428 packages.