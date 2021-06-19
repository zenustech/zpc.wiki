### Windows 10
```
mkdir build && cd build
cmake .. -G "Visual Studio 16 2019" -A x64
cmake --build . --parallel 4 --config Release
```
> Tested msvc2019 and msvc2019-clang
> Add *-DCMAKE_TOOLCHAIN_FILE=<PATH_TO_VCPKG>\scripts\buildsystems\vcpkg.cmake -DVCPKG_TARGET_TRIPLET=x64-windows* if using vcpkg as the cpp package manager. The default is conan.

Or open "x64 Native Tools Command Prompt for VS 2019", enter
```
mkdir build && cd build && cmake .. -A x64
cmake --build . --parallel 4 --config Release
```

### Ubuntu 20.04
```
mkdir build && cd build
cmake ..
make -j 4
```
> tested gcc10.2, clang++-11, clang++-12