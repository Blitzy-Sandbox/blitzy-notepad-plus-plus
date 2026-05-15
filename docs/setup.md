# Building Notepad++

Notepad++ can be built either with Microsoft Visual Studio or with GCC via MinGW-w64. Notepad++ is always built **with** Boost regex (PCRE) support rather than the default C++11 `std::regex` ECMAScript engine that plain Scintilla uses.

## Microsoft Visual Studio

**Pre-requisites:**

- Microsoft Visual Studio 2022 version 17.5 (C/C++ Compiler, v143 toolset for win32, x64, and arm64).

A single Visual Studio solution produces three build artifacts:

- **`notepad++.exe`** — the editor executable (statically links `libSciLexer.lib`).
- **`libScintilla.lib`** — static library based on [Scintilla](https://www.scintilla.org/).
- **`libLexilla.lib`** — static library based on [Lexilla](https://www.scintilla.org/Lexilla.html).

### Build `notepad++.exe`

1. Open `PowerEditor\visual.net\notepadPlus.sln`.
2. Select a solution configuration (`Debug` or `Release`) and a solution platform (`x64`, `Win32`, or `ARM64`).
3. Build the Notepad++ solution like any normal Visual Studio project. This also builds the dependent Scintilla and Lexilla projects, producing `libScintilla.lib` and `libLexilla.lib` automatically — you do not normally need to build them by hand.

#### Build via nmake (optional)

Building the static libraries with `nmake` is no longer required, but the option is still available. The Boost sources are taken from [Boost 1.90.0](https://www.boost.org/users/history/version_1_90_0.html), stripped down to what the project needs and vendored under `boostregex/boost` in this repo.

1. Open the **Developer Command Prompt for Visual Studio**.
2. Change directory to `scintilla\win32\` and build with the same configuration as Notepad++:
    - Release: `nmake -f scintilla.mak`
    - Debug: `nmake DEBUG=1 -f scintilla.mak`
3. Change directory to `lexilla\src\` and build:
    - Release: `nmake -f lexilla.mak`
    - Debug: `nmake DEBUG=1 -f lexilla.mak`

## GCC (MinGW-w64)

If you have [MinGW-w64](https://www.mingw-w64.org/) installed, you can compile Notepad++ with GCC. MinGW-w64 can also be obtained through [MSYS2](https://www.msys2.org/) or [WinLibs](https://winlibs.com/). The MSYS2 toolchain is what is regularly exercised in CI.

Before building, ensure `$MinGW-root$\bin` is on your `PATH` (either via Windows settings or with `set PATH=$MinGW-root$\bin;%PATH%` per `cmd` session). If multiple MinGW-w64 versions are on `PATH`, only the first one will be picked up.

### Compiling the Notepad++ binary

1. Launch `cmd` and prepend `$MinGW-root$\bin` to `PATH` if necessary.
2. `cd` into `notepad-plus-plus\PowerEditor\gcc`.
3. Run `mingw32-make`.
4. The resulting 32-bit or 64-bit `notepad++.exe` is produced under `bin.i686` or `bin.x86_64` respectively, depending on the compiler's target CPU. The full path to the binary is printed at the end of the build.

### Useful make flags

- `DEBUG=1` — produce a debug build. The output directory is suffixed with `-debug`.
- `VERBOSE=1` — echo each command as it runs.
- `TARGET_CPU=x86_64` or `TARGET_CPU=i686` — force a specific architecture when the MinGW-w64 toolchain has multilib support.
- `CXX=clang++` — compile with Clang instead of GCC.
- `CLANGANALYZE=1` — additionally run the [Clang Static Analyzer](https://clang-analyzer.llvm.org/) during the build (use together with `CXX=clang++`).

The directory containing `notepad++.exe` also contains everything Notepad++ needs at runtime. When building outside `PowerEditor/gcc` (for example with `make -f`), the project path must not contain spaces, and the makefile of the project must be listed first.
