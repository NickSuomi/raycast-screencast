# Raycast Screencast

<!-- github-readme-standard: compact -->

Raycast Screencast is a local Raycast command that compresses a video through Bun, FFmpeg, and ffprobe while showing terminal progress.

## What it demonstrates

The Raycast command forwards an input file and optional `bad`, `ok`, or `good` quality setting to a TypeScript worker. The worker reads duration with ffprobe, compresses with FFmpeg H.264, writes `<input>_compressed.mp4`, and prompts before deleting the original or opening the result in Arc.

## Run locally

Requirements: Raycast, Bun, FFmpeg, and ffprobe available on `PATH`.

```sh
npm install
bash commands/compress-video.sh /absolute/path/to/video.mp4 good
```

The shell command starts Bun internally.

## Status and limitations

- This is a local utility; it overwrites an existing `<input>_compressed.mp4` output through FFmpeg's `-y` option.
- Choosing `y` at the deletion prompt permanently removes the original input file.
- Choosing `y` at the final prompt attempts to open the result in Arc, so that action is macOS/Arc-specific.
- The current Raycast manifest declares no command arguments, so use the shell command directly until an argument UI is added.
- The shell wrapper prints `Video compression completed!` and exits `0` even when its Bun child rejects a missing input, so do not use its current exit code as an automation signal.

## License

This project is licensed under [MIT](LICENSE).
