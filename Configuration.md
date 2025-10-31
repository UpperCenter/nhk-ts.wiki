# Configuration

NHK-TS can be configured via command-line flags. Below is a comprehensive list of options.

## Command-Line Flags

### Input/Output Options

- `-i, --input <path>`: Input directory containing `.ts` files (default: current directory)
- `-f, --file <path>`: Process a single `.ts` file
- `-o, --output <path>`: Output directory for processed files (default: `./output`)

### Analysis Options

- `--min-black <seconds>`: Minimum black duration for detection (default: `0.05`)
- `--pix-threshold <threshold>`: Pixel threshold for black detection (default: `0.1`)
- `--reference <path>`: Reference black/logo image (default: `data/black_logo.png`)
- `--start-window <seconds>`: Start window duration in seconds (default: `90`)
- `--end-window <seconds>`: End window duration in seconds (default: `210`)
- `--parallelism <n>`: Number of frames to process in parallel (default: `12`)

### Operation Modes

- `--test`: Test mode (analyse only, no trimming)
- `-y, --yes`: Automatically confirm trim operation
- `--delete-original`: Delete original `.ts` and `.nfo` files after processing (only if all requested operations complete successfully)

### Output Control

- `--quiet`: Suppress all output except errors
- `--verbosity <level>`: Output verbosity (`quiet`, `normal`, `verbose`; default: `normal`)
- `--keep-debug`: Keep debug images and temporary directories

### Metadata Options

- `--metadata`: Enable metadata lookup via TVDB
- `--tvdb-api-key <key>`: TVDB API key (can also be set via `TVDB_API_KEY` environment variable)
- `--metadata-cache <path>`: Path to metadata cache JSON (default: `./cache.json`)
- `--metadata-rate-limit <n>`: Max TVDB requests per second (default: `1`)
- `--metadata-user-agent <ua>`: User-Agent for metadata requests (default: Mozilla/5.0 user agent string)

### Transcoding Options

- `--transcode`: Enable transcoding of trimmed files
- `--preset <preset>`: Transcode preset (`ultrafast`, `superfast`, `veryfast`, `faster`, `fast`, `medium`, `slow`, `slower`, `veryslow`, `placebo`; default: `medium`)
- `--crf <number>`: CRF value for quality (default: `18`; lower values mean better quality, 18-23 recommended)
- `--audio-copy`: Force copy of all audio streams instead of encoding
- `--format <format>`: Output container format (`mkv` or `mp4`; default: `mkv`)
- `--hw-accel <type>`: Hardware acceleration type (`none`, `nvenc`, `qsv`, `vaapi`, `auto`; default: `none`)
- `--encoder <encoder>`: Video encoder to use (`libx264`, `libx265`, `h264_nvenc`, `hevc_nvenc`, `h264_qsv`, `hevc_qsv`, `h264_vaapi`, `hevc_vaapi`)
- `--best`: Use best quality settings optimised for modern systems (overrides preset/crf/encoder settings)

## Examples

Basic usage:
```sh
docker run --rm -v /input:/input -v /output:/output ghcr.io/uppercenter/nhk-ts:latest --input /input --output /output
```

With metadata lookup:
```sh
docker run --rm -v /input:/input -v /output:/output -e TVDB_API_KEY=your_key ghcr.io/uppercenter/nhk-ts:latest --input /input --output /output --metadata
```

With transcoding and hardware acceleration:
```sh
docker run --rm -v /input:/input -v /output:/output ghcr.io/uppercenter/nhk-ts:latest --input /input --output /output --transcode --hw-accel nvenc --preset medium
```
