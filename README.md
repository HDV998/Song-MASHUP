# YouTube Mashup Creator

Download YouTube videos, extract audio clips, and merge them into a single mashup MP3 file. Includes both a command-line tool and a web interface.

## Setup

### Install Dependencies
```bash
pip install yt-dlp moviepy==1.0.3 pydub flask
```

You'll also need:
- **Node.js** - Download from nodejs.org
- **FFmpeg** - Google "install ffmpeg [your OS]" for instructions

## Usage

### Command Line

```bash
python RollNumber.py "Arijit Singh" 15 30 output.mp3
```

This downloads 15 Arijit Singh videos, cuts the first 30 seconds from each, and merges them.

Rules:
- Number of videos must be > 10
- Duration must be > 20 seconds
- Output filename must end with `.mp3`

### Web App

```bash
python app.py
```

Then open `http://127.0.0.1:5000` in your browser. Fill out the form and the mashup gets emailed to you as a zip file.

## How It Works

1. **Download** - Uses yt-dlp to search and download YouTube videos
2. **Convert** - MoviePy extracts audio from videos
3. **Trim** - PyDub cuts the first N seconds from each audio file
4. **Merge** - Combines all clips into one MP3
5. **Email** (web app only) - Zips the file and sends it via SMTP
