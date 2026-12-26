# Bright Knight: files the app downloads

The [Bright Knight](https://bright-knight-puzzles.web.app) chess app downloads these files when a player first needs them. It uses a file only if its size and SHA-256 match those built into the app.

## The chess engine's network

The neural network (NNUE) of the Arasan 27.0 chess engine by Jon Dart, copied unchanged from Arasan's own release. The app downloads it the first time a player opens the analysis board or plays the computer.

| | |
|---|---|
| File | `arasanv11-20261205.nnue`, in this repository's [release](https://github.com/yeddulavr-cyber/bright-knight-engine/releases/tag/arasan-27.0) |
| Size | 35,217,152 bytes |
| SHA-256 | `8c0299586f84a3366cbc7e1dd302fcc4faa9f3b238cee3aa5651f6e25400c635` |
| From | [jdart1/arasan-chess](https://github.com/jdart1/arasan-chess) at commit `11d445b` (release 27.0), `network/arasanv11-20261205.nnue` |
| Licence | MIT, which Arasan's licence states for its code and its network: see [LICENSE](LICENSE) |

## The lessons' voices

The releases named `openings-voice-…` and `endgames-voice-…` hold the app's lessons in its two coaches' voices: one file for each opening or endgame and coach, `<lesson>.<coach>.bkv`. The app downloads a lesson's the first time a player opens it.

These files are part of the Bright Knight app and are **not** covered by the MIT licence above: © the developer of Bright Knight, all rights reserved. They are here only for the app to download. The speech was made with [Kokoro-82M](https://huggingface.co/hexgrad/Kokoro-82M) (Apache-2.0).
