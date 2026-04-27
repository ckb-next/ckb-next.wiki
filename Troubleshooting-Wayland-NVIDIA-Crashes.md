There are a few things to try if you are experiencing crashes on Wayland with NVIDIA GPUs.

Try running with the following commands:

```bash
XDG_SESSION_TYPE=x11 ckb-next
__NV_DISABLE_EXPLICIT_SYNC=1 ckb-next
QT_QPA_PLATFORM=xcb ckb-next
```

Try install from source, and if that doesn't work try building against Qt6

This [issue](https://github.com/ckb-next/ckb-next/issues/1097#issuecomment-2379504228) provides further reading

To persist these changes, you can edit the desktop files. First for the application in the system menu/dash:

```bash
cp /usr/share/applications/ckb-next.desktop ~/.local/share/applications/
nano ~/.local/share/applications/ckb-next.desktop
```

and add `env VARIABLE=VALUE` before the `ckb-next` command, right after `Exec=`.

Example:

```
# Exec=/usr/bin/ckb-next
Exec=env __NV_DISABLE_EXPLICIT_SYNC=1 /usr/bin/ckb-next
```

Then, if you have autostart enabled in ckb-next's settings, first copy the autostart file and edit the copy in the same way as before:

```
cp ~/.config/autostart/ckb-next.autostart.desktop ~/.config/autostart/ckb-next.custom.desktop
nano ~/.config/autostart/ckb-next.custom.desktop
```

Then, make sure to _disable autostart from ckb-next's settings_.
