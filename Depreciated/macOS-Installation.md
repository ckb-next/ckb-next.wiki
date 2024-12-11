# macOS is no longer officially supported. For more information, please refer to [issue #660](https://github.com/ckb-next/ckb-next/issues/660).

# Pre-built package

Download the latest `.dmg` file from [Releases](https://github.com/ckb-next/ckb-next/releases), double-click and follow the instructions.

**Only download the `-legacy` one if you are running OSX 10.11 or earlier.**

> __NOTE__: we are looking for maintainers to support Homebrew, MacPorts etc. Open an issue if you are willing to help.


# Build from source

Install the latest version of Xcode from the App Store. Then open a terminal and execute `xcode-select --install` to install Command Line Tools. Then open Xcode, accept the license agreement and wait for it to install any additional components. After you finally see the "Welcome to Xcode" screen, from the top bar choose `Xcode -> Preferences -> Locations -> Command Line Tools` and select an SDK version.

Install [Homebrew](https://brew.sh/) and the dependencies:

```console
brew install cmake qt5 quazip
```
> __NOTE__: If Qt is not found, you might need to temporarily add it to PATH.

## Semi-automatic installation

Install `git`, clone the repository, execute `quickinstall` and follow the instructions:

```console
git clone https://github.com/ckb-next/ckb-next.git
cd ckb-next
./quickinstall
```

## Manual installation
Install `git` and clone the repository:

```console
git clone https://github.com/ckb-next/ckb-next.git
cd ckb-next
```

> __NOTE__: git is the preferred way to obtain the source code, because it is used to obtain the version for the binary.

ckb-next uses [CMake](https://cmake.org/) during the build process. See [CMake Options](https://github.com/ckb-next/ckb-next/wiki/CMake-Options) for the list of available switches.

Generate the desired configuration with CMake, compile and install:

```console
cmake -H. -Bbuild -DCMAKE_BUILD_TYPE=Release -DSAFE_INSTALL=ON -DSAFE_UNINSTALL=ON
cmake --build build --target all -- -j
sudo cmake --build build --target install
```

# Uninstallation

If you were using a pre-built package of ckb-next or ckb (any version):

```console
killall -KILL ckb
killall -KILL ckb-next
sudo launchctl unload -w /Library/LaunchDaemons/org.ckb.daemon.plist
sudo launchctl unload -w /Library/LaunchDaemons/org.ckb-next.daemon.plist
sudo rm -rf /Applications/ckb.app
sudo rm -rf /Applications/ckb-next.app
sudo rm -rf /Library/LaunchDaemons/org.ckb.daemon.plist
sudo rm -rf /Library/LaunchDaemons/org.ckb-next.daemon.plist
sudo rm -rf /Library/Application\ Support/ckb-next-daemon
```
Some may return errors, but that should be expected.


Otherwise, ckb-next provides `uninstall` target, but it's a bit tricky. You should recall all `-DOPTION=VALUE` flags you have used when generating the configuration for installation, build `install` target and then build `uninstall` target. For example:

```console
cmake -H. -Bbuild -DCMAKE_BUILD_TYPE=Release -DSAFE_INSTALL=ON -DSAFE_UNINSTALL=ON -DWITH_GUI=OFF -DCMAKE_INSTALL_PREFIX=/usr -DCMAKE_INSTALL_LIBEXECDIR=lib
cmake --build build --target all -- -j
sudo cmake --build build --target install
sudo cmake --build build --target uninstall
```

The compilation and installation steps are required because `install` target generates an install manifest that later allows to determine which files to remove and what is their location.

> __NOTE__: this method works only with ckb-next >=0.3.0.

> __NOTE__: this method is the preferred and supported way to remove ckb-next.

> __NOTE__: this method will _not_ remove any of the files belonging to ckb-next <=0.2.9 or ckb <=0.2.7 _if they are not overlapping with ckb-next >=0.3.0_. It will only _ensure_ it is safe to remove any ckb-related files, whatever the version would be, and only remove ckb-next >=0.3.0 components.

If you have been using ckb-next <=0.2.9 (with old `ckb` and `ckb-daemon` binaries) or even ckb <=0.2.7 (by ccMSC), you will have to remove files manually. The example of removal for pre-built packages above is also suitable for removal after manual compilation. It is possible to encounter some leftovers, those commands are not panacea.
