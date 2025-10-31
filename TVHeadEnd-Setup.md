# TVHeadEnd Setup

This page details everything required to provide NHK-TS with the correct `.ts` and `.nfo` files. **Correct setup is critical for successful operation.**

While TVHeadEnd setup is outside the scope of this guide, you can find comprehensive setup instructions in these resources:
- [LinuxServer.io TVHeadEnd Setup Guide](https://www.linuxserver.io/blog/2017-02-19-how-to-set-up-tvheadend-with-your-dvb-t2-receiver)
- [FleetStack TVHeadEnd Server Guide](https://fleetstack.io/blog/setting-up-tvheadend-server-guide)

These guides will help you get TVHeadEnd configured properly for use with NHK-TS. **You must follow these guides to ensure NHK-TS works correctly.**

---

## Required Environment

- **TVHeadEnd Version:** 4.3 (running in Docker)
- **EPG Data:** Valid and complete EPG data in TVHeadEnd is **essential** for accurate metadata and programme detection.
- **Recording Format:** MPEG-TS (`.ts`)

---

## Required Files

- **.ts file:** The raw recording in MPEG-TS format
- **.nfo file:** Metadata file generated via a custom post-processing script (see below)

Both files must:

- Be present in the same directory
- Follow a consistent naming convention

You can use the following post-processing script to generate the `.nfo` file:

---

## Generating the .nfo File (Post-Processing Script)

A custom post-processing script is required to generate the `.nfo` file after each recording. This script also renames the `.ts` file for consistency.

**Script (`rename_recording.sh`):**

```bash
#!/bin/bash

# Arguments from Tvheadend
ORIG_PATH="$1"           # Full path to original .ts file
TITLE="$2"               # Programme title
DESC="$3"                # Programme description
CHANNEL="$4"             # Channel name
START_TIME_UNIX="$5"     # Start time of recording in Unix timestamp

# Get current UTC date and time
CURRENT_DATE=$(date -u +'%Y-%m-%d')
CURRENT_TIME=$(date -u +'%H:%M:%S')

# Convert start time to UTC
START_TIME_UTC=$(date -u -d "@$START_TIME_UNIX" +'%H:%M:%S')

# Clean up title for safe filenames
SAFE_TITLE=$(echo "$TITLE" | tr ' ' '_' | tr -cd '[:alnum:]_')

# New filenames
DIR=$(dirname "$ORIG_PATH")
TS_FILENAME="${SAFE_TITLE}_${CURRENT_DATE}_${CURRENT_TIME}.ts"
NFO_FILENAME="${SAFE_TITLE}_${CURRENT_DATE}_${CURRENT_TIME}.nfo"

NEW_TS_PATH="${DIR}/${TS_FILENAME}"
NEW_NFO_PATH="${DIR}/${NFO_FILENAME}"

# Rename .ts file
mv "$ORIG_PATH" "$NEW_TS_PATH"

# Write metadata to .nfo
cat <<EOF > "$NEW_NFO_PATH"
Title: $TITLE
Channel: $CHANNEL
Date: $CURRENT_DATE
Start Time (UTC): $START_TIME_UTC
Recording Finished Time (UTC): $CURRENT_TIME
Description: $DESC
Original Filename: $(basename "$ORIG_PATH")
EOF

# Signal that recording is complete and ready for reboot
sleep 5
touch /config/recording-complete
```

**How it works:**

- Receives arguments from TVHeadEnd (original file path, title, description, channel)
- Renames the `.ts` file to a safe, consistent format
- Creates a `.nfo` file with all required metadata fields

---

## TVHeadEnd Post-Processing Command

Set the following as your post-processing command in TVHeadEnd:

```
/path/to/file/rename_recording.sh "%f" "%t" "%d" "%c" "%S"
```

- Ensure the script is executable and accessible by TVHeadEnd
- Place the script in a directory (e.g., `/recordings/`) that is writable by the TVHeadEnd container/service

---

## Example Directory Structure

```
/recordings
  ├── Programme_Title_2024-05-01.ts
  ├── Programme_Title_2024-05-01.nfo
```

---

## EPG Data: Critical Requirement

- NHK-TS relies on accurate EPG data for correct metadata extraction and programme matching
- Ensure your TVHeadEnd instance is configured to fetch and maintain up-to-date EPG data for all relevant channels
- For EPG data, you have two options:
  1. Use your broadcast provider's native EPG data (recommended for accuracy)
  2. Configure a third-party EPG provider like [WebGrab+Plus](https://www.webgrabplus.com/) or [XMLTV](https://xmltv.org/) for additional channels or backup

---

## TVHeadEnd Recording Profile

![TVHeadEnd Recording Profile Settings](./_img/recording-profile-settings.png)
_Figure: Required TVHeadEnd recording profile settings for NHK-TS. Ensure your configuration matches these options for correct operation._

### Important Settings Table

| Setting                              | Recommended Value / Example                             | Notes                                                             |
| ------------------------------------ | ------------------------------------------------------- | ----------------------------------------------------------------- |
| **Enabled**                          | ✓ (checked)                                             | Profile must be enabled                                           |
| **Recording Format**                 | MPEG-TS (`.ts`)                                         | Essential for NHK-TS compatibility                                |
| **Storage path**                     | `/recordings`                                           | Must match Docker or host path                                    |
| **Make subdirectories per title**    | ✓ (checked)                                             | Helps with file organisation                                      |
| **Use Windows-compatible filenames** | ✓ (checked)                                             | Avoids illegal filename characters                                |
| **Tag files with metadata**          | ✓ (checked)                                             | Ensures metadata is embedded                                      |
| **Post-processor command**           | `/path/to/file/rename_recording.sh "%f" "%t" "%d" "%c" "%S"` | Required for .nfo generation and file renaming                    |
| **EPG update window**                | 24 hrs                                                  | Ensures up-to-date EPG data                                       |
| **Use EPG running state**            | ✓ (checked)                                             | Improves EPG accuracy                                             |
| **Duplicate handling**               | Record all                                              | Ensures all scheduled recordings are kept                         |
| **Pre-recording padding**            | 1 min                                                   | CRITICAL - must be set to enabled accurate black screen detection |
| **Post-recording padding**           | 1 min                                                   | CRITICAL - must be set to enabled accurate black screen detection |
| **File permissions**                 | 0664                                                    | Ensure files are accessible to NHK-TS and Docker                  |
| **Directory permissions**            | 0775                                                    | Ensure directories are accessible to NHK-TS and Docker            |

_Review all settings to ensure compatibility with your environment and NHK-TS requirements._

---

## Troubleshooting

- If `.nfo` files are missing or incomplete, check the post-processing script and permissions
- If EPG data is missing, NHK-TS will not be able to match or enrich metadata
- Review TVHeadEnd and script logs for errors

---

**This setup is critical for NHK-TS to function correctly.**
