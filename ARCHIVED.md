# This Project Is Archived

**vstminihost** is a minimal VST 2.x plugin host, originally based on Steinberg's
VSTSDK 2.4 sample code (2006), with Linux/Xlib support added by Johan Ekenberg
in 2012 and a contributed C++ rewrite for macOS by volkoaudio.com.

This repository is no longer maintained. The code is preserved for historical
reference only.

## Why This Is Archived

### VST2 SDK Is Discontinued

Steinberg discontinued the VST2 SDK in 2018 and stopped issuing new VST2
developer licenses in October 2018. The SDK headers
(`pluginterfaces/vst2.x/aeffectx.h`) are no longer publicly distributed. This
code cannot be built without a legacy copy of the SDK. No new VST2 plugins are
being developed, and VST3 (and increasingly CLAP) are the current standards.

### macOS Carbon API Is Gone

The contributed macOS code and the editor (`minieditor.cpp`) use the Carbon API
(`TARGET_API_MAC_CARBON`, `Carbon.h`, `CreateNewWindow`,
`RunAppModalLoopForWindow`). Carbon was deprecated in OS X 10.8 (2012) and
removed from 64-bit builds entirely. This code has not compiled on macOS for
over a decade.

### 32-Bit Builds Are Obsolete

The Makefile includes a `vstminihost32` target using `-m32`. No major Linux
distribution ships 32-bit multilib by default, and 32-bit VST plugins are
essentially extinct on all platforms.

## Known Bugs (Unfixed)

For anyone referencing this code, be aware of these issues:

- **Missing null terminator**: `convertIntIdToString()` writes exactly 4 bytes
  but the result is passed to `printf("%s")`, reading past the buffer into
  uninitialized stack memory.
- **No `effEditIdle` on Linux**: The Windows and macOS editor paths call
  `effEditIdle` on a timer, but the Linux `XNextEvent` loop never does. Many
  VST2 plugins require idle calls for their GUI to update.
- **Broken Makefile**: Both 64-bit and 32-bit targets compile to the same `.o`
  filenames, so the `all` target links the wrong object files.
- **Bug in contrib test code**: `std::fill(&inputs[1][0], &inputs[0][SIZE], 0)`
  uses channel 0's end pointer for channel 1 -- undefined behavior.
- **`_canHostDo` is dead logic**: Every capability check is hardcoded to return
  `false`. The entire function could be `return 0;`.
- **Global static state**: `wasIdle` and `_currentShellSubPluginId` are static,
  making multi-plugin hosting incorrect.

## Alternatives

If you need a minimal plugin host today, consider:

- **VST3**: Steinberg's current plugin standard, with hosting examples in the
  VST3 SDK.
- **CLAP**: An open-source plugin standard (https://cleveraudio.org/) with a
  permissive license and growing adoption. Minimal host examples exist in the
  clap-host repository.
