# Sketch Video Player: Turn Photos into Narrated Sketch Animations

> Upload a set of images and get back a hand-drawn sketch video with voiceover and background music. Edge-detection drawing animation, text to speech narration and audio mixing, rendered straight from the browser canvas.

[![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](#)

## What it does

Whiteboard and sketch-style explainer videos are normally made in expensive desktop software. This project generates them programmatically: it runs an edge-detection pass over your images, animates the resulting strokes as though a hand were drawing them, layers on synthesized narration and background music, and records the whole thing to a video file.

## Features

- **Edge-detection drawing**: converts any photo into progressively drawn line art
- **Text to speech narration**: spoken voiceover generated from your script
- **Background music mixing**: music bed balanced under the narration
- **Canvas recording**: exports synchronized audio and video from the browser
- **Tunable look**: threshold, drawing speed, stroke thickness and colour are all adjustable
- **Batch input**: accepts 5 to 20 images per video

## Architecture

```
frontend/    React interface, canvas rendering, edge-detection engine, recorder
backend/     API for image upload, edge processing, TTS and audio mixing
tests/       integration tests
contracts.md API contract between frontend and backend
```

## Getting started

### Prerequisites

- Node.js 18 or newer
- Python 3.10 or newer

### Run the backend

```bash
cd backend
pip install -r requirements.txt
python server.py
```

### Run the frontend

```bash
cd frontend
npm install
npm start
```

Open the printed localhost URL.

## Usage

1. Upload between 5 and 20 images (JPG or PNG, up to 10 MB each).
2. Adjust the sketch settings: threshold, speed, thickness and stroke colour.
3. Paste your narration script.
4. Choose a background music track.
5. Render, then download the finished video.

## API

The full request and response contract for image upload, edge processing, TTS and mixing is documented in [contracts.md](contracts.md).

## Tech stack

React, Python, Canvas API, MediaRecorder, StreamElements TTS.

## Contributing

Issues and pull requests are welcome.

## License

See the repository license file.

## Author

**Anubhav Chaturvedi**, founder of [NetHyTech](https://www.youtube.com/@NetHyTech), a developer community of 30,000+ members.

[![YouTube](https://img.shields.io/badge/YouTube-NetHyTech-FF0000?style=flat-square&logo=youtube&logoColor=white)](https://www.youtube.com/@NetHyTech)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/anubhav-chaturvedi-/)

If this project saved you time, a star on the repo helps other people find it.
