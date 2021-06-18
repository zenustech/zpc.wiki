### Windows 10
```
mkdir build && cd build
cmake .. -G "Visual Studio 16 2019" -A x64
cmake --build . --parallel 4 --config Release
```
> tested msvc2019-clang
> add *-DCMAKE_TOOLCHAIN_FILE=<PATH_TO_VCPKG>\scripts\buildsystems\vcpkg.cmake -DVCPKG_TARGET_TRIPLET=x64-windows* if using vcpkg as the cpp package manager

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
> tested gcc10.2, clang++-11