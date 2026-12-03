# Equalizer Project

A C++ desktop application for audio processing and equalization of WAV files. The application provides both a graphical user interface (GUI) and a command-line interface (CLI).

## Features

### Audio Processing
- Multi-band audio equalization: bass, midrange, and treble adjustment.
- Digital filtering using Biquad filters.
- Volume control and mute functionality.
- Audio playback and pause.
- Built-in equalizer presets.
- Audio trimming and time-range selection.
- Audio reverse and signal inversion.
- Waveform visualization.
- WAV file metadata inspection.

### Interfaces
- **GUI:** Interactive desktop interface built with Dear ImGui, GLFW, and OpenGL.
- **CLI:** Command-line interface for performing audio processing operations.

### WAV Support
The application supports PCM WAV files with the following specifications:
- Sample rates: 44.1 kHz and 48 kHz.
- Bit depth: 16-bit.
- Channels: Mono and Stereo.

## Tech Stack

| Technology | Purpose |
|---|---|
| C++17 | Core application logic |
| Dear ImGui | Graphical user interface |
| GLFW | Window and input management |
| OpenGL | Graphics rendering |
| Boost.Test | Unit testing |
| GNU Make | Build automation |

## Project Structure

```text
equalizer-project/
├── src/                  # Application source code
├── tests/                # Unit tests
├── samples/              # Sample audio files
├── Makefile              # Build configuration
└── imgui.ini             # GUI configuration
```

## Requirements

- Linux
- GNU C++ compiler (g++)
- GNU Make
- GLFW
- OpenGL
- Dear ImGui (must be provided separately)
- Boost.Test

## Installation

Clone the repository:

```bash
git clone https://github.com/yahada/equalizer-project.git
cd equalizer-project
```

Make sure Dear ImGui is available in the `imgui/` directory, including its GLFW and OpenGL3 backend files.

Install the required system dependencies using your Linux distribution's package manager.

## Build

Build the application:

```bash
make
```

The executable is generated at:

```text
lib/main
```

## Run

Launch the application:

```bash
make run
```

## Run Tests

Build and execute the test suite:

```bash
make test
```

## Clean Build Files

Remove generated build artifacts:

```bash
make clean
```

## Architecture

The project separates audio processing logic from the user interface and command-line interaction.

The main components include:

- **Audio filtering:** Digital signal processing using Biquad filters.
- **Equalizer:** Management of equalizer settings and audio transformations.
- **WAV handling:** Reading, validating, and writing WAV audio data.
- **CLI:** Command-line interaction and audio processing commands.
- **GUI:** Graphical controls and waveform visualization.

## Platform

Currently developed and tested on Linux.
