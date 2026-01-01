```markdown
# Audio-Compressor Context

## Project Summary
Audio-Compressor is a lightweight Windows tool for compressing/optimizing audio files using FFmpeg. It provides a batch script (`Optimizer_Audio.bat`) to automate audio processing. The repo includes docs, a LICENSE, and links to a full downloadable version (V4 ZIP).

## Tech Stack
- **Scripting**: Windows Batch (.bat)
- **Core Tool**: FFmpeg (external binary required)
- **Docs**: Markdown (README.md), plain text (Spanish explanations)
- **Platform**: Windows (batch-focused)

## Key Files (Read in Order)
1. **README.md**: Project overview, download link for full V4 ZIP.
2. **Optimizer_Audio.bat**: Main script; handles FFmpeg calls for audio optimization.
3. **Que exe se usa para Optimizar el Audio y Que es Ffmpeg**: Explains FFmpeg usage/setup (Spanish; translate if needed).
4. **LICENSE**: Legal terms (standard OSS license).

## Architecture
- **Single Script Model**: `Optimizer_Audio.bat` is the entrypoint; parses args, calls FFmpeg with compression params (e.g., bitrate, codec).
- **Dependencies**: FFmpeg.exe must be in PATH or script dir.
- **Flow**: Drag-drop audio files → Batch processes → Outputs optimized versions.
- No complex modules; linear script execution.

## Patterns & Conventions
- **Naming**: Mixed Spanish/English (e.g., "Optimizer_Audio.bat"); snake_case for vars in batch.
- **Structure**: Batch uses `FOR` loops for file iteration, `ffmpeg -i input output` commands.
- **Comments**: Minimal; Spanish in docs/scripts.
- **Error Handling**: Basic `IF ERRORLEVEL` checks.
- **Config**: Hardcoded FFmpeg flags; edit script for custom params (e.g., `-b:a 128k`).

## Common Tasks
- **Add Feature** (e.g., new codec): Edit `Optimizer_Audio.bat`; append FFmpeg flags in command line (e.g., `-c:a aac`).
- **Fix Bugs**: Debug batch with `ECHO ON`; test FFmpeg calls manually. Check file paths/escapes.
- **Build/Release**: Update README link; zip with FFmpeg.exe for distro.
- **Customize**: Modify bitrate/output dir vars at script top.

## Testing
- **No Automated Tests**: Manual only.
- **Run Tests**:
  1. Install FFmpeg.
  2. `Optimizer_Audio.bat input.wav` (or drag-drop).
  3. Verify output: `ffprobe output.mp3` (size/bitrate reduction).
- **Write Tests**: Add batch validation (e.g., `IF NOT EXIST output.mp3 EXIT /B 1`); no framework.

## Important Notes
- **FFmpeg Required**: Download from ffmpeg.org; script assumes `ffmpeg.exe` accessible.
- **Windows-Only**: Batch won't run natively on Linux/Mac (use WSL/Cygwin).
- **Spanish Content**: Docs/scripts in Spanish; use translation tools.
- **Full Version**: Repo is minimal; main app in MediaFire ZIP (V4).
- **Gotchas**: Relative paths break if not run from script dir; handle spaces in filenames with quotes.
- **Security**: Batch executes FFmpeg; validate inputs to avoid injection.
```

*(Total: 78 lines)*