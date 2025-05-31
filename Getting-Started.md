# Getting Started

Welcome to NHK-TS! This guide will help you get up and running quickly.

> **Important:** NHK-TS only runs natively on Linux. If you are using Windows or macOS, you **must** use the official Docker image.

## Recommended: Docker Quick Start (All Platforms)

The easiest and most reliable way to use NHK-TS is via the official Docker image. This method ensures all dependencies (FFmpeg, ImageMagick, Node.js) are included and configured correctly.

1. **Install Docker:**
   - [Docker Downloads](https://www.docker.com/get-started)
2. **Pull the NHK-TS image:**
   ```sh
   docker pull ghcr.io/uppercenter/nhk-ts:latest
   ```
3. **Run NHK-TS:**
   ```sh
   docker run --rm -v /path/to/recordings:/input -v /path/to/output:/output ghcr.io/uppercenter/nhk-ts:latest --input /input --output /output
   ```

For more details and advanced options, see the [Docker Usage](Docker-Usage) page and the [Usage Examples](Usage-Examples) page.

---

## Native Linux Installation (Advanced)

If you are running Linux and prefer not to use Docker, you may install NHK-TS and its dependencies directly.
**Note: You may need to compile FFmpeg and ImageMagick from source or use a PPA (Personal Package Archive) to install the latest versions, depending on your distribution.**

1. Install [Node.js](https://nodejs.org/) 22.x (or higher) using your system's package manager:
   ```sh
   # Ubuntu/Debian
   curl -fsSL https://deb.nodesource.com/setup_22.x | sudo -E bash -
   sudo apt-get install -y nodejs

   # Fedora
   sudo dnf install nodejs
   ```

2. Install [FFmpeg](https://ffmpeg.org/) 7.0 (or higher):
   ```sh
   # Ubuntu/Debian
   sudo apt-get install ffmpeg

   # Fedora
   sudo dnf install ffmpeg
   ```

3. Install [ImageMagick](https://imagemagick.org/) 7.1 (or higher):
   ```sh
   # Ubuntu/Debian
   sudo apt-get install imagemagick

   # Fedora
   sudo dnf install ImageMagick
   ```

4. Clone the NHK-TS repository:
   ```sh
   git clone https://github.com/uppercenter/nhk-ts.git
   cd nhk-ts
   ```

5. Install dependencies:
   ```sh
   npm install
   ```

6. Build the application:
   ```sh
   npm run build
   ```

7. Start the application:
   ```sh
   node dist/index.js
   ```

Refer to the [Development Guide](Development-Guide) page for more information on how to build and run the application.

**See the [Usage Examples](Usage-Examples) page for practical command-line examples.** 