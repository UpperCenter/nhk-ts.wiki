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
docker run --rm -t -v /path/to/recordings:/input -v /path/to/output:/output -e TVDB_API_KEY=your_key ghcr.io/uppercenter/nhk-ts:latest --input /input --output /output --metadata --tvdb-api-key $TVDB_API_KEY
```

## Getting Help
```sh
docker run --rm -t ghcr.io/uppercenter/nhk-ts:latest --help
```

## Some Advanced Options
- Use `--transcode`, `--format`, `--preset`, and other CLI flags as needed.
- Mount a cache directory with `-v /path/to/cache:/cache` for metadata caching.
- The `-t` flag allocates a pseudo-TTY for colored terminal output.

## Notes
- For best performance, use fast storage for `/input` and `/output`. 

**See the [Usage Examples](Usage-Examples) page for more command-line examples.** 