# 😊 Real-Time Emotion Detection using CNN

A real-time facial emotion recognition system using deep learning models (Custom CNN, VGG16, ResNet50) trained on the FER-2013 dataset, with live webcam inference via OpenCV.

---

## 🎯 Demo

```
📷 Webcam Feed → Face Detection → Emotion Classification → Live Label Overlay
                                        ↓
                          😊 Happy | 😢 Sad | 😠 Angry
                          😨 Fear  | 😲 Surprise | 😐 Neutral | 🤢 Disgust
```

---

## 📊 Results

| Model | Validation Accuracy |
|-------|-------------------|
| Baseline CNN | ~60% |
| VGG16 (Transfer Learning) | ~60% |
| **ResNet50 (Transfer Learning)** | **~68%** ✅ Best |

> ResNet50 outperformed baseline CNN by **~8 percentage points** using transfer learning on FER-2013.

---

## 🗂️ Dataset

**FER-2013** — Facial Expression Recognition Dataset
- 35,887 grayscale images (48×48 pixels)
- 7 emotion classes: Angry, Disgust, Fear, Happy, Sad, Surprise, Neutral
- Source: [Kaggle FER-2013](https://www.kaggle.com/datasets/msambare/fer2013)

---

## ⚙️ Tech Stack

| Component | Tool |
|-----------|------|
| Deep Learning | TensorFlow, Keras |
| Models | Custom CNN, VGG16, ResNet50 |
| Computer Vision | OpenCV |
| Data Processing | NumPy, Pandas |
| Visualization | Matplotlib, Seaborn |
| Environment | Google Colab / PyCharm |

---

## 📁 Project Structure

```
emotion-detection-cnn/
│
├── emotion_detection.ipynb      # Main notebook (Colab)
├── models/
│   ├── custom_cnn.py            # Baseline CNN architecture
│   ├── vgg16_model.py           # VGG16 transfer learning
│   └── resnet50_model.py        # ResNet50 transfer learning
├── utils/
│   ├── preprocess.py            # Data augmentation & preprocessing
│   └── webcam_inference.py      # Real-time OpenCV inference
├── requirements.txt
└── README.md
```

---

## 🔧 Setup & Run

### 1. Clone the repo
```bash
git clone https://github.com/chhaviawasthi-svg/emotion-detection-cnn.git
cd emotion-detection-cnn
```

### 2. Install dependencies
```bash
pip install tensorflow keras opencv-python numpy pandas matplotlib seaborn
```

### 3. Download Dataset
Download FER-2013 from [Kaggle](https://www.kaggle.com/datasets/msambare/fer2013) and place it in `data/` folder.

### 4. Run on Google Colab (Recommended)
- Open `emotion_detection.ipynb` in Google Colab
- Set Runtime → **GPU**
- Mount Google Drive and update dataset path
- Run all cells

### 5. Real-time webcam inference (local)
```bash
python utils/webcam_inference.py
```

---

## 🔑 Key Features

- ✅ Transfer learning with ResNet50 & VGG16
- ✅ Data augmentation: normalization, flipping, rotation, zoom
- ✅ Real-time inference at sub-100ms per frame via OpenCV
- ✅ Comparison of 3 architectures on same dataset
- ✅ Production-ready webcam pipeline

---

## 👩‍💻 Author

**Chhavi Awasthi**
M.Tech — Mathematics & Computing, IIT (ISM) Dhanbad
CSIR NET AIR 35 | GATE Mathematics AIR 197

[![LinkedIn](https://img.shields.io/badge/LinkedIn-chhaviawasthi-blue)](https://linkedin.com/in/chhaviawasthi)
[![GitHub](https://img.shields.io/badge/GitHub-chhaviawasthi--svg-black)](https://github.com/chhaviawasthi-svg)
