Welcome to the **forge** wiki!

Document Outline:
* [Forge Dependencies](#forge-dependencies)
* [Cloning Forge](#cloning-forge)
* [CMake Options of Forge](#cmake-options-of-forge)
* [OS Specific Build Steps](#os-specific-build-steps)
    * [Windows](#windows)
        * [Prerequisites](#prerequisites)
        * [Build Steps](#build-steps)
        * [Install Dependencies](#install-dependencies)
    * [Linux](#linux)
        * [Prerequisites](#prerequisites-1)
        * [Install Dependencies](#install-dependencies-1)
        * [Build Steps](#build-steps-1)
    * [OSX](#osx)
        * [Prerequisites](#prerequisites-2)
        * [Install Dependencies](#install-dependencies-2)
        * [Build Steps](#build-steps-2)

# Forge Dependencies

- [GLFW][1] or [SDL2][2]
- [freetype][3]
- [boost][4] - not a runtime dependency.
- [FreeImage][5] - (optional).
- [fontconfig][6] on Linux and OSX.
- Documentation Generation (preferred & recommended version of python is 3.\*)
    * [Doxygen][7]
    * [Sphinx][8] with extensions: [Breathe][9], [recommonmark][10]

**Linux/Unix**: Dependencies should be available via respective package managers.
**Windows**: We recommend [vcpkg][11].

# Cloning Forge

``` bash
$ git clone https://github.com/arrayfire/forge.git
```

# CMake Options of Forge

CMake Options:

| Options               | Descrition                  | Default             |
| --------------------- | --------------------------- | -----------         |
| BUILD_SHARED_LIBS     | Build Shared Library        | ON                  |
| CMAKE_BUILD_TYPE      | Set build type              | Release<sup>1</sup> |
| CMAKE_INSTALL_PREFIX  | Location for install target | \<path\>            |
| FG_BUILD_DOCS         | Build documentation         | ON <sup>2</sup>     |
| FG_BUILD_EXAMPLES     | Build examples              | ON <sup>3</sup>     |
| FG_RENDERING_BACKEND  | Choice of Rendering backend | OpenGL <sup>4</sup> |
| FG_USE_WINDOW_TOOLKIT | Choice of window toolkit    | glfw3  <sup>5</sup> |
| FG_WITH_FREEIMAGE     | Use Freeimage library       | ON <sup>6</sup>     |

- <sup>1</sup> Defaults to `Debug` for cloned repository, `Release` otherwise.
- <sup>2</sup> Turned ON if doxygen is found.
- <sup>3</sup> CPU examples are built always. CUDA & OpenCL examples are built if CUDA toolkit and OpenCL libraries are found.
- <sup>4</sup> Currently, only `OpenGL` available.
- <sup>5</sup> SDL2 is the only current alternative.
- <sup>5</sup> FreeImage support only turned ON if dev package is found.

# OS Specific Build Steps

## Windows

### Prerequisites

- Microsoft Visual Studio 2017 or later
- [CMake][12] v3.5.1 and above
- [vcpkg][11] (latest version)

### Build Steps

__1. Configure__

Dependency installation is also taken care of by the below cmake configure command.
```cmd
cd forge
mkdir build
cd build
cmake -G "Visual Studio 16 2019" -A x64 \
  -DCMAKE_TOOLCHAIN_FILE="<vcpkg_dir>\scripts\buildsystems\vcpkg.cmake" \
  -DVCPKG_MANIFEST_DIR=..\vcpkg ..
```


If you are building the CUDA examples with Visual Studio 2017 (v15.5 and
above), you will need to point to the v140(or later) toolset during the configuration
step:

```cmd
cmake -Tv140 -G "Visual Studio 15 2017 Win64" \
  -DCMAKE_TOOLCHAIN_FILE="<vcpkg_dir>\scripts\buildsystems\vcpkg.cmake" ..
```

Follow the instructions from [here](https://blogs.msdn.microsoft.com/vcblog/2017/11/15/side-by-side-minor-version-msvc-toolsets-in-visual-studio-2017) to install v140 toolset in Visual Studio 2017.

__2. Build ArrayFire__

Once Forge has been configured, you may build Forge by opening the
`build\Forge.sln` file in Visual Studio.

### Install Dependencies

With latest master, there is no need to install dependencies manually. However, in the case your workflow is setup in such fashion do keep note of the following points.
- Using freetype installed in vcpkg folder is sufficient for developement purposes. However, if the intention behind building forge is to create a custom package(using `cpack`), then we recommend using a static version of freetype that can be installed in vcpkg using the instructions from [this][13] page.
- As of writing this page, there is an issue with freetype (dynamic library version) provided by vcpkg when we do the following: freetype link-library(lib file) is installed instead of the dll file. Until this is fixed upstream, the above mentioned work around can be employed to correctly package forge usign `cpack`.
```cmake
install(FILES $<TARGET_FILE:Freetype::Freetype> ...)
```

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
sudo apt-get install -y libboost-all-dev libfontconfig1-dev libfreeimage-dev libglfw3-dev
```
Fontconfig package installs freetype as it's dependency.

### Build Steps

```bash
cd /path/to/dir/forge
mkdir build && cd build && cmake ..
make -j8 # or number of threads of your choosing
```
The default installation prefix is `/usr/local`. That is, includes are installed to `/usr/local/include`, libs are installed to `/usr/local/lib`, and examples are installed to `/usr/local/forge`.

To change the install prefix use 
``` bash
cmake .. -DCMAKE_INSTALL_PREFIX=/path/to/install/dir
```

**NOTE:** If the default `gcc` on your machine is gcc >= 6.1 and you will have to do the following to build CUDA examples.

For example on archlinux, you'd have to install gcc version suitable for CUDA compilation from the Arch repositories and then run the followinng commad.

``` bash
cmake .. -DCMAKE_INSTALL_PREFIX=/path/to/install/dir -DCUDA_HOST_COMPILER:FILEPATH=/usr/bin/g++-<compatible-version-number>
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
brew install boost fontconfig freeimage glfw3
```

### Build Steps

```bash
cd /path/to/dir/forge
mkdir build && cd build && cmake ..
make -j8 # or number of threads of your choosing
```
The default installation prefix is `/usr/local`. That is, includes are installed to `/usr/local/include`, libs are installed to `/usr/local/lib`, examples are installed to `/usr/local/forge`.

To change the install prefix use 
``` bash
cmake .. -DCMAKE_INSTALL_PREFIX=/path/to/install/dir
```

### Installation

Make sure you are still in `build` folder, then:

``` bash
make install
```

[1]: http://www.glfw.org/
[2]: https://www.libsdl.org/
[3]: http://www.freetype.org/
[4]: https://www.boost.org/
[5]: http://freeimage.sourceforge.net/
[6]: http://www.freedesktop.org/wiki/Software/fontconfig/
[7]: http://doxygen.nl/
[8]: http://www.sphinx-doc.org/
[9]: https://breathe.readthedocs.io/en/latest/
[10]: https://recommonmark.readthedocs.io/en/latest/
[11]: https://github.com/Microsoft/vcpkg
[12]: https://cmake.org/download/
[13]: https://github.com/arrayfire/forge/wiki/Static-freetype-library-in-x64-windows-triplet-of-vcpkg