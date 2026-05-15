# Module Overview

The Notepad++ repository is composed of a small number of top-level directories. Each one plays a distinct role in producing the final `notepad++.exe`.

## PowerEditor/

`PowerEditor/` is the Notepad++ application itself — the Win32 UI, the menus and dialogs, settings handling, plugin loader, session management, and everything else that turns the underlying editing component into a full text editor. It contains:

- `PowerEditor/visual.net/notepadPlus.sln` — the master Visual Studio solution that drives the entire MSVC build.
- `PowerEditor/gcc/` — the `mingw32-make` makefiles used for the GCC / MinGW-w64 build path.

## scintilla/

`scintilla/` is the vendored copy of the [Scintilla](https://www.scintilla.org/) editing component. It provides the text buffer, painting, selection and caret model, styling, folding and the rest of the low-level editor primitives that Notepad++ embeds. Building it (via the `notepadPlus.sln` projects, or `scintilla\win32\scintilla.mak`) produces the static library **`libScintilla.lib`** that Notepad++ links against. Notepad++ patches Scintilla to use Boost.Regex from `boostregex/` instead of the default `std::regex`.

## lexilla/

`lexilla/` is the vendored copy of [Lexilla](https://www.scintilla.org/Lexilla.html), the collection of language lexers that pairs with Scintilla. Lexilla is responsible for syntax-highlighting rules for each supported language. Building it (via the solution, or `lexilla\src\lexilla.mak`) produces **`libLexilla.lib`**, which is statically linked into `notepad++.exe`.

## boostregex/

`boostregex/` contains a stripped-down snapshot of [Boost 1.90.0](https://www.boost.org/users/history/version_1_90_0.html), reduced to only what Boost.Regex needs. It is consumed by the Scintilla build so that Notepad++'s find-and-replace and regex search features use the PCRE-flavoured Boost.Regex engine rather than the C++11 ECMAScript engine that ships with Scintilla by default. In effect, `boostregex/` feeds into `libScintilla.lib`.

## Build artifacts

The relationship between the source modules and the final binary is:

```mermaid
flowchart LR
    scintilla[scintilla/] --> libScintilla[libScintilla.lib]
    boostregex[boostregex/] --> libScintilla
    lexilla[lexilla/] --> libLexilla[libLexilla.lib]
    libScintilla --> npp[notepad++.exe]
    libLexilla --> npp
    PowerEditor[PowerEditor/] --> npp
```

`libScintilla.lib` and `libLexilla.lib` are intermediate static libraries; `notepad++.exe` is the only end-user artifact and contains everything statically linked.

## Other top-level files

- **`appveyor.yml`** — AppVeyor CI configuration that drives Windows build matrices alongside the GitHub Actions workflow.
- **`nppGpgPub.asc`** — the public GPG key used to sign Notepad++ releases (Key ID `0x8D84F46E`, signer `don.h@free.fr`). End users can import it to verify release signatures.
- **`catalog-info.yaml`** — Backstage catalog descriptor that registers this repository as a component in the Blitzy developer portal.
