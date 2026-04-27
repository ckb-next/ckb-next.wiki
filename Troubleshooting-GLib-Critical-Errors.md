Qt5 attempts to set a theme to blend in with your window system, but the theming engine contains bugs that can cause GLib critical errors when trying to open the ckb-next colour selector such as this:

```bash
GLib-GObject-CRITICAL **: g_type_add_interface_static: assertion 'G_TYPE_IS_INSTANTIATABLE (instance_type)' failed
```

These can be fixed by doing the following:

- Install `qt5ct`
  - Fedora 26+: `dnf install qt5ct qt5-qtstyleplugins`
  - Ubuntu 16.10+: `sudo apt-get install qt5ct qt5-style-plugins`
    - 16.04 users should install this PPA before running the above: `sudo add-apt-repository ppa:mati75/qt5ct; sudo apt-get update`
- `echo "export QT_QPA_PLATFORMTHEME=qt5ct" >> ~/.profile`
- **Log out and log in again.**
- Run `qt5ct`, select `gtk2` from the Style dropdown menu, and click OK.
- Restart ckb-next.
