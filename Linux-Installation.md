---
This article is a stub. Don't edit it unless you know what you are doing. Don't follow it unless you know what you are doing.
---

> __NOTE__: If you build your own kernels, ckb-next requires the `uinput` flag to be enabled. It is located under `Device Drivers -> Input Device Support -> Miscellaneous devices -> User level driver support`. If you don't know what this means, you can safely ignore this.

# Distro-specific packages

* Fedora 24-26, CentOS/RHEL 7 (maintained by [@hevanaa](https://github.com/hevanaa)):
    * [`johanh/ckb`](https://copr.fedorainfracloud.org/coprs/johanh/ckb/) - based on `master` branch
* Arch Linux (maintained by [@makz27](https://github.com/makz27), [@light2yellow](https://github.com/light2yellow)):
    * [`aur/ckb-next`](https://aur.archlinux.org/packages/ckb-next) - based on the latest GitHub [release](https://github.com/mattanger/ckb-next/releases)
    * [`aur/ckb-next-git`](https://aur.archlinux.org/packages/ckb-next-git) - based on `master` branch
    * [`aur/ckb-next-latest-git`](https://aur.archlinux.org/packages/ckb-next-latest-git) - based on `newdev` branch
* Gentoo Linux - soon available by @mrueg

> __NOTE__: we are looking for maintainers to support other Linux distributions. Open an issue if you are willing to help.

# Build from source

Install `git` and clone the repository:

```console
git clone https://github.com/mattanger/ckb-next.git
cd ckb-next
```

ckb-next uses [CMake](https://cmake.org/) during the build process. See [CMake Options](https://github.com/mattanger/ckb-next/wiki/CMake-Options) for the list of available switches.

Install the required (cmake, glibc, Qt5, libudev, zlib, libappindicator, quazip) and optional (libpulse) packages:

* Arch Linux: `sudo pacman -S base-devel cmake libsystemd qt5-base zlib libappindicator quazip libpulse`
* Ubuntu (14.04): `sudo apt-get install build-essential cmake3 libudev-dev qt5-default zlib1g-dev libappindicator-dev libpulse-dev` (quazip5 is available through `WITH_SHIPPED_QUAZIP` CMake switch)
* Ubuntu (16.04+): `sudo apt-get install build-essential cmake libudev-dev qt5-default zlib1g-dev libappindicator-dev libpulse-dev libquazip5-dev`
* Fedora: `sudo dnf install gcc gcc-c++ make cmake glibc zlib-devel qt5-qtbase-devel quazip-qt5-devel libappindicator-devel systemd-devel`

Generate the desired configuration with CMake:

> __NOTE__: it is highly recommended to get familiar with [CMake Options](https://github.com/mattanger/ckb-next/wiki/CMake-Options) first.

```console
mkdir build && cd build
cmake -DCMAKE_BUILD_TYPE=Release ..
```

> __NOTE__: here and afterwards in any wiki article it is desireable to launch `cmake ...` in a clean `build` directory. So, every time you `cd` into the build directory do `rm -rf *` in it. Or at least try building in a clean `build` directory before reporting issues with CMake. Even though CMake is supposed to pick up all the changes, on early stages of CMake usage throughout the project certain changes to CMake scripts might prevent desired behaviour.

Compile and install:

```console
make
sudo make install
```

Launch `ckb-next` as you would normally do with a GUI program.

# Uninstallation

Use a package manager to uninstall if you are using a distro-specific package.

Otherwise, ckb-next provides `uninstall` target, but it's a bit hacky. You should recall all `-DOPTION=VALUE` flags you have used when generating the configuration for installation, build `install` target and then build `uninstall` target. For example:

```console
cmake -DCMAKE_BUILD_TYPE=Release -DWITH_GUI=OFF -DCMAKE_INSTALL_PREFIX=/usr -DCMAKE_INSTALL_LIBEXECDIR=lib ..
make
sudo make install
sudo make uninstall
```

The compilation and installation steps are required because `install` target generates an install manifest that later allows to determine which files to remove and what is their location.

> __NOTE__: this method works only with ckb-next >=0.2.9.

> __NOTE__: this method is the preferred and supported way to remove ckb-next.

> __NOTE__: this method will _not_ remove any of the files belonging to ckb-next <=0.2.8 or ckb <=0.2.7 _if they are not overlapping with ckb-next >=0.2.9_. It will only _ensure_ it is safe to remove any ckb-related files, whatever the version would be, and only remove ckb-next >=0.2.9 components.

If you have been using ckb-next 0.2.8 (with old `ckb` and `ckb-daemon` binaries) or even ckb <=0.2.7 (by ccMSC), you will have to remove files manually. First of all, you must terminate the GUI and stop the daemon. If you don't know how to do it, just repeat the process as above with minimal configuration:

```console
cmake -DCMAKE_BUILD_TYPE=Release ..
make
sudo make install
sudo make uninstall
```

This will ensure that it is safe to remove ckb and/or ckb-next files. While executing the first command above you will see:

```console
...
-- <init> detected
...
```

where `<init>` is one of:

* systemd
* Upstart
* OpenRC

Depending on that here is how to remove ckb-next <=0.2.8:

1. Remove the GUI:

    ```console
    sudo rm /usr/bin/ckb
    ```

2. Remove the daemon's service file:

    * systemd:
        ```console
        sudo rm /usr/lib/systemd/system/ckb-next-daemon.service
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
    ```

6. Remove the icon:

    ```console
    sudo rm /usr/share/icons/hicolor/512x512/apps/ckb.png
    ```

It is possible to encounter some leftovers, the steps above are not panacea. Upgrade to 0.2.9 and be free of doing that.
