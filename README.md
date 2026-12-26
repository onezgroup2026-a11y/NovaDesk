# NovaDesk — Native Windows 11 Desktop Suite

NovaDesk is a lightweight native C++20/Win32 desktop customization project for Windows 11. It uses Direct2D/DirectWrite and a portable C++ core.

## Current implementation status

This repository is the current Phase 2 source baseline. It includes a native dock shell, JSON configuration, theme support, a clock and CPU/RAM widget panel, and startup-time multi-monitor dock creation. It does **not** yet include a complete native Settings dashboard, live display hot-plug reconciliation, or verified performance measurements. The visual preview is a prototype, not a live settings UI.

## Build on Windows

Requirements: Visual Studio 2022 with Desktop development with C++, Windows 11 SDK, CMake 3.20+, and Inno Setup 6.

```powershell
powershell -ExecutionPolicy Bypass -File .\scripts\make-installer.ps1
```

The expected installer output is `dist\NovaDesk-Setup-0.1.0-x64.exe`.

## Tests

Portable core tests can be run on Linux/macOS as well:

```bash
cmake -S . -B build -DNOVADESK_BUILD_APP=OFF -DNOVADESK_BUILD_TESTS=ON -DCMAKE_BUILD_TYPE=Release
cmake --build build --parallel 2
ctest --test-dir build --output-on-failure
```

The Windows MSVC build and real Windows 11 runtime behavior must be validated by the GitHub Actions workflow and on Windows hardware. A successful portable test run does not prove the Windows GUI build or dual-monitor behavior.

## CI

`.github/workflows/windows-installer.yml` runs the x64 MSVC build, CTest, installs Inno Setup, and uploads the installer as a workflow artifact when the Windows job succeeds.

## License

See [LICENSE](LICENSE).
