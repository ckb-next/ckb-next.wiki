> __NOTE__: If you build your own kernels, ckb-next requires the `uinput` flag to be enabled. It is located under `Device Drivers -> Input Device Support -> Miscellaneous devices -> User level driver support`. If you don't know what this means, you can safely ignore this.

# Packages
## Official
* Fedora (28+)
     * `ckb-next` - based on latest release
* Arch Linux
     * [`aur/ckb-next`](https://aur.archlinux.org/packages/ckb-next) - based on the latest GitHub release
     * [`aur/ckb-next-git`](https://aur.archlinux.org/packages/ckb-next-git) - based on the `master` branch
* Void Linux (maintained by [@steinex](https://github.com/steinex)):
     * [`ckb-next`](https://github.com/void-linux/void-packages/tree/master/srcpkgs/ckb-next) - based on the latest release
* Ubuntu (18.04, 19.04, 19.10) or equivalent (Linux Mint 19, Pop!_OS)
     * [`tatokis/ckb-next`](https://launchpad.net/~tatokis/+archive/ubuntu/ckb-next) - based on the latest release
     * [`tatokis/ckb-next-git`](https://launchpad.net/~tatokis/+archive/ubuntu/ckb-next-git) - based on the `master` branch
## Unofficial
* Gentoo [overlay](https://github.com/orangeturtle739/panther) (maintained by [@orangeturtle739](https://github.com/orangeturtle739)):
    * [`app-misc/ckb-next-0.X.Y`](https://github.com/orangeturtle739/panther/tree/master/app-misc/ckb-next) - based on the latest GitHub release
    * [`app-misc/ckb-next-9999`](https://github.com/orangeturtle739/panther/tree/master/app-misc/ckb-next) - based on the `master` branch

# Build from source

Install the required packages:

* Arch Linux: `sudo pacman -S base-devel cmake libsystemd qt5-base zlib libappindicator-gtk2 quazip libpulse qt5-tools libxcb xcb-util-wm qt5-x11extras git`

* Debian/Ubuntu (18.04+): `sudo apt install build-essential cmake libudev-dev qt5-default zlib1g-dev libappindicator-dev libpulse-dev libquazip5-dev libqt5x11extras5-dev libxcb-screensaver0-dev libxcb-ewmh-dev libxcb1-dev qttools5-dev git`
* Ubuntu (16.04): `sudo apt install build-essential cmake libudev-dev qt5-default zlib1g-dev libappindicator-dev libpulse-dev libquazip5-dev libqt5x11extras5-dev libxcb-screensaver0-dev libxcb-ewmh-dev libxcb1-dev qttools5-dev-tools git`
<!-- * Ubuntu (14.04): `sudo apt-get install build-essential cmake3 libudev-dev qt5-default zlib1g-dev libappindicator-dev libpulse-dev qttools5-dev-tools` (quazip5 is available through `WITH_SHIPPED_QUAZIP` CMake switch) -->
* Fedora: `sudo dnf install gcc gcc-c++ make cmake glibc zlib-devel qt5-qtbase-devel quazip-qt5-devel libappindicator-devel systemd-devel pulseaudio-libs-devel qt5-linguist qt5-qtx11extras-devel xcb-util-wm-devel xcb-util-devel libxcb-devel git`

   If the above returns `nothing provides pkgconfig`, make sure `exclude=xorg-x11*` is commented or removed in `/etc/dnf/dnf.conf`
* OpenSUSE: `sudo zypper install gcc gcc-c++ make cmake linux-glibc-devel zlib-devel libqt5-qtbase-devel libappindicator-devel systemd-devel libpulse-devel quazip-qt5-devel libudev-devel libqt5-linguist-devel git`


And then run the following to download, compile, and install ckb-next:
```console
git clone https://github.com/ckb-next/ckb-next.git
cd ckb-next
./quickinstall
```

# Uninstallation

If using a package, uninstall ckb-next using the package manager.

If you built ckb-next from source using quickinstall, and haven't deleted the previous ckb-next folder, you can use

```console
cd ckb-next
sudo cmake --build build --target uninstall
```

If you used quickinstall, but no longer have the original folder, you can re-run quickinstall using the [instructions above](https://github.com/ckb-next/ckb-next/wiki/Linux-Installation#build-from-source), and then after it finishes, simply run

```console
sudo cmake --build build --target uninstall
```

If you ran cmake manually, you should recall all `-DOPTION=VALUE` flags (if any) you have used, build the `install` target and then build the `uninstall` target. For example:

```console
cmake -H. -Bbuild -DCMAKE_BUILD_TYPE=Release -DSAFE_INSTALL=ON -DSAFE_UNINSTALL=ON -DCMAKE_INSTALL_PREFIX=/usr -DCMAKE_INSTALL_LIBEXECDIR=lib
cmake --build build --target all -- -j 4
sudo cmake --build build --target install
sudo cmake --build build --target uninstall
```

The compilation and installation steps are required because `install` target generates an install manifest that later allows to determine which files to remove and what is their location.

> __NOTE__: this method works only with ckb-next >=0.2.9.

> __NOTE__: this method will _not_ remove any of the files which belong to ckb-next <=0.2.9 or ckb <=0.2.7 _if they are not overlapping with ckb-next >=0.3.0_. It will only _ensure_ it is safe to remove any ckb-related files, whatever the version would be, and only remove ckb-next >=0.3.0 components.

If you have been using ckb-next <=0.2.9 (with old `ckb` and `ckb-daemon` binaries) or even ckb <=0.2.7 (by ccMSC), you will have to remove files manually. First of all, you must terminate the GUI and stop the daemon. If you don't know how to do it, just repeat the process as above with minimal configuration:

```console
cmake -H. -Bbuild -DCMAKE_BUILD_TYPE=Release -DSAFE_INSTALL=ON -DSAFE_UNINSTALL=ON
cmake --build build --target all -- -j
sudo cmake --build build --target install
sudo cmake --build build --target uninstall
```

### Uninstallation of ckb-next < 0.3.0:

1. Remove the GUI:

    ```console
    sudo rm /usr/bin/ckb
    ```

2. Remove the daemon's service file:

    * systemd:
        ```console
        sudo rm /usr/lib/systemd/system/ckb-daemon.service
        ```
    * Upstart:
        ```console
        sudo rm /etc/init/ckb-daemon.conf
        ```
    * OpenRC:
        ```console
        sudo rm /etc/init.d/ckb-daemon
        ```

3. Remove the daemon:

    ```console
    sudo rm /usr/bin/ckb-daemon
    ```

4. Remove animations:

    ```console
    sudo rm -rf /usr/bin/ckb-animations
    sudo rm -rf /usr/lib/animations
    ```

5. Remove .desktop file:

    ```console
    sudo rm /usr/share/applications/ckb.desktop
    sudo rm /usr/local/share/applications/ckb.desktop
    ```

6. Remove the icon:

    ```console
    sudo rm /usr/share/icons/hicolor/512x512/apps/ckb.png
    sudo rm /usr/local/share/icons/hicolor/512x512/apps/ckb.png
    ```
