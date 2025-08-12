# 🚗 Road Lane Detection System

A classical computer vision-based project that detects **solid** and **dashed** road lanes from video using traditional image processing techniques like edge detection, masking, and Hough Line Transform. The result is an annotated output video highlighting the lanes clearly.

---

## 🧠 Key Features

- Grayscale conversion, Gaussian blur & thresholding
- Region of interest masking to focus on road area
- Hough Line Transform for lane detection
- Differentiates between **solid (green)** and **dashed (red)** lanes
- Saves annotated lane detection video in output directory

---

## 🛠️ Technologies Used

- **Python 3.x**
- **OpenCV**
- **NumPy**
- **Math, Copy** for geometry and state tracking

---

## 📁 Folder Structure

```
RoadLaneDetection/
├── code/
│ └── lane_detection.py # Main detection script
├── data/
│ └── video.mp4 # Input video file
├── results/
│ └── lane_detection.mp4 # Output video with lane overlays
├── README.md # You're reading it
```

## 📦 Step 2: Set Up Environment

**Option A:** Using requirements.txt

```bash
pip install -r requirements.txt
```

**Option B:** Using conda and environment.yaml

```bash
conda env create -f environment.yaml
conda activate lane-detection
```

## 🎬 Step 3: Run the Script

Make sure your input video is in the data/ folder and named _"video.mp4"_.

```bash
cd code
python lane_detection.py

```

_Output_ will be saved in:

```bash
results/lane_detection.mp4
```

## 📸 Sample Output

![Screenshot-12.png](<https://ik.imagekit.io/pzzgzwooz/Screenshot%20(12).png?updatedAt=1752508634330>)

## 📦 requirements.txt

```
opencv-python
numpy

```

## 📄 environment.yaml (for Conda)

```yaml
name: lane-detection
channels:
  - defaults
  - conda-forge
dependencies:
  - python=3.9
  - opencv
  - numpy
```

## 🚀 Future Enhancements

- Add curved lane detection using polynomial fitting.
- Integrate YOLOv8-seg for advanced segmentation.
- Add speed, FPS, and frame-count overlays.
- Port to embedded platforms (Jetson Nano, Raspberry Pi).
