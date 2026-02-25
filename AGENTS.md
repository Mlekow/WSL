# AGENTS.md

## Cursor Cloud specific instructions

### Project overview

This is the **Windows Subsystem for Linux (WSL)** open-source codebase. It is a native Windows application (C++20/C#/.NET 8) built with CMake + Visual Studio (MSVC). The full Windows build requires Windows, Visual Studio 2022, Windows SDK 26100, and NuGet packages from an Azure DevOps feed. See `doc/docs/dev-loop.md` for the full Windows build instructions.

### What can be done on Linux (Cloud Agent environment)

The full CMake build (`cmake .` / `cmake --build .`) **cannot** run on Linux — it requires Windows SDK, MSVC, and NuGet infrastructure. On a Linux Cloud Agent, the following subset of development activities is available:

| Activity | Command | Notes |
|---|---|---|
| **Linux unit tests — build** | `cd test/linux/unit_tests && make CFLAGS="-ggdb -Werror -Wno-format-truncation -Wno-format-overflow -Wno-nonnull -D_GNU_SOURCE=1"` | GCC 13 needs `-Wno-nonnull` for `poll.c` (test code intentionally passes NULL). Requires `libmount-dev`. |
| **Linux unit tests — run** | `sudo ./wsl_unit_tests <testname>` | Needs `/data/test/log` directory (`sudo mkdir -p /data/test/log`). Many tests are WSL-specific and will fail/hang on a standard Linux kernel; `brk`, `eventfd`, `sysinfo`, `dup` work well. |
| **Lint (clang-format)** | `clang-format --dry-run --Werror <files>` | Uses `.clang-format` at repo root. Install `clang-format` package. |
| **Documentation — build** | `cd doc && mkdocs build` | Requires `pip install mkdocs mkdocs-mermaid2-plugin`. |
| **Documentation — serve** | `cd doc && mkdocs serve` | Serves at `http://127.0.0.1:8000/`. |
| **Python tooling** | `pip install -r distributions/requirements.txt` / `pip install -r tools/devops/requirements.txt` | For distribution and devops scripts. |

### Gotchas

- The Linux unit test binary (`wsl_unit_tests`) expects a log directory at `/data/test/log/`. Create it with `sudo mkdir -p /data/test/log` before running tests.
- Some unit tests (e.g. `fork`, `epoll`) may hang or fail on a non-WSL Linux kernel because they test WSL-specific behavior. Use `timeout` when running untrusted test names.
- The main CMake build is Windows-only. Do not attempt `cmake .` on Linux — it will fail looking for Windows SDK and Visual Studio.
