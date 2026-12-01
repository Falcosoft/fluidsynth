# FluidSynth 2.6.3: Visual Studio 2017 / Windows XP test build

This experimental branch starts from `vs2019-sf2-only` at
`29c9d0e88d47e2275947c780ee6f04b024e10dfc`. It keeps the SF2/DLS library
features and static Microsoft runtime, but targets the native VS 2017 XP toolset.
The existing `vs2019-sf2-only` branch is unchanged.

## Build

1. Check out **vs2017-xp-test**, or download that branch as a ZIP.
2. Use **Visual Studio 2017 15.9** with Desktop development with C++, the v141
   compiler libraries and **Windows XP support for C++** (v141_xp / SDK 7.1A).
3. Open `VS2019/FluidSynth.sln` in VS 2017. The historical directory name is
   retained to keep the patch small; this branch's project uses **v141_xp**.
4. Select **Release**, then **Win32** or **x64**, and **Rebuild Solution**.
   Do not retarget this test to v142 or a Windows 10 SDK.

From a native VS 2017 Developer Command Prompt, the existing script builds both:

```bat
VS2019\BUILD_ALL.cmd
```

The script uses Rebuild to avoid reusing objects from a previous toolset.
Outputs are `VS2019/bin/Win32/Release/libfluidsynth-3.dll` and
`VS2019/bin/x64/Release/libfluidsynth-3.dll`. Copy the matching DLL beside the
plugin; the import library is not needed. Keep the two architectures separate.
No external decoder/runtime DLLs are added. SF2 and native DLS remain enabled.

The project selects SDK version `7.0`, as used by the XP platform toolset, whose
headers and libraries come from the installed **Windows 7.1A SDK** component.
Win32 uses WINVER/_WIN32_WINNT=0x0501 and subsystem 5.01; x64 uses 0x0502 and 5.02.
Both define `FLUID_WINXP_COMPAT`. C++17 and the original optimization options remain.

## Intended test systems

- **Win32: Windows XP SP3**, plus current Windows for regression checks.
- **x64: Windows XP Professional x64 SP2**, plus current Windows for regression checks.

The VS 2017 runtime can import `GetLogicalProcessorInformation`, which is absent
from 32-bit XP SP2. This branch does **not** add support for XP x86 SP2.

This is a source test branch, not a claim of verified Windows XP compatibility.
The uploaded v141_xp DLL failed with error 998 (invalid access to memory location).
Its static TLS was identified as a compatibility problem, but an XP debugger
fault address has not established it as the sole cause.

## Focused source changes

- `src/utils/fluid_sys_cpp11.cpp`: on Windows with `FLUID_WINXP_COMPAT`, replace
  the compiler `thread_local` map with one `TlsAlloc` key per synth private-data
  key, using `TlsGetValue`, `TlsSetValue` and `TlsFree`. The four existing
  `fluid_private_*` functions and their callers retain their interface. Values
  are borrowed pointers, so no destructor is registered on a host-owned thread.
  Other builds retain the original upstream implementation.
- `src/rvoice/fluid_iir_filter_impl.cpp`: under the same test define, compute the
  existing 5 Hz cutoff constant at module initialization instead of using a lazy
  local static. The calculation is unchanged, and rendering does not recompute it.
  This avoids that constant's compiler-generated TLS initialization guard without
  globally disabling thread-safe static initialization.
- The optional `fluid_module.cpp` has another compiler TLS variable, but it is
  excluded from this prepared build. Enabling LADSPA/module loading requires a
  separate compatibility review.

No MIDI, preset selection, rendering algorithm, channel count or Delphi GUI code
is changed. These two source-file changes are isolated behind the test define
so normal upstream updates can still be merged, with conflicts reviewed locally.
The VS project, solution, build script and configuration comment are retargeted
for this branch only.

## Validate the rebuilt DLL

First check that it loads through the plugin's normal LoadLibrary path on XP SP3.
Then test repeated plugin load/unload, multiple instances, sample-rate recreation,
SoundFont loading and playback with one and multiple synthesis CPU cores.
If loading still fails, capture the first access-violation address/call stack
inside LoadLibrary. Reinspect imports and static TLS use in the actual rebuilt
DLL; source changes alone cannot exclude TLS pulled in from compiler libraries.

## Sources and licenses

Upstream FluidSynth is v2.6.3 (`cd8b576ae6d33b805378356e5b33ec9f9c5b2e1b`).
The full source remains in the repository root under LGPL 2.1 or later; see
`../LICENSE` and `../AUTHORS`. The prepared headers and source list are specific
to this version and must be reviewed when upgrading upstream.

The vendored GCEM dependency in `Dependencies/gcem` remains at
`012ae73c6d0a2cb09ffe86475f5c6fba3926e200`, under Apache 2.0; its license and
notice files are retained. The historical SF2-only directory/branch naming does
not imply that DLS has been disabled.
