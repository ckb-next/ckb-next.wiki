---
This article is a stub. Don't edit it unless you know what you are doing. Don't follow it unless you know what you are doing.
---

# General information

All files required to create a `.mpkg` for macOS lie under `macos/`. The package is created on macOS with [Packages](http://s.sudre.free.fr/Software/Packages/about.html) tool, its template is saved under `macos/pkgproj/ckb-next.pkgproj`.

# Preparation

The package is generated based on a fixed up bundle, so first one needs to install it.

```console
git clone https://github.com/mattanger/ckb-next.git
cd ckb-next
mkdir build && cd build
cmake -DCMAKE_BUILD_TYPE=Release ..
make -j6
sudo make install
```

# Building

After executing the commands above you are ready to proceed with the Packages application. To generate the package, open the template using Packages and choose `Build -> Build` in the Menu Bar. However the testing process is inevitable, so you can choose `Build -> Build and Run` immediately.

Don't forget to:
* run `Build -> Clean` before building another one
* update ckb-next version in the main `CMakeLists.txt` after every annotated tag created in git

As a result you'll see `ckb-next_vX.Y.Z.mpkg` under `macos/pkgproj/build`.

> __TIP__: you can use package name in the template to name the `.mpkg` the way you like.
