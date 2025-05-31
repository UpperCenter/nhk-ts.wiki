# Usage Examples

Below are common usage examples for NHK-TS. For a full list of options, run:
```sh
node dist/cli.js --help
```

## Most Common Workflow: Trim, Metadata Lookup, and Transcode
Process all `.ts` files in one directory, enrich with metadata, and transcode to MKV in a different output folder (default output is MKV unless `--format mp4` is specified):
```sh
docker run --rm -t \
  -v /recordings:/input \
  -v /output:/output \
  ghcr.io/uppercenter/nhk-ts:latest \
  --input /input \
  --output /output \
  --metadata \
  --tvdb-api-key <your_key> \
  --transcode \
  --yes
```

## Process All Recordings in a Directory
```sh
docker run --rm -t -v /recordings:/input -v /output:/output ghcr.io/uppercenter/nhk-ts:latest --input /input --output /output --yes
```

## Process a Single File
```sh
docker run --rm -t -v /recordings:/input -v /output:/output ghcr.io/uppercenter/nhk-ts:latest --file /input/show.ts --output /output --yes
```

## Enable Metadata Lookup (TVDB)
```sh
docker run --rm -t -v /recordings:/input -v /output:/output ghcr.io/uppercenter/nhk-ts:latest --input /input --output /output --metadata --tvdb-api-key <your_key> --yes
```

## Transcode to MP4 with Custom Preset
```sh
docker run --rm -t -v /recordings:/input -v /output:/output ghcr.io/uppercenter/nhk-ts:latest --input /input --output /output --transcode --format mp4 --preset slow --crf 20 --yes
```

## Use a difference Reference Black/Logo Image
```sh
docker run --rm -t -v /recordings:/input -v /output:/output -v /config:/config ghcr.io/uppercenter/nhk-ts:latest --input /input --output /output --reference /config/custom-image.png --yes
```

## Test Mode (No Trimming or Transcoding)
```sh
docker run --rm -t -v /recordings:/input -v /output:/output ghcr.io/uppercenter/nhk-ts:latest --input /input --output /output --test --yes
```

## Delete Originals After Processing
```sh
docker run --rm -t -v /recordings:/input -v /output:/output ghcr.io/uppercenter/nhk-ts:latest --input /input --output /output --delete-original --yes
```

## Increase Parallelism for Faster Processing
```sh
docker run --rm -t -v /recordings:/input -v /output:/output ghcr.io/uppercenter/nhk-ts:latest --input /input --output /output --parallelism 24 --yes
```

## Use a Custom Metadata Cache Location
```sh
docker run --rm -t -v /recordings:/input -v /output:/output -v /cache:/cache ghcr.io/uppercenter/nhk-ts:latest --input /input --output /output --metadata-cache /cache/metadata.json --yes
```

## Custom Start/End Window for Non-Standard Recordings
```sh
docker run --rm -t -v /recordings:/input -v /output:/output ghcr.io/uppercenter/nhk-ts:latest \
  --input /input \
  --output /output \
  --start-window 100 \
  --end-window 230 \
  --yes
```
