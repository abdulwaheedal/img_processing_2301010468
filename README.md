# Image Processing & Computer Vision Assignments

**Name:** Abdul Waheed Al Faaiz  
**Roll No:** 2301010468  
**Course:** Image Processing & Computer Vision  
**Submitted to:** Dr. Satinder Pal Singh

---

## Repository Structure

```
All assignments img processing/
├── assignment 1/   # Image Sampling and Quantization
├── assignment 2/   # Noise Modeling and Image Restoration
├── assignment 3/   # Medical Image Compression & Segmentation
├── assignment 4/   # Feature-Based Traffic Monitoring System
└── assignment 5/   # Intelligent Image Enhancement System
```

---

## Assignments Overview

### Assignment 1 — Image Sampling and Quantization
Loads a document image, resizes it to 512×512, and demonstrates the effect of different sampling resolutions (512, 256, 128) and quantization levels (8-bit, 4-bit, 2-bit) on image quality. Outputs a comparison figure.

**Libraries:** `opencv-python`, `numpy`, `matplotlib`

---

### Assignment 2 — Noise Modeling and Image Restoration
Adds Gaussian and Salt & Pepper noise to a grayscale image, then applies Mean, Median, and Gaussian filters for restoration. Evaluates each filter using MSE and PSNR metrics.

**Libraries:** `opencv-python`, `numpy`

---

### Assignment 3 — Medical Image Compression & Segmentation
Implements Run-Length Encoding (RLE) for image compression, computes compression ratio and storage savings, and performs image segmentation using global and Otsu thresholding followed by morphological operations (dilation, erosion).

**Libraries:** `opencv-python`, `numpy`

---

### Assignment 4 — Feature-Based Traffic Monitoring System
Performs edge detection using Sobel and Canny operators, detects and measures object contours with bounding boxes, and extracts keypoint features using ORB (Oriented FAST and Rotated BRIEF).

**Libraries:** `opencv-python`, `numpy`

---

### Assignment 5 — Intelligent Image Enhancement System
A comprehensive pipeline combining noise addition and restoration, histogram equalization, thresholding, morphological processing, edge detection, contour detection, ORB feature extraction, and full performance evaluation using MSE, PSNR, and SSIM.

**Libraries:** `opencv-python`, `numpy`, `matplotlib`, `scikit-image`

---

## How to Run

1. Place your input image in the same folder as `scanner.py` and name it `image.jpg`
2. Install dependencies:
   ```bash
   pip install opencv-python numpy matplotlib scikit-image
   ```
3. Run the script:
   ```bash
   python scanner.py
   ```
4. Output images will be saved in an `outputs/` folder created automatically.

---

## Requirements

- Python 3.x
- opencv-python
- numpy
- matplotlib
- scikit-image
```

Copy this, then replace the contents of your `README.md` file. To do it via terminal:

```bash
# From inside the repo folder
nano README.md
```

Paste the content, then `Ctrl+X` → `Y` → `Enter` to save. Then:

```bash
git add README.md
git commit -m "Update README with assignment details"
git push origin main
```
