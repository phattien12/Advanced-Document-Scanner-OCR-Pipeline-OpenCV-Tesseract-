# 📄 Advanced Document Scanner & OCR Pipeline (OpenCV + Tesseract)

## 🚀 Overview

This project is a **high-performance document scanning and OCR pipeline** built using **OpenCV, NumPy, and Tesseract OCR**, designed to simulate real-world mobile scanner apps.

It automatically:

* Detects documents in images
* Applies perspective correction (bird-eye view)
* Enhances image quality
* Extracts text using OCR
* Evaluates performance with multiple metrics

Optimized for **Google Colab GPU (T4)**, achieving:

* ⚡ ~34 FPS processing speed
* 🎯 ~0.85 Avg IoU (document detection)
* 🔍 ~58.7 OCR confidence

---

## 🧠 Pipeline Architecture

```
Input Image
   ↓
Preprocessing (blur + threshold + morphology)
   ↓
Contour Detection
   ↓
Document Localization (4-point detection)
   ↓
Perspective Transform (warp)
   ↓
Post-processing (denoise, sharpen)
   ↓
OCR (multi-config Tesseract)
   ↓
Evaluation (IoU + Sharpness + Edge Density)
   ↓
PDF Export
```

---

## ✨ Key Features

### 📌 Document Detection

* Adaptive thresholding (Gaussian)
* Morphological operations (open + dilate)
* Contour ranking by area
* Polygon approximation (4-point detection)
* Fallback:

  * `minAreaRect`
  * Edge-based detection
  * Full foreground extraction

---

### 📐 Perspective Correction

* Automatic point ordering
* Homography transformation
* Bird-eye view reconstruction

---

### 🧹 Image Enhancement

* Gaussian blur (noise reduction)
* Histogram equalization
* Sharpening filter
* Adaptive binarization
* Deskew correction

---

### 🔍 OCR Optimization

* Multi-configuration Tesseract:

  * `--psm 6`
  * `--psm 4`
  * `--psm 11`
* Confidence-based selection
* Text quality scoring (alphanumeric ratio)

---

### 📊 Evaluation Metrics

#### 1. Edge Density

Measures structural richness:

```
edges / total_pixels
```

#### 2. Sharpness

Using Laplacian variance:

```
Var(Laplacian(image))
```

#### 3. IoU (Intersection over Union)

Evaluates detection accuracy:

```
IoU = overlap / union
```

#### 4. OCR Confidence

* Mean confidence from Tesseract output
* Reject threshold: `< 30`

---

## 📈 Results

### 📐 Document Detection (IoU)

| Metric     | Value  |
| ---------- | ------ |
| Samples    | 18     |
| Avg IoU    | 0.8510 |
| Median IoU | 0.9884 |
| Max IoU    | 1.0000 |
| Min IoU    | 0.5377 |
| P90 IoU    | 0.9981 |

---

### 🔍 OCR Performance

| Metric           | Value |
| ---------------- | ----- |
| Samples          | 12    |
| Avg Confidence   | 58.67 |
| Max Confidence   | 91.82 |
| Min Confidence   | 41.65 |
| Avg Text Quality | 0.60  |

---

### ⚡ Runtime Performance

| Metric       | Value    |
| ------------ | -------- |
| Samples      | 50       |
| Avg Time/img | 0.0291 s |
| FPS          | 34.37    |
| Max Time     | 0.0450 s |

---

## 🛠 Installation

```bash
pip install opencv-python matplotlib numpy tqdm pytesseract jiwer
apt-get install tesseract-ocr -y
```
---

## 🔄 Core Functions

### 1. Perspective Transform

```python
four_point_transform(image, pts)
```

### 2. Document Detection

```python
process_image(image)
```

### 3. OCR Pipeline

```python
run_ocr_with_best_config(img)
```

### 4. Deskew

```python
deskew(img)
```

---

## 🧪 Robust Fallback System

If detection fails:

1. Edge-based detection (Canny + contours)
2. Foreground extraction (Otsu threshold)
3. Bounding box refinement using mask

---

## 📄 PDF Export

Automatically combines scanned images into a single PDF:

```python
pdf_images[0].save(
    "scanned_document.pdf",
    save_all=True,
    append_images=pdf_images[1:]
)
```

---

## 📊 Visualization

* Histogram of edge density
* Histogram of sharpness
* Side-by-side comparison:

  * Original
  * Threshold
  * Corrected

---

## ⚠️ Limitations

* OCR struggles with:

  * Low contrast documents
  * Handwritten text
  * Extreme blur
* Detection may fail on:

  * Complex backgrounds
  * Non-rectangular documents

---

## 🔥 Future Improvements

* Deep Learning-based detection (YOLO / SAM)
* Transformer OCR (TrOCR / Donut)
* Layout analysis (tables, forms)
* Multi-language OCR
* Real-time webcam scanning
* GPU acceleration (CUDA OpenCV)

---

## 🧠 Insights

* Morphological operations are **critical** for stable contour detection
* Adaptive thresholding outperforms global threshold in real-world images
* Multi-config OCR significantly improves accuracy
* IoU ~0.85 indicates strong geometric detection
* OCR confidence still bottleneck (~58 avg)

---

## 📌 Conclusion

This project demonstrates a **production-level classical computer vision pipeline** that:

* Is fast (real-time capable)
* Robust (multiple fallbacks)
* Extensible (easy to integrate DL models)

Perfect foundation for:

* 📱 Mobile scanner apps
* 📄 Document digitization systems
* 🧾 OCR-based automation tools

---

## 💻 Author

**Advanced Computer Vision Pipeline by Nguyen Hai Tien Phat**

---

## ⭐ If you like this project

Give it a ⭐ on GitHub and feel free to contribute!

---
