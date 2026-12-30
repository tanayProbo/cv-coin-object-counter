# CV Coin Object Counter

![OpenCV](https://img.shields.io/badge/OpenCV-4.8%2B-5C3EE8?logo=opencv&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)
[![Live Demo](https://img.shields.io/badge/Live_Demo-GitHub_Pages-00C853?logo=github)](https://tanayprobo.github.io/cv-coin-object-counter/)

> **Hough-circle and contour analyzer detecting circular objects and tallying relative sizes.**

Category: **Document, Analysis & Utilities**

## Features

- Detects coins, caps, or tokens using HoughCircles with adaptive blur
- Classifies each detected circle into S / M / L size tiers
- Draws crisp labels and total count HUD


## Live Web Deployment

Run directly in your browser (webcam, image upload, or built-in animated demo — zero install):

👉 **https://tanayprobo.github.io/cv-coin-object-counter/**

## Installation

```bash
git clone https://github.com/tanayProbo/cv-coin-object-counter.git
cd cv-coin-object-counter
pip install -r requirements.txt
```

## Usage

Run with live webcam:

```bash
python main.py
```

Run with an image or video file:

```bash
python main.py --input path/to/video_or_image
```

Run in built-in synthetic demo mode (no webcam required):

```bash
python main.py --demo --save-frame output.png --max-frames 30
```

## Controls

- Adjust lighting for sharpest contrast
- `q` or `Esc`: Quit
- `s`: Save a snapshot PNG

## Tech Stack

- Python 3
- OpenCV (`cv2`)
- NumPy

## License

MIT © 2026 [tanayProbo](https://github.com/tanayProbo)
