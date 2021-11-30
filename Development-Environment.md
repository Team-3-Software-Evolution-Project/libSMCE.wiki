# Development Environment

## Contents:
* [General principles](#general-principles)
  - [The software we use](#the-software-we-use)
  - [Supported compilers](#supported-compilers)
  - [Picking an IDE](#picking-an-ide)
* [Windows recommended setup](#windows-recommended-setup)
* [macOS recommended setup](#macos-recommended-setup)

## General principles

### The software we use

As outlined in our [README](https://github.com/ItJustWorksTM/libSMCE/blob/master/README.md) file, to work on libSMCE you will need:
- A C++20 compiler
- CMake >= 3.16 (as well as a build system; best is [Ninja](https://ninja-build.org/))
- Boost >= 1.74 (or else it will be fetched during build configuration)
- OpenSSL

What is not required for building or running libSMCE, but is very handy for development, is listed below:
- ClangFormat & ClangTidy
- Doxygen
- Debugger (GDB, LLDB, WinDbg)
- Memory analyzer (Valgrind)
- MQTT broker (Eclipse Mosquitto, Hummingbird, and alike)
- Packaging tools
    - Debian/Ubuntu: Debian package development tools (`dpkg-dev`)
    - RHEL/Fedora & openSUSE: RPM development tools (`rpmdevtools`)
    - Windows: WiX Toolset


### Supported compilers

- Linux/BSD: both GCC and Clang/LLVM are great.

- Windows: MSVC (the C++ toolchain of Microsoft Visual Studio) or Clang-cl are your options.

- macOS: AppleClang (from XCode command line tools), GCC and Clang/LLVM will work.

Note that the more compilers you have at hand, the better for debugging.

### Picking an IDE

As long as you have syntax highlighting for C++ and CMake, whatever you are most used to is probably best.

We use CLion, along with the CMake Plus plugin, since it has integrations for all the surrounding tools we need.

## Windows recommended setup

0. [Install Chocolatey](https://chocolatey.org/install)
1. Install CMake:  
   `choco install cmake -y --installargs 'ADD_CMAKE_TO_PATH=System'`
2. Install OpenSSL, Ninja, Git, Doxygen, and WiX:  
   `choco install openssl ninja git doxygen.install wixtoolset -y`
3. Install MSVC (warning: may take some time):  
  `choco install visualstudio2019buildtools -y --package-parameters "--add Microsoft.VisualStudio.Workload.VCTools --includeRecommended --passive --locale en-US"`

## macOS recommended setup

0. [Install Homebrew](https://brew.sh/)
1. Install CMake:  
   `brew install --cask cmake`
2. Install Boost, OpenSSL, ArduinoCLI, Ninja, Doxygen, and Git:  
   `brew install boost openssl ninja doxygen git`
3. Install GCC & Clang/LLVM:  
   `brew install gcc llvm`
4. Install AppleClang:  
   `xcode-select --install`

_Note: If you are running macOS Catalina or earlier, you might get a message saying that the software is no longer present on Apple's update servers. In that case, go download the latest stable (non-beta) package on the [Apple Developer Downloads page](https://developer.apple.com/download/more/?name=for%20Xcode)._


