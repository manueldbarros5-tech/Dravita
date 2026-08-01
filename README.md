# Sample2MIDI

Sample2MIDI is a native audio plug-in that turns a dropped tonal audio file into a standard MIDI file. The interface is intentionally focused on one workflow: drop audio, wait for offline transcription, then use the automatically saved `.mid` file or drag it directly into the DAW.

## MVP capabilities

- VST3 on Windows and macOS; AU on macOS; Standalone build for testing.
- Works offline. Audio never leaves the computer.
- File drag-and-drop and file-picker input.
- WAV, AIFF, FLAC, MP3 and OGG input.
- Polyphonic, instrument-agnostic note transcription.
- Automatic MIDI export to a selected folder.
- Unique filenames, so an existing export is never overwritten.
- MIDI tempo metadata aligned to the current host tempo.
- External MIDI drag into FL Studio, Ableton Live and other compatible DAWs.

## Important accuracy boundary

Audio-to-MIDI is an estimation problem, not a lossless conversion. The engine performs best on a single tonal source at a time: a vocal, bass, lead, piano, guitar or isolated chord loop. Full mastered songs, dense mixes, heavy reverb, drums and overlapping instruments can create missing or extra notes. The source must be at least one second long.

## Build

The repository includes JUCE and RTNeural as Git submodules. ONNX Runtime and the optimized feature model are downloaded by the build scripts.

### Windows

Requirements: Visual Studio 2022 with Desktop development with C++, Git and CMake.

```bat
git clone --recurse-submodules <repository-url> Sample2MIDI
cd Sample2MIDI
build.bat
```

Build outputs:

- `build\Sample2MIDI_artefacts\Release\VST3\Sample2MIDI.vst3`
- `build\Sample2MIDI_artefacts\Release\Standalone\Sample2MIDI.exe`

Copy `Sample2MIDI.vst3` to `C:\Program Files\Common Files\VST3`, then rescan plug-ins in FL Studio or Ableton Live.

### macOS

Requirements: Xcode command-line tools, Git and CMake.

```bash
git clone --recurse-submodules <repository-url> Sample2MIDI
cd Sample2MIDI
./build.sh
```

For a Universal build, add `-DUniversalBinary=ON` to the CMake configure command in `build.sh`.

Build outputs:

- `build/Sample2MIDI_artefacts/Release/VST3/Sample2MIDI.vst3`
- `build/Sample2MIDI_artefacts/Release/AU/Sample2MIDI.component`
- `build/Sample2MIDI_artefacts/Release/Standalone/Sample2MIDI.app`

Install VST3 at `/Library/Audio/Plug-Ins/VST3` or AU at `/Library/Audio/Plug-Ins/Components`, then rescan plug-ins in the DAW.

## Use

1. Insert Sample2MIDI as an audio effect.
2. Open the plug-in window.
3. Choose the MIDI output folder once.
4. Drop an isolated tonal sample, melody or loop onto the large drop zone.
5. When `MIDI ready` appears, either open the output folder or drag `DRAG MIDI TO DAW` onto a MIDI/instrument track.

Every analysis automatically creates a new file such as `PianoLoop_MIDI.mid`, then `PianoLoop_MIDI_2.mid` if the first already exists.

## Architecture

See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for the processing pipeline and extension points.

## Credits and license

This MVP is derived from the Apache-2.0-licensed [NeuralNote](https://github.com/DamRsn/NeuralNote) transcription engine by Damien Ronssin and Tibor Vass, which integrates Spotify's Basic Pitch model. JUCE, RTNeural, ONNX Runtime, Basic Pitch, basic-pitch-ts and minimp3 remain subject to their respective licenses. See `LICENSE` and `NOTICE.md`.
