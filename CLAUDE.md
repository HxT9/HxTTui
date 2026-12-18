# HxTTui

A terminal UI library in C++20 with a C API (`HxTTui/HxTTui.h`) and a .NET binding (`HxTTui.Net`).
HxTCode (`..\20261027 HxTCode`) is its main user: it references `HxTTui.Net` by relative path.

- How to use it: [docs/GUIDE.md](docs/GUIDE.md).
- Every function: [docs/API.md](docs/API.md).

## Map

| Path | What |
|---|---|
| `HxTTui/HxTTui.h` | The C API: the only exported interface. Its comments are the contract. |
| `HxTTui/HxTTui.cpp` | The C API over the C++ classes: handles, events, posts. |
| `HxTTui/Ui.h/.cpp` | The panel tree: layout, focus, event routing, rendering, toasts. Single-threaded. |
| `HxTTui/Widgets.h/.cpp` | `Panel` and the base widgets: text view, text box, text area, list, completer, spinner. |
| `HxTTui/Components.h/.cpp` | Scroll view, message, expander, choice, buttons, tabs, progress bar, question form. |
| `HxTTui/AgentWidgets.h/.cpp` | Todo list, tool card, status bar. |
| `HxTTui/Markdown.*`, `Highlight.*` | Markdown rendering, and code colors per language. |
| `HxTTui/ScreenBuffer.*` | Cells, styles, the `Painter`, and `renderDiff` (the VT output from one frame to the next). |
| `HxTTui/Terminal*.h/.cpp` | The terminal backends (Windows console, POSIX), picked by `TerminalFactory`. |
| `HxTTui/InputParser.*` | Raw input bytes to events (escape sequences, mouse, bracketed paste). Used by POSIX. |
| `HxTTui/Unicode.*`, `Utf8.h` | Char widths (wide chars, emoji, clusters) and UTF-8. |
| `HxTTui/Theme.h`, `Effects.*`, `Clipboard.*`, `Notify.h` | Theme colors, background effects, clipboard, notifications. |
| `HxTTui.Net/NativeMethods.cs` | The P/Invoke declarations (not every C function has one yet: see docs/API.md). |
| `HxTTui.Net/Tui.cs` | The .NET wrapper: `Tui`, its methods, and `UiEvent`. |
| `HxTTui_Tests/` | Unit tests (Visual Studio C++ test framework). They compile the sources in directly. |
| `HxTTui_TestConsole/` | A demo app that uses most widgets. |

## Build and test

MSBuild is Visual Studio's (`vswhere -latest -find MSBuild\**\Bin\MSBuild.exe`). `dotnet build`
can't build the C++ projects.

- Library: `MSBuild HxTTui/HxTTui.vcxproj -p:Configuration=Debug -p:Platform=x64`. The DLL always goes
  to `x64\<Configuration>\` in this repo (x86: `<Configuration>\`), whichever solution builds it.
- Tests: build `HxTTui_Tests/HxTTui_Tests.vcxproj` the same way, then run
  `vstest.console.exe HxTTui_Tests\x64\Debug\HxTTui_Tests.dll`.
- .NET binding: `dotnet build HxTTui.Net/HxTTui.Net.csproj -p:Platform=x64`. It copies the DLL from
  `x64\<Configuration>\`, so build the library first.
- Linux / macOS: `cmake -S . -B <build dir> && cmake --build <build dir>`.

## Rules

- **Only the C API is exported.** C++ classes are internal (`CXX_VISIBILITY_PRESET hidden`). A new
  feature needs a `HXTTUI_API` function in `HxTTui.h`, with a comment that says what it does, its
  events, and its edge cases.
- **A new C function goes everywhere in the same change:**
  1. `HxTTui.h` and `HxTTui.cpp`.
  2. A test in `HxTTui_Tests`.
  3. Its `NativeMethods` declaration and a `Tui` method in `HxTTui.Net`.
  4. A row in `docs/API.md`, and a line in `docs/GUIDE.md` when it's a new idea.
- Some older C functions have no .NET binding yet (marked **C only** in `docs/API.md`). Add one when
  a user needs it, and update the doc.
- **Keep the ABI in sync.** `HxTTuiEvent` and `NativeEvent` must match field by field. C `long` is
  32 bits on Windows and 64 on Linux, hence `CLong` in .NET. Enums in .NET (`EventType`,
  `NotifyFlags`, `BackgroundEffect`) follow the C order.
- **Threads:** everything runs on the UI thread except `HxTTui_stop` and `HxTTui_post`. Don't add
  locks to widgets; post to the UI thread instead.
- **Both platforms:** code that touches the terminal goes in `TerminalWindows` and `TerminalPosix`.
  Keep `CMakeLists.txt` in step with the `.vcxproj` source lists.
- **Line endings:** most files are CRLF; keep them so. These are LF: `HxTTui/Ui.h`,
  `HxTTui/TerminalPosix.h`, `HxTTui_Tests/RunLoopTests.cpp`.
- A breaking change to the C API or to `Tui` breaks HxTCode: build and test it too.
