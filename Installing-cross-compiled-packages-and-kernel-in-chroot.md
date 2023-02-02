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