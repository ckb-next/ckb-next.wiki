For kernel versions 4.17 and higher, you can add the following usbcore quirks to the `cmdline` to work around issues such as devices not being recognised.

To generate the appropriate ones, execute:

```bash
lsusb | grep 1b1c | awk '{ split($6, a, ":"); print a[1] ":" a[2] ":gn"}' | tr '\n' ',' | sed -e 's/,$/\n/;s/^/usbcore.quirks=/'
```

For example: `usbcore.quirks=1b1c:1b2e:gn`

See also: [USBHID Quirks](Troubleshooting-USBHID-Quirks).
