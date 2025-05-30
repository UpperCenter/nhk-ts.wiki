# Configuration

NHK-TS can be configured via command-line flags. Below is a comprehensive list of options:

## Command-Line Flags

- `--input <path>`: Input directory containing `.ts` files (default: current directory)
- `--file <path>`: Process a single `.ts` file
- `--output <path>`: Output directory for processed files (default: `./output`)
- `--min-black <seconds>`: Minimum black duration for detection (default: `0.05`)
- `--pix-threshold <threshold>`: Pixel threshold for black detection (default: `0.1`)
- `--test`: Test mode (analyse only, no trimming)
- `--reference <path>`: Reference black/logo image (default: `data/black_logo.png`)
- `--keep-debug`: Keep debug images and temporary directories
- `--start-window <seconds>`: Start window duration in seconds (default: `90`)
- `--end-window <seconds>`: End window duration in seconds (default: `210`)
- `--quiet`: Suppress all output except errors
- `--verbosity <level>`: Output verbosity (`quiet`, `normal`, `verbose`)
- `--yes`: Automatically confirm trim operation
- `--parallelism <n>`: Number of frames to process in parallel (default: `12`)
- `--metadata`: Enable metadata lookup via TVDB
- `--tvdb-api-key <key>`: TVDB API key (can also be set via `TVDB_API_KEY` environment variable)
- `--metadata-cache <path>`: Path to metadata cache JSON (default: `./cache.json`)
- `--metadata-rate-limit <n>`: Max TVDB requests per second (default: `1`)
- `--metadata-user-agent <ua>`: User-Agent for metadata requests
- `--transcode`: Enable transcoding of trimmed files
- `--preset <preset>`: Transcode preset (`ultrafast`, `superfast`, `veryfast`, `faster`, `fast`, `medium`, `slow`, `slower`, `veryslow`, `placebo`)
- `--crf <number>`: CRF value for quality (default: `18`)
- `--audio-copy`: Force copy of the high-quality audio rather than transcoding.
- `--format <format>`: Output container format (`mkv` or `mp4`)
- `--delete-original`: Delete original `.ts` and `.nfo` files after processing

## Example
```sh
docker run --rm -v /input:/input -v /output:/output -e TVDB_API_KEY=your_key ghcr.io/uppercenter/nhk-ts:latest --input /input --output /output --metadata
``` 