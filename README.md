# Y2mate

A small terminal tool for macOS that saves a video as MP4 or MP3. It uses [yt-dlp](https://github.com/yt-dlp/yt-dlp) and [ffmpeg](https://ffmpeg.org).

This is an independent project and is not connected to Y2mate.com.

## Setup

Install [Homebrew](https://brew.sh), then run:

```
brew install yt-dlp ffmpeg
git clone https://github.com/aliyankhaliq32-web/Y2mate.git
cd Y2mate
```

## Usage

```
./y2mate                        # asks for link, format and quality
./y2mate "VIDEO_LINK" mp4 720   # 360, 480, 720, 1080 or best
./y2mate "VIDEO_LINK" mp3
```

Files are saved to `~/Downloads`. Set `Y2MATE_DIR` to use another folder.

## Responsible use

Only save videos you own or have permission to download. YouTube's Terms of Service restrict third-party downloaders.

## Also in this repository

- [UK guide to YouTube video downloaders](youtube-video-downloader-uk.md)
