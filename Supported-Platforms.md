Officially, we support any Linux, Windows, and macOS platform where [arduino-prelude](https://github.com/ItJustWorksTM/arduino-prelude/releases) (so by extension, [LLVM](https://llvm.org/)) is supported and a C++20 compiler is available.

In practice, we would expect BSD platforms to also work alright, although we never tried building libSMCE there - we encourage people to try, and would welcome help setting up a CI so we can officially support at least FreeBSD (OpenBSD and NetBSD are a nice plus).

We provide pre-built v1.4.0 binary packages for a few x86_64 platforms:

DEB:
- Debian 11 (Bullseye):
    [libsmce-bin](https://github.com/ItJustWorksTM/libSMCE/releases/download/v1.4.0/libsmce-bin_1.4-debian11.0_amd64.deb)
    [libsmce-dev](https://github.com/ItJustWorksTM/libSMCE/releases/download/v1.4.0/libsmce-dev_1.4-debian11.0_amd64.deb)
- Debian 10 (Buster):
    [libsmce-bin](https://github.com/ItJustWorksTM/libSMCE/releases/download/v1.4.0/libsmce-bin_1.4-debian10.0_amd64.deb)
    [libsmce-dev](https://github.com/ItJustWorksTM/libSMCE/releases/download/v1.4.0/libsmce-dev_1.4-debian10.0_amd64.deb)
- Ubuntu 21.10 (Impish):
    [libsmce-bin](https://github.com/ItJustWorksTM/libSMCE/releases/download/v1.4.0/libsmce-bin_1.4-ubuntu2110.0_amd64.deb)
    [libsmce-dev](https://github.com/ItJustWorksTM/libSMCE/releases/download/v1.4.0/libsmce-dev_1.4-ubuntu2110.0_amd64.deb)
- Ubuntu 21.04 (Hirsute):
    [libsmce-bin](https://github.com/ItJustWorksTM/libSMCE/releases/download/v1.4.0/libsmce-bin_1.4-ubuntu2104.0_amd64.deb)
    [libsmce-dev](https://github.com/ItJustWorksTM/libSMCE/releases/download/v1.4.0/libsmce-dev_1.4-ubuntu2104.0_amd64.deb)
- Ubuntu 20.10 (Groovy):
    [libsmce-bin](https://github.com/ItJustWorksTM/libSMCE/releases/download/v1.4.0/libsmce-bin_1.4-ubuntu2010.0_amd64.deb)
    [libsmce-dev](https://github.com/ItJustWorksTM/libSMCE/releases/download/v1.4.0/libsmce-dev_1.4-ubuntu2010.0_amd64.deb)
- Ubuntu 20.04 (Focal):
    [libsmce-bin](https://github.com/ItJustWorksTM/libSMCE/releases/download/v1.4.0/libsmce-bin_1.4-ubuntu2004.0_amd64.deb)
    [libsmce-dev](https://github.com/ItJustWorksTM/libSMCE/releases/download/v1.4.0/libsmce-dev_1.4-ubuntu2004.0_amd64.deb)

RPM:
- Fedora 35 (Rawhide):
    [libsmce](https://github.com/ItJustWorksTM/libSMCE/releases/download/v1.4.0/libsmce-1.4-1.fc35.x86_64.rpm)
    [libsmce-devel](https://github.com/ItJustWorksTM/libSMCE/releases/download/v1.4.0/libsmce-devel-1.4-1.fc35.x86_64.rpm)
    [libsmce-static](https://github.com/ItJustWorksTM/libSMCE/releases/download/v1.4.0/libsmce-static-1.4-1.fc35.x86_64.rpm)
- Fedora 34:
    [libsmce](https://github.com/ItJustWorksTM/libSMCE/releases/download/v1.4.0/libsmce-1.4-1.fc34.x86_64.rpm)
    [libsmce-devel](https://github.com/ItJustWorksTM/libSMCE/releases/download/v1.4.0/libsmce-devel-1.4-1.fc34.x86_64.rpm)
    [libsmce-static](https://github.com/ItJustWorksTM/libSMCE/releases/download/v1.4.0/libsmce-static-1.4-1.fc34.x86_64.rpm)
- Fedora 33:
    [libsmce](https://github.com/ItJustWorksTM/libSMCE/releases/download/v1.4.0/libsmce-1.4-1.fc33.x86_64.rpm)
    [libsmce-devel](https://github.com/ItJustWorksTM/libSMCE/releases/download/v1.4.0/libsmce-devel-1.4-1.fc33.x86_64.rpm)
    [libsmce-static](https://github.com/ItJustWorksTM/libSMCE/releases/download/v1.4.0/libsmce-static-1.4-1.fc33.x86_64.rpm)
- openSUSE Tumbleweed:
    [libsmce](https://github.com/ItJustWorksTM/libSMCE/releases/download/v1.4.0/libsmce-1.4-1.x86_64.rpm)
    [libsmce-devel](https://github.com/ItJustWorksTM/libSMCE/releases/download/v1.4.0/libsmce-devel-1.4-1.x86_64.rpm)
    [libsmce-static](https://github.com/ItJustWorksTM/libSMCE/releases/download/v1.4.0/libsmce-static-1.4-1.x86_64.rpm)
- OpenMandriva Lx 4.2:
    [libsmce](https://github.com/ItJustWorksTM/libSMCE/releases/download/v1.4.0/libsmce-1.4-1-omv4002.x86_64.rpm)
    [libsmce-devel](https://github.com/ItJustWorksTM/libSMCE/releases/download/v1.4.0/libsmce-devel-1.4-1-omv4002.x86_64.rpm)
    [libsmce-static](https://github.com/ItJustWorksTM/libSMCE/releases/download/v1.4.0/libsmce-static-1.4-1-omv4002.x86_64.rpm)

We also have more or less generic binaries for Linux, macOS (Darwin), and Windows, made with various compilers:
- [libSMCE-1.4-Darwin-x86_64-AppleClang.sh](https://github.com/ItJustWorksTM/libSMCE/releases/download/v1.4.0/libSMCE-1.4-Darwin-x86_64-AppleClang.sh)
- [libSMCE-1.4-Darwin-x86_64-AppleClang.tar.gz](https://github.com/ItJustWorksTM/libSMCE/releases/download/v1.4.0/libSMCE-1.4-Darwin-x86_64-AppleClang.tar.gz)
- [libSMCE-1.4-Darwin-x86_64-AppleClang.tar.xz](https://github.com/ItJustWorksTM/libSMCE/releases/download/v1.4.0/libSMCE-1.4-Darwin-x86_64-AppleClang.tar.xz)
- [libSMCE-1.4-Darwin-x86_64-Clang.sh](https://github.com/ItJustWorksTM/libSMCE/releases/download/v1.4.0/libSMCE-1.4-Darwin-x86_64-Clang.sh)
- [libSMCE-1.4-Darwin-x86_64-Clang.tar.gz](https://github.com/ItJustWorksTM/libSMCE/releases/download/v1.4.0/libSMCE-1.4-Darwin-x86_64-Clang.tar.gz)
- [libSMCE-1.4-Darwin-x86_64-Clang.tar.xz](https://github.com/ItJustWorksTM/libSMCE/releases/download/v1.4.0/libSMCE-1.4-Darwin-x86_64-Clang.tar.xz)
- [libSMCE-1.4-Darwin-x86_64-GNU.sh](https://github.com/ItJustWorksTM/libSMCE/releases/download/v1.4.0/libSMCE-1.4-Darwin-x86_64-GNU.sh)
- [libSMCE-1.4-Darwin-x86_64-GNU.tar.gz](https://github.com/ItJustWorksTM/libSMCE/releases/download/v1.4.0/libSMCE-1.4-Darwin-x86_64-GNU.tar.gz)
- [libSMCE-1.4-Darwin-x86_64-GNU.tar.xz](https://github.com/ItJustWorksTM/libSMCE/releases/download/v1.4.0/libSMCE-1.4-Darwin-x86_64-GNU.tar.xz)
- [libSMCE-1.4-Linux-x86_64-Clang.sh](https://github.com/ItJustWorksTM/libSMCE/releases/download/v1.4.0/libSMCE-1.4-Linux-x86_64-Clang.sh)
- [libSMCE-1.4-Linux-x86_64-Clang.tar.gz](https://github.com/ItJustWorksTM/libSMCE/releases/download/v1.4.0/libSMCE-1.4-Linux-x86_64-Clang.tar.gz)
- [libSMCE-1.4-Linux-x86_64-Clang.tar.xz](https://github.com/ItJustWorksTM/libSMCE/releases/download/v1.4.0/libSMCE-1.4-Linux-x86_64-Clang.tar.xz)
- [libSMCE-1.4-Linux-x86_64-GNU.sh](https://github.com/ItJustWorksTM/libSMCE/releases/download/v1.4.0/libSMCE-1.4-Linux-x86_64-GNU.sh)
- [libSMCE-1.4-Linux-x86_64-GNU.tar.gz](https://github.com/ItJustWorksTM/libSMCE/releases/download/v1.4.0/libSMCE-1.4-Linux-x86_64-GNU.tar.gz)
- [libSMCE-1.4-Linux-x86_64-GNU.tar.xz](https://github.com/ItJustWorksTM/libSMCE/releases/download/v1.4.0/libSMCE-1.4-Linux-x86_64-GNU.tar.xz)
- [libSMCE-1.4-Windows-AMD64-MSVC-Debug.7z](https://github.com/ItJustWorksTM/libSMCE/releases/download/v1.4.0/libSMCE-1.4-Windows-AMD64-MSVC-Debug.7z)
- [libSMCE-1.4-Windows-AMD64-MSVC-Debug.zip](https://github.com/ItJustWorksTM/libSMCE/releases/download/v1.4.0/libSMCE-1.4-Windows-AMD64-MSVC-Debug.zip)
- [libSMCE-1.4-Windows-AMD64-MSVC-Release.7z](https://github.com/ItJustWorksTM/libSMCE/releases/download/v1.4.0/libSMCE-1.4-Windows-AMD64-MSVC-Release.7z)
- [libSMCE-1.4-Windows-AMD64-MSVC-Release.zip](https://github.com/ItJustWorksTM/libSMCE/releases/download/v1.4.0/libSMCE-1.4-Windows-AMD64-MSVC-Release.zip)

