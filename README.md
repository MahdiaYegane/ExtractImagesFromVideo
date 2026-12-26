# Extract Images from Video

A small OpenCV script that saves each frame of a video as a numbered JPEG image.

## Requirements

- Python 3
- OpenCV

```bash
python -m pip install opencv-python
```

## Run

Set the video path in `extract_video.py`, then run:

```bash
python extract_video.py
```

Frames are written to the `extract_images/` directory, which the script creates if needed.
