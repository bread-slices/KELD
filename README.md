# KELD

**A minimalist native systems programming language, compiler and IDE.**

KELD compiles directly to AArch64 and x86-64 machine instructions, rather than transpiling to C or executing bytecode. It provides explicit types, pointers, arrays, structs, enums, modules and native graphics, with a small language core and platform-specific runtimes.

[Official website](https://bread-slices.github.io/KELD/) · [Downloads and releases](https://github.com/bread-slices/KELD/releases) · [Language reference](LANGUAGE.txt)

## Downloads

| Platform | Version | Package |
| --- | --- | --- |
| Windows 10/11 (x86-64) | 0.17.0 | [KELD-v0.17.0-windows.zip](https://github.com/bread-slices/KELD/releases/download/v0.17.0/KELD-v0.17.0-windows.zip) |
| Android 11–16 (ARM64) | 0.16.0 | [KELD-v0.16.0.apk](https://github.com/bread-slices/KELD/releases/download/v0.17.0/KELD-v0.16.0.apk) |

These are early-development builds. Windows includes a portable IDE, the compiler, packager, runtimes, Java 21, examples, documentation and source materials. Android includes the editor, compiler, runtime and examples.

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

Extract the entire ZIP and launch `KELD.exe`. Open a sample from the Help menu. F5 runs it; F7 builds a standalone executable. The IDE and generated executables are unsigned.

From a terminal in the extracted folder:

```bat
build.bat samples\factorial.keld
build.bat samples\cubes.keld -o cubes.exe
```

No separate C compiler or Java installation is needed for the included Windows tools. For Android, Linux or macOS cross-building of Windows executables, the provided `build.sh` requires Java.

### Android

Install the APK on a compatible ARM64 Android device. Open a sample or write a program in the editor and compile/run it. For standalone game APK packaging, use **Files → Set up Termux for building APKs…**, then follow the generated script instructions in Termux. Merely installing the IDE does not install the external Android packaging toolchain.

## Platform notes

The Windows runtime does not yet implement music playback, profiling or motion sensors; image loading supports PNG and JPEG, not WebP. Raw pointer access is not memory-safe; run only trusted programs. See the included documentation for details.

## Made with KELD

- [UNHELD](https://bread-slices.github.io/UNHELD/) — first-person open-world RPG.
- [SPILL](https://bread-slices.github.io/SPILL/) — ink-themed exploration platformer.
- [CRUSH DEPTH](https://bread-slices.github.io/CRUSH-DEPTH/) — deep-sea submersible construction, exploration and salvage simulator (Windows).

## Integrity

[SHA-256 checksums](SHA256SUMS.txt) are for the unmodified uploaded packages. See the bundled notices for third-party components. No additional license is asserted here.
