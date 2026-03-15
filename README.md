# 🚗 Number Plate Detection & Blur using OpenCV

A Computer Vision project that detects vehicle license plates in images using Haar Cascade Classifier and applies privacy protection by blurring the detected plate region.

---

## 📌 Project Overview

This project demonstrates two core Computer Vision tasks:
1. **Detect** a vehicle's number plate using a pre-trained Haar Cascade model
2. **Blur** the detected plate region using median blur for privacy anonymization

| Property | Details |
|---|---|
| **Type** | Object Detection + Image Processing |
| **Technique** | Haar Cascade Classifier |
| **Library** | OpenCV (cv2) |
| **Input** | Car image (JPG) |
| **Output** | Image with detected plate highlighted / blurred |

---

## 🔄 Pipeline

```
Input Image (car.jpg)
        │
        ▼
  Read with cv2.imread()
  Convert BGR → RGB
        │
        ▼
  Load Haar Cascade XML
  (haarcascade_russian_plate_number.xml)
        │
        ▼
  detectMultiScale() — find plate region
        │
        ├──────────────────────────────┐
        ▼                              ▼
  Draw Rectangle                  Blur Plate Region
  around plate                    (cv2.medianBlur, kernel=7)
  (cv2.rectangle, red border)     Replace ROI in original image
        │                              │
        ▼                              ▼
  Display detected result         Display blurred result
```

---

## 🛠️ Tech Stack

| Library | Purpose |
|---|---|
| OpenCV (`cv2`) | Image reading, color conversion, detection, blurring |
| NumPy | Array operations |
| Matplotlib | Image display |

---

## ⚙️ How It Works

**Detection** uses `CascadeClassifier.detectMultiScale()` with `minNeighbors=4` to locate the plate bounding box `(x, y, w, h)` in the image.

**Blurring** extracts the Region of Interest (ROI) from the detected bounding box, applies `cv2.medianBlur()` with a kernel size of 7, and pastes the blurred region back into the original image — effectively anonymizing the plate.

---

## 🚀 How to Run

### 1. Clone the repository
```bash
git clone https://github.com/Vinaya-2003/number-plate-detection.git
cd number-plate-detection
```

### 2. Install dependencies
```bash
pip install opencv-python numpy matplotlib
```

### 3. Add required files to the project folder
```
number-plate-detection/
├── NumberPlate_Detection_Prjct.ipynb
├── car.jpg                                  ← your input car image
├── haarcascade_russian_plate_number.xml     ← Haar Cascade model file
└── README.md
```

> Download `haarcascade_russian_plate_number.xml` from the [OpenCV GitHub repository](https://github.com/opencv/opencv/tree/master/data/haarcascades)

### 4. Run the notebook
```bash
jupyter notebook NumberPlate_Detection_Prjct.ipynb
```

---

## 💡 Key Learnings

- **Haar Cascade Classifiers** are fast, lightweight detectors trained on positive/negative image pairs — ideal for real-time detection tasks.
- **`detectMultiScale()`** scans the image at multiple scales to handle plates of varying sizes and distances.
- **Median Blur** is preferred over Gaussian Blur for privacy masking as it preserves edges while strongly obscuring text detail.
- The ROI (Region of Interest) technique — extract, process, paste back — is a fundamental pattern in image editing pipelines.

---

## 🔮 Future Improvements

- [ ] Add **OCR** (Tesseract / EasyOCR) to read the detected plate text
- [ ] Extend to **video / webcam** input for real-time detection
- [ ] Test with **multiple cars** in a single image
- [ ] Replace Haar Cascade with **YOLO** or **SSD** for higher accuracy
- [ ] Build a simple **Streamlit web app** for drag-and-drop plate detection

---

## 📁 Project Structure

```
number-plate-detection/
│
├── NumberPlate_Detection_Prjct.ipynb        # Main notebook
├── car.jpg                                  # Input image
├── haarcascade_russian_plate_number.xml     # Pre-trained cascade model
└── README.md                               # Project documentation
```

---

## 👩‍💻 Author

**Vinaya K**
AI & Data Science Enthusiast | Edure Learning, Cochin
[LinkedIn](https://linkedin.com/in/vinaya) · [GitHub](https://github.com/Vinaya-2003)

---

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).
