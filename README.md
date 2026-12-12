# Computer-Vision-Analysis
Comparison of YOLOv8 and Faster R-CNN for object detection and image feature analysis.
# Computer Vision Analysis

## Project Overview

This project compares two pretrained deep learning object detection algorithms, YOLOv8 Nano and Faster R-CNN, using 11 photographs collected from Unsplash.

The purpose is to compare processing speed, object detection counts, and confidence scores, as well as explore additional image characteristics that could be useful in brand consinstency via marketing materials and social media grids.

## Image Dataset

The dataset consists of 11 photographs from Unsplash featuring people, animals, food, transportation, and outdoor environments.

The original images are not included in this repository.

## Required Python Libraries

- ultralytics
- torch
- torchvision
- opencv-python
- pandas
- matplotlib
- pillow
- jinja2

## Installation

Install the required libraries using:

```bash
pip install --only-binary=:all: ultralytics torch torchvision opencv-python pandas matplotlib pillow jinja2
```

## How to Reproduce the Analysis

1. Download the Jupyter Notebook from this repository.
2. Collect at least 10 photographs from any source you want, I used unsplash.
3. Save the images in a folder on your computer.
4. Open the notebook in Jupyter Notebook.
5. Update the image_folder variable to match your image folder.
6. Run all cells in order.

The pretrained models will download automatically when first loaded. Both algorithms use the CPU and a minimum confidence threshold of 25%.

## Object Detection Results

| Metric | YOLOv8 | Faster R-CNN |
|---|---:|---:|
| Images analyzed | 11 | 11 |
| Total objects detected | 34 | 130 |
| Average objects per image | 3.09 | 11.82 |
| Average processing time (seconds) | 0.184 | 1.103 |
| Average confidence (%) | 53.71 | 64.97 |

YOLOv8 processed images approximately six times faster, while Faster R-CNN detected more objects and produced higher average confidence scores.

## Additional Image Analysis

OpenCV and Pillow were used to extract:

- Average brightness
- Average color saturation
- Approximate dominant color

These characteristics could be useful for evaluating marketing imagery, advertising creatives, and brand consistency.

## Limitations

Higher confidence scores and detection counts do not necessarily indicate greater accuracy. The detected objects were not systematically validated against manually labeled images. Processing times may also vary depending on computer hardware.

## Image Source

https://unsplash.com
