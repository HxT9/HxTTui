# HxTTui

A terminal UI library in C++ (Windows and POSIX terminals), with a C API and a .NET binding.

- [Guide](docs/GUIDE.md): the main ideas, hello world in C and C#, recipes.
- [API](docs/API.md): every function, with its .NET twin.

- `HxTTui/`: the library. It builds `HxTTui.dll` (Windows) or `libHxTTui.so` (Linux / macOS).
- `HxTTui.Net/`: the .NET binding. Reference `HxTTui.Net.csproj`: the DLL is copied to your output.
- `HxTTui_Tests/`: unit tests (Visual Studio test framework).
- `HxTTui_TestConsole/`: a small demo app.

## Build

- Windows: open `HxTTui.slnx` in Visual Studio. The DLL goes to `x64\<Configuration>\` (x86: `<Configuration>\`).
- Linux / macOS: `cmake -S . -B build && cmake --build build`.

The DLL must be built (Visual Studio or MSBuild) before `dotnet build` of a project that uses HxTTui.Net.

## License

MIT. See [LICENSE](LICENSE).
