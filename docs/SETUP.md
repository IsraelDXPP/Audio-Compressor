```markdown
# Setup Guide for Audio-Compressor

Audio-Compressor is a Windows batch script utility that leverages FFmpeg for audio compression tasks. It is distributed as a pre-packaged ZIP archive (`OptiPanas_Audio_Compressor_V4.zip`) rather than a traditional Git repository.

## Prerequisites

- **Windows Operating System**: Batch scripts (.bat files) require Windows (Windows 10 or later recommended).
- **FFmpeg**: Version 4.0 or higher. Download the static builds from the [official FFmpeg website](https://ffmpeg.org/download.html#build-windows). Extract and add the `bin` directory (containing `ffmpeg.exe`) to your system PATH environment variable.

No additional runtime dependencies are required.

## Quick Start

1. Download `OptiPanas_Audio_Compressor_V4.zip` from [MediaFire](https://www.mediafire.com/file/oga0mjpaaupftne/OptiPanas_Audio_Compressor_V4.zip/file).
2. Extract the ZIP archive to a folder (e.g., `C:\Audio-Compressor`).
3. Install FFmpeg (if not already installed) and ensure `ffmpeg.exe` is in your system PATH (verify with `ffmpeg -version` in Command Prompt).
4. Open Command Prompt, navigate to the extracted folder (e.g., `cd C:\Audio-Compressor`).
5. Run the main batch script: `compressor.bat` (or the primary .bat file provided in the archive), and follow the prompts to select input audio files.

## Detailed Installation

### Clone Repository
This project is not hosted in a Git repository. Instead:
- Download the release ZIP archive directly from [MediaFire](https://www.mediafire.com/file/oga0mjpaaupftne/OptiPanas_Audio_Compressor_V4.zip/file).
- Extract all files using Windows Explorer, 7-Zip, or a similar tool.

### Install Dependencies
- Download and install FFmpeg as described in **Prerequisites**.
- No other dependencies (e.g., Node.js, Python) are required.

### Environment Setup
No `.env.example` file or environment variables are used. The batch script relies solely on system PATH for FFmpeg discovery and command-line arguments for file inputs.

### Database Setup
Not applicable. This is a standalone batch script with no database integration.

## Running the Application

### Development Mode
- No formal development mode exists (no build system or watchers).
- Edit batch scripts directly in a text editor.
- Test by running the .bat file from Command Prompt: `compressor.bat input.wav output.mp3` (adapt arguments based on script usage).

### Production Mode
- Identical to running in development: Extract ZIP, ensure FFmpeg in PATH, and execute the batch script.
- For automation, invoke via Command Prompt, PowerShell, or Task Scheduler.

### With Docker
Not applicable. No Dockerfiles or containerization support exists.

## Running Tests
Not applicable. No test suite, unit tests, or integration tests are included in the codebase.

## Troubleshooting

| Issue | Possible Cause | Solution |
|-------|----------------|----------|
| `'ffmpeg' is not recognized` | FFmpeg not installed or not in PATH | Install FFmpeg and add its `bin` directory to system PATH. Restart Command Prompt. Verify with `ffmpeg -version`. |
| Batch script fails to launch | Corrupted ZIP extraction or antivirus interference | Re-download ZIP, extract with 7-Zip, and temporarily disable antivirus real-time scanning. |
| No audio output generated | Invalid input file format or FFmpeg version mismatch | Ensure input is a supported audio format (e.g., WAV, MP3). Use FFmpeg 4.0+. Check script logs for errors. |
| Script runs but compresses incorrectly | Custom FFmpeg parameters not matching expectations | Review batch script for hardcoded compression settings (e.g., bitrate). Edit .bat file if needed. |
| Permission denied on output | Insufficient write permissions | Run Command Prompt as Administrator or choose a writable output directory. |

## IDE Setup

Recommended IDE: **Visual Studio Code** (free, cross-platform).

### Recommended Extensions
| Extension | Publisher | Purpose |
|-----------|-----------|---------|
| [Batch](https://marketplace.visualstudio.com/items?itemName=hexaptk.better-batch) | nott.vscode-better-batch | Syntax highlighting, IntelliSense, and debugging for .bat files. |
| [Command Prompt Here](https://marketplace.visualstudio.com/items?itemName=Tyriar.shell-command) | Tyriar | Quickly open Command Prompt in the project folder. |
| [Error Lens](https://marketplace.visualstudio.com/items?itemName=usernamehw.errorlens) | usernamehw | Inline error highlighting for batch script diagnostics. |

Install via VS Code Extensions view (Ctrl+Shift+X). Open the extracted folder as a workspace for full integration.
```

## Additional Notes
- Review the included [README.md](README.md) for usage details.
- The tool is designed for simple audio compression workflows; consult FFmpeg documentation for advanced options.