# Packaging Sample2MIDI

Build and run all tests before packaging. Public releases must be signed; the included scripts can also create unsigned internal-test packages.

## Windows

1. Run `build.bat` from a Visual Studio 2022 developer command prompt.
2. Install Inno Setup 6.
3. Run:

```bat
"C:\Program Files (x86)\Inno Setup 6\ISCC.exe" Installers\Windows\sample2midi.iss /DReleaseDir="build\Sample2MIDI_artefacts\Release"
```

The installer is written to `Installers\Windows\Output`. Code-sign the plug-in and installer before external distribution.

## macOS

1. Run `./build.sh` on macOS.
2. Optionally set `SAMPLE2MIDI_SIGN_IDENTITY` to a Developer ID Application certificate name.
3. Run:

```bash
./scripts/package_macos.sh build/Sample2MIDI_artefacts/Release dist
```

The script creates `dist/Sample2MIDI-0.1.0.pkg`. A public package must then be signed with a Developer ID Installer certificate, notarized and stapled.
