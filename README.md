# KELD

**A minimalist native systems programming language, compiler and IDE.**

KELD compiles directly to AArch64 and x86-64 machine instructions, rather than transpiling to C or executing bytecode. It provides explicit types, pointers, arrays, structs, enums, modules and native graphics, with a small language core and platform-specific runtimes.

[Official website](https://bread-slices.github.io/KELD/) · [Downloads and releases](https://github.com/bread-slices/KELD/releases) · [Language reference](LANGUAGE.txt)

## Downloads

| Platform | Version | Package |
| --- | --- | --- |
| Windows 10/11 (x86-64) | 0.22.1 | [KELD-v0.22.1-windows.zip](https://github.com/bread-slices/KELD/releases/download/v0.22.1/KELD-v0.22.1-windows.zip) |
| Android 11–16 (ARM64) | 0.16.0 | [KELD-v0.16.0.apk](https://github.com/bread-slices/KELD/releases/download/v0.17.0/KELD-v0.16.0.apk) |

These are early-development builds. Windows v0.22.1 includes the portable IDE, native compiler, standalone EXE packager, runtimes, Java 21, the Kit, examples, documentation and source materials. Android v0.16.0 remains available as the most recent published Android package on GitHub.

## New in the Windows toolchain

- Integrated debugger (F6), profiler (F4) and 3D scene editor (Ctrl+E).
- The Kit: reusable game modules and project templates for input, menus, saves, audio, collisions, 3D stages and animated characters.
- GLB models and skeletal animation, shadows, glow, instancing and render targets.
- File and folder picking, drag-and-drop, and MP3/OGG/FLAC/WAV music playback.
- v0.22.1 repairs stage rendering, shadow offsets and smoke, adds actor tilt placement, and improves IDE model-import messages. It uses the v0.22.0 compiler and runtime.

[Full v0.22.1 release notes](https://github.com/bread-slices/KELD/releases/tag/v0.22.1)

## A first program

```keld
factorial(n: i64) -> i64 {
    if n <= 1 { return 1 }
    return n * factorial(n - 1)
}

main() -> i32 {
    n := factorial(10)
    print(n)
    return 0
}
```

Expected output: `3628800`.

### Windows

Extract the entire ZIP and launch `KELD.exe`. Open a sample from the Help menu. F5 runs it, F6 debugs, F4 profiles, F7 builds a standalone executable and Ctrl+E opens the scene editor. The IDE and generated executables are unsigned.

From a terminal in the extracted folder:

```bat
build.bat samples\factorial.keld
build.bat samples\cubes.keld -o cubes.exe
```

No separate C compiler or Java installation is needed for the included Windows tools. For Android, Linux or macOS cross-building of Windows executables, the provided `build.sh` requires Java.

### Android

Install the APK on a compatible ARM64 Android device. Open a sample or write a program in the editor and compile/run it. For standalone game APK packaging, use **Files → Set up Termux for building APKs…**, then follow the generated script instructions in Termux. Merely installing the IDE does not install the external Android packaging toolchain.

## Platform notes

Windows v0.22.1 supports music playback and profiling; motion sensors remain unsupported and image loading supports PNG and JPEG, not WebP. The [current language reference](LANGUAGE.txt) describes the newer Windows toolchain; consult the [older reference](https://github.com/bread-slices/KELD/blob/v0.17.0/LANGUAGE.txt) when using the published Android v0.16.0 APK. Raw pointer access is not memory-safe; run only trusted programs.

## Made with KELD

- [UNHELD](https://bread-slices.github.io/UNHELD/) — first-person open-world RPG.
- [SPILL](https://bread-slices.github.io/SPILL/) — ink-themed exploration platformer.
- [CRUSH DEPTH](https://bread-slices.github.io/CRUSH-DEPTH/) — deep-sea submersible construction, exploration and salvage simulator (Windows). Look 9.10.1 adds a second purchasable workshop and high-performance parts.

## Integrity

[SHA-256 checksums](SHA256SUMS.txt) are for the unmodified uploaded packages. See the bundled notices for third-party components. No additional license is asserted here.
