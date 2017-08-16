---
This article is a stub. Don't edit it unless you know what you are doing. Don't follow it unless you know what you are doing.
---

# Pre-built package

1. Download the latest `.mpkg` file from [Releases](https://github.com/mattanger/ckb-next/releases) page
2. Double-click or `open *.mpkg` from Terminal and follow the on-screen instructions

Launch `ckb-next` as you would normally do with a GUI program.

> __NOTE__: we are looking for maintainers to support Homebrew, MacPorts etc. Open an issue if you are willing to help.

# Build from source

Install `git` and clone the repository:

```console
git clone https://github.com/mattanger/ckb-next.git
cd ckb-next
```

> __NOTE__: git is the preferred way to obtain the source code, because it is used to versionize the binary.

ckb-next uses [CMake](https://cmake.org/) during the build process. See [CMake Options](https://github.com/mattanger/ckb-next/wiki/CMake-Options) for the list of available switches.

Install the latest version of Xcode from the App Store. While it's downloading, open the Terminal and execute `xcode-select --install` to install Command Line Tools. Then open Xcode, accept the license agreement and wait for it to install any additional components (if necessary). When you see the "Welcome to Xcode" screen, from the top bar choose `Xcode -> Preferences -> Locations -> Command Line Tools` and select an SDK version.

Open a terminal.

Install [Homebrew](https://brew.sh/) and execute:

```console
brew install qt5 quazip
```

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

If you were using a pre-built package of ckb-next or ckb (any version):

* Open a terminal
* Execute:
    ```console
    killall -9 ckb
    killall -9 ckb-next
    sudo unload -w /Library/LaunchDaemons/com.ckb.daemon.plist
    sudo unload -w /Library/LaunchDaemons/org.next.ckb.daemon.plist
    sudo rm -r /Applications/ckb.app
    sudo rm -r /Applications/ckb-next.app
    sudo rm /Library/LaunchDaemons/com.ckb.daemon.plist
    sudo rm /Library/LaunchDaemons/org.next.ckb.daemon.plist
    sudo rm /Library/Application\ Support/ckb-next-daemon
    ```

> __NOTE__: you will almost certainly receive a few errors like `No such file or directory`. Don't worry, it's okay.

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

If you have been using ckb-next 0.2.8 (with old `ckb` and `ckb-daemon` binaries) or even ckb <=0.2.7 (by ccMSC), you will have to remove files manually. The example of removal for pre-built packages above is also suitable for removal after manual compilation. It is possible to encounter some leftovers, those commands are not panacea.
