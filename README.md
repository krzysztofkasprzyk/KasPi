# KasPi · Video Traffic Counter

KasPi is a Raspberry Pi traffic measurement project. An operator draws a line on a video frame, then YOLOv8 tracks people and cars crossing it. The application records counts in both directions and plots how they change over time.

**Technology stack** · Python, Raspberry Pi, YOLOv8n, OpenCV, Tkinter, Pillow, Matplotlib

## How it works

Imagine a camera overlooking a crossing. Instead of counting every detection in every frame, the prototype tracks objects relative to a line drawn by the operator. The two count series show how traffic moves across that line in each direction.

## From video to counts

1. [The Tkinter interface](gui_kaspi.py) starts processing a local video.
2. [Line selection](select_point.py) defines the counting boundary.
3. [The tracking loop](initialize_yolo_model.py) processes every fourth frame with YOLOv8n, filters classes 0 and 2, and writes annotated frames to `object_counting_output.avi`.

## Running the 2024 prototype

The intended command is `python main.py traffic.mp4` from a graphical Python environment with Tkinter, Pillow, OpenCV, Matplotlib and a compatible Ultralytics release supporting `start_counting`.

**Known setup gaps** — The GUI expects a local `8275340.jpg` background that is missing from this snapshot. The tracking module also initializes `yolo_model` but later refers to `model`. Resolve both before attempting an end-to-end run.

[Picamera2 reference manual](docs/picamera2-manual.pdf) · Initial release 25 April 2024
