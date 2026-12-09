SO Library Editor

Android ELF Shared Library Viewer & Editor

SO Library Editor

Android ELF Shared Library Viewer & Editor

SO Library Editor is an Android application designed to inspect and modify selected parts of native ELF shared library files (".so") directly on Android devices.

Features

- Open and inspect ".so" files.
- View file information and binary data.
- Inspect hexadecimal values.
- Search for byte patterns.
- Modify supported binary data.
- Export modified files.
- Work with native library files directly on Android.

Beta Notice

SO Library Editor is currently in Beta.

This is an early development release. Some features may be incomplete, and not all ".so" files or ELF structures are fully supported.

Editing native libraries may affect their compatibility or functionality. Always keep a backup of your original files.

Analysis Limitations

SO Library Editor can inspect available ELF metadata, symbols, binary data, and other supported structures.

The availability of variable names, function names, and debugging information depends on how the original library was compiled.

Stripped, heavily optimized, obfuscated, or complex native libraries may not expose all their original information.

This application is not a full C++ source-code decompiler and cannot guarantee recovery of all original variables, structures, or source code.

Architecture Support

Architecture support depends on the libraries included in each build.

- ARM64 ("arm64-v8a")
- ARM ("armeabi-v7a")
- x86
- x86_64

Disclaimer

This application is intended for educational and development purposes.

Users are responsible for ensuring they have permission to inspect or modify the files they use.

Current Version

2.8.1 Beta

Development Status

SO Library Editor is under active development. More improvements, architecture support, and editing features are planned for future releases.

Thank you for trying SO Library Editor!
