# AGENTS.md - working in the aeLooper repo

aeLooper is a 4-channel audio looper (JUCE 8.0.8, CMake, C++17) that builds a
standalone app (`aeLooper`) and a VST3 plugin (`aeLooperPlugin`) from one
source set. See `README.md` for the user-facing feature documentation and
build instructions; this file covers what coding agents need to know.

## Repository layout

```
aeLooper/
├── CMakeLists.txt          # both targets; FetchContent JUCE 8.0.8 or local ./JUCE
├── src/
│   ├── ColorScheme.h       # THE two hardcoded colors (base/accent); all UI colors derived
│   ├── LooperChannel.{h,cpp}   # one channel: buffer, overdub, undo+redo stacks, mute,
│   │                           # latency-shifted writes, waveform thumbnail, CommandFifo
│   ├── LooperEngine.{h,cpp}    # 4 channels, global loop length, beat clock, host grid
│   │                           # offset, quantize/metronome/latency/antiPlop settings
│   ├── MidiController.{h,cpp} # fixed MIDI note -> command mapping (36-51)
│   ├── PluginProcessor.{h,cpp}# shared AudioProcessor; forwards playhead bpm/time/
│   │                           # timesig/transport; own createPluginFilter()
│   ├── PluginEditor.{h,cpp}   # VST3 editor, wraps UiPanel
│   ├── UiPanel.{h,cpp}        # shared UI: 4 strips + controls row + bottom StatusBar,
│   │                           # key commands, font scaling, StripLookAndFeel
│   └── Main.cpp                # standalone entry; addAudioCallback(&player) is load-bearing
└── build/engine_test.cpp   # headless engine test, NOT in CMake (see Testing below)
```

## Building

```bash
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --target aeLooper -j
cmake --build build --target aeLooperPlugin_VST3 -j   # installs to ~/.vst3
```

Qt Creator: open `CMakeLists.txt` directly. Do not use the Projucer.

## Testing

Headless engine test (96 checks), compiled manually against the already-built
JUCE modules in `build/_deps`:

```bash
g++ -std=c++17 -I src -I build/_deps/juce-src/modules \
    -DJUCE_GLOBAL_MODULE_SETTINGS_INCLUDED=1 \
    -DJUCE_MODULE_AVAILABLE_juce_core=1 \
    -DJUCE_MODULE_AVAILABLE_juce_audio_basics=1 \
    -DJUCE_USE_CURL=0 -DLINUX=1 \
    build/engine_test.cpp src/LooperChannel.cpp src/LooperEngine.cpp \
    build/_deps/juce-src/modules/juce_core/juce_core.cpp \
    build/_deps/juce-src/modules/juce_core/juce_core_CompilationTime.cpp \
    build/_deps/juce-src/modules/juce_audio_basics/juce_audio_basics.cpp \
    -o build/engine_test && ./build/engine_test
```

Run it after any change to `LooperChannel`/`LooperEngine`. GUI/audio behaviour
is verified manually by the user over JACK.

## JUCE 8.0.8 quirks (do not "fix" these)

- Build defines already set in CMake: `JUCE_WEB_BROWSER=0`, `JUCE_USE_CURL=0`,
  `JUCE_VST3_CAN_REPLACE_VST2=0`; the gtk/curl dependencies are avoided on purpose.
- The plugin provides its own `createPluginFilter()` (JUCE's default macro
  path is not used).
- Use `int64_t`, not `int64`; `getBpm()`, not `getTempo()`.
- `Component` has no `setFont` - fonts go through the LookAndFeel
  (`StripLookAndFeel` in `UiPanel.cpp`).
- `Slider::setTooltip`, not `setTooltipText`.

## Threading model and caveats

- Audio thread processes in-place per sample; UI commands reach channels via a
  lock-free SPSC `CommandFifo` per channel; UI reads only atomics at 20 Hz.
- **Known caveat:** undo snapshot copies, buffer growth and truncation
  allocate on the audio thread. Fine for now, but any real-time-safety work
  (see README roadmap) must remove those allocations.
- Thumbnails: computed on the audio thread with a per-column read cap,
  double-buffered via an atomic index; the UI copies ~2 KB per channel per tick.

## Conventions

- Keep user-visible strings and the color scheme centralized: re-theming
  happens only by editing the two constants in `src/ColorScheme.h`.
- Commit working increments on `main`; keep both CMake targets building.
