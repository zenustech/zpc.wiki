### Windows 10/11
```
mkdir build && cd build
cmake .. -G "Visual Studio 17 2022" -A x64
cmake --build . --parallel 4 --config Release
```
> Tested msvc2019, msvc2022, msvc2019-cl and msvc2022-cla
> Add *-DCMAKE_TOOLCHAIN_FILE=<PATH_TO_VCPKG>\scripts\buildsystems\vcpkg.cmake -DVCPKG_TARGET_TRIPLET=x64-windows* if using vcpkg as the cpp package manager. 

Or open "x64 Native Tools Command Prompt for VS 2022", enter
```
mkdir build && cd build && cmake .. -A x64
cmake --build . --parallel 4 --config Release
```

### Ubuntu 20/22
```
mkdir build && cd build
cmake ..
make -j 4
```
> tested gcc10.2, gcc11, clang++-11, clang++-12