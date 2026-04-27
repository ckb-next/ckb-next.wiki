If you have problems connecting the device to your system (device doesn't respond and/or you experience long boot times when using the keyboard), try adding these quirks to your kernel's `cmdline`.

Usbhid quirks consist of colon-separated `VID` (vendor ID), `PID` (product ID) and flags. In order to get yours, open a terminal and execute:

```bash
lsusb | grep 1b1c | awk '{ split($6, a, ":"); print "0x" a[1] ":0x" a[2] ":0x20000408"}' | tr '\n' ',' | sed -e 's/,$/\n/;s/^0x/usbhid.quirks=0x/'
```

For example: `usbhid.quirks=0x1b1c:0x1b20:0x20000408`

For instructions on adding `cmdline` parameters in Ubuntu, see [this](https://wiki.ubuntu.com/Kernel/KernelBootParameters).

On Pop!\_OS you can run `sudo kernelstub -a usbhid.quirks=0x1b1c:0x1b20:0x20000408`.

If it still doesn't work, try replacing `0x20000408` with `0x4`. _Note that this will cause the kernel driver to ignore the device(s) completely, so you need to ensure ckb-daemon is running at boot or else you'll have no input. This will not work if you are using full-disk encryption._

See also: [USBCore Quirks](Troubleshooting-USBCore-Quirks).
