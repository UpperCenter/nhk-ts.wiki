# Docker Usage

NHK-TS provides a Docker image for easy deployment.

## Pull the Image

```sh
docker pull ghcr.io/uppercenter/nhk-ts:latest
```

## Basic Usage

```sh
docker run --rm -t -v /path/to/recordings:/input -v /path/to/output:/output ghcr.io/uppercenter/nhk-ts:latest --input /input --output /output
```

## With Metadata Lookup

```sh
docker run --rm -t -v /path/to/recordings:/input -v /path/to/output:/output -e TVDB_API_KEY=your_key ghcr.io/uppercenter/nhk-ts:latest --input /input --output /output --metadata
```

Note: The `TVDB_API_KEY` environment variable is automatically used when `--metadata` is enabled. You don't need to specify `--tvdb-api-key` separately when using the environment variable.

## With Metadata Cache

To persist the metadata cache between runs, mount a cache directory:

```sh
docker run --rm -t \
  -v /path/to/recordings:/input \
  -v /path/to/output:/output \
  -v /path/to/cache:/cache \
  -e TVDB_API_KEY=your_key \
  ghcr.io/uppercenter/nhk-ts:latest \
  --input /input \
  --output /output \
  --metadata \
  --metadata-cache /cache/cache.json
```

## Getting Help

```sh
docker run --rm -t ghcr.io/uppercenter/nhk-ts:latest --help
```

## Advanced Options

- Use `--transcode`, `--format`, `--preset`, and other CLI flags as needed.

- Mount a cache directory with `-v /path/to/cache:/cache` for metadata caching, and specify the cache file path with `--metadata-cache /cache/cache.json`.

- The `-t` flag allocates a pseudo-TTY for coloured terminal output.

- For GPU acceleration (NVIDIA), add `--gpus all` to enable hardware-accelerated transcoding:

```sh
docker run --rm -t --gpus all \
  -v /path/to/recordings:/input \
  -v /path/to/output:/output \
  ghcr.io/uppercenter/nhk-ts:latest \
  --input /input \
  --output /output \
  --transcode \
  --hw-accel nvenc \
  --encoder hevc_nvenc
```

## Notes

- For best performance, use fast storage for `/input` and `/output`.

- The container includes NVIDIA GPU support. Install the NVIDIA Container Toolkit on your host system to use GPU acceleration.

**See the [Usage Examples](Usage-Examples) page for more command-line examples.**

