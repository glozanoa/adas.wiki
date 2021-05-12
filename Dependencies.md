### Windows Users

To run `serial` algorithms you must have installed MinGW's package `g++`
```bash
mingw-get.exe install g++
```

If you want to run `multithread` algorithms you must have installed MinGW's package `mingw32-pthreads-w32`.
```bash
mingw-get.exe install mingw32-pthreads-w32
```
To compile examples using generated `Makefile` you must have installed MinGW's packages `mingw32-make`
```bash
mingw-get.exe install mingw32-make
```
Some examples use `Program Option - boost` library, so you must have installed [Boost](https://www.boost.org/users/download/) library. Check [Boost installation](https://github.com/glozanoa/adas/wiki/Boost) guide.

### Linux Users
Install `g++` compiler, `boost`, `make` and `CMake` with your package manager.