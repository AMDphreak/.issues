Chromium's Windows toolchain scripts, docs, and unit tests disagree on which Visual Studio versions are supported, and `build/vs_toolchain_unittest.py` fails on external setups running `DEPOT_TOOLS_WIN_TOOLCHAIN=0` with Visual Studio 2022 installed. I ran into this while setting up a local Windows checkout at Chromium `162.0.8251.0` (`07b4f15336dd6aaa5ead1aaf4f545eaeb14e61b1`).

## Findings (reproduced locally)

### 1. `build/vs_toolchain_unittest.py` leaks `DEPOT_TOOLS_WIN_TOOLCHAIN=0` into test fixtures

Two tests call `vs_toolchain.GetVisualStudioVersion()` _before_ entering `mock.patch.dict(os.environ, {'PATH': '/usr/bin', 'DEPOT_TOOLS_WIN_TOOLCHAIN': '1'}, clear=True)`:

- `build/vs_toolchain_unittest.py:155` (`test_set_environment_rebases_toolchain_subpaths`)
- `build/vs_toolchain_unittest.py:216` (`test_set_environment_unchanged_without_virtual_path`)

When `DEPOT_TOOLS_WIN_TOOLCHAIN=0` is set in the shell and VS 2022 is installed, the fixture JSON records `"version": "2022"`. Inside `SetEnvironmentAndGetRuntimeDllDirs()`, `ShouldUpdateToolchain()` calls `GetVisualStudioVersion()` under the mocked `DEPOT_TOOLS_WIN_TOOLCHAIN=1`, gets `"2026"`, sees `"2022" != "2026"`, and invokes `get_toolchain_if_necessary.py --no-download` against a fake temp directory.

Repro (Chromium `07b4f15336dd`, Windows, VS 2022 `17.14.47`, `DEPOT_TOOLS_WIN_TOOLCHAIN=0`):

```powershell
$env:DEPOT_TOOLS_WIN_TOOLCHAIN = "0"
$env:vs2022_install = "C:\Program Files\Microsoft Visual Studio\2022\Community"
python3 build/vs_toolchain_unittest.py
```

Result: `Ran 6 tests in 1.489s — FAILED (errors=2)` (`CalledProcessError` from `get_toolchain_if_necessary.py`).

Unsetting `DEPOT_TOOLS_WIN_TOOLCHAIN` (default `1`) makes all 6 tests pass (`Ran 6 tests in 0.044s — OK`).

Suggested fix: write `'version': '2026'` (or `list(vs_toolchain.MSVS_VERSIONS.keys())[0]`, or compute `GetVisualStudioVersion()` inside the `mock.patch.dict` block) in both tests.

### 2. `build/vs_toolchain.py` vs. `tools/win/setenv.py` disagree on VS 2017/2019

- `build/vs_toolchain.py:69-76` (`MSVS_VERSIONS`), `MSVC_TOOLSET_VERSION`, and `_GenerateCandidatePaths` advertise support for `2026`, `2022`, `2019`, and `2017`.
- `tools/win/setenv.py:26` only accepts `['2022', '2026']`.

Repro:

```text
vs_toolchain.MSVS_VERSIONS: [('2026', '18.0'), ('2022', '17.0'), ('2019', '16.0'), ('2017', '15.0')]
File "tools/win\setenv.py", line 30, in <module>
  raise Exception('Unsupported VS version %s' % vs_version)
Exception: Unsupported VS version 2019
```

(Verified by mocking `vs_toolchain.GetVisualStudioVersion` to return `'2019'` and `DetectVisualStudioPath` to return `r'C:\VS2019'`.)

### 3. `docs/windows_build_instructions.md` disagrees with `vs_toolchain.py` and `setenv.py` on VS 2022 (and Debugging Tools note)

- `docs/windows_build_instructions.md:26-27` states: "Chromium requires Visual Studio 2026 (>=18.0.0) to build" and line 141 only documents `vs2026_install`.
- Yet with `DEPOT_TOOLS_WIN_TOOLCHAIN=0` and `vs2022_install` set to VS 2022 `17.14.47`, both `python3 build/vs_toolchain.py get_toolchain_dir` and `python3 tools/win/setenv.py` succeed (`exit=0`, `vs_version = "2022"`). `build/config/win/BUILD.gn:190` and `tools/win/pe_summarize.py:127` also reference VS 2022.
- `docs/windows_build_instructions.md:57` lists SDK Debugging Tools `10.0.26100.3323` or higher (for >4 GiB PDBs), while `build/vs_toolchain.py:533` notes `msdia140.dll` is needed for `dbghelp.dll` in SDK `10.0.28000+` (worth clarifying both requirements together).

## Expected

1. `build/vs_toolchain_unittest.py` is hermetic regardless of caller `DEPOT_TOOLS_WIN_TOOLCHAIN`.
2. `MSVS_VERSIONS` in `build/vs_toolchain.py`, `tools/win/setenv.py`, and `docs/windows_build_instructions.md` agree on supported VS versions (removing dead `2017`/`2019` entries, and clarifying whether VS 2022 remains best-effort fallback or is deprecated).
3. `docs/windows_build_instructions.md` clarifies the `10.0.26100.3323+` vs `10.0.28000+` (`msdia140.dll`) Debugging Tools notes.
