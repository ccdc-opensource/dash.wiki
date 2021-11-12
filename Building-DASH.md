# Building DASH

## Requirements for Windows

* Intel Fortran Compiler
* CMake
* While DASH source is under the MIT Licence, building DASH currently requires a [Winteracter](http://www.winteracter.com/) Licence.
* Building the installer requires installing wix. We recommend using chocolatey to install the [wixtoolset](https://community.chocolatey.org/packages/wixtoolset) package.

## Building commands

### Fetching the source code

Use the following command to clone the dash repository

`git clone ssh://git@github.com/ccdc-opensource/dash.git`

This will create a directory called dash on your disk.

### CMake Configuration

The following **powershell** snippet will configure the build to:
* Use Visual Studio 2019 libraries
* Use the Intel Fortran Compiler in its default location
* Build 32-bit executables
* Use a copy of winteracter installed under a custom location (the default is C:\wint)
* Use the `dash` directory as a location for the source code
* Use a `bld` directory as a location for the the generated solution and build products
* Install DASH under the `install` directory when selecting the INSTALL target

```powershell
& "C:\Program Files\CMake\bin\cmake.exe" `
    -G "Visual Studio 16 2019" `
    -A Win32 `
    -S dash -B bld `
    -DWINTERACTER_ROOT=C:\winteracter\winteracter-14.10d `
    '-DCMAKE_Fortran_COMPILER=C:/Program Files (x86)/IntelSWTools/compilers_and_libraries/windows/bin/intel64_ia32/ifort.exe' `
    -DCMAKE_INSTALL_PREFIX=install

```

### Building from the command line

The following powershell snippet will compile all fortran code using the build directory `bld` configured using the cmake command above

`& "C:\Program Files\CMake\bin\cmake.exe" --build bld`

### Installing from source

The following powershell snippet will run the install target, thus installing all required binaries and resource files under the directory specified by the `-DCMAKE_INSTALL_PREFIX` setting

`& "C:\Program Files\CMake\bin\cmake.exe" --build bld --target install`

### Creating an installer

The following powershell snippet will run the package target, thus creating:
* a compressed archive under the bld\_CPack_Packages\win32\7Z directory
* an executable MSI installer under the bld\_CPack_Packages\win32\WIX directory

`& "C:\Program Files\CMake\bin\cmake.exe" --build bld --target package`

## Debugging DASH in Visual Studio

We recommend that you follow these steps:
* first run the cmake configuration as described above
* open the DASH Visual Studio solution that has been generated in your preferred build directory
* Run the ALL_BUILD target to compile all executables and libraries
* Run the INSTALL target to generate a complete DASH distribution folder in your install directory
* Right click on the DASH target, select Properties
* In the Debug pane, select (your install directory)/bin as the current working directory for DASH

This will allow DASH to find the files it requires
