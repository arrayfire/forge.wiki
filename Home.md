Welcome to the **forge** wiki!

Overview:
* [Building from Source](#building-from-source)
    * [Windows](#windows)
        * [Prerequisites](#prerequisites)
        * [Install Dependencies](#install-dependencies)
        * [Build Steps](#build-steps)
    * [Linux](#linux)
        * [Prerequisites](#prerequisites-1)
        * [Install Dependencies](#install-dependencies-1)
        * [Build Steps](#build-steps-1)
    * [OSX](#osx)
        * [Prerequisites](#prerequisites-2)
        * [Install Dependencies](#install-dependencies-2)
        * [Build Steps](#build-steps-2)

# Building from Source

Clone _forge_ repository.

``` bash
$ git clone https://github.com/arrayfire/forge.git
```

CMake Options:

| Options               | Descrition               | Default             |
| --------------------- | ------------------------ | -----------         |
| FG_BUILD_DOCS         | Build documentation      | ON <sup>1</sup>     |
| FG_BUILD_EXAMPLES     | Build examples           | ON <sup>2</sup>     |
| FG_ENABLE_HUNTER      | Enable Hunter packager   | OFF                 |
| FG_USE_SYSTEM_CL2HPP  | Use system cl2.hpp header| OFF                 |
| FG_USE_WINDOW_TOOLKIT | Choice of window toolkit | glfw3  <sup>3</sup> |
| FG_WITH_FREEIMAGE     | Use Freeimage library    | ON                  |
| CMAKE_BUILD_TYPE      | Set build type           | Release             |

- <sup>1</sup> If doxygen is found.
- <sup>2</sup> CPU examples are built always. CUDA & OpenCL examples are built if CUDA toolkit and OpenCL libraries are found.
- <sup>3</sup> SDL2 is the only current alternative.


## Windows

### Prerequisites

- Microsoft Visual Studio 2015 or later
- [CMake](https://cmake.org/download/) v3.5.1 and above
- [vcpkg](https://github.com/Microsoft/vcpkg) (latest version)

### Install Dependencies

```
vcpkg install --triplet x64-windows boost freeimage freetype glbinding glfw3 glm
```
Using freetype installed using the above command is sufficient for developement purposes. However, if the intention behind building forge is to create a custom package(using `cpack`), then we recommend using a static version of freetype that can be installed in vcpkg using the instructions from [this](https://github.com/arrayfire/forge/wiki/Static-freetype-library-in-x64-windows-triplet-of-vcpkg) page.

As of writing this page, there is an issue with freetype (dynamic library version) provided by vcpkg when we do the following
```cmake
install(FILES $<TARGET_FILE:Freetype::Freetype> ...)
```
freetype link-library(lib file) is installed instead of the dll file. Until this is fixed upstream, the above mentioned work around can be employed to correctly package forge usign `cpack`.

### Build Steps

__1. Configure__
```cmd
cd forge
mkdir build
cd build
cmake -G "Visual Studio 15 2017 Win64" \
  -DCMAKE_TOOLCHAIN_FILE="<vcpkg_dir>\scripts\buildsystems\vcpkg.cmake" ..
```

If you are building the CUDA examples with Visual Studio 2017 (v15.5 and
above), you will need to point to the v140 toolset during the configuration
step:

```cmd
cmake -Tv140 -G "Visual Studio 15 2017 Win64" \
  -DCMAKE_TOOLCHAIN_FILE="<vcpkg_dir>\scripts\buildsystems\vcpkg.cmake" ..
```

Follow the instructions from [here](https://blogs.msdn.microsoft.com/vcblog/2017/11/15/side-by-side-minor-version-msvc-toolsets-in-visual-studio-2017) to install v140 toolset in Visual Studio 2017.

__2. Build ArrayFire__

Once Forge has been configured, you may build Forge by opening the
`build\Forge.sln` file in Visual Studio.

## Linux

The instructions are based on Ubuntu 16.04. Change the packages and package manager to the distro of your choice.

### Prerequisites
* Required: gcc (>=4.7), g++, git (>=1.8), make, cmake(v3.5.1 and above)
* Recommended: FreeImage (version 3), cmake-curses-gui

``` bash
sudo apt-get install -y build-essential git cmake
sudo apt-get install -y cmake-curses-gui
```

### Install Dependencies

```bash
sudo apt-get install -y libboost-all-dev libfontconfig1-dev libfreeimage-dev libglfw3-dev libglm-dev
```
Please follow instructions over [here](https://github.com/cginternals/glbinding#install-instructions) to install **glbinding**. Fontconfig package installs freetype as it's dependency.

### Build Steps

```bash
cd /path/to/dir/forge
mkdir build && cd build
cmake .. -DCMAKE_BUILD_TYPE=Release
make -j8 # or number of threads of your choosing
```
The default installation prefix is `/usr/local`. That is, includes are installed to `/usr/local/include`, libs are installed to `/usr/local/lib`, tests and examples are installed to `/usr/local/forge`.

To change the install prefix use 
``` bash
cmake .. -DCMAKE_INSTALL_PREFIX=/path/to/install/dir
```

**NOTE:** If the default `gcc` on your machine is gcc >= 6.1 and you will have to do the following to build CUDA examples.

For example on archlinux, you'd have to install gcc5 from the repositories and then run the followinng commad.

``` bash
cmake .. -DCMAKE_INSTALL_PREFIX=/path/to/install/dir -DCUDA_HOST_COMPILER:FILEPATH=/usr/bin/g++-5
```

Then run `make install` (use sudo to install to system directories).

## OSX

The instructions are based on OSX 10.9 or later.

### Prerequisites
* Required: cmake(v3.5.1 and above)

``` bash
brew install cmake
```

### Install Dependencies

```bash
brew install boost fontconfig freeimage glbinding glfw3 glm
```

### Build Steps

```bash
cd /path/to/dir/forge
mkdir build && cd build
cmake .. -DCMAKE_BUILD_TYPE=Release
make -j8 # or number of threads of your choosing
```
The default installation prefix is `/usr/local`. That is, includes are installed to `/usr/local/include`, libs are installed to `/usr/local/lib`, tests and examples are installed to `/usr/local/forge`.

To change the install prefix use 
``` bash
cmake .. -DCMAKE_INSTALL_PREFIX=/path/to/install/dir
```
