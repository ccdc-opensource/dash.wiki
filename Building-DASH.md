# Building DASH

## Make sure your system has been set up correctly!

The instructions in this page will only work if you have followed the instructions in the [Provisioning a build machine](https://github.com/ccdc-opensource/dash/wiki/Provisioning-a-build-machine) page.

## Building commands

### Fetching the source code

Use the following command to clone the dash repository

`git clone ssh://git@github.com/ccdc-opensource/dash.git`

This will create a directory called dash on your disk.

### CMake Configuration

The following command line snippet will configure the build to:
* Use Ninja to build a Release version of DASH (with full optimisations)
* Use the Intel Fortran Compiler in its default location
* Use a copy of winteracter installed under a custom location (the default is C:\wint)
* Use the `dash` directory as a location for the source code
* Use a `bld` directory as a location for the the generated solution and build products
* Install DASH under the `install` directory when selecting the INSTALL target

```
call "C:\Program Files (x86)\Intel\oneAPI\setvars.bat"

"C:\Program Files\CMake\bin\cmake.exe" ^
    -G Ninja ^
    -S dash ^
    -B bld ^
    -DWINTERACTER_ROOT=C:\winteracter\winteracter-14.10d ^
    -DCMAKE_BUILD_TYPE=Release ^
    -DCMAKE_Fortran_COMPILER="C:/Program Files (x86)/Intel/oneAPI/compiler/2021.4.0/windows/bin/intel64/ifort.exe" ^
    -DCMAKE_INSTALL_PREFIX=install
```

### Building from the command line

The following powershell snippet will compile all fortran code using the build directory `bld` configured using the cmake command above

```
call "C:\Program Files (x86)\Intel\oneAPI\setvars.bat"
"C:\Program Files\CMake\bin\cmake.exe" --build bld
```

### Installing from source

The following powershell snippet will run the install target, thus installing all required binaries and resource files under the directory specified by the `-DCMAKE_INSTALL_PREFIX` setting

```
call "C:\Program Files (x86)\Intel\oneAPI\setvars.bat"
"C:\Program Files\CMake\bin\cmake.exe" --build bld --target install
```

### Creating an installer

The following powershell snippet will run the package target, thus creating:
* a compressed archive under the bld\_CPack_Packages\win32\7Z directory
* an executable MSI installer under the bld\_CPack_Packages\win32\WIX directory

```
call "C:\Program Files (x86)\Intel\oneAPI\setvars.bat"
"C:\Program Files\CMake\bin\cmake.exe" --build bld --target package
```

## Debugging DASH in Visual Studio

**Note**: the 2021.4.0 version of Intel oneAPI has a [bug](https://gitlab.kitware.com/cmake/cmake/-/issues/22773) that prevents this procedure from working correctly. Intel have suggested that a bug fix is incoming in December 2021.

Instead of using the Ninja CMake Generator, you need to use the "Visual Studio 16 2019" one like this:

```
call "C:\Program Files (x86)\Intel\oneAPI\setvars.bat"

"C:\Program Files\CMake\bin\cmake.exe" ^
    -G "Visual Studio 16 2019" ^
    -S dash ^
    -B bld-vs ^
    -DWINTERACTER_ROOT=C:\winteracter\winteracter-14.10d ^
    -DCMAKE_Fortran_COMPILER="C:/Program Files (x86)/Intel/oneAPI/compiler/2021.4.0/windows/bin/intel64/ifort.exe" ^
    -DCMAKE_INSTALL_PREFIX=install
```

This command will generate a DASH Visual Studio solution in the directory you specify with the -B flag (bld-vs if you copy paste the snippet above).

Open the solution, run the ALL_BUILD target to compile all executables and libraries and then run the INSTALL target to generate a complete DASH distribution folder in your install directory.

Right click on the DASH target, select Properties and in the Debug pane, select (your install directory)/bin as the current working directory for DASH. This will allow DASH to find the files it requires

Not doing the above will cause DASH to fail on startup.
