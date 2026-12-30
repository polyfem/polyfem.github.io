# C++ Library

![Build](https://github.com/polyfem/polyfem/workflows/Build/badge.svg)

PolyFEM in C++ uses modern CMake and is cross-platform.

## Compilation

All the C++ dependencies required to build the code are automatically downloaded through CMake. We test PolyFEM on macOS, Linux, and Windows, and it should build out-of-the-box with CMake:

```sh
mkdir build
cd build
cmake ..
make -j4
```

Python 3, including its development headers, is required unless the Python expressions are disabled with `-DPOLYFEM_WITH_PYTHON=OFF`.

The code of the bases is generated and part of the repository, it is not computed during the build. The Python scripts to generate it again are in `src/polyfem/autogen` and require `numpy` and `sympy`.

## Usage

The main executable, `./PolyFEM_bin`, can be used as a command-line interface. Simply run:

```sh
./PolyFEM_bin --help
```

More detailed documentation can be found in the [tutorial](tutorials/getting_started.md).
