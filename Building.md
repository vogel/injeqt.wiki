## Dependencies

Injeqt dependencies are rather small:
* Qt5 Core module (`apt install qtbase5-dev-tools qtbase5-dev libqt5core5a`)
* CMake for building (`apt install cmake`)
* C++ compiler (`apt install clang` or `apt install g++`)
* git - if you want to download source code from gitub (`apt install git`)

## Downloading

You can download Injeqt as source code package from [Releases](https://github.com/vogel/injeqt/releases) page on Github. The newest version is [Injeqt 1.1](https://github.com/vogel/injeqt/archive/1.1.0.tar.gz).

If you want newest version from git use `git clone https://github.com/vogel/injeqt.git`

## Configuration

To configure get into directory with Injeqt sources and do the following:

    mkdir build && cd build
    cmake ..

CMake accepts several parameters:
* `-DCMAKE_INSTALL_PREFIX=<path>` - select path where Injeqt will be installed (default: `/usr/local`)
* `-DDISABLE_TESTS=ON` - do not build test suite
* `-DDISABLE_EXAMPLES=ON` - do not build examples

## Building

After cmake configuration finished build Injeqt with simple command:

    make -j

## Installing

To install Injeqt call:

    sudo make install

Injeqt headers will be avialable under `CMAKE_INSTALL_PREFIX/include` and so files under `CMAKE_INSTALL_PREFIX/lib`.